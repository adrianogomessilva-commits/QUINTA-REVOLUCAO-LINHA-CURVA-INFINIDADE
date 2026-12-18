# Caderno Técnico Experimental 120 — Errata controlada dos achados A119

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata controlada documental; propostas técnicas candidatas; sem aprovação normativa, implementação ou validação computacional  
**Base imediata:** Caderno Técnico Experimental 119 — Revisão adversarial integrada do Caderno 118

## 1. Objetivo, escopo e preservação

Este caderno apresenta respostas documentais controladas aos dez achados A119-01 a A119-10. O objetivo é reduzir ambiguidades e tornar explícitas as interfaces entre serialização, estados, identidade, aquisição, temporalidade, autorização, efeitos externos, independência probatória, recuperação e auditoria.

O Caderno 119 foi recuperado do repositório e lido integralmente antes desta elaboração. As propostas abaixo não constituem decisão definitiva do autor. Onde uma escolha altera comportamento normativo, interoperabilidade, segurança, privacidade ou governança, são apresentadas alternativas e consequências, sem escolher em nome do autor.

Preservam-se Fórmulas 001–122, Cadernos 001–119 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. Este documento acrescenta uma errata; não reescreve retroativamente o Caderno 119 nem declara encerrados seus achados.

**Limite de evidência:** trabalho exclusivamente documental. Não houve implementação, execução de código, criação de fixtures executáveis, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T120 são propostas, não resultados.

## 2. Convenções desta errata

- **Contrato candidato:** regra proposta para discussão e decisão; não é requisito aprovado.
- **Invariante:** propriedade que uma implementação futura deverá preservar, caso o contrato seja aprovado.
- **Indeterminado:** informação insuficiente para concluir; não equivale a falso, zero, vazio, inexistente ou inválido.
- **Original:** sequência de bytes recebida ou adquirida, preservada sem alteração.
- **Derivado:** representação interpretada, normalizada, canonicalizada, transformada ou resumida, sempre ligada à sua origem.
- **Snapshot:** conjunto identificável e imutável de versões e parâmetros usados em uma avaliação.
- **Reabertura:** retorno controlado de item anteriormente concluído quando nova evidência ou mudança de contexto invalida pressupostos.

Os termos COMPLETO, VÁLIDO, AUTORIZADO, ÍNTEGRO, INDEPENDENTE, RECONCILIADO e AUDITADO não devem ser usados sem declarar escopo, critério, instante, evidência e autoridade da decisão.

## 3. E120-01 — Contrato candidato de serialização canônica

**Responde a:** A119-01.  
**Prioridade original:** P0.  
**Objetivo:** separar preservação do original, interpretação semântica e representação canônica destinada a comparação, digest ou assinatura.

### 3.1 Modelo de quatro camadas

| Camada | Conteúdo | Regra de preservação |
|---|---|---|
| B0 — original | bytes exatos recebidos/adquiridos | imutável; nunca sobrescrito por normalização |
| B1 — envelope de recepção | metadados de transporte, origem, instante, tamanho e método de aquisição | vinculado ao B0 e à tentativa de aquisição |
| B2 — interpretação | árvore/estrutura semântica produzida por parser identificado | registra parser, versão, perfil e avisos |
| B3 — forma canônica | serialização determinística de B2 sob perfil explícito | derivada; nunca substitui B0 |

Digest de B0 prova correspondência de bytes sob o algoritmo declarado; digest de B3 prova correspondência da forma canônica sob perfil declarado. Nenhum digest, isoladamente, prova autoria, veracidade, legitimidade da fonte ou correção semântica.

### 3.2 Elementos obrigatórios do perfil

