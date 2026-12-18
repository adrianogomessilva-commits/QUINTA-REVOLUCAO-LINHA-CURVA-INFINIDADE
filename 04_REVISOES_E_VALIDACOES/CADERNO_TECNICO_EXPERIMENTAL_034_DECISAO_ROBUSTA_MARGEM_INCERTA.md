# Caderno Técnico Experimental 034 — Decisão robusta quando a margem de equivalência é incerta

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** extensão metodológica formalizada; demonstrações algébricas condicionais; testes propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo e motivação

Os Cadernos 030–033 desenvolveram uma regra de decisão por três zonas: diferença relevante positiva (P+), diferença relevante negativa (P−), equivalência prática (A) e indeterminação (U). Na especificação anterior, a margem simétrica de equivalência \(\Delta\) era tratada como um valor fixo, positivo e previamente justificado.

Na prática, a margem pode não ser conhecida com precisão. Especialistas podem estabelecer uma faixa defensável, documentos podem sustentar limites diferentes, ou a escolha pode depender de pressupostos explícitos. Fixar silenciosamente um único valor pode fazer a classificação parecer mais estável do que realmente é.

Este caderno formaliza uma extensão conservadora: a decisão só será classificada como P+, P− ou A quando essa mesma conclusão permanecer válida para **todas** as margens consideradas admissíveis. Se a conclusão depender de qual margem da faixa é escolhida, a saída será U nesta regra local.

O objetivo não é estimar automaticamente a margem nem substituir a decisão substantiva de quem define o que é praticamente relevante. É tornar visível a sensibilidade da conclusão à incerteza da margem.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas.

## 2. Domínio e hipóteses

Considere um intervalo inferencial fechado \(I=[L,U]\), com \(L\leq U\), e uma faixa de margens simétricas admissíveis:

\[
\mathcal D_\Delta=[\Delta_{\min},\Delta_{\max}],
\qquad 0<\Delta_{\min}\leq\Delta_{\max}.
\]

A faixa deve ser definida antes de examinar o resultado, com justificativa substantiva e registro de sua origem. Ela não é automaticamente um intervalo de confiança, uma distribuição de probabilidade ou uma estimativa estatística da margem.

Para cada margem individual \(\Delta\in\mathcal D_\Delta\), mantêm-se as regras do Caderno 031:

\[
P_+(\Delta)\iff L>\Delta,
\]

\[
P_-(\Delta)\iff U<-\Delta,
\]

\[
A(\Delta)\iff L>-\Delta\ \land\ U<\Delta,
\]

\[
U_{ind}(\Delta)\iff
\neg P_+(\Delta)\land\neg P_-(\Delta)\land\neg A(\Delta).
\]

A nova pergunta é: qual classificação permanece verdadeira para todas as margens admissíveis?

## 3. Regra robusta

Definem-se as classificações robustas:

\[
P_+^{rob}\iff L>\Delta_{\max},
\]

\[
P_-^{rob}\iff U<-\Delta_{\min},
\]

\[
A^{rob}\iff
L>-\Delta_{\min}\ \land\ U<\Delta_{\min},
\]

\[
U^{rob}\iff
\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]

Interpretação:

- **P+ robusto:** até a maior margem admissível, o intervalo permanece inteiramente acima da margem.
- **P− robusto:** até a maior magnitude admissível, o intervalo permanece inteiramente abaixo da margem negativa; essa é a condição mais exigente para garantir P− em toda a faixa.
- **A robusto:** até a menor margem admissível, o intervalo permanece estritamente dentro da região de equivalência; a menor margem é a mais restritiva para A.
- **U robusto:** nenhuma das três conclusões anteriores permanece válida em toda a faixa. A classificação é sensível à escolha da margem ou o intervalo não permite conclusão robusta.

A regra usa desigualdades estritas, preservando a convenção de fronteiras dos Cadernos 031–033.

## 4. Proposição 1 — Equivalência com a classificação uniforme em toda a faixa

