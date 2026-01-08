📑 Guia de Implementação: Autorização Híbrida Multi-TenantEste documento detalha a arquitetura de segurança implementada no sistema, permitindo o isolamento de dados por empresa (Tenant) e o controle granular de acessos (Permissions).🏗️ 1. Arquitetura do SistemaO sistema utiliza uma abordagem Híbrida. Isso significa que ele está pronto para duas fases:Fase A (Atual): Permissões fixas baseadas na Role Admin. Se o usuário é Admin, ele pode tudo dentro do Tenant dele.Fase B (Futura): Permissões dinâmicas. Você pode criar um cargo "Auxiliar" e escolher exatamente quais telas ele acessa, gravando isso na tabela AspNetRoleClaims.🛠️ 2. Componentes TécnicosA. Classe de Constantes (AppPermissions.cs)Localização: Backend.Domain/Constants/Centraliza todas as chaves de acesso do sistema. Nunca use strings manuais nos Controllers; use sempre estas constantes.B. O Requisito (PermissionRequirement.cs)Localização: Backend.Infrastructure/Authorization/Um objeto simples que transporta o nome da permissão solicitada pelo Controller até o validador.C. O Validador (PermissionHandler.cs)Localização: Backend.Infrastructure/Authorization/Contém a lógica de decisão. Ele verifica, nesta ordem:O usuário é SuperAdmin? (Acesso Global).O usuário tem a Role Admin? (Acesso total ao Tenant).O usuário possui a Claim de Permissão no banco? (Acesso granular).🗄️ 3. Esquema de Banco de Dados (Identity)As tabelas do ASP.NET Identity foram modificadas para suportar a arquitetura:TabelaModificaçãoFunçãoAspNetUsers+ TenantId (UUID)Vincula o usuário a uma empresa específica.AspNetRoles+ TenantId (UUID)Permite que Roles sejam globais (NULL) ou de uma empresa.AspNetRoleClaimsPadrãoTabela Chave: Armazena as permissões (ex: usuarios.ver) de cada Role.🚀 4. Como Implementar nos ControllersPara proteger uma funcionalidade, utilize o atributo [Authorize] com a política correspondente:C#using Backend.Domain.Constants;

[ApiController]
[Route("api/[controller]")]
public class EmpresasController : ControllerBase
{
    // Apenas quem tem permissão de gerenciar ou é Admin pode criar
    [HttpPost]
    [Authorize(Policy = AppPermissions.EmpresasGerenciar)]
    public IActionResult CriarEmpresa(EmpresaDTO model) 
    {
        return Ok();
    }

    // Apenas quem tem permissão de ver ou é Admin pode listar
    [HttpGet]
    [Authorize(Policy = AppPermissions.EmpresasVer)]
    public IActionResult ListarEmpresas() 
    {
        return Ok();
    }
}
⚙️ 5. Configuração no Program.csO sistema está configurado para ler automaticamente a classe AppPermissions e criar as políticas no startup. Isso evita que você tenha que registrar cada nova permissão manualmente.C#// Registro do Handler
builder.Services.AddSingleton<IAuthorizationHandler, PermissionHandler>();

// Registro Automático de Políticas via Reflection
builder.Services.AddAuthorization(options => {
    // Código de leitura da classe AppPermissions...
});
📝 6. Regras de Segurança ImportantesIsolamento: O PermissionHandler confia que o TenantId já foi validado pelo TenantTokenMiddleware.Negação por Padrão: Se um usuário não for Admin e a tabela AspNetRoleClaims estiver vazia para a Role dele, o sistema retornará 403 Forbidden.Super Admin: O campo IsSuperAdmin na tabela AspNetUsers deve ser usado com extrema cautela, pois ele ignora todas as travas de Tenant e Permissão.