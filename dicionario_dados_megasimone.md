# Dicionário de Dados — MegasimOne
> Gerado automaticamente a partir do dump PostgreSQL `megasimonerenamebackup.sql` em **2025-12-23 16:21:35**.

## Convenções
- **Nulo?**: `Não` = `NOT NULL`, `Sim` = permite `NULL`.
- **Default**: expressão `DEFAULT` (quando existir).
- **Chaves/Restrições**: indica PK/UK/FK (quando aplicável).

<details>
<summary><b>Índice de tabelas (245)</b></summary>

- [public."__EFMigrationsHistory"](#publicefmigrationshistory)
- [public."AspNetRoleClaims"](#publicaspnetroleclaims)
- [public."AspNetRoles"](#publicaspnetroles)
- [public."AspNetUserClaims"](#publicaspnetuserclaims)
- [public."AspNetUserLogins"](#publicaspnetuserlogins)
- [public."AspNetUserRoles"](#publicaspnetuserroles)
- [public."AspNetUsers"](#publicaspnetusers)
- [public."AspNetUserTokens"](#publicaspnetusertokens)
- [public."OpenIddictApplications"](#publicopeniddictapplications)
- [public."OpenIddictAuthorizations"](#publicopeniddictauthorizations)
- [public."OpenIddictScopes"](#publicopeniddictscopes)
- [public."OpenIddictTokens"](#publicopeniddicttokens)
- [public."Tenants"](#publictenants)
- [public."UserTenantRoles"](#publicusertenantroles)
- [public."UserTenants"](#publicusertenants)
- [public.agencia](#publicagencia)
- [public.aliquota_uf](#publicaliquotauf)
- [public.animal](#publicanimal)
- [public.atendimento](#publicatendimento)
- [public.atendimentoproduto](#publicatendimentoproduto)
- [public.atendimentoservico](#publicatendimentoservico)
- [public.atividadefisica](#publicatividadefisica)
- [public.atividadefisicalocal](#publicatividadefisicalocal)
- [public.auditoria](#publicauditoria)
- [public.auditoria_fiscal_template](#publicauditoriafiscaltemplate)
- [public.banco](#publicbanco)
- [public.boleto](#publicboleto)
- [public.caixadia](#publiccaixadia)
- [public.caixadiaitem](#publiccaixadiaitem)
- [public.caixatesoraria](#publiccaixatesoraria)
- [public.caixatesorariaitem](#publiccaixatesorariaitem)
- [public.cartacorrecao](#publiccartacorrecao)
- [public.cartaoadm](#publiccartaoadm)
- [public.cartaobarra](#publiccartaobarra)
- [public.cartaopedido](#publiccartaopedido)
- [public.ccusto](#publicccusto)
- [public.cep](#publiccep)
- [public.certificadoa1](#publiccertificadoa1)
- [public.cfop](#publiccfop)
- [public.cfopuf](#publiccfopuf)
- [public.chamado](#publicchamado)
- [public.cheque](#publiccheque)
- [public.cliente](#publiccliente)
- [public.cliente_perfil_fiscal](#publicclienteperfilfiscal)
- [public.clientesaldo](#publicclientesaldo)
- [public.clientevenda](#publicclientevenda)
- [public.comanda](#publiccomanda)
- [public.comandaitem](#publiccomandaitem)
- [public.comissao](#publiccomissao)
- [public.comissaoitem](#publiccomissaoitem)
- [public.comissaoparam](#publiccomissaoparam)
- [public.conta](#publicconta)
- [public.contacorrente](#publiccontacorrente)
- [public.contrato](#publiccontrato)
- [public.contratopessoa](#publiccontratopessoa)
- [public.controleperda](#publiccontroleperda)
- [public.controleperdaitem](#publiccontroleperdaitem)
- [public.csosn](#publiccsosn)
- [public.cst](#publiccst)
- [public.cupom](#publiccupom)
- [public.descr](#publicdescr)
- [public.dig_sistemaoperador](#publicdigsistemaoperador)
- [public.dom_aliquota_icms_go](#publicdomaliquotaicmsgo)
- [public.dom_cclass_tributaria](#publicdomcclasstributaria)
- [public.dom_ccredpres_tributo](#publicdomccredprestributo)
- [public.dom_cfop](#publicdomcfop)
- [public.dom_conta_contabil_externa](#publicdomcontacontabilexterna)
- [public.dom_cst_cofins](#publicdomcstcofins)
- [public.dom_cst_icms](#publicdomcsticms)
- [public.dom_cst_pis](#publicdomcstpis)
- [public.dom_cst_pis_cofins](#publicdomcstpiscofins)
- [public.dom_cst_tributo](#publicdomcsttributo)
- [public.dom_detalhamento_pis_cofins_produto](#publicdomdetalhamentopiscofinsproduto)
- [public.dom_fiscal_tipo_lancamento_ibs](#publicdomfiscaltipolancamentoibs)
- [public.dom_icms_grupo](#publicdomicmsgrupo)
- [public.dom_icms_grupo_uf](#publicdomicmsgrupouf)
- [public.dom_icms_interestadual_regra](#publicdomicmsinterestadualregra)
- [public.dom_icms_interno_padrao](#publicdomicmsinternopadrao)
- [public.dom_ncm](#publicdomncm)
- [public.dom_operacao_fiscal](#publicdomoperacaofiscal)
- [public.dom_operacao_fiscal_icms](#publicdomoperacaofiscalicms)
- [public.dom_origem_mercadoria](#publicdomorigemmercadoria)
- [public.dom_perfil_credito_ibs_cbs](#publicdomperfilcreditoibscbs)
- [public.dom_regime_rfb_empresa](#publicdomregimerfbempresa)
- [public.dom_regime_tributario_cliente](#publicdomregimetributariocliente)
- [public.dom_segmento_cliente](#publicdomsegmentocliente)
- [public.dom_sn_csosn](#publicdomsncsosn)
- [public.dom_sn_regime_icms](#publicdomsnregimeicms)
- [public.dom_tipo_contribuinte_ibs](#publicdomtipocontribuinteibs)
- [public.dom_tipo_item_fiscal](#publicdomtipoitemfiscal)
- [public.eai](#publiceai)
- [public.email](#publicemail)
- [public.emailconfig](#publicemailconfig)
- [public.empres](#publicempres)
- [public.empresa](#publicempresa)
- [public.empresaparametro](#publicempresaparametro)
- [public.endereco](#publicendereco)
- [public.entradaestoque](#publicentradaestoque)
- [public.entradaestoqueitem](#publicentradaestoqueitem)
- [public.entrega](#publicentrega)
- [public.equipamento](#publicequipamento)
- [public.equipe](#publicequipe)
- [public.erro](#publicerro)
- [public.estabelecimento](#publicestabelecimento)
- [public.estabelecimento_regime_tributario](#publicestabelecimentoregimetributario)
- [public.estabelecimentoacesso](#publicestabelecimentoacesso)
- [public.estabvendedor](#publicestabvendedor)
- [public.estoque](#publicestoque)
- [public.estoquefornec](#publicestoquefornec)
- [public.estoquehistorico](#publicestoquehistorico)
- [public.estoquetransf](#publicestoquetransf)
- [public.evento](#publicevento)
- [public.familiaproduto](#publicfamiliaproduto)
- [public.faturaproduto](#publicfaturaproduto)
- [public.finac](#publicfinac)
- [public.finacitem](#publicfinacitem)
- [public.financeironf](#publicfinanceironf)
- [public.fiscal_frase_intencao](#publicfiscalfraseintencao)
- [public.fiscal_frase_padrao](#publicfiscalfrasepadrao)
- [public.fiscal_frase_padrao_slot](#publicfiscalfrasepadraoslot)
- [public.fiscal_frase_sinonimo_slot](#publicfiscalfrasesinonimoslot)
- [public.fiscal_mapeamento_contabil_ibs](#publicfiscalmapeamentocontabilibs)
- [public.fiscal_template](#publicfiscaltemplate)
- [public.fiscal_template_pendente](#publicfiscaltemplatependente)
- [public.fiscal_template_regra](#publicfiscaltemplateregra)
- [public.fone](#publicfone)
- [public.formapagto](#publicformapagto)
- [public.fornecedor](#publicfornecedor)
- [public.fornecedorcomprador](#publicfornecedorcomprador)
- [public.ibge](#publicibge)
- [public.ibptax](#publicibptax)
- [public.ibs_apuracao_periodo](#publicibsapuracaoperiodo)
- [public.ibs_credito_lancamento](#publicibscreditolancamento)
- [public.ie](#publicie)
- [public.im](#publicim)
- [public.importacao_clientes](#publicimportacaoclientes)
- [public.imprel](#publicimprel)
- [public.inventario](#publicinventario)
- [public.inventariorel](#publicinventariorel)
- [public.itemlancamento](#publicitemlancamento)
- [public.lancamento](#publiclancamento)
- [public.lgpd_base_legal](#publiclgpdbaselegal)
- [public.lgpd_consentimento](#publiclgpdconsentimento)
- [public.lgpd_finalidade_tratamento](#publiclgpdfinalidadetratamento)
- [public.lgpd_log_anonimizacao](#publiclgpdloganonimizacao)
- [public.lgpd_requisicao_titular](#publiclgpdrequisicaotitular)
- [public.lgpd_status_requisicao](#publiclgpdstatusrequisicao)
- [public.lgpd_tipo_requisicao](#publiclgpdtiporequisicao)
- [public.mensagemsefaz](#publicmensagemsefaz)
- [public.menu](#publicmenu)
- [public.mfa010](#publicmfa010)
- [public.mfi010](#publicmfi010)
- [public.mftclasfistri](#publicmftclasfistri)
- [public.mp](#publicmp)
- [public.mtacidade](#publicmtacidade)
- [public.mtauf](#publicmtauf)
- [public.mtsittribu](#publicmtsittribu)
- [public.nf](#publicnf)
- [public.nfceconfig](#publicnfceconfig)
- [public.nfeconfig](#publicnfeconfig)
- [public.nfemotivoresultado](#publicnfemotivoresultado)
- [public.nfitem](#publicnfitem)
- [public.nfseconfig](#publicnfseconfig)
- [public.notaentrada](#publicnotaentrada)
- [public.notaentradaitem](#publicnotaentradaitem)
- [public.obs](#publicobs)
- [public.obsentrega](#publicobsentrega)
- [public.os](#publicos)
- [public.osapontamento](#publicosapontamento)
- [public.ospeca](#publicospeca)
- [public.ospedido](#publicospedido)
- [public.osrel](#publicosrel)
- [public.osrelitem](#publicosrelitem)
- [public.osservico](#publicosservico)
- [public.ostarefa](#publicostarefa)
- [public.osveiceqp](#publicosveiceqp)
- [public.osveiculo](#publicosveiculo)
- [public.pedido](#publicpedido)
- [public.pedido_hora](#publicpedidohora)
- [public.pedidocomanda](#publicpedidocomanda)
- [public.pedidocompra](#publicpedidocompra)
- [public.pedidocompraitem](#publicpedidocompraitem)
- [public.pedidoencomenda](#publicpedidoencomenda)
- [public.pedidoentrega](#publicpedidoentrega)
- [public.pedidofatura](#publicpedidofatura)
- [public.pedidoitem](#publicpedidoitem)
- [public.pedidoitemobs](#publicpedidoitemobs)
- [public.pedidonf](#publicpedidonf)
- [public.pedidoobs](#publicpedidoobs)
- [public.pedidotemp](#publicpedidotemp)
- [public.pedidotempitem](#publicpedidotempitem)
- [public.pedidotime](#publicpedidotime)
- [public.permissao](#publicpermissao)
- [public.pessoa](#publicpessoa)
- [public.pessoaendereco](#publicpessoaendereco)
- [public.pessoatipo](#publicpessoatipo)
- [public.plano](#publicplano)
- [public.posicaoestoque](#publicposicaoestoque)
- [public.producaocorte](#publicproducaocorte)
- [public.producaocorteitem](#publicproducaocorteitem)
- [public.producaoperda](#publicproducaoperda)
- [public.producaoperdavenda](#publicproducaoperdavenda)
- [public.produto](#publicproduto)
- [public.produto_regra_fiscal](#publicprodutoregrafiscal)
- [public.produto_regra_fiscal_icms_piscofins](#publicprodutoregrafiscalicmspiscofins)
- [public.produtoempresa](#publicprodutoempresa)
- [public.produtofornecedor](#publicprodutofornecedor)
- [public.produtolote](#publicprodutolote)
- [public.produtopromocao](#publicprodutopromocao)
- [public.programa](#publicprograma)
- [public.registroproducao](#publicregistroproducao)
- [public.registroproducaoitem](#publicregistroproducaoitem)
- [public.rel_atendente](#publicrelatendente)
- [public.rel_cli_completo](#publicrelclicompleto)
- [public.rel_cx_tes](#publicrelcxtes)
- [public.relacaoremessa](#publicrelacaoremessa)
- [public.rellibera](#publicrellibera)
- [public.relvenda](#publicrelvenda)
- [public.rg](#publicrg)
- [public.sa1010](#publicsa1010)
- [public.sb1010](#publicsb1010)
- [public.se1010](#publicse1010)
- [public.situacao](#publicsituacao)
- [public.stg_cfop_csv](#publicstgcfopcsv)
- [public.stg_ncm_csv](#publicstgncmcsv)
- [public.tabelapreco](#publictabelapreco)
- [public.tabelaprecoitem](#publictabelaprecoitem)
- [public.tabncm](#publictabncm)
- [public.tabprecocomissao](#publictabprecocomissao)
- [public.taxamarkup](#publictaxamarkup)
- [public.tenant_plano](#publictenantplano)
- [public.tenant_template_fiscal](#publictenanttemplatefiscal)
- [public.tipocliente](#publictipocliente)
- [public.tipoentrada](#publictipoentrada)
- [public.tipovenda](#publictipovenda)
- [public.transportadora](#publictransportadora)
- [public.transportadoracomprador](#publictransportadoracomprador)
- [public.trocaproduto](#publictrocaproduto)
- [public.turno](#publicturno)
- [public.uf](#publicuf)
- [public.usuario](#publicusuario)
- [public.veiculo](#publicveiculo)
- [public.vendacusto](#publicvendacusto)
- [public.vendedor](#publicvendedor)
- [public.vendedortabpreco](#publicvendedortabpreco)

</details>

## public."__EFMigrationsHistory"
**PK**: `"PK___EFMigrationsHistory"` (MigrationId)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `MigrationId` | `character varying(150)` | Não | `` | PK |  |
| `ProductVersion` | `character varying(32)` | Não | `` |  |  |

## public."AspNetRoleClaims"
**PK**: `"PK_AspNetRoleClaims"` (Id)

**Foreign Keys (FK)**:
- `"FK_AspNetRoleClaims_AspNetRoles_RoleId"`: (RoleId) → public."AspNetRoles"(Id) ON DELETE CASCADE

**Índices**:
- `"IX_AspNetRoleClaims_RoleId"`: ("RoleId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `integer` | Não | `` | PK |  |
| `RoleId` | `uuid` | Não | `` | FK→public."AspNetRoles"(Id) |  |
| `ClaimType` | `text` | Sim | `` |  |  |
| `ClaimValue` | `text` | Sim | `` |  |  |

## public."AspNetRoles"
**PK**: `"PK_AspNetRoles"` (Id)

**Índices**:
- `"RoleNameIndex"`: UNIQUE ("NormalizedName") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `uuid` | Não | `` | PK |  |
| `Description` | `text` | Sim | `` |  |  |
| `Name` | `character varying(256)` | Sim | `` |  |  |
| `NormalizedName` | `character varying(256)` | Sim | `` |  |  |
| `ConcurrencyStamp` | `text` | Sim | `` |  |  |

## public."AspNetUserClaims"
**PK**: `"PK_AspNetUserClaims"` (Id)

**Foreign Keys (FK)**:
- `"FK_AspNetUserClaims_AspNetUsers_UserId"`: (UserId) → public."AspNetUsers"(Id) ON DELETE CASCADE

**Índices**:
- `"IX_AspNetUserClaims_UserId"`: ("UserId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `integer` | Não | `` | PK |  |
| `UserId` | `uuid` | Não | `` | FK→public."AspNetUsers"(Id) |  |
| `ClaimType` | `text` | Sim | `` |  |  |
| `ClaimValue` | `text` | Sim | `` |  |  |

## public."AspNetUserLogins"
**PK**: `"PK_AspNetUserLogins"` (LoginProvider, ProviderKey)

**Foreign Keys (FK)**:
- `"FK_AspNetUserLogins_AspNetUsers_UserId"`: (UserId) → public."AspNetUsers"(Id) ON DELETE CASCADE

**Índices**:
- `"IX_AspNetUserLogins_UserId"`: ("UserId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `LoginProvider` | `text` | Não | `` | PK |  |
| `ProviderKey` | `text` | Não | `` | PK |  |
| `ProviderDisplayName` | `text` | Sim | `` |  |  |
| `UserId` | `uuid` | Não | `` | FK→public."AspNetUsers"(Id) |  |

## public."AspNetUserRoles"
**PK**: `"PK_AspNetUserRoles"` (UserId, RoleId)

**Foreign Keys (FK)**:
- `"FK_AspNetUserRoles_AspNetRoles_RoleId"`: (RoleId) → public."AspNetRoles"(Id) ON DELETE CASCADE
- `"FK_AspNetUserRoles_AspNetUsers_UserId"`: (UserId) → public."AspNetUsers"(Id) ON DELETE CASCADE

**Índices**:
- `"IX_AspNetUserRoles_RoleId"`: ("RoleId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `UserId` | `uuid` | Não | `` | PK · FK→public."AspNetUsers"(Id) |  |
| `RoleId` | `uuid` | Não | `` | PK · FK→public."AspNetRoles"(Id) |  |

## public."AspNetUsers"
**PK**: `"PK_AspNetUsers"` (Id)

**Índices**:
- `"EmailIndex"`: ("NormalizedEmail") USING btree
- `"UserNameIndex"`: UNIQUE ("NormalizedUserName") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `uuid` | Não | `` | PK |  |
| `FullName` | `text` | Sim | `` |  |  |
| `IsSuperAdmin` | `boolean` | Não | `` |  |  |
| `UserName` | `character varying(256)` | Sim | `` |  |  |
| `NormalizedUserName` | `character varying(256)` | Sim | `` |  |  |
| `Email` | `character varying(256)` | Sim | `` |  |  |
| `NormalizedEmail` | `character varying(256)` | Sim | `` |  |  |
| `EmailConfirmed` | `boolean` | Não | `` |  |  |
| `PasswordHash` | `text` | Sim | `` |  |  |
| `SecurityStamp` | `text` | Sim | `` |  |  |
| `ConcurrencyStamp` | `text` | Sim | `` |  |  |
| `PhoneNumber` | `text` | Sim | `` |  |  |
| `PhoneNumberConfirmed` | `boolean` | Não | `` |  |  |
| `TwoFactorEnabled` | `boolean` | Não | `` |  |  |
| `LockoutEnd` | `timestamp with time zone` | Sim | `` |  |  |
| `LockoutEnabled` | `boolean` | Não | `` |  |  |
| `AccessFailedCount` | `integer` | Não | `` |  |  |

## public."AspNetUserTokens"
**PK**: `"PK_AspNetUserTokens"` (UserId, LoginProvider, Name)

**Foreign Keys (FK)**:
- `"FK_AspNetUserTokens_AspNetUsers_UserId"`: (UserId) → public."AspNetUsers"(Id) ON DELETE CASCADE

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `UserId` | `uuid` | Não | `` | PK · FK→public."AspNetUsers"(Id) |  |
| `LoginProvider` | `text` | Não | `` | PK |  |
| `Name` | `text` | Não | `` | PK |  |
| `Value` | `text` | Sim | `` |  |  |

## public."OpenIddictApplications"
**PK**: `"PK_OpenIddictApplications"` (Id)

**Índices**:
- `"IX_OpenIddictApplications_ClientId"`: UNIQUE ("ClientId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `text` | Não | `` | PK |  |
| `ApplicationType` | `character varying(50)` | Sim | `` |  |  |
| `ClientId` | `character varying(100)` | Sim | `` |  |  |
| `ClientSecret` | `text` | Sim | `` |  |  |
| `ClientType` | `character varying(50)` | Sim | `` |  |  |
| `ConcurrencyToken` | `character varying(50)` | Sim | `` |  |  |
| `ConsentType` | `character varying(50)` | Sim | `` |  |  |
| `DisplayName` | `text` | Sim | `` |  |  |
| `DisplayNames` | `text` | Sim | `` |  |  |
| `JsonWebKeySet` | `text` | Sim | `` |  |  |
| `Permissions` | `text` | Sim | `` |  |  |
| `PostLogoutRedirectUris` | `text` | Sim | `` |  |  |
| `Properties` | `text` | Sim | `` |  |  |
| `RedirectUris` | `text` | Sim | `` |  |  |
| `Requirements` | `text` | Sim | `` |  |  |
| `Settings` | `text` | Sim | `` |  |  |

## public."OpenIddictAuthorizations"
**PK**: `"PK_OpenIddictAuthorizations"` (Id)

**Foreign Keys (FK)**:
- `"FK_OpenIddictAuthorizations_OpenIddictApplications_Application~"`: (ApplicationId) → public."OpenIddictApplications"(Id)

**Índices**:
- `"IX_OpenIddictAuthorizations_ApplicationId_Status_Subject_Type"`: ("ApplicationId", "Status", "Subject", "Type") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `text` | Não | `` | PK |  |
| `ApplicationId` | `text` | Sim | `` | FK→public."OpenIddictApplications"(Id) |  |
| `ConcurrencyToken` | `character varying(50)` | Sim | `` |  |  |
| `CreationDate` | `timestamp with time zone` | Sim | `` |  |  |
| `Properties` | `text` | Sim | `` |  |  |
| `Scopes` | `text` | Sim | `` |  |  |
| `Status` | `character varying(50)` | Sim | `` |  |  |
| `Subject` | `character varying(400)` | Sim | `` |  |  |
| `Type` | `character varying(50)` | Sim | `` |  |  |

## public."OpenIddictScopes"
**PK**: `"PK_OpenIddictScopes"` (Id)

**Índices**:
- `"IX_OpenIddictScopes_Name"`: UNIQUE ("Name") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `text` | Não | `` | PK |  |
| `ConcurrencyToken` | `character varying(50)` | Sim | `` |  |  |
| `Description` | `text` | Sim | `` |  |  |
| `Descriptions` | `text` | Sim | `` |  |  |
| `DisplayName` | `text` | Sim | `` |  |  |
| `DisplayNames` | `text` | Sim | `` |  |  |
| `Name` | `character varying(200)` | Sim | `` |  |  |
| `Properties` | `text` | Sim | `` |  |  |
| `Resources` | `text` | Sim | `` |  |  |

## public."OpenIddictTokens"
**PK**: `"PK_OpenIddictTokens"` (Id)

**Foreign Keys (FK)**:
- `"FK_OpenIddictTokens_OpenIddictApplications_ApplicationId"`: (ApplicationId) → public."OpenIddictApplications"(Id)
- `"FK_OpenIddictTokens_OpenIddictAuthorizations_AuthorizationId"`: (AuthorizationId) → public."OpenIddictAuthorizations"(Id)

**Índices**:
- `"IX_OpenIddictTokens_ApplicationId_Status_Subject_Type"`: ("ApplicationId", "Status", "Subject", "Type") USING btree
- `"IX_OpenIddictTokens_AuthorizationId"`: ("AuthorizationId") USING btree
- `"IX_OpenIddictTokens_ReferenceId"`: UNIQUE ("ReferenceId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `text` | Não | `` | PK |  |
| `ApplicationId` | `text` | Sim | `` | FK→public."OpenIddictApplications"(Id) |  |
| `AuthorizationId` | `text` | Sim | `` | FK→public."OpenIddictAuthorizations"(Id) |  |
| `ConcurrencyToken` | `character varying(50)` | Sim | `` |  |  |
| `CreationDate` | `timestamp with time zone` | Sim | `` |  |  |
| `ExpirationDate` | `timestamp with time zone` | Sim | `` |  |  |
| `Payload` | `text` | Sim | `` |  |  |
| `Properties` | `text` | Sim | `` |  |  |
| `RedemptionDate` | `timestamp with time zone` | Sim | `` |  |  |
| `ReferenceId` | `character varying(100)` | Sim | `` |  |  |
| `Status` | `character varying(50)` | Sim | `` |  |  |
| `Subject` | `character varying(400)` | Sim | `` |  |  |
| `Type` | `character varying(150)` | Sim | `` |  |  |

## public."Tenants"
**PK**: `"PK_Tenants"` (Id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `Id` | `uuid` | Não | `` | PK |  |
| `Name` | `character varying(200)` | Não | `` |  |  |
| `Code` | `character varying(50)` | Sim | `` |  |  |
| `IsActive` | `boolean` | Não | `true` |  |  |
| `CreatedAtUtc` | `timestamp with time zone` | Não | `(now() AT TIME ZONE 'UTC'::text)` |  |  |
| `UpdatedAtUtc` | `timestamp with time zone` | Sim | `` |  |  |

## public."UserTenantRoles"
**PK**: `"PK_UserTenantRoles"` (UserId, TenantId, RoleName)

**Foreign Keys (FK)**:
- `"FK_UserTenantRoles_AspNetUsers_UserId"`: (UserId) → public."AspNetUsers"(Id) ON DELETE CASCADE
- `"FK_UserTenantRoles_Tenants_TenantId"`: (TenantId) → public."Tenants"(Id) ON DELETE CASCADE

**Índices**:
- `"IX_UserTenantRoles_TenantId"`: ("TenantId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `UserId` | `uuid` | Não | `` | PK · FK→public."AspNetUsers"(Id) |  |
| `TenantId` | `uuid` | Não | `` | PK · FK→public."Tenants"(Id) |  |
| `RoleName` | `character varying(100)` | Não | `` | PK |  |
| `CreatedAtUtc` | `timestamp with time zone` | Não | `(now() AT TIME ZONE 'UTC'::text)` |  |  |

## public."UserTenants"
**PK**: `"PK_UserTenants"` (UserId, TenantId)

**Foreign Keys (FK)**:
- `"FK_UserTenants_AspNetUsers_UserId"`: (UserId) → public."AspNetUsers"(Id) ON DELETE CASCADE
- `"FK_UserTenants_Tenants_TenantId"`: (TenantId) → public."Tenants"(Id) ON DELETE CASCADE

**Índices**:
- `"IX_UserTenants_TenantId"`: ("TenantId") USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `UserId` | `uuid` | Não | `` | PK · FK→public."AspNetUsers"(Id) |  |
| `TenantId` | `uuid` | Não | `` | PK · FK→public."Tenants"(Id) |  |
| `IsDefault` | `boolean` | Não | `false` |  |  |
| `CreatedAtUtc` | `timestamp with time zone` | Não | `(now() AT TIME ZONE 'UTC'::text)` |  |  |

## public.agencia
**PK**: `pk_agencia` (tenant_id, agencia_id)

**Foreign Keys (FK)**:
- `fk_agencia_banco`: (tenant_id, banco_id) → public.banco(tenant_id, banco_id)
- `fk_agencia_endereco`: (tenant_id, endereco_id) → public.endereco(tenant_id, endereco_id)

**Índices**:
- `idx_agencia_tenant_id_banco_id`: (tenant_id, banco_id) USING btree
- `idx_agencia_tenant_id_endereco_id`: (tenant_id, endereco_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.banco(tenant_id); public.endereco(tenant_id) |  |
| `numr_agencia` | `character varying(10)` | Não | `` |  |  |
| `codg_banco` | `bigint` | Não | `` |  |  |
| `nome_agencia` | `character varying(100)` | Não | `` |  |  |
| `agencia_id` | `bigint` | Não | `` | PK |  |
| `banco_id` | `bigint` | Não | `` | FK→public.banco(banco_id) |  |
| `endereco_id` | `bigint` | Sim | `` | FK→public.endereco(endereco_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.aliquota_uf
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_aliquota_uf_cfopuf`: (tenant_id, cfopuf_id) → public.cfopuf(tenant_id, cfopuf_id)

**Índices**:
- `idx_aliquota_uf_tenant_id_cfopuf_id`: (tenant_id, cfopuf_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.cfopuf(tenant_id) |  |
| `cfopuf_id` | `bigint` | Sim | `` | FK→public.cfopuf(cfopuf_id) |  |
| `cst_icms` | `character varying(3)` | Sim | `` |  |  |
| `aliq_icms_dentro` | `integer` | Não | `` |  |  |
| `aliq_icms_fora` | `integer` | Não | `` |  |  |
| `cst_pis` | `character varying(3)` | Sim | `` |  |  |
| `aliq_pis` | `numeric(5,4)` | Sim | `` |  |  |
| `cst_cofins` | `character varying(3)` | Sim | `` |  |  |
| `aliq_cofins` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_base_reduz` | `numeric(5,4)` | Sim | `` |  |  |
| `cst_orig_icms` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.animal
**PK**: `pk_animal` (tenant_id, animalid)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `animalid` | `bigint` | Não | `` | PK |  |
| `clienteid` | `bigint` | Não | `` |  |  |
| `nome` | `character varying(50)` | Não | `` |  |  |
| `dtnasc` | `date` | Sim | `` |  |  |
| `peso` | `numeric(4,3)` | Sim | `` |  |  |
| `especieid` | `bigint` | Sim | `` |  |  |
| `racaid` | `bigint` | Sim | `` |  |  |
| `corid` | `bigint` | Sim | `` |  |  |
| `pelagemid` | `bigint` | Sim | `` |  |  |
| `porteid` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.atendimento
**PK**: `pk_atendimento` (tenant_id, atendimentoid)

**Foreign Keys (FK)**:
- `fk_atendimento_animal`: (tenant_id, animalid) → public.animal(tenant_id, animalid)
- `fk_atendimento_cliente`: (tenant_id, clienteid) → public.cliente(tenant_id, cliente_id)

**Índices**:
- `idx_atendimento_tenant_id_animalid`: (tenant_id, animalid) USING btree
- `idx_atendimento_tenant_id_clienteid`: (tenant_id, clienteid) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.animal(tenant_id); public.cliente(tenant_id) |  |
| `atendimentoid` | `bigint` | Não | `` | PK |  |
| `clienteid` | `bigint` | Não | `` | FK→public.cliente(cliente_id) |  |
| `animalid` | `bigint` | Não | `` | FK→public.animal(animalid) |  |
| `dtatendimento` | `timestamp without time zone` | Não | `` |  |  |
| `peso` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.atendimentoproduto
**PK**: `pk_atendimentoproduto` (tenant_id, atendimentoprodutoid, seqid)

**Foreign Keys (FK)**:
- `fk_atendimentoproduto_atendimento`: (tenant_id, atendimentoid) → public.atendimento(tenant_id, atendimentoid)
- `fk_atendimentoproduto_produto`: (tenant_id, produtoid) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_atendimentoproduto_tenant_id_atendimentoid`: (tenant_id, atendimentoid) USING btree
- `idx_atendimentoproduto_tenant_id_produtoid`: (tenant_id, produtoid) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.atendimento(tenant_id); public.produto(tenant_id) |  |
| `atendimentoprodutoid` | `bigint` | Não | `` | PK |  |
| `seqid` | `bigint` | Não | `` | PK |  |
| `atendimentoid` | `bigint` | Não | `` | FK→public.atendimento(atendimentoid) |  |
| `produtoid` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `valoritem` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.atendimentoservico
**PK**: `pk_atendimentoservico` (tenant_id, atendimentoservicoid, seqid)

**Foreign Keys (FK)**:
- `fk_atendimentoservico_atendimento`: (tenant_id, atendimentoid) → public.atendimento(tenant_id, atendimentoid)

**Índices**:
- `idx_atendimentoservico_tenant_id_atendimentoid`: (tenant_id, atendimentoid) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.atendimento(tenant_id) |  |
| `atendimentoservicoid` | `bigint` | Não | `` | PK |  |
| `seqid` | `bigint` | Não | `` | PK |  |
| `atendimentoid` | `bigint` | Não | `` | FK→public.atendimento(atendimentoid) |  |
| `servicoid` | `bigint` | Não | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `valoritem` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.atividadefisica
**PK**: `pk_atividadefisica` (tenant_id, atividadefisica_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `atividadefisica_id` | `bigint` | Não | `` | PK |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.atividadefisicalocal
**PK**: `pk_atividadefisicalocal` (tenant_id, atividadefisicalocal_id)

**Foreign Keys (FK)**:
- `fk_atividadefisicalocal_atividadefisica`: (tenant_id, atividadefisica_id) → public.atividadefisica(tenant_id, atividadefisica_id)

**Índices**:
- `idx_atividadefisicalocal_tenant_id_atividadefisica_id`: (tenant_id, atividadefisica_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.atividadefisica(tenant_id) |  |
| `atividadefisicalocal_id` | `bigint` | Não | `` | PK |  |
| `atividadefisica_id` | `bigint` | Não | `` | FK→public.atividadefisica(atividadefisica_id) |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.auditoria
**PK**: `pk_auditoria` (tenant_id, auditoria_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `auditoria_id` | `bigint` | Não | `` | PK |  |
| `data` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario` | `character varying(50)` | Não | `` |  |  |
| `operacao` | `character varying(10)` | Não | `` |  |  |
| `tabela` | `character varying(50)` | Não | `` |  |  |
| `chave_registro` | `character varying(100)` | Sim | `` |  |  |
| `descricao` | `character varying(255)` | Sim | `` |  |  |

## public.auditoria_fiscal_template
**PK**: `pk_auditoria_fiscal_template` (auditoria_fiscal_template_id)

**Foreign Keys (FK)**:
- `fk_auditoria_fiscal_template_template`: (template_id) → public.fiscal_template(template_id)
- `fk_auditoria_fiscal_template_template_regra`: (template_regra_id) → public.fiscal_template_regra(template_regra_id)

**Índices**:
- `ix_auditoria_fiscal_template_data`: (data_evento) USING btree
- `ix_auditoria_fiscal_template_template`: (template_id, template_regra_id) USING btree
- `ix_auditoria_fiscal_template_usuario`: (usuario) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `auditoria_fiscal_template_id` | `bigint` | Não | `` | PK |  |
| `template_id` | `uuid` | Sim | `` | FK→public.fiscal_template(template_id) |  |
| `template_regra_id` | `uuid` | Sim | `` | FK→public.fiscal_template_regra(template_regra_id) |  |
| `tipo_entidade` | `character varying(30)` | Não | `` |  |  |
| `operacao` | `character varying(10)` | Não | `` |  |  |
| `usuario` | `character varying(50)` | Não | `` |  |  |
| `origem` | `character varying(30)` | Sim | `` |  |  |
| `data_evento` | `timestamp without time zone` | Não | `now()` |  |  |
| `dados_anteriores` | `jsonb` | Sim | `` |  |  |
| `dados_novos` | `jsonb` | Sim | `` |  |  |

## public.banco
**PK**: `pk_banco` (tenant_id, banco_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `codg_banco` | `bigint` | Não | `` |  |  |
| `nome_banco` | `character varying(100)` | Não | `` |  |  |
| `banco_id` | `bigint` | Não | `` | PK |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.boleto
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `numr_doc` | `integer` | Não | `` |  |  |
| `seq` | `integer` | Não | `` |  |  |
| `numr_dp` | `character varying(12)` | Sim | `` |  |  |
| `cgccpf` | `character varying(25)` | Não | `` |  |  |
| `local_pagto` | `character varying(60)` | Sim | `` |  |  |
| `dt_venc` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_doc` | `timestamp without time zone` | Sim | `` |  |  |
| `valor_doc` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_cobrado` | `numeric(15,2)` | Sim | `` |  |  |
| `instrucao` | `character varying(255)` | Sim | `` |  |  |
| `tipo_doc` | `character varying(2)` | Sim | `` |  |  |
| `cliente` | `character varying(70)` | Sim | `` |  |  |
| `endereco` | `character varying(40)` | Sim | `` |  |  |
| `uf` | `character varying(2)` | Sim | `` |  |  |
| `cidade` | `character varying(40)` | Sim | `` |  |  |
| `cep` | `character varying(10)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.caixadia
**PK**: `pk_caixadia` (tenant_id, caixadia_id)

**Foreign Keys (FK)**:
- `fk_caixadia_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_caixadia_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_caixadia_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_caixadia_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `caixadia_id` | `bigint` | Não | `` | PK |  |
| `dt_abertura` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fechamento` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `estabelecimento_id` | `integer` | Sim | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `numero_caixa_cpu` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.caixadiaitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_caixadiaitem_caixadia`: (tenant_id, caixadia_id) → public.caixadia(tenant_id, caixadia_id)

**Índices**:
- `idx_caixadiaitem_tenant_id_caixadia_id`: (tenant_id, caixadia_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.caixadia(tenant_id) |  |
| `caixadiaitem_id` | `bigint` | Não | `` |  |  |
| `caixadia_id` | `bigint` | Não | `` | FK→public.caixadia(caixadia_id) |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `tipo` | `character varying(2)` | Não | `` |  |  |
| `historico` | `text` | Não | `` |  |  |
| `formapagto_id` | `integer` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.caixatesoraria
**PK**: `pk_caixatesoraria` (tenant_id, caixatesoraria_id)

**Foreign Keys (FK)**:
- `fk_caixatesoraria_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_caixatesoraria_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_caixatesoraria_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_caixatesoraria_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `caixatesoraria_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `numero_caixa_cpu` | `integer` | Sim | `` |  |  |
| `dt_abertura` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fechamento` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `status` | `character(1)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.caixatesorariaitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_caixatesorariaitem_caixatesoraria`: (tenant_id, caixatesoraria_id) → public.caixatesoraria(tenant_id, caixatesoraria_id)

**Índices**:
- `idx_caixatesorariaitem_tenant_id_caixatesoraria_id`: (tenant_id, caixatesoraria_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.caixatesoraria(tenant_id) |  |
| `caixatesoraria_id` | `bigint` | Não | `` | FK→public.caixatesoraria(caixatesoraria_id) |  |
| `caixatesorariaitem_id` | `bigint` | Não | `` |  |  |
| `formapagto_id` | `integer` | Sim | `` |  |  |
| `cc_id` | `integer` | Sim | `` |  |  |
| `numr_doc` | `character varying(30)` | Sim | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `origem` | `character(1)` | Sim | `` |  |  |
| `tipo` | `character(1)` | Sim | `` |  |  |
| `historico` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cartacorrecao
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_cartacorrecao_mfa010`: (tenant_id, mfa010_id) → public.mfa010(tenant_id, mfa010_id)

**Índices**:
- `idx_cartacorrecao_tenant_id_mfa010_id`: (tenant_id, mfa010_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.mfa010(tenant_id) |  |
| `mfa010_id` | `bigint` | Não | `` | FK→public.mfa010(mfa010_id) |  |
| `cartacorrecao_id` | `bigint` | Não | `` |  |  |
| `seq_id` | `integer` | Sim | `` |  |  |
| `registro_correcao` | `timestamp without time zone` | Sim | `` |  |  |
| `dados_correcao` | `text` | Sim | `` |  |  |
| `numero_protocolo` | `character varying(50)` | Sim | `` |  |  |
| `csat` | `integer` | Sim | `` |  |  |
| `data_evento` | `timestamp without time zone` | Sim | `` |  |  |
| `xmotivo` | `character varying(600)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cartaoadm
**PK**: `pk_cartaoadm` (tenant_id, cartaoadm_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `cartaoadm_id` | `integer` | Não | `` | PK |  |
| `razao` | `character varying(70)` | Não | `` |  |  |
| `fantasia` | `character varying(70)` | Não | `` |  |  |
| `cnpj` | `character varying(14)` | Não | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cartaobarra
**PK**: `pk_cartaobarra` (tenant_id, cartaobarra_id)

**Foreign Keys (FK)**:
- `fk_cartaobarra_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)

**Índices**:
- `idx_cartaobarra_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `cartaobarra_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `codigo_barra` | `character varying(50)` | Não | `` |  |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `dtcad` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `character(1)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cartaopedido
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_cartaopedido_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_cartaopedido_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pedido(tenant_id) |  |
| `cartaopedido_id` | `bigint` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `bandeira_id` | `character(2)` | Sim | `` |  |  |
| `cnpj_cartao` | `character varying(14)` | Sim | `` |  |  |
| `numr_autorizacao` | `character(30)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ccusto
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `codg_cc` | `integer` | Não | `` |  |  |
| `grupo_cc` | `integer` | Sim | `` |  |  |
| `descr_cc` | `character(50)` | Sim | `` |  |  |
| `tipo_cc` | `character(1)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cep
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `cep_id` | `character varying(8)` | Não | `` |  |  |
| `ibge_id` | `integer` | Sim | `` |  |  |
| `cidade` | `character varying(50)` | Não | `` |  |  |
| `uf` | `character varying(2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.certificadoa1
Repositório de certificados A1 por tenant

**PK**: `pk_certificadoa1` (tenant_id, cert_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `cert_id` | `uuid` | Não | `` | PK |  |
| `armazenamento_ref` | `character varying(200)` | Não | `` |  | Referência segura para o arquivo (ex.: storage/vault) |
| `alias` | `character varying(120)` | Sim | `` |  |  |
| `validade` | `date` | Sim | `` |  |  |
| `criado_em` | `timestamp without time zone` | Não | `now()` |  |  |

## public.cfop
**PK**: `pk_cfop` (tenant_id, cfop_id)

**Foreign Keys (FK)**:
- `fk_cfop_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)

**Índices**:
- `idx_cfop_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `cfop_id` | `character varying(10)` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Sim | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `descricao` | `text` | Sim | `` |  |  |
| `perc_ipi` | `integer` | Sim | `` |  |  |
| `perc_iss` | `integer` | Sim | `` |  |  |
| `perc_subst_trib` | `integer` | Sim | `` |  |  |
| `msgfisco` | `text` | Sim | `` |  |  |
| `obs` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cfopuf
**PK**: `pk_cfopuf` (tenant_id, cfopuf_id)

**Foreign Keys (FK)**:
- `fk_cfopuf_cfop`: (tenant_id, cfop_id) → public.cfop(tenant_id, cfop_id)

**Índices**:
- `idx_cfopuf_tenant_id_cfop_id`: (tenant_id, cfop_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cfop(tenant_id) |  |
| `cfopuf_id` | `bigint` | Não | `` | PK |  |
| `cfop_id` | `character varying(10)` | Não | `` | FK→public.cfop(cfop_id) |  |
| `uf_origem` | `character varying(2)` | Não | `` |  |  |
| `uf_destino` | `character varying(2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.chamado
**PK**: `pk_chamado` (tenant_id, chamado_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `chamado_id` | `character(10)` | Não | `` | PK |  |
| `pessoa_id` | `character(10)` | Não | `` |  |  |
| `historico` | `text` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cheque
**PK**: `pk_cheque` (tenant_id, cheque_id)

**Foreign Keys (FK)**:
- `fk_cheque_conta`: (tenant_id, conta_id) → public.conta(tenant_id, conta_id)
- `fk_cheque_pessoa`: (tenant_id, resp_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_cheque_tenant_id_conta_id`: (tenant_id, conta_id) USING btree
- `idx_cheque_tenant_id_resp_id`: (tenant_id, resp_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.conta(tenant_id); public.pessoa(tenant_id) |  |
| `cheque_id` | `bigint` | Não | `` | PK |  |
| `numr_cheque` | `character varying(20)` | Não | `` |  |  |
| `serie_cheque` | `character(10)` | Não | `` |  |  |
| `conta_id` | `bigint` | Sim | `` | FK→public.conta(conta_id) |  |
| `valor` | `numeric(15,2)` | Sim | `` |  |  |
| `dt_emissao` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_deposito` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_compensa` | `timestamp without time zone` | Sim | `` |  |  |
| `status` | `character(1)` | Sim | `` |  |  |
| `resp_id` | `bigint` | Sim | `` | FK→public.pessoa(pessoa_id) |  |
| `numr_doc` | `character varying(30)` | Sim | `` |  |  |
| `cmc7` | `character varying(40)` | Sim | `` |  |  |
| `praça` | `character varying(3)` | Sim | `` |  |  |
| `responsavel` | `text` | Sim | `` |  |  |
| `repasse_id` | `bigint` | Sim | `` |  |  |
| `repasse` | `character varying(100)` | Sim | `` |  |  |
| `estabelecimento_id` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cliente
**PK**: `pk_cliente` (tenant_id, cliente_id)

**Foreign Keys (FK)**:
- `fk_cliente_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_cliente_importacao_clientes`: (importacao_id) → public.importacao_clientes(importacao_id)
- `fk_cliente_perfil_credito`: (perfil_credito_id) → public.dom_perfil_credito_ibs_cbs(perfil_credito_id)
- `fk_cliente_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)
- `fk_cliente_regime_tributario`: (regime_tributario_id) → public.dom_regime_tributario_cliente(regime_tributario_id)
- `fk_cliente_tipo_contribuinte_ibs`: (tipo_contribuinte_ibs_id) → public.dom_tipo_contribuinte_ibs(tipo_contribuinte_id)

**Índices**:
- `idx_cliente_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_cliente_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.pessoa(tenant_id) |  |
| `cliente_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `vendedor_id` | `bigint` | Sim | `` |  |  |
| `tipo_cliente` | `integer` | Sim | `` |  |  |
| `cgccpf` | `character varying(14)` | Não | `` |  |  |
| `nome` | `character varying(100)` | Não | `` |  |  |
| `razao_social` | `character varying(100)` | Sim | `` |  |  |
| `dt_nasc` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `character varying(1)` | Não | `` |  |  |
| `sexo` | `character varying(1)` | Sim | `` |  |  |
| `contato` | `character varying(70)` | Sim | `` |  |  |
| `regiao` | `integer` | Sim | `` |  |  |
| `origem` | `character varying(2)` | Sim | `` |  |  |
| `limite_credito` | `numeric(15,2)` | Sim | `` |  |  |
| `estrangeiro` | `boolean` | Não | `` |  |  |
| `cpffuncconvenio` | `character varying(14)` | Sim | `` |  |  |
| `perc_desc_convenio` | `integer` | Sim | `` |  |  |
| `obs` | `text` | Sim | `` |  |  |
| `codg_suframa` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
| `importacao_id` | `bigint` | Sim | `` | FK→public.importacao_clientes(importacao_id) |  |
| `regime_tributario_id` | `integer` | Sim | `` | FK→public.dom_regime_tributario_cliente(regime_tributario_id) |  |
| `tipo_contribuinte_ibs_id` | `integer` | Sim | `` | FK→public.dom_tipo_contribuinte_ibs(tipo_contribuinte_id) |  |
| `perfil_credito_id` | `integer` | Sim | `` | FK→public.dom_perfil_credito_ibs_cbs(perfil_credito_id) |  |

## public.cliente_perfil_fiscal
**PK**: `pk_cliente_perfil_fiscal` (tenant_id, cliente_perfil_id)

**Foreign Keys (FK)**:
- `fk_cliente_perfil_fiscal_cliente`: (tenant_id, cliente_id) → public.cliente(tenant_id, cliente_id)
- `fk_cliente_perfil_fiscal_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_cliente_perfil_fiscal_perfil_credito`: (perfil_credito_id) → public.dom_perfil_credito_ibs_cbs(perfil_credito_id)
- `fk_cliente_perfil_fiscal_regime_tributario`: (regime_tributario_id) → public.dom_regime_tributario_cliente(regime_tributario_id)
- `fk_cliente_perfil_fiscal_tipo_contribuinte_ibs`: (tipo_contribuinte_ibs_id) → public.dom_tipo_contribuinte_ibs(tipo_contribuinte_id)

**Índices**:
- `ix_cliente_perfil_fiscal_lookup`: (tenant_id, estabelecimento_id, cliente_id, ativo, data_inicio_vigencia, data_fim_vigencia) WITH (fillfactor='100', deduplicate_items='true') USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cliente(tenant_id); public.estabelecimento(tenant_id) |  |
| `cliente_perfil_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `cliente_id` | `bigint` | Não | `` | FK→public.cliente(cliente_id) |  |
| `regime_tributario_id` | `integer` | Não | `` | FK→public.dom_regime_tributario_cliente(regime_tributario_id) |  |
| `tipo_contribuinte_ibs_id` | `integer` | Não | `` | FK→public.dom_tipo_contribuinte_ibs(tipo_contribuinte_id) |  |
| `perfil_credito_id` | `integer` | Não | `` | FK→public.dom_perfil_credito_ibs_cbs(perfil_credito_id) |  |
| `sujeito_imposto_seletivo` | `boolean` | Não | `false` |  |  |
| `participa_incentivo_regional` | `boolean` | Não | `false` |  |  |
| `observacoes_fiscais` | `character varying(255)` | Sim | `` |  |  |
| `data_inicio_vigencia` | `date` | Não | `CURRENT_DATE` |  |  |
| `data_fim_vigencia` | `date` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.clientesaldo
**PK**: `pk_clientesaldo` (tenant_id, clientesaldo_id)

**Foreign Keys (FK)**:
- `fk_clientesaldo_cliente`: (tenant_id, cliente_id) → public.cliente(tenant_id, cliente_id)

**Índices**:
- `idx_clientesaldo_tenant_id_cliente_id`: (tenant_id, cliente_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cliente(tenant_id) |  |
| `clientesaldo_id` | `bigint` | Não | `` | PK |  |
| `cliente_id` | `bigint` | Não | `` | FK→public.cliente(cliente_id) |  |
| `valorsaldo` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.clientevenda
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `clientevenda_id` | `bigint` | Sim | `` |  |  |
| `estabelecimento_id` | `bigint` | Sim | `` |  |  |
| `nome` | `character varying(200)` | Sim | `` |  |  |
| `fone` | `character varying(30)` | Sim | `` |  |  |
| `cnpjcpf` | `character varying(30)` | Sim | `` |  |  |
| `pedido_id` | `bigint` | Sim | `` |  |  |
| `dt_compra` | `timestamp without time zone` | Sim | `` |  |  |
| `valortotal` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.comanda
**PK**: `pk_comanda` (tenant_id, comanda_id)

**Foreign Keys (FK)**:
- `fk_comanda_cartaobarra`: (tenant_id, cartaobarra_id) → public.cartaobarra(tenant_id, cartaobarra_id)
- `fk_comanda_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_comanda_tenant_id_cartaobarra_id`: (tenant_id, cartaobarra_id) USING btree
- `idx_comanda_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cartaobarra(tenant_id); public.usuario(tenant_id) |  |
| `comanda_id` | `bigint` | Não | `` | PK |  |
| `cartaobarra_id` | `bigint` | Não | `` | FK→public.cartaobarra(cartaobarra_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `dt_registro` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character varying(10)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.comandaitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_comandaitem_comanda`: (tenant_id, comanda_id) → public.comanda(tenant_id, comanda_id)
- `fk_comandaitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_comandaitem_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_comandaitem_tenant_id_comanda_id`: (tenant_id, comanda_id) USING btree
- `idx_comandaitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree
- `idx_comandaitem_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.comanda(tenant_id); public.produto(tenant_id); public.usuario(tenant_id) |  |
| `comanda_id` | `bigint` | Não | `` | FK→public.comanda(comanda_id) |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `valor_item` | `numeric(15,2)` | Não | `` |  |  |
| `situacao` | `character varying(10)` | Sim | `` |  |  |
| `usuario_id` | `integer` | Sim | `` | FK→public.usuario(usuario_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.comissao
**PK**: `pk_comissao` (tenant_id, comissao_id)

**Foreign Keys (FK)**:
- `fk_comissao_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)

**Índices**:
- `idx_comissao_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id) |  |
| `comissao_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `dtini` | `timestamp without time zone` | Não | `` |  |  |
| `dtfim` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character varying(30)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.comissaoitem
**PK**: `pk_comissaoitem` (tenant_id, comissao_id, pedido_id, vendedor_id, produto_id)

**Foreign Keys (FK)**:
- `fk_comissaoitem_cliente`: (tenant_id, cliente_id) → public.cliente(tenant_id, cliente_id)
- `fk_comissaoitem_comissao`: (tenant_id, comissao_id) → public.comissao(tenant_id, comissao_id)
- `fk_comissaoitem_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_comissaoitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_comissaoitem_vendedor`: (tenant_id, vendedor_id) → public.vendedor(tenant_id, vendedor_id)

**Índices**:
- `idx_comissaoitem_tenant_id_cliente_id`: (tenant_id, cliente_id) USING btree
- `idx_comissaoitem_tenant_id_comissao_id`: (tenant_id, comissao_id) USING btree
- `idx_comissaoitem_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree
- `idx_comissaoitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree
- `idx_comissaoitem_tenant_id_vendedor_id`: (tenant_id, vendedor_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cliente(tenant_id); public.comissao(tenant_id); public.pedido(tenant_id); public.produto(tenant_id); public.vendedor(tenant_id) |  |
| `comissao_id` | `bigint` | Não | `` | PK · FK→public.comissao(comissao_id) |  |
| `pedido_id` | `bigint` | Não | `` | PK · FK→public.pedido(pedido_id) |  |
| `vendedor_id` | `bigint` | Não | `` | PK · FK→public.vendedor(vendedor_id) |  |
| `produto_id` | `bigint` | Não | `` | PK · FK→public.produto(produto_id) |  |
| `desc_prod` | `character varying(80)` | Sim | `` |  |  |
| `cliente_id` | `bigint` | Não | `` | FK→public.cliente(cliente_id) |  |
| `cnpjcpf` | `character varying(14)` | Sim | `` |  |  |
| `nome_cli` | `character varying(30)` | Sim | `` |  |  |
| `nfce` | `bigint` | Sim | `` |  |  |
| `pr_item_venda` | `numeric(15,2)` | Sim | `` |  |  |
| `pr_item_varejo` | `numeric(15,2)` | Sim | `` |  |  |
| `pr_item_atacado` | `numeric(15,2)` | Sim | `` |  |  |
| `valr_comis_prod` | `numeric(15,2)` | Sim | `` |  |  |
| `valr_comis_tot` | `numeric(15,2)` | Sim | `` |  |  |
| `qtd_vendida` | `numeric(10,3)` | Sim | `` |  |  |
| `perc_comis` | `numeric(5,4)` | Sim | `` |  |  |
| `valor_faturado` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.comissaoparam
**PK**: `pk_comissaoparam` (tenant_id, comissaoparam_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `comissaoparam_id` | `integer` | Não | `` | PK |  |
| `tipo` | `character varying(30)` | Não | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.conta
**PK**: `pk_conta` (tenant_id, conta_id)

**Foreign Keys (FK)**:
- `fk_conta_agencia`: (tenant_id, agencia_id) → public.agencia(tenant_id, agencia_id)
- `fk_conta_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_conta_tenant_id_agencia_id`: (tenant_id, agencia_id) USING btree
- `idx_conta_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.agencia(tenant_id); public.pessoa(tenant_id) |  |
| `banco` | `character varying(6)` | Sim | `` |  |  |
| `agencia_id` | `bigint` | Não | `` | FK→public.agencia(agencia_id) |  |
| `numr_conta` | `character varying(30)` | Não | `` |  |  |
| `desc_conta` | `character varying(100)` | Não | `` |  |  |
| `dt_cadastro` | `timestamp without time zone` | Não | `` |  |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `conta_id` | `bigint` | Não | `` | PK |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.contacorrente
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `codigobanco` | `integer` | Sim | `` |  |  |
| `codigocontacorrente` | `integer` | Não | `` |  |  |
| `descricao` | `character varying(100)` | Sim | `` |  |  |
| `codigocarteira` | `integer` | Sim | `` |  |  |
| `agencia` | `integer` | Sim | `` |  |  |
| `conta` | `character varying(20)` | Sim | `` |  |  |
| `emiteboleto` | `boolean` | Sim | `` |  |  |
| `comregistro` | `boolean` | Sim | `` |  |  |
| `sequenciaboleta` | `numeric(18,0)` | Sim | `` |  |  |
| `sequenciaboletafinal` | `numeric(18,0)` | Sim | `` |  |  |
| `convenio` | `integer` | Sim | `` |  |  |
| `especiedocumento` | `character varying(50)` | Sim | `` |  |  |
| `usobanco` | `character varying(50)` | Sim | `` |  |  |
| `instrucaobancaria1` | `character varying(200)` | Sim | `` |  |  |
| `instrucaobancaria2` | `character varying(200)` | Sim | `` |  |  |
| `instrucaobancaria3` | `character varying(200)` | Sim | `` |  |  |
| `instrucaobancaria4` | `character varying(200)` | Sim | `` |  |  |
| `instrucaobancaria5` | `character varying(200)` | Sim | `` |  |  |
| `localpagamento` | `character varying(100)` | Sim | `` |  |  |
| `taxajuromora` | `numeric(15,6)` | Sim | `` |  |  |
| `caminhoremessa` | `character varying(100)` | Sim | `` |  |  |
| `caminhoretorno` | `character varying(100)` | Sim | `` |  |  |
| `protesta` | `boolean` | Sim | `` |  |  |
| `diasprotesto` | `integer` | Sim | `` |  |  |
| `contapadrao` | `boolean` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.contrato
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `contrato_id` | `bigint` | Não | `` |  |  |
| `descricao` | `character varying(200)` | Não | `` |  |  |
| `tipo_contrato_id` | `integer` | Não | `` |  |  |
| `dt_ini` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fim` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_cancela` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.contratopessoa
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_contratopessoa_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_contratopessoa_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pessoa(tenant_id) |  |
| `contrato_id` | `bigint` | Não | `` |  |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.controleperda
**PK**: `pk_controleperda` (tenant_id, controleperda_id)

**Foreign Keys (FK)**:
- `fk_controleperda_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_controleperda_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_controleperda_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_controleperda_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `controleperda_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `dt_registro` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fecha` | `timestamp without time zone` | Sim | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `turno_id` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.controleperdaitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_controleperdaitem_controleperda`: (tenant_id, controleperda_id) → public.controleperda(tenant_id, controleperda_id)
- `fk_controleperdaitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_controleperdaitem_tenant_id_controleperda_id`: (tenant_id, controleperda_id) USING btree
- `idx_controleperdaitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.controleperda(tenant_id); public.produto(tenant_id) |  |
| `controleperda_id` | `bigint` | Não | `` | FK→public.controleperda(controleperda_id) |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.csosn
**PK**: `pk_tributacao_csosn` (tenant_id, codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `codigo` | `character varying(3)` | Não | `` | PK |  |
| `descricao` | `text` | Não | `` |  |  |
| `obs` | `text` | Sim | `` |  |  |
| `infcomplementar` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cst
**PK**: `pk_cst` (tenant_id, cst_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `cst_id` | `bigint` | Não | `` | PK |  |
| `codigo` | `character varying(3)` | Não | `` |  |  |
| `descricao` | `text` | Não | `` |  |  |
| `obs` | `text` | Sim | `` |  |  |
| `tipo` | `character varying(10)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.cupom
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_cupom_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_cupom_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pedido(tenant_id) |  |
| `cupom_id` | `bigint` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `numr_cupom` | `bigint` | Não | `` |  |  |
| `modelo_doc` | `character varying(3)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.descr
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `codigo` | `bigint` | Não | `` |  |  |
| `tipo` | `character varying(2)` | Não | `` |  |  |
| `descricao` | `text` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dig_sistemaoperador
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `ope_codigo` | `integer` | Não | `` |  |  |
| `ope_nome` | `character varying(50)` | Não | `` |  |  |
| `ope_codigoperfilacesso` | `character varying(50)` | Não | `` |  |  |
| `ope_dataultoperacao` | `timestamp without time zone` | Sim | `` |  |  |
| `ope_ativo` | `character(1)` | Não | `` |  |  |
| `ope_nomereal` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_aliquota_icms_go
**PK**: `pk_dom_aliquota_icms_go` (ncm_codigo, tipo_operacao, vigencia_inicio)

**Foreign Keys (FK)**:
- `dom_aliquota_icms_go_ncm_codigo_fkey`: (ncm_codigo) → public.dom_ncm(ncm_codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `ncm_codigo` | `character(8)` | Não | `` | PK · FK→public.dom_ncm(ncm_codigo) |  |
| `uf_origem` | `character(2)` | Não | `'GO'::bpchar` |  |  |
| `uf_destino` | `character(2)` | Não | `'GO'::bpchar` |  |  |
| `tipo_operacao` | `character varying(20)` | Não | `` | PK |  |
| `aliquota_icms` | `numeric(5,2)` | Não | `` |  |  |
| `aliquota_st` | `numeric(5,2)` | Sim | `` |  |  |
| `vigencia_inicio` | `date` | Não | `` | PK |  |
| `vigencia_fim` | `date` | Sim | `` |  |  |
| `fonte` | `character varying(50)` | Não | `` |  |  |

## public.dom_cclass_tributaria
**PK**: `pk_dom_cclass_tributaria` (cclass_tributaria_id)

**Uniques (UK)**:
- `uq_dom_cclass_tributaria` (tributo, codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cclass_tributaria_id` | `integer` | Não | `` | PK |  |
| `tributo` | `character varying(10)` | Não | `` | UK:uq_dom_cclass_tributaria |  |
| `codigo` | `character varying(4)` | Não | `` | UK:uq_dom_cclass_tributaria |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_ccredpres_tributo
**PK**: `pk_dom_ccredpres_tributo` (ccredpres_tributo_id)

**Uniques (UK)**:
- `uq_dom_ccredpres_tributo` (tributo, codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `ccredpres_tributo_id` | `integer` | Não | `` | PK |  |
| `tributo` | `character varying(10)` | Não | `` | UK:uq_dom_ccredpres_tributo |  |
| `codigo` | `character varying(3)` | Não | `` | UK:uq_dom_ccredpres_tributo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `percentual_padrao` | `numeric(7,4)` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_cfop
**PK**: `pk_dom_cfop` (cfop_codigo)

**Índices**:
- `ix_dom_cfop_natureza`: (natureza_operacao, origem_destino, grupo_operacao) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cfop_codigo` | `character varying(4)` | Não | `` | PK |  |
| `descricao_resumida` | `text` | Não | `` |  |  |
| `ind_nfe` | `boolean` | Não | `false` |  |  |
| `ind_comunicacao` | `boolean` | Não | `false` |  |  |
| `ind_transporte` | `boolean` | Não | `false` |  |  |
| `ind_devolucao` | `boolean` | Não | `false` |  |  |
| `natureza_operacao` | `character varying(20)` | Não | `` |  |  |
| `origem_destino` | `character varying(20)` | Não | `` |  |  |
| `grupo_operacao` | `smallint` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `criado_em` | `timestamp without time zone` | Não | `now()` |  |  |
| `criado_por` | `character varying(50)` | Sim | `` |  |  |
| `atualizado_em` | `timestamp without time zone` | Sim | `` |  |  |
| `atualizado_por` | `character varying(50)` | Sim | `` |  |  |

## public.dom_conta_contabil_externa
**PK**: `pk_dom_conta_contabil_externa` (tenant_id, conta_contabil_id)

**Uniques (UK)**:
- `uq_dom_conta_contabil_externa_codigo` (tenant_id, sistema_contabil, codigo)

**Foreign Keys (FK)**:
- `fk_dom_conta_contabil_externa_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)

**Índices**:
- `ix_dom_conta_contabil_externa_estab`: (tenant_id, estabelecimento_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · UK:uq_dom_conta_contabil_externa_codigo · FK→public.estabelecimento(tenant_id) |  |
| `conta_contabil_id` | `integer` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Sim | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `codigo` | `character varying(50)` | Não | `` | UK:uq_dom_conta_contabil_externa_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `sistema_contabil` | `character varying(50)` | Não | `'EXTERNO'::character varying` | UK:uq_dom_conta_contabil_externa_codigo |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_cst_cofins
**PK**: `pk_dom_cst_cofins` (cst_cofins_id)

**Uniques (UK)**:
- `uq_dom_cst_cofins_codigo_tipo` (codigo, tipo_operacao)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cst_cofins_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character(2)` | Não | `` | UK:uq_dom_cst_cofins_codigo_tipo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `tipo_operacao` | `character varying(10)` | Não | `` | UK:uq_dom_cst_cofins_codigo_tipo |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_cst_icms
**PK**: `pk_dom_cst_icms` (cst_icms_id)

**Uniques (UK)**:
- `uq_dom_cst_icms_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cst_icms_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character(2)` | Não | `` | UK:uq_dom_cst_icms_codigo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `tributa_icms_proprio` | `boolean` | Não | `false` |  |  |
| `tributa_icms_st` | `boolean` | Não | `false` |  |  |
| `tem_reducao_bc` | `boolean` | Não | `false` |  |  |
| `situacao` | `character varying(30)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_cst_pis
**PK**: `pk_dom_cst_pis` (cst_pis_id)

**Uniques (UK)**:
- `uq_dom_cst_pis_codigo_tipo` (codigo, tipo_operacao)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cst_pis_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character(2)` | Não | `` | UK:uq_dom_cst_pis_codigo_tipo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `tipo_operacao` | `character varying(10)` | Não | `` | UK:uq_dom_cst_pis_codigo_tipo |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_cst_pis_cofins
**PK**: `pk_dom_cst_pis_cofins` (cst_pis_cofins_id)

**Uniques (UK)**:
- `uq_dom_cst_pis_cofins_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cst_pis_cofins_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(2)` | Não | `` | UK:uq_dom_cst_pis_cofins_codigo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `gera_debito` | `boolean` | Não | `false` |  |  |
| `gera_credito` | `boolean` | Não | `false` |  |  |
| `situacao` | `character varying(40)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_cst_tributo
**PK**: `pk_dom_cst_tributo` (cst_tributo_id)

**Uniques (UK)**:
- `uq_dom_cst_tributo` (tributo, codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cst_tributo_id` | `integer` | Não | `` | PK |  |
| `tributo` | `character varying(10)` | Não | `` | UK:uq_dom_cst_tributo |  |
| `codigo` | `character varying(3)` | Não | `` | UK:uq_dom_cst_tributo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `gera_credito` | `boolean` | Não | `false` |  |  |
| `tributacao_total` | `boolean` | Não | `false` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_detalhamento_pis_cofins_produto
**PK**: `pk_dom_detalhamento_pis_cofins_produto` (ncm_codigo, regime_tributario, tipo_operacao, vigencia_inicio)

**Foreign Keys (FK)**:
- `dom_detalhamento_pis_cofins_produto_cst_cofins_id_fkey`: (cst_cofins_id) → public.dom_cst_cofins(cst_cofins_id)
- `dom_detalhamento_pis_cofins_produto_cst_pis_id_fkey`: (cst_pis_id) → public.dom_cst_pis(cst_pis_id)
- `dom_detalhamento_pis_cofins_produto_ncm_codigo_fkey`: (ncm_codigo) → public.dom_ncm(ncm_codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `ncm_codigo` | `character(8)` | Não | `` | PK · FK→public.dom_ncm(ncm_codigo) |  |
| `regime_tributario` | `character varying(30)` | Não | `` | PK |  |
| `tipo_operacao` | `character varying(20)` | Não | `` | PK |  |
| `cst_pis_id` | `integer` | Não | `` | FK→public.dom_cst_pis(cst_pis_id) |  |
| `cst_cofins_id` | `integer` | Não | `` | FK→public.dom_cst_cofins(cst_cofins_id) |  |
| `aliquota_pis` | `numeric(5,2)` | Sim | `` |  |  |
| `aliquota_cofins` | `numeric(5,2)` | Sim | `` |  |  |
| `vigencia_inicio` | `date` | Não | `` | PK |  |
| `vigencia_fim` | `date` | Sim | `` |  |  |
| `fonte` | `character varying(50)` | Não | `` |  |  |

## public.dom_fiscal_tipo_lancamento_ibs
**PK**: `pk_dom_fiscal_tipo_lancamento_ibs` (tipo_lancamento_id)

**Uniques (UK)**:
- `uq_dom_fiscal_tipo_lancamento_ibs_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tipo_lancamento_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_fiscal_tipo_lancamento_ibs_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `afeta_debito` | `boolean` | Não | `false` |  |  |
| `afeta_credito` | `boolean` | Não | `false` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_icms_grupo
**PK**: `pk_dom_icms_grupo` (grupo_codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `grupo_codigo` | `character varying(30)` | Não | `` | PK |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |

## public.dom_icms_grupo_uf
**PK**: `pk_dom_icms_grupo_uf` (uf)

**Foreign Keys (FK)**:
- `fk_dom_icms_grupo_uf_grupo`: (grupo_codigo) → public.dom_icms_grupo(grupo_codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `uf` | `character(2)` | Não | `` | PK |  |
| `grupo_codigo` | `character varying(30)` | Não | `` | FK→public.dom_icms_grupo(grupo_codigo) |  |

## public.dom_icms_interestadual_regra
**PK**: `dom_icms_interestadual_regra_pkey` (regra_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `regra_id` | `integer` | Não | `` | PK |  |
| `uf_origem_grupo` | `character varying(30)` | Não | `` |  |  |
| `uf_destino_grupo` | `character varying(30)` | Não | `` |  |  |
| `aliquota_padrao` | `numeric(5,2)` | Não | `` |  |  |

## public.dom_icms_interno_padrao
**PK**: `dom_icms_interno_padrao_pkey` (uf)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `uf` | `character(2)` | Não | `` | PK |  |
| `aliquota_padrao` | `numeric(5,2)` | Não | `` |  |  |

## public.dom_ncm
**PK**: `pk_dom_ncm` (ncm_codigo)

**Índices**:
- `ix_dom_ncm_descricao`: (descricao) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `ncm_codigo` | `character(8)` | Não | `` | PK |  |
| `descricao` | `text` | Não | `` |  |  |
| `data_inicio_vigencia` | `date` | Sim | `` |  |  |
| `data_fim_vigencia` | `date` | Sim | `` |  |  |
| `tipo_orgao_ato_ini` | `character varying(50)` | Sim | `` |  |  |
| `numero_ato_ini` | `character varying(20)` | Sim | `` |  |  |
| `ano_ato_ini` | `character varying(4)` | Sim | `` |  |  |
| `data_ultima_alteracao` | `date` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_carga` | `timestamp without time zone` | Não | `now()` |  |  |
| `ato_legal_inicio` | `text` | Sim | `` |  |  |
| `numero_ato` | `text` | Sim | `` |  |  |
| `ano_ato` | `integer` | Sim | `` |  |  |

## public.dom_operacao_fiscal
**PK**: `pk_dom_operacao_fiscal` (operacao_fiscal_id)

**Uniques (UK)**:
- `uq_dom_operacao_fiscal_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `operacao_fiscal_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_operacao_fiscal_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `tipo_movimento` | `character varying(10)` | Não | `` |  |  |
| `eh_servico` | `boolean` | Não | `false` |  |  |
| `gera_debito_ibs` | `boolean` | Não | `false` |  |  |
| `gera_debito_cbs` | `boolean` | Não | `false` |  |  |
| `gera_credito_ibs_entrada` | `boolean` | Não | `false` |  |  |
| `gera_credito_cbs_entrada` | `boolean` | Não | `false` |  |  |
| `consumidor_final` | `boolean` | Não | `false` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_operacao_fiscal_icms
**PK**: `pk_dom_operacao_fiscal_icms` (operacao_fiscal_icms_id)

**Uniques (UK)**:
- `uq_dom_operacao_fiscal_icms_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `operacao_fiscal_icms_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(40)` | Não | `` | UK:uq_dom_operacao_fiscal_icms_codigo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `gera_debito_icms` | `boolean` | Não | `false` |  |  |
| `gera_credito_icms` | `boolean` | Não | `false` |  |  |
| `eh_consumidor_final` | `boolean` | Não | `false` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_origem_mercadoria
**PK**: `pk_dom_origem_mercadoria` (origem_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `origem_id` | `integer` | Não | `` | PK |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |

## public.dom_perfil_credito_ibs_cbs
**PK**: `pk_dom_perfil_credito_ibs_cbs` (perfil_credito_id)

**Uniques (UK)**:
- `uq_dom_perfil_credito_ibs_cbs_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `perfil_credito_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_perfil_credito_ibs_cbs_codigo |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `gera_credito` | `boolean` | Não | `false` |  |  |
| `consumidor_final` | `boolean` | Não | `false` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_regime_rfb_empresa
**PK**: `pk_dom_regime_rfb_empresa` (regime_rfb_id)

**Uniques (UK)**:
- `uq_dom_regime_rfb_empresa_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `regime_rfb_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_regime_rfb_empresa_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |

## public.dom_regime_tributario_cliente
**PK**: `pk_dom_regime_tributario_cliente` (regime_tributario_id)

**Uniques (UK)**:
- `uq_dom_regime_tributario_cliente_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `regime_tributario_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_regime_tributario_cliente_codigo |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_segmento_cliente
**PK**: `pk_dom_segmento_cliente` (segmento_id)

**Uniques (UK)**:
- `uq_dom_segmento_cliente_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `segmento_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_segmento_cliente_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_sn_csosn
**PK**: `pk_dom_sn_csosn` (csosn_id)

**Uniques (UK)**:
- `uq_dom_sn_csosn_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `csosn_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character(3)` | Não | `` | UK:uq_dom_sn_csosn_codigo |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `tributa_icms_proprio` | `boolean` | Não | `false` |  |  |
| `tributa_icms_st` | `boolean` | Não | `false` |  |  |
| `permite_credito_dest` | `boolean` | Não | `false` |  |  |
| `observacao` | `character varying(255)` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |

## public.dom_sn_regime_icms
**PK**: `pk_dom_sn_regime_icms` (sn_regime_icms_id)

**Uniques (UK)**:
- `uq_dom_sn_regime_icms_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `sn_regime_icms_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_sn_regime_icms_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |

## public.dom_tipo_contribuinte_ibs
**PK**: `pk_dom_tipo_contribuinte_ibs` (tipo_contribuinte_id)

**Uniques (UK)**:
- `uq_dom_tipo_contribuinte_ibs_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tipo_contribuinte_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_tipo_contribuinte_ibs_codigo |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `contribuinte` | `boolean` | Não | `false` |  |  |
| `ordem_exibicao` | `integer` | Não | `0` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.dom_tipo_item_fiscal
**PK**: `pk_dom_tipo_item_fiscal` (tipo_item_fiscal_id)

**Uniques (UK)**:
- `uq_dom_tipo_item_fiscal_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tipo_item_fiscal_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(30)` | Não | `` | UK:uq_dom_tipo_item_fiscal_codigo |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |

## public.eai
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `coluna0` | `character varying(50)` | Sim | `` |  |  |
| `coluna1` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.email
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_email_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_email_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pessoa(tenant_id) |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `email` | `text` | Não | `` |  |  |
| `email_id` | `bigint` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.emailconfig
**PK**: `pk_emailconfig` (tenant_id, emailconfig_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `emailconfig_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `bigint` | Não | `` |  |  |
| `remetente_a` | `character varying(50)` | Não | `` |  |  |
| `destinatario_a` | `character varying(50)` | Não | `` |  |  |
| `senha_email` | `character varying(50)` | Não | `` |  |  |
| `smtp` | `character varying(50)` | Não | `` |  |  |
| `porta` | `character varying(50)` | Não | `` |  |  |
| `ssl` | `character(10)` | Sim | `` |  |  |
| `tls` | `character(10)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.empres
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `character varying(50)` | Não | `` |  |  |
| `filial` | `character varying(50)` | Não | `` |  |  |
| `nome_reduz` | `character varying(60)` | Não | `` |  |  |
| `filial_reduz` | `character varying(60)` | Não | `` |  |  |
| `nome_empresa` | `character varying(120)` | Não | `` |  |  |
| `telefone` | `character varying(50)` | Sim | `` |  |  |
| `cnpj` | `character varying(14)` | Não | `` |  |  |
| `insc_estadual` | `character varying(50)` | Sim | `` |  |  |
| `ent_rua_av` | `character varying(100)` | Sim | `` |  |  |
| `ent_complemento` | `character varying(70)` | Sim | `` |  |  |
| `ent_bairro` | `character varying(60)` | Sim | `` |  |  |
| `ent_cidade` | `character varying(60)` | Sim | `` |  |  |
| `ent_estado` | `character varying(50)` | Sim | `` |  |  |
| `ent_cep` | `character varying(50)` | Sim | `` |  |  |
| `insc_suframa` | `character varying(50)` | Sim | `` |  |  |
| `nfeseriepa` | `character varying(50)` | Sim | `` |  |  |
| `nfetpambi` | `character varying(50)` | Sim | `` |  |  |
| `nfecodmodp` | `character varying(50)` | Sim | `` |  |  |
| `nfemieletro` | `character varying(50)` | Sim | `` |  |  |
| `mtacodibge` | `integer` | Não | `` |  |  |
| `envionfe` | `character varying(200)` | Sim | `` |  |  |
| `envionfelote` | `character varying(200)` | Sim | `` |  |  |
| `crt` | `character(1)` | Sim | `` |  |  |
| `versaonfe` | `character(2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.empresa
**PK**: `pk_empresa` (tenant_id, empresa_id)

**Foreign Keys (FK)**:
- `fk_empresa_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_empresa_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pessoa(tenant_id) |  |
| `empresa_id` | `integer` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `cgc` | `character varying(20)` | Não | `` |  |  |
| `razao_social` | `character varying(100)` | Não | `` |  |  |
| `nome_fant` | `character varying(100)` | Não | `` |  |  |
| `serie_nota_saida` | `character varying(4)` | Sim | `` |  |  |
| `cfop_dv_sai_fe` | `integer` | Sim | `` |  |  |
| `cfop_dv_sai_de` | `integer` | Sim | `` |  |  |
| `cfop_dv_ent_fe` | `integer` | Sim | `` |  |  |
| `cfop_dv_ent_de` | `integer` | Sim | `` |  |  |
| `cfop_tra_sai_fe` | `integer` | Sim | `` |  |  |
| `cfop_tra_sai_de` | `integer` | Sim | `` |  |  |
| `cfop_tra_ent_fe` | `integer` | Sim | `` |  |  |
| `cfop_tra_ent_de` | `integer` | Sim | `` |  |  |
| `cfop_saida_fe` | `integer` | Sim | `` |  |  |
| `cfop_saida_de` | `integer` | Sim | `` |  |  |
| `cfop_entrada_fe` | `integer` | Sim | `` |  |  |
| `cfop_entrada_de` | `integer` | Sim | `` |  |  |
| `cfop_venda_fora_pais` | `integer` | Sim | `` |  |  |
| `tp2_de_contrib` | `real` | Sim | `` |  |  |
| `tp2_de_ncontrib` | `real` | Sim | `` |  |  |
| `tp2_de_cmaq_imp` | `real` | Sim | `` |  |  |
| `tp2_de_nmaq_imp` | `real` | Sim | `` |  |  |
| `tp2_fe_cmaq_imp` | `real` | Sim | `` |  |  |
| `tp2_fe_nmaq_imp` | `real` | Sim | `` |  |  |
| `tp2_fe_cap_indu` | `real` | Sim | `` |  |  |
| `tp2_fe_nap_indu` | `real` | Sim | `` |  |  |
| `seq_lote` | `integer` | Sim | `` |  |  |
| `seq_pedcompra` | `integer` | Sim | `` |  |  |
| `seq_codg_prod` | `character varying(50)` | Sim | `` |  |  |
| `tipo_regime_empresa` | `integer` | Sim | `` |  |  |
| `tipo_enquadramento_simples` | `integer` | Sim | `` |  |  |
| `crt` | `integer` | Sim | `` |  |  |
| `par` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.empresaparametro
**PK**: `pk_empresaparametro` (tenant_id, empresaparametro_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `empresaparametro_id` | `integer` | Não | `` | PK |  |
| `seq_pedido` | `bigint` | Não | `` |  |  |
| `seq_lote` | `bigint` | Não | `` |  |  |
| `seq_pedcompra` | `bigint` | Não | `` |  |  |
| `seq_lancamento` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.endereco
**PK**: `pk_endereco` (tenant_id, endereco_id)

**Foreign Keys (FK)**:
- `fk_endereco_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_endereco_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pessoa(tenant_id) |  |
| `endereco_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Sim | `` | FK→public.pessoa(pessoa_id) |  |
| `cep_id` | `character varying(8)` | Sim | `` |  |  |
| `rua` | `character varying(50)` | Sim | `` |  |  |
| `bairro` | `character varying(50)` | Sim | `` |  |  |
| `complemento` | `character varying(50)` | Sim | `` |  |  |
| `tipo` | `character varying(1)` | Não | `` |  |  |
| `numero` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.entradaestoque
**PK**: `pk_entradaestoque` (tenant_id, entradaestoque_id)

**Foreign Keys (FK)**:
- `fk_entradaestoque_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_entradaestoque_fornecedor`: (tenant_id, fornecedor_id) → public.fornecedor(tenant_id, fornecedor_id)

**Índices**:
- `idx_entradaestoque_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_entradaestoque_tenant_id_fornecedor_id`: (tenant_id, fornecedor_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.fornecedor(tenant_id) |  |
| `entradaestoque_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | FK→public.fornecedor(fornecedor_id) |  |
| `usuario_id` | `integer` | Não | `` |  |  |
| `dt_cadastro` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character varying(1)` | Não | `` |  |  |
| `dt_baixa` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.entradaestoqueitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_entradaestoqueitem_entradaestoque`: (tenant_id, entradaestoque_id) → public.entradaestoque(tenant_id, entradaestoque_id)
- `fk_entradaestoqueitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_entradaestoqueitem_tenant_id_entradaestoque_id`: (tenant_id, entradaestoque_id) USING btree
- `idx_entradaestoqueitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.entradaestoque(tenant_id); public.produto(tenant_id) |  |
| `entradaestoque_id` | `bigint` | Não | `` | FK→public.entradaestoque(entradaestoque_id) |  |
| `entradaestoqueitem_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `preco` | `numeric(15,2)` | Não | `` |  |  |
| `qtd` | `numeric(18,3)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.entrega
**PK**: `pk_entrega` (tenant_id, entrega_id)

**Foreign Keys (FK)**:
- `fk_entrega_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_entrega_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_entrega_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_entrega_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree
- `idx_entrega_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree
- `idx_entrega_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.pedido(tenant_id); public.pessoa(tenant_id) |  |
| `entrega_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `dt_agenda` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_entrega` | `timestamp without time zone` | Sim | `` |  |  |
| `cep_id` | `character varying(8)` | Sim | `` |  |  |
| `rua` | `character varying(50)` | Sim | `` |  |  |
| `complemento` | `character varying(50)` | Sim | `` |  |  |
| `bairro` | `character varying(50)` | Sim | `` |  |  |
| `cidade` | `character varying(50)` | Sim | `` |  |  |
| `uf` | `character varying(2)` | Sim | `` |  |  |
| `entregador_id` | `bigint` | Sim | `` |  |  |
| `entregador` | `character varying(30)` | Sim | `` |  |  |
| `atendente_id` | `bigint` | Sim | `` |  |  |
| `atendente` | `character varying(30)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.equipamento
**PK**: `pk_equipamento` (tenant_id, equipamento_id)

**Foreign Keys (FK)**:
- `fk_equipamento_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_equipamento_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pessoa(tenant_id) |  |
| `equipamento_id` | `bigint` | Não | `` | PK |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `descricao` | `character varying(200)` | Não | `` |  |  |
| `identificacao` | `character varying(100)` | Não | `` |  |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `cor_id` | `bigint` | Não | `` |  |  |
| `marca_id` | `bigint` | Não | `` |  |  |
| `tipo_eqp` | `bigint` | Não | `` |  |  |
| `ano` | `bigint` | Sim | `` |  |  |
| `modelo` | `bigint` | Sim | `` |  |  |
| `nome_cliente` | `character varying(100)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.equipe
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_equipe_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_equipe_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_equipe_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_equipe_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.estabelecimento(tenant_id); public.pessoa(tenant_id) |  |
| `equipe_id` | `integer` | Não | `` |  |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `responsavel` | `character varying(50)` | Não | `` |  |  |
| `status` | `character varying(1)` | Sim | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_baixa` | `timestamp without time zone` | Sim | `` |  |  |
| `pessoa_id` | `bigint` | Sim | `` | FK→public.pessoa(pessoa_id) |  |
| `estabelecimento_id` | `integer` | Sim | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.erro
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `erro_id` | `integer` | Não | `` |  |  |
| `numero` | `integer` | Não | `` |  |  |
| `descricao` | `text` | Sim | `` |  |  |
| `informacao` | `text` | Sim | `` |  |  |
| `sugestao` | `text` | Sim | `` |  |  |
| `data` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_id` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.estabelecimento
**PK**: `pk_estabelecimento` (tenant_id, estabelecimento_id)

**Foreign Keys (FK)**:
- `fk_estab_cartaoadm`: (tenant_id, cartaoadm_id) → public.cartaoadm(tenant_id, cartaoadm_id)
- `fk_estabelecimento_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)

**Índices**:
- `idx_estabelecimento_tenant_id_cartaoadm_id`: (tenant_id, cartaoadm_id) USING btree
- `idx_estabelecimento_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cartaoadm(tenant_id); public.empresa(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `localizacao` | `text` | Sim | `` |  |  |
| `cnpjcpf` | `character varying(14)` | Sim | `` |  |  |
| `seq_cupom` | `bigint` | Sim | `` |  |  |
| `doc_fiscal` | `boolean` | Sim | `` |  |  |
| `seq_nota_saida` | `bigint` | Sim | `` |  |  |
| `controle_estoque` | `boolean` | Sim | `` |  |  |
| `indr_industria` | `boolean` | Sim | `` |  |  |
| `libera_desconto` | `boolean` | Sim | `` |  |  |
| `usa_nfe` | `boolean` | Sim | `` |  |  |
| `recebe_pedido_venda` | `boolean` | Sim | `` |  |  |
| `estoque_negativo` | `boolean` | Sim | `` |  |  |
| `lei_12741` | `boolean` | Sim | `` |  |  |
| `instrucao_boleto` | `text` | Sim | `` |  |  |
| `baixa_estoque_req` | `boolean` | Sim | `` |  |  |
| `perc_juros_atrazo` | `numeric(5,4)` | Sim | `` |  |  |
| `qtd_dias_atrazo` | `integer` | Sim | `` |  |  |
| `vlr_dia_compra_prod` | `numeric(15,2)` | Sim | `` |  |  |
| `indr_panific` | `boolean` | Sim | `` |  |  |
| `tamanhocodgprodbarra` | `integer` | Sim | `` |  |  |
| `tamanhopesovalorbarra` | `integer` | Sim | `` |  |  |
| `peso_valor` | `character varying(10)` | Sim | `` |  |  |
| `at_venda_mkp` | `boolean` | Sim | `` |  |  |
| `desconto_cliente` | `boolean` | Sim | `` |  |  |
| `desconto_funcionario` | `boolean` | Sim | `` |  |  |
| `atualiza_estoque_req` | `boolean` | Sim | `` |  |  |
| `versao_aplicativo` | `character varying(20)` | Sim | `` |  |  |
| `codg_prod_reserva` | `integer` | Sim | `` |  |  |
| `liberapercdesconto` | `boolean` | Sim | `` |  |  |
| `casainiciocodgprodbarra` | `integer` | Sim | `` |  |  |
| `diasatrazocliente` | `integer` | Sim | `` |  |  |
| `limpa_pedido` | `boolean` | Sim | `` |  |  |
| `cartaoadm_id` | `integer` | Sim | `` | FK→public.cartaoadm(cartaoadm_id) |  |
| `csc` | `character varying(33)` | Sim | `` |  | DEPRECADO: use public.nfceconfig (csc_id, csc_token). Mantido provisoriamente para compatibilidade. |
| `altera_fatura` | `boolean` | Sim | `` |  |  |
| `usa_tab_preco` | `boolean` | Sim | `` |  |  |
| `qtd_minpedido` | `integer` | Sim | `` |  |  |
| `prazopedido` | `integer` | Sim | `` |  |  |
| `especificacliente` | `boolean` | Sim | `` |  |  |
| `situacao` | `integer` | Sim | `` |  |  |
| `sequencia` | `integer` | Sim | `` |  |  |
| `excluifat` | `boolean` | Sim | `` |  |  |
| `mostrarelproduto` | `boolean` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
| `usa_nfce` | `boolean` | Sim | `` |  |  |
| `usa_nfse` | `boolean` | Sim | `` |  |  |

## public.estabelecimento_regime_tributario
**PK**: `pk_estab_regime` (tenant_id, estabelecimento_id, data_inicio)

**Foreign Keys (FK)**:
- `fk_estab_regime_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_estab_regime_regime_tributario`: (regime_tributario_id) → public.dom_regime_tributario_cliente(regime_tributario_id)
- `fk_estab_regime_rfb`: (regime_rfb_id) → public.dom_regime_rfb_empresa(regime_rfb_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | PK · FK→public.estabelecimento(estabelecimento_id) |  |
| `data_inicio` | `date` | Não | `` | PK |  |
| `data_fim` | `date` | Sim | `` |  |  |
| `regime_tributario_id` | `integer` | Não | `` | FK→public.dom_regime_tributario_cliente(regime_tributario_id) |  |
| `optante_simples_hibrido` | `boolean` | Não | `false` |  |  |
| `observacao` | `character varying(255)` | Sim | `` |  |  |
| `regime_rfb_id` | `integer` | Sim | `` | FK→public.dom_regime_rfb_empresa(regime_rfb_id) |  |

## public.estabelecimentoacesso
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_estabelecimentoacesso_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_estabelecimentoacesso_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_estabelecimentoacesso_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_estabelecimentoacesso_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.estabvendedor
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_estabvendedor_estab`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_estabvendedor_vendedor`: (tenant_id, vendedor_id) → public.vendedor(tenant_id, vendedor_id)

**Índices**:
- `idx_estabvendedor_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_estabvendedor_tenant_id_vendedor_id`: (tenant_id, vendedor_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.estabelecimento(tenant_id); public.vendedor(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `vendedor_id` | `bigint` | Não | `` | FK→public.vendedor(vendedor_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.estoque
**PK**: `pk_estoque` (tenant_id, estoque_id)

**Foreign Keys (FK)**:
- `fk_estoque_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_estoque_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_estoque_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_estoque_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.produto(tenant_id) |  |
| `estoque_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd_estoque` | `numeric(10,3)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.estoquefornec
**PK**: `pk_estoquefornec` (tenant_id, estoquefornec_id, seq_id)

**Foreign Keys (FK)**:
- `fk_estoquefornec_estabelecimento`: (tenant_id, estab_origem_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_estoquefornec_fornecedor`: (tenant_id, fornecedor_id) → public.fornecedor(tenant_id, fornecedor_id)
- `fk_estoquefornec_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_estoquefornec_tenant_id_estab_origem_id`: (tenant_id, estab_origem_id) USING btree
- `idx_estoquefornec_tenant_id_fornecedor_id`: (tenant_id, fornecedor_id) USING btree
- `idx_estoquefornec_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.fornecedor(tenant_id); public.produto(tenant_id) |  |
| `estoquefornec_id` | `bigint` | Não | `` | PK |  |
| `seq_id` | `bigint` | Não | `` | PK |  |
| `estab_origem_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | FK→public.fornecedor(fornecedor_id) |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd_envio` | `numeric(10,3)` | Não | `` |  |  |
| `qtd_retorno` | `numeric(10,3)` | Sim | `` |  |  |
| `dt_movimento` | `timestamp without time zone` | Não | `` |  |  |
| `dt_retorno` | `timestamp without time zone` | Sim | `` |  |  |
| `situacao` | `character(1)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.estoquehistorico
**PK**: `pk_estoquehistorico` (tenant_id, estoquehistoricoid)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `estoquehistoricoid` | `bigint` | Não | `` | PK |  |
| `produtoid` | `bigint` | Não | `` |  |  |
| `estaborigemid` | `integer` | Não | `` |  |  |
| `estabdestinoid` | `integer` | Não | `` |  |  |
| `dtproc` | `timestamp without time zone` | Não | `` |  |  |
| `pedidoid` | `bigint` | Sim | `` |  |  |
| `transfid` | `bigint` | Sim | `` |  |  |
| `seqid` | `bigint` | Sim | `` |  |  |
| `qtd` | `numeric(18,3)` | Não | `` |  |  |
| `qtd_estqantestransforigem` | `numeric(18,3)` | Não | `` |  |  |
| `qtd_estqantestransfdestino` | `numeric(18,3)` | Não | `` |  |  |
| `historico` | `character varying(200)` | Não | `` |  |  |
| `situacao` | `character(2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.estoquetransf
**PK**: `pk_estoquetransf` (tenant_id, transf_id, seq_id)

**Foreign Keys (FK)**:
- `fk_estoquetransf_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_estoquetransf_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.produto(tenant_id) |  |
| `transf_id` | `bigint` | Não | `` | PK |  |
| `seq_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `estab_origem_id` | `integer` | Não | `` |  |  |
| `estab_origem_desc` | `character varying(100)` | Sim | `` |  |  |
| `estab_destino_id` | `integer` | Não | `` |  |  |
| `estab_destino_desc` | `character varying(100)` | Sim | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd_transf` | `numeric(18,3)` | Não | `` |  |  |
| `dt_transf` | `timestamp without time zone` | Não | `` |  |  |
| `dt_entrada` | `timestamp without time zone` | Sim | `` |  |  |
| `situacao` | `character(1)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.evento
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_evento_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_evento_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_evento_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_evento_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `evento_id` | `bigint` | Não | `` |  |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `dt_evento` | `timestamp without time zone` | Não | `` |  |  |
| `historico` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.familiaproduto
**PK**: `pk_familiaproduto` (tenant_id, familiaproduto_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `familiaproduto_id` | `bigint` | Não | `` | PK |  |
| `codg_familia` | `character varying(10)` | Não | `` |  |  |
| `descricao` | `character varying(60)` | Não | `` |  |  |
| `unidade_medida` | `character varying(4)` | Não | `` |  |  |
| `desc_unidade_medida` | `character varying(50)` | Não | `` |  |  |
| `producao` | `boolean` | Sim | `` |  |  |
| `perc_compoe_venda` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.faturaproduto
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `faturaproduto_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` |  |  |
| `dt_ini` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fim` | `timestamp without time zone` | Não | `` |  |  |
| `qtd_saida` | `numeric(10,3)` | Não | `` |  |  |
| `qtd_entrada` | `numeric(10,3)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.finac
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_finac_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_finac_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pessoa(tenant_id) |  |
| `finac_id` | `bigint` | Não | `` |  |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `estabelecimento_id` | `integer` | Não | `` |  |  |
| `numr_doc` | `bigint` | Não | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `nome_pessoa` | `character varying(50)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.finacitem
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `finac_id` | `bigint` | Não | `` |  |  |
| `seq` | `integer` | Não | `` |  |  |
| `numr_doc` | `bigint` | Sim | `` |  |  |
| `formapagto_id` | `integer` | Não | `` |  |  |
| `valor_item` | `numeric(15,2)` | Não | `` |  |  |
| `status` | `character varying(1)` | Não | `` |  |  |
| `dt_vencimento` | `timestamp without time zone` | Não | `` |  |  |
| `dt_baixa` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_cancela` | `timestamp without time zone` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_desconto` | `numeric(5,4)` | Sim | `` |  |  |
| `codg_usu_baixa` | `integer` | Sim | `` |  |  |
| `numr_dp` | `character varying(20)` | Sim | `` |  |  |
| `usu_cad` | `integer` | Sim | `` |  |  |
| `usu_alt` | `integer` | Sim | `` |  |  |
| `dt_alt` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Sim | `` |  |  |
| `acerto` | `boolean` | Não | `` |  |  |
| `grp` | `integer` | Sim | `` |  |  |
| `itemgrp` | `integer` | Sim | `` |  |  |
| `perc_juros` | `numeric(15,2)` | Sim | `` |  |  |
| `doc_antigo` | `character varying(50)` | Sim | `` |  |  |
| `nossonumero` | `character varying(50)` | Sim | `` |  |  |
| `gerouremessa` | `boolean` | Sim | `` |  |  |
| `sequenciaremessa` | `integer` | Sim | `` |  |  |
| `cc_id` | `integer` | Sim | `` |  |  |
| `historico` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.financeironf
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_financeironf_lancamento`: (tenant_id, lancamento_id) → public.lancamento(tenant_id, lancamento_id)
- `fk_financeironf_nf`: (tenant_id, nf_id) → public.nf(tenant_id, nf_id)
- `fk_financeironf_notaentrada`: (tenant_id, entrada_id) → public.notaentrada(tenant_id, entrada_id)

**Índices**:
- `idx_financeironf_tenant_id_entrada_id`: (tenant_id, entrada_id) USING btree
- `idx_financeironf_tenant_id_lancamento_id`: (tenant_id, lancamento_id) USING btree
- `idx_financeironf_tenant_id_nf_id`: (tenant_id, nf_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.lancamento(tenant_id); public.nf(tenant_id); public.notaentrada(tenant_id) |  |
| `financeironf_id` | `bigint` | Não | `` |  |  |
| `lancamento_id` | `bigint` | Não | `` | FK→public.lancamento(lancamento_id) |  |
| `nf_id` | `bigint` | Sim | `` | FK→public.nf(nf_id) |  |
| `entrada_id` | `bigint` | Sim | `` | FK→public.notaentrada(entrada_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.fiscal_frase_intencao
**PK**: `pk_fiscal_frase_intencao` (tenant_id, frase_intencao_id)

**Índices**:
- `uq_fiscal_frase_intencao_codigo`: UNIQUE (tenant_id, codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `frase_intencao_id` | `integer` | Não | `` | PK |  |
| `codigo` | `character varying(50)` | Não | `` |  |  |
| `descricao` | `character varying(150)` | Não | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `criado_em` | `timestamp without time zone` | Não | `now()` |  |  |
| `atualizado_em` | `timestamp without time zone` | Sim | `` |  |  |

## public.fiscal_frase_padrao
**PK**: `pk_fiscal_frase_padrao` (tenant_id, frase_padrao_id)

**Foreign Keys (FK)**:
- `fk_fiscal_frase_padrao_intencao`: (tenant_id, frase_intencao_id) → public.fiscal_frase_intencao(tenant_id, frase_intencao_id)

**Índices**:
- `uq_fiscal_frase_padrao_nome`: UNIQUE (tenant_id, nome) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.fiscal_frase_intencao(tenant_id) |  |
| `frase_padrao_id` | `integer` | Não | `` | PK |  |
| `frase_intencao_id` | `integer` | Não | `` | FK→public.fiscal_frase_intencao(frase_intencao_id) |  |
| `nome` | `character varying(100)` | Não | `` |  |  |
| `texto_exemplo` | `text` | Não | `` |  |  |
| `descricao` | `text` | Sim | `` |  |  |
| `idioma` | `character varying(5)` | Não | `'pt-BR'::character varying` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `criado_em` | `timestamp without time zone` | Não | `now()` |  |  |
| `atualizado_em` | `timestamp without time zone` | Sim | `` |  |  |

## public.fiscal_frase_padrao_slot
**PK**: `pk_fiscal_frase_padrao_slot` (tenant_id, frase_padrao_slot_id)

**Foreign Keys (FK)**:
- `fk_fiscal_frase_padrao_slot_padrao`: (tenant_id, frase_padrao_id) → public.fiscal_frase_padrao(tenant_id, frase_padrao_id)

**Índices**:
- `uq_fiscal_frase_padrao_slot`: UNIQUE (tenant_id, frase_padrao_id, nome_slot) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.fiscal_frase_padrao(tenant_id) |  |
| `frase_padrao_slot_id` | `integer` | Não | `` | PK |  |
| `frase_padrao_id` | `integer` | Não | `` | FK→public.fiscal_frase_padrao(frase_padrao_id) |  |
| `nome_slot` | `character varying(50)` | Não | `` |  |  |
| `tipo_dado` | `character varying(30)` | Não | `` |  |  |
| `obrigatorio` | `boolean` | Não | `true` |  |  |
| `ordem` | `integer` | Não | `0` |  |  |
| `pergunta_fallback` | `character varying(255)` | Sim | `` |  |  |

## public.fiscal_frase_sinonimo_slot
**PK**: `pk_fiscal_frase_sinonimo_slot` (tenant_id, frase_sinonimo_slot_id)

**Índices**:
- `uq_fiscal_frase_sinonimo_slot`: UNIQUE (tenant_id, nome_slot, sinonimo, idioma) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `frase_sinonimo_slot_id` | `integer` | Não | `` | PK |  |
| `nome_slot` | `character varying(50)` | Não | `` |  |  |
| `sinonimo` | `character varying(50)` | Não | `` |  |  |
| `idioma` | `character varying(5)` | Não | `'pt-BR'::character varying` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |

## public.fiscal_mapeamento_contabil_ibs
**PK**: `pk_fiscal_mapeamento_contabil_ibs` (tenant_id, mapeamento_id)

**Foreign Keys (FK)**:
- `fk_fmci_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_fmci_regime_tributario`: (regime_tributario_id) → public.dom_regime_tributario_cliente(regime_tributario_id)
- `fk_fmci_tipo_lancamento`: (tipo_lancamento_id) → public.dom_fiscal_tipo_lancamento_ibs(tipo_lancamento_id)

**Índices**:
- `ix_fmci_lookup`: (tenant_id, estabelecimento_id, tipo_lancamento_id, regime_tributario_id) WITH (fillfactor='100', deduplicate_items='true') USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `mapeamento_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `tipo_lancamento_id` | `integer` | Não | `` | FK→public.dom_fiscal_tipo_lancamento_ibs(tipo_lancamento_id) |  |
| `regime_tributario_id` | `integer` | Sim | `` | FK→public.dom_regime_tributario_cliente(regime_tributario_id) |  |
| `conta_contabil_debito` | `character varying(50)` | Sim | `` |  |  |
| `conta_contabil_credito` | `character varying(50)` | Sim | `` |  |  |
| `centro_custo_padrao` | `character varying(50)` | Sim | `` |  |  |
| `historico_padrao` | `character varying(255)` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |

## public.fiscal_template
**PK**: `pk_fiscal_template` (template_id)

**Foreign Keys (FK)**:
- `fk_fiscal_template_ncm`: (ncm_codigo) → public.dom_ncm(ncm_codigo)
- `fk_fiscal_template_operacao`: (operacao_fiscal_id) → public.dom_operacao_fiscal(operacao_fiscal_id)
- `fk_fiscal_template_regime`: (regime_tributario_id) → public.dom_regime_tributario_cliente(regime_tributario_id)
- `fk_fiscal_template_segmento`: (segmento_id) → public.dom_segmento_cliente(segmento_id)
- `fk_fiscal_template_tipo_item`: (tipo_item_fiscal_id) → public.dom_tipo_item_fiscal(tipo_item_fiscal_id)

**Índices**:
- `ix_fiscal_template_lookup`: (regime_tributario_id, segmento_id, uf_origem, uf_destino, ncm_codigo, tipo_item_fiscal_id, operacao_fiscal_id, vigencia_inicio, vigencia_fim) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `template_id` | `uuid` | Não | `` | PK |  |
| `nome` | `character varying(150)` | Não | `` |  |  |
| `descricao` | `character varying(500)` | Sim | `` |  |  |
| `regime_tributario_id` | `integer` | Não | `` | FK→public.dom_regime_tributario_cliente(regime_tributario_id) |  |
| `segmento_id` | `integer` | Não | `` | FK→public.dom_segmento_cliente(segmento_id) |  |
| `uf_origem` | `character(2)` | Não | `` |  |  |
| `uf_destino` | `character(2)` | Não | `` |  |  |
| `ncm_codigo` | `character(8)` | Não | `` | FK→public.dom_ncm(ncm_codigo) |  |
| `tipo_item_fiscal_id` | `integer` | Não | `` | FK→public.dom_tipo_item_fiscal(tipo_item_fiscal_id) |  |
| `operacao_fiscal_id` | `integer` | Não | `` | FK→public.dom_operacao_fiscal(operacao_fiscal_id) |  |
| `versao` | `integer` | Não | `1` |  |  |
| `vigencia_inicio` | `date` | Não | `` |  |  |
| `vigencia_fim` | `date` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `criado_em` | `timestamp without time zone` | Não | `now()` |  |  |
| `criado_por` | `character varying(50)` | Sim | `` |  |  |

## public.fiscal_template_pendente
**PK**: `fiscal_template_pendente_pkey` (pendencia_id)

**Índices**:
- `ix_fiscal_template_pendente_ncm_ufs`: (ncm_codigo, uf_origem, uf_destino) USING btree
- `ix_fiscal_template_pendente_tenant_status`: (tenant_id, status, data_registro DESC) USING btree
- `ux_fiscal_template_pendente_combo_aberta`: UNIQUE (tenant_id, regime_tributario_id, ncm_codigo, uf_origem, uf_destino, documento_tipo) USING btree WHERE ((status)::text = ANY ((ARRAY['ABERTA'::character varying, 'EM_ANALISE'::character varying])::text[]))

**Outras restrições**:
- CONSTRAINT chk_fiscal_template_pendente_status CHECK (((status)::text = ANY ((ARRAY['ABERTA'::character varying, 'EM_ANALISE'::character varying, 'RESOLVIDA'::character varying, 'IGNORADA'::character varying])::text[])))

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `pendencia_id` | `bigint` | Não | `` | PK |  |
| `tenant_id` | `uuid` | Não | `` |  |  |
| `data_registro` | `timestamp without time zone` | Não | `now()` |  |  |
| `origem_fluxo` | `character varying(30)` | Não | `` |  |  |
| `usuario_solicitante` | `character varying(100)` | Não | `` |  |  |
| `usuario_solicitante_id` | `uuid` | Sim | `` |  |  |
| `documento_tipo` | `character varying(20)` | Não | `` |  |  |
| `operacao_fiscal_id` | `integer` | Sim | `` |  |  |
| `regime_tributario_id` | `integer` | Não | `` |  |  |
| `segmento_id` | `integer` | Sim | `` |  |  |
| `ncm_codigo` | `character(8)` | Não | `` |  |  |
| `tipo_item_fiscal_id` | `integer` | Sim | `` |  |  |
| `uf_origem` | `character(2)` | Não | `` |  |  |
| `uf_destino` | `character(2)` | Não | `` |  |  |
| `emissao_bloqueada_id` | `bigint` | Sim | `` |  |  |
| `descricao_solicitacao` | `text` | Sim | `` |  |  |
| `status` | `character varying(20)` | Não | `'ABERTA'::character varying` |  |  |
| `prioridade` | `smallint` | Não | `0` |  |  |
| `qtd_tentativas` | `smallint` | Não | `1` |  |  |
| `data_ultima_tentativa` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_resolucao` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_responsavel` | `character varying(100)` | Sim | `` |  |  |
| `template_id_resolvido` | `bigint` | Sim | `` |  |  |
| `observacao_resolucao` | `text` | Sim | `` |  |  |

## public.fiscal_template_regra
**PK**: `pk_fiscal_template_regra` (template_regra_id)

**Foreign Keys (FK)**:
- `fk_fiscal_template_regra_cfop`: (cfop_codigo) → public.dom_cfop(cfop_codigo)
- `fk_fiscal_template_regra_csosn`: (csosn_id) → public.dom_sn_csosn(csosn_id)
- `fk_fiscal_template_regra_cst_cofins`: (cst_cofins_id) → public.dom_cst_cofins(cst_cofins_id)
- `fk_fiscal_template_regra_cst_icms`: (cst_icms_id) → public.dom_cst_icms(cst_icms_id)
- `fk_fiscal_template_regra_cst_pis`: (cst_pis_id) → public.dom_cst_pis(cst_pis_id)
- `fk_fiscal_template_regra_template`: (template_id) → public.fiscal_template(template_id)

**Índices**:
- `ix_fiscal_template_regra_template`: (template_id, cfop_codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `template_regra_id` | `uuid` | Não | `` | PK |  |
| `template_id` | `uuid` | Não | `` | FK→public.fiscal_template(template_id) |  |
| `cfop_codigo` | `character varying(4)` | Não | `` | FK→public.dom_cfop(cfop_codigo) |  |
| `cst_icms_id` | `integer` | Sim | `` | FK→public.dom_cst_icms(cst_icms_id) |  |
| `csosn_id` | `integer` | Sim | `` | FK→public.dom_sn_csosn(csosn_id) |  |
| `cst_pis_id` | `integer` | Sim | `` | FK→public.dom_cst_pis(cst_pis_id) |  |
| `cst_cofins_id` | `integer` | Sim | `` | FK→public.dom_cst_cofins(cst_cofins_id) |  |
| `aliquota_icms` | `numeric(5,2)` | Sim | `` |  |  |
| `aliquota_pis` | `numeric(5,2)` | Sim | `` |  |  |
| `aliquota_cofins` | `numeric(5,2)` | Sim | `` |  |  |
| `aliquota_ipi` | `numeric(5,2)` | Sim | `` |  |  |
| `reducao_bc_icms` | `numeric(5,2)` | Sim | `` |  |  |
| `modo_calculo_st` | `character varying(30)` | Sim | `` |  |  |
| `observacao_fiscal` | `character varying(500)` | Sim | `` |  |  |

## public.fone
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_fone_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_fone_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pessoa(tenant_id) |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `numero` | `character varying(15)` | Não | `` |  |  |
| `ddd` | `character varying(3)` | Sim | `` |  |  |
| `local` | `character varying(50)` | Sim | `` |  |  |
| `fone_id` | `bigint` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.formapagto
**PK**: `pk_formapagto` (tenant_id, formapagto_id)

**Foreign Keys (FK)**:
- `fk_formapagto_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)

**Índices**:
- `idx_formapagto_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id) |  |
| `formapagto_id` | `integer` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `status` | `boolean` | Não | `` |  |  |
| `contab_tesora` | `boolean` | Sim | `` |  |  |
| `baixaauto` | `boolean` | Sim | `` |  |  |
| `contab_balcao` | `boolean` | Sim | `` |  |  |
| `func` | `boolean` | Sim | `` |  |  |
| `somatesora` | `boolean` | Sim | `` |  |  |
| `debitocredito` | `character(1)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.fornecedor
**PK**: `pk_fornecedor` (tenant_id, fornecedor_id)

**Foreign Keys (FK)**:
- `fk_fornecedor_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_fornecedor_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_fornecedor_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_fornecedor_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.pessoa(tenant_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `contato` | `character varying(30)` | Sim | `` |  |  |
| `estabelecimento_id` | `integer` | Sim | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.fornecedorcomprador
**PK**: `pk_fornecedorcomprador` (tenant_id, usuario_id, fornecedor_id)

**Foreign Keys (FK)**:
- `fk_fornecedorcomprador_fornecedor`: (tenant_id, fornecedor_id) → public.fornecedor(tenant_id, fornecedor_id)
- `fk_fornecedorcomprador_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_fornecedorcomprador_tenant_id_fornecedor_id`: (tenant_id, fornecedor_id) USING btree
- `idx_fornecedorcomprador_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.fornecedor(tenant_id); public.usuario(tenant_id) |  |
| `usuario_id` | `integer` | Não | `` | PK · FK→public.usuario(usuario_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | PK · FK→public.fornecedor(fornecedor_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ibge
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `ibge_id` | `integer` | Não | `` |  |  |
| `municipio` | `character varying(50)` | Não | `` |  |  |
| `estado` | `character varying(100)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ibptax
**PK**: `pk_ibptax` (tenant_id, ibptax_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `ibptax_id` | `bigint` | Não | `` | PK |  |
| `codg_ncm` | `character varying(10)` | Não | `` |  |  |
| `tabela` | `character varying(20)` | Não | `` |  |  |
| `descricao` | `text` | Não | `` |  |  |
| `aliq_nac` | `numeric(5,4)` | Não | `` |  |  |
| `aliq_uf` | `numeric(5,4)` | Não | `` |  |  |
| `aliq_imp` | `numeric(5,4)` | Não | `` |  |  |
| `vigencia_ini` | `date` | Não | `` |  |  |
| `vigencia_fim` | `date` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ibs_apuracao_periodo
**PK**: `pk_ibs_apuracao_periodo` (tenant_id, empresa_id, estabelecimento_id, ano_mes)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | PK |  |
| `ano_mes` | `character(7)` | Não | `` | PK |  |
| `debito_total` | `numeric(18,2)` | Não | `0` |  |  |
| `credito_total` | `numeric(18,2)` | Não | `0` |  |  |
| `saldo_anterior` | `numeric(18,2)` | Não | `0` |  |  |
| `saldo_atual` | `numeric(18,2)` | Não | `0` |  |  |
| `status_fechamento` | `character varying(20)` | Não | `'ABERTO'::character varying` |  |  |
| `data_fechamento` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_fechamento` | `character varying(100)` | Sim | `` |  |  |

## public.ibs_credito_lancamento
**PK**: `pk_ibs_credito_lancamento` (tenant_id, credito_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `credito_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `estabelecimento_id` | `integer` | Não | `` |  |  |
| `documento_tipo` | `character varying(20)` | Não | `` |  |  |
| `documento_id` | `bigint` | Não | `` |  |  |
| `documento_numero` | `character varying(50)` | Sim | `` |  |  |
| `documento_serie` | `character varying(10)` | Sim | `` |  |  |
| `documento_data` | `date` | Não | `` |  |  |
| `produto_id` | `bigint` | Sim | `` |  |  |
| `cliente_id` | `bigint` | Sim | `` |  |  |
| `fornecedor_id` | `bigint` | Sim | `` |  |  |
| `base_calculo_ibs` | `numeric(18,2)` | Não | `` |  |  |
| `aliquota_ibs` | `numeric(7,4)` | Não | `` |  |  |
| `valor_ibs` | `numeric(18,2)` | Não | `` |  |  |
| `perc_credito_aplicavel` | `numeric(7,4)` | Não | `1.0000` |  |  |
| `valor_credito_ibs` | `numeric(18,2)` | Não | `` |  |  |
| `tipo_credito` | `character varying(50)` | Sim | `` |  |  |
| `origem_regra` | `character varying(100)` | Sim | `` |  |  |
| `ano_mes_apuracao` | `character(7)` | Sim | `` |  |  |
| `aproveitado` | `boolean` | Não | `false` |  |  |
| `data_aproveitamento` | `date` | Sim | `` |  |  |
| `usuario_aproveitamento` | `character varying(100)` | Sim | `` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |

## public.ie
**PK**: `pk_ie` (tenant_id, ie_id)

**Foreign Keys (FK)**:
- `fk_ie_endereco`: (tenant_id, endereco_id) → public.endereco(tenant_id, endereco_id)
- `fk_ie_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_ie_tenant_id_endereco_id`: (tenant_id, endereco_id) USING btree
- `idx_ie_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.endereco(tenant_id); public.pessoa(tenant_id) |  |
| `ie_id` | `integer` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Sim | `` | FK→public.pessoa(pessoa_id) |  |
| `numr_ie` | `character varying(50)` | Não | `` |  |  |
| `endereco_id` | `bigint` | Sim | `` | FK→public.endereco(endereco_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.im
**PK**: `pk_im` (tenant_id, im_id)

**Foreign Keys (FK)**:
- `fk_im_endereco`: (tenant_id, endereco_id) → public.endereco(tenant_id, endereco_id)
- `fk_im_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_im_tenant_id_endereco_id`: (tenant_id, endereco_id) USING btree
- `idx_im_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.endereco(tenant_id); public.pessoa(tenant_id) |  |
| `im_id` | `integer` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Sim | `` | FK→public.pessoa(pessoa_id) |  |
| `numr_im` | `character varying(50)` | Não | `` |  |  |
| `endereco_id` | `bigint` | Sim | `` | FK→public.endereco(endereco_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.importacao_clientes
**PK**: `importacao_clientes_pkey` (importacao_id)

**Índices**:
- `ix_importacao_clientes_tenant_empresa`: (tenant_id, empresa_id, data_importacao DESC) USING btree
- `ix_importacao_clientes_usuario`: (tenant_id, usuario_id, data_importacao DESC) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `importacao_id` | `bigint` | Não | `` | PK |  |
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `usuario_id` | `integer` | Não | `` |  |  |
| `origem_cadastro` | `character varying(50)` | Não | `` |  |  |
| `descricao_origem` | `text` | Sim | `` |  |  |
| `quantidade_registros` | `integer` | Não | `` |  |  |
| `data_importacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `declaracao_lgpd_ok` | `boolean` | Não | `false` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.imprel
**PK**: `pk_imprel` (tenant_id, imprel_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `imprel_id` | `bigint` | Não | `` | PK |  |
| `relatorio` | `character varying(60)` | Não | `` |  |  |
| `caminho` | `text` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.inventario
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_inventario_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_inventario_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_inventario_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_inventario_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.estabelecimento(tenant_id); public.produto(tenant_id) |  |
| `numr_lote` | `bigint` | Não | `` |  |  |
| `seq` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `dt_lote` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `tipo_mov` | `character(2)` | Não | `` |  |  |
| `registro` | `character(1)` | Sim | `` |  |  |
| `qtd_anterior` | `numeric(18,3)` | Sim | `` |  |  |
| `qtd_primeira` | `numeric(18,3)` | Sim | `` |  |  |
| `qtd_segunda` | `numeric(18,3)` | Sim | `` |  |  |
| `qtd_atual` | `numeric(18,3)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.inventariorel
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `loteid` | `bigint` | Não | `` |  |  |
| `estabelecimento_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` |  |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `codg_prod` | `character varying(100)` | Não | `` |  |  |
| `desc_prod` | `character varying(100)` | Não | `` |  |  |
| `saldo_atual` | `numeric(15,2)` | Não | `` |  |  |
| `contagem1` | `numeric(10,3)` | Não | `` |  |  |
| `contagem2` | `numeric(10,3)` | Sim | `` |  |  |
| `valor_atacado` | `numeric(15,2)` | Não | `` |  |  |
| `prvendan` | `numeric(15,2)` | Não | `` |  |  |
| `prcuston` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.itemlancamento
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_itemlanc_lancamento`: (tenant_id, lancamento_id) → public.lancamento(tenant_id, lancamento_id)

**Índices**:
- `idx_itemlancamento_tenant_id_lancamento_id`: (tenant_id, lancamento_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.lancamento(tenant_id) |  |
| `lancamento_id` | `bigint` | Não | `` | FK→public.lancamento(lancamento_id) |  |
| `seq` | `integer` | Não | `` |  |  |
| `numr_doc` | `bigint` | Sim | `` |  |  |
| `formapagto_id` | `integer` | Não | `` |  |  |
| `valor_item` | `numeric(15,2)` | Não | `` |  |  |
| `status` | `character varying(1)` | Não | `` |  |  |
| `dt_vencimento` | `timestamp without time zone` | Não | `` |  |  |
| `dt_baixa` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_cancela` | `timestamp without time zone` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_desconto` | `numeric(5,4)` | Sim | `` |  |  |
| `codg_usu_baixa` | `integer` | Sim | `` |  |  |
| `numr_dp` | `character varying(20)` | Sim | `` |  |  |
| `usu_cad` | `integer` | Sim | `` |  |  |
| `usu_alt` | `integer` | Sim | `` |  |  |
| `dt_alt` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Sim | `` |  |  |
| `acerto` | `boolean` | Não | `` |  |  |
| `grp` | `integer` | Sim | `` |  |  |
| `itemgrp` | `integer` | Sim | `` |  |  |
| `perc_juros` | `numeric(5,4)` | Sim | `` |  |  |
| `doc_antigo` | `character varying(50)` | Sim | `` |  |  |
| `nossonumero` | `character varying(50)` | Sim | `` |  |  |
| `gerouremessa` | `boolean` | Sim | `` |  |  |
| `sequenciaremessa` | `integer` | Sim | `` |  |  |
| `cc_id` | `integer` | Sim | `` |  |  |
| `historico` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lancamento
**PK**: `pk_lancamento` (tenant_id, lancamento_id)

**Foreign Keys (FK)**:
- `fk_lancamento_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_lancamento_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pessoa(tenant_id) |  |
| `lancamento_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `estabelecimento_id` | `integer` | Não | `` |  |  |
| `tipovenda_id` | `integer` | Não | `` |  |  |
| `numr_doc` | `bigint` | Sim | `` |  |  |
| `tipo_lancamento` | `integer` | Não | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `nome_pessoa` | `character varying(50)` | Sim | `` |  |  |
| `pedido_id` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lgpd_base_legal
**PK**: `pk_lgpd_base_legal` (tenant_id, lgpd_base_legal_id)

**Foreign Keys (FK)**:
- `fk_lgpd_base_legal_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)

**Índices**:
- `ux_lgpd_base_legal_empresa_codigo`: UNIQUE (tenant_id, empresa_id, codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id) |  |
| `lgpd_base_legal_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `codigo` | `character varying(50)` | Não | `` |  |  |
| `descricao` | `text` | Não | `` |  |  |
| `artigo_lei` | `character varying(50)` | Sim | `` |  |  |
| `consentimento_necessario` | `boolean` | Não | `false` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lgpd_consentimento
**PK**: `pk_lgpd_consentimento` (tenant_id, lgpd_consentimento_id)

**Foreign Keys (FK)**:
- `fk_lgpd_consentimento_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_lgpd_consentimento_finalidade`: (tenant_id, lgpd_finalidade_id) → public.lgpd_finalidade_tratamento(tenant_id, lgpd_finalidade_id)

**Índices**:
- `ux_lgpd_consentimento_ativo`: UNIQUE (tenant_id, empresa_id, titular_tipo, titular_id, lgpd_finalidade_id) USING btree WHERE ((deu_consentimento = true) AND (data_revogacao IS NULL) AND (excluido = false))

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.lgpd_finalidade_tratamento(tenant_id) |  |
| `lgpd_consentimento_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `titular_tipo` | `character varying(50)` | Não | `` |  |  |
| `titular_id` | `bigint` | Não | `` |  |  |
| `lgpd_finalidade_id` | `bigint` | Não | `` | FK→public.lgpd_finalidade_tratamento(lgpd_finalidade_id) |  |
| `deu_consentimento` | `boolean` | Não | `` |  |  |
| `data_consentimento` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_revogacao` | `timestamp without time zone` | Sim | `` |  |  |
| `origem` | `character varying(100)` | Sim | `` |  |  |
| `versao_termo` | `character varying(20)` | Sim | `` |  |  |
| `ip` | `character varying(50)` | Sim | `` |  |  |
| `user_agent` | `text` | Sim | `` |  |  |
| `observacao` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lgpd_finalidade_tratamento
**PK**: `pk_lgpd_finalidade_tratamento` (tenant_id, lgpd_finalidade_id)

**Foreign Keys (FK)**:
- `fk_lgpd_finalidade_base_legal`: (tenant_id, lgpd_base_legal_id) → public.lgpd_base_legal(tenant_id, lgpd_base_legal_id)
- `fk_lgpd_finalidade_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)

**Índices**:
- `ux_lgpd_finalidade_empresa_codigo`: UNIQUE (tenant_id, empresa_id, codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.lgpd_base_legal(tenant_id); public.empresa(tenant_id) |  |
| `lgpd_finalidade_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `codigo` | `character varying(100)` | Não | `` |  |  |
| `descricao` | `text` | Não | `` |  |  |
| `categoria_dado` | `character varying(100)` | Sim | `` |  |  |
| `lgpd_base_legal_id` | `bigint` | Não | `` | FK→public.lgpd_base_legal(lgpd_base_legal_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lgpd_log_anonimizacao
**PK**: `pk_lgpd_log_anonimizacao` (tenant_id, lgpd_log_anon_id)

**Foreign Keys (FK)**:
- `fk_lgpd_log_anon_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_lgpd_log_anon_requisicao`: (tenant_id, lgpd_requisicao_id) → public.lgpd_requisicao_titular(tenant_id, lgpd_requisicao_id)
- `fk_lgpd_log_anon_usuario`: (tenant_id, usuario_responsavel_id) → public.usuario(tenant_id, usuario_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.lgpd_requisicao_titular(tenant_id); public.usuario(tenant_id) |  |
| `lgpd_log_anon_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `titular_tipo` | `character varying(50)` | Não | `` |  |  |
| `titular_id` | `bigint` | Não | `` |  |  |
| `tabela_origem` | `character varying(100)` | Não | `` |  |  |
| `chave_registro` | `character varying(200)` | Não | `` |  |  |
| `campo_afetado` | `character varying(100)` | Sim | `` |  |  |
| `tipo_operacao` | `character varying(50)` | Não | `` |  |  |
| `motivo` | `text` | Sim | `` |  |  |
| `data_operacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `lgpd_requisicao_id` | `bigint` | Sim | `` | FK→public.lgpd_requisicao_titular(lgpd_requisicao_id) |  |
| `usuario_responsavel_id` | `integer` | Sim | `` | FK→public.usuario(usuario_id) |  |
| `valor_anterior` | `text` | Sim | `` |  |  |
| `valor_novo` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lgpd_requisicao_titular
**PK**: `pk_lgpd_requisicao_titular` (tenant_id, lgpd_requisicao_id)

**Foreign Keys (FK)**:
- `fk_lgpd_requisicao_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_lgpd_requisicao_status`: (tenant_id, lgpd_status_requisicao_id) → public.lgpd_status_requisicao(tenant_id, lgpd_status_requisicao_id)
- `fk_lgpd_requisicao_tipo`: (tenant_id, lgpd_tipo_requisicao_id) → public.lgpd_tipo_requisicao(tenant_id, lgpd_tipo_requisicao_id)
- `fk_lgpd_requisicao_usuario_resp`: (tenant_id, usuario_responsavel_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `ux_lgpd_requisicao_protocolo`: UNIQUE (tenant_id, empresa_id, protocolo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.lgpd_status_requisicao(tenant_id); public.lgpd_tipo_requisicao(tenant_id); public.usuario(tenant_id) |  |
| `lgpd_requisicao_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `protocolo` | `character varying(50)` | Não | `` |  |  |
| `titular_tipo` | `character varying(50)` | Não | `` |  |  |
| `titular_id` | `bigint` | Não | `` |  |  |
| `lgpd_tipo_requisicao_id` | `smallint` | Não | `` | FK→public.lgpd_tipo_requisicao(lgpd_tipo_requisicao_id) |  |
| `lgpd_status_requisicao_id` | `smallint` | Não | `` | FK→public.lgpd_status_requisicao(lgpd_status_requisicao_id) |  |
| `canal_origem` | `character varying(50)` | Sim | `` |  |  |
| `data_solicitacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_limite_resposta` | `timestamp without time zone` | Sim | `` |  |  |
| `data_resposta` | `timestamp without time zone` | Sim | `` |  |  |
| `usuario_responsavel_id` | `integer` | Sim | `` | FK→public.usuario(usuario_id) |  |
| `descricao_solicitacao` | `text` | Sim | `` |  |  |
| `resposta_fornecida` | `text` | Sim | `` |  |  |
| `anexos_referencia` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.lgpd_status_requisicao
**PK**: `pk_lgpd_status_requisicao` (tenant_id, lgpd_status_requisicao_id)

**Índices**:
- `ux_lgpd_status_requisicao_codigo`: UNIQUE (tenant_id, codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `lgpd_status_requisicao_id` | `smallint` | Não | `` | PK |  |
| `codigo` | `character varying(50)` | Não | `` |  |  |
| `descricao` | `character varying(200)` | Não | `` |  |  |

## public.lgpd_tipo_requisicao
**PK**: `pk_lgpd_tipo_requisicao` (tenant_id, lgpd_tipo_requisicao_id)

**Índices**:
- `ux_lgpd_tipo_requisicao_codigo`: UNIQUE (tenant_id, codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `lgpd_tipo_requisicao_id` | `smallint` | Não | `` | PK |  |
| `codigo` | `character varying(50)` | Não | `` |  |  |
| `descricao` | `character varying(200)` | Não | `` |  |  |

## public.mensagemsefaz
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `erro_id` | `bigint` | Sim | `` |  |  |
| `tipo` | `character(10)` | Sim | `` |  |  |
| `motivo` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.menu
**PK**: `pk_menu` (tenant_id, menuid)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `menuid` | `character varying(60)` | Não | `` | PK |  |
| `descmenu` | `character varying(60)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mfa010
**PK**: `pk_mfa010_1` (tenant_id, mfa010_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `mfa010_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `character(2)` | Não | `` |  |  |
| `transp_id` | `integer` | Não | `` |  |  |
| `mfafilial` | `character varying(2)` | Não | `` |  |  |
| `mfaloja` | `character varying(2)` | Não | `` |  |  |
| `mfadoc` | `bigint` | Não | `` |  |  |
| `mfaemissao` | `timestamp without time zone` | Não | `` |  |  |
| `mfaprefixo` | `character varying(3)` | Não | `` |  |  |
| `tipodocfiscal` | `character varying(1)` | Não | `` |  |  |
| `mfacliente` | `character varying(6)` | Não | `` |  |  |
| `mfaserie` | `character varying(3)` | Sim | `` |  |  |
| `mfafrete` | `numeric(15,2)` | Sim | `` |  |  |
| `mfavalicm` | `numeric(15,2)` | Sim | `` |  |  |
| `mfabaseicm` | `numeric(5,4)` | Sim | `` |  |  |
| `mfavalipi` | `numeric(15,2)` | Sim | `` |  |  |
| `mfabaseipi` | `numeric(5,4)` | Sim | `` |  |  |
| `mfavolume1` | `numeric(15,2)` | Sim | `` |  |  |
| `mfapliqui` | `numeric(15,2)` | Sim | `` |  |  |
| `mfapbruto` | `numeric(15,2)` | Sim | `` |  |  |
| `mfadtlanc` | `timestamp without time zone` | Sim | `` |  |  |
| `mfatiporem` | `character varying(1)` | Sim | `` |  |  |
| `mfanfeemise` | `timestamp without time zone` | Sim | `` |  |  |
| `mfacodprot` | `character varying(50)` | Sim | `` |  |  |
| `mfacodstat` | `integer` | Sim | `` |  |  |
| `mfacodmore` | `integer` | Sim | `` |  |  |
| `mfachavenfe` | `character varying(100)` | Sim | `` |  |  |
| `mfamotresu` | `character varying(600)` | Sim | `` |  |  |
| `mfacodreci` | `character varying(80)` | Sim | `` |  |  |
| `mfalotenfe` | `character varying(30)` | Sim | `` |  |  |
| `mfaplaca` | `character varying(8)` | Sim | `` |  |  |
| `mfaufplaca` | `character varying(2)` | Sim | `` |  |  |
| `mfacodsitt` | `character varying(60)` | Sim | `` |  |  |
| `mfadtensai` | `timestamp without time zone` | Sim | `` |  |  |
| `tipofrete` | `character(1)` | Sim | `` |  |  |
| `mfadtdigit` | `timestamp without time zone` | Sim | `` |  |  |
| `mfavaltot` | `numeric(15,2)` | Sim | `` |  |  |
| `mfabasicmst` | `numeric(15,2)` | Sim | `` |  |  |
| `mfavalicmst` | `numeric(15,2)` | Sim | `` |  |  |
| `mfavalliqui` | `numeric(15,2)` | Sim | `` |  |  |
| `mfaobsnota` | `character varying(600)` | Sim | `` |  |  |
| `mfaemailenviado` | `smallint` | Sim | `` |  |  |
| `mfaindfinal` | `integer` | Sim | `` |  |  |
| `mfaiddest` | `integer` | Sim | `` |  |  |
| `indpres` | `integer` | Sim | `` |  |  |
| `chavenfedev` | `character varying(100)` | Sim | `` |  |  |
| `mfafinnfe` | `integer` | Sim | `` |  |  |
| `mfanomeconsumidor` | `character varying(60)` | Sim | `` |  |  |
| `mfacpfconsumidor` | `character varying(14)` | Sim | `` |  |  |
| `vfcpst` | `numeric(15,2)` | Sim | `` |  |  |
| `vfcpstret` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `tpopera` | `integer` | Sim | `` |  |  |
| `imptpnome` | `integer` | Sim | `` |  |  |
| `indintermed` | `integer` | Sim | `` |  |  |
| `tpcontribuinte` | `integer` | Sim | `` |  |  |
| `endentregaid` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mfi010
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_mfi010_mfa010`: (tenant_id, mfa010_id) → public.mfa010(tenant_id, mfa010_id)

**Índices**:
- `idx_mfi010_tenant_id_mfa010_id`: (tenant_id, mfa010_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.mfa010(tenant_id) |  |
| `mfa010_id` | `bigint` | Não | `` | FK→public.mfa010(mfa010_id) |  |
| `mfi010_id` | `integer` | Não | `` |  |  |
| `mfifilial` | `character varying(2)` | Não | `` |  |  |
| `mfiloja` | `character varying(2)` | Não | `` |  |  |
| `mfilocal` | `character varying(2)` | Não | `` |  |  |
| `mfidoc` | `bigint` | Não | `` |  |  |
| `mfiitem` | `integer` | Não | `` |  |  |
| `mficod` | `character varying(15)` | Não | `` |  |  |
| `mfium` | `character varying(6)` | Sim | `` |  |  |
| `mfiquant` | `numeric(15,2)` | Sim | `` |  |  |
| `mfiprcven` | `numeric(15,2)` | Sim | `` |  |  |
| `mfitotal` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivalipi` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivalicm` | `numeric(15,2)` | Sim | `` |  |  |
| `mficf` | `character varying(10)` | Sim | `` |  |  |
| `mfidesc` | `numeric(15,2)` | Sim | `` |  |  |
| `mfiipi` | `numeric(15,2)` | Sim | `` |  |  |
| `mfipicm` | `numeric(15,2)` | Sim | `` |  |  |
| `mfiemissao` | `timestamp without time zone` | Sim | `` |  |  |
| `mfidescon` | `numeric(15,2)` | Sim | `` |  |  |
| `mfiqtdedev` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivaldev` | `numeric(15,2)` | Sim | `` |  |  |
| `mfibaseicm` | `numeric(5,4)` | Sim | `` |  |  |
| `mficlasfis` | `integer` | Não | `` |  |  |
| `mfivalfre` | `numeric(15,2)` | Sim | `` |  |  |
| `mfilicita` | `character varying(6)` | Sim | `` |  |  |
| `mfiqtdafat` | `numeric(15,2)` | Sim | `` |  |  |
| `mfisitrib` | `integer` | Sim | `` |  |  |
| `mfialiicms` | `numeric(15,2)` | Sim | `` |  |  |
| `mfibasicmst` | `numeric(15,2)` | Sim | `` |  |  |
| `mfialiicmst` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivalicmst` | `numeric(15,2)` | Sim | `` |  |  |
| `mfialiicmred` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivalboni` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivaltroca` | `numeric(15,2)` | Sim | `` |  |  |
| `mfivalliq` | `numeric(15,2)` | Sim | `` |  |  |
| `vbcfcpstret` | `numeric(15,2)` | Sim | `` |  |  |
| `pfcpstret` | `numeric(15,2)` | Sim | `` |  |  |
| `vfcpstret` | `numeric(15,2)` | Sim | `` |  |  |
| `mficean` | `character varying(50)` | Sim | `` |  |  |
| `mficeantrib` | `character varying(50)` | Sim | `` |  |  |
| `piscst` | `character varying(3)` | Sim | `` |  |  |
| `cofinscst` | `character varying(3)` | Sim | `` |  |  |
| `pisvbc` | `numeric(15,2)` | Sim | `` |  |  |
| `pisppis` | `numeric(15,2)` | Sim | `` |  |  |
| `pisvpis` | `numeric(15,2)` | Sim | `` |  |  |
| `cofinsvbc` | `numeric(15,2)` | Sim | `` |  |  |
| `cofinspcofins` | `numeric(15,2)` | Sim | `` |  |  |
| `cofinsvcofins` | `numeric(15,2)` | Sim | `` |  |  |
| `pisqbcprod` | `numeric(15,2)` | Sim | `` |  |  |
| `pisvaliqprod` | `numeric(15,4)` | Sim | `` |  |  |
| `cofinsqbcprod` | `numeric(15,2)` | Sim | `` |  |  |
| `cofinsvaliqprod` | `numeric(15,4)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mftclasfistri
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `mftcodigo` | `integer` | Não | `` |  |  |
| `mftdescri` | `character varying(100)` | Sim | `` |  |  |
| `mftcodfis` | `character varying(3)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mp
**PK**: `pk_mp` (tenant_id, produto_id_pa, produto_id_mp)

**Foreign Keys (FK)**:
- `fk_mp_produto`: (tenant_id, produto_id_pa) → public.produto(tenant_id, produto_id)
- `fk_mp_produto1`: (tenant_id, produto_id_mp) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_mp_tenant_id_produto_id_mp`: (tenant_id, produto_id_mp) USING btree
- `idx_mp_tenant_id_produto_id_pa`: (tenant_id, produto_id_pa) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.produto(tenant_id); public.produto(tenant_id) |  |
| `produto_id_pa` | `bigint` | Não | `` | PK · FK→public.produto(produto_id) |  |
| `produto_id_mp` | `bigint` | Não | `` | PK · FK→public.produto(produto_id) |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mtacidade
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_uf_cidade`: (tenant_id, mtauf) → public.mtauf(tenant_id, mtauf)

**Índices**:
- `idx_mtacidade_tenant_id_mtauf`: (tenant_id, mtauf) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.mtauf(tenant_id) |  |
| `mtacodcid` | `integer` | Não | `` |  |  |
| `mtauf` | `character(2)` | Não | `` | FK→public.mtauf(mtauf) |  |
| `mtadesc` | `character varying(50)` | Sim | `` |  |  |
| `mtadata` | `timestamp without time zone` | Sim | `` |  |  |
| `mtacodibge` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mtauf
**PK**: `pk_mtauf` (tenant_id, mtauf)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `mtauf` | `character(2)` | Não | `` | PK |  |
| `mtadesc` | `character varying(50)` | Sim | `` |  |  |
| `mtacodiibge` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.mtsittribu
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `mtscodigo` | `integer` | Não | `` |  |  |
| `mtsdescri` | `character varying(200)` | Sim | `` |  |  |
| `mtscodfis` | `character varying(10)` | Sim | `` |  |  |
| `mtstipo` | `character(10)` | Sim | `` |  |  |
| `mtscfopre` | `character varying(10)` | Sim | `` |  |  |
| `mtsgerasint` | `boolean` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.nf
**PK**: `pk_nf` (tenant_id, nf_id)

**Foreign Keys (FK)**:
- `fk_nf_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_nf_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)
- `fk_nf_transportadora`: (tenant_id, transp_id) → public.transportadora(tenant_id, transp_id)

**Índices**:
- `idx_nf_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_nf_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree
- `idx_nf_tenant_id_transp_id`: (tenant_id, transp_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.pessoa(tenant_id); public.transportadora(tenant_id) |  |
| `nf_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `modelo_doc` | `character varying(3)` | Sim | `` |  |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `nf_tipo` | `character varying(2)` | Não | `` |  |  |
| `transp_id` | `bigint` | Não | `` | FK→public.transportadora(transp_id) |  |
| `numr_nota` | `integer` | Não | `` |  |  |
| `serie_nota` | `character varying(6)` | Não | `` |  |  |
| `dt_emissao` | `timestamp without time zone` | Não | `` |  |  |
| `dt_entrasai` | `timestamp without time zone` | Sim | `` |  |  |
| `status` | `character varying(50)` | Não | `` |  |  |
| `dt_cancela` | `timestamp without time zone` | Sim | `` |  |  |
| `qtd_volume` | `numeric(15,2)` | Sim | `` |  |  |
| `peso_bruto` | `numeric(15,2)` | Sim | `` |  |  |
| `peso_liquido` | `numeric(15,2)` | Sim | `` |  |  |
| `numr_req_dev` | `integer` | Sim | `` |  |  |
| `indpres` | `integer` | Sim | `` |  |  |
| `iddest` | `integer` | Sim | `` |  |  |
| `indintermed` | `integer` | Sim | `` |  |  |
| `tpcontribuinte` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.nfceconfig
**PK**: `pk_nfceconfig` (tenant_id, estabelecimento_id)

**Foreign Keys (FK)**:
- `fk_nfceconfig_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id) ON DELETE CASCADE

**Outras restrições**:
- CONSTRAINT ck_nfceconfig_ambiente CHECK (((ambiente)::text = ANY ((ARRAY['homolog'::character varying, 'producao'::character varying])::text[])))
- CONSTRAINT ck_nfceconfig_impressao CHECK (((impressao)::text = ANY ((ARRAY['a4'::character varying, 'ecf'::character varying, 'termica'::character varying])::text[])))

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | PK · FK→public.estabelecimento(estabelecimento_id) |  |
| `ambiente` | `character varying(20)` | Não | `` |  |  |
| `csc_id` | `character varying(10)` | Não | `` |  |  |
| `csc_token` | `character varying(64)` | Não | `` |  |  |
| `serie` | `character varying(4)` | Não | `` |  |  |
| `prox_numero` | `bigint` | Não | `` |  |  |
| `impressao` | `character varying(16)` | Não | `'termica'::character varying` |  |  |
| `contingencia` | `boolean` | Não | `false` |  |  |
| `ativo` | `boolean` | Não | `false` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.nfeconfig
**PK**: `pk_nfeconfig` (tenant_id, estabelecimento_id)

**Foreign Keys (FK)**:
- `fk_nfeconfig_certificadoa1`: (cert_tenant_id, cert_id) → public.certificadoa1(tenant_id, cert_id) ON DELETE SET NULL
- `fk_nfeconfig_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id) ON DELETE CASCADE

**Índices**:
- `idx_nfeconfig_cert`: (cert_tenant_id, cert_id) USING btree

**Outras restrições**:
- CONSTRAINT ck_nfeconfig_ambiente CHECK (((ambiente)::text = ANY ((ARRAY['homolog'::character varying, 'producao'::character varying])::text[])))

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | PK · FK→public.estabelecimento(estabelecimento_id) |  |
| `ambiente` | `character varying(20)` | Não | `` |  |  |
| `serie` | `character varying(4)` | Não | `` |  |  |
| `prox_numero` | `bigint` | Não | `` |  |  |
| `cert_tenant_id` | `uuid` | Sim | `` | FK→public.certificadoa1(tenant_id) |  |
| `cert_id` | `uuid` | Sim | `` | FK→public.certificadoa1(cert_id) |  |
| `certificado_alias` | `character varying(120)` | Sim | `` |  |  |
| `certificado_ult_validacao` | `timestamp without time zone` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `false` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.nfemotivoresultado
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `codigo` | `integer` | Não | `` |  |  |
| `descricao` | `character varying(255)` | Sim | `` |  |  |
| `tabela` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.nfitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_nfitem_nf`: (tenant_id, nf_id) → public.nf(tenant_id, nf_id)
- `fk_nfitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_nfitem_tenant_id_nf_id`: (tenant_id, nf_id) USING btree
- `idx_nfitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.nf(tenant_id); public.produto(tenant_id) |  |
| `nf_id` | `bigint` | Não | `` | FK→public.nf(nf_id) |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `cfop_id` | `character varying(10)` | Sim | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `stributaria` | `character varying(4)` | Sim | `` |  |  |
| `vlr_base_icms` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_icms` | `real` | Sim | `` |  |  |
| `vlr_icms` | `numeric(15,2)` | Sim | `` |  |  |
| `vlr_base_icms_subst` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_icms_subst` | `real` | Sim | `` |  |  |
| `vlr_icms_subst` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_reducao_icms` | `real` | Sim | `` |  |  |
| `perc_iva` | `real` | Sim | `` |  |  |
| `perc_ipi` | `real` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.nfseconfig
**PK**: `pk_nfseconfig` (tenant_id, estabelecimento_id)

**Foreign Keys (FK)**:
- `fk_nfseconfig_certificadoa1`: (cert_tenant_id, cert_id) → public.certificadoa1(tenant_id, cert_id) ON DELETE SET NULL
- `fk_nfseconfig_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id) ON DELETE CASCADE

**Índices**:
- `idx_nfseconfig_cert`: (cert_tenant_id, cert_id) USING btree

**Outras restrições**:
- CONSTRAINT ck_nfseconfig_ambiente CHECK (((ambiente)::text = ANY ((ARRAY['homolog'::character varying, 'producao'::character varying])::text[])))
- CONSTRAINT ck_nfseconfig_provedor CHECK (((provedor)::text = ANY ((ARRAY['ABRASF'::character varying, 'Betha'::character varying, 'ISSNet'::character varying, 'Ginfes'::character varying, 'Outros'::character varying])::text[])))
- CONSTRAINT ck_nfseconfig_regime CHECK (((regime_municipal)::text = ANY ((ARRAY['normal'::character varying, 'simples'::character varying, 'mei'::character varying, 'outros'::character varying])::text[])))

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `estabelecimento_id` | `integer` | Não | `` | PK · FK→public.estabelecimento(estabelecimento_id) |  |
| `ambiente` | `character varying(20)` | Não | `` |  |  |
| `inscricao_municipal` | `character varying(20)` | Não | `` |  |  |
| `codigo_municipio_ibge` | `integer` | Não | `` |  |  |
| `provedor` | `character varying(24)` | Não | `` |  |  |
| `rps_serie` | `character varying(5)` | Não | `` |  |  |
| `rps_prox_numero` | `bigint` | Não | `` |  |  |
| `cnae` | `character varying(10)` | Sim | `` |  |  |
| `item_lista_servico` | `character varying(10)` | Sim | `` |  |  |
| `aliquota_iss` | `numeric(5,2)` | Sim | `` |  |  |
| `regime_municipal` | `character varying(16)` | Sim | `` |  |  |
| `credencial_login` | `character varying(120)` | Sim | `` |  |  |
| `credencial_token` | `character varying(200)` | Sim | `` |  |  |
| `cert_tenant_id` | `uuid` | Sim | `` | FK→public.certificadoa1(tenant_id) |  |
| `cert_id` | `uuid` | Sim | `` | FK→public.certificadoa1(cert_id) |  |
| `ativo` | `boolean` | Não | `false` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.notaentrada
**PK**: `pk_notaentrada` (tenant_id, entrada_id)

**Foreign Keys (FK)**:
- `fk_notaentrada_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_notaentrada_fornecedor`: (tenant_id, fornecedor_id) → public.fornecedor(tenant_id, fornecedor_id)
- `fk_notaentrada_transp`: (tenant_id, transp_id) → public.transportadora(tenant_id, transp_id)

**Índices**:
- `idx_notaentrada_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_notaentrada_tenant_id_fornecedor_id`: (tenant_id, fornecedor_id) USING btree
- `idx_notaentrada_tenant_id_transp_id`: (tenant_id, transp_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.fornecedor(tenant_id); public.transportadora(tenant_id) |  |
| `entrada_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | FK→public.fornecedor(fornecedor_id) |  |
| `transp_id` | `bigint` | Não | `` | FK→public.transportadora(transp_id) |  |
| `tipoentrada_id` | `bigint` | Não | `` |  |  |
| `pedidocompra_id` | `bigint` | Não | `` |  |  |
| `usuario_id` | `integer` | Não | `` |  |  |
| `numr_nota` | `bigint` | Não | `` |  |  |
| `serie_nota` | `character varying(10)` | Sim | `` |  |  |
| `dt_entrada` | `timestamp without time zone` | Não | `` |  |  |
| `dt_emissao` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `base_calc_icms` | `numeric(5,4)` | Sim | `` |  |  |
| `valor_icms` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_icms` | `numeric(15,2)` | Sim | `` |  |  |
| `base_calc_icms_subst` | `numeric(5,4)` | Sim | `` |  |  |
| `valor_icms_subst` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_icms_subst` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_outras` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_frete` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_ipi` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `chavenfeimportado` | `character varying(50)` | Sim | `` |  |  |
| `versaolayoutnfeimpor` | `character varying(50)` | Sim | `` |  |  |
| `dtimportacao` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.notaentradaitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_itemnotaentrada_notaentrada`: (tenant_id, entrada_id) → public.notaentrada(tenant_id, entrada_id)
- `fk_itemnotaentrada_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_notaentradaitem_cfop`: (tenant_id, cfop_id) → public.cfop(tenant_id, cfop_id)
- `fk_notaentradaitem_notaentrada`: (tenant_id, entrada_id) → public.notaentrada(tenant_id, entrada_id)
- `fk_notaentradaitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_notaentradaitem_tenant_id_cfop_id`: (tenant_id, cfop_id) USING btree
- `idx_notaentradaitem_tenant_id_entrada_id`: (tenant_id, entrada_id) USING btree
- `idx_notaentradaitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.notaentrada(tenant_id); public.produto(tenant_id); public.cfop(tenant_id); public.notaentrada(tenant_id); public.produto(tenant_id) |  |
| `entrada_id` | `bigint` | Não | `` | FK→public.notaentrada(entrada_id); public.notaentrada(entrada_id) |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id); public.produto(produto_id) |  |
| `preco_custo` | `numeric(15,2)` | Não | `` |  |  |
| `qtd_entrada` | `numeric(18,3)` | Não | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `cfop_id` | `character varying(10)` | Sim | `` | FK→public.cfop(cfop_id) |  |
| `perc_ipi` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_icms` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_icms_sub` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_frete` | `numeric(15,2)` | Sim | `` |  |  |
| `ncm` | `bigint` | Sim | `` |  |  |
| `cst` | `character varying(4)` | Sim | `` |  |  |
| `un` | `character varying(2)` | Sim | `` |  |  |
| `seqnotaitemimportado` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.obs
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_obs_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_obs_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_obs_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree
- `idx_obs_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pedido(tenant_id); public.pessoa(tenant_id) |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `pedido_id` | `bigint` | Sim | `` | FK→public.pedido(pedido_id) |  |
| `seq` | `integer` | Não | `` |  |  |
| `obs` | `text` | Não | `` |  |  |
| `tipo_registro` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.obsentrega
**PK**: `pk_obsentrega` (tenant_id, obsentrega_id)

**Foreign Keys (FK)**:
- `fk_obsentrega_entrega`: (tenant_id, entrega_id) → public.entrega(tenant_id, entrega_id)

**Índices**:
- `idx_obsentrega_tenant_id_entrega_id`: (tenant_id, entrega_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.entrega(tenant_id) |  |
| `obsentrega_id` | `bigint` | Não | `` | PK |  |
| `entrega_id` | `bigint` | Não | `` | FK→public.entrega(entrega_id) |  |
| `obs` | `text` | Não | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.os
**PK**: `pk_os` (tenant_id, os_id)

**Foreign Keys (FK)**:
- `fk_os_equipame`: (tenant_id, equipamento_id) → public.equipamento(tenant_id, equipamento_id)
- `fk_os_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_os_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_os_tenant_id_equipamento_id`: (tenant_id, equipamento_id) USING btree
- `idx_os_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_os_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.equipamento(tenant_id); public.estabelecimento(tenant_id); public.pessoa(tenant_id) |  |
| `os_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `equipamento_id` | `bigint` | Não | `` | FK→public.equipamento(equipamento_id) |  |
| `pessoa_id` | `bigint` | Sim | `` | FK→public.pessoa(pessoa_id) |  |
| `dt_os` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fecha` | `timestamp without time zone` | Sim | `` |  |  |
| `tipo_os` | `bigint` | Não | `` |  |  |
| `situacao_os` | `integer` | Não | `` |  |  |
| `km` | `numeric(18,0)` | Sim | `` |  |  |
| `ct_id` | `bigint` | Sim | `` |  |  |
| `numr_frota` | `character varying(10)` | Sim | `` |  |  |
| `cliente` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.osapontamento
**PK**: `pk_osapontamento` (tenant_id, ostarefa_id, apontamento_id)

**Foreign Keys (FK)**:
- `fk_osapontamento_ostarefa`: (tenant_id, ostarefa_id) → public.ostarefa(tenant_id, ostarefa_id)

**Índices**:
- `idx_osapontamento_tenant_id_ostarefa_id`: (tenant_id, ostarefa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.ostarefa(tenant_id) |  |
| `ostarefa_id` | `bigint` | Não | `` | PK · FK→public.ostarefa(ostarefa_id) |  |
| `apontamento_id` | `bigint` | Não | `` | PK |  |
| `datainicial` | `timestamp without time zone` | Não | `` |  |  |
| `datafinal` | `timestamp without time zone` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ospeca
**PK**: `pk_ospeca` (tenant_id, ospeca_id)

**Foreign Keys (FK)**:
- `fk_ospeca_os`: (tenant_id, os_id) → public.os(tenant_id, os_id)
- `fk_ospeca_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_ospeca_tenant_id_os_id`: (tenant_id, os_id) USING btree
- `idx_ospeca_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.os(tenant_id); public.produto(tenant_id) |  |
| `ospeca_id` | `bigint` | Não | `` | PK |  |
| `os_id` | `bigint` | Não | `` | FK→public.os(os_id) |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `solicitante_id` | `bigint` | Não | `` |  |  |
| `valor_item` | `numeric(15,2)` | Não | `` |  |  |
| `desconto_produto` | `numeric(15,2)` | Não | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `dt_garantia` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ospedido
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_ospedido_os`: (tenant_id, os_id) → public.os(tenant_id, os_id)
- `fk_ospedido_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_ospedido_tenant_id_os_id`: (tenant_id, os_id) USING btree
- `idx_ospedido_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.os(tenant_id); public.pedido(tenant_id) |  |
| `os_id` | `bigint` | Não | `` | FK→public.os(os_id) |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.osrel
**PK**: `pk_osrel` (tenant_id, os_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `os_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id_cliente` | `bigint` | Não | `` |  |  |
| `estabelecimento_id` | `integer` | Não | `` |  |  |
| `dt_os` | `timestamp without time zone` | Não | `` |  |  |
| `tipo_os` | `character varying(20)` | Não | `` |  |  |
| `situacao_os` | `character varying(20)` | Não | `` |  |  |
| `consultor_os` | `character varying(20)` | Não | `` |  |  |
| `km_os` | `bigint` | Sim | `` |  |  |
| `placa_os` | `character varying(8)` | Sim | `` |  |  |
| `dt_os_fehca` | `timestamp without time zone` | Sim | `` |  |  |
| `numr_frota_os` | `bigint` | Sim | `` |  |  |
| `nome_emp` | `character varying(100)` | Sim | `` |  |  |
| `cnpj_emp` | `character varying(30)` | Sim | `` |  |  |
| `endereco_emp` | `character varying(100)` | Sim | `` |  |  |
| `numero_emp` | `character varying(20)` | Sim | `` |  |  |
| `complem_emp` | `character varying(50)` | Sim | `` |  |  |
| `cep_emp` | `character varying(15)` | Sim | `` |  |  |
| `bairro_emp` | `character varying(50)` | Sim | `` |  |  |
| `cidade_emp` | `character varying(30)` | Sim | `` |  |  |
| `uf_emp` | `character varying(2)` | Sim | `` |  |  |
| `fone_emp` | `character varying(20)` | Sim | `` |  |  |
| `nome_cli` | `character varying(100)` | Sim | `` |  |  |
| `cnpjcpf_cli` | `character varying(30)` | Sim | `` |  |  |
| `fone_cli` | `character varying(20)` | Sim | `` |  |  |
| `desc_veiculo` | `character varying(100)` | Sim | `` |  |  |
| `cor_veiculo` | `character varying(20)` | Sim | `` |  |  |
| `marca_veiculo` | `character varying(20)` | Sim | `` |  |  |
| `tipo_veiculo` | `character varying(20)` | Sim | `` |  |  |
| `ano_veiculo` | `character varying(4)` | Sim | `` |  |  |
| `modelo_veiculo` | `character varying(4)` | Sim | `` |  |  |
| `comb_veiculo` | `character varying(20)` | Sim | `` |  |  |
| `chassi_veiculo` | `character varying(80)` | Sim | `` |  |  |
| `motor_veiculo` | `character varying(20)` | Sim | `` |  |  |
| `fone_resp` | `character varying(40)` | Sim | `` |  |  |
| `rua_cli` | `character varying(50)` | Sim | `` |  |  |
| `endereco_cli` | `character varying(50)` | Sim | `` |  |  |
| `cep_cli` | `character varying(15)` | Sim | `` |  |  |
| `numero_cli` | `character varying(10)` | Sim | `` |  |  |
| `bairro_cli` | `character varying(30)` | Sim | `` |  |  |
| `cidade_cli` | `character varying(30)` | Sim | `` |  |  |
| `uf_cli` | `character varying(2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.osrelitem
**PK**: `pk_osrelitem` (tenant_id, os_id, osrelitem_id, tipo_item)

**Foreign Keys (FK)**:
- `fk_osrelitem_os`: (tenant_id, os_id) → public.osrel(tenant_id, os_id)

**Índices**:
- `idx_osrelitem_tenant_id_os_id`: (tenant_id, os_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.osrel(tenant_id) |  |
| `os_id` | `bigint` | Não | `` | PK · FK→public.osrel(os_id) |  |
| `osrelitem_id` | `bigint` | Não | `` | PK |  |
| `tipo_item` | `character varying(1)` | Não | `` | PK |  |
| `usu_id` | `bigint` | Não | `` |  |  |
| `proserv_id` | `bigint` | Não | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `descricao` | `character varying(250)` | Não | `` |  |  |
| `valr_item` | `numeric(15,2)` | Não | `` |  |  |
| `valr_desconto` | `numeric(15,2)` | Não | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `responsavel` | `character varying(20)` | Não | `` |  |  |
| `codg_produto` | `character varying(100)` | Não | `` |  |  |
| `dt_garantia` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.osservico
**PK**: `pk_osservico` (tenant_id, os_id, osservico_id)

**Foreign Keys (FK)**:
- `fk_osservico_os`: (tenant_id, os_id) → public.os(tenant_id, os_id)
- `fk_osservico_ostarefa`: (tenant_id, ostarefa_id) → public.ostarefa(tenant_id, ostarefa_id)

**Índices**:
- `idx_osservico_tenant_id_os_id`: (tenant_id, os_id) USING btree
- `idx_osservico_tenant_id_ostarefa_id`: (tenant_id, ostarefa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.os(tenant_id); public.ostarefa(tenant_id) |  |
| `os_id` | `bigint` | Não | `` | PK · FK→public.os(os_id) |  |
| `osservico_id` | `bigint` | Não | `` | PK |  |
| `ostarefa_id` | `bigint` | Não | `` | FK→public.ostarefa(ostarefa_id) |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character(1)` | Não | `` |  |  |
| `responsavel_id` | `bigint` | Não | `` |  |  |
| `valor_servico` | `numeric(15,2)` | Não | `` |  |  |
| `descricao` | `text` | Não | `` |  |  |
| `desconto_servico` | `numeric(15,2)` | Não | `` |  |  |
| `dt_fim` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_inicio` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.ostarefa
**PK**: `pk_ostarefa` (tenant_id, ostarefa_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `ostarefa_id` | `bigint` | Não | `` | PK |  |
| `descricao` | `character varying(200)` | Não | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `perc_comissao` | `numeric(5,4)` | Não | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.osveiceqp
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_osveiceqp_os`: (tenant_id, os_id) → public.os(tenant_id, os_id)
- `fk_osveiceqp_osveiculo`: (tenant_id, veiculo_id) → public.osveiculo(tenant_id, veiculo_id)

**Índices**:
- `idx_osveiceqp_tenant_id_os_id`: (tenant_id, os_id) USING btree
- `idx_osveiceqp_tenant_id_veiculo_id`: (tenant_id, veiculo_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.os(tenant_id); public.osveiculo(tenant_id) |  |
| `os_id` | `bigint` | Não | `` | FK→public.os(os_id) |  |
| `veiculo_id` | `bigint` | Sim | `` | FK→public.osveiculo(veiculo_id) |  |
| `equipamento_id` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.osveiculo
**PK**: `pk_osveiculo` (tenant_id, veiculo_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `veiculo_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` |  |  |
| `placa` | `character varying(10)` | Não | `` |  |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `motor` | `character varying(100)` | Sim | `` |  |  |
| `chassi` | `character varying(100)` | Sim | `` |  |  |
| `numr_frota` | `character varying(10)` | Não | `` |  |  |
| `ano` | `integer` | Sim | `` |  |  |
| `modelo` | `integer` | Sim | `` |  |  |
| `combustivel_id` | `bigint` | Não | `` |  |  |
| `cor_id` | `bigint` | Sim | `` |  |  |
| `tipo_veiculo_id` | `bigint` | Sim | `` |  |  |
| `marca_id` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedido
**PK**: `pk_pedido` (tenant_id, pedido_id)

**Foreign Keys (FK)**:
- `fk_cabecareq_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_pedido_cliente`: (tenant_id, cliente_id) → public.cliente(tenant_id, cliente_id)
- `fk_pedido_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_pedido_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_pedido_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)
- `fk_pedido_vendedor`: (tenant_id, vendedor_id) → public.vendedor(tenant_id, vendedor_id)

**Índices**:
- `idx_pedido_tenant_id_cliente_id`: (tenant_id, cliente_id) USING btree
- `idx_pedido_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree
- `idx_pedido_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_pedido_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree
- `idx_pedido_tenant_id_vendedor_id`: (tenant_id, vendedor_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.cliente(tenant_id); public.empresa(tenant_id); public.estabelecimento(tenant_id); public.usuario(tenant_id); public.vendedor(tenant_id) |  |
| `pedido_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id); public.empresa(empresa_id) |  |
| `cliente_id` | `bigint` | Não | `` | FK→public.cliente(cliente_id) |  |
| `vendedor_id` | `bigint` | Não | `` | FK→public.vendedor(vendedor_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `cartaobarra_id` | `bigint` | Sim | `` |  |  |
| `usuario_libera_venda` | `integer` | Sim | `` |  |  |
| `numero_caixa_cpu` | `integer` | Sim | `` |  |  |
| `cgccpf` | `character varying(14)` | Não | `` |  |  |
| `dt_req` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `integer` | Não | `` |  |  |
| `tipo_registro` | `character varying(2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_desc` | `numeric(5,4)` | Sim | `` |  |  |
| `nome_cliente` | `character varying(100)` | Não | `` |  |  |
| `valor_recebido` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_total` | `numeric(15,2)` | Sim | `` |  |  |
| `prefixo` | `character varying(3)` | Sim | `` |  |  |
| `nome_vendedor` | `character varying(30)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedido_hora
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `dia` | `timestamp without time zone` | Não | `` |  |  |
| `hora_quebra` | `bigint` | Não | `` |  |  |
| `qtd_pedidos` | `bigint` | Não | `` |  |  |
| `qtd_itens` | `bigint` | Não | `` |  |  |
| `qtd_itens_atende` | `bigint` | Não | `` |  |  |
| `total_vendas` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidocomanda
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` |  |  |
| `cartaobarra_id` | `bigint` | Não | `` |  |  |
| `seq_comanda_id` | `bigint` | Não | `` |  |  |
| `seq_pedido_id` | `bigint` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidocompra
**PK**: `pk_pedidocompra` (tenant_id, pedidocompra_id)

**Foreign Keys (FK)**:
- `fk_pedidocompra_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_pedidocompra_fornecedor`: (tenant_id, fornecedor_id) → public.fornecedor(tenant_id, fornecedor_id)

**Índices**:
- `idx_pedidocompra_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_pedidocompra_tenant_id_fornecedor_id`: (tenant_id, fornecedor_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.fornecedor(tenant_id) |  |
| `pedidocompra_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | FK→public.fornecedor(fornecedor_id) |  |
| `usuario_id` | `integer` | Não | `` |  |  |
| `dt_cadastro` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character varying(1)` | Não | `` |  |  |
| `dt_baixa` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidocompraitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_pedidocompraitem_pedidocompra`: (tenant_id, pedidocompra_id) → public.pedidocompra(tenant_id, pedidocompra_id)
- `fk_pedidocompraitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_pedidocompraitem_tenant_id_pedidocompra_id`: (tenant_id, pedidocompra_id) USING btree
- `idx_pedidocompraitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pedidocompra(tenant_id); public.produto(tenant_id) |  |
| `pedidocompra_id` | `bigint` | Não | `` | FK→public.pedidocompra(pedidocompra_id) |  |
| `pedidocompraitem_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `preco` | `numeric(15,2)` | Não | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `dt_altera` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidoencomenda
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_pedidoencomenda_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_pedidoencomenda_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pedido(tenant_id) |  |
| `pedidoencomenda_id` | `bigint` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `dt_recebe` | `timestamp without time zone` | Não | `` |  |  |
| `usuario_id` | `bigint` | Não | `` |  |  |
| `vlr_tx_entrega` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidoentrega
**PK**: `pk_pedidoentrega` (tenant_id, pedidoentrega_id)

**Foreign Keys (FK)**:
- `fk_pedidoentrega_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_pedidoentrega_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pedido(tenant_id) |  |
| `pedidoentrega_id` | `bigint` | Não | `` | PK |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `cliente_id` | `bigint` | Não | `` |  |  |
| `formapagto_id` | `integer` | Sim | `` |  |  |
| `cep` | `character varying(8)` | Sim | `` |  |  |
| `cidade` | `character varying(50)` | Sim | `` |  |  |
| `uf` | `character varying(2)` | Sim | `` |  |  |
| `rua` | `character varying(50)` | Sim | `` |  |  |
| `bairro` | `character varying(50)` | Sim | `` |  |  |
| `complemento` | `character varying(50)` | Sim | `` |  |  |
| `numero` | `character varying(50)` | Sim | `` |  |  |
| `fone` | `character varying(20)` | Sim | `` |  |  |
| `obs` | `character varying(250)` | Sim | `` |  |  |
| `tx_entrega` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidofatura
**PK**: `pk_pedidofatura` (tenant_id, pedidofatura_id)

**Foreign Keys (FK)**:
- `fk_pedidofatura_formapagto`: (tenant_id, formapagto_id) → public.formapagto(tenant_id, formapagto_id)
- `fk_pedidofatura_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_pedidofatura_tabelapreco`: (tenant_id, tabelapreco_id) → public.tabelapreco(tenant_id, tabelapreco_id)

**Índices**:
- `idx_pedidofatura_tenant_id_formapagto_id`: (tenant_id, formapagto_id) USING btree
- `idx_pedidofatura_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree
- `idx_pedidofatura_tenant_id_tabelapreco_id`: (tenant_id, tabelapreco_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.formapagto(tenant_id); public.pedido(tenant_id); public.tabelapreco(tenant_id) |  |
| `pedidofatura_id` | `bigint` | Não | `` | PK |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `tabelapreco_id` | `integer` | Não | `` | FK→public.tabelapreco(tabelapreco_id) |  |
| `formapagto_id` | `integer` | Não | `` | FK→public.formapagto(formapagto_id) |  |
| `tipovenda_id` | `integer` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidoitem
**PK**: `pk_pedidoitem` (tenant_id, pedido_id, seq_id)

**Foreign Keys (FK)**:
- `fk_itemreq_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_itemreq_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_pedidoitem_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_pedidoitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_pedidoitem_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree
- `idx_pedidoitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pedido(tenant_id); public.produto(tenant_id); public.pedido(tenant_id); public.produto(tenant_id) |  |
| `pedido_id` | `bigint` | Não | `` | PK · FK→public.pedido(pedido_id); public.pedido(pedido_id) |  |
| `seq_id` | `bigint` | Não | `` | PK |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id); public.produto(produto_id) |  |
| `qtd_pedida` | `numeric(10,3)` | Não | `` |  |  |
| `valor_item` | `numeric(15,2)` | Não | `` |  |  |
| `perc_desc` | `numeric(5,4)` | Sim | `` |  |  |
| `cfop_id` | `character varying(10)` | Sim | `` |  |  |
| `stributaria` | `character varying(4)` | Sim | `` |  |  |
| `vlr_base_icms` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_icms` | `real` | Sim | `` |  |  |
| `vlr_icms` | `numeric(15,2)` | Sim | `` |  |  |
| `vlr_base_icms_subst` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_icms_subst` | `real` | Sim | `` |  |  |
| `vlr_icms_subst` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_reducao_icms` | `real` | Sim | `` |  |  |
| `perc_iva` | `real` | Sim | `` |  |  |
| `perc_ipi` | `real` | Sim | `` |  |  |
| `vlr_ipi` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `status` | `character(4)` | Sim | `` |  |  |
| `preco_custo` | `numeric(15,2)` | Sim | `` |  |  |
| `tipo_reg` | `character(2)` | Sim | `` |  |  |
| `peso_item` | `numeric(15,2)` | Sim | `` |  |  |
| `qtd_balanca` | `numeric(15,2)` | Sim | `` |  |  |
| `usu_atende` | `integer` | Sim | `` |  |  |
| `altura` | `numeric(15,2)` | Sim | `` |  |  |
| `largura` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidoitemobs
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_pedidoitemobs_pedidoitem`: (tenant_id, pedido_id, seq_id) → public.pedidoitem(tenant_id, pedido_id, seq_id)

**Índices**:
- `idx_pedidoitemobs_tenant_id_pedido_id_seq_id`: (tenant_id, pedido_id, seq_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pedidoitem(tenant_id) |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedidoitem(pedido_id) |  |
| `seq_id` | `bigint` | Não | `` | FK→public.pedidoitem(seq_id) |  |
| `produto_id` | `bigint` | Não | `` |  |  |
| `obs` | `text` | Sim | `` |  |  |
| `referencia` | `text` | Sim | `` |  |  |
| `qtd` | `numeric(10,3)` | Sim | `` |  |  |
| `valor` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidonf
**PK**: `pk_pedidonf` (tenant_id, pedidonf_id)

**Foreign Keys (FK)**:
- `fk_pedidonf_nf`: (tenant_id, nf_id) → public.nf(tenant_id, nf_id)
- `fk_pedidonf_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_pedidonf_tenant_id_nf_id`: (tenant_id, nf_id) USING btree
- `idx_pedidonf_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.nf(tenant_id); public.pedido(tenant_id) |  |
| `pedidonf_id` | `bigint` | Não | `` | PK |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `nf_id` | `bigint` | Não | `` | FK→public.nf(nf_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidoobs
**PK**: `pk_pedidoobs` (tenant_id, pedidoobs_id)

**Foreign Keys (FK)**:
- `fk_pedidoobs_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)

**Índices**:
- `idx_pedidoobs_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pedido(tenant_id) |  |
| `pedidoobs_id` | `bigint` | Não | `` | PK |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `obs` | `text` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidotemp
**PK**: `pk_pedidotemp` (tenant_id, pedido_id, estabelecimento_id)

**Foreign Keys (FK)**:
- `fk_pedidotemp_cartaobarra`: (tenant_id, cartaobarra_id) → public.cartaobarra(tenant_id, cartaobarra_id)
- `fk_pedidotemp_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_pedidotemp_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_pedidotemp_tenant_id_cartaobarra_id`: (tenant_id, cartaobarra_id) USING btree
- `idx_pedidotemp_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_pedidotemp_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.cartaobarra(tenant_id); public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `pedido_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | PK · FK→public.estabelecimento(estabelecimento_id) |  |
| `cartaobarra_id` | `bigint` | Não | `` | FK→public.cartaobarra(cartaobarra_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `dt_pedido` | `date` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidotempitem
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` |  |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` |  |  |
| `qtd_pedida` | `numeric(10,3)` | Não | `` |  |  |
| `valor_item` | `numeric(15,2)` | Não | `` |  |  |
| `perc_desc` | `numeric(5,4)` | Sim | `` |  |  |
| `cfop_id` | `character varying(10)` | Sim | `` |  |  |
| `stributaria` | `character varying(4)` | Sim | `` |  |  |
| `vlr_base_icms` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_icms` | `numeric(5,4)` | Sim | `` |  |  |
| `vlr_icms` | `numeric(15,2)` | Sim | `` |  |  |
| `vlr_base_icms_subst` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_icms_subst` | `numeric(5,4)` | Sim | `` |  |  |
| `vlr_icms_subst` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_reducao_icms` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_iva` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_ipi` | `numeric(5,4)` | Sim | `` |  |  |
| `vlr_ipi` | `numeric(15,2)` | Sim | `` |  |  |
| `valor_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `status` | `character(4)` | Sim | `` |  |  |
| `preco_custo` | `numeric(15,2)` | Sim | `` |  |  |
| `tipo_reg` | `character(2)` | Sim | `` |  |  |
| `peso_item` | `numeric(15,2)` | Sim | `` |  |  |
| `qtd_balanca` | `numeric(10,3)` | Sim | `` |  |  |
| `usu_atende` | `integer` | Sim | `` |  |  |
| `altura` | `numeric(15,2)` | Sim | `` |  |  |
| `largura` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pedidotime
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` |  |  |
| `dt_in` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fim` | `timestamp without time zone` | Não | `` |  |  |
| `tipo_doc` | `character varying(3)` | Não | `` |  |  |
| `numr_doc` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.permissao
**PK**: `pk_permissao` (tenant_id, menuid, usuid)

**Foreign Keys (FK)**:
- `fk_permissao_menu`: (tenant_id, menuid) → public.menu(tenant_id, menuid)
- `fk_permissao_usuario`: (tenant_id, usuid) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_permissao_tenant_id_menuid`: (tenant_id, menuid) USING btree
- `idx_permissao_tenant_id_usuid`: (tenant_id, usuid) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.menu(tenant_id); public.usuario(tenant_id) |  |
| `menuid` | `character varying(60)` | Não | `` | PK · FK→public.menu(menuid) |  |
| `usuid` | `integer` | Não | `` | PK · FK→public.usuario(usuario_id) |  |
| `acesso` | `boolean` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pessoa
**PK**: `pk_pessoa` (tenant_id, pessoa_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | PK |  |
| `cnpjcpf` | `character varying(14)` | Não | `` |  |  |
| `descricao` | `character varying(255)` | Não | `` |  |  |
| `razao` | `character varying(255)` | Não | `` |  |  |
| `data_cad` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character varying(1)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pessoaendereco
**PK**: `pk_pessoaendereco` (tenant_id, pessoaendereco_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `pessoaendereco_id` | `integer` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Sim | `` |  |  |
| `endereco_id` | `integer` | Não | `` |  |  |
| `cep_id` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.pessoatipo
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_pessoatipo_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_pessoatipo_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pessoa(tenant_id) |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `id_param_descr` | `bigint` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.plano
Catálogo de planos do SaaS (Megasim One).

**PK**: `plano_pkey` (plano_id)

**Uniques (UK)**:
- `uq_plano_codigo` (codigo)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `plano_id` | `bigint` | Não | `` | PK |  |
| `codigo` | `character varying(50)` | Não | `` | UK:uq_plano_codigo | Código interno do plano (ex.: STARTER, PRO, SCALE, ENTERPRISE). |
| `nome` | `character varying(100)` | Não | `` |  |  |
| `descricao` | `text` | Sim | `` |  |  |
| `preco_mensal` | `numeric(12,2)` | Não | `0` |  |  |
| `preco_anual` | `numeric(12,2)` | Sim | `` |  |  |
| `limite_empresas` | `integer` | Não | `1` |  |  |
| `limite_usuarios` | `integer` | Não | `3` |  |  |
| `limite_documentos_mes` | `integer` | Não | `0` |  | Limite de documentos fiscais/mês (0 = sem controle ou tratado na aplicação). |
| `inclui_lgpd_avancado` | `boolean` | Não | `false` |  |  |
| `inclui_integracoes_avancadas` | `boolean` | Não | `false` |  |  |
| `inclui_api_avancada` | `boolean` | Não | `false` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.posicaoestoque
**PK**: `pk_posicaoestoque` (tenant_id, produto_id, estabelecimento_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `produto_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | PK |  |
| `qtd_atual` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_saida_venda` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_saida_inventario` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_saida_transferencia` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_entrada_nota` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_entrada_inventario` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_entrada_transferencia` | `numeric(10,3)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.producaocorte
**PK**: `pk_producaocorte` (tenant_id, producaocorteid)

**Foreign Keys (FK)**:
- `fk_producaocorte_estabelecimento`: (tenant_id, estabelecimentoid) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_producaocorte_pessoa`: (tenant_id, pessoaid) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_producaocorte_tenant_id_estabelecimentoid`: (tenant_id, estabelecimentoid) USING btree
- `idx_producaocorte_tenant_id_pessoaid`: (tenant_id, pessoaid) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.pessoa(tenant_id) |  |
| `producaocorteid` | `bigint` | Não | `` | PK |  |
| `pessoaid` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `estabelecimentoid` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `dtregistro` | `timestamp without time zone` | Não | `` |  |  |
| `dtrecebe` | `timestamp without time zone` | Sim | `` |  |  |
| `dtestoque` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.producaocorteitem
**PK**: `pk_producaocorteitem_1` (tenant_id, producaocorteid, producaocorteitemid)

**Foreign Keys (FK)**:
- `fk_producaocorteitem_producaocorte`: (tenant_id, producaocorteid) → public.producaocorte(tenant_id, producaocorteid)
- `fk_producaocorteitem_produto`: (tenant_id, produtoid) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_producaocorteitem_tenant_id_producaocorteid`: (tenant_id, producaocorteid) USING btree
- `idx_producaocorteitem_tenant_id_produtoid`: (tenant_id, produtoid) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.producaocorte(tenant_id); public.produto(tenant_id) |  |
| `producaocorteid` | `bigint` | Não | `` | PK · FK→public.producaocorte(producaocorteid) |  |
| `producaocorteitemid` | `bigint` | Não | `` | PK |  |
| `produtoid` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd_envio` | `numeric(10,3)` | Não | `` |  |  |
| `qtd_retorno` | `numeric(10,3)` | Sim | `` |  |  |
| `situacao` | `character varying(10)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.producaoperda
**PK**: `pk_producaoperda` (tenant_id, producaoperda_id)

**Foreign Keys (FK)**:
- `fk_producaoperda_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_producaoperda_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_producaoperda_turno`: (tenant_id, turno_id) → public.turno(tenant_id, turno_id)

**Índices**:
- `idx_producaoperda_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_producaoperda_tenant_id_produto_id`: (tenant_id, produto_id) USING btree
- `idx_producaoperda_tenant_id_turno_id`: (tenant_id, turno_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.produto(tenant_id); public.turno(tenant_id) |  |
| `producaoperda_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `dtregistro` | `timestamp without time zone` | Não | `` |  |  |
| `turno_id` | `integer` | Não | `` | FK→public.turno(turno_id) |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `valorkg` | `numeric(15,2)` | Sim | `` |  |  |
| `pesoliquido` | `numeric(15,2)` | Não | `` |  |  |
| `tiporegistro` | `character varying(5)` | Não | `` |  |  |
| `un` | `character varying(10)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.producaoperdavenda
**PK**: `pk_producaoperdavenda` (tenant_id, produto_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `produto_id` | `character(10)` | Não | `` | PK |  |
| `qtd_producao` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_perda` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_venda` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_vendaestimada` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_vendasistema` | `numeric(10,3)` | Sim | `` |  |  |
| `totalvenda` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_venda` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_producao` | `numeric(5,4)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.produto
**PK**: `pk_produto` (tenant_id, produto_id)

**Foreign Keys (FK)**:
- `fk_produto_dom_ncm`: (codigo_ncm) → public.dom_ncm(ncm_codigo)
- `fk_produto_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_produto_familiaproduto`: (tenant_id, familiaproduto_id) → public.familiaproduto(tenant_id, familiaproduto_id)
- `fk_produto_tipo_item_fiscal`: (tipo_item_fiscal_id) → public.dom_tipo_item_fiscal(tipo_item_fiscal_id)
- `produto_origem_id_fkey`: (origem_id) → public.dom_origem_mercadoria(origem_id)

**Índices**:
- `idx_produto_codigo_ncm`: (codigo_ncm) USING btree
- `idx_produto_tenant_empresa_ncm`: (tenant_id, empresa_id, codg_ncm) WITH (fillfactor='100', deduplicate_items='true') USING btree
- `idx_produto_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree
- `idx_produto_tenant_id_familiaproduto_id`: (tenant_id, familiaproduto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.familiaproduto(tenant_id) |  |
| `produto_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `codg_produto` | `character varying(100)` | Sim | `` |  |  |
| `fornecedor_id` | `integer` | Não | `` |  |  |
| `descricao` | `character varying(250)` | Sim | `` |  |  |
| `referencia` | `text` | Sim | `` |  |  |
| `familiaproduto_id` | `bigint` | Não | `` | FK→public.familiaproduto(familiaproduto_id) |  |
| `unidade_medida` | `character varying(10)` | Não | `` |  |  |
| `codg_barra` | `text` | Sim | `` |  |  |
| `situacao` | `character varying(1)` | Não | `` |  |  |
| `situacao_tributaria` | `character varying(80)` | Não | `` |  |  |
| `aliq_icms` | `numeric(5,4)` | Não | `` |  |  |
| `perc_desconto` | `integer` | Sim | `` |  |  |
| `tipo_prod` | `integer` | Sim | `` |  |  |
| `codg_ncm` | `character varying(8)` | Não | `` |  |  |
| `comp_tributaria` | `integer` | Sim | `` |  |  |
| `preco_custo_anterior` | `numeric(15,2)` | Sim | `` |  |  |
| `qtd_ped_anterior` | `numeric(10,3)` | Sim | `` |  |  |
| `preco_custo` | `numeric(15,2)` | Sim | `` |  |  |
| `preco_atacado` | `numeric(15,2)` | Sim | `` |  |  |
| `preco_venda` | `numeric(15,2)` | Sim | `` |  |  |
| `perc_iva` | `numeric(5,4)` | Sim | `` |  |  |
| `dt_cadastro` | `timestamp without time zone` | Sim | `` |  |  |
| `perc_comis` | `numeric(5,4)` | Sim | `` |  |  |
| `path_imagem` | `text` | Sim | `` |  |  |
| `origem_mercado` | `integer` | Sim | `` |  |  |
| `locacao` | `text` | Sim | `` |  |  |
| `preco_varejo_anterior` | `numeric(15,2)` | Sim | `` |  |  |
| `preco_atacado_anterior` | `numeric(15,2)` | Sim | `` |  |  |
| `embalagem` | `integer` | Sim | `` |  |  |
| `usuario_id` | `integer` | Sim | `` |  |  |
| `qtd_minimo` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_maximo` | `numeric(10,3)` | Sim | `` |  |  |
| `dt_ult_venda` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_ult_compra` | `timestamp without time zone` | Sim | `` |  |  |
| `peso_liquido` | `numeric(15,2)` | Sim | `` |  |  |
| `peso_bruto` | `numeric(15,2)` | Sim | `` |  |  |
| `tamanho` | `bigint` | Sim | `` |  |  |
| `marca_id` | `bigint` | Sim | `` |  |  |
| `produto_balanca` | `boolean` | Sim | `` |  |  |
| `permite_desconto` | `boolean` | Sim | `` |  |  |
| `conceder_producao` | `boolean` | Sim | `` |  |  |
| `perc_compoe_venda` | `numeric(5,4)` | Sim | `` |  |  |
| `precomini` | `numeric(15,2)` | Sim | `` |  |  |
| `dtaltprcusto` | `timestamp without time zone` | Sim | `` |  |  |
| `dtaltprvenda` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
| `elegivel_cesta_basica_nacional` | `boolean` | Não | `false` |  |  |
| `elegivel_cashback_baixa_renda` | `boolean` | Não | `false` |  |  |
| `observacao_beneficio_fiscal` | `character varying(255)` | Sim | `` |  |  |
| `tipo_item_fiscal_id` | `integer` | Sim | `` | FK→public.dom_tipo_item_fiscal(tipo_item_fiscal_id) |  |
| `codigo_ncm` | `character varying(8)` | Sim | `` | FK→public.dom_ncm(ncm_codigo) |  |
| `origem_id` | `integer` | Não | `0` | FK→public.dom_origem_mercadoria(origem_id) |  |

## public.produto_regra_fiscal
**PK**: `pk_produto_regra_fiscal` (tenant_id, produto_regra_id)

**Uniques (UK)**:
- `uq_produto_regra_fiscal_inicio` (tenant_id, estabelecimento_id, produto_id, uf_destino, cfop_codigo, operacao_fiscal_id, regime_destinatario, cclass_tributaria_ibs_id, cclass_tributaria_cbs_id, cst_ibs_id, cst_cbs_id, ccredpres_ibs_id, ccredpres_cbs_id, data_inicio_vigencia)

**Foreign Keys (FK)**:
- `fk_prf_cclass_cbs`: (cclass_tributaria_cbs_id) → public.dom_cclass_tributaria(cclass_tributaria_id)
- `fk_prf_cclass_ibs`: (cclass_tributaria_ibs_id) → public.dom_cclass_tributaria(cclass_tributaria_id)
- `fk_prf_ccredpres_cbs`: (ccredpres_cbs_id) → public.dom_ccredpres_tributo(ccredpres_tributo_id)
- `fk_prf_ccredpres_ibs`: (ccredpres_ibs_id) → public.dom_ccredpres_tributo(ccredpres_tributo_id)
- `fk_prf_cst_cbs`: (cst_cbs_id) → public.dom_cst_tributo(cst_tributo_id)
- `fk_prf_cst_ibs`: (cst_ibs_id) → public.dom_cst_tributo(cst_tributo_id)
- `fk_prf_operacao_fiscal`: (operacao_fiscal_id) → public.dom_operacao_fiscal(operacao_fiscal_id)
- `fk_produto_regra_fiscal_cfop`: (cfop_codigo) → public.dom_cfop(cfop_codigo) ON DELETE RESTRICT
- `fk_produto_regra_fiscal_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_produto_regra_fiscal_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_produto_regra_fiscal_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_produto_regra_fiscal_lookup`: (tenant_id, estabelecimento_id, produto_id, uf_destino, operacao_fiscal_id, regime_destinatario) WITH (fillfactor='100', deduplicate_items='true') USING btree
- `ix_produto_regra_fiscal_cfop`: (cfop_codigo) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · UK:uq_produto_regra_fiscal_inicio · FK→public.empresa(tenant_id); public.estabelecimento(tenant_id); public.produto(tenant_id) |  |
| `produto_regra_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `produto_id` | `bigint` | Não | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.produto(produto_id) |  |
| `uf_destino` | `character(2)` | Não | `` | UK:uq_produto_regra_fiscal_inicio |  |
| `regime_destinatario` | `character varying(30)` | Sim | `` | UK:uq_produto_regra_fiscal_inicio |  |
| `cclasstrib_ibs` | `character varying(4)` | Sim | `` |  |  |
| `cclasstrib_cbs` | `character varying(4)` | Sim | `` |  |  |
| `cst_ibs` | `character varying(3)` | Sim | `` |  |  |
| `cst_cbs` | `character varying(3)` | Sim | `` |  |  |
| `ccredpres_ibs` | `character varying(3)` | Sim | `` |  |  |
| `ccredpres_cbs` | `character varying(3)` | Sim | `` |  |  |
| `aliquota_ibs` | `numeric(7,4)` | Sim | `` |  |  |
| `aliquota_cbs` | `numeric(7,4)` | Sim | `` |  |  |
| `red_base_ibs` | `numeric(7,4)` | Sim | `` |  |  |
| `red_base_cbs` | `numeric(7,4)` | Sim | `` |  |  |
| `is_aliquota` | `numeric(7,4)` | Sim | `` |  |  |
| `is_base_calculo` | `character varying(20)` | Sim | `` |  |  |
| `data_inicio_vigencia` | `date` | Não | `CURRENT_DATE` | UK:uq_produto_regra_fiscal_inicio |  |
| `data_fim_vigencia` | `date` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
| `cclass_tributaria_ibs_id` | `integer` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_cclass_tributaria(cclass_tributaria_id) |  |
| `cclass_tributaria_cbs_id` | `integer` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_cclass_tributaria(cclass_tributaria_id) |  |
| `cst_ibs_id` | `integer` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_cst_tributo(cst_tributo_id) |  |
| `cst_cbs_id` | `integer` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_cst_tributo(cst_tributo_id) |  |
| `ccredpres_ibs_id` | `integer` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_ccredpres_tributo(ccredpres_tributo_id) |  |
| `ccredpres_cbs_id` | `integer` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_ccredpres_tributo(ccredpres_tributo_id) |  |
| `aplica_cashback_baixa_renda` | `boolean` | Não | `false` |  |  |
| `perc_base_cashback_ibs_cbs` | `numeric(7,4)` | Sim | `` |  |  |
| `operacao_fiscal_id` | `integer` | Não | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_operacao_fiscal(operacao_fiscal_id) |  |
| `cfop_codigo` | `character varying(4)` | Sim | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.dom_cfop(cfop_codigo) |  |
| `estabelecimento_id` | `integer` | Não | `` | UK:uq_produto_regra_fiscal_inicio · FK→public.estabelecimento(estabelecimento_id) |  |

## public.produto_regra_fiscal_icms_piscofins
**PK**: `pk_produto_regra_fiscal_icms_piscofins` (tenant_id, regra_id)

**Uniques (UK)**:
- `uq_prf_icms_piscofins_exact` (tenant_id, estabelecimento_id, produto_id, uf_destino, cfop_codigo, operacao_fiscal_id, sn_regime_icms_id, csosn_id, cst_icms_id, cst_pis_id, cst_cofins_id, data_inicio_vigencia)

**Foreign Keys (FK)**:
- `fk_prf_icms_piscofins_cfop`: (cfop_codigo) → public.dom_cfop(cfop_codigo) ON DELETE RESTRICT
- `fk_prf_icms_piscofins_csosn`: (csosn_id) → public.dom_sn_csosn(csosn_id)
- `fk_prf_icms_piscofins_cst_cofins`: (cst_cofins_id) → public.dom_cst_pis_cofins(cst_pis_cofins_id)
- `fk_prf_icms_piscofins_cst_icms`: (cst_icms_id) → public.dom_cst_icms(cst_icms_id)
- `fk_prf_icms_piscofins_cst_pis`: (cst_pis_id) → public.dom_cst_pis_cofins(cst_pis_cofins_id)
- `fk_prf_icms_piscofins_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_prf_icms_piscofins_operacao_fiscal`: (operacao_fiscal_id) → public.dom_operacao_fiscal_icms(operacao_fiscal_icms_id)
- `fk_prf_icms_piscofins_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_prf_icms_piscofins_sn_regime_icms`: (sn_regime_icms_id) → public.dom_sn_regime_icms(sn_regime_icms_id)

**Índices**:
- `idx_prf_icms_piscofins_lookup`: (tenant_id, estabelecimento_id, produto_id, uf_destino, operacao_fiscal_id, sn_regime_icms_id, csosn_id, cst_icms_id, cst_pis_id, cst_cofins_id) WITH (fillfactor='100', deduplicate_items='true') USING btree
- `ix_prf_icms_piscofins_cfop`: (cfop_codigo) WITH (fillfactor='100', deduplicate_items='true') USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · UK:uq_prf_icms_piscofins_exact · FK→public.estabelecimento(tenant_id); public.produto(tenant_id) |  |
| `regra_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | UK:uq_prf_icms_piscofins_exact · FK→public.estabelecimento(estabelecimento_id) |  |
| `produto_id` | `bigint` | Não | `` | UK:uq_prf_icms_piscofins_exact · FK→public.produto(produto_id) |  |
| `uf_destino` | `character(2)` | Não | `` | UK:uq_prf_icms_piscofins_exact |  |
| `operacao_fiscal_id` | `integer` | Não | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_operacao_fiscal_icms(operacao_fiscal_icms_id) |  |
| `sn_regime_icms_id` | `integer` | Sim | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_sn_regime_icms(sn_regime_icms_id) |  |
| `csosn_id` | `integer` | Sim | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_sn_csosn(csosn_id) |  |
| `cst_icms_id` | `integer` | Sim | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_cst_icms(cst_icms_id) |  |
| `aliquota_icms` | `numeric(7,4)` | Sim | `` |  |  |
| `red_base_icms` | `numeric(7,4)` | Sim | `` |  |  |
| `aliquota_icms_st` | `numeric(7,4)` | Sim | `` |  |  |
| `mva_st` | `numeric(7,4)` | Sim | `` |  |  |
| `aliquota_fcp` | `numeric(7,4)` | Sim | `` |  |  |
| `modalidade_bc_icms` | `character varying(30)` | Sim | `` |  |  |
| `modalidade_bc_icms_st` | `character varying(30)` | Sim | `` |  |  |
| `cst_pis_id` | `integer` | Sim | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_cst_pis_cofins(cst_pis_cofins_id) |  |
| `cst_cofins_id` | `integer` | Sim | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_cst_pis_cofins(cst_pis_cofins_id) |  |
| `aliquota_pis` | `numeric(7,4)` | Sim | `` |  |  |
| `aliquota_cofins` | `numeric(7,4)` | Sim | `` |  |  |
| `natureza_receita_pis_cofins` | `character varying(50)` | Sim | `` |  |  |
| `data_inicio_vigencia` | `date` | Não | `CURRENT_DATE` | UK:uq_prf_icms_piscofins_exact |  |
| `data_fim_vigencia` | `date` | Sim | `` |  |  |
| `ativo` | `boolean` | Não | `true` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
| `cfop_codigo` | `character varying(4)` | Sim | `` | UK:uq_prf_icms_piscofins_exact · FK→public.dom_cfop(cfop_codigo) |  |

## public.produtoempresa
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `produto_id` | `integer` | Não | `` |  |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.produtofornecedor
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_produtofornecedor_fornecedor`: (tenant_id, fornecedor_id) → public.fornecedor(tenant_id, fornecedor_id)
- `fk_produtofornecedor_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_produtofornecedor_tenant_id_fornecedor_id`: (tenant_id, fornecedor_id) USING btree
- `idx_produtofornecedor_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.fornecedor(tenant_id); public.produto(tenant_id) |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `fornecedor_id` | `bigint` | Não | `` | FK→public.fornecedor(fornecedor_id) |  |
| `codg_prod_fornec` | `character varying(50)` | Não | `` |  |  |
| `preco_custo` | `numeric(15,2)` | Não | `` |  |  |
| `codg_barra` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.produtolote
**PK**: `pk_produtolote` (tenant_id, produtolote_id)

**Foreign Keys (FK)**:
- `fk_produtolote_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_produtolote_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.produto(tenant_id) |  |
| `produtolote_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `numr_lote` | `text` | Não | `` |  |  |
| `data_cad` | `timestamp without time zone` | Não | `` |  |  |
| `data_fab` | `timestamp without time zone` | Não | `` |  |  |
| `data_venc` | `timestamp without time zone` | Não | `` |  |  |
| `situacao` | `character varying(1)` | Não | `` |  |  |
| `entrada_id` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.produtopromocao
**PK**: `pk_produtopromocao` (tenant_id, produtopromocao_id)

**Foreign Keys (FK)**:
- `fk_produtopromocao_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_produtopromocao_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.produto(tenant_id) |  |
| `produtopromocao_id` | `bigint` | Não | `` | PK |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `dataini` | `timestamp without time zone` | Sim | `` |  |  |
| `datafim` | `timestamp without time zone` | Sim | `` |  |  |
| `msgdisplay` | `text` | Sim | `` |  |  |
| `msgpromocao` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.programa
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `programa_id` | `integer` | Não | `` |  |  |
| `menu_id` | `integer` | Não | `` |  |  |
| `descricao` | `character varying(60)` | Não | `` |  |  |
| `form` | `character varying(50)` | Não | `` |  |  |
| `situacao` | `character varying(1)` | Não | `` |  |  |
| `cgcempresa` | `character varying(20)` | Sim | `` |  |  |
| `gera_impressao` | `boolean` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.registroproducao
**PK**: `pk_registroproducao` (tenant_id, registroproducao_id)

**Foreign Keys (FK)**:
- `fk_registroproducao_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_registroproducao_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_registroproducao_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_registroproducao_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.usuario(tenant_id) |  |
| `registroproducao_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `usuario_id` | `integer` | Não | `` | FK→public.usuario(usuario_id) |  |
| `dt_registro` | `timestamp without time zone` | Não | `` |  |  |
| `dt_fecha` | `timestamp without time zone` | Sim | `` |  |  |
| `status` | `character(1)` | Não | `` |  |  |
| `turno_id` | `integer` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.registroproducaoitem
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_registroproducaoitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_registroproducaoitem_registroproducao`: (tenant_id, registroproducao_id) → public.registroproducao(tenant_id, registroproducao_id)

**Índices**:
- `idx_registroproducaoitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree
- `idx_registroproducaoitem_tenant_id_registroproducao_id`: (tenant_id, registroproducao_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.produto(tenant_id); public.registroproducao(tenant_id) |  |
| `registroproducao_id` | `bigint` | Não | `` | FK→public.registroproducao(registroproducao_id) |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.rel_atendente
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `estabelecimento_id` | `integer` | Sim | `` |  |  |
| `pedido_id` | `bigint` | Sim | `` |  |  |
| `atendente_id` | `bigint` | Sim | `` |  |  |
| `dt_venda` | `timestamp without time zone` | Sim | `` |  |  |
| `qtd_vendida` | `numeric(10,3)` | Sim | `` |  |  |
| `qtd_itens_atendente` | `integer` | Sim | `` |  |  |
| `qtd_itens_pedido` | `integer` | Sim | `` |  |  |
| `valor_vendido_atendente` | `numeric(15,2)` | Sim | `` |  |  |
| `ticketemedio` | `numeric(15,2)` | Sim | `` |  |  |
| `tot_ticketemedio` | `numeric(15,2)` | Sim | `` |  |  |
| `dt_ini` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_fim` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.rel_cli_completo
**PK**: `pk_rel_cli_completo` (tenant_id, pessoa_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Sim | `` |  |  |
| `cnpjcpf` | `character varying(50)` | Sim | `` |  |  |
| `nome` | `character varying(50)` | Sim | `` |  |  |
| `razao` | `character varying(50)` | Sim | `` |  |  |
| `dt_nasc` | `timestamp without time zone` | Sim | `` |  |  |
| `situacao` | `character varying(10)` | Sim | `` |  |  |
| `regiao` | `character varying(20)` | Sim | `` |  |  |
| `rg` | `character varying(50)` | Sim | `` |  |  |
| `orgao_rg` | `character varying(50)` | Sim | `` |  |  |
| `dt_emis_rg` | `timestamp without time zone` | Sim | `` |  |  |
| `ie` | `character varying(50)` | Sim | `` |  |  |
| `im` | `character varying(50)` | Sim | `` |  |  |
| `convenio` | `character varying(50)` | Sim | `` |  |  |
| `vendedor_id` | `bigint` | Sim | `` |  |  |
| `nome_vendedor` | `character varying(50)` | Sim | `` |  |  |
| `quem_liberou` | `character varying(50)` | Sim | `` |  |  |
| `tipocliente` | `character varying(50)` | Sim | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Sim | `` |  |  |
| `cep_res` | `character varying(20)` | Sim | `` |  |  |
| `rua_res` | `character varying(50)` | Sim | `` |  |  |
| `numero_res` | `character varying(50)` | Sim | `` |  |  |
| `complemento_res` | `character varying(50)` | Sim | `` |  |  |
| `bairro_res` | `character varying(50)` | Sim | `` |  |  |
| `cidade_res` | `character varying(50)` | Sim | `` |  |  |
| `uf_res` | `character varying(2)` | Sim | `` |  |  |
| `ibge_res` | `character varying(50)` | Sim | `` |  |  |
| `cep_cob` | `character varying(20)` | Sim | `` |  |  |
| `rua_cob` | `character varying(50)` | Sim | `` |  |  |
| `numero_cob` | `character varying(50)` | Sim | `` |  |  |
| `complemento_cob` | `character varying(50)` | Sim | `` |  |  |
| `bairro_cob` | `character varying(50)` | Sim | `` |  |  |
| `cidade_cob` | `character varying(50)` | Sim | `` |  |  |
| `uf_cob` | `character varying(2)` | Sim | `` |  |  |
| `ibge_cob` | `character varying(50)` | Sim | `` |  |  |
| `cep_comer` | `character varying(20)` | Sim | `` |  |  |
| `rua_comer` | `character varying(50)` | Sim | `` |  |  |
| `numero_comer` | `character varying(50)` | Sim | `` |  |  |
| `complemento_comer` | `character varying(50)` | Sim | `` |  |  |
| `bairro_comer` | `character varying(50)` | Sim | `` |  |  |
| `cidade_comer` | `character varying(50)` | Sim | `` |  |  |
| `uf_comer` | `character varying(2)` | Sim | `` |  |  |
| `ibge_comer` | `character varying(50)` | Sim | `` |  |  |
| `obs` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.rel_cx_tes
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `nome_estab` | `character varying(60)` | Não | `` |  |  |
| `dt_movimento` | `timestamp without time zone` | Não | `` |  |  |
| `seq_id` | `bigint` | Não | `` |  |  |
| `origem` | `character(1)` | Não | `` |  |  |
| `historico` | `character varying(100)` | Sim | `` |  |  |
| `numr_doc` | `character varying(30)` | Sim | `` |  |  |
| `tipo` | `character(1)` | Não | `` |  |  |
| `valor` | `numeric(15,2)` | Não | `` |  |  |
| `cc_id` | `bigint` | Sim | `` |  |  |
| `cc_desc` | `character varying(30)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.relacaoremessa
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `integer` | Não | `` |  |  |
| `sequenciaremessa` | `integer` | Não | `` |  |  |
| `gerouremessa` | `boolean` | Sim | `` |  |  |
| `codigocontacorrente` | `integer` | Sim | `` |  |  |
| `dataremessa` | `timestamp without time zone` | Sim | `` |  |  |
| `quantidadedocumento` | `integer` | Sim | `` |  |  |
| `valortotal` | `numeric(15,2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.rellibera
**PK**: `pk_rellibera` (tenant_id, rellibera_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `rellibera_id` | `bigint` | Não | `` | PK |  |
| `pedido_id` | `bigint` | Não | `` |  |  |
| `cliente_id` | `bigint` | Não | `` |  |  |
| `vendedor_id` | `bigint` | Não | `` |  |  |
| `tipovenda_id` | `bigint` | Não | `` |  |  |
| `dt_venda` | `timestamp without time zone` | Não | `` |  |  |
| `preco_venda` | `numeric(15,2)` | Não | `` |  |  |
| `valor_vendido` | `numeric(15,2)` | Não | `` |  |  |
| `cliente` | `character varying(50)` | Não | `` |  |  |
| `qtd_vendida` | `numeric(10,3)` | Não | `` |  |  |
| `produto_id` | `bigint` | Não | `` |  |  |
| `codgproduto` | `character varying(100)` | Não | `` |  |  |
| `descproduto` | `character varying(100)` | Não | `` |  |  |
| `desctipovenda` | `character varying(30)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.relvenda
**PK**: `pk_relvenda` (tenant_id, relvenda_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `relvenda_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `bigint` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` |  |  |
| `cliente_id` | `bigint` | Não | `` |  |  |
| `vendedor_id` | `bigint` | Não | `` |  |  |
| `tipovenda_id` | `bigint` | Não | `` |  |  |
| `dt_venda` | `timestamp without time zone` | Não | `` |  |  |
| `valor_venda` | `numeric(15,2)` | Não | `` |  |  |
| `vlr_tot_custo` | `numeric(15,2)` | Sim | `` |  |  |
| `vlr_tot_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `cliente` | `character varying(50)` | Sim | `` |  |  |
| `qtd_vendida` | `numeric(10,3)` | Não | `` |  |  |
| `cartaobarra_id` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.rg
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_rg_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_rg_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.pessoa(tenant_id) |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `numero_rg` | `character varying(30)` | Não | `` |  |  |
| `orgao` | `character varying(30)` | Sim | `` |  |  |
| `dt_exp` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.sa1010
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `a1_cod` | `character varying(6)` | Sim | `` |  |  |
| `a1_loja` | `character varying(2)` | Sim | `` |  |  |
| `a1_nome` | `character varying(70)` | Sim | `` |  |  |
| `a1_nreduz` | `character varying(45)` | Sim | `` |  |  |
| `a1_end` | `character varying(60)` | Sim | `` |  |  |
| `a1_numero` | `character(60)` | Sim | `` |  |  |
| `a1_bairro` | `character varying(60)` | Sim | `` |  |  |
| `a1_cep` | `character varying(8)` | Sim | `` |  |  |
| `a1_ddd` | `character varying(3)` | Sim | `` |  |  |
| `a1_tel` | `character varying(15)` | Sim | `` |  |  |
| `a1_cgc` | `character varying(14)` | Sim | `` |  |  |
| `a1_inscr` | `character varying(18)` | Sim | `` |  |  |
| `a1_suframa` | `character varying(12)` | Sim | `` |  |  |
| `a1_email` | `character varying(60)` | Sim | `` |  |  |
| `a1_codmun` | `integer` | Sim | `` |  |  |
| `sa1010_id` | `integer` | Não | `` |  |  |
| `dtcad` | `timestamp without time zone` | Sim | `` |  |  |
| `endentregaid` | `bigint` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.sb1010
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `b1_cod` | `character varying(50)` | Não | `` |  |  |
| `b1_desc` | `character varying(110)` | Não | `` |  |  |
| `b1_ex_ncm` | `character varying(50)` | Não | `` |  |  |
| `b1_referencia` | `character varying(50)` | Sim | `` |  |  |
| `b1_cean` | `character varying(50)` | Sim | `` |  |  |
| `b1_ceantrib` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.se1010
**PK**: `pk_se1010_1` (tenant_id, se1010_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `se1010_id` | `bigint` | Não | `` | PK |  |
| `mfa010_id` | `bigint` | Sim | `` |  |  |
| `e1_filial` | `character varying(2)` | Não | `` |  |  |
| `e1_loja` | `character varying(2)` | Não | `` |  |  |
| `e1_numnota` | `bigint` | Não | `` |  |  |
| `e1_emissao` | `timestamp without time zone` | Não | `` |  |  |
| `e1_valor` | `numeric(15,2)` | Não | `` |  |  |
| `e1_prefixo` | `character varying(50)` | Não | `` |  |  |
| `e1_parcela` | `bigint` | Sim | `` |  |  |
| `formapagto` | `character varying(50)` | Sim | `` |  |  |
| `e1_cliente` | `character varying(50)` | Sim | `` |  |  |
| `e1_nomcli` | `character varying(60)` | Sim | `` |  |  |
| `e1_vencto` | `timestamp without time zone` | Sim | `` |  |  |
| `e1_saldo` | `numeric(15,2)` | Sim | `` |  |  |
| `e1_cartao` | `character varying(50)` | Sim | `` |  |  |
| `e1_cartaut` | `character varying(20)` | Sim | `` |  |  |
| `e1_adm` | `character varying(50)` | Sim | `` |  |  |
| `bandcartao` | `character(2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.situacao
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `situacao_id` | `integer` | Não | `` |  |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `gera_arq_folha` | `boolean` | Não | `` |  |  |
| `pode_comprar` | `boolean` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.stg_cfop_csv
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `cfop_codigo` | `text` | Sim | `` |  |  |
| `descricao_resumida` | `text` | Sim | `` |  |  |
| `ind_nfe` | `text` | Sim | `` |  |  |
| `ind_comunic` | `text` | Sim | `` |  |  |
| `ind_transp` | `text` | Sim | `` |  |  |
| `ind_devol` | `text` | Sim | `` |  |  |

## public.stg_ncm_csv
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `codigo` | `text` | Sim | `` |  |  |
| `descricao` | `text` | Sim | `` |  |  |
| `data_inicio` | `text` | Sim | `` |  |  |
| `data_fim` | `text` | Sim | `` |  |  |
| `ato_legal_inicio` | `text` | Sim | `` |  |  |
| `numero` | `text` | Sim | `` |  |  |
| `ano` | `text` | Sim | `` |  |  |

## public.tabelapreco
**PK**: `pk_tabelapreco` (tenant_id, tabelapreco_id)

**Foreign Keys (FK)**:
- `fk_tabelapreco_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)

**Índices**:
- `idx_tabelapreco_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id) |  |
| `tabelapreco_id` | `integer` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `descricao` | `character varying(60)` | Não | `` |  |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `dt_validade` | `timestamp without time zone` | Sim | `` |  |  |
| `qtd_minpedido` | `numeric(10,3)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tabelaprecoitem
**PK**: `pk_tabelaprecoitem` (tenant_id, tabelapreco_id, tabelaprecoitem_id)

**Foreign Keys (FK)**:
- `fk_tabelaprecoitem_formapagto`: (tenant_id, formapagto_id) → public.formapagto(tenant_id, formapagto_id)
- `fk_tabelaprecoitem_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)
- `fk_tabelaprecoitem_tabelapreco`: (tenant_id, tabelapreco_id) → public.tabelapreco(tenant_id, tabelapreco_id)

**Índices**:
- `idx_tabelaprecoitem_tenant_id_formapagto_id`: (tenant_id, formapagto_id) USING btree
- `idx_tabelaprecoitem_tenant_id_produto_id`: (tenant_id, produto_id) USING btree
- `idx_tabelaprecoitem_tenant_id_tabelapreco_id`: (tenant_id, tabelapreco_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.formapagto(tenant_id); public.produto(tenant_id); public.tabelapreco(tenant_id) |  |
| `tabelapreco_id` | `integer` | Não | `` | PK · FK→public.tabelapreco(tabelapreco_id) |  |
| `tabelaprecoitem_id` | `integer` | Não | `` | PK |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `formapagto_id` | `integer` | Não | `` | FK→public.formapagto(formapagto_id) |  |
| `valor_venda` | `numeric(15,2)` | Não | `` |  |  |
| `valor_custo` | `numeric(15,2)` | Não | `` |  |  |
| `perc_comissao` | `numeric(5,4)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tabncm
**PK**: `pk_tabncm` (tenant_id, codg_ncm)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `codg_ncm` | `character varying(8)` | Não | `` | PK |  |
| `descricao` | `text` | Não | `` |  |  |
| `aliq_ncm` | `numeric(15,2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tabprecocomissao
**PK**: `pk_tabprecocomissao` (tenant_id, tabprecocomissao_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `tabprecocomissao_id` | `integer` | Não | `` | PK |  |
| `tabelapreco_id` | `integer` | Não | `` |  |  |
| `pessoa_id` | `bigint` | Sim | `` |  |  |
| `perc_comissao` | `numeric(5,4)` | Não | `` |  |  |
| `perc_desconto` | `numeric(5,4)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.taxamarkup
**PK**: `pk_taxamarkup_1` (tenant_id, taxamarkup_id, estabelecimento_id, tipomercado_id, produto_id)

**Foreign Keys (FK)**:
- `fk_taxamarkup_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_taxamarkup_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_taxamarkup_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_taxamarkup_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.produto(tenant_id) |  |
| `taxamarkup_id` | `bigint` | Não | `` | PK |  |
| `estabelecimento_id` | `integer` | Não | `` | PK · FK→public.estabelecimento(estabelecimento_id) |  |
| `tipomercado_id` | `bigint` | Não | `` | PK |  |
| `produto_id` | `bigint` | Não | `` | PK · FK→public.produto(produto_id) |  |
| `ocorrencia` | `text` | Não | `` |  |  |
| `perc_taxa` | `numeric(5,4)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tenant_plano
Assinaturas de planos por tenant (conta do SaaS).

**PK**: `tenant_plano_pkey` (tenant_plano_id)

**Foreign Keys (FK)**:
- `tenant_plano_plano_id_fkey`: (plano_id) → public.plano(plano_id)

**Índices**:
- `idx_tenant_plano_plano`: (plano_id, status_assinatura) USING btree
- `idx_tenant_plano_tenant`: (tenant_id, status_assinatura, data_inicio DESC) USING btree

**Outras restrições**:
- CONSTRAINT ck_tenant_plano_status_assinatura CHECK (((status_assinatura)::text = ANY ((ARRAY['TRIAL'::character varying, 'ATIVO'::character varying, 'EM_ATRASO'::character varying, 'SUSPENSO'::character varying, 'CANCELADO'::character varying])::text[])))

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_plano_id` | `bigint` | Não | `` | PK |  |
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `integer` | Sim | `` |  |  |
| `plano_id` | `bigint` | Não | `` | FK→public.plano(plano_id) |  |
| `status_assinatura` | `character varying(20)` | Não | `` |  | TRIAL, ATIVO, EM_ATRASO, SUSPENSO ou CANCELADO. |
| `data_inicio` | `timestamp without time zone` | Não | `now()` |  |  |
| `data_fim` | `timestamp without time zone` | Sim | `` |  |  |
| `preco_mensal_negociado` | `numeric(12,2)` | Sim | `` |  |  |
| `preco_anual_negociado` | `numeric(12,2)` | Sim | `` |  |  |
| `limite_usuarios_extra` | `integer` | Não | `0` |  |  |
| `limite_documentos_mes_extra` | `integer` | Não | `0` |  |  |
| `observacoes` | `text` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tenant_template_fiscal
**PK**: `tenant_template_fiscal_pkey` (tenant_id, estabelecimento_id, template_id)

**Foreign Keys (FK)**:
- `tenant_template_fiscal_template_id_fkey`: (template_id) → public.fiscal_template(template_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `estabelecimento_id` | `uuid` | Não | `` | PK |  |
| `template_id` | `uuid` | Não | `` | PK · FK→public.fiscal_template(template_id) |  |
| `prioridade` | `integer` | Não | `1` |  |  |
| `permitir_override` | `boolean` | Não | `true` |  |  |

## public.tipocliente
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `tipoclienteid` | `integer` | Sim | `` |  |  |
| `tipocliente` | `character varying(50)` | Sim | `` |  |  |
| `dtcadastro` | `timestamp without time zone` | Sim | `` |  |  |
| `dtalteracao` | `timestamp without time zone` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tipoentrada
**PK**: _(não encontrada no dump)_

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` |  |  |
| `empresa_id` | `integer` | Sim | `` |  |  |
| `tipoentrada_id` | `integer` | Sim | `` |  |  |
| `descricao` | `character varying(100)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.tipovenda
**PK**: _(não encontrada no dump)_

**Foreign Keys (FK)**:
- `fk_tipovenda_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_tipovenda_formapagto`: (tenant_id, formapagto_id) → public.formapagto(tenant_id, formapagto_id)

**Índices**:
- `idx_tipovenda_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree
- `idx_tipovenda_tenant_id_formapagto_id`: (tenant_id, formapagto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | FK→public.empresa(tenant_id); public.formapagto(tenant_id) |  |
| `tipovenda_id` | `integer` | Não | `` |  |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `formapagto_id` | `integer` | Não | `` | FK→public.formapagto(formapagto_id) |  |
| `descricao` | `character varying(50)` | Não | `` |  |  |
| `parcela` | `integer` | Não | `` |  |  |
| `prazo` | `integer` | Sim | `` |  |  |
| `perc_juros` | `integer` | Sim | `` |  |  |
| `contabiliza` | `boolean` | Sim | `` |  |  |
| `perc_cartao_debito` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_cartao_credito` | `numeric(5,4)` | Sim | `` |  |  |
| `permite_desconto` | `boolean` | Sim | `` |  |  |
| `cc_id` | `integer` | Sim | `` |  |  |
| `prefatura` | `boolean` | Sim | `` |  |  |
| `pagar` | `boolean` | Sim | `` |  |  |
| `receber` | `boolean` | Sim | `` |  |  |
| `permiteparcelar` | `boolean` | Sim | `` |  |  |
| `cartaoadm_id` | `integer` | Sim | `` |  |  |
| `diavencto` | `integer` | Sim | `` |  |  |
| `bandcartao` | `character(2)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.transportadora
**PK**: `pk_transportadora` (tenant_id, transp_id)

**Foreign Keys (FK)**:
- `fk_transportadora_estabelecimento`: (tenant_id, estabelecimento_id) → public.estabelecimento(tenant_id, estabelecimento_id)
- `fk_transportadora_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_transportadora_tenant_id_estabelecimento_id`: (tenant_id, estabelecimento_id) USING btree
- `idx_transportadora_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.estabelecimento(tenant_id); public.pessoa(tenant_id) |  |
| `transp_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `dt_cad` | `timestamp without time zone` | Não | `` |  |  |
| `status` | `character varying(50)` | Não | `` |  |  |
| `contato` | `character varying(30)` | Sim | `` |  |  |
| `estabelecimento_id` | `integer` | Sim | `` | FK→public.estabelecimento(estabelecimento_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.transportadoracomprador
**PK**: `pk_transportadoracomprador` (tenant_id, usuario_id, transp_id)

**Foreign Keys (FK)**:
- `fk_transportadoracomprador_transportadora`: (tenant_id, transp_id) → public.transportadora(tenant_id, transp_id)
- `fk_transportadoracomprador_usuario`: (tenant_id, usuario_id) → public.usuario(tenant_id, usuario_id)

**Índices**:
- `idx_transportadoracomprador_tenant_id_transp_id`: (tenant_id, transp_id) USING btree
- `idx_transportadoracomprador_tenant_id_usuario_id`: (tenant_id, usuario_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.transportadora(tenant_id); public.usuario(tenant_id) |  |
| `usuario_id` | `integer` | Não | `` | PK · FK→public.usuario(usuario_id) |  |
| `transp_id` | `bigint` | Não | `` | PK · FK→public.transportadora(transp_id) |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.trocaproduto
**PK**: `pk_trocaproduto` (tenant_id, troca_id)

**Foreign Keys (FK)**:
- `fk_trocaproduto_pedido`: (tenant_id, pedido_id) → public.pedido(tenant_id, pedido_id)
- `fk_trocaproduto_pedido_troca`: (tenant_id, pedido_id_trocado) → public.pedido(tenant_id, pedido_id)
- `fk_trocaproduto_produto`: (tenant_id, produto_id) → public.produto(tenant_id, produto_id)

**Índices**:
- `idx_trocaproduto_tenant_id_pedido_id`: (tenant_id, pedido_id) USING btree
- `idx_trocaproduto_tenant_id_pedido_id_trocado`: (tenant_id, pedido_id_trocado) USING btree
- `idx_trocaproduto_tenant_id_produto_id`: (tenant_id, produto_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pedido(tenant_id); public.pedido(tenant_id); public.produto(tenant_id) |  |
| `troca_id` | `bigint` | Não | `` | PK |  |
| `produto_id` | `bigint` | Não | `` | FK→public.produto(produto_id) |  |
| `pedido_id` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `pedido_id_trocado` | `bigint` | Não | `` | FK→public.pedido(pedido_id) |  |
| `usuario_id` | `bigint` | Não | `` |  |  |
| `qtd` | `numeric(10,3)` | Não | `` |  |  |
| `codg_func` | `integer` | Não | `` |  |  |
| `dt_troca` | `timestamp without time zone` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.turno
**PK**: `pk_turno` (tenant_id, turno_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `turno_id` | `integer` | Não | `` | PK |  |
| `horaini` | `time without time zone` | Não | `` |  |  |
| `horafim` | `time without time zone` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.uf
**PK**: `pk_uf` (tenant_id, uf_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `uf_id` | `bigint` | Não | `` | PK |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `estado` | `character varying(2)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.usuario
**PK**: `pk_usuario` (tenant_id, usuario_id)

**Foreign Keys (FK)**:
- `fk_usuario_empresa`: (tenant_id, empresa_id) → public.empresa(tenant_id, empresa_id)
- `fk_usuario_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_usuario_tenant_id_empresa_id`: (tenant_id, empresa_id) USING btree
- `idx_usuario_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.empresa(tenant_id); public.pessoa(tenant_id) |  |
| `usuario_id` | `integer` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `empresa_id` | `integer` | Não | `` | FK→public.empresa(empresa_id) |  |
| `nome` | `character varying(60)` | Não | `` |  |  |
| `senha` | `character varying(10)` | Sim | `` |  |  |
| `logon` | `character varying(30)` | Sim | `` |  |  |
| `cpf` | `character(18)` | Não | `` |  |  |
| `dtnasc` | `timestamp without time zone` | Sim | `` |  |  |
| `tipo` | `integer` | Sim | `` |  |  |
| `perc_desconto` | `numeric(5,4)` | Sim | `` |  |  |
| `perc_comissao` | `numeric(5,4)` | Sim | `` |  |  |
| `status` | `boolean` | Sim | `` |  |  |
| `classe` | `character varying(10)` | Sim | `` |  |  |
| `funcionario` | `boolean` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.veiculo
**PK**: `pk_veiculo` (tenant_id, veiculo_id)

**Foreign Keys (FK)**:
- `fk_veiculo_equipame`: (tenant_id, equipamento_id) → public.equipamento(tenant_id, equipamento_id)

**Índices**:
- `idx_veiculo_tenant_id_equipamento_id`: (tenant_id, equipamento_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.equipamento(tenant_id) |  |
| `veiculo_id` | `bigint` | Não | `` | PK |  |
| `equipamento_id` | `bigint` | Não | `` | FK→public.equipamento(equipamento_id) |  |
| `combustivel_id` | `bigint` | Não | `` |  |  |
| `placa` | `character varying(10)` | Não | `` |  |  |
| `descricao` | `character varying(100)` | Não | `` |  |  |
| `motor` | `character varying(100)` | Sim | `` |  |  |
| `chassi` | `character varying(100)` | Sim | `` |  |  |
| `numr_frota` | `character varying(10)` | Não | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.vendacusto
**PK**: `pk_vendacusto` (tenant_id, vendacusto_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `vendacusto_id` | `bigint` | Não | `` | PK |  |
| `empresa_id` | `bigint` | Não | `` |  |  |
| `cliente_id` | `bigint` | Não | `` |  |  |
| `dt_venda` | `timestamp without time zone` | Não | `` |  |  |
| `pedido_id` | `bigint` | Não | `` |  |  |
| `vlr_tot_venda` | `numeric(15,2)` | Não | `` |  |  |
| `vlr_tot_custo` | `numeric(15,2)` | Sim | `` |  |  |
| `vlr_tot_desconto` | `numeric(15,2)` | Sim | `` |  |  |
| `cliente` | `character varying(50)` | Sim | `` |  |  |
| `vendedor` | `character varying(50)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.vendedor
**PK**: `pk_vendedor` (tenant_id, vendedor_id)

**Foreign Keys (FK)**:
- `fk_vendedor_pessoa`: (tenant_id, pessoa_id) → public.pessoa(tenant_id, pessoa_id)

**Índices**:
- `idx_vendedor_tenant_id_pessoa_id`: (tenant_id, pessoa_id) USING btree

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK · FK→public.pessoa(tenant_id) |  |
| `vendedor_id` | `bigint` | Não | `` | PK |  |
| `pessoa_id` | `bigint` | Não | `` | FK→public.pessoa(pessoa_id) |  |
| `equipe_id` | `bigint` | Não | `` |  |  |
| `status` | `character varying(1)` | Não | `` |  |  |
| `dt_nascimento` | `timestamp without time zone` | Sim | `` |  |  |
| `dt_baixa` | `timestamp without time zone` | Sim | `` |  |  |
| `tipo_comis` | `integer` | Sim | `` |  |  |
| `categoria` | `integer` | Sim | `` |  |  |
| `perc_comissao` | `numeric(5,4)` | Sim | `` |  |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |

## public.vendedortabpreco
**PK**: `pk_vendedortabpreco` (tenant_id, vendedortabpreco_id, tabelapreco_id, vendedor_id)

| Coluna | Tipo | Nulo? | Default | Chaves/Restrições | Descrição |
|---|---|---|---|---|---|
| `tenant_id` | `uuid` | Não | `` | PK |  |
| `vendedortabpreco_id` | `bigint` | Não | `` | PK |  |
| `tabelapreco_id` | `bigint` | Não | `` | PK |  |
| `vendedor_id` | `bigint` | Não | `` | PK |  |
| `consentimento` | `boolean` | Não | `false` |  |  |
| `excluido` | `boolean` | Não | `false` |  |  |
| `usuario_criacao` | `character varying(100)` | Sim | `` |  |  |
| `data_criacao` | `timestamp without time zone` | Não | `now()` |  |  |
| `usuario_atualizacao` | `character varying(100)` | Sim | `` |  |  |
| `data_atualizacao` | `timestamp without time zone` | Sim | `` |  |  |