**Proposição:** \(P_+^{rob}\) é verdadeira se, e somente se, \(P_+(\Delta)\) é verdadeira para todo \(\Delta\in\mathcal D_\Delta\).

**Demonstração:** \(P_+(\Delta)\) exige \(L>\Delta\). Para que isso valha para todo \(\Delta\) do intervalo, basta e é necessário que valha no maior valor, \(\Delta_{\max}\). Portanto, a condição é \(L>\Delta_{\max}\). □

**Proposição:** \(P_-^{rob}\) é verdadeira se, e somente se, \(P_-(\Delta)\) é verdadeira para todo \(\Delta\in\mathcal D_\Delta\).

**Demonstração:** \(P_-(\Delta)\) exige \(U<-\Delta\). O lado direito \(-\Delta\) é menor quando \(\Delta\) é maior; a condição mais restritiva para que \(U<-\Delta\) valha em toda a faixa ocorre em \(\Delta_{\min}\), cujo limite negativo é o maior entre os limites negativos admissíveis. Logo, a condição necessária e suficiente é \(U<-\Delta_{\min}\). □

**Proposição:** \(A^{rob}\) é verdadeira se, e somente se, \(A(\Delta)\) é verdadeira para todo \(\Delta\in\mathcal D_\Delta\).

**Demonstração:** \(A(\Delta)\) exige simultaneamente \(L>-\Delta\) e \(U<\Delta\). A região de equivalência é mais estreita para a menor margem. Assim, ambas as desigualdades valem para toda a faixa se, e somente se, \(L>-\Delta_{\min}\) e \(U<\Delta_{\min}\). □

## 5. Proposição 2 — Exclusividade e exaustividade

No domínio \(L\leq U\) e \(0<\Delta_{\min}\leq\Delta_{\max}\), as quatro saídas \(P_+^{rob}\), \(P_-^{rob}\), \(A^{rob}\) e \(U^{rob}\) formam uma partição: são mutuamente exclusivas e exaustivas.

**Demonstração da exclusividade:**

- \(P_+^{rob}\) e \(P_-^{rob}\) simultâneos exigiriam \(L>\Delta_{\max}\geq\Delta_{\min}\) e \(U<-\Delta_{\min}\), contradizendo \(L\leq U\) e \(\Delta_{\min}>0\).
- \(P_+^{rob}\) e \(A^{rob}\) simultâneos exigiriam \(L>\Delta_{\max}\) e \(U<\Delta_{\min}\). Como \(\Delta_{\max}\geq\Delta_{\min}\), isso implicaria \(L>U\), contradição.
- \(P_-^{rob}\) e \(A^{rob}\) simultâneos exigiriam \(U<-\Delta_{\min}\) e \(L>-\Delta_{\min}\), também contradizendo \(L\leq U\).

Por definição, \(U^{rob}\) é a negação das três classificações anteriores e, portanto, não se sobrepõe a elas.

**Demonstração da exaustividade:** se qualquer uma das três classificações robustas for verdadeira, a entrada está classificada. Se nenhuma for verdadeira, \(U^{rob}\) é verdadeira por definição. Logo, toda entrada válida recebe exatamente uma classificação. □

Esta demonstração verifica a lógica da regra, não a qualidade da faixa de margens nem a validade estatística do intervalo \([L,U]\).

## 6. Relação com o Caderno 031 e caso de margem conhecida

Se \(\Delta_{\min}=\Delta_{\max}=\Delta\), então:

\[
P_+^{rob}=P_+(\Delta),\qquad
P_-^{rob}=P_-(\Delta),\qquad
A^{rob}=A(\Delta).
\]

Portanto, a regra robusta reduz exatamente à regra do Caderno 031 quando a faixa contém um único valor. A extensão não substitui nem corrige retroativamente os Cadernos 031–033; acrescenta uma camada para tratar a incerteza da margem.

## 7. Sensibilidade e interpretação de U

A classificação U pode surgir por duas razões diferentes, que devem ser registradas separadamente:

1. **Incerteza do contraste:** mesmo para uma margem fixa, o intervalo inferencial não permite P nem A.
2. **Sensibilidade à margem:** diferentes margens admissíveis produzem classificações locais diferentes, ou nenhuma conclusão permanece válida em toda a faixa.

Recomenda-se registrar um subtipo técnico auxiliar — U_intervalo, U_margem ou U_misto — apenas como metadado de auditoria. Esses rótulos não criam novos estados gerais e não alteram P/A/U/NA.

A faixa de margens não deve ser ampliada ou estreitada depois de observar o resultado apenas para obter uma classificação desejada. Alterações justificadas devem ser versionadas, com motivo, responsável, data e análise de sensibilidade.

## 8. Exemplo algébrico ilustrativo

Considere, apenas para ilustrar a regra, \(I=[3,4]\) e \(\mathcal D_\Delta=[1,2]\).

- Para a margem \(\Delta=1\), o intervalo está inteiramente acima da margem: P+.
- Para a margem \(\Delta=2\), também está inteiramente acima da margem: P+.
- Como \(L=3>\Delta_{\max}=2\), a classificação robusta é P+.

Agora considere \(I=[1,2]\) com a faixa \(\mathcal D_\Delta=[0.5,2.5]\):

- Para \(\Delta=0,5\), há diferença positiva relevante.
- Para \(\Delta=2,5\), o intervalo está dentro da região de equivalência.
- Como a conclusão varia conforme a margem, a classificação robusta é U.

Os números são artificiais e não representam observações reais, margens recomendadas ou resultados empíricos.

## 9. Faixas de margem e dependência entre parâmetros

A regra acima considera todas as margens no intervalo \([\Delta_{\min},\Delta_{\max}]\), mantendo o intervalo inferencial \([L,U]\) fixo. É uma análise de pior caso sobre a faixa declarada.

Se a incerteza da margem e a incerteza do contraste forem dependentes, ou se houver restrições conjuntas justificadas entre elas, a faixa retangular pode ser excessivamente conservadora. Uma extensão futura poderá definir um conjunto de pares admissíveis \(\mathcal J\subseteq\mathbb R^2\), contendo os valores plausíveis de contraste e margem, e verificar a decisão em todos os pares desse conjunto.

Não se deve presumir independência entre estimativa do contraste e margem quando ambas derivam dos mesmos dados, especialistas, instrumentos ou processos de seleção.

Se a margem for tratada como variável aleatória, a presente regra não autoriza substituir a faixa por média, mediana ou valor mais provável. Uma abordagem probabilística exigirá modelo conjunto, distribuição justificada, tratamento da dependência e critério de risco pré-especificado. Isso permanece fora do escopo deste caderno.

## 10. Testes propostos

- **UNC1 — Redução ao caso fixo:** quando \(\Delta_{\min}=\Delta_{\max}\), reproduzir exatamente a classificação do Caderno 031.
- **UNC2 — P+ robusto:** verificar a condição \(L>\Delta_{\max}\) e os casos de igualdade na fronteira.
- **UNC3 — P− robusto:** verificar a condição \(U<-\Delta_{\min}\) e os casos de igualdade na fronteira.
- **UNC4 — A robusto:** verificar simultaneamente \(L>-\Delta_{\min}\) e \(U<\Delta_{\min}\), inclusive fronteiras.
- **UNC5 — Exclusividade:** nenhuma entrada válida pode receber duas classificações robustas.
- **UNC6 — Exaustividade:** toda entrada válida recebe exatamente uma classificação.
- **UNC7 — Sensibilidade aos extremos da faixa:** aumentar apenas \(\Delta_{\max}\) pode retirar P+ robusto, sem alterar as condições de P− ou A; diminuir apenas \(\Delta_{\min}\) pode retirar A robusto e pode tornar P− robusto, sem alterar a condição de P+. Verificar cada efeito com casos de fronteira e faixas encaixadas.
- **UNC8 — Sensibilidade:** comparar classificações em vários valores da faixa e verificar se U robusto é acionado quando a decisão não é uniforme.

**Estado:** UNC1–UNC8 são testes propostos. Nenhum teste de software foi executado neste caderno.

