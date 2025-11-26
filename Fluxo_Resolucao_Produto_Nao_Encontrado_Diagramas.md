# Diagrama – Fluxo de Resolução de Produto Não Cadastrado (Conversacional)

```mermaid
flowchart TD
    %% Entrada
    U[Usuário\n"Emitir NF-e de 3 notebooks Dell"] --> CHAT[Copilot Fiscal]

    CHAT --> NLU[NLU + Catálogo de Produtos\n(busca por descrição)]

    %% Decisão principal
    NLU --> DEC{Encontrou produto<br/>no cadastro?}

    %% Caminho A - Produto encontrado (fora do escopo deste diagrama)
    DEC -->|Sim, único e confiável| OK[Copilot sugere produto\npara confirmação e segue emissão]

    %% Caminho B - Produto não cadastrado / não encontrado
    DEC -->|Não encontrado ou score baixo| PERG[Copilot: "Não encontrei o produto.<br/>Usar produto existente ou cadastrar novo?"]

    %% Escolha do usuário
    PERG --> ESC{Escolha do usuário}

    ESC -->|Usar produto existente| BUSCA[Busca guiada no catálogo\n(lista de produtos similares)]
    BUSCA --> ESC_EXISTE{Usuário escolhe item?}
    ESC_EXISTE -->|Sim| PROD_EXISTE[Produto selecionado\n(produto_id resolvido)]
    ESC_EXISTE -->|Nenhum serve| NOVO1[Ir para cadastro\nde novo produto]

    ESC -->|Cadastrar novo produto| NOVO2[Formulário de novo produto\npré-preenchido a partir do chat]

    %% Cadastro de novo produto (via chat)
    NOVO1 --> FORM[Cadastro de novo produto\n(categoria, NCM, origem, preço...)]
    NOVO2 --> FORM

    FORM --> PROD_NOVO[Produto criado com sucesso\n(origem_cadastro = 'CHAT')]

    %% Saída comum
    PROD_EXISTE --> CONTINUA[Fluxo de emissão continua\ncom produto resolvido]
    PROD_NOVO --> CONTINUA
