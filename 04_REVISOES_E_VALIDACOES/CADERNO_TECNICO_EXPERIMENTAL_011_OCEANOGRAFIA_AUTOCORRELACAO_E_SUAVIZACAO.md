# Caderno Técnico Experimental 011 — Persistência temporal e autocorrelação induzida pela suavização em dados oceanográficos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Área:** climatologia e oceanografia  
**Natureza:** análise descritiva de dados históricos públicos e controle sintético  
**Status:** exploração empírica e metodológica; não é validação universal das fórmulas.

## 1. Pergunta

Quando uma série oceanográfica é suavizada em escalas temporais cada vez maiores, o aumento da autocorrelação representa uma propriedade do oceano ou pode ser produzido matematicamente pelo próprio filtro?

Esta pergunta é importante para a Linha/Curva da Infinitude porque uma relação ou característica pode parecer mais persistente em escalas mais amplas, mesmo que a transformação aplicada crie dependência entre observações vizinhas.

O estudo separa:
- persistência já presente na série observada;
- autocorrelação adicional induzida pela suavização;
- comportamento de referência obtido ao aplicar exatamente o mesmo filtro a ruído branco;
- comportamento de um processo sintético AR(1) com persistência semelhante à observada no primeiro atraso.

## 2. Fonte e descrição dos dados

Foi utilizada a série histórica `elnino` distribuída pelo Statsmodels:

- região: Pacífico equatorial oriental entre 0°–10°S e 90°–80°W;
- variável: temperatura média mensal da superfície do mar, em graus Celsius;
- período: janeiro de 1950 a dezembro de 2010;
- estrutura original: 61 linhas anuais × 12 meses;
- série temporal reconstruída: 732 observações mensais;
- origem indicada pelo Statsmodels: NOAA / National Weather Service, produto ERSST.V3B, região Niño 1+2.

A documentação do Statsmodels descreve a origem NOAA e o domínio espacial da série:
https://www.statsmodels.org/dev/datasets/generated/elnino.html

**Nota sobre anomalias:** os dados distribuídos neste conjunto são temperaturas médias mensais. Para retirar o ciclo sazonal médio, foi subtraída de cada observação a média histórica do respectivo mês do calendário, calculada dentro da própria amostra 1950–2010. O resultado é chamado aqui de **desvio sazonal relativo à climatologia da amostra**, não de índice oficial NOAA de anomalia nem de ONI.

A NOAA mantém conjuntos separados de índices oceânicos, com regiões, períodos de referência e fontes de dados especificadas. Diferentes índices ENSO não são intercambiáveis:
https://psl.noaa.gov/data/timeseries/month/
https://www.psl.noaa.gov/enso/data.html

## 3. Preparação dos dados

A série (T_t) contém 732 temperaturas mensais. Para cada mês do calendário (m), foi calculada uma climatologia interna:

[
overline T_m=rac{1}{N_m}sum_{tin I_m}T_t.
]

O desvio sazonal relativo foi:

[
x_t=T_t-overline T_{m(t)}.
]

- (T_t): temperatura média da superfície do mar no mês t, em °C;
- (overline T_m): média histórica de todas as observações do mês do calendário m;
- (N_m): quantidade de observações disponíveis para o mês do calendário m;
- (I_m): conjunto de posições temporais correspondentes ao mês m;
- (x_t): desvio sazonal relativo da temperatura no mês t;
- (m(t)): mês do calendário correspondente à posição t;
- (t): índice temporal mensal;
- (sum): soma das observações;
- (1/N_m): fator de média;
- (T_t-overline T_{m(t)}): diferença entre observação e média sazonal;
- (=): igualdade.

Estatísticas do conjunto preparado:
- número de observações: 732;
- média dos desvios sazonais: aproximadamente 0 °C;
- desvio-padrão: aproximadamente 1,08075 °C;
- autocorrelação de primeira ordem: aproximadamente 0,91510.

O desvio-padrão é calculado sobre a amostra preparada; não é uma estimativa de incerteza instrumental.

## 4. Método — suavização temporal

Foi aplicado filtro gaussiano com desvio-padrão (\sigma), medido em meses:

[
x^{(\sigma)}=G_{\sigma}*x.
]

A autocorrelação empírica no atraso k foi calculada por:

[
r_{\sigma}(k)=
operatorname{Corr}left(
x^{(\sigma)}_t,
x^{(\sigma)}_{t-k}
ight).
]

- (x^{(\sigma)}): série após suavização gaussiana;
- (G_{\sigma}): filtro gaussiano de escala temporal (\sigma);
- (\sigma): desvio-padrão do filtro, em meses;
- ( * ): convolução;
- (k): atraso temporal em meses;
- (r_{\sigma}(k)): correlação entre a série suavizada e sua versão deslocada em k meses;
- (operatorname{Corr}): coeficiente de correlação de Pearson;
- (t): índice mensal, mantendo apenas pares válidos após o deslocamento.

