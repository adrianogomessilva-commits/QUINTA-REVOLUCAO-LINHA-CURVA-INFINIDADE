# Caderno Técnico Experimental 024 — Benchmark sintético e oráculo analítico para identificabilidade

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação matemática de benchmark e resultados analíticos; nenhuma simulação computacional foi executada.

## 1. Finalidade

Os Cadernos 021–023 separaram identidade, manifestação, indicador, identificabilidade e equivalência observacional. Este caderno converte essas distinções em um benchmark sintético com resultados esperados conhecidos antes da execução.

O objetivo é impedir que o procedimento seja avaliado por exemplos nos quais a resposta correta não esteja definida. Cada cenário deve possuir um oráculo analítico: a classificação que decorre matematicamente do processo gerador e das informações efetivamente observadas.

## 2. Distinção indispensável: reparametrização versus hipótese física concorrente

Considere:

[
mathcal M_A: Z=2I+arepsilon,qquad I'=2I
]

[
mathcal M_B: Z=I'+arepsilon.
]

Substituindo (I'=2I), as duas expressões produzem exatamente o mesmo Z. Se I e I' são apenas coordenadas diferentes da mesma variável latente, isso é uma **reparametrização**, não duas identidades físicas concorrentes. Não há motivo para um detector declarar uma delas verdadeira e a outra falsa.

Para transformar a comparação em duas hipóteses empíricas concorrentes, é necessário declarar uma semântica e uma unidade de referência que não possam ser alteradas livremente. Por exemplo, uma âncora C calibrada em unidade externa fixa pode testar se a grandeza física corresponde a I ou a I' na mesma unidade. Se a calibração da âncora também for transformada junto com a coordenada, a equivalência permanece.

**Regra:** o benchmark deve separar equivalência de representação de divergência entre previsões físicas. Confundir as duas gera falsos positivos conceituais.

## 3. Cenário S1 — Equivalência exata por reparametrização

Defina I como qualquer variável aleatória com distribuição (F_I), e ruído (arepsilon) com distribuição (F_arepsilon). Seja:

[
Z_A=2I+arepsilon,qquad I'=2I,qquad Z_B=I'+arepsilon.
]

Então, ponto a ponto:

[
Z_A=Z_B.
]

Logo, as distribuições observáveis são iguais para todo protocolo que observe somente Z e não imponha uma unidade latente externa.

### Oráculo esperado

- Resultado: equivalência observacional exata.
- Decisão correta: não identificável entre as duas parametrizações usando apenas Z.
- Erro do procedimento: escolher uma parametrização como identidade verdadeira sem âncora ou convenção explicitada.

### Glossário

- (I): variável latente na parametrização A.
- (I'): variável latente transformada.
- (Z_A,Z_B): observações previstas pelos modelos A e B.
- (arepsilon): termo de ruído, com mesma realização nos dois lados nesta demonstração.
- (F_I): distribuição de I.
- (F_arepsilon): distribuição do ruído.
- (2): fator de escala ilustrativo.
- (=): igualdade.
- (A,B): identificadores dos modelos.
- (F): notação de distribuição de probabilidade.

A igualdade ponto a ponto implica igualdade de distribuição, independentemente da forma específica de (F_I) e (F_arepsilon), desde que a mesma transformação e o mesmo ruído sejam usados.

## 4. Cenário S2 — Âncora externa com unidade fixa

Agora defina uma medida auxiliar C, calibrada em uma unidade externa e previamente fixada.

Duas hipóteses semânticas são comparadas:

[
H_A: C=I+eta
]

[
H_B: C=I'+eta
]

com (I'=2I), e ruído (eta) com a mesma distribuição nos dois modelos.

Se (I) não é degenerada em zero, as previsões condicionais para C em geral diferem. Se, por exemplo, I é constante igual a 3 e (eta=0), então H_A prevê C=3 e H_B prevê C=6.

### Oráculo esperado

- A âncora distingue as hipóteses semânticas se a unidade e a calibração forem realmente fixas e independentes.
- Se C também for redefinida sob a transformação de coordenadas, as previsões voltam a coincidir.
- A âncora não pode ser considerada independente apenas por receber outro nome.

### Glossário

- (C): medida-âncora.
- (H_A,H_B): hipóteses sobre a interpretação física da variável latente.
- (I,I'): variáveis latentes das duas representações.
- (eta): erro da âncora.
- (3,6): resultados do exemplo determinístico com I=3.
- (=, +): igualdade e adição.

## 5. Cenário S3 — Âncora ruidosa e perda de potência

Considere:

[
C_A=I+eta_A,qquad C_B=I'+eta_B
]

com ruídos de média zero e variância (sigma_eta^2), independentes da variável latente. Para uma instância fixa I=3 e I'=6, as médias previstas são 3 e 6, mas a incerteza das medidas aumenta com (sigma_eta^2).

### Oráculo esperado

- Com ruído nulo e unidade fixa, as previsões diferem exatamente.
- Com ruído crescente, a separação padronizada diminui.
- Com amostra finita, a decisão pode tornar-se U por insuficiência de precisão.
- Não se deve interpretar ausência de diferença estatisticamente detectada como equivalência sem margem de equivalência e potência adequadas.

A execução deverá variar o tamanho amostral e a variância do ruído e registrar a frequência de identificação correta, falso positivo e U. Nenhuma taxa é antecipada neste caderno.

## 6. Cenário S4 — Indicadores múltiplos com erros independentes

Para uma identidade latente comum I, definir:

[
Z_1=a_1I+arepsilon_1,qquad
Z_2=a_2I+arepsilon_2.
]

Se os erros forem independentes condicionalmente a I e os coeficientes e unidades forem conhecidos ou identificáveis, o segundo indicador pode acrescentar informação.

### Oráculo esperado

- Mais de um indicador pode melhorar a identificação, sob hipóteses justificadas.
- Não garante identificação se os parâmetros de escala forem livres ou se faltar uma âncora.
- O benchmark deve comparar um indicador e dois indicadores mantendo constante o número total de observações, quando possível.

## 7. Cenário S5 — Indicadores com erros correlacionados

Usar o mesmo modelo, mas permitir:

[
operatorname{Cov}(arepsilon_1,arepsilon_2)
e0.
]

### Oráculo esperado

- Tratar os indicadores como independentes quando seus erros são correlacionados pode superestimar a informação disponível.
- A correlação residual deve ser estimada ou submetida a análise de sensibilidade.
- Dois instrumentos com fonte de erro compartilhada não equivalem automaticamente a duas confirmações independentes.

## 8. Cenário S6 — Intervenção discriminante

Defina duas hipóteses que preveem respostas diferentes a uma intervenção (U):

[
H_A: mathbb E[Zmid do(U=u_1)]
e
mathbb E[Zmid do(U=u_0)]
]

[
H_B: mathbb E[Zmid do(U=u_1)]=
mathbb E[Zmid do(U=u_0)].
]

### Oráculo esperado

O desenho pode distinguir as hipóteses se a intervenção for bem definida, aplicada de modo apropriado, e os pressupostos de identificação causal forem sustentados. Em dados observacionais sem desenho ou pressupostos adicionais, a notação (do(cdot)) não pode ser substituída por simples condicionamento.

## 9. Cenário S7 — Equivalência aproximada

Defina uma distância entre distribuições observáveis, escolhida antes da análise:

[
d(P_A,P_B)ledelta.
]

- (P_A,P_B): distribuições observáveis dos modelos A e B.
- (d): métrica de distância entre distribuições, especificada para o domínio.
- (delta): margem máxima considerada praticamente equivalente.

A escolha de d e δ depende da aplicação. Distância de médias não substitui distância entre distribuições quando variância, caudas ou dependência são relevantes.

### Oráculo esperado

O resultado deve ser classificado segundo a margem pré-especificada e a incerteza da estimativa, não apenas por um teste de diferença que falhou em rejeitar igualdade.

## 10. Cenário S8 — Mudança de unidade ou resolução

Gerar a mesma grandeza física em duas escalas de observação, alterando unidade, agregação ou resolução de maneira conhecida.

### Oráculo esperado

- Conversão de unidade conhecida deve recuperar a correspondência prevista.
- Agregação com perda de informação pode tornar certas propriedades não identificáveis.
- Mudança de resolução pode apagar padrões menores que o limite de detecção.
- O método deve distinguir “não observado na resolução atual” de “ausente”.

## 11. Cenário S9 — Mudança latente não capturada pelo indicador

Construir um estado latente que muda, mas manter um indicador que não responde à dimensão alterada.

### Oráculo esperado

- O indicador isolado não deve declarar continuidade da identidade.
- A decisão correta é não identificável ou U, conforme o desenho e a regra operacional.
- Um indicador adicional sensível à dimensão alterada pode revelar a mudança.
- O caso testa diretamente o risco de confundir estabilidade do indicador com estabilidade do fenômeno.

## 12. Métricas e protocolo de execução

Para cada cenário, pré-registrar:
- número de repetições;
- tamanho amostral;
- distribuição e parâmetros dos geradores;
- sementes;
- unidades e escalas;
- ruídos e dependências;
- margem de equivalência;
- nível de erro;
- regra para classificar P/A/U/NA;
- critérios de exclusão e dados ausentes.

Relatar separadamente:
1. identificação correta;
2. falsa identificação;
3. falsa declaração de continuidade;
4. falsa declaração de mudança;
5. taxa de U;
6. cobertura dos intervalos;
7. calibração;
8. potência;
9. desempenho fora da amostra.

Não condensar os resultados em nota única sem justificar a função de perda e os custos dos erros.

## 13. Relação com a Linha/Curva da Infinitude

O benchmark oferece uma forma de verificar se os perfis multiescalares das Fórmulas 119–122 estão descrevendo propriedades dos dados ou confundindo mudanças de escala, indicador e identidade. Ele também cria um limite explícito: se o desenho não distingue duas hipóteses, o sistema deve preservar a indeterminação em vez de fabricar uma conclusão.

O benchmark não substitui as fórmulas nem declara sua validação. É um instrumento de teste da consistência das interpretações.

## 14. Estado e continuidade

- S1 possui igualdade algébrica exata demonstrada.
- S2 possui previsões distintas sob a condição explícita de âncora externa fixa; a independência e calibração precisam ser justificadas no experimento.
- S3–S9 estão especificados qualitativamente e precisam de geradores e parâmetros completamente definidos antes da execução.
- Nenhuma simulação foi executada.
- Nenhuma taxa, intervalo de confiança ou desempenho empírico foi calculado.
- Nenhuma fórmula numerada foi criada, alterada ou renumerada.

Próxima etapa: revisão cruzada do benchmark, implementação versionada dos geradores e testes unitários em ambiente executável apropriado. Preservar dados sintéticos, sementes, código, resultados e versões em arquivos separados para permitir reprodução integral.
