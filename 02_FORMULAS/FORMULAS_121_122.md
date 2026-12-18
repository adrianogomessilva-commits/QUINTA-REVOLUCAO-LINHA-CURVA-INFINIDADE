# Fórmulas 121–122 — Recorrência de episódios e variabilidade das intensidades

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Status:** registro de continuidade reconstruído a partir do histórico de trabalho disponível; requer conferência com os registros originais. As expressões são propostas metodológicas, não leis científicas validadas.

## Relação com as Fórmulas 119–120

A Fórmula 119 classifica a relação entre duas características em cada escala. A Fórmula 120 identifica um padrão P–A–P e compara as assinaturas da relação entre a primeira e a última presença. A Fórmula 121 amplia a análise para múltiplos episódios; a Fórmula 122 examina a estabilidade e a variabilidade das intensidades observadas entre reaparecimentos.

Os estados são:
- `P`: presença confirmada segundo o protocolo;
- `A`: ausência confirmada somente dentro do alcance e da sensibilidade do protocolo;
- `U`: desconhecida ou indeterminada;
- `NA`: não aplicável.

Não detectar uma relação não prova sua ausência. Estados U e NA não podem ser convertidos automaticamente em A ou zero.

---

## Fórmula 121 — Identificação de múltiplos reaparecimentos de uma mesma relação e análise de recorrência entre escalas

\[
\begin{aligned}
\mathcal Q_{r,s}^{(n)}(W;\Sigma)=
\{&(i_\ell,j_\ell,k_\ell)\mid 1\leq\ell\leq n,\\
&1\leq i_\ell<j_\ell<k_\ell\leq m,\\
&\chi_{r,s}(\sigma_{i_\ell})=\mathsf P,\\
&\chi_{r,s}(\sigma_{j_\ell})=\mathsf A,\\
&\chi_{r,s}(\sigma_{k_\ell})=\mathsf P,\\
&k_\ell<i_{\ell+1}\text{ para }1\leq\ell<n
\}.
\end{aligned}
\]

O vetor de intervalos entre episódios consecutivos é:

\[
\mathbf G_{r,s}^{(n)}=
\left(i_{\ell+1}-k_\ell\right)_{\ell=1}^{n-1}.
\]

### Significado de todos os símbolos e operadores

- \(\mathcal Q_{r,s}^{(n)}\): conjunto ordenado de episódios P–A–P identificados para a relação entre as características r e s.
- \(r,s\): identificadores das duas características cuja relação está sendo examinada.
- \(n\): quantidade de episódios incluídos no conjunto.
- \(W\): janela, domínio ou recorte de observação.
- \(\Sigma\): conjunto ordenado de escalas examinadas.
- \(\sigma_i\): escala identificada pelo índice i.
- \(m\): quantidade total de escalas na sequência.
- \(\ell\): índice que identifica um episódio, variando de 1 a n.
- \(i_\ell\): índice da escala da primeira presença confirmada no episódio ℓ.
- \(j_\ell\): índice da escala da ausência intermediária confirmada no episódio ℓ.
- \(k_\ell\): índice da escala da presença posterior confirmada no episódio ℓ.
- \(\chi_{r,s}(\sigma)\): função classificadora do estado da relação entre r e s na escala indicada; sua definição operacional depende do protocolo da Fórmula 119.
- \(\mathsf P\): presença confirmada da relação conforme os critérios definidos.
- \(\mathsf A\): ausência confirmada da relação-alvo dentro do alcance e da sensibilidade do protocolo.
- \(\mathbf G_{r,s}^{(n)}\): vetor que registra os intervalos, em índices de escala, entre o reaparecimento de um episódio e o início do episódio seguinte.
- \(i_{\ell+1}\): índice inicial do episódio seguinte ao episódio ℓ.
- \(n-1\): número de intervalos entre n episódios ordenados.
- \(1\leq\ell\leq n\): restrição do índice do episódio ao intervalo de 1 até n.
- \(1\leq i_\ell<j_\ell<k_\ell\leq m\): restrição que mantém os três índices dentro da sequência e em ordem crescente.
- \(k_\ell<i_{\ell+1}\): condição de separação entre episódios consecutivos; o início do episódio seguinte deve ocorrer depois do índice final do episódio anterior.
- \(i_{\ell+1}-k_\ell\): diferença entre índices que representa o intervalo em posições da sequência, não necessariamente distância física, temporal ou métrica entre escalas.
- \(\{\ \}\): delimitadores de conjunto.
- \((\ ,\ ,\ )\): agrupamento dos três índices que compõem cada episódio.
- \(\mid\): “tal que”, na definição do conjunto.
- \(\in\): pertencimento a um conjunto.
- \(=\): igualdade.
- \(<\): menor que.
- \(\leq\): menor ou igual a.
- \(-\): subtração.
- \((\cdot)_{\ell=1}^{n-1}\): construção do vetor usando os valores correspondentes aos índices de ℓ indicados.
- Sobrescrito \((n)\): identifica a quantidade n de episódios considerada; não representa potência.
- Subscritos \(r,s\): identificam as características relacionadas.
- Subscrito \(\ell\): identifica o episódio.
- \(\Sigma\) e \(W\): delimitam o conjunto de escalas e o recorte de observação ao qual a análise pertence.

### Interpretação e limites

A fórmula organiza múltiplos padrões P–A–P e calcula intervalos entre episódios consecutivos segundo a regra de separação indicada. Ela permite investigar recorrência e espaçamento entre padrões de reaparecimento em uma sequência de escalas.

A condição de não sobreposição é uma regra operacional candidata, não uma solução universal para a enumeração dos episódios. Triplos permissivos, episódios contínuos, episódios máximos e seleção não sobreposta podem produzir contagens diferentes. A regra escolhida deve ser declarada e submetida a análise de sensibilidade.