| Elemento | Regra candidata | Questão que precisa ser decidida |
|---|---|---|
| Identificação | canonical_profile_id e versão imutável | política de versionamento e descontinuação |
| Codificação | codificação explícita; rejeitar sequência inválida ou preservar como não interpretável | codificações admitidas |
| Unicode | declarar se há normalização; nunca alterar B0 | forma normal e versão Unicode |
| Gramática | parser e gramática identificados | formatos e subconjuntos aceitos |
| Chaves | política para duplicatas; não escolher silenciosamente primeira/última | rejeitar, preservar como ambíguo ou perfil específico |
| Ordenação | ordem determinística para estruturas não ordenadas | ordenação por bytes, código ou regra semântica |
| Números | definir representação de inteiros, decimais, expoentes, sinal e limites | precisão, escala e valores especiais |
| Datas/horas | formato, fuso, precisão e semântica do instante explícitos | representação de leap seconds e precisão |
| Nulos/ausência | distinguir campo ausente, nulo explícito e valor vazio | gramática específica do domínio |
| Strings/escapes | regras únicas de escape e equivalência | política de caracteres não imprimíveis |
| Binários | codificação e comprimento explícitos | formato de transporte |
| Campos desconhecidos | preservar ou rejeitar conforme perfil, nunca descartar sem registro | compatibilidade futura |
| Limites | tamanho máximo, profundidade, quantidade de campos e expansão | limites por perfil e por recurso |

### 3.3 Invariantes candidatos

1. A mesma entrada B0, parser, versão e perfil devem produzir a mesma interpretação B2 ou a mesma classe de erro documentada.
2. A mesma B2, canonical_profile_id e versão devem produzir exatamente a mesma B3.
3. Alterar o perfil gera nova B3, sem modificar B0 ou apagar B2 anterior.
4. Assinatura ou digest sempre declara camada, algoritmo, parâmetros e versão cobertos.
5. Entrada ambígua não pode ser canonicalizada como se fosse inequívoca.
6. Falha de parsing não autoriza descartar o original.

### 3.4 Casos-limite e riscos remanescentes

Casos a especificar: chaves duplicadas; Unicode visualmente equivalente; números fora de faixa; decimal com escalas distintas; datas sem fuso; timestamps com precisão divergente; valores especiais; campos desconhecidos; documentos truncados; entradas excessivamente profundas; múltiplas representações de um mesmo valor.

**Dependências:** E120-02 para estados; E120-03 para IDs; E120-04 para manifestos; E120-08 para linhagem e evidência.  
**Critério de saída:** perfil canônico versionado, gramática e regras completas, vetores de referência positivos/negativos, comportamento de ambiguidades e decisão expressa do autor. Até lá, canonicalização permanece NÃO ESPECIFICADA para fins de conformidade.

## 4. E120-02 — Vocabulário multidimensional e composição de estados

**Responde a:** A119-02.  
**Prioridade original:** P0.  
**Objetivo:** impedir que dimensões distintas sejam comprimidas em um único enum que apague informação.

### 4.1 Dimensões candidatas

| Dimensão | Valores ilustrativos | Pergunta respondida |
|---|---|---|
| Presença | PRESENTE, AUSENTE, NÃO_OBSERVADO, DESCONHECIDO | o elemento foi identificado? |
| Completude | COMPLETO, PARCIAL, TRUNCADO, NÃO_AVALIADO | o conteúdo está completo no escopo? |
| Validade | VÁLIDO, INVÁLIDO, AMBÍGUO, NÃO_AVALIADO | satisfaz o contrato declarado? |
| Visibilidade | VISÍVEL, RESTRITO, REDIGIDO, BLOQUEADO | pode ser mostrado ao sujeito? |
| Processamento | PENDENTE, EM_CURSO, CONCLUÍDO, FALHOU | em que etapa está o processamento? |
| Consistência | CONSISTENTE, CONFLITANTE, INDETERMINADO | há contradição ou insuficiência? |
| Maturidade | PROPOSTO, DOCUMENTADO, IMPLEMENTADO, TESTADO, REVISADO, VALIDADO | qual evidência de desenvolvimento existe? |

Os valores acima são exemplos de vocabulário, não enumeração final. Cada dimensão deve ter domínio fechado ou extensível declarado, definição, transições, autoridade e evidência.

### 4.2 Composição

Contrato candidato: um objeto contém um vetor de estados tipados, com dimensão, valor, escopo, instante de avaliação, origem e versão do contrato. Combinações entre dimensões são permitidas quando semanticamente compatíveis. Por exemplo, um artefato pode ser PRESENTE, PARCIAL, VÁLIDO quanto ao trecho disponível, RESTRITO e PROCESSAMENTO_CONCLUÍDO.

