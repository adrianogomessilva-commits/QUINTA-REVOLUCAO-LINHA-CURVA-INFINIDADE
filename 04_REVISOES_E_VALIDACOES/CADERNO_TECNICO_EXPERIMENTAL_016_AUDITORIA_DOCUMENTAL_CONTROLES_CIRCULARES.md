# Caderno Técnico Experimental 016 — Auditoria documental e especificação reprodutível dos controles circulares

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, auditoria documental e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** auditoria documental e metodológica; não contém nova simulação nem recálculo dos resultados anteriores.

## 1. Objetivo

Examinar a coerência documental dos Cadernos 012–015 e identificar o que falta para que os experimentos possam ser reproduzidos por terceiros. Esta auditoria não confirma numericamente os resultados publicados nesses cadernos. Ela separa o que está descrito do que ainda precisa ser especificado e testado.

## 2. Escopo conferido

Foram consultados no repositório:
- Caderno 012 — controles temporais por deslocamento circular;
- Caderno 013 — comparação de controles surrogate;
- Caderno 014 — calibração e potência sob autocorrelação;
- Caderno 015 — sensibilidade à persistência e ao intervalo excluído;
- índice documental de fórmulas;
- Registro Mestre e Plano de Recuperação.

## 3. Constatações documentais

### 3.1 Caderno 012

O documento descreve dois ensaios distintos: um exemplo com séries de 600 observações e 4.999 deslocamentos; e uma calibração com 300 pares, séries de comprimento 300 e 499 surrogates por par. Os resultados são identificados como sintéticos.

**Pendência de reprodução:** registrar código integral, gerador pseudoaleatório, semente, regra exata de amostragem dos deslocamentos, tratamento das bordas na suavização e se os deslocamentos foram amostrados com ou sem reposição.

### 3.2 Caderno 013

O documento distingue uma calibração de 300 pares para Pearson e deslocamento circular, com 199 deslocamentos por par, de uma calibração adicional de 100 pares por método para phase randomization e IAAFT, com 99 surrogates.

**Pendência de reprodução:** registrar sementes e código por método; documentar número de iterações do IAAFT, critério de convergência, erro espectral e erro de distribuição marginal; esclarecer a política de amostragem dos surrogates. As duas calibrações têm tamanhos amostrais diferentes e não devem ser apresentadas como uma comparação perfeitamente pareada.

### 3.3 Caderno 014

O documento informa N = 240, burn-in = 500, φ = 0,80, 1.500 repetições por cenário e B = 199 para o controle circular. A alternativa inclui termo cruzado defasado, mas a estatística usada é correlação contemporânea.

**Pendência de reprodução:** publicar o código e a semente; especificar inicialização das séries, variância e distribuição das inovações, ordem de centralização/padronização, geração de X e η, regra de seleção dos deslocamentos e tratamento de empates no valor-p. A correlação contemporânea não deve ser descrita como identificação da defasagem geradora.

### 3.4 Caderno 015

O documento compara quatro níveis de persistência, duas condições geradoras e diferentes intervalos mínimos excluídos. Registra que o aumento do intervalo excluído pode elevar simultaneamente a potência e a taxa de rejeição sob o nulo.

**Pendência de reprodução:** publicar código, sementes e configuração exata de cada rodada; esclarecer como foram selecionados os deslocamentos elegíveis, se houve reposição, quantos deslocamentos distintos existiam em cada condição e como foram calculados os valores-p. Para g elevado em N = 240, o conjunto elegível fica muito menor; a distribuição de referência passa a depender fortemente da regra de exclusão.

## 4. Questão metodológica central: validade do teste por deslocamento restrito

O deslocamento circular preserva a sequência interna de uma série, mas isso, isoladamente, não garante que o conjunto de deslocamentos escolhido constitua uma distribuição nula válida.

Quando deslocamentos próximos de zero e da volta completa são excluídos, a distribuição de referência é condicionada por essa seleção. A validade do valor-p depende de uma justificativa explícita para a hipótese de invariância e para a regra de seleção. Não se deve chamar o procedimento de teste exato de randomização sem demonstrar as condições de permutabilidade/invariância aplicáveis.

