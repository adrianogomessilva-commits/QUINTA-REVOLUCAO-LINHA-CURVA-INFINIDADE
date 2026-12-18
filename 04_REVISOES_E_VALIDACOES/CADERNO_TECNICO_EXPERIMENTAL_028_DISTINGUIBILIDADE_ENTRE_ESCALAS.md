# Caderno Técnico Experimental 028 — Distinguibilidade e recuperação de características entre escalas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** formalização matemática preliminar, com proposições demonstradas sob hipóteses explícitas; testes computacionais e validação empírica pendentes.

## 1. Pergunta de investigação

Quando duas características ou estados parecem iguais em uma escala, eles continuam indistinguíveis em outra? A resposta rigorosa é: depende das funções de observação, dos domínios, das transformações entre escalas e da tarefa que se deseja realizar.

Uma escala não deve ser tratada como uma simples ampliação visual. Ela é descrita por seu domínio, unidade, resolução, agregação, método, extensão e incerteza, conforme os Cadernos 020–021. Este caderno formaliza como comparar o que cada observação consegue distinguir.

## 2. Modelo finito de observação

Considere:
- (X): conjunto de estados ou objetos possíveis;
- (x,x'\in X): dois estados candidatos;
- \(\sigma\): uma escala ou protocolo de observação;
- (Y_\sigma): conjunto de resultados observáveis nessa escala;
- (h_\sigma:X\to Y_\sigma): função de observação definida para a escala;
- (h_\sigma(x)): resultado observado quando o estado é (x).

Neste primeiro modelo, (X) e (Y_\sigma) são conjuntos e a observação é determinística. Ruído, incerteza e observações probabilísticas serão extensões posteriores; não devem ser escondidos dentro de uma igualdade exata.

Define-se a relação de indistinguibilidade observacional:

\[
x\sim_\sigma x'\quad\Longleftrightarrow\quad h_\sigma(x)=h_\sigma(x').
\]

Dois estados são indistinguíveis em \(\sigma\) se, e somente se, produzem exatamente o mesmo resultado observável segundo (h_\sigma). Essa relação é reflexiva, simétrica e transitiva, portanto particiona (X) em classes de equivalência. Cada classe reúne estados que o protocolo não consegue separar.

**Atenção:** indistinguibilidade pelo observador não significa identidade física, igualdade ontológica ou inexistência de diferenças. Significa apenas que a função de observação especificada não as revela.

## 3. Quando uma escala distingue mais do que outra

Considere duas escalas, \(\sigma_a\) e \(\sigma_b\), com funções (h_a) e (h_b).

Dizemos que a escala b é pelo menos tão discriminante quanto a escala a, no domínio (X), quando:

\[
x\sim_b x'\;\Longrightarrow\;x\sim_a x'
\quad\text{para todo }x,x'\in X.
\]

Em palavras: se b não consegue distinguir dois estados, a também não consegue. Portanto, b não junta em uma mesma classe estados que a já separava. A partição de b é igual ou mais fina.

A relação inversa também pode ocorrer: a observação b pode ser mais agregada e perder distinções que a preservava. Se nenhuma das duas implicações vale, as escalas são incomparáveis quanto à capacidade discriminante global. Elas podem distinguir pares diferentes.

### 3.1 Proposição — refinamento por observação conjunta

Se a observação conjunta for definida por:

\[
h_{a,b}(x)=(h_a(x),h_b(x)),
\]

então:

\[
x\sim_{a,b}x'\;\Longrightarrow\;
x\sim_a x'\;\text{ e }\;x\sim_b x'.
\]

**Demonstração:** igualdade de pares ordenados implica igualdade de cada componente. Logo, se os dois resultados conjuntos são iguais, os resultados em a e em b também são iguais. A observação conjunta nunca distingue menos do que qualquer componente isolado, no modelo determinístico e sem descarte adicional de dados.

Isso não significa que toda combinação real de instrumentos melhora a observação: custos, ruído, calibração, dependência de erros e incompatibilidade de unidades precisam ser avaliados.

## 4. Recuperabilidade depende da tarefa

Seja (T:X\to Z) uma tarefa ou característica-alvo, com (Z) seu conjunto de respostas.

A tarefa (T) é recuperável exatamente a partir da observação (h_\sigma) se existe uma função (g:Y_\sigma\to Z) tal que:

\[
T=g\circ h_\sigma.
\]

Isto é, (T(x)=g(h_\sigma(x))) para todo (x\in X).

### Proposição — critério de recuperação exata

No modelo determinístico, (T) é recuperável exatamente a partir de (h_\sigma) se, e somente se:

\[
h_\sigma(x)=h_\sigma(x')
\;\Longrightarrow\;
T(x)=T(x')
\quad\text{para todos }x,x'\in X.
\]

**Demonstração da necessidade:** se (T=g\circ h_\sigma), estados com a mesma observação recebem a mesma entrada em (g), logo têm a mesma resposta de tarefa.

**Demonstração da suficiência:** se (T) é constante em cada classe de estados com a mesma observação, pode-se definir (g(y)) como o valor de (T(x)) para qualquer (x) que produza (y). A condição garante que a escolha de (x) não altera o resultado. Para observações (y) que nunca ocorrem, (g) pode ser definida arbitrariamente. Assim, (T=g\circ h_\sigma).

**Consequência:** uma escala pode não recuperar o estado completo e ainda recuperar perfeitamente uma tarefa específica. Isso aprofunda o princípio dos Cadernos 025–027: preservação não é universal; depende da pergunta que se quer responder.

## 5. Exemplo enumerável

Considere quatro estados:

| Estado | Característica A | Característica B |
|---|---:|---:|
| (x_1) | 0 | 0 |
| (x_2) | 0 | 1 |
| (x_3) | 1 | 0 |
| (x_4) | 1 | 1 |

A escala a observa apenas A: (h_a(x)=A(x)).  
A escala b observa o par completo: (h_b(x)=(A(x),B(x))).

Na escala a, (x_1) e (x_2) são indistinguíveis, assim como (x_3) e (x_4). Na escala b, os quatro estados são distinguíveis.

- A tarefa de recuperar A é possível em a e em b.
- A tarefa de recuperar B não é possível em a, pois (x_1) e (x_2) têm a mesma observação em a, mas valores diferentes de B.
- A tarefa de recuperar o estado completo é possível em b, mas não em a.

O exemplo é uma demonstração lógica por enumeração de quatro estados, não uma medição empírica nem uma afirmação sobre uma escala física específica.

## 6. Escalas incomparáveis: não existe uma hierarquia universal

Considere três características binárias A, B e C e dois protocolos:
- a observa o par (A,B);
- b observa o par (B,C).

A escala a distingue estados que diferem em A, mesmo que B e C permaneçam iguais. A escala b distingue estados que diferem em C, mesmo que A e B permaneçam iguais.

Assim, a pode separar um par que b não separa, e b pode separar outro par que a não separa. Nenhuma é globalmente mais discriminante que a outra. A observação conjunta (A,B,C), se tecnicamente disponível, pode refinar ambas.

**Regra:** não ordenar escalas apenas por tamanho, resolução nominal ou quantidade de dados. A capacidade de distinção deve ser examinada em relação aos pares de estados relevantes e à tarefa definida.

## 7. Extensão para observações com ruído

Em aplicações reais, a observação pode ser probabilística. Nesse caso, um estado (x) não produz necessariamente um único resultado; produz uma distribuição (P_\sigma(\cdot\mid x)).

Duas distribuições iguais não permitem distinguir os estados por esse protocolo, mesmo com repetição ilimitada sob o mesmo modelo. Distribuições diferentes podem permitir distinção estatística, mas não garantem classificação perfeita com amostra finita.

Uma extensão futura deverá especificar:
1. modelo probabilístico e população;
2. número de observações e dependência entre elas;
3. distância ou critério de separação entre distribuições;
4. erro de tipo I, erro de tipo II, potência e calibração;
5. custo de decisão e limiar mínimo relevante;
6. validação fora da amostra e robustez a mudanças de distribuição.

Não se deve declarar que uma escala “recuperou” uma característica apenas porque um teste rejeitou uma hipótese nula. A incerteza e a possibilidade de erro permanecem parte do resultado.

## 8. Ligação com os Cadernos anteriores

- **019:** os estados P/A/U/NA continuam sendo decisões operacionais; indistinguibilidade matemática não substitui critérios de presença ou ausência.
- **020:** ordem, distância e comparabilidade entre escalas são requisitos separados.
- **021:** identidade da característica e manifestação observável não devem ser confundidas.
- **022–024:** equivalência observacional e identificabilidade delimitam o que os dados permitem inferir.
- **025–026:** recuperação e preservação dependem da tarefa; os exemplos binários fornecem casos de referência.
- **027:** perda e indeterminação não devem ser confundidas com inexistência.
- **Fórmulas 119–122:** perfis multiescalares e episódios P–A–P precisam considerar que uma característica pode ser distinguível em algumas escalas e não em outras, sem converter automaticamente não detecção em ausência.

Este caderno não altera a definição nem os resultados das Fórmulas 001–122.

## 9. Testes discriminantes a executar

- **D1 — Partições:** enumerar todos os pares de estados em conjuntos finitos e verificar a relação de refinamento entre duas escalas.
- **D2 — Recuperação de tarefa:** verificar se a tarefa é constante em cada classe de observação; comparar o teste computacional com o critério demonstrado.
- **D3 — Observação conjunta:** confirmar que a partição conjunta refina ou iguala cada partição componente.
- **D4 — Escalas incomparáveis:** construir exemplos em que cada escala distingue pares que a outra não distingue.
- **D5 — Ruído:** substituir observações determinísticas por canais probabilísticos e medir erros de recuperação.
- **D6 — Amostra finita:** estudar como tamanho amostral e dependência alteram a distinção estatística.
- **D7 — Mudança de domínio:** avaliar se as relações de distinção se mantêm fora da população ou contexto usados na calibração.
- **D8 — Robustez:** introduzir erro de medição, quantização, saturação e dados ausentes sem converter automaticamente desconhecido em zero.

Os testes D1–D8 são propostas; não foram executados nesta atualização.

## 10. Critérios de falha e refutação

A formalização ou sua implementação deverá ser corrigida se:
- afirmar que uma escala é mais discriminante sem verificar a implicação entre as relações de indistinguibilidade;
- declarar uma tarefa recuperável quando dois estados com a mesma observação têm respostas diferentes;
- produzir resultado diferente do oráculo por enumeração exaustiva em domínio finito;
- tratar escalas incomparáveis como se houvesse uma ordem total;
- confundir igualdade de observações com identidade dos estados;
- confundir diferença entre distribuições com recuperação perfeita em amostra finita;
- omitir ruído, calibração, domínio ou incerteza relevantes.

## 11. Glossário completo

- **(X):** conjunto de estados ou objetos possíveis no modelo.
- **(x,x'):** elementos de (X), usados para comparar dois estados.
- **(in):** símbolo de pertencimento a um conjunto.
- **(sigma):** índice ou rótulo de uma escala/protocolo de observação.
- **(Y_\sigma):** conjunto de resultados possíveis na escala (sigma).
- **(h_\sigma):** função de observação da escala (sigma).
- **(	o):** indica uma função de um conjunto de origem para um conjunto de destino.
- **(h_\sigma(x)):** resultado da observação do estado (x).
- **(sim_\sigma):** relação de indistinguibilidade na escala (sigma).
- **(Longleftrightarrow):** “se, e somente se”.
- **(=):** igualdade.
- **(Rightarrow):** implica.
- **(\forall):** para todo.
- **(\text{ e }):** conjunção lógica.
- **(\text{ ou }):** disjunção lógica.
- **(\in X):** pertence ao conjunto (X).
- **(\sigma_a,\sigma_b):** duas escalas ou protocolos comparados.
- **(h_a,h_b):** funções de observação correspondentes às escalas a e b.
- **(h_{a,b}):** observação conjunta, cujo resultado é o par ordenado das observações a e b.
- **((u,v)):** par ordenado com componentes u e v.
- **(T):** tarefa ou característica-alvo que se deseja recuperar.
- **(Z):** conjunto de respostas possíveis da tarefa.
- **(g):** função que tenta recuperar a resposta da tarefa a partir da observação.
- **(circ):** composição de funções; (g\circ h_\sigma) significa aplicar primeiro (h_\sigma) e depois (g).
- **(T=g\circ h_\sigma):** condição de recuperação exata da tarefa a partir da observação.
- **(A,B,C):** características binárias ilustrativas do exemplo; não são variáveis universais da teoria.
- **(P_\sigma(\cdot\mid x)):** distribuição condicional dos resultados observáveis na escala (sigma), dado o estado (x).
- **(cdot):** espaço reservado para o resultado/evento ao qual a distribuição se aplica.
- **(mid):** “dado que”, em notação condicional; em outros contextos matemáticos pode significar “tal que”.
- **D1–D8:** identificadores dos oito testes propostos neste caderno.
- **Partição:** divisão de um conjunto em classes disjuntas e não vazias cuja união é o conjunto original.
- **Classe de equivalência:** conjunto de estados indistinguíveis entre si pela relação especificada.
- **Refinamento:** partição que separa pelo menos as distinções da partição comparada, podendo separar outras.
- **Recuperabilidade exata:** possibilidade de determinar sem erro a resposta da tarefa a partir da observação, dentro do modelo determinístico.
- **Incomparabilidade:** ausência de uma relação global de refinamento entre duas escalas.
- **Ruído:** variação aleatória ou erro que torna a observação dependente de uma distribuição, não apenas de uma função determinística.
- **Oráculo:** resultado esperado deduzido independentemente e usado para conferir uma implementação.
- **Domínio:** conjunto de estados para os quais o modelo e a função de observação foram definidos.

## 12. Estado, resultados e limites

**Formalizado nesta atualização:** relação de indistinguibilidade por escala; comparação por refinamento de partições; proposição de refinamento pela observação conjunta; critério necessário e suficiente para recuperação exata de uma tarefa; exemplos de escalas comparáveis e incomparáveis.

**Demonstrado:** as duas proposições das Seções 3 e 4, sob as hipóteses determinísticas e de domínio explicitadas. As demonstrações são matemáticas condicionais ao modelo, não evidência empírica.

**Pendente:** implementação dos testes D1–D8; integração computacional com os oráculos dos Cadernos 024 e 026; extensão probabilística; simulações; dados empíricos; revisão bibliográfica sistemática e avaliação independente.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas. O Caderno 028 acrescenta uma estrutura matemática verificável para investigar distinção e recuperação entre escalas, sem declarar validação geral da Linha/Curva da Infinitude.
