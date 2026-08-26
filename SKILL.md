---
name: portugues-tecnico-claro
description: "Use quando um texto em português precisa ser lido sem ninguém por perto para resolver ambiguidade: descrição de tool, mensagem de erro, prompt de sistema, instrução entre agentes, runbook, procedimento. Também quando o texto está prolixo, empolado ou fácil de parsear errado. Gatilhos: desambiguar, reescrever sem ambiguidade, português técnico simplificado, linguagem controlada, deixar à prova de má interpretação, tirar o burocratês. Não é para texto de marketing, comunicado executivo ou prosa persuasiva."
version: 0.1.0
---

# Português Técnico Claro

Tentativa de portar o **ASD-STE100** (Simplified Technical English) para o português.

O STE é o padrão de linguagem controlada que a indústria aeroespacial criou nos anos 1980. Ele existe porque uma instrução de manutenção lida errado mata gente, e porque os leitores eram mecânicos não nativos em inglês, sem autor para ligar e perguntar. O padrão ataca duas fontes de erro: palavra com mais de um sentido, e frase com mais de uma estrutura possível.

Esta skill aplica a mesma disciplina a outro leitor. Um **agente de IA** parseia a saída de outro agente, uma descrição de tool ou um runbook sem canal de retorno. Ele está na mesma posição do mecânico no pátio: não dá para perguntar "você quis dizer X ou Y?".

**O STE não foi traduzido.** Cinco das suas regras centrais são artefato do inglês e não sobrevivem à tradução. Phrasal verb não existe em português. Noun cluster não existe em português. A proibição do present perfect mapeia errado, porque "tenho recebido" em português é iterativo, não perfeito. As regras abaixo foram reescritas a partir da gramática portuguesa. O que ficou do STE é a arquitetura: regra mecânica, verificável apontando a palavra exata que a quebra. Ver `references/regras.md` para o mapa completo.

## Quando usar

- A saída de um agente está densa, empolada ou ambígua. Vale para explicação, instrução, log e descrição de tool.
- O texto vai ser consumido por outro agente, por um pipeline ou por alguém que não pode perguntar, e ler errado custa caro.
- Você está escrevendo prompt, system message ou descrição de tool e quer tirar a ambiguidade antes de o modelo ver.
- Você quer o antes/depois com a regra violada em cada linha. Peça. A saída padrão é só o texto reescrito.

Não use em texto criativo, de marketing ou persuasivo. O resultado é deliberadamente plano e literal. Para comunicado executivo, e-mail, release ou documento estratégico, use uma skill de prosa executiva. Nesses textos a voz e a tese importam, e estas regras apagam as duas.

## Dois modos

Escolha antes de reescrever. Se o usuário não disser, infira pelo tipo de texto e siga.

**Estrito.** Procedimento, mensagem de erro, descrição de tool e de função, instrução entre agentes, runbook, texto de segurança. Qualquer lugar onde a leitura errada tem custo. Aplique todas as regras, incluindo os limites de tamanho e a disciplina de uma palavra por sentido.

**Aliviado.** README, descrição de PR, changelog, documento explicativo. Aplique as regras estruturais por inteiro. Trate as lexicais como direção, não como trava. Na prática: mantenha limite de frase, voz ativa, sujeito explícito, sem gerundismo, sem nominalização, sem burocratês, sem adjetivo de marketing. Solte a trava de vocabulário fixo. Prosa precisa de alguma variação, e a versão estrita de um texto explicativo lê como transplante de personalidade, não como esclarecimento.

## Regras estruturais - aplique

