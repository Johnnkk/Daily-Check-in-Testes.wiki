**7. Implementação no Postman**
**Método:** POST `http://localhost:3000/api/link`

**Body (Raw - JSON) - Testando ID Inexistente:**

```json
{
  "targetUserId": "id-que-nao-existe-999"
}
```

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de erro de usuário inexistente", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Usuário destino não encontrado");
});
```

### Questão 8: Relatório de Execução (Teste 2 de API - ID Inexistente)
*Cole o bloco abaixo logo depois do Postman:*

```markdown
**8. Relatório de Execução de Testes**
* **CT02 — ID de usuário inexistente**
    * **Resultado esperado:** 404 — Not Found
    * **Resultado obtido:** 404 — Not Found
    * **Status:** Aprovado
    * **Evidência (Response Body - Postman):**

    ```json
    {
      "status": "erro",
      "mensagem": "Usuário destino não encontrado"
    }
    ```