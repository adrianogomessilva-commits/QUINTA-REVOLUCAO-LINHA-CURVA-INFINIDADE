# Caderno Técnico Experimental 114 — Errata controlada dos achados A113-01 a A113-10

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental controlada; proposta técnica não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 113 — Revisão adversarial do Caderno 112

## 1. Finalidade, escopo e regra de preservação

Este caderno responde, em dez blocos E114-01 a E114-10, aos dez achados A113-01 a A113-10. O objetivo é converter lacunas identificadas na revisão adversarial em contratos candidatos mais explícitos, com invariantes, casos-limite, dependências e critérios de saída verificáveis. A errata não declara que as propostas foram aprovadas pelo autor nem que constituem uma arquitetura final.

Preservam-se integralmente as Fórmulas 001–122, os Cadernos 001–113 e o contrato matemático LP/Farkas. Este documento não apaga, substitui, renumera ou reescreve registros anteriores. A autoria e a proposição permanecem atribuídas a Adriano Gomes da Silva; GPT-6 participa como apoio à pesquisa, organização e formalização.

Todas as notações, estruturas, tabelas e regras abaixo são propostas documentais. Nenhum parser, serializador, banco, grafo, mecanismo de estados ou sistema de avaliação foi implementado ou testado por este caderno.

## 2. Método e convenções

Cada bloco contém: achado respondido; objetivo; contrato candidato; invariantes; casos-limite; exemplo documental; dependências; riscos remanescentes; e critério de saída. Quando uma decisão depender de escolha normativa, matemática, arquitetural ou tecnológica do autor, ela é marcada como **DECISÃO RESERVADA**. A errata não transforma uma alternativa ilustrativa em decisão.

Os termos MUST/DEVE, MUST NOT/NÃO DEVE, SHOULD/RECOMENDA-SE e MAY/PODE são usados apenas para expressar a força pretendida de uma regra candidata dentro desta proposta. Não representam norma aprovada. O termo **indeterminado** descreve ausência de conclusão justificável; não deve ser convertido automaticamente em falso, zero, inválido ou não aplicável.

## 3. E114-01 — Álgebra transversal de estados, valores e ausência

**Responde a:** A113-01.  
**Objetivo:** impedir que estados epistêmicos, estados de ciclo de vida, validade, aplicabilidade e ausência de campo sejam misturados em um único enum ou reduzidos por coerção implícita.

### 3.1 Contrato candidato

Representar cada dimensão em seu próprio domínio tipado. Um registro pode conter, quando aplicável, campos independentes para: (a) presença do campo; (b) aplicabilidade; (c) avaliação; (d) conclusão epistêmica; (e) validade temporal; e (f) estado de ciclo de vida. A lista é estrutural e não obriga que todos os objetos possuam todas as dimensões.

| Dimensão | Valores ilustrativos | O que não significa |
|---|---|---|
| Presença | PRESENTE, AUSENTE, OMITIDO | AUSENTE não significa zero ou falso |
| Aplicabilidade | APLICÁVEL, NÃO_APLICÁVEL, INDETERMINADA | NÃO_APLICÁVEL não é estado operacional |
| Avaliação | NÃO_AVALIADO, EM_AVALIAÇÃO, AVALIADO | NÃO_AVALIADO não significa resultado negativo |
| Conclusão | CONFIRMADO, REFUTADO, INDETERMINADO, NÃO_ESTABELECIDO | INDETERMINADO não equivale a CONFIRMADO ou REFUTADO |
| Validade | VIGENTE, EXPIRADO, SUSPENSO, NÃO_DETERMINADO | VIGENTE não certifica verdade material |
| Ciclo de vida | RASCUNHO, PROPOSTO, APROVADO, REVOGADO, ARQUIVADO | APROVADO não elimina incerteza epistêmica |

Os valores da tabela são candidatos, não vocabulário definitivo. UNKNOWN poderá ser mantido como alias de interoperabilidade apenas se o autor aprovar uma correspondência inequívoca; não se presume que UNKNOWN, INDETERMINADO e NÃO_ESTABELECIDO sejam sinônimos.

### 3.2 Invariantes e combinações

