```mermaid
flowchart TD
    %% Entrada
    U[Usuário<br/>Emitir NF-e de 3 notebooks Dell] --> CHAT[Copilot Fiscal]

    CHAT --> NLU[NLU + Catálogo de Produtos<br/>(busca por descrição)]

    %% Decisão principal
    NLU --> DEC{Encontrou produto<br/>no cadastro?}

    %% Caminho A - fora do escopo detalhado
    DEC -->|Sim, único e confiável| OK[Copilot sugere produto<br/>e segue emissão]

    %% Caminho B - Produto não cadastrado / não encontrado
    DEC -->|Não encontrado ou score baixo| PERG[Copilot informa que não encontrou<br/>e pergunta se usa produto existente<br/>ou cadastra novo]

    PERG --> ESC{Escolha do usuário}

    ESC -->|Usar produto existente| BUSCA[Busca guiada no catálogo<br/>(lista de produtos similares)]
    BUSCA --> ESC_EXISTE{Usuário escolhe item?}
    ESC_EXISTE -->|Sim| PROD_EXISTE[Produto selecionado<br/>(produto_id resolvido)]
    ESC_EXISTE -->|Nenhum serve| NOVO1[Ir para cadastro<br/>de novo produto]

    ESC -->|Cadastrar novo produto| NOVO2[Formulário de novo produto<br/>pré-preenchido a partir do chat]

    NOVO1 --> FORM[Cadastro de novo produto<br/>(categoria, NCM, origem, preço...)]
    NOVO2 --> FORM

    FORM --> PROD_NOVO[Produto criado<br/>(origem_cadastro = CHAT)]

    %% Saída comum
    PROD_EXISTE --> CONTINUA[Fluxo de emissão continua<br/>com produto resolvido]
    PROD_NOVO --> CONTINUA

