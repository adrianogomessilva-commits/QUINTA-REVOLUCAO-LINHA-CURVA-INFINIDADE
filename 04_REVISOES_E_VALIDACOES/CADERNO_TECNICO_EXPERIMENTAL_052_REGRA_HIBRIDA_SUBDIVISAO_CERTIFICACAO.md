# Caderno Técnico Experimental 052
## Regra híbrida de subdivisão: limite inferior, largura e erro local certificado

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 043–051  
**Natureza:** formalização analítica e exemplo racional  
**Status:** deduções e contas racionais documentadas; testes automatizados não executados.

---

## 1. Objetivo

Os Cadernos 050–051 mostraram que a subdivisão pode reduzir o gap e que a região com menor limite inferior é crítica para o certificado. Este caderno formaliza uma regra híbrida que usa:
1. limite inferior local, para preservar a prioridade de certificação;
2. largura da região, para desempatar regiões igualmente críticas;
3. cota local de erro, para evitar tratar todas as regiões como igualmente difíceis;
4. incumbente admissível, para medir o gap global.

A regra é proposta para a classe unidimensional quadrática derivada de uma relação afim decrescente e de um coeficiente bilinear negativo. Não se declara superioridade universal.

## 2. Classe matemática

Considere:

\[
x\in[\ell,u],\quad \theta=\alpha x+\beta,\quad \alpha<0,
\]

\[
q(x,\theta)=\gamma x\theta+Bx+C,\quad \gamma<0.
\]

Após substituição:

\[
q(x)=Ax^2+Dx+C,\quad
A=\gamma\alpha>0,\quad D=\gamma\beta+B.
\]

A função é estritamente convexa se \(A>0\). Em qualquer subintervalo \(I_i=[a_i,b_i]\), defina:

\[
m_i=\frac{a_i+b_i}{2},\qquad h_i=b_i-a_i.
\]

Pelo oráculo local do Caderno 051:

\[
L_i=\min\left\{q(a_i),q(b_i),q(m_i)-\frac{Ah_i^2}{4}\right\}.
\]

O limite global da partição é:

\[
L_{\mathcal I}=\min_i L_i.
\]

Para um conjunto S de pontos admissíveis já avaliados:

\[
U_S=\min_{x\in S}q(x),\qquad
G=U_S-L_{\mathcal I}\ge0.
\]

Se \(G\le\varepsilon\), há certificado de aproximação global com tolerância absoluta \(\varepsilon\).

## 3. Cota local de erro

Seja \(q_i^*=\min_{x\in I_i}q(x)\). Para esta quadrática convexa e para o limite local \(L_i\), vale:

\[
\boxed{0\le q_i^*-L_i\le E_i,\qquad
E_i=\frac{Ah_i^2}{4}.}
\]

### Justificativa

Escreva a quadrática em torno de seu minimizador irrestrito \(x_v=-D/(2A)\):

\[
q(x)=q(x_v)+A(x-x_v)^2.
\]

Se \(x_v\in I_i\), então o mínimo local é \(q(x_v)\). O termo de cruzamento do oráculo é \(q(m_i)-Ah_i^2/4\), cuja diferença para \(q(x_v)\) é:

\[
A(m_i-x_v)^2-\frac{Ah_i^2}{4}.
\]

Como \(|m_i-x_v|\le h_i/2\), essa diferença pertence a \([-Ah_i^2/4,0]\). Os valores das extremidades não podem ser menores que o mínimo local. Portanto a cota declarada vale.

Se \(x_v\notin I_i\), a quadrática é monótona no intervalo e o mínimo local ocorre numa extremidade. O oráculo local retorna esse valor de extremidade: o limite é exato, e a desigualdade também vale.

A cota \(E_i\) é válida, mas pode ser conservadora. Ela não é uma estimativa estatística nem depende de dados amostrais.

## 4. Regra híbrida de seleção

Para cada região, manter o registro:

\[
\mathcal D_i=(a_i,b_i,L_i,E_i,U_i),
\]

onde \(U_i\) é a melhor avaliação admissível conhecida dentro daquela região, se houver. Regiões sem ponto amostrado ainda podem ter \(U_i\) indefinido; isso não equivale a zero.

