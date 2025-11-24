
<img width="837" height="431" alt="image" src="https://github.com/user-attachments/assets/51946ecd-b691-4fcf-a9b1-7e752ca56005" />

# RF – Painel de Pendências de Templates Fiscais – Admin

## 1. Objetivo

Disponibilizar, na área administrativa do Megasim One, um **Painel de Pendências de Templates Fiscais** que permita ao responsável fiscal:

- visualizar todas as **combinações de regime + NCM + UF origem/destino** que geraram erro `TEMPLATE_FISCAL_AUSENTE` no Motor de Templates;
- filtrar, priorizar e agir sobre essas pendências;
- abrir diretamente o **Motor de Templates Fiscais** já “parametrizado” com a combinação que falhou;
- marcar pendências como **RESOLVIDA** e, opcionalmente, **notificar o solicitante**.

---

## 2. Escopo

### 2.1. Incluso

- Tela web no módulo **Admin** com:
  - filtros superiores (tenant, status, NCM, etc.);
  - grid paginada com lista de pendências (`fiscal_template_pendente`);
  - painel de detalhes da pendência selecionada;
  - ações rápidas para:
    - **Abrir/Criar template** para o combo;
    - **Ver template** já associado;
    - **Marcar pendência como RESOLVIDA** e notificar.

### 2.2. Fora de escopo

- Edição completa do template fiscal (coberta pela RF “Motor de Templates Fiscais – Admin”).
- Configuração de notificações avançadas (e-mail templates, filas complexas de aprovação).
- CRUD de tenants/empresas.

---

## 3. Atores

- **Admin Fiscal / Responsável Fiscal**  
  Usuário com permissão para acessar o painel, ajustar templates e resolver pendências.

- **Admin Geral / Suporte Nível 2**  
  Pode visualizar pendências de múltiplos tenants (conta multi-tenant / visão global).

---

## 4. Layout Geral da Tela

Estrutura principal (conforme wireframe):

- **Sidebar Admin (esquerda)** com menu:
  - Dashboard
  - Empresas / Tenants
  - **Pendências Templates** (item ativo)
  - Motor de Templates
  - Logs Fiscais

- **Área principal (direita)** contendo:
  1. Título e descrição do painel.
  2. Área de **filtros** (topo).
  3. **Grid de pendências** (centro).
  4. **Painel de detalhes da pendência selecionada** (parte inferior).

---

## 5. Filtros

Localizados em uma faixa no topo da área principal.

Campos mínimos:

1. **Tenant**
   - Tipo: combo / autocomplete.
   - Valores: lista de tenants que o usuário pode administrar.
   - Uso:
     - Em visão multi-tenant, obrigatório.
     - Em visão single-tenant, pode vir fixo/oculto.

2. **Status**
   - Tipo: combo de seleção única ou múltipla.
   - Valores:
     - `ABERTA`
     - `EM_ANÁLISE`
     - `RESOLVIDA`
     - `IGNORADA`
   - Default: `ABERTA` + `EM_ANÁLISE`.

3. **NCM**
   - Tipo: campo texto (com máscara opcional) ou dropdown com busca.
   - Permite digitar um NCM (ex.: `84713012`).

4. **UF Origem**
   - Tipo: combo de estados (UF).

5. **UF Destino**
   - Tipo: combo de estados (UF).

6. **Período (opcional)**
   - Tipo: intervalo de data/hora da `data_registro`.

7. **Botões**
   - `Filtrar` – aplica filtros.
   - `Limpar` – limpa todos os filtros e volta para o default.

---

## 6. Lista de Pendências (Grid)

Cada linha da grid representa um registro da tabela `fiscal_template_pendente`.

### 6.1. Colunas sugeridas

1. **Data**
   - Origem: `data_registro`.
   - Exemplo: `22/11/2025 09:14`.

2. **Documento**
   - Origem: `documento_tipo`.
   - Exemplo: `NF-e`, `NFC-e`, `NFS-e`.

3. **Regime**
   - Origem: `regime_tributario_id` (com join em `dom_regime_tributario_cliente`).
   - Exemplo: `SN`, `Presumido`, `Real`.

4. **NCM**
   - Origem: `ncm_codigo`.
   - Exemplo: `84713012`, `27101932`.

5. **UF Origem**
   - Origem: `uf_origem`.
   - Exemplo: `GO`.

6. **UF Destino**
   - Origem: `uf_destino`.
   - Exemplo: `RJ`.

7. **Status**
   - Origem: `status`.
   - Valor exibido com “badge” colorida:
     - `ABERTA` – vermelho.
     - `EM_ANÁLISE` – laranja.
     - `RESOLVIDA` – verde.
     - `IGNORADA` – cinza.

8. **Prioridade**
   - Origem: `prioridade`.
   - Exemplo visual:
     - `ALTA` – badge amarela.
     - `NORMAL` – badge cinza.

9. **Ações**
   - Área textual/ícones com:
     - **🔧 Abrir template** (para `ABERTA`/`EM_ANÁLISE`).
     - **📄 Ver template** (para `RESOLVIDA` com `template_id_resolvido` preenchido).

### 6.2. Paginação

- Exibir texto: `Mostrando X–Y de Z pendências`.
- Controles básicos: `Anterior`, números de página, `Próximo`.

---

## 7. Painel de Detalhes da Pendência

Ao clicar em uma linha da grid, um painel de detalhes é exibido na parte inferior da tela.

### 7.1. Conteúdo mínimo

- **Combo completo**:
  - `Regime`, `NCM`, `UF origem/destino`, `Documento`, `tipo_item_fiscal` (se houver).
