# Caderno Técnico Experimental 110 — Errata controlada dos achados A109-01 a A109-10

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 109 — Revisão adversarial do Caderno 108  
**Escopo:** responder documentalmente aos achados A109-01 a A109-10, propor estruturas mínimas, registrar dependências e preservar as escolhas normativas do autor.

## 1. Objetivo, preservação e limites

Este caderno organiza uma resposta documental individual para cada achado A109. Seu propósito é tornar as lacunas tratáveis e preparar especificações futuras, não declarar que foram resolvidas por simples inclusão de texto.

Preservam-se as Fórmulas 001–122, os Cadernos 001–109, seus históricos e o contrato matemático LP/Farkas. Nenhuma fórmula é alterada, substituída ou renumerada. Nenhuma regra matemática do projeto é reinterpretada por esta errata. O Caderno 110 não escolhe protocolo, framing, gramática, algoritmo, tecnologia, política de evidência ou máquina de estados em nome do autor.

A publicação, o commit, a recuperação do arquivo ou a ausência de objeção não equivalem a aprovação. As estruturas abaixo são modelos candidatos. Onde houver alternativas, elas permanecem explicitamente abertas.

Não foram executados código, parser, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise dinâmica, auditoria independente ou validação de segurança. Os cenários T110 são propostas documentais, não resultados experimentais.

## 2. E110-01 — Separação dos domínios de valor, conhecimento, aplicabilidade e operação (responde A109-01)

### 2.1 Princípio de separação

O registro de uma avaliação deverá evitar que um único campo represente simultaneamente o valor de uma proposição, o conhecimento disponível, a aplicabilidade da regra e o andamento da atividade. Propõe-se manter quatro domínios independentes:

| Domínio | Pergunta que responde | Não deve ser confundido com |
|---|---|---|
| Resultado da proposição | O que foi concluído sobre a afirmação delimitada? | Disponibilidade de evidência ou estado da tarefa |
| Estado epistêmico | O que se sabe, não se sabe ou não foi possível determinar com o material e método declarados? | Verdade/falsidade no mundo |
| Aplicabilidade | A regra/pergunta aplica-se ao escopo avaliado? | Resultado positivo ou negativo |
| Estado operacional | Em que etapa está o processo de avaliação? | Sucesso ou fracasso da proposição |

### 2.2 Domínios candidatos — sem seleção normativa

| Campo conceitual | Valores candidatos para discussão | Observação/limite |
|---|---|---|
| resultado | TRUE, FALSE, NÃO_ESTABELECIDO | NÃO_ESTABELECIDO é apenas candidato; não se decide se será valor do resultado ou será representado por outro domínio |
| conhecimento | NÃO_AVALIADO, CONHECIDO_NO_ESCOPO, INSUFICIENTE, CONTRADITÓRIO, INDETERMINADO | Rótulos candidatos; exigem definições e critérios por classe de avaliação |
| aplicabilidade | APLICÁVEL, NÃO_APLICÁVEL, INDETERMINADA | Não aplicabilidade exige justificativa e escopo |
| operação | NÃO_INICIADO, EM_ANDAMENTO, AGUARDANDO, CONCLUÍDO, INTERROMPIDO, FALHOU | Estado operacional não determina resultado lógico |

Os valores acima não são enumeração aprovada. Em especial, `UNKNOWN` e `INDETERMINADO` não devem coexistir no mesmo domínio até que o autor aprove definições distintas. Se forem sinônimos, um deverá ser retirado do domínio final; se forem distintos, a distinção precisa ser demonstrável por definição, exemplos e regras de transição.

### 2.3 Matriz de combinação candidata

| Situação | Resultado | Conhecimento | Aplicabilidade | Operação | Regra documental proposta |
|---|---|---|---|---|---|
| Avaliação ainda não começou | Sem atribuição | NÃO_AVALIADO | Ainda não determinada ou já delimitada | NÃO_INICIADO | Não inferir FALSE |
| Avaliação em curso | Sem atribuição final | INSUFICIENTE ou ainda não classificado | APLICÁVEL | EM_ANDAMENTO | Preservar estado parcial sem conclusão |
| Regra fora do escopo | Não atribuído | Não exigido para essa regra | NÃO_APLICÁVEL | CONCLUÍDO | Exigir justificativa de escopo |
| Evidência contraditória no mesmo escopo | Não estabelecer automaticamente | CONTRADITÓRIO | APLICÁVEL | CONCLUÍDO ou AGUARDANDO conforme processo | Preservar as fontes e a divergência |
| Evidência não anexada ao registro | Não inferir | INDETERMINADO ou não avaliado, conforme regra futura | APLICÁVEL | Qualquer estado compatível | Ausência no registro não prova inexistência de evidência externa |
| Proposição demonstrada por evidência identificada | TRUE candidato | CONHECIDO_NO_ESCOPO candidato | APLICÁVEL | CONCLUÍDO | Exige referência e critério de suficiência aprovado |

