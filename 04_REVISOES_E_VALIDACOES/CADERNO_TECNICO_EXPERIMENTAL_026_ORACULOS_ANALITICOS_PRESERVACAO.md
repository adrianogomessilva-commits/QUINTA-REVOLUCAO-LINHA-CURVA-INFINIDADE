# Caderno Técnico Experimental 026 — Oráculos analíticos para preservação do conhecimento

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** resultados analíticos exatos para modelos sintéticos simples; nenhuma simulação computacional executada.

## 1. Objetivo

Dar continuidade ao Caderno 025 construindo casos em que o desempenho ideal pode ser calculado matematicamente antes de qualquer simulação. Esses casos funcionam como oráculos: se um programa não recuperar os resultados analíticos dentro da tolerância numérica e amostral adequada, há erro no gerador, no estimador ou na implementação.

A avaliação permanece vinculada a uma tarefa específica. Não se interpreta o índice como porcentagem universal de identidade preservada.

## 2. Definições comuns

Considere uma variável-alvo binária (Cin{0,1}), com probabilidades iguais:

[
P(C=0)=P(C=1)=rac12.
]

A tarefa é estimar C por uma decisão (widehat C), com perda de classificação 0–1:

[
L(C,widehat C)=mathbb I(C
ewidehat C).
]

### Glossário

- (C): estado-alvo binário.
- ({0,1}): conjunto dos dois estados possíveis.
- (P(cdot)): probabilidade do evento.
- (P(C=0)), (P(C=1)): probabilidades de cada estado.
- (1/2): probabilidade de 50% para cada estado.
- (widehat C): estimativa ou classificação produzida para C.
- (L): função de perda.
- (mathbb I(cdot)): função indicadora, igual a 1 quando a condição é verdadeira e 0 quando é falsa.
- (
e): símbolo “diferente de”.
- (=): igualdade.

A estratégia-base sem observações escolhe qualquer classe, e seu risco ótimo é:

[
R_0=rac12.
]

O índice relativo do Caderno 025 é (K=1-R/R_0), sempre que (R_0>0).

## 3. Oráculo A — Observação perfeita

Se a observação é (Y=C), basta escolher (widehat C=Y). Logo:

[
R_A=0,qquad K_A=1-rac{0}{1/2}=1.
]

**Resultado esperado:** risco zero e ganho relativo igual a 1 para esta tarefa.

## 4. Oráculo B — Transformação bijetiva reversível

