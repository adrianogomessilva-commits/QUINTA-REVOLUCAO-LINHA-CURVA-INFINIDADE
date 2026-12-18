# Caderno Técnico Experimental 029 — Distinguibilidade probabilística e amostras finitas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** formalização matemática baseada em resultados estabelecidos de probabilidade e teoria estatística; sem simulação ou validação empírica nesta atualização.

## 1. Continuidade com o Caderno 028

O Caderno 028 tratou de observações determinísticas: cada estado produz um resultado definido. Em instrumentos reais, porém, ruído, variabilidade e amostragem fazem com que um mesmo estado possa produzir resultados diferentes. É necessário, então, substituir a pergunta “os resultados são iguais?” por “quão diferentes são as distribuições de resultados?”.

Este caderno formaliza a distinção probabilística entre dois estados ou hipóteses, a limitação de amostras finitas e o efeito de transformar ou agregar observações. Ele não cria nem altera fórmula numerada; as Fórmulas 001–122 permanecem preservadas.

## 2. Modelo probabilístico

Considere dois estados candidatos (x_0) e (x_1). Um protocolo de observação (sigma) associa a cada estado uma distribuição de resultados:

\[
P_0=P_\sigma(\cdot\mid x_0),\qquad
P_1=P_\sigma(\cdot\mid x_1).
\]

- (P_0): distribuição dos resultados quando o estado é (x_0).
- (P_1): distribuição dos resultados quando o estado é (x_1).
- O símbolo (\cdot) representa o evento ou conjunto de resultados ao qual a distribuição se refere.

Se (P_0=P_1), o protocolo produz a mesma distribuição sob os dois estados. Nenhum procedimento que utilize apenas os resultados desse protocolo consegue distingui-los melhor do que as probabilidades prévias permitem. Isso é equivalência observacional probabilística dentro do protocolo, não identidade física dos estados.

Se (P_0\ne P_1), existe alguma diferença distributiva. Isso não significa que uma amostra finita permitirá identificar corretamente qual estado ocorreu.

## 3. Distância de variação total

Para duas distribuições de probabilidade (P_0) e (P_1) definidas no mesmo espaço mensurável, a distância de variação total é:

\[
\operatorname{TV}(P_0,P_1)
=\sup_{A}|P_0(A)-P_1(A)|.
\]

O supremo é tomado sobre todos os eventos mensuráveis (A). A distância pertence ao intervalo de zero a um:
- TV = 0 se, e somente se, as distribuições são iguais;
- valores maiores indicam maior separação probabilística;
- TV = 1 indica que existe evento que separa completamente as distribuições, isto é, elas são mutuamente singulares.

Para espaço discreto:

\[
\operatorname{TV}(P_0,P_1)
=\frac12\sum_{y}|P_0(y)-P_1(y)|.
\]

A soma percorre todos os resultados possíveis (y). O fator (1/2) evita contar duas vezes o excesso de massa de probabilidade.

TV é uma medida de separação entre distribuições, não uma porcentagem universal de identidade, presença, ausência ou conhecimento. Seu significado depende do espaço de resultados e do protocolo.

## 4. Erro mínimo de decisão com duas hipóteses

Considere uma decisão entre (x_0) e (x_1), com probabilidades prévias iguais e custo igual para os dois tipos de erro. O menor erro médio possível entre todos os classificadores é:

\[
P_{e}^{*}=\frac{1-\operatorname{TV}(P_0,P_1)}{2}.
\]

Interpretação:
- Se TV = 0, o erro mínimo é 1/2: não há informação observacional para preferir um estado ao outro sob probabilidades prévias iguais.
- Se TV = 1, o erro mínimo é zero: existe separação perfeita.
- Entre esses extremos, existe informação discriminante, mas o erro mínimo permanece positivo.

A expressão exige duas hipóteses, probabilidades prévias iguais, perdas iguais e decisão ótima. Com probabilidades prévias ou custos assimétricos, a expressão muda. Não aplicar esta fórmula fora dessas condições sem derivação apropriada.

### Exemplo discreto

Considere resultados (a) e (b):
- sob (x_0): (P_0(a)=0,8), (P_0(b)=0,2);
- sob (x_1): (P_1(a)=0,3), (P_1(b)=0,7).

Então:

\[
\operatorname{TV}(P_0,P_1)
=\frac12(|0,8-0,3|+|0,2-0,7|)=0,5.
\]

