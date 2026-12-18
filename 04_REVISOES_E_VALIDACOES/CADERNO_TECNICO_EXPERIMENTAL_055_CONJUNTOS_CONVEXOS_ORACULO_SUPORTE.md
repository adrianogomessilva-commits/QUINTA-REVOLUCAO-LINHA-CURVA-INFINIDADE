# Caderno Técnico Experimental 055
## Conjuntos convexos não poliedrais: oráculo de suporte e limites locais certificados

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitidade  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 051–054  
**Natureza:** dedução analítica condicionada e exemplo geométrico  
**Status:** formalização matemática documentada; testes computacionais não executados.

---

## 1. Pergunta de investigação

O Caderno 054 usa um conjunto poliedral compacto de parâmetros. Neste caderno, investigamos conjuntos convexos compactos que podem ter fronteira curva e não possuir um conjunto finito de vértices suficiente para enumerar.

A questão é: podemos manter limites inferiores certificados sem discretizar o conjunto de parâmetros?

A resposta condicional é sim, quando dispomos de um oráculo de otimização linear sobre o conjunto convexo — ou de sua função suporte calculável com garantia.

## 2. Modelo

Considere:

\[
q_p(x)=Ax^2+Dx+C,\qquad x\in[\ell,u],
\]

\[
p=(A,D,C)^\mathsf T\in\mathcal K,
\]

onde \(\mathcal K\subset\mathbb R^3\) é não vazio, compacto e convexo, e:

\[
A\ge A_->0\quad\text{para todo }p\in\mathcal K.
\]

Não se exige que \(\mathcal K\) seja poliedral nem que tenha vértices finitos. A hipótese de convexidade é útil para a interpretação geométrica e para métodos de otimização convexa; a minimização de uma função linear sobre um conjunto compacto também é atingida mesmo sem convexidade.

O conjunto \(\mathcal K\) deve representar combinações conjuntas admissíveis. Restrições dependentes não podem ser substituídas por intervalos marginais independentes sem declarar que o conjunto foi ampliado.

## 3. Função suporte e oráculo linear

Para um conjunto compacto \(\mathcal K\), defina a função suporte:

\[
\sigma_{\mathcal K}(y)=\max_{p\in\mathcal K}y^\mathsf Tp.
\]

Logo, para qualquer vetor c:

\[
\min_{p\in\mathcal K}c^\mathsf Tp
=-\sigma_{\mathcal K}(-c).
\]

Esse valor pode ser obtido por fórmula fechada, algoritmo de otimização convexa ou oráculo certificado. Um valor aproximado sem limite de erro não é, por si só, um limite certificado.

Defina:

\[
c(x)=(x^2,x,1)^\mathsf T,
\qquad e_A=(1,0,0)^\mathsf T.
\]

Então \(q_p(x)=c(x)^\mathsf Tp\), e:

\[
\underline q_{\mathcal K}(x)
=\min_{p\in\mathcal K}q_p(x)
=-\sigma_{\mathcal K}(-c(x)).
\]

A função \(\underline q_{\mathcal K}\) é o menor valor permitido pelos parâmetros em cada x. Ela pode não ser uma quadrática única, pois o parâmetro que minimiza pode mudar com x.

## 4. Problema conjunto

O problema considerado é:

\[
q_{\mathcal K}^*
=\min_{p\in\mathcal K}\min_{x\in[\ell,u]}q_p(x).
\]

Como \(\mathcal K\) e o domínio são compactos e q é contínua, o mínimo existe. Trocando a ordem de dois mínimos sobre o produto cartesiano:

\[
\boxed{
q_{\mathcal K}^*
=\min_{x\in[\ell,u]}\min_{p\in\mathcal K}q_p(x)
=\min_{x\in[\ell,u]}\underline q_{\mathcal K}(x).
}
\]

Esta é uma minimização conjunta \(\min_p\min_x\). Não é o problema distinto \(\min_x\max_p q_p(x)\).

## 5. Oráculo local robusto sem enumeração de vértices

Para \(I_i=[a_i,b_i]\), defina:

\[
m_i=\frac{a_i+b_i}{2},\qquad h_i=b_i-a_i.
\]

Para p fixo, o limite local quadrático é:

\[
L_i(p)=\min\left\{
q_p(a_i),q_p(b_i),
q_p(m_i)-\frac{Ah_i^2}{4}
\right\}.
\]

O limite robusto local é:

\[
\underline L_i=\min_{p\in\mathcal K}L_i(p).
\]

Como mínimo sobre um conjunto e mínimo entre três expressões podem ser permutados:

\[
\underline L_i=
\min\left\{
\min_{p\in\mathcal K}q_p(a_i),
\min_{p\in\mathcal K}q_p(b_i),
\min_{p\in\mathcal K}
\left[q_p(m_i)-\frac{Ah_i^2}{4}\right]
\right\}.
\]

Cada termo é linear em p. Portanto:

