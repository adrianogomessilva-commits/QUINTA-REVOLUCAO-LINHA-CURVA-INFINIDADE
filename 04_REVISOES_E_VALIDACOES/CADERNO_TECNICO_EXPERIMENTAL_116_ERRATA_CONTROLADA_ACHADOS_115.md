# Caderno Técnico Experimental 116 — Errata controlada dos achados A115-01 a A115-10

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata controlada documental; proposta técnica não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno 115 — Revisão adversarial do Caderno 114  
**Escopo:** responder documentalmente aos achados A115-01 a A115-10, sem declarar seu encerramento.

## 1. Objetivo, método e limites

Este caderno transforma cada lacuna identificada no Caderno 115 em um contrato candidato, com vocabulário, invariantes, casos-limite, dependências e critérios de saída. A errata busca reduzir ambiguidades e tornar explícitas as decisões ainda necessárias. Não converte propostas em regras aprovadas: toda escolha normativa permanece sujeita à decisão expressa do autor.

A análise é exclusivamente documental. Não houve implementação, execução de código, criação de fixtures executáveis, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T116 são propostas para futura especificação e teste; não são resultados.

Preservam-se as Fórmulas 001–122, os Cadernos 001–115 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva. GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Vocabulário controlado provisório

| Termo | Uso candidato neste caderno | Limite semântico |
|---|---|---|
| Objeto | unidade identificável descrita por um perfil | não implica verdade, validade ou autenticidade |
| Perfil | declaração versionada das dimensões e regras aplicáveis a uma classe de objeto | não pode ser inferido silenciosamente |
| Escopo | domínio delimitado no qual uma afirmação ou avaliação vale | escopos diferentes não são automaticamente comparáveis |
| Autoridade | entidade/ator autorizado para uma operação dentro de um mandato | identidade declarada não prova autoridade |
| Original adquirido | sequência de bytes preservada no momento da aquisição documentada | não equivale à interpretação nem à canonicalização |
| Observação | dado registrado com origem, método e contexto | não é, por si só, conclusão |
| Indeterminado | estado explícito quando a informação disponível não permite conclusão | não significa falso, zero ou inexistente |
| Não pesquisado | domínio ou caminho que não foi examinado | não significa ausência |
| Contradito | coexistência de afirmações incompatíveis dentro de escopo declarado | não autoriza escolher uma sem regra |
| Snapshot | visão consistente referida a uma versão/ponto de corte declarado | não é estado atual universal |

Os termos acima são candidatos de trabalho. Colisões com definições já aprovadas em fórmulas ou cadernos anteriores devem ser resolvidas por mapeamento explícito, nunca por substituição retroativa.

## 3. E116-01 — Perfis de objeto, dimensões obrigatórias e escopo

**Achado de origem:** A115-01.  
**Objetivo:** impedir que estados de objetos com dimensões ou escopos incompatíveis sejam tratados como equivalentes.

### 3.1 Contrato candidato

Cada classe de objeto deve referenciar um perfil identificado e versionado. O perfil declara: dimensões obrigatórias, opcionais e proibidas; tipos e domínios admitidos; dependências entre dimensões; regras de ausência; escopo de aplicação; e política de compatibilidade. Um registro de objeto deve identificar o perfil exato utilizado, sem depender de defaults implícitos.

| Campo do perfil | Conteúdo mínimo proposto |
|---|---|
| profile_id / profile_version | identidade estável e versão imutável |
| object_class | classe à qual o perfil se aplica |
| required_dimensions | dimensões que devem estar presentes |
| optional_dimensions | dimensões que podem estar ausentes |
| forbidden_dimensions | dimensões incompatíveis com a classe |
| value_domains | tipo, domínio e restrições de cada dimensão |
| dependency_rules | condições entre dimensões |
| absence_policy | significado de ausente, não aplicável e desconhecido |
| scope_schema | campos que identificam sujeito, atributo, domínio e período |
| compatibility_policy | critérios para comparar objetos/perfis |

### 3.2 Invariantes candidatos