A diferença entre índices não é automaticamente uma distância física ou temporal. Para interpretar os intervalos como distâncias entre escalas, é necessário usar os valores efetivos das escalas e uma métrica justificada.

A sequência P–A–P entre escalas não significa, por si só, desaparecimento e retorno no tempo, nem demonstra causalidade ou independência entre episódios.

---

## Fórmula 122 — Estabilidade e variabilidade da intensidade entre reaparecimentos

Considere o vetor das intensidades comparáveis:

\[
\mathbf q_{r,s}^{(n)}=(q_1,q_2,\ldots,q_n).
\]

A média descritiva é:

\[
\bar q_{r,s}^{(n)}=\frac{1}{n}\sum_{\ell=1}^{n}q_\ell.
\]

A variância descritiva, usando divisor n, é:

\[
V_{q,r,s}^{(n)}=
\frac{1}{n}\sum_{\ell=1}^{n}
\left(q_\ell-\bar q_{r,s}^{(n)}\right)^2.
\]

O desvio-padrão descritivo é:

\[
SD_{q,r,s}^{(n)}=\sqrt{V_{q,r,s}^{(n)}}.
\]

Quando a escala da medida for de razão e a média não estiver próxima de zero, o coeficiente de variação pode ser calculado por:

\[
CV_{q,r,s}^{(n)}=
\frac{SD_{q,r,s}^{(n)}}{|\bar q_{r,s}^{(n)}|}\times100\%.
\]

### Significado de todos os símbolos e operadores

- \(\mathbf q_{r,s}^{(n)}\): vetor de n medidas de intensidade da relação entre r e s, uma para cada reaparecimento incluído.
- \(r,s\): identificadores das duas características cuja relação está sendo medida.
- \(n\): quantidade de intensidades válidas e comparáveis incluídas no cálculo.
- \(q_\ell\): intensidade medida no episódio ℓ, segundo uma métrica previamente declarada.
- \(\bar q_{r,s}^{(n)}\): média aritmética das n intensidades.
- \(V_{q,r,s}^{(n)}\): variância descritiva das intensidades, calculada com divisor n.
- \(SD_{q,r,s}^{(n)}\): desvio-padrão descritivo, raiz quadrada da variância.
- \(CV_{q,r,s}^{(n)}\): coeficiente de variação percentual das intensidades.
- \(\ell\): índice do episódio, de 1 a n.
- \(\sum_{\ell=1}^{n}\): soma dos valores de q desde o primeiro até o n-ésimo episódio.
- \(1/n\): fator de divisão por n para obter a média ou a variância descritiva.
- \(q_\ell-\bar q_{r,s}^{(n)}\): desvio da intensidade do episódio ℓ em relação à média.
- \((\cdot)^2\): elevação ao quadrado do desvio.
- \(\sqrt{\ \ }\): raiz quadrada.
- \(|\bar q_{r,s}^{(n)}|\): valor absoluto da média, usado no denominador do CV.
- \(\times100\%\): conversão da razão em porcentagem.
- \((q_1,\ldots,q_n)\): sequência ordenada das intensidades; as reticências indicam os componentes intermediários.
- \(=\): igualdade.
- \(\frac{a}{b}\): divisão de a por b.
- Sobrescrito \((n)\): identifica o conjunto de n episódios usado; não é potência.
- Subscritos \(r,s\): identificam a relação investigada; o subscrito q identifica a grandeza de intensidade.

### Condições de uso e interpretação

1. As intensidades devem representar a mesma grandeza, com unidades, orientação, definição operacional e método comparáveis.
2. Intensidades não comparáveis devem permanecer fora do cálculo ou ser registradas como indeterminadas; não se deve preencher lacunas com zero.
3. A variância com divisor n é uma descrição do conjunto observado. Quando o objetivo for estimar uma variância populacional a partir de uma amostra independente, pode ser pertinente avaliar a estimativa com divisor n−1. A escolha depende do desenho e deve ser explicitada.
4. Com n = 1, a intensidade observada pode ser descrita, mas não há base para estimar variabilidade entre reaparecimentos.
5. O coeficiente de variação não é apropriado para escalas que não sejam de razão, para médias próximas de zero ou quando o zero da medida não tiver significado proporcional.
6. Episódios podem ser dependentes ou sobrepostos. A variância descritiva continua descrevendo os valores observados, mas inferências e intervalos de incerteza não devem tratar episódios dependentes como observações independentes.
7. Baixa variância não prova que o mecanismo subjacente seja invariável. Alta variância não prova que o mecanismo tenha mudado.

## Exemplo ilustrativo, sem dados empíricos

Se três episódios apresentarem intensidades comparáveis, o vetor \(\mathbf q\) conterá três valores. A média resume o nível central; a variância e o desvio-padrão descrevem a dispersão observada. O CV só será interpretável se as condições de escala de razão e média afastada de zero forem satisfeitas. Nenhum valor deve ser inventado quando não houver medições.

## Questões ainda abertas

- Definir e justificar a regra de enumeração de episódios da Fórmula 121, comparando triplos permissivos, episódios contínuos, máximos e não sobrepostos.
- Avaliar se o vetor de intervalos deve permanecer em índices ou usar distância real entre escalas.
- Estudar dependência entre episódios e propagação da incerteza para a Fórmula 122.
- Definir critérios de comparabilidade de intensidade por domínio.
- Testar se as métricas acrescentam informação em comparação com métodos de referência, sem presumir vantagem.

**Integridade histórica:** este documento organiza o conteúdo recuperável das Fórmulas 121–122. Não afirma ser transcrição literal dos registros originais. Quando os originais forem recuperados, devem ser confrontados e, se necessário, complementados em nova revisão, sem apagar este histórico.
