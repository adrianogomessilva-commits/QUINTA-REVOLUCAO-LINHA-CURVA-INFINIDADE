# Caderno Técnico Experimental 001 — Associação multiescalar e mudança de direção

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** caderno de trabalho acumulativo; teste sintético controlado  
**Status:** teste lógico-computacional reproduzível; **não** é validação empírica de fenômeno natural, prova de ineditismo ou relatório final.

> **“DO SIMPLES AO MÁGICO. DO MÁGICO À PRÓPRIA GENIALIDADE.”**

---

## 1. Pergunta deste experimento

Uma relação entre duas características pode apresentar uma direção em uma escala, inverter essa direção em uma escala intermediária e voltar à direção inicial em uma escala maior?

E, principalmente: esse padrão deve ser interpretado como desaparecimento e reaparecimento da relação, ou como mudança de direção de uma relação que permaneceu presente?

O teste foi elaborado para separar essas duas interpretações. Ele serve para examinar a operacionalização das Fórmulas 119 e 120 e levantar cuidados para as Fórmulas 121 e 122.

## 2. Relação com a ciência estabelecida

A teoria de *scale-space* representa sinais em uma família de escalas obtidas por suavização progressiva. A literatura de Tony Lindeberg descreve como detalhes finos são progressivamente suprimidos e como estruturas podem mudar de aparência conforme a escala. A suavização gaussiana é uma implementação clássica dessa família de representações.

**Semelhança com a Linha/Curva da Infinitude:** observar características e relações em escalas ordenadas, registrando o que permanece detectável e como muda.

**Diferença que estamos testando:** acrescentar um perfil documental explícito P/A/U/NA para uma relação definida, identificar padrões de reaparecimento e preservar separadamente intensidade e direção. Isso é uma possível camada de organização e análise; não substitui a teoria de escala, a correlação ou os modelos estatísticos.

Referências iniciais:
- Lindeberg, T. (1994), *Scale-space theory: A basic tool for analysing structures at different scales*: https://www.csc.kth.se/~tony/abstracts/Lin94-SI-abstract.html
- SciPy, documentação oficial de `gaussian_filter1d`, que define `sigma` como o desvio-padrão do filtro gaussiano: https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.gaussian_filter1d.html
- Stan Reference Manual, seção sobre tamanho efetivo da amostra e autocorrelação: https://mc-stan.org/docs/2_32/reference-manual/effective-sample-size.html

## 3. Construção controlada dos sinais

Foram construídos dois sinais sintéticos, cada um com 16.384 observações, indexadas por (t=0,1,\ldots,16.383).

\[
\begin{aligned}
x_t &= 6\sin(\omega_h t)+4\sin(\omega_m t)+1{,}5\sin(\omega_l t),\\
y_t &= 6\sin(\omega_h t)-4\sin(\omega_m t)+1{,}5\sin(\omega_l t),
\end{aligned}
\]

com:

\[
\omega_h=\frac{2\pi}{16},\qquad
\omega_m=\frac{2\pi}{64},\qquad
\omega_l=\frac{2\pi}{1024}.
\]

**Significado:** os dois sinais compartilham componentes de alta e baixa frequência com o mesmo sinal, mas têm componente intermediária com sinais opostos. Assim, a correlação resultante pode mudar conforme a suavização remove primeiro componentes mais rápidos e, depois, componentes intermediários.

Essa construção foi deliberada. Ela demonstra um comportamento matematicamente possível; não é observação de um fenômeno externo.

## 4. Método e critérios definidos

Cada sinal foi suavizado por filtro gaussiano unidimensional:

\[
x_{\sigma}=G_{\sigma}*x,\qquad
y_{\sigma}=G_{\sigma}*y,
\]

e a associação linear foi medida por:

\[
r_{\sigma}=\operatorname{Corr}(x_{\sigma},y_{\sigma}).
\]

Para separar força e direção:

\[
q_{\sigma}=|r_{\sigma}|,\qquad
\eta_{\sigma}=\operatorname{sign}(r_{\sigma}).
\]

