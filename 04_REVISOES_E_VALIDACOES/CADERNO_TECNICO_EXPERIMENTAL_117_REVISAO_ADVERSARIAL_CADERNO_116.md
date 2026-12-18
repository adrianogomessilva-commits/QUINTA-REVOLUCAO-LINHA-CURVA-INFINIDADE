# Caderno Técnico Experimental 117 — Revisão adversarial integrada do Caderno 116

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 116 — Errata controlada dos achados A115-01 a A115-10

## 1. Objetivo, método e limites

Esta revisão examina os dez contratos E116 como arquitetura integrada. O objetivo é identificar ambiguidades internas, dependências circulares ou incompletas, estados que podem ser confundidos, lacunas de transição e riscos de interpretação divergente. A revisão não presume que a inclusão de um contrato textual resolva o achado que o motivou.

Foi recuperado e lido o Caderno 116. A revisão é exclusivamente documental: não houve execução de código, implementação, criação de fixtures executáveis, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T117 são propostas, não resultados.

Preservam-se Fórmulas 001–122, Cadernos 001–116 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva; GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Método e escala de prioridade

Cada contrato foi examinado quanto a: completude dos tipos e domínios; identidade e autoridade; temporalidade; transições de estado; comportamento sob ausência, erro e conflito; consistência entre operações; segurança e privacidade; governança; rastreabilidade; e critérios de saída.

**P0:** lacuna estrutural capaz de invalidar interpretações ou invariantes centrais. **P1:** lacuna relevante que impede especificação ou implementação confiável em parte do escopo. **P2:** melhoria dependente do escopo ou da maturidade. As prioridades são avaliações documentais preliminares, não medições de impacto operacional.

## 3. Achados adversariais A117

### A117-01 — Falta um envelope comum de registro e uma regra de evolução de esquema entre os dez contratos

**Prioridade:** P0  
**Referências:** E116-01, E116-02, E116-03, E116-04, E116-06, E116-07, E116-09.

**Constatação documental:** os blocos definem campos próprios, mas não estabelecem um envelope comum para identificar versão do esquema, tipo de registro, produtor, instante de criação, escopo, referências, integridade e estado de interpretação. Também não há regra transversal de compatibilidade, migração, campos desconhecidos, extensões e evolução de versões.

**Risco:** registros produzidos por módulos distintos podem ser interpretados com versões incompatíveis; consumidores podem ignorar campos críticos; migrações podem alterar significado sem deixar claro qual regra foi aplicada.

**Correção proposta:** definir envelope comum mínimo, com versão de esquema, tipo, ID, produtor/autoridade declarada, referências, escopo, tempo, estado e extensões. Definir compatibilidade de leitura/escrita, política de campos desconhecidos, migração versionada e preservação do original.

**Critério de saída:** envelope normativo candidato; matriz de compatibilidade entre versões; regras de extensão e migração; exemplos de leitor antigo/novo; aprovação do autor.

### A117-02 — Autoridade, identidade, autenticação e autorização permanecem parcialmente fundidas

**Prioridade:** P0  
**Referências:** E116-02, E116-09, E116-10.

**Constatação documental:** E116-02 diferencia identidade declarada e autoridade verificada, mas não separa de forma operacional autenticação do ator, autorização para ação específica, delegação, identidade do dispositivo e confiança no canal. A existência de um registro de namespace não define como a operação é autorizada no momento em que ocorre.

**Risco:** um ator corretamente identificado pode executar ação fora do mandato; uma credencial válida pode estar revogada; uma assinatura válida pode ser confundida com autorização; logs podem atribuir a ação ao sistema ou pessoa errados.

**Correção proposta:** separar sujeito, credencial, autenticação, autorização, mandato, recurso, ação, contexto e decisão de política. Cada decisão de autorização deve declarar política/versão, escopo, validade temporal e resultado; assinatura ou digest não substitui autorização.

**Critério de saída:** modelo de identidade e credenciais; matriz sujeito × ação × recurso × escopo; revogação e delegação; exemplos de autenticação válida com autorização negada; decisão do autor.

### A117-03 — O pipeline de parsing não define atomicidade entre preservação do original e aquisição incompleta

**Prioridade:** P0  
**Referências:** E116-03, E116-09, E116-07.

**Constatação documental:** E116-03 recomenda preservar o original antes da transformação, mas não define o que ocorre quando a aquisição é interrompida, o fluxo é muito grande, a origem muda durante a coleta, ou o digest é calculado sobre conteúdo parcial. Também não estabelece distinção formal entre artefato completo, parcial, truncado e fluxo contínuo.

**Risco:** um fragmento pode ser tratado como original completo; digest de conteúdo parcial pode parecer prova de integridade do objeto integral; retomada de aquisição pode concatenar blocos fora de ordem ou duplicados.

