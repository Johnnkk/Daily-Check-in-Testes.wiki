Modelagem do Teste de API — Tabela de Decisão
Endpoint: POST /api/link

| Condição / Regra | CT01 | CT02 (Foco) | CT03 |
| :--- | :--- | :--- | :--- |
| **R1 — Usuário autenticado?** | Sim | Sim | Não |
| **R2 — ID de destino existe?** | Sim | Não | Sim |
| **Resultado esperado** | Sucesso (201) | Erro: Usuário não encontrado (404) | Erro: Não autorizado (401) |