- Cada valor deve declarar seu namespace/dimensão; valores de dimensões diferentes não podem ser comparados como se pertencessem ao mesmo domínio.
- Ausência de campo, null explícito, string vazia, zero, false e valor desconhecido devem permanecer distinguíveis na representação.
- Uma combinação incompatível deve gerar erro tipado ou estado de inconsistência explícito; nunca deve ser corrigida silenciosamente.
- A transição de ciclo de vida não pode apagar a conclusão epistêmica anterior nem alterar retroativamente a validade sem evento e justificativa registrados.
- A agregação de estados deve preservar indeterminação e conflito; não é permitido escolher automaticamente o valor mais conveniente.

### 3.3 Casos-limite e exemplo

Exemplo meramente ilustrativo: uma alegação pode ser APLICÁVEL, AVALIADA, INDETERMINADA, VIGENTE e PROPOSTA. Isso não é contraditório por si só, pois cada valor responde a uma pergunta diferente. Já marcar o mesmo campo simultaneamente como PRESENTE e AUSENTE na mesma versão e no mesmo escopo deve ser rejeitado ou explicitamente representado como conflito de dados.

Casos a especificar: campo omitido por versão antiga; campo explicitamente null; enum desconhecido recebido de versão futura; objeto não aplicável e ainda não avaliado; conclusão revogada com histórico preservado; e duas fontes que sustentam conclusões incompatíveis.

**Dependências:** E114-02, E114-03, E114-07 e E114-10.  
**Riscos remanescentes:** vocabulário final, precedência entre estados e política de compatibilidade permanecem decisões do autor.  
**Critério de saída:** catálogo versionado de dimensões e valores; matriz de combinações válidas, inválidas e indeterminadas; exemplos de ida e volta sem perda; política explícita para enums desconhecidos; aprovação do autor. Até lá, A113-01 permanece ABERTO.

## 4. E114-02 — Identidade lógica, versão, ocorrência e conteúdo

**Responde a:** A113-02.  
**Objetivo:** impedir colisões e referências ambíguas, separando a continuidade conceitual de um objeto da versão concreta e dos bytes que a representam.

### 4.1 Modelo candidato de identidade

Adotar, sujeito à decisão do autor, quatro identificadores conceitualmente distintos:

1. **ID lógico:** identifica a entidade ao longo de sua história, sem afirmar que seu conteúdo nunca muda.
2. **ID de versão:** identifica uma revisão imutável dentro da história daquela entidade.
3. **Digest de conteúdo:** identifica bytes ou conteúdo canonicalizado sob algoritmo e versão declarados; não substitui o ID lógico.
4. **ID de ocorrência:** identifica a aparição de uma entidade em um evento, documento, execução ou contexto específico.

Cada identificador deve declarar tipo, namespace, emissor/autoridade, escopo de unicidade, versão do esquema e regra de não reutilização. A política de geração — UUID, identificador hierárquico, conteúdo endereçado ou outra — é **DECISÃO RESERVADA**.

### 4.2 Invariantes

- Um ID lógico não pode ser usado como se fosse digest ou ID de versão.
- Uma versão publicada é imutável; correções criam nova versão ligada à anterior por relação tipada.
- Um digest só é comparável quando algoritmo, entrada, canonicalização e escopo são compatíveis.
- Fork, merge, cópia e migração preservam a proveniência e declaram se criam nova entidade lógica, nova versão ou nova ocorrência.
- Referência quebrada, colisão ou emissor não reconhecido não deve ser resolvido por aproximação textual.
- IDs históricos não são reutilizados, mesmo após revogação ou arquivamento.

### 4.3 Casos-limite e exemplo

Exemplo documental: `logical_id = L-42`, `version_id = L-42/V3`, `content_digest = SHA-256:<digest>`, `occurrence_id = EVT-9/ITEM-2`. Os identificadores são ilustrativos e não instituem um padrão. Se uma cópia do mesmo conteúdo for incorporada a outro evento, poderá manter o digest, mas terá outra ocorrência. Se o conteúdo for revisado, terá nova versão e, normalmente, novo digest.

Devem ser tratados: colisão de namespace; importação de ID externo; merge de duas histórias; fork divergente; objeto sem emissor verificável; digest calculado sobre bytes não canonicalizados; e migração entre esquemas.

**Dependências:** E114-03, E114-04, E114-06, E114-09 e E114-10.  
**Riscos remanescentes:** escolha de algoritmo, autoridade de emissão, política de merge e identidade entre versões não pode ser inferida apenas da documentação atual.  
**Critério de saída:** catálogo de tipos de identidade; regra de escopo e não reutilização; exemplos aprovados de revisão/fork/merge/cópia/migração; compatibilidade documentada com IDs anteriores. A113-02 permanece ABERTO.