**Correção proposta:** introduzir estados de aquisição COMPLETA, PARCIAL, INTERROMPIDA, TRUNCADA e CONTÍNUA; registrar offsets, blocos, sequência, total esperado quando conhecido, método de finalização e digest com escopo explícito. A conclusão de aquisição completa exige critério verificável próprio.

**Critério de saída:** protocolo de aquisição e retomada; semântica de digest por objeto/bloco; estados e transições; exemplos de truncamento, mudança na origem e retomada; aprovação do autor.

### A117-04 — A propagação de correções não define ciclos, fan-out, dependências desconhecidas e reavaliação em cascata

**Prioridade:** P0  
**Referências:** E116-04, E116-06, E116-08, E116-07.

**Constatação documental:** E116-04 descreve propagação por dependência e granularidade, mas não especifica como detectar ciclos no grafo de derivação, lidar com dependências incompletas, limitar fan-out ou impedir reavaliação inconsistente quando uma cadeia muda durante o processamento.

**Risco:** correções podem gerar cascatas infinitas, omitir conclusões afetadas ou reavaliar conjuntos diferentes conforme a ordem de execução. Dependência desconhecida pode ser interpretada como inexistente.

**Correção proposta:** declarar se o grafo de derivação deve ser acíclico ou admitir ciclos tipados; definir detecção e tratamento; registrar fronteira e versão do conjunto afetado; usar snapshot consistente; limitar fan-out com estado explícito de processamento incompleto; propagar UNKNOWN quando a dependência não puder ser determinada.

**Critério de saída:** semântica de ciclos; algoritmo ou procedimento de alcance especificado; política de fan-out; tratamento de dependências desconhecidas; exemplos de ciclo e alteração concorrente; decisão do autor.

### A117-05 — O modelo temporal não distingue tempo do evento, tempo de registro, tempo de ingestão e tempo de validade

**Prioridade:** P1  
**Referências:** E116-05, E116-04, E116-06, E116-07, E116-09.

**Constatação documental:** E116-05 descreve origem, escala e incerteza, mas não separa claramente os diferentes papéis temporais. Um evento pode ocorrer em um período, ser registrado depois, ingerido posteriormente e ter validade aplicável a outro intervalo.

**Risco:** ordenação, validade e causalidade podem ser confundidas; correções retroativas podem alterar consultas históricas; um dado recém-ingresso pode ser confundido com evento recente.

**Correção proposta:** tipar event_time, recorded_time, ingested_time, valid_time e transaction_time quando aplicáveis. Definir intervalos semiabertos/fechados, fuso, precisão, incerteza e política de correção retroativa. Consultas temporais devem declarar qual eixo utilizam.

**Critério de saída:** modelo temporal multieixo; convenção de intervalos; consultas de passado/estado vigente; exemplos de atraso de ingestão e correção retroativa; aprovação do autor.

### A117-06 — O envelope de consulta não define autorização, isolamento de dados e limites de divulgação

**Prioridade:** P0  
**Referências:** E116-06, E116-02, E116-09, E116-10.

**Constatação documental:** E116-06 especifica completude e escopo técnico, mas não define se o resultado é completo apenas sobre os dados visíveis ao solicitante, como restrições de acesso afetam a semântica da busca, nem como distinguir ausência real de resultado ocultado por controle de acesso.

**Risco:** consulta pode revelar existência de dado protegido; resultado vazio pode sugerir inexistência quando dados foram omitidos por autorização; comparação entre usuários pode produzir conclusões incompatíveis sem explicar a diferença de visibilidade.

**Correção proposta:** incorporar contexto de autorização e política de divulgação ao envelope da consulta. Distinguir escopo total, escopo autorizado/visível e escopo efetivamente pesquisado. Quando não for possível divulgar a razão da omissão, retornar estado de resultado restrito/indeterminado sem revelar o conteúdo protegido.

**Critério de saída:** modelo de consulta autorizada; semântica de resultados sob restrição; testes conceituais de não inferência; política de divulgação e auditoria de acesso; decisão do autor.

### A117-07 — Idempotência não define deduplicação, retenção da chave e efeitos externos não transacionais

**Prioridade:** P1  
**Referências:** E116-07, E116-02, E116-09, E116-10.

**Constatação documental:** E116-07 propõe chave, janela e escopo, mas deixa a escolha em aberto e não define o comportamento após expiração da chave, colisão de IDs, reprocessamento de evento externo ou falha entre gravação local e efeito externo.

**Risco:** uma repetição tardia pode duplicar efeito; uma chave expirada pode ser reutilizada; operação externa pode ocorrer sem registro local correspondente ou vice-versa.