A matriz é ilustrativa e não exaustiva. “Sem atribuição” não deve ser serializado como FALSE, zero, string vazia ou valor implícito sem regra explícita.

**Critério de saída:** domínios mutuamente compreensíveis, tipos e valores fechados, nulabilidade, combinações permitidas/proibidas e transições especificadas; distinção explícita entre UNKNOWN e INDETERMINADO; aprovação do autor.  
**Estado:** proposta estruturada; álgebra e enumerações finais pendentes. A109-01 permanece ABERTO.

## 3. E110-02 — Envelope de evento, identidade e correlação (responde A109-02)

Propõe-se um envelope conceitual comum para eventos, sujeito a revisão:

```text
EVENTO
  event_id
  event_type
  producer_id
  producer_epoch
  subject_id
  correlation_id
  layer
  scope
  byte_range_or_position
  local_sequence
  causal_predecessors[]
  event_time
  observed_time
  recorded_time
  time_uncertainty
  evidence_reference[]
  profile_id
  profile_version
```

Os nomes são ilustrativos. `event_id` deverá identificar uma ocorrência individual, não apenas seu tipo. `subject_id` deverá identificar o objeto/unidade a que o evento se refere. `correlation_id` deverá permitir relacionar eventos de camadas diferentes sem afirmar, por si só, causalidade. `producer_epoch` é candidato para distinguir sequências após reinício.

### 3.1 Regras candidatas

1. Repetir o mesmo `event_id` com conteúdo idêntico pode ser classificado como repetição de entrega; repetir o identificador com conteúdo diferente deve gerar conflito explícito, nunca sobrescrita silenciosa.
2. Eventos de produtores distintos não podem ser ordenados causalmente apenas comparando timestamps.
3. `local_sequence` ordena eventos apenas dentro do produtor e época a que pertence, salvo regra adicional aprovada.
4. Relações causais devem ser declaradas por referências a predecessores ou mecanismo equivalente; correlação não é causalidade.
5. Lacuna de sequência, atraso, duplicata, reinício e evento fora de ordem devem possuir estados distinguíveis.
6. A associação de intervalos de octetos deve declarar convenção de limites, unidade, origem e se os extremos são inclusivos ou exclusivos.
7. Um evento sem evidência suficiente pode ser registrado como alegação/observação, mas não promovido automaticamente a evento confirmado.

### 3.2 Casos que exigem decisão

- Identidade global ou apenas local ao produtor;
- escopo de unicidade de `event_id` e política de geração;
- relação entre `subject_id`, unidade de framing e documento sintático;
- tratamento de eventos recebidos fora de ordem;
- sincronização temporal e confiança em relógios;
- política de retenção, autenticação e revogação de produtores.

**Critério de saída:** envelope versionado e regras reproduzíveis para identidade, correlação, duplicatas, concorrência, reinício, lacunas e causalidade, sem usar tempo de parede como prova isolada de ordem.  
**Estado:** envelope candidato; formato e regras finais pendentes. A109-02 permanece ABERTO.

## 4. E110-03 — Perfil de framing explícito por cenário (responde A109-03)

Cada cenário de término deverá declarar um perfil de framing. Não se presume que todos os cenários pertençam ao mesmo protocolo ou arquitetura.

| Campo por perfil/cenário | Conteúdo mínimo exigido |
|---|---|
| profile_id/version | Identificador e versão imutáveis da regra examinada |
| transporte | Tipo de fluxo e condição de término observável |
| unidade | Definição da unidade delimitada e mecanismo de delimitação |
| cardinalidade | Quantidade permitida de unidades por fluxo e documentos por unidade |
| streaming | Se a unidade/documento pode ser consumido antes do término total |
| residual | Tratamento de bytes após unidade/documento reconhecido |
| eventos | Camada emissora e escopo de cada evento de término |
| classificação | VÁLIDO, INVÁLIDO, CONDICIONAL ou NÃO_APLICÁVEL, conforme vocabulário futuro |

