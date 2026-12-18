# Caderno Técnico Experimental 042 — Incerteza paramétrica poliedral e oráculo bilinear em produto cartesiano

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** formalização matemática condicional e exemplos analíticos; algoritmo não implementado nem executado; testes propostos, não executados; sem benchmark ou validação empírica.

## 1. Objetivo

Os Cadernos 040 e 041 tratam funções afins com coeficientes fixos em domínios poliedrais compactos. Em aplicações reais, os próprios coeficientes podem ser incertos: calibração, estimação, arredondamento, parâmetros físicos ou margens de decisão podem variar dentro de conjuntos admissíveis.

Este caderno estuda uma classe delimitada em que essa incerteza pode ser tratada exatamente: uma função afim em x cujos coeficientes dependem afimmente de um vetor de incerteza θ, com x e θ variando independentemente em dois poliedros compactos.

A função resultante é bilinear em (x,θ). Apesar de não ser afim no vetor concatenado, o mínimo global sobre o produto cartesiano dos dois poliedros é atingido em algum par de vértices. Isso produz um oráculo exato por enumeração de pares, com custo potencialmente elevado.

A independência cartesiana é hipótese matemática essencial, não detalhe de implementação. Quando x e θ são correlacionados por restrições conjuntas, a propriedade de pares de vértices pode falhar. O caderno apresenta contraexemplo explícito.

Fórmulas 001–122 permanecem preservadas. Nenhuma fórmula numerada é criada, alterada ou renumerada.

## 2. Modelo paramétrico

Sejam dois poliedros compactos não vazios:
\[
\mathcal P=\operatorname{conv}(V),\qquad
\Theta=\operatorname{conv}(W),
\]
onde V e W são seus conjuntos finitos de vértices.

Considere:
\[
q(x,\theta)=\beta_0+a^Tx+b^T\theta+x^TM\theta,
\]
com x em \(\mathcal P\), θ em \(\Theta\), e dimensões compatíveis.

- \(a\) e \(b\) são vetores de coeficientes;
- \(M\) é uma matriz de interação;
- \(\beta_0\) é uma constante.

O termo \(x^TM\theta\) representa a interação entre o estado admissível x e a incerteza paramétrica θ. Se M=0, a expressão se separa em duas partes afins.

Uma função afim com coeficientes incertos pode ser escrita nesse formato. Por exemplo:
\[
c(\theta)=c_0+C\theta,\quad
\beta(\theta)=\beta_0+d^T\theta,
\]
\[
q(x,\theta)=c(\theta)^Tx+\beta(\theta)
=\beta_0+c_0^Tx+d^T\theta+x^TC\theta.
\]

## 3. Teorema do mínimo em pares de vértices

**Teorema.** Se \(\mathcal P\) e \(\Theta\) são poliedros compactos não vazios e q tem a forma bilinear-afim acima, então:
\[
\min_{x\in\mathcal P,\,\theta\in\Theta}q(x,\theta)
=
\min_{v\in V,\,w\in W}q(v,w).
\]

**Demonstração.** Como x e θ pertencem aos respectivos poliedros:
\[
x=\sum_{i=1}^{r}\alpha_i v_i,\qquad
\theta=\sum_{j=1}^{s}\gamma_j w_j,
\]
com \(\alpha_i,\gamma_j\geq0\), \(\sum_i\alpha_i=1\) e \(\sum_j\gamma_j=1\).

Pela forma bilinear-afim de q:
\[
q(x,\theta)
=\sum_{i=1}^{r}\sum_{j=1}^{s}
\alpha_i\gamma_j q(v_i,w_j).
\]

Os pesos \(\alpha_i\gamma_j\) são não negativos e somam um. Portanto q(x,θ) é combinação convexa dos valores nos pares de vértices e não pode ser menor que o menor desses valores.

Como cada par (v_i,w_j) pertence ao produto cartesiano admissível, o menor valor entre os pares de vértices também é atingível no domínio. As duas desigualdades fornecem a igualdade anunciada. \(\square\)

A prova não exige convexidade de q no conjunto concatenado; utiliza a estrutura separadamente afim em cada variável e a independência do produto cartesiano.

## 4. Consequência para certificação robusta

Para cada função de decisão do Caderno 040, admita coeficientes incertos representados por um vetor θ:
\[
q_i(x,\theta)=\beta_{i0}+a_i^Tx+b_i^T\theta+x^TM_i\theta.
\]

Sob:
\[
(x,\theta)\in\mathcal P\times\Theta,
\]
defina:
\[
m_i^{rob}=\min_{v\in V,\,w\in W}q_i(v,w).
\]

Então:
\[
P_+^{rob}\iff m_1^{rob}>0,
\]
\[
P_-^{rob}\iff m_2^{rob}>0,
\]
\[
A^{rob}\iff m_3^{rob}>0\land m_4^{rob}>0,
\]
e:
\[
U^{rob}\iff
\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]

