# Caderno Técnico Experimental 051
## Oráculo local exato e subdivisão guiada pelo limite, sem conhecer previamente o ótimo

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 043–050  
**Natureza:** dedução algébrica, oráculo local de relaxação e exemplo racional  
**Status:** deduções e cálculos racionais documentados; testes automatizados não executados.

---

## 1. Pergunta de pesquisa

O Caderno 050 mostrou que uma partição orientada pelo minimizador exato pode fechar rapidamente o gap. Em problemas reais, porém, o ótimo não é conhecido antecipadamente. Este caderno constrói um critério local que:
- calcula um limite inferior em cada subintervalo;
- obtém incumbentes apenas avaliando pontos admissíveis;
- escolhe para subdivisão a região que mais limita o certificado;
- encerra somente quando o gap global satisfaz tolerância explícita.

O método não usa o minimizador exato como entrada.

## 2. Classe de problemas estudada

Considere:

\[
x\in[\ell,u],\qquad \theta=\alpha x+\beta,\qquad \alpha<0,
\]

e:

\[
q(x,\theta)=\gamma x\theta+Bx+C,\qquad \gamma<0.
\]

Defina:

\[
A=\gamma\alpha>0,\qquad D=\gamma\beta+B.
\]

A função original reduzida é:

\[
q(x)=Ax^2+Dx+C.
\]

A convexidade decorre de \(A>0\). O ponto crítico existe em \(-D/(2A)\), mas o procedimento adaptativo abaixo não precisa conhecê-lo.

## 3. Oráculo local exato da relaxação de McCormick

Considere qualquer subintervalo \([a,b]\subseteq[\ell,u]\), com \(a<b\), e ponto médio:

\[
m=\frac{a+b}{2},\qquad h=b-a.
\]

Como \(\alpha<0\), os limites correlacionados exatos de \(\theta\) são:

\[
\theta_L=\alpha b+\beta,\qquad
\theta_U=\alpha a+\beta.
\]

Introduza \(z=x\theta\). As duas cotas superiores de McCormick, depois de impor \(\theta=\alpha x+\beta\), são:

\[
z\le (2\alpha b+\beta)x-\alpha b^2,
\]

\[
z\le (2\alpha a+\beta)x-\alpha a^2.
\]

As retas se cruzam em \(m\). A envoltória superior é o mínimo das duas retas. Seu valor no cruzamento é:

\[
\overline z(m)=\alpha m^2+\beta m-\frac{\alpha h^2}{4}.
\]

Como \(\gamma<0\), minimizar \(\gamma z+Bx+C\) equivale a maximizar z dentro da relaxação. A função objetivo relaxada torna-se o máximo de duas funções afins, portanto é convexa e linear por partes, com possível mínimo em uma extremidade ou no ponto de cruzamento m.

Nas extremidades, a envoltória coincide com o produto original. Logo, o mínimo do problema LP local é exatamente:

\[
\boxed{
L(a,b)=\min\left\{
q(a),\ q(b),\ q(m)-\frac{Ah^2}{4}
\right\}.
}
\]

Este é o limite inferior local exato da relaxação de McCormick para a classe unidimensional e hipóteses declaradas. Não é, em geral, o mínimo verdadeiro de q no subintervalo.

## 4. Validade do limite

Em todo ponto admissível, a envoltória de McCormick contém o produto verdadeiro. Como \(\gamma<0\), a escolha da maior variável z permitida não pode produzir um valor maior que o valor original correspondente após minimização; assim, o mínimo relaxado não supera o mínimo original:

\[
L(a,b)\le \min_{x\in[a,b]}q(x).
\]

Para uma partição finita \(\mathcal I=\{[a_j,b_j]\}_{j=1}^{N}\), que cubra integralmente o domínio:

\[
L_{\mathcal I}=\min_jL(a_j,b_j)
\le q^*.
\]

Escolha qualquer conjunto não vazio de pontos admissíveis \(S\subseteq[\ell,u]\) e defina a incumbente:

\[
U_S=\min_{x\in S}q(x).
\]

Então:

\[
L_{\mathcal I}\le q^*\le U_S,
\qquad
G=U_S-L_{\mathcal I}\ge0.
\]

O certificado de aproximação com tolerância absoluta \(\varepsilon\ge0\) é:

\[
\boxed{G\le\varepsilon.}
\]

A desigualdade certifica que a incumbente está a no máximo \(\varepsilon\) do ótimo global. Não exige conhecer \(q^*\).

## 5. Regra adaptativa candidata

1. Iniciar com o domínio inteiro como uma região.
2. Avaliar q em pontos admissíveis, no mínimo nas extremidades e no ponto médio.
3. Calcular \(L(a,b)\) em cada região.
4. Calcular \(L_{\mathcal I}\), a menor cota local, e \(U_S\), a melhor incumbente conhecida.
5. Se \(U_S-L_{\mathcal I}\le\varepsilon\), encerrar com certificado.
6. Caso contrário, selecionar uma região com menor \(L(a,b)\), subdividi-la no ponto médio e atualizar cobertura, limites e incumbente.
7. Se o orçamento de subdivisões for atingido antes do critério, declarar “não certificado”.

Empates podem ser resolvidos por maior largura e, persistindo empate, pela menor extremidade esquerda. Essa regra de desempate é operacional, não uma propriedade matemática necessária.

Nenhuma região pode ser descartada sem prova de inviabilidade ou regra de poda cuja validade tenha sido demonstrada. A partição deve continuar cobrindo todo o domínio ainda não certificado.

## 6. Exemplo racional sem fornecer o ótimo ao algoritmo

Considere:

\[
x\in[-1,2],\qquad \theta=-\frac12x+\frac14,\qquad q(x)=-x\theta.
\]

Logo:

\[
q(x)=\frac12x^2-\frac14x.
\]

O algoritmo começa sem receber o ponto ótimo. A incumbente inicial é obtida avaliando os pontos \(-1,2\) e o ponto médio \(1/2\):

\[
q(-1)=\frac34,\quad q(2)=\frac32,\quad q(1/2)=0.
\]

Portanto \(U_S=0\). A cota inicial é:

\[
L(-1,2)=-\frac98,
\]

e o gap inicial é \(9/8\).

### Primeira subdivisão

Divida em \([-1,1/2]\) e \([1/2,2]\).

\[
L(-1,1/2)=-\frac3{16},\qquad
L(1/2,2)=0.
\]

O limite global passa a \(-3/16\). A incumbente permanece 0, logo:

\[
G=\frac3{16}.
\]

A região crítica é \([-1,1/2]\), pois tem o menor limite local.

### Segunda subdivisão

Divida a região crítica em \([-1,-1/4]\) e \([-1/4,1/2]\).

\[
L(-1,-1/4)=\frac3{32},\qquad
L(-1/4,1/2)=-\frac3{32}.
\]

O limite global passa a \(-3/32\), a incumbente continua 0, e:

\[
G=\frac3{32}.
\]

O processo reduziu o gap sem informar ao algoritmo o minimizador exato. As subdivisões seguintes continuam priorizando a região cujo limite inferior é mais baixo.

### Conferência posterior, não usada como entrada

Somente para verificar a instância, completando quadrado:

\[
q(x)=\frac12\left(x-\frac14\right)^2-\frac1{32}.
\]

Assim, o ótimo verdadeiro é \(-1/32\), em \(x=1/4\). Esse valor não participa da regra de seleção nem das incumbentes iniciais acima.

## 7. O que está e o que não está demonstrado

**Demonstrado sob as hipóteses deste caderno:**
- fórmula fechada para o limite local LP;
- validade do limite inferior;
- validade do intervalo \(L_{\mathcal I}\le q^*\le U_S\);
- critério \(G\le\varepsilon\) como certificado de aproximação global;
- o exemplo racional reduz o gap de \(9/8\) para \(3/16\) e depois \(3/32\), sem fornecer o ótimo ao algoritmo.

**Ainda não demonstrado:**
- término em número finito de subdivisões para toda instância e toda tolerância;
- convergência da regra gulosa de escolher apenas a menor cota local em todas as classes de problemas;
- superioridade sobre subdivisão uniforme ou outras heurísticas;
- extensão automática a várias variáveis, relações não afins ou múltiplos termos bilineares.

Se o orçamento acabar, o resultado é “não certificado”, não falsidade da hipótese nem prova de ótimo.

## 8. Testes propostos

- ADP1: verificar as duas retas superiores de McCormick após a substituição afim.
- ADP2: verificar o cruzamento em \(m=(a+b)/2\).
- ADP3: reproduzir a expressão fechada \(L(a,b)\).
- ADP4: conferir \(L(a,b)\le\min_{[a,b]}q\) em casos racionais.
- ADP5: reproduzir os limites \(-9/8\), \(-3/16\) e \(-3/32\).
- ADP6: conferir a atualização da incumbente por pontos admissíveis.
- ADP7: verificar que a cobertura do domínio é preservada em cada subdivisão.
- ADP8: verificar o certificado quando \(U_S-L_{\mathcal I}\le\varepsilon\).
- ADP9: verificar estado “não certificado” ao esgotar orçamento.
- ADP10: explorar empates e diferentes regras de seleção de região.

**Estado:** ADP1–ADP10 propostos, não executados automaticamente.

## 9. Glossário

- \(x\): variável independente.
- \(\theta\): variável ligada a x por relação afim.
- \(\alpha\): inclinação negativa da relação afim.
- \(\beta\): intercepto da relação afim.
- \(\gamma\): coeficiente negativo do produto bilinear.
- \(B,C\): coeficiente linear e constante do objetivo reduzido.
- \(A=\gamma\alpha\): coeficiente quadrático positivo.
- \(D=\gamma\beta+B\): coeficiente linear após substituição.
- \(z\): variável auxiliar para representar \(x\theta\).
- \([a,b]\): subintervalo corrente.
- \(m\): ponto médio \((a+b)/2\).
- \(h\): largura \(b-a\).
- \(q\): função objetivo original.
- \(L(a,b)\): limite inferior exato da relaxação LP local.
- \(\mathcal I\): partição do domínio.
- \(L_{\mathcal I}\): menor limite local da partição.
- \(S\): conjunto de pontos admissíveis avaliados.
- \(U_S\): melhor valor da função original entre os pontos de S.
- \(q^*\): mínimo global verdadeiro.
- \(G\): gap \(U_S-L_{\mathcal I}\).
- \(\varepsilon\): tolerância absoluta de certificação.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb R,\mathbb Q\): conjuntos dos números reais e racionais.

## 10. Limitações e integridade histórica

O resultado cobre uma variável, relação afim decrescente, intervalo compacto, limites exatos, um único produto bilinear e coeficiente \(\gamma<0\). Não deve ser generalizado sem prova.

**Realizado:** deduções algébricas e cálculos racionais do exemplo.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação ou validação empírica.

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–050 permanecem preservados.

## 11. Próxima etapa

Estudar critérios de seleção que combinem menor limite inferior, largura da região e estimativa local de erro; comparar teoricamente as regras gulosa, uniforme e híbrida. Depois, ampliar a classe de objetivos e testar os limites de validade antes de qualquer generalização.
