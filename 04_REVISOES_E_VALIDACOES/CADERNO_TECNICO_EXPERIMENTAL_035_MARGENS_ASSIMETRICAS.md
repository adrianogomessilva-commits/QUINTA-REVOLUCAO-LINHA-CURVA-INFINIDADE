# Caderno Técnico Experimental 035 — Margens assimétricas e decisão robusta multilateral

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** extensão metodológica formalizada; demonstrações algébricas condicionais; testes propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo

O Caderno 034 tratou da incerteza de uma margem simétrica. Este caderno amplia o tratamento para situações em que a tolerância prática para uma diferença positiva pode ser distinta da tolerância para uma diferença negativa.

Essa assimetria pode ser substantivamente necessária: em alguns problemas, um aumento e uma redução de mesma magnitude não têm consequências equivalentes. Não se deve, porém, presumir assimetria sem justificativa do domínio, dos custos, dos riscos ou da finalidade da análise.

A extensão mantém os estados locais P+, P−, A e U dos Cadernos 031–034. Não cria nem altera fórmulas numeradas da Linha/Curva da Infinitude. As Fórmulas 001–122 permanecem preservadas.

## 2. Domínio e definições

Considere um intervalo inferencial fechado \(I=[L,U]\), com \(L\leq U\).

Definem-se duas margens positivas:

- \(\Delta_+\): limite substantivo para diferença positiva relevante;
- \(\Delta_-\): limite substantivo para diferença negativa relevante, medido em magnitude positiva.

Para margens fixas, a região de equivalência prática é assimétrica:

\[
(-\Delta_-,\Delta_+).
\]

A regra local é:

\[
P_+(\Delta_+)\iff L>\Delta_+,
\]

\[
P_-(\Delta_-)\iff U<-\Delta_-,
\]

\[
A(\Delta_-,\Delta_+)\iff
L>-\Delta_-\ \land\ U<\Delta_+,
\]

\[
U_{ind}\iff
\neg P_+\land\neg P_-\land\neg A.
\]

As desigualdades permanecem estritas, mantendo a convenção de fronteiras dos cadernos anteriores.

## 3. Incerteza nas duas margens

Considere faixas positivas admissíveis:

\[
\mathcal D_-=[\Delta_{-,\min},\Delta_{-,\max}],
\qquad
\mathcal D_+=[\Delta_{+,\min},\Delta_{+,\max}],
\]

com:

\[
0<\Delta_{-,\min}\leq\Delta_{-,\max},
\qquad
0<\Delta_{+,\min}\leq\Delta_{+,\max}.
\]

Cada faixa precisa de justificativa substantiva, registro de origem, versão e definição anterior à análise dos resultados. Não são automaticamente intervalos de confiança nem distribuições probabilísticas.

A classificação robusta exige que a conclusão seja válida para todos os valores admissíveis das duas margens:

\[
P_+^{rob}\iff L>\Delta_{+,\max},
\]

\[
P_-^{rob}\iff U<-\Delta_{-,\min},
\]

\[
A^{rob}\iff
L>-\Delta_{-,\min}\ \land\
U<\Delta_{+,\min},
\]

\[
U^{rob}\iff
\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]

A maior margem positiva é o caso mais exigente para garantir P+ em toda a faixa. A maior magnitude negativa é o caso mais exigente para garantir P− em toda a faixa. Para A, os dois menores limites definem a região de equivalência mais estreita e, portanto, mais exigente.

## 4. Proposição 1 — Condições necessárias e suficientes

**P+ robusto:** \(P_+(\Delta_+)\) vale para todo \(\Delta_+\in\mathcal D_+\) se, e somente se, \(L>\Delta_{+,\max}\).

**Demonstração:** a condição local é \(L>\Delta_+\). O maior elemento da faixa é o caso mais restritivo. Portanto, a desigualdade vale em toda a faixa exatamente quando vale para \(\Delta_{+,\max}\). □

**P− robusto:** \(P_-(\Delta_-)\) vale para todo \(\Delta_-\in\mathcal D_-\) se, e somente se, \(U<-\Delta_{-,\min}\).

**Demonstração:** a condição local é \(U<-\Delta_-\). O maior limite negativo ocorre na menor magnitude admissível, \(\Delta_{-,\min}\). Portanto, essa é a condição mais restritiva e necessária e suficiente para toda a faixa. □

**A robusto:** \(A(\Delta_-,\Delta_+)\) vale para todos os pares admissíveis se, e somente se,

\[
L>-\Delta_{-,\min}
\quad\land\quad
U<\Delta_{+,\min}.
\]