Com probabilidades prévias e custos iguais:

\[
P_e^*=\frac{1-0,5}{2}=0,25.
\]

Portanto, mesmo com distribuições diferentes, o menor erro médio possível é 25% nesse modelo de observação única. O exemplo é aritmético e ilustrativo; não é dado empírico.

## 5. O que muda com mais observações

Se forem obtidas (n) observações independentes e identicamente distribuídas, condicionadas ao mesmo estado, as distribuições conjuntas são (P_0^{\otimes n}) e (P_1^{\otimes n}). A distância relevante passa a ser:

\[
\operatorname{TV}\big(P_0^{\otimes n},P_1^{\otimes n}\big).
\]

A separação não diminui quando se acrescenta uma observação independente: a amostra maior contém a amostra anterior como marginal. Assim, a distância de variação total da amostra conjunta é não decrescente com (n). O erro ótimo para duas hipóteses com priors e custos iguais é:

\[
P_{e,n}^{*}
=\frac{1-\operatorname{TV}(P_0^{\otimes n},P_1^{\otimes n})}{2}.
\]

Cuidados:
1. A hipótese de independência condicional precisa ser justificada. Séries temporais, medições repetidas do mesmo instrumento e dados agrupados podem ser dependentes.
2. Mais observações não garantem erro zero para qualquer (n).
3. Se (P_0=P_1), então as distribuições conjuntas também são iguais para todo (n); repetir o mesmo protocolo não resolve a indistinguibilidade.
4. Se (P_0\ne P_1), a separação pode aumentar com (n), mas a velocidade depende das distribuições e das condições de amostragem.
5. Amostras maiores não corrigem automaticamente viés de medição, erro de calibração ou mudança do processo gerador.

## 6. Transformação e perda de capacidade discriminante

Se os resultados observados forem transformados por um mecanismo aleatório comum (K(z\mid y)), chamado canal ou núcleo de transição, as distribuições transformadas são (P_0K) e (P_1K).

A desigualdade de processamento para variação total estabelece:

\[
\operatorname{TV}(P_0K,P_1K)
\leq\operatorname{TV}(P_0,P_1).
\]

Portanto, uma transformação comum dos dados não aumenta a capacidade ótima de distinguir as duas hipóteses. Pode preservá-la ou reduzi-la.

Casos:
- transformação bijetiva sem perda: pode preservar a distância;
- agregação, arredondamento, quantização ou descarte: pode reduzir a distância;
- transformação aleatória com ruído: pode reduzir a distância;
- transformação específica que acrescenta informação externa não é apenas processamento dos mesmos dados e precisa ser modelada como uma nova fonte de observação.

A desigualdade não significa que toda transformação reduz a utilidade para toda tarefa. Uma transformação pode preservar uma tarefa específica e eliminar outras distinções, como demonstrado nos Cadernos 025–028.

## 7. Relação entre o modelo determinístico e o probabilístico

O Caderno 028 é recuperado como caso particular: se cada estado produz um resultado determinístico, sua distribuição é concentrada em um único resultado. Se dois estados produzem o mesmo resultado, TV = 0; se produzem resultados diferentes e perfeitamente identificáveis, TV = 1.

Assim:
- igualdade de resultados determinísticos corresponde à indistinguibilidade perfeita no protocolo;
- igualdade de distribuições corresponde à indistinguibilidade probabilística;
- distribuições diferentes, mas sobrepostas, indicam distinção parcial;
- resultados finitos exigem estimar a incerteza da distinção.

Essa conexão não transforma a notação conceitual da Linha/Curva da Infinitude em uma nova lei física. É uma ponte formal entre o modelo de observação do projeto e ferramentas estabelecidas da teoria de probabilidade e decisão.

## 8. Testes propostos

- **P1 — Igualdade distributiva:** construir (P_0=P_1) e verificar TV = 0 e erro ótimo 1/2 sob priors e custos iguais.
- **P2 — Separação completa:** construir distribuições com suportes disjuntos e verificar TV = 1 e erro ótimo zero.
- **P3 — Caso intermediário:** reproduzir o exemplo discreto da Seção 4 e verificar TV = 0,5 e erro ótimo 0,25.
- **P4 — Monotonicidade amostral:** enumerar distribuições conjuntas para diferentes (n) e verificar que TV não diminui.
- **P5 — Processamento:** aplicar agregação determinística e canais aleatórios e verificar que a TV não aumenta.
- **P6 — Dependência:** comparar amostras independentes com amostras dependentes, sem aplicar a fórmula de produto quando a hipótese de independência falhar.
- **P7 — Estimação finita:** estudar incerteza da estimativa de TV quando as distribuições são desconhecidas e inferidas de amostras.
- **P8 — Mudança de domínio:** avaliar a estabilidade da distinção sob mudança de população, instrumento ou ambiente.

