## Caso de uso
|                                | UC04 - Agendamento de Espaço de Jogo |
|--------------------------------|------------------|
| **ID da História**             | UC04            |
| **Nome**                       | Agendamento de Espaço de Jogo |
| **Atores**                     | Jogador          |
| **Descrição**                  | Como Jogador, desejo escolher um espaço de jogo disponível e um horário livre no sistema e convidar minha equipe por e-mail. |
| **Pré-Condições**              | O jogador deve estar registrado. |
| **Pós-Condições**              | O sistema confirma o agendamento, e o jogador efetua o pagamento ao proprietário do espaço de jogo através da carteira eletrônica. |
| **Critérios de Aceitação**     | O jogador seleciona um espaço de jogo disponível no sistema, escolhe horários livres e envia convites por e-mail ou número para sua equipe. O aplicativo então reserva o espaço de jogo. |
---
## Fluxo principal
1. **Jogador Escolhe Espaço de Jogo e Horário:**
   - O jogador acessa o sistema e escolhe um espaço de jogo disponível.
   - O jogador seleciona os horários desejados para a reserva.

2. **Envio de Convites por E-mail ou Número:**
   - O jogador envia convites por e-mail ou número para sua equipe, informando sobre a reserva.

3. **Confirmação da Reserva:**
   - O sistema confirma a reserva após o jogador escolher o espaço de jogo e horário.
   - O jogador efetua o pagamento ao proprietário do espaço de jogo através da carteira eletrônica.

4. **Confirmação de Pagamento:**
   - O sistema exibe uma confirmação do pagamento bem-sucedido.

5. **Fim do Fluxo Principal:**
   - O fluxo principal é concluído, e a reserva foi agendada com sucesso.
---
## Fluxo de exceção
1. **Jogador Cancela o Agendamento:**
   - Em qualquer etapa do processo de agendamento, o jogador pode optar por cancelar a operação.
   - Se o jogador escolher cancelar, o sistema interrompe o processo e nenhuma reserva é efetuada.

2. **Jogador Não Efetua o Pagamento:**
   - Se o jogador não efetuar o pagamento após a confirmação da reserva:
     - O sistema exibe uma mensagem informando sobre a necessidade de efetuar o pagamento para garantir a reserva.
     - O jogador pode ser redirecionado para efetuar o pagamento ou cancelar a reserva.

3. **Erro na Confirmação da Reserva:**
   - Se ocorrer um erro durante a confirmação da reserva ou no processo de pagamento:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O jogador pode ser redirecionado para a página inicial ou uma página de erro, dependendo da natureza da exceção.