- (r_{\sigma}): correlação com sinal.
- (q_{\sigma}): magnitude absoluta da correlação, entre 0 e 1.
- (\eta_{\sigma}): orientação positiva ou negativa, quando (r\ne0).
- (G_{\sigma}): filtro gaussiano da escala (\sigma).
- ( * ): convolução.
- (\sigma): desvio-padrão do filtro, expresso em amostras.
- (\operatorname{Corr}): coeficiente de correlação de Pearson.

Foram selecionadas três escalas para a classificação principal: (\sigma=0{,}5), (6) e (80) amostras. O processamento usou extensão cíclica (`mode="wrap"`), coerente com a construção periódica do teste.

**Critério predefinido para a relação positiva específica:**
- P: (r_{\sigma}\geq0{,}30).
- A: (r_{\sigma}\leq0{,}10), significando ausência da associação positiva-alvo dentro deste protocolo — não ausência de toda associação.
- U: faixa intermediária (0{,}10<r_{\sigma}<0{,}30), ou evidência insuficiente para decidir.
- NA: não utilizado neste teste.

Esses limiares são escolhas operacionais do experimento, não constantes universais nem limites científicos gerais. Não foram usados valores-p com o tamanho bruto da série, pois a suavização introduz autocorrelação e reduz a quantidade efetiva de informação independente.

## 5. Resultado determinístico

| Escala (\sigma) | Correlação assinada (r\) | Intensidade (q=|r|) | Direção (\eta) | Associação positiva-alvo |
|---:|---:|---:|---:|---|
| 0,5 | +0,398027 | 0,398027 | + | P |
| 6 | −0,651506 | 0,651506 | − | A |
| 80 | +0,999999997 | 0,999999997 | + | P |

Perfil para a relação **positiva específica**:

\[
\boldsymbol{\chi}^{+}=(\mathsf P,\mathsf A,\mathsf P).
\]

Há um episódio P–A–P, representado pelo triplo de índices ((1,2,3)).

Mas a interpretação muda quando se pergunta por uma associação **não direcional**, definida por (q=|r|\geq0{,}30): nesse caso, as três escalas apresentam associação forte, e o perfil é P–P–P.

### Conclusão matemática principal

O padrão P–A–P não significa necessariamente que a relação entre as características desapareceu e depois voltou. Neste caso, a magnitude da associação permaneceu elevada; o que mudou foi o **sinal/direção** na escala intermediária.

Portanto, a Fórmula 119 precisa ser aplicada a uma relação operacionalmente definida: positiva, negativa, não direcional, assimétrica ou outra. A direção não pode ficar implícita.

## 6. Comparação da intensidade entre as presenças — Fórmula 120

Nas duas escalas em que a associação positiva-alvo foi confirmada:

\[
\Delta q=q_{80}-q_{0{,}5}
=0{,}999999997-0{,}398027192
\approx0{,}601973.
\]

A variação relativa descritiva entre os dois valores foi:

\[
\frac{0{,}601972805}{0{,}398027192}\times100\%
\approx151{,}24\%.
\]

A direção nas duas pontas é positiva. Entretanto, a escala intermediária teve correlação negativa de aproximadamente −0,652. Se apenas as duas pontas forem comparadas, a inversão intermediária pode ficar escondida.

**Melhoria de registro a investigar:** sempre conservar o perfil completo de (r), (q) e (\eta) em todas as escalas, inclusive na escala classificada como A para a relação-alvo, quando houver uma medida válida. A comparação de extremos não deve apagar o que ocorreu no intervalo.

A Fórmula 122 não foi calculada aqui: existe apenas um episódio P–A–P, e as duas presenças nas pontas pertencem ao mesmo episódio. Não devemos transformar dois extremos de um episódio em dois reaparecimentos independentes.

## 7. Robustez à adição de ruído

Foi adicionado ruído gaussiano independente a (x) e (y), mantendo os critérios P/A e as três escalas fixos. Foram executadas 500 repetições para ruído com desvio-padrão 0,5 e uma análise separada de 400 repetições para cada nível de ruído abaixo, com série de 8.192 observações.