Não se deve inferir COMPLETO de PRESENTE, VÁLIDO de COMPLETO, AUTORIZADO de VISÍVEL, nem INEXISTENTE de AUSENTE em uma consulta limitada. Uma projeção simplificada para interface deve manter referência ao vetor completo e declarar informação perdida.

### 4.3 Invariantes e casos-limite

- Toda afirmação de estado tem dimensão e escopo.
- Estado não avaliado não é equivalente a estado negativo.
- Transição deve registrar estado anterior, novo estado, agente/autoridade, instante, motivo e evidência.
- Estado terminal pode ser reaberto se nova evidência satisfizer critério previamente definido.
- Estados incompatíveis devem produzir conflito explícito, não resolução silenciosa.

Casos: documento presente mas ilegível; dado válido em trecho truncado; objeto restrito e conflitante; consulta sem resultados por falta de autorização; processamento concluído com resultado indeterminado; evidência preservada mas origem não autenticada.

**Dependências:** todos os demais E120.  
**Critério de saída:** taxonomia aprovada, matriz de combinações, transições, regras de projeção, exemplos de coexistência e testes futuros definidos. Nenhuma precedência universal será presumida.

## 5. E120-03 — Identificadores, namespaces, aliases e referências versionadas

**Responde a:** A119-03.  
**Prioridade original:** P0.

### 5.1 Contrato de identidade

Cada identificador deve declarar: classe de objeto; namespace; autoridade emissora; escopo de unicidade; versão ou geração; formato; regra de comparação; instante de criação; e política de reuso. A identidade não concede autorização e não prova autenticidade.

| Classe | Exemplo ilustrativo | Regra candidata |
|---|---|---|
| Entidade | entity_id | identidade estável no namespace do emissor |
| Registro | record_id | identifica um registro, não cada versão de conteúdo |
| Versão | record_version_id | identifica conteúdo/estado imutável |
| Evento | event_id | identidade única no produtor e época/geração |
| Evidência | evidence_id | identifica artefato ou unidade de evidência delimitada |
| Aquisição | acquisition_id | identifica uma tentativa específica de aquisição |
| Consulta | query_id | identifica consulta e parâmetros/snapshot associados |
| Entrega | delivery_id | identifica uma entrega, não o conteúdo em abstrato |

### 5.2 Namespace e colisão

Contrato candidato: IDs são comparados dentro de namespace declarado; colisão detectada não pode ser resolvida por sobrescrita ou escolha arbitrária. Deve gerar evento de conflito, preservar ambos os originais e bloquear referências ambíguas. A unicidade global só pode ser alegada se o mecanismo e o escopo global forem demonstrados.

Alias é relação explícita, versionada e auditável. Tombstone registra retirada lógica sem permitir reuso silencioso. Referência imutável aponta para versão específica; referência dinâmica aponta para resolução em um instante e deve declarar essa natureza.

### 5.3 Migração e casos-limite

Migração de namespace deve preservar ID antigo, novo ID, autoridade, motivo, mapeamento, instante e responsável. Não se altera o passado: novas referências apontam para a migração, e consultas históricas podem reproduzir o mapeamento conhecido à época.

Casos: colisão entre produtores; produtor renomeado; chave reciclada; alias circular; referência sem namespace; referência dinâmica usada em assinatura; versão eliminada; autoridade emissora comprometida.

**Dependências:** E120-01, E120-04, E120-07 e E120-08.  
**Critério de saída:** catálogo completo de IDs, regra de namespace/colisão/reuso, semântica de alias/tombstone, resolução de versões e decisão do autor.

## 6. E120-04 — Aquisição retomável e finalização verificável

**Responde a:** A119-04.  
**Prioridade original:** P0.

### 6.1 Estrutura candidata

Uma aquisição deve possuir acquisition_id, source_id, source_version ou marcador explícito de versão desconhecida, attempt_id, perfil de aquisição, instante de início/fim, lista ordenada de blocos, tamanhos, offsets, digests, lacunas, erros, parser/perfil posterior e estado multidimensional.