### Regra H — prioridade lexicográfica

1. Calcular \(L_{\mathcal I}=\min_iL_i\).
2. Formar o conjunto crítico \(C_0=\{i:L_i=L_{\mathcal I}\}\).
3. Entre os empatados, selecionar o maior \(E_i\).
4. Se persistir empate, selecionar maior largura \(h_i\).
5. Se persistir empate, escolher a menor extremidade esquerda, apenas para determinismo.
6. Subdividir a região selecionada no ponto médio.
7. Avaliar a função original no novo ponto médio; atualizar incumbente e limites.
8. Recalcular todos os limites locais e o gap global.

A prioridade pelo menor \(L_i\) não é substituída por largura. A largura e \(E_i\) atuam como desempate entre regiões que sustentam o mesmo pior limite global. Assim, o procedimento não abandona a região responsável pelo limite global atual em favor de uma região larga, mas menos crítica.

### Comparadores

- **Uniforme:** subdivide regiões segundo uma malha uniforme predefinida.
- **Best-bound:** subdivide uma região de menor \(L_i\), com desempate fixo.
- **Maior erro:** subdivide a região com maior \(E_i\), sem priorizar \(L_i\).
- **Híbrida H:** menor \(L_i\), depois maior \(E_i\), depois maior largura.

A comparação é conceitual e algorítmica; ainda não há benchmark executado.

## 5. Propriedades de monotonicidade

Se uma região é substituída por duas sub-regiões que a cobrem integralmente, os limites locais refinados são válidos em cada sub-região. O novo limite global não pode ser inferior ao limite global anterior:

\[
L_{\mathcal I_{t+1}}\ge L_{\mathcal I_t}.
\]

A incumbente é o mínimo de um conjunto crescente de avaliações admissíveis. Logo:

\[
U_{S_{t+1}}\le U_{S_t}.
\]

Consequentemente, o gap não aumenta:

\[
0\le G_{t+1}\le G_t.
\]

Essas propriedades dependem de cobertura preservada, limites locais válidos e avaliações da função original em pontos admissíveis. Não dependem da escolha híbrida específica; valem também para outras regras de subdivisão que respeitem essas condições.

## 6. Exemplo racional

Use a instância:

\[
x\in[-1,2],\qquad
\theta=-\frac12x+\frac14,\qquad
q(x)=\frac12x^2-\frac14x.
\]

A regra começa sem receber o minimizador. Avalia as extremidades e o ponto médio inicial \(x=1/2\), obtendo incumbente \(U=0\). O limite inicial é \(L=-9/8\), portanto \(G=9/8\).

### Primeira divisão

Subdividir \([-1,2]\) em \([-1,1/2]\) e \([1/2,2]\):

\[
L_1=-\frac3{16},\qquad L_2=0.
\]

A primeira região é crítica. A incumbente permanece 0; o gap cai para \(3/16\).

### Segunda divisão

Subdividir \([-1,1/2]\) em \([-1,-1/4]\) e \([-1/4,1/2]\):

\[
L_1=\frac3{32},\qquad L_2=-\frac3{32}.
\]

A segunda região passa a ser crítica. O limite global é \(-3/32\), a incumbente permanece 0 e o gap é \(3/32\).

### Terceira divisão

Subdividir \([-1/4,1/2]\) em \([-1/4,1/8]\) e \([1/8,1/2]\). O novo ponto médio \(1/8\) fornece:

\[
q(1/8)=-\frac3{128}.
\]

A incumbente melhora para \(-3/128\). Os limites locais são:

\[
L([-1/4,1/8])=-\frac3{128},
\qquad
L([1/8,1/2])=-\frac3{64}.
\]

Logo o limite global é \(-3/64\) e:

\[
G=-\frac3{128}+\frac3{64}=\frac3{128}.
\]

O gap diminuiu de \(3/32\) para \(3/128\) nesta divisão. O minimizador exato não foi usado para selecionar as regiões.

## 7. Critério de parada e estados

