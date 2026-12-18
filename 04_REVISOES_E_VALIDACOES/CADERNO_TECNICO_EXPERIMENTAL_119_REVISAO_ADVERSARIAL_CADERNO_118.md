# Caderno Técnico Experimental 119 — Revisão adversarial integrada do Caderno 118

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 118 — Errata controlada dos achados A117-01 a A117-10

## 1. Objetivo e limites

Esta revisão examina os dez contratos E118 como um sistema integrado, procurando contradições, ambiguidades de interpretação, estados incompatíveis, dependências circulares, lacunas de serialização, falhas de atomicidade e condições em que uma regra aparentemente segura pode produzir resultado inseguro quando combinada com outra.

O Caderno 118 foi recuperado do repositório e lido integralmente. A análise é documental. Não houve implementação, execução de código, fixtures executáveis, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T119 são propostas, não resultados.

Preservam-se Fórmulas 001–122, Cadernos 001–118 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva; GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Método e escala

Cada bloco foi examinado quanto a: precisão semântica; compatibilidade entre campos; determinismo de serialização; identidade e autoridade; atomicidade; transições de estado; comportamento diante de ausência, conflito e falha; temporalidade; privacidade; evidência; governança e reabertura.

**P0:** lacuna estrutural capaz de comprometer interpretação, segurança ou invariantes centrais. **P1:** lacuna relevante que impede especificação/implementação confiável em parte do escopo. **P2:** melhoria dependente de perfil ou maturidade. Prioridades são avaliações documentais preliminares, não medições operacionais.

## 3. Achados adversariais A119

### A119-01 — A serialização canônica foi reconhecida como pendência, mas não recebeu contrato mínimo nem fronteiras de canonicalização

**Prioridade:** P0  
**Referências:** E118-01, E118-02, E118-03, E118-05, E118-07, E118-08 e E118-09.

**Constatação documental:** E118-01 exige versão de esquema e preservação do original, mas deixa codificação, normalização Unicode, ordenação, números, datas, nulos, escapes, chaves duplicadas e assinaturas para revisão futura. Os demais blocos dependem de representações estáveis para IDs, offsets, instantes, chaves, digests e manifestos.

**Risco:** dois produtores podem representar semanticamente o mesmo registro com bytes distintos; ou bytes iguais podem ser interpretados de forma distinta. Hashes, assinaturas, deduplicação, comparação e prova de integridade deixam de ser reproduzíveis.

**Correção proposta:** especificar perfil de serialização por versão, incluindo codificação, normalização, gramática, ordenação, números, datas, nulos, escapes, duplicidade de chaves, campos desconhecidos, extensões, valores binários e limites de tamanho. Separar bytes originais, representação recebida, representação interpretada e forma canônica derivada. Digest/assinatura devem declarar exatamente qual representação e versão cobrem.

**Critério de saída:** especificação canônica completa; vetores positivos e negativos; política de canonicalização e preservação do original; comportamento para entradas ambíguas; aprovação do autor.

### A119-02 — Os estados transversais não formam um vocabulário tipado nem possuem precedência e composição definidas

**Prioridade:** P0  
**Referências:** convenções transversais, E118-03, E118-04, E118-06, E118-07 e E118-10.

**Constatação documental:** o Caderno 118 usa DESCONHECIDO, AUSENTE, RESTRITO, PARCIAL, INVÁLIDO, CONFLITANTE, COMPLETO, além de estados específicos como FALHA, TRUNCADA, PROCESSAMENTO_INCOMPLETO, RESULTADO_DESCONHECIDO, BLOQUEADO e REAVALIAÇÃO_PENDENTE. Não define se são estados mutuamente exclusivos, dimensões ortogonais, qualificadores ou combinações.

**Risco:** um objeto pode ser simultaneamente PARCIAL e RESTRITO, ou INVÁLIDO e PRESERVADO, mas um consumidor pode impor enumeração única. Regras de precedência implícitas podem transformar desconhecimento em erro, vazio ou completude.

