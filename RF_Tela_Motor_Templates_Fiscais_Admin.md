# RF – Tela Motor de Templates Fiscais – Admin

## 1. Objetivo

Disponibilizar, no painel administrativo do Megasim One, uma tela única para **criar, consultar e manter templates fiscais** que alimentam o Motor de Cálculo (ICMS, IBS/CBS futuro, PIS/COFINS etc.), de forma centralizada e auditável.

A tela deve permitir que o **Admin Fiscal**:

- encontre rapidamente o template correto para uma combinação de:
  - regime tributário,
  - NCM,
  - tipo de item fiscal,
  - operação (entrada/saída/serviço),
  - UF de origem/destino,
- cadastre ou ajuste as regras fiscais associadas,
- visualize auditoria e histórico,
- teste o template com cenários de exemplo.

---

## 2. Perfis de acesso

- **Admin Fiscal do Tenant**
  - Pode **criar, editar, duplicar, desativar/reativar** templates fiscais.
  - Pode acessar histórico e auditoria.
- **Operador Fiscal / Usuário avançado**
  - Pode **consultar** templates e visualizar detalhes, sem editar.
- **Demais perfis**
  - Não têm acesso direto à tela (apenas usam o motor indiretamente via emissão).

---

## 3. Pré-condições

- Tenant (empresa/estabelecimento) já configurado.
- Tabelas de domínio básicas preenchidas:
  - `dom_regime_tributario_cliente`
  - `dom_ncm`
  - `dom_tipo_item_fiscal`
  - `dom_operacao_fiscal`
  - `dom_cfop`, `dom_cst_icms`, `dom_sn_csosn`, `dom_cst_pis`, `dom_cst_cofins`
  - `dom_origem_mercadoria` etc.
- Motor de Templates integrado à API de cálculo fiscal (mesmo que ainda em modo MVP).

---

## 4. Estrutura da tela

A tela é dividida logicamente em **3 áreas principais**:

1. **Área 1 – Filtros (lado esquerdo/topo)**  
2. **Área 2 – Lista de Templates (grid central)**  
3. **Área 3 – Detalhe do Template (painel lateral ou área inferior com abas)**  

### 4.1. Área 1 – Filtros

Objetivo: reduzir rapidamente o universo de templates para um subconjunto gerenciável.

Campos de filtro (exemplos):

- **Regime tributário**  
  - Combobox (multi-select opcional) baseado em `dom_regime_tributario_cliente`.
- **Segmento / Categoria fiscal**  
  - Combobox ou autocomplete (ex.: “Varejo – Mercado”, “Farmácia”, “Construção”).  
  - Pode vir de tabela de domínio própria (`dom_segmento`) ou tags do produto.
- **NCM**
  - Campo de busca com autocomplete sobre `dom_ncm`:
    - busca por código ou descrição,
    - permite selecionar 1 NCM.
- **Tipo de item fiscal**
  - Combobox com `dom_tipo_item_fiscal` (mercadoria, serviço, ativo imobilizado, etc.).
- **Operação fiscal**
  - Combobox com `dom_operacao_fiscal`:
    - ex.: “Venda interna”, “Venda interestadual”, “Devolução”, “Bonificação”.
- **UF de origem**
  - Combobox de UF (padrão: UF do estabelecimento).
- **UF de destino**
  - Combobox de UF (pode aceitar “TODAS”).
- **Status do template**
  - Opções: `Ativo`, `Inativo`, `Incompleto`.
- **Origem do template**
  - Opções: `Base padrão Megasim`, `Customizado pelo cliente`, `Importado de planilha`, etc.
- **Botões de ação nos filtros**
  - `Aplicar filtros`
  - `Limpar filtros`

Comportamento:

- Ao clicar em **Aplicar filtros**, a Área 2 é recarregada com os templates que atendem aos critérios.
- O filtro deve ser “persistente” enquanto o usuário permanece na tela (salvar em state/URL).

---

### 4.2. Área 2 – Lista de Templates (Grid)

Grid com os templates retornados pelos filtros.

Colunas sugeridas:

- **ID Template** (chave interna, ex.: `template_id`)
- **Descrição**  
  - texto curto descritivo (ex.: “SN – Mercadoria – Venda interna SP→SP – NCM 8471”).
- **Regime**  
  - ex.: `Simples Nacional`, `Presumido`, `Real`.
- **Segmento**
- **NCM**
- **Tipo item fiscal**
- **Operação fiscal**
- **UF Origem**
- **UF Destino**
- **Status**
  - `Ativo`, `Inativo`, `Incompleto`.
- **Origem**
  - `Padrão`, `Custom`, `Importação planilha`, etc.
