# Português Técnico Claro

Tentativa de portar o [**ASD-STE100**](https://www.asd-ste100.org/) (Simplified Technical English) para o português.

O STE é o padrão de linguagem controlada da indústria aeroespacial. Ele nasceu nos anos 1980 porque uma instrução de manutenção lida errado mata gente. Os leitores eram mecânicos não nativos em inglês, sem autor para ligar e perguntar. A solução foi mecânica: um sentido por palavra, voz ativa, uma instrução por frase, frase curta, nenhuma palavra omitida.

Esta skill aplica a mesma disciplina a outro leitor. Um **agente de IA** parseia a saída de outro agente, uma descrição de tool ou um runbook sem canal de retorno. Ele está na mesma posição do mecânico no pátio: não dá para perguntar "você quis dizer X ou Y?".

Roda em Claude Code, Codex, OpenCode e qualquer harness que leia skills em markdown.

## Isto não é o STE traduzido

Cinco regras centrais do STE são artefato do inglês. Traduzir uma a uma produz uma skill quebrada:

| Regra STE | Em português |
|---|---|
| Sem phrasal verb | **Não existe.** Português não forma phrasal verb |
| Noun cluster ≤3 (*fuel pump valve*) | **Não existe.** Português empilha preposição, não substantivo |
| Sem present perfect (*have received*) | **Mapeia errado.** "Tenho recebido" é iterativo, não perfeito |
| "-ing" só como substantivo técnico | **Morfologia inglesa.** O gerúndio português falha de outro jeito |
| Sem elipse de sujeito | **Inverte de força.** Português é pro-drop, a omissão é gramatical, e o problema é maior |

As regras aqui foram reescritas a partir da gramática portuguesa. O que ficou do STE é a arquitetura: regra mecânica, verificável apontando a palavra exata que a quebra.

**Regras substituídas**, que resolvem o mesmo problema com outra mecânica:

- Phrasal verb → **verbo-suporte vazio** ("realizar a validação") e **anglicismo meio-conjugado** ("deployar")
- Present perfect → **gerundismo** ("vou estar validando") e **futuro do pretérito de cortesia** ("seria interessante")
- Noun cluster ≤3 → **cadeia preposicional ≤2 níveis**
- ≤20 / ≤25 palavras → **≤22 / ≤28**, porque o português expande em relação ao inglês

**Regras novas**, sem paralelo no STE:

- **Sujeito explícito**, contra o pro-drop
- **Sem passiva sintética** (`aplica-se`, `deve-se`, `recomenda-se`)
- **Ordem sujeito-verbo-objeto fixa**, porque o português permite inversão
- **Sem mesóclise**, sem ênclise em instrução
- **Relativo colado no antecedente**, usando a concordância de gênero como desambiguador
- **Anti-burocratês**, com lista fixa
- **Anglicismo técnico**: mantém `deploy`, nunca `deployar`

Mapa completo em [`references/regras.md`](references/regras.md).

## Antes e depois

| Antes | Depois |
|---|---|
| "Recomenda-se que seja feita a validação dos certificados antes do deploy, e caso sejam encontradas inconsistências, deve-se abrir um chamado." | "Valide os certificados antes do deploy. Se você encontrar inconsistência, abra um chamado." |
| "Monitore a taxa de erro do consumidor da fila de reprocessamento do pipeline de ingestão." | "O pipeline de ingestão tem uma fila de reprocessamento. Monitore a taxa de erro do consumidor dessa fila." |
| "Recebeu o payload e validou o schema. Se falhar, envia para a DLQ." | "O consumer recebe o payload. O consumer valida o schema. Se a validação falhar, o consumer envia o payload para a DLQ." |

Mais em [`examples/antes-depois.md`](examples/antes-depois.md).

## O que ela faz

1. **Escolhe um modo.** Estrito para procedimento, mensagem de erro, descrição de tool, instrução entre agentes e runbook. Aliviado para README, descrição de PR e texto explicativo, que mantém a disciplina de frase mas solta o vocabulário.
2. **Varre seis padrões mecânicos:** sujeito oculto, `-se` indeterminado, nominalização, cadeia de `de/do/da` com 3 ou mais elos, gerúndio, burocratês e adjetivo de marketing.
3. **Reescreve** sem descartar nenhum fato, condição ou qualificador de escopo. Se encurtar custaria precisão, mantém a versão longa e sinaliza.
4. **Devolve só o texto reescrito.** Sem preâmbulo, sem anúncio de modo, sem resumo do que mudou. Peça "mostra o diff" e ela devolve a tabela com a regra de cada linha.

### Hedge de confiança e hedge de cortesia

O português mistura os dois no mesmo futuro do pretérito, e o limite de tamanho empurra você a cortar justamente as palavras que carregam modalidade.

"Pode ter falhado" carrega a confiança do autor sobre um fato. **Preserva.** "Seria interessante avaliarmos" só amortece um pedido. **Corta**, vira "avalie". Uma frase mais curta que promove hipótese a fato não é simplificação. É outra afirmação.

## O que ela não faz

- **Não** garante conformidade com ASD-STE100 nem com a ABNT NBR ISO 24495-1.
- **Não** reproduz o dicionário de ~900 palavras do ASD. O padrão é gratuito para obter, mas não é livre para redistribuir. Também não existe equivalente em português. A skill aplica o *princípio* (palavra mais comum disponível, usada sempre igual) em vez de checar lista fechada.
- **Não** serve para marketing, comunicado executivo ou prosa persuasiva. O resultado é deliberadamente plano e literal.
- **Não** torna conteúdo fraco verdadeiro. Consertar a forma de um parágrafo oco produz um parágrafo oco curto e bem pontuado.

## E a ABNT?

A [**ABNT NBR ISO 24495-1:2024**](https://www.normas.com.br/visualizar/abnt-nbr-nm/13932/abnt-nbriso24495-1-linguagem-simples-parte-1-principios-e-diretrizes-norteadores) (Linguagem Simples) é a norma brasileira sobre o tema, tradução da ISO 24495-1:2023. É a referência que aparece primeiro quando se procura um padrão de clareza em português, então vale registrar por que ela não é a base deste repositório.

Quatro motivos:

1. **É orientada a desfecho, não a mecânica.** Os quatro princípios (Relevante, Localizável, Compreensível, Utilizável) descrevem o que o leitor deve conseguir fazer, não o que o texto pode conter. Sem limite numérico, sem construção proibida.
2. **É agnóstica de idioma por desenho.** Isso é o oposto do que uma skill de português precisa.
3. **O ciclo de validação dela é teste com leitores reais.** Esse teste não existe quando o leitor é um agente.
4. **O modelo de leitor é outro.** A norma mira o cidadão lendo um documento oficial. Esta skill mira quem lê sem poder perguntar: agente, pipeline, plantonista às 3h.

## Instalação

### Por `git clone`

```bash
# Claude Code
git clone https://github.com/luccamendonca/portugues-tecnico-claro.git \
  ~/.claude/skills/portugues-tecnico-claro

# Codex / OpenCode
git clone https://github.com/luccamendonca/portugues-tecnico-claro.git \
  ~/.agents/skills/portugues-tecnico-claro
```

Nenhuma configuração adicional. O harness lê o `SKILL.md` e aciona a skill pelos gatilhos do frontmatter.

### Como plugin do Claude Code

O Claude Code também instala este repositório como plugin. Você ganha uma versão declarada e o comando `claude plugin update portugues-tecnico-claro`.

```bash
claude plugin marketplace add luccamendonca/portugues-tecnico-claro
claude plugin install portugues-tecnico-claro@portugues-tecnico-claro
```

Escolha um caminho por vez. Se você já clonou este repositório para `~/.claude/skills/`, o plugin instalado tem precedência, e o Claude Code avisa que a cópia clonada não carregou.

O suporte a plugin é aditivo e vive inteiro em `.claude-plugin/`. O `SKILL.md` continua na raiz. O `plugin.json` declara `"skills": ["./"]` e torna essa escolha explícita. Nenhum arquivo existente muda de lugar, e o `git clone` acima continua valendo para os outros harnesses.

## Uso

```
Reescreve essa descrição de tool pra um agente não conseguir interpretar errado.
Tira a ambiguidade desse runbook.
Passa esse texto no português técnico claro e mostra o diff.
```

## Créditos e licença

Esta skill deriva de [`danyuchn/asd-ste100-skill`](https://github.com/danyuchn/asd-ste100-skill) (MIT). De lá vieram a arquitetura (dois modos, separação estrutural e lexical, checklist de varredura, formato de saída, limites) e o enquadramento de STE para saída de agente. As regras de português foram escritas do zero.

MIT. Ver [`LICENSE`](LICENSE).
