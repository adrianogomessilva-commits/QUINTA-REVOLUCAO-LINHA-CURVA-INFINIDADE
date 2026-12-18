# Caderno Técnico Experimental 103 — Revisão adversarial do Caderno 102

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes Da Silva  
**Local de início:** São Paulo, Brasil  
**Data e hora de início:** 16 de dezembro de 2026, às 09h49min12s (horário de Brasília, UTC−3)  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão adversarial documental; não é auditoria independente, implementação ou validação computacional  
**Base:** Cadernos 072, 084, 090–102

## 1. Objetivo e limites

Esta revisão procura condições em que as respostas propostas no Caderno 102 ainda permitam interpretações incompatíveis, decisões não reproduzíveis, falsos estados de segurança ou encerramento prematuro. Os achados são lacunas documentais e de especificação; não são defeitos observados em software, pois nenhum parser ou adaptador foi executado.

A revisão preserva as decisões ainda pendentes. Não escolhe protocolo de transporte, política A/B de chaves duplicadas, tecnologia criptográfica, perfil de recursos ou autoridade de governança. Não altera as condições matemáticas LP/Farkas do Caderno 072, nem renumera ou substitui Fórmulas 001–122.

**Não realizado:** implementação, execução de fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise de código, auditoria independente ou validação de segurança. Os casos ao final são propostas com oráculos esperados, não resultados experimentais.

## 2. Resumo dos achados

Foram identificados dez achados: oito de prioridade crítica para uma especificação implementável (P0) e dois de prioridade alta (P1).

| ID | Prioridade | Tema | Consequência se não corrigido |
|---|---|---|---|
| A103-01 | P0 | Evidência de framing e revogação | Níveis subjetivos e conclusões que não podem ser reproduzidas |
| A103-02 | P0 | Semântica de P/C/L e quatro estados | Combinações contraditórias ou sem resultado determinístico |
| A103-03 | P0 | Identidade, sequência, replay e reinício | Mistura de unidades, aceitação de eventos antigos ou perda silenciosa |
| A103-04 | P0 | Modelo de ameaças sem critérios de aceitação | Escolha de controles sem demonstrar proteção adequada |
| A103-05 | P0 | Status histórico e autoridade | Decisão normativa inferida indevidamente ou bloqueio indefinido |
| A103-06 | P0 | Contadores, rollback e efeitos laterais | Métricas divergentes e dupla contagem/reprocessamento |
| A103-07 | P1 | Privacidade, retenção e integridade de logs | Vazamento de dados ou confiança excessiva no registro |
| A103-08 | P0 | Gramática JSON e precedência de erros | Parsers distintos aceitam/rejeitam o mesmo fluxo |
| A103-09 | P1 | Proveniência e independência | Alegações de cadeia de custódia ou auditoria não demonstradas |
| A103-10 | P0 | Máquina de estados e encerramento | Achado encerrado sem satisfazer evidências exigidas |

## 3. Achados detalhados

### A103-01 — Os níveis de evidência de framing ainda não têm critérios de promoção verificáveis (P0)

**Referência:** E102-01.

O Caderno 102 distingue evento observado, consistência estrutural, framing validado e origem autenticada, mas não define a evidência mínima nem o procedimento de verificação para cada transição. “Implementação identificada verificou” não basta: uma implementação pode estar errada, usar configuração divergente ou validar um protocolo diferente daquele efetivamente utilizado.

Também falta delimitar o alcance da revogação. Uma falha descoberta em uma versão do adaptador invalida todas as unidades processadas por ela, apenas as unidades sob uma configuração específica, ou somente as conclusões dependentes da regra violada? Sem escopo e política de reavaliação, o registro de revogação pode ser insuficiente ou excessivamente amplo.

**Correção requerida:** definir, para cada nível, artefatos de entrada, versão do protocolo, configuração imutável, método de verificação, resultado reproduzível, limites do que foi provado e vínculo entre unidade, adaptador e execução. A autenticação deve identificar identidade esperada, credencial, raiz de confiança, validade temporal, revogação e ameaça de comprometimento. Definir escopo da revogação, dependências afetadas e regra para reprocessar ou reclassificar resultados históricos.

