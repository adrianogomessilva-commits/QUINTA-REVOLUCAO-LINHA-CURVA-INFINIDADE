# Caderno Técnico Experimental 053
## Curvatura incerta: cota local robusta e separação das fontes de incerteza

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 049–052  
**Natureza:** dedução analítica condicionada e exemplo racional  
**Status:** formalização matemática documentada; testes computacionais não executados.

---

## 1. Pergunta de investigação

O Caderno 052 usa a curvatura \(A\) conhecida. Aqui investigamos o que permanece certificável quando A não é conhecido exatamente, mas pertence a um intervalo previamente justificado.

O objetivo não é substituir incerteza por um valor médio. É obter limites válidos para todos os valores admissíveis de A dentro do intervalo declarado.

## 2. Hipóteses explícitas

Considere:

\[
q_A(x)=Ax^2+Dx+C,\qquad x\in[\ell,u],
\]

com:

\[
0<A_-\le A\le A_+,\qquad D,C\text{ conhecidos e fixos}.
\]

O intervalo \([A_-,A_+]\) deve conter a curvatura verdadeira. Sua origem e método de construção precisam ser documentados. A garantia matemática é condicional à validade desse intervalo.

Nesta etapa, somente A é incerto. Não se presume que D e C sejam conhecidos em aplicações reais; eles são mantidos fixos para isolar o efeito da incerteza de curvatura.

## 3. Problema global considerado

Defina o objetivo de minimização conjunta sobre a incerteza admissível:

\[
q_{\mathrm{rob}}^*=
\min_{A\in[A_-,A_+]}\min_{x\in[\ell,u]}q_A(x).
\]

Como \(x^2\ge0\), para todo x:

\[
q_A(x)\ge q_{A_-}(x).
\]

E \(A_-\) pertence ao intervalo admissível. Portanto:

\[
\boxed{q_{\mathrm{rob}}^*=\min_{x\in[\ell,u]}q_{A_-}(x).}
\]

Esta definição é um pior caso de minimização conjunta sobre A e x. Não deve ser confundida com outros problemas robustos, por exemplo escolher x para minimizar o pior custo \(\min_x\max_A q_A(x)\), que é diferente e não é resolvido neste caderno.

## 4. Limite inferior local robusto

Para uma região \(I_i=[a_i,b_i]\), defina:

\[
m_i=\frac{a_i+b_i}{2},\qquad h_i=b_i-a_i.
\]

Para cada A fixo, o oráculo local é:

\[
L_i(A)=\min\left\{
q_A(a_i),q_A(b_i),
q_A(m_i)-\frac{Ah_i^2}{4}
\right\}.
\]

O limite robusto é:

\[
\boxed{\underline L_i=\min_{A\in[A_-,A_+]}L_i(A).}
\]

Como cada uma das três expressões é afim em A, o mínimo pode ser obtido avaliando apenas os extremos \(A_-\) e \(A_+\):

\[
\underline L_i=
\min\left\{
q_{A_-}(a_i),q_{A_+}(a_i),
q_{A_-}(b_i),q_{A_+}(b_i),
q_{A_-}(m_i)-\frac{A_-h_i^2}{4},
q_{A_+}(m_i)-\frac{A_+h_i^2}{4}
\right\}.
\]

Não se deve simplesmente substituir A por \(A_-\) em todos os termos do limite local: no termo do ponto médio, o coeficiente de A é \(m_i^2-h_i^2/4\), que pode ser negativo. A avaliação dos dois extremos evita esse erro.

Para uma partição completa \(\mathcal I\):

\[
\underline L_{\mathcal I}=\min_i\underline L_i.
\]

## 5. Cota robusta para o erro local

Defina o mínimo local conjunto:

\[
q_{i,\mathrm{rob}}^*=
\min_{A\in[A_-,A_+]}\min_{x\in I_i}q_A(x).
\]

Para cada A fixo, a cota do Caderno 052 fornece:

\[
0\le
\min_{x\in I_i}q_A(x)-L_i(A)
\le\frac{Ah_i^2}{4}.
\]