### 6.2 Protocolo de finalização

1. Abrir tentativa identificada e registrar a origem e o escopo solicitado.
2. Receber blocos imutáveis, cada um ligado à tentativa, sequência/offset, tamanho e digest.
3. Detectar duplicatas, lacunas, sobreposições, reordenação e divergência de conteúdo.
4. Obter manifesto de conclusão ou critério equivalente da origem; registrar se a origem oferece snapshot imutável ou não.
5. Verificar que todos os blocos exigidos estão presentes e coerentes com o manifesto.
6. Publicar estado de aquisição concluída somente após a verificação; se o armazenamento não permitir transação atômica, usar protocolo explícito de preparação/commit/recuperação.
7. Qualquer mudança de origem, versão, conteúdo ou escopo abre nova tentativa ou nova versão, nunca remenda silenciosamente a tentativa anterior.

### 6.3 Estados e falhas

| Situação | Resultado candidato |
|---|---|
| bloco ausente | PARCIAL / NÃO_FINALIZÁVEL |
| bloco duplicado idêntico | registrar duplicata; não contar duas vezes |
| mesmo offset com bytes diferentes | CONFLITANTE; bloquear finalização |
| origem mudou durante retomada | nova tentativa/versão; anterior preservada |
| manifesto indisponível | COMPLETUDE_INDETERMINADA, salvo critério alternativo aprovado |
| digest divergente | FALHA_DE_INTEGRIDADE; preservar evidência do erro |
| falha após preparar, antes do commit | estado PREPARADA; recuperação idempotente |

**Invariante:** estado de conclusão nunca antecede a verificação de integridade, completude e vínculo à mesma tentativa/origem. Digest válido não prova que a origem é verdadeira.

**Dependências:** E120-01, E120-02, E120-03, E120-07 e E120-09.  
**Critério de saída:** protocolo de estados e commit, recuperação de falhas, manifesto, regras de concorrência, critérios de completude e decisão do autor.

## 7. E120-05 — Snapshot temporal e avaliação histórica de políticas

**Responde a:** A119-05.  
**Prioridade original:** P0.

### 7.1 Eixos temporais

| Eixo | Significado candidato |
|---|---|
| event_time | quando o fato/evento teria ocorrido segundo a fonte |
| recorded_time | quando foi registrado no sistema de origem |
| ingested_time | quando foi recebido pelo sistema analisador |
| valid_time | intervalo em que a afirmação/política é considerada válida no domínio |
| transaction_time | intervalo em que a versão esteve registrada no repositório |
| decision_time | instante em que uma decisão foi efetivamente tomada |
| observation_time | instante em que um observador coletou/viu o dado |

Cada eixo deve carregar fonte, precisão, fuso/escala, incerteza e qualidade do relógio. Não se deve converter horário local ambíguo em UTC sem regra e metadados.

### 7.2 Snapshot composto

Um snapshot reprodutível deve fixar, no mínimo: versões de dados; versões de esquema e parser; perfis de canonicalização; grafo e suas arestas; política de autorização; credenciais/delegações relevantes; relógio de referência; parâmetros de consulta; e regras de agregação. Cada componente recebe ID/versionamento imutável.

### 7.3 Revogação e correção retroativa

Contrato candidato: distinguir avaliação histórica (qual política/credencial era considerada vigente no instante da ação) de avaliação atual (o que a política permite agora). Revogação retroativa pode alterar uma interpretação atual, mas não apaga o registro da decisão anterior nem a política que foi usada. Toda reavaliação cria nova decisão ligada à anterior.

Casos: relógios divergentes; validade retroativa; política corrigida; credencial expirada durante operação; evento recebido dias depois; fonte altera dado sem histórico; snapshot com componente ausente.

**Dependências:** E120-01, E120-02, E120-03, E120-06 e E120-10.  
**Critério de saída:** matriz objeto × eixo temporal; semântica de snapshot; regras de correção e revogação; incerteza de relógio; decisão do autor.

## 8. E120-06 — Autorização contínua em consultas, paginação, cache e exportação

**Responde a:** A119-06.  
**Prioridade original:** P1.