1. Todo objeto avaliável referencia exatamente um perfil e uma versão, salvo estado explicitamente não interpretável.
2. Dimensão obrigatória ausente bloqueia a avaliação pertinente; não recebe valor padrão nem zero.
3. Dimensão proibida presente produz erro de conformidade do perfil, preservando o registro original.
4. Resultado local conserva sujeito, atributo, escopo e período; agregação é operação separada e rastreável.
5. Comparação exige compatibilidade explícita entre classe, versão de perfil, dimensões e escopo.
6. Mudança de perfil cria nova versão; não reescreve silenciosamente objetos históricos.

### 3.3 Casos-limite e exemplo documental

Se duas observações descrevem a mesma alegação, mas uma se refere a uma região e outra a um país inteiro, a coincidência do nome da alegação não autoriza comparação direta. O resultado deve ser COMPATÍVEL, INCOMPATÍVEL ou INDETERMINADO segundo política declarada. Se uma dimensão obrigatória estiver ausente, o resultado fica bloqueado nessa dimensão, sem converter ausência em inexistência.

### 3.4 Dependências e riscos remanescentes

Depende de E116-08 para unidades e agregação, E116-04 para linhagem e E116-10 para aprovação de perfis. Resta decidir catálogo de classes, granularidade de escopo, compatibilidade entre versões e quem pode publicar perfis.

**Critério de saída:** catálogo versionado; matriz classe × dimensão × obrigatoriedade; esquema de escopo; exemplos compatíveis/incompatíveis; regras para ausência; aprovação expressa do autor.

## 4. E116-02 — Autoridade, namespace, colisão e migração

**Achado de origem:** A115-02.  
**Objetivo:** separar identidade lógica, autenticidade da declaração e autoridade para emitir ou alterar registros.

### 4.1 Contrato candidato

Identificadores devem ser qualificados por namespace. O namespace aponta para um registro de autoridade, mandato, escopo e período de vigência. O sistema distingue: identificador declarado; autoridade alegada; autoridade verificada por procedimento definido; e autoridade revogada, suspensa ou comprometida. O digest identifica conteúdo, não legitimidade.

| Elemento | Regra candidata |
|---|---|
| namespace_id | identificador único, não reutilizável |
| authority_id | ator ou entidade responsável pelo namespace |
| delegation | mandato, escopo, início, fim e delegante |
| verification_method | método e evidência de verificação |
| collision_record | IDs conflitantes, descobridor, data e resolução pendente/concluída |
| revocation_event | motivo, autoridade competente, alcance e efeito temporal |
| alias_map | relação entre identificadores antigos e novos, sem apagar o original |
| migration_manifest | mapeamento, versão, referências afetadas e verificações |

### 4.2 Invariantes candidatos

1. Namespace não é prova automática de identidade real ou legitimidade.
2. Colisão não é resolvida escolhendo silenciosamente o registro mais recente.
3. Revogação afeta operações futuras conforme escopo e tempo declarados; não apaga a história de emissões anteriores.
4. Alias não equivale a identidade: toda equivalência deve ser explicitamente tipada e justificada.
5. Migração mantém referência ao identificador anterior e registra cada transformação.
6. Autoridade comprometida gera estado de confiança indeterminado ou contestado até procedimento de resolução; não invalida automaticamente todo o acervo.

### 4.3 Casos-limite

Dois emissores reivindicam o mesmo namespace; uma autoridade delega além do próprio mandato; uma chave/credencial é comprometida; um namespace é transferido; uma migração deixa referências externas sem destino. Em cada caso, o registro histórico permanece preservado e a resolução é explícita, versionada e contestável.

**Critério de saída:** procedimento de criação/delegação/verificação/revogação; política de colisão; modelo de alias e migração; exemplos de comprometimento e duplicidade; decisão do autor sobre autoridade competente e meios aceitáveis de prova.

## 5. E116-03 — Aquisição, parsing, validação e canonicalização

**Achado de origem:** A115-03.  
**Objetivo:** impedir que a interpretação destrua ou oculte o material originalmente recebido.

### 5.1 Pipeline candidato

Separar formalmente as etapas: (A) aquisição; (B) preservação do original; (C) análise sintática; (D) validação estrutural/esquema; (E) interpretação semântica; (F) canonicalização quando definida; (G) relatório de resultado. Cada etapa produz seu próprio estado e referência ao artefato de entrada.