### 4.1 Separação de perfis

Se dois cenários pressupõem cardinalidades ou fronteiras incompatíveis, deverão ser descritos em perfis diferentes. Um cenário condicional deverá declarar exatamente a condição que o torna válido. A ausência de perfil impede classificar o cenário como aceitação normativa.

### 4.2 Matriz de cenários a completar

| Cenário | Perfil | Pré-condição | Resultado esperado |
|---|---|---|---|
| Unidade completa com transporte aberto | A declarar | Framing permite delimitação independente do transporte | Não inferir fim do transporte |
| Múltiplas unidades no fluxo | A declarar | Perfil admite cardinalidade maior que um | Identificar cada unidade sem misturar escopos |
| Transporte encerrado antes da unidade | A declarar | Unidade ainda não delimitada | Não declarar unidade completa |
| Documento sintático finalizado dentro de envelope aberto | A declarar | Documento é camada interna independente | Distinguir finalização sintática de finalização do envelope |
| Bytes residuais após unidade/documento | A declarar | Perfil define se são próxima unidade, extensão ou erro | Aplicar apenas a regra do perfil |

**Critério de saída:** cada cenário possui perfil, pré-condições, cardinalidade, camada e resultado esperado; nenhum cenário é declarado universal sem fundamento.  
**Estado:** matriz parametrizada proposta; perfis não escolhidos. A109-03 permanece ABERTO.

## 5. E110-04 — Registro de evidência por fonte e agregação por escopo (responde A109-04)

Propõe-se separar o registro de cada fonte da avaliação agregada. A agregação não deve apagar divergências nem converter ausência documental em inexistência do fenômeno.

### 5.1 Registro mínimo por fonte

| Campo | Finalidade |
|---|---|
| evidence_id | Identidade da peça/fonte consultada |
| source_identity | Emissor, repositório ou origem identificável |
| acquisition | Quando e como foi obtida, com limitações |
| claim_scope | Proposição, população/universo, local e período a que responde |
| method | Método de observação, medição ou inferência |
| quality_limits | Limitações, incerteza, cobertura e possíveis vieses |
| independence | Relação conhecida com outras fontes |
| content_integrity | Identificador/hash quando efetivamente calculado e método declarado |
| relevance | Relação explícita com a proposição avaliada |

### 5.2 Vocabulário de ausência e conflito

| Estado candidato | Significado restrito | Não autoriza concluir |
|---|---|---|
| NÃO_ANEXADA | A peça não está anexada ao registro atual | Que a peça inexiste |
| NÃO_LOCALIZADA | A busca declarada não a encontrou | Que não existe em outras fontes |
| AUSENTE_NO_CONJUNTO_CONSULTADO | A peça não consta do conjunto explicitamente consultado | Ausência no mundo |
| INSUFICIENTE | O material não satisfaz o critério declarado | Falsidade da proposição |
| CONTRADIÇÃO_NO_MESMO_ESCOPO | Fontes incompatíveis respondem à mesma proposição, período e universo | Que qualquer uma seja automaticamente falsa |
| ESCOPO_DIVERGENTE | Fontes tratam de períodos, populações ou definições diferentes | Contradição lógica |

### 5.3 Agregação

Uma avaliação agregada deverá declarar: conjunto de fontes incluídas; regra de seleção; critério de suficiência específico à classe de proposição; tratamento de independência; compatibilidade dos escopos; divergências preservadas; e limitações. A regra de suficiência não será universal por padrão: deve ser justificada pelo tipo de proposição e pelo risco de erro.

Uma proposição TRUE/FALSE pode ter fundamento válido que não esteja anexado à consulta corrente. Nesse caso, o registro deverá apontar a referência probatória efetivamente usada ou declarar a limitação; não deverá bloquear/reclassificar automaticamente apenas porque uma cópia não foi anexada ao mesmo registro.

**Critério de saída:** política aprovada para registro individual e agregado, suficiência por classe, compatibilidade de escopos e vocabulário de ausência, com exemplos de conflito real e aparente.  
**Estado:** estrutura proposta; critérios de suficiência e agregação pendentes. A109-04 permanece ABERTO.