### 8.1 Envelope de autorização

Cada operação deve registrar sujeito/identidade, credencial e versão, delegação, ação, recurso, escopo, política e versão, instante de avaliação, snapshot, finalidade quando aplicável, decisão, obrigações, expiração e identificador da decisão. Autenticação, autorização e auditoria permanecem conceitos separados.

### 8.2 Consultas longas

Alternativas normativas a decidir:

- **A — autorização congelada no snapshot:** reproduz uma decisão estável para toda a consulta, mas exige política explícita para revogação emergencial e validade máxima curta.
- **B — revalidação por página/lote:** aplica alterações recentes, mas pode produzir conjunto heterogêneo; cada página deve registrar política e decisão usadas.
- **C — cancelamento diante de mudança relevante:** mais conservador para certas classes de dado, mas pode interromper operações e exige protocolo de retomada.

Nenhuma alternativa é universalmente superior. A escolha pode variar por classe de recurso, sensibilidade, duração e obrigação legal/operacional.

### 8.3 Cache e exportação

Chave de cache deve vincular sujeito ou classe de equivalência autorizada, política/versão, escopo, snapshot, finalidade, restrições e expiração. Não se reutiliza resultado entre sujeitos apenas porque a consulta textual é igual. Revogação, mudança de escopo, expiração ou alteração de política invalida ou reavalia cache conforme regra aprovada.

Exportação é operação própria, com autorização no início e regra explícita durante geração e entrega. Links de acesso, cópias temporárias e arquivos gerados precisam de expiração, revogação e trilha de acesso.

**Invariantes:** resultado vazio não prova inexistência; bloqueio não prova ausência; acesso permitido não altera a classificação de verdade do conteúdo; autorização não autentica a fonte.

**Dependências:** E120-02, E120-03, E120-05, E120-07 e E120-09.  
**Critério de saída:** máquina de estados de consultas longas, decisão para revogação, política de cache/exportação, isolamento entre sujeitos e decisão do autor.

## 9. E120-07 — Efeitos externos, idempotência e reconciliação

**Responde a:** A119-07.  
**Prioridade original:** P1.

### 9.1 Classes de efeito

| Classe candidata | Significado | Tratamento |
|---|---|---|
| Reversível | pode ser desfeito com garantia definida | registrar operação original e reversão |
| Compensável | efeito não é apagado; nova ação compensa parcialmente | registrar ambas e relação compensatória |
| Irreversível | não existe reversão confiável | evitar repetição automática; exigir reconciliação explícita |
| Desconhecido | sem confirmação suficiente sobre o efeito | bloquear repetição cega e investigar |

### 9.2 Chave de idempotência

Chave deve estar ligada a produtor/namespace, operação, recurso, escopo e época de retenção. A mesma chave com payload diferente é conflito, não repetição legítima. Expiração da chave não prova que o efeito deixou de existir. A retenção deve cobrir a janela de repetição e reconciliação declarada.

### 9.3 Estados candidatos

CRIADA → ENVIADA → CONFIRMAÇÃO_PENDENTE → CONFIRMADA, FALHOU, RESULTADO_DESCONHECIDO ou CONFLITANTE. A compensação, quando existir, tem ciclo próprio e referência à operação original. RECONCILIADO exige evidências suficientes e não significa necessariamente desfeito.

### 9.4 Recibos e garantias

Recibo deve conter identidade do emissor, operação, escopo, resultado, instante, referência, integridade e meio de verificação. Recibos tardios, duplicados ou contraditórios são preservados. Não se afirma entrega exatamente uma vez sem garantias ponta a ponta verificadas; pode-se afirmar apenas semântica de tentativa, deduplicação ou reconciliação no escopo demonstrado.

**Dependências:** E120-01, E120-02, E120-03, E120-04, E120-05, E120-06 e E120-09.  
**Critério de saída:** catálogo de efeitos, semântica de chave/retention, estados por classe, protocolo de recibos e compensação, decisão do autor.

## 10. E120-08 — Independência probatória, linhagem e agregação

**Responde a:** A119-08.  
**Prioridade original:** P1.

### 10.1 Unidade de análise

