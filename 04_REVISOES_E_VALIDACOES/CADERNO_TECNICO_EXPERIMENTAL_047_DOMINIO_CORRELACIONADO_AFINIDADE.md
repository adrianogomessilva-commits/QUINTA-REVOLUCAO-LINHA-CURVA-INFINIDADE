# Caderno Técnico Experimental 047
## Domínio correlacionado afim: oráculo quadrático e relaxação de McCormick

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 040–046  
**Natureza:** dedução matemática exata e instância racional de referência  
**Status:** resultados derivados analiticamente; testes automatizados não executados.

---

## 1. Pergunta de investigação

Os Cadernos 045–046 estudaram principalmente a correlação diagonal \(\theta=x\). Este caderno altera a geometria do domínio para uma relação afim não diagonal:

\[
\theta=\alpha x+\beta.
\]

A pergunta é: quais resultados continuam válidos quando a inclinação e o deslocamento da relação mudam? A resposta deve separar o mínimo da função original, o limite inferior da relaxação e o gap que permanece após subdivisão.

## 2. Modelo geral e redução a uma quadrática

Considere \(x\in[\ell,u]\), \(\alpha,\beta\in\mathbb Q\) e:

\[
\theta=\alpha x+\beta,
\qquad
q(x,\theta)=a x\theta+b x+c\theta+d,
\]

com \(a,b,c,d\in\mathbb Q\). Substituindo a restrição afim:

\[
q(x,\alpha x+\beta)=A x^2+B x+C,
\]

onde:

\[
A=a\alpha,\qquad
B=a\beta+b+c\alpha,\qquad
C=c\beta+d.
\]

A redução é exata no domínio original. Portanto, o oráculo do mínimo pode ser obtido pela análise de uma função quadrática em intervalo fechado.

### 2.1 Oráculo analítico

Se \(A>0\), o minimizador é o ponto crítico projetado no intervalo:

\[
x^*=\min\{u,\max\{\ell,-B/(2A)\}\},
\qquad q^*=Ax^{*2}+Bx^*+C.
\]

Se \(A<0\), a função é côncava e:

\[
q^*=\min\{A\ell^2+B\ell+C,\ Au^2+Bu+C\}.
\]

Se \(A=0\), a função é afim: o mínimo está em uma extremidade conforme o sinal de B; se \(B=0\), é constante em todo o intervalo.

Essas expressões são o oráculo independente para conferir limites de relaxação em instâncias unidimensionais com relação afim.

## 3. Caixa externa e relaxação de McCormick

Defina:

\[
x_L=\ell,\quad x_U=u,\quad
\theta_L=\min(\alpha\ell+\beta,\alpha u+\beta),\quad
\theta_U=\max(\alpha\ell+\beta,\alpha u+\beta).
\]

Introduza \(z=x\theta\). A relaxação de McCormick na caixa externa é:

\[
\begin{aligned}
z&\ge x_L\theta+\theta_Lx-x_L\theta_L,\\
z&\ge x_U\theta+\theta_Ux-x_U\theta_U,\\
z&\le x_U\theta+\theta_Lx-x_U\theta_L,\\
z&\le x_L\theta+\theta_Ux-x_L\theta_U.
\end{aligned}
\]

A restrição correlacionada \(\theta=\alpha x+\beta\) deve permanecer no problema relaxado. A caixa externa não substitui o domínio correlacionado: ela apenas fornece limites válidos para as desigualdades de McCormick.

Depois da substituição da relação afim, as duas desigualdades inferiores são funções afins de x; as duas superiores também. Para \(a>0\), o objetivo minimizado usa o menor z permitido, isto é, o máximo das duas cotas inferiores. Para \(a<0\), usa o maior z permitido, isto é, o mínimo das duas cotas superiores. Para \(a=0\), o termo bilinear não contribui ao objetivo.

Assim, nesta dimensão, o limite da relaxação pode ser calculado por minimização de uma função linear por partes em \([\ell,u]\), verificando os extremos do intervalo e os pontos de interseção admissíveis das retas ativas. Não se deve confundir esse limite com o mínimo da função original.