**Correção proposta:** separar ID do evento, chave de idempotência e chave de deduplicação; definir retenção, tombstones, janela e política após expiração; registrar estado de entrega e confirmação; usar padrão de outbox/inbox ou mecanismo equivalente somente se aprovado e adequado ao ambiente.

**Critério de saída:** tabela de ciclo de vida de chaves; semântica de repetição tardia; reconciliação de efeitos externos; cenários de falha entre sistemas; decisão do autor.

### A117-08 — A prevenção de dupla contagem não define unidade de independência, atribuição fracionária ou incerteza do denominador

**Prioridade:** P1  
**Referências:** E116-08, E116-01, E116-04.

**Constatação documental:** E116-08 distingue reutilização de evidência e independência probatória, mas não define como reconhecer fontes derivadas de uma origem comum, como tratar evidência que sustenta parcialmente unidades distintas, nem como representar denominador incerto ou decomposição incompleta.

**Risco:** várias publicações da mesma fonte primária podem parecer independentes; atribuição integral da mesma evidência a múltiplas unidades pode inflar cobertura; percentuais podem parecer precisos apesar de denominador não estabelecido.

**Correção proposta:** modelar linhagem de evidências e dependência entre fontes; separar relevância, independência e contribuição; admitir atribuição parcial somente sob regra explícita e justificável; declarar denominador, cobertura do universo, incerteza e unidades não avaliadas. Sem base estável, não calcular percentual agregado.

**Critério de saída:** definição de independência probatória; modelo de fontes derivadas; regra de atribuição parcial; tratamento de denominador incompleto/incerto; exemplos de agregação bloqueada; decisão do autor.

### A117-09 — Cadeia de custódia não define ameaça interna, comprometimento de ambiente e resposta a incidente

**Prioridade:** P1  
**Referências:** E116-09, E116-02, E116-03, E116-07, E116-10.

**Constatação documental:** E116-09 descreve aquisição, transferência, acesso e digest, mas não especifica modelo de ameaça, segregação de funções, comprometimento de conta/dispositivo, adulteração de logs, cópia não autorizada ou resposta a incidente.

**Risco:** registros de custódia podem ser alterados pelo mesmo agente que controla o artefato; credenciais comprometidas podem forjar eventos; incidente pode contaminar evidências relacionadas sem procedimento de contenção.

**Correção proposta:** declarar modelo de ameaça e limites; separar controle do artefato e controle do registro quando viável; registrar eventos em trilha protegida; prever detecção, contenção, preservação, investigação, notificação e recuperação. Não prometer inviolabilidade; declarar pressupostos e riscos residuais.

**Critério de saída:** modelo de ameaça; matriz ativo × ameaça × controle × evidência; procedimento de incidente; política de segregação e retenção; avaliação independente antes de alegações de segurança.

### A117-10 — Os critérios de maturidade não definem evidência mínima, autoridade de transição e reabertura sistêmica

**Prioridade:** P0  
**Referências:** E116-10, E116-01 a E116-09.

**Constatação documental:** E116-10 distingue estados de maturidade, mas não define critérios probatórios mínimos para cada transição, como se aprova um bloco com pendências residuais, quem pode declarar bloqueio, nem como uma alteração em contrato transversal reabre decisões e resultados dependentes.

**Risco:** status de maturidade pode virar rótulo subjetivo; aprovação documental pode ser confundida com validação; mudança de perfil, esquema ou política pode deixar resultados dependentes marcados como vigentes.

**Correção proposta:** criar matriz transição × autoridade × evidência mínima × escopo × critérios de retorno. Decisão deve apontar artefatos e versões; pendências residuais precisam de risco aceito explicitamente pelo decisor; mudança transversal dispara análise de impacto e reabertura controlada.

**Critério de saída:** matriz completa de estados/transições; evidência mínima por estado; procedimento de bloqueio, exceção e reabertura; rastreabilidade de decisões dependentes; aprovação do autor.

## 4. Achados de integração adicionais

Os dez achados acima são independentes para rastreabilidade, mas interagem. A117-01 é transversal: sem envelope e evolução de esquema, os demais contratos não têm referência uniforme. A117-02 e A117-06 conectam autoridade e consulta. A117-03 e A117-09 conectam aquisição, integridade e custódia. A117-04 e A117-05 afetam reavaliação temporal. A117-07 afeta operações compostas. A117-08 afeta agregação. A117-10 governa transições e reabertura.

Não se deve resolver um achado isoladamente se a solução contradisser outro contrato. A revisão integrada deve manter uma matriz de impacto antes de qualquer aprovação.

## 5. Matriz de dependências