### 7.1 Repetição com ruído de desvio-padrão 0,5

Em 500 de 500 repetições, o perfil positivo-alvo foi P–A–P.

| Escala | Média de (r\) | Desvio-padrão entre repetições |
|---:|---:|---:|
| 0,5 | +0,395607 | 0,000923 |
| 6 | −0,650379 | 0,001470 |
| 80 | +0,999026 | 0,000164 |

Isso mostra estabilidade **para este desenho, estes parâmetros e este nível de ruído**, não para dados de qualquer natureza.

### 7.2 Sensibilidade a níveis maiores de ruído

| Desvio-padrão do ruído | SNR aproximada | Frequência de P–A–P |
|---:|---:|---:|
| 0 | infinita | 100% (400/400) |
| 0,5 | 20,35 dB | 100% (400/400) |
| 1 | 14,33 dB | 100% (400/400) |
| 2 | 8,31 dB | 100% (400/400) |
| 4 | 2,29 dB | 7% (28/400) |
| 6 | −1,23 dB | 0% (0/400) |
| 8 | −3,73 dB | 0% (0/400) |
| 10 | −5,67 dB | 0% (0/400) |

SNR foi calculada usando o desvio-padrão do sinal sem ruído, aproximadamente 5,208, dividido pelo desvio-padrão do ruído e convertido para decibéis.

**Resultado negativo importante:** a detecção do padrão deixa de ser robusta quando o ruído cresce. Isso impede qualquer alegação de detecção universal e confirma que o protocolo precisa estimar qualidade, incerteza e sensibilidade antes de classificar ausência.

## 8. Controle nulo: duas séries sem relação construída

Foram simulados 1.500 pares independentes de ruído branco gaussiano, sem componente comum. Para cada par, foram aplicadas as mesmas escalas e calculadas as mesmas correlações.

| Escala | Média de (r\) | Desvio-padrão de (r\) | Frequência de (r\geq0{,}30) |
|---:|---:|---:|---:|
| 0,5 | +0,000028 | 0,008281 | 0/1.500 |
| 6 | −0,000257 | 0,031097 | 0/1.500 |
| 80 | +0,000232 | 0,116175 | 10/1.500 (0,67%) |

Não foi observado nenhum perfil completo P–A–P em 1.500 pares nulos. Com zero ocorrências, o limite superior unilateral exato de 95% para a taxa de ocorrência, sob as hipóteses binomiais deste controle, é aproximadamente 0,20%. Isso não significa que a taxa real seja zero.

**Achado metodológico:** na escala 80, a dispersão das correlações nulas é maior. A suavização cria autocorrelação dentro de cada série e reduz a informação efetiva. Uma análise estatística que trate todas as 16.384 amostras suavizadas como independentes poderá subestimar a incerteza. Esse problema precisa ser tratado por tamanho efetivo de amostra, métodos próprios para séries suavizadas ou calibração por simulação adequada ao domínio.

O resultado nulo é específico para ruído branco independente, comprimento, filtros, limiares e escalas deste experimento. Ainda faltam controles com ruído autocorrelacionado, tendências comuns, processos AR(1), não estacionariedade e erros de medição.

## 9. Comparação entre o método de referência e a organização GENIALIDADE

| Abordagem | O que fornece neste teste | O que não resolve sozinha |
|---|---|---|
| Correlação de Pearson por escala | Valor e sinal da associação em cada escala | Não organiza, por si só, a sequência P/A/U/NA |
| Suavização gaussiana / scale-space | Representação do mesmo sinal em escalas progressivas | Não define o significado de presença/ausência da relação-alvo |
| Magnitude absoluta (q=|r|) | Força não direcional da associação | Esconde inversões de direção se o sinal for descartado |
| Perfil das Fórmulas 119–120 | Organiza estado da relação-alvo e comparação da intensidade/direção entre escalas | Não substitui a estatística de base nem corrige autocorrelação, ruído ou viés |
| Fórmulas 121–122 | Podem organizar episódios múltiplos e variabilidade entre reaparecimentos | Não foram testadas como recorrência múltipla neste experimento |

