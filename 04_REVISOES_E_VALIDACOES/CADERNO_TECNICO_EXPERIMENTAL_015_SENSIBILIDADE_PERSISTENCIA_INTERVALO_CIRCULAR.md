# Caderno Técnico Experimental 015 — Sensibilidade do deslocamento circular à persistência e à escolha do intervalo excluído

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculos e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** experimento sintético exploratório; resultados condicionados ao processo gerador e à implementação. Não constitui validação universal do teste circular nem validação empírica das Fórmulas 119–122.

## 1. Pergunta de pesquisa

O Caderno 014 avaliou o deslocamento circular com parâmetro autorregressivo φ = 0,80 e exclusão de deslocamentos próximos da origem. A pergunta seguinte é: **o desempenho se mantém quando a persistência temporal muda?** E quanto os resultados dependem da distância mínima excluída ao gerar os surrogates?

Esta experiência é diretamente relevante para a GENIALIDADE porque as Fórmulas 119–122 dependem de classificações P/A/U/NA e da identificação de padrões entre escalas. Se o controle temporal muda de comportamento com a persistência, uma classificação de relação não pode ser tratada como independente do protocolo.

## 2. Desenho experimental

Foram geradas séries AR(1) com comprimento final N = 240, burn-in de 500 observações e parâmetros φ em {0,20; 0,50; 0,80; 0,95}. Foram examinados dois cenários:

- **Nulo (β = 0):** X e Y são processos AR(1) independentes.
- **Alternativa (β = 0,50):** X e η são processos AR(1) independentes e Y recebe uma influência defasada de X:

\[
X_t=\phi X_{t-1}+\epsilon_t,
\]

\[
Y_t=\phi Y_{t-1}+\beta X_{t-1}
+\sqrt{1-\phi^2}\,\eta_t.
\]

A estatística observada foi a correlação contemporânea entre X e Y. O controle circular usou B = 199 deslocamentos aleatórios por repetição e valor-p empírico bilateral com correção +1. Foram realizadas 500 repetições Monte Carlo por combinação de φ e β na primeira rodada.

O teste de Pearson convencional também foi calculado como comparador, mas não é considerado adequado para inferência quando a autocorrelação viola sua hipótese de independência das observações.

## 3. Primeira rodada — intervalo excluído fixo

O intervalo mínimo de deslocamento foi mantido em 11 posições, como no desenho anterior. Os resultados abaixo são taxas de rejeição a α = 0,05, com 500 repetições por cenário.

| φ | β | Pearson convencional | Deslocamento circular |
|---:|---:|---:|---:|
| 0,20 | 0 | 5,2% | 4,0% |
| 0,20 | 0,50 | 24,0% | 18,4% |
| 0,50 | 0 | 11,8% | 4,0% |
| 0,50 | 0,50 | 86,2% | 66,8% |
| 0,80 | 0 | 38,6% | 5,6% |
| 0,80 | 0,50 | 95,4% | 70,8% |
| 0,95 | 0 | 63,4% | 6,8% |
| 0,95 | 0,50 | 95,8% | 25,6% |

### Leitura

1. A taxa de rejeição do Pearson convencional cresceu fortemente no cenário nulo conforme φ aumentou.
2. O controle circular permaneceu próximo de 5% nos quatro cenários nulos desta rodada, embora a incerteza Monte Carlo com 500 repetições seja relevante.
3. A potência do controle circular não cresceu de forma uniforme com a persistência. Em φ = 0,95, a taxa de detecção da alternativa β = 0,50 caiu para 25,6%, apesar de a taxa de rejeição do Pearson ser 95,8%.
4. A diferença entre rejeição do Pearson e do controle circular não deve ser interpretada como superioridade automática de um método: calibração sob o nulo e potência sob alternativas precisam ser avaliadas conjuntamente.

## 4. Segunda rodada — intervalo mínimo ajustado à persistência

Foi testada uma regra exploratória para aumentar o intervalo mínimo de deslocamento quando φ é alto:

\[
g(\phi)=\max\left(11,\left\lceil\frac{\ln(0,05)}{\ln(\phi)}\right\rceil\right),
\]

para 0 < φ < 1.

**Esta expressão é apenas uma regra heurística de diagnóstico**, baseada no decaimento teórico de φ^g; não é uma regra validada de escolha de surrogates nem uma fórmula da sequência principal da Linha/Curva da Infinitude.

A regra produziu g = 11 para φ = 0,20 e 0,50; g = 14 para φ = 0,80; e g = 59 para φ = 0,95. Com 500 repetições por cenário, as taxas circulares foram:

| φ | g(φ) | Nulo β = 0 | Alternativa β = 0,50 |
|---:|---:|---:|---:|
| 0,20 | 11 | 5,2% | 19,0% |
| 0,50 | 11 | 5,8% | 63,2% |
| 0,80 | 14 | 7,2% | 72,0% |
| 0,95 | 59 | 8,6% | 52,6% |

