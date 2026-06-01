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

Respostas mapeadas no teste:
401 Unauthorized ou 404 Not Found — Email não cadastrado
```json
{
  "status": "erro",
  "mensagem": "Usuário não encontrado ou credenciais inválidas"
}