Os testes P1–P8 não foram executados nesta atualização. Os cálculos da Seção 4 são exemplos aritméticos, não execução de software.

## 9. Critérios de falha

A implementação ou interpretação deverá ser corrigida se:
- calcular TV fora de zero a um;
- retornar TV diferente de zero para distribuições exatamente iguais;
- retornar TV diferente de um para distribuições discretas de suportes disjuntos;
- obter erro ótimo incompatível com a expressão sob priors e custos iguais;
- alegar que mais observações independentes diminuem a distância conjunta;
- usar produto de distribuições em dados dependentes sem justificativa;
- afirmar que processamento comum aumentou TV;
- tratar TV como medida universal de identidade ou converter TV em P/A/U/NA sem regra operacional própria.

## 10. Glossário

- **(x_0,x_1):** dois estados ou hipóteses que se deseja distinguir.
- **(sigma):** escala ou protocolo de observação.
- **(P_\sigma(\cdot\mid x)):** distribuição dos resultados observáveis na escala (sigma), condicionada ao estado (x).
- **(P_0,P_1):** distribuições de observação condicionadas a (x_0) e (x_1).
- **(A):** evento mensurável no espaço de resultados; não confundir com o estado A dos Cadernos anteriores.
- **(sup):** supremo, menor limite superior de um conjunto de valores.
- **(|u|):** valor absoluto de u.
- **(operatorname{TV}):** distância de variação total entre duas distribuições.
- **(y):** resultado observável possível.
- **(sum_y):** soma sobre todos os resultados possíveis y no caso discreto.
- **(P_e^*):** menor probabilidade média de erro possível em uma decisão binária ótima, sob as condições declaradas.
- **(1/2):** probabilidade prévia de cada hipótese no caso de priors iguais.
- **(n):** número de observações.
- **(P^{\otimes n}):** distribuição conjunta de n observações independentes com distribuição P em cada observação.
- **(P_{e,n}^*):** menor erro médio possível usando n observações independentes, sob priors e custos iguais.
- **(K(z\mid y)):** canal ou núcleo de transição que especifica a probabilidade de saída z dado resultado y.
- **(P K):** distribuição após aplicar o canal K à distribuição P.
- **(leq):** menor ou igual.
- **(
e):** diferente de.
- **(=):** igualdade.
- **(cdot):** espaço reservado para evento ou resultado.
- **(\mid):** “dado que” em probabilidade condicional.
- **P1–P8:** identificadores dos oito testes propostos.
- **Independência condicional:** hipótese de que observações são independentes quando condicionado o estado/hipótese relevante.
- **Suporte:** conjunto de resultados que podem ocorrer com probabilidade positiva.
- **Mutuamente singulares:** distribuições que podem ser separadas por um evento com probabilidade um sob uma e zero sob a outra.
- **Canal:** mecanismo probabilístico que transforma resultados de entrada em resultados de saída.
- **Prior:** probabilidade atribuída a cada hipótese antes de observar os dados.
- **Perda/custo de decisão:** penalidade atribuída a cada tipo de decisão incorreta.

## 11. Estado e conclusão

**Formalizado:** indistinguibilidade probabilística; distância de variação total; erro mínimo de decisão binária sob priors e custos iguais; extensão para amostras independentes; desigualdade de processamento para TV; relação com o modelo determinístico do Caderno 028.

**Demonstrado por resultados matemáticos estabelecidos:** as propriedades apresentadas são válidas sob as hipóteses explicitadas. O exemplo numérico foi calculado diretamente a partir das distribuições discretas especificadas.

**Pendente:** implementação e execução dos testes P1–P8; estudo de dependência; estimação de TV com amostras finitas; comparação com divergências e testes estatísticos adequados; dados empíricos; revisão bibliográfica sistemática e avaliação independente.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas. Este caderno não afirma validação geral da Linha/Curva da Infinitude; organiza uma ponte matemática testável entre observação multiescalar, ruído e capacidade de distinção.