- **Certificado:** \(G\le\varepsilon\), com limites válidos e incumbente admissível.
- **Em andamento:** \(G>\varepsilon\) e há orçamento para subdividir.
- **Não certificado:** orçamento, precisão ou recursos esgotados antes do critério.
- **Dados insuficientes:** limites ou admissibilidade não podem ser estabelecidos.
- **Inviabilidade certificada:** somente quando houver prova válida de que o domínio admissível é vazio; não inferir de ausência de pontos amostrados.

A tolerância \(\varepsilon\) é definida antes da execução e tem a mesma unidade de q. Não deve ser confundida com margem substantiva do fenômeno modelado.

## 8. Limitações e condições de extensão

- A cota \(E_i=Ah_i^2/4\) depende de quadrática convexa com A conhecido e positivo.
- O método local descrito depende do modelo unidimensional e dos limites exatos da relação afim.
- A regra H não tem superioridade universal demonstrada sobre as alternativas.
- Não foi demonstrado término finito para toda tolerância e toda instância, nem complexidade ótima.
- Em dimensão maior, a cota e o oráculo precisam ser novamente derivados; não basta trocar o intervalo por uma caixa.
- Se A for incerto, a cota precisa usar um limite superior certificado para A; um valor estimado não é certificado.
- Se a função ou os coeficientes forem estimados a partir de dados, a incerteza estatística precisa ser tratada separadamente da folga de relaxação.

## 9. Testes propostos

- HYB1: verificar a cota \(0\le q_i^*-L_i\le Ah_i^2/4\) em casos racionais.
- HYB2: confirmar monotonicidade do limite global sob subdivisão.
- HYB3: confirmar monotonicidade da incumbente.
- HYB4: confirmar que o gap não aumenta.
- HYB5: conferir seleção lexicográfica em empates.
- HYB6: conferir que maior largura não sobrepõe menor limite inferior.
- HYB7: verificar cobertura integral após cada subdivisão.
- HYB8: comparar H, best-bound, maior erro e uniforme em famílias racionais.
- HYB9: variar A e largura inicial.
- HYB10: verificar estados de parada e orçamento.
- HYB11: introduzir incerteza em A e testar o uso de limite superior certificado.
- HYB12: tentar construir contraexemplos à alegação de superioridade universal; essa alegação permanece não feita.

**Estado:** HYB1–HYB12 propostos, não executados automaticamente.

## 10. Glossário

- \(x\): variável independente.
- \(\theta\): variável ligada a x por relação afim.
- \(\alpha,\beta\): inclinação e intercepto da relação afim.
- \(\gamma\): coeficiente bilinear.
- \(B,C\): coeficiente linear e termo constante.
- \(A=\gamma\alpha\): curvatura quadrática positiva.
- \(D=\gamma\beta+B\): coeficiente linear reduzido.
- \(q\): objetivo original reduzido.
- \(I_i=[a_i,b_i]\): i-ésimo subintervalo.
- \(m_i\): ponto médio do subintervalo.
- \(h_i\): largura do subintervalo.
- \(L_i\): limite inferior local de McCormick.
- \(q_i^*\): mínimo verdadeiro de q no subintervalo.
- \(E_i\): cota local de erro \(Ah_i^2/4\).
- \(\mathcal I\): partição completa do domínio.
- \(L_{\mathcal I}\): menor limite local da partição.
- \(S\): conjunto de pontos admissíveis avaliados.
- \(U_S\): incumbente, menor valor observado em S.
- \(G\): gap global \(U_S-L_{\mathcal I}\).
- \(C_0\): conjunto de regiões empatadas no menor limite local.
- \(\varepsilon\): tolerância absoluta de certificação.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\mathbb Q,\mathbb R\): conjuntos dos racionais e reais.

## 11. Integridade histórica e estado

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–051 permanecem preservados.

**Realizado:** dedução da cota local, regra lexicográfica híbrida, propriedades de monotonicidade e exemplo racional com três divisões.

**Não realizado:** testes automatizados, implementação, solver, benchmark, simulação ou validação empírica. Não há alegação de superioridade universal nem de término finito geral.

## 12. Próxima etapa

Estudar coeficientes de curvatura incertos e construir uma versão robusta da cota local. Distinguir incerteza do modelo, erro de relaxação e tolerância de parada, sem misturar esses três conceitos.