**Correção proposta:** separar dimensões: existência/presença; completude; validade; visibilidade; processamento; conflito; maturidade. Definir produto de estados ou estrutura equivalente, combinações permitidas, combinações proibidas, transições e projeção para interfaces simplificadas. Não criar precedência universal sem contexto.

**Critério de saída:** ontologia de estados tipada; matriz de combinações; transições válidas; regras de projeção e exemplos de coexistência; decisão do autor.

### A119-03 — Identidade, escopo e referências não possuem regra uniforme de namespace, colisão e resolução de versão

**Prioridade:** P0  
**Referências:** E118-01, E118-02, E118-04, E118-06, E118-07 e E118-08.

**Constatação documental:** record_id, producer_id, event_id, evidence_id, query_id, delivery_id e IDs de arestas são propostos, mas não há contrato comum de namespace, autoridade emissora, unicidade global/local, normalização, colisão, alias, reuso, tombstone e resolução de referências para versões.

**Risco:** IDs iguais em domínios diferentes podem ser confundidos; IDs reciclados podem ligar evidências e ações ao objeto errado; referências à versão vigente podem mudar de sentido retrospectivamente.

**Correção proposta:** declarar namespace e autoridade de emissão por classe de identificador; escopo de unicidade; formato e comparação; política de colisão; proibição ou regra estrita de reuso; alias explícito; tombstone; referência imutável a versão ou referência dinâmica claramente tipada. IDs não devem carregar autoridade implícita.

**Critério de saída:** catálogo de identificadores; regras de namespace/colisão/reuso; resolução de referências; exemplos de migração e alias; decisão do autor.

### A119-04 — A aquisição retomável não resolve atomicidade entre manifesto final, blocos recebidos e mudança de origem

**Prioridade:** P0  
**Referências:** E118-03, E118-01, E118-07 e E118-09.

**Constatação documental:** E118-03 exige blocos, offsets, sequência e critério de conclusão, mas não especifica como publicar o estado COMPLETA se o manifesto final for gravado antes/depois dos blocos, como lidar com reordenação concorrente, nem como provar que todos os blocos pertencem à mesma versão imutável da origem.

**Risco:** aquisição pode parecer completa com bloco ausente, manifesto antigo ou conteúdo de versões diferentes da origem. Retomada pode finalizar um conjunto inconsistente.

**Correção proposta:** definir protocolo de commit/finalização da aquisição: manifesto identifica tentativa, origem/versão, conjunto ordenado de blocos, tamanhos, digests, lacunas e critério de conclusão; estado COMPLETA só é publicado após verificação integral. Manifesto e blocos devem ter vínculo imutável e transição atômica ou protocolo de recuperação equivalente. Mudança de origem cria nova tentativa/versão.

**Critério de saída:** protocolo de finalização e recuperação; estados intermediários; invariantes de conjunto de blocos; cenários de falha em cada fronteira; decisão do autor.

### A119-05 — O modelo temporal não define precedência entre validade, revogação, autorização e snapshot

**Prioridade:** P0  
**Referências:** E118-02, E118-04, E118-05, E118-06, E118-07 e E118-10.

**Constatação documental:** E118-05 distingue event_time, recorded_time, ingested_time, valid_time e transaction_time, mas E118-02 usa instante/validade para autorização e revogação; E118-04 usa snapshots; E118-06 usa snapshot e política. Não está definido qual instante determina se credencial, delegação, política, evidência ou versão estava vigente para uma operação histórica.

**Risco:** autorização pode ser reavaliada com política atual em vez da política vigente no momento da ação; consultas históricas podem misturar versão de dados e versão de permissão; revogação retroativa pode alterar indevidamente a interpretação de eventos passados.

**Correção proposta:** cada decisão deve declarar o eixo temporal e o instante de avaliação; separar tempo de validade da política, tempo de transação e tempo de decisão. Snapshots devem fixar versões de dados, esquema, política e relógio de referência. Correções retroativas devem gerar nova interpretação sem apagar a decisão histórica original.

