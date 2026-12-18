# Caderno Técnico Experimental 031 — Regra de decisão entre diferença relevante, equivalência prática e indeterminação

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação estatística e metodológica; exemplos aritméticos ilustrativos; sem simulação, execução computacional ou validação empírica nesta atualização.

## 1. Objetivo e continuidade

O Caderno 019 estabeleceu que a não rejeição de uma hipótese nula não autoriza classificar ausência. O Caderno 030 acrescentou a necessidade de uma margem de equivalência prática, definida antes da análise. Este caderno transforma essas condições em uma regra de decisão de três zonas para uma comparação quantitativa previamente definida:

- diferença relevante demonstrada;
- equivalência prática demonstrada;
- resultado indeterminado.

A regra serve para uma pergunta de comparação específica. Ela não substitui automaticamente todas as classificações P/A/U/NA das Fórmulas 119–122. Em particular, presença de uma relação, ausência de uma relação e diferença entre dois grupos são perguntas estatísticas distintas e precisam de hipóteses próprias.

Nenhuma fórmula numerada é criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas.

## 2. Definir a comparação antes de observar os resultados

A ficha de análise deve registrar:

1. característica ou parâmetro comparado;
2. duas condições, escalas, grupos ou períodos;
3. população e unidade de análise;
4. variável, unidade e direção da comparação;
5. estimando principal — por exemplo, diferença de médias, diferença de proporções ou contraste de outro parâmetro;
6. margem de equivalência \(\Delta\), com justificativa substantiva;
7. procedimento inferencial e nível de erro;
8. tamanho amostral ou regra de dimensionamento;
9. dependência, agrupamento, medidas repetidas e dados ausentes;
10. comparações múltiplas e plano de análise;
11. critérios de exclusão, transformação e interrupção;
12. protocolo, versão, data e responsável.

A margem \(\Delta\) deve estar na mesma unidade do estimando, salvo se a análise usar uma escala transformada com interpretação previamente justificada. Não existe margem universal adequada a todos os fenômenos.

## 3. Contraste e região de equivalência

Seja \(\delta\) o contraste populacional de interesse. Para uma diferença entre duas condições, um exemplo comum é:

\[
\delta=\theta_1-\theta_0.
\]

- \(\theta_1,\theta_0\): parâmetros populacionais correspondentes às duas condições;
- \(\delta\): diferença-alvo, na unidade definida;
- \(\Delta>0\): maior diferença absoluta considerada irrelevante para a tarefa e domínio, justificada antes da análise.

A região de equivalência prática é:

\[
-\Delta<\delta<+\Delta.
\]

Os limites podem ser assimétricos quando a consequência de uma diferença positiva for diferente da consequência de uma diferença negativa. Nesse caso, os limites inferior e superior devem ser especificados separadamente antes da análise. A versão simétrica é apresentada apenas para deixar a regra básica clara.

A margem não representa erro do instrumento, desvio-padrão, intervalo de confiança ou limiar de significância. É um limite de relevância substantiva.

## 4. Regra de três zonas com intervalo de confiança

Considere um intervalo de confiança \(I=[L,U]\) para o contraste \(\delta\), produzido por um procedimento válido para o desenho, a distribuição e a dependência dos dados.

Para margem simétrica \(\Delta\), a regra é:

| Condição do intervalo | Decisão para esta comparação | Interpretação |
|---|---|---|
| \(L>+\Delta\) ou \(U<-\Delta\) | **Diferença relevante (P-diferença)** | Todo o intervalo está além da margem, em uma direção. |
| \(-\Delta<L\) e \(U<+\Delta\) | **Equivalência prática (A-equivalência)** | Todo o intervalo está dentro da região de equivalência. |
| Qualquer outra posição | **Indeterminado (U)** | A precisão não permite demonstrar nem diferença além da margem nem equivalência. |

A convenção de fronteira — igualdade exata com \(-\Delta\) ou \(+\Delta\) — deve ser fixada previamente. A tabela usa desigualdades estritas para evitar classificar um caso de fronteira sem regra explícita.

**Atenção:** P-diferença e A-equivalência são rótulos locais para a pergunta de comparação deste caderno. Não devem ser confundidos com a classificação geral de presença/ausência de uma relação nos demais cadernos. NA continua reservado a comparações sem significado ou aplicação definida.

## 5. Exemplos aritméticos ilustrativos

Considere, apenas para demonstrar a regra, uma margem \(\Delta=2\) unidades.