**Critério de saída:** um terceiro, usando os artefatos identificados, consegue reproduzir a decisão do nível e determinar precisamente quais conclusões são revogadas. A103-01 permanece aberto.

### A103-02 — P/C/L com quatro estados não possui álgebra de combinação nem tabela de consistência (P0)

**Referência:** E102-02.

A enumeração TRUE/FALSE/UNKNOWN/NOT_APPLICABLE não define, por si, como combinar evidências. É necessário distinguir pelo menos: valor lógico da proposição; estado epistêmico da evidência; aplicabilidade do teste; e estado operacional do parser. Misturar essas dimensões pode gerar resultados contraditórios.

Exemplo: C=TRUE pressupõe término conforme protocolo identificado; L=TRUE pressupõe comprimento total conhecido por framing confiável. O documento não define se “framing suficiente” e “framing validado” são equivalentes, nem o que ocorre quando uma fonte declara comprimento e outra contradiz. Tampouco define quais combinações são impossíveis, inválidas, desconhecidas ou apenas suspeitas. NOT_APPLICABLE não pode ser combinado como se fosse TRUE ou FALSE.

**Correção requerida:** formalizar cada predicado em linguagem inequívoca; separar estado da proposição e estado da evidência; estabelecer regras de precedência e conflitos entre fontes; publicar tabela exaustiva de combinações e estados impossíveis; definir como P/C/L influenciam o veredito sem criar estados incompatíveis com o catálogo do Caderno 072. Manter B como limite do parser, independente do comprimento total da unidade e do limite do transporte.

**Critério de saída:** cada combinação admissível tem resultado único; cada combinação contraditória tem tratamento definido; exemplos-limite são resolvidos sem interpretação informal. A103-02 permanece aberto.

### A103-03 — Identificadores e offsets não bastam para proteger contra replay e ambiguidade temporal (P0)

**Referência:** E102-03.

Sessão, unidade, offset e número de sequência são requisitos, mas não constituem ainda um protocolo de identidade. Faltam regras para unicidade global ou por sessão, geração de identificadores, colisão, expiração, persistência entre reinícios, ordenação concorrente, janela de replay e distinção entre retransmissão legítima e duplicação maliciosa.

“Nova época/sessão” é uma direção, não uma regra operacional. Também falta definir se um evento pode ser aceito fora de ordem e reordenado, ou se deve ser rejeitado. Uma recuperação que reutilize identificadores sem prova de continuidade pode misturar estado de parsing de unidades distintas.

**Correção requerida:** especificar ciclo de vida e escopo dos identificadores; associação entre sessão/unidade/evento; política de replay; monotonicidade e reinício de sequência; tratamento de concorrência, retransmissão, duplicata, lacuna, sobreposição e término; e recuperação após crash. Definir invariantes independentes do protocolo escolhido e, depois, um perfil concreto.

**Critério de saída:** duas execuções com eventos reordenados, repetidos ou reiniciados têm comportamento determinístico e não misturam unidades; replay não é confundido com continuação legítima. A103-03 permanece aberto.

### A103-04 — O modelo de ameaças é uma lista de tópicos, não uma análise verificável (P0)

**Referência:** E102-04.

A lista de ativos, adversários e superfícies é útil, mas não exige método de priorização, cenário de ataque, probabilidade/impacto, pressupostos, controle associado, risco residual ou critério de aceitação. Sem esses elementos, a seleção de digest, assinatura, armazenamento e rollback continuará sendo uma escolha de preferência, não uma decisão rastreável.

Também não se delimita o que está fora do modelo: comprometimento do sistema operacional, administrador malicioso, falha física, relógio incorreto, dependência comprometida, perda de chave, indisponibilidade da raiz de confiança ou recuperação de backup.

