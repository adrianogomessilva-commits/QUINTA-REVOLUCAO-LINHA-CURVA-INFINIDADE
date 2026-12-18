# Caderno Técnico Experimental 118 — Errata controlada dos achados A117

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata controlada documental; proposta não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 117 — Revisão adversarial integrada do Caderno 116

## 1. Objetivo, escopo e limites

Este caderno responde, de forma rastreável, aos dez achados A117-01 a A117-10. Seu propósito é tornar explícitos contratos transversais que faltavam: envelope e evolução de esquema; identidade e autorização; aquisição retomável; derivação e propagação em grafos; temporalidade multieixo; consultas sob controle de acesso; idempotência e deduplicação; independência probatória; modelo de ameaça e resposta a incidentes; e governança de maturidade e reabertura.

As definições abaixo são **contratos candidatos**, não decisões normativas finais. Termos como MUST/DEVE, SHOULD/DEVERIA e MAY/PODE, quando usados, expressam a força pretendida dentro da proposta e não significam aprovação do autor. Onde houver mais de uma alternativa legítima, a escolha permanece explicitamente reservada ao autor.

Esta é uma atividade exclusivamente documental. Não houve implementação, execução de código, criação de fixtures executáveis, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T118 são propostas para futura especificação e eventual execução, não resultados.

Preservam-se Fórmulas 001–122, Cadernos 001–117 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva; GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Convenções transversais propostas

| Termo | Significado candidato | Limite de interpretação |
|---|---|---|
| DESCONHECIDO | informação necessária não determinada | não equivale a falso, ausente ou zero |
| AUSENTE | campo ou objeto não fornecido no escopo observado | não prova inexistência no universo total |
| RESTRITO | informação existe ou pode existir, mas não é divulgável ao solicitante | não deve revelar conteúdo protegido |
| PARCIAL | aquisição, avaliação ou cobertura incompleta | não pode ser promovido silenciosamente a completo |
| INVÁLIDO | falha de conformidade com regra declarada | preservar original e motivo; não apagar evidência |
| CONFLITANTE | duas ou mais afirmações incompatíveis permanecem sem resolução | não escolher uma sem regra de autoridade e evidência |
| COMPLETO | critérios de completude do escopo declarado foram satisfeitos | nunca significa completude universal sem universo definido |

Todo estado deve ser acompanhado de escopo, versão da regra, origem, tempo pertinente e evidência que justifique a classificação. Ausência de informação não autoriza conversão automática para zero, falso, inexistente ou aprovado.

## 3. E118-01 — Envelope comum de registro e evolução de esquema

**Achado respondido:** A117-01.  
**Objetivo:** fornecer identidade estrutural comum aos registros sem apagar a semântica específica de cada tipo.

### Contrato candidato

Todo registro persistido ou intercambiado deveria possuir um envelope externo, independente do payload específico. O envelope identifica como interpretar o conteúdo; não substitui os campos de domínio.

| Campo candidato | Obrigatoriedade proposta | Regra/observação |
|---|---|---|
| record_id | obrigatório | identificador estável no namespace declarado |
| record_type | obrigatório | tipo semântico registrado; tipo desconhecido deve ser preservado e marcado |
| schema_id e schema_version | obrigatórios | identificam esquema e versão exatos |
| producer_id | obrigatório | produtor declarado; não prova autenticação |
| authority_context | condicional | referência à autoridade/mandato aplicável, sem confundir com identidade |
| scope | obrigatório | universo, tenant, projeto ou domínio a que o registro se refere |
| created_time | obrigatório quando disponível | instante de criação do registro, com precisão e fonte temporal |
| references | lista explícita | relações tipadas com outros registros e suas versões |
| interpretation_state | obrigatório | válido, parcial, desconhecido, conflitante, restrito ou inválido, conforme perfil |
| integrity | obrigatório para artefato persistido, conforme perfil | algoritmo/representação e escopo do digest declarados; digest não autentica por si |
| extensions | opcional | extensões namespaced, sem colisão silenciosa |

### Evolução e compatibilidade

1. Uma versão de esquema é imutável depois de publicada; correções geram nova versão ou errata ligada à anterior.
2. Leitor que encontre campo obrigatório desconhecido não deve fingir compreensão integral: deve rejeitar, bloquear a operação dependente ou preservar como opaco, conforme política declarada.
3. Campo opcional desconhecido pode ser preservado sem interpretação, desde que não altere invariantes obrigatórios.
4. Migração deve ser explícita, versionada, reproduzível e vinculada ao original; nunca sobrescrever o único exemplar original.
5. Compatibilidade deve ser declarada separadamente para leitura, escrita, validação e migração. Compatibilidade de leitura não implica autorização para regravar.
6. Extensões devem usar namespace identificável e autoridade de atribuição; colisão de nome não pode ser resolvida por ordem de chegada.

