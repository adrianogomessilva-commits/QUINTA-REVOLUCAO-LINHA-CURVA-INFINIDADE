# Caderno Técnico Experimental 012 — Controles temporais por deslocamento circular

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** experimento sintético exploratório; não constitui validação empírica nem comprovação de superioridade.

## 1. Pergunta

Quanto da associação observada entre duas séries temporais pode ser explicado pela autocorrelação e pela suavização, mesmo quando as séries não compartilham um mecanismo gerador?

## 2. Desenho experimental

Foram geradas duas séries AR(1) independentes, cada uma com 600 observações e parâmetro autorregressivo 0,80. Foram comparadas correlações de Pearson após médias móveis de janelas 1, 3, 6, 12 e 24.

Para cada janela, o controle nulo foi construído por deslocamentos circulares aleatórios de uma série em relação à outra, excluindo deslocamentos próximos de zero (até 24 observações). Esse controle preserva exatamente os valores e a estrutura de dependência interna de cada série, mas rompe o alinhamento temporal original entre elas, sob a hipótese de estacionariedade e invariância a deslocamentos.

Foram usados 4.999 deslocamentos por janela. O valor-p bilateral empírico foi calculado por:
[
p = \frac{1+\sum_{b=1}^{B} I(|r_b^*|\geq |r_{obs}|)}{B+1},
\]
em que (B) é o número de surrogates, (r_b^*) é a correlação no deslocamento (b), (r_{obs}) é a correlação observada e (I(\cdot)) é a função indicadora.

## 3. Resultados do primeiro ensaio

| Janela | Observações após suavização | Correlação observada | Percentil 95% de |r| no controle | p empírico bilateral |
|---:|---:|---:|---:|---:|
| 1 | 600 | −0,0619 | 0,1781 | 0,4508 |
| 3 | 598 | −0,0765 | 0,2012 | 0,4194 |
| 6 | 595 | −0,1099 | 0,2339 | 0,3204 |
| 12 | 589 | −0,1576 | 0,2956 | 0,2786 |
| 24 | 577 | −0,2307 | 0,4343 | 0,2746 |

A magnitude da correlação observada cresceu com a suavização, mas permaneceu dentro da distribuição de controle. Portanto, neste ensaio, não há evidência de associação entre as séries além do que poderia surgir sob o controle temporal adotado.

## 4. Experimento de calibração do falso positivo

Foi executada uma segunda simulação com 300 pares independentes de séries AR(1), comprimento 300 e parâmetro 0,80, para cada janela 1, 6 e 12. Cada par foi testado por uma aproximação ingênua que trata observações como independentes e por um teste de deslocamento circular com 499 surrogates.

| Janela | Repetições | Taxa de rejeição ingênua | Taxa de rejeição por surrogate |
|---:|---:|---:|---:|
| 1 | 300 | 37,67% | 7,00% |
| 6 | 300 | 54,00% | 8,33% |
| 12 | 300 | 60,67% | 6,67% |

A aproximação ingênua apresentou taxas de rejeição muito acima dos 5% nominais neste cenário autocorrelacionado. O controle por deslocamento ficou mais próximo do nível nominal, mas as estimativas ainda têm incerteza Monte Carlo: com 300 repetições, diferenças de alguns pontos percentuais não devem ser superinterpretadas. A transformação de Fisher usada na aproximação ingênua não corrige a dependência temporal.

## 5. Interpretação para as Fórmulas 119–122

- **Fórmulas 119–120:** uma classificação P/A/U/NA de relação entre escalas deve considerar controles que preservem a dependência temporal. Uma correlação suavizada isolada não basta para declarar presença de relação.
- **Fórmula 121:** episódios P–A–P devem ser confrontados com a frequência de padrões obtidos em séries de controle, não apenas contados na série observada.
- **Fórmula 122:** a dispersão entre reaparecimentos precisa ser comparada com distribuições de referência que preservem autocorrelação e propriedades marginais relevantes.

## 6. Limitações

1. Os dados são sintéticos e foram gerados sob independência conhecida; não são dados observacionais de economia, clima ou outro campo.
2. Deslocamento circular pressupõe que a série seja suficientemente estacionária e que o alinhamento temporal possa ser deslocado sem violar a estrutura do processo. Tendências, sazonalidade, quebras e efeitos de borda podem invalidar esse controle.
3. O deslocamento circular preserva a sequência interna de cada série, mas não garante preservação exata de todos os aspectos espectrais em amostras finitas.
4. O teste não substitui controles por fase aleatorizada ou IAAFT, modelos nulos específicos do domínio, bootstrap em blocos ou validação fora da amostra.
5. Os resultados não demonstram causalidade, universalidade, ineditismo ou vantagem da arquitetura GENIALIDADE.

## 7. Próximos testes

1. Comparar deslocamento circular, phase randomization e IAAFT em séries estacionárias sintéticas.
2. Introduzir tendência, sazonalidade, quebras estruturais e heterocedasticidade para identificar quando cada surrogate deixa de ser válido.
3. Testar séries com relação conhecida e séries independentes, medindo falso positivo, falso negativo, potência e calibração.
4. Aplicar o protocolo a dados observacionais somente após definir, para cada domínio, a hipótese nula e o controle cientificamente apropriado.
5. Relatar intervalos de incerteza e sensibilidade aos parâmetros, sem converter ausência de significância em prova de ausência.

## 8. Conclusão provisória

O ensaio mostra que a suavização pode aumentar a magnitude aparente da correlação entre séries independentes e que testes que ignoram autocorrelação podem produzir excesso de falsos positivos. O deslocamento circular foi um controle mais adequado neste cenário sintético, mas sua validade depende das hipóteses temporais. O resultado é metodológico e preliminar: orienta o desenho dos próximos experimentos, sem comprovar uma contribuição científica geral.

---
**Princípio de integridade:** não inventar números; distinguir dados sintéticos de dados reais; não confundir padrão matemático com mecanismo do fenômeno; preservar resultados desfavoráveis e limitações.