**Correção requerida:** criar matriz ameaça → ativo → capacidade do adversário → pré-condição → impacto → controle → evidência → risco residual → responsável pela aceitação. Declarar explicitamente pressupostos e exclusões. Não atribuir segurança absoluta; definir objetivos mensuráveis e critérios de teste por ameaça.

**Critério de saída:** cada controle tecnológico escolhido responde a uma ameaça identificada e possui evidência e risco residual registrados. A103-04 permanece aberto.

### A103-05 — A recuperação do histórico 084 não define como decidir quando o registro está incompleto (P0)

**Referência:** E102-05.

O Caderno 102 corretamente proíbe inferir aprovação a partir de publicação, commit ou ausência de objeção. Porém, “recuperação documental conclusiva” pode ser impossível: pode não existir ata, decisão explícita ou artefato preservado. Falta um procedimento de encerramento para a investigação histórica quando a evidência não existe.

Além disso, a frase “a decisão normativa final pertence ao autor” não resolve a diferença entre recuperar uma decisão antiga e tomar uma nova decisão. Uma decisão nova não pode ser retroativamente descrita como se fosse a aprovação original do Caderno 084.

**Correção requerida:** separar (1) reconstrução do estado histórico, com evidência disponível e lacunas; (2) decisão normativa nova, com data, autor, justificativa, versão e efeito prospectivo; e (3) migração de artefatos. Se o registro histórico for irrecuperável, manter o status antigo como INDETERMINADO e permitir uma decisão nova sem reescrever o passado.

**Critério de saída:** o registro diferencia explicitamente “não foi possível comprovar decisão anterior” de “decisão nova tomada agora”. A103-05 permanece aberto até decisão documentada.

### A103-06 — Contadores e rollback ainda carecem de modelo transacional e semântica de concorrência (P0)

**Referência:** E102-06.

A lista de contadores separa unidades diferentes, mas não define atomicidade, escopo por sessão/unidade, snapshot, concorrência, overflow, saturação, cancelamento, falha entre incremento e confirmação, nem relação entre estado do parser e contadores persistidos. “Reverter apenas efeitos ainda não confirmados” pressupõe uma fronteira de confirmação que não foi definida.

O termo “entrada liberada” também pode significar memória efetivamente devolvida, remoção lógica ou redução do orçamento contabilizado. São fenômenos diferentes. Reprocessamento de chunk exige identificador ou mecanismo idempotente; não basta uma proibição textual de dupla contagem.

**Correção requerida:** definir máquina de estados transacional para cada contador; unidade e escopo; evento de incremento; ponto de confirmação; comportamento em falha/cancelamento; política de overflow; idempotência; concorrência; e distinção entre retenção lógica, alocação física e liberação de memória. Não usar um contador diagnóstico como prova de limite de segurança sem demonstrar sua integridade.

**Critério de saída:** sequência de eventos repetida, interrompida e retomada produz contagens reproduzíveis e invariantes verificáveis. A103-06 permanece aberto.

### A103-07 — A política de logs não define minimização mensurável nem ciclo de vida (P1)

**Referência:** E102-07.

“Minimização por padrão” não indica quais campos são permitidos, quais são proibidos, nem como tratar identificadores persistentes, endereços IP, timestamps, hashes de payloads pequenos ou dados que possam ser reidentificados. Um digest pode permitir confirmação por tentativa sobre conteúdo previsível. A retenção e a redação também precisam considerar cópias, backups e exportações.

**Correção requerida:** classificar campos por sensibilidade e finalidade; definir lista permitida e lista proibida; estabelecer retenção, descarte verificável, controle de acesso, exportação, backups e resposta a incidentes. Separar integridade do conteúdo do log, autenticação do emissor e confiança no relógio. Hash não prova autoria nem data.

**Critério de saída:** cada campo do log tem finalidade, classificação, acesso e retenção definidos; o modelo de integridade é testado contra adulteração e não é descrito além do que demonstra. A103-07 permanece aberto.

### A103-08 — A descrição da gramática JSON ainda não fixa uma linguagem normativa completa (P0)

**Referência:** E102-08 e histórico dos Cadernos 084–100.