### Invariantes e casos-limite

- Um registro não pode ser interpretado sem conhecer, ou marcar como desconhecido, seu tipo e esquema.
- Versão ausente não deve ser inferida apenas pelo formato aparente quando mais de uma versão for possível.
- Migração malsucedida mantém original, diagnóstico e estado PARCIAL/INVÁLIDO; não produz registro vigente silenciosamente.
- Um produtor declarado não é automaticamente produtor autenticado.
- Referência deve apontar para identidade e versão ou declarar explicitamente que aponta para a versão vigente.

**Dependências:** E118-02, E118-03, E118-05, E118-06, E118-07, E118-09 e E118-10.  
**Riscos remanescentes:** formato canônico, codificação, ordenação de campos, representação numérica e política de assinatura ainda precisam de especificação própria.  
**Critério de saída:** catálogo de tipos e esquemas; matriz de compatibilidade; política de extensões/migração; vetores documentais de leitor antigo/novo; decisão expressa do autor.

## 4. E118-02 — Identidade, autenticação, autorização e delegação

**Achado respondido:** A117-02.  
**Objetivo:** impedir que identidade declarada, credencial válida e permissão para uma ação sejam tratadas como equivalentes.

### Modelo candidato

| Elemento | Pergunta respondida | O que não prova isoladamente |
|---|---|---|
| sujeito | quem ou qual entidade solicita/produz a ação? | legitimidade da credencial |
| identidade | qual identificador é atribuído ao sujeito? | que o portador é o titular |
| credencial | que prova é apresentada? | autorização para qualquer ação |
| autenticação | a prova corresponde ao sujeito segundo o mecanismo? | mandato ou permissão |
| mandato/delegação | quem concedeu poderes, a quem e com quais limites? | validade fora do escopo/tempo |
| recurso | sobre qual objeto, dado ou operação incide a ação? | acesso irrestrito ao domínio |
| ação | qual operação específica é solicitada? | permissão para operações correlatas |
| contexto | em que escopo, ambiente e intervalo ocorre? | legitimidade se política estiver ausente |
| decisão de autorização | qual política/versionamento permitiu ou negou? | correção da política em si |

Uma decisão de autorização candidata deve registrar: sujeito autenticado; método e resultado de autenticação; ação; recurso; escopo; política e versão; delegação utilizada; instante e validade; resultado PERMITIR/NEGAR/INDETERMINADO; motivo divulgável; identificador de correlação. A assinatura de um registro prova, no máximo, uma relação criptográfica conforme o mecanismo escolhido; não substitui a decisão de autorização.

### Regras de revogação e delegação

- Delegação deve indicar delegador, delegado, ações, recursos, escopo, início, término, possibilidade de subdelegar e referência à autorização originária.
- Revogação deve possuir instante efetivo, autoridade emissora, escopo e regra para operações em andamento.
- Credencial expirada ou revogada não pode ser aceita por simples repetição de um registro histórico de autenticação.
- Se a política ou o estado de revogação não puder ser consultado, o resultado deve ser INDETERMINADO ou NEGAR, conforme política de risco previamente aprovada; nunca presumir PERMITIR.
- Identidade de dispositivo, identidade humana e identidade de serviço devem ser distintas quando representarem sujeitos diferentes.

**Exemplo documental:** credencial autêntica e não expirada, mas sem mandato para alterar um registro protegido: autenticação = válida; autorização = NEGADA. Não classificar a ação como autorizada apenas porque a assinatura foi verificada.

**Dependências:** E118-01, E118-06, E118-09 e E118-10.  
**Riscos remanescentes:** escolha de mecanismos, armazenamento de credenciais, recuperação de conta e política de emergência não definidos.  
**Critério de saída:** matriz sujeito × ação × recurso × escopo; fluxo de revogação/delegação; casos de autorização negada e indeterminada; decisão do autor.

## 5. E118-03 — Aquisição retomável e integridade por escopo

**Achado respondido:** A117-03.  
**Objetivo:** impedir que fragmento, truncamento ou retomada sejam confundidos com artefato integral.

### Estados de aquisição candidatos

