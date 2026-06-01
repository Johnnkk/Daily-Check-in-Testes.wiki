Método: POST 
Body (Raw - JSON):
```json
{
  "email": "naoexiste@email.com",
  "password": "SenhaSegura123"
}

Testes (Postman - aba Tests):
pm.test("Status code deve ser 401 ou 404", function () {
    pm.expect(pm.response.code).to.be.oneOf([401, 404]);
});

pm.test("Mensagem de erro adequada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("não encontrado"); // ou o texto exato que a sua API retorna
});