A enumeração de camadas e elementos sintáticos é um roteiro, não uma gramática executável. Persistem decisões relevantes: aceitação de BOM; tratamento de surrogate escapado isolado e pares; igualdade de nomes após decodificação; política global ou por objeto para chaves duplicadas; números extremos; profundidade máxima; limite de tokens; strings longas; UTF-8 parcial no limite B; raiz escalar versus objeto; espaços; dados residuais; e precedência entre erro lexical, sintático, limite de recurso e fim de fluxo.

A expressão “primeira evidência” precisa ser definida para entradas fragmentadas. O mesmo fluxo lógico deve produzir o mesmo diagnóstico, mas o primeiro evento observado pode depender da fragmentação e do momento em que o parser recebe EOF. A distinção entre primeiro erro demonstrável e primeiro erro reportado deve ser normativa.

**Correção requerida:** selecionar e versionar uma gramática JSON de referência; registrar explicitamente as decisões de perfil que a restringem; definir bytes, Unicode, escapes, números, duplicatas, raiz, trailing data, profundidade e limites; estabelecer precedência de erros e regra de diagnóstico invariável à fragmentação. Compatibilizar cada decisão com os registros históricos sem presumir que a proposta do Caderno 084 foi aprovada.

**Critério de saída:** uma suíte de conformidade com oráculos explícitos demonstra aceitação/rejeição e diagnóstico estáveis para a mesma sequência de octetos, independentemente de como ela foi fragmentada. A103-08 permanece aberto.

### A103-09 — Proveniência e cadeia de custódia não especificam integridade da coleta (P1)

**Referência:** E102-09.

Identificador estável, origem declarada e histórico de transformação não garantem que o artefato coletado seja o original, que o relógio esteja correto ou que a pessoa responsável seja quem afirma ser. A cadeia de custódia precisa começar na aquisição, não apenas no primeiro registro interno. Também falta definir como preservar evidências quando o próprio repositório ou conta responsável estiver comprometido.

**Correção requerida:** documentar aquisição, cópia original, verificação de integridade, relógio/fuso e incerteza temporal, acesso, transferências, transformações, armazenamento, backups e incidentes. Distinguir prova de integridade do arquivo, autenticidade da origem e confiabilidade do processo de coleta. Para “auditoria independente”, exigir declaração verificável de escopo, competência, independência, conflitos e método.

**Critério de saída:** um revisor consegue reconstruir a cadeia e identificar lacunas sem depender exclusivamente da declaração de quem coletou. A103-09 permanece aberto.

### A103-10 — Os estados do ciclo de vida não definem transições nem autoridade de encerramento (P0)

**Referência:** E102-10.

OPEN, DOCUMENTALLY_RESPONDED, DECISION_RECORDED, IMPLEMENTED, TESTED, VALIDATED e CLOSED são rótulos, não uma máquina de estados. Não está definido se são estados mutuamente exclusivos, etapas cumulativas, dimensões independentes ou se um achado pode ser implementado sem decisão formal. “Todos os critérios previamente definidos” é circular se os critérios não forem fixados antes do trabalho.

**Correção requerida:** estabelecer máquina de estados ou vetor de dimensões, transições permitidas, pré-condições, evidências obrigatórias, responsável e histórico imutável. Definir se CLOSED exige validação independente ou se pode haver encerramento interno com escopo limitado. Reabertura deve preservar a decisão anterior e registrar nova evidência. Critérios de saída devem ser definidos antes da execução do trabalho.

**Critério de saída:** cada transição é rastreável a evidência e autoridade; não existe transição automática por publicação; reabertura não apaga histórico. A103-10 permanece aberto.

## 4. Avaliação dos dez fixtures do Caderno 102

Os dez fixtures são pertinentes como temas, mas ainda não são testes executáveis: não apresentam entradas completas, perfil de referência, estado inicial, sequência exata de eventos, saída esperada, código de diagnóstico ou critério de aprovação.

