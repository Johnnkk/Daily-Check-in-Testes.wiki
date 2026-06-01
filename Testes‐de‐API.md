<html>
<body>
<!--StartFragment--><html><head></head><body><h4 data-path-to-node="9" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Primeiro teste de API: <code data-path-to-node="9" data-index-in-node="23" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">POST /api/auth/login</code> — Email não cadastrado</h4><p data-path-to-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="10" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. Modelagem de Teste de API — Particionamento de Equivalência</b></p><p data-path-to-node="10" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><i data-path-to-node="10" data-index-in-node="63" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Endpoint: POST /api/auth/login</i></p>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Credenciais Válidas | Email cadastrado e senha correta | Login efetuado com sucesso (200)
P2 | Email Não Cadastrado | Email com formato válido, mas inexistente no banco | Credenciais inválidas / Não encontrado (401 ou 404)
P3 | Senha Incorreta | Email cadastrado, mas senha errada | Credenciais inválidas (401)

</body></html><!--EndFragment-->
</body>
</html>