| Etapa | Saída mínima | Falha possível |
|---|---|---|
| Aquisição | evento, agente, método, instante/intervalo, origem declarada | aquisição incompleta ou não autorizada |
| Preservação | bytes originais, tamanho, digest e local protegido | integridade não demonstrada |
| Parsing | árvore/estrutura ou erro sintático | entrada malformada/ambígua |
| Validação | relatório de conformidade com esquema/perfil | tipo, campo ou limite inválido |
| Interpretação | valores semânticos com proveniência | significado indeterminado |
| Canonicalização | representação canônica vinculada à versão da regra | não aplicável ou falha de canonicalização |
| Relatório | estados, erros, avisos e referências a todas as etapas | relatório incompleto |

### 5.2 Regras candidatas

1. O original é preservado antes de transformações interpretativas, quando tecnicamente e legalmente possível.
2. Falha em uma etapa não é convertida em ausência de conteúdo; o estado de falha e o material disponível são registrados.
3. A gramática e os esquemas são versionados e identificados no resultado.
4. Campos duplicados, ordem, codificação, normalização Unicode, números, valores especiais, profundidade, tamanho e extensões precisam de regra explícita por formato.
5. Limites de recursos são parte do perfil de parsing; atingir limite resulta em NÃO_COMPLETO ou BLOQUEADO, não em sucesso parcial silencioso.
6. Canonicalização não elimina comentários, campos desconhecidos ou bytes originais sem política declarada e trilha de transformação.
7. Uma representação canônica só pode ser comparada com outra sob a mesma regra ou sob relação de compatibilidade demonstrada.

### 5.3 Classes de resultado candidatas

- PARSE_OK: estrutura reconhecida conforme gramática declarada.
- PARSE_ERROR: estrutura não reconhecida; original preservado quando disponível.
- SCHEMA_INVALID: estrutura reconhecida, mas incompatível com o esquema.
- SEMANTIC_UNKNOWN: estrutura legível, significado não determinado.
- RESOURCE_LIMIT: processamento interrompido por limite declarado.
- CANONICALIZATION_UNAVAILABLE: não há regra canônica aplicável.
- CANONICALIZATION_ERROR: transformação falhou; original e erro permanecem vinculados.

**Critério de saída:** gramática e perfis versionados; ordem normativa das etapas; limites; catálogo de erros; política de preservação e extensão; vetores de entrada válida, inválida, duplicada e ambígua; aprovação do autor.

## 6. E116-04 — Linhagem granular e autoridade de correção

**Achado de origem:** A115-04.  
**Objetivo:** propagar correções apenas às conclusões realmente dependentes, sem apagar o histórico nem atribuir autoridade indevida.

### 6.1 Modelo candidato de linhagem

Uma relação de derivação deve declarar origem, destino, tipo, granularidade, transformação, versão do método, escopo, responsável e intervalo temporal. Granularidades candidatas: artefato, documento, seção, trecho, campo, dado, método, observação, alegação e conclusão. Uma relação não pode presumir que todo o documento foi afetado quando a mudança atinge apenas um segmento.

| Evento de fonte | Significado candidato | Efeito inicial |
|---|---|---|
| CONTESTAÇÃO | questionamento ainda não confirmado | marca contestação; não retrata |
| CORREÇÃO | alteração autorizada de conteúdo delimitado | cria versão corrigida e avalia descendentes afetados |
| RETRATAÇÃO | retirada formal por autoridade competente | invalida uso conforme escopo e regra |
| EXPIRAÇÃO | fim de validade temporal previsto | limita uso após o prazo |
| INDISPONIBILIDADE | fonte não acessível no momento | não prova falsidade nem revogação |
| COMPROMETIMENTO | integridade/autenticidade sob suspeita | suspende confiança conforme política |

### 6.2 Invariantes candidatos

1. Evento de contestação não equivale a correção ou retratação.
2. Correção identifica segmento/atributo e versão afetados.
3. Cada conclusão derivada mantém caminho de proveniência até as fontes e métodos relevantes.
4. Propagação é calculada por dependência, escopo e granularidade; efeito parcial não se amplia sem justificativa.
5. Conclusões afetadas entram em REAVALIAÇÃO ou INDETERMINADO até nova análise, não são automaticamente substituídas por conclusão oposta.
6. Histórico de versões, contestações e decisões é append-only no sentido documental: correções acrescentam eventos, não apagam registros anteriores.

