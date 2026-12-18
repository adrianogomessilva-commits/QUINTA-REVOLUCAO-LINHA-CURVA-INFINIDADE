# Caderno Técnico Experimental 040 — Certificação poliedral por programação linear

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** formalização matemática condicional, certificados duais e exemplos analíticos; testes computacionais propostos, não executados; sem benchmark ou validação empírica.

## 1. Objetivo

O Caderno 039 estabeleceu a decisão por extremos globais em domínios compactos e contínuos, mas deixou em aberto métodos concretos de certificação.

Este caderno especializa o problema a conjuntos admissíveis poliedrais compactos e funções de decisão afins. Nesse caso, cada verificação robusta pode ser reduzida a um problema de programação linear (PL). Além do valor ótimo, a formulação dual fornece um caminho para certificados verificáveis de limites inferiores.

A contribuição é metodológica: explicitar as hipóteses sob as quais a certificação por PL é exata, distinguir solução numérica de prova certificada e identificar o que muda quando o domínio ou as funções deixam de ser poliedrais/afins.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada, alterada ou renumerada. Fórmulas 001–122 permanecem preservadas.

## 2. Conjunto admissível poliedral

Seja \(x\in\mathbb R^d\) um vetor de parâmetros e:
\[
\mathcal P=\{x\in\mathbb R^d:Gx\leq h,\ Ex=e\}.
\]

Hipóteses:
1. \(\mathcal P\ne\varnothing\);
2. \(\mathcal P\) é limitado;
3. as matrizes e vetores têm dimensões compatíveis;
4. as restrições representam exatamente o conjunto admissível declarado, e não uma aproximação não documentada.

Como \(\mathcal P\) é definido por número finito de desigualdades e igualdades lineares, é fechado. Sendo fechado e limitado em dimensão finita, é compacto.

Os limites e margens são funções afins de x:
\[
L(x)=\ell_L^Tx+\alpha_L,\quad
H(x)=\ell_H^Tx+\alpha_H,
\]
\[
\Delta_+(x)=\ell_+^Tx+\alpha_+,\quad
\Delta_-(x)=\ell_-^Tx+\alpha_-.
\]

O domínio precisa garantir, para todo \(x\in\mathcal P\):
\[
L(x)\leq H(x),\quad \Delta_+(x)>0,\quad \Delta_-(x)>0.
\]

Essas condições podem ser demonstradas por restrições explícitas ou por problemas lineares auxiliares. Não basta verificar apenas alguns pontos amostrados.

## 3. Redução a quatro funções afins

Definam-se:
\[
q_1(x)=L(x)-\Delta_+(x),
\]
\[
q_2(x)=-H(x)-\Delta_-(x),
\]
\[
q_3(x)=L(x)+\Delta_-(x),
\]
\[
q_4(x)=\Delta_+(x)-H(x).
\]

Cada \(q_i(x)=c_i^Tx+\beta_i\) é afim.

As condições robustas tornam-se:
\[
P_+^{rob}\iff \min_{x\in\mathcal P}q_1(x)>0,
\]
\[
P_-^{rob}\iff \min_{x\in\mathcal P}q_2(x)>0,
\]
\[
A^{rob}\iff
\min_{x\in\mathcal P}q_3(x)>0
\ \land\
\min_{x\in\mathcal P}q_4(x)>0,
\]
\[
U^{rob}\iff
\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]

A transformação de P− usa \(-H-\Delta_-\), equivalente a exigir \(H<-\Delta_-\). A quarta função é \(\Delta_+-H\), equivalente a \(H<\Delta_+\).

Como \(\mathcal P\) é compacto e as funções são contínuas, os mínimos existem e são atingidos. Portanto, a positividade estrita do mínimo é necessária e suficiente para a desigualdade estrita em todo o conjunto.

## 4. Formulação primal

Para cada \(q_i(x)=c_i^Tx+\beta_i\), resolva:
\[
m_i=\min_x\ c_i^Tx+\beta_i
\]
sujeito a:
\[
Gx\leq h,\qquad Ex=e.
\]

Se o conjunto é não vazio e limitado, o ótimo finito é atingido.

A decisão robusta é obtida apenas depois de determinar o sinal estrito de cada mínimo relevante. Um valor aproximado exibido por um solver, sem controle de erro ou certificado, não basta para decidir casos próximos de zero.

## 5. Certificado dual de limite inferior

Considere o problema primal sem a constante:
\[
\min_x c^Tx
\quad\text{sujeito a}\quad Gx\leq h,\ Ex=e.
\]

Se forem encontrados \(\lambda\geq0\) e \(\nu\) tais que:
\[
c+G^T\lambda+E^T\nu=0,
\]
então, para todo x factível:
\[
c^Tx
=-\lambda^TGx-\nu^TEx
\geq-\lambda^Th-\nu^Te.
\]

Logo:
\[
c^Tx+\beta\geq
\beta-\lambda^Th-\nu^Te.
\]