O processamento usou extensão refletida nas extremidades (`mode="reflect"`). O filtro gaussiano é uma transformação matemática de suavização; não é uma observação adicional do oceano.

Documentação técnica do filtro:
https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.gaussian_filter1d.html

## 5. Autocorrelação observada por escala

| Suavização (\sigma) | Atraso 1 mês | 3 meses | 6 meses | 12 meses | 24 meses | 36 meses |
|---:|---:|---:|---:|---:|---:|---:|
| 0 meses | 0,915102 | 0,688523 | 0,398614 | −0,041229 | −0,170847 | −0,092393 |
| 1 mês | 0,966945 | 0,772285 | 0,443830 | −0,036802 | −0,185386 | −0,087399 |
| 3 meses | 0,986921 | 0,887374 | 0,611602 | 0,047240 | −0,229261 | −0,083090 |
| 6 meses | 0,993323 | 0,940801 | 0,776940 | 0,301041 | −0,245207 | −0,091761 |
| 12 meses | 0,997539 | 0,977958 | 0,913866 | 0,689772 | 0,189992 | 0,057628 |
| 18 meses | 0,999197 | 0,992791 | 0,971532 | 0,892588 | 0,663357 | 0,486153 |

A autocorrelação de primeira ordem cresce de 0,915102 para 0,999197 conforme o filtro se torna mais largo. Isso não pode ser interpretado automaticamente como aumento de memória física do sistema oceanográfico, pois observações suavizadas compartilham grande parte dos mesmos dados originais.

## 6. Controle nulo: ruído branco submetido ao mesmo filtro

Foi gerado ruído branco gaussiano independente, com 732 observações por série, e o mesmo filtro gaussiano foi aplicado em cada escala.

Foram realizadas 3.000 repetições Monte Carlo para cada escala. Em cada repetição, calculou-se a autocorrelação de primeira ordem da série filtrada.

| (\sigma) | Média ACF(1) do ruído branco filtrado | Percentil 2,5% | Percentil 97,5% | ACF(1) observada no Pacífico |
|---:|---:|---:|---:|---:|
| 0 | −0,000260 | −0,071203 | 0,072976 | 0,915102 |
| 1 | 0,776824 | 0,745012 | 0,806281 | 0,966945 |
| 3 | 0,972095 | 0,964834 | 0,978507 | 0,986921 |
| 6 | 0,992795 | 0,990085 | 0,995048 | 0,993323 |
| 12 | 0,998138 | 0,997147 | 0,998903 | 0,997539 |
| 18 | 0,999145 | 0,998595 | 0,999567 | 0,999197 |

### Resultado decisivo

Mesmo o ruído branco — que por construção não possui autocorrelação populacional nos valores originais — apresentou autocorrelação próxima de 1 após suavização com (\sigma) grande.

A partir de (\sigma=6) meses, a autocorrelação observada na série oceanográfica ficou dentro do intervalo central de 95% produzido pelo controle de ruído branco suavizado. Isso não demonstra que a série oceânica seja ruído branco; demonstra que, para essa estatística e essas escalas, o valor próximo de 1 deixa de discriminar bem o fenômeno observado do efeito do filtro.

Portanto, autocorrelação alta após suavização não é evidência suficiente de persistência intrínseca do sistema.

## 7. Controle AR(1): série com persistência semelhante à observada

Como segundo controle, foi gerado um processo AR(1) gaussiano estacionário com parâmetro (\phi=0{,}915102), igual à autocorrelação de primeira ordem observada na série sazonalmente ajustada.

A forma do processo é:

[
z_t=\phi z_{t-1}+\epsilon_t,
]

com inovação escolhida para manter variância marginal unitária.

| (\sigma) | ACF(1) observada | Média ACF(1) no AR(1) filtrado | Intervalo central 95% do AR(1) |
|---:|---:|---:|---:|
| 0 | 0,915102 | 0,910395 | [0,877829; 0,937445] |
| 1 | 0,966945 | 0,975041 | [0,965042; 0,982752] |
| 3 | 0,986921 | 0,992478 | [0,989039; 0,995027] |
| 6 | 0,993323 | 0,996737 | [0,995117; 0,997976] |
| 12 | 0,997539 | 0,998737 | [0,998014; 0,999301] |
| 18 | 0,999197 | 0,999319 | [0,998856; 0,999667] |

O controle AR(1) é uma referência paramétrica simplificada. Ele não representa um modelo climático completo, não inclui mudanças de regime, não linearidade, sazonalidade residual ou memória de longo alcance. O parâmetro foi ajustado pela ACF(1) da amostra e, portanto, não constitui validação independente.