| Intervalo ilustrativo | Decisão | Motivo |
|---|---|---|
| [2,4; 3,1] | P-diferença | Todo o intervalo está acima de +2. |
| [-3,2; -2,2] | P-diferença | Todo o intervalo está abaixo de -2. |
| [-1,1; 1,3] | A-equivalência | Todo o intervalo está dentro de (-2; +2). |
| [0,8; 2,6] | U | O intervalo atravessa o limite superior de equivalência. |
| [-2,7; 0,4] | U | O intervalo atravessa o limite inferior e a região de equivalência. |
| [-2,0; 1,0] | U pela convenção estrita | Toca o limite; aplicar a regra de fronteira pré-especificada. |

Os intervalos e a margem são hipotéticos. Não representam dados reais, resultados do projeto ou recomendação de margem para qualquer domínio.

## 6. Relação com testes convencionais

### 6.1 Teste de diferença

Um teste convencional contra \(\delta=0\) responde se os dados são incompatíveis com igualdade exata, sob as hipóteses do teste. Ele não responde automaticamente se a diferença é importante.

Uma diferença estatisticamente detectável pode ser menor que a margem de relevância. Nesse caso, pode existir diferença estatística e, ao mesmo tempo, equivalência prática para a tarefa definida.

### 6.2 Teste de equivalência

O procedimento TOST (dois testes unilaterais) é uma abordagem convencional para testar equivalência dentro de limites pré-definidos. Com nível \(\alpha=0,05\) em cada teste unilateral, a decisão TOST usual corresponde a um intervalo de confiança de 90% inteiramente dentro dos limites, sob as condições do método.

Não se deve misturar intervalos de confiança e níveis de teste sem conferir a correspondência matemática. Para a regra de três zonas, o intervalo e o nível de confiança devem ser escolhidos de acordo com a pergunta inferencial e o plano pré-especificado. A evidência de diferença relevante além da margem requer procedimento que teste essa afirmação, não apenas um teste contra zero.

### 6.3 Não significância não é equivalência

Se um teste contra \(\delta=0\) não rejeita a hipótese nula, isso pode decorrer de efeito pequeno, amostra insuficiente, variabilidade alta ou baixa qualidade. Sem demonstrar que o intervalo está contido na região de equivalência, a classificação correta pode ser U.

## 7. Potência, precisão e dimensionamento

Antes de coletar dados, o desenho deve avaliar se a amostra permite distinguir cenários que importam:

- equivalência verdadeira próxima de zero;
- diferença relevante próxima de cada limite;
- diferença claramente além da margem;
- variabilidade e dependência plausíveis;
- perdas, dados ausentes e heterogeneidade.

A potência deve ser calculada para a hipótese e o procedimento realmente usados. Uma amostra dimensionada para detectar diferença contra zero pode ser inadequada para demonstrar equivalência. Da mesma forma, um estudo com baixa potência não deve ser usado para confirmar A.

Registrar a precisão esperada, o efeito mínimo relevante, o erro tipo I, a potência-alvo e as premissas do cálculo. Se as premissas forem incertas, realizar análise de sensibilidade ou apresentar cenários de dimensionamento.

## 8. Dependência, múltiplas comparações e análise sequencial

- **Dependência:** observações repetidas, clusters, séries temporais e unidades compartilhadas exigem intervalos e erros-padrão compatíveis com a estrutura. Tratar observações dependentes como independentes pode produzir precisão artificial.
- **Múltiplas comparações:** testar muitas relações, escalas, janelas ou margens aumenta a chance de achados ocasionais. Definir família de hipóteses e controle apropriado, ou declarar a análise exploratória.
- **Análise sequencial:** observar os resultados repetidamente e parar quando uma zona desejada for alcançada pode alterar o erro estatístico. Usar plano sequencial válido ou fixar previamente o momento de análise.
- **Subgrupos:** não escolher subgrupos depois de observar onde apareceu o resultado mais favorável sem rotular a análise como exploratória e controlar a multiplicidade.
- **Dados ausentes:** não converter ausência de observação em valor zero nem excluir silenciosamente unidades com resultado desfavorável.

## 9. Integração com P/A/U/NA

A decisão deve ser guardada junto com o significado específico do contraste:

- **P-diferença:** diferença além da margem foi demonstrada pelo procedimento pré-especificado.
- **A-equivalência:** equivalência prática foi demonstrada dentro da margem pré-especificada.
- **U:** intervalo inconclusivo, precisão insuficiente, premissas frágeis, conflito entre métodos ou informação incompleta.
- **NA:** a comparação não tem significado definido para aquela unidade ou escala, com justificativa.

