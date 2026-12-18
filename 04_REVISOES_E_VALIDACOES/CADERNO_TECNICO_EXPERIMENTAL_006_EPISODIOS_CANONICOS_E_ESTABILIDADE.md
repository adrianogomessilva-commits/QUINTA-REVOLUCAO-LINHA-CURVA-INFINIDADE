# Caderno Técnico Experimental 006 — Episódios canônicos, sobreposição e estabilidade das intensidades

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** análise lógico-computacional das Fórmulas 120–122  
**Status:** testes sintéticos reproduzíveis e proposta de operacionalização; não é validação empírica.

## 1. Objetivo

Os Cadernos 001 e 002 mostraram que a fórmula de identificação P–A–P pode retornar várias combinações de índices que compartilham pontos. O objetivo agora é separar quatro objetos que não devem ser confundidos:

1. **Triplo matematicamente admissível:** qualquer ((i,j,k)) com presença em i, ausência em j e presença em k, na ordem exigida pela Fórmula 120.
2. **Episódio contínuo candidato:** um bloco P seguido por um bloco não vazio de A e depois por P, sem atravessar U ou NA e sem outra P dentro do intervalo.
3. **Conjunto de episódios não sobrepostos:** seleção de episódios candidatos em que o fim de um antecede estritamente o início do seguinte, conforme a condição da Fórmula 121.
4. **Série de intensidades de episódios:** os valores (q_ell) usados na Fórmula 122, que só podem ser comparados quando a métrica é consistente e o desenho permite interpretação estatística.

A distinção é necessária para não transformar combinações combinatórias em eventos independentes nem inferir estabilidade a partir de amostras minúsculas.

## 2. Três regras comparadas para classificar P–A–P

### Regra A — Enumeração permissiva de triplos

Manter a definição geral da Fórmula 120: selecionar quaisquer índices (i<j<k) tais que:

[
chi(sigma_i)=mathsf P,qquad
chi(sigma_j)=mathsf A,qquad
chi(sigma_k)=mathsf P.
]

Essa regra é útil para pesquisar padrões em posições não necessariamente contíguas. Entretanto, um mesmo segmento pode gerar diversos triplos. Um estado U ou NA entre i e k não impede, pela expressão atual, a existência de um j intermediário classificado A.

**Interpretação correta:** a saída é um conjunto de combinações de posições que satisfazem os estados selecionados. Não é automaticamente uma contagem de episódios independentes.

### Regra B — Episódio contínuo estrito

Como teste operacional adicional, considera-se um candidato ((i,j,k)) quando:
- o estado inicial é P;
- o estado final é P;
- existe pelo menos uma escala entre i e k;
- todos os estados intermediários entre i e k são A;
- não há P, U ou NA entre os extremos;
- se houver várias posições consecutivas A, registra-se o bloco inteiro e escolhe-se o primeiro índice A como j representativo, apenas para manter a notação de triplo.

Esta regra é mais restritiva do que a Fórmula 120. É uma **proposta de extração de episódio canônico**, não uma alteração retroativa da Fórmula 120.

### Regra C — Episódios canônicos não sobrepostos

Depois de gerar intervalos candidatos ([i,k]), selecionar um conjunto no qual:

[
k_ell < i_{ell+1}.
]

Essa é a condição estrita de separação que já aparece na Fórmula 121. Uma escala não pode ser o extremo final de um episódio e o extremo inicial do seguinte.

O problema passa a ser uma versão do problema clássico de seleção de intervalos não sobrepostos: escolher o maior número de intervalos compatíveis. Para intervalos de mesmo peso, a estratégia de ordenar pelo menor fim e selecionar o próximo intervalo que começa depois do fim anterior maximiza a quantidade selecionada. O argumento clássico é a troca por um intervalo que termina primeiro; a prova depende de o objetivo ser maximizar o número de intervalos, sem pesos diferentes.

Referência didática universitária sobre o algoritmo de seleção de intervalos:
https://cusack.hope.edu/DAIADS/Content/Algorithms/Greedy/Interval%20Scheduling.html

**Cuidado:** usar esse algoritmo determina um conjunto máximo de episódios não sobrepostos segundo a regra adotada. Não demonstra que esse conjunto seja a única interpretação científica possível do fenômeno. Se episódios tiverem pesos, importância ou incerteza diferentes, o problema deixa de ser o caso simples não ponderado.

