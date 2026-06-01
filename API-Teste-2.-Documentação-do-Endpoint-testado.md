Endpoint: POST /api/link
Descrição: Responsável por enviar um convite de vínculo para outro usuário no sistema Daily Check-in.
Requisição:

Headers: Content-Type: application/json e Authorization: Bearer <token>

Body:
```json
{
  "targetUserId": "string"
}