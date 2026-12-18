# Caderno Técnico Experimental 004 — Diagnósticos de estacionariedade e quebra estrutural

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Conjunto:** Statsmodels macrodata, Estados Unidos, 1959Q1–2009Q3  
**Natureza:** diagnósticos econométricos complementares ao Caderno 003  
**Status:** testes exploratórios; conclusões sobre integração permanecem condicionadas à especificação e à amostra.

## 1. Objetivo

O Caderno 003 encontrou aumento da correlação entre desemprego e inflação conforme as séries eram suavizadas em escalas temporais maiores. Antes de interpretar esse resultado, é necessário avaliar se as séries apresentam tendências, raízes unitárias, quebras estruturais e dependência temporal.

Este caderno não foi criado para “confirmar” uma interpretação anterior. Ele procura identificar condições em que a associação descritiva poderia ser espúria ou instável.

## 2. Dados e variáveis

- 203 observações trimestrais, 1959Q1–2009Q3.
- Desemprego: `unemp`.
- Inflação: `infl`, anualizada pela documentação do Statsmodels a partir da variação logarítmica do CPI.
- Fonte: conjunto `macrodata` do Statsmodels, com dados provenientes principalmente do FRED e taxa de desemprego do BLS.

Documentação e proveniência: https://www.statsmodels.org/stable/datasets/generated/macrodata.html

## 3. Métodos usados e hipóteses

### 3.1 ADF — Augmented Dickey–Fuller

O teste ADF tem como hipótese nula a existência de raiz unitária; a alternativa é ausência de raiz unitária. Inclui defasagens para lidar com autocorrelação serial. A especificação `c` inclui constante; `ct` inclui constante e tendência linear. A escolha da parte determinística altera o teste e deve ter justificativa substantiva.

Documentação Statsmodels 0.14.6:
https://www.statsmodels.org/v0.14.6/generated/statsmodels.tsa.stattools.adfuller.html

### 3.2 KPSS — Kwiatkowski–Phillips–Schmidt–Shin

O KPSS trabalha com hipótese nula diferente:
- `c`: estacionariedade em torno de uma constante;
- `ct`: estacionariedade em torno de uma tendência.

Portanto, ADF e KPSS podem ser usados como diagnósticos complementares, pois suas hipóteses nulas são opostas em termos gerais. Contudo, não são “votos” perfeitamente independentes nem provas conclusivas.

A implementação do Statsmodels interpola p-valores em uma tabela e retorna o limite 0,01 ou 0,1 quando a estatística cai fora do intervalo tabulado. Assim, p=0,10 pode significar valor real superior a 0,10; p=0,01 pode significar valor real inferior a 0,01.

Documentação Statsmodels 0.14.6:
https://www.statsmodels.org/v0.14.6/generated/statsmodels.tsa.stattools.kpss.html

### 3.3 Zivot–Andrews

O teste Zivot–Andrews avalia raiz unitária em processo que pode conter uma única quebra estrutural endógena. A hipótese nula é raiz unitária com uma quebra estrutural; a alternativa é estacionariedade em torno de um processo com quebra, conforme a especificação.

O modelo `ct` inclui constante e tendência; `c` inclui constante. A rotina retorna um índice estimado da quebra (`bpidx`), mas esse índice não deve ser interpretado como prova histórica de uma causa ou evento.

Documentação Statsmodels 0.14.6:
https://www.statsmodels.org/v0.14.6/generated/statsmodels.tsa.stattools.zivot_andrews.html

## 4. Resultados nos níveis originais

### 4.1 Desemprego (`unemp`)

| Teste | Especificação | Estatística | p-valor retornado | Defasagens |
|---|---|---:|---:|---:|
| ADF | constante (`c`) | −2,53646 | 0,10685 | 9 |
| ADF | constante + tendência (`ct`) | −2,55336 | 0,30182 | 9 |
| KPSS | estacionário em torno de constante (`c`) | 0,23199 | 0,10* | 9 |
| KPSS | estacionário em torno de tendência (`ct`) | 0,22906 | 0,01* | 9 |
| Zivot–Andrews | constante + tendência (`ct`) | −3,68696 | 0,70691 | 9 |
| Zivot–Andrews | constante (`c`) | −3,74505 | 0,51653 | 9 |

