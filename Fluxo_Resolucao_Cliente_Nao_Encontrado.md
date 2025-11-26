# RF – Fluxo de Resolução de Cliente Não Encontrado (Conversacional)

## 1. Objetivo

Garantir que, durante a emissão conversacional de documentos fiscais (NF-e / NFS-e / etc.), o sistema trate de forma inteligente os casos em que o **cliente citado na frase do usuário não é encontrado** no cadastro, evitando erros de faturamento e dados fiscais inconsistentes.

Este fluxo cobre:

- Quando o cliente **é encontrado** e precisa apenas de confirmação.
- Quando o cliente **não é encontrado**, e o usuário deve:
  - escolher um cliente existente semelhante, ou
  - cadastrar um novo cliente rapidamente a partir do contexto do chat.

---

## 2. Atores

- **Usuário Operacional**  
  Pessoa que está emitindo o documento fiscal via Copilot Fiscal.

- **Copilot Fiscal (Chat)**  
  Interface conversacional que media a interação com o usuário.

- **Serviço NLU + Catálogo de Clientes**  
  Serviço interno que:
  - interpreta a frase,
  - tenta casar o cliente citado (nome/razão social, cidade, UF, CNPJ/CPF) com clientes já cadastrados.

- **Admin / Responsável pelo Cadastro de Clientes**  
  Usuário que poderá revisar e ajustar cadastros criados a partir do chat.

---

## 3. Pré-condições

- Tenant já configurado (empresa/estabelecimento com parâmetros fiscais mínimos).
- Cadastro de clientes pode estar:
  - vazio (para tenants novos),
  - parcialmente preenchido,
  - ou com cadastros semelhantes ao cliente citado.
- Copilot Fiscal já está em fluxo de **emissão conversacional** com intenção de emissão identificada.

---

## 4. Fluxo principal – Detectar e resolver cliente

### 4.1. Entrada da frase

1. Usuário digita uma frase contendo o cliente, por exemplo:

   > “Emitir uma NF-e de 3 notebooks Dell para o cliente **Loja Tech RJ em Rio de Janeiro/RJ**, total de R$ 9.000…”

2. O Copilot envia a frase para o **Serviço NLU + Catálogo de Clientes**, junto com o contexto:
   - `tenant_id`
   - tipo de documento (NF-e, NFS-e, etc.)
   - UF do emitente (origem).

3. O NLU extrai, no mínimo, os seguintes **slots** de cliente:
   - `cliente_nome_livre` (ex.: `"Loja Tech RJ"`)
   - `cidade_destino` (ex.: `"Rio de Janeiro"`)
   - `uf_destino` (ex.: `"RJ"`)
   - quando possível, `documento` (CNPJ/CPF) se o usuário já mencionar.

### 4.2. Tentativa de matching com o cadastro de clientes

4. O Serviço de Clientes:
   - normaliza o nome (ex.: “loja tech rj”),
   - aplica busca por similaridade e aliases,
   - considera filtros por UF/cidade quando fizer sentido,
   - consulta a base de clientes do tenant.

5. O Serviço retorna para o Copilot:
   - uma lista de clientes candidatos (0, 1 ou N),
   - pontuação de confiança (`score`) para cada,
   - indicação se há um **único match confiável**.

6. O fluxo se divide em três casos:

   - **Caso A – Cliente encontrado de forma única**  
   - **Caso B – Cliente não encontrado**  
   - **Caso C – Cliente ambíguo (mais de um candidato forte)**  

---

## 5. Caso A – Cliente encontrado de forma única

### 5.1. Critério

- Apenas **um cliente** é retornado com `score >= limiar_confiança` (ex.: 0,85).

### 5.2. Passos

1. NLU/Catálogo retorna algo como:
   - `cliente_id = 456`
   - `razao_social = "Loja Tech RJ Comércio de Informática Ltda"`
   - `cidade = "Rio de Janeiro"`
   - `uf = "RJ"`
   - `score = 0.92`.

