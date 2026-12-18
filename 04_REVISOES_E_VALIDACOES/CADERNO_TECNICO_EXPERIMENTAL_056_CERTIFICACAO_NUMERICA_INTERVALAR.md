# Caderno Técnico Experimental 056
## Certificação numérica intervalar: propagação de erros em oráculos, limites e gap global

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitidade  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 051–055  
**Natureza:** formalização matemática condicional e protocolo de certificação  
**Status:** deduções e regras de auditoria documentadas; testes computacionais não executados.

---

## 1. Problema

Os Cadernos 051–055 construíram limites inferiores, incumbentes e gaps para problemas quadráticos com parâmetros admissíveis. O Caderno 055 introduziu conjuntos convexos compactos e oráculos de suporte.

Um solver pode retornar números aproximados. Arredondamento, tolerâncias internas, relaxações e critérios de parada podem fazer com que um número apresentado como ótimo não seja um limite matemático válido.

Este caderno estabelece como transportar intervalos certificados através dos cálculos. O objetivo não é presumir que todo solver fornece certificados: é especificar o que deve ser exigido e como declarar falha quando a garantia não existe.

## 2. Modelo de referência

Mantemos:

\[
q_p(x)=Ax^2+Dx+C,\quad
p=(A,D,C)^\mathsf T\in\mathcal K,\quad x\in[\ell,u],
\]

com \(\mathcal K\) não vazio e compacto, e:

\[
0<A_-\le A\le A_{\max}<\infty
\quad\text{para todo }p\in\mathcal K.
\]

A descrição de \(\mathcal K\), a condição de admissibilidade dos parâmetros e os limites de A devem ser verificáveis. Um solver que retorna um ponto aproximadamente viável não demonstra, por si só, que esse ponto pertence a \(\mathcal K\).

O problema continua sendo:

\[
q^*=\min_{p\in\mathcal K}\min_{x\in[\ell,u]}q_p(x).
\]

Não se altera para \(\min_x\max_pq_p(x)\).

## 3. Contrato de um oráculo certificado

Para uma função objetivo linear \(c^\mathsf Tp\), o oráculo deve retornar um intervalo:

\[
[\underline v(c),\overline v(c)]
\]

que contenha o ótimo verdadeiro:

\[
\underline v(c)
\le\min_{p\in\mathcal K}c^\mathsf Tp
\le\overline v(c).
\]

O contrato exige:

1. **Limite inferior válido:** prova ou método certificado de que nenhum ponto admissível tem objetivo abaixo de \(\underline v\).
2. **Limite superior válido:** ponto admissível identificado e avaliação superior certificada, ou outro certificado matemático equivalente.
3. **Admissibilidade:** verificação da pertença do candidato a \(\mathcal K\), inclusive restrições e tolerâncias.
4. **Aritmética controlada:** arredondamento dirigido, aritmética intervalar ou prova exata suficiente para sustentar os extremos.
5. **Rastreabilidade:** descrição do modelo, versão do solver, tolerâncias, método de certificação, precisão, estado de término e dados de entrada.
6. **Falha explícita:** se algum extremo não puder ser certificado, retornar “sem certificado”, não um valor pontual com aparência de exatidão.

Para minimizar, um ponto viável fornece um limite superior do ótimo; um limite dual ou outro argumento global válido fornece um limite inferior. A nomenclatura e o sentido dos limites devem ser conferidos para cada solver.

## 4. Propagação dos intervalos no limite local

Para uma região \(I_i=[a_i,b_i]\), defina:

\[
m_i=\frac{a_i+b_i}{2},\qquad h_i=b_i-a_i.
\]

Os três problemas lineares do Caderno 055 são:

\[
v_{i,1}=\min_{p\in\mathcal K}q_p(a_i),
\]

\[
v_{i,2}=\min_{p\in\mathcal K}q_p(b_i),
\]

\[
v_{i,3}=\min_{p\in\mathcal K}
\left(q_p(m_i)-\frac{Ah_i^2}{4}\right).
\]

O limite local verdadeiro é:

\[
L_i=\min\{v_{i,1},v_{i,2},v_{i,3}\}.
\]

Suponha que cada consulta produza um intervalo certificado:

\[
v_{i,j}\in[\underline v_{i,j},\overline v_{i,j}],
\qquad j=1,2,3.
\]

Então:

\[
\boxed{
\underline L_i=\min_j\underline v_{i,j}
\le L_i
\le
\min_j\overline v_{i,j}
=\overline L_i.
}
\]

A prova é direta: cada extremo inferior não excede seu ótimo correspondente; portanto, o mínimo dos extremos inferiores não excede o mínimo dos ótimos. Analogamente, cada ótimo não excede seu extremo superior, e o mínimo dos ótimos não excede o mínimo dos extremos superiores.

Para uma partição completa \(\mathcal I\):

\[
\underline L_{\mathcal I}=\min_i\underline L_i
\]

é um limite inferior certificado para o mínimo global, desde que a cobertura do domínio e as hipóteses do oráculo sejam válidas.

Não se deve usar o ponto médio do intervalo do solver como se fosse o ótimo. Para a certificação inferior, usa-se o extremo inferior apropriado.

## 5. Certificação de \(A_{\max}\) e da cota local

A cota do Caderno 055 é:

\[
0\le q_{i,\mathcal K}^*-L_i
\le\frac{A_{\max}h_i^2}{4}.
\]

Se o máximo de A também for calculado numericamente, exigir um limite superior certificado:

\[
A_{\max}\le\overline A.
\]

Usar então:

\[
\boxed{E_i^{\mathrm{cert}}=\frac{\overline A h_i^2}{4}.}
\]

Da mesma forma, para garantir a hipótese de convexidade quadrática estrita no parâmetro A, exigir um limite inferior certificado positivo:

\[
A\ge\underline A>0\quad\text{em }\mathcal K.
\]

Um valor estimado de Amax não é suficiente para a cota. Um limite superior excessivamente conservador continua válido, embora possa tornar a certificação menos eficiente.

## 6. Incumbente: como construir um limite superior válido

Escolha um ponto \(x_s\in[\ell,u]\) e um parâmetro \(p_s\in\mathcal K\) cuja admissibilidade tenha sido certificada.

Calcule uma avaliação intervalar:

\[
q_{p_s}(x_s)\in[\underline q_s,\overline q_s].
\]

Como \((p_s,x_s)\) é admissível:

\[
q^*\le q_{p_s}(x_s)\le\overline q_s.
\]

Logo, \(\overline q_s\) é um limite superior válido do ótimo global. Com vários pares admissíveis:

\[
\boxed{
\overline U_S=\min_s\overline q_s
}
\]

continua sendo limite superior válido.

Um candidato do solver que viole restrições, ou cuja viabilidade não possa ser certificada, não pode ser usado como incumbente certificado. Se a avaliação contém arredondamento, deve-se usar o extremo superior intervalar, não o valor arredondado central.

## 7. Gap certificado e regra de encerramento

Com cobertura integral e os certificados anteriores:

\[
\underline L_{\mathcal I}\le q^*\le\overline U_S.
\]

Defina:

\[
\boxed{
G_{\mathrm{cert}}=
\overline U_S-\underline L_{\mathcal I}.
}
\]

Se:

\[
0\le G_{\mathrm{cert}}\le\varepsilon,
\]

há certificado de aproximação absoluta com tolerância \(\varepsilon\), relativo ao modelo e aos conjuntos declarados.

Se \(G_{\mathrm{cert}}<0\), não se deve substituir por zero nem declarar sucesso. A inconsistência indica erro de sinal, falha de admissibilidade, intervalo inválido, cobertura incompleta, erro de implementação ou precisão insuficiente. O processo deve parar e abrir auditoria.

Se \(G_{\mathrm{cert}}>\varepsilon\), o resultado permanece não certificado na tolerância solicitada. Pode-se subdividir, melhorar oráculos, aumentar precisão ou obter incumbentes melhores.