* Valores de fronteira da tabela do KPSS:
- no caso `c`, a estatística 0,23199 fica abaixo do menor valor crítico tabulado (0,347 em 10%); o p-valor real está acima do limite retornado de 0,10;
- no caso `ct`, a estatística 0,22906 ultrapassa o valor crítico de 1% (0,216); o p-valor real está abaixo do limite retornado de 0,01.

**Leitura:** o ADF não rejeita raiz unitária nas duas especificações. O KPSS não rejeita estacionariedade em torno de constante, mas rejeita fortemente a hipótese de estacionariedade em torno de tendência. Zivot–Andrews não rejeita sua hipótese nula de raiz unitária com uma quebra, sob as duas especificações avaliadas.

O conjunto de resultados não sustenta uma conclusão simples e independente da especificação.

### 4.2 Inflação (`infl`)

| Teste | Especificação | Estatística | p-valor retornado | Defasagens |
|---|---|---:|---:|---:|
| ADF | constante (`c`) | −3,05451 | 0,03011 | 2 |
| ADF | constante + tendência (`ct`) | −3,14858 | 0,09514 | 2 |
| KPSS | estacionário em torno de constante (`c`) | 0,38467 | 0,08376 | 9 |
| KPSS | estacionário em torno de tendência (`ct`) | 0,28730 | 0,01* | 9 |
| Zivot–Andrews | constante + tendência (`ct`) | −6,29100 | 0,00139 | 2 |
| Zivot–Andrews | constante (`c`) | −4,15913 | 0,26014 | 2 |

* Para KPSS `ct`, a estatística 0,28730 supera o valor crítico de 1% (0,216); o p-valor real está abaixo de 0,01.

**Leitura:** no ADF com constante, rejeita-se raiz unitária a 5%; com constante e tendência, não se rejeita a 5% (o p-valor é próximo de 0,10). O KPSS não rejeita estacionariedade em torno de constante a 5%, mas rejeita estacionariedade em torno de tendência. O Zivot–Andrews com tendência rejeita a hipótese nula de raiz unitária com uma quebra; com apenas constante, não rejeita.

A sensibilidade à especificação é material. O resultado do Zivot–Andrews `ct` sugere examinar uma possível quebra, mas não demonstra que o processo seja estacionário em qualquer período, regime ou especificação.

## 5. Resultados nas primeiras diferenças

Foram calculadas primeiras diferenças simples:
\[
\Delta x_t=x_t-x_{t-1}.
\]

| Série diferenciada | ADF com constante: estatística | p-valor ADF | KPSS com constante: estatística | p-valor KPSS retornado |
|---|---:|---:|---:|---:|
| \(\Delta unemp\) | −4,16847 | 0,0007447 | 0,09661 | 0,10* |
| \(\Delta infl\) | −17,15566 | 6,90×10⁻³⁰ | 0,03196 | 0,10* |

* Em ambos os casos, a estatística KPSS fica abaixo do menor valor crítico tabulado (0,347); o p-valor real é superior a 0,10.

**Leitura:** os testes nas primeiras diferenças são compatíveis com estacionariedade em torno de constante para ambas as variações, dentro desses procedimentos. Isso é consistente com séries cujas diferenças são estacionárias, mas não basta para declarar que ambas são definitivamente I(1), pois os testes nos níveis são sensíveis à especificação e há evidência de possível quebra para a inflação.

## 6. Quebras estruturais estimadas

O teste Zivot–Andrews com constante e tendência retornou:
- desemprego: índice de quebra 59;
- inflação: índice de quebra 89.