**Demonstração:** a equivalência exige as duas desigualdades simultaneamente. A região de equivalência é mais estreita quando cada margem assume seu menor valor. Logo, as duas condições precisam valer nos respectivos mínimos e, se valem ali, valem para todos os valores maiores das faixas. □

## 5. Proposição 2 — Exclusividade e exaustividade

Sob \(L\leq U\) e margens estritamente positivas, \(P_+^{rob}\), \(P_-^{rob}\), \(A^{rob}\) e \(U^{rob}\) são mutuamente exclusivas e exaustivas.

**Exclusividade:**

- P+ e P− simultâneos exigiriam \(L>\Delta_{+,\max}>0\) e \(U<-\Delta_{-,\min}<0\), o que contradiz \(L\leq U\).
- P+ e A simultâneos exigiriam \(L>\Delta_{+,\max}\geq\Delta_{+,\min}\) e \(U<\Delta_{+,\min}\), logo \(L>U\), contradição.
- P− e A simultâneos exigiriam \(U<-\Delta_{-,\min}\) e \(L>-\Delta_{-,\min}\), também contradizendo \(L\leq U\).

U robusto é definido como a negação das outras três saídas e não pode se sobrepor a elas.

**Exaustividade:** se nenhuma das três primeiras condições ocorrer, a definição atribui U robusto. Assim, toda entrada válida recebe exatamente uma classificação. □

A demonstração verifica a partição lógica da regra sob as hipóteses declaradas. Não verifica a adequação substantiva das margens nem a cobertura estatística do intervalo inferencial.

## 6. Relação com os cadernos anteriores

1. Se \(\Delta_-=\Delta_+=\Delta\), a regra local retorna ao caso simétrico do Caderno 031.
2. Se as faixas das duas margens colapsam em valores únicos, a regra robusta retorna à regra assimétrica de margens fixas deste caderno.
3. Se, além disso, os dois valores fixos são iguais, recupera-se a regra simétrica do Caderno 031.
4. O Caderno 034 é o caso especial em que a margem positiva e negativa são iguais em cada configuração admissível. A extensão atual permite que sejam distintas.

Essas relações são equivalências algébricas das definições, não evidência empírica.

## 7. Exemplo ilustrativo

Considere:

\[
I=[2,3],\quad
\mathcal D_+=[1,1.5],\quad
\mathcal D_-=[0.5,1].
\]

Como \(L=2>\Delta_{+,\max}=1.5\), P+ é robusto.

Agora considere:

\[
I=[-1.2,-1.1],\quad
\mathcal D_-=[0.5,1],\quad
\mathcal D_+=[1,2].
\]

A condição P− robusta exigiria \(U<-1\). Como \(-0.8<-0.5\), P− é robusto.

Por fim, para:

\[
I=[-0.4,0.6],\quad
\mathcal D_-=[0.5,1],\quad
\mathcal D_+=[0.7,1.2],
\]

A robusto exige \(L>-0.5\) e \(U<0.7\). Ambas são satisfeitas; portanto, A é robusto.

Os números são exemplos artificiais, não dados observados, margens recomendadas ou resultados empíricos.

## 8. Faixas conjuntas e dependência

As fórmulas acima usam os extremos das projeções admissíveis de cada margem. Elas continuam válidas quando os pares admissíveis pertencem a um conjunto conjunto \(\mathcal J\), desde que \(\mathcal J\) seja não vazio, limitado e suas projeções tenham os extremos declarados. Não é necessário presumir independência probabilística entre as margens.

Se houver restrições conjuntas substantivas, a análise deve registrar o conjunto \(\mathcal J\) e não inventar pares impossíveis. A regra universal pode ser escrita diretamente:

- P+ robusto se a condição P+ vale para todo par admissível;
- P− robusto se a condição P− vale para todo par admissível;
- A robusto se ambas as condições de equivalência valem para todo par admissível.

Usar apenas o retângulo formado pelos extremos, quando muitos pares nele são inadmissíveis, pode ser mais conservador do que necessário. A escolha entre conjunto conjunto e retângulo deve ser documentada e justificada.

## 9. Testes propostos

