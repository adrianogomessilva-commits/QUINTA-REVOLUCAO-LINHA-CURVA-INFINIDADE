# Caderno Técnico Experimental 050
## Subdivisão adaptativa e redução certificada do gap em relaxação bilinear

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 043–049  
**Natureza:** dedução algébrica, oráculo quadrático e comparação racional de partições  
**Status:** cálculos analíticos reproduzidos; testes automatizados não executados.

---

## 1. Objetivo

O Caderno 049 mostrou que, para coeficiente bilinear negativo, a relaxação pode ser muito fraca mesmo em um domínio afim unidimensional. Este caderno investiga como subdividir o intervalo para reduzir a folga entre:
- limite inferior fornecido pela relaxação;
- valor de uma solução admissível da função original;
- mínimo exato conhecido por um oráculo quadrático.

A subdivisão não altera a função original nem o domínio total: apenas substitui uma caixa ampla por uma cobertura de subintervalos.

## 2. Instância racional de referência

Mantemos o contraexemplo do Caderno 049:

\[
x\in[-1,2],\qquad
\theta=-\frac12x+\frac14,\qquad
q(x,\theta)=-x\theta.
\]

A função original reduz-se a:

\[
q(x)=\frac12x^2-\frac14x
=\frac12\left(x-\frac14\right)^2-\frac1{32}.
\]

Logo, por minimização quadrática exata:

\[
x^*=\frac14,\qquad \theta^*=\frac18,\qquad q^*=-\frac1{32}.
\]

O ponto é admissível e fornece incumbente \(U_{inc}=-1/32\).

## 3. Oráculo local de McCormick em um subintervalo

Considere um subintervalo arbitrário \([a,b]\subseteq[-1,2]\), com \(a<b\). Os limites exatos de \(\theta\) são:

\[
\theta_L=-\frac b2+\frac14,\qquad
\theta_U=-\frac a2+\frac14.
\]

Para \(z=x\theta\), as duas cotas superiores de McCormick, depois de impor a relação afim, são:

\[
z\le -\left(b-\frac14\right)x+\frac{b^2}{2},
\]

\[
z\le -\left(a-\frac14\right)x+\frac{a^2}{2}.
\]

A envoltória superior é o mínimo dessas duas retas. Elas se cruzam em:

\[
m=\frac{a+b}{2}.
\]

O maior valor permitido para z nessa envoltória ocorre no cruzamento. Definindo \(f(x)=-x^2/2+x/4=x\theta\), esse valor é:

\[
z_{\max}^{MC}(a,b)=f(m)+\frac{(b-a)^2}{8}.
\]

Como o objetivo é minimizar \(-z\), o limite inferior local exato do LP de McCormick é:

\[
\boxed{L(a,b)=-f(m)-\frac{(b-a)^2}{8}}.
\]

Essa expressão é um limite inferior válido para o mínimo original no subintervalo. Não é, em geral, o mínimo verdadeiro do subintervalo.

## 4. Partição do domínio

Seja uma partição:

\[
\mathcal I=\{[a_j,b_j]\}_{j=1}^{N},
\]

com cobertura completa de [-1,2], interiores disjuntos e subintervalos fechados que compartilham apenas fronteiras.

O limite global da relaxação subdividida é:

\[
L_{\mathcal I}=\min_{1\le j\le N}L(a_j,b_j).
\]

O gap global é:

\[
G_{\mathcal I}=U_{inc}-L_{\mathcal I}.
\]

Como cada região cobre uma parte do domínio original e cada limite local é válido, \(L_{\mathcal I}\le q^*\le U_{inc}\). Portanto \(G_{\mathcal I}\ge0\).

## 5. Comparação de partições uniformes

Para N subintervalos uniformes, a largura é \(h=3/N\). Os limites abaixo foram obtidos pela expressão racional local, sem solver numérico:

| N | Largura h | Limite global \(L_{\mathcal I}\) | Gap \(G_{\mathcal I}\) |
|---:|---:|---:|---:|
| 1 | 3 | \(-9/8\) | \(35/32\) |
| 2 | \(3/2\) | \(-3/16\) | \(5/32\) |
| 3 | 1 | \(-1/8\) | \(3/32\) |
| 4 | \(3/4\) | \(-3/32\) | \(1/16\) |
| 6 | \(1/2\) | \(-1/16\) | \(1/32\) |
| 12 | \(1/4\) | \(-1/32\) | 0 |

O caso N=12 fecha o gap porque \(x^*=1/4\) coincide com uma fronteira da partição. A conclusão não é que 12 seja um número universalmente necessário: é uma propriedade desta instância e desta malha.

## 6. Partição assimétrica orientada pelo oráculo

Considere a partição assimétrica:

\[
[-1,1/4]\cup[1/4,2].
\]

O ponto crítico exato \(x^*=1/4\) é fronteira comum. Em cada intervalo, o limite local coincide com o mínimo original global:

\[
L(-1,1/4)=L(1/4,2)=-\frac1{32}.
\]

Assim:

\[
L_{\mathcal I}=-\frac1{32}=q^*,
\qquad G_{\mathcal I}=0.
\]

A partição assimétrica alcança o mesmo certificado com duas regiões, enquanto a partição uniforme apresentada precisou de doze regiões para alinhar uma fronteira ao ponto crítico.

