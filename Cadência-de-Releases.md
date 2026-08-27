# Cadência de Releases

Como um pedido de melhoria vira código em produção neste projeto.

## 1. Todo candidato entra no roadmap com prioridade e classificação

Ao registrar um item novo em `ROADMAP_MELHORIAS.md` (seção "Candidatos levantados"), ele recebe, no mesmo commit:

- **Prioridade**: `[Alta]` (bom valor, baixo/médio esforço, sem decisão de escopo pendente), `[Média]` (valor real mas mais esforço ou decisão de design em aberto), ou `[Baixa]` (nice-to-have, ou precisa de investigação antes de virar candidato de verdade).
- **Classificação**: **ajuste/melhoria** (a funcionalidade já existe, isso é incremento — reformatação de FAQ, nova coluna numa consulta existente, acessibilidade) ou **feature nova** (capacidade que o portal ainda não tem — validador novo, tabela nova no banco, novo tipo de dado processado).

A tag é ponto de partida para decisão, não decisão fechada.

## 2. A classificação decide o calendário

- **Ajustes/melhorias**: podem liberar em **qualquer sexta-feira** do mês.
- **Features novas**: só liberam na **1ª sexta-feira de cada mês** — mesmo com escopo e layout já fechados e prontos para codificar, esperam a virada do mês. A ideia é tratar "capacidade nova" como um evento diferente de "ajustar o que já existe", mesmo quando o esforço de código é parecido.

## 3. Toda sexta de release, três janelas em paralelo

A sexta-feira de release olha para três semanas do "Calendário planejado" ao mesmo tempo:

| Janela | Ação | Critério |
|---|---|---|
| Esta sexta | **Deploy** do que está programado | — |
| +1 semana | **Colocar em teste** | só item com escopo já fechado e código pronto |
| +2 semanas | **Pesquisar novidade / atualizar pesquisa-base** | só item que já tem pesquisa-base registrada (senão é "primeira pesquisa", sinal de que o item entrou cedo demais como candidato) |

No passo de deploy, o mesmo commit também atualiza a seção "Em breve" do modal de versão (`proximosPassos` em `server.js`): remove o que acabou de subir, remove item cuja investigação concluiu "sem correção necessária", e adiciona um novo candidato com escopo fechado para a sexta seguinte.

Item sem escopo fechado não avança de janela só porque a data chegou perto — espera fechar o escopo, mesmo que isso empurre a data planejada.

## 4. Exceção: bug fix e correção de texto sobem na hora

Correção de bug e de texto (typo, erro de português, plural errado etc.) **não** entra nessa fila — sobe assim que identificada e corrigida, sem esperar sexta.

Regra prática para decidir a categoria: **bug** é comportamento ou texto errado do que já existe; **melhoria** é comportamento novo ou reformulação de algo que já funcionava certo.

## 5. Ritmo sustentável — não empurrar por causa da data

A cadência existe para dar visibilidade, não para forçar entrega. Um item só libera numa sexta se estiver genuinamente pronto e testado — pressa para "zerar a lista" porque é sexta não é motivo para subir algo com decisão de design em aberto ou sem levantamento prévio. Itens incompletos ficam para a rodada seguinte sem problema.
