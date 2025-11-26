# RF – Fluxo de Resolução de Produto Não Encontrado (Conversacional)

## 1. Objetivo

Garantir que, durante a emissão conversacional de documentos fiscais (NF-e / NFC-e / etc.), o sistema trate de forma inteligente os casos em que o **produto citado na frase do usuário não é encontrado** no cadastro, evitando erros fiscais e reduzindo atrito na experiência do Copilot Fiscal.

Este fluxo cobre:

- Quando o produto **é encontrado** e precisa apenas de confirmação.
- Quando o produto **não é encontrado** ou é **ambíguo**, e o usuário deve:
  - escolher um produto existente, ou
  - cadastrar um novo produto a partir do contexto do chat.

---

## 2. Visão geral do fluxo (Mermaid)

```mermaid
flowchart TD
    U[Usuário digita frase<br/>Ex.: '3 notebooks Dell'] --> CHAT[Copilot Fiscal]
    CHAT --> NLU[NLU + Catálogo de Produtos]

    NLU --> DEC{Produto encontrado<br/>de forma única?}

    DEC -->|Sim| OK[Copilot sugere o produto<br/>e segue com a emissão]
    DEC -->|Não| PERG[Copilot informa que não encontrou<br/>ou encontrou vários produtos]

    PERG --> ESC{Escolha do usuário}
    ESC -->|Usar produto existente| LISTA[Listar produtos similares<br/>para seleção]
    ESC -->|Cadastrar novo produto| FORM[Formulário de novo produto<br/>pré-preenchido a partir do chat]


3. Atores

Usuário Operacional
Pessoa que está emitindo o documento fiscal via Copilot Fiscal.

Copilot Fiscal (Chat)
Interface conversacional que media a interação.

NLU + Catálogo de Produtos
Serviço interno que:

interpreta o texto,

tenta casar o produto falado com produtos cadastrados.

Admin / Responsável pelo Cadastro de Produtos
(indiretamente impactado; pode revisar cadastros gerados a partir do chat).

4. Pré-condições

Tenant já configurado (empresa/estabelecimento com parâmetros fiscais mínimos).

Catálogo de produtos pode estar:

vazio,

parcialmente preenchido,

ou com itens semelhantes ao produto citado.

Copilot Fiscal já está em fluxo de emissão conversacional (ex.: NF-e).

5. Fluxo principal – Início da busca de produto

Usuário digita uma frase contendo o produto, por exemplo:

“Emitir uma NF-e de 3 notebooks Dell para o cliente Loja Tech RJ…”

O Copilot envia a frase para o NLU + Catálogo com contexto:

tenant_id

idioma, UF, etc.

O NLU extrai, no mínimo:

produto_descricao_livre (ex.: "notebooks Dell"),

quantidade,

unidade se houver (ex.: “unidades”).

O serviço de catálogo tenta casar a descrição com produtos existentes:

normaliza texto,

aplica busca por similaridade, aliases, sinônimos,

retorna uma lista de candidatos.

O fluxo se divide em três grandes casos:

Caso A – Produto encontrado de forma única

Caso B – Produto não encontrado

Caso C – Produto ambíguo (mais de um candidato relevante)

6. Caso A – Produto encontrado de forma única
6.1. Descrição

O NLU/Catálogo encontra um único produto com alta confiança para a descrição.

6.2. Passos

NLU retorna ao Copilot algo como:

produto_id = 123

nome_produto = "Notebook Dell Inspiron 15"

confiança_busca >= limiar (ex.: 0,85)

Copilot responde ao usuário:

“Encontrei o produto ‘Notebook Dell Inspiron 15’ no seu cadastro.
Posso usar esse produto para a nota?”

Usuário responde:

“Sim”, “Ok”, “Pode usar”, etc. → confirmação.

Ou “Não” / “Outro produto” → cai para o Caso C – Produto ambíguo / escolher outro.

Em caso de confirmação:

o fluxo de emissão continua normalmente,

usando produto_id e dados fiscais já configurados do cadastro.

7. Caso B – Produto não encontrado
7.1. Detecção

O NLU/Catálogo não encontra nenhum produto com confiança mínima.

Ou encontra apenas itens com pontuação muito baixa.

7.2. Mensagem padrão

Copilot informa:

“Não encontrei o produto ‘notebooks Dell’ no seu cadastro.
Você prefere escolher um produto existente ou cadastrar um novo produto a partir desta descrição?”

7.3. Opção 1 – Usar produto existente (pesquisa manual guiada)

Usuário responde algo como:

“Usar produto existente”,

“Quero escolher da lista”, etc.

Copilot executa uma busca mais ampla no catálogo (por exemplo, só por “notebook”) e retorna uma lista paginada:

Notebook Dell Genérico

Notebook Empresarial 14"

Notebook Gamer XYZ

…

Copilot exibe:

“Encontrei alguns produtos que podem corresponder.
Por favor, escolha um da lista ou diga ‘nenhum destes’.”

Usuário escolhe:

via número da opção (“1”, “2”…),

ou digitando o nome.

Escolhido o produto:

o fluxo retorna ao fluxo de emissão com o produto_id selecionado.

Se o usuário disser “nenhum destes”:

o Copilot oferece novamente cadastrar novo produto.

7.4. Opção 2 – Cadastrar novo produto a partir do chat

Usuário opta explicitamente por cadastrar novo produto:

“Cadastrar novo produto”,

“Criar produto a partir desse notebook”, etc.

O sistema abre (ou simula no chat) a tela de “Novo produto a partir do chat” com campos sugeridos:

Descrição: preenchida a partir do texto (ex.: "Notebook Dell")

Categoria / Segmento: sugerida pelo NLU (ex.: “Informática – Notebooks”)

NCM sugerido: ex.: 84713012

Origem da mercadoria: 0 – Nacional (se o usuário não indicar importado)

Unidade padrão: UN

Preço de venda padrão: opcional ou perguntado ao usuário.

Copilot guia o usuário:

“Vamos cadastrar o produto ‘Notebook Dell’.
Confirme ou ajuste os dados abaixo e me diga quando estiver pronto.”

Após o usuário confirmar o cadastro:

o produto_id é gerado,

o fluxo de emissão volta para a nota em andamento,

o Copilot informa:

“Produto cadastrado com sucesso. Vou usar esse produto na NF-e.”

8. Caso C – Produto ambíguo (mais de um candidato forte)
8.1. Detecção

O NLU/Catálogo encontra vários produtos com pontuação de confiança alta (ex.: dois modelos de notebook muito semelhantes).

8.2. Tratamento

Copilot apresenta lista curta de produtos:

“Encontrei mais de um produto que pode ser o ‘notebook Dell’.
Qual deles você deseja usar?”

Usuário escolhe um item:

se escolher → segue emissão com o produto escolhido.

se nenhum for adequado → usuário pode:

pedir para ver mais opções,

ou optar pelo cadastro de novo produto (volta para Caso B – Opção 2).

9. Regras de Negócio

RN-PROD-01 – Confiança mínima de matching

Se a confiança da busca do produto for abaixo do limiar configurado (ex.: 0,75), o sistema deve considerar o produto não encontrado.

RN-PROD-02 – Confirmação explícita do produto

Mesmo quando há um único candidato, o Copilot deve pedir confirmação antes de vincular o produto à nota, para evitar erros de item.

RN-PROD-03 – Cadastro rápido, mas seguro

Produtos criados via chat devem:

ser marcados internamente como origem_cadastro = 'CHAT';

poder ser revisados posteriormente por um Admin.

RN-PROD-04 – Reuso do contexto

O cadastro de produto a partir do chat deve reaproveitar ao máximo:

a descrição livre,

a categoria/segmento,

o NCM sugerido,

a unidade,

e, quando fizer sentido, preço padrão.

10. Pontos de integração

Catálogo de Produtos

Serviço de busca por similaridade e normalização de descrições.

Motor de Templates Fiscais

Após a resolução do produto, usa:

produto_id,

ncm,

tipo_item_fiscal,

origem_mercadoria,

para determinar CFOP, CSOSN/CST, alíquotas etc.

Módulo de Cadastro de Produtos

Recebe as requisições de “novo produto via chat” e aplica regras de validação.