## 8. Interpretação científica e limites

O conjunto apresenta persistência temporal elevada antes de qualquer suavização, conforme sua ACF(1) de aproximadamente 0,915. Essa é uma característica observada da série preparada. Contudo:

1. a suavização aumenta ainda mais a correlação entre observações vizinhas;
2. o mesmo efeito aparece em ruído branco submetido ao mesmo filtro;
3. a autocorrelação próxima de 1 nas escalas grandes perde capacidade de distinguir persistência original de dependência induzida pelo filtro;
4. a escolha da escala de suavização modifica também a correlação em atrasos maiores;
5. a série foi obtida de uma região específica do Pacífico, não representa todo o oceano nem todas as dimensões do ENSO;
6. a climatologia foi calculada na própria amostra histórica, não é o período de referência oficial 1981–2010 usado em alguns índices NOAA.

O resultado não demonstra mudança física no clima, causalidade, periodicidade única ou previsão de eventos El Niño/La Niña.

## 9. Relação com a Linha/Curva da Infinitude

Este estudo é uma extensão metodológica, não uma aplicação direta de P–A–U às Fórmulas 119–121.

- A **escala de suavização (\sigma)** é um parâmetro temporal do filtro, não uma escala espacial do oceano.
- O **atraso k** é distância temporal entre observações, não distância entre níveis físicos.
- A **autocorrelação** mede associação da série consigo mesma em momentos diferentes; não é a mesma coisa que a relação entre duas características r e s usada nas Fórmulas 119–120.
- O aumento da ACF com suavização não deve ser registrado como reaparecimento de relação P–A–P.
- A classificação P/A/U/NA não foi aplicada porque ainda não há limiares específicos e justificados para declarar presença ou ausência da persistência em cada escala.

### Contribuição metodológica candidata

Todo estudo multiescalar deve incluir um **controle de transformação**: aplicar o mesmo filtro ou transformação a dados nulos ou controles conhecidos e avaliar quanto do padrão observado pode ser produzido pelo procedimento, mesmo sem a estrutura que se deseja detectar.

Essa recomendação é candidata a um requisito do protocolo científico da GENIALIDADE. Não é ainda uma nova fórmula numerada.

## 10. Consequências para os próximos experimentos

1. Antes de classificar uma relação, estimar quanto da dependência pode ser induzida pelo método de suavização.
2. Não comparar ACFs de escalas diferentes como se tivessem a mesma distribuição de referência.
3. Usar controles nulos que preservem o comprimento, a sazonalidade e, quando necessário, a dependência básica da série.
4. Separar a escala do filtro, o atraso temporal, a escala espacial e o domínio físico.
5. Em aplicações do tipo Fórmula 119–120, testar primeiro se a mesma transformação cria P/A/P ou padrões de reaparecimento em dados sem a relação-alvo.
6. Reportar o comportamento antes e depois da transformação, não somente a saída suavizada.

## 11. Reprodutibilidade

- Dataset: `statsmodels.datasets.elnino`.
- Versão local do Statsmodels: 0.14.6.
- Observações: 732 meses, 1950-01 a 2010-12.
- Região documentada: 0°–10°S, 90°–80°W.
- Fonte documentada: NOAA/National Weather Service, ERSST.V3B, Niño 1+2.
- Variável: temperatura média mensal da superfície do mar, °C.
- Transformação sazonal: subtrair média histórica de cada mês do calendário no período integral da amostra.
- Filtro: `scipy.ndimage.gaussian_filter1d`, `mode="reflect"`.
- Escalas do filtro: 0, 1, 3, 6, 12 e 18 meses.
- Controles: 3.000 repetições de ruído branco e 3.000 repetições de processo AR(1) por escala.
- Gerador pseudoaleatório: `numpy.random.default_rng(20261218)`.
- Não foi utilizado dado futuro ou previsão; a análise é histórica.

## 12. Estado do caderno

**Obtido:**
- primeira análise oceanográfica pública fora do conjunto macroeconômico;
- separação da sazonalidade média mensal;
- medida de autocorrelação em várias escalas de suavização e atrasos;
- controle de ruído branco demonstrando autocorrelação induzida pela suavização;
- controle AR(1) como referência de persistência;
- distinção explícita entre escalas de filtro, atrasos temporais e escalas físicas.

**Não obtido:**
- validação de um mecanismo climático;
- previsão de ENSO;
- demonstração de relação causal;
- validação geral das Fórmulas 119–122;
- superioridade da arquitetura GENIALIDADE sobre métodos estabelecidos.

Este caderno adiciona uma aplicação interdisciplinar e uma exigência de controle metodológico sem alterar a sequência cumulativa das fórmulas.
