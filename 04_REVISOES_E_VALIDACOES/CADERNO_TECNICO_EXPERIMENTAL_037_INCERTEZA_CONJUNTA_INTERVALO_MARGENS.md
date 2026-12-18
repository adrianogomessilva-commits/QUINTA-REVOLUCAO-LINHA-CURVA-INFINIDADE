# Caderno Técnico Experimental 037 — Incerteza conjunta do intervalo e das margens

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** extensão matemática condicional; testes propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo

Os Cadernos 034–036 trataram da incerteza das margens, da assimetria e da precisão numérica. Este caderno reúne, numa única regra conservadora, a incerteza dos dois limites do intervalo e das duas margens.

A distinção central é entre:
- incerteza estatística que originou o intervalo;
- incerteza numérica/representacional sobre os limites calculados;
- incerteza substantiva sobre as margens de relevância.

Essas fontes não devem ser somadas ou confundidas sem um modelo explícito. Aqui, cada uma é representada por um conjunto admissível e a regra exige que a conclusão resista a todas as configurações admissíveis.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada ou alterada. Fórmulas 001–122 preservadas.

## 2. Domínio e conjuntos admissíveis

Sejam os limites verdadeiros/pretendidos do intervalo representados por:
\[
L\in\mathcal L=[L_{min},L_{max}],\qquad
H\in\mathcal H=[H_{min},H_{max}].
\]
Usa-se H para o limite superior incerto, evitando confundi-lo com o estado U de indeterminação.

Exige-se que o conjunto conjunto de pares de limites admissíveis \(\mathcal I\subseteq\mathcal L\times\mathcal H\) seja não vazio e contenha apenas intervalos válidos:
\[
(L,H)\in\mathcal I\implies L\leq H.
\]

As margens admissíveis são:
\[
\Delta_+\in\mathcal D_+,qquad
\Delta_-\in\mathcal D_-,
\]
com margens estritamente positivas. O conjunto completo de configurações admissíveis pode ser um conjunto conjunto:
\[
\Omega\subseteq\mathcal I\times\mathcal D_+\times\mathcal D_-,
\qquad \Omega\ne\varnothing.
\]
Não se presume independência probabilística entre limites e margens.

Quando só se conhecem faixas retangulares, definem-se seus extremos. Quando há dependência ou combinações impossíveis, deve-se conservar \(\Omega\) e não criar combinações artificiais.

## 3. Regra robusta por extremos

Se as combinações extremas relevantes são admissíveis — como ocorre no produto cartesiano de faixas —, as condições necessárias e suficientes baseadas nas projeções são:

\[
P_+^{rob}\iff L_{min}>\Delta_{+,max},
\]
\[
P_-^{rob}\iff H_{max}<-\Delta_{-,max},
\]
\[
A^{rob}\iff
L_{min}>-\Delta_{-,min}
\quad\land\quad
H_{max}<\Delta_{+,min},
\]
\[
U^{rob}\iff
\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]

Essas condições garantem a conclusão para todas as combinações admissíveis. Para conjuntos conjuntos restritos, a formulação exata é universal:
- P+ robusto se, para todo \(\omega\in\Omega\), o limite inferior e a margem positiva satisfazem a regra P+;
- P− robusto se, para todo \(\omega\in\Omega\), o limite superior e a margem negativa satisfazem a regra P−;
- A robusto se, para todo \(\omega\in\Omega\), as duas desigualdades de equivalência são satisfeitas;
- U robusto é a negação conjunta das três conclusões robustas.

**Nota de precisão lógica:** os extremos das projeções fornecem condições necessárias e suficientes quando as combinações extremas relevantes são admissíveis, como no produto cartesiano de faixas independentes. Se \(\Omega\) impõe dependências que excluem essas combinações, os extremos isolados podem ser conservadores, mas não necessariamente necessários. Nesse caso, usar a definição universal sobre \(\Omega\).

## 4. Proposição 1 — Exclusividade e exaustividade

Sob \(\Omega\ne\varnothing\), intervalos admissíveis válidos (\(L\leq H\)) e margens positivas, as três conclusões robustas P+, P− e A são mutuamente exclusivas. Definindo U robusto como a negação das três, as quatro saídas são exaustivas.

