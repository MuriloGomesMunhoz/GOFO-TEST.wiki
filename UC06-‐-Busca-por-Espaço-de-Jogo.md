## Caso de uso
|                                | UC06 - Busca por Espaço de Jogo |
|--------------------------------|------------------|
| **ID da História**             | UC06            |
| **Nome**                       | Busca por Espaço de Jogo |
| **Atores**                     | Jogador          |
| **Descrição**                  | Como Jogador, desejo poder buscar por espaços de jogo para reservar ou obter informações sobre eles, utilizando o ícone de pesquisa. |
| **Pré-Condições**              | O jogador deve estar registrado no sistema para buscar por espaços de jogo. |
| **Pós-Condições**              | O jogador pode visualizar espaços de jogo disponíveis e seus horários, próximos a ele ou em uma área específica. |
| **Critérios de Aceitação**     | O jogador pode buscar pelos espaços de jogo mais próximos para reservá-los, clicando no ícone de pesquisa e filtrando por horários e datas selecionados. |
---
## Fluxo principal
1. **Jogador Acessa a Opção de Busca:**
   - O jogador acessa a opção de busca por espaços de jogo no sistema, geralmente através de um ícone de pesquisa.

2. **Inserção de Critérios de Busca:**
   - O jogador insere critérios de busca, como horários desejados, datas específicas, ou localização.

3. **Exibição de Resultados:**
   - O sistema processa a busca e exibe os resultados, mostrando espaços de jogo disponíveis de acordo com os critérios inseridos.

4. **Visualização de Detalhes e Reserva:**
   - O jogador pode visualizar detalhes dos espaços de jogo listados, incluindo horários disponíveis.
   - Ao selecionar um espaço de jogo, o jogador pode escolher reservá-lo.

5. **Fim do Fluxo Principal:**
   - O fluxo principal é concluído, e o jogador realizou uma busca por espaços de jogo, visualizou detalhes e, se desejado, efetuou uma reserva.
---
## Fluxo de execução
1. **Jogador Cancela a Busca:**
   - Em qualquer etapa do processo de busca, o jogador pode optar por cancelar a operação.
   - Se o jogador escolher cancelar, o sistema interrompe a busca e retorna à página inicial.

2. **Nenhum Resultado Encontrado:**
   - Se a busca não retornar resultados:
     - O sistema exibe uma mensagem informando que nenhum espaço de jogo foi encontrado com base nos critérios inseridos.
     - O jogador pode ser orientado a ajustar os critérios de busca e tentar novamente.

3. **Erro na Visualização de Detalhes ou Reserva:**
   - Se ocorrer um erro durante a visualização de detalhes ou no processo de reserva:
     - O sistema exibe uma mensagem de erro.
     - O jogador pode ser orientado a tentar novamente ou a entrar em contato com o suporte técnico.

4. **Fim do Fluxo de Exceção:**
   - Em caso de exceção, o fluxo de exceção é concluído.
   - O jogador pode ser redirecionado para a página de resultados da busca ou uma página de erro, dependendo da natureza da exceção.