## 5. E114-03 — Serialização canônica e preservação semântica

**Responde a:** A113-03.  
**Objetivo:** definir o que precisa ser preservado na conversão entre representação interna, bytes, armazenamento e leitura, sem antecipar a escolha de formato tecnológico.

### 5.1 Camadas separadas

Distinguir: (a) modelo semântico tipado; (b) formato de intercâmbio; (c) codificação de bytes; (d) canonicalização para comparação/digest; e (e) apresentação humana. Uma representação visual ou exportação legível não deve ser tratada automaticamente como fonte canônica.

### 5.2 Regras candidatas

- Declarar formato e versão do esquema em cada documento interoperável.
- Declarar codificação de caracteres e política Unicode; normalização não pode ocorrer implicitamente se alterar bytes ou identificadores.
- Definir gramática numérica: inteiros, decimais, expoentes, precisão, limites, sinal, valores não finitos e arredondamento.
- Definir tratamento de chaves duplicadas, campos desconhecidos, ordem de campos, escapes, strings vazias, null e campos omitidos.
- Definir representação temporal com escala, precisão, offset/fuso e convenção para limites de intervalo.
- Definir se o digest se aplica aos bytes originais, aos bytes canonicalizados ou a uma estrutura semântica; registrar algoritmo e versão.
- O round-trip deve preservar todas as distinções semânticas declaradas como relevantes; quando isso não for possível, a conversão deve sinalizar perda ou falhar.

### 5.3 Equivalências distintas

| Relação | Pergunta | Não autoriza concluir |
|---|---|---|
| Igualdade de bytes | Os bytes são idênticos? | Que os objetos têm o mesmo significado em todos os esquemas |
| Igualdade canonicalizada | A canonicalização declarada produz a mesma sequência? | Que a canonicalização é correta ou universal |
| Equivalência semântica | Os objetos representam o mesmo conteúdo segundo regras tipadas? | Que suas origens ou proveniências são iguais |
| Compatibilidade de esquema | Um leitor consegue interpretar a versão? | Que não houve perda de informação |

### 5.4 Casos-limite e exemplo

Exemplo: `0`, `0.0`, `-0`, `null`, campo omitido e string `"0"` não devem ser colapsados sem regra explícita do tipo. Duas strings visualmente iguais podem ter sequências Unicode diferentes. Duas datas com o mesmo instante e offsets diferentes podem ser temporalmente equivalentes, mas não byte a byte iguais. Chaves duplicadas devem ter comportamento definido — preferencialmente rejeição explícita na ausência de regra aprovada.

**Dependências:** E114-01, E114-02, E114-05 e E114-09.  
**Riscos remanescentes:** formato, algoritmo de canonicalização, limites numéricos e regras de interoperabilidade são decisões reservadas.  
**Critério de saída:** especificação versionada; vetores de exemplo canônico/não canônico; política de rejeição; casos de round-trip para todos os tipos centrais; testes descritos, mas não alegados como executados; aprovação do autor. A113-03 permanece ABERTO.

## 6. E114-04 — Proveniência, linhagem e propagação de revisão

**Responde a:** A113-04.  
**Objetivo:** representar como uma alegação, evidência, conclusão, requisito ou artefato deriva de outros elementos, preservando distinções entre integridade, autenticidade, autoridade, independência e verdade.

### 6.1 Relações candidatas de linhagem

Definir relações tipadas, potencialmente incluindo: DERIVADO_DE, CITA, COPIA, REVISA, CONTESTA, RETRATA, SUBSTITUI, CORROBORA, CONTRADIZ e DEPENDE_METODOLOGICAMENTE_DE. A lista é candidata e precisa de definição formal individual; relações não devem ser inferidas por semelhança de texto.

Cada relação deve conter: sujeito e objeto versionados; tipo; autor/emissor; tempo de registro; intervalo de validade quando aplicável; justificativa; evidência de suporte; estado; e referência à versão do esquema.

### 6.2 Dimensões de confiança separadas

Não condensar em um único escore automático: autenticidade do artefato, integridade dos bytes, competência da fonte, autoridade institucional, independência em relação a outras fontes, qualidade metodológica, atualidade e força probatória. Assinatura digital pode apoiar integridade/autoria técnica, mas não prova que a alegação é verdadeira.

### 6.3 Propagação sem apagamento