## 6. E110-05 — Níveis formais de comparação e relação de equivalência (responde A109-05)

Propõe-se separar três objetos de comparação, sem assumir que todos receberão o nome matemático “equivalência”:

| Nível | Objeto comparado | Questão |
|---|---|---|
| Igualdade de saída | Registros/saídas concretas | Os campos selecionados são exatamente iguais? |
| Equivalência comportamental | Respostas observáveis a entradas/traços sob perfil declarado | O comportamento relevante coincide segundo uma relação definida? |
| Equivalência de execução | Execuções completas em ambientes e escalonamentos descritos | As diferenças de ambiente/ordem preservam as propriedades exigidas? |

### 6.1 Ficha obrigatória para a relação escolhida

- conjunto/domínio de objetos comparáveis;
- escopo, perfil e versão;
- entradas consideradas iguais ou comparáveis;
- observáveis obrigatórios e sua ordem;
- campos normalizados e função de normalização;
- campos excluídos e justificativa;
- efeitos laterais incluídos ou excluídos;
- tratamento de falhas, timeouts, interrupções e saídas parciais;
- propriedades formais exigidas pela categoria da relação;
- exemplos positivos e negativos.

Se for adotada uma relação de equivalência no sentido matemático, deverá demonstrar reflexividade, simetria e transitividade no domínio declarado. Se for escolhida outra relação, como refinamento ou conformidade, deverá receber definição e nome compatíveis. Não se poderá chamar uma relação de equivalência apenas por conveniência terminológica.

Normalização não pode remover ordem, offsets, diagnósticos ou efeitos laterais que o contrato venha a declarar semanticamente observáveis. Toda exclusão deve ter justificativa verificável.

**Critério de saída:** relação tipada, versionada e formalmente caracterizada, com exemplos e propriedades aplicáveis demonstradas antes de qualquer alegação de determinismo.  
**Estado:** níveis e ficha propostos; relação final não escolhida. A109-05 permanece ABERTO.

## 7. E110-06 — Catálogo versionado de requisitos e método de cobertura (responde A109-06)

Propõe-se criar um catálogo de requisitos separado das matrizes de teste. Cada requisito deverá possuir identificador estável, origem, versão, escopo, prioridade, estado e critério de verificação.

| Campo do requisito | Conteúdo |
|---|---|
| requirement_id | Identificador único e persistente |
| source_ref | Caderno, seção, item e versão de origem |
| statement | Enunciado atômico e verificável |
| scope/profile | Escopo e perfil aplicável |
| priority | Prioridade com justificativa |
| verification_method | Inspeção, análise, teste ou combinação |
| acceptance_criterion | Condição observável de aprovação |
| status | Proposto, aprovado, implementado, verificado, bloqueado ou revogado |
| dependencies | Requisitos e decisões dos quais depende |

### 7.1 Cobertura

A cobertura deverá declarar o denominador (requisitos incluídos), numerador (requisitos verificados segundo critério aceito), itens excluídos, justificativas, lacunas e versão do catálogo. “Coberto” não significa necessariamente “aprovado”: inspeção documental, teste executado e validação independente são evidências de naturezas diferentes.

Interações entre limites de bytes, profundidade, tokens, memória, tempo, EOF, sintaxe, framing e precedência deverão ser tratadas por estratégia explicitada. Técnicas de pares, classes de equivalência ou seleção dirigida por risco podem ser avaliadas, mas nenhuma será presumida suficiente sem justificativa e análise das interações relevantes.

**Critério de saída:** catálogo versionado e rastreável; relatório reproduzível de cobertura com denominador, numerador, exclusões e lacunas; classificação do tipo de evidência de verificação.  
**Estado:** modelo de catálogo proposto; IDs, cobertura e método ainda não aprovados. A109-06 permanece ABERTO.

## 8. E110-07 — Trilha histórica com causalidade, ramificações e tempos distintos (responde A109-07)

Propõe-se distinguir três relações temporais e causais:

- **precedência causal:** um evento depende causalmente de outro, segundo regra declarada;
- **referência documental:** um evento cita outro sem afirmar causalidade;
- **substituição/correção:** um novo evento corrige ou substitui uma afirmação anterior, preservando a anterior e explicando o vínculo.