**Critério de saída:** matriz objeto × eixo temporal; regra de avaliação de autorização histórica; definição de snapshot composto; casos de revogação retroativa e política alterada; decisão do autor.

### A119-06 — A consulta autorizada não especifica como congelar a autorização durante paginação, cache e consultas compostas

**Prioridade:** P1  
**Referências:** E118-02, E118-05, E118-06, E118-07 e E118-09.

**Constatação documental:** E118-06 vincula cache a sujeito, política, escopo, snapshot e expiração, mas não define revalidação durante paginação, mudança de papel no meio da consulta, consultas distribuídas, exportações longas ou revogação enquanto resultados são entregues.

**Risco:** uma consulta pode começar autorizada e terminar sob permissão revogada; páginas podem refletir escopos diferentes; cache ou exportação pode divulgar dados após expiração.

**Correção proposta:** definir autorização por operação e por lote/página; escolher e declarar entre snapshot de autorização, revalidação por página ou cancelamento; vincular token de consulta à política e validade; interromper ou reavaliar quando houver revogação conforme regra aprovada. Consultas compostas devem propagar restrições de cada fonte.

**Critério de saída:** máquina de estados da consulta longa; política de revogação durante entrega; regras de cache/paginação/exportação; casos de fontes distribuídas; decisão do autor.

### A119-07 — A idempotência não distingue resultado desconhecido, compensação e efeito externo irreversível

**Prioridade:** P1  
**Referências:** E118-07, E118-02, E118-03, E118-09 e E118-10.

**Constatação documental:** E118-07 lista RESULTADO_DESCONHECIDO, COMPENSAÇÃO_PENDENTE e RECONCILIADO, mas não define se compensação reverte efeito, cria efeito compensatório ou apenas registra uma divergência. Também não há contrato para efeito irreversível, recibo duplicado, recibo tardio ou confirmação contraditória.

**Risco:** sistema pode repetir ação irreversível, tratar compensação como rollback ou declarar reconciliação com evidência insuficiente.

**Correção proposta:** tipar efeitos como reversíveis, compensáveis ou irreversíveis; definir estados e transições por classe; separar confirmação técnica, confirmação de negócio e reconciliação probatória; exigir recibo com identidade/origem/escopo/tempo; divergência ou recibos contraditórios mantém estado CONFLITANTE/INDETERMINADO. Nunca prometer exatamente-uma-vez sem garantias demonstradas de ponta a ponta.

**Critério de saída:** catálogo de classes de efeito; máquina de estados por perfil; semântica de compensação; regras de recibo tardio/duplicado/conflitante; decisão do autor.

### A119-08 — Independência probatória não possui unidade formal nem regra para dependência parcial e correlação desconhecida

**Prioridade:** P1  
**Referências:** E118-08, E118-04, E118-01 e E118-10.

**Constatação documental:** E118-08 reconhece linhagem comum, mas não define unidade de independência, níveis de dependência, correlação parcial, fontes intermediárias desconhecidas ou como atualizar a avaliação quando nova linhagem é descoberta.

**Risco:** fontes podem ser classificadas como independentes ou dependentes de modo subjetivo; a mesma evidência pode ser fracionada em múltiplas unidades sem regra consistente; métricas agregadas podem mudar sem reabertura.

**Correção proposta:** modelar relações de proveniência e dependência com grau/estado (conhecida, provável, desconhecida, contestada) e unidade de análise explicitamente definida por alegação/questão. Separar contagem documental, linhagens de origem, métodos de coleta e corroboração independente. Descoberta de nova dependência reabre agregações afetadas.

**Critério de saída:** taxonomia de dependência; unidade de análise; regras para dependência parcial/desconhecida; reavaliação de agregações; decisão do autor.

### A119-09 — O modelo de ameaça e a resposta a incidente não definem critérios de confiança para recuperação e retomada operacional

**Prioridade:** P1  
**Referências:** E118-09, E118-03, E118-02, E118-06, E118-07 e E118-10.