## 8. Erro absoluto conhecido: conversão em intervalos

Em alguns métodos, o solver fornece um valor aproximado \(\widehat v\) e uma garantia explícita:

\[
|v-\widehat v|\le\delta.
\]

Então:

\[
v\in[\widehat v-\delta,\widehat v+\delta].
\]

Para um limite inferior, usar \(\widehat v-\delta\). Para um limite superior, usar \(\widehat v+\delta\).

Se o erro for assimétrico, usar:

\[
v\in[\widehat v-\delta_-,\widehat v+\delta_+],
\quad\delta_-,\delta_+\ge0.
\]

A garantia de erro precisa vir de uma análise matemática, aritmética intervalar ou certificado do algoritmo. Uma tolerância declarada pelo usuário, sem demonstração de que limita o erro real, não basta.

## 9. Oráculos de suporte do Caderno 055

Para o conjunto compacto convexo \(\mathcal K\), o Caderno 055 escreve cada consulta linear pela função suporte. Se a função suporte retornar um intervalo certificado:

\[
\sigma_{\mathcal K}(y)\in[\underline\sigma(y),\overline\sigma(y)],
\]

então:

\[
\min_{p\in\mathcal K}c^\mathsf Tp
=-\sigma_{\mathcal K}(-c)
\]

fica no intervalo:

\[
[-\overline\sigma(-c),-\underline\sigma(-c)].
\]

A inversão da ordem dos extremos é obrigatória ao multiplicar por −1.

Esse intervalo pode ser inserido diretamente nas três consultas locais. Não se deve trocar os extremos nem arredondar para dentro do intervalo.

## 10. Exemplo aritmético de propagação

Considere uma consulta linear cujo ótimo verdadeiro é desconhecido, mas o oráculo fornece o intervalo certificado:

\[
v_1\in[1.249,1.251].
\]

Duas outras consultas retornam:

\[
v_2\in[-0.501,-0.499],
\qquad
v_3\in[-0.251,-0.249].
\]

Então:

\[
L=\min(v_1,v_2,v_3)
\]

está contido em:

\[
L\in[-0.501,-0.499].
\]

O limite inferior local certificado é −0.501, e não −0.500, que seria apenas o centro do intervalo dominante.

Suponha uma incumbente admissível avaliada em:

\[
q(p_s,x_s)\in[-0.101,-0.099].
\]

O limite superior certificado é −0.099. Logo:

\[
G_{\mathrm{cert}}=(-0.099)-(-0.501)=0.402.
\]

Para tolerância \(\varepsilon=0.01\), não há encerramento certificado. O exemplo é puramente aritmético, não é resultado de solver nem simulação.

## 11. Protocolo operacional

1. Congelar e identificar a versão do modelo e dos dados.
2. Verificar domínio, conjunto admissível e hipóteses de A.
3. Obter limites certificados para A mínimo e máximo.
4. Para cada região, executar as três consultas locais.
5. Guardar os intervalos completos, não apenas os valores centrais.
6. Calcular o limite inferior local usando os extremos inferiores.
7. Construir incumbentes apenas com pares admissíveis certificados.
8. Avaliar incumbentes com arredondamento externo e guardar os extremos superiores.
9. Confirmar que a partição cobre o domínio sem lacunas.
10. Calcular \(G_{\mathrm{cert}}\).
11. Encerrar somente se o gap for não negativo e não exceder a tolerância.
12. Se qualquer certificado faltar, registrar “não certificado” e indicar exatamente qual condição falhou.

## 12. Limitações e distinções

- Aritmética intervalar certifica operações apenas quando entradas, operações e arredondamentos são tratados corretamente.
- Um intervalo rigoroso pode ser largo demais para atingir a tolerância.
- Um solver que informa “ótimo” ou “convergido” não necessariamente fornece prova matemática verificável.
- Viabilidade aproximada não equivale a viabilidade exata.
- Certificar o modelo não certifica que o modelo represente perfeitamente o mundo real.
- Erro de medição, incerteza paramétrica, erro de discretização, erro de relaxação e arredondamento são fontes distintas e não devem ser somadas sem justificativa.
- A tolerância \(\varepsilon\) é uma escolha de resolução, não uma prova de que o modelo é adequado.
- Não se afirma que o protocolo seja mais rápido ou superior a solvers existentes.

