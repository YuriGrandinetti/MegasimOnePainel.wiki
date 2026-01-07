# Documentação: Criação do Super Admin e Autenticação JWT

Esta documentação descreve o processo automático de criação do usuário Super Admin ("Seed") e como a autenticação e multi-tenancy funcionam através do token JWT no projeto Megasim One.

## 1. Criação do Super Admin (Database Seeding)

A inicialização do banco de dados e a criação dos dados padrão são manipuladas pela classe `DbInitializer`, localizada em `Backend/Infrastructure/Data/DbInitializer.cs`.

### Processo de Inicialização

Sempre que a aplicação Backend é iniciada (`Program.cs`), o método `DbInitializer.InitializeAsync` é chamado. Ele executa os seguintes passos:

1.  **Criação do Schema:**
    *   Utiliza `context.Database.EnsureCreatedAsync()` para garantir que o banco de dados e todas as tabelas existam conforme definido nas entidades do Entity Framework.
    *   Habilita a extensão `pgcrypto` do PostgreSQL para suportar funções de geração de UUID (`gen_random_uuid()`).

2.  **Verificação e Criação do Tenant Mestre:**
    *   O sistema verifica se existe um Tenant com o código `megasimone`.
    *   Se não existir, cria o **Tenant "Megasim One"** (Código: `megasimone`, `IsActive`: true).

3.  **Verificação e Criação do Super Admin:**
    *   O sistema verifica se existe um usuário com o e-mail `admin@megasimone.com`.
    *   Se não existir, cria o usuário com as seguintes credenciais padrão:
        *   **Email:** `admin@megasimone.com`
        *   **Senha:** `Admin@123`
        *   **Flag:** `IsSuperAdmin = true`

4.  **Associação de Tenant e Role:**
    *   O usuário criado é vinculado ao Tenant "Megasim One" na tabela `UserTenants` como seu tenant padrão (`IsDefault = true`).
    *   O usuário recebe a Role "Admin" dentro deste Tenant na tabela `UserTenantRoles`.

---

## 2. Relação com o Token JWT

A autenticação é baseada em JWT (JSON Web Token). O token não serve apenas para identificar *quem* é o usuário, mas também *onde* (em qual Tenant) ele está operando.

### Geração do Token (`AuthService.cs`)

Quando um usuário faz login (`LoginAsync`), o método `GenerateJwtToken` é chamado para criar o token. Ele embuti as seguintes informações críticas nos "Claims" do token:

1.  **Identificação Básica:**
    *   `sub` (Subject): ID do Usuário (GUID).
    *   `email`: E-mail do usuário.
    *   `FullName`: Nome completo.

2.  **Contexto do Tenant (`tenant_id`):**
    *   O sistema busca qual é o **Tenant Padrão** do usuário na tabela `UserTenants`.
    *   Este ID é adicionado ao token como um claim personalizado chamado **`tenant_id`**.
    *   *Nota:* O `IgnoreQueryFilters()` é usado nesta consulta para garantir que o sistema consiga encontrar o tenant do usuário mesmo antes de o contexto de tenant estar definido globalmente.

3.  **Roles e Permissões:**
    *   As roles do usuário (ex: "Admin") também são adicionadas como claims.

### Exemplo de Payload do Token

```json
{
  "sub": "d8a1b2c3-...",
  "email": "admin@megasimone.com",
  "FullName": "Super Admin",
  "tenant_id": "a1b2c3d4-...",  <-- ID do Tenant Megasim One
  "role": "Admin",
  "iss": "MegasimOne",
  "exp": 1700000000
}
```

## 3. Consumo do Token (Middleware)

No lado do servidor, para que cada requisição saiba em qual Tenant deve operar, existe um Middleware que intercepta o token.

*   **Arquivo:** `Backend/Infrastructure/Middleware/TenantTokenMiddleware.cs`
*   **Funcionamento:**
    1.  O Middleware roda após a autenticação (`UseAuthentication`).
    2.  Ele inspeciona o `User.Claims` extraído do token JWT.
    3.  Busca pelo claim `tenant_id`.
    4.  Se encontrado, ele injeta esse ID no **`ITenantService`**.

Isso garante que todas as consultas ao banco de dados subsequentes (que usam Global Query Filters) sejam automaticamente filtradas apenas para os dados daquele Tenant específico.