**Demonstração de exclusividade:**
- P+ e P− simultâneos exigiriam, para todas as configurações, contraste estritamente acima de uma margem positiva e abaixo de uma margem negativa. Para qualquer configuração admissível, isso contradiz a ordenação dos limites e a positividade das margens.
- P+ e A simultâneos exigiriam que o limite inferior estivesse acima da margem positiva e, ao mesmo tempo, dentro da região de equivalência; como as margens são positivas e o intervalo é válido, as condições não podem coexistir na mesma configuração.
- P− e A simultâneos são contraditórios pelo argumento simétrico.
- U é a negação das outras três saídas e, portanto, não se sobrepõe a elas.

**Exaustividade:** para qualquer entrada válida, ou ao menos uma das três conclusões robustas vale, ou nenhuma vale. No segundo caso, a definição atribui U. Logo, exatamente uma saída é atribuída. □

A prova é condicional às definições e à validade do conjunto admissível. Não demonstra que os conjuntos de incerteza foram construídos corretamente.

## 5. Proposição 2 — Monotonicidade conservadora

Considere ampliar o conjunto admissível de incerteza, mantendo a regra de decisão:
\[
\Omega_1\subseteq\Omega_2.
\]
Se uma classificação P+ ou P− ou A é robusta em \(\Omega_2\), ela também é robusta em \(\Omega_1\). O inverso não é garantido.

**Demonstração:** uma afirmação universal válida para todos os elementos de \(\Omega_2\) permanece válida para qualquer subconjunto não vazio \(\Omega_1\). Ao ampliar a incerteza, uma conclusão pode deixar de ser garantida; não pode tornar-se garantida apenas pela ampliação. □

Essa propriedade fundamenta a regra conservadora: aumentar honestamente a incerteza pode converter P/A em U, mas não deve produzir uma conclusão mais forte.

## 6. Relação com os Cadernos 031–036

1. Com limites conhecidos e margens fixas, recupera-se a regra local do Caderno 031.
2. Com limites conhecidos e uma faixa simétrica de margem, recupera-se o caso do Caderno 034.
3. Com limites conhecidos e faixas distintas para as margens, recupera-se o Caderno 035.
4. Com limites incertos por erro de representação e margens fixas, recupera-se a expansão conservadora do Caderno 036.
5. Com todas as incertezas reduzidas a pontos únicos, a regra retorna exatamente à decisão determinística de referência.

As reduções são algébricas, condicionadas às definições; não são validação estatística nem empírica.

## 7. Exemplo ilustrativo

Considere:
\[
L\in[2.00,2.02],\quad H\in[2.08,2.10],
\]
\[
\mathcal D_+=[1.20,1.50],\quad
\mathcal D_-=[0.40,0.70].
\]
Como o menor limite inferior é 2.00 e a maior margem positiva é 1.50, P+ permanece válida em toda a faixa retangular admissível. Portanto, P+ robusto.

Em outro caso, se \(L\in[1.45,1.60]\) e \(\Delta_{+,max}=1.50\), P+ não é robusto, pois nem todo limite inferior admissível excede a maior margem positiva. Isso não significa P− ou A; a saída será determinada pelas demais condições, podendo ser U.

Todos os valores são artificiais e servem apenas para ilustrar a regra.

## 8. Protocolo de construção da incerteza

1. Identificar a origem de cada incerteza: estatística, numérica, medição ou decisão substantiva.
2. Registrar unidades, método, versão, pressupostos e fonte de cada limite.
3. Definir se os conjuntos são faixas retangulares ou conjuntos conjuntos com dependência.
4. Excluir combinações impossíveis apenas com justificativa documentada.
5. Garantir que cada par de limites represente intervalo válido.
6. Aplicar a regra universal sobre todas as configurações admissíveis.
7. Registrar qual condição falhou quando a saída for U.
8. Não interpretar U como ausência de efeito ou como zero.
9. Não reduzir incerteza por arredondamento, seleção pós-hoc ou descarte não justificado de cenários.
10. Manter separadas a validade matemática da regra e a validade dos procedimentos que produziram os conjuntos.