Defina (Y'=1-Y), sabendo que (Y=C). A transformação é bijetiva no conjunto ({0,1}), pois sua inversa é a própria transformação:

[
Y=1-Y'.
]

O estimador recupera (C=1-Y') sem erro. Portanto:

[
R_B=0,qquad K_B=1.
]

**Resultado esperado:** a simples mudança reversível de representação não reduz o conhecimento disponível para esta tarefa.

A conclusão depende de conhecer e aplicar corretamente a transformação inversa. Perdas numéricas por quantização, saturação, arredondamento ou ruído invalidariam a premissa de bijeção efetiva.

## 5. Oráculo C — Agregação com perda de informação

Considere duas unidades independentes (C_1,C_2), cada uma Bernoulli(1/2). A tarefa é classificar (C_1), mas a observação disponível é apenas a soma:

[
S=C_1+C_2.
]

Os resultados possíveis são:

| (C_1) | (C_2) | (S) | Probabilidade |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 1/4 |
| 0 | 1 | 1 | 1/4 |
| 1 | 0 | 1 | 1/4 |
| 1 | 1 | 2 | 1/4 |

Quando (S=0), sabe-se que (C_1=0). Quando (S=2), sabe-se que (C_1=1). Quando (S=1), os dois valores de (C_1) são igualmente prováveis; qualquer decisão tem erro condicional 1/2.

Assim, o risco ótimo é:

[
R_C=P(S=1)	imesrac12
=rac12	imesrac12
=rac14.
]

O índice relativo é:

[
K_C=1-rac{1/4}{1/2}=rac12.
]

**Resultado esperado:** risco ótimo 0,25 e ganho relativo 0,50 para classificar (C_1) usando apenas a soma S.

Importante: a agregação não destruiu toda a informação sobre o par. Ela removeu informação necessária para identificar sempre o primeiro componente. A conclusão é específica à tarefa (C_1).

## 6. Oráculo D — Mesma agregação, tarefa diferente

Agora a tarefa é classificar se os dois estados são iguais:

[
T_{mathrm{igual}}(C_1,C_2)=mathbb I(C_1=C_2).
]

Com S:
- (S=0) significa ambos zero, portanto iguais.
- (S=2) significa ambos um, portanto iguais.
- (S=1) significa um zero e um um, portanto diferentes.

A tarefa é recuperada perfeitamente:

[
R_D=0,qquad K_D=1.
]

**Resultado esperado:** a mesma observação agregada que não permite recuperar (C_1) perfeitamente permite resolver perfeitamente outra tarefa.

Este é um resultado central: “informação preservada” depende da pergunta.

## 7. Oráculo E — Ruído de inversão de bit

Considere observação binária sujeita a inversão independente com probabilidade (p), em que (0le ple1/2):

[
Y=Coplus N,qquad P(N=1)=p.
]

O símbolo (oplus) representa XOR (soma módulo 2). Com prior equilibrado, a decisão ótima escolhe (widehat C=Y) para (p<1/2), e o risco é:

[
R_E=p,qquad K_E=1-2p.
]

Casos de referência:
- (p=0): risco 0; K=1.
- (p=0,1): risco 0,1; K=0,8.
- (p=0,5): risco 0,5; K=0.

Em (p=0,5), a observação é independente do estado-alvo e não melhora a estratégia-base. Se (p>0,5), inverter Y produz risco (1-p); por isso a condição (ple1/2) foi adotada no oráculo.

### Glossário complementar

- (Y): observação ruidosa.
- (N): variável de ruído binária.
- (p): probabilidade de inversão.
- (oplus): operação XOR, soma módulo 2.
- (R_E): risco ótimo no cenário de ruído.
- (K_E): ganho relativo em relação ao risco-base.
- (0le ple1/2): condição do intervalo de ruído analisado.
- (0,1), (0,5), (0,8): valores decimais dos exemplos.

## 8. Resumo dos oráculos

| Caso | Observação | Tarefa | Risco ótimo | K |
|---|---|---|---:|---:|
| A | (Y=C) | classificar C | 0 | 1 |
| B | (Y'=1-C) | classificar C | 0 | 1 |
| C | (S=C_1+C_2) | classificar (C_1) | 0,25 | 0,50 |
| D | (S=C_1+C_2) | classificar igualdade | 0 | 1 |
| E | bit invertido com prob. p | classificar C | p | (1-2p), para (ple0,5) |

Os valores são deduções analíticas sob as distribuições e tarefas declaradas, não resultados de simulação ou dados reais.

## 9. O que estes casos testam na arquitetura

1. **Invariância sob transformação reversível:** o sistema não deve registrar perda de conhecimento quando a transformação é conhecida e invertível.
2. **Perda dependente da tarefa:** uma agregação pode prejudicar uma pergunta e preservar outra.
3. **Calibração:** a medida de preservação deve corresponder aos riscos esperados.
4. **Limite de informação:** não é possível recuperar sempre uma variável que a agregação tornou ambígua sem informação adicional.
5. **Separação entre fenômeno e medição:** ruído no indicador reduz desempenho sem provar que o estado-alvo mudou.

## 10. Plano de reprodução computacional

Implementar cada caso com gerador explícito e semente fixa. Para cada cenário:
- enumerar todos os estados possíveis quando o espaço for finito;
- calcular o risco teórico pela distribuição exata;
- executar simulação Monte Carlo com vários tamanhos amostrais;
- comparar o risco empírico ao oráculo;
- calcular intervalo de incerteza;
- testar se a implementação respeita a decisão ótima;
- registrar frequência de erro, calibração e casos indeterminados.

No caso C, a enumeração exata das quatro combinações é o teste unitário obrigatório. No caso E, variar p em uma grade pré-definida e conferir a curva teórica (R=p).

Nenhuma taxa simulada deve ser inventada ou preenchida antecipadamente. A simulação só será considerada executada quando houver código, sementes, ambiente, saída e verificação registrados.

## 11. Limites

- A variável binária é um caso didático e não representa toda a complexidade de características reais.
- Risco de classificação não mede toda a informação contida nos dados.
- O índice K depende do risco-base e da função de perda.
- Comparar K entre tarefas diferentes não é automaticamente válido.
- Os exemplos não demonstram que as Fórmulas 113–122 foram validadas.
- Nenhuma conclusão ontológica sobre identidade decorre apenas desses riscos.

## 12. Estado e próxima etapa

**Concluído neste caderno:** cinco oráculos analíticos, incluindo o caso decisivo em que a mesma agregação preserva uma tarefa e prejudica outra.

**Pendente:** implementar e executar os testes reproduzíveis; avaliar estimadores finitos; quantificar incerteza; ampliar para estados multiclasse, variáveis contínuas, dependência e escalas espaciais/temporais.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. Nenhuma simulação computacional foi executada neste caderno.