Quando uma fonte é corrigida, contestada ou retratada, os elementos derivados devem receber um evento de revisão/avaliação pendente. A propagação deve percorrer relações de dependência tipadas, registrar o caminho e preservar a conclusão anterior como histórico. Não se deve apagar automaticamente todos os descendentes nem declarar todos falsos: a consequência depende do papel da fonte e da existência de suporte independente.

### 6.4 Casos-limite e exemplo

Se três relatórios reproduzem a mesma fonte primária, não constituem automaticamente três evidências independentes. Se a fonte primária é retratada, os relatórios derivados exigem reavaliação; a retratação não apaga que foram publicados nem prova, sozinha, a falsidade de cada conclusão. Uma cópia byte a byte autêntica pode conter informação incorreta.

**Dependências:** E114-02, E114-05, E114-06, E114-08 e E114-10.  
**Riscos remanescentes:** definição de autoridade, independência e suficiência depende do domínio e não deve ser automatizada sem critérios aprovados.  
**Critério de saída:** catálogo formal de relações; política de linhagem e propagação por tipo; exemplos de correção, retratação, duplicação e dependência; distinção entre integridade e verdade; aprovação do autor. A113-04 permanece ABERTO.

## 7. E114-05 — Modelo temporal, causalidade e snapshots reproduzíveis

**Responde a:** A113-05.  
**Objetivo:** impedir que horário de chegada, ocorrência, registro e validade sejam confundidos e permitir reconstruir o que era conhecido e considerado vigente em determinado recorte.

### 7.1 Campos temporais candidatos

Separar, quando aplicável: `occurred_at` (ocorrência declarada), `observed_at` (observação), `recorded_at` (registro no sistema), `valid_from` e `valid_until` (validade no domínio), e `processed_at` (processamento). Cada campo deve indicar fonte do relógio, precisão, escala e incerteza. Não se presume que todos sejam conhecidos.

### 7.2 Regras candidatas

- A ordem de chegada não prova ordem causal.
- Relações causais devem ser explicitadas por dependência, sequência confiável ou evidência; timestamps isolados não bastam quando relógios podem divergir.
- Intervalos devem declarar convenção de fronteira; intervalos semiabertos são uma opção candidata, não decisão tomada.
- Evento tardio ou correção retroativa cria nova versão/evento de revisão; não reescreve silenciosamente o snapshot histórico.
- Um snapshot deve registrar instante/intervalo consultado, política temporal, conjunto de versões e corte de conhecimento utilizado.
- Eventos sem ordenação justificável permanecem parcialmente ordenados ou incomparáveis; não se inventa uma sequência total.

### 7.3 Casos-limite e exemplo

Um documento pode ter sido válido no domínio entre duas datas, mas só ter sido recebido posteriormente. Uma consulta “o que era válido em T?” pode produzir resposta diferente de “o que se sabia em T?”. Essas perguntas exigem eixos distintos. Eventos com relógios divergentes podem ser causalmente ordenados por dependência explícita, mesmo que os timestamps aparentem outra ordem; sem evidência suficiente, a relação fica indeterminada.

Devem ser especificados: leap seconds, horário de verão histórico, fusos desconhecidos, precisão desigual, intervalo aberto, sobreposição de validade, relógio retrocedendo, eventos duplicados e correção de timestamp.

**Dependências:** E114-02, E114-03, E114-04, E114-06, E114-07 e E114-10.  
**Riscos remanescentes:** escala temporal, política de precisão, precedência e reconstrução histórica são decisões reservadas.  
**Critério de saída:** modelo temporal versionado; convenção de intervalos; regras de causalidade parcial e evento tardio; exemplos de snapshots por tempo de validade e tempo de conhecimento; política de reprocessamento. A113-05 permanece ABERTO.

## 8. E114-06 — Semântica de relações, composição de grafo e limites

**Responde a:** A113-06.  
**Objetivo:** impedir inferências transitivas sem autorização semântica e definir como tipos de aresta, incerteza, validade e evidência interagem.

### 8.1 Contrato de aresta candidato

Cada aresta deve declarar: ID e versão; tipo de relação; nó de origem e destino versionados; origem direta ou inferida; escopo; validade temporal; evidência/proveniência; estado; incerteza, quando aplicável; e regra de composição associada. Aresta inferida deve apontar para as arestas e regras que a produziram.

### 8.2 Matriz de composição

