## Caso de uso
|                           | US01 - Registro de Novos Usuários |
|---------------------------|------------------|
| **ID da História**        | US01            |
| **Nome**                  | Registro de Novos Usuários |
| **Atores**                | Proprietário do Espaço de Jogo, Jogador |
| **Descrição**             | Como um Jogador ou Proprietário do Espaço de Jogo, desejo inserir minhas informações para criar meu perfil. |
| **Pré-Condições**         | Informações do usuário necessárias para registro no sistema. Página de perfil do usuário disponível. |
| **Pós-Condições**         | Ao estar na página de cadastro, preencho os campos "Nome de usuário", "Senha", "E-mail" e outros com minhas credenciais. Ao clicar no botão de cadastro, o sistema cria meu perfil. |
| **Critérios de Aceitação**| O usuário deve estar na página de cadastro. Os campos "Nome de usuário", "Senha", "E-mail" devem ser preenchidos e o botão de cadastro pressionado. O sistema cria o perfil do usuário. |
 ---
## Fluxo principal

1. **Usuário Inicia o Cadastro:**
   - O usuário acessa a página de cadastro no sistema.

2. **Preenchimento das Informações:**
   - O sistema apresenta os campos necessários, como "Nome de usuário", "Senha", "E-mail" e outros.
   - O usuário preenche os campos com suas informações.

3. **Validação e Submissão:**
   - O sistema valida as informações fornecidas pelo usuário.
   - Se as informações são válidas, o usuário clica no botão de cadastro.

4. **Criação do Perfil:**
   - O sistema utiliza as informações fornecidas para criar o perfil do usuário.
   - Um identificador único é atribuído ao novo usuário.

5. **Confirmação e Acesso ao Perfil:**
   - O sistema exibe uma mensagem de confirmação do cadastro bem-sucedido.
   - O usuário é redirecionado para a página de perfil, onde pode visualizar e editar suas informações.

6. **Fim do Fluxo:**
   - O fluxo principal é concluído, e o usuário agora tem um perfil registrado no sistema, pronto para acessar e utilizar as funcionalidades oferecidas.
---

## Fluxo de exceção

1. **Usuário Cancela o Cadastro:**
   - Em qualquer etapa do processo de cadastro, o usuário pode optar por cancelar a operação.
   - Se o usuário escolher cancelar, o sistema interrompe o processo e não cria um novo perfil.

2. **Informações Inválidas:**
   - Após preencher as informações, se o sistema identificar que os dados fornecidos pelo usuário são inválidos ou incompletos:
     - O sistema exibe uma mensagem de erro indicando os campos que precisam ser corrigidos.
     - O fluxo retorna à etapa de preenchimento das informações, permitindo ao usuário fazer as correções necessárias.

3. **Erro na Criação do Perfil:**
   - Se ocorrer um erro durante a tentativa de criar o perfil do usuário:
     - O sistema exibe uma mensagem de erro.
     - O usuário pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O usuário pode ser redirecionado para a página inicial ou uma página de erro, dependendo da natureza da exceção.
