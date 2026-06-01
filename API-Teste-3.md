Implementação no Postman
Método: POST http://localhost:3000/api/link
Body (Raw - JSON):
´´´json
{
  "targetUserId": "usuario-valido-123"
}
´´´
Testes (Postman - aba Tests):
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Convite enviado com sucesso");
});
´´´