Como \(A\le A_+\), a diferença é limitada por \(A_+h_i^2/4\). Tomando os mínimos sobre A, preservam-se as desigualdades:

\[
\boxed{
0\le q_{i,\mathrm{rob}}^*-\underline L_i
\le \frac{A_+h_i^2}{4}.
}
\]

**Interpretação:** a mesma forma de cota local permanece válida usando o limite superior certificado da curvatura, embora o limite inferior robusto precise ser calculado minimizando corretamente cada termo em A.

A cota não é uma estimativa probabilística. É uma garantia determinística condicionada às hipóteses.

## 6. Incumbente e gap robustos

Seja S o conjunto de pontos admissíveis efetivamente avaliados. Defina:

\[
\underline q_S(x)=\min_{A\in[A_-,A_+]}q_A(x)=q_{A_-}(x),
\]

\[
\underline U_S=\min_{x\in S}q_{A_-}(x),
\]

\[
\underline G=\underline U_S-\underline L_{\mathcal I}.
\]

Como S está contido no domínio e os limites inferiores cobrem todas as regiões:

\[
\underline L_{\mathcal I}\le q_{\mathrm{rob}}^*\le\underline U_S,
\qquad \underline G\ge0.
\]

Se \(\underline G\le\varepsilon\), há certificado de aproximação absoluta para o problema conjunto definido na Seção 3, desde que o intervalo de A contenha o valor admissível verdadeiro e todos os cálculos sejam feitos com precisão controlada.

## 7. Exemplo racional

Considere:

\[
x\in[-1,2],\quad
A\in\left[\frac12,1\right],\quad
D=-\frac14,\quad C=0.
\]

Então:

\[
q_A(x)=Ax^2-\frac14x.
\]

O objetivo conjunto é governado por \(A_-=1/2\):

\[
q_{\mathrm{rob}}^*=
\min_{x\in[-1,2]}
\left(\frac12x^2-\frac14x\right).
\]

A primeira região é \([-1,2]\), com \(m=1/2\) e \(h=3\).

Os três candidatos do oráculo são:

\[
q_A(-1)=A+\frac14,
\]

\[
q_A(2)=4A-\frac12,
\]

\[
q_A(1/2)-\frac{9A}{4}
=-2A-\frac18.
\]

A minimização de cada expressão no intervalo \(A\in[1/2,1]\) produz:

\[
\min_A q_A(-1)=\frac34,
\quad
\min_A q_A(2)=\frac32,
\quad
\min_A\left(-2A-\frac18\right)=-\frac{17}{8}.
\]

Logo:

\[
\underline L_{[-1,2]}=-\frac{17}{8}.
\]

Se a avaliação inicial admissível for \(x=1/2\), então:

\[
\underline U=q_{1/2}(1/2)=0,
\qquad
\underline G=\frac{17}{8}.
\]

A cota local robusta é:

\[
E=\frac{A_+h^2}{4}=\frac{9}{4}.
\]

O limite é válido, mas inicialmente conservador. Subdivisões e novas avaliações admissíveis podem estreitar o intervalo certificado. O exemplo não afirma que a regra de subdivisão é ótima.

## 8. Três fontes que não podem ser confundidas

### 8.1 Incerteza do modelo

É a amplitude do conjunto de parâmetros admissíveis, aqui \(A\in[A_-,A_+]\). Depende de identificação, medição, conhecimento físico ou hipótese de modelagem. Se o intervalo não contém o parâmetro verdadeiro, a garantia condicional falha.

### 8.2 Erro de relaxação

É a diferença entre o mínimo verdadeiro na região e o limite inferior fornecido pelo oráculo. Aqui é limitada por \(A_+h_i^2/4\). Pode diminuir com subdivisões.

### 8.3 Tolerância de certificação

É o limite \(\varepsilon\) escolhido para aceitar o gap global. É uma decisão de precisão e deve ter a mesma unidade de q. Não é incerteza do parâmetro nem erro de relaxação.

Não somar essas três grandezas sem uma derivação dimensional e lógica. Se houver erro numérico, ele precisa de uma quarta margem explícita e certificada.