- **Última tentativa**:
  - Origem: `data_ultima_tentativa`, `qtd_tentativas`, `usuario_solicitante`.
  - Ex.: “Última tentativa: 22/11/2025 09:14 · Tentativas: 3 · Usuário: operador@lojago.com.br”.

- **Descrição da solicitação**:
  - Origem: `descricao_solicitacao`.

- **Resumo da situação**:
  - Status atual (badge).
  - Se `template_id_resolvido` estiver preenchido:
    - mostrar qual template foi associado.

### 7.2. Ações rápidas no painel

- **“Criar/editar template para este combo”**
  - Abre o Motor de Templates Fiscais com os campos pré-preenchidos:
    - `regime_tributario_id`, `ncm_codigo`, `uf_origem`, `uf_destino`, `documento_tipo`, `tipo_item_fiscal_id`, `operacao_fiscal_id`.
- **“Marcar como RESOLVIDA e notificar solicitante”**
  - Atualiza `status` para `RESOLVIDA`, `data_resolucao`, `usuario_responsavel`.
  - Opcional: dispara notificação (e-mail ou mensagem interna) para o `usuario_solicitante`.

---

## 8. Comportamento das Ações

### 8.1. Abrir template (🔧 Abrir template)

- Disponível quando `status` ∈ {`ABERTA`, `EM_ANÁLISE`}.
- Ao clicar:
  1. Redireciona o Admin para a tela **Motor de Templates Fiscais – Admin**.
  2. Preenche automaticamente os filtros/campos do template com:
     - `regime_tributario_id`
     - `segmento_id` (se houver)
     - `ncm_codigo`
     - `tipo_item_fiscal_id`
     - `uf_origem`, `uf_destino`
     - `documento_tipo`
     - `operacao_fiscal_id`
  3. Se já existir template associado para esse combo:
     - abre o template existente;
     - caso contrário:
       - abre em modo “Criar novo template a partir deste combo”.

### 8.2. Ver template (📄 Ver template)

- Disponível quando:
  - `status = RESOLVIDA`
  - e `template_id_resolvido` não é nulo.
- Ao clicar:
  - Abre o template correspondente em modo somente leitura **ou** edição (conforme permissão).

### 8.3. Marcar RESOLVIDA e notificar solicitante

- Ação no painel de detalhes.
- Ao clicar:
  1. Atualiza a pendência:
     - `status = 'RESOLVIDA'`
     - `data_resolucao = now()`
     - `usuario_responsavel = usuário logado`
  2. Opcionalmente:
     - Envia notificação ao `usuario_solicitante` (e-mail ou notificação interna), contendo:
       - referência à pendência,
       - mensagem: “Template fiscal configurado; você já pode tentar emitir novamente”.
  3. Atualiza visualmente o status na grid.

---

## 9. Regras de Negócio

- **RN-PEND-01 – Multi-tenant**
  - Toda consulta do painel é filtrada por `tenant_id`, exceto para usuários com permissão de visão global.
  - A unique parcial em `fiscal_template_pendente` garante que não haja duas pendências ABERTAS/EM_ANÁLISE para o mesmo combo.

- **RN-PEND-02 – Pendência representativa**
  - As pendências são **por combinação fiscal**, não por tentativa individual.
  - Campo `qtd_tentativas` registra quantas vezes aquele combo gerou erro.

- **RN-PEND-03 – Somente Admin pode resolver**
  - Apenas perfis com papel de Admin Fiscal podem:
    - abrir o Motor de Templates,
    - alterar `status`,
    - associar `template_id_resolvido`.

- **RN-PEND-04 – Histórico preservado**
  - Ao mudar de `ABERTA`/`EM_ANÁLISE` para `RESOLVIDA` ou `IGNORADA`, não se exclui o registro.
  - Ele continua aparecendo em filtros de histórico.

- **RN-PEND-05 – Combos resolvidos não geram novas pendências**
  - Após um template ser criado/ajustado e a pendência marcada como `RESOLVIDA`, novas emissões para aquele combo **não** devem disparar novas pendências, exceto se:
    - o template for desativado ou
    - a combinação fiscal mudar (ex.: nova vigência, nova UF).

---

## 10. Requisitos Não Funcionais

- **RNF-PEND-01 – Desempenho**
  - Consulta do painel deve responder em tempo adequado para uso diário (ex.: < 3s com filtros básicos).

- **RNF-PEND-02 – Segurança**
  - Acesso ao painel restrito por RBAC (Role-Based Access Control).
  - Ações de alteração de status e abertura de templates devem ser logadas (auditoria).

- **RNF-PEND-03 – Usabilidade**
  - Grid com ordenação por data, NCM, status.
  - Filtros mantêm o estado entre navegações dentro da sessão, quando possível.

---

## 11. Integração com a Tabela `fiscal_template_pendente`

- Cada linha exibida no painel corresponde a um registro em `public.fiscal_template_pendente`.
- Campos-chave utilizados na tela:
  - `tenant_id`, `data_registro`, `origem_fluxo`, `usuario_solicitante`,
  - `documento_tipo`, `regime_tributario_id`, `segmento_id`, `ncm_codigo`,
  - `tipo_item_fiscal_id`, `uf_origem`, `uf_destino`,
  - `status`, `prioridade`, `qtd_tentativas`, `data_ultima_tentativa`,
  - `descricao_solicitacao`, `template_id_resolvido`, `data_resolucao`, `usuario_responsavel`.

---

## 12. Referências

- Tabela de apoio: `public.fiscal_template_pendente`
- RF – **Motor de Templates Fiscais – Admin**
- RF – **Fluxo de Emissão Conversacional – NF-e**
- Wireframe: `wireframe_painel_pendencias_templates.svg`


