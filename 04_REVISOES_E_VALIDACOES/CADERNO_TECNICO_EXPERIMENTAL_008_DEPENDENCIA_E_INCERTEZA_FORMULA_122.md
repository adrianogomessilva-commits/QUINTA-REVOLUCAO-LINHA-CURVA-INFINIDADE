# Caderno Técnico Experimental 008 — Dependência entre episódios e incerteza da Fórmula 122

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** simulação Monte Carlo e revisão da interpretação estatística da Fórmula 122  
**Status:** teste sintético reproduzível; não é validação empírica de uma aplicação real.

## 1. Pergunta

A Fórmula 122 calcula média, variância, desvio-padrão e, sob condições adequadas, coeficiente de variação entre intensidades de episódios recorrentes. Mas o que ocorre quando os episódios têm dependência serial?

A pergunta central é separar:
- **dispersão descritiva:** quanto os valores observados diferem entre si;
- **incerteza inferencial:** quão precisamente a média observada estima a média de um processo mais amplo.

A variância dos valores observados continua sendo uma descrição válida do conjunto registrado. O risco aparece quando essa dispersão é usada como se os episódios fossem independentes para construir erro-padrão, intervalo de confiança ou alegação de estabilidade generalizável.

## 2. Modelo sintético

Foi gerada uma série de intensidades positivas (q_t) seguindo um processo AR(1) estacionário:

[
q_t-mu=ho(q_{t-1}-mu)+epsilon_t,
]

com:

[
epsilon_tsim Nleft(0,sigma_epsilon^2ight),qquad
sigma_epsilon=sigmasqrt{1-ho^2}.
]

Parâmetros:
- média verdadeira (mu=0{,}70);
- desvio-padrão marginal (sigma=0{,}05);
- número de episódios por amostra (n=20);
- autocorrelações (hoin{0;0{,}50;0{,}80;0{,}95});
- 20.000 amostras simuladas em cada cenário;
- semente pseudoaleatória: 20261218.

A inicialização foi estacionária: (q_1sim N(mu,sigma^2)). O ruído foi gerado de modo que a variância marginal do processo fosse (sigma^2).

Os parâmetros são sintéticos, escolhidos para isolar o efeito da dependência. Não representam dados do projeto nem intensidade observada em um domínio real.

## 3. Erro-padrão correto sob AR(1) conhecido

Para um processo estacionário AR(1), a autocorrelação na defasagem k é (ho^k). A variância exata da média amostral em uma janela de n observações é:

[
operatorname{Var}(ar q)=
rac{sigma^2}{n}
left[
1+2sum_{k=1}^{n-1}
left(1-rac{k}{n}ight)ho^k
ight].
]

Definindo o tamanho efetivo equivalente da amostra:

[
n_{mathrm{efetivo}}=
rac{sigma^2}{operatorname{Var}(ar q)}
=
rac{n}{
1+2sum_{k=1}^{n-1}
left(1-rac{k}{n}ight)ho^k
}.
]

- (q_t): intensidade do episódio t;
- (ar q): média dos n episódios;
- (mu): média verdadeira do processo sintético;
- (sigma^2): variância marginal estacionária;
- (sigma): desvio-padrão marginal;
- (ho): autocorrelação de primeira ordem do processo AR(1);
- (k): índice de defasagem entre episódios;
- (n): quantidade de episódios observados;
- (n_{mathrm{efetivo}}): tamanho de amostra independente que teria variância da média equivalente, dentro deste modelo;
- (operatorname{Var}(ar q)): variância da média amostral;
- (sum_{k=1}^{n-1}): soma das defasagens de 1 até n−1;
- (1-k/n): peso finito que considera que existem menos pares de episódios separados por defasagens grandes;
- (N(mu,sigma^2)): distribuição normal com média (mu) e variância (sigma^2);
- (epsilon_t): inovação/choque aleatório no episódio t;
- (t): índice ordenado dos episódios;
- (=): igualdade;
- (-): subtração;
- (sqrt{ }): raiz quadrada principal;
- (ho^k): autocorrelação na defasagem k sob AR(1);
- (1/n): fator de média;
- colchetes e parênteses: agrupamento de operações;
- (operatorname{Var}): operador variância;
- (n_{mathrm{efetivo}}): não é uma nova contagem física de episódios, mas uma equivalência de precisão estatística sob hipóteses explícitas.

