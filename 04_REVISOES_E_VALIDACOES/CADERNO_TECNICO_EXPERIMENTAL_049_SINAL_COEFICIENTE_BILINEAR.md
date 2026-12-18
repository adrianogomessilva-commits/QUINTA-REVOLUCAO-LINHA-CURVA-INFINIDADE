# Caderno Técnico Experimental 049
## Sinal do coeficiente bilinear: orientação da relaxação e perda de exatidão

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 043–048  
**Natureza:** dedução algébrica e contraexemplo racional exato  
**Status:** resultados analíticos documentados; testes automatizados não executados.

---

## 1. Pergunta central

O Caderno 048 demonstrou exatidão do limite inferior de McCormick para minimizar o produto puro \(x\theta\) quando \(\theta=\alpha x+\beta\) e \(\alpha<0\). Essa conclusão depende também do sinal do coeficiente que multiplica o produto no objetivo.

Considere:

\[
q(x,\theta)=\gamma x\theta+bx+c\theta+d,
\qquad \theta=\alpha x+\beta,
\qquad x\in[\ell,u].
\]

A pergunta deste caderno é: o que muda quando \(\gamma\) troca de sinal, mantendo a mesma geometria do domínio?

## 2. Oráculo da função original

Substituindo a relação afim:

\[
q(x,\alpha x+\beta)=A x^2+B x+C,
\]

com:

\[
A=\gamma\alpha,\qquad
B=\gamma\beta+b+c\alpha,\qquad
C=c\beta+d.
\]

O mínimo original \(q^*\) é obtido exatamente pela quadrática no intervalo fechado:
- se \(A>0\), avaliar o ponto crítico \(-B/(2A)\) quando admissível e as extremidades;
- se \(A<0\), avaliar as duas extremidades;
- se \(A=0\), minimizar a função afim nas extremidades, ou reconhecer a constância se \(B=0\).

Esse oráculo é independente da relaxação e permite medir sua folga.

## 3. Qual lado da envoltória é usado?

Introduza \(z=x\theta\). As desigualdades de McCormick fornecem:

\[
\underline z(x)\le z\le\overline z(x),
\]

em que, para cada x e com \(\theta=\alpha x+\beta\), \(\underline z\) é o máximo das duas cotas inferiores e \(\overline z\) é o mínimo das duas cotas superiores.

O objetivo relaxado contém \(\gamma z\). Logo:
- se \(\gamma>0\), a minimização escolhe o menor z permitido: usa a envoltória inferior;
- se \(\gamma<0\), a minimização escolhe o maior z permitido: usa a envoltória superior;
- se \(\gamma=0\), o produto auxiliar não afeta o objetivo e pode ser eliminado.

Portanto, mudar o sinal de \(\gamma\) muda a face da relaxação que controla o limite inferior. O sinal de \(\alpha\), isoladamente, não determina a qualidade do certificado.

## 4. Teorema restrito: \(\alpha<0\) e \(\gamma>0\)

Suponha:
- \(\ell<u\);
- \(\alpha<0\);
- \(\gamma>0\);
- domínio \(x\in[\ell,u]\), \(\theta=\alpha x+\beta\);
- limites exatos da caixa;
- objetivo \(q=\gamma x\theta+bx+c\theta+d\).

Como \(\alpha<0\), a função produto reduzida \(f(x)=\alpha x^2+\beta x\) é côncava. As duas cotas inferiores de McCormick, após substituir a relação afim, coincidem com a corda de f entre \(\ell\) e u:

\[
m(x)=[\alpha(\ell+u)+\beta]x-\alpha\ell u.
\]

A função original reduzida é:

\[
q(x)=\gamma f(x)+(b+c\alpha)x+c\beta+d.
\]

Como \(\gamma>0\), q é côncava. Seu mínimo em intervalo fechado ocorre em pelo menos uma extremidade. A relaxação inferior reduzida é:

\[
q_{rel}(x)=\gamma m(x)+(b+c\alpha)x+c\beta+d.
\]

Ela é afim e coincide com q nas duas extremidades. Seu mínimo também ocorre em uma extremidade, e o valor mínimo coincide com o mínimo original. Assim:

\[
\boxed{q^*_{rel}=q^*}
\]

para este conjunto específico de hipóteses.

**Interpretação:** a exatidão não é apenas do produto isolado. Ela persiste para os termos lineares adicionais porque a função original continua côncava e o mínimo ocorre na fronteira, onde a corda coincide com a função.

## 5. Contraexemplo racional: \(\alpha<0\), mas \(\gamma<0\)

Mantenha exatamente a geometria do Caderno 048:

\[
x\in[-1,2],\qquad
\theta=-\frac12x+\frac14.
\]

Agora altere apenas o coeficiente bilinear:

\[
q(x,\theta)=-x\theta.
\]

A função original é:

\[
q(x) = \frac12x^2-\frac14x.
\]

Seu mínimo ocorre no ponto crítico:

\[
x^*=\frac14,\qquad
\theta^*=\frac18,\qquad
q^*=-\frac1{32}.
\]

### 5.1 Relaxação na raiz

Os limites da caixa são \(x_L=-1\), \(x_U=2\), \(\theta_L=-3/4\), \(\theta_U=3/4\).