## 9. Limitações e casos ainda abertos

- D e C foram tratados como fixos. Se também forem incertos ou correlacionados com A, o conjunto de parâmetros precisa ser modelado conjuntamente.
- A incerteza considerada é intervalar e determinística, não probabilística.
- A definição do objetivo é \(\min_A\min_x\), não \(\min_x\max_A\).
- A curvatura precisa ser estritamente positiva e o intervalo precisa ser válido.
- A avaliação de extremos em A funciona porque os termos locais são afins em A; não se transfere automaticamente a funções não lineares nos parâmetros.
- Não foi demonstrada complexidade ótima, superioridade universal ou término finito geral.
- Arredondamento computacional exige aritmética intervalar ou limites numéricos dirigidos para manter certificação.

## 10. Testes propostos

- CUR1: verificar a identidade \(q_{\mathrm{rob}}^*=\min_xq_{A_-}(x)\) em casos racionais.
- CUR2: comparar a fórmula explícita de \(\underline L_i\) com enumeração dos dois extremos de A.
- CUR3: verificar \(0\le q_{i,\mathrm{rob}}^*-\underline L_i\le A_+h_i^2/4\).
- CUR4: verificar validade do intervalo global entre limite e incumbente.
- CUR5: testar intervalos de A estreitos e largos.
- CUR6: testar intervalos que não contêm o parâmetro gerador e demonstrar a perda da garantia.
- CUR7: comparar subdivisão uniforme, best-bound e regra híbrida do Caderno 052.
- CUR8: incorporar incerteza em D e C com conjunto de parâmetros explicitamente definido.
- CUR9: separar margem de arredondamento numérico do gap matemático.
- CUR10: estudar o problema distinto \(\min_x\max_Aq_A(x)\).
- CUR11: estudar parâmetros correlacionados por região poliedral.
- CUR12: testar casos em que A se aproxima de zero, sem aplicar indevidamente a hipótese \(A_->0\).

**Estado:** CUR1–CUR12 propostos, não executados.

## 11. Glossário

- \(x\): variável de decisão ou variável independente.
- \(A\): coeficiente de curvatura.
- \(A_-,A_+\): limites inferior e superior admissíveis de A.
- \(D\): coeficiente linear.
- \(C\): termo constante.
- \(q_A(x)\): função objetivo para o parâmetro A.
- \([\ell,u]\): domínio de x.
- \(I_i=[a_i,b_i]\): i-ésima região da partição.
- \(m_i\): ponto médio da região.
- \(h_i\): largura da região.
- \(L_i(A)\): limite inferior local para A fixo.
- \(\underline L_i\): limite inferior local robusto, minimizado em A.
- \(\mathcal I\): partição completa do domínio.
- \(\underline L_{\mathcal I}\): menor limite local robusto da partição.
- \(q_{\mathrm{rob}}^*\): mínimo conjunto sobre A e x.
- \(q_{i,\mathrm{rob}}^*\): mínimo conjunto na região i.
- \(S\): conjunto de pontos admissíveis avaliados.
- \(\underline U_S\): incumbente robusta baseada em \(A_-\).
- \(\underline G\): gap robusto entre incumbente e limite inferior.
- \(\varepsilon\): tolerância absoluta de certificação.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\in\): pertence a.
- \(\le,\ge\): menor/igual e maior/igual.
- \([A_-,A_+]\): intervalo fechado de parâmetros admissíveis.

## 12. Integridade histórica e estado

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–052 permanecem preservados.

**Realizado:** definição do problema conjunto; derivação do limite inferior robusto por avaliação dos extremos do intervalo de curvatura; cota local robusta; definição de incumbente e gap; exemplo racional; separação conceitual das três fontes de incerteza.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação ou validação empírica. Não há alegação de validade para parâmetros fora do intervalo, nem de superioridade universal.

## 13. Próxima etapa

Estudar incerteza conjunta e dependência entre A, D e C. O próximo desenvolvimento deverá especificar um conjunto admissível de parâmetros, evitar combinações impossíveis e derivar limites certificados sem tratar parâmetros correlacionados como se fossem independentes.
