# Arquitetura de Multi-tenancy e Isolamento de Dados

Este documento descreve a estratégia de isolamento de dados e acesso para a plataforma **Megasimone**, utilizando arquitetura de subdomínios e identificadores únicos de alta performance (UUID v7).

## 1. Estratégia de Identificação

A plataforma utiliza dois níveis de identificação para cada Tenant (Cliente/Empresa):

* **Identificador Público (Slug/Code):** Utilizado na URL como subdomínio. Ex: `empresa.megasimone.com.br`.
* **Identificador Interno (Tenant_ID):** Um **UUID v7** (time-ordered) utilizado como Chave Primária (PK) no banco de dados e Chave Estrangeira (FK) em todas as tabelas de negócio.

### Por que UUID v7?
Diferente do UUID v4 (aleatório), o v7 é gerado com base no timestamp. Isso garante:
1.  **Performance:** Os índices B-Tree do PostgreSQL permanecem ordenados, evitando fragmentação.
2.  **Rastreabilidade:** É possível saber a ordem de criação sem depender exclusivamente de colunas de data.

## 2. Fluxo de Acesso e Segurança

O isolamento de dados ocorre em camadas para garantir que um cliente nunca acesse dados de outro.

### Camada 1: DNS e Roteamento
O servidor captura o Host da requisição.
* **Exemplo:** `padariapaoquente.megasimone.com.br`
* O sistema extrai o prefixo: `padariapaoquente`.

### Camada 2: Middleware de Identificação
O Middleware intercepta a requisição e realiza a busca interna:
```sql
SELECT "Id" FROM "Tenants" 
WHERE "Code" = 'padariapaoquente' AND "IsActive" = true;

Camada 3: Filtro Global (Injeção de Escopo)Uma vez obtido o Tenant_ID (UUID), ele é injetado no contexto da aplicação. Todas as queries de banco de dados devem incluir o filtro:SQLSELECT * FROM "Produtos" WHERE "tenant_id" = '[UUID_DO_TENANT]';
3. Estrutura da Tabela de TenantsA tabela principal de controle segue este esquema:ColunaTipoDescriçãoIdUUID (v7)Chave Primária, gerada automaticamente pela função uuid_generate_v7().NameVarchar(200)Nome fantasia da empresa.CodeVarchar(50)Slug único usado no subdomínio.IsActiveBooleanFlag de bloqueio de acesso (Inadimplência/Cancelamento).4. Scripts de Banco de DadosFunção Geradora de UUID v7O PostgreSQL utiliza a seguinte função para gerar IDs ordenáveis por tempo:SQLCREATE OR REPLACE FUNCTION uuid_generate_v7() RETURNS uuid AS $$
-- Lógica de geração baseada em timestamp unix_ms + random bytes
...
$$ LANGUAGE plpgsql;
Regras de Ouro para DesenvolvedoresNunca exponha o Id (UUID) em URLs públicas ou logs de frontend.Sempre utilize o Code (Slug) para referências amigáveis.Unique Constraint: O campo Code deve ser sempre único e indexado.