| Estado | Definição | Transição permitida em princípio |
|---|---|---|
| INICIADA | aquisição aberta, sem completude demonstrada | EM_CURSO, INTERROMPIDA, FALHA |
| EM_CURSO | dados recebidos, total ainda não confirmado | COMPLETA, PARCIAL, INTERROMPIDA, TRUNCADA, FALHA |
| PARCIAL | subconjunto preservado com lacunas conhecidas/desconhecidas | RETOMADA, ENCERRADA_PARCIAL |
| INTERROMPIDA | coleta cessou sem critério de conclusão | RETOMADA, ENCERRADA_PARCIAL |
| TRUNCADA | critério de integridade/completude detectou corte | RETOMADA, ENCERRADA_PARCIAL, FALHA |
| COMPLETA | critério declarado de término foi satisfeito | estado terminal para aquela tentativa |
| CONTÍNUA | fluxo sem término natural; completude é por segmento/janela | segmento fechado, interrupção ou falha |
| FALHA | aquisição não atende aos critérios mínimos declarados | nova tentativa vinculada, sem apagar tentativa anterior |

Cada bloco deve registrar identificador da aquisição, índice/offset, tamanho, sequência, origem, instante de recebimento, digest do bloco, método de integridade e relação com a tentativa anterior. Se o tamanho total for conhecido, registrar tamanho esperado e efetivamente recebido. Se não for conhecido, declarar que o critério de conclusão depende de marcador/protocolo externo.

### Retomada e digest

1. Retomada deve apontar para a aquisição anterior e declarar a fronteira exata a partir da qual continua.
2. Blocos repetidos devem ser detectados por identidade/posição/conteúdo; não concatenar duplicatas silenciosamente.
3. Blocos fora de ordem devem permanecer identificáveis; a montagem lógica só ocorre após verificação da sequência exigida.
4. Digest de bloco, digest de segmento e digest do objeto integral são afirmações distintas e devem declarar o respectivo escopo.
5. Digest calculado sobre conteúdo parcial nunca pode ser rotulado como digest do objeto integral.
6. Se a origem mudar durante a coleta, registrar mudança e decidir se a aquisição deve ser reiniciada ou fragmentada em versões de origem distintas.
7. A conclusão COMPLETA requer condição verificável: tamanho/terminador/protocolo/manifesto ou outro critério definido pelo perfil.

**Casos-limite:** tamanho esperado desconhecido; fluxo contínuo; falha após último bloco antes do manifesto; repetição com conteúdo divergente no mesmo offset; origem alterada; bloco recebido sem confirmação de integridade. Em todos, completude não deve ser presumida.

**Dependências:** E118-01, E118-07 e E118-09.  
**Riscos remanescentes:** protocolo de transporte, algoritmo de digest, armazenamento imutável e tolerância a falhas dependem do ambiente.  
**Critério de saída:** máquina de estados; protocolo de retomada; semântica de digest por escopo; exemplos de truncamento/repetição/origem mutável; decisão do autor.

## 6. E118-04 — Grafo de derivação, ciclos, snapshots e propagação

**Achado respondido:** A117-04.  
**Objetivo:** tornar previsível a reavaliação de resultados quando suas dependências mudam.

### Relações tipadas

| Relação | Significado candidato | Efeito padrão de alteração na origem |
|---|---|---|
| DERIVADO_DE | conteúdo/resultados calculados a partir de outro registro | marcar dependente para reavaliação |
| SUPORTADO_POR | alegação sustentada por evidência | revisar suficiência e escopo da alegação |
| REFERE_SE_A | referência contextual sem derivação necessária | não propagar automaticamente |
| SUBSTITUI | nova versão substitui outra sob regra explícita | atualizar vigência sem apagar histórico |
| CORRIGE | correção dirigida a registro anterior | preservar ambos e reavaliar dependentes |
| CONTRADIZ | afirmações incompatíveis | marcar conflito, não escolher automaticamente |

Cada aresta deve possuir ID, tipo, origem e destino versionados, escopo, produtor, tempo, justificativa e estado. Relações desconhecidas não podem ser convertidas em ausência de dependência.

### Ciclos, fan-out e snapshots

- Perfil candidato padrão: grafo de derivação acíclico (DAG) dentro de um snapshot. Ciclos só podem ser admitidos se forem explicitamente tipados e houver semântica de ponto fixo/terminação aprovada; na ausência disso, bloquear a conclusão afetada.
- A detecção de ciclo deve considerar a versão do grafo, não apenas IDs abstratos.
- Reavaliação deve operar sobre snapshot consistente, identificado por versão ou manifesto de entradas.
- Mudança concorrente durante reavaliação invalida a conclusão do snapshot ou exige novo snapshot; não mesclar silenciosamente resultados de estados diferentes.
- Fan-out acima do limite declarado deve produzir estado PROCESSAMENTO_INCOMPLETO e fila/manifesto dos dependentes ainda não avaliados.
- Dependência desconhecida ou inacessível propaga INDETERMINADO para a conclusão que dependa dela, sem declarar inexistência.
- A propagação deve registrar causa, conjunto alcançado, versão inicial/final, itens processados, bloqueados e não processados.