Assim, o número:
\[
B(c,\beta;\lambda,\nu)
=\beta-\lambda^Th-\nu^Te
\]
é um limite inferior válido para a função afim em todo o conjunto admissível.

Se:
\[
B(c,\beta;\lambda,\nu)>0,
\]
a positividade estrita está certificada sem depender apenas do valor aproximado do solver.

O certificado exige verificar:
- factibilidade primal do domínio e sua não vacuidade;
- \(\lambda\geq0\);
- igualdade dual \(c+G^T\lambda+E^T\nu=0\);
- aritmética suficientemente exata para que o limite inferior continue estritamente positivo.

Com dados racionais, essas verificações podem ser feitas por aritmética racional exata. Com ponto flutuante, é necessário controle rigoroso de arredondamento, por exemplo por intervalos externos; uma tolerância informal do solver não é certificado.

## 6. Uso dos certificados nas quatro classes

Para P+ basta um certificado dual positivo para \(q_1\).

Para P− basta um certificado dual positivo para \(q_2\).

Para A são necessários certificados positivos independentes para \(q_3\) e \(q_4\).

Se um limite inferior certificado for zero ou negativo, isso significa apenas que aquele certificado não prova positividade. Para refutar uma condição robusta em domínio compacto, deve-se obter o mínimo exato não positivo ou apresentar um ponto factível que viole a desigualdade. Um limite inferior fraco não é, por si só, contraexemplo.

A conclusão U robusta só é estabelecida quando se demonstra que nenhuma das três condições universais vale. A incapacidade de obter certificados positivos, isoladamente, não substitui essa demonstração.

## 7. Exemplo analítico racional

Considere \(x\in[0,1]\), representado por:
\[
-x\leq0,\qquad x\leq1.
\]

Escolha:
\[
L(x)=2+x,\quad H(x)=3+x,\quad
\Delta_+(x)=1,\quad\Delta_-(x)=1.
\]

Então:
\[
q_1(x)=1+x,\quad q_2(x)=-4-x,
\]
\[
q_3(x)=3+x,\quad q_4(x)=-2-x.
\]

Os mínimos são:
\[
\min q_1=1,\quad \min q_2=-5,
\quad \min q_3=3,\quad \min q_4=-3.
\]

Logo P+ é robusto; P− e A não são robustos.

O mínimo de \(q_1=1+x\) pode ser certificado por \(\lambda=1\) para a restrição \(-x\leq0\), com multiplicador zero para \(x\leq1\), e sem igualdades. Aqui \(c=1\), \(G=(-1,1)^T\), \(h=(0,1)^T\). A condição dual \(c+G^T\lambda=0\) é satisfeita por \(\lambda=(1,0)\), e o limite inferior é \(1\).

Todos os valores deste exemplo são exatos e racionais. Trata-se de exemplo analítico, não de execução de solver.

## 8. Fronteiras e desigualdades estritas

Se algum mínimo relevante for exatamente zero, a desigualdade estrita universal falha porque o mínimo é atingido em \(\mathcal P\).

Exemplo: \(x\in[0,1]\), \(q(x)=x\). Então \(q(x)\geq0\) para todo x, mas não \(q(x)>0\) para todo x, pois \(q(0)=0\).

Em cálculos aproximados, um resultado como \(10^{-12}\) não deve ser automaticamente considerado positivo se a incerteza numérica for maior ou comparável. O critério deve usar intervalo certificado para o ótimo:
- limite inferior estritamente positivo: prova positiva;
- limite superior não positivo: prova de que o mínimo não é positivo;
- intervalo contendo zero: decisão numérica inconclusiva, exigindo refinamento ou outro certificado.

## 9. Validação do conjunto e dos dados

A certificação da função objetivo não corrige um conjunto admissível errado. Antes da otimização, verificar:
1. coerência dimensional de G, h, E e e;
2. unidades consistentes em L, H e margens;
3. não vacuidade de \(\mathcal P\);
4. limitação de \(\mathcal P\);
5. validade das restrições de domínio para todo x;
6. fidelidade das dependências e correlações representadas;
7. origem e justificativa dos coeficientes;
8. uso de números racionais ou representação numérica com erro controlado.

Se \(\mathcal P\) for apenas uma caixa externa que contém o conjunto verdadeiro, o resultado pode ser conservador. Se for uma aproximação interna, pode excluir cenários admissíveis e produzir falsa robustez. A direção da aproximação precisa ser declarada.

## 10. Complexidade e limites computacionais

A programação linear possui algoritmos gerais eficientes em muitas classes práticas, mas não se declara aqui um tempo universal nem um custo fixo. A complexidade depende da dimensão, do número de restrições, da representação numérica, da estrutura do problema e do algoritmo.

A certificação dual é particularmente útil porque pode ser verificada independentemente do caminho usado para encontrar o candidato. Ainda assim, a factibilidade do domínio e a exatidão dos coeficientes também precisam ser verificadas.