- **Última atualização**
  - data/hora + usuário responsável.
- **Ações (coluna de ícones/botões)**
  - **Editar**
  - **Duplicar**
  - **Desativar / Reativar**
  - **Histórico**
  - **Testar** (abre modal para simulação rápida de cálculo).

Comportamentos:

- **Clique em linha**  
  - Seleciona o template e carrega o detalhamento na Área 3.
- **Botão “Novo Template” (acima do grid)**  
  - Cria um template em branco já preenchendo alguns campos a partir dos filtros atuais (regime, UF, operação etc.).
- **Paginação / Scroll**
  - Paginação padrão (ex.: 20 registros por página) ou scroll infinito.

---

### 4.3. Área 3 – Detalhe do Template (Abas)

Ao selecionar um template (ou criar um novo), a Área 3 exibe um painel de detalhes com abas:

Abas sugeridas:

1. **Dados gerais**
2. **Regras fiscais**
3. **Aplicação**
4. **Auditoria / Histórico**
5. **JSON técnico (opcional / avançado)**

#### 4.3.1. Aba “Dados gerais”

Campos:

- **ID Template** (somente leitura, para registros já existentes).
- **Descrição do template** (obrigatório).
- **Regime tributário** (obrigatório).
- **Segmento / Categoria**.
- **NCM** (obrigatório ou altamente recomendado).
- **Tipo de item fiscal** (obrigatório).
- **Operação fiscal** (obrigatório).
- **UF origem** (obrigatório).
- **UF destino** (pode permitir valor “TODAS”).
- **Prioridade da regra** (inteiro):  
  - usado quando mais de um template se aplica ao mesmo cenário.
- **Vigência**
  - Data início,
  - Data fim (opcional).
- **Status**
  - `Ativo`, `Inativo`, `Incompleto`.

Validações principais:

- Não permitir salvar sem:
  - descrição,
  - regime,
  - NCM,
  - tipo de item fiscal,
  - operação,
  - UF origem,
  - UF destino.
- Vigência:
  - data início ≤ data fim (quando fim não for nula).

#### 4.3.2. Aba “Regras fiscais”

Campos ligados à tabela `fiscal_template_regra` (ou equivalente).

Exemplos de campos por tributo:

- **ICMS / IBS (futuro)**
  - **CFOP** (de `dom_cfop`)
  - **CST ICMS** (de `dom_cst_icms`) – para regimes não-SN.
  - **CSOSN** (de `dom_sn_csosn`) – para Simples Nacional.
  - **Origem da mercadoria** (`dom_origem_mercadoria`).
  - **Alíquota ICMS própria (%)**
  - **Alíquota ICMS ST (%)** (opcional, quando aplicável).
  - **Redução de base de cálculo (%)**.
  - **Modalidade de BC** (campo de domínio).
- **PIS/COFINS**
  - **CST PIS** (`dom_cst_pis`)
  - **CST COFINS** (`dom_cst_cofins`)
  - **Alíquota PIS (%)**
  - **Alíquota COFINS (%)**
  - Indicação se é **cumulativo / não cumulativo** (quando aplicável).
- **Outros campos**
  - Flags de benefício fiscal (ex.: ZFM, isenção específica).
  - Observação técnica (livre) para consultor fiscal.

Comportamentos:

- Ao alterar algum campo fiscal, marcar o template como “pendente de publicação” (se o fluxo de aprovação for implementado).
- Permitir “copiar de outro template” (ex.: botão *“Clonar regras fiscais de…”*).

#### 4.3.3. Aba “Aplicação”

Define em quais contextos o template deve ser aplicado.

Campos sugeridos:

- **Tipo de cliente**
  - `Consumidor final`, `Contribuinte ICMS`, `Governo`, `Exterior`, etc.
- **Canal de venda**
  - `PDV`, `E-commerce`, `Retaguarda`, `Marketplace` (multi-select).
- **Faixa de valor da operação** (opcional)
  - valor mínimo, valor máximo.
- **Indicadores específicos**
  - Indústria x comércio (quando fizer sentido),
  - Tipo de entrega (retirada no local x entrega em domicílio), etc.

Estas restrições são usadas pelo Motor de Templates para escolher **o template mais específico** quando mais de um se aplica.

#### 4.3.4. Aba “Auditoria / Histórico”

Apresenta os dados de auditoria, por exemplo:

- **Criado em** (data/hora)
- **Criado por** (usuário)
- **Última alteração em**
- **Última alteração por**
- Lista de alterações (log) simplificada:
  - data/hora,
  - usuário,
  - resumo da mudança (ex.: “Alterou alíquota ICMS de 12% para 7%”).

A implementação detalhada pode ser baseada em uma tabela `auditoria` genérica ou específica de templates.