## 9. Testes propostos

- **JOI1 — Redução determinística:** faixas degeneradas devem reproduzir a regra de margem fixa.
- **JOI2 — Redução ao Caderno 034:** margens simétricas e limites conhecidos devem reproduzir a regra correspondente.
- **JOI3 — Redução ao Caderno 035:** limites conhecidos e margens assimétricas devem reproduzir a regra correspondente.
- **JOI4 — Limites incertos:** comparar decisões com limites pontuais e com enclosures que os contenham.
- **JOI5 — Margens incertas:** verificar condições extremas para as duas margens.
- **JOI6 — Exclusividade:** nenhuma entrada admissível pode produzir simultaneamente duas conclusões P/A robustas.
- **JOI7 — Exaustividade:** toda entrada válida recebe P+, P−, A ou U.
- **JOI8 — Monotonicidade:** ampliar \(\Omega\) não pode criar uma nova conclusão robusta P/A.
- **JOI9 — Dependência conjunta:** comparar a avaliação universal direta com a regra conservadora baseada nas projeções.
- **JOI10 — Configurações impossíveis:** confirmar que pares excluídos de \(\Omega\) não são introduzidos silenciosamente no cálculo exato.

**Estado:** JOI1–JOI10 são testes propostos e ainda não executados.

## 10. Limitações

- A qualidade da decisão depende da construção justificável dos conjuntos admissíveis.
- A regra robusta pode ser conservadora quando se usam projeções retangulares para um conjunto conjunto restrito.
- Um intervalo estatístico não deve ser tratado automaticamente como limite determinístico de erro numérico.
- A expansão de conjuntos pode aumentar U; isso não é falha lógica, mas consequência da exigência de robustez.
- A regra não corrige viés, má especificação, baixa potência, dependência ou erro sistemático.
- Não demonstra causalidade, identidade estrutural, ineditismo ou validade universal.
- Não foram executados testes, simulações, benchmarks ou validações empíricas.

## 11. Glossário

- \(L\): limite inferior admissível do intervalo.
- \(H\): limite superior admissível; símbolo escolhido para não confundir com o estado U.
- \(L_{min},L_{max}\): extremos admissíveis do limite inferior.
- \(H_{min},H_{max}\): extremos admissíveis do limite superior.
- \(\mathcal L,\mathcal H\): conjuntos/faixas admissíveis dos limites.
- \(\mathcal I\): conjunto conjunto de pares de limites que formam intervalos válidos.
- \(\Delta_+,\Delta_-\): margens positiva e negativa.
- \(\mathcal D_+,\mathcal D_-\): conjuntos admissíveis das margens.
- \(\Omega\): conjunto conjunto de configurações admissíveis de limites e margens.
- P+, P−: diferença relevante positiva e negativa.
- A: equivalência prática.
- U: indeterminação; não confundir com o limite superior.
- \(\subseteq\): inclusão de conjuntos.
- \(\ne\): desigualdade.
- \(\implies\): implica.
- \(\forall\): para todo.
- \(\land\): operador lógico “e”.
- \(\neg\): negação lógica.
- JOI1–JOI10: identificadores dos testes propostos.

## 12. Estado e continuidade

**Formalizado:** integração da incerteza dos limites e das margens; distinção entre faixas retangulares e conjunto conjunto dependente; regra universal; exclusividade, exaustividade e monotonicidade condicionais; reduções aos Cadernos 031–036.

**Não realizado:** testes JOI1–JOI10, simulações, benchmarks, aplicações a dados reais ou revisão bibliográfica sistemática.

**Próxima etapa:** especificar um oráculo de referência que enumere conjuntos finitos admissíveis e compare a decisão universal com a regra baseada em extremos; em seguida, ampliar para conjuntos contínuos com limites computáveis, sem executar testes até que o ambiente de execução esteja disponível.

As Fórmulas 001–122 permanecem preservadas. Este caderno não cria fórmula numerada e não apresenta demonstrações condicionais como validação empírica.
