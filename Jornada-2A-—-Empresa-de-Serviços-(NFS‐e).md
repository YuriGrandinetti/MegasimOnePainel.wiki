🧩 Jornada 2A — Empresa de Serviços (NFS-e)
🎯 Objetivo

Configurar ambiente de NFS-e, cadastrar serviços e emitir notas com retenções e regras municipais.

🧱 Etapas resumidas

Login / Selecionar Organização

Onboarding Fiscal (NFS-e)

Município / Provedor (GINFES, ABRASF, Betha, etc.)

Credenciais / Certificado A1

Códigos de serviço (LC 116)

Alíquotas e regras de retenção (ISS, INSS, IR, PIS/COFINS/CSLL)

Teste de conexão municipal

Equipe e Permissões

Convidar Fiscal, Financeiro, Leitura

Emissão

Tomador PJ → Serviço → Retenções → Transmitir RPS → NFS-e

Sucesso: PDF / Envio / Financeiro

Rejeição: mensagem + correção

Financeiro

Contas a receber / Baixas / Relatórios ISS

<html>
<body>
<!--StartFragment--><h1 data-start="3061" data-end="3100">🧭 Jornada 4 — NFS-e (Serviços / ISS)</h1>
<h2 data-start="3102" data-end="3116">🎯 Objetivo</h2>
<p data-start="3117" data-end="3326">Mapear a <strong data-start="3126" data-end="3161">configuração e emissão de NFS-e</strong> por município (ISS), com <strong data-start="3187" data-end="3213">credenciais municipais</strong>, <strong data-start="3215" data-end="3246">códigos de serviço (LC 116)</strong>, <strong data-start="3248" data-end="3260">alíquota</strong>, e <strong data-start="3264" data-end="3277">retenções</strong> (ISS/INSS/IR/PIS/COFINS/CSLL) quando aplicáveis.</p>
<h2 data-start="3328" data-end="3340">👤 Perfis</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Papel | Escopo | Permissões
-- | -- | --
Administrador da Empresa | Configuração municipal | Credenciais NFS-e, alíquotas, regras de retenção
Fiscal/Operador | Emissão de NFS-e | Emitir, cancelar, enviar RPS/NFS-e
Financeiro | Recebimentos | Contas a receber e conciliação

</div></div>
<h2 data-start="3661" data-end="3683">🔹 Jornada resumida</h2>
<ol data-start="3684" data-end="4507">
<li data-start="3684" data-end="4060">
<p data-start="3687" data-end="3714"><strong data-start="3687" data-end="3713">Configuração municipal</strong>:</p>
<ul data-start="3718" data-end="4060">
<li data-start="3718" data-end="3778">
<p data-start="3720" data-end="3778">Selecionar <strong data-start="3731" data-end="3744">município</strong> e provedor (ABRASF/GINFES/Outros)</p>
</li>
<li data-start="3782" data-end="3862">
<p data-start="3784" data-end="3862">Informar <strong data-start="3793" data-end="3808">credenciais</strong> (token/usuário/senha/certificado, conforme município)</p>
</li>
<li data-start="3866" data-end="3942">
<p data-start="3868" data-end="3942"><strong data-start="3868" data-end="3889">Código de serviço</strong> (LC 116), <strong data-start="3900" data-end="3916">alíquota ISS</strong>, <strong data-start="3918" data-end="3942">natureza da operação</strong></p>
</li>
<li data-start="3946" data-end="4011">
<p data-start="3948" data-end="4011"><strong data-start="3948" data-end="3970">Regras de retenção</strong> (marcar se há retenção e quais tributos)</p>
</li>
<li data-start="4015" data-end="4060">
<p data-start="4017" data-end="4060"><strong data-start="4017" data-end="4037">Teste de conexão</strong> (homologação/produção)</p>
</li>
</ul>
</li>
<li data-start="4061" data-end="4343">
<p data-start="4064" data-end="4082"><strong data-start="4064" data-end="4081">Emissão NFS-e</strong>:</p>
<ul data-start="4086" data-end="4343">
<li data-start="4086" data-end="4152">
<p data-start="4088" data-end="4152">Cliente (normalmente <strong data-start="4109" data-end="4123">tomador PJ</strong>, com IE/IM quando aplicável)</p>
</li>
<li data-start="4156" data-end="4225">
<p data-start="4158" data-end="4225">Serviço (código + descrição), base de cálculo, deduções (se houver)</p>
</li>
<li data-start="4229" data-end="4267">
<p data-start="4231" data-end="4267">Retenções marcadas conforme contrato</p>
</li>
<li data-start="4271" data-end="4343">
<p data-start="4273" data-end="4343">Transmitir: <strong data-start="4285" data-end="4300">RPS → NFS-e</strong> (sincrono/assíncrono, depende do provedor)</p>
</li>
</ul>
</li>
<li data-start="4344" data-end="4439">
<p data-start="4347" data-end="4363"><strong data-start="4347" data-end="4362">Pós-emissão</strong>:</p>
<ul data-start="4367" data-end="4439">
<li data-start="4367" data-end="4398">
<p data-start="4369" data-end="4398">Envio do documento ao tomador</p>
</li>
<li data-start="4402" data-end="4439">
<p data-start="4404" data-end="4439">Cancelamento (regras por município)</p>
</li>
</ul>
</li>
<li data-start="4440" data-end="4507">
<p data-start="4443" data-end="4458"><strong data-start="4443" data-end="4457">Financeiro</strong>:</p>
<ul data-start="4462" data-end="4507">
<li data-start="4462" data-end="4507">
<p data-start="4464" data-end="4507">Contas a receber, baixas, relatórios de ISS</p></li></ul></li></ol><!--EndFragment-->
</body>
</html>

