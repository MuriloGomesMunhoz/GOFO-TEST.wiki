## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador acessa a opção de criação de equipe. | Página de criação de equipe é exibida.             |
| 2     | Seleciona membros da equipe.                | Sistema exibe lista de contatos para seleção.     |
| 3     | Envia e-mails de convite.                   | Sistema envia e-mails para os membros da equipe.  |
| 4     | Confirma a criação da equipe.               | O sistema cria a equipe e reserva o espaço de jogo para o horário selecionado. |

## Cenário de Exceção - Falha no Envio de E-mails:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador tenta enviar e-mails de convite, mas ocorre uma falha no processo. | Sistema exibe mensagem informando que houve uma falha no envio de e-mails durante a criação de equipe. |