### 6.3 Exemplo

Uma fonte corrige um número em uma tabela. Conclusões que dependem daquele campo entram em revisão; conclusões derivadas de outras seções independentes não são automaticamente invalidadas. Se não for possível mapear a dependência com precisão, a abrangência do impacto fica INDETERMINADA e deve ser explicitada.

**Critério de saída:** taxonomia de eventos; granularidade suportada; matriz evento × autoridade × efeito; regras de propagação parcial; exemplos de correção, contestação e indisponibilidade; decisão do autor sobre autoridades aceitas.

## 7. E116-05 — Tempo, incerteza e conflito entre relógios

**Achado de origem:** A115-05.  
**Objetivo:** evitar ordenações temporais mais fortes do que a evidência permite.

### 7.1 Representação temporal candidata

Todo valor temporal relevante deve declarar, quando conhecido: valor ou intervalo; escala/calendário; fuso ou referência; origem do relógio; método de obtenção; precisão declarada; incerteza; calibração; e estado de confiança. A ausência de um desses elementos deve ser explícita. Precisão de representação não equivale a exatidão.

| Campo | Exemplo de conteúdo |
|---|---|
| time_value | instante pontual ou intervalo [início, fim] |
| time_scale | UTC, escala monotônica ou escala definida pelo domínio |
| source_clock | relógio/dispositivo/fonte que produziu o valor |
| method | sincronização, medição, estimativa ou transcrição |
| precision | resolução declarada |
| uncertainty | intervalo ou distribuição, se fundamentada |
| calibration | referência, validade e resultado conhecido |
| confidence_state | verificado, declarado, estimado ou desconhecido |

### 7.2 Relações temporais candidatas

- ANTES: o intervalo de A termina antes do início de B, conforme a regra de incerteza escolhida.
- DEPOIS: relação inversa de ANTES.
- SOBREPOSTO: intervalos se interceptam.
- SIMULTANEIDADE_COMPATÍVEL: compatibilidade dentro da tolerância declarada; não prova identidade de evento.
- INDETERMINADO: dados insuficientes, escalas incompatíveis ou incerteza não quantificada.

Não se deve impor uma ordenação total quando os dados sustentam apenas ordenação parcial. Causalidade não pode ser inferida apenas de timestamps próximos ou ordenados.

### 7.3 Política de conflito

Quando relógios divergem, registrar todos os valores e proveniências. A política de precedência, tolerância e reconciliação deve ser definida por domínio e aprovada. Não escolher automaticamente o relógio mais preciso, mais recente ou mais confiável sem regra e evidência.

**Critério de saída:** esquema temporal; método para incerteza; regras de compatibilidade entre escalas; exemplos de intervalos sobrepostos e relógio não confiável; decisão do autor sobre políticas por domínio.

## 8. E116-06 — Semântica de consulta: ausência, negação, contradição e completude

**Achado de origem:** A115-06.  
**Objetivo:** impedir que a falta de resultado seja confundida com prova de inexistência.

### 8.1 Resultado de consulta candidato

Uma consulta deve retornar um envelope com: identificador e versão da consulta; escopo; snapshot consultado; filtros; limites; estado de completude; caminhos/elementos encontrados; negações explícitas; contradições; erros; e proveniência dos resultados.

| Estado | Significado | Inferência proibida |
|---|---|---|
| ENCONTRADO | ao menos um resultado dentro do escopo | não prova completude global |
| NÃO_ENCONTRADO_COMPLETO | busca completa no escopo declarado sem resultado | não prova inexistência fora do escopo |
| NÃO_PESQUISADO | escopo não foi examinado | não inferir ausência |
| INCOMPLETO | limite, erro ou interrupção impediu conclusão | não inferir inexistência |
| NEGADO | há negação explícita registrada | não tratar como ausência de aresta |
| CONTRADITO | afirmações incompatíveis coexistem | não escolher uma sem regra |
| INDETERMINADO | semântica ou evidência insuficiente | não converter em verdadeiro/falso |

### 8.2 Relações negativas

Negação deve ser representada como afirmação tipada, com sujeito, predicado, objeto, escopo, autor, tempo, evidência e estado. A ausência de uma aresta positiva não cria uma aresta negativa. Contradição exige duas ou mais afirmações incompatíveis sob a mesma regra de compatibilidade; divergência entre escopos diferentes pode não ser contradição.