As quatro funções devem representar corretamente as margens e limites do problema original. A incerteza de coeficientes não autoriza alterar a semântica dos estados P+, P−, A e U.

## 5. Exemplo analítico com incerteza independente

Considere:
\[
x\in[0,1],\qquad \theta\in[-1,1],
\]
e:
\[
q(x,\theta)=2+x+3\theta+x\theta.
\]

Os vértices são:
\[
V=\{0,1\},\qquad W=\{-1,1\}.
\]

Avaliações:
\[
q(0,-1)=-1,\quad q(0,1)=5,
\]
\[
q(1,-1)=-1,\quad q(1,1)=7.
\]

Logo:
\[
\min_{[0,1]\times[-1,1]}q=-1.
\]

A conclusão decorre do teorema de pares de vértices. Também pode ser conferida observando que, para cada x, q é afim em θ, e para cada θ, é afim em x.

Este é um exemplo racional analítico; nenhum programa foi executado.

## 6. Dependência entre x e θ: limite decisivo

Não se pode substituir um conjunto conjunto correlacionado por um produto cartesiano sem justificar que essa ampliação preserva o significado e a validade da análise.

Considere o conjunto:
\[
\Omega=\{(x,\theta):x=\theta,\ -1\leq\theta\leq1\}.
\]
Ele é um segmento com vértices \((-1,-1)\) e \((1,1)\).

Considere:
\[
q(x,\theta)=x\theta.
\]

Nos dois vértices:
\[
q(-1,-1)=1,\qquad q(1,1)=1.
\]

Entretanto, no ponto admissível interior \((0,0)\):
\[
q(0,0)=0.
\]

Assim, o mínimo sobre Ω é zero, embora o mínimo nos vértices de Ω seja um. A enumeração dos vértices do conjunto conjunto não resolve, em geral, a minimização bilinear em poliedro correlacionado.

O resultado do Teorema do item 3 vale em \(\mathcal P\times\Theta\), não em qualquer subconjunto poliedral arbitrário de \(\mathbb R^{d+k}\).

Se o conjunto verdadeiro é correlacionado, opções futuras incluem relaxações com limites certificados, subdivisão, métodos de otimização global ou formulações específicas para a estrutura das dependências. Nenhuma delas é declarada validada neste caderno.

## 7. Algoritmo de referência

Entradas:
- listas completas de vértices V e W, obtidas por método exato;
- coeficientes racionais de q;
- dimensão e consistência verificadas.

Procedimento:
1. Confirmar que V e W representam integralmente os poliedros compactos declarados.
2. Confirmar que o domínio admissível é o produto cartesiano, sem restrições cruzadas omitidas.
3. Para cada par (v,w), calcular q(v,w) por aritmética racional.
4. Registrar cada par e seu valor exato.
5. Selecionar o menor valor.
6. Comparar o mínimo estritamente com zero.
7. Preservar a trilha completa de cálculo.

O número de avaliações é \(|V|\cdot|W|\) por função objetivo. Se houver quatro funções, o custo bruto é quatro vezes esse produto, antes de eventuais reaproveitamentos.

O procedimento só é exato se a enumeração de vértices e a avaliação aritmética também forem exatas e completas.

## 8. Comparação de métodos

| Método | Domínio/objetivo | Garantia sob hipóteses |
|---|---|---|
| Caderno 040: PL | Poliedro e objetivo afim | Ótimo global por PL |
| Caderno 041: vértices | Poliedro compacto e objetivo afim | Mínimo exato em vértices |
| Caderno 042: pares de vértices | Produto de poliedros compactos e objetivo bilinear-afim separável | Mínimo exato em pares de vértices |
| Enumeração de vértices de domínio conjunto | Poliedro correlacionado e objetivo bilinear | Não garante mínimo nos vértices |

A tabela é condicional às hipóteses de cada método. Não é comparação de desempenho medido.

## 9. Sensibilidade e interpretação

O mínimo robusto responde à pior combinação admissível de estado e parâmetro. Não é média, probabilidade, frequência observada nem previsão.

Se o conjunto de incerteza Θ for ampliado, mantendo P fixo, o mínimo não pode aumentar:
\[
\Theta_1\subseteq\Theta_2
\implies
\min_{\mathcal P\times\Theta_2}q
\leq
\min_{\mathcal P\times\Theta_1}q.
\]

Se P for ampliado, mantendo Θ fixo, vale a mesma monotonicidade. Essa propriedade decorre da minimização sobre conjuntos aninhados.

Uma conclusão robusta positiva pode desaparecer quando o domínio de incerteza é ampliado. Isso não significa que a realidade tenha mudado; pode significar apenas que o conjunto de cenários considerados ficou mais abrangente.

## 10. Testes propostos

