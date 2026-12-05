# carrossel-estruturas

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Design e visual**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Apoio especializado à skill carrossel para escolher entre modelos salvos e planejar a narrativa entre páginas de um carrossel.

**Quando usar.** Use quando o pedido tratar explicitamente de estrutura de carrossel, ritmo das internas ou reutilização das estruturas E01–E10, M01–M10, D01–D10 e P01–P06. Não define identidade, dimensões de canais, componentes gráficos ou exportação; não atende peça única, artigo, apresentação ou vídeo.

**Quando não usar.** —

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Use quando o pedido for a lógica da sequência (ritmo, função de cada página, modelo salvo), antes de pensar em estética.
2. Informe universo, objetivo, público e o argumento central; se já escolheu um estilo ou modelo, diga qual.
3. Receba a estrutura escolhida (E01–E10, M01–M10, D01–D10 ou P01–P06) com a justificativa e o roteiro página a página.
4. Passe o roteiro para a skill carrossel produzir; o exemplo de nicho do catálogo é ilustração, nunca conteúdo seu.

## Exemplo

**Pedido ao agente:**

> Preciso de um carrossel de 7 páginas para uma clínica de fisioterapia em Bogotá explicando por que o prontuário só vale se a próxima pessoa continuar de onde a anterior parou.

**O que você recebe:**

Estrutura sugerida E02 (arquivo vivo) adaptada: capa com a dor, síntese, contexto, mecanismo, aplicação, exemplo visual e encerramento na mesma promessa da capa; páginas 3 e 4 com cenário contínuo; função narrativa de cada página (comparar, mostrar passagem, organizar consulta) passada ao componente visual; CTA só depois de concluir o argumento.

## O que vem no repositório

```
SKILL.md
agents/
  openai.yaml
references/
  contexto-do-projeto.md
  estruturas-aprovadas.json
  interface.md
  repertorio.json
  responsabilidades.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `publico.principal` | quem compra/usa, em uma frase |
| `publico.dores` | 3 a 5 dores |
| `publico.nivel` | iniciante, intermediário, avançado |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-carrossel-estruturas
cd skill-carrossel-estruturas
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `carrossel-estruturas` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`carrossel`](https://github.com/clubmartech/skill-carrossel)
- [`carrossel-direcao-visual`](https://github.com/clubmartech/skill-carrossel-direcao-visual)
- [`componentes-visuais-layout`](https://github.com/clubmartech/skill-componentes-visuais-layout)
- [`ganchos-de-video`](https://github.com/clubmartech/skill-ganchos-de-video)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
