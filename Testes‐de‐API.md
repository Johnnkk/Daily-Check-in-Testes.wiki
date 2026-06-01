Primeiro teste de API: POST /api/auth/login — Email não cadastrado
1. Modelagem de Teste de API — Particionamento de Equivalência
Endpoint: POST /api/auth/login


<html>
<body>
<!--StartFragment--><html><head></head><body>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Credenciais Válidas | Email cadastrado e senha correta | Login efetuado com sucesso (200)
P2 | Email Não Cadastrado | Email com formato válido, mas inexistente no banco | Credenciais inválidas / Não encontrado (401 ou 404)
P3 | Senha Incorreta | Email cadastrado, mas senha errada | Credenciais inválidas (401)

</body></html><!--EndFragment-->
</body>
</html>