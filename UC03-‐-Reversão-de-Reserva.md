## Caso de uso
|                                | UC03 - Reversão de Reserva |
|--------------------------------|------------------|
| **ID da História**             | UC03            |
| **Nome**                       | Reversão de Reserva |
| **Atores**                     | Jogador          |
| **Descrição**                  | Como jogador, desejo a capacidade de reverter a reserva do campo de futebol, contanto que esteja dentro do período permitido para cancelamento. |
| **Pré-Condições**              | O jogador realizou uma reserva no sistema. |
| **Pós-Condições**              | Dado que o jogador acessa a página de reversão de reserva e opta por reverter, o sistema anula a reserva, liberando o horário para disponibilidade. |
| **Critérios de Aceitação**     | O jogador deve acessar a página de reversão de reserva e acionar a reversão. O sistema então cancela a reserva e torna o horário disponível novamente. |
---
## Fluxo principal
1. **Jogador Acessa a Página de Reversão de Reserva:**
   - O jogador acessa a página de reversão de reserva no sistema.

2. **Verificação do Período de Cancelamento:**
   - O sistema verifica se o jogador está dentro do período permitido para cancelamento.

3. **Reversão da Reserva:**
   - Se o jogador estiver dentro do período permitido:
     - O jogador pressiona o botão de reversão na página.
     - O sistema anula a reserva, liberando o horário novamente.

4. **Confirmação de Reversão:**
   - O sistema exibe uma mensagem de confirmação da reversão bem-sucedida.

5. **Fim do Fluxo Principal:**
   - O fluxo principal é concluído, e a reserva foi revertida com sucesso.
---
## Fluxo de exceção
1. **Jogador Cancela a Reversão:**
   - Em qualquer etapa do processo de reversão, o jogador pode optar por cancelar a operação.
   - Se o jogador escolher cancelar, o sistema interrompe o processo e mantém a reserva.

2. **Período de Cancelamento Expirado:**
   - Se o jogador estiver fora do período permitido para cancelamento:
     - O sistema exibe uma mensagem informando que a reversão não é mais possível.
     - O fluxo de exceção é encerrado.

3. **Erro na Reversão da Reserva:**
   - Se ocorrer um erro durante a tentativa de reverter a reserva:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O jogador pode ser redirecionado de volta à página de detalhes da reserva ou a uma página de erro, dependendo da natureza da exceção.
