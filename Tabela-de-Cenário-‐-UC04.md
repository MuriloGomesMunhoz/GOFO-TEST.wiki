## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador acessa a opção de agendamento de espaço de jogo. | Página de agendamento é exibida.                   |
| 2     | Escolhe um espaço de jogo disponível.       | Sistema exibe os horários livres disponíveis para o espaço selecionado. |
| 3     | Seleciona horários livres.                  | Sistema permite enviar convites por e-mail.       |
| 4     | Envia convites por e-mail para a equipe.    | Sistema confirma o agendamento e exibe uma confirmação de pagamento bem-sucedido após o jogador realizar o pagamento. |

## Cenário de Exceção - Falha na Confirmação de Pagamento:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador acessa a página de detalhes do agendamento. | Página de detalhes é exibida.                      |
| 2     | Tenta confirmar o pagamento novamente.      | Sistema exibe mensagem informando que o pagamento não pôde ser confirmado. |