**Constatação documental:** E118-09 descreve detectar, conter, preservar, investigar, notificar, recuperar e reavaliar, mas não estabelece como decidir que o ambiente recuperado voltou a ser confiável, quais credenciais devem ser rotacionadas, como validar backups, nem como separar evidências coletadas antes, durante e depois do comprometimento.

**Risco:** retomada pode ocorrer em ambiente ainda comprometido; artefatos contaminados podem ser aceitos; logs produzidos durante incidente podem ser tratados como íntegros sem ressalvas.

**Correção proposta:** definir critérios de retorno à operação por ativo e ameaça; reconstrução a partir de base verificada; rotação/revogação de credenciais; validação independente dos backups; segmentação temporal da evidência; registro de incertezas e escopo comprometido. Não presumir que ausência de alerta significa ambiente limpo.

**Critério de saída:** critérios de recuperação confiável; matriz de ativos comprometidos; política de credenciais; validação de backup; classificação de evidências do incidente; decisão do autor.

### A119-10 — A governança de maturidade não define independência real, conflito de interesse e escopo da auditoria

**Prioridade:** P1  
**Referências:** E118-09, E118-10 e todos os E118.

**Constatação documental:** E118-10 define VALIDADO_INDEPENDENTEMENTE, mas não estabelece critérios para independência, competência, acesso a evidências, conflitos de interesse, limitação de escopo, amostragem, divergência do auditor ou resposta do responsável pelo sistema.

**Risco:** revisão interna pode ser rotulada como independente; auditoria limitada pode ser apresentada como validação integral; ausência de acesso pode ser interpretada como ausência de falha.

**Correção proposta:** separar revisão interna, revisão externa, auditoria independente e certificação formal. Declarar mandato, competência, relação com o objeto, conflitos, escopo, critérios, amostragem, restrições de acesso, achados, resposta e limitações. Um parecer nunca deve exceder o escopo efetivamente examinado.

**Critério de saída:** política de independência; matriz de competência/conflito; modelo de relatório e limitações; regras de contestação e resposta; decisão do autor.

## 4. Achados de integração

Os dez achados são separados para rastreabilidade, mas interagem. A119-01 é transversal: sem serialização determinística, integridade, assinatura, deduplicação e comparação ficam ambíguas. A119-02 define como estados podem coexistir em todos os blocos. A119-03 afeta identidade de registros, eventos, evidências e relações. A119-04 e A119-07 conectam aquisição, efeitos e confirmação. A119-05 e A119-06 conectam tempo, autorização e consultas. A119-08 afeta agregação e reabertura. A119-09 afeta confiança no ambiente e proveniência. A119-10 limita o que pode ser alegado sobre maturidade e auditoria.

Uma resposta local não deve ser aprovada sem análise das interfaces. Por exemplo, serialização canônica não resolve identidade; digest não prova origem; autenticação não prova autorização; consulta vazia não prova inexistência; compensação não prova reversão; e auditoria limitada não prova segurança integral.

## 5. Matriz de dependências

| Achado | Blocos afetados | Dependência crítica |
|---|---|---|
| A119-01 | E118-01 a E118-09 | serialização canônica e escopo de integridade |
| A119-02 | convenções, E118-03, E118-04, E118-06, E118-07, E118-10 | estados tipados e composição |
| A119-03 | E118-01, E118-02, E118-04, E118-06, E118-07, E118-08 | namespace e resolução de referências |
| A119-04 | E118-01, E118-03, E118-07, E118-09 | finalização atômica da aquisição |
| A119-05 | E118-02, E118-04, E118-05, E118-06, E118-07, E118-10 | snapshot temporal e política vigente |
| A119-06 | E118-02, E118-05, E118-06, E118-07, E118-09 | autorização contínua e revogação |
| A119-07 | E118-02, E118-03, E118-07, E118-09, E118-10 | semântica do efeito e reconciliação |
| A119-08 | E118-01, E118-04, E118-08, E118-10 | unidade de independência e linhagem |
| A119-09 | E118-02, E118-03, E118-06, E118-07, E118-09, E118-10 | recuperação confiável |
| A119-10 | E118-09, E118-10 e todos os E118 | independência e escopo de auditoria |