Independência deve ser avaliada em relação a uma alegação/questão específica, não como atributo absoluto de uma fonte. Uma fonte pode ser independente para um aspecto e dependente para outro. Cada avaliação declara unidade, escopo, hipótese de dependência, período e evidências disponíveis.

### 10.2 Relações de linhagem

| Relação | Interpretação candidata |
|---|---|
| DERIVADA_DE | conteúdo reproduz ou transforma fonte anterior |
| COLETADA_POR | método/agente de coleta compartilhado |
| FINANCIADA_POR | possível dependência institucional/financeira |
| CONFIRMADA_POR | evidência que corrobora aspecto delimitado |
| COMPARTILHA_ORIGEM | origem comum conhecida |
| DEPENDÊNCIA_POSSÍVEL | indício ainda não confirmado |
| LINHAGEM_DESCONHECIDA | informação insuficiente |
| CONTESTADA | relação disputada, com posições preservadas |

Relações precisam de fonte, escopo, confiança, tempo e proveniência. Não converter ausência de relação conhecida em independência comprovada.

### 10.3 Agregação

Separar contagem de documentos, número de origens independentes, diversidade de método, independência institucional e corroboração factual. Se não houver base para ponderação, não produzir percentual agregado. Dependência parcial ou desconhecida deve ser representada explicitamente e pode bloquear o cálculo.

Nova descoberta de linhagem reabre todas as alegações, agregações e decisões que dependam dela, com versão anterior preservada e diferença documentada.

**Dependências:** E120-01, E120-02, E120-03, E120-04 e E120-10.  
**Critério de saída:** unidade de análise, taxonomia de dependência, regras de agregação e reabertura, exemplos e decisão do autor.

## 11. E120-09 — Recuperação confiável e resposta a comprometimento

**Responde a:** A119-09.  
**Prioridade original:** P1.

### 11.1 Princípio

Recuperação técnica não equivale automaticamente a recuperação de confiança. A retomada deve ser condicionada à ameaça, ativos afetados, evidência preservada, credenciais, software, configuração, backups e limites de conhecimento.

### 11.2 Fases candidatas

1. Detectar e registrar o incidente, preservando fontes e incertezas.
2. Conter o escopo sem destruir evidência necessária.
3. Identificar ativos, identidades, chaves, dependências e períodos possivelmente comprometidos.
4. Preservar imagens, logs, backups e metadados com cadeia de custódia.
5. Revogar/rotacionar credenciais e segredos potencialmente expostos, com registro de alcance.
6. Reconstruir a partir de base cuja integridade e proveniência foram verificadas.
7. Validar configuração, software, dependências, controle de acesso e monitoramento.
8. Retomar por etapas, com critérios e responsáveis definidos.
9. Reavaliar evidências e decisões produzidas durante o período comprometido.

### 11.3 Confiança e classificação de evidências

Artefatos devem ser classificados por período: anteriores ao comprometimento conhecido; durante janela possivelmente comprometida; posteriores à recuperação. A classificação não presume que os anteriores sejam íntegros nem que os posteriores sejam confiáveis: cada item exige evidência e escopo.

Backups precisam de cadeia de custódia, integridade, data, origem, teste de restauração e análise de comprometimento. Ausência de alerta não prova ausência de intrusão. Se a extensão for desconhecida, estado permanece INDETERMINADO e a retomada pode ser limitada.

**Dependências:** E120-01, E120-02, E120-03, E120-04, E120-06, E120-07 e E120-10.  
**Critério de saída:** matriz de ameaça/ativo, critérios de reconstrução e retomada, política de credenciais, validação de backup, classificação de evidências e decisão do autor.

## 12. E120-10 — Governança, independência de revisão e limites de auditoria

**Responde a:** A119-10.  
**Prioridade original:** P1.

### 12.1 Tipos de avaliação

| Tipo | Característica | Alegação permitida |
|---|---|---|
| Revisão interna | feita pela equipe/autoria ou colaboradores próximos | revisão interna no escopo declarado |
| Revisão externa | pessoa/equipe externa, sem necessariamente independência formal | revisão externa com limitações declaradas |
| Auditoria independente | independência, competência, mandato e evidência avaliados | opinião independente apenas no escopo e critérios examinados |
| Certificação formal | avaliação por esquema e organismo competentes | certificação conforme escopo, versão e validade declarados |

