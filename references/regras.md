# Regras: origem, substituição e fontes

Este arquivo explica de onde veio cada regra do `SKILL.md`. Ele parafraseia *categorias* de regra do ASD-STE100 e da ABNT NBR ISO 24495-1. Ele não reproduz o texto de nenhum dos dois padrões, nem o dicionário de ~900 palavras do ASD.

## O que é o ASD-STE100

Linguagem controlada publicada em 1986, como AECMA PSC-85-16598, pelo que hoje é a ASD (AeroSpace and Defence Industries Association of Europe). Ela nasceu a pedido de companhias aéreas europeias com equipes majoritariamente não nativas em inglês. Essas equipes precisavam de documentação de manutenção impossível de ler errado, porque uma instrução mal lida num avião mata gente. O STEMG mantém o padrão. O download é gratuito desde a Issue 6 (2013). A edição atual é a Issue 9 (janeiro de 2025).

Estrutura do padrão:

- 53 regras em 9 seções, cobrindo escolha de palavra, gramática, estrutura de frase e estilo.
- Um dicionário de ~900 palavras aprovadas, com uma acepção e uma classe gramatical cada.
- Uma lista de ~1.200 palavras a evitar, com substitutos.
- Uma permissão: a organização pode definir vocabulário técnico próprio além da base.

## Por que não traduzir o STE

O STE assume propriedades do inglês. Traduzir regra a regra produz uma skill quebrada.

| Regra STE | Situação em português |
|---|---|
| Sem phrasal verb (9.3) | **Não existe.** Português não forma verbo mais preposição com sentido imprevisível a partir das partes |
| Noun cluster ≤3 ("fuel pump valve") | **Não existe.** Português não empilha substantivo. Ele empilha sintagma preposicional |
| Sem present perfect ("we have received") | **Mapeia errado.** "Tenho recebido" em português é iterativo e habitual, não perfeito. Proibir apaga uma distinção que o inglês não tem |
| "-ing" só como substantivo técnico | Regra de morfologia inglesa. O gerúndio português falha de outros jeitos |
| Sem elipse de sujeito e de artigo | **Inverte de força.** Inglês exige sujeito. Português é pro-drop, e a omissão é gramatical. O problema é maior aqui, não menor |
| ≤20 palavras (instrução) e ≤25 (descrição) | Transfere com recalibração. Texto em português expande em relação ao inglês equivalente |

## Mapa das regras

### Transferiram diretamente

- Uma instrução por frase.
- Sem ponto e vírgula (Regra 8.1). O STE bane a marca inteira e permite todas as outras, incluindo travessão.
- Preservar modalidade.
- Um assunto por parágrafo, máximo de ~6 frases.
- Lista vertical para sequência, condição ou enumeração.
- Uma palavra, um sentido.
- Verbo em vez de substantivo derivado (Regra 3.7).
- Voz ativa obrigatória em procedimento. A passiva entra só em texto descritivo, e só quando o agente da ação é genuinamente irrelevante.
- Sem adjetivo de marketing.
- Instrução crítica de segurança abre com o comando ou a condição. Ela nunca fica enterrada no meio da frase.

### Substituídas

Mesma classe de problema, mecânica diferente.

- Ban de phrasal verb → **ban de verbo-suporte vazio** (fazer, realizar, efetuar, proceder a, promover ou dar + substantivo). É o análogo funcional: o sentido não está no verbo. Soma-se o **anglicismo meio-conjugado** (deployar, startar, commitar), que traz o pior dos dois idiomas.
- Ban de present perfect → **ban de gerundismo** ("vou estar validando") e **corte do futuro do pretérito de cortesia** ("seria interessante").
- Ban de "-ing" como verbo → **ban de gerúndio conector** ("o job falhou, disparando o alerta"), que apaga ordem e causalidade.
- Noun cluster ≤3 → **cadeia preposicional ≤2 níveis**. O problema é o mesmo: modificador empilhado cria pontos de anexação ambíguos. A construção que empilha é outra.

### Recalibradas

- Tamanho de frase: 20/25 → **22/28**.

### Novas, específicas do português

