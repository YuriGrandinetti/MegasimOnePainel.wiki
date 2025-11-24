## 1. Diagrama de Sequência (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant Chat as Copilot Fiscal<br/>(Frontend Chat)
    participant NLU as Serviço NLU<br/>(Intenção + Slots)
    participant API as API Emissão Fiscal<br/>(Backend)
    participant Catalogo as Catálogo<br/>Produtos/Clientes
    participant Motor as Motor de Templates<br/>(PdvFiscalCalculationService)
    participant XmlBuilder as NFeXmlBuilder
    participant Sefaz as SEFAZ

    U->>Chat: "Emitir uma NF-e de 3 notebooks Dell\npara o cliente Loja Tech RJ..."
    Chat->>NLU: Analisar texto + contexto (tenant, UF, regime, usuário)
    NLU->>NLU: Identificar intenção (EMITIR_NFE)\n+ extrair slots (produto, cliente, valor, etc.)
    NLU-->>Chat: Intenção + slots

    Chat->>API: Solicitar emissão NF-e (dtoEmissao + slots)
    API->>Catalogo: Resolver cliente/produto a partir dos slots
    Catalogo-->>API: IDs e dados fiscais

    API->>Motor: Calcular impostos (regime, NCM, UFs, operação)
    Motor-->>API: CFOP, CSOSN/CST, alíquotas

    API->>XmlBuilder: Montar XML NF-e (dados + tributos)
    XmlBuilder-->>API: XML assinado

    API->>Sefaz: Enviar NF-e
    Sefaz-->>API: Autorização / Rejeição

    API-->>Chat: Resultado da emissão + link DANFE
    Chat-->>U: "NF-e autorizada" (ou mensagem de erro)