**Leitura equilibrada:** o cálculo central já é conhecido — correlação em sinais suavizados em diferentes escalas. O teste demonstra que a linguagem das Fórmulas 119–120 consegue descrever o perfil quando os critérios são definidos. Ainda não demonstra ganho preditivo, maior acurácia, novidade matemática ou superioridade frente ao método de referência.

## 10. Questões técnicas abertas identificadas

1. **Direção na definição de relação:** registrar se a relação investigada é positiva, negativa, não direcional, causal (somente quando sustentado por desenho causal) ou de outra natureza. Correlação negativa não é ausência de associação.
2. **Estado A:** escrever “ausência da relação-alvo dentro do protocolo”, sempre que outra relação — por exemplo, associação de sinal oposto — puder existir.
3. **Assinatura em escalas A:** preservar medidas auxiliares válidas que expliquem o estado A, mesmo quando não confirmem a relação-alvo.
4. **Comparação de escalas:** (\sigma) precisa ter unidade e distância interpretáveis. Diferença entre índices de posição não equivale automaticamente à distância física entre escalas.
5. **Fórmula 121:** a condição (k_\ell<i_{\ell+1}) seleciona episódios não sobrepostos. É necessário decidir, em etapa própria, se episódios que compartilham uma escala de presença devem ser admitidos; não alterar a fórmula sem documentar essa decisão.
6. **Fórmula 121:** definir regra de enumeração exaustiva dos episódios, pois a simples escolha de n triplos pode não produzir uma lista única.
7. **Fórmula 122:** separar variância descritiva populacional (divisor n) de variância amostral para inferência (divisor n−1), conforme a pergunta.
8. **Incerteza sob suavização:** estimar dependência e tamanho efetivo da amostra; não aplicar diretamente fórmulas de Pearson que pressuponham observações independentes.
9. **Seleção de escalas e limiares:** predefinir critérios ou usar validação separada; testar sensibilidade a mudanças dos parâmetros para evitar padrões escolhidos depois de observar o resultado.

## 11. Próxima bateria de cálculos

Sem encerrar o estudo, os próximos testes planejados são:
- variar amplitude e frequência das três componentes para mapear quando ocorre P–A–P, P–P–P ou U;
- variar a densidade e o espaçamento das escalas, comparando intervalo entre índices com distância real de escala;
- construir controles com processos autocorrelacionados e tendências compartilhadas;
- testar limiares fixos e adaptativos sem ajustá-los ao resultado de validação;
- comparar o perfil da Linha/Curva com análises multiescalares e métodos de detecção de mudança já estabelecidos;
- depois dos testes sintéticos, passar a dados públicos reais de sinais ou imagens, definindo antes a relação e o padrão esperado.

## 12. Reprodutibilidade e ambiente

- Python: 3.13.5
- NumPy: 2.3.5
- SciPy: 1.17.0
- Geração aleatória: `numpy.random.default_rng(20261217)`
- Filtro: `scipy.ndimage.gaussian_filter1d`
- Série principal: 16.384 observações
- Simulação de robustez com múltiplos níveis de ruído: 400 repetições por nível; série de 8.192 observações
- Controle nulo independente: 1.500 pares; série de 16.384 observações
- O conjunto de dados é inteiramente sintético e definido neste documento. Nenhuma observação foi apresentada como medida do mundo real.

## 13. Estado do avanço

**O que foi obtido:** um teste controlado reproduzível que demonstra uma mudança de sinal da associação com a escala, confirma que o padrão P–A–P depende da definição direcional da relação-alvo e mostra perda de detecção sob níveis crescentes de ruído.

**O que não foi obtido:** validação empírica em dados reais, prova de novidade, superioridade, causalidade ou aplicabilidade universal.

**Decisão de pesquisa:** manter a Fórmula 119 e a Fórmula 120 como propostas em investigação; usar o resultado para aperfeiçoar os critérios, sem renumerar ou substituir fórmulas anteriores. As Fórmulas 121 e 122 permanecem sem validação por esta bateria.