O resultado matemático deste caderno é a redução a PL e a validade do certificado dual sob as hipóteses dadas; não é uma medição de desempenho nem prova de que qualquer solver específico esteja certificado.

## 11. Testes propostos

- **LP1 — Dimensões:** detectar matrizes e vetores incompatíveis.
- **LP2 — Não vacuidade:** produzir certificado de factibilidade ou identificar domínio vazio.
- **LP3 — Limitação:** verificar que o domínio é limitado; não confundir solver sem ótimo com prova de ilimitabilidade.
- **LP4 — Domínio físico/lógico:** verificar \(L\leq H\), \(\Delta_+>0\), \(\Delta_->0\) em todo o conjunto.
- **LP5 — Redução afim:** conferir a equivalência entre as quatro funções \(q_i\) e as condições originais.
- **LP6 — Dualidade:** verificar o sinal de \(\lambda\) e a igualdade dual.
- **LP7 — Limite inferior:** comparar o certificado dual com o ótimo conhecido em exemplos racionais.
- **LP8 — Fronteira zero:** garantir que mínimo zero não seja classificado como desigualdade estrita robusta.
- **LP9 — Dependência:** comparar domínio poliedral conjunto com caixa de projeções.
- **LP10 — Precisão:** comparar cálculo racional e ponto flutuante com intervalos certificados.
- **LP11 — Contraexemplo:** verificar que ponto factível violador refuta a propriedade universal.
- **LP12 — Inconclusivo:** impedir que falha de certificação seja interpretada automaticamente como falsidade.

**Estado:** LP1–LP12 propostos, não executados.

## 12. Relação com os Cadernos 037–039

- **037:** avaliação universal sobre conjunto conjunto dependente.
- **038:** oráculo exato para conjuntos finitos por enumeração.
- **039:** condições contínuas por extremos globais e certificação por limites externos/subdivisão.
- **040:** especialização a domínios poliedrais compactos e funções afins, com redução a PL e certificado dual de limite inferior.

O Caderno 040 é um caso especial do 039. Não substitui os métodos gerais: funções não afins ou domínios não poliedrais exigem outras ferramentas.

## 13. Limitações e estado de validação

**Formalizado:** representação poliedral, funções afins, redução a quatro problemas lineares, teorema de limite inferior dual, condições de certificação e exemplos racionais.

**Não realizado:** implementação, execução de LP1–LP12, chamada a solver, benchmark, aritmética intervalar executada, aplicação a dados reais ou revisão bibliográfica sistemática.

Nenhum resultado de solver foi produzido. Os exemplos foram resolvidos analiticamente. A validade do certificado dual decorre da demonstração apresentada sob as hipóteses declaradas.

Fórmulas 001–122 permanecem intactas. Nenhuma fórmula numerada foi criada.

## 14. Glossário

- \(x\): vetor de variáveis de decisão/parâmetros, em \(\mathbb R^d\).
- \(d\): dimensão do vetor x.
- \(\mathcal P\): conjunto poliedral admissível.
- \(G,h\): matriz e vetor das desigualdades \(Gx\leq h\).
- \(E,e\): matriz e vetor das igualdades \(Ex=e\).
- \(L,H\): limites inferior e superior.
- \(\Delta_+,\Delta_-\): margens positiva e negativa, com \(\Delta_-\) representando magnitude.
- \(q_1,q_2,q_3,q_4\): funções afins que expressam as quatro desigualdades necessárias.
- \(c_i,\beta_i\): coeficiente vetorial e termo constante da função afim \(q_i(x)=c_i^Tx+\beta_i\).
- \(m_i\): mínimo global de \(q_i\) no domínio.
- \(\lambda\): vetor de multiplicadores duais não negativos.
- \(\nu\): vetor de multiplicadores livres associados às igualdades.
- \(G^T,E^T\): matrizes transpostas.
- \(\geq,\leq\): relações de ordem.
- \(\min\): mínimo atingido em domínio compacto para função contínua.
- \(P_+,P_-,A,U\): classes locais e conclusões robustas, conforme contexto.
- PL: programação linear.
- LP1–LP12: testes propostos.
- Aritmética racional: operações exatas com números racionais.
- Limite inferior certificado: número demonstrado não superior ao mínimo verdadeiro.

## 15. Próxima etapa

A próxima investigação deverá comparar:
1. solução analítica por vértices em poliedros pequenos;
2. certificados duais racionais;
3. limites intervalares para coeficientes aproximados;
4. domínios com restrições quase lineares ou não lineares, para identificar exatamente onde a redução a PL deixa de ser válida.

A prioridade é criar casos de referência com resultados exatos conhecidos antes de qualquer benchmark de solver.

**Integridade histórica:** Cadernos 001–039 e Fórmulas 001–122 preservados. Nenhum registro anterior foi substituído ou renumerado.