### 8.3 Consultas e limites

Uma consulta que atinge limite de profundidade, tempo, cardinalidade ou recursos deve registrar o limite e retornar INCOMPLETO. Resultados parciais podem ser exibidos como parciais, nunca rotulados como exaustivos. O snapshot e a versão do índice/dados precisam ser identificados.

**Critério de saída:** envelope de consulta; semântica de negação e contradição; regras de completude; exemplos de busca completa, truncada e contraditória; prova de que ausência de retorno não gera negação.

## 9. E116-07 — Concorrência, isolamento, idempotência e recuperação

**Achado de origem:** A115-07.  
**Objetivo:** especificar como operações concorrentes preservam invariantes e como falhas são detectadas e recuperadas.

### 9.1 Contrato candidato de operação

Cada comando/evento operacional deve declarar ID único, chave de idempotência, objeto e versão esperada, precondições, escopo de escrita, efeitos, dependências, autor/autoridade, instante/ordem observada e resultado. A operação deve declarar seu nível de atomicidade e política de conflito.

| Propriedade | Opções que precisam de decisão explícita |
|---|---|
| isolamento | serializável, snapshot, por objeto ou outro modelo justificado |
| concorrência | controle otimista, pessimista ou combinação |
| ordenação | ordem causal, sequência por partição ou ordem parcial |
| idempotência | chave, janela, escopo e retenção |
| atomicidade | tudo-ou-nada, transação composta ou saga documentada |
| recuperação | retry, compensação, quarentena ou intervenção |
| visibilidade | estados intermediários observáveis ou ocultos |

### 9.2 Invariantes candidatos

1. Uma operação baseada em versão obsoleta não sobrescreve silenciosamente uma versão mais recente.
2. Repetição com a mesma chave de idempotência não duplica efeitos dentro do escopo e período definidos.
3. Reutilizar a chave com conteúdo diferente gera conflito, não sucesso.
4. Falha parcial registra etapas concluídas, pendentes e compensadas.
5. Compensação é novo evento rastreável, não apagamento do evento anterior.
6. Snapshot usado por uma avaliação é consistente e identifica seu ponto de corte.
7. Revogação, correção ou mudança de baseline concorrente aciona detecção de conflito e reavaliação.

### 9.3 Casos-limite

Duas aprovações simultâneas sobre a mesma versão; repetição após timeout quando o resultado original é desconhecido; evento recebido fora de ordem; revogação durante avaliação; falha depois de parte de uma operação composta. O sistema deve registrar CONFLITO, RESULTADO_DESCONHECIDO ou RECUPERAÇÃO_PENDENTE quando não puder provar o desfecho.

**Critério de saída:** matriz operação × isolamento × conflito × recuperação; semântica de idempotência; modelo de snapshot; exemplos de corrida e falha parcial; decisão do autor sobre garantias necessárias.

## 10. E116-08 — Decomposição, sobreposição, atribuição e agregação de cobertura

**Achado de origem:** A115-08.  
**Objetivo:** impedir dupla contagem e tornar reproduzível a unidade sobre a qual a cobertura é calculada.

### 10.1 Unidade de avaliação

Cada requisito/unidade avaliável recebe identidade e versão, texto normativo, escopo, critério de satisfação, método de avaliação, dependências e relações de decomposição. A decomposição deve ser aprovada antes de agregações quantitativas. Alterar a decomposição gera nova versão e comparação documentada.

| Relação entre unidades | Tratamento candidato |
|---|---|
| PARTIÇÃO | unidades mutuamente exclusivas e exaustivas, se demonstrado | agregação pode ser permitida |
| INCLUSÃO | uma unidade está contida em outra | não somar como unidades independentes |
| SOBREPOSIÇÃO | compartilham parte do conteúdo | identificar interseção e regra de atribuição |
| DEPENDÊNCIA | satisfação de uma exige outra | não contar dependência como evidência independente |
| CONTRADIÇÃO | critérios incompatíveis no mesmo escopo | bloquear agregação até resolução |
| NÃO_DEFINIDA | relação não analisada | agregação bloqueada ou indeterminada |