A aproximação assintótica mais conhecida para grandes n é:

[
n_{mathrm{efetivo}}approx nrac{1-ho}{1+ho}.
]

Para n=20, foi usada a expressão finita exata, não apenas a aproximação assintótica.

## 4. Simulação: erro-padrão e cobertura

Em cada cenário foram calculados:
1. desvio-padrão empírico das 20.000 médias simuladas;
2. erro-padrão ingênuo médio, calculado como (s/sqrt n), supondo observações independentes;
3. cobertura do intervalo t convencional de 95%, que usa esse erro-padrão ingênuo;
4. erro-padrão teórico exato usando (ho) e (sigma) conhecidos no processo simulado;
5. (n_{mathrm{efetivo}}) correspondente;
6. cobertura de um intervalo normal de 95% com o erro-padrão teórico exato.

| Autocorrelação (ho) | SD empírico das médias | Erro-padrão ingênuo médio | Cobertura do IC t ingênuo | Erro-padrão teórico exato | (n_{mathrm{efetivo}}) | Cobertura com SE teórico |
|---:|---:|---:|---:|---:|---:|---:|
| 0,00 | 0,01124 | 0,01104 | 94,71% | 0,01118 | 20,00 | 94,72% |
| 0,50 | 0,01867 | 0,01044 | 74,53% | 0,01871 | 7,14 | 94,99% |
| 0,80 | 0,02964 | 0,00890 | 45,80% | 0,02963 | 2,85 | 95,08% |
| 0,95 | 0,04255 | 0,00556 | 21,34% | 0,04275 | 1,37 | 95,16% |

### Interpretação

Quando (ho=0), a independência está presente no modelo e o intervalo ingênuo cobre a média verdadeira em aproximadamente 95% das repetições.

À medida que a dependência cresce:
- o erro-padrão ingênuo cai artificialmente;
- o desvio-padrão real das médias aumenta;
- a cobertura do intervalo convencional despenca;
- a quantidade de informação independente equivalente diminui.

Com (ho=0{,}80), 20 episódios ordenados carregam aproximadamente a informação de apenas 2,85 observações independentes para estimar a média sob esse modelo. Com (ho=0{,}95), o equivalente cai para cerca de 1,37.

O erro-padrão teórico exato manteve cobertura próxima de 95% porque o processo simulado, sua autocorrelação e sua variância eram conhecidos. **Esse resultado é um controle-oráculo da simulação, não uma receita para dados reais**, nos quais (ho) e (sigma) precisam ser estimados e podem mudar ao longo do tempo.

## 5. Consequência direta para a Fórmula 122

A Fórmula 122 calcula a dispersão entre valores (q_ell). Essa operação descritiva não fica matematicamente inválida só porque os episódios são dependentes.

Mas é necessário separar duas saídas:

### 5.1 Descrição do conjunto observado

Para os episódios efetivamente registrados, pode-se calcular:
- média;
- variância descritiva;
- desvio-padrão;
- amplitude;
- mediana e intervalo interquartil;
- MAD;
- CV, apenas quando a escala da medida autorizar sua interpretação.

Esses valores descrevem o conjunto observado. A dependência entre episódios deve constar da interpretação.

### 5.2 Inferência sobre uma população ou processo maior

Para estimar média, intervalo de confiança, erro-padrão ou estabilidade generalizável, a independência não pode ser presumida. É necessário:
- avaliar a ordenação temporal ou espacial dos episódios;
- estimar autocorrelação ou dependência;
- usar erros-padrão robustos ou métodos de reamostragem que respeitem a dependência;
- considerar o pequeno número de episódios e a incerteza da própria estimativa de dependência;
- testar sensibilidade ao método escolhido.

O bootstrap em blocos é uma das abordagens da literatura para dados dependentes, mas a escolha do tipo e do tamanho do bloco exige justificativa e pode ser instável em amostras pequenas.

