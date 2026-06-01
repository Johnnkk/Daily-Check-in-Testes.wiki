**Método:** POST `http://localhost:3000/api/auth/login`

**Body (Raw - JSON) - Testando CT03 (Ambos vazios):**

```json
{
  "email": "",
  "password": ""
}
```
Testes (Postman - aba Tests):
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de validação", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email e senha são obrigatórios");
});
```