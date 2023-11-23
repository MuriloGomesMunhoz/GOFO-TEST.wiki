## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O proprietário acessa a página de cadastro de espaços de jogos. | Página de cadastro é exibida.                      |
| 2     | Preenche corretamente os campos obrigatórios: "Localização", "Horas disponíveis", "Preço por hora", etc. | Campos são preenchidos corretamente.               |
| 3     | Clica no botão "Enviar solicitação para administração". | O sistema envia a solicitação para a administração. |
| 4     | Administração aprova a solicitação.          | O sistema cria o espaços de jogos.                      |

## Cenário de Exceção - Campos Não Preenchidos:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O proprietário acessa a página de cadastro de espaços de jogos. | Página de cadastro é exibida.                      |
| 2     | Não preenche todos os campos obrigatórios.   | Sistema exibe mensagem de erro.                    |
| 3     | Clica no botão "Enviar solicitação para administração". | Página permanece no formulário de cadastro.        |

## Cenário de Exceção - Falha na Aprovação da Administração:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O proprietário acessa a página de cadastro de espaços de jogos. | Página de cadastro é exibida.                      |
| 2     | Preenche corretamente os campos obrigatórios. | Sistema envia a solicitação para administração.    |
| 3     | Administração rejeita a solicitação.        | Sistema informa ao proprietário que a solicitação foi rejeitada. |