2. Copilot responde ao usuário:

   > “Encontrei o cliente **‘Loja Tech RJ Comércio de Informática Ltda – Rio de Janeiro/RJ’** no seu cadastro.  
   > Posso usar esse cliente para a nota?”

3. Usuário responde:
   - “Sim”, “Ok”, “Pode usar”, etc. → **Confirmação**.
   - “Não”, “Outro cliente”, etc. → fluxo vai para **Caso C – Cliente ambíguo / escolha manual**.

4. Em caso de confirmação:
   - o Copilot associa o `cliente_id` à emissão,
   - o fluxo segue para cálculo fiscal e montagem do XML.

---

## 6. Caso B – Cliente não encontrado

### 6.1. Critério

- Nenhum cliente do cadastro atinge a confiança mínima (`score < limiar_minimo`)  
  **ou**
- A base de clientes do tenant está vazia/restrita para a busca.

### 6.2. Mensagem inicial

Copilot informa:

> “Não encontrei o cliente **‘Loja Tech RJ’** no seu cadastro.  
> Você prefere **usar um cliente existente** ou **cadastrar um novo cliente** a partir desta descrição?”

### 6.3. Opção 1 – Usar cliente existente (pesquisa guiada)

1. Usuário responde algo como:
   - “Usar cliente existente”,
   - “Quero escolher da lista”, etc.

2. Copilot executa uma pesquisa guiada:
   - busca por nomes/códigos semelhantes (ex.: “Loja”, “Tech”),
   - pode filtrar por UF/cidade de destino.

3. Copilot apresenta uma lista resumida, por exemplo:

   - (1) Loja Tech SP – São Paulo/SP – CNPJ 12.345.678/0001-10  
   - (2) Loja de Tecnologia RJ – Rio de Janeiro/RJ – CNPJ 98.765.432/0001-55  

4. Copilot pergunta:

   > “Encontrei alguns clientes parecidos.  
   > Qual deles deseja usar? Diga o número, o nome, ou ‘nenhum destes’.”

5. Usuário:
   - escolhe uma opção → `cliente_id` selecionado é associado à emissão;
   - responde “nenhum destes” → Copilot volta a oferecer **cadastrar novo cliente** (Opção 2).

6. Após a escolha, o fluxo de emissão continua normalmente com o cliente resolvido.

### 6.4. Opção 2 – Cadastro rápido de novo cliente via chat

1. Usuário opta explicitamente por cadastrar novo cliente:
   - “Cadastrar novo cliente”,
   - “Criar cliente Loja Tech RJ”.

2. O sistema entra no modo de **cadastro rápido de cliente a partir do chat**.  
   O Copilot monta um “formulário conversacional” usando os dados extraídos da frase e perguntas adicionais.

3. Campos mínimos sugeridos para **Pessoa Jurídica (CNPJ)**:

   - **Razão Social** (texto livre, sugerida a partir do nome citado):
     - ex.: “Loja Tech RJ Comércio de Informática”
   - **Nome Fantasia**:
     - ex.: “Loja Tech RJ”
   - **CNPJ**:  
     - se o usuário ainda não informou, o Copilot pergunta:  
       > “Qual o CNPJ da Loja Tech RJ?”
   - **Inscrição Estadual** (quando aplicável):
     - pode ser perguntado ou marcado como “Isento”.
   - **Tipo de Cliente**:
     - ex.: `CONSUMIDOR_FINAL`, `REVENDA`, `GOVERNO`, etc. (pode usar padrão se não informado).
   - **Endereço**:
     - Logradouro, número, bairro, CEP;
     - Cidade e UF (no exemplo, já vem da frase: Rio de Janeiro/RJ).

4. Exemplo de diálogo:

   - Copilot:  
     > “Vou cadastrar o cliente **‘Loja Tech RJ’** em **Rio de Janeiro/RJ**.  
     > Me informe o **CNPJ**.”
   - Usuário informa CNPJ.
   - Copilot:  
     > “Deseja informar o nome fantasia ou posso usar ‘Loja Tech RJ’?”
   - Usuário confirma/ajusta.
   - Copilot:  
     > “Qual o endereço (rua, número, bairro, CEP) da Loja Tech RJ?”