O ajuste aumentou a potência observada para φ = 0,95 em comparação com o intervalo fixo de 11, mas a taxa de rejeição no nulo também aumentou. Portanto, **não é possível recomendar essa regra como correção**.

## 5. Terceira rodada — sensibilidade mais detalhada em φ = 0,95

Para examinar o efeito da escolha do intervalo excluído em persistência elevada, foram executadas 1.500 repetições Monte Carlo por cenário, mantendo N = 240, B = 199 e φ = 0,95.

| Intervalo mínimo g | Nulo: rejeições | Taxa nula (IC Wilson 95%) |
|---:|---:|---:|
| 11 | 113/1.500 | 7,53% (6,30%–8,98%) |
| 59 | 163/1.500 | 10,87% (9,39%–12,54%) |
| 90 | 259/1.500 | 17,27% (15,44%–19,26%) |
| 110 | 485/1.500 | 32,33% (30,01%–34,74%) |

Na alternativa β = 0,50:

| Intervalo mínimo g | Rejeições | Potência observada (IC Wilson 95%) |
|---:|---:|---:|
| 11 | 405/1.500 | 27,00% (24,81%–29,30%) |
| 59 | 815/1.500 | 54,33% (51,80%–56,84%) |

### Resultado central

Aumentar o intervalo mínimo excluído elevou a potência observada nesta alternativa, mas também elevou a taxa de falsos positivos no cenário nulo. Em particular, a distribuição de surrogates ficou cada vez mais restrita quando g se aproximou da metade do comprimento da série. Isso altera a referência nula e pode prejudicar a calibração.

O intervalo excluído não pode ser escolhido apenas para aumentar a potência. A regra precisa ser avaliada sob o nulo e sob alternativas, com justificativa anterior à análise e diagnóstico da distribuição dos surrogates.

## 6. Consequências para as Fórmulas 119–122

- **Fórmula 119:** a classificação P/A/U/NA precisa registrar o método de controle e seus parâmetros. Se o controle não estiver calibrado para a persistência observada, a classificação pode ser inadequada; U é preferível a A quando a evidência é inconclusiva.
- **Fórmula 120:** a comparação de intensidade e configuração entre escalas não deve ignorar que a potência do detector pode variar com φ e com a seleção do intervalo excluído.
- **Fórmula 121:** a frequência de episódios P–A–P pode ser alterada por erros de classificação dependentes da escala. A contagem de episódios precisa ser avaliada sob controles que reproduzam a persistência relevante.
- **Fórmula 122:** a variabilidade das intensidades entre reaparecimentos pode refletir tanto o fenômeno quanto a variabilidade do procedimento de detecção. A incerteza do detector precisa ser separada da variabilidade substantiva.

## 7. Limitações

1. Todos os dados são sintéticos; não há observações de fenômenos reais neste caderno.
2. O processo gerador é linear e autorregressivo; não abrange todos os tipos de dependência temporal.
3. A estatística foi correlação contemporânea, embora a alternativa tenha influência defasada. O teste não identifica necessariamente a defasagem causal.
4. O deslocamento circular depende de hipóteses de estacionariedade e de adequação da transformação circular em amostras finitas.
5. O intervalo mínimo excluído altera a quantidade e a distribuição dos deslocamentos elegíveis. Não há, aqui, uma regra ótima demonstrada.
6. Os intervalos de Wilson quantificam incerteza Monte Carlo das taxas estimadas, não incerteza sobre todos os processos temporais possíveis.
7. Os resultados não validam universalmente o teste circular e não comprovam as Fórmulas 119–122.

## 8. Próximas experiências

1. Comparar deslocamento circular, phase randomization, IAAFT e bootstrap em blocos sob os mesmos processos geradores, com hipóteses nulas explícitas.
2. Medir a fidelidade dos surrogates por autocorrelação, espectro, distribuição marginal e efeitos de borda.
3. Repetir com várias defasagens, relações não lineares, relações intermitentes e mudanças de regime.
4. Avaliar correção de multiplicidade quando várias defasagens, escalas ou pares forem testados.
5. Testar outros comprimentos N e valores de φ, com planejamento de simulação e código versionado para reprodução exata.
6. Só depois aplicar os procedimentos a dados observacionais, com hipótese nula específica do domínio e validação fora da amostra.

## 9. Conclusão provisória

O controle circular não apresentou desempenho invariável à persistência temporal e à escolha do intervalo mínimo excluído. Em φ = 0,95, o aumento do intervalo excluído elevou simultaneamente a potência em uma alternativa e a taxa de rejeição sob o nulo. Isso mostra que a seleção de surrogates é parte central do método e não um detalhe neutro.

O resultado mais importante não é que exista um intervalo universalmente correto, mas que **a calibração e a potência precisam ser estudadas conjuntamente para cada desenho**. Até que isso seja feito, a classificação das relações multiescalares deve preservar a possibilidade de indeterminação.

---
**Princípio de integridade:** este caderno registra simulações sintéticas e limitações observadas. Não apresenta dados reais, causalidade, universalidade, ineditismo ou superioridade geral.