## 13. Testes propostos

- INT1: validar propagação de intervalos por mínimo de três consultas.
- INT2: verificar inversão de extremos na transformação por −1 da função suporte.
- INT3: comparar aritmética de precisão comum com arredondamento dirigido.
- INT4: construir caso em que ponto central parece satisfazer tolerância, mas o gap intervalar não satisfaz.
- INT5: detectar candidato aproximadamente viável que não pode ser aceito como incumbente.
- INT6: detectar gap negativo e acionar bloqueio de certificação.
- INT7: verificar limites certificados para A mínimo e máximo.
- INT8: testar partições com cobertura incompleta e sobreposição.
- INT9: propagar erro assimétrico de oráculo.
- INT10: comparar certificado intervalar e certificado racional exato em casos pequenos.
- INT11: testar estabilidade com escalas numéricas muito diferentes.
- INT12: gerar relatório reproduzível com entradas, versões, tolerâncias e certificados.

**Estado:** INT1–INT12 propostos, não executados. Não foram executados solver, testes automatizados, benchmark, simulação ou validação empírica.

## 14. Glossário

- \(q_p(x)\): função objetivo quadrática para parâmetro p.
- \(x\): variável independente.
- \(p=(A,D,C)^\mathsf T\): vetor de parâmetros.
- \(\mathcal K\): conjunto de parâmetros admissíveis.
- \(A_-,A_{\max}\): limites inferior e superior verdadeiros do coeficiente A.
- \(\underline A,\overline A\): limites certificados usados para provar as restrições de A.
- \(\ell,u\): extremos do domínio.
- \(I_i=[a_i,b_i]\): região i da partição.
- \(m_i,h_i\): ponto médio e largura da região.
- \(v_{i,j}\): ótimo da j-ésima consulta local na região i.
- \(\underline v,\overline v\): extremos inferior e superior certificados de um ótimo.
- \(L_i\): limite local verdadeiro.
- \(\underline L_i,\overline L_i\): intervalo certificado que contém \(L_i\).
- \(\mathcal I\): partição do domínio.
- \(\underline L_{\mathcal I}\): limite inferior global certificado da partição.
- \(x_s,p_s\): ponto e parâmetro admissíveis usados na incumbente.
- \(\underline q_s,\overline q_s\): extremos da avaliação intervalar do par admissível.
- \(S\): conjunto de pares admissíveis avaliados.
- \(\overline U_S\): limite superior certificado do ótimo global.
- \(G_{\mathrm{cert}}\): gap certificado.
- \(\varepsilon\): tolerância absoluta de encerramento.
- \(\delta,\delta_-,\delta_+\): cotas de erro numérico simétrico ou assimétrico.
- \(\sigma_{\mathcal K}\): função suporte do conjunto de parâmetros.
- \(y,c\): vetores de direção e coeficientes na função suporte.
- \(\min,\max\): operadores de mínimo e máximo.
- \(\in\): relação de pertinência.
- \(\le,\ge\): relações de ordem.
- \([\underline v,\overline v]\): intervalo fechado que contém o valor verdadeiro.

## 15. Integridade histórica e próxima etapa

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–055 permanecem preservados.

**Realizado:** contrato de oráculo; propagação intervalar das três consultas locais; limites certificados para A; construção correta de incumbente; gap com regra de bloqueio; transformação intervalar da função suporte; protocolo operacional e exemplo aritmético.

**Não realizado:** testes INT1–INT12, implementação, solver, benchmark, simulação ou validação empírica.

**Próxima etapa:** estudar certificados verificáveis independentes do solver — por exemplo, certificados duais, decomposições racionais e provas de viabilidade — e definir como um terceiro pode conferir os limites sem confiar apenas no relatório do programa que os produziu.
