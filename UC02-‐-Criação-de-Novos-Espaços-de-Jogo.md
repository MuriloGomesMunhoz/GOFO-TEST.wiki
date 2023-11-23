## Caso de uso
|                               | UC02 - Criação de Novos Espaços de Jogo |
|-------------------------------|------------------|
| **ID da História**            | UC02            |
| **Nome**                      | Criação de Novos Espaços de Jogo |
| **Atores**                    | Proprietário do Espaço de Jogo |
| **Descrição**                 | Como Proprietário de Espaço de Jogo, desejo adicionar informações do meu espaço de jogo para incluí-lo no aplicativo. |
| **Pré-Condições**             | Informações do espaço de jogo estão disponíveis. |
| **Pós-Condições**             | Ao estar na página de criação do espaço de jogo, o proprietário preenche "Localização", "Horas disponíveis", "Preço por hora" e outros campos. Ao clicar no botão "Enviar solicitação para administração", o sistema encaminha a solicitação ao administrador e cria o espaço de jogo. |
| **Critérios de Aceitação**    | O proprietário do espaço de jogo deve preencher os campos, como "Localização", "Horas disponíveis", "Preço por hora" e outros. Em seguida, clicar no botão de envio. O sistema encaminha a solicitação ao administrador e cria o espaço de jogo. |
---
## Fluxo principal
1. **Proprietário Inicia a Criação do Espaço de Jogo:**
   - O proprietário do espaço de jogo acessa a página de criação no sistema.

2. **Preenchimento das Informações do Espaço de Jogo:**
   - O sistema exibe campos como "Localização", "Horas disponíveis", "Preço por hora" e outros.
   - O proprietário preenche os campos com as informações do espaço de jogo.

3. **Envio da Solicitação para Administração:**
   - Após preencher as informações, o proprietário clica no botão "Enviar solicitação para administração".
   - O sistema processa a solicitação e a encaminha para a administração.

4. **Criação do Espaço de Jogo:**
   - Dado que o proprietário do espaço de jogo está na página de criação do espaço e todas as informações são válidas:
     - O sistema cria o espaço de jogo, incluindo "Localização", "Horas disponíveis", "Preço por hora" e outras informações fornecidas.

5. **Confirmação de Cadastro:**
   - O sistema exibe uma mensagem de confirmação do cadastro bem-sucedido.
   - O espaço de jogo agora está registrado no sistema, sujeito à aprovação da administração.

6. **Fim do Fluxo Principal:**
   - O fluxo principal é concluído, e o espaço de jogo foi adicionado ao aplicativo, aguardando aprovação da administração.
---
## Fluxo de exceção
1. **Proprietário Cancela a Criação:**
   - Em qualquer etapa do processo de criação, o proprietário pode optar por cancelar a operação.
   - Se o proprietário escolher cancelar, o sistema interrompe o processo e não cria o espaço de jogo.

2. **Informações Inválidas:**
   - Após preencher as informações, se o sistema identificar que os dados fornecidos pelo proprietário são inválidos ou incompletos:
     - O sistema exibe uma mensagem de erro indicando os campos que precisam ser corrigidos.
     - O fluxo retorna à etapa de preenchimento das informações, permitindo ao proprietário fazer as correções necessárias.

3. **Erro na Criação do Espaço de Jogo:**
   - Se ocorrer um erro durante a tentativa de criar o espaço de jogo:
     - O sistema exibe uma mensagem de erro.
     - O proprietário pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O proprietário pode ser redirecionado para a página inicial ou uma página de erro, dependendo da natureza da exceção.
