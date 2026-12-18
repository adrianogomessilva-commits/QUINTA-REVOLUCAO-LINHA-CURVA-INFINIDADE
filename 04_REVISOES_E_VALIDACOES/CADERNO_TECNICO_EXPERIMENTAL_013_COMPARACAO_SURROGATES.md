# Caderno Técnico Experimental 013 — Comparação de controles surrogate em séries autocorrelacionadas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa, cálculo e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** simulação sintética reproduzível em desenvolvimento; não constitui validação empírica nem comprovação de superioridade.

## 1. Pergunta de pesquisa

Quando duas séries temporais são independentes, mas cada uma apresenta forte autocorrelação, com que frequência diferentes procedimentos identificam incorretamente uma associação? E como se comportam controles que preservam propriedades temporais ou espectrais?

A comparação é relevante para os Cadernos 001–012 e para a interpretação das Fórmulas 119–122: uma relação detectada após transformação multiescalar precisa superar controles submetidos a pressupostos comparáveis.

## 2. Processo gerador conhecido

Foram gerados pares independentes de processos AR(1):

\[
X_t=\phi X_{t-1}+\epsilon_t,\qquad
Y_t=\phi Y_{t-1}+\nu_t,
\]

com \(\phi=0,80\), inovações gaussianas independentes e séries de comprimento \(N=240\). Cada série foi centralizada e padronizada. Como os processos são gerados independentemente, a hipótese nula de ausência de dependência cruzada é conhecida por construção.

## 3. Procedimentos comparados

1. **Teste ingênuo de Pearson:** valor-p convencional que trata observações como independentes. É incluído como controle negativo metodológico, não como método recomendado para séries autocorrelacionadas.
2. **Deslocamento circular:** uma série é deslocada por um número aleatório de posições, preservando sua sequência circular e rompendo o alinhamento original. O valor-p empírico usa a correção +1.
3. **Phase randomization:** preserva as amplitudes de Fourier e randomiza fases, produzindo surrogates com estrutura espectral aproximadamente preservada.
4. **IAAFT:** itera entre a imposição do espectro de Fourier da série original e a recuperação de sua distribuição marginal por ordenação de postos. É uma aproximação numérica, cuja convergência e qualidade precisam ser diagnosticadas.

Para B surrogates, o valor-p bilateral foi calculado por:

\[
p=\frac{1+\sum_{b=1}^{B} I(|r_b^*|\geq |r_{obs}|)}{B+1}.
\]

**Glossário:** \(p\) é o valor-p empírico; \(B\) é o número de surrogates; \(b\) identifica cada surrogate; \(I(\cdot)\) é a função indicadora, igual a 1 quando a condição é verdadeira e 0 caso contrário; \(r_b^*\) é a correlação no surrogate b; \(r_{obs}\) é a correlação observada; \(|\cdot|\) é valor absoluto; \(\sum\) soma as ocorrências.

## 4. Resultados de calibração

### 4.1 Teste ingênuo versus deslocamento circular

Foram simulados 300 pares independentes. Em cada par, foram usados 199 deslocamentos circulares aleatórios. O nível nominal de significância foi 5%.

| Procedimento | Repetições | Rejeições a 5% | Taxa observada |
|---|---:|---:|---:|
| Pearson ingênuo | 300 | 100 | 33,33% |
| Deslocamento circular | 300 | 15 | 5,00% |

A taxa do teste ingênuo excedeu substancialmente o nível nominal neste cenário. O deslocamento circular ficou em 5,00% nesta execução. Isso é uma calibração em um cenário específico, não prova que deslocamentos circulares sejam universalmente válidos.

### 4.2 Phase randomization e IAAFT

Foi executada uma calibração adicional com 100 pares independentes por método, 99 surrogates por par e nível nominal de 5%.

| Método surrogate | Repetições | Taxa de rejeição observada |
|---|---:|---:|
| Phase randomization | 100 | 3,00% |
| IAAFT | 100 | 3,00% |

Esses valores são compatíveis com uma calibração próxima do nível nominal neste ensaio, mas a amostra de 100 repetições é pequena. O erro-padrão Monte Carlo de uma proporção próxima de 5% com 100 repetições é aproximadamente 2,18 pontos percentuais. Além disso, os métodos foram executados em uma configuração sintética gaussiana AR(1); o desempenho pode mudar com assimetria, caudas pesadas, sazonalidade, tendências, quebras ou não estacionariedade.

## 5. Leitura crítica

- O teste de Pearson convencional apresentou excesso de rejeições porque sua aproximação não incorporou adequadamente a dependência serial.
- Os três métodos surrogate ficaram próximos do nível nominal nos cenários testados.
- O deslocamento circular exige justificativa de estacionariedade e invariância a deslocamentos; tendências e quebras podem torná-lo inadequado.
- Phase randomization preserva o espectro de potência, mas pode alterar a distribuição marginal e propriedades não lineares.
- IAAFT procura preservar simultaneamente distribuição marginal e espectro, mas a aproximação depende de convergência, número de iterações e características da série.
- Um valor-p não mede tamanho de efeito, relevância substantiva ou causalidade.
- Falhar em rejeitar a hipótese nula não comprova ausência de relação.

## 6. Implicações para as Fórmulas 119–122

**Fórmulas 119–120:** estados P/A/U/NA devem ser atribuídos com base em critérios e controles predefinidos. P requer evidência de que a relação observada excede o comportamento esperado sob um modelo nulo pertinente. A só pode significar que a relação-alvo não foi detectada dentro da sensibilidade e do protocolo especificados. U permanece necessário quando o controle ou os dados não permitem conclusão.

**Fórmula 121:** a recorrência de episódios P–A–P deve ser comparada com a distribuição de episódios produzida pelos controles nulos. A dependência entre triplos sobrepostos precisa ser considerada; triplos não equivalem automaticamente a episódios independentes.

**Fórmula 122:** a variabilidade das intensidades entre reaparecimentos deve ser comparada com a variabilidade esperada nos surrogates, sem tratar episódios dependentes como observações independentes.

## 7. Próximas experiências

1. Repetir as calibrações com mais repetições Monte Carlo e relatar intervalos binomiais de incerteza.
2. Medir potência com relações cruzadas conhecidas, além do erro tipo I sob independência.
3. Introduzir distribuições marginais assimétricas, caudas pesadas, heterocedasticidade, tendência, sazonalidade e quebras.
4. Avaliar numericamente a fidelidade dos surrogates: autocorrelação, espectro, distribuição marginal e convergência IAAFT.
5. Testar dados reais com hipótese nula específica do domínio e validação fora da amostra.
6. Aplicar correção para múltiplas comparações quando muitas escalas, limiares, pares de características ou episódios forem examinados.
7. Comparar resultados das Fórmulas 119–122 com baselines estabelecidos, medindo calibração, potência, estabilidade, custo e replicabilidade.

## 8. Conclusão provisória

Nesta simulação, o teste ingênuo de Pearson rejeitou a hipótese nula em 33,33% dos pares independentes, muito acima dos 5% nominais. Deslocamento circular, phase randomization e IAAFT apresentaram taxas de rejeição observadas de 5,00%, 3,00% e 3,00%, respectivamente, nas execuções descritas. O resultado sustenta a necessidade de controles temporais e espectrais antes de interpretar padrões multiescalares. Não estabelece superioridade universal de qualquer surrogate nem valida empiricamente a arquitetura GENIALIDADE.

---
**Princípio de integridade:** preservar resultados desfavoráveis; distinguir simulação de observação; explicitar pressupostos; não confundir associação com causalidade; não converter um resultado de calibração local em comprovação geral.
