```mermaid
flowchart TD
    %% Entrada
    U["Usuario - Emitir NF-e de 3 notebooks Dell"] --> CHAT["Copilot Fiscal"]

    CHAT --> NLU["NLU + Catalogo de Produtos (busca por descricao)"]

    %% Decisao principal
    NLU --> DEC{"Produto encontrado no cadastro?"}

    %% Caminho A - fora do escopo detalhado
    DEC -->|Sim, unico e confiavel| OK["Copilot sugere produto e segue emissao"]

    %% Caminho B - Produto nao cadastrado / nao encontrado
    DEC -->|Nao encontrado ou score baixo| PERG["Copilot informa que nao encontrou e pergunta se usa produto existente ou cadastra novo"]

    PERG --> ESC{"Escolha do usuario"}

    ESC -->|Usar produto existente| BUSCA["Busca guiada no catalogo (lista de produtos similares)"]
    BUSCA --> ESC_EXISTE{"Usuario escolhe item?"}
    ESC_EXISTE -->|Sim| PROD_EXISTE["Produto selecionado (produto_id resolvido)"]
    ESC_EXISTE -->|Nenhum serve| NOVO1["Ir para cadastro de novo produto"]

    ESC -->|Cadastrar novo produto| NOVO2["Formulario de novo produto a partir do chat"]

    NOVO1 --> FORM["Cadastro de novo produto (categoria, NCM, origem, preco)"]
    NOVO2 --> FORM

    FORM --> PROD_NOVO["Produto criado (origem_cadastro = CHAT)"]

    %% Saida comum
    PROD_EXISTE --> CONTINUA["Fluxo de emissao continua com produto resolvido"]
    PROD_NOVO --> CONTINUA