5. Ao final das perguntas:

   - o back-end cria o registro do cliente,
   - marca `origem_cadastro = 'CHAT'` para permitir revisão futura,
   - retorna `cliente_id` para o Copilot.

6. Copilot informa:

   > “Cliente cadastrado com sucesso.  
   > Vou usar **‘Loja Tech RJ – Rio de Janeiro/RJ’** nesta NF-e.”

7. O fluxo da emissão continua, já com o novo cliente associado.

---

## 7. Caso C – Cliente ambíguo (mais de um candidato forte)

### 7.1. Critério

- O NLU/Catálogo encontra **dois ou mais clientes** com `score >= limiar_confiança`
  (por exemplo, várias “Loja Tech” em estados diferentes).

### 7.2. Tratamento

1. Copilot apresenta uma lista compacta:

   - (1) Loja Tech RJ – Rio de Janeiro/RJ – CNPJ 12.345.678/0001-10  
   - (2) Loja Tech SP – São Paulo/SP – CNPJ 98.765.432/0001-55  

2. Copilot pergunta:

   > “Encontrei mais de um cliente que pode ser **‘Loja Tech RJ’**.  
   > Qual deles você deseja usar?”

3. Usuário escolhe:
   - se escolher um item → `cliente_id` escolhido é usado e o fluxo segue;
   - se disser “nenhum destes” → Copilot oferece:
     - **ver mais resultados** (se houver),
     - ou **cadastrar novo cliente** (volta para Caso B – Opção 2).

---

## 8. Regras de Negócio

- **RN-CLI-01 – Confiança mínima de matching**
  - Se a confiança (`score`) da busca de cliente for menor que o limiar configurado (ex.: 0,75), o sistema deve tratar como **cliente não encontrado**.

- **RN-CLI-02 – Confirmação explícita**
  - Mesmo com cliente único encontrado, o Copilot deve solicitar **confirmação do usuário** antes de vincular o cliente à emissão.

- **RN-CLI-03 – Cadastro rápido com dados mínimos obrigatórios**
  - O cadastro via chat deve validar no mínimo:
    - CNPJ/CPF válido (quando exigido),
    - UF e município válidos,
    - logradouro básico para NF-e/NFS-e,
    - tipo de cliente (quando impacta tributação).

- **RN-CLI-04 – Origem de cadastro para auditoria**
  - Clientes criados a partir do chat devem ser marcados com campo específico (ex.: `origem_cadastro = 'CHAT'`) para permitir:
    - revisão futura,
    - filtros em relatórios de qualidade de cadastro.

- **RN-CLI-05 – Experiência contínua**
  - Após resolver o cliente (seja escolhendo um existente ou cadastrando um novo), o sistema deve **retomar automaticamente** o fluxo de emissão da NF-e, sem o usuário precisar “começar de novo”.

---

## 9. Integrações envolvidas

- **Serviço NLU + Catálogo de Clientes**
  - Responsável por:
    - extrair slots de cliente (nome, cidade, UF, eventualmente documento),
    - ranquear possíveis clientes,
    - indicar se houve match único, nenhum ou ambíguo.

- **Módulo de Cadastro de Clientes**
  - API que recebe os dados coletados pelo Copilot e:
    - cria novos clientes,
    - aplica validações fiscais (CNPJ, IE, endereço).

- **Motor de Templates Fiscais / Emissão Fiscal**
  - Consumirá:
    - `cliente_id`,
    - `uf_destino`, `cidade_destino`,
    - `consumidor_final`, `contribuinte_icms`,
  - para definir CFOP, tratamento de impostos e regras específicas.

---

## 10. Pós-condições

- Ao final da resolução de cliente:
  - o Copilot possui um `cliente_id` válido associado à emissão;
  - o fluxo continua para cálculo fiscal, montagem e envio do XML;
  - se um novo cliente foi cadastrado, ele fica disponível para emissões futuras e para revisão do Admin.