**Exemplo documental:** correção de nó com dependentes A, B e C; B aponta de volta para o nó corrigido. Sob perfil DAG, detectar ciclo, bloquear a conclusão do componente e registrar o ciclo. Não escolher arbitrariamente uma ordem de atualização.

**Dependências:** E118-01, E118-05, E118-08 e E118-10.  
**Riscos remanescentes:** algoritmo de alcance, concorrência distribuída, particionamento e semântica de ciclos legítimos permanecem em aberto.  
**Critério de saída:** catálogo de arestas; política de ciclos/fan-out; regra de snapshot; propagação de UNKNOWN; cenários de concorrência; decisão do autor.

## 7. E118-05 — Temporalidade multieixo e consultas históricas

**Achado respondido:** A117-05.  
**Objetivo:** impedir que ocorrência, registro, ingestão e validade sejam tratados como o mesmo instante.

| Eixo | Definição candidata | Uso típico |
|---|---|---|
| event_time | quando o evento ocorreu no mundo observado | cronologia do evento |
| recorded_time | quando a informação foi registrada pela fonte | auditoria da fonte |
| ingested_time | quando o sistema recebeu/processou o registro | pipeline e latência |
| valid_time | intervalo em que a afirmação se aplica ao domínio | estado válido no mundo |
| transaction_time | intervalo em que a versão esteve registrada como vigente no sistema | reconstrução histórica do sistema |

Nem todo tipo de registro terá todos os eixos. Campo não aplicável deve ser marcado como NÃO_APLICÁVEL; campo pertinente mas desconhecido deve ser DESCONHECIDO. Não usar zero, epoch ou data fictícia como substituto.

### Regras candidatas

1. Todo instante deve declarar formato, fuso ou UTC, precisão e origem do relógio quando relevante.
2. Intervalos devem declarar convenção de fronteira; propõe-se intervalo semiaberto [início, fim), sujeito à aprovação.
3. Incerteza temporal deve ser representada como intervalo ou distribuição apropriada, sem reduzir precisão além da fonte.
4. Consultas devem indicar eixo temporal e snapshot de sistema usados.
5. Correção retroativa cria nova versão e preserva o que era conhecido em cada transaction_time.
6. Ordenação temporal não prova causalidade. Relações causais exigem vínculo explícito e evidência própria.
7. Eventos com relógios incompatíveis ou incerteza sobreposta podem ter ordem INDETERMINADA.

**Exemplo documental:** evento em 10/01, registrado em 14/01 e ingerido em 16/01; consulta por event_time o posiciona em 10/01, consulta por ingested_time o inclui a partir de 16/01. Não chamar o dado de evento de 16/01.

**Dependências:** E118-01, E118-04, E118-06, E118-07 e E118-09.  
**Riscos remanescentes:** sincronização de relógios, calendário, horário de verão histórico e granularidade de domínio dependem do perfil.  
**Critério de saída:** esquema temporal por tipo; convenção de intervalos; consultas bitemporais/multitemporais exemplificadas; regras de incerteza e correção; decisão do autor.

## 8. E118-06 — Consulta autorizada, visibilidade e não inferência

**Achado respondido:** A117-06.  
**Objetivo:** expressar a diferença entre ausência no universo, ausência no escopo pesquisado e dado não visível por autorização.

### Envelope de consulta candidato

| Campo | Função |
|---|---|
| query_id | identidade da consulta |
| requester_context | sujeito e contexto de autorização |
| policy_id/version | política aplicada |
| declared_universe | universo pretendido, se conhecido e divulgável |
| authorized_scope | subconjunto autorizado |
| searched_scope | subconjunto efetivamente pesquisado |
| temporal_axis/snapshot | eixo temporal e versão consultados |
| completeness_state | completo, parcial, restrito ou indeterminado |
| result_state | encontrado, vazio no escopo, restrito, parcial, conflito ou indeterminado |
| disclosure_policy | limites do que pode ser revelado |

### Semântica dos resultados

