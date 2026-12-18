# Caderno Técnico Experimental 019 — Regra operacional dos estados P/A/U/NA e trilha de decisão multiescalar

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação metodológica proposta; não contém simulação nova nem validação empírica.

## 1. Objetivo

Transformar os alertas dos Cadernos 017 e 018 em uma regra de decisão auditável para as Fórmulas 119–122. O foco é impedir que a classificação de uma relação em cada escala dependa de interpretação improvisada depois de observar os resultados.

Este caderno não altera as fórmulas nem fixa um limiar universal. Define quais informações precisam existir antes de atribuir P, A, U ou NA e como registrar decisões inconclusivas.

## 2. Unidade de análise

Antes da classificação, registrar uma ficha para cada relação-alvo:

- identificadores das características r e s;
- natureza da relação: direcional (r→s ou s→r) ou não direcional;
- domínio, população/sistema e janela W;
- escala σ e definição operacional da escala;
- variável ou medida observada, unidade e resolução;
- método de detecção, hipótese nula e estatística;
- efeito mínimo de interesse δ_min, quando aplicável;
- limiar de decisão, erro tipo I e potência-alvo, justificados para o domínio;
- dados ausentes, qualidade, cobertura e incerteza de medição;
- regra para múltiplas comparações;
- versão do protocolo e responsável pela decisão.

Sem uma relação-alvo operacionalmente definida, não classificar.

## 3. Regra de decisão proposta

| Estado | Condição mínima | O que não significa |
|---|---|---|
| P — presença confirmada | Evidência atende ao critério pré-especificado, com método e dados adequados | Não prova causalidade, mecanismo ou universalidade |
| A — ausência confirmada no protocolo | Teste de equivalência ou intervalo compatível exclui efeitos relevantes dentro da margem δ_min; qualidade e potência são suficientes | Não prova inexistência absoluta fora do domínio, janela ou sensibilidade |
| U — desconhecida/indeterminada | Dados insuficientes, baixa potência, conflito de métodos, incerteza ampla, falha de qualidade ou resultado inconclusivo | Não é zero nem ausência |
| NA — não aplicável | A relação/pergunta não tem significado definido naquela escala ou domínio, por justificativa documentada | Não é dado ausente nem resultado negativo |

**Regra de segurança inferencial:** valor-p acima do limiar, isoladamente, não autoriza A. Se não houver evidência suficiente para P nem para A, atribuir U.

Quando uma relação direcional for examinada, registrar separadamente r→s e s→r. Não inferir uma direção a partir da outra.

## 4. Fluxo de decisão

1. A relação-alvo está definida? Se não, suspender classificação.
2. A escala e sua ordem estão justificadas? Se não, não usar padrão ordenado P–A–P.
3. A medida é aplicável? Se não, NA com justificativa.
4. Os dados e o método atendem aos requisitos mínimos? Se não, U.
5. O critério de presença pré-especificado foi satisfeito? Se sim, P.
6. Caso contrário, existe teste de equivalência ou intervalo que exclua efeitos relevantes, com potência e qualidade adequadas? Se sim, A.
7. Nos demais casos, U.

A ordem dos passos evita transformar falta de dados em ausência e evita usar NA como categoria de conveniência.

## 5. Escalas e ordenação

Uma sequência σ₁,…,σₘ precisa declarar qual grandeza ordena as escalas. Exemplos possíveis são duração, extensão espacial, resolução, tamanho de agregação ou nível organizacional. Esses exemplos não são intercambiáveis.

- Índice i identifica posição na sequência.
- Diferença j−i mede diferença entre posições, não distância física.
- Uma distância real d(σᵢ,σⱼ) só pode ser usada quando definida para o domínio, com unidade e propriedades justificadas.
- Escalas nominais ou incomparáveis não devem ser forçadas a uma ordem total.
- Uma ordenação parcial pode ser mais adequada quando algumas escalas não são comparáveis.

O padrão P–A–P é um padrão na sequência definida, não necessariamente uma trajetória temporal nem um movimento físico.

## 6. Consequências para as Fórmulas 119–122

### Fórmula 119
Cada componente do perfil deve guardar, além do estado, a referência ao protocolo, à medida, à sensibilidade e à incerteza. O vetor P/A/U/NA sem esses metadados é insuficiente para auditoria.

### Fórmula 120
Comparar intensidade, orientação e configuração somente depois de verificar equivalência de definição operacional, unidade, normalização e significado. Se a comparabilidade falhar, registrar comparação indeterminada; não normalizar apenas para obter um número.

### Fórmula 121
A regra de seleção de episódios deve ser definida antes da análise. Manter lado a lado, como análises de sensibilidade, (a) todos os triplos admissíveis, (b) episódios máximos/contíguos e (c) seleção não sobreposta determinística. Não interpretar triplos sobrepostos como eventos independentes. O vetor de diferenças de índices continua sendo distância ordinal na lista.

### Fórmula 122
Separar variação real da intensidade, erro de medição e erro de classificação P/A/U/NA. Variância e desvio-padrão descrevem dispersão; inferência exige modelo de dependência e incerteza apropriado. CV só quando a escala for de razão e a média estiver suficientemente afastada de zero.

## 7. Registro mínimo de cada decisão

Para cada escala, arquivar:
- estado atribuído e justificativa;
- dados e intervalo temporal/espacial usados;
- método, versão, parâmetros e hipótese nula;
- estimativa do efeito e intervalo de incerteza;
- potência ou sensibilidade relevante;
- limiar δ_min e sua justificativa;
- tratamento de multiplicidade;
- divergências entre métodos/avaliadores;
- motivo para NA ou U, quando aplicável;
- data e versão do protocolo.

## 8. Testes de consistência a implementar

1. Rejeitar atribuição A quando só houver teste de significância não rejeitado.
2. Rejeitar atribuição P quando a regra de evidência pré-especificada não for satisfeita.
3. Garantir que dados ausentes ou falha do método resultem em U, não zero.
4. Garantir que NA exija justificativa de inaplicabilidade.
5. Verificar que escalas incomparáveis não sejam ordenadas automaticamente.
6. Verificar que diferenças de índices não sejam rotuladas como distância física.
7. Verificar que episódios sobrepostos não sejam contados como independentes.
8. Verificar que intensidades incompatíveis não sejam agregadas na Fórmula 122.

Estes são requisitos de software/teste; nenhum teste foi executado neste caderno.

## 9. Limites e perguntas em aberto

- δ_min depende do domínio e da consequência prática do efeito; não há valor universal.
- Métodos diferentes podem responder a relações diferentes; discordância pode exigir U, não votação simples.
- Poder estatístico não corrige viés de seleção, erro sistemático ou hipótese nula inadequada.
- Uma classificação estável não prova que a relação seja invariável em escalas não observadas.
- A regra ainda precisa ser testada com dados sintéticos rotulados e, depois, com conjuntos observacionais adequados a cada domínio.

## 10. Conclusão

O avanço deste caderno é operacional: estados e episódios passam a ter condições explícitas para atribuição e auditoria. Não há nova fórmula numerada, cálculo experimental ou alegação de validação. A contribuição só poderá ser avaliada depois da implementação dos testes e da comparação com protocolos convencionais de detecção, equivalência e classificação.

**Próxima prioridade:** converter as regras em testes unitários no diretório de reprodução; em paralelo, recuperar os códigos históricos de 014–015 e preservar a trilha de reprodução fiel separada de qualquer reconstrução.