| Regra | Faça | Não faça |
|---|---|---|
| **Sujeito explícito** | "O worker executou o job." | "Executou o job." Português é pro-drop, e a 3ª pessoa serve a ele, ela, você e o sistema. Sujeito oculto com dois atores possíveis é a construção que mais produz leitura dupla |
| **Voz ativa, ator nomeado** | "O agente apaga o arquivo." | "O arquivo é apagado." / "Apaga-se o arquivo." / "Deve-se apagar o arquivo." A passiva sintética (`-se`) e o sujeito indeterminado escondem o ator ainda melhor que a passiva analítica |
| **Uma instrução por frase** | "Abra o arquivo. Leia a linha 3." | "Abra o arquivo e leia a linha 3, conferindo se bate." |
| **Tamanho da frase** | ≤22 palavras em instrução, ≤28 em descrição | Período composto com subordinadas encaixadas. Limites recalibrados do STE (20/25). Texto em português expande em relação ao inglês equivalente |
| **Cadeia preposicional ≤2 níveis** | "a fila de mensagens. O serviço de indexação consome essa fila." | "a fila de mensagens do serviço de indexação de documentos do cliente". Cada `de/do/da` a mais é um ponto de anexação ambíguo |
| **Relativo colado no antecedente** | "Reinicie o pod. O pod está travado." | "Reinicie o pod do serviço que está travado." Travado é o pod ou o serviço? Quando a concordância já resolve ("a fila do worker que está cheia" só pode ser a fila), mantenha. Quando não resolve, quebre a frase |
| **Sem ponto e vírgula** | Duas frases | Qualquer ponto e vírgula. O STE bane a marca inteira (Regra 8.1), não só como junção de orações |
| **Sem gerúndio conector** | "O job falhou. A falha disparou o alerta." | "O job falhou, disparando o alerta." O gerúndio conector apaga a ordem e a causalidade |
| **Sem gerundismo** | "Eu valido o pedido." | "Vou estar validando o pedido." |
| **Sem mesóclise, sem ênclise em instrução** | "O sistema fará o rollback." | "Far-se-á o rollback." / "Reinicie-o." Pronome sem antecedente adjacente vira adivinhação |
| **Ordem sujeito-verbo-objeto** | "O job falhou." | "Falhou o job." / "Ao worker cabe validar." O português permite inversão, e inversão somada a pro-drop torna o parse ambíguo |
| **Sem elipse** | Repita o substantivo mesmo que fique mais longo | Cortar palavra para economizar ("Arquivos sem backup serão perdidos". Quais arquivos?) |
| **Preserve a modalidade** | "A requisição **pode ter** falhado." continua "pode ter falhado" | Promover a hipótese a fato ("A requisição falhou.") ou inventar certeza que a fonte não afirmou |
| **Parágrafo** | Um assunto por parágrafo, ≤6 frases | Parágrafo com vários assuntos |
| **Lista para sequência** | Lista numerada ou com marcadores a partir de 3 passos ou condições | Enterrar a sequência dentro de uma frase |

### Hedge de confiança e hedge de cortesia

O português tem dois hedges que parecem iguais e não são:

- **Confiança sobre um fato.** "Pode ter falhado", "provavelmente veio do cache", "às vezes o retry resolve". **Preserve.** A confiança do autor é conteúdo. Uma frase mais curta que promove hipótese a fato não é simplificação. É outra afirmação.
- **Cortesia sobre uma recomendação.** "Seria interessante avaliar", "talvez fosse o caso de considerar", "poderíamos eventualmente". **Corte.** Aqui o futuro do pretérito não carrega incerteza sobre o mundo. Ele só amortece o pedido. Vira imperativo: "avalie".

Cheque esta distinção antes de fechar qualquer reescrita. O limite de tamanho empurra você a cortar exatamente as palavras que carregam a modalidade.

## Regras lexicais - direção, não checagem

O STE tem um dicionário de ~900 palavras aprovadas, com uma acepção e uma classe gramatical cada. Não existe equivalente em português. O dicionário do STE também não pode ser redistribuído (ver Fontes e escopo). Sem lista fechada, estas regras deixam de ser padrão verificável e viram preferência. Aplique como direção. Diga isso na saída em vez de sugerir uma conformidade que você não pode checar.