- **Sujeito explícito**, por causa do pro-drop.
- **Sem passiva sintética nem sujeito indeterminado com `-se`** ("aplica-se", "deve-se", "recomenda-se"). O inglês tem a passiva analítica. O português tem duas construções extras, e elas escondem o ator ainda melhor.
- **Ordem sujeito-verbo-objeto fixa.** O português permite inversão, e inversão somada a pro-drop torna o parse ambíguo.
- **Sem mesóclise.** Sem ênclise pronominal em instrução.
- **Relativo `que` colado ao antecedente.** Quando a concordância de gênero ou de número já resolve a anexação, use a concordância como desambiguador. Esse recurso o inglês não tem. Quando ela não resolve, quebre a frase.
- **Anti-burocratês**, com lista fixa. O português formal carrega um registro sem equivalente direto no inglês técnico.
- **Anglicismo técnico.** Mantenha o termo inteiro quando ele é o identificador que aparece na ferramenta, ou traduza sempre igual. Nunca meio-conjugue.

## Sobre a ABNT NBR ISO 24495-1:2024

Norma brasileira de Linguagem Simples, tradução da ISO 24495-1:2023. A ABNT/CEE-239 (Comissão de Estudo Especial de Tradução, Interpretação e Tecnologias Relacionadas) a desenvolveu, e a publicação saiu em julho de 2024.

Quatro princípios:

1. **Relevante.** O leitor recebe o que precisa.
2. **Localizável.** O leitor encontra o que precisa.
3. **Compreensível.** O leitor entende na primeira leitura.
4. **Utilizável.** O leitor consegue usar a informação para agir.

Por que a norma não serve de base de regras para esta skill:

1. **Ela é orientada a desfecho, não a mecânica.** Os princípios descrevem o que o leitor deve conseguir fazer, não o que o texto pode ou não conter. Não há limite numérico de frase nem construção gramatical proibida.
2. **Ela é agnóstica de idioma por desenho.** A orientação sobre escolha de palavra fica em alto nível justamente para servir a qualquer língua. Isso é o oposto do que uma skill de português precisa.
3. **O ciclo de validação dela é teste com leitores reais.** Esse teste não existe quando o leitor é um agente parseando uma string.
4. **O modelo de leitor é outro.** A norma mira o cidadão lendo um documento oficial. Esta skill mira quem lê sem poder perguntar: agente, pipeline, plantonista às 3h da manhã.
5. **Redistribuição.** Mesmo gratuita para obter, a norma não é livre para copiar. Vale citar, não colar.

## Por que reaproveitar o STE para saída de agente

O STE foi desenhado para um leitor que não pode fazer pergunta de acompanhamento. Esse leitor é um técnico no pátio, com o manual na mão e nenhum autor para ligar. Um agente está na mesma posição quando parseia a saída de outro agente, uma descrição de tool ou uma system message. Não há canal de retorno para resolver "essa frase na passiva quer dizer que quem chama faz X, ou que quem é chamado faz X?".

## Fontes

- [ASD-STE100, site oficial](https://www.asd-ste100.org/) e [About STE](https://www.asd-ste100.org/about_STE.html)
- [ASD Europe, Simplified Technical English](https://www.asd-europe.org/standards-specifications/simplified-technical-english/)
- [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill), skill original em inglês, MIT
- [ISO 24495-1:2023, Plain language, Part 1](https://www.iso.org/standard/78907.html)
- [International Plain Language Federation, ISO Standard](https://www.iplfederation.org/iso-standard/)
- [ABCPública, o Brasil agora tem ABNT de Linguagem Simples](https://abcpublica.org.br/com-apoio-da-abcpublica-o-brasil-agora-tem-abnt-de-linguagem-simples/)
- [ABNT NBR ISO 24495-1 no catálogo Target](https://www.normas.com.br/visualizar/abnt-nbr-nm/13932/abnt-nbriso24495-1-linguagem-simples-parte-1-principios-e-diretrizes-norteadores)
- [Manual de Linguagem Simples, gov.br](https://www.gov.br/servicoscompartilhados/pt-br/acesso-a-informacao/acoes-e-programas/governanca/arquivos_figuras/linguagem_simples_roedel.pdf)