Um evento poderá ter múltiplos predecessores. Trilhas concorrentes poderão formar ramificações; a convergência deverá registrar explicitamente quais ramos foram considerados. Não se deve impor uma ordem total quando os dados sustentam apenas ordem parcial.

### 8.1 Tempos

| Tempo conceitual | O que registra |
|---|---|
| Tempo do evento | Quando a ocorrência teria acontecido, segundo fonte e incerteza declaradas |
| Tempo de observação/aquisição | Quando a ocorrência ou evidência foi observada/adquirida pelo sistema |
| Tempo de registro | Quando a informação foi inserida na trilha documental |

Os tempos podem divergir. Timestamp sem fonte confiável não prova ordem causal. Ausência de timestamp não elimina a possibilidade de registrar evento, mas exige marcar a limitação e não inventar precisão.

### 8.2 Autoridade e integridade

Autoria declarada, autenticação, autorização, integridade e confiança temporal são propriedades distintas. Uma futura política deverá declarar mecanismo, escopo, período de validade, revogação e limitações. A revogação de uma chave ou autoridade não determina, sem política explícita, o destino de todos os registros históricos anteriores.

**Critério de saída:** modelo de trilha que represente múltiplos predecessores, forks, correções, referências não causais, três tempos e limitações de autoridade; garantias de integridade/autenticidade somente após mecanismo escolhido e testado.  
**Estado:** modelo conceitual proposto; política e mecanismo pendentes. A109-07 permanece ABERTO.

## 9. E110-08 — Relações tipadas e regras de composição no grafo (responde A109-08)

Propõe-se que cada tipo de aresta possua contrato próprio. Não se presume que todas as relações sejam transitivas nem que possam ser combinadas livremente.

| Campo da aresta | Definição exigida |
|---|---|
| edge_id | Identidade da relação/afirmação |
| relation_type | Tipo controlado da relação |
| source_node/version | Nó de origem e versão exata |
| target_node/version | Nó de destino e versão exata |
| direction | Direção semântica |
| scope/time | Escopo e validade temporal |
| evidence/status | Fundamento e estado de confirmação |
| composition_rule | Se e como pode compor com outra relação |
| revocation_effect | Efeito de revogação/substituição, se aplicável |

### 9.1 Composição e ciclos

Uma relação “depende de” não poderá ser composta automaticamente com “verifica”, “é citado por”, “substitui” ou “revoga”. A composição deverá ser definida por pares de tipos de aresta e por escopo. Ciclos deverão ser classificados por tipo de relação; a existência de ciclo não será universalmente erro nem universalmente permitida.

Resultados de impacto deverão distinguir: impacto confirmado por caminho válido; impacto potencial; impacto indeterminado por lacuna/conflito; e ausência de caminho encontrado no snapshot. A última categoria não prova ausência de dependência fora do snapshot.

**Critério de saída:** catálogo de relações e regras de composição aprovados; algoritmo reproduzível para ciclos, versões, revogação e caminho explicativo; identificação do snapshot e das arestas usadas.  
**Estado:** modelo de arestas proposto; semântica e algoritmo pendentes. A109-08 permanece ABERTO.

## 10. E110-09 — Modelo temporal e transições de estado (responde A109-09)

Propõe-se manter separadas validade, observação e registro para qualquer atribuição contextual de estado. Cada atribuição deverá identificar entidade, dimensão, escopo, autor/autoridade, fonte, versão do vocabulário e justificativa.

### 10.1 Campos temporais candidatos

- `valid_time`: intervalo em que a afirmação/estado é declarado válido;
- `observed_time`: instante/intervalo em que foi observado ou conhecido pelo registrador;
- `recorded_time`: instante em que foi registrado no histórico;
- incerteza, fuso, fonte do relógio e qualidade temporal de cada campo.

Os nomes são ilustrativos. Um estado pode ser registrado depois do período ao qual se refere. O registro tardio não deverá sobrescrever a visão histórica do que era conhecido anteriormente.

### 10.2 Estados e divergências

Estados de dimensões diferentes podem coexistir. Duas atribuições incompatíveis na mesma dimensão não devem ser descartadas: devem permanecer individualizadas por autor, escopo, período e evidência até resolução por processo explícito. A resolução cria novo registro, preservando as afirmações anteriores.

