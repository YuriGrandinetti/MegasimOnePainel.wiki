
---

## 2) Arquivo só com a RF  
**`RF_Fluxo_Emissao_Conversacional_NFe.md`**

```markdown
# RF – Fluxo de Emissão Conversacional – NF-e

> Diagramas relacionados estão em:  
> [[Fluxo_Emissao_Conversacional_NFe_Diagramas]]

---

## 1. Objetivo

Permitir que o usuário final emita uma **NF-e de produtos** utilizando **linguagem natural**, por meio de um **Copilot Fiscal (chat)**, sem precisar conhecer CFOP, CST, CSOSN, alíquotas ou regras fiscais complexas.

O backend utiliza o **Motor de Templates Fiscais** para:

- interpretar a intenção da frase;
- extrair os parâmetros da venda (slots);
- resolver regras fiscais por regime/NCM/UF/segmento;
- montar e transmitir o XML da NF-e à SEFAZ.

---

## 2. Escopo

### 2.1. Incluso

- Emissão de **NF-e de produtos (modelo 55)** a partir de frases em linguagem natural.
- Suporte a operações:
  - Venda interna (mesmo estado).
  - Venda interestadual (dentro do cenário de 7% / 12% / 4% para importados).
- Integração com:
  - **Motor de Templates Fiscais** (fiscal_template, fiscal_template_regra).
  - **Catálogo de produtos e clientes** do tenant.
  - **Módulo de geração de XML NF-e** e envio à SEFAZ.
- Retorno ao usuário com:
  - Resumo da NF-e (cliente, itens, valor, situação SEFAZ).
  - Mensagem de sucesso ou erro.

### 2.2. Fora de escopo (nesta RF)

- Emissão de NFC-e e NFS-e (podem ter RFs semelhantes).
- Cancelamento de NF-e, carta de correção.
- Regras detalhadas de DIFAL, partilha, regimes especiais e ZFM (tratados em templates/regra fiscal).
- Manutenção de templates fiscais (coberta pela RF da Tela “Motor de Templates Fiscais – Admin”).

---

## 3. Atores

- **Usuário Final (Operacional/Comercial)**  
  Usa o Copilot Fiscal para “pedir” a emissão da nota em linguagem comum.

- **Admin Fiscal / Contador**  
  Configura templates fiscais e revisa resultados em casos de exceção (fora do arroz com feijão).

- **Sistema Megasim One**  
  Conjunto de serviços (NLU, API de emissão, Motor de Templates, XML, integração SEFAZ).

---

## 4. Pré-condições

- Usuário autenticado no Megasim One, com:
  - **tenant_id** associado ao estabelecimento.
  - Permissão de **emitir NF-e**.

- Empresa emissora:
  - Cadastrada com CNPJ, IE, endereço, **UF de origem**, regime tributário, etc.
  - Certificado digital configurado.

- Cliente destinatário:
  - Cadastrado ou passível de ser identificado a partir da frase (nome, CNPJ/CPF, cidade/UF).

- Produtos:
  - Cadastrados com, no mínimo:
    - `produto_id`, `descricao`,
    - `ncm_codigo`,
    - `origem_id` (dom_origem_mercadoria),
    - `tipo_item_fiscal_id`,
    - unidade de medida, preços.

- Templates fiscais:
  - `fiscal_template` e `fiscal_template_regra` devidamente configurados e ativos para:
    - regime tributário do tenant,
    - segmento,
    - UF origem/destino,
    - NCM,
    - tipo de operação.

---

## 5. Fluxo Principal – Emissão Conversacional NF-e

### 5.1. Etapa 1 – Entrada de frase

1. O usuário acessa o **Copilot Fiscal** no frontend.
2. Digita uma frase em linguagem natural, por exemplo:

   > "Emitir uma NF-e de venda de 3 notebooks Dell para o cliente Loja Tech RJ em Rio de Janeiro/RJ, total de R$ 9.000, pagamento em 3x no cartão."

3. O frontend envia a frase + contexto (usuário logado, tenant_id) para o backend.

---

### 5.2. Etapa 2 – Identificação de intenção e slots

4. O backend chama o **Serviço de NLU**:
   - Analisa a frase comparando com as tabelas:
     - `fiscal_frase_intencao`
     - `fiscal_frase_padrao`
     - `fiscal_frase_padrao_slot`
     - `fiscal_frase_sinonimo_slot`.
5. O serviço identifica:
   - Intenção: `EMITIR_NFE`.
   - Padrão de frase: `NFE_VENDA_COMPLETA`.
6. O serviço extrai os **slots**, por exemplo:
   - `quantidade` = 3
   - `produto` = "notebooks Dell"
   - `cliente` = "Loja Tech RJ"
   - `cidade` = "Rio de Janeiro"
   - `uf_destino` = "RJ"
   - `valor_total` = 9000.00
   - `forma_pagamento` = "3x no cartão".

7. Se algum slot obrigatório não puder ser identificado:
   - O sistema pergunta ao usuário usando o `pergunta_fallback` do slot (ex.: “Qual é o valor total da nota?”).

---

### 5.3. Etapa 3 – Normalização (cadastros)

8. A API de emissão:
   - Localiza o **produto** pelo nome informado (ex.: "notebooks Dell") no catálogo do tenant:
     - Obtém `produto_id`, `ncm_codigo`, `origem_id`, `tipo_item_fiscal