Para cada par ordenado de tipos de relação, definir uma saída entre: COMPOSIÇÃO_PERMITIDA, COMPOSIÇÃO_PROIBIDA, COMPOSIÇÃO_CONDICIONAL ou INDETERMINADA. Não presumir transitividade universal. A composição condicional deve declarar pré-condições, domínio, limites e regra de propagação de incerteza.

### 8.3 Ciclos, multiarestas e recursos

Declarar política para ciclos por tipo de relação; distinguir ciclo real, referência recursiva e ciclo de inferência. Multiarestas não devem ser colapsadas quando diferirem em evidência, validade ou proveniência. Consultas devem declarar limites de profundidade, nós, arestas, tempo e memória; atingir limite produz resultado parcial/bloqueado, não conclusão de inexistência.

### 8.4 Casos-limite e exemplo

Se A está relacionado a B por “cita” e B a C por “contradiz”, não se pode inferir automaticamente uma relação entre A e C. Se duas arestas ligam os mesmos nós, mas uma foi retratada e outra permanece vigente, o snapshot deve preservar a diferença. Um caminho com uma aresta indeterminada não deve produzir conclusão certa sem regra de propagação aprovada.

**Dependências:** E114-02, E114-04, E114-05, E114-07 e E114-10.  
**Riscos remanescentes:** catálogo final, álgebra de composição, semântica de pesos e tratamento quantitativo da incerteza exigem decisão do autor e, posteriormente, fundamentação por domínio.  
**Critério de saída:** catálogo formal de relações; matriz de composição; política de ciclos/multiarestas; algoritmo ou procedimento de consulta especificado; limites de recursos e explicação de caminhos; aprovação do autor. A113-06 permanece ABERTO.

## 9. E114-07 — Invariantes globais entre máquinas de estado

**Responde a:** A113-07.  
**Objetivo:** preservar máquinas de estado por dimensão, mas impedir que transições localmente válidas formem um conjunto global impossível.

### 9.1 Separação entre máquinas locais e contrato global

Cada máquina local conserva seu domínio, eventos e transições. Um contrato global declara invariantes que atravessam dimensões, pré-condições para operações compostas e consequências de conflito. O contrato global não deve apagar a independência semântica das dimensões.

### 9.2 Invariantes candidatos

- Uma conclusão dependente de evidência retratada deve ser marcada para reavaliação, salvo se houver suporte alternativo documentado e suficiente.
- Uma verificação de requisito deve apontar para a baseline e versão do requisito efetivamente avaliadas.
- Mudança de aplicabilidade pode bloquear novas avaliações, mas não apaga resultados históricos obtidos sob a aplicabilidade anterior.
- Uma transição composta deve ser atômica ou possuir mecanismo explícito de compensação e registro de estado intermediário.
- Conflito entre máquinas não deve ser resolvido por precedência implícita; deve produzir bloqueio ou estado de conflito tipado.
- Aprovação administrativa não pode ser convertida automaticamente em confirmação epistêmica.

### 9.3 Operações compostas

Especificar para cada operação: evento iniciador; máquinas afetadas; pré-condições; ordem lógica; ponto de confirmação; falhas possíveis; compensação; estado parcial permitido; e trilha de auditoria. A escolha entre transação atômica, saga ou outro modelo é **DECISÃO RESERVADA**.

### 9.4 Casos-limite e exemplo

Se uma evidência é retratada durante uma operação de aprovação, o contrato deve determinar se a operação é abortada, suspensa ou concluída com pendência explícita. Se uma baseline muda enquanto um teste está em andamento, o resultado deve permanecer ligado à baseline inicial e não pode ser atribuído à nova versão.

**Dependências:** E114-01, E114-04, E114-05, E114-06, E114-08 e E114-10.  
**Riscos remanescentes:** política de concorrência, atomicidade, compensação e autoridade de resolução dependem da arquitetura futura.  
**Critério de saída:** matriz de invariantes globais; catálogo de transições compostas; cenários de concorrência/revogação/mudança de baseline; regra de bloqueio e reabertura; aprovação do autor. A113-07 permanece ABERTO.

## 10. E114-08 — Cadeia requisito–alegação–evidência–oráculo–observação

**Responde a:** A113-08.  
**Objetivo:** conectar cobertura e comparabilidade sem permitir que evidência parcial, dependente ou incerta seja promovida silenciosamente a cobertura integral.

### 10.1 Cadeia tipada

Representar explicitamente a cadeia: requisito versionado → alegação delimitada → evidência identificada → regra/oráculo de avaliação → observação registrada → avaliação resultante. Cada ligação deve indicar escopo, versão, direção, justificativa, dependências e incerteza. Um elemento pode relacionar-se a vários elementos, sem presumir correspondência um-para-um.

