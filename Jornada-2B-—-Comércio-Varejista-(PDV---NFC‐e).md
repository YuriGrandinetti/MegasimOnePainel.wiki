🧩 Jornada 2B — Comércio Varejista (PDV / NFC-e)
🎯 Objetivo

Guiar o lojista na configuração do PDV e emissão de NFC-e (modelo 65) com fluxo de caixa diário.

🧱 Etapas resumidas

Login / Selecionar Organização

Onboarding PDV

Série NFC-e / Certificado A1

Configuração de impressora (SAT/MFE) ou API SEFAZ

Configuração de formas de pagamento

Abertura de Caixa

Venda

Adicionar itens (leitor de código)

CPF opcional

Pagamento (Pix, Cartão, Dinheiro)

Emitir NFC-e → Autorizada ou Contingência

Fechamento de Caixa

Sangria / Fechamento / Resumo por meio de pagamento

<html>
<body>
<!--StartFragment--><h1 data-start="194" data-end="240">🧭 Jornada 3 — NFC-e (PDV / Frente de Caixa)</h1>
<h2 data-start="242" data-end="256">🎯 Objetivo</h2>
<p data-start="257" data-end="433">Mapear o fluxo de <strong data-start="275" data-end="298">venda rápida no PDV</strong> emitindo <strong data-start="308" data-end="329">NFC-e (modelo 65)</strong>: abertura de caixa, itens, pagamento, emissão/contingência e impressão/compartilhamento do DANFE NFC-e.</p>
<h2 data-start="435" data-end="447">👤 Perfis</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Papel | Escopo | Permissões
-- | -- | --
Operador de Caixa | PDV | Abrir/fechar caixa, emitir NFC-e, cancelamento dentro do prazo
Administrador | Tenant | Configura SAT/MFE (se houver), séries/numeração e parâmetros fiscais
Financeiro | Financeiro | Recebimentos por meio de pagamento, conciliação

</div></div>
<h2 data-start="793" data-end="815">🔹 Jornada resumida</h2>
<ol data-start="816" data-end="1341">
<li data-start="816" data-end="875">
<p data-start="819" data-end="875"><strong data-start="819" data-end="840">Abertura de caixa</strong> (suprimento inicial + conferência)</p>
</li>
<li data-start="876" data-end="998">
<p data-start="879" data-end="896"><strong data-start="879" data-end="895">Venda rápida</strong>:</p>
<ul data-start="900" data-end="998">
<li data-start="900" data-end="925">
<p data-start="902" data-end="925">Itens por código/leitor</p>
</li>
<li data-start="929" data-end="961">
<p data-start="931" data-end="961">Cliente opcional (CPF na nota)</p>
</li>
<li data-start="965" data-end="998">
<p data-start="967" data-end="998">Pagamento (Pix/Cartão/Dinheiro)</p>
</li>
</ul>
</li>
<li data-start="999" data-end="1146">
<p data-start="1002" data-end="1020"><strong data-start="1002" data-end="1019">Emissão NFC-e</strong>:</p>
<ul data-start="1024" data-end="1146">
<li data-start="1024" data-end="1073">
<p data-start="1026" data-end="1073">Transmitida → <strong data-start="1040" data-end="1054">Autorizada</strong> (gera DANFE NFC-e)</p>
</li>
<li data-start="1077" data-end="1146">
<p data-start="1079" data-end="1146">Sem internet → <strong data-start="1094" data-end="1110">Contingência</strong> (salva offline e sincroniza depois)</p>
</li>
</ul>
</li>
<li data-start="1147" data-end="1254">
<p data-start="1150" data-end="1164"><strong data-start="1150" data-end="1163">Pós-venda</strong>:</p>
<ul data-start="1168" data-end="1254">
<li data-start="1168" data-end="1220">
<p data-start="1170" data-end="1220">Impressão DANFE/QR Code, envio por e-mail/WhatsApp</p>
</li>
<li data-start="1224" data-end="1254">
<p data-start="1226" data-end="1254">Cancelamento dentro do prazo</p>
</li>
</ul>
</li>
<li data-start="1255" data-end="1341">
<p data-start="1258" data-end="1282"><strong data-start="1258" data-end="1281">Fechamento de caixa</strong>:</p>
<ul data-start="1286" data-end="1341">
<li data-start="1286" data-end="1341">
<p data-start="1288" data-end="1341">Sangria/Ref. de valores, resumo por meio de pagamento</p></li></ul></li></ol><!--EndFragment-->
</body>
</html>