| Achado | Blocos afetados | Dependência crítica |
|---|---|---|
| A117-01 | E116-01 a E116-09 | envelope e evolução de esquema |
| A117-02 | E116-02, E116-09, E116-10 | identidade, autenticação e autorização |
| A117-03 | E116-03, E116-07, E116-09 | aquisição atômica e estado de completude |
| A117-04 | E116-04, E116-06, E116-07, E116-08 | grafo, snapshot e propagação |
| A117-05 | E116-04, E116-05, E116-06, E116-07, E116-09 | eixos temporais e validade |
| A117-06 | E116-02, E116-06, E116-09, E116-10 | autorização e visibilidade |
| A117-07 | E116-02, E116-07, E116-09 | deduplicação e efeitos externos |
| A117-08 | E116-01, E116-04, E116-08 | linhagem e denominador |
| A117-09 | E116-02, E116-03, E116-07, E116-09, E116-10 | modelo de ameaça e resposta a incidente |
| A117-10 | todos os blocos | evidência, autoridade e reabertura |

## 6. Cenários T117 — propostas documentais, não executadas

| ID | Cenário adversarial | Propriedade a especificar |
|---|---|---|
| T117-01 | Registro de um módulo novo consumido por leitor antigo com campo obrigatório desconhecido | compatibilidade e evolução de esquema |
| T117-02 | Ator autenticado com credencial válida tenta ação fora do mandato | separação de autenticação e autorização |
| T117-03 | Aquisição interrompida, retomada com blocos repetidos e digest parcial | completude, offsets e integridade |
| T117-04 | Correção em grafo com ciclo, fan-out elevado e dependência desconhecida | terminação e propagação segura |
| T117-05 | Evento ocorrido antes, registrado depois e ingerido em snapshot posterior | eixos temporais e consulta histórica |
| T117-06 | Consulta autorizada retorna vazio porque parte dos registros está restrita | semântica de visibilidade e não inferência |
| T117-07 | Efeito externo confirmado, mas gravação local falha; retry após expiração da chave | reconciliação e deduplicação |
| T117-08 | Cinco relatórios derivados da mesma fonte sustentam unidades parcialmente sobrepostas | independência e dupla contagem |
| T117-09 | Conta de operador comprometida altera artefato e trilha de custódia | ameaça interna, detecção e resposta |
| T117-10 | Mudança de esquema após aprovação torna evidência e resultados anteriores incompatíveis | reabertura e transição de maturidade |

**Estado dos T117:** dez cenários propostos; nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais.

## 7. Relação com A115 e achados anteriores

A115-01 a A115-10 permanecem ABERTOS: o Caderno 116 oferece contratos candidatos, mas não comprova satisfação dos critérios de saída. A117 não encerra A115 nem altera seu estado. Os achados A103, A105, A107, A109, A111 e A113 permanecem nos estados anteriormente registrados. Os novos A117-01 a A117-10 permanecem ABERTOS.

## 8. Decisões reservadas ao autor

Continuam reservadas ao autor: envelope comum e política de compatibilidade; identidade e credenciais; modelo de autorização e delegação; estados de aquisição e protocolo de retomada; semântica de ciclos e fan-out; eixos temporais; divulgação sob restrição; retenção e expiração de chaves idempotentes; independência probatória e atribuição parcial; modelo de ameaça e resposta a incidente; matriz de transições, exceções e reabertura.

Esta revisão não escolhe padrões criptográficos, mecanismos de autenticação, banco de dados, protocolo de transporte, algoritmo de grafo, política de retenção ou modelo operacional. Essas escolhas dependem do escopo e de decisão expressa do autor, com análise técnica específica.

## 9. Estado real e conclusão

**Realizado documentalmente:** recuperação e leitura do Caderno 116; revisão integrada dos dez contratos; identificação de dez achados A117; análise das dependências cruzadas; dez cenários T117 propostos.

**Não realizado:** aprovação do autor; implementação; execução de código; fixtures executáveis; testes automatizados; fuzzing; benchmark; prova formal; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A115 ou A117.

**Conclusão:** o Caderno 116 organiza dez contratos relevantes, mas sua integração ainda depende de envelope comum e evolução de esquema, separação entre identidade/autenticação/autorização, aquisição completa e retomável, propagação com ciclos e snapshots, tempo multieixo, semântica de consulta sob controle de acesso, deduplicação de efeitos, independência probatória, modelo de ameaça e critérios probatórios de transição. Os dez achados A117 permanecem ABERTOS.

**Preservação:** Fórmulas 001–122, Cadernos 001–116 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por esta revisão.

**Próxima etapa recomendada:** Caderno Técnico Experimental 118 — errata controlada dos achados A117, com contratos transversais de envelope/versionamento, identidade e autorização, aquisição retomável, grafo de derivação, tempo multieixo, consultas autorizadas, idempotência/deduplicação, independência probatória, modelo de ameaça e governança de transições. Decisões normativas permanecem reservadas ao autor.