Referências:
- Politis, D. N. (2003), *The Impact of Bootstrap Methods on Time Series Analysis*, Statistical Science, 18(2), 219–230: https://projecteuclid.org/journals/statistical-science/volume-18/issue-2/The-Impact-of-Bootstrap-Methods-on-Time-Series-Analysis/10.1214/ss/1063994977.pdf
- Documentação ARCH sobre bootstrap de séries temporais e métodos de blocos: https://arch.readthedocs.io/en/latest/bootstrap/timeseries-bootstraps.html

## 6. Regra de bloqueio e alerta proposta

Para o uso da Fórmula 122 em estudos sequenciais:

| Condição | Tratamento recomendado |
|---|---|
| n=0 | nenhum cálculo de dispersão; resultado indisponível |
| n=1 | valor observado pode ser exibido, mas dispersão entre episódios e estabilidade ficam indeterminadas |
| n≥2, episódios comparáveis, sem inferência | descrever dispersão observada; não presumir independência |
| n≥2, episódios dependentes | descrever dispersão e sinalizar dependência; inferência requer método apropriado |
| intensidades não comparáveis | bloquear comparação agregada; não preencher com zero |
| medida sem escala de razão | bloquear CV, mantendo outras medidas descritivas apropriadas |
| média zero ou próxima de zero | bloquear CV por instabilidade do denominador |
| episódios sobrepostos | não presumir independência; documentar a regra de seleção e a dependência residual |

A condição n=1 merece atenção especial: a variância populacional do conjunto unitário é zero por definição aritmética, mas isso não significa que o processo seja estável. Há apenas uma observação, sem comparação entre episódios.

## 7. Uma cautela adicional: episódios não sobrepostos não são automaticamente independentes

A seleção não sobreposta do Caderno 007 impede que dois intervalos compartilhem posições. Mas não prova independência estatística. Episódios distantes podem continuar correlacionados por:
- memória longa do processo;
- tendências;
- causas comuns;
- sobreposição de janelas de medição;
- agregação ou suavização anterior;
- variáveis omitidas;
- estrutura espacial ou temporal comum.

Portanto, a regra (k_ell<i_{ell+1}) é uma regra combinatória de não sobreposição, não um teste estatístico de independência.

## 8. O CV das intensidades de correlação

Quando a intensidade (q) é definida como (|r|), com r sendo uma correlação, (q) fica entre 0 e 1. Ainda assim, isso não torna automaticamente a escala uma escala de razão: dizer que 0,8 é “duas vezes” 0,4 pode não ter significado substantivo.

Assim:
- o CV pode ser calculado apenas como transformação aritmética, se for útil e explicitamente qualificado;
- a interpretação como variabilidade relativa deve ser bloqueada até justificar uma escala de razão adequada;
- desvio-padrão, amplitude, intervalo interquartil e análise separada da direção são alternativas mais transparentes;
- se a correlação for usada para inferência entre episódios, transformações e intervalos próprios da correlação podem ser mais adequados, desde que seus pressupostos sejam avaliados.

## 9. Conclusões deste experimento

**Demonstrado dentro da simulação:**
- dependência serial pode fazer (s/sqrt n) subestimar fortemente a incerteza da média;
- a quantidade de episódios observados não equivale necessariamente à quantidade de observações independentes;
- sob AR(1) conhecido, a variância exata da média recupera a cobertura esperada;
- o efeito se torna severo quando a autocorrelação é alta.

**Não demonstrado:**
- uma correção universal para a Fórmula 122;
- o valor de autocorrelação em qualquer base real do projeto;
- independência de episódios selecionados pela Fórmula 121;
- que o CV deva ser usado em todas as aplicações;
- vantagem metodológica da proposta sobre os métodos existentes.

## 10. Próximas verificações

1. Simular processos com dependência negativa, memória longa, volatilidade variável e quebras estruturais.
2. Comparar erro-padrão independente, HAC/Newey–West e diferentes formas de bootstrap em blocos, com atenção ao tamanho amostral.
3. Examinar a dependência entre episódios selecionados a partir de séries reais, antes de calcular inferência.
4. Definir um protocolo de incerteza por domínio, sem impor uma estimativa universal.
5. Fazer a validação em dados independentes, com critérios definidos antes da análise.

Este caderno complementa as Fórmulas 121–122 e os Cadernos 006–007. Não cria nem renumera fórmulas centrais e não substitui os registros anteriores.