O índice é a posição da observação no vetor, de 0 a 202. Nesta etapa, os índices são registrados sem converter em datas nem atribuir causas históricas. A correspondência temporal, a robustez da quebra e sua interpretação exigiriam uma verificação adicional do desenho e dos eventos históricos.

**Limite:** o teste acomoda uma única quebra. Uma série macroeconômica longa pode ter múltiplas mudanças de regime, mudanças de definição, choques e alterações de política. Uma única quebra estatística não representa necessariamente uma mudança econômica única.

## 7. Dependência temporal

No Caderno 003, as autocorrelações de primeira ordem das séries em nível foram:
- desemprego: 0,971975;
- inflação: 0,644862.

Esses valores indicam dependência temporal relevante, especialmente no desemprego. Por isso, não se deve tratar 203 trimestres como 203 observações independentes para inferência simples. Essa dependência também ajuda a explicar por que médias móveis, suavização e agregação em blocos podem mudar os coeficientes de correlação.

## 8. Consequências para a leitura multiescalar

Os diagnósticos reforçam quatro cuidados:

1. **Suavização não é evidência independente:** filtrar séries persistentes pode destacar componentes de baixa frequência e elevar uma correlação sem demonstrar uma relação estrutural ou causal.
2. **A unidade temporal importa:** quatro trimestres, dezesseis trimestres e blocos não sobrepostos definem operações distintas; os resultados não devem ser misturados.
3. **A classificação P/A/U/NA não deve ser forçada:** neste domínio, não há ainda critério econômico pré-registrado e justificado para declarar presença ou ausência da relação em cada escala.
4. **A comparação precisa incluir métodos de referência:** antes de atribuir contribuição à Linha/Curva, é preciso comparar com abordagens econométricas adequadas a tendência, quebra estrutural, autocorrelação e possíveis relações de longo prazo.

## 9. Por que a cointegração não foi declarada

O teste Engle–Granger implementado em Statsmodels pressupõe que as variáveis envolvidas sejam integradas de ordem 1, I(1), e testa a hipótese nula de ausência de cointegração. A classificação I(1) não está suficientemente estabelecida de forma robusta para ambas as séries nesta etapa, devido às diferenças entre ADF, KPSS e Zivot–Andrews.

Por isso, não se reporta um teste de cointegração como resultado principal. Rodá-lo sem qualificar os pressupostos poderia gerar uma conclusão excessiva. A cointegração poderá ser investigada depois de uma análise de integração, quebras e especificações determinísticas mais completa.

Documentação do Engle–Granger no Statsmodels:
https://www.statsmodels.org/stable/generated/statsmodels.tsa.stattools.coint.html

## 10. Parâmetros computacionais

- Statsmodels: 0.14.6.
- ADF: seleção automática de defasagens por AIC.
- KPSS: `nlags="auto"`.
- Zivot–Andrews: seleção automática de defasagens por AIC; especificações `c` e `ct`.
- Diferenciação: primeira diferença simples.
- Os valores são saídas numéricas da execução local. P-valores do KPSS foram interpretados respeitando o limite da tabela descrito na documentação.

## 11. Síntese provisória

**Achado:** a interpretação do conjunto macroeconômico depende da especificação de tendência, do tratamento de quebras e da hipótese estatística adotada. O desemprego não apresentou rejeição consistente de raiz unitária nos testes de nível examinados; a inflação apresentou resultados mais mistos, incluindo evidência de quebra única no Zivot–Andrews com tendência.

**Implicação:** a alta correlação em escalas temporais maiores do Caderno 003 não pode ser considerada, isoladamente, sinal de relação econômica estável. Pode refletir tendências, persistência, quebras ou componentes de baixa frequência.

**Não demonstrado:** causalidade; cointegração; integração de ordem 1 definitiva; estabilidade estrutural; previsão fora da amostra; superioridade das Fórmulas 119–122.

A pesquisa continua sem alterar fórmulas anteriores. A próxima etapa é comparar modelos econométricos de referência, avaliar subperíodos e quebras múltiplas, e testar se o perfil multiescalar acrescenta informação além das análises convencionais.