### 10.2 Atribuição de evidência

Uma evidência pode ser relevante para múltiplas unidades, mas sua reutilização deve ser explícita. Distinguir reutilização legítima de evidência, independência probatória e contribuição quantitativa. A mesma peça não pode ser contada várias vezes como se fossem observações independentes. Cada atribuição identifica evidência, unidade, trecho/atributo, papel, peso (se houver regra aprovada) e justificativa.

### 10.3 Agregação

Separar cobertura por unidade, cobertura por requisito, cobertura do conjunto e suficiência da evidência. Percentuais só são permitidos quando denominador, decomposição, pesos, exclusões e tratamento de indeterminação estiverem definidos e aprovados. Se uma unidade estiver bloqueada ou a decomposição não for estável, o agregado não deve ser apresentado como completo. Ausência de dado não recebe zero automaticamente.

### 10.4 Exemplo

Um mesmo relatório pode sustentar dois requisitos relacionados. Ele pode ser citado em ambos, mas a dependência compartilhada deve ser visível; não pode ser contado como duas fontes independentes. Se dois requisitos se sobrepõem, a interseção precisa ser identificada para impedir que a soma das coberturas exceda o universo definido.

**Critério de saída:** método de decomposição; catálogo de relações; regra de atribuição; prevenção de dupla contagem; exemplos com evidência compartilhada e contradição; aprovação do autor antes de qualquer percentual agregado.

## 11. E116-09 — Aquisição, cadeia de custódia, integridade e confidencialidade

**Achado de origem:** A115-09.  
**Objetivo:** documentar a trajetória do artefato e reduzir risco de adulteração, exposição ou confusão entre original e cópias.

### 11.1 Classes de artefato

- ORIGINAL_RESTRITO: material adquirido, preservado sob controle de acesso.
- CÓPIA_DE_TRABALHO: reprodução usada para análise, vinculada ao original.
- CÓPIA_REDAZIDA: versão com remoções justificadas, vinculada à versão e política de redação.
- DERIVADO: resultado transformado, extraído ou convertido, com método e proveniência.

Essas classes são propostas e não determinam, por si só, a classificação legal de informação.

### 11.2 Registro de aquisição e transferência

Registrar, conforme aplicável: ID do artefato; origem declarada; agente coletor; autorização e base de acesso; método/ferramenta e versão; data/hora e incerteza; tamanho e digest; condição do meio; local de armazenamento; responsáveis por cada transferência; verificações de integridade; incidentes; política de retenção; e limitações conhecidas.

### 11.3 Invariantes candidatos

1. Digest demonstra correspondência entre bytes comparados, não autoria, legalidade da coleta ou integridade anterior ao primeiro cálculo.
2. Toda transformação cria artefato derivado e preserva vínculo com entrada, método e versão.
3. Redação não substitui nem altera o original restrito; a cópia redigida tem identidade própria.
4. Acesso a material sensível obedece ao princípio de menor privilégio e registra eventos relevantes.
5. Segredos, credenciais e dados pessoais não devem ser expostos em manifestos públicos; usar referências protegidas e descrição mínima.
6. Lacuna de custódia é declarada; não se presume cadeia íntegra.
7. Transferência sem confirmação de integridade é registrada como não verificada.

### 11.4 Riscos e critério de saída

Riscos incluem coleta sem autorização, vazamento, retenção excessiva, adulteração prévia, perda de contexto e exposição por logs. Antes de implementação, requerem-se análise de privacidade/segurança, política de acesso e retenção, procedimento de aquisição, modelo de incidente e exemplos de cadeia íntegra/interrompida. A decisão normativa permanece com o autor, respeitadas obrigações legais aplicáveis.

## 12. E116-10 — Governança, papéis, contestação e independência

**Achado de origem:** A115-10.  
**Objetivo:** impedir que aprovação, execução e validação sejam confundidas e preservar divergências.

### 12.1 Papéis candidatos

| Papel | Responsabilidade proposta | Limite |
|---|---|---|
| Proponente | apresenta fórmula, regra, mudança ou alegação | não aprova automaticamente a própria proposta |
| Autor decisor | decide questões normativas reservadas à autoria | decisão deve ser registrada e versionada |
| Revisor | examina consistência e aponta objeções | parecer não equivale a aprovação |
| Executor | implementa procedimento aprovado | execução não valida a correção conceitual |
| Validador | verifica critérios definidos com evidência | não declara escopo além do verificado |
| Auditor independente | examina com independência organizacional/metodológica demonstrável | só existe quando houver terceiro efetivamente independente |

