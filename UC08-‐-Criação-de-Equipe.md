## Caso de uso
|                                | UC08 - Criação de Equipe |
|--------------------------------|------------------|
| **ID da História**             | UC08            |
| **Nome**                       | Criação de Equipe |
| **Atores**                     | Jogador          |
| **Descrição**                  | Como Jogador, desejo poder criar uma equipe, selecionando membros da equipe e enviando e-mails. |
| **Pré-Condições**              | O jogador deve estar registrado no sistema e ter uma reserva de espaço de jogo. |
| **Pós-Condições**              | O sistema envia e-mails para os membros da equipe e cria a equipe para jogar no horário reservado. |
| **Critérios de Aceitação**     | O jogador pode criar uma equipe para jogar no horário reservado no espaço de jogo, enviando e-mails para sua equipe. O sistema então cria a equipe e reserva o espaço de jogo. |
---
## Fluxo principal
1. **Jogador Acessa a Opção de Criação de Equipe:**
   - O jogador acessa a opção de criação de equipe no sistema.

2. **Seleção de Membros da Equipe:**
   - O jogador seleciona os membros da equipe, geralmente por meio de uma lista de contatos.

3. **Envio de E-mails de Convite:**
   - O jogador envia e-mails de convite para os membros selecionados, informando sobre a criação da equipe e o horário reservado.

4. **Confirmação da Criação da Equipe:**
   - O sistema confirma a criação da equipe após o envio bem-sucedido dos e-mails.

5. **Reserva do Espaço de Jogo:**
   - O sistema reserva o espaço de jogo para o horário escolhido pela equipe.

6. **Fim do Fluxo Principal:**
   - O fluxo principal é concluído, e o jogador criou uma equipe, enviou convites por e-mail, e o sistema reservou o espaço de jogo.
---
## Fluxo de exceção
1. **Jogador Cancela a Criação da Equipe:**
   - Em qualquer etapa do processo de criação de equipe, o jogador pode optar por cancelar a operação.
   - Se o jogador escolher cancelar, o sistema interrompe o processo, e nenhuma equipe é criada.

2. **Erro no Envio de E-mails:**
   - Se ocorrer um erro durante o envio dos e-mails de convite:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a verificar os endereços de e-mail e tentar novamente.

3. **Erro na Reserva do Espaço de Jogo:**
   - Se ocorrer um erro durante a reserva do espaço de jogo:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O jogador pode ser redirecionado para a página de criação de equipe ou uma página de erro, dependendo da natureza da exceção.
