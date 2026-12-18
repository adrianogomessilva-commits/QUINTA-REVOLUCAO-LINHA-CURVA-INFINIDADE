# Caderno Técnico Experimental 018 — Auditoria de reprodutibilidade, ordenação de escalas e comparabilidade

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e auditoria:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** auditoria documental e matemática preliminar; não contém nova simulação nem reprodução numérica.

## 1. Objetivo

Dar continuidade ao Caderno 017 com uma auditoria concreta dos arquivos existentes, identificar o que já pode ser conferido sem inventar dados e estabelecer os requisitos mínimos para uma reprodução computacional auditável.

## 2. Inventário documental observado no repositório

Na inspeção da árvore principal e das pastas 02_FORMULAS e 04_REVISOES_E_VALIDACOES, foram localizados documentos de fundamentos e registro mestre, documentos de fórmulas 113–122, cadernos técnicos 001–017, comparações científicas e programa interdisciplinar.

Na árvore inspecionada, não foi localizado um diretório de código experimental nem scripts executáveis que permitam reproduzir diretamente os resultados numéricos dos Cadernos 012–015. Isso não prova que código ou sementes nunca tenham existido fora do repositório; significa apenas que não foram encontrados nos caminhos e listagens consultados nesta auditoria.

**Consequência:** os resultados numéricos dos Cadernos 012–015 continuam sendo resultados documentados de experimentos anteriores, não reproduções independentes efetuadas nesta atualização.

## 3. Auditoria matemática e operacional das Fórmulas 119–122

### 3.1 Ordenação das escalas

As Fórmulas 119–121 usam índices ordenados σ₁,…,σₘ e padrões como P–A–P. A interpretação depende de como essa ordem é construída.

Requisitos:
1. declarar a grandeza que define escala (tempo, espaço, resolução, tamanho de agregação, nível organizacional ou outra);
2. declarar a unidade e a transformação usada para ordenar as escalas;
3. informar se a sequência é linear, logarítmica, ordinal ou específica do domínio;
4. não comparar índices de posições como se fossem distâncias físicas;
5. quando escalas não forem naturalmente ordenáveis, não aplicar a regra P–A–P sem uma relação de ordem justificada.

**Achado:** a diferença i_(ℓ+1) − k_ℓ da Fórmula 121 mede distância entre posições na lista, não distância métrica entre escalas. O próprio documento já reconhece essa limitação. O próximo aperfeiçoamento deve registrar também, quando existir, a distância real d(σₐ,σᵦ) definida para o domínio; não substituir automaticamente o vetor de índices por uma distância inventada.

### 3.2 Ausência e poder de detecção

O estado A significa ausência confirmada apenas para uma relação-alvo, dentro de um protocolo e de uma sensibilidade previamente especificados. Para que A seja defensável, o protocolo precisa estabelecer:
- efeito mínimo de interesse δ_min;
- nível de erro e potência-alvo;
- intervalo de confiança ou região de equivalência;
- qualidade e cobertura dos dados;
- método e hipótese nula pertinentes.

Um resultado não significativo, isoladamente, não demonstra ausência. Se o estudo não tiver poder para excluir efeitos relevantes, o estado correto é U, não A. Métodos de equivalência ou intervalos suficientemente estreitos podem apoiar A, desde que a margem de equivalência tenha justificativa científica.

### 3.3 Comparabilidade de intensidades na Fórmula 120 e na Fórmula 122

Antes de calcular diferenças, variância ou CV, declarar:
- se as intensidades têm a mesma definição operacional;
- se unidades, normalização e faixa são compatíveis;
- se as escalas preservam o mesmo significado da medida;
- se a incerteza de medição e classificação está disponível;
- se as observações são independentes ou dependentes.

Se não houver comparabilidade, registrar a comparação como indeterminada; não normalizar apenas para forçar comparabilidade.

### 3.4 Recorrência na Fórmula 121

A restrição k_ℓ < i_(ℓ+1) impede sobreposição entre episódios consecutivos selecionados, mas não escolhe, por si só, uma enumeração única entre todas as sequências possíveis.

Manter como alternativas de análise, sem eleger uma como universal:
- enumeração de todos os triplos admissíveis;
- episódios máximos sob regra predefinida;
- seleção não sobreposta com critério determinístico;
- agrupamento por distância real entre escalas, quando houver métrica justificável.

Comparar estabilidade dos resultados entre essas regras antes de fixar uma interpretação.

## 4. Requisitos para reprodução fiel dos Cadernos 012–015

Para cada caderno, recuperar ou declarar explicitamente:
1. código integral e versão;
2. linguagem, bibliotecas e versões;
3. semente mestre e regra de geração de sementes;
4. equações exatas, distribuições e parâmetros das inovações;
5. inicialização, burn-in, descarte e normalização;
6. número de repetições e tamanho efetivo das séries;
7. conjunto exato de deslocamentos elegíveis;
8. amostragem com ou sem reposição;
9. tratamento de empates e cálculo de valor-p;
10. critérios de convergência e fidelidade dos surrogates;
11. saídas brutas por repetição, não apenas percentuais agregados;
12. instruções de execução em ambiente limpo.

Se algum item não puder ser recuperado, a reprodução deve ser rotulada como parcial ou aproximada. Não chamar uma aproximação de reprodução exata.

## 5. Separação de três níveis de evidência

- **Nível A — documental:** o resultado e o procedimento estão descritos em um caderno.
- **Nível B — reprodução computacional:** o procedimento foi executado novamente a partir de código e parâmetros identificados, com resultados comparados.
- **Nível C — validação externa/domínio:** o método foi testado em dados e perguntas independentes, com baselines pertinentes e critérios pré-registrados.

A presença de um resultado no GitHub comprova sua documentação, não sua reprodução nem sua validade externa.

## 6. Próximas ações

1. Criar e manter um diretório próprio para scripts, manifestos, dados sintéticos gerados e instruções de execução.
2. Recuperar primeiro os códigos originais de 014 e 015, se existirem em conversas, arquivos ou ambientes anteriores.
3. Se os originais não forem recuperáveis, criar uma nova implementação explicitamente rotulada como reconstrução, não como reprodução fiel.
4. Adicionar testes unitários para geradores AR(1), cálculo de correlação, seleção de deslocamentos, valor-p, Wilson e detecção de empates.
5. Criar testes de propriedades: independência sob o nulo, efeito conhecido sob alternativas, invariância a transformações autorizadas e falha esperada quando pressupostos forem violados.
6. Definir operacionalmente escalas, ordem, distância, efeito mínimo relevante e critério de ausência antes de aplicar P–A–P a dados reais.
7. Atualizar os cadernos e o Registro Mestre somente após execução e conferência efetivas.

## 7. Conclusão e limites

Esta auditoria identifica uma lacuna de artefatos de reprodução no conteúdo inspecionado do repositório e questões de definição que afetam as Fórmulas 119–122. Não demonstra que os resultados anteriores estejam errados; demonstra que ainda não estão reproduzidos a partir dos artefatos consultados.

O aperfeiçoamento mais importante nesta etapa não é criar uma nova fórmula numerada, mas assegurar que escalas, ausência, comparabilidade, recorrência e reprodução tenham definições que possam ser verificadas por outra pessoa.

**Estado geral:** pesquisa em desenvolvimento; nenhuma nova taxa, potência ou validação foi calculada neste caderno.