## 11. Limitações e critérios de uso

1. A regra pressupõe margem simétrica positiva. Margens assimétricas exigem especificação própria.
2. A faixa \([\Delta_{\min},\Delta_{\max}]\) precisa de justificativa substantiva independente do resultado.
3. A regra é conservadora e pode produzir U mesmo quando uma margem específica produziria P ou A.
4. A classificação robusta não corrige viés, baixa potência, dependência, multiplicidade, seleção pós-hoc ou erro de medição.
5. A classificação robusta não demonstra causalidade, identidade estrutural nem validade geral da Linha/Curva da Infinitude.
6. Uma faixa estreita não é automaticamente melhor: sua credibilidade depende da justificativa e da qualidade da informação usada para defini-la.
7. A escolha da margem continua sendo uma decisão substantiva e contextual, não uma constante universal fornecida pela matemática.

## 12. Glossário

- \(I\): intervalo inferencial fechado.
- \(L\): limite inferior do intervalo.
- \(U\): limite superior do intervalo; não confundir com o estado U.
- \(\Delta\): margem simétrica positiva considerada em uma análise de margem fixa.
- \(\mathcal D_\Delta\): conjunto de margens admissíveis.
- \(\Delta_{\min}\): menor margem positiva admissível.
- \(\Delta_{\max}\): maior margem positiva admissível.
- \(P_+(\Delta)\): diferença relevante positiva para uma margem fixa.
- \(P_-(\Delta)\): diferença relevante negativa para uma margem fixa.
- \(A(\Delta)\): equivalência prática para uma margem fixa.
- \(U_{ind}(\Delta)\): indeterminação para uma margem fixa.
- \(P_+^{rob}\): diferença positiva que permanece válida para toda margem admissível.
- \(P_-^{rob}\): diferença negativa que permanece válida para toda margem admissível.
- \(A^{rob}\): equivalência que permanece válida para toda margem admissível.
- \(U^{rob}\): indeterminação da decisão robusta quando nenhuma conclusão P/A permanece válida em toda a faixa.
- \(\mathcal J\): possível conjunto conjunto de valores admissíveis do contraste e da margem, reservado a extensão futura.
- \(\land\): operador lógico “e”.
- \(\neg\): operador lógico de negação.
- \(\iff\): equivalência lógica “se e somente se”.
- rob: abreviação de robusto, isto é, válido em todos os valores admissíveis considerados.
- UNC1–UNC8: identificadores dos testes propostos.

## 13. Estado e continuidade

**Formalizado:** regra conservadora para margem simétrica incerta; condições necessárias e suficientes para P+, P− e A robustos; demonstração condicional de exclusividade e exaustividade; redução ao Caderno 031 quando a faixa colapsa em um único valor.

**Não realizado:** testes de software, simulação, avaliação com dados reais, estudo de calibração da faixa de margens, comparação empírica de desempenho ou revisão bibliográfica sistemática.

**Próximas etapas:** revisar a definição substantiva de margens em domínios concretos; implementar UNC1–UNC8 quando o ambiente de execução estiver disponível; estudar dependência entre contraste e margem; só depois avaliar margens assimétricas e modelos probabilísticos conjuntos.

As Fórmulas 001–122 permanecem preservadas. Este caderno amplia a regra metodológica dos Cadernos 031–033 e não reivindica validação empírica da Linha/Curva da Infinitude.


## Nota de correção matemática — 18 de dezembro de 2026

Na versão anterior, a condição robusta de P− utilizava incorretamente \\(\\Delta_{\\min}\\). Como a regra local é \\(U<-\\Delta\\), o limite mais restritivo em toda a faixa ocorre na maior margem: a condição correta é \\(U<-\\Delta_{\\max}\\). A demonstração e o teste UNC3 foram corrigidos, assim como a descrição de sensibilidade UNC7. As condições de P+ e A não foram alteradas. Esta correção é registrada explicitamente para preservar o histórico, mas substitui a condição anterior nas aplicações futuras.
