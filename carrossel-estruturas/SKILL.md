---
name: carrossel-estruturas
description: "Apoio especializado à skill carrossel para escolher entre modelos salvos e planejar a narrativa entre páginas de um carrossel. Use quando o pedido tratar explicitamente de estrutura de carrossel, ritmo das internas ou reutilização das estruturas E01–E10, M01–M10, D01–D10 e P01–P06. Não define identidade, dimensões de canais, componentes gráficos ou exportação; não atende peça única, artigo, apresentação ou vídeo."
metadata:
  content_type: carrossel
  role: apoio-especializado
  owner_skill: carrossel
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.nome`, `marca.tom_de_voz`, `mercado.segmento`,
`mercado.idioma`, `publico.principal`, `publico.dores`, `publico.nivel`, `canais.ativos`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Estruturas e formatos de carrossel

Definir a lógica da sequência antes da estética da imagem. Esta skill complementa [carrossel](../carrossel/SKILL.md); a execução e a revisão dos arquivos continuam nesse fluxo.

## Papel e passagem

Tipo de conteúdo atendido: **carrossel com múltiplas páginas**. Entrada: briefing já resolvido, universo, argumento e modelo escolhido ou candidatos. Saída: sequência de funções de página e recursos necessários. A skill `carrossel` continua responsável pela produção completa e pela revisão/exportação; uma invocação direta desta especialização entrega apenas o planejamento quando esse for o pedido.

**Formato editorial** aqui significa tutorial, comparação, diagnóstico ou manifesto dentro do carrossel. **Formato de entrega** (canal, posição, proporção e dimensões) pertence a `componentes-visuais-layout` e ao executor, seguindo a referência canônica `estruturas-e-posicionamentos.md`. Não manter uma segunda tabela de dimensões nesta skill.

Para fronteiras com outros tipos de conteúdo, consultar [responsabilidades por conteúdo](references/responsabilidades.md).

## Selecionar pelo conteúdo

Identificar universo, objetivo, público e argumento. Preservar os pedidos e as escolhas da conversa. Se o usuário escolheu um estilo, partir dele; adaptar a quantidade de páginas ao assunto.

Consultar [estruturas de referência](references/estruturas-aprovadas.json) para E01–E10: sequência de funções de página, contexto de uso, continuidade entre páginas e um exemplo de nicho diferente por estrutura (o exemplo é fictício; a lição é o que se reaproveita). Escolher a estrutura não equivale a aprovar a peça nem a publicá-la.

Para os modelos de cinco a oito páginas (M01–M10, a variação D01–D10 e os editoriais P01–P06), consultar o [índice do repertório](references/repertorio.json): cada um traz a lição, um exemplo de nicho fictício e a sequência de layouts. Status experimentais e de avaliação continuam distintos. Não contar cada tema ou variação de cor como uma família visual nova, e nunca copiar o exemplo de nicho como se fosse conteúdo seu.

Se o seu projeto mantém uma biblioteca de prompts e modelos de carrossel (campo `operacao.repositorio_ativos` do contexto), usá-la como catálogo atual; havendo divergência com os exemplos desta skill, valem a biblioteca do projeto e as escolhas explícitas do usuário.

## Separar formato de estilo

Escolher o formato editorial pela função:

| Necessidade | Estrutura possível |
| --- | --- |
| Explicar uma tensão | Cena/problema → causa → consequência → aplicação → conclusão |
| Ensinar um procedimento | Situação → condições → passos → exemplo → verificação |
| Comparar escolhas | Critério comum → opções sob o mesmo critério → limites → decisão |
| Apresentar diagnóstico | Sinal → hipóteses → evidência necessária → teste → próximo passo |
| Defender uma ideia | Tese → mecanismo → contraponto → implicação → pergunta |
| Organizar consulta | Pergunta de entrada → mapa/ficha → exemplo → como continuar |
| Corrigir crenças frequentes | Capa → pares mito/fato (um por página) → síntese do critério |
| Trocar um hábito errado | Capa → pares erro/correção → fórmula reutilizável |
| Inspecionar item a item | Capa → blocos de checagem com "o que conferir" e "resposta boa" → como agir na falha |
| Provocar com uma opinião curta | Provocação → virada → aplicação → consequência → síntese |
| Provar com um caso | Evidência na capa → problema → intervenção → resultado → lição replicável |
| Mostrar um padrão nos números | Gráfico → destaque → padrão → implicação |
| Mudar a perspectiva por uma experiência | Gancho → contexto → virada → aprendizado → novo cenário |

São opções, não um número fixo de slides. Para cada página, registrar função, mensagem principal, tipo de evidência ou ilustração e transição. Uma capa impactante precisa de desenvolvimento à altura: **capa e última página falam da mesma promessa**, e cada página muda o entendimento ou dá o próximo passo.

**Pelo objetivo da peça:** para ser salvo, procedimento, erro/correção, inspeção ou consulta; para ser enviado, opinião curta ou reflexão que caiba numa conversa; para sustentar uma tese, crenças, caso ou números; para criar conexão, experiência. É ponto de partida, não regra: o conteúdo decide. Caso e gráfico trazem fonte, período e base da comparação; sem evidência suficiente, o exemplo vai rotulado como ilustrativo. Mito/fato e erro/correção questionam a prática, nunca ridicularizam quem a adota.

Ao combinar famílias, selecionar uma como estrutura principal e outra como recurso pontual. Solicitar uma hierarquia tipográfica e uma paleta coerentes à direção visual, respeitando a identidade da marca (`marca.json`). Os oito efeitos de capa da biblioteca não fornecem uma estrutura para as internas.

## Ritmo e componentes

Usar fotografia na capa e em parte do desenvolvimento como direção padrão desta coleção (se a identidade da marca preferir ilustração ou tipografia, ela vence). Alternar cenas, sínteses e superfícies claras/escuras conforme a densidade; prever respiro neutro quando útil. Não exigir fotografia em toda página.

Conectar duas ou três internas quando o argumento se beneficiar de continuidade espacial. Indicar quais páginas compartilham a cena e a função narrativa da continuidade; direção visual e executor especificam imagem mestra, escala e recortes. Cada página precisa fazer sentido isoladamente.

Nomear a necessidade narrativa: comparar, mostrar uma passagem, organizar consulta ou explicitar um critério. Passar essa função a `componentes-visuais-layout`, que escolhe e especifica matriz, fluxo, ficha, lista ou outro componente disponível. Esta skill não redefine anatomia, CSS, tokens ou catálogo de componentes. Concluir o argumento antes de sugerir uma ação; CTA comercial só quando fizer sentido.

## Saída

Entregar a seleção do modelo e seu ID, justificativa ligada ao conteúdo e roteiro página a página com função, mensagem, densidade e necessidade visual por página. Encaminhar texto assinado à skill do canal quando necessário, sem substituir redação ou revisão editorial. Para cenários, poses, expressões e efeitos de capa, usar [direção visual](../carrossel-direcao-visual/SKILL.md). Se houver pedido de criação/exportação, prosseguir com carrossel e conferir todas as páginas; não terminar no roteiro.

## Conecta com

| Necessidade | Skill |
| --- | --- |
| Produção, revisão e exportação do carrossel | [carrossel](../carrossel/SKILL.md) |
| Cenas, expressões e efeitos de capa por página | [carrossel-direcao-visual](../carrossel-direcao-visual/SKILL.md) |
| Matriz, fluxo, ficha ou posição de componente | [componentes-visuais-layout](../componentes-visuais-layout/SKILL.md) |
| Abertura do slide 1 | [ganchos-de-video](../ganchos-de-video/SKILL.md) (aberturas por categoria) |