## 3. Testes sintéticos de sequências de estados

Foram construídas sequências de estados conhecidas para comparar as três regras.

| Sequência | Estados | Triplos permissivos (A) | Episódios contínuos (B) | Seleção não sobreposta (C) |
|---|---|---:|---:|---:|
| Único episódio | P-A-P | 1 | 1 | 1 |
| Episódios com presença compartilhada | P-A-P-A-P | 4 | 2 | 1 |
| Episódios separáveis por duas observações P | P-A-P-P-A-P | 6 | 2 | 2 |
| Bloco de ausência com várias escalas | P-A-A-A-P | 3 | 1 | 1 |
| Bloco de presença com várias escalas | P-P-A-P-P | 4 | 1 | 1 |
| U interrompe a sequência | P-A-U-P-A-P | 4 | 1 | 1 |
| Dois episódios separados por U | P-A-P-U-P-A-P | 6 | 2 | 2 |
| Sequência longa | P-A-A-P-P-A-P-A-A-P | 22 | 3 | 2 |

### O que os testes demonstram

- **P-A-A-A-P:** a Regra A conta três triplos, porque qualquer uma das três posições A pode ser j. A Regra B reconhece um único bloco contínuo de ausência. Isso evita multiplicar artificialmente um episódio por haver mais escalas observadas no mesmo bloco.
- **P-A-P-A-P:** há duas transições P–A–P que compartilham a posição central P. A Regra B conta dois candidatos; a Regra C mantém apenas um, pois a Fórmula 121 exige separação estrita. Esse comportamento é uma escolha de não sobreposição, não um erro aritmético.
- **P-A-P-P-A-P:** existem duas posições P consecutivas entre as ausências. A seleção estrita consegue escolher dois episódios: ((1,2,3)) e ((4,5,6)).
- **P-A-U-P-A-P:** a Fórmula 120 ainda permite encontrar triplos que cruzam U, pois não contém uma condição de continuidade. A Regra B rejeita a primeira passagem por causa do U e identifica apenas o episódio posterior completamente determinado.
- **P-A-P-U-P-A-P:** o U não elimina os episódios antes ou depois dele; apenas impede que um episódio seja construído atravessando o estado desconhecido.

## 4. Reanálise do exemplo de nove escalas do Caderno 002

O perfil do exemplo era:

[
(mathsf P,mathsf U,mathsf A,mathsf A,mathsf A,mathsf A,mathsf P,mathsf P,mathsf P).
]

A enumeração permissiva gera 12 triplos, combinando a primeira P, quatro escolhas possíveis de A e três escolhas de P final:

[
1	imes4	imes3=12.
]

Mas, pela Regra B, não existe episódio contínuo P–A–P confirmado: o U na segunda posição interrompe o caminho entre a primeira P e o bloco A; as três posições P finais são contíguas e não têm ausência intermediária. Portanto:

- triplos admissíveis da Fórmula 120: **12**;
- episódios contínuos estritos confirmados: **0**;
- episódios não sobrepostos selecionáveis: **0**.

Isso não invalida os 12 triplos da Fórmula 120: demonstra que eles respondem a uma pergunta mais permissiva do que a pergunta “quantos episódios contínuos confirmados ocorreram?”. As duas quantidades precisam ter nomes diferentes nos registros.

## 5. Regra determinística candidata para a Fórmula 121

Para fins de futuros experimentos, fica proposta a seguinte rotina, ainda não incorporada formalmente à fórmula:

1. ordenar as escalas segundo a regra definida no estudo;
2. identificar cada bloco contínuo de estados A;
3. aceitar como candidato apenas um bloco A inteiramente situado entre uma P imediatamente anterior e uma P imediatamente posterior, sem U, NA ou outra P no interior;
4. representar o episódio pelo início P, pelo primeiro índice do bloco A e pela P final, conservando também os limites completos do bloco A;
5. ordenar os candidatos pelo índice final k, depois pelo índice inicial i e, em caso de empate, pelo índice j;
6. percorrer os candidatos, aceitando o próximo somente quando (i>k_{mathrm{último}}), equivalente à condição estrita (k_ell<i_{ell+1});
7. guardar tanto os candidatos descartados por sobreposição quanto os selecionados, para que a seleção não apague informação.

