# Caderno Técnico Experimental 002 — Sensibilidade a escalas, limiares e contagem de episódios

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** continuação do teste sintético controlado 001  
**Status:** análise de sensibilidade matemática/computacional; não é validação empírica.

## 1. Objetivo

Investigar três riscos para a leitura das Fórmulas 119–121:

1. A classificação P/A/U muda muito quando os limiares mudam pouco?
2. O número de padrões P–A–P depende de quantas escalas foram observadas?
3. A enumeração de todos os triplos P–A–P identifica eventos distintos ou pode contar várias combinações de um mesmo episódio?

O sinal sintético do Caderno 001 foi mantido, sem ruído nesta bateria, para isolar os efeitos dos limiares e da seleção de escalas.

## 2. Valores calculados em nove escalas

Sinais:

\[
\begin{aligned}
x_t &= 6\sin(2\pi t/16)+4\sin(2\pi t/64)+1{,}5\sin(2\pi t/1024),\\
y_t &= 6\sin(2\pi t/16)-4\sin(2\pi t/64)+1{,}5\sin(2\pi t/1024).
\end{aligned}
\]

A correlação de Pearson foi calculada depois da suavização gaussiana em cada escala:

| Índice | (\sigma) | (r_{\sigma}) | (q=|r_{\sigma}|) | Sinal |
|---:|---:|---:|---:|:---:|
| 1 | 0,5 | +0,398027 | 0,398027 | + |
| 2 | 2 | +0,169480 | 0,169480 | + |
| 3 | 4 | −0,442438 | 0,442438 | − |
| 4 | 6 | −0,651506 | 0,651506 | − |
| 5 | 8 | −0,587151 | 0,587151 | − |
| 6 | 12 | −0,281769 | 0,281769 | − |
| 7 | 24 | +0,945060 | 0,945060 | + |
| 8 | 40 | +0,999997 | 0,999997 | + |
| 9 | 80 | +1,000000 | 1,000000 | + |

Com relação positiva-alvo, (P) foi definido por (r\geq0{,}30), (A) por (r\leq0{,}10) e (U) pela faixa intermediária. O perfil fica:

\[
(P,U,A,A,A,A,P,P,P).
\]

## 3. Sensibilidade aos limiares

Foram alterados os limiares, sem alterar os sinais nem as medidas.

| Limiar de P | Limiar de A | Perfil obtido | Quantidade de triplos P–A–P |
|---:|---:|---|---:|
| 0,25 | 0,05 | P U A A A A P P P | 12 |
| 0,30 | 0,10 | P U A A A A P P P | 12 |
| 0,35 | 0,15 | P U A A A A P P P | 12 |
| 0,30 | 0,20 | P A A A A A P P P | 15 |
| 0,40 | 0,10 | U U A A A A P P P | 0 |
| 0,50 | 0,10 | U U A A A A P P P | 0 |

A mudança do limiar P de 0,35 para 0,40 altera o primeiro estado, pois o valor observado na escala 0,5 é 0,398027. A quantidade de triplos cai de 12 para zero.

A mudança do limiar A de 0,10 para 0,20 classifica também a escala 2 como A, pois nela (r=0{,}169480). A quantidade de triplos sobe de 12 para 15.

**Conclusão:** o padrão pode depender fortemente dos limiares. Os critérios não podem ser escolhidos depois de observar a sequência para favorecer um resultado. Precisam ser justificados, predefinidos e submetidos a análise de sensibilidade.

## 4. Sensibilidade à quantidade de escalas

Foram selecionados subconjuntos crescentes da mesma sequência de nove escalas:

| Número de escalas | Escalas selecionadas | Perfil | Triplos P–A–P |
|---:|---|---|---:|
| 3 | 0,5; 8; 80 | P A P | 1 |
| 5 | 0,5; 4; 8; 24; 80 | P A A P P | 4 |
| 7 | 0,5; 2; 4; 8; 12; 24; 80 | P U A A A P P | 6 |
| 9 | 0,5; 2; 4; 6; 8; 12; 24; 40; 80 | P U A A A A P P P | 12 |

A mesma estrutura de sinal gera quantidades diferentes de triplos conforme a densidade de amostragem das escalas. Isso não significa que o fenômeno sintético tenha produzido mais eventos reais: foram oferecidas mais combinações de índices ao algoritmo.

## 5. Por que a Fórmula 120 pode listar doze triplos, mas não doze episódios

No perfil de nove escalas há:
- 1 presença inicial (índice 1);
- 4 escalas classificadas A (índices 3, 4, 5 e 6);
- 3 presenças finais (índices 7, 8 e 9).

A definição de todos os triplos possíveis gera:

\[
N_{\mathcal Q}=1\times4\times3=12.
\]

Os doze triplos são:

\[
\begin{aligned}
&(1,3,7),(1,3,8),(1,3,9),\\
&(1,4,7),(1,4,8),(1,4,9),\\
&(1,5,7),(1,5,8),(1,5,9),\\
&(1,6,7),(1,6,8),(1,6,9).
\end{aligned}
\]

Todos compartilham a mesma presença inicial e combinam estados intermediários e finais diferentes. Interpretá-los como doze reaparecimentos independentes seria incorreto.

