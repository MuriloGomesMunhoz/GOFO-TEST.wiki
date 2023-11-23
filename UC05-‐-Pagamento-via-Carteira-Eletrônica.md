## Caso de uso
|                                | UC05 - Pagamento via Carteira Eletrônica |
|--------------------------------|------------------|
| **ID da História**             | UC05            |
| **Nome**                       | Pagamento via Carteira Eletrônica |
| **Atores**                     | Jogador, Proprietário do Espaço de Jogo |
| **Descrição**                  | Como Jogador/Proprietário do Espaço de Jogo, desejo poder efetuar o pagamento ao proprietário do espaço de jogo pelo valor da reserva usando uma carteira eletrônica. |
| **Pré-Condições**              | O jogador deve estar registrado no aplicativo e ter uma reserva de espaço de jogo. |
| **Pós-Condições**              | O jogador realiza o pagamento ao proprietário do espaço de jogo. |
| **Critérios de Aceitação**     | O jogador efetua o pagamento ao proprietário do espaço de jogo através da carteira eletrônica, inserindo seu ID ou número da conta e senha. O sistema então processa a transferência do pagamento. |
---
## Fluxo principal
1. **Jogador Acessa a Opção de Pagamento:**
   - O jogador, após realizar uma reserva, acessa a opção de pagamento via carteira eletrônica no aplicativo.

2. **Inserção de Dados para Pagamento:**
   - O jogador insere seu ID ou número da conta associada à carteira eletrônica.
   - Insere também a senha para autenticação do pagamento.

3. **Confirmação do Valor e Proprietário:**
   - O sistema exibe o valor da reserva e confirma o proprietário do espaço de jogo destinatário do pagamento.

4. **Processamento da Transferência:**
   - O jogador confirma o pagamento.
   - O sistema processa a transferência do valor da carteira eletrônica do jogador para a do proprietário do espaço de jogo.

5. **Confirmação de Pagamento Bem-Sucedido:**
   - O sistema exibe uma confirmação do pagamento bem-sucedido.

6. **Fim do Fluxo Principal:**
   - O fluxo principal é concluído, e o pagamento via carteira eletrônica foi efetuado com sucesso.
---
## Fluxo de exceção
1. **Jogador Cancela o Pagamento:**
   - Em qualquer etapa do processo de pagamento, o jogador pode optar por cancelar a operação.
   - Se o jogador escolher cancelar, o sistema interrompe o processo e nenhum pagamento é efetuado.

2. **Erro na Autenticação do Pagamento:**
   - Se o sistema identificar uma falha na autenticação dos dados inseridos pelo jogador:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a verificar os dados e tentar novamente.

3. **Erro no Processamento da Transferência:**
   - Se ocorrer um erro durante o processamento da transferência:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O jogador pode ser redirecionado para a página de detalhes da reserva ou uma página de erro, dependendo da natureza da exceção.
