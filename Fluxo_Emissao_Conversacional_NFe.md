# Fluxo de Emissão Conversacional – NF-e (Diagramas)

Esta página concentra apenas os **diagramas** do fluxo de emissão conversacional de NF-e no Megasim One.

> Detalhes funcionais completos estão em:  
> [[RF_Fluxo_Emissao_Conversacional_NFe]]

---

## Diagrama de Sequência – Emissão Conversacional NF-e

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
