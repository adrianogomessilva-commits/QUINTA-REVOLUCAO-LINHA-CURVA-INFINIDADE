# Caderno Técnico Experimental 046
## Família de oráculos racionais: curvatura, posição do mínimo e exatidão da relaxação

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 040–045  
**Natureza:** análise matemática exata de uma família parametrizada  
**Status:** resultados deduzidos analiticamente; testes automatizados não executados.

---

## 1. Pergunta de investigação

O Caderno 045 mostrou que subdividir o domínio pode fortalecer uma relaxação bilinear. Agora a pergunta é mais ampla: em quais situações a relaxação inicial já fornece o mínimo exato, e em quais perde informação?

Para responder sem depender de simulações, considera-se uma família com solução analítica conhecida, incluindo curvatura positiva e negativa, mínimos interiores e mínimos nas fronteiras.

## 2. Família de problemas

Considere:

\[
\Omega=\{(x,\theta)\in\mathbb R^2:\theta=x,\ -1\le x\le1\}
\]

e a família:

\[
q_{c,d,e}(x,\theta)=c\,x\theta+d\,x+e,
\]

onde \(c,d,e\in\mathbb Q\) são parâmetros racionais e \(\theta=x\). No domínio original:

\[
q_{c,d,e}(x,x)=c x^2+d x+e.
\]

A restrição \(\theta=x\) produz um domínio correlacionado: não se deve substituir Ω pelo quadrado independente \([-1,1]\times[-1,1]\).

## 3. Oráculo analítico para curvatura positiva

Para \(c>0\), a função reduzida é convexa. Seu minimizador irrestrito é:

\[
x_0=-\frac{d}{2c}.
\]

Restringindo a \([-1,1]\), o mínimo é:

\[
q^*=
\begin{cases}
e-\dfrac{d^2}{4c},& |d|\le2c,\\[6pt]
c-d+e,& d>2c,\\[4pt]
c+d+e,& d<-2c.
\end{cases}
\]

Assim:
- \(|d|<2c\): mínimo interior;
- \(d=2c\): mínimo na fronteira esquerda \(x=-1\);
- \(d=-2c\): mínimo na fronteira direita \(x=1\);
- \(d>2c\) ou \(d<-2c\): mínimo na fronteira correspondente.

A fórmula resulta da derivada \(2cx+d\), da posição do ponto crítico e da avaliação nas fronteiras.

## 4. Limite exato da relaxação de McCormick na caixa inicial

Introduza \(z=x\theta\), com \(-1\le x,\theta\le1\). As desigualdades de McCormick incluem:

\[
z\ge -x-\theta-1,\quad z\ge x+\theta-1,
\]

\[
z\le x-\theta+1,\quad z\le -x+\theta+1.
\]

Mantendo a correlação \(\theta=x\), a envoltória inferior é:

\[
z\ge\max(-2x-1,\,2x-1).
\]

Para \(c>0\), minimizar \(cz+dx+e\) usa esse limite inferior. O limite da relaxação na raiz é, portanto:

\[
L_{\mathrm{raiz}}=
\begin{cases}
e-c,& |d|\le2c,\\[4pt]
e+c-d,& d>2c,\\[4pt]
e+c+d,& d<-2c.
\end{cases}
\]

A expressão é obtida minimizando separadamente as duas funções afins nos semintervalos \([-1,0]\) e \([0,1]\), e comparando os mínimos.

Comparação com o oráculo:
- Se \(|d|\le2c\), a relaxação inicial fornece \(e-c\), não \(e-d^2/(4c)\). A diferença é:
  \[
  q^*-L_{\mathrm{raiz}}=c-\frac{d^2}{4c}\ge0.
  \]
  É estritamente positiva quando \(|d|<2c\).
- Se \(|d|\ge2c\), o limite da raiz coincide com o mínimo original; na fronteira, as expressões também coincidem.

Logo, nesta família, a relaxação da raiz é exata para os mínimos na fronteira e pode ser estritamente fraca para mínimos interiores.

## 5. Curvatura negativa: oráculo e relaxação

Para \(c<0\), a função reduzida é côncava. Seu mínimo no intervalo fechado ocorre em uma das extremidades:

\[
q^*=\min(q(-1),q(1))
=c+e-|d|.
\]

Na caixa inicial, as desigualdades superiores de McCormick e \(\theta=x\) dão \(z\le1\). Como \(c<0\), o menor valor relaxado usa o maior z permitido. Assim:

\[
L_{\mathrm{raiz}}=c+e-|d|=q^*.
\]

Portanto, nesta família e neste domínio diagonal, a relaxação inicial já é exata para \(c<0\). Isso é uma propriedade deste caso matemático, não uma regra universal para objetivos bilineares.

## 6. Casos racionais de referência

Todos os parâmetros abaixo são racionais e os resultados são exatos.

| Caso | \((c,d,e)\) | Função reduzida | Mínimo exato | Localização |
|---|---|---|---:|---|
| A | (1, 0, 1/4) | \(x^2+1/4\) | 1/4 | interior |
| B | (1, 1, 1) | \(x^2+x+1\) | 3/4 | interior |
| C | (1, 2, 1) | \((x+1)^2\) | 0 | fronteira esquerda |
| D | (1, 3, 3) | \(x^2+3x+3\) | 1 | fronteira esquerda |
| E | (−1, 1, 3) | \(-x^2+x+3\) | 1 | fronteira esquerda |
| F | (−1, 0, 1) | \(1-x^2\) | 0 | duas fronteiras |

