Endpoint: POST /api/link
Descrição: Responsável por enviar um convite de vínculo para outro usuário no sistema Daily Check-in.
Requisição:

Headers: Content-Type: application/json e Authorization: Bearer <token>

Body:
```json
{
  "targetUserId": "string"
}
```
Respostas mapeadas no teste:

201 Created — Convite enviado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Convite enviado com sucesso",
  "dados": {
    "linkId": "link-9876",
    "targetUserId": "usuario-valido-123"
  }
}