Esse procedimento é análogo à seleção de intervalos de fim mais cedo para maximizar a quantidade de intervalos não sobrepostos. A prova de otimalidade vale para o objetivo específico de maximizar a quantidade de intervalos de igual peso; não vale automaticamente para maximizar intensidade, relevância ou qualidade dos episódios.

## 6. Consequências para a Fórmula 121

A Fórmula 121 já inclui a condição (k_ell<i_{ell+1}), mas ainda não especifica:
- como os triplos candidatos são criados;
- se o padrão exige continuidade dos estados intermediários;
- como resolver vários valores de j para o mesmo par (i,k);
- como lidar com U e NA entre os extremos;
- se o objetivo é maximizar número de episódios, preservar todos os episódios compatíveis ou privilegiar algum critério de qualidade;
- qual regra determinística decide entre soluções empatadas.

**Resultado:** a condição de não sobreposição é necessária para a sequência de episódios escolhida, mas não é suficiente para definir sozinha a construção do conjunto. A Regra B/C é uma candidata operacional a ser testada, não uma modificação já aprovada da Fórmula 121.

## 7. Revisão estatística da Fórmula 122

A Fórmula 122 usa a sequência de intensidades comparáveis:

[
mathbf q^{(n)}=(q_1,q_2,ldots,q_n)
]

e a variância descritiva:

[
V_{mathrm{pop}}=rac{1}{n}sum_{ell=1}^{n}(q_ell-ar q)^2.
]

Essa expressão descreve a dispersão do conjunto finito de episódios observados. Se os episódios forem uma amostra usada para inferir a variabilidade de um processo maior, usa-se frequentemente a variância amostral:

[
s_q^2=rac{1}{n-1}sum_{ell=1}^{n}(q_ell-ar q)^2,qquad ngeq2.
]

As duas expressões respondem a perguntas diferentes:
- divisor n: dispersão do conjunto observado completo;
- divisor n−1: estimador não viesado da variância populacional sob amostragem independente e identicamente distribuída, com média estimada.

O divisor n−1 não corrige dependência temporal ou sobreposição entre episódios. Se os episódios forem dependentes, a inferência exige métodos que respeitem a dependência, por exemplo bootstrap em blocos sob as respectivas hipóteses. A literatura sobre bootstrap de séries temporais discute precisamente esse problema.

Referências:
- Politis, D. N. (2003), *The Impact of Bootstrap Methods on Time Series Analysis*, Statistical Science, 18(2), 219–230: https://projecteuclid.org/journals/statistical-science/volume-18/issue-2/The-Impact-of-Bootstrap-Methods-on-Time-Series-Analysis/10.1214/ss/1063994977.pdf
- Documentação do pacote ARCH sobre bootstrap de séries temporais, incluindo stationary e circular block bootstrap e suas hipóteses: https://arch.readthedocs.io/en/latest/bootstrap/timeseries-bootstraps.html

## 8. Cálculo numérico: três intensidades

Foi retomado o exemplo ilustrativo:

[
q_1=0{,}70,qquad q_2=0{,}74,qquad q_3=0{,}68.
]

Média:

[
ar q=rac{0{,}70+0{,}74+0{,}68}{3}=0{,}706667.
]

Soma dos quadrados dos desvios:

[
sum(q_ell-ar q)^2=0{,}001866667.
]

| Medida | Divisor n (descritiva) | Divisor n−1 (amostral) |
|---|---:|---:|
| Variância | 0,000622222 | 0,000933333 |
| Desvio-padrão | 0,024944 | 0,030551 |
| CV percentual | 3,53% | 4,32% |

A média é a mesma; a estimativa amostral de dispersão é maior porque compensa o uso de uma média estimada com apenas três observações.

### Intervalo ilustrativo para a média

Sob as hipóteses fortes de episódios independentes, distribuição aproximadamente normal e amostra representativa, o intervalo t de 95% para a média seria:

[
[0{,}6308;;0{,}7826].
]

Com apenas três valores, o intervalo é amplo. E como as intensidades foram um exemplo sintético, não se trata de intervalo de confiança de uma população real; serve apenas para mostrar como a incerteza cresce quando há poucos episódios.

