# RF – Fluxo de Emissão Conversacional – NF-e

## 1. Diagrama de Sequência (PlantUML)

```plantuml
@startuml
title Fluxo de Emissão Conversacional – NF-e (Megasim One)

actor Usuario as U
participant "Copilot Fiscal\n(Frontend Chat)" as Chat
participant "Serviço NLU\n(Intenção + Slots)" as NLU
participant "API Emissão Fiscal\n(Backend)" as API
participant "Catálogo\nProdutos/Clientes" as Catalogo
participant "Motor de Templates\n(PdvFiscalCalculationService)" as Motor
participant "Repositório\nTemplates Fiscais" as RepoTemplates
participant "NFeXmlBuilder" as XmlBuilder
participant "SEFAZ" as Sefaz
database "DB Megasim\n(NF-e, Logs, Auditoria)" as DB

== Entrada da frase pelo usuário ==

U -> Chat: "Emitir uma NF-e de venda de 3 notebooks Dell\npara o cliente Loja Tech RJ em Rio de Janeiro/RJ,\n total de R$ 9.000, pagamento em 3x no cartão."
activate Chat

Chat -> NLU: Analisar texto + contexto (tenant_id, UF origem,\nregime, usuário logado)
activate NLU

NLU -> NLU: Identificar intenção\n(EMITIR_NFE)
NLU -> NLU: Comparar com padrões em\nfiscal_frase_intencao / fiscal_frase_padrao
NLU -> NLU: Extrair slots conforme\nfiscal_frase_padrao_slot

NLU --> Chat: Intenção + Slots extraídos\n(intencao=EMITIR_NFE,\n slots: quantidade, produto,\n cliente, cidade, uf_destino,\n valor_total, forma_pagamento)
deactivate NLU

Chat -> API: Requisição de emissão NF-e\n(dtoEmissao + slots + tenant_id)
deactivate Chat
activate API

== Resolução de cadastros (produto/cliente) ==

API -> Catalogo: Buscar produto por descrição\n("notebooks Dell") + tenant_id
activate Catalogo
Catalogo --> API: produto_id, ncm, origem_mercadoria,\n tipo_item_fiscal, etc.
deactivate Catalogo

API -> Catalogo: Buscar cliente por nome\n("Loja Tech RJ") + tenant_id
activate Catalogo
Catalogo --> API: cliente_id, CNPJ, IE,\n cidade, UF_destino
deactivate Catalogo

API -> API: Montar DTO de emissão\n(itens, cliente, UF origem/destino,\n valor, forma_pagamento, regime)

== Chamada ao Motor de Templates ==

API -> Motor: CalcularTributos(dtoEmissao)
activate Motor

Motor -> RepoTemplates: Selecionar fiscal_template\npor tenant_id, regime, segmento,\n UF_origem, UF_destino,\n NCM, operação, tipo_item,\n vigência, ativo
activate RepoTemplates
RepoTemplates --> Motor: Template selecionado\n(template_id, versão, cabeçalho)
deactivate RepoTemplates

Motor -> RepoTemplates: Buscar fiscal_template_regra\npor template_id (CFOP, CSOSN/CST,\n PIS/COFINS, ICMS, ST, etc.)
activate RepoTemplates
RepoTemplates --> Motor: Regras fiscais do template
deactivate RepoTemplates

Motor -> Motor: Aplicar regras 7%/12%/4%\n(interestadual) + origem_mercadoria\n+ regime (Simples, Presumido, Real)
Motor -> Motor: Calcular bases e valores\nICMS, PIS, COFINS, IPI, ST (se houver)

Motor --> API: Resultado do cálculo\n(itens com CFOP, CST/CSOSN,\n alíquotas, bases, valores)
deactivate Motor

== Geração do XML da NF-e ==

API -> XmlBuilder: Build(dtoEmissao, tributosCalculados)
activate XmlBuilder
XmlBuilder -> XmlBuilder: Montar tags IDE, EMIT, DEST,\n DET/IMPOSTO, TOTAL, PAG, etc.
XmlBuilder --> API: XML NF-e assinado
deactivate XmlBuilder

== Envio à SEFAZ ==

API -> Sefaz: Enviar XML NF-e (Autorização)
activate Sefaz
Sefaz --> API: Retorno (autorizada / rejeitada,\n protocolo, mensagens)
deactivate Sefaz

== Persistência e resposta ao usuário ==

API -> DB: Gravar NF-e, protocolo,\n XML, auditoria, logs
activate DB
DB --> API: OK
deactivate DB

API --> Chat: Resumo da NF-e\n(cliente, itens, valor, status SEFAZ)
deactivate API

Chat -> U: "NF-e emitida com sucesso.\nProtocolo XYZ...\nDeseja enviar o PDF por e-mail?"

@enduml