### 10.2 Cobertura candidata

| Estado de cobertura | Significado proposto |
|---|---|
| NÃO_COBERTO | Não há evidência aplicável suficiente associada |
| PARCIAL | Parte delimitada do requisito possui suporte |
| COBERTO | Critérios aprovados foram satisfeitos para o escopo declarado |
| BLOQUEADO | Avaliação impedida por dependência, conflito ou dado ausente |
| INDETERMINADO | Evidência disponível não permite conclusão justificável |

Esses estados não são percentuais. Qualquer agregação quantitativa exige denominador, regra de ponderação, tratamento de sobreposição e política de dados ausentes aprovados. Não se atribui zero a bloqueado ou indeterminado.

### 10.3 Suficiência e circularidade

A suficiência deve ser definida por classe de requisito e tipo de alegação, considerando pertinência, autenticidade, qualidade metodológica, atualidade, independência e contradições. Uma evidência não pode validar a si própria por uma cadeia circular sem fundamento independente. Oráculo é regra de avaliação, não fonte automática de verdade; sua versão e justificativa devem ser rastreáveis.

### 10.4 Casos-limite e exemplo

Se um requisito contém três atributos e a evidência sustenta apenas um, a cobertura integral é vedada; o resultado pode ser parcial se a decomposição e os critérios tiverem sido aprovados. Se duas fontes derivam da mesma origem, a dependência deve ser declarada antes de contar independência. Se o oráculo mudou, resultados anteriores continuam ligados à versão antiga.

**Dependências:** E114-01, E114-03, E114-04, E114-07, E114-09 e E114-10.  
**Riscos remanescentes:** classes de requisito, limiares de suficiência e eventual métrica agregada são decisões normativas reservadas.  
**Critério de saída:** esquema da cadeia; critérios por classe; regra de incerteza e dependência; exemplos de cobertura parcial/bloqueada/contestada; relatório reproduzível; aprovação do autor. A113-08 permanece ABERTO.

## 11. E114-09 — Manifestos de conteúdo, ambiente e avaliação

**Responde a:** A113-09.  
**Objetivo:** separar a identidade do material avaliado das condições que produziram uma observação e da interpretação que gerou uma conclusão.

### 11.1 Três manifestos relacionados

1. **Manifesto de conteúdo:** IDs e versões dos artefatos, bytes de entrada, digests, origem, cadeia de aquisição e transformações anteriores.
2. **Manifesto de ambiente/execução:** sistema operacional, arquitetura, runtime, dependências, versões, configurações, parâmetros, locale, relógio, sementes, recursos e condições relevantes.
3. **Manifesto de avaliação:** requisito, alegação, oráculo e versão, procedimento, observações brutas, avaliador, regras de interpretação, limitações e conclusão.

Os manifestos devem referenciar uns aos outros por IDs/versionamento, sem duplicação ambígua. Campos não aplicáveis ou desconhecidos devem ser marcados segundo E114-01, não omitidos silenciosamente.

### 11.2 Níveis de reprodução

- **Reprodução bit a bit:** mesmos bytes de saída sob condições declaradas.
- **Reprodução semântica:** resultados equivalentes segundo critérios semânticos versionados.
- **Repetição aproximada:** resultado dentro de tolerância previamente definida.
- **Não reproduzível com os dados disponíveis:** faltam entradas, ambiente ou parâmetros essenciais.

Não se deve alegar um nível superior ao efetivamente demonstrado. Repetir uma execução não prova que o método é correto; reproduzir bytes não prova que a interpretação é verdadeira.

### 11.3 Casos-limite e exemplo

Mesmo arquivo e digest podem produzir resultados diferentes com dependências ou parâmetros distintos. Mesmo ambiente declarado pode não ser suficiente se houver serviço externo mutável, hardware não determinístico ou fonte remota não preservada. Uma semente aleatória registrada não garante determinismo se outras fontes de entropia não forem controladas.

**Dependências:** E114-02, E114-03, E114-04, E114-05, E114-08 e E114-10.  
**Riscos remanescentes:** nível de detalhe do ambiente, coleta de dados sensíveis, disponibilidade de dependências e limites de reprodução são decisões futuras.  
**Critério de saída:** três esquemas de manifesto relacionados; campos obrigatórios por classe de execução; exemplos completos e incompletos; regra para serviços externos e não determinismo; classificação honesta do nível de reprodução; aprovação do autor. A113-09 permanece ABERTO.

