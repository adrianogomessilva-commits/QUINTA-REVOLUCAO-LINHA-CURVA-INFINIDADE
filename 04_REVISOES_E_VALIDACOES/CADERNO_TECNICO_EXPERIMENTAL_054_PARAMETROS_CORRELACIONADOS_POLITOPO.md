# Caderno Técnico Experimental 054
## Parâmetros correlacionados: conjunto poliedral e limites locais certificados

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 051–053  
**Natureza:** dedução analítica condicionada e exemplo racional  
**Status:** formalização matemática documentada; testes computacionais não executados.

---

## 1. Questão central

O Caderno 053 considerou A incerto em um intervalo, mantendo D e C fixos. Isso não representa situações em que os parâmetros são dependentes: por exemplo, uma combinação de A e D pode ser admissível apenas quando C assume uma faixa compatível.

Neste caderno, os parâmetros são tratados como um vetor conjunto pertencente a um poliedro. Não se formam combinações independentes que violem as relações declaradas.

## 2. Modelo e conjunto admissível

Considere:

\[
q_p(x)=Ax^2+Dx+C,\qquad x\in[\ell,u],
\]

\[
p=(A,D,C)^\mathsf T\in\mathcal P,
\]

onde \(\mathcal P\subset\mathbb R^3\) é um poliedro compacto não vazio:

\[
\mathcal P=\{p:Hp\le g,\; Ep=f\}.
\]

As igualdades podem ser omitidas quando não necessárias. Exige-se:

\[
A\ge A_->0\quad\text{para todo }p\in\mathcal P.
\]

O poliedro representa as combinações conjuntas admissíveis. Restrições de correlação ou dependência precisam estar efetivamente codificadas em H, g, E e f; não podem ser apenas descritas em palavras.

Assume-se que \(\mathcal P\) é limitado e que seus vértices podem ser enumerados ou otimizados com certificado. Se a representação tiver redundâncias, isso não altera o conjunto, mas pode afetar o custo de cálculo.

## 3. Problema robusto definido

O problema estudado é:

\[
q_{\mathcal P}^*=
\min_{p\in\mathcal P}\min_{x\in[\ell,u]}q_p(x).
\]

Este é o mínimo conjunto sobre parâmetros admissíveis e domínio. Não é o problema de decisão \(\min_x\max_{p\in\mathcal P}q_p(x)\), nem uma garantia para todos os parâmetros em cada x.

Para qualquer x fixo, \(q_p(x)\) é uma função linear de p. O mínimo de uma função linear sobre um poliedro compacto é atingido em pelo menos um vértice. Como o conjunto de vértices \(\operatorname{Vert}(\mathcal P)\) é finito:

\[
\boxed{
q_{\mathcal P}^*=
\min_{v\in\operatorname{Vert}(\mathcal P)}
\min_{x\in[\ell,u]}q_v(x).
}
\]

Assim, a dependência entre A, D e C é respeitada: só se avaliam vetores de parâmetros que pertencem ao conjunto conjunto admissível, e não os vértices de uma caixa independente que pode conter combinações proibidas.

## 4. Oráculo local robusto

Para uma região \(I_i=[a_i,b_i]\), defina:

\[
m_i=\frac{a_i+b_i}{2},\qquad h_i=b_i-a_i.
\]

Para cada parâmetro p, o oráculo local é:

\[
L_i(p)=\min\left\{
q_p(a_i),q_p(b_i),
q_p(m_i)-\frac{Ah_i^2}{4}
\right\}.
\]

O limite robusto local é:

\[
\underline L_i=\min_{p\in\mathcal P}L_i(p).
\]

Cada um dos três termos é linear em p:
- \(q_p(a_i)=Aa_i^2+Da_i+C\);
- \(q_p(b_i)=Ab_i^2+Db_i+C\);
- \(q_p(m_i)-Ah_i^2/4=A(m_i^2-h_i^2/4)+Dm_i+C\).

Portanto, cada termo atinge seu mínimo em algum vértice do poliedro. Logo:

\[
\boxed{
\underline L_i=
\min_{v\in\operatorname{Vert}(\mathcal P)}
\min\left\{
q_v(a_i),q_v(b_i),
q_v(m_i)-\frac{A_vh_i^2}{4}
\right\}.
}
\]

É necessário minimizar conjuntamente sobre p e sobre as três alternativas do oráculo. Não se deve montar uma caixa independente com os mínimos e máximos marginais de A, D e C: isso pode criar vetores que não pertencem a \(\mathcal P\) e produzir limites excessivamente fracos ou representar outro problema.

Para uma partição completa \(\mathcal I\):

\[
\underline L_{\mathcal I}=\min_i\underline L_i.
\]

## 5. Cota de erro local com curvatura limitada

Defina:

\[
A_{\max}=\max_{p\in\mathcal P}A.
\]

Para cada p, a hipótese \(A>0\) permite aplicar o oráculo quadrático local. Em cada região:

\[
0\le
\min_{x\in I_i}q_p(x)-L_i(p)
\le\frac{Ah_i^2}{4}
\le\frac{A_{\max}h_i^2}{4}.
\]

Tomando os mínimos sobre p, obtém-se:

\[
\boxed{
0\le q_{i,\mathcal P}^*-\underline L_i
\le\frac{A_{\max}h_i^2}{4},
}
\]

onde:

\[
q_{i,\mathcal P}^*=
\min_{p\in\mathcal P}\min_{x\in I_i}q_p(x).
\]

A cota é determinística e condicional à validade do poliedro e do limite \(A_{\max}\). Não é intervalo de confiança nem estimativa probabilística.

## 6. Incumbente e certificado global

Seja S um conjunto não vazio de pontos admissíveis avaliados dentro de \([\ell,u]\). Para cada x, minimize sobre o conjunto conjunto de parâmetros:

\[
\underline q_{\mathcal P}(x)=\min_{p\in\mathcal P}q_p(x).
\]

Defina:

\[
\underline U_S=\min_{x\in S}\underline q_{\mathcal P}(x),
\]

\[
\underline G=\underline U_S-\underline L_{\mathcal I}.
\]

Como S é subconjunto do domínio:

\[
\underline L_{\mathcal I}
\le q_{\mathcal P}^*
\le\underline U_S,
\qquad \underline G\ge0.
\]

Se \(\underline G\le\varepsilon\), obtém-se certificado de aproximação absoluta para o problema \(\min_{p\in\mathcal P}\min_xq_p(x)\), condicionado à correção do poliedro, da enumeração/otimização de seus vértices e dos cálculos numéricos.

A minimização \(\underline q_{\mathcal P}(x)\) também é um programa linear em p para x fixo. Se for resolvida por solver, o certificado do solver deve ser preservado; não basta registrar apenas o valor aproximado.

## 7. Exemplo racional de dependência

Considere o conjunto admissível como o segmento:

\[
\mathcal P=\operatorname{conv}\{v_1,v_2\},
\]

\[
v_1=\left(\frac12,-\frac14,0\right),\qquad
v_2=\left(1,-\frac12,\frac18\right).
\]

Os parâmetros variam juntos ao longo do segmento. Não são permitidas combinações arbitrárias entre os intervalos marginais.

O domínio é:

\[
x\in[-1,2].
\]

Nos dois vértices:

\[
q_{v_1}(x)=\frac12x^2-\frac14x,
\]

\[
q_{v_2}(x)=x^2-\frac12x+\frac18.
\]

Como o objetivo é linear em p para x fixo, o mínimo sobre o segmento é atingido em um dos dois vértices. O mínimo global do primeiro vértice ocorre em \(x=1/4\), com valor \(-1/32\). O segundo tem mínimo \(1/16\), também em \(x=1/4\). Portanto:

\[
q_{\mathcal P}^*=-\frac1{32}.
\]

### Limite inicial

Para \(I=[-1,2]\), \(m=1/2\) e \(h=3\).

No vértice \(v_1\), os três candidatos do oráculo são:

\[
q_{v_1}(-1)=\frac34,\quad
q_{v_1}(2)=\frac32,\quad
q_{v_1}(1/2)-\frac{(1/2)9}{4}=-\frac98.
\]

No vértice \(v_2\):

\[
q_{v_2}(-1)=\frac{13}{8},\quad
q_{v_2}(2)=\frac{25}{8},\quad
q_{v_2}(1/2)-\frac{9}{4}=-\frac{17}{8}.
\]

Assim:

\[
\underline L_I=-\frac{17}{8}.
\]

Avalie o ponto admissível \(x=1/4\). Os valores nos vértices são \(-1/32\) e \(1/16\); o mínimo sobre o segmento é \(-1/32\). Logo:

\[
\underline U_S=-\frac1{32},
\qquad
\underline G=\frac{67}{32}.
\]

O intervalo inicial certificado é, portanto:

\[
-\frac{17}{8}\le q_{\mathcal P}^*\le-\frac1{32}.
\]

A largura do intervalo é \(67/32\). O exemplo mostra uma garantia válida, mas inicialmente conservadora. Subdivisão e avaliações adicionais podem apertar o intervalo.

## 8. Por que a caixa independente pode falhar

A caixa marginal construída separadamente a partir dos intervalos de A, D e C conteria, em geral, combinações além do segmento \(\mathcal P\). Essas combinações artificiais podem alterar o mínimo e enfraquecer o limite. O problema não é usar intervalos em si; é perder as restrições conjuntas que definem quais combinações são possíveis.

Se a dependência verdadeira não for conhecida, não se deve inventá-la. Uma caixa independente pode ser usada como aproximação conservadora declarada, mas o resultado se refere à caixa ampliada, não necessariamente ao conjunto real de parâmetros.

## 9. Procedimento operacional

