## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador acessa a página de relatórios de problemas. | Página de relatórios é exibida.                   |
| 2     | Seleciona o tipo de problema (reserva de espaço de jogo ou problemas com o proprietário). | Sistema exibe formulário de relatório correspondente. |
| 3     | Descreve detalhadamente o problema.          | Sistema confirma o envio do relatório ao administrador. |

## Cenário de Exceção - Envio de Relatório Cancelado:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador inicia o processo de envio de relatório, mas cancela antes de concluir. | Sistema interrompe o envio do relatório e retorna à página anterior. |