\[
\boxed{
\underline L_i=
\min\left\{
-\sigma_{\mathcal K}(-c(a_i)),
-\sigma_{\mathcal K}(-c(b_i)),
-\sigma_{\mathcal K}\left(-c(m_i)+\frac{h_i^2}{4}e_A\right)
\right\}.
}
\]

A expressão do terceiro termo usa o vetor de coeficientes de \(q_p(m_i)-Ah_i^2/4\). O sinal é importante: não se deve trocar a minimização por maximização nem omitir o termo de curvatura.

Para uma partição completa \(\mathcal I\):

\[
\underline L_{\mathcal I}=\min_i\underline L_i.
\]

Assim, não é necessária enumeração finita de vértices, mas é necessário resolver os três problemas lineares sobre \(\mathcal K\) com garantia suficiente.

## 6. Cota local robusta

Defina:

\[
A_{\max}=\max_{p\in\mathcal K}A.
\]

Para cada p, a cota quadrática local dá:

\[
0\le
\min_{x\in I_i}q_p(x)-L_i(p)
\le\frac{Ah_i^2}{4}
\le\frac{A_{\max}h_i^2}{4}.
\]

Tomando o mínimo sobre p, preservam-se as desigualdades:

\[
\boxed{
0\le q_{i,\mathcal K}^*-\underline L_i
\le\frac{A_{\max}h_i^2}{4},
}
\]

com:

\[
q_{i,\mathcal K}^*
=\min_{p\in\mathcal K}\min_{x\in I_i}q_p(x).
\]

A cota é determinística e condicional à validade de \(\mathcal K\), de \(A_{\max}\) e dos oráculos de otimização. Não é uma garantia probabilística.

## 7. Incumbente e certificado global

Seja S um conjunto não vazio de pontos admissíveis avaliados. Defina:

\[
\underline U_S=
\min_{x\in S}\underline q_{\mathcal K}(x)
=
\min_{x\in S}\min_{p\in\mathcal K}q_p(x).
\]

Então:

\[
\underline L_{\mathcal I}
\le q_{\mathcal K}^*
\le\underline U_S.
\]

O gap é:

\[
\underline G=\underline U_S-\underline L_{\mathcal I}\ge0.
\]

Se \(\underline G\le\varepsilon\), existe certificado de aproximação absoluta para o problema conjunto, desde que:
- os oráculos de suporte forneçam limites corretos;
- o conjunto \(\mathcal K\) contenha exatamente as possibilidades que se pretende certificar;
- a partição cubra todo o domínio;
- a incumbente seja obtida em pontos admissíveis;
- os erros numéricos sejam controlados.

Se o oráculo retorna apenas um limite inferior aproximado para cada minimização linear, esse limite pode alimentar \(\underline L_i\). Para a incumbente, é necessário um valor superior válido do objetivo em um parâmetro admissível efetivamente identificado; um limite inferior do oráculo não substitui uma solução admissível.

## 8. Exemplo: elipse de parâmetros

Considere \(C=0\) e o conjunto elíptico:

\[
\mathcal K=
\left\{(A,D,0):
\left(\frac{A-\frac34}{\frac14}\right)^2+
\left(\frac{D+\frac14}{\frac18}\right)^2\le1
\right\}.
\]

Temos \(1/2\le A\le1\), portanto \(A>0\). O conjunto tem fronteira curva e não é um poliedro.

Para qualquer x:

\[
\underline q_{\mathcal K}(x)
=\frac34x^2-\frac14x
-\sqrt{\frac1{16}x^4+\frac1{64}x^2}.
\]

A expressão decorre da minimização de uma função linear sobre uma elipse. Ela ilustra que o parâmetro minimizador depende da direção do vetor de coeficientes, que muda com x.

Considere a região inicial \(I=[-1,2]\), com \(m=1/2\) e \(h=3\).

Os três termos do limite robusto são:

\[
\min_{\mathcal K}q_p(-1)=1-\frac{\sqrt5}{8},
\]

\[
\min_{\mathcal K}q_p(2)=\frac52-\frac{\sqrt{17}}4,
\]

\[
\min_{\mathcal K}\left[q_p(1/2)-\frac{9A}{4}\right]
=-\frac{13}{8}-\frac{\sqrt{65}}{16}.
\]

Portanto:

\[
\underline L_I=
-\frac{13}{8}-\frac{\sqrt{65}}{16}.
\]

Este é um limite inferior local válido para o mínimo conjunto naquela região. Como os dois primeiros termos são positivos e o terceiro é negativo, o mínimo dos três é o terceiro termo. O exemplo não exige amostrar a elipse em uma malha nem enumerar vértices inexistentes.

Para uma incumbente, pode-se escolher um parâmetro admissível explícito, por exemplo o centro \(A=3/4,D=-1/4,C=0\), e avaliar q em um ponto admissível. Esse valor fornece um limite superior do mínimo conjunto; a otimização sobre parâmetros no ponto escolhido pode melhorar a incumbente se o minimizador admissível for certificado.

## 9. Como lidar com oráculos aproximados

Em aplicações, a função suporte pode não ter fórmula fechada. Distinguir:

1. **Oráculo exato:** retorna o mínimo linear exato ou uma representação simbólica.
2. **Oráculo certificado:** retorna intervalo \([l,u]\) que contém o ótimo.
3. **Oráculo heurístico:** retorna candidato sem garantia global.

Somente os dois primeiros podem sustentar certificado, e o segundo exige propagar a margem do intervalo. Para um limite inferior local, usar o extremo inferior garantido. Para uma incumbente, usar o valor de uma solução admissível avaliada com limite superior garantido.

Não misturar tolerância do solver com a tolerância global \(\varepsilon\).

## 10. Limitações

- Compactação garante existência de mínimos, mas não torna o oráculo computacionalmente fácil.
- Convexidade do conjunto não garante que a função suporte tenha fórmula simples.
- Conjuntos não convexos compactos também admitem minimização linear e suporte, mas podem exigir oráculos mais difíceis; a hipótese convexa facilita a estrutura operacional.
- Se \(\mathcal K\) for descrito por dados aproximados, a certificação é relativa ao conjunto modelado, não automaticamente ao sistema real.
- Se A puder ser zero ou negativo, as cotas quadráticas anteriores precisam ser reavaliadas.
- O problema \(\min_x\max_p q_p(x)\) permanece em aberto neste caderno.
- Não se afirma superioridade sobre poliedros, relaxações ou outros métodos.
- Não foram executados solver, benchmark, simulação ou validação empírica.

## 11. Testes propostos

- CVX1: verificar a função suporte da elipse contra a fórmula analítica.
- CVX2: verificar os três termos do limite local por cálculo simbólico.
- CVX3: verificar a cota \(A_{\max}h_i^2/4\) em casos racionais e algébricos.
- CVX4: verificar o intervalo limite-incumbente.
- CVX5: comparar oráculo exato, certificado e heurístico.
- CVX6: propagar intervalos de erro dos oráculos para o gap global.
- CVX7: comparar elipses, bolas e conjuntos convexos definidos por inequações quadráticas.
- CVX8: comparar conjunto correlacionado com sua caixa marginal externa.
- CVX9: verificar mudanças do parâmetro minimizador conforme x.
- CVX10: estudar conjuntos convexos não estritamente convexos e faces planas.
- CVX11: investigar o problema distinto \(\min_x\max_p q_p(x)\).
- CVX12: testar estabilidade numérica e aritmética intervalar.

**Estado:** CVX1–CVX12 propostos, não executados.

## 12. Glossário

- \(x\): variável independente.
- \(p=(A,D,C)^\mathsf T\): vetor de parâmetros.
- \(A,D,C\): coeficientes quadrático, linear e constante.
- \(\mathcal K\): conjunto compacto convexo de parâmetros admissíveis.
- \(\sigma_{\mathcal K}(y)\): função suporte do conjunto na direção y.
- \(y,c\): vetores de direção e coeficientes.
- \(c(x)=(x^2,x,1)^\mathsf T\): vetor que representa q linearmente em p.
- \(e_A=(1,0,0)^\mathsf T\): vetor que seleciona o coeficiente A.
- \(\ell,u\): extremos do domínio.
- \(I_i=[a_i,b_i]\): i-ésima região.
- \(m_i,h_i\): ponto médio e largura da região.
- \(L_i(p)\): limite local para parâmetros fixos.
- \(\underline L_i\): limite inferior local robusto.
- \(\mathcal I\): partição completa.
- \(\underline L_{\mathcal I}\): menor limite local robusto da partição.
- \(A_{\max}\): maior curvatura admissível.
- \(q_{i,\mathcal K}^*\): mínimo conjunto na região i.
- \(q_{\mathcal K}^*\): mínimo conjunto no domínio total.
- \(\underline q_{\mathcal K}(x)\): mínimo sobre parâmetros para x fixo.
- \(S\): conjunto não vazio de pontos admissíveis avaliados.
- \(\underline U_S\): incumbente inferior robusta, que atua como limite superior do mínimo global.
- \(\underline G\): gap entre incumbente e limite inferior.
- \(\varepsilon\): tolerância absoluta de certificação.
- \(\operatorname{Vert}\): conjunto de vértices, usado apenas em comparações com o caso poliedral.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathsf T\): transposição vetorial.

## 13. Integridade histórica e estado

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–054 permanecem preservados.

**Realizado:** definição do conjunto convexo compacto; função suporte; oráculo local robusto sem enumeração de vértices; cota local com \(A_{\max}\); incumbente e gap; exemplo analítico de elipse; distinção entre oráculos exatos, certificados e heurísticos.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação ou validação empírica. Não há alegação de eficiência superior ou generalização para problemas robustos de outra ordem.

## 14. Próxima etapa

Investigar como obter certificados quando o conjunto convexo é descrito implicitamente e o oráculo de suporte retorna apenas intervalos numéricos. Desenvolver regras de propagação rigorosa de erros para limites locais, incumbentes e gap global, sem transformar um resultado aproximado em certificado exato.
