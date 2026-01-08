Documentação do Motor Fiscal (NFe, NFCe, NFSe)
1. Visão Geral
Este documento descreve a arquitetura do motor fiscal do sistema, projetado para operação Multi-Tenant com foco em Suporte Zero e conformidade com a Reforma Tributária de 2026.

2. Arquitetura de Dados (PostgreSQL)
O ciclo de vida fiscal é sustentado por 5 pilares de dados:

A. Configurações Mestres (empresa & nfceconfig)
Certificado Digital: Armazenado em Base64 na tabela empresa para permitir assinatura em nuvem.

CSC (Código de Segurança do Contribuinte): Gerenciado na nfceconfig para Goiás e SVRS.

Ambiente: Controle individual por estabelecimento (Homologação vs. Produção).

B. Inteligência de Erros (DicionarioFiscal)
Tabela global que mapeia códigos de rejeição da SEFAZ para mensagens amigáveis e ações corretivas.

Objetivo: Permitir que o usuário resolva problemas de cadastro (ex: NCM errado ou CSC inválido) sem abrir chamados.

C. Snapshot de Vendas (nf & nfitem)
Imutabilidade: Os dados fiscais (PIS, COFINS, ICMS, IBS, CBS) são gravados no item no momento da venda, garantindo integridade histórica mesmo se o cadastro do produto mudar.

Armazenamento de XML: O conteúdo integral é salvo no banco (xml_conteudo) utilizando a tecnologia TOAST do Postgres para máxima performance.

3. Fluxo de Emissão "Suporte Zero"
O processo de emissão segue o seguinte fluxo lógico no Backend:

Geração: O sistema monta o XML base com os dados de nf e nfitem.

Assinatura: O NfceService busca o certificado Base64 do Tenant, assina e gera o Hash SHA-1 para o QR Code.

Transmissão:

Sucesso (Status 100): Grava a chave_acesso e o protocolo_autorizacao.

Erro de Validação: O FiscalService consulta o DicionarioFiscal, traduz o erro e exibe a solução ao usuário.

Erro de Rede (Timeout): O sistema ativa automaticamente o tp_emis = 9 (Contingência Offline) para não travar o PDV.

4. Estrutura de Tabelas (DDL)
SQL

-- Principais tabelas do motor fiscal
- DicionarioFiscal: Tradução de erros (Global)
- nfceconfig: Configurações de Token e CSC (Por Estabelecimento)
- nf: Cabeçalho do documento, XML e Status
- nfitem: Snapshot tributário por item (Snapshot PIS/COFINS/IBS/CBS)
5. Serviços do Sistema (C# / .NET)
IFiscalService
Responsável pela lógica pesada de cálculo e tradução.

TraduzirErroFiscal(int codigo, string modelo): Busca no cache/banco a solução para o problema.

MontarUrlQRCode(...): Gera a URL de consulta para GO, RS e outros estados.

BackgroundService (Zelador Fiscal)
Serviço em segundo plano que monitora notas com status CONTINGENCIA.

Frequência: Executado a cada 10 minutos.

Ação: Tenta transmitir notas offline assim que a conexão com a SEFAZ é restabelecida.

6. Próximos Passos e Roadmap
[ ] Implementação de logs de auditoria por Tenant.

[ ] Dashboards de saúde fiscal (Top rejeições por cliente).

[ ] Alertas de vencimento de Certificado Digital (30 dias de antecedência).