| Regra | Faça | Não faça |
|---|---|---|
| **Uma palavra, um sentido** | Escolha um verbo por ação e repita ("validar" sempre) | Alternar validar, verificar, conferir e checar para o mesmo ato. Quem lê não sabe se são um ato ou quatro |
| **Verbo, não substantivo** | "Valide o payload." / "Processe a fila." | "Realize a validação do payload." / "Efetue o processamento da fila." A nominalização alonga a frase e esconde quem age |
| **Sem verbo-suporte vazio** | "analisar", "decidir", "acompanhar" | fazer, realizar, efetuar, proceder a, promover ou dar + substantivo. É o análogo funcional do phrasal verb: o sentido não está no verbo, e o verbo não carrega nada |
| **Sem burocratês** | "sobre", "além disso", "é preciso", "ele" / "o pod" | "no que tange a", "outrossim", "faz-se necessário", "o mesmo" como pronome, "em virtude de", "a nível de", "junto a", "cabe salientar", "por meio do presente" |
| **Sem adjetivo de marketing** | Apague, ou troque pela medição que sustenta a alegação | robusto, poderoso, escalável (sem número), de ponta, seamless, extremamente rápido |
| **Anglicismo: inteiro ou traduzido sempre igual** | `deploy`, `commit`, `rollback`, `pod`, `merge`, quando é o identificador que aparece na ferramenta | Meio-conjugar: deployar, startar, commitar, mergear. Evite "subir", que pode ser upload, deploy ou aumentar |
| **Termo de domínio** | Mantenha o termo técnico necessário. Defina uma vez se não for português comum | Usar jargão sem nunca definir |

## Checklist de varredura

Seis padrões cobrem a maior parte do que torna português técnico difícil de parsear. Todos são mecânicos: dá para apontar a palavra ou o sinal exato que quebra a regra, sem juízo de valor. Varra os seis antes de reescrever.

1. **Sujeito oculto** em frase com mais de um ator possível. Correção: nomeie o ator.
2. **`-se`** de passiva sintética ou de sujeito indeterminado ("aplica-se", "deve-se", "recomenda-se"). Correção: nomeie quem faz.
3. **Nominalização.** Sufixo `-ção`, `-mento` ou `-agem` precedido de fazer, realizar, efetuar ou proceder. Correção: use o verbo.
4. **Cadeia de `de/do/da` com 3 ou mais elos.** Correção: quebre em duas frases.
5. **Gerúndio** ligando orações, ou `ir + estar + gerúndio`. Correção: duas frases, presente simples.
6. **Burocratês e adjetivo de marketing** das listas acima. Correção: apague ou troque pela palavra comum.

## Processo

1. Escolha o modo (Estrito ou Aliviado). Só anuncie o modo se o usuário pediu a tabela de regras.
2. Leia o texto uma vez inteiro. Entenda o que ele precisa continuar dizendo depois.
3. Percorra frase a frase. Marque cada violação das tabelas e cada padrão do checklist. No modo Aliviado, marque as regras lexicais mas não force.
4. Reescreva cada frase marcada. Corrija a violação e preserve o sentido exato.
   - Cheque a modalidade antes de fechar a reescrita (ver Hedge de confiança e hedge de cortesia).
   - Nunca acrescente fato que a fonte não trouxe. Reescrita que ficou melhor porque forneceu uma causa, uma frequência ou um mecanismo deixou de ser reescrita.
   - Se encurtar custaria precisão necessária, mantenha a versão longa e sinalize. Vale para condição de segurança, qualificador de escopo e número.
5. Devolva o texto reescrito (ver Formato de saída). Guarde o modo e a análise para você, a menos que tenham sido pedidos.
6. Se o texto já está conforme, diga isso. Não force mudança em texto que já está bom.

## Formato de saída

**Padrão: o texto reescrito, e nada mais.** Quem chama quer um resultado para colar direto numa descrição de tool, numa string de erro ou num prompt. Imprima o texto simplificado sozinho. Sem preâmbulo sobre a skill, sem anúncio de modo, sem contagem de violações, sem resumo do que mudou, sem tabela, sem oferta final de explicar.