## 9. CV: quando a Fórmula 122 deve bloquear a medida

O coeficiente de variação é útil quando os dados estão em escala de razão, têm zero significativo e a razão entre desvio-padrão e média possui interpretação substantiva. Não deve ser tratado como medida universal de estabilidade.

Em especial:
- se a média for zero ou próxima de zero, o CV é indefinido ou instável;
- com valores negativos, a interpretação pode ficar ambígua;
- se q for uma medida limitada, ordinal ou cujo zero não sustenta interpretação de razão, o CV pode ser inadequado;
- o sinal não deve ser descartado automaticamente usando (|q|), caso direção seja relevante;
- CV baixo não prova invariância causal ou estrutural.

Para (q=|r|), em que r é uma correlação, há uma cautela específica: a medida é limitada entre 0 e 1. Embora zero indique ausência de associação linear na amostra, afirmar que uma correlação de 0,8 representa “duas vezes a intensidade” de 0,4 não tem interpretação física direta. Portanto, o CV de magnitudes de correlação pode ser calculado como descrição aritmética, mas sua interpretação substantiva deve ser considerada **condicional ou bloqueada**, salvo justificativa de domínio.

Alternativas mais transparentes:
- desvio-padrão;
- amplitude e intervalo interquartil;
- desvio absoluto mediano (MAD);
- intervalos de incerteza por escala;
- análise separada de direção e magnitude;
- transformações específicas do coeficiente de correlação, quando os pressupostos estatísticos forem atendidos.

## 10. Regras de qualidade propostas para Fórmula 122

Antes de calcular estabilidade, verificar:

1. (ngeq2) para estimar dispersão entre episódios; com n=1, não declarar estabilidade, mesmo que a variância descritiva seja numericamente zero.
2. Todos os valores q medem a mesma grandeza e usam escala, unidade, direção e definição comparáveis.
3. Episódios sobrepostos ou dependentes devem ser identificados; não presumir independência.
4. O denominador da variância deve refletir a pergunta: n para descrição do conjunto observado; n−1 para estimativa amostral sob as hipóteses apropriadas.
5. O CV só é liberado quando escala e média autorizam interpretação de razão.
6. Ausência de q ou não comparabilidade não é valor zero: a observação deve ser bloqueada ou marcada indeterminada.
7. Uma dispersão pequena descreve os valores observados, não prova um mecanismo constante.

Essas regras são uma proposta de qualidade para a aplicação da Fórmula 122; não alteram a expressão já registrada.

## 11. Resultado consolidado desta bateria

**Aprovado como achado lógico dos testes sintéticos:**
- triplos permissivos e episódios contínuos são objetos diferentes;
- blocos A repetidos podem gerar vários j, mas um único episódio contínuo;
- U/NA intermediários devem impedir a afirmação de episódio contínuo confirmado;
- a condição estrita da Fórmula 121 seleciona episódios não sobrepostos e pode reduzir uma sequência compartilhada;
- variância descritiva e amostral são medidas diferentes;
- n=1 não sustenta conclusão de estabilidade;
- CV deve ter condições de uso explícitas.

**Ainda não aprovado como regra definitiva:**
- a definição canônica de episódio;
- o critério universal para selecionar episódios sobrepostos;
- a melhor métrica de q entre domínios;
- a inferência estatística sobre episódios dependentes;
- qualquer alegação de superioridade das Fórmulas 121–122.

## 12. Próximas verificações

1. Implementar testes automáticos que verifiquem sequências P/A/U/NA e todos os casos de fronteira.
2. Comparar a regra de episódios contínuos com a regra permissiva em bases sintéticas onde o número de episódios verdadeiros é conhecido.
3. Testar padrões com erros de classificação P↔A e estados U gerados por baixa sensibilidade.
4. Avaliar dependência entre episódios e intervalos por bootstrap de blocos quando os dados forem séries temporais ou espaciais.
5. Aplicar a extração a uma base pública real somente depois de definir a relação, as escalas, os métodos e os critérios antes de ver o resultado.

A sequência das fórmulas permanece intacta. Este caderno aperfeiçoa a interpretação e o protocolo de teste sem renumerar ou substituir os registros 001–122.