1. Documentar a origem de cada restrição do conjunto \(\mathcal P\).
2. Verificar não vacuidade, limitação e \(A\ge A_->0\).
3. Enumerar os vértices com método exato ou obter certificados de otimização linear equivalentes.
4. Calcular \(A_{\max}\).
5. Em cada região, calcular \(\underline L_i\) por minimização dos três termos lineares sobre \(\mathcal P\).
6. Obter incumbentes por minimização linear sobre \(\mathcal P\) em pontos admissíveis.
7. Calcular o gap global.
8. Subdividir mantendo cobertura integral do domínio.
9. Preservar restrições, dados, precisão, solver, versões e certificados.
10. Parar somente quando o gap satisfizer a tolerância pré-especificada; caso contrário, registrar “não certificado”.

## 10. Limitações

- O resultado depende da correção do conjunto \(\mathcal P\); um poliedro mal especificado certifica o conjunto errado.
- O exemplo usa dois vértices e não demonstra eficiência para poliedros grandes.
- A enumeração explícita de vértices pode ser cara; otimização linear com certificados pode ser preferível.
- A dependência real pode ser não linear ou não poliedral. Uma aproximação poliedral exige justificar se é interna, externa ou exata.
- Se o conjunto for não compacto, vazio ou não tiver limite inferior positivo para A, as conclusões precisam ser revistas.
- Se D e C também variarem com x ou houver incerteza funcional, este modelo não basta.
- Não se demonstrou superioridade da regra híbrida do Caderno 052, complexidade ótima ou término finito geral.
- Erros de arredondamento devem ser limitados separadamente, preferencialmente com aritmética intervalar ou precisão dirigida.

## 11. Testes propostos

- POL1: confirmar que os vértices enumerados satisfazem todas as restrições.
- POL2: comparar minimização linear em \(\mathcal P\) com enumeração de vértices em instâncias pequenas.
- POL3: verificar o limite local robusto por cálculo racional exato.
- POL4: verificar \(0\le q_{i,\mathcal P}^*-\underline L_i\le A_{\max}h_i^2/4\).
- POL5: verificar o intervalo global limite-incumbente.
- POL6: comparar poliedro correlacionado com caixa marginal ampliada e quantificar a perda de precisão.
- POL7: testar poliedros com segmentos, polígonos e politopos tridimensionais.
- POL8: testar restrições redundantes e igualdade linear.
- POL9: verificar preservação de cobertura em subdivisões.
- POL10: auditar tolerâncias e certificados de solver.
- POL11: testar aproximações externas e internas de conjuntos não poliedrais.
- POL12: tentar refutar a extensão da cota quando \(A\) não é estritamente positivo.

**Estado:** POL1–POL12 propostos, não executados.

## 12. Glossário

- \(x\): variável independente.
- \(A,D,C\): parâmetros quadrático, linear e constante.
- \(p=(A,D,C)^\mathsf T\): vetor de parâmetros.
- \(\mathcal P\): conjunto poliedral conjunto de parâmetros admissíveis.
- \(H,g\): matriz e vetor das desigualdades do poliedro.
- \(E,f\): matriz e vetor das igualdades opcionais.
- \(\operatorname{Vert}(\mathcal P)\): conjunto dos vértices de \(\mathcal P\).
- \(\operatorname{conv}\): envoltória convexa.
- \(\ell,u\): extremos do domínio de x.
- \(I_i=[a_i,b_i]\): região i da partição.
- \(m_i,h_i\): ponto médio e largura da região.
- \(q_p(x)\): função objetivo para o vetor p.
- \(L_i(p)\): limite local para parâmetros fixos.
- \(\underline L_i\): limite inferior local robusto.
- \(\underline L_{\mathcal I}\): menor limite local robusto da partição.
- \(A_{\max}\): maior curvatura admissível no poliedro.
- \(q_{i,\mathcal P}^*\): mínimo conjunto na região i.
- \(q_{\mathcal P}^*\): mínimo conjunto no domínio total.
- \(S\): conjunto não vazio de pontos admissíveis avaliados.
- \(\underline q_{\mathcal P}(x)\): mínimo sobre parâmetros para x fixo.
- \(\underline U_S\): incumbente robusta obtida em S.
- \(\underline G\): gap entre incumbente e limite inferior.
- \(\varepsilon\): tolerância absoluta de certificação.
- \(\le,\ge\): relações de ordem.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb R^3\): espaço real tridimensional.

## 13. Integridade histórica e estado

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–053 permanecem preservados.

**Realizado:** definição do conjunto poliedral correlacionado; redução do mínimo global aos vértices; derivação do oráculo local robusto; cota de erro com \(A_{\max}\); incumbente e gap; exemplo racional com segmento de parâmetros; procedimento operacional e limitações.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação ou validação empírica. Não há alegação de superioridade universal nem de eficiência computacional.

## 14. Próxima etapa

Investigar conjuntos admissíveis não poliedrais ou descritos por restrições convexas gerais. Distinguir quando a redução aos vértices continua disponível, quando é preciso usar oráculos de otimização convexa e como manter limites certificados sem discretizar indevidamente o conjunto.
