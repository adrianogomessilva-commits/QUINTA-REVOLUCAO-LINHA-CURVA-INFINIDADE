# Reprodução computacional — GENIALIDADE / QUINTA REVOLUÇÃO

Este diretório organiza artefatos para reprodução e validação. Não contém, nesta versão inicial, os scripts históricos dos Cadernos 012–015.

## Regra de integridade

- Reprodução fiel e reconstrução aproximada são categorias diferentes.
- Nunca declarar reprodução sem execução efetiva.
- Preservar código original, versão, semente, parâmetros e saídas brutas.
- Não substituir os resultados históricos por resultados de uma nova implementação.
- Dados sintéticos devem ser identificados como sintéticos; não misturar com dados observacionais.

## Manifesto mínimo por experimento

| Campo | Conteúdo obrigatório |
|---|---|
| Identificador | Caderno, cenário e versão |
| Objetivo | Pergunta e hipótese testável |
| Tipo | Reprodução fiel, reconstrução ou novo experimento |
| Código | Caminho, versão e hash/commit |
| Ambiente | Linguagem, bibliotecas e versões |
| Aleatoriedade | Gerador, semente mestre e regra de derivação |
| Gerador | Equações, distribuições, parâmetros, inicialização e burn-in |
| Amostra | Tamanho gerado, descartado e analisado |
| Método | Estatística, hipótese nula e parâmetros |
| Surrogates | Método, B, conjunto elegível, reposição e empates |
| Decisão | Alfa, valor-p, multiplicidade e regra de rejeição |
| Diagnósticos | ACF, espectro, distribuição marginal e convergência |
| Saídas | Resultados por repetição, resumo e intervalos |
| Reprodução | Comando exato e resultado em ambiente limpo |
| Limitações | Pressupostos, falhas e cenários não cobertos |

## Sequência de implementação

1. Recuperar código original de 014 e 015.
2. Criar ambiente reproduzível e testes unitários.
3. Executar reprodução histórica sem alterações.
4. Comparar saídas com os valores registrados.
5. Registrar divergências.
6. Só depois desenvolver a versão aperfeiçoada em novo experimento.

## Testes mínimos planejados

- Gerador AR(1): média, variância e autocorrelação compatíveis com o desenho.
- Independência cruzada sob o nulo.
- Efeito e defasagem conhecidos sob alternativas.
- Seleção exata dos deslocamentos elegíveis.
- Valor-p empírico, empates e número de configurações distintas.
- Intervalos de Wilson a partir de contagens brutas.
- Reprodutibilidade com sementes fixas.
- Diagnósticos de fidelidade de cada surrogate.

**Status:** estrutura documental criada; scripts, dados de execução e resultados reproduzidos ainda não adicionados.
