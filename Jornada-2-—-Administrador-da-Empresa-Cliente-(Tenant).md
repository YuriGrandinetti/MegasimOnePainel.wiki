# 🧭 Jornada 2 — Administrador da Empresa Cliente (Tenant)

## 🎯 Objetivo
Permitir que o **administrador da empresa cliente** configure sua conta (tenant), convide a equipe, finalize o **onboarding fiscal** (CNPJ, certificado A1, séries e regras), e **emita a primeira nota** com o **financeiro básico integrado**.

---

## 👤 Perfis dentro do tenant
| Papel | Escopo | Permissões principais |
|------|--------|------------------------|
| **Administrador da Empresa** | Tenant | Configurações fiscais, usuários internos, séries/numeração, integrações |
| **Fiscal/Operador** | Emissão | Emite NF-e, NFC-e, NFS-e; gerencia cadastros de clientes/itens |
| **Financeiro** | Financeiro básico | Contas a receber/pagar, baixas, fluxo de caixa |
| **Leitura/Contador** | Auditoria/Exportação | Exporta XMLs/relatórios, consulta notas e financeiro |

---

## 🔹 Jornada resumida

1. **Acesso ao tenant**
   - Login → seleção de organização (se tiver mais de uma)
   - Checagem de pendências de onboarding

2. **Onboarding fiscal (wizard)**
   - CNPJ/IE/IM + endereço
   - Upload do **certificado A1** + senha
   - **Teste de comunicação** com SEFAZ (e com prefeitura para NFS-e, se aplicável)
   - **Séries e numeração** (NF-e/NFC-e/NFS-e)
   - **Regime tributário** (Simples Nacional) + **presets** de CFOP/CSOSN/NCM/ISS
   - Importação opcional: **clientes/produtos/serviços (CSV)**

3. **Equipe e permissões**
   - Convidar usuários (e-mail)
   - Definir papéis (Admin, Fiscal, Financeiro, Leitura/Contador)

4. **Primeira emissão**
   - **NF-e** (exemplo padrão): Cliente → Itens → Pagamento → Revisão → Transmissão
   - Resultado: **Autorizada** (PDF/enviar) ou **Rejeitada** (mensagem + ação sugerida)

5. **Financeiro básico**
   - Contas a receber criadas automaticamente quando a venda é a prazo
   - Baixas por Pix/Cartão/Boleto/Dinheiro
   - Fluxo de caixa simples (entradas/saídas)

6. **Relatórios e rotinas**
   - Faturamento do mês e **12 meses** (limite do Simples)
   - XMLs e **exportação para o contador**
   - Alertas: certificado vencendo, pendências de emissão, rejeições

---

## 🧩 Esboço estrutural (wireframe textual – Nível 1)

```text
[Login]
  → Selecionar Organização (se houver várias)
  ↓
[Dashboard do Tenant]
  → Cards de pendência: "Concluir Onboarding", "Subir Certificado", "Emita sua 1ª nota"
  ↓
[Onboarding]
  1) Dados da Empresa (CNPJ/IE/IM/Endereço)
  2) Certificado A1 + senha  → [Testar SEFAZ]
  3) Séries/Numeração (NF-e/NFC-e/NFS-e)
  4) Fiscal (Simples, CFOP/CSOSN/NCM/ISS)
  5) Importar Clientes/Produtos/Serviços (opcional)
  → [Concluir]
  ↓
[Equipe]
  → Convidar usuários (Admin/Fiscal/Financeiro/Leitura)
  ↓
[Emissão - NF-e]
  → Cliente → Itens → Pagamento → Revisão → [Transmitir]
  ↓
[Resultado]
  → Autorizada: PDF / Enviar / Histórico
  → Rejeitada: Mensagem + Voltar para etapa
  ↓
[Financeiro]
  → Contas a Receber (automático se a prazo)
  → Baixas (Pix/Cartão/Boleto/Dinheiro)
  → Fluxo de Caixa

🧭 Jornada 2 — Administrador da Empresa Multioperacional (NF-e, NFC-e e NFS-e)

🎯 Objetivo

Permitir que o Administrador da Empresa (Tenant) configure seu ambiente fiscal para emitir um ou mais tipos de documentos fiscais com o mesmo CNPJ, conforme o modelo de negócio da empresa (comércio, serviços ou ambos).

🧱 Etapas principais

Login e seleção de organização (tenant)

Verificação de permissão e status de onboarding.

Assistente de Onboarding Fiscal Unificado

Cadastro da empresa: CNPJ, IE, IM, endereço, regime tributário.

Upload do certificado A1 e senha.

Seleção dos módulos fiscais que serão utilizados:

✅ NF-e — Nota Fiscal Eletrônica (produtos, modelo 55)

✅ NFC-e — Nota Fiscal de Consumidor Eletrônica (PDV, modelo 65)

✅ NFS-e — Nota Fiscal de Serviços Eletrônica (municipal)

Para cada módulo ativado:

Configuração específica (séries, numeração, credenciais).

Teste de comunicação (SEFAZ estadual ou prefeitura).

Conclusão do onboarding.

Equipe e permissões

Convidar usuários (Fiscal, Financeiro, PDV, Serviços, Leitura).

Emissão

O sistema disponibiliza os três fluxos:

NF-e → vendas de produtos (atacado, indústria).

NFC-e → vendas presenciais (PDV).

NFS-e → prestação de serviços (municipal).

Cada emissão segue seu respectivo fluxo e validações.

Financeiro e relatórios unificados

Contas a receber unificadas.

Relatórios por tipo de nota (produtos, serviços, PDV).

Exportações fiscais (SPED, XMLs, ISS, etc.).


