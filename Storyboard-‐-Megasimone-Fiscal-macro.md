```mermaid
sequenceDiagram
    title Fluxo de Emissão Conversacional – NF-e (Megasim One)

    actor U as Usuário
    participant Chat as Copilot Fiscal\n(Frontend Chat)
    participant NLU as Serviço NLU\n(Intenção + Slots)
    participant API as API Emissão Fiscal\n(Backend)
    participant Catalogo as Catálogo\nProdutos/Clientes
    participant Motor as Motor de Templates\n(PdvFiscalCalculationService)
    participant Repo as Repositório\nTemplates Fiscais
    participant Xml as NFeXmlBuilder
    participant Sefaz as SEFAZ
    participant DB as DB Megasim\n(NF-e, Logs, Auditoria)

    %% Entrada da frase
    U->>Chat: "Emitir uma NF-e de venda de 3 notebooks Dell\npara o cliente Loja Tech RJ em Rio de Janeiro/RJ,\nR$ 9.000, 3x no cartão."
    activate Chat
    Chat->>NLU: Analisar texto + contexto (tenant_id, UF origem,\nregime, usuário)
    activate NLU

    NLU->>NLU: Identificar intenção (EMITIR_NFE)
    NLU->>NLU: Comparar com padrões\nfiscal_frase_intencao / fiscal_frase_padrao
    NLU->>NLU: Extrair slots\nconforme fiscal_frase_padrao_slot
    NLU-->>Chat: Intenção + slots extraídos
    deactivate NLU

    Chat-->>API: Requisição emissão NF-e\n(dtoEmissao + slots + tenant_id)
    deactivate Chat
    activate API

    %% Resolução produto/cliente
    API->>Catalogo: Buscar produto "notebooks Dell"
    activate Catalogo
    Catalogo-->>API: produto_id, NCM, origem,\ntipo_item_fiscal, etc.
    deactivate Catalogo

    API->>Catalogo: Buscar cliente "Loja Tech RJ"
    activate Catalogo
    Catalogo-->>API: cliente_id, CNPJ/IE,\ncidade, UF_destino
    deactivate Catalogo

    API->>API: Montar DTO emissão\n(itens, cliente, UF origem/destino,\nvalor, forma_pagamento, regime)

    %% Motor de Templates
    API->>Motor: CalcularTributos(dtoEmissao)
    activate Motor

    Motor->>Repo: Selecionar fiscal_template\npor tenant, regime, segmento,\nUFs, NCM, operação, tipo item,\nvigência, ativo
    activate Repo
    Repo-->>Motor: Template selecionado
    deactivate Repo

    Motor->>Repo: Buscar fiscal_template_regra\n(CFOP, CST/CSOSN, PIS/COFINS,\nICMS, ST, etc.)
    activate Repo
    Repo-->>Motor: Regras fiscais
    deactivate Repo

    Motor->>Motor: Aplicar regras 7%/12%/4%\n+ origem_mercadoria + regime
    Motor->>Motor: Calcular bases/valores\nICMS, PIS, COFINS, IPI, ST
    Motor-->>API: Resultado do cálculo\n(CFOP, CST, alíquotas, valores)
    deactivate Motor

    %% Geração XML
    API->>Xml: Build(dtoEmissao, tributosCalculados)
    activate Xml
    Xml->>Xml: Montar XML NF-e\n(IDE, EMIT, DEST, DET,\nIMPOSTO, TOTAL, PAG)
    Xml-->>API: XML assinado
    deactivate Xml

    %% Envio SEFAZ
    API->>Sefaz: Enviar XML NF-e
    activate Sefaz
    Sefaz-->>API: Retorno autorização/\nrejeição + protocolo
    deactivate Sefaz

    %% Persistência
    API->>DB: Gravar NF-e, protocolo,\nXML, auditoria, logs
    activate DB
    DB-->>API: OK
    deactivate DB

    API-->>Chat: Resumo NF-e\n(cliente, itens, valor, status SEFAZ)
    deactivate API

    Chat-->>U: "NF-e emitida com sucesso.\nProtocolo XYZ.\nEnviar DANFE por e-mail?"

2. Requisito Funcional – Fluxo de Emissão Conversacional – NF-e
2.1. Objetivo

Permitir que o usuário final emita uma NF-e de produtos utilizando linguagem natural, por meio de um Copilot Fiscal (chat), sem precisar conhecer CFOP, CST, CSOSN, alíquotas ou regras fiscais complexas.

O backend utiliza o Motor de Templates Fiscais para:

interpretar a intenção da frase;

extrair os parâmetros da venda (slots);

resolver regras fiscais por regime/NCM/UF/segmento;

montar e transmitir o XML da NF-e à SEFAZ.

2.2. Escopo
Incluso

Emissão de NF-e de produtos (modelo 55) a partir de frases em linguagem natural.

Suporte a operações:

Venda interna (mesmo estado).

Venda interestadual (dentro do cenário de 7% / 12% / 4% para importados).

Integração com:

Motor de Templates Fiscais (fiscal_template, fiscal_template_regra).

Catálogo de produtos e clientes do tenant.

Módulo de geração de XML NF-e e envio à SEFAZ.

Retorno ao usuário com:

Resumo da NF-e (cliente, itens, valor, situação SEFAZ).

Mensagem de sucesso ou erro.

Fora de escopo (nesta RF)

Emissão de NFC-e e NFS-e (podem ter RFs semelhantes).

Cancelamento de NF-e, carta de correção.

Regras detalhadas de DIFAL, partilha, regimes especiais e ZFM (tratados em templates/regra fiscal).

Manutenção de templates fiscais (coberta pela RF da Tela “Motor de Templates Fiscais – Admin”).

2.3. Atores

Usuário Final (Operacional/Comercial)
Usa o Copilot Fiscal para “pedir” a emissão da nota em linguagem comum.

Admin Fiscal / Contador
Configura templates fiscais e revisa resultados em casos de exceção (fora do arroz com feijão).

Sistema Megasim One
Conjunto de serviços (NLU, API de emissão, Motor de Templates, XML, integração SEFAZ).

2.4. Pré-condições

Usuário autenticado no Megasim One, com:

tenant_id associado ao estabelecimento.

Permissão de emitir NF-e.

Empresa emissora:

Cadastrada com CNPJ, IE, endereço, UF de origem, regime tributário, etc.

Certificado digital configurado.

Cliente destinatário:

Cadastrado ou passível de ser identificado a partir da frase (nome, CNPJ/CPF, cidade/UF).

Produtos:

Cadastrados com, no mínimo:

produto_id, descricao,

ncm_codigo,

origem_id (dom_origem_mercadoria),

tipo_item_fiscal_id,

unidade de medida, preços.

Templates fiscais:

fiscal_template e fiscal_template_regra devidamente configurados e ativos para:

regime tributário do tenant,

segmento,

UF origem/destino,

NCM,

tipo de operação.

2.5. Fluxo Principal – Emissão Conversacional NF-e
Etapa 1 – Entrada de frase

O usuário acessa o Copilot Fiscal no frontend.

Digita uma frase em linguagem natural, por exemplo:

"Emitir uma NF-e de venda de 3 notebooks Dell para o cliente Loja Tech RJ em Rio de Janeiro/RJ, total de R$ 9.000, pagamento em 3x no cartão."

O frontend envia a frase + contexto (usuário logado, tenant_id) para o backend.

Etapa 2 – Identificação de intenção e slots

O backend chama o Serviço de NLU:

Analisa a frase comparando com as tabelas:

fiscal_frase_intencao

fiscal_frase_padrao

fiscal_frase_padrao_slot

fiscal_frase_sinonimo_slot.

O serviço identifica:

Intenção: EMITIR_NFE.

Padrão de frase: NFE_VENDA_COMPLETA.

O serviço extrai os slots, por exemplo:

quantidade = 3

produto = "notebooks Dell"

cliente = "Loja Tech RJ"

cidade = "Rio de Janeiro"

uf_destino = "RJ"

valor_total = 9000.00

forma_pagamento = "3x no cartão".

Se algum slot obrigatório não puder ser identificado:

O sistema pergunta ao usuário usando o pergunta_fallback do slot (ex.: “Qual é o valor total da nota?”).

Etapa 3 – Normalização (cadastros)

A API de emissão:

Localiza o produto pelo nome informado (ex.: "notebooks Dell") no catálogo do tenant:

Obtém produto_id, ncm_codigo, origem_id, tipo_item_fiscal_id.

Localiza o cliente pela descrição "Loja Tech RJ":

Obtém cliente_id, CNPJ/CPF, IE, cidade, UF.

A API monta um DTO de emissão contendo:

tenant_id, tipo de documento (NF_E),

UF de origem (da empresa),

UF de destino (do cliente),

itens (produto_id, quantidade, valor),

dados do cliente,

valor total, forma de pagamento.

Etapa 4 – Chamada ao Motor de Templates Fiscais

A API chama o Motor de Templates Fiscais (ex.: PdvFiscalCalculationService), passando o DTO de emissão.

O motor:

Descobre o regime tributário do tenant (ex.: Simples Nacional).

Identifica a operação (venda interna/interestadual, CFOP e tipo de operação).

Usa os parâmetros:

regime_tributario_id,

segmento,

UF origem / UF destino,

ncm_codigo,

tipo_item_fiscal_id,

operação fiscal,

vigência atual.

O motor pesquisa em fiscal_template:

Templates que combinam regime, segmento, UFs, NCM, operação, tipo item, vigência ativa.

Seleciona o template mais específico e recente.

O motor pesquisa as regras em fiscal_template_regra para o template selecionado:

CFOP.

CST/CSOSN para ICMS.

CST PIS/COFINS.

Alíquotas ICMS, PIS, COFINS, IPI.

Regras de ST (quando aplicável).

Observações fiscais padronizadas.

O motor aplica:

Regra de alíquota interestadual (7% / 12% / 4%) conforme:

UF de origem e UF de destino,

origem_id (nacional x importado).

Demais regras por NCM/segmento/regime.

O motor calcula:

Bases de cálculo e valores para:

ICMS (próprio),

ICMS-ST (se aplicável),

PIS,

COFINS,

IPI,

demais campos relevantes.

O motor retorna à API:

CFOP, CST/CSOSN, CST PIS/COFINS,

alíquotas,

bases e valores de tributos,

demais informações necessárias para a NF-e.

Etapa 5 – Geração do XML e envio à SEFAZ

A API chama o NFeXmlBuilder, passando:

DTO de emissão (emitente, destinatário, itens),

Resultado dos cálculos do Motor de Templates.

O NFeXmlBuilder monta o XML da NF-e:

Seções: <ide>, <emit>, <dest>, <det>, <imposto>, <total>, <pag>, etc.

Preenche campos fiscais com o que veio do motor.

O XML é assinado digitalmente com o certificado do emitente.

A API envia o XML para a SEFAZ (autorização).

A SEFAZ responde com:

protocolo de autorização (quando autorizado),

ou código/mensagem de rejeição.

A API grava no banco de dados:

NF-e emitida (dados principais),

XML assinado,

protocolo de autorização ou rejeição,

logs de auditoria.

Etapa 6 – Resposta ao usuário

O backend retorna ao Copilot Fiscal um resumo da NF-e:

Cliente, itens, quantidade, valor total,

UF origem/destino,

Situação da SEFAZ (autorizada / rejeitada),

Protocolo e chave de acesso (quando autorizado).

O Copilot apresenta ao usuário uma mensagem, por exemplo:

"NF-e emitida com sucesso para Loja Tech RJ, valor R$ 9.000,00, 3 notebooks Dell, destino Rio de Janeiro/RJ. Protocolo 1234567890. Deseja enviar o DANFE por e-mail?"

2.6. Regras de Negócio

RN-01 – Intenção obrigatória
A frase do usuário deve ser mapeada para uma intenção válida (EMITIR_NFE). Caso contrário, o sistema deve pedir esclarecimento ou sugerir comandos suportados.

RN-02 – Slots obrigatórios
Os slots marcados como obrigatórios em fiscal_frase_padrao_slot devem ser preenchidos antes da emissão. Quando não vierem na frase, o sistema deve perguntar ao usuário.

RN-03 – Resolução de produto e cliente
O sistema deve conseguir resolver o produto e o cliente a partir da frase. Em caso de ambiguidades, deve solicitar confirmação (ex.: listar opções).

RN-04 – Seleção de template fiscal
A emissão só é permitida se for encontrado um fiscal_template ativo e vigente compatível com:

regime, segmento, UF origem/destino, NCM, operação, tipo item.

RN-05 – Regras interestaduais
Em operações interestaduais:

A alíquota ICMS interestadual padrão (7% / 12% / 4%) deve ser aplicada conforme grupos de UF e origem da mercadoria, salvo exceções definidas em templates/regras específicas.

RN-06 – Validação antes do envio
Antes de enviar à SEFAZ, o XML deve ser validado contra:

schema oficial da NF-e,

regras mínimas de consistência (CFOP compatível, CST/CSOSN, valores de totalização).

RN-07 – Persistência e auditoria
Toda emissão deve ser registrada com:

tenant_id, usuário solicitante,

data/hora,

dados essenciais da NF-e,

status e protocolo SEFAZ.

2.7. Requisitos Não Funcionais

RNF-01 – Desempenho
A resposta do Copilot Fiscal (incluindo cálculo fiscal e tentativa de envio à SEFAZ) deve ocorrer em tempo compatível com uso operacional (alvo: até 5–10 segundos na média, exceto atrasos de SEFAZ).

RNF-02 – Segurança

Comunicação com SEFAZ via HTTPS/TLS.

Certificados digitais armazenados de forma segura.

Logs contendo dados sensíveis devem ser tratados conforme LGPD.

RNF-03 – Observabilidade
Devem existir logs e métricas para:

volume de frases,

tentativas de emissão,

erros de NLU (intenção não reconhecida),

erros fiscais (template não encontrado) e

rejeições da SEFAZ.

2.8. Tratamento de Erros (visão do usuário)

Exemplos:

Intenção não reconhecida

"Não entendi o tipo de operação que você deseja. Você quer emitir uma NF-e de venda de produtos?"

Produto não encontrado

"Não encontrei o produto 'notebooks Dell' no seu cadastro. Você pode selecionar um dos produtos abaixo ou cadastrar um novo?"

Cliente não encontrado

"Não encontrei o cliente 'Loja Tech RJ'. Deseja usar um cliente existente ou cadastrar um novo?"

Template fiscal ausente

"Não há configuração fiscal (template) para essa combinação de regime, NCM e UF de destino. Encaminhe esta operação para o responsável fiscal configurar a regra."

Rejeição SEFAZ

"A SEFAZ rejeitou a NF-e com o erro XXX. Motivo: [mensagem da SEFAZ]. Deseja que eu tente corrigir ou abrir um chamado para o responsável fiscal?"