Uma pessoa pode acumular papéis apenas quando isso for permitido e declarado; conflitos e limitações devem ser registrados. A separação não pode ser presumida a partir de títulos.

### 12.2 Contestação e dissenso

Cada decisão deve admitir contestação identificada, fundamento, evidências, escopo e estado. Pareceres divergentes permanecem no histórico, com resposta e decisão motivada. Consenso informal não apaga objeções. Retirada de aprovação ou reabertura exige evento explícito, autoridade e justificativa.

### 12.3 Estados de governança candidatos

PROPOSTO → EM_REVISÃO → CONTESTADO (quando aplicável) → DECIDIDO → IMPLEMENTADO → TESTADO → VALIDADO → AUDITADO_INDEPENDENTEMENTE. Esses estados não são uma escada automática: cada transição exige critérios próprios, evidência e responsável. Uma etapa pode permanecer bloqueada ou retornar à revisão. Não usar VALIDADO ou AUDITADO_INDEPENDENTEMENTE sem a atividade correspondente.

### 12.4 Independência

Independência deve declarar relação institucional, financeira, hierárquica e metodológica relevante; acesso a materiais; escopo; limitações; conflitos; e liberdade para publicar divergências. Enquanto não houver terceiro independente, a denominação correta é revisão adversarial documental, não auditoria independente.

**Critério de saída:** matriz de papéis/poderes; fluxo de contestação e recurso; regra de divergência; retirada/reabertura; critérios verificáveis de independência; aprovação do autor.

## 13. Matriz de rastreabilidade A115 → E116

| Achado | Resposta documental | Dependências principais | Estado do achado |
|---|---|---|---|
| A115-01 | E116-01: perfil, dimensões e escopo | E116-08, E116-10 | ABERTO |
| A115-02 | E116-02: autoridade e namespace | E116-09, E116-10 | ABERTO |
| A115-03 | E116-03: pipeline de parsing e original | E116-09, E116-02 | ABERTO |
| A115-04 | E116-04: linhagem granular e correção | E116-01, E116-06, E116-10 | ABERTO |
| A115-05 | E116-05: incerteza e conflito temporal | E116-03, E116-07 | ABERTO |
| A115-06 | E116-06: resultado de consulta e negação | E116-01, E116-04, E116-05 | ABERTO |
| A115-07 | E116-07: isolamento e idempotência | E116-02, E116-04, E116-10 | ABERTO |
| A115-08 | E116-08: decomposição e agregação | E116-01, E116-04 | ABERTO |
| A115-09 | E116-09: aquisição e custódia | E116-02, E116-03, E116-10 | ABERTO |
| A115-10 | E116-10: governança e revisão | todos os blocos | ABERTO |

Esta matriz demonstra correspondência documental, não satisfação dos critérios de saída.

## 14. Cenários T116 — propostas para futura verificação, não executadas

| ID | Cenário | Propriedade a verificar futuramente |
|---|---|---|
| T116-01 | Objeto com dimensão obrigatória ausente e dois escopos distintos | bloqueio correto e incompatibilidade de escopo |
| T116-02 | Dois emissores reivindicam o mesmo namespace; um mandato expirou | colisão, autoridade e preservação histórica |
| T116-03 | Documento com campo duplicado, codificação inválida e profundidade excessiva | parser, limites e preservação do original |
| T116-04 | Correção de trecho com descendentes independentes e dependentes | propagação granular sem invalidação excessiva |
| T116-05 | Dois relógios com incerteza sobreposta e escalas distintas | relação temporal indeterminada quando cabível |
| T116-06 | Consulta sem resultado, busca truncada e negação explícita | distinção de ausência, incompletude e negação |
| T116-07 | Duas operações concorrentes, retry após timeout e revogação durante avaliação | isolamento, idempotência e conflito |
| T116-08 | Requisitos sobrepostos sustentados por uma única evidência | não dupla contagem e bloqueio de agregado impróprio |
| T116-09 | Original restrito, cópia redigida e transferência sem confirmação | vínculo de versões, custódia e confidencialidade |
| T116-10 | Proponente também é revisor; parecer divergente é apresentado | conflito de papéis, dissenso e contestação |

