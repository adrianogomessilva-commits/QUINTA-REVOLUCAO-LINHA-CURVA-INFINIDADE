# Caderno Técnico Experimental 045
## Exemplo racional completo: oráculo bilinear, subdivisão e certificado global

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 042–044  
**Natureza:** exemplo matemático exato e protocolo de conferência manual  
**Status:** cálculo analítico demonstrado neste documento; testes automatizados ainda não executados.

---

## 1. Finalidade

Os Cadernos 042–044 estabeleceram ferramentas para objetivos bilineares, relaxações de McCormick e certificação global por subdivisão. Este caderno reúne tudo em uma instância racional pequena, com solução exata conhecida.

O objetivo é fornecer um oráculo analítico: qualquer implementação futura deverá reproduzir os limites e a conclusão aqui deduzidos. Isso ainda não é um teste de software; é uma referência matemática para testes posteriores.

## 2. Definição do problema

Considere:

\[
\Omega=\{(x,\theta)\in\mathbb R^2:
\theta=x,\ -1\le x\le1\}
\]

e a função:

\[
q(x,\theta)=x\theta+\frac14.
\]

Como a restrição impõe \(\theta=x\), no domínio original:

\[
q(x,x)=x^2+\frac14.
\]

Como \(x^2\ge0\), o mínimo exato é:

\[
q^*=\min_{-1\le x\le1}\left(x^2+\frac14\right)=\frac14,
\]

atingido em \(x=\theta=0\).

Portanto, a afirmação universal \(q(x,\theta)>0\) é verdadeira, com margem exata \(1/4\).

## 3. Relaxação inicial na caixa completa

Introduza \(z=x\theta\). Na caixa inicial, os dois fatores têm limites inferiores −1 e superiores 1. As quatro desigualdades de McCormick são:

\[
z\ge -x-\theta-1,
\]

\[
z\ge x+\theta-1,
\]

\[
z\le x-\theta+1,
\]

\[
z\le -x+\theta+1.
\]

A restrição original \(\theta=x\) permanece ativa na relaxação. Substituindo \(\theta=x\), as desigualdades tornam-se:

\[
z\ge -2x-1,\qquad z\ge2x-1,
\]

\[
z\le1,\qquad z\le1.
\]

No ponto \(x=\theta=0\), a relaxação permite \(z=-1\), satisfazendo as quatro desigualdades. Logo, o mínimo relaxado é −1 para z e:

\[
L_{\mathrm{raiz}}=-1+\frac14=-\frac34.
\]

Esse limite é válido, pois a relaxação contém todos os pontos originais, mas é fraco: não certifica positividade, embora a função original seja sempre pelo menos \(1/4\).

## 4. Incumbente admissível

O ponto \(x=\theta=0\) satisfaz todas as restrições originais. Avaliando a função original, sem usar a variável auxiliar:

\[
U_{\mathrm{inc}}=q(0,0)=\frac14.
\]

Assim, na raiz:

\[
-\frac34\le q^*\le\frac14.
\]

A diferença entre os limites é:

\[
G_{\mathrm{raiz}}=\frac14-\left(-\frac34\right)=1.
\]

A raiz não certifica positividade porque seu limite inferior é negativo.

## 5. Subdivisão racional

Divida o intervalo de x em duas regiões fechadas:

\[
B_1=[-1,0],\qquad B_2=[0,1].
\]

A restrição \(\theta=x\) permanece em ambas. A união das duas regiões cobre todo o domínio original; a fronteira x=0 pertence às duas, o que é permitido.

### 5.1 Região esquerda

Na caixa \(x,\theta\in[-1,0]\), as desigualdades de McCormick são:

\[
z\ge -x-\theta-1,\qquad z\ge0,
\]

\[
z\le -x,\qquad z\le-\theta.
\]

Como \(\theta=x\), temos \(z\ge\max(-2x-1,0)\). Em todo \(x\in[-1,0]\), isso implica \(z\ge0\). O ponto x=0, θ=0, z=0 é factível na relaxação. Portanto, o mínimo relaxado local é exatamente zero e:

\[
L_1=\frac14.
\]

### 5.2 Região direita

Na caixa \(x,\theta\in[0,1]\), as desigualdades são:

\[
z\ge0,\qquad z\ge x+\theta-1,
\]

\[
z\le x,\qquad z\le\theta.
\]

Como \(\theta=x\), a relaxação impõe \(z\ge0\). O ponto x=0, θ=0, z=0 é factível. Logo:

\[
L_2=\frac14.
\]

## 6. Certificado global

As duas regiões cobrem todo Ω e cada limite local é válido. O limite inferior global é:

\[
L_{\mathrm{global}}=\min(L_1,L_2)=\frac14.
\]

A incumbente admissível já obtida continua sendo:

\[
U_{\mathrm{inc}}=\frac14.
\]

Logo:

\[
\frac14\le q^*\le\frac14
\quad\Longrightarrow\quad
q^*=\frac14.
\]

O gap global é:

\[
G=U_{\mathrm{inc}}-L_{\mathrm{global}}=0.
\]