## 12. E114-10 — Governança, dependências, promoção e reabertura

**Responde a:** A113-10.  
**Objetivo:** impedir que publicação documental seja confundida com aprovação, implementação, teste ou validação, e tornar explícitas as dependências entre decisões e critérios de saída.

### 12.1 Estados de maturidade separados

Adotar, como proposta, estados independentes e não automaticamente equivalentes: DOCUMENTADO; EM_REVISÃO; DECISÃO_PENDENTE_DO_AUTOR; APROVADO_PELO_AUTOR; ESPECIFICADO; IMPLEMENTADO; TESTADO; VALIDADO; AUDITADO_INDEPENDENTEMENTE; e ENCERRADO. A sequência pode não ser estritamente linear; por exemplo, um item pode ser implementado experimentalmente sem estar aprovado para uso. Cada estado exige evidência própria.

### 12.2 Promoção controlada

Uma promoção deve registrar: item; estado anterior e novo; responsável; data; versão; justificativa; evidências; critérios satisfeitos; dependências; limitações; e eventual aprovação explícita do autor. Publicar um arquivo só comprova que o arquivo foi publicado, não que seu conteúdo foi aprovado ou validado.

### 12.3 Grafo de dependências e reabertura

Critérios e decisões devem formar um grafo versionado. Se uma premissa mudar, os descendentes afetados são identificados e passam a exigir análise de impacto. Reabertura não apaga decisão anterior: registra nova revisão, motivo, alcance e estado anterior. Dependência desconhecida deve ser marcada como lacuna, não presumida inexistente.

### 12.4 Casos-limite e exemplo

Um bloco pode estar DOCUMENTADO enquanto aguarda decisão normativa; outro pode ter sido especificado, mas não implementado. Nenhum deles deve ser chamado de validado. Se a definição de identidade mudar, serialização, proveniência, grafo e manifestos podem precisar de reabertura por dependência explícita.

**Dependências:** todos os blocos E114-01 a E114-09 e todos os cadernos anteriores relevantes.  
**Riscos remanescentes:** autoridade final, quorum, processo de aprovação e critérios institucionais são decisões reservadas ao autor.  
**Critério de saída:** matriz de dependências; estados e evidências de promoção; política de reabertura; trilha de decisão; aprovação do autor. A113-10 permanece ABERTO.

## 13. Matriz de rastreabilidade A113 → E114

| Achado de origem | Resposta documental | Dependências centrais | Estado após esta errata |
|---|---|---|---|
| A113-01 | E114-01 | E114-02, 03, 07, 10 | ABERTO — proposta não aprovada/testada |
| A113-02 | E114-02 | E114-03, 04, 06, 09, 10 | ABERTO — proposta não aprovada/testada |
| A113-03 | E114-03 | E114-01, 02, 05, 09 | ABERTO — proposta não aprovada/testada |
| A113-04 | E114-04 | E114-02, 05, 06, 08, 10 | ABERTO — proposta não aprovada/testada |
| A113-05 | E114-05 | E114-02, 03, 04, 06, 07, 10 | ABERTO — proposta não aprovada/testada |
| A113-06 | E114-06 | E114-02, 04, 05, 07, 10 | ABERTO — proposta não aprovada/testada |
| A113-07 | E114-07 | E114-01, 04, 05, 06, 08, 10 | ABERTO — proposta não aprovada/testada |
| A113-08 | E114-08 | E114-01, 03, 04, 07, 09, 10 | ABERTO — proposta não aprovada/testada |
| A113-09 | E114-09 | E114-02, 03, 04, 05, 08, 10 | ABERTO — proposta não aprovada/testada |
| A113-10 | E114-10 | E114-01 a E114-09 | ABERTO — proposta não aprovada/testada |

## 14. Matriz transversal de dependências e bloqueios