- **ASY1 — Simetria recuperada:** com faixas e valores positivos/negativos iguais, reproduzir a regra simétrica.
- **ASY2 — Redução a margens fixas:** quando cada faixa colapsa em um ponto, reproduzir exatamente a regra local assimétrica.
- **ASY3 — P+ robusto:** verificar o uso de \(\Delta_{+,\max}\), inclusive igualdade na fronteira.
- **ASY4 — P− robusto:** verificar o uso de \(\Delta_{-,\min}\), inclusive igualdade na fronteira.
- **ASY5 — A robusto:** verificar os dois limites mínimos e as respectivas fronteiras.
- **ASY6 — Exclusividade:** nenhuma entrada válida recebe duas saídas robustas.
- **ASY7 — Exaustividade:** toda entrada válida recebe exatamente uma saída.
- **ASY8 — Faixa conjunta:** comparar a decisão baseada nas projeções extremas com a avaliação direta de todos os pares de um conjunto admissível especificado.
- **ASY9 — Invariância de escala:** sob transformação positiva de unidade aplicada coerentemente ao contraste e às margens, a classificação deve permanecer igual.
- **ASY10 — Inversão de sinal:** ao inverter o sinal do contraste e trocar os papéis das margens positiva e negativa, P+ e P− devem trocar, enquanto A e U permanecem.

**Estado:** ASY1–ASY10 são testes propostos. Nenhum teste de software foi executado neste caderno.

## 10. Limitações

1. A assimetria precisa de fundamento substantivo, não pode ser escolhida apenas para favorecer um resultado.
2. As margens devem usar a mesma unidade e escala do contraste.
3. Uma faixa admissível mal justificada produz robustez apenas aparente.
4. A regra não corrige viés, baixa potência, dependência, multiplicidade, seleção pós-hoc ou erro de medição.
5. U robusto pode refletir incerteza do intervalo, sensibilidade às margens ou ambas; convém registrar a origem.
6. A decisão não demonstra causalidade, identidade estrutural ou validade geral da Linha/Curva da Infinitude.
7. Transformações de unidade negativas exigem inversão de orientação e troca dos papéis das margens; o teste de invariância simples considera apenas fatores positivos.

## 11. Glossário

- \(I\): intervalo inferencial fechado.
- \(L\): limite inferior do intervalo.
- \(U\): limite superior do intervalo; não confundir com o estado U.
- \(\Delta_+\): margem positiva, limite para diferença positiva relevante.
- \(\Delta_-\): magnitude da margem negativa, limite para diferença negativa relevante.
- \(\Delta_{+,\min}\), \(\Delta_{+,\max}\): menor e maior margens positivas admissíveis.
- \(\Delta_{-,\min}\), \(\Delta_{-,\max}\): menor e maior magnitudes negativas admissíveis.
- \(\mathcal D_+\), \(\mathcal D_-\): faixas admissíveis das margens positiva e negativa.
- \(\mathcal J\): conjunto conjunto de pares admissíveis de margens.
- \(P_+\): diferença relevante positiva.
- \(P_-\): diferença relevante negativa.
- \(A\): equivalência prática na região assimétrica.
- \(U_{ind}\): indeterminação para margens fixas.
- \(P_+^{rob}\), \(P_-^{rob}\), \(A^{rob}\): classificações que permanecem válidas para todas as margens admissíveis.
- \(U^{rob}\): indeterminação da decisão robusta.
- \(\land\): operador lógico “e”.
- \(\neg\): negação lógica.
- \(\iff\): equivalência lógica “se e somente se”.
- ASY1–ASY10: identificadores dos testes propostos.

## 12. Estado e continuidade

**Formalizado:** regra local com margens positiva e negativa distintas; extensão robusta para faixas admissíveis; condições necessárias e suficientes para P+, P− e A; demonstração condicional de exclusividade e exaustividade; relações de redução aos Cadernos 031 e 034.

**Não realizado:** testes de software ASY1–ASY10, simulações, aplicação a dados reais, calibração substantiva das margens ou revisão bibliográfica sistemática.

**Próximas etapas:** executar testes determinísticos quando o ambiente de execução estiver disponível; avaliar exemplos reais com margens justificadas por domínio; documentar a construção de conjuntos conjuntos admissíveis; depois investigar margens dependentes de contexto e transformações de escala.

As Fórmulas 001–122 permanecem preservadas. Este caderno é uma extensão metodológica e não reivindica validação empírica da Linha/Curva da Infinitude.


## Nota de correção matemática — 18 de dezembro de 2026

Na versão anterior, a condição robusta de P− utilizava incorretamente \\(\\Delta_{-,\\min}\\). Como a regra local é \\(U<-\\Delta_-\\), a condição necessária e suficiente para toda a faixa é \\(U<-\\Delta_{-,\\max}\\). Foram corrigidos a fórmula, a demonstração, a análise de exclusividade, o teste ASY4 e o exemplo ilustrativo. A condição de A continua usando \\(\\Delta_{-,\\min}\\), pois a equivalência robusta exige a região mais estreita. Esta nota preserva o histórico da correção; a condição anterior não deve ser usada.