- **PAR1 — Produto cartesiano:** verificar o teorema em caixas racionais pequenas.
- **PAR2 — Poliedros não retangulares:** verificar pares de vértices em dois polígonos compactos.
- **PAR3 — Interação nula:** recuperar o caso separável quando M=0.
- **PAR4 — Mínimo negativo:** reproduzir o exemplo do item 5.
- **PAR5 — Mínimo na fronteira zero:** impedir classificação estrita positiva quando o mínimo é zero.
- **PAR6 — Invariância por enumeração completa:** permutar a ordem das listas de vértices sem alterar o resultado.
- **PAR7 — Ampliação de Θ:** verificar monotonicidade do mínimo.
- **PAR8 — Ampliação de P:** verificar monotonicidade do mínimo.
- **PAR9 — Correlação:** reproduzir o contraexemplo do item 6 e impedir uso indevido do teorema.
- **PAR10 — Coeficientes racionais:** comparar avaliação exata com valores conhecidos.
- **PAR11 — Duplicatas:** assegurar que vértices repetidos não alterem o mínimo.
- **PAR12 — Auditoria de domínio:** detectar restrições cruzadas omitidas que invalidariam a hipótese de produto.

**Estado:** PAR1–PAR12 propostos, não executados.

## 11. Limitações

1. A enumeração de todos os pares pode ser cara.
2. A hipótese de produto cartesiano pode ser excessivamente conservadora quando existe dependência real entre x e θ.
3. O modelo bilinear-afim não cobre funções arbitrárias.
4. Coeficientes estimados com erro não se tornam automaticamente intervalos ou poliedros válidos: é preciso construir e justificar Θ.
5. Um conjunto de incerteza mal especificado pode produzir falsa robustez ou conservadorismo excessivo.
6. O resultado matemático não valida os dados, a calibração nem a escolha substantiva dos limites e margens.

## 12. Relação com os Cadernos 039–041

- **039:** certificação contínua por extremos globais e limites externos.
- **040:** programação linear e certificados duais para funções afins.
- **041:** enumeração exata de vértices para objetivos afins em poliedros compactos.
- **042:** extensão para coeficientes incertos em produto cartesiano poliedral, com objetivo bilinear-afim e enumeração de pares de vértices.

O Caderno 042 amplia a classe de incerteza, mas também delimita com precisão onde a propriedade deixa de valer: conjuntos correlacionados não podem ser tratados como produtos independentes sem prova.

## 13. Estado de validação

**Demonstrado neste caderno:** teorema de mínimo em pares de vértices para produto cartesiano de poliedros compactos e objetivo bilinear-afim; monotonicidade do mínimo sob ampliação do conjunto admissível; contraexemplo para domínio conjunto correlacionado.

**Não realizado:** implementação, execução de PAR1–PAR12, benchmark, simulação, aplicação a dados reais, comparação computacional com solver ou revisão bibliográfica sistemática.

Os exemplos são analíticos. Não há resultados experimentais nem alegação de superioridade computacional.

Fórmulas 001–122 permanecem intactas. Nenhuma fórmula numerada foi criada.

## 14. Glossário

- \(x\): vetor de estado/parâmetros em \(\mathbb R^d\).
- \(\theta\): vetor de incerteza paramétrica em \(\mathbb R^k\).
- \(\mathcal P\): poliedro admissível para x.
- \(\Theta\): poliedro admissível para θ.
- \(V,W\): conjuntos completos de vértices de \(\mathcal P,\Theta\).
- \(\operatorname{conv}\): envoltória convexa.
- \(q(x,\theta)\): função bilinear-afim.
- \(\beta_0\): termo constante.
- \(a,b\): vetores de coeficientes lineares.
- \(M\): matriz de interação entre x e θ.
- \(c_0,C,d\): parâmetros da representação alternativa dos coeficientes incertos.
- \(q_i\): funções usadas nas condições P+, P− e A.
- \(m_i^{rob}\): mínimo global robusto da função \(q_i\).
- \(r,s\): quantidades de vértices em V e W, respectivamente, quando usados como limites de soma.
- \(\alpha_i,\gamma_j\): pesos convexos não negativos, cada família somando um.
- \(\Omega\): conjunto admissível conjunto, possivelmente correlacionado.
- \(P_+,P_-,A,U\): classes de decisão definidas nos cadernos anteriores.
- PAR1–PAR12: testes propostos, ainda não executados.

## 15. Próxima etapa

A próxima etapa deverá investigar conjuntos de incerteza correlacionados sem recorrer à falsa hipótese de produto cartesiano. Prioridade: identificar subclasses em que o objetivo bilinear admite certificação exata ou limites verificáveis, e construir contraexemplos que separem relaxação segura de conclusão indevida.

**Integridade histórica:** Cadernos 001–041 e Fórmulas 001–122 preservados. Nenhum registro anterior foi substituído ou renumerado.