## 4. Instância racional não diagonal

Escolha:

\[
x\in[-1,1],\qquad
\theta=\frac12x+\frac14,\qquad
q(x,\theta)=x\theta.
\]

Logo:

\[
q(x,\theta)=\frac12x^2+\frac14x.
\]

O ponto crítico é \(x^*=-1/4\), pertencente ao intervalo. O mínimo exato é:

\[
q^*=\frac12\left(\frac1{16}\right)-\frac1{16}
=-\frac1{32}.
\]

A faixa de \(\theta\) é \([-1/4,3/4]\).

### 4.1 Relaxação na caixa inicial

As duas cotas inferiores de McCormick, após impor \(\theta=x/2+1/4\), tornam-se:

\[
z\ge-\frac34x-\frac12,
\qquad
z\ge\frac54x-\frac12.
\]

O menor valor da envoltória inferior ocorre na interseção das duas retas, em \(x=0\), com \(z=-1/2\). Portanto:

\[
L_{\mathrm{raiz}}=-\frac12
\le q^*=-\frac1{32}.
\]

O limite é válido, mas fraco. A diferença entre o mínimo exato e o limite inferior é \(15/32\).

### 4.2 Subdivisão em duas regiões

Divida o intervalo em \([-1,0]\) e \([0,1]\), preservando em cada filho a relação \(\theta=x/2+1/4\).

No filho esquerdo, a faixa de \(\theta\) é \([-1/4,1/4]\). As cotas inferiores reduzem-se a:

\[
z\ge-\frac34x-\frac12,
\qquad z\ge\frac14x.
\]

A interseção ocorre em \(x=-1/2\), com limite local:

\[
L_1=-\frac18.
\]

No filho direito, a faixa de \(\theta\) é \([1/4,3/4]\). As cotas inferiores são:

\[
z\ge\frac14x,
\qquad z\ge\frac54x-\frac12.
\]

A interseção ocorre em \(x=1/2\), com limite local:

\[
L_2=\frac18.
\]

Como os dois filhos cobrem integralmente o intervalo original:

\[
L_{\mathrm{global}}=\min(L_1,L_2)=-\frac18.
\]

O ponto original admissível \(x=-1/4\), \(\theta=1/8\), fornece:

\[
U_{\mathrm{inc}}=q\left(-\frac14,\frac18\right)=-\frac1{32}.
\]

Portanto:

\[
-\frac18\le q^* \le-\frac1{32},
\qquad
G=U_{\mathrm{inc}}-L_{\mathrm{global}}=\frac3{32}.
\]

A subdivisão melhora o limite de \(-1/2\) para \(-1/8\), mas não fecha o gap. O resultado permanece corretamente classificado como não certificado em exatidão.

## 5. Comparação com a relação diagonal

| Propriedade | Relação diagonal | Relação afim deste exemplo |
|---|---|---|
| Restrição | \(\theta=x\) | \(\theta=x/2+1/4\) |
| Domínio de x | \([-1,1]\) | \([-1,1]\) |
| Faixa de \(\theta\) | \([-1,1]\) | \([-1/4,3/4]\) |
| Função reduzida | depende de \(x^2\) e x | \(x^2/2+x/4\) |
| Mínimo exato | conforme parâmetros | \(-1/32\) |
| Limite na raiz | depende da família | \(-1/2\) |
| Limite após dois filhos | depende da família | \(-1/8\) |
| Gap após subdivisão | não universal | \(3/32\) |

A estrutura geral de McCormick e a necessidade de manter a correlação continuam válidas. Os valores e a qualidade do limite, porém, dependem de \(\alpha,\beta\), dos coeficientes, do intervalo e da partição.

## 6. Conclusões delimitadas

