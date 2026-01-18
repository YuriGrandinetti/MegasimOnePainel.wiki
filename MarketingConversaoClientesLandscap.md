# 📘 Especificação Técnica: Estratégia de Onboarding Híbrido (PLG)
**Projeto:** MegasimOne ERP  
**Módulo:** Aquisição e Onboarding de Clientes  
**Versão:** 1.0  
**Data:** Janeiro/2026

---

## 1. Visão Executiva e Estratégia de Negócio
O MegasimOne adota uma estratégia **PLG (Product-Led Growth)** focada em **Self-Service**. O objetivo é reduzir a fricção de entrada e permitir que o usuário experimente o valor do produto (emitir uma Nota Fiscal) o mais rápido possível.

### A Estratégia "Híbrida" de Conversão
Utilizamos dois pontos de entrada na Landing Page para capturar diferentes perfis de leads:

1.  **Topo de Funil (Curiosidade):** Botão "Começar Agora" na Hero Section.
    * *Comportamento:* Cria um trial no plano padrão (Starter).
2.  **Meio de Funil (Decisão):** Cards de Preço na Tabela de Planos.
    * *Comportamento:* Cria um trial no plano selecionado (ex: PRO ou Enterprise).

---

## 2. Jornada do Usuário (Fluxo UX)

O fluxo é projetado para ser **Assíncrono e Progressivo**:
1.  **Auth:** Garante o Lead (E-mail).
2.  **Wizard:** Enriquece os dados (CNPJ/Empresa).

```mermaid
sequenceDiagram
    participant User as Usuário
    participant LP as Landing Page
    participant Auth as Sign Up (Identity)
    participant Wizard as Onboarding (Angular)
    participant API as Backend (.NET)
    participant External as BrasilAPI
    
    Note over User, LP: Fase 1: Aquisição
    User->>LP: Clica em "Testar Grátis" (Plano PRO)
    LP->>Auth: Redireciona para /signup?plan=PRO

    Note over User, API: Fase 2: Registro (Lead Capturado)
    User->>Auth: Cria conta (Email + Senha)
    Auth->>API: POST /auth/register
    API->>API: Cria User + Tenant "Esqueleto" + Vínculo Plano
    API-->>Auth: Retorna Token JWT + Auto-Login

    Note over User, External: Fase 3: Onboarding (Dados)
    Auth->>Wizard: Redireciona para /onboarding/setup
    User->>Wizard: Digita CNPJ (Blur Event)
    Wizard->>External: GET /cnpj/{cnpj}
    External-->>Wizard: Retorna Razão, Endereço, CNAE
    User->>Wizard: Confirma dados + Seleciona CRT
    Wizard->>API: POST /onboarding/complete
    
    Note over API: Unit of Work (Transação Atômica)
    API->>API: Atualiza Tenant -> Insere Pessoa -> Insere Empresa

    3. Arquitetura Técnica3.1. Backend (.NET 8)Autenticação (Sign Up)Endpoint: POST /api/auth/registerLógica Crítica: Ao criar o usuário, o sistema DEVE criar imediatamente um Tenant provisório.Tenants.Name: "Tenant de [Email do Usuário]"Tenant_Plano: status='TRIAL', data_inicio=NOW(), plano_id=(Vindo da URL ou Default).Transação de Onboarding (Unit of Work)Endpoint: POST /api/onboarding/completeOrdem de Execução (Rollback em caso de erro):Update Tenant: Atualiza o nome provisório para a Razão Social real.Pessoa (Raiz): Cria o registro central (public.pessoa).Contatos: Insere public.email (reaproveita login) e public.fone.Validação: Lança exceção se lista estiver vazia.Empresa: Cria public.empresa e public.pessoa_juridica vinculados à Pessoa.Localização: Cria public.endereco e public.estabelecimento (Matriz).3.2. Frontend (Angular 19 Standalone)Sign Up ComponentDeve ler QueryParams (ActivatedRoute) para identificar se o usuário escolheu um plano específico (?planId=X).Após sucesso, armazena o Token e redireciona forçadamente para o Wizard.Wizard Component (MatStepper)Passo 1: Identidade (CNPJ Magic)Input de CNPJ com máscara.Evento (blur) dispara serviço de busca na BrasilAPI.Preenchimento automático do formulário (Razão, Fantasia, Endereço).Passo 2: ContatosFormArray de Telefones.Validação customizada: length > 0.Passo 3: FiscalIntegração com DominiosService para buscar CRT (Regime Tributário).4. Integrações ExternasBrasilAPI (Gratuita)Utilizada para reduzir o preenchimento manual de 15 campos para 1.URL: https://brasilapi.com.br/api/cnpj/v1/{cnpj}Fallback: Se a API falhar ou demorar > 5s, o sistema deve liberar os campos para edição manual e exibir um Toast de aviso.5. Estrutura de Banco de Dados EnvolvidaTabelas que serão populadas durante este processo (baseado no script 160126.sql):EntidadeTabela SQLObservaçãoInquilinopublic.TenantsID gerado no Sign Up, Nome atualizado no Wizard.Assinaturapublic.Tenant_PlanoVincula o Tenant ao Plano escolhido (Status TRIAL).Raizpublic.PessoaO "Pai" de todos os registros cadastrais.Jurídicopublic.Pessoa_JuridicaCNPJ, Razão, Fundação.Fiscalpublic.EmpresaInsc. Estadual, CRT, Regimes.Contatopublic.EmailObrigatório.Contatopublic.FoneObrigatório.Localpublic.EnderecoLogradouro, Bairro, Número.Localpublic.IbgeCidade/Estado (Deduzido).Matrizpublic.EstabelecimentoA unidade operacional principal.6. Automação de Marketing (Lifecycle)Régua de comunicação baseada em eventos do sistema:D0 (Sign Up): "Bem-vindo ao MegasimOne! Aqui está seu guia rápido."D3 (Sem NFe): "Notamos que você ainda não emitiu nota. Precisa de ajuda com o Certificado?"D12 (Fim do Trial): "Seu teste acaba em 48h. Garanta 10% de desconto assinando hoje."D+ (Churn): "Sentimos sua falta. Responda este e-mail para reativar sua conta."✅ Definição de Pronto (Definition of Done)[ ] O usuário consegue criar conta apenas com E-mail/Senha.[ ] O sistema cria um Tenant provisório automaticamente.[ ] O Wizard busca dados da BrasilAPI ao digitar o CNPJ.[ ] O Backend salva toda a hierarquia (Pessoa->Empresa->Fone) em uma única transação.[ ] O usuário consegue escolher um Plano na Landing Page e essa escolha persiste até o final do cadastro.[ ] O sistema não permite cadastro sem pelo menos 1 Telefone e 1 E-mail.