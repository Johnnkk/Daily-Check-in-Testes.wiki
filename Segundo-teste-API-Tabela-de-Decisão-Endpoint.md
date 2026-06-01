### Segundo teste de API: `POST /api/auth/login` — Campos vazios

**5. Modelagem do Teste de API — Tabela de Decisão**
*Endpoint: POST /api/auth/login*

| Condição / Regra | CT01 | CT02 | CT03 |
| :--- | :--- | :--- | :--- |
| **R1 — Email preenchido** | Não | Sim | Não |
| **R2 — Senha preenchida** | Sim | Não | Não |
| **Resultado esperado** | Erro (Email obrigatório) | Erro (Senha obrigatória) | Erro (Campos obrigatórios) |

**6. Documentação do Endpoint testado**
**Respostas mapeadas no teste:**
* `400 Bad Request` — Campos de validação vazios

```json
{
  "status": "erro",
  "mensagem": "Email e senha são obrigatórios"
}