# RF – Fluxo de Resolução de Produto Não Encontrado (Conversacional)

## 1. Objetivo

Garantir que, durante a emissão conversacional de documentos fiscais (NF-e / NFC-e / etc.), o sistema trate de forma inteligente os casos em que o **produto citado na frase do usuário não é encontrado** no cadastro, evitando erros fiscais e reduzindo atrito na experiência do Copilot Fiscal.

Este fluxo cobre:

- Quando o produto **é encontrado** e precisa apenas de confirmação.
- Quando o produto **não é encontrado** ou é **ambíguo**, e o usuário deve:
  - escolher um produto existente, ou
  - cadastrar um novo produto a partir do contexto do chat.

---

## 2. Atores

- **Usuário Operacional**  
  Pessoa que está emitindo o documento fiscal via Copilot Fiscal.

- **Copilot Fiscal (Chat)**  
  Interface conversacional que media a interação com o usuário.

- **Serviço NLU + Catálogo de Produtos**  
  Serviço interno que:
  - interpreta o texto (intenção + slots),
  - tenta casar o produto falado com produtos cadastrados.

- **Admin / Responsável pelo Cadastro de Produtos**  
  Usuário que poderá revisar e ajustar produtos criados a partir do chat.

---

## 3. Pré-condições

- Tenant já configurado (empresa/estabelecimento com parâmetros fiscais mínimos).
- Catálogo de produtos pode estar:
  - vazio,
  - parcialmente preenchido,
  - ou com itens semelhantes ao produto citado.
- Copilot Fiscal já está em fluxo de **emissão conversacional** (ex.: NF-e) com intenção de emissão identificada.

---

## 4. Fluxo principal – Detectar e resolver produto

### 4.1. Entrada da frase

1. Usuário digita uma frase contendo o produto, por exemplo:

   > “Emitir uma NF-e de **3 notebooks Dell** para o cliente Loja Tech RJ…”

2. O Copilot envia a frase para o **Serviço NLU + Catálogo**, junto com o contexto:
   - `tenant_id`
   - idioma
   - UF de origem/destino (se já conhecido)
   - usuário logado.

3. O NLU extrai, no mínimo, os seguintes **slots**:
   - `produto_descricao_livre` (ex.: `"notebooks Dell"`)
   - `quantidade` (ex.: `3`)
   - `unidade` (ex.: `UN`, se informado ou inferido).

### 4.2. Tentativa de matching com o catálogo

4. O Serviço de Catálogo:
   - normaliza o texto (`notebooks dell`),
   - aplica busca por similaridade, aliases e sinônimos,
   - consulta o catálogo de produtos do tenant.

5. O Serviço retorna para o Copilot:
   - uma lista de candidatos (0, 1 ou N produtos),
   - pontuação de confiança para cada um (`score`),
   - indicação se há um **único match confiável**.

6. A partir daí o fluxo se divide em três casos:

   - **Caso A – Produto encontrado de forma única**  
   - **Caso B – Produto não encontrado**  
   - **Caso C – Produto ambíguo (mais de um candidato forte)**  

---

## 5. Caso A – Produto encontrado de forma única

### 5.1. Critério

- Apenas **um produto** é retornado com `score >= limiar_confiança` (ex.: 0,85).

### 5.2. Passos

1. NLU/ Catálogo retorna algo como:
   - `produto_id = 123`
   - `nome_produto = "Notebook Dell Inspiron 15"`
   - `score = 0.91`.

2. Copilot responde ao usuário:

   > “Encontrei o produto **‘Notebook Dell Inspiron 15’** no seu cadastro.  
   > Posso usar esse produto para a nota?”

3. Usuário responde:
   - “Sim”, “Ok”, “Pode usar”, etc. → **Confirmação**.
   - “Não”, “Outro produto”, etc. → fluxo vai para **Caso C – Produto ambíguo / escolha manual**.

4. Em caso de confirmação:
   - o Copilot armazena o `produto_id` na estrutura da emissão,
   - o fluxo de emissão continua normalmente (cálculo fiscal, XML, etc.),
   - o usuário não percebe nenhuma “quebra” no chat.

---

## 6. Caso B – Produto não encontrado

### 6.1. Critério

- Nenhum produto do catálogo atinge a confiança mínima (`score < limiar_minimo`)  
  **ou**
- O catálogo do tenant não tem produtos cadastrados relevantes para a busca.

### 6.2. Mensagem inicial

Copilot informa:

> “Não encontrei o produto **‘notebooks Dell’** no seu cadastro.  
> Você prefere **escolher um produto existente** ou **cadastrar um novo produto** a partir desta descrição?”

### 6.3. Opção 1 – Usar produto existente (pesquisa guiada)

1. Usuário responde algo como:
   - “Usar produto existente”,
   - “Quero escolher da lista”,
   - “Mostrar produtos cadastrados”.

2. Copilot realiza nova consulta ao catálogo:
   - filtro genérico (ex.: “notebook”, categoria “Informática/Notebooks”),
   - paginação simples.

3. Copilot apresenta uma lista resumida, por exemplo:

   - (1) Notebook Dell Genérico – NCM 84713012  
   - (2) Notebook Empresarial 14" – NCM 84713012  
   - (3) Notebook Gamer XYZ – NCM 84713012  

   E pergunta:

   > “Encontrei alguns produtos parecidos.  
   > Qual deles deseja usar? Diga o número ou o nome, ou ‘nenhum destes’.”