- VAZIO_NO_ESCOPO significa que nada foi encontrado no escopo efetivamente pesquisado; não prova inexistência fora dele.
- RESTRITO significa que limitações de acesso impedem afirmar completude sobre o universo pretendido.
- PARCIAL significa que parte do escopo autorizado não foi pesquisada ou não pôde ser processada.
- INDETERMINADO significa que não há base para classificar o resultado com segurança.
- ENCONTRADO deve informar a extensão/escopo da busca sem divulgar campos não autorizados.

Se revelar a existência de registros protegidos também for sensível, a resposta externa pode ser genericamente RESTRITA. A trilha interna autorizada deve preservar a razão precisa, sujeita a controles. Não criar diferenças observáveis que permitam inferir conteúdo protegido por comparação repetida de consultas.

### Invariantes

1. Autorização precede divulgação e deve ser vinculada à política/versionamento.
2. Escopo pesquisado nunca pode ser apresentado como universo total sem prova de equivalência.
3. Consulta vazia sob acesso limitado não deve ser apresentada como inexistência.
4. Cache deve respeitar sujeito, política, escopo, snapshot e expiração; cache de usuário mais privilegiado não pode ser servido a outro.
5. Resultados e logs devem minimizar exposição de dados sensíveis.

**Dependências:** E118-01, E118-02, E118-05, E118-09 e E118-10.  
**Riscos remanescentes:** políticas de divulgação, privacidade, canal lateral e retenção de logs requerem análise própria.  
**Critério de saída:** catálogo de estados; modelo de autorização; cenários de consulta restrita e cache; política de não inferência; decisão do autor.

## 9. E118-07 — Idempotência, deduplicação e efeitos externos

**Achado respondido:** A117-07.  
**Objetivo:** separar identidade do evento, intenção de repetição e equivalência entre entregas.

| Conceito | Função | Regra candidata |
|---|---|---|
| event_id | identifica um evento lógico | não deve ser reutilizado para evento diferente |
| idempotency_key | identifica repetição da mesma solicitação/efeito pretendido | escopo e retenção explícitos |
| deduplication_key | auxilia a reconhecer entregas equivalentes | não prova equivalência sem regra de conteúdo/escopo |
| delivery_id | identifica uma tentativa de entrega | cada tentativa tem identidade própria |
| effect_receipt | comprova resposta/resultado informado pelo sistema externo | registrar origem e grau de confiança |

### Ciclo de vida candidato

Estados: RECEBIDO, EM_PROCESSAMENTO, CONFIRMADO, REJEITADO, RESULTADO_DESCONHECIDO, COMPENSAÇÃO_PENDENTE e RECONCILIADO. A máquina de estados deve ser versionada e não permitir saltos silenciosos.

- Repetição dentro da janela e mesmo escopo/chave deve retornar o resultado já associado, sem repetir efeito não idempotente.
- Chave expirada não autoriza automaticamente repetir efeito. Deve-se consultar reconciliação ou exigir decisão explícita de risco.
- Colisão de chave com payload diferente deve bloquear e gerar conflito; não tratar como retry legítimo.
- Retenção, tombstone e política de reutilização precisam ser definidos por classe de operação.
- Se gravação local e efeito externo não forem atômicos, registrar estado intermediário e reconciliação; não afirmar sucesso integral com apenas uma das partes confirmada.
- Outbox/inbox, compensação ou outro padrão são opções técnicas, não escolhas assumidas neste caderno.

**Exemplo documental:** serviço externo confirma pagamento/ação, mas a gravação local falha. Estado RESULTADO_DESCONHECIDO até reconciliação por recibo/consulta confiável; retry cego pode duplicar efeito.

**Dependências:** E118-01, E118-02, E118-03, E118-09 e E118-10.  
**Riscos remanescentes:** sistemas externos sem consulta idempotente, retenção limitada e recibos não verificáveis.  
**Critério de saída:** matriz de estados; escopo/retensão de chaves; regra de colisão e expiração; protocolo de reconciliação; decisão do autor.

## 10. E118-08 — Independência probatória, linhagem e denominador

**Achado respondido:** A117-08.  
**Objetivo:** impedir que repetição editorial, sobreposição de unidades ou universo incerto gere falsa independência e percentuais artificiais.

### Modelo de evidência candidato

Cada item de evidência deve declarar: evidence_id; fonte imediata; fonte primária conhecida; cadeia de derivação; método de coleta; escopo temporal/geográfico/temático; alegação/unidade a que se relaciona; contribuição (total, parcial, contextual, contraditória); limitações; estado de autenticidade/integridade; e dependências conhecidas.