Para outras perguntas — por exemplo, presença de uma relação, detecção de uma característica ou recorrência P–A–P — a regra precisa ser adaptada à hipótese específica. Não transferir automaticamente a decisão de equivalência entre grupos para a ausência de relação.

## 10. Testes propostos

- **DIF1 — Diferença muito além da margem:** verificar classificação P-diferença em cenários onde o intervalo inteiro está fora da região de equivalência.
- **DIF2 — Equivalência com alta precisão:** verificar A-equivalência quando o intervalo está inteiramente dentro dos limites.
- **DIF3 — Fronteira superior:** testar intervalos que tocam ou atravessam +\(\Delta\).
- **DIF4 — Fronteira inferior:** testar intervalos que tocam ou atravessam -\(\Delta\).
- **DIF5 — Baixa potência:** avaliar frequência de U quando a incerteza é grande.
- **DIF6 — Diferença pequena detectável:** distinguir diferença estatística de relevância prática.
- **DIF7 — Dependência:** comparar a calibração de intervalos sob independência e dependência corretamente modelada.
- **DIF8 — Multiplicidade:** avaliar decisões quando muitas escalas e contrastes são examinados.
- **DIF9 — Análise sequencial:** comparar plano fixo com interrupção repetida sem correção.
- **DIF10 — Margem mal especificada:** demonstrar como decisões mudam quando a margem não tem justificativa substantiva.

**Estado:** DIF1–DIF10 são testes propostos. Não foram executados neste caderno.

## 11. Critérios de falha

Rever ou rejeitar a aplicação da regra se:
- a margem for escolhida após observar os resultados;
- a unidade do contraste e da margem não coincidir ou não tiver transformação justificada;
- o intervalo não corresponder ao desenho ou à dependência;
- equivalência for declarada apenas por não significância;
- diferença relevante for declarada por intervalo que apenas exclui zero, mas ainda cruza a margem;
- múltiplas comparações ou análises repetidas forem ignoradas;
- casos de fronteira não tiverem regra prévia;
- os rótulos locais P-diferença/A-equivalência forem tratados como universais para todas as fórmulas;
- um resultado U for forçado a P ou A por conveniência.

## 12. Glossário

- **\(\delta\):** contraste ou diferença populacional de interesse.
- **\(\theta_1,\theta_0\):** parâmetros populacionais das duas condições comparadas.
- **\(\Delta\):** margem positiva de equivalência prática, justificada antes da análise.
- **\(-\Delta,+\Delta\):** limites inferior e superior da região simétrica de equivalência.
- **\(I\):** intervalo de confiança ou intervalo inferencial usado na regra.
- **\(L\):** limite inferior do intervalo.
- **\(U\):** limite superior do intervalo nesta seção matemática; não confundir com o estado U de indeterminação.
- **P-diferença:** rótulo local de diferença relevante demonstrada.
- **A-equivalência:** rótulo local de equivalência prática demonstrada.
- **U:** estado de indeterminação por insuficiência de precisão, dados, premissas ou comparabilidade.
- **NA:** comparação não aplicável, com justificativa.
- **\(\alpha\):** nível de significância de cada teste, conforme procedimento.
- **TOST:** dois testes unilaterais usados em procedimento convencional de equivalência.
- **Potência:** probabilidade de detectar a condição-alvo especificada quando ela é verdadeira, sob o modelo adotado.
- **Multiplicidade:** aumento de oportunidades de falso positivo ao realizar várias inferências.
- **Análise sequencial:** procedimento em que dados são examinados em mais de um momento, exigindo controle inferencial apropriado.
- **Estimando:** quantidade populacional específica que a análise pretende estimar.
- **Dependência:** estrutura em que observações não são independentes, por exemplo por tempo, agrupamento ou repetição.

## 13. Estado e conclusão

**Formalizado:** regra de três zonas para diferença relevante, equivalência prática e indeterminação; separação entre diferença estatística e relevância substantiva; requisitos de pré-especificação, potência, dependência, multiplicidade e análise sequencial.

**Base convencional:** a regra articula inferência por intervalos, testes de equivalência, dimensionamento amostral e controle de multiplicidade. Não reivindica inventar esses métodos.

**Pendente:** revisão bibliográfica sistemática; implementação dos testes DIF1–DIF10; simulação de erro tipo I, potência e frequência de indeterminação; comparação com TOST e métodos de referência; avaliação em dados reais e replicação independente.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas. Este caderno especifica uma regra de decisão testável; não constitui validação empírica geral da Linha/Curva da Infinitidade.