### 6.1 Limites da relaxação na raiz

| Caso | \(L_{\mathrm{raiz}}\) | \(q^*\) | Exata na raiz? |
|---|---:|---:|---|
| A | −3/4 | 1/4 | não |
| B | 0 | 3/4 | não |
| C | 0 | 0 | sim |
| D | 1 | 1 | sim |
| E | 1 | 1 | sim |
| F | 0 | 0 | sim |

A tabela mostra que a curvatura e a posição do mínimo alteram a qualidade da relaxação. Nos casos A e B, o limite inferior não coincide com o ótimo; nos casos C–F, coincide.

## 7. Subdivisão do caso B: melhoria sem alegar exatidão prematura

No caso B:

\[
q(x,x)=x^2+x+1,
\qquad q^*=\frac34
\]

com mínimo em \(x=-1/2\). A raiz fornece \(L_{\mathrm{raiz}}=0\).

Dividindo em \([-1,0]\) e \([0,1]\), os limites inferiores locais da relaxação são:
- intervalo esquerdo: \(1/2\);
- intervalo direito: \(1\).

Logo:

\[
L_{\mathrm{global}}=\min(1/2,1)=1/2.
\]

O ponto admissível \(x=-1/2\) fornece incumbente:

\[
U_{\mathrm{inc}}=q(-1/2,-1/2)=\frac34.
\]

Portanto:

\[
\frac12\le q^* \le\frac34.
\]

A subdivisão melhorou o limite de 0 para \(1/2\), mas ainda não certificou o ótimo exato. Isso é importante: subdividir uma vez não garante encerramento. Novas subdivisões ou um oráculo mais forte podem ser necessários.

## 8. Conclusões delimitadas

1. Para \(c>0\), a relaxação inicial é exata quando o mínimo ocorre na fronteira desta família; pode ser fraca quando o mínimo é interior.
2. Para \(c<0\), a relaxação inicial é exata nesta família diagonal porque a função reduzida é côncava e o mínimo está nas extremidades.
3. No caso B, subdividir melhora o limite, mas não fecha o gap em uma única etapa.
4. A posição do mínimo, o sinal da curvatura e a correlação do domínio precisam ser registrados juntos.
5. Esses resultados não se transferem automaticamente a domínios correlacionados diferentes, dimensões maiores, coeficientes incertos ou funções bilineares gerais.

## 9. Testes de referência futuros

- FAM1: verificar o oráculo analítico para \(c>0\) em cada faixa de d.
- FAM2: confirmar o limite da relaxação na raiz para \(c>0\).
- FAM3: confirmar igualdade raiz–ótimo quando \(|d|\ge2c\).
- FAM4: confirmar diferença \(c-d^2/(4c)\) quando \(|d|<2c\).
- FAM5: confirmar exatidão da raiz para \(c<0\) nesta família diagonal.
- FAM6: reproduzir os seis casos racionais da tabela.
- FAM7: reproduzir os limites 1/2 e 1 no caso B subdividido.
- FAM8: verificar o enquadramento \(1/2\le3/4\) no caso B.
- FAM9: verificar que a união das caixas filhas preserva \([-1,1]\).
- FAM10: testar parâmetros na fronteira \(d=\pm2c\).

**Estado:** FAM1–FAM10 são testes propostos, não executados automaticamente.

## 10. Glossário

- \(\Omega\): conjunto de pares admissíveis.
- \(\mathbb R^2\): espaço real bidimensional.
- \(x,\theta\): variáveis reais relacionadas por \(\theta=x\).
- \(c,d,e\): parâmetros racionais; c controla a curvatura, d o termo linear e e o deslocamento vertical.
- \(q_{c,d,e}\): função objetivo parametrizada.
- \(z\): variável auxiliar para o produto \(x\theta\) na relaxação.
- \(x_0\): ponto crítico irrestrito.
- \(q^*\): mínimo da função original no domínio Ω.
- \(L_{\mathrm{raiz}}\): limite inferior fornecido pela relaxação na caixa inicial.
- \(L_{\mathrm{global}}\): menor limite inferior das folhas finais factíveis.
- \(U_{\mathrm{inc}}\): valor da função original em ponto admissível.
- \(G=U_{\mathrm{inc}}-L_{\mathrm{global}}\): gap entre incumbente e limite inferior global.
- \(\min\), \(\max\): operadores de mínimo e máximo.
- \(|d|\): valor absoluto de d.
- \(\mathbb Q\): conjunto dos números racionais.
- \(\ge,\le\): relações de desigualdade.
- \([-1,1]\), \([-1,0]\), \([0,1]\): intervalos fechados.
- FAM1–FAM10: identificadores dos testes de referência propostos.

## 11. Integridade e estado

Este caderno amplia os Cadernos 042–045 com uma família analítica parametrizada e seis casos racionais. Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–045 permanecem preservados.

**Realizado:** deduções analíticas das soluções exatas, limites de McCormick na raiz, comparação de exatidão e subdivisão de um caso.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação, dados reais ou validação empírica.

## 12. Próxima etapa

Estender o oráculo para domínios correlacionados não diagonais, por exemplo \(\theta=\alpha x+\beta\), mantendo coeficientes racionais e soluções analíticas independentes. O objetivo será identificar precisamente quais conclusões dependem da correlação especial \(\theta=x\).