| Dimensão | Pergunta | Não confundir com |
|---|---|---|
| relevância | a evidência é pertinente à alegação? | independência |
| independência | deriva de origem probatória distinta? | número de publicações |
| confiabilidade | há base para confiar na fonte/método? | autoridade institucional automática |
| contribuição | que parte da unidade é sustentada? | cobertura integral automática |
| suficiência | o conjunto atende ao critério declarado? | quantidade bruta de documentos |

### Regras de agregação

1. Relatórios derivados da mesma fonte primária formam linhagem correlacionada; não contam automaticamente como confirmações independentes.
2. Evidência que sustenta unidades sobrepostas deve ter vínculo explícito com cada unidade e regra contra dupla contagem.
3. Atribuição fracionária só é permitida quando houver método justificável, denominador definido e regra reproduzível; não usar frações para fabricar precisão.
4. Denominador deve declarar universo, critérios de inclusão/exclusão, cobertura conhecida, data de referência e incerteza.
5. Se universo ou denominador forem desconhecidos, instáveis ou incompletos, bloquear percentual agregado; apresentar estado INDETERMINADO/PARCIAL e explicar a limitação.
6. Ausência de evidência não equivale a evidência de ausência, salvo desenho de observação que sustente essa inferência.
7. Contradições devem permanecer visíveis até regra de resolução justificada.

**Exemplo documental:** cinco matérias reproduzem o mesmo comunicado original. São cinco documentos, mas uma linhagem primária conhecida; podem aumentar a rastreabilidade da circulação, não a independência probatória.

**Dependências:** E118-01, E118-04, E118-05 e E118-10.  
**Riscos remanescentes:** independência é contextual; fontes comuns não detectadas e denominadores dinâmicos podem permanecer.  
**Critério de saída:** modelo de linhagem; regra de unidade e contribuição; método de denominador; exemplos de agregação bloqueada; decisão do autor.

## 11. E118-09 — Modelo de ameaça, custódia e resposta a incidente

**Achado respondido:** A117-09.  
**Objetivo:** explicitar contra quem, contra o quê e sob quais pressupostos os controles de custódia pretendem proteger.

### Ativos, ameaças e limites

| Ativo | Ameaças candidatas | Evidência/controle a especificar |
|---|---|---|
| artefato original | alteração, substituição, perda, cópia não autorizada | aquisição, integridade, acesso e versões |
| metadados e manifestos | adulteração, omissão, reordenação | trilha protegida, assinatura e reconciliação |
| credenciais | roubo, abuso, revogação tardia | autenticação, rotação, revogação e privilégio mínimo |
| ambiente de processamento | comprometimento, malware, operador malicioso | isolamento, inventário, logs e recuperação |
| trilha de custódia | alteração por agente privilegiado, lacunas | segregação de funções e verificações independentes |
| cópias/backup | exclusão, restauração contaminada, exposição | retenção, teste de restauração e controle de acesso |

O modelo deve declarar adversários considerados, capacidades presumidas, ativos, fronteiras de confiança, dependências externas, pressupostos e ameaças fora de escopo. Não declarar inviolabilidade, impossibilidade de adulteração ou segurança absoluta.

### Resposta a incidente candidata

1. DETECTAR: preservar alerta, origem, instante e evidência inicial.
2. CONTER: limitar credenciais, sessões, dispositivos ou fluxos suspeitos sem destruir vestígios.
3. PRESERVAR: criar cópias controladas, registrar cadeia de custódia e impedir sobrescrita.
4. INVESTIGAR: delimitar período, ativos, registros e dependências potencialmente afetados.
5. NOTIFICAR: seguir autoridade, obrigações e política aplicáveis, sem divulgar informação indevida.
6. RECUPERAR: restaurar a partir de base cuja integridade e proveniência tenham sido verificadas.
7. REAVALIAR: reabrir conclusões, evidências e decisões dependentes do ambiente comprometido.

Segregação de funções deve reduzir a possibilidade de um único agente controlar simultaneamente artefato, trilha, autorização e aprovação. Quando não for viável, registrar a limitação e exigir controle compensatório explicitamente aprovado.

**Dependências:** E118-01, E118-02, E118-03, E118-06, E118-07 e E118-10.  
**Riscos remanescentes:** controles reais só podem ser avaliados após definição de ambiente, ameaças e testes independentes.  
**Critério de saída:** modelo de ameaça contextual; matriz ativo × ameaça × controle × evidência; plano de incidente; política de segregação; avaliação independente antes de alegações de segurança; decisão do autor.

## 12. E118-10 — Maturidade, evidência mínima, autoridade e reabertura

**Achado respondido:** A117-10.  
**Objetivo:** impedir que rótulos de maturidade substituam evidência, autoridade e escopo de aprovação.

