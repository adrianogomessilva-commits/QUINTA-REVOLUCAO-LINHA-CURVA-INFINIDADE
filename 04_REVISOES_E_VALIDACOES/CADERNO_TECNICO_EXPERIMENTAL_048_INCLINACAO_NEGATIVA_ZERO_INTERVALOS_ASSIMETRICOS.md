# Caderno Técnico Experimental 048
## Inclinação negativa, inclinação nula e intervalos assimétricos no domínio afim

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 042–047  
**Natureza:** análise algébrica e exemplos racionais exatos  
**Status:** demonstrações analíticas documentadas; testes automatizados não executados.

---

## 1. Objetivo

Ampliar o estudo da relação \(\theta=\alpha x+\beta\), considerando inclinação negativa, inclinação nula e intervalo assimétrico. O propósito é identificar quando a relaxação de McCormick perde folga, quando se torna exata e quais conclusões dependem do sinal da inclinação.

A análise principal considera a minimização de \(z=x\theta\), com \(x\) em intervalo fechado e \(\theta\) determinado afimmente. Não se estendem automaticamente as conclusões a objetivos com coeficiente bilinear negativo ou a dimensões superiores.

## 2. Estrutura geral

Sejam:

\[
x\in[\ell,u],\qquad \ell<u,\qquad \theta=\alpha x+\beta.
\]

Os limites exatos de \(\theta\) são:

\[
\theta_L=\min(\alpha\ell+\beta,\alpha u+\beta),\quad
\theta_U=\max(\alpha\ell+\beta,\alpha u+\beta).
\]

O produto original reduz-se a:

\[
f(x)=x(\alpha x+\beta)=\alpha x^2+\beta x.
\]

O oráculo do mínimo é:
- se \(\alpha>0\), avaliar o ponto crítico \(x_c=-\beta/(2\alpha)\) quando pertence ao intervalo, e também as extremidades;
- se \(\alpha<0\), avaliar as duas extremidades, pois a função é côncava;
- se \(\alpha=0\), minimizar a função linear \(\beta x\) nas extremidades, ou reconhecer que é constante quando \(\beta=0\).

Essa solução analítica constitui referência independente para avaliar a relaxação.

## 3. Inclinação negativa: exatidão da relaxação inferior na raiz

Suponha \(\alpha<0\). Então:

\[
\theta_L=\alpha u+\beta,\qquad
\theta_U=\alpha\ell+\beta.
\]

Para \(z=x\theta\), as duas desigualdades inferiores de McCormick são:

\[
z\ge \ell\theta+\theta_Lx-\ell\theta_L,
\]

\[
z\ge u\theta+\theta_Ux-u\theta_U.
\]

Substituindo \(\theta=\alpha x+\beta\), ambas se reduzem à mesma reta:

\[
z\ge \alpha(\ell+u)x+\alpha\ell u.
\]

Essa reta é a corda que liga os valores de \(f(x)=\alpha x^2+\beta x\) nas extremidades \(\ell\) e \(u\). Como \(\alpha<0\), f é côncava e está acima ou sobre sua corda em todo o intervalo. Logo a desigualdade é válida.

Além disso, uma função afim atinge seu mínimo em uma das extremidades. A corda coincide com f nas duas extremidades. Portanto, o mínimo da relaxação inferior na raiz coincide com o mínimo da função original:

\[
\boxed{\min_{x\in[\ell,u]} \max\{m_1(x),m_2(x)\}
=\min_{x\in[\ell,u]}f(x)}
\]

para este problema específico \(z=x\theta\), \(\alpha<0\), com a relação afim preservada e limites exatos.

**Conclusão delimitada:** para minimizar o produto puro \(x\theta\) sob uma relação afim decrescente em uma dimensão, a relaxação inferior de McCormick na caixa inicial já fornece o mínimo exato. Isso não significa que toda variável auxiliar, objetivo com outros termos, coeficiente bilinear de sinal oposto ou modelo multidimensional terá a mesma propriedade.

## 4. Exemplo racional com intervalo assimétrico

Considere:

\[
x\in[-1,2],\qquad
\theta=-\frac12x+\frac14,\qquad
z=x\theta.
\]

O intervalo é assimétrico em torno de zero. A faixa exata de \(\theta\) é:

\[
\theta\in\left[-\frac34,\frac34\right].
\]

A função original é:

\[
f(x)=-\frac12x^2+\frac14x.
\]

Como é côncava, seu mínimo está em uma extremidade:

\[
f(-1)=-\frac34,\qquad f(2)=-\frac32.
\]

Assim:

\[
\boxed{q^*=-\frac32\quad\text{em }x=2,\ \theta=-\frac34.}
\]

As duas cotas inferiores de McCormick, depois de substituir a relação afim, são:

\[
z\ge-\frac14x-1,
\qquad
z\ge-\frac14x-1.
\]

A minimização dessa reta em \([-1,2]\) ocorre em \(x=2\), fornecendo:

\[
L_{\mathrm{raiz}}=-\frac32=q^*.
\]