Uma futura máquina de estados deverá especificar transições permitidas, condições de entrada/saída, autoridade, reabertura, estados terminais e eventos que invalidam ou suspendem uma conclusão. Não se define precedência global por esta errata.

**Critério de saída:** esquema temporal que permita reconstruir validade, conhecimento e registro; processo de resolução de divergências; máquina de estados por dimensão aprovada e testável.  
**Estado:** modelo temporal proposto; transições e governança pendentes. A109-09 permanece ABERTO.

## 11. E110-10 — Matriz de rastreabilidade para cenários e proveniência (responde A109-10)

Propõe-se uma matriz única de rastreabilidade com ligações bidirecionais entre cenário, requisito, achado, decisão, seção-fonte, perfil e evidência. Um cenário sem requisito identificado poderá permanecer como exploração, mas não contará como cobertura formal.

| Campo | Conteúdo mínimo |
|---|---|
| scenario_id | Identificador estável do cenário |
| scenario_status | Ideia, especificado, fixture, executado, bloqueado ou invalidado |
| finding_id | Achado relacionado |
| requirement_id | Requisito do catálogo |
| decision_id | Decisão normativa relacionada, se houver |
| source_ref | Caderno/seção/linhas e versão |
| profile/layer | Perfil e camada examinados |
| preconditions/input | Pré-condições e entrada exata |
| oracle | Resultado esperado por domínio/camada |
| execution_evidence | Ambiente, data, artefato e resultado real, somente após execução |

### 11.1 Tratamento dos cenários anteriores

T106-01 a T106-10 e T108-01 a T108-10 não serão declarados cobertos apenas por referência nominal. Antes de construir a matriz, será necessário recuperar as definições originais de cada cenário nos cadernos correspondentes e associá-las ao catálogo de requisitos. Se uma definição não puder ser recuperada, a lacuna deverá ser registrada; não se reconstruirá conteúdo por suposição.

T109-01 a T109-10 e T110-01 a T110-10 são cenários documentais novos, não fixtures. Cada um deverá receber requisito e oráculo antes de ser promovido a cenário de aceitação executável.

### 11.2 Proveniência

Para cada afirmação histórica material, registrar, quando efetivamente disponível: repositório, branch/ref consultado, commit completo, caminho, seção/linhas, SHA do blob retornado, digest independente dos bytes (somente se calculado com algoritmo declarado), data de aquisição e limitações. SHA de commit, SHA de blob e digest independente não são intercambiáveis. A URL de `main` é referência mutável e não substitui snapshot por commit.

A recuperação atual de um caminho confirma apenas que o arquivo existe e foi recuperado naquele momento; não prova completude do histórico nem autenticidade/autoria de todo o conteúdo.

**Critério de saída:** matriz bidirecional completa para os cenários incluídos; lacunas históricas explícitas; snapshots e digests apenas quando efetivamente obtidos.  
**Estado:** estrutura de rastreabilidade proposta; recuperação integral e execução pendentes. A109-10 permanece ABERTO.

## 12. Quadro de decisões reservadas ao autor

| ID | Decisão | O que precisa ser escolhido ou confirmado | Estado |
|---|---|---|---|
| D110-01 | Domínios de avaliação | Tipos, valores, UNKNOWN/INDETERMINADO, nulabilidade e combinações | RESERVADA AO AUTOR |
| D110-02 | Eventos | Envelope, unicidade, produtor, correlação, causalidade e sequência | RESERVADA AO AUTOR |
| D110-03 | Framing | Perfis, cardinalidade, streaming e bytes residuais | RESERVADA AO AUTOR |
| D110-04 | Evidência | Critérios por classe, independência, agregação e conflito | RESERVADA AO AUTOR |
| D110-05 | Comparação | Igualdade, equivalência comportamental ou outra relação | RESERVADA AO AUTOR |
| D110-06 | Cobertura | Catálogo, estratégia de combinação e critérios de verificação | RESERVADA AO AUTOR |
| D110-07 | Trilha | Causalidade, autoridade, tempos, correção e revogação | RESERVADA AO AUTOR |
| D110-08 | Grafo | Tipos de aresta, composição, ciclos e alcance de impacto | RESERVADA AO AUTOR |
| D110-09 | Estados | Modelo temporal, transições, divergências e reabertura | RESERVADA AO AUTOR |
| D110-10 | Proveniência | Snapshot, retenção, digest e matriz de rastreabilidade | RESERVADA AO AUTOR |