### Estados candidatos

| Estado | Significado | Evidência mínima candidata |
|---|---|---|
| RASCUNHO | conteúdo em elaboração | identificação e histórico |
| DOCUMENTADO | contrato descrito | versão, escopo, termos e rastreabilidade |
| REVISADO_DOCUMENTALMENTE | submetido a revisão registrada | parecer, achados e limitações |
| APROVADO_PELO_AUTOR | decisão expressa do autor | identidade da decisão, versão, escopo e ressalvas |
| IMPLEMENTADO | artefato técnico construído | versão, ambiente, manifesto e vínculo com contrato |
| TESTADO | testes definidos e executados | casos, ambiente, resultados, logs e limitações |
| VALIDADO_INDEPENDENTEMENTE | avaliação por parte independente | escopo, método, independência, relatório e exceções |
| BLOQUEADO | critério essencial não satisfeito | motivo, dependências e condição de desbloqueio |
| SUPERADO | substituído por versão/decisão posterior | vínculo explícito; histórico preservado |

Estados não são uma escada automática. Um item pode estar DOCUMENTADO e BLOQUEADO; TESTADO não implica VALIDADO_INDEPENDENTEMENTE; APROVADO_PELO_AUTOR não implica implementação; SUPERADO não significa apagado.

### Transições e reabertura

- Toda transição deve declarar estado anterior, novo estado, autoridade competente, artefato e versão, evidência, escopo, instante e ressalvas.
- Aprovação com pendências só é admissível se as pendências, riscos aceitos, responsável e prazo/condição forem explicitados pela autoridade competente.
- Alteração em esquema, política de autorização, regra temporal, grafo, evidência, modelo de ameaça ou critério de maturidade dispara análise de impacto sobre dependentes.
- Dependentes afetados passam a REAVALIAÇÃO_PENDENTE ou BLOQUEADO até que a compatibilidade seja demonstrada; não permanecem vigentes por inércia.
- Reabertura não apaga aprovação anterior: cria evento novo, registra motivo, escopo e resultados preservados.
- GPT-6 ou qualquer ferramenta de apoio não pode autoaprovar, certificar ou encerrar achados em nome do autor.

**Dependências:** todos os blocos E118-01 a E118-09.  
**Riscos remanescentes:** autoridade por domínio, critérios de independência e tratamento de emergência dependem de governança aprovada.  
**Critério de saída:** matriz de transições e autoridades; evidência mínima por estado; procedimento de bloqueio/exceção/reabertura; matriz de impacto; decisão expressa do autor.

## 13. Matriz de rastreabilidade A117 → E118

| Achado | Resposta principal | Dependências transversais | Estado após este caderno |
|---|---|---|---|
| A117-01 | E118-01 | E118-02 a E118-10 | ABERTO |
| A117-02 | E118-02 | E118-01, E118-06, E118-09, E118-10 | ABERTO |
| A117-03 | E118-03 | E118-01, E118-07, E118-09 | ABERTO |
| A117-04 | E118-04 | E118-01, E118-05, E118-08, E118-10 | ABERTO |
| A117-05 | E118-05 | E118-01, E118-04, E118-06, E118-07, E118-09 | ABERTO |
| A117-06 | E118-06 | E118-01, E118-02, E118-05, E118-09, E118-10 | ABERTO |
| A117-07 | E118-07 | E118-01, E118-02, E118-03, E118-09, E118-10 | ABERTO |
| A117-08 | E118-08 | E118-01, E118-04, E118-05, E118-10 | ABERTO |
| A117-09 | E118-09 | E118-01, E118-02, E118-03, E118-06, E118-07, E118-10 | ABERTO |
| A117-10 | E118-10 | todos os blocos | ABERTO |

## 14. Matriz de conflitos e dependências ocultas a verificar

| Interface | Possível conflito | Regra de contenção documental |
|---|---|---|
| envelope × autorização | produtor declarado pode ser confundido com sujeito autenticado | separar declaração, autenticação e decisão de autorização |
| aquisição × digest | digest parcial pode ser rotulado como integral | escopo do digest obrigatório |
| grafo × temporalidade | snapshot pode misturar versões válidas em tempos distintos | snapshot identifica versão e eixo temporal |
| consulta × privacidade | vazio pode ocultar dados restritos | estados RESTRITO/PARCIAL/INDETERMINADO |
| idempotência × custódia | retry pode duplicar efeito e trilha | separar evento, chave, entrega e recibo |
| evidência × grafo | cópias derivadas podem parecer independentes | linhagem explícita e dependência probatória |
| maturidade × mudança | aprovação antiga pode sobreviver a contrato alterado | reabertura e análise de impacto obrigatórias |
| esquema × serialização | leitor pode interpretar bytes iguais de formas distintas | serialização canônica ainda precisa de especificação separada |