As duas cotas superiores de McCormick, após impor a correlação, tornam-se:

\[
z\le 2-\frac74x,
\qquad
z\le\frac12+\frac54x.
\]

Como o objetivo é \(-z\), a relaxação minimiza \(-z\) escolhendo o maior z admissível. A envoltória superior é o mínimo dessas duas retas. Seu máximo ocorre na interseção:

\[
2-\frac74x=\frac12+\frac54x
\quad\Longrightarrow\quad x=\frac12.
\]

Nesse ponto:

\[
z_{rel}=\frac98.
\]

Portanto, o limite inferior relaxado é:

\[
L_{raiz}=-\frac98.
\]

Compare:

\[
-\frac98 < -\frac1{32}=q^*.
\]

A relaxação é válida, mas muito fraca. Um ponto original admissível no minimizador fornece incumbente \(U_{inc}=-1/32\). O gap é:

\[
G=U_{inc}-L_{raiz}
=-\frac1{32}+\frac98
=\frac{35}{32}.
\]

O mesmo domínio em que o Caderno 048 tinha gap zero agora apresenta grande gap apenas pela mudança de sinal de \(\gamma\).

## 6. Caso \(\gamma=0\)

Se \(\gamma=0\), o objetivo não depende do produto:

\[
q(x,\theta)=bx+c\theta+d
=(b+c\alpha)x+c\beta+d.
\]

O problema é afim em x e pode ser minimizado exatamente nas extremidades. Não é necessário introduzir z nem aplicar McCormick.

## 7. Quadro de interpretação

| Inclinação | Coeficiente do produto | Resultado demonstrado neste caderno |
|---|---:|---|
| \(\alpha<0\) | \(\gamma>0\) | Limite inferior exato na raiz, sob as hipóteses declaradas |
| \(\alpha<0\) | \(\gamma<0\) | Pode haver grande folga; contraexemplo racional apresentado |
| Qualquer \(\alpha\) | \(\gamma=0\) | Produto irrelevante; problema reduz-se a função afim |
 
Não se deve converter a tabela em teorema para dimensões superiores, domínios não afins, caixas inexatas ou funções com mais termos não lineares.

## 8. Testes de referência propostos

- GAM1: conferir a redução \(A=\gamma\alpha\), \(B=\gamma\beta+b+c\alpha\), \(C=c\beta+d\).
- GAM2: confirmar a escolha da envoltória inferior para \(\gamma>0\).
- GAM3: confirmar a escolha da envoltória superior para \(\gamma<0\).
- GAM4: reproduzir o teorema restrito \(\alpha<0,\gamma>0\) com coeficientes racionais variados.
- GAM5: reproduzir o contraexemplo \(\alpha=-1/2,\beta=1/4,\gamma=-1\).
- GAM6: confirmar o máximo relaxado \(z=9/8\) em \(x=1/2\).
- GAM7: confirmar o mínimo original \(-1/32\) em \(x=1/4\).
- GAM8: confirmar o gap \(35/32\).
- GAM9: verificar a redução afim quando \(\gamma=0\).
- GAM10: variar b,c,d e observar quando o ponto crítico permanece interior ou migra para a fronteira.

**Estado:** GAM1–GAM10 propostos, não executados automaticamente.

## 9. Glossário

- \(x\): variável independente.
- \(\theta\): variável ligada a x por relação afim.
- \(\alpha\): inclinação da relação afim.
- \(\beta\): intercepto da relação afim.
- \(\ell,u\): limites inferior e superior de x.
- \(\gamma\): coeficiente bilinear que multiplica \(x\theta\).
- \(b,c,d\): coeficientes dos termos lineares e constante.
- \(z\): variável auxiliar para o produto \(x\theta\).
- \(A,B,C\): coeficientes da quadrática reduzida.
- \(f(x)\): produto \(x\theta\) após substituição da relação afim.
- \(m(x)\): corda da função produto entre os extremos do intervalo.
- \(\underline z,\overline z\): envoltórias inferior e superior de McCormick após impor a correlação.
- \(q^*\): mínimo da função original.
- \(q^*_{rel}\): mínimo da relaxação no problema considerado.
- \(L_{raiz}\): limite inferior fornecido pela relaxação na caixa inicial.
- \(U_{inc}\): valor da função original em ponto admissível.
- \(G\): gap \(U_{inc}-L_{raiz}\).
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb Q,\mathbb R\): conjuntos dos números racionais e reais.

## 10. Limitações e integridade histórica

O teorema de exatidão exige uma variável, relação afim decrescente, intervalo fechado limitado, limites exatos, objetivo com coeficiente bilinear positivo e demais termos afins. O contraexemplo negativo mostra que não se pode ignorar a orientação do objetivo.

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–048 permanecem preservados.

**Realizado:** demonstração restrita para \(\alpha<0,\gamma>0\); contraexemplo racional para \(\alpha<0,\gamma<0\); redução exata para \(\gamma=0\).

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação, dados reais ou validação empírica.

## 11. Próxima etapa

Investigar subdivisão adaptativa no contraexemplo com \(\gamma<0\), mantendo um oráculo quadrático exato para medir o gap em cada etapa. Comparar partições uniformes e assimétricas e verificar se o limite converge ao ótimo sem afirmar encerramento finito antes de um certificado.