Isso demonstra o valor potencial de uma subdivisão informada por um oráculo, mas não autoriza assumir que o ponto crítico estará conhecido em problemas gerais.

## 7. Regra adaptativa candidata

Um procedimento exploratório pode:
1. obter incumbente admissível pela função original;
2. calcular limites inferiores locais em cada região;
3. identificar a região com menor limite (a mais crítica para o certificado);
4. subdividir essa região, ou a região com maior estimativa de erro local;
5. atualizar os limites e o gap global;
6. parar somente quando um critério de certificação for satisfeito ou declarar orçamento esgotado.

Para a instância quadrática deste caderno, o oráculo fornece o minimizador \(x^*=1/4\). Em problemas gerais, uma heurística pode estimar uma região crítica, mas a escolha da região não deve ser tratada como prova.

A regra de subdivisão deve preservar cobertura, não descartar regiões sem certificado de inviabilidade e recalcular limites com os extremos locais corretos.

## 8. Limite de erro local nesta instância

Como:

\[
q(x)=q^*+\frac12(x-x^*)^2,
\]

e:

\[
L(a,b)=q(m)-\frac{(b-a)^2}{8},
\]

segue:

\[
L(a,b)-q^*
=\frac12(m-x^*)^2-\frac{(b-a)^2}{8}.
\]

Se \(x^*\in[a,b]\), então \(|m-x^*|\le(b-a)/2\), logo:

\[
-\frac{(b-a)^2}{8}
\le L(a,b)-q^*\le0.
\]

Portanto, para uma região que contém o minimizador, a folga local é limitada por \(h^2/8\), com \(h=b-a\). Essa cota é específica da quadrática de curvatura \(1/2\) deste exemplo; não é uma taxa universal para toda função bilinear ou todo domínio.

## 9. Conclusões

1. A subdivisão reduz a folga nesta instância.
2. Partições uniformes podem desperdiçar regiões onde o limite local já é pouco crítico.
3. Uma partição assimétrica que posiciona o minimizador na fronteira fecha o gap neste exemplo.
4. Um oráculo exato pode orientar a partição em problemas simples; em casos gerais, a região crítica pode ser apenas estimada.
5. O fechamento do gap é certificado apenas quando o limite global e uma incumbente admissível coincidem, ou satisfazem a tolerância declarada.
6. Redução observada em exemplos não prova término finito para todos os problemas.

## 10. Testes propostos

- SUB1: verificar a fórmula \(L(a,b)\) em subintervalos racionais.
- SUB2: confirmar cobertura e ausência de lacunas em partições uniformes.
- SUB3: reproduzir a tabela N=1,2,3,4,6,12.
- SUB4: reproduzir a partição assimétrica [-1,1/4] e [1/4,2].
- SUB5: confirmar \(G_{\mathcal I}\ge0\) em partições racionais válidas.
- SUB6: comparar subdivisão uniforme e orientada pelo oráculo.
- SUB7: verificar a cota local \(h^2/8\) quando o minimizador está no subintervalo.
- SUB8: testar minimizador fora de um subintervalo e impedir uso indevido da cota condicionada.
- SUB9: verificar atualização do limite global após subdivisão.
- SUB10: verificar que orçamento esgotado resulta em “não certificado”.

**Estado:** SUB1–SUB10 propostos, não executados automaticamente.

## 11. Glossário

- \(x\): variável independente.
- \(\theta\): variável afim correlacionada a x.
- \(z\): variável auxiliar que representa o produto \(x\theta\).
- \(a,b\): extremos de um subintervalo.
- \(m\): ponto médio \((a+b)/2\).
- \(N\): número de subintervalos.
- \(h\): largura de um subintervalo uniforme ou local.
- \(f(x)\): produto original \(x\theta\) após substituição.
- \(q(x)\): função objetivo original reduzida.
- \(q^*\): mínimo global exato da função original.
- \(x^*,\theta^*\): ponto minimizador e valor correlacionado.
- \(z_{\max}^{MC}\): maior valor permitido pela envoltória superior de McCormick no subintervalo.
- \(L(a,b)\): limite inferior local.
- \(\mathcal I\): partição do domínio.
- \(L_{\mathcal I}\): limite inferior global obtido pela partição.
- \(U_{inc}\): valor da função original em ponto admissível.
- \(G_{\mathcal I}\): gap entre incumbente e limite global.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb Q,\mathbb R\): conjuntos dos números racionais e reais.

## 12. Limitações e integridade histórica

A análise é de uma variável, uma relação afim decrescente, produto puro com coeficiente negativo, intervalo compacto e limites exatos. A cota local \(h^2/8\) depende da curvatura desta instância. Não foi demonstrada taxa universal de convergência nem término finito geral.

**Realizado:** dedução algébrica do limite local; comparação exata de seis partições uniformes; exemplo assimétrico com gap zero; cálculo do limite de erro condicionado à presença do minimizador no subintervalo.

**Não realizado:** testes automatizados, implementação, solver, benchmark computacional, simulação ou validação com dados reais.

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–049 permanecem preservados.

## 13. Próxima etapa

Generalizar a análise local para \(q(x)=\gamma(\alpha x^2+\beta x)+Bx+C\), separando curvatura, posição do minimizador e sinal de \(\gamma\). Investigar critérios de subdivisão que não dependam de conhecer previamente o minimizador exato.