4. Usuário:
   - escolhe uma opção → `produto_id` escolhido é associado à emissão;
   - responde “nenhum destes” → Copilot volta a oferecer **cadastrar novo produto** (Opção 2).

5. Após a escolha, o fluxo volta para o **fluxo de emissão** já com o produto resolvido.

### 6.4. Opção 2 – Cadastrar novo produto a partir do chat

1. Usuário opta explicitamente por cadastrar um novo produto:
   - “Cadastrar novo produto”,
   - “Criar produto a partir deste notebook”.

2. O sistema abre (conceitualmente/UX) a tela de **“Novo produto a partir do chat”**, com campos sugeridos:

   - **Descrição**: `"Notebook Dell"` (extraída da frase)
   - **Categoria / Segmento**: sugerida pelo NLU (ex.: “Informática – Notebooks”)
   - **NCM sugerido**: ex.: `84713012`
   - **Origem da mercadoria**: valor padrão (ex.: `0 – Nacional`) se o usuário não informar o contrário
   - **Unidade padrão**: `UN`
   - **Preço de venda padrão**: pode ser perguntado no próprio chat, ex.:  
     > “Qual o preço de venda padrão deste produto?”

3. Copilot orienta:

   > “Vou cadastrar o produto **‘Notebook Dell’**.  
   > Confirme ou ajuste os dados sugeridos (categoria, NCM, origem, preço etc.).”

4. Após a confirmação:
   - o back-end cria o registro do produto,
   - marca que foi criado via chat (`origem_cadastro = 'CHAT'`),
   - retorna `produto_id` para o Copilot.

5. Copilot informa:

   > “Produto cadastrado com sucesso. Vou usar esse produto na NF-e em andamento.”

6. Fluxo de emissão continua com o novo produto.

---

## 7. Caso C – Produto ambíguo (mais de um candidato forte)

### 7.1. Critério

- O NLU/Catálogo encontra **dois ou mais produtos** com `score >= limiar_confiança`
  (não é seguro escolher automaticamente).

### 7.2. Mensagem inicial

Copilot informa:

> “Encontrei mais de um produto que pode ser o **‘notebook Dell’**.  
> Qual deles você deseja usar?”

### 7.3. Apresentação de opções

1. Copilot lista os candidatos em forma de menu:

   - (1) Notebook Dell Inspiron 15 – código interno P00123  
   - (2) Notebook Dell Vostro 14 – código interno P00124  

2. Usuário escolhe:

   - “1”, “2”, ou nome parcial.

3. Se o usuário responder “nenhum destes”:
   - o sistema oferece:
     - exibir mais resultados (se houver), **ou**
     - ir para o **cadastro de novo produto** (Caso B – Opção 2).

4. Ao escolher um produto, o fluxo segue como no **Caso A – confirmado pelo usuário**.

---

## 8. Regras de Negócio

- **RN-PROD-01 – Confiança mínima de matching**
  - Se a confiança da busca (`score`) for **abaixo do limiar configurado** (ex.: 0,75), o sistema deve tratar como **produto não encontrado** (Caso B).

- **RN-PROD-02 – Confirmação explícita**
  - Mesmo com **produto único encontrado**, o Copilot deve pedir confirmação ao usuário antes de vincular o produto à nota.

- **RN-PROD-03 – Cadastro via chat marcado para revisão**
  - Produtos criados a partir do chat devem:
    - receber um campo de origem (ex.: `origem_cadastro = 'CHAT'`);
    - poder ser filtrados em relatórios para revisão posterior pelo Admin.

- **RN-PROD-04 – Reaproveitamento de contexto**
  - O cadastro de novo produto deve usar, sempre que possível:
    - descrição livre,
    - categoria/segmento inferido,
    - NCM sugerido,
    - unidade,
    - origem da mercadoria (assumindo nacional exceto se descrito como importado).

- **RN-PROD-05 – Experiência contínua**
  - O usuário não deve perder o contexto da emissão:  
    após resolver o produto (seja escolhendo um existente ou cadastrando novo), o fluxo volta automaticamente para a NF em andamento.

---

## 9. Integrações envolvidas

- **Serviço NLU + Catálogo de Produtos**
  - Endpoint interno que:
    - recebe texto + contexto,
    - retorna lista de candidatos (produto_id, nome, NCM, score).

- **Módulo de Cadastro de Produtos**
  - Exposto ao Copilot via API para:
    - criar novos produtos com base nos dados extraídos do chat,
    - validar campos obrigatórios (NCM, unidade, origem).

- **Motor de Templates Fiscais**
  - Consumirá:
    - `produto_id`,
    - `ncm`,
    - `tipo_item_fiscal`,
    - `origem_mercadoria`,
  - para determinar CFOP, CSOSN/CST e alíquotas.

---

## 10. Pós-condições

- Em todos os caminhos (A/B/C), ao final da resolução:
  - o Copilot tem **um produto válido** (`produto_id`) para a operação;
  - a emissão segue para cálculo fiscal e montagem do XML;
  - se um novo produto foi criado, ele já está disponível no catálogo do tenant para futuras emissões.
