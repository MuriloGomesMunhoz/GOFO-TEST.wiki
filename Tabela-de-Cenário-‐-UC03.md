## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador acessa a página de reversão de reserva. | Página de reversão é exibida.                 |
| 2     | Confirma o reversão da reserva.          | O sistema remove a reserva e libera o horário novamente. |

## Cenário de Exceção - Reversão Fora do Período Permitido:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador acessa a página de reversão de reserva. | Página de reversão é exibida.                 |
| 2     | Tenta reverter a reserva fora do período permitido. | Sistema exibe mensagem informando que o reversão fora do período permitido não é possível. |