| Contrato | Precisa de | Bloqueia principalmente |
|---|---|---|
| Estados e ausência (E114-01) | vocabulário e nulabilidade aprovados | serialização, cobertura, transições globais |
| Identidade (E114-02) | namespaces, versões e emissores | proveniência, grafo, manifestos |
| Serialização (E114-03) | tipos, identidade e política temporal | digests, interoperabilidade e reprodução |
| Proveniência (E114-04) | identidade e relações tipadas | suficiência, propagação e avaliação |
| Tempo (E114-05) | identidade, serialização e eventos | snapshots, grafo e estado vigente |
| Grafo (E114-06) | identidade, proveniência e tempo | inferência e consultas reproduzíveis |
| Invariantes globais (E114-07) | estados, eventos e dependências | aprovação e transações compostas |
| Cobertura/oráculos (E114-08) | requisitos, evidência e estados | métricas e conclusão de avaliação |
| Manifestos (E114-09) | identidade, serialização e tempo | alegações de reprodução |
| Governança (E114-10) | critérios e dependências dos demais | promoção, encerramento e reabertura |

Esta matriz é preliminar. Não afirma que todas as dependências possíveis foram descobertas. Alterações posteriores podem acrescentar relações e exigir revisão dos blocos afetados.

## 15. Cenários T114 — propostas documentais, não executadas

| ID | Cenário | Propriedade que deverá ser especificada |
|---|---|---|
| T114-01 | Um registro combina ausência de campo, null, UNKNOWN, NÃO_APLICÁVEL e estado operacional | Preservação de dimensões e rejeição de coerções indevidas |
| T114-02 | Fork, merge, cópia e migração de um objeto lógico com versões distintas | Identidade, não reutilização e linhagem |
| T114-03 | Serialização com Unicode equivalente, chaves duplicadas, decimal extremo e campos futuros | Canonicalização, rejeição e round-trip |
| T114-04 | Fonte primária retratada, cópias derivadas e evidências independentes | Propagação seletiva e preservação do histórico |
| T114-05 | Evento tardio, relógio divergente, validade sobreposta e snapshot histórico | Ordem parcial e distinção entre tempo de validade/conhecimento |
| T114-06 | Caminho com relações não composáveis, multiarestas e ciclo | Bloqueio de inferência transitiva indevida |
| T114-07 | Aprovação concorrente com retratação de evidência e mudança de baseline | Invariantes globais e atomicidade/compensação |
| T114-08 | Requisito parcialmente sustentado por fontes dependentes e oráculo revisado | Cobertura tipada, suficiência e versionamento |
| T114-09 | Mesmo artefato avaliado em ambientes, parâmetros e serviços externos diferentes | Manifestos e classificação de reprodução |
| T114-10 | Alteração de premissa normativa após publicação de especificação dependente | Reabertura, impacto e histórico de decisão |

**Estado dos T114:** cenários propostos para futura transformação em fixtures e testes, após decisões e especificação. Nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais associados.

## 16. Decisões explicitamente reservadas ao autor

Ficam reservadas ao autor, sem escolha unilateral neste caderno: vocabulário definitivo de estados; política de nulabilidade; formato de serialização; canonicalização e algoritmos de digest; namespaces e autoridade de emissão; semântica das relações de proveniência; critérios de confiança e suficiência; escala e convenção temporal; álgebra de composição do grafo; política de ciclos e limites; transações e concorrência; classes de requisitos e métricas de cobertura; níveis de reprodução; governança, prioridades finais e critérios de aprovação.

## 17. Estado real, limites e conclusão

**Realizado documentalmente:** recuperação integral do Caderno 113; elaboração de dez respostas candidatas E114-01 a E114-10; matriz de rastreabilidade A113→E114; matriz preliminar de dependências; dez cenários T114 propostos; registro explícito das decisões reservadas.

**Não realizado:** aprovação do autor; implementação; parser; serializador; banco de dados; execução de fixtures; testes automatizados; fuzzing; benchmark; comparação diferencial; prova formal; auditoria independente; validação computacional; validação de segurança; encerramento de qualquer A113.

**Conclusão:** esta errata torna mais explícitas as respostas documentais aos dez achados A113 e organiza suas dependências transversais. Ela não demonstra que os contratos são completos, consistentes em todas as combinações ou implementáveis sem decisões adicionais. Todos os A113-01 a A113-10 permanecem ABERTOS até que critérios de saída sejam satisfeitos com evidência adequada e as decisões reservadas sejam tomadas pelo autor.

**Preservação:** Fórmulas 001–122, Cadernos 001–113 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por este caderno.

**Próxima etapa recomendada:** Caderno Técnico Experimental 115 — revisão adversarial independente do conteúdo documental do Caderno 114, procurando contradições entre contratos, lacunas nos casos-limite, dependências omitidas e critérios de saída insuficientes. Essa próxima revisão também deverá permanecer documental até que haja autorização e condições para implementação e testes.
