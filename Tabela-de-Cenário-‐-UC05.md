## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador possui uma reserva válida e escolhe a opção de pagamento via carteira eletrônica. | Página de pagamento é exibida.                    |
| 2     | Insere seu ID ou número da conta.           | Sistema valida as informações inseridas.           |
| 3     | Insere a senha para autenticação do pagamento. | Sistema processa a transferência do valor da carteira eletrônica do jogador para o proprietário do espaço de jogo. |

## Cenário de Exceção - Falha na Autenticação do Pagamento:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador insere dados incorretos durante a autenticação do pagamento. | Sistema exibe mensagem informando que a autenticação do pagamento falhou. |
