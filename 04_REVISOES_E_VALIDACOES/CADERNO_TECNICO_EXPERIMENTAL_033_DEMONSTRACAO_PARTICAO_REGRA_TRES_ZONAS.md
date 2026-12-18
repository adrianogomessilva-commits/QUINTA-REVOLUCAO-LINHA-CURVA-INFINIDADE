# Caderno Técnico Experimental 033 — Demonstração da partição lógica da regra de três zonas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** demonstração matemática condicional da regra definida nos Cadernos 031–032; sem execução computacional, simulação ou validação empírica.

## 1. Objetivo

Verificar formalmente se a regra de classificação do Caderno 032 cobre todos os intervalos válidos e se suas saídas são mutuamente exclusivas. O resultado esperado é uma partição lógica: todo intervalo válido recebe exatamente uma classificação entre P+, P−, A ou U.

Este resultado verifica a consistência interna da regra matemática. Não demonstra que um intervalo de confiança concreto tenha cobertura adequada, que a margem seja substantivamente correta ou que a Linha/Curva da Infinitude esteja validada empiricamente.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas.

## 2. Domínio e definições

Considere o domínio de entradas válidas:

\[
\mathcal D=\{(L,U,\Delta)\in\mathbb R^3:\ L\leq U,\ \Delta>0\}.
\]

- \(L\): limite inferior do intervalo;
- \(U\): limite superior do intervalo;
- \(\Delta\): margem simétrica positiva de equivalência prática;
- \(I=[L,U]\): intervalo fechado;
- \(\mathbb R\): conjunto dos números reais.

Para cada entrada de \(\mathcal D\), definem-se:

\[
P_+\iff L>\Delta,
\]

\[
P_-\iff U<-\Delta,
\]

\[
A\iff (L>-\Delta)\land(U<\Delta),
\]

\[
U_{ind}\iff \neg P_+\land\neg P_-\land\neg A.
\]

O símbolo \(U_{ind}\) é usado neste caderno para o estado de indeterminação, evitando confusão visual com o limite superior \(U\). Na documentação operacional, o estado continua denominado U.

## 3. Proposição 1 — Exclusividade das classificações

**Proposição:** para qualquer entrada em \(\mathcal D\), no máximo uma entre \(P_+,P_-,A\) pode ser verdadeira.

**Demonstração:**

1. Suponha simultaneamente \(P_+\) e \(P_-\). Então \(L>\Delta\) e \(U<-\Delta\). Como \(L\leq U\), teríamos \(\Delta<L\leq U<-\Delta\), o que implica \(\Delta<-\Delta\), impossível porque \(\Delta>0\).

2. Suponha simultaneamente \(P_+\) e \(A\). Então \(L>\Delta\) e \(U<\Delta\). Isso contradiz \(L\leq U\), pois resultaria em \(L>\Delta>U\).

3. Suponha simultaneamente \(P_-\) e \(A\). Então \(U<-\Delta\) e \(L>-\Delta\). Isso contradiz \(L\leq U\), pois resultaria em \(L>-\Delta>U\).

Logo, as três classificações principais são mutuamente exclusivas. Como \(U_{ind}\) é definido como a negação das três, também não se sobrepõe a nenhuma delas. □

## 4. Proposição 2 — Exaustividade

**Proposição:** para qualquer entrada em \(\mathcal D\), pelo menos uma das quatro classificações \(P_+,P_-,A,U_{ind}\) é verdadeira.

**Demonstração:**

Se alguma das condições \(P_+\), \(P_-\) ou \(A\) for verdadeira, a entrada já está classificada. Se nenhuma delas for verdadeira, pela definição de \(U_{ind}\), a condição de indeterminação é verdadeira. Portanto, toda entrada válida recebe uma classificação. □

Com a Proposição 1, conclui-se que toda entrada válida recebe **exatamente uma** das quatro classificações.

## 5. Proposição 3 — Simetria por inversão do sinal

Defina o intervalo refletido:

\[
I^*=[-U,-L].
\]

Como \(L\leq U\), também vale \(-U\leq-L\); portanto, o intervalo refletido é válido.

- Se \(I\) é P+, então \(L>\Delta\). No intervalo refletido, o limite superior é \(-L<-\Delta\), logo \(I^*\) é P−.
- Se \(I\) é P−, então \(U<-\Delta\). No intervalo refletido, o limite inferior é \(-U>\Delta\), logo \(I^*\) é P+.
- Se \(I\) é A, então \(L>-\Delta\) e \(U<\Delta\). Logo, \(-U>-\Delta\) e \(-L<\Delta\), mantendo A.
- Se \(I\) é U, a reflexão não pode convertê-lo em P+, P− ou A sem que a reflexão inversa também altere a classificação original. Portanto, permanece U.

Assim, a transformação \([L,U]\mapsto[-U,-L]\) troca P+ por P−, mantém A e mantém U. □

## 6. Fronteiras e intervalos degenerados

A convenção estrita dos Cadernos 031–032 produz os seguintes resultados:

- Se \(L=\Delta\), P+ é falso.
- Se \(U=-\Delta\), P− é falso.
- Se \(L=-\Delta\), A é falso.
- Se \(U=\Delta\), A é falso.
- Se \(L=U\), o intervalo degenerado continua válido, desde que \(\Delta>0\), e recebe exatamente uma das quatro classificações.

A igualdade com uma fronteira não gera lacuna lógica: o caso cai em U, salvo se outra condição válida o classificar — o que não ocorre para a fronteira correspondente sob a regra estrita. Essa política é uma escolha formal explícita; outra política exigiria uma nova especificação e seus próprios testes.

## 7. Consequência para implementação

A ordem de avaliação P+, P−, A e, por fim, U é suficiente para implementar a regra no domínio válido. A prova de exclusividade mostra que, para entradas válidas, a ordem não altera o resultado. A validação do domínio deve ocorrer antes da classificação.

Entradas com valores não finitos, margem não positiva, intervalo invertido ou dados ausentes estão fora de \(\mathcal D\). Não devem ser convertidas silenciosamente em U estatístico, zero ou A. A aplicação precisa devolver erro de entrada ou um estado técnico de insuficiência definido fora desta função.

A prova também não resolve questões numéricas de ponto flutuante. Uma implementação deverá testar valores próximos das fronteiras, documentar precisão e não inserir tolerância arbitrária sem justificativa.

## 8. Matriz de testes derivada da demonstração

- **LOG1 — Exclusividade:** nenhuma entrada válida pode ativar duas classificações.
- **LOG2 — Exaustividade:** nenhuma entrada válida pode ficar sem classificação.
- **LOG3 — Reflexão:** classificar \([L,U]\) e \([-U,-L]\) deve inverter somente a direção P+/P−.
- **LOG4 — Fronteiras:** testar igualdade exata com \(-\Delta\) e \(+\Delta\).
- **LOG5 — Intervalo degenerado:** testar \(L=U\) abaixo, dentro, na fronteira e acima da região de equivalência.
- **LOG6 — Domínio inválido:** rejeitar \(L>U\), \(\Delta\leq0\), valores ausentes e valores não finitos.
- **LOG7 — Implementação independente:** comparar duas implementações distintas com os mesmos casos e oráculo.

**Estado:** testes propostos, não executados. A demonstração algébrica não deve ser descrita como teste de software aprovado.

## 9. Limites da conclusão

A demonstração depende apenas das definições, da ordem usual dos reais e das condições \(L\leq U\) e \(\Delta>0\). Ela comprova a partição lógica da regra, mas não:

1. valida o método que gerou o intervalo;
2. comprova cobertura nominal ou controle do erro;
3. escolhe ou justifica a margem substantiva;
4. corrige viés, dependência, multiplicidade ou seleção pós-hoc;
5. demonstra que diferença observada seja causal;
6. valida empiricamente qualquer fórmula da Linha/Curva da Infinitude.

## 10. Glossário

- **\(\mathbb R\):** conjunto dos números reais.
- **\(\mathcal D\):** domínio das entradas válidas.
- **\(L\):** limite inferior do intervalo.
- **\(U\):** limite superior do intervalo; não confundir com o estado de indeterminação.
- **\(\Delta\):** margem simétrica positiva de equivalência prática.
- **\(I=[L,U]\):** intervalo fechado.
- **\(I^*=[-U,-L]\):** intervalo refletido pela inversão do sinal.
- **\(P_+\):** diferença relevante demonstrada na direção positiva.
- **\(P_-\):** diferença relevante demonstrada na direção negativa.
- **\(A\):** equivalência prática demonstrada dentro dos limites.
- **\(U_{ind}\):** estado de indeterminação, denominado U na documentação operacional.
- **\(\land\):** operador lógico “e”.
- **\(\neg\):** operador lógico de negação.
- **\(\iff\):** equivalência lógica “se e somente se”.
- **\(\mathcal D\):** conjunto de triplas reais que respeitam intervalo ordenado e margem positiva.
- **LOG1–LOG7:** identificadores dos testes lógicos propostos.

## 11. Estado e continuidade

**Demonstrado:** exclusividade, exaustividade e simetria da regra, sob as condições formais declaradas. A classificação forma uma partição de quatro resultados no domínio válido.

**Não realizado:** execução de software, testes automatizados, simulação, avaliação de intervalos inferenciais reais, revisão bibliográfica sistemática ou validação empírica.

**Próxima etapa:** implementar LOG1–LOG7 quando o ambiente de execução estiver disponível conforme as restrições operacionais já registradas. Em seguida, avaliar cobertura e calibração dos intervalos usados como entrada, sem confundir a validade da regra lógica com a validade estatística do procedimento inferencial.

As Fórmulas 001–122 permanecem preservadas. Este caderno demonstra uma propriedade da regra metodológica dos Cadernos 031–032; não reivindica validação científica geral da Linha/Curva da Infinitude.