Este é um certificado exato para a instância analítica: o ótimo é \(1/4\), e a afirmação \(q>0\) em todo Ω está comprovada.

## 7. Livro-razão da árvore

| Nó | Região de x | Limite inferior | Estado |
|---|---|---:|---|
| R | [−1, 1] | −3/4 | subdividido |
| R-L | [−1, 0] | 1/4 | folha certificada |
| R-R | [0, 1] | 1/4 | folha certificada |

A raiz é substituída pelos dois filhos. As folhas finais cobrem o domínio integralmente. Nenhuma região foi descartada por timeout, heurística ou suposição.

| Grandeza | Valor exato |
|---|---:|
| Mínimo original \(q^*\) | 1/4 |
| Limite inferior da raiz | −3/4 |
| Limite inferior global após subdivisão | 1/4 |
| Incumbente admissível | 1/4 |
| Gap inicial | 1 |
| Gap final | 0 |

## 8. O que o exemplo demonstra — e o que não demonstra

**Demonstra analiticamente:**
1. A relaxação inicial é externa e fornece limite inferior válido.
2. O limite inicial pode ser inconclusivo apesar de o problema original ter mínimo positivo.
3. A subdivisão pode fortalecer o limite.
4. A união dos filhos preserva a cobertura do domínio.
5. Limites locais iguais a \(1/4\), combinados com incumbente \(1/4\), certificam o ótimo exato.
6. A variável auxiliar z não deve ser confundida com o produto original em pontos da relaxação.

**Não demonstra:**
1. Eficiência geral de branch-and-bound.
2. Número limitado de subdivisões para toda instância.
3. Superioridade universal de McCormick sobre outros métodos.
4. Desempenho de qualquer implementação ou solver.
5. Validação empírica em dados reais.

## 9. Testes de referência derivados

- **OR1 — Solução original:** confirmar simbolicamente \(q(x,x)=x^2+1/4\).
- **OR2 — Ótimo:** confirmar \(q^*=1/4\).
- **OR3 — Raiz:** reproduzir o limite relaxado −3/4.
- **OR4 — Incumbente:** avaliar o ponto original (0,0) e obter 1/4.
- **OR5 — Filho esquerdo:** reproduzir o limite inferior 1/4.
- **OR6 — Filho direito:** reproduzir o limite inferior 1/4.
- **OR7 — Cobertura:** confirmar \([-1,0]\cup[0,1]=[-1,1]\).
- **OR8 — Gap:** obter gap final zero.
- **OR9 — Positividade:** certificar \(q>0\) em todo Ω.
- **OR10 — Rastreabilidade:** reconstruir a tabela da árvore e os limites sem informação externa.

**Estado:** OR1–OR10 são especificações de testes futuros. A demonstração algébrica foi feita neste caderno; nenhum teste automatizado foi executado.

## 10. Glossário completo

- \(\Omega\): domínio original de pares admissíveis.
- \(x,\theta\): variáveis reais ligadas pela restrição \(\theta=x\).
- \(\mathbb R^2\): espaço de pares de números reais.
- \(q\): função objetivo bilinear acrescida de constante.
- \(q^*\): mínimo global da função original no domínio.
- \(z\): variável auxiliar que representa \(x\theta\) nos pontos originais e relaxa essa igualdade nas envoltórias lineares.
- \(B_1,B_2\): caixas da subdivisão esquerda e direita.
- \(L_{\mathrm{raiz}}\): limite inferior da relaxação na caixa inicial.
- \(L_1,L_2\): limites inferiores certificados nas duas caixas filhas.
- \(L_{\mathrm{global}}\): menor limite inferior entre as folhas finais factíveis.
- \(U_{\mathrm{inc}}\): valor da função original em ponto admissível conhecido.
- \(G\): diferença entre incumbente e limite inferior global.
- R: nó raiz da árvore.
- R-L, R-R: nós filhos esquerdo e direito.
- \(x,\theta\in[-1,1]\): limites iniciais das variáveis.
- \([-1,0]\), \([0,1]\): intervalos fechados da subdivisão.
- \(\min\): operador de mínimo.
- \(\max\): operador de máximo.
- \(\ge,\le\): relações de desigualdade.
- \(1/4,-3/4\): valores racionais exatos, não aproximações decimais.
- OR1–OR10: identificadores dos testes de referência propostos.

## 11. Integridade histórica e estado de validação

Este caderno acrescenta um exemplo racional completo aos Cadernos 042–044. Não cria, altera ou renumera fórmulas da sequência principal. Fórmulas 001–122 e Cadernos 001–044 permanecem preservados.

**Realizado neste documento:** dedução algébrica exata do ótimo, limites da raiz, limites dos dois filhos, incumbente, cobertura e gap final.

**Ainda não realizado:** implementação, execução automatizada de OR1–OR10, solver, benchmark, simulação, aplicação a dados reais ou validação empírica.

## 12. Próxima etapa

Construir uma pequena família de instâncias racionais com diferentes correlações, sinais dos coeficientes e posições do mínimo, para verificar quais padrões de subdivisão certificam o ótimo e quais permanecem inconclusivos. Cada caso deverá ter solução analítica independente antes de servir como teste de software.