A próxima versão deve transformar cada fixture em caso reproduzível com:
1. identificador e requisito coberto;
2. bytes exatos de entrada e fragmentação aplicada;
3. perfil e limites imutáveis;
4. estado inicial e sequência de eventos;
5. resultado esperado por camada;
6. offset e diagnóstico esperado, quando aplicável;
7. contadores esperados;
8. resultado de segurança esperado;
9. condição de aprovação/reprovação.

Nenhum fixture do Caderno 102 foi executado nesta revisão.

## 5. Novos casos adversariais propostos — não executados

| ID | Cenário | Oráculo esperado |
|---|---|---|
| T103-01 | Adaptador declara framing validado, mas a versão/protocolo não corresponde ao perfil | Não promover evidência; registrar incompatibilidade |
| T103-02 | C=TRUE com comprimento contraditório ou delimitação não verificável | Conflito explícito/UNKNOWN; nunca aceitar combinação silenciosamente |
| T103-03 | Repetição de evento após reinício com identificador reutilizado | Rejeitar ou classificar replay conforme regra versionada; não misturar estado |
| T103-04 | Digest correto de artefato produzido por emissor não autenticado | Integridade de conteúdo não implica autenticidade de origem |
| T103-05 | Ausência de registro de aprovação histórica do Caderno 084 | Manter INDETERMINADO; decisão nova deve ter registro próprio |
| T103-06 | Crash entre incremento de contador e confirmação de membro | Recuperação idempotente, sem dupla contagem |
| T103-07 | Log inclui hash de payload previsível e identificador persistente | Aplicar classificação/minimização definida; não presumir anonimização |
| T103-08 | JSON com UTF-8 parcial, surrogate isolado, duplicata e trailing data | Resultado segundo gramática/perfil versionados e precedência explícita |
| T103-09 | Artefato alterado antes da primeira aquisição registrada | Cadeia incompleta; não alegar origem ou integridade original |
| T103-10 | Achado CLOSED e depois surge evidência contraditória | Reabrir com novo evento; preservar estado e evidência anteriores |

**Estado:** dez casos propostos; nenhum foi executado.

## 6. Matriz consolidada

| Achado | Estado após revisão | Próximo trabalho necessário |
|---|---|---|
| A103-01 | Aberto | Critérios verificáveis por nível e escopo de revogação |
| A103-02 | Aberto | Semântica formal e tabela exaustiva P/C/L |
| A103-03 | Aberto | Identidade, replay, concorrência e recuperação |
| A103-04 | Aberto | Modelo de ameaças com critérios de aceitação |
| A103-05 | Aberto | Separar reconstrução histórica de decisão nova |
| A103-06 | Aberto | Modelo transacional dos contadores |
| A103-07 | Aberto | Política mensurável de logs e retenção |
| A103-08 | Aberto | Gramática/perfil versionado e precedência |
| A103-09 | Aberto | Aquisição e cadeia de custódia verificáveis |
| A103-10 | Aberto | Máquina de estados e transições auditáveis |

## 7. Conclusão e próxima etapa

O Caderno 102 foi um avanço documental: separou evidência, decisão, implementação e validação; preservou a incerteza histórica do Caderno 084; e evitou escolher tecnologias sem modelo de ameaças. A revisão 103, contudo, demonstra que os requisitos ainda não estão suficientemente operacionais para congelamento ou implementação independente.

A prioridade seguinte não deve ser acrescentar mais terminologia. Deve ser converter as lacunas em contratos verificáveis, sem antecipar decisões do autor. Recomenda-se que o Caderno 104 seja uma **errata controlada dos achados A103-01 a A103-10**, mantendo expressamente em aberto as decisões que exigem escolha do autor, evidência histórica ou avaliação especializada.

**Estado final:** revisão adversarial documental concluída; dez achados registrados; dez novos casos propostos e não executados. Não houve implementação, teste, fuzzing, benchmark, validação computacional ou auditoria independente. Caderno 102 requer errata controlada. Fórmulas 001–122 e condições matemáticas LP/Farkas preservadas.