Há, portanto, exatidão do limite inferior já na raiz, sem subdivisão. O ponto de extremidade \((2,-3/4)\) é também um ponto admissível que fornece incumbente \(U_{\mathrm{inc}}=-3/2\). O gap é zero.

## 5. Inclinação nula: produto com uma coordenada fixa

Se \(\alpha=0\), então \(\theta=\beta\) é constante e:

\[
z=x\theta=\beta x.
\]

Nesse caso \(\theta_L=\theta_U=\beta\). As desigualdades de McCormick colapsam para:

\[
z=\beta x.
\]

A relaxação representa exatamente o produto em todo o intervalo, e não apenas o seu mínimo. O oráculo é simplesmente:

\[
q^*=\begin{cases}
\beta\ell,&\beta>0,\\
\beta u,&\beta<0,\\
0,&\beta=0.
\end{cases}
\]

### Exemplo racional

\[
x\in[-2,1],\qquad \theta=\frac13.
\]

Então \(z=x/3\), cujo mínimo é:

\[
q^*=-\frac23\quad\text{em }x=-2.
\]

A relaxação de McCormick impõe exatamente \(z=x/3\); limite inferior, mínimo original e incumbente coincidem.

## 6. Contraste com inclinação positiva

Quando \(\alpha>0\), a função reduzida \(\alpha x^2+\beta x\) é convexa. Seu mínimo pode ocorrer no interior do intervalo. A corda entre as extremidades fica acima da função convexa, de modo que a estrutura que tornou a relaxação inferior exata no caso côncavo não se transfere diretamente.

O Caderno 047 já contém um exemplo com \(\alpha=1/2\), \(\beta=1/4\), intervalo assimétrico e gap ainda aberto após uma subdivisão. A comparação mostra que o sinal de \(\alpha\) altera a geometria e a qualidade da relaxação.

## 7. Quadro comparativo

| Inclinação | Forma da função | Resultado para \(z=x\theta\) |
|---|---|---|
| \(\alpha<0\) | Côncava | Limite inferior da raiz exato para o mínimo |
| \(\alpha=0\) | Linear ou constante | Produto representado exatamente |
| \(\alpha>0\) | Convexa | Pode haver folga; mínimo interior exige cuidado |

A tabela se refere estritamente à minimização do produto puro em uma variável com relação afim exata.

## 8. Testes de referência propostos

- NEG1: verificar a redução das duas cotas inferiores à mesma corda para \(\alpha<0\).
- NEG2: verificar que a corda coincide com o produto nas extremidades.
- NEG3: comparar o mínimo da corda e o mínimo da quadrática côncava.
- NEG4: reproduzir o exemplo \([-1,2]\), \(\theta=-x/2+1/4\).
- NEG5: confirmar o mínimo exato \(-3/2\) e gap zero.
- ZERO1: verificar o colapso das desigualdades quando \(\theta_L=\theta_U\).
- ZERO2: reproduzir \(x\in[-2,1]\), \(\theta=1/3\).
- ASYM1: testar intervalos assimétricos racionais adicionais.
- SIGN1: comparar inclinações negativas, nulas e positivas mantendo parâmetros comparáveis.
- SCOPE1: testar objetivos com termo bilinear multiplicado por coeficiente negativo, sem presumir a conclusão do caso puro.

**Estado:** NEG1–NEG5, ZERO1–ZERO2, ASYM1, SIGN1 e SCOPE1 propostos; não executados automaticamente.

## 9. Glossário

- \(x\): variável independente.
- \(\theta\): variável relacionada afimmente a x.
- \(\alpha\): inclinação da relação afim.
- \(\beta\): intercepto/deslocamento.
- \(\ell,u\): limites inferior e superior do intervalo de x.
- \(\theta_L,\theta_U\): limites exatos de theta.
- \(z\): variável auxiliar para o produto \(x\theta\).
- \(f(x)\): produto original após substituição da relação afim.
- \(m_1,m_2\): expressões afins das duas cotas inferiores de McCormick.
- \(q^*\): mínimo exato da função original.
- \(L_{\mathrm{raiz}}\): limite inferior da relaxação na caixa inicial.
- \(U_{\mathrm{inc}}\): valor da função original em ponto admissível.
- \(G\): gap entre incumbente e limite inferior.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb Q,\mathbb R\): conjuntos dos racionais e reais.
- \(\cup\): união de conjuntos.

## 10. Limitações e integridade histórica

A prova de exatidão para \(\alpha<0\) depende de: uma variável x; produto puro \(x\theta\); relação afim determinística; intervalo fechado limitado; limites exatos; minimização do produto. Não prova exatidão universal de McCormick em problemas gerais.

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–047 permanecem preservados.

**Realizado:** dedução algébrica para inclinação negativa e nula; exemplos racionais; comparação com inclinação positiva.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação, dados reais ou validação empírica.

## 11. Próxima etapa

Investigar objetivos \(q(x,\theta)=\gamma x\theta+bx+c\theta+d\) com \(\gamma\) positivo e negativo, mantendo separadas a geometria do domínio e a orientação do objetivo. Isso permitirá identificar quando a exatidão demonstrada aqui sobrevive ou falha ao mudar o sinal do coeficiente bilinear.
