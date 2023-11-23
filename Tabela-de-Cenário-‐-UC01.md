## Cenário de Sucesso:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador/proprietário acessa a página de cadastro. | Página de cadastro é exibida.                      |
| 2     | Preenche corretamente os campos obrigatórios: "Nome de usuário", "Senha", "E-mail", etc. | Campos são preenchidos corretamente.               |
| 3     | Clica no botão de cadastro.                  | O sistema cria com sucesso o perfil do jogador/proprietário. |

## Cenário de Exceção - Campos Não Preenchidos:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador/proprietário acessa a página de cadastro. | Página de cadastro é exibida.                      |
| 2     | Não preenche todos os campos obrigatórios.   | Sistema exibe mensagem de erro.                    |
| 3     | Clica no botão de cadastro.                  | Página permanece no formulário de cadastro.        |

## Cenário de Exceção - Nome de Usuário Já Existente:

| Passo | Ação do Ator                                | Resultado Esperado                                   |
|-------|---------------------------------------------|------------------------------------------------------|
| 1     | O jogador/proprietário acessa a página de cadastro. | Página de cadastro é exibida.                      |
| 2     | Preenche todos os campos corretamente, exceto o "Nome de usuário" que já está em uso. | Sistema exibe mensagem de erro.                    |
| 3     | Clica no botão de cadastro.                  | Página permanece no formulário de cadastro.        |