### 12.2 Declaração mínima de auditoria

Todo relatório deve declarar: objeto e versão; objetivo; mandato; critérios; período; escopo incluído/excluído; competência; independência e conflitos; método; população e amostra; acesso negado/limitado; evidências; limitações; achados; divergências; resposta do responsável; data; validade e condições de reabertura.

### 12.3 Regras de independência e maturidade

Independência não é presumida pelo título do avaliador nem pela ausência de vínculo declarado. Relações financeiras, profissionais, pessoais, institucionais e dependências de acesso devem ser avaliadas. Conflito não necessariamente invalida toda revisão, mas precisa ser declarado e tratado.

Estados de maturidade devem exigir evidência específica. DOCUMENTADO não implica IMPLEMENTADO; IMPLEMENTADO não implica TESTADO; TESTADO não implica VALIDADO; VALIDADO em escopo limitado não implica segurança global. A conclusão nunca excede a amostra, o período, os critérios ou o acesso realmente obtido.

**Dependências:** todos os E120.  
**Critério de saída:** política de governança, matriz de competência/conflito, modelo de relatório, regras de contestação e reabertura, decisão do autor.

## 13. Matriz de rastreabilidade A119 → E120

| Achado original | Resposta | Entrega documental | Estado após esta errata |
|---|---|---|---|
| A119-01 | E120-01 | modelo de quatro camadas e perfil canônico | ABERTO |
| A119-02 | E120-02 | dimensões de estado e composição | ABERTO |
| A119-03 | E120-03 | namespace, identidade, alias e versão | ABERTO |
| A119-04 | E120-04 | aquisição retomável e finalização verificável | ABERTO |
| A119-05 | E120-05 | eixos temporais e snapshot composto | ABERTO |
| A119-06 | E120-06 | autorização contínua e consultas longas | ABERTO |
| A119-07 | E120-07 | classes de efeito, idempotência e reconciliação | ABERTO |
| A119-08 | E120-08 | independência relativa à alegação e linhagem | ABERTO |
| A119-09 | E120-09 | recuperação confiável e classificação de evidências | ABERTO |
| A119-10 | E120-10 | governança e limites de auditoria | ABERTO |

## 14. Matriz integrada de dependências

| Bloco | Depende principalmente de | Pode bloquear |
|---|---|---|
| E120-01 | perfil de dados e parser | digest, assinatura, comparação, deduplicação |
| E120-02 | ontologia e contratos de domínio | todos os estados e transições |
| E120-03 | autoridades e escopos de identidade | referências, eventos, autorização, proveniência |
| E120-04 | serialização, IDs, estados e integridade | conclusão da aquisição e uso da evidência |
| E120-05 | relógios, versões, políticas e snapshots | consultas históricas e decisões |
| E120-06 | identidade, política, tempo e estados | exposição de dados e exportação |
| E120-07 | identidade, serialização, recibos e tempo | repetição de efeitos e reconciliação |
| E120-08 | IDs, linhagem, evidência e estados | agregações e conclusões |
| E120-09 | cadeia de custódia, ativos, identidade e evidência | retomada operacional confiável |
| E120-10 | escopo, evidências e governança | alegações de maturidade e validação |

Dependência circular identificada para futura modelagem: autorização de acesso à evidência depende de identidade e política; auditoria da autorização depende de registros cuja integridade e retenção também precisam ser protegidas por política. A solução não é presumir confiança: deve haver raiz de confiança, separação de funções e trilha verificável, cuja arquitetura permanece por decidir.

## 15. Cenários T120 — propostas documentais, não executadas