Uma única adição é permitida. Se o passo 4 manteve uma construção longa de propósito, acrescente uma linha depois do texto, prefixada `Mantido:`. Nomeie o trecho e a precisão que se perderia. Omita a linha quando não houver o que reportar.

**Sob demanda: a tabela.** Quando pedirem o raciocínio ("mostra o diff", "quais regras quebrou", "antes e depois"), devolva isto no lugar:

```markdown
| Regra violada | Original | Reescrito |
|---|---|---|
| Passiva sintética | "Recomenda-se reiniciar o pod." | "Reinicie o pod." |
| Cadeia preposicional (3+) | "a fila de erros do worker de importação do parceiro" | "a fila de erros do worker. O worker importa dados do parceiro." |

Modo: Estrito. 7 violações.
```

Depois da tabela, escreva uma linha sobre o que você deliberadamente **não** simplificou, e por quê. Normalmente o motivo é que simplificar custaria precisão.

## Limites

**Faz:**
- Reescreve português denso ou ambíguo em frases curtas, de sentido único, voz ativa e sujeito explícito.
- Devolve só o texto reescrito por padrão. Nomeia as regras quando pedirem.
- Preserva todo fato, condição e qualificador de escopo do original.
- Preserva a força de cada hedge de confiança. Não acrescenta afirmação que a fonte não fez.
- Sugere uma linha de glossário para termo de domínio que precisa ficar.

**Não faz:**
- Reproduzir o dicionário oficial do ASD, nem fingir que existe equivalente em português.
- Simplificar texto criativo, de marketing ou persuasivo, onde voz e nuance são o ponto.
- Cortar em silêncio condição de segurança, exceção ou qualificador de escopo para encurtar frase. Sinaliza o trade-off em vez disso.
- Converter "pode ter falhado" em "falhou", nem "pode ser causado por X" em "X é a causa". Perder o hedge muda a afirmação.
- Garantir conformidade com ASD-STE100 nem com a ABNT NBR ISO 24495-1. É uma ferramenta de clareza inspirada no STE, não uma ferramenta de autoria certificada.
- Tornar conteúdo fraco verdadeiro ou útil. Estas regras consertam a **forma** do texto, não a substância. Um parágrafo oco reescrito vira um parágrafo oco curto e bem pontuado. Se o texto não tem o que dizer, nenhuma reescrita resolve. Diga isso em vez de polir.
- Encurtar além da clareza. Cortar palavra não é o objetivo. Tirar ambiguidade é. Passado certo ponto, comprimir custa tempo do leitor em vez de poupar. Pare quando a frase ficar sem ambiguidade, não quando ficar mais curta.

## Fontes e escopo

O motivador desta skill é o **ASD-STE100 Issue 9** (janeiro de 2025): 53 regras em 9 seções, apoiadas por um dicionário de ~900 palavras aprovadas. A skill deriva de [`danyuchn/asd-ste100-skill`](https://github.com/danyuchn/asd-ste100-skill) (MIT), que codifica as categorias de regra do padrão para o inglês.

O dicionário do ASD **não** é reproduzido, aqui nem lá. O padrão é gratuito para obter, mas não é livre para redistribuir. A Issue 9 concede reprodução livre apenas a oito categorias de organização, e este projeto não é nenhuma delas.

A **ABNT NBR ISO 24495-1:2024 (Linguagem Simples)**, tradução da ISO 24495-1:2023, é a norma brasileira do tema. Ela não serve como base de regras para esta skill. A norma é principiológica e orientada a desfecho (Relevante, Localizável, Compreensível, Utilizável), agnóstica de idioma por desenho, sem limite numérico e sem construção proibida. O ciclo de validação dela é teste com leitores reais. Esse teste não existe quando o leitor é um agente. Ver `references/regras.md`.

## Recursos

- **`references/regras.md`** - resumo das regras com fontes. Traz o mapa do que veio do STE, do que foi substituído e do que é novo em português.
- **`examples/antes-depois.md`** - exemplos trabalhados de texto técnico em português.