## 6. Cenários T119 — propostas documentais, não executadas

| ID | Cenário adversarial | Propriedade a especificar |
|---|---|---|
| T119-01 | dois serializadores produzem bytes diferentes para valores semanticamente equivalentes; outro par interpreta bytes iguais com regras distintas | canonicalização e interpretação inequívoca |
| T119-02 | registro é simultaneamente parcial, restrito e conflitante, mas consumidor aceita apenas um estado | composição tipada e projeção |
| T119-03 | IDs colidem entre namespaces, alias aponta para versão vigente e versão antiga é consultada | unicidade e resolução imutável |
| T119-04 | aquisição grava manifesto final antes do último bloco e a origem muda durante retomada | atomicidade e vínculo da origem |
| T119-05 | política é revogada após evento, mas antes de ingestão e consulta histórica | eixo temporal da autorização |
| T119-06 | permissão expira durante paginação/exportação e cache é reutilizado por outro sujeito | revalidação e isolamento |
| T119-07 | efeito externo irreversível tem recibos tardios contraditórios e chave expirada | reconciliação sem repetição perigosa |
| T119-08 | novas fontes revelam origem comum depois de percentual agregado publicado | independência e reabertura |
| T119-09 | ambiente é restaurado de backup cuja integridade não foi validada após comprometimento | confiança de recuperação |
| T119-10 | auditor examina amostra limitada, possui relação prévia com fornecedor e relatório é divulgado como validação total | independência e limite de alegação |

**Estado dos T119:** dez cenários propostos; nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais.

## 7. Relação com A117 e achados anteriores

A117-01 a A117-10 permanecem ABERTOS: E118 oferece contratos candidatos, mas não demonstra satisfação dos critérios de saída. A119 não encerra A117. Os novos A119-01 a A119-10 também permanecem ABERTOS. Achados anteriores mantêm os estados registrados nos respectivos cadernos; esta revisão não altera nem baixa nenhum deles.

## 8. Decisões reservadas ao autor

Continuam reservadas ao autor: formato canônico e versões; ontologia e composição dos estados; política de namespaces e IDs; protocolo de finalização de aquisição; precedência temporal e snapshots; revalidação de autorização; classes de efeitos e compensação; unidade de independência probatória; critérios de recuperação confiável; independência e escopo de auditoria.

Esta revisão não escolhe codificação, algoritmo criptográfico, protocolo, banco de dados, mecanismo de autorização, padrão de mensageria, algoritmo de grafo, política operacional ou certificação. Tais escolhas exigem contexto, análise técnica e decisão expressa do autor.

## 9. Estado real e conclusão

**Realizado documentalmente:** recuperação e leitura integral do Caderno 118; revisão integrada dos dez contratos E118; identificação de dez achados A119; análise de dependências e interfaces; elaboração de dez cenários T119.

**Não realizado:** aprovação do autor; implementação; fixtures executáveis; execução de testes; fuzzing; benchmark; prova formal; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A117 ou A119.

**Conclusão:** o Caderno 118 organiza respostas úteis, mas deixa dependências estruturais importantes. Os pontos mais críticos são a ausência de serialização canônica, a composição dos estados, a identidade/namespace, a finalização atômica de aquisição e a coerência temporal entre autorização, políticas e snapshots. Também precisam de maior precisão a consulta longa, efeitos externos, independência probatória, recuperação de incidentes e independência de auditoria.

**Estado:** A117-01 a A117-10 permanecem ABERTOS; A119-01 a A119-10 permanecem ABERTOS. Os cenários T119 são propostas documentais, não testes executados.

**Preservação:** Fórmulas 001–122, Cadernos 001–118 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por esta revisão.

**Próxima etapa recomendada:** Caderno Técnico Experimental 120 — errata controlada dos achados A119, priorizando contrato de serialização canônica, vocabulário composto de estados, identidade e namespaces, protocolo de finalização de aquisição e snapshot temporal/autorizativo. Decisões normativas permanecem reservadas ao autor.