#### 4.3.5. Aba “JSON técnico” (opcional/avançado)

Para uso de equipe técnica / integração:

- Exibir o **payload JSON** que o Motor de Templates armazena ou usa internamente.
- Apenas leitura.
- Pode ter botão “Copiar JSON” para facilitar testes e debug.

---

## 5. Ações principais da tela

### 5.1. Criar novo template

1. Admin clica em **“Novo Template”**.
2. Sistema inicializa o detalhe (Área 3) com:
   - dados gerais em branco ou pré-preenchidos pelos filtros,
   - aba “Regras fiscais” vazia/inicial.
3. Admin preenche campos obrigatórios.
4. Ao salvar:
   - template é gravado como `Ativo` ou `Incompleto` (se faltar regra fiscal crítica),
   - auditoria registra o usuário e data.

### 5.2. Editar template existente

1. Admin seleciona template no grid e clica em **“Editar”** (ou clica na linha).
2. Detalhe é carregado nas abas.
3. Ao salvar:
   - validar campos obrigatórios;
   - registrar auditoria da alteração.

### 5.3. Duplicar template

1. Admin clica em **“Duplicar”** na linha desejada.
2. Sistema cria um novo registro copiando:
   - dados gerais,
   - regras fiscais,
   - aplicação.
3. Descrição pode vir com sufixo “(cópia)” para ajuste rápido.
4. Admin ajusta apenas o que for diferente (ex.: trocar UF destino, NCM).

### 5.4. Desativar / Reativar template

- **Desativar**
  - Botão “Desativar” na linha ou no detalhe.
  - Template deixa de ser considerado pelo Motor de Templates para novos cálculos.
- **Reativar**
  - Botão “Reativar” quando status for `Inativo`.
  - Pode exigir confirmação do Admin.

Restrições opcionais:

- Bloquear desativação se o template for o único válido para uma combinação crítica (regra de negócio a ser definida).

### 5.5. Testar template (Simulação)

1. Admin clica em **“Testar”** na linha do template.
2. Abre modal de simulação com campos:
   - quantidade,
   - valor unitário,
   - UF origem/destino (pré-preenchidos),
   - tipo de cliente, canal, etc.
3. Ao executar:
   - Motor de cálculo é chamado usando **explicitamente esse template**.
   - Exibir:
     - base de cálculo,
     - valores de ICMS, ST, PIS, COFINS,
     - CFOP, CST/CSOSN efetivamente aplicados.
4. Não grava documento fiscal real; é apenas teste.

---

## 6. Regras de negócio da tela

- **RB-MT-01 – Unicidade lógica mínima**
  - Idealmente, não deve haver dois templates ativos com **mesma combinação completa** de:
    - regime, NCM, tipo item, operação, UF origem/destino, tipo de cliente, canal, vigência sobreposta.
  - Se houver, deve existir uma política clara de prioridade.

- **RB-MT-02 – Vigência**
  - Templates com vigência vencida não devem ser usados em novas emissões, mas permanecem para consulta/auditoria.

- **RB-MT-03 – Campos obrigatórios**
  - Sem CFOP, CST/CSOSN e alíquotas mínimas definidas, o template deve ser marcado como `Incompleto` e não aplicável pelo motor (ou exigir aprovação).

- **RB-MT-04 – Auditoria obrigatória**
  - Toda criação/alteração/desativação deve gerar registro em log/auditoria.

- **RB-MT-05 – Separação de responsabilidades**
  - Apenas perfis com permissão específica (“Admin Fiscal”) podem alterar regras fiscais;
  - Outros perfis visualizam mas não alteram.

---

## 7. Integrações

- **Motor de Templates / Serviço de Cálculo Fiscal**
  - A tela salva registros nas tabelas usadas por esse motor:
    - `fiscal_template`
    - `fiscal_template_regra`
    - tabelas auxiliares de aplicação/escopo (quando existirem).
- **Tabelas de domínio fiscais**
  - Combobox de CFOP, CST/CSOSN, NCM e demais códigos sempre devem consultar as tabelas de domínio correspondentes.
- **Serviço de auditoria**
  - Integra com tabela `auditoria` (genérica) ou específica de templates.

---

## 8. Pós-condições

Após o uso da tela:

- O tenant passa a ter um **conjunto estruturado de templates fiscais**, organizados por:
  - regime,
  - NCM,
  - UF de origem/destino,
  - tipo de item,
  - operação.
- O Motor de Templates consegue calcular tributos com base nessas regras, sem necessidade de o usuário final conhecer os detalhes fiscais.
- Alterações e testes ficam registrados, permitindo rastreabilidade e governança fiscal.