**Pendência crítica preservada:** este caderno não define ainda uma serialização canônica completa. Codificação, normalização Unicode, ordenação, números, datas, valores nulos, campos desconhecidos, escapes, duplicidade de chaves e representação de assinaturas devem ser tratados em revisão específica antes de alegar interoperabilidade determinística.

## 15. Cenários T118 — propostas documentais, não executadas

| ID | Cenário | Propriedade a especificar |
|---|---|---|
| T118-01 | leitor antigo recebe registro com campo obrigatório desconhecido e esquema posterior | compatibilidade e falha segura |
| T118-02 | credencial válida tenta ação fora do mandato; delegação expira durante a operação | separação autenticação/autorização e revogação |
| T118-03 | aquisição interrompida, retomada com bloco repetido, bloco divergente e tamanho total desconhecido | completude, retomada e digest por escopo |
| T118-04 | correção alcança grafo com ciclo, fan-out excedido e alteração concorrente | terminação, snapshot e propagação parcial |
| T118-05 | evento tem relógio incerto, registro atrasado e correção retroativa | eixos temporais e ordenação indeterminada |
| T118-06 | consulta vazia em escopo autorizado enquanto existem dados restritos fora dele; cache de outro sujeito | não inferência, isolamento e cache |
| T118-07 | efeito externo confirmado, falha local, retry após expiração e colisão de chave | reconciliação e prevenção de duplicidade |
| T118-08 | múltiplas publicações derivadas de uma fonte sustentam unidades sobrepostas com denominador incompleto | independência, atribuição e bloqueio de agregação |
| T118-09 | operador privilegiado compromete dispositivo, altera artefato e tenta reescrever a trilha | ameaça interna, segregação e incidente |
| T118-10 | mudança transversal após aprovação afeta dependentes parcialmente avaliados | transição, análise de impacto e reabertura |

**Estado dos T118:** dez cenários propostos; nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais.

## 16. Decisões reservadas ao autor

Continuam reservadas ao autor, entre outras: envelope obrigatório e catálogo de tipos; política de compatibilidade; formato e serialização canônica; identidade/credenciais e autoridade; política de autorização e delegação; estados e protocolo de aquisição; admissão de ciclos no grafo; limites de fan-out; convenção de intervalos temporais; política de divulgação; retenção e expiração de chaves; método de independência probatória e denominador; modelo de ameaça e controles; autoridades e critérios de transição.

Este caderno não escolhe algoritmos criptográficos, protocolos, bancos de dados, mecanismos de autenticação, tecnologias de armazenamento, algoritmos de grafo ou padrões de mensageria. Tais escolhas dependem do contexto e de decisão expressa, acompanhada de análise técnica específica.

## 17. Estado real, conclusão e próxima etapa

**Realizado documentalmente:** recuperação e leitura do Caderno 117; elaboração de dez respostas candidatas E118-01 a E118-10; matriz de rastreabilidade; análise de interfaces e conflitos; dez cenários T118 propostos.

**Não realizado:** aprovação do autor; implementação; fixtures executáveis; execução de testes; fuzzing; benchmark; prova formal; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A117.

**Conclusão:** o Caderno 118 organiza respostas candidatas aos dez achados A117 e explicita interfaces que precisam ser tratadas em conjunto. Não demonstra que os achados foram resolvidos. Permanecem especialmente pendentes a serialização canônica, a definição de autoridades, os perfis operacionais, os critérios quantitativos de completude e os mecanismos técnicos que só podem ser avaliados em implementação e teste.

**Estado:** A117-01 a A117-10 permanecem ABERTOS. E118-01 a E118-10 são propostas documentais sujeitas à revisão e decisão do autor. Achados anteriores permanecem nos estados registrados em seus respectivos cadernos; nenhuma baixa é inferida.

**Preservação:** Fórmulas 001–122, Cadernos 001–117 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por este caderno.

**Próxima etapa recomendada:** Caderno Técnico Experimental 119 — revisão adversarial integrada do Caderno 118, com foco especial em ambiguidades de serialização, colisões entre estados, consistência de transições, conflitos de autorização/visibilidade, garantias de retomada e condições de reabertura. A revisão deverá manter todos os achados abertos até que seus critérios de saída sejam demonstrados e aprovados.