Este quadro não exige resposta imediata. Nenhuma alternativa é escolhida por inferência.

## 13. Matriz de correspondência dos achados A109

| Achado | Resposta documental | Limite que permanece |
|---|---|---|
| A109-01 | Seção 2: separação de quatro domínios e matriz candidata | Enumerações e álgebra não aprovadas |
| A109-02 | Seção 3: envelope de evento e regras candidatas | Identidade e causalidade finais não aprovadas |
| A109-03 | Seção 4: perfil explícito por cenário | Protocolo/framing não escolhido |
| A109-04 | Seção 5: registro por fonte e agregação | Critério de suficiência depende de classe e decisão |
| A109-05 | Seção 6: níveis de comparação e axiomas | Relação final não escolhida nem demonstrada |
| A109-06 | Seção 7: catálogo e denominador de cobertura | Catálogo e método ainda não construídos/aprovados |
| A109-07 | Seção 8: causalidade, forks e tempos | Mecanismos de autenticação/integridade não escolhidos |
| A109-08 | Seção 9: arestas tipadas e composição | Algoritmo e semântica ainda não aprovados |
| A109-09 | Seção 10: validade, observação e registro | Máquina de estados não aprovada |
| A109-10 | Seção 11: matriz de cenários e proveniência | Recuperação histórica e execução ainda pendentes |

Nenhum A109 é encerrado automaticamente por esta errata. Os achados A103, A105 e A107 permanecem abertos segundo seus próprios registros.

## 14. Cenários de aceitação a detalhar — não executados

| ID | Cenário documental | Resultado esperado para futura especificação |
|---|---|---|
| T110-01 | Mesmo conceito codificado como UNKNOWN e INDETERMINADO | Exigir distinção formal ou domínio único aprovado |
| T110-02 | Eventos duplicados, concorrentes e após reinício | Distinguir identidade, correlação, época e causalidade |
| T110-03 | Cenário de EOF sem perfil de framing | Impedir classificação normativa sem pré-condições |
| T110-04 | Evidência não anexada, não localizada e contraditória em escopos distintos | Preservar as três situações sem inferência indevida |
| T110-05 | Normalização altera ordem ou diagnóstico observável | Rejeitar equivalência não autorizada |
| T110-06 | Requisito sem ID estável incluído em cobertura | Não contar no denominador formal sem catalogação |
| T110-07 | Dois ramos causais convergem com correção tardia | Preservar predecessores e tempos distintos |
| T110-08 | Caminho no grafo combina arestas não composicionais | Não propagar impacto sem regra tipada |
| T110-09 | Estado válido antes de ser observado/registrado | Reconstruir validade, conhecimento e registro separadamente |
| T110-10 | Cenário sem fonte recuperável ou snapshot | Registrar lacuna sem inventar proveniência |

Todos os T110 são cenários documentais propostos. Não são fixtures executáveis, não foram executados e não possuem resultados empíricos.

## 15. Estado real e conclusão

**Realizado documentalmente:** estrutura de resposta aos dez achados A109; separação de domínios; envelope de evento candidato; perfis de framing por cenário; registro e agregação de evidência; níveis de comparação; catálogo de requisitos; modelo causal/temporal; relações tipadas de grafo; matriz de rastreabilidade; quadro de decisões reservadas; dez cenários documentais.

**Não realizado:** aprovação do autor; congelamento normativo; implementação; seleção de protocolo ou tecnologia; criação de fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A109, A107, A105 ou A103.

**Conclusão:** o Caderno 110 converte os achados A109 em propostas organizadas e verificáveis, mas não declara as lacunas resolvidas. A arquitetura continua em fase documental e não deve ser apresentada como implementada, testada ou validada.

**Preservação:** Fórmulas 001–122, Cadernos 001–109 e o contrato matemático LP/Farkas permanecem preservados, sem renumeração, substituição ou alteração por este caderno.

**Próxima etapa recomendada:** Caderno Técnico Experimental 111 — revisão adversarial do Caderno 110, com foco em testar a coerência interna das estruturas candidatas, localizar novos pressupostos e conferir a rastreabilidade antes de qualquer decisão normativa.