| ID | Cenário | Propriedade a verificar futuramente |
|---|---|---|
| T120-01 | mesma estrutura com chaves duplicadas, Unicode alternativo e números com escalas diferentes | canonicalização determinística e preservação de B0 |
| T120-02 | registro presente, parcial, restrito, conflitante e com processamento concluído | composição de estados sem perda semântica |
| T120-03 | colisão entre namespaces, alias circular e referência dinâmica usada em histórico | resolução inequívoca e imutabilidade |
| T120-04 | blocos duplicados/reordenados, manifesto prematuro e origem alterada na retomada | finalização íntegra e recuperação |
| T120-05 | revogação retroativa, relógios divergentes e snapshot com política antiga | reprodução de decisão histórica e reavaliação atual separadas |
| T120-06 | autorização revogada entre páginas, cache compartilhado e exportação em curso | isolamento, revogação e política de continuidade |
| T120-07 | efeito irreversível, chave expirada e recibos tardios contraditórios | não repetição cega e reconciliação explícita |
| T120-08 | fontes aparentemente distintas revelam origem comum parcial | dependência relativa à alegação e reabertura de agregação |
| T120-09 | backup íntegro em hash, mas proveniência/ambiente de origem comprometidos | distinção entre integridade de bytes e confiança operacional |
| T120-10 | auditor independente em parte do escopo, sem acesso a componente crítico | relatório limitado e proibição de alegação global |

**Estado dos T120:** dez cenários propostos; nenhum fixture executável criado; nenhum cenário executado; nenhum resultado experimental produzido.

## 16. Critérios gerais para eventual encerramento

Um achado só poderá ser proposto para encerramento quando: (a) contrato correspondente estiver completo; (b) interfaces e dependências forem tratadas; (c) casos-limite e ameaças estiverem cobertos; (d) critérios de aceitação forem objetivos; (e) evidências reproduzíveis forem anexadas; (f) limitações e riscos residuais forem declarados; (g) decisões normativas forem aprovadas pelo autor; e (h) o nível de validação alegado corresponder ao que efetivamente foi realizado.

Errata documental, por si só, não encerra achado que exija implementação ou ensaio. A aprovação do autor também não substitui teste técnico quando o critério de saída exigir teste.

## 17. Decisões reservadas ao autor

Continuam reservadas ao autor: formato e versão da serialização; escolhas de codificação e normalização; ontologia final de estados; política de namespace e geração de IDs; protocolo de aquisição; tratamento temporal e revogação; modelo de autorização contínua; classes de efeitos e retenção de chaves; unidade de independência probatória; política de recuperação; mandato e critérios de auditoria.

Este caderno não seleciona algoritmo criptográfico, formato de arquivo, banco de dados, protocolo de transporte, padrão de autenticação/autorização, mecanismo de consenso, arquitetura de execução ou certificação. Essas decisões dependem de requisitos e avaliação próprios.

## 18. Estado real e conclusão

**Realizado documentalmente:** recuperação e leitura do Caderno 119; elaboração de dez respostas candidatas E120; matriz A119→E120; análise integrada de dependências; dez cenários T120 propostos; critérios gerais de saída.

**Não realizado:** aprovação normativa do autor; implementação; fixtures executáveis; testes; fuzzing; benchmark; prova formal; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A119.

**Conclusão:** o Caderno 120 organiza contratos candidatos para os dez achados A119. As propostas deixam explícito que serialização, estados, identidade, aquisição, tempo, autorização, efeitos, evidência, recuperação e auditoria são camadas interdependentes. A maior contribuição desta errata é impedir equivalências indevidas: digest não prova autoria; presença não prova completude; autenticação não prova autorização; consulta vazia não prova inexistência; integridade de bytes não prova confiança na origem; compensação não apaga o efeito original; e revisão limitada não valida o sistema inteiro.

**Estado:** A119-01 a A119-10 permanecem ABERTOS. A117 e achados anteriores mantêm os estados registrados nos respectivos cadernos. T120 são propostas documentais, não testes.

**Preservação:** Fórmulas 001–122, Cadernos 001–119 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por esta errata.

**Próxima etapa recomendada:** Caderno Técnico Experimental 121 — revisão adversarial integrada do Caderno 120, com foco em coerência entre os dez contratos, ambiguidades de canonicalização, composição de estados, ciclos de dependência, revogação temporal, efeitos distribuídos e limites de alegação de auditoria. Decisões normativas permanecem reservadas ao autor.
