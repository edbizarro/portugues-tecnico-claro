# Antes e depois

Exemplos trabalhados. Cada bloco nomeia a regra e mostra por que o original podia ser lido de mais de um jeito.

---

## 1. Sujeito oculto (pro-drop)

**Antes**
> Recebeu o payload e validou o schema. Se falhar, envia para a DLQ.

Quem recebeu? Quem valida? Em "se falhar", falha o payload, o schema ou a validação? "Envia" tem sujeito diferente de "recebeu"?

**Depois**
> O consumer recebe o payload. O consumer valida o schema do payload. Se a validação do schema falhar, o consumer envia o payload para a DLQ.

Regras: sujeito explícito, uma instrução por frase, sem elipse.

---

## 2. Passiva sintética e sujeito indeterminado

**Antes**
> Recomenda-se que seja feita a validação dos certificados antes do deploy, e caso sejam encontradas inconsistências, deve-se abrir um chamado.

Ninguém é nomeado em nenhuma das três ações. Quem valida, quem encontra, quem abre.

**Depois**
> Valide os certificados antes do deploy. Se você encontrar inconsistência, abra um chamado.

Regras: voz ativa com ator nomeado, verbo em vez de nominalização ("seja feita a validação" → "valide"), sem `-se` indeterminado.

---

## 3. Cadeia preposicional (o "noun cluster" do português)

**Antes**
> Monitore a taxa de erro do consumidor da fila de reprocessamento do pipeline de ingestão.

Cinco elos. A taxa de erro é do consumidor ou da fila? A fila de reprocessamento é do pipeline ou do consumidor?

**Depois**
> O pipeline de ingestão tem uma fila de reprocessamento. Monitore a taxa de erro do consumidor dessa fila.

Regras: cadeia preposicional ≤2 níveis.

---

## 4. Relativo sem antecedente claro

**Antes**
> Reinicie o pod do serviço que está travado.

Travado é o pod ou o serviço?

**Depois (se o pod é que trava)**
> Identifique o pod travado. Reinicie esse pod.

**Depois (quando a concordância já resolve, mantenha)**
> Esvazie a fila do worker que está cheia.

"Cheia" só pode concordar com "fila". Nesse caso a frase já é inequívoca e não precisa ser quebrada.

Regras: relativo colado no antecedente, concordância de gênero como desambiguador.

---

## 5. Gerúndio conector e gerundismo

**Antes**
> O job vai estar processando os lotes pendentes, gerando os relatórios e notificando os assinantes.

Sequência ou simultâneo? Quem gera os relatórios, o job ou o processamento?

**Depois**
> O job processa os lotes pendentes. Depois, o job gera os relatórios. Por último, o job notifica os assinantes.

Regras: sem gerundismo, sem gerúndio conector, sujeito explícito, uma instrução por frase.

---

## 6. Nominalização e verbo-suporte

**Antes**
> A equipe deverá proceder à realização da análise dos logs e efetuar a validação da hipótese levantada, promovendo, na sequência, o encaminhamento do relatório.

**Depois**
> A equipe analisa os logs. A equipe valida a hipótese. A equipe envia o relatório.

Regras: verbo em vez de substantivo, sem verbo-suporte vazio, sem burocratês, uma instrução por frase.

---

## 7. Preservar o hedge de confiança, cortar o de cortesia

**Antes**
> Seria interessante avaliarmos o cache, já que a lentidão pode ter vindo de uma invalidação em massa.

**Depois**
> Avalie o cache. A lentidão **pode ter vindo** de uma invalidação em massa.

"Seria interessante avaliarmos" é cortesia sobre uma recomendação. Vira imperativo. "Pode ter vindo" é confiança sobre um fato. Fica intacto.

**Errado seria:**
> ~~Avalie o cache. A lentidão veio de uma invalidação em massa.~~

Isso não é simplificação. É outra afirmação.

---

## 8. Descrição de tool (modo Estrito)

**Antes**
> Essa tool tenta sincronizar o estado entre os vários backends que tiverem sido configurados e, se for detectado algum conflito, ele pode ser resolvido automaticamente dependendo da estratégia que estiver setada, ou então o conflito é exposto para revisão manual.

**Depois**
> A tool sincroniza o estado entre os backends configurados. Se a tool encontrar um conflito, ela consulta a estratégia atual. Se a estratégia permitir resolução automática, a tool resolve o conflito. Se não permitir, a tool reporta o conflito para revisão manual.

Regras: sujeito explícito, voz ativa, uma instrução por frase, limite de tamanho, sem passiva sintética.

---

## 9. Mensagem de erro (modo Estrito)

**Antes**
> Pode ter ocorrido um erro no processamento da sua requisição em virtude de uma possível divergência no formato de dados esperado, o que poderia estar sendo causado por uma versão desatualizada do cliente.

**Depois**
> A requisição falhou. O formato dos dados não corresponde ao esperado pelo servidor. Verifique a versão do seu cliente. Cliente desatualizado é a causa mais comum.

`Mantido:` nada. O original empilhava três hedges ("pode ter ocorrido", "possível", "poderia estar sendo causado") sobre um fato que o servidor conhece com certeza (a requisição falhou) e uma hipótese que ele não confirma (a versão do cliente). A reescrita afirma o fato e mantém a hipótese como hipótese, agora explícita: "causa mais comum".

Regras: sem hedge empilhado, sem burocratês ("em virtude de"), sem gerundismo ("poderia estar sendo causado"), voz ativa.

---

## 10. Runbook (modo Estrito)

**Antes**
> Em caso de alerta de lag, deve-se primeiro checar o dashboard e, constatando-se que o lag é crescente, escalar os consumers, lembrando que o mesmo não deve ultrapassar 12 réplicas sem aprovação.

**Depois**
> Quando o alerta de lag disparar:

> 1. Abra o dashboard de lag.
> 2. Verifique se o lag está crescendo.
> 3. Se o lag estiver crescendo, escale os consumers.
> 4. Não passe de 12 réplicas sem aprovação.

Regras: lista para sequência, sem `-se` indeterminado, sem gerúndio conector, sem mesóclise, "o mesmo" como pronome eliminado, uma instrução por frase.

---

## 11. Texto que já está conforme

**Antes**
> O worker lê a mensagem da fila. Se o payload for inválido, o worker descarta a mensagem e registra o motivo no log.

Duas frases, sujeito explícito, voz ativa, dentro do limite. A segunda tem duas ações, mas elas são uma unidade atômica (descartar + registrar sempre acontecem juntas) e separá-las sugeriria que podem ocorrer isoladamente.

**Depois**
> Sem mudança.

Não force reescrita em texto conforme.

---

## 12. Modo Aliviado (README)

**Antes**
> Este pacote provê uma solução robusta e escalável para o gerenciamento de credenciais, sendo utilizado atualmente por diversos times, e tendo sido projetado com foco em extensibilidade.

**Depois**
> Este pacote gerencia credenciais. Sete times usam ele hoje. A arquitetura de plugins permite adicionar novos backends sem alterar o núcleo.

Regras: sem adjetivo de marketing ("robusta", "escalável" sem número), sem nominalização ("o gerenciamento de" → "gerencia"), sem gerúndio conector, sem passiva.

No modo Aliviado a estrutura é cobrada por inteiro, mas a variação de vocabulário fica livre.

`Mantido:` "sete times" só entra se o número for real. Não invente a medição que substitui o adjetivo. Se você não tem o número, apague o adjetivo e não coloque nada no lugar.