Além disso:
- o número de deslocamentos elegíveis diminui quando o intervalo mínimo aumenta;
- amostragem com reposição pode repetir o mesmo surrogate e reduzir o número efetivo de configurações distintas;
- amostragem sem reposição exige informar o conjunto completo e a regra de cálculo;
- a correção +1, sozinha, não resolve uma distribuição nula inadequada;
- a seleção do intervalo após observar os resultados pode introduzir viés de seleção.

Esses pontos não provam que os resultados anteriores estejam errados. Indicam que a validade inferencial ainda depende de documentação e testes adicionais.

## 5. Especificação mínima obrigatória para a próxima rodada

Cada experimento deverá registrar:
1. código integral versionado;
2. linguagem, bibliotecas e versões;
3. semente mestre e política de derivação de sementes por repetição;
4. equações do processo gerador e distribuição das inovações;
5. inicialização e burn-in;
6. tamanho final da série e transformações aplicadas;
7. estatística observada e hipótese nula exata;
8. conjunto de deslocamentos elegíveis e justificativa anterior à análise;
9. amostragem com/sem reposição e número de valores distintos;
10. fórmula do valor-p, regra de empate e nível α;
11. número de repetições e intervalos de incerteza;
12. diagnósticos de ACF, espectro, distribuição marginal e efeitos de borda;
13. resultados sob o nulo e sob alternativas conhecidas;
14. limitações e critérios de falha definidos antes da execução.

## 6. Plano de validação subsequente

A próxima fase quantitativa, quando a capacidade de cálculo estiver disponível, deverá:
- reproduzir primeiro os Cadernos 014 e 015 com sementes fixas e código público;
- conferir cada taxa de rejeição e intervalo de Wilson;
- comparar deslocamento circular restrito com controles nulos baseados em modelos geradores conhecidos;
- avaliar phase randomization, IAAFT e bootstrap em blocos sob condições em que cada hipótese nula seja justificável;
- introduzir inovações gaussianas, t de Student, assimetria e heterocedasticidade;
- testar tendência, sazonalidade e quebras estruturais;
- medir potência para relações contemporâneas, defasadas e não lineares;
- controlar multiplicidade quando forem pesquisadas várias defasagens, escalas ou pares;
- só então avaliar dados observacionais com hipótese nula específica do domínio.

## 7. Consequências para as Fórmulas 119–122

- **Fórmula 119:** P/A/U/NA deve registrar a sensibilidade e a calibração do detector; se o teste não estiver justificado, U é preferível a uma classificação conclusiva.
- **Fórmula 120:** comparações de intensidade e configuração precisam considerar que o detector pode variar de desempenho entre escalas.
- **Fórmula 121:** episódios P–A–P devem ser comparados com episódios produzidos sob controles nulos adequados; a dependência entre episódios permanece relevante.
- **Fórmula 122:** a variabilidade observada pode misturar variação do fenômeno e erro do detector; essas fontes precisam ser separadas.

## 8. Conclusão da auditoria

Os Cadernos 012–015 formam uma sequência coerente de perguntas: efeito da suavização, calibração de controles, potência sob alternativas e sensibilidade à persistência/intervalo excluído. A principal lacuna atual não é a ausência de mais uma fórmula, mas a especificação computacional e inferencial necessária para reprodução independente.

**Nenhum resultado numérico dos Cadernos 012–015 foi recalculado ou validado novamente nesta auditoria.** Os valores permanecem registros dos experimentos descritos nos respectivos documentos, sujeitos à reprodução independente.

A prioridade técnica é fortalecer a confiabilidade do método antes de ampliar as alegações ou aplicar as classificações a fenômenos reais.

---
**Princípio de integridade:** não apagar resultados anteriores; não declarar erro sem reprodução; não declarar validação sem teste; preservar incertezas, limitações e resultados desfavoráveis.