A condição de não sobreposição da Fórmula 121, (k_\ell<i_{\ell+1}), é uma restrição útil para episódios sucessivos, mas ainda é preciso definir uma regra determinística para agrupar triplos sobrepostos em episódios distintos ou decidir que a Fórmula 120 deve continuar retornando todas as combinações enquanto a Fórmula 121 realiza uma etapa explícita de seleção.

**Questão ainda aberta:** qual regra representa melhor a intenção da sequência — todos os triplos possíveis, episódios máximos, episódios não sobrepostos, ou outra forma de agrupamento? Nenhuma alteração da fórmula é feita nesta nota.

## 6. Relação não direcional: novo controle de interpretação

Usando (q=|r|) e os mesmos limites 0,30/0,10, o perfil não direcional das nove escalas é:

\[
(P,U,P,P,P,U,P,P,P).
\]

Não existe estado A e, portanto, não existe triplo P–A–P.

Isso confirma o resultado do Caderno 001: o padrão P–A–P surge ao acompanhar a associação positiva específica. Se a pergunta for apenas se existe associação linear, a correlação negativa intermediária também é presença de associação.

**Regra de interpretação:** presença/ausência deve se referir à relação-alvo previamente definida, não a uma ideia genérica de “relação”. A direção (\eta) deve permanecer registrada para que uma inversão de sinal não seja confundida com ausência de toda associação.

## 7. Comparação com o problema estatístico de multiplicidade

Quando várias escalas, variáveis e triplos são examinados, cresce o número de oportunidades para encontrar padrões aparentemente relevantes. Se cada triplo virar um teste ou uma alegação independente, surge o problema de comparações múltiplas.

A literatura estatística distingue, entre outras abordagens:
- controle da taxa de erro familiar (FWER), que limita a probabilidade de ao menos um falso positivo em uma família de testes;
- controle da taxa de falsas descobertas (FDR), que controla a proporção esperada de falsos positivos entre os resultados declarados.

Benjamini e Hochberg (1995) formalizaram um procedimento conhecido de controle FDR; Benjamini e Yekutieli (2001) trataram o controle sob estruturas mais gerais de dependência. A escolha adequada depende do desenho e da dependência entre testes. Como os triplos aqui compartilham escalas, não se deve supor independência.

Referências:
- Benjamini, Y.; Hochberg, Y. (1995). *Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing*. Journal of the Royal Statistical Society: Series B, 57(1), 289–300. https://doi.org/10.1111/j.2517-6161.1995.tb02031.x
- Benjamini, Y.; Yekutieli, D. (2001). *The Control of the False Discovery Rate in Multiple Testing under Dependency*. Annals of Statistics, 29(4), 1165–1188. https://doi.org/10.1214/aos/1013699998
- Revisão introdutória sobre ajuste para múltiplas comparações: https://pmc.ncbi.nlm.nih.gov/articles/PMC5506159/

## 8. Consequências para as Fórmulas 119–121

1. **Fórmula 119:** a relação-alvo e sua direção precisam ser explicitadas nos critérios \(\mathcal C_i\).
2. **Fórmula 120:** retornar todos os triplos é matematicamente coerente com uma definição de conjunto, mas não equivale a contar eventos independentes.
3. **Fórmula 121:** a regra de formação de episódios deve ser inequívoca; a condição de não sobreposição, sozinha, não resolve todos os casos de triplos sobrepostos.
4. **Vetor \(\mathbf G\):** a diferença entre índices mede distância na lista de escalas, não necessariamente distância física entre os valores de escala. Neste experimento, os intervalos entre escalas são desiguais (1,5; 2; 2; 2; 4; 12; 16; 40). Uma aplicação futura deve declarar se a recorrência será medida por número de posições, diferença de escala, diferença logarítmica ou outra métrica do domínio.
5. **Inferência:** a multiplicidade e a dependência entre triplos devem ser tratadas antes de atribuir significância estatística a padrões identificados.

## 9. Próximos testes

- Definir uma regra candidata de agrupamento de triplos e testá-la em sequências sintéticas com um, dois e vários episódios verdadeiros.
- Construir casos em que episódios compartilham uma escala P, para avaliar quando a sobreposição é relevante.
- Variar escalas em malha linear e logarítmica mantendo os mesmos pontos físicos.
- Medir sensibilidade a pequenos ajustes dos limiares e à incerteza da estimativa de correlação.
- Comparar contagem bruta de triplos com episódios agrupados e métodos de controle de multiplicidade.
- Só depois aplicar a regra a dados públicos reais, com critérios predefinidos.

## 10. Estado deste avanço

**Resultado obtido:** foram quantificados efeitos da escolha dos limiares, da densidade de escalas, da direção da relação e da enumeração combinatória. Há evidência clara de que a contagem bruta de triplos P–A–P não deve ser automaticamente interpretada como número de reaparecimentos independentes.

**Ainda não demonstrado:** vantagem estatística ou prática das fórmulas em dados reais; uma regra universal de episódios; ineditismo; causalidade ou aplicabilidade universal.

A sequência de fórmulas permanece intacta. Esta nota registra questões que precisam ser resolvidas antes de se atribuir significado científico à contagem de recorrências.