1. Uma relação afim não diagonal transforma a função bilinear em uma quadrática unidimensional cuja solução exata pode ser calculada independentemente.
2. Os limites de McCormick continuam sendo limites externos válidos quando a relação afim é preservada no problema relaxado e os limites da caixa são corretos.
3. A caixa externa pode introduzir folga: o limite da relaxação não precisa coincidir com o mínimo sobre a reta correlacionada.
4. A subdivisão melhora o limite neste exemplo racional, mas duas regiões não bastam para certificar o mínimo exato.
5. O resultado não estabelece uma taxa universal de convergência nem garante encerramento finito para qualquer tolerância.
6. A relação diagonal é apenas um caso particular da família afim; não se deve transferir seus resultados numéricos a outras inclinações e deslocamentos.

## 7. Testes de referência futuros

- AFF1: conferir a redução \(A=a\alpha\), \(B=a\beta+b+c\alpha\), \(C=c\beta+d\).
- AFF2: comparar o oráculo quadrático com avaliação direta nos extremos e ponto crítico.
- AFF3: verificar os limites de \(\theta\) para \(\alpha\) positivo, negativo e zero.
- AFF4: conferir as quatro desigualdades de McCormick na caixa externa.
- AFF5: confirmar o limite da raiz \(-1/2\) no exemplo racional.
- AFF6: confirmar os limites locais \(-1/8\) e \(1/8\).
- AFF7: verificar cobertura exata dos filhos \([-1,0]\cup[0,1]=[-1,1]\).
- AFF8: conferir o enquadramento \(-1/8\le-1/32\le-1/32\), distinguindo limite e incumbente.
- AFF9: testar \(\alpha<0\) e \(\alpha=0\) em exemplos racionais adicionais.
- AFF10: comparar partições assimétricas e subdivisões sucessivas.

**Estado:** AFF1–AFF10 propostos, não executados automaticamente.

## 8. Glossário

- \(x\): variável independente real.
- \(\theta\): variável correlacionada a x pela relação afim.
- \(\alpha\): inclinação da relação afim.
- \(\beta\): deslocamento/intercepto da relação afim.
- \(a,b,c,d\): coeficientes racionais da função bilinear-afim.
- \(q(x,\theta)\): função objetivo original.
- \(A,B,C\): coeficientes da quadrática reduzida; não confundir com os coeficientes originais em minúsculas.
- \(\ell,u\): limites inferior e superior do intervalo de x.
- \(x_L,x_U\): limites da caixa para x.
- \(\theta_L,\theta_U\): limites externos para \(\theta\).
- \(z\): variável auxiliar que representa o produto \(x\theta\) no problema original e é relaxada pelas desigualdades de McCormick.
- \(x^*\): ponto minimizador da função original.
- \(q^*\): mínimo exato da função original no domínio correlacionado.
- \(L_{\mathrm{raiz}}\): limite inferior da relaxação na caixa inicial.
- \(L_1,L_2\): limites inferiores das duas regiões filhas.
- \(L_{\mathrm{global}}\): menor limite inferior entre todas as folhas factíveis da partição final.
- \(U_{\mathrm{inc}}\): valor da função original em ponto admissível, usado como limite superior.
- \(G\): gap entre incumbente e limite inferior global.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb Q,\mathbb R\): conjuntos dos números racionais e reais.
- \(\cup\): união de conjuntos.
- AFF1–AFF10: identificadores de testes de referência propostos.

## 9. Integridade e estado

Este caderno amplia os Cadernos 042–046 para uma relação afim não diagonal. Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–046 permanecem preservados.

**Realizado:** redução algébrica geral a uma quadrática; especificação das cotas de McCormick; exemplo racional com mínimo exato, limites na raiz e nos filhos, incumbente e gap.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação, dados reais ou validação empírica.

## 10. Próxima etapa

Investigar famílias com diferentes sinais de \(\alpha\), diferentes deslocamentos \(\beta\), intervalos não simétricos e partições assimétricas. Em seguida, comparar os limites com o oráculo quadrático em uma matriz de casos racionais, sem pressupor que uma partição específica seja ótima.
