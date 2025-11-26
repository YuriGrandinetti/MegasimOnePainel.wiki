# Diagrama – Fluxo de Resolucao de Cliente Nao Cadastrado (Conversacional)

```mermaid
flowchart TD
    %% Entrada
    U["Usuario - Emitir NFe para cliente Loja Tech RJ"] --> CHAT["Copilot Fiscal"]

    CHAT --> NLU["NLU + Catalogo de Clientes (busca por nome/cidade/UF)"]

    %% Decisao principal
    NLU --> DEC{"Cliente encontrado no cadastro?"}

    %% Caminho A - fora do escopo detalhado
    DEC -->|Sim, unico e confiavel| OK["Copilot sugere cliente e segue emissao"]

    %% Caminho B - Cliente nao cadastrado / nao encontrado
    DEC -->|Nao encontrado ou score baixo| PERG["Copilot informa que nao encontrou e pergunta se usa cliente existente ou cadastra novo"]

    PERG --> ESC{"Escolha do usuario"}

    ESC -->|Usar cliente existente| BUSCA["Busca guiada no cadastro (lista de clientes similares)"]
    BUSCA --> ESC_EXISTE{"Usuario escolhe item?"}
    ESC_EXISTE -->|Sim| CLI_EXISTE["Cliente selecionado (cliente_id resolvido)"]
    ESC_EXISTE -->|Nenhum serve| NOVO1["Ir para cadastro de novo cliente"]

    ESC -->|Cadastrar novo cliente| NOVO2["Formulario de novo cliente a partir do chat"]

    NOVO1 --> FORM["Cadastro de novo cliente (dados basicos, documento, endereco)"]
    NOVO2 --> FORM

    FORM --> CLI_NOVO["Cliente criado (origem_cadastro = CHAT)"]

    %% Saida comum
    CLI_EXISTE --> CONTINUA["Fluxo de emissao continua com cliente resolvido"]
    CLI_NOVO --> CONTINUA
