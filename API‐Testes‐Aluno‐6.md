### Primeiro teste de API: `POST /api/link` — Enviar convite de vínculo

**1. Modelagem de Teste de API — Particionamento de Equivalência**
*Endpoint: POST /api/link*

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | ID Válido | O ID do usuário de destino existe no banco de dados e é válido | Convite enviado com sucesso (201 ou 200) |
| **P2** | ID Inexistente | O ID do usuário de destino não existe no banco de dados | Erro / Usuário não encontrado (404) |
| **P3** | Token Ausente | Requisição feita sem o token de autenticação | Não autorizado (401) |

**Caso de Teste Derivado:**
**CT01 — Partição P1: ID Válido (Enviar convite)**

```json
{
  "targetUserId": "usuario-valido-123"
}
```
Resultado esperado: Convite de vínculo enviado com sucesso (201 Created).