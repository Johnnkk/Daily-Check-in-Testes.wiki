2. Documentação do Endpoint testado
Endpoint: POST /api/auth/login
Descrição: Responsável por autenticar usuários no sistema Daily Check-in.
Requisição:

Headers: Content-Type: application/json

Body:
```json
{
  "email": "string",
  "password": "string"
}