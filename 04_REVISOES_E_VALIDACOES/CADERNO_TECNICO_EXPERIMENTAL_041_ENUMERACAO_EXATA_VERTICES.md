# Caderno Técnico Experimental 041 — Enumeração exata de vértices e oráculo poliedral

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** formalização matemática condicional e exemplos analíticos; algoritmo especificado, ainda não implementado nem executado; sem benchmark ou validação empírica.

## 1. Objetivo e posição na sequência

O Caderno 040 reduziu a certificação robusta, em domínios poliedrais compactos e funções afins, a problemas de programação linear e apresentou certificados duais.

Este caderno desenvolve uma segunda rota de referência: enumerar exatamente os vértices de um poliedro racional e avaliar as funções afins nesses vértices. O objetivo é construir um oráculo independente para casos pequenos, capaz de conferir resultados de programação linear.

A enumeração não é proposta como substituta universal de solvers. Seu custo pode crescer combinatoriamente. Sua utilidade principal é gerar casos de referência exatos, detectar erros de formulação e conferir certificados em dimensões pequenas.

Fórmulas 001–122 permanecem preservadas. Nenhuma fórmula numerada é criada, alterada ou renumerada.

## 2. Hipóteses e representação

Considere:
\[
\mathcal P=\{x\in\mathbb R^d:Gx\leq h,\ Ex=e\},
\]
com:
- \(d\) variáveis;
- \(m\) desigualdades;
- \(p\) linhas de igualdade;
- \(\mathcal P\) não vazio e limitado;
- coeficientes racionais, para a versão de aritmética exata.

As igualdades podem conter linhas redundantes. Seja \(r=\operatorname{rank}(E)\), calculado exatamente. A dimensão do espaço ambiente é d, mas a dimensão geométrica de \(\mathcal P\) pode ser menor que \(d-r\), pois desigualdades também podem impor restrições que se tornam igualdades em todo o conjunto.

Um vértice é um ponto de \(\mathcal P\) que não pode ser escrito como combinação convexa não trivial de dois pontos distintos de \(\mathcal P\).

## 3. Caracterização por restrições ativas

Em um vértice \(v\), as linhas de igualdade e as linhas ativas das desigualdades fornecem normais que, em conjunto, geram o espaço \(\mathbb R^d\). Portanto, existe um subconjunto de \(d-r\) linhas de desigualdade ativas que, junto com uma base de linhas independentes de E, forma uma matriz quadrada de posto d.

A afirmação não exige que o poliedro tenha dimensão geométrica exatamente \(d-r\). Se outras desigualdades reduzirem a dimensão, elas também estarão ativas e poderão completar o posto.

Assim, para cada subconjunto \(I\subseteq\{1,\ldots,m\}\) com:
\[
|I|=d-r,
\]
monta-se:
\[
A_I=
\begin{bmatrix}
E_B\\
G_I
\end{bmatrix},
\qquad
b_I=
\begin{bmatrix}
e_B\\
h_I
\end{bmatrix},
\]
em que \(E_Bx=e_B\) é um sistema equivalente formado por r linhas independentes das igualdades.

Se \(\operatorname{rank}(A_I)=d\), o sistema \(A_Ix=b_I\) possui solução única \(x_I\). Se essa solução satisfizer todas as restrições originais, ela é um ponto factível candidato a vértice.

Toda solução candidata deve ser verificada contra todas as desigualdades e igualdades originais. Não basta satisfazer apenas as restrições escolhidas.

## 4. Oráculo finito de vértices

Procedimento matemático:

1. Validar dimensões e coeficientes.
2. Determinar uma base independente das linhas de E e calcular r.
3. Definir \(k=d-r\).
4. Se \(k=0\), resolver as igualdades de posto d e testar a solução única contra todas as desigualdades.
5. Se \(k>0\), enumerar todos os subconjuntos I de k desigualdades.
6. Para cada I, formar \(A_I\) e \(b_I\).
7. Descartar sistemas com posto menor que d.
8. Resolver os sistemas de posto d por aritmética racional exata.
9. Testar cada solução contra o conjunto completo \(\mathcal P\).
10. Remover duplicatas por igualdade racional exata.
11. Registrar os vértices e a trilha de quais conjuntos ativos os produziram.

Pseudocódigo:

\[
V\leftarrow\varnothing
\]
\[
\text{para cada }I\subseteq\{1,\ldots,m\},\ |I|=d-r:
\]
\[
\quad\text{se }\operatorname{rank}(A_I)=d:
\]
\[
\qquad x_I\leftarrow A_I^{-1}b_I
\]
\[
\qquad\text{se }Gx_I\leq h\text{ e }Ex_I=e:
\quad V\leftarrow V\cup\{x_I\}
\]
\[
\text{retornar }V
\]

A expressão \(A_I^{-1}b_I\) representa a solução exata do sistema quadrado não singular; uma implementação pode usar eliminação racional sem calcular explicitamente a matriz inversa.

Sob as hipóteses de não vacuidade e limitação, o conjunto é um poliedro compacto e possui ao menos um vértice. A caracterização por restrições ativas garante que a enumeração descrita encontra todos os vértices, desde que todas as combinações sejam examinadas.

## 5. Teorema do mínimo afim nos vértices

Se \(\mathcal P\) é um poliedro não vazio e limitado e \(q(x)=c^Tx+\beta\) é afim, então:
\[
\min_{x\in\mathcal P}q(x)
=
\min_{v\in V(\mathcal P)}q(v),
\]
em que \(V(\mathcal P)\) é o conjunto de vértices.

Justificativa: todo ponto de um poliedro compacto é combinação convexa de seus vértices. Se \(x=\sum_j\gamma_jv_j\), com \(\gamma_j\geq0\) e \(\sum_j\gamma_j=1\), então:
\[
q(x)=\sum_j\gamma_jq(v_j).
\]
Uma combinação convexa de valores não pode ser menor que o menor valor entre eles. Como cada vértice pertence ao poliedro, o mínimo sobre os vértices coincide com o mínimo sobre todo o conjunto.

Consequentemente, os quatro mínimos do Caderno 040 podem ser calculados por avaliação exata em todos os vértices:
\[
m_i=\min_{v\in V(\mathcal P)}q_i(v),\quad i=1,2,3,4.
\]

As condições P+, P− e A são então decididas comparando esses mínimos exatos com zero, respeitando a desigualdade estrita.

## 6. Exemplo racional em duas dimensões

Considere:
\[
\mathcal P=\{(x,y):x\geq0,\ y\geq0,\ x+y\leq1\}.
\]

Na forma \(Gz\leq h\), com \(z=(x,y)^T\):
\[
G=
\begin{bmatrix}
-1&0\\
0&-1\\
1&1
\end{bmatrix},
\quad
h=
\begin{bmatrix}
0\\0\\1
\end{bmatrix}.
\]

Aqui \(d=2\), \(r=0\), \(k=2\). Existem três subconjuntos de duas restrições:
- primeira e segunda: solução \((0,0)\);
- primeira e terceira: solução \((0,1)\);
- segunda e terceira: solução \((1,0)\).

Todos são factíveis. Logo:
\[
V(\mathcal P)=\{(0,0),(0,1),(1,0)\}.
\]

Para:
\[
q(x,y)=2x+3y+1,
\]
as avaliações são:
\[
q(0,0)=1,\quad q(0,1)=4,\quad q(1,0)=3.
\]
Portanto:
\[
\min_{\mathcal P}q=1.
\]

Esse resultado foi obtido por raciocínio algébrico exato. Nenhum programa foi executado.

## 7. Degenerescência, redundância e dimensão reduzida

Um vértice pode ter mais de d−r desigualdades ativas. Nesse caso, várias combinações diferentes podem gerar o mesmo vértice. A remoção de duplicatas é necessária para produzir uma lista canônica.

Restrições redundantes podem aumentar o número de subconjuntos examinados sem criar novos vértices. Restrições incompatíveis podem tornar o conjunto vazio; por isso, a não vacuidade precisa ser verificada e não pode ser presumida.

Se o conjunto for limitado e não vazio, mas estiver contido em um subespaço de dimensão menor por causa de desigualdades ativas em todo o conjunto, o procedimento ainda pode recuperar os vértices: as normais dessas restrições completam o posto junto às igualdades. O teste de posto é indispensável.

A escolha de uma base independente de E não pode descartar a verificação das igualdades originais. Linhas redundantes continuam sendo restrições que a solução deve satisfazer.

## 8. Certificado de completude e trilha de auditoria

Uma lista de pontos factíveis não prova, sozinha, que todos os vértices foram encontrados.

Para auditar a enumeração, registrar:
- matriz e vetor originais;
- base independente de igualdades e seu posto;
- valor de k;
- número total de subconjuntos examinados;
- subconjuntos descartados por posto insuficiente;
- sistemas não singulares resolvidos;
- candidatos rejeitados e restrições violadas;
- vértices factíveis únicos;
- aritmética utilizada e forma canônica das frações.

A prova de completude decorre da enumeração exaustiva de todos os subconjuntos de tamanho k e da caracterização por restrições ativas. Uma implementação só herda essa garantia se o laço realmente cobrir todos os subconjuntos, sem cortes não justificados, e se posto, solução e factibilidade forem calculados corretamente.

## 9. Comparação com programação linear e certificados duais

**Enumeração de vértices:**
- oferece oráculo simples e transparente em problemas pequenos;
- permite calcular todos os mínimos afins de uma só vez;
- pode produzir valores racionais exatos;
- tem crescimento combinatório no número de desigualdades.

**Programação linear:**
- resolve diretamente cada objetivo;
- costuma ser preferível em instâncias maiores;
- pode explorar estrutura esparsa e algoritmos especializados;
- precisa de certificado ou aritmética controlada para decisões estritas próximas de zero.

**Certificado dual:**
- pode demonstrar um limite inferior sem enumerar todos os vértices;
- é verificável independentemente do processo que encontrou os multiplicadores;
- sua validade depende da verificação exata ou rigorosamente controlada das condições duais.

As rotas são complementares. Em problemas pequenos, comparar enumeração exata, ótimo de PL e limite dual é uma estratégia de validação cruzada. Divergências devem bloquear a conclusão até serem explicadas.

## 10. Custo combinatório

O número de subconjuntos examinados é:
\[
\binom{m}{d-r}.
\]

Esse número é um limite para as combinações testadas pelo procedimento bruto, antes de considerar descartes por posto e factibilidade. Pode crescer rapidamente.

Não se afirma que a enumeração seja eficiente em todos os casos. Pré-processamento de redundâncias, exploração de estrutura e algoritmos especializados podem ajudar, mas não fazem parte de uma implementação validada neste caderno.

## 11. Testes propostos

- **VTX1 — Triângulo racional:** recuperar exatamente os três vértices do exemplo.
- **VTX2 — Quadrado:** recuperar os quatro vértices sem duplicatas.
- **VTX3 — Igualdades independentes:** confirmar a redução correta de k.
- **VTX4 — Igualdades redundantes:** obter o mesmo conjunto após redução de posto.
- **VTX5 — Vértice degenerado:** lidar com mais restrições ativas do que o mínimo necessário.
- **VTX6 — Dimensão reduzida:** recuperar vértices quando desigualdades impõem uma igualdade em todo o conjunto.
- **VTX7 — Restrição redundante:** preservar o resultado e registrar o custo adicional.
- **VTX8 — Domínio vazio:** não declarar vértices nem produzir mínimo.
- **VTX9 — Domínio ilimitado:** recusar a aplicação do teorema de mínimo por vértices sem hipótese de limitação.
- **VTX10 — Mínimo na fronteira zero:** não classificar igualdade como positividade estrita.
- **VTX11 — Comparação PL:** conferir os mínimos com um solver e certificado independente.
- **VTX12 — Aritmética:** comparar frações exatas com ponto flutuante e intervalos externos.

**Estado:** VTX1–VTX12 propostos, não executados.

## 12. Limitações e condições de validade

O método exige poliedro não vazio e limitado e objetivo afim. Não se aplica diretamente a:
- objetivos não lineares;
- conjuntos não poliedrais;
- domínios ilimitados sem análise adicional;
- coeficientes incertos sem conjunto admissível formalizado;
- dados cuja representação racional não corresponda à precisão real disponível.

A enumeração pode ser matematicamente completa e ainda assim responder à pergunta errada se as restrições não representarem o sistema real. A modelagem do domínio permanece uma etapa substantiva, sujeita a auditoria.

## 13. Relação com os Cadernos 038–040

- **038:** oráculo finito por enumeração de configurações admissíveis.
- **039:** certificação em domínios contínuos por extremos globais e limites externos.
- **040:** redução de casos poliedrais afins a programação linear e certificados duais.
- **041:** enumeração exata de vértices como oráculo independente para mínimos afins em poliedros compactos.

O Caderno 041 complementa o 040: a enumeração pode conferir instâncias pequenas; a programação linear permanece a rota preferencial para instâncias maiores, desde que a certificação numérica seja adequada.

## 14. Glossário

- \(x\): vetor de variáveis em \(\mathbb R^d\).
- \(d\): número de variáveis.
- \(m\): número de desigualdades.
- \(p\): número de linhas de igualdade.
- \(G,h\): matriz e vetor das desigualdades.
- \(E,e\): matriz e vetor das igualdades.
- \(\mathcal P\): poliedro admissível.
- \(r\): posto da matriz E.
- \(k=d-r\): quantidade de desigualdades selecionadas em cada combinação candidata.
- \(I\): subconjunto de índices das desigualdades selecionadas.
- \(E_B,e_B\): sistema independente equivalente das igualdades.
- \(G_I,h_I\): linhas selecionadas da matriz e do vetor de desigualdades.
- \(A_I,b_I\): sistema quadrado montado para gerar um candidato.
- \(\operatorname{rank}\): posto de uma matriz.
- \(x_I\): solução única candidata do sistema não singular.
- \(V(\mathcal P)\): conjunto de vértices do poliedro.
- \(q,c,\beta\): função afim, vetor de coeficientes e termo constante.
- \(m_i\): mínimo da função \(q_i\) no poliedro.
- \(\binom{m}{k}\): número de subconjuntos de k elementos escolhidos entre m.
- VTX1–VTX12: testes propostos, ainda não executados.
- Aritmética racional exata: cálculo com frações sem arredondamento.

## 15. Próxima etapa

Construir um conjunto de casos poliedrais pequenos com solução racional conhecida e, quando o ambiente de execução estiver disponível, implementar o oráculo com testes de completude, degenerescência e igualdade de resultados com PL. Somente depois disso avançar para comparação de desempenho e domínios maiores.

**Integridade histórica:** Cadernos 001–040 e Fórmulas 001–122 preservados. Nenhum registro anterior foi substituído ou renumerado.