**Estado dos T116:** dez cenários descritos conceitualmente. Nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais.

## 15. Dependências cruzadas e ordem de resolução

1. E116-02 e E116-09 fornecem identidade, autoridade e custódia para os demais contratos.
2. E116-03 define como os artefatos são adquiridos e interpretados; E116-04 depende dessas referências para linhagem.
3. E116-01 define perfil e escopo; E116-05 e E116-06 dependem deles para interpretação temporal e consulta.
4. E116-07 trata concorrência sobre objetos e eventos identificados pelos contratos anteriores.
5. E116-08 depende de perfis, escopos e linhagem para cobertura e agregação.
6. E116-10 governa aprovação, contestação e transições de maturidade em todos os blocos.

A ordem é uma dependência lógica sugerida, não uma autorização para implementar ou uma decisão irreversível de arquitetura.

## 16. Registro de decisões reservadas ao autor

Continuam sem decisão normativa: catálogo e perfis de objetos; granularidade e esquema de escopo; registro de autoridades e meios de verificação; política de colisão, delegação e migração; gramática e formatos canônicos; limites de parsing; granularidade de linhagem; autoridades para correção e retratação; modelo de tempo e incerteza; semântica de consultas e negação; modelo de isolamento e garantias de idempotência; método de decomposição e agregação; política de custódia, acesso e retenção; papéis, conflitos, contestação e independência.

Nenhuma alternativa apresentada como candidata deve ser interpretada como escolha feita pelo autor. Quando houver várias opções, a futura decisão deverá registrar justificativa, escopo, consequências e versão.

## 17. Critérios gerais de maturidade e saída

Um bloco só poderá ser considerado documentalmente concluído quando: (a) definições e domínios estiverem completos; (b) invariantes e exceções estiverem explícitos; (c) casos-limite relevantes estiverem cobertos; (d) dependências e conflitos com cadernos anteriores estiverem rastreados; (e) decisões normativas estiverem aprovadas pelo autor; e (f) os critérios específicos daquele bloco forem satisfeitos.

Implementação, teste, validação e auditoria são etapas distintas e posteriores. Cada uma exige plano, ambiente, artefatos, resultados e responsáveis próprios. A aprovação documental não será descrita como teste; teste não será descrito como validação independente; validação não será descrita como auditoria.

## 18. Relação com achados anteriores e estado real

A115-01 a A115-10 permanecem ABERTOS. Este caderno apresenta respostas candidatas, mas não comprova que os critérios de saída foram satisfeitos e não encerra nenhum achado. A113, A111, A109, A107, A105 e A103 permanecem nos estados anteriormente registrados; esta errata não os substitui nem os reclassifica.

**Realizado documentalmente:** recuperação do Caderno 115; análise dos dez achados; elaboração de dez contratos candidatos E116; matriz de rastreabilidade; dependências; dez cenários T116 propostos.

**Não realizado:** aprovação do autor; implementação; criação de fixtures executáveis; execução de testes; fuzzing; benchmark; prova formal; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A115 ou de achados anteriores.

## 19. Preservação e próxima etapa

**Preservação declarada para este caderno:** Fórmulas 001–122, Cadernos 001–115 e contrato matemático LP/Farkas permanecem sem renumeração, substituição ou alteração por esta errata.

**Próxima etapa recomendada:** Caderno Técnico Experimental 117 — revisão adversarial integrada do Caderno 116. A revisão deverá testar coerência entre os dez contratos, procurar conflitos de tipos, estados, autoridade, temporalidade, consulta, concorrência, cobertura, custódia e governança; registrar novos achados sem encerrar A115 por presunção. A revisão também deverá verificar compatibilidade com o histórico preservado, sem reescrever fórmulas ou cadernos anteriores.

**Conclusão:** o Caderno 116 organiza respostas documentais para os dez achados do Caderno 115 e explicita dependências, invariantes, casos-limite e decisões pendentes. É avanço de especificação textual, não evidência de funcionamento. A maturidade permanece documental e condicionada à decisão do autor e às verificações futuras.
