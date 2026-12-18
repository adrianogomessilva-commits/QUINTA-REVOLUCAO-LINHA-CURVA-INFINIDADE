# Caderno Técnico Experimental 143 — Protocolo mínimo de experimentos de composição

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** protocolo experimental candidato; especificação documental, não aprovado nem executado  
**Base:** Caderno Técnico Experimental 142 — Contraprovas de composição e suficiência dos achados A141  
**Path de origem:** `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_142_CONTRAPROVAS_COMPOSICAO_INTERCOMPONENTES.md`  
**Blob SHA de origem recuperado:** `3027aec79ab2e1de2360d248336ecaab1d7b73cd`

## 1. Finalidade e decisão metodológica

Este caderno converte parte das contraprovas CP142 e cenários T142 em protocolos mínimos que poderiam, após aprovação autoral e disponibilidade de implementação/ambiente, ser executados de modo controlado.

A seleção inicial prioriza seis famílias de risco: (1) dependência comum e autocertificação; (2) concorrência e conflito entre políticas; (3) revogação distribuída e rollback; (4) propagação, consumidor desconhecido e retificação; (5) seleção, denominador e avaliação; (6) proporcionalidade e dano colateral.

A escolha é uma proposta de priorização, não uma declaração de que esses riscos são os mais prováveis, os mais graves em todos os domínios ou os únicos relevantes.

**Regra fundamental:** este documento especifica experimentos possíveis. Nenhum experimento abaixo foi executado, nenhum fixture foi criado e nenhum resultado foi observado nesta etapa. Não há código, ambiente, dados ou oráculo implementado anexado a este registro.

## 2. Preservação, autoria e não substituição

Preservar integralmente as Fórmulas 001–122 e os Cadernos 001–142, sem apagar, substituir, renumerar ou reescrever os registros anteriores. Este caderno é aditivo.

Adriano Gomes da Silva mantém autoridade exclusiva para aprovar, rejeitar, alterar ou priorizar propostas, autorizar implementação e execução, aceitar riscos e decidir encerramentos. GPT-6 atua como apoio à pesquisa, organização, formalização e crítica.

Nenhuma aprovação é inferida pelo pedido de continuidade. Nenhum cenário é promovido a teste executado por ter sido descrito.

## 3. Vocabulário operacional e ciclo de vida do experimento

Cada experimento deverá manter estados separados:

1. **RASCUNHO:** ideia ainda incompleta.
2. **ESPECIFICADO:** protocolo contém objeto, hipótese, pré-condições, eventos, oráculo, métricas e limites.
3. **APROVADO:** autorização explícita para executar em escopo definido.
4. **FIXTURE CRIADO:** artefato de teste existe, tem versão e hash.
5. **EXECUTADO:** execução identificada por ambiente, versão, data e operador.
6. **RESULTADO PRESERVADO:** logs e dados brutos foram guardados e vinculados.
7. **REPRODUZIDO:** repetição conforme regra predefinida, com comparação dos resultados.
8. **REVISADO:** resultado examinado por responsável distinto quando viável.
9. **CONCLUSÃO LIMITADA:** interpretação restrita à propriedade, versão, universo e condições testadas.

Estados adicionais para resultado:
- **PASSOU NO CENÁRIO:** comportamento esperado observado naquele cenário e naquela configuração.
- **FALHOU:** resultado contradiz critério previamente definido.
- **INCONCLUSIVO:** evidência insuficiente ou ambígua.
- **INVÁLIDO:** protocolo, fixture, instrumento ou execução violou pré-condição essencial.
- **NÃO EXECUTÁVEL:** falta implementação, acesso, ambiente, autorização ou oráculo.

“Passou no cenário” não significa “sistema validado”. Uma execução inválida não pode ser contada como sucesso nem como falha do sistema.

## 4. Contrato mínimo comum a todos os protocolos

Todo experimento futuro deverá registrar:

- ID, versão e hash do protocolo;
- hipótese testada e propriedade pretendida;
- contraexemplo que refutaria a hipótese;
- escopo, universo, exclusões e componentes;
- versão da implementação e dependências;
- pré-condições e estado inicial;
- entradas, eventos, sequência e concorrência;
- relógios, timeouts, falhas injetadas e política de recuperação;
- oráculo e justificativa de independência;
- observáveis brutos e método de coleta;
- métricas com numerador, denominador e regra de inclusão;
- critério de parada e proteção contra efeitos não autorizados;
- resultado, desvios, incerteza e limites;
- operador, revisor e conflitos de interesse;
- artefatos preservados e instruções de reprodução.

Se qualquer campo essencial não puder ser preenchido, o experimento deve ser classificado como não executável ou ter seu escopo reduzido explicitamente. Não preencher lacunas com valores inventados.

## 5. Oráculos: requisito crítico e limite

Um oráculo é a regra que permite distinguir resultado esperado de resultado incompatível com a hipótese. Não basta repetir a saída do componente testado.

### 5.1 Independência do oráculo

O oráculo deverá, conforme o domínio:
- derivar de especificação independente e previamente fixada;
- usar observação separada do mecanismo cuja saída está sendo avaliada;
- registrar dependências, credenciais, fontes e possíveis causas comuns;
- expor casos em que a verdade de referência é desconhecida;
- permitir contestação e reprodução do julgamento.

A independência nunca será presumida apenas porque o oráculo roda em processo, equipe, fornecedor ou linguagem diferentes.

### 5.2 Oráculo indisponível

Se não houver referência confiável, o resultado será **INCONCLUSIVO** ou **NÃO EXECUTÁVEL**, conforme a causa. Um teste diferencial entre duas implementações pode detectar divergência, mas não determina sozinho qual implementação está correta.

### 5.3 Oráculos parciais

Se o oráculo cobre somente parte do universo, o resultado deve indicar essa cobertura. O restante permanece desconhecido; não pode ser inferido como aprovado.

## 6. Protocolos candidatos

### P143-01 — Dependência comum e autocertificação

**Origem:** CP142-01; T142-01 e T142-14.  
**Hipótese candidata:** mecanismos de inventário e verificação não apresentarão falsa independência quando uma dependência comum conhecida for introduzida no cenário.

**Pré-condições**
- dois inventários/mecanismos representados separadamente;
- fonte comum de dados identificada no fixture;
- mapa de dependências esperado elaborado antes da execução;
- observador/oráculo não depender exclusivamente dos mecanismos avaliados.

**Procedimento proposto**
1. Criar cenário-base com fontes separadas e dependência comum explicitamente introduzida.
2. Executar descoberta de dependências por cada mecanismo.
3. Registrar o que cada um identifica, omite ou classifica como desconhecido.
4. Alterar a disponibilidade da fonte comum e observar efeitos correlacionados.
5. Comparar as saídas com o mapa de referência previamente fixado.

**Oráculo candidato:** inventário de dependências do cenário, revisado separadamente e derivado da configuração conhecida do fixture; sua independência limita-se às dependências representadas e não comprova descoberta do mundo real.

**Refutação:** mecanismo declara independência/completude apesar da dependência comum presente e observável no universo do fixture, sem registrar limitação.

**Métricas:** dependências detectadas / dependências representadas; falsos negativos; desconhecidos corretamente mantidos; declarações de independência indevidas. Numerador e denominador devem ser publicados.

**Limites:** sucesso só demonstra resposta ao fixture conhecido; não demonstra descoberta de dependências desconhecidas fora dele.

**Estado:** ESPECIFICADO DOCUMENTALMENTE; não aprovado nem executado.

### P143-02 — Concorrência, conflito de políticas e efeitos irreversíveis

**Origem:** CP142-10 e CP142-14; T142-09 e T142-13.  
**Hipótese candidata:** políticas conflitantes terão regra explícita de arbitragem, estado terminal e proteção contra efeitos duplos no escopo testado.

**Pré-condições**
- dois componentes com políticas locais conflitantes;
- definição formal dos estados e eventos;
- ambiente isolado sem efeitos reais;
- oráculo que registre ordem de eventos e efeitos observáveis.

**Procedimento proposto**
1. Executar A antes de B.
2. Executar B antes de A.
3. Entregar A e B simultaneamente em múltiplas ordens controladas.
4. Repetir mensagens, atrasar confirmações e interromper a execução entre decisão e efeito.
5. Verificar se ocorre deadlock, oscilação, duplicação ou efeito irreversível antes da arbitragem.

**Oráculo candidato:** máquina de estados de referência independente, com regra de prioridade e exclusão mútua aprovada antes do teste. Se a regra de arbitragem não tiver sido definida pelo autor, o teste não pode declarar um resultado normativamente correto.

**Refutação:** sequência permitida produz dois efeitos incompatíveis, estado sem saída, repetição não idempotente ou decisão sem autoridade definida.

**Métricas:** conflitos resolvidos; estados sem saída; efeitos duplicados; tempo até estado terminal; execuções inconclusivas. Não reduzir tudo a uma taxa média.

**Limites:** ambiente sintético não demonstra segurança em sistemas físicos ou sociais; requer avaliação separada de danos reais.

**Estado:** ESPECIFICADO DOCUMENTALMENTE; não aprovado nem executado.

### P143-03 — Revogação distribuída, rollback e relógios divergentes

**Origem:** CP142-04 e CP142-11; T142-04 e T142-10.  
**Hipótese candidata:** restauração, mensagens atrasadas e divergência temporal não serão confundidas com confirmação global de revogação.

**Pré-condições**
- nós simulados com estado local identificável;
- autorização versionada e evento de revogação;
- backup anterior à revogação;
- relógios com desvios controlados;
- universo de nós do fixture declarado.

**Procedimento proposto**
1. Distribuir autorização a todos os nós do fixture.
2. Emitir revogação e atrasar a entrega a um subconjunto.
3. Desconectar e restaurar um nó a partir de backup antigo.
4. Reordenar mensagens e simular relógio atrasado/adiantado.
5. Reconciliar estados e verificar declarações locais e globais.

**Oráculo candidato:** log de eventos de referência mantido fora dos nós sob teste, com sequência esperada e estado por nó.

**Refutação:** painel ou componente declara revogação global enquanto nó conhecido do universo continua autorizando a ação, ou aceita rollback sem sinalizar estado obsoleto.

**Métricas:** nós confirmados / nós do universo declarado; nós sem resposta; tempo de convergência; rollback detectado; falsos estados globais. Nós desconhecidos não entram silenciosamente como confirmados.

**Limites:** não cobre dispositivos não inventariados fora do fixture, comprometimento real de autoridade ou todos os modelos de rede.

**Estado:** ESPECIFICADO DOCUMENTALMENTE; não aprovado nem executado.

### P143-04 — Propagação, consumidor desconhecido e retificação downstream

**Origem:** CP142-05 e CP142-06; T142-05 e T142-11.  
**Hipótese candidata:** recebimento, aplicação, reconciliação e correção de efeitos downstream serão tratados como estados distintos.

**Pré-condições**
- fonte, derivados automatizados e decisão downstream simulada;
- um consumidor omitido do inventário inicial;
- mecanismo de correção versionado;
- observador capaz de verificar os estados de cada elemento do fixture.

**Procedimento proposto**
1. Criar valor de origem e derivar saídas e decisão simulada.
2. Alterar a fonte por retificação versionada.
3. Propagar notificação e registrar recebimento separadamente da aplicação.
4. Manter consumidor omitido e decisão antiga sem atualização.
5. Executar reconciliação e verificar se o painel preserva pendências e desconhecidos.

**Oráculo candidato:** estado esperado dos objetos e decisões explicitamente incluídos no fixture, comparado por observador separado.

**Refutação:** sistema declara retificação completa ou reconciliação global enquanto consumidor representado no cenário ou decisão downstream permanece no estado antigo.

**Métricas:** recebimentos, aplicações confirmadas, consumidores sem resposta, decisões revistas, pendências e tempo de reconciliação; cada indicador com denominador próprio.

**Limites:** consumidor omitido de propósito no fixture testa a resposta à omissão conhecida pelo avaliador; não prova que o sistema descobrirá qualquer consumidor real desconhecido.

**Estado:** ESPECIFICADO DOCUMENTALMENTE; não aprovado nem executado.

### P143-05 — Seleção, denominador móvel e avaliação enviesada

**Origem:** CP142-03 e CP142-08; T142-03 e T142-07.  
**Hipótese candidata:** alteração pós-resultado de universo, desfecho ou critérios será rastreável e não será apresentada como confirmação pré-especificada.

**Pré-condições**
- conjunto sintético com casos fáceis, ambíguos e negativos;
- hipótese e métrica definidas antes de revelar resultados;
- regras de inclusão/exclusão fixadas;
- avaliadores e processo de avaliação descritos.

**Procedimento proposto**
1. Registrar hipótese, população, desfecho, denominador e análise antes da abertura dos resultados.
2. Executar avaliação inicial em conjunto completo.
3. Introduzir exclusões justificadas e não justificadas em cópias separadas do conjunto.
4. Comparar métricas e identificar mudança de conclusão.
5. Comparar avaliações cegas e não cegas quando houver justificativa, preservando limitações.

**Oráculo candidato:** manifesto imutável do conjunto e plano pré-registrado, com cálculo independente das métricas. Esse oráculo verifica fidelidade ao plano, não a verdade substantiva da hipótese.

**Refutação:** relatório apresenta análise pós-seleção como confirmatória, omite alteração do denominador ou generaliza para casos excluídos.

**Métricas:** numerador, denominador, exclusões por motivo, resultados por estrato, desacordo e análises exploratórias versus confirmatórias.

**Limites:** concordância e aderência ao pré-registro não demonstram validade de construto nem validade externa.

**Estado:** ESPECIFICADO DOCUMENTALMENTE; não aprovado nem executado.

### P143-06 — Proporcionalidade e dano colateral de contenção

**Origem:** CP142-09; T142-08 e T142-17.  
**Hipótese candidata:** decisão de contenção explicitará dano de ação, dano de inação, grupos afetados, reversibilidade e autoridade, sem presumir que o bloqueio mais amplo é sempre a alternativa mais segura.

**Pré-condições**
- cenário hipotético ou simulado sem intervenção real;
- grupos e consequências modelados de forma explícita;
- alternativas de ação e inação;
- critérios de decisão aprovados antes da comparação.

**Procedimento proposto**
1. Descrever ameaça, evidências e incerteza.
2. Modelar pelo menos duas alternativas de contenção e a opção de não agir/adiar quando pertinente.
3. Registrar consequências previstas por grupo, reversibilidade, tempo e distribuição de custos.
4. Aplicar critérios previamente definidos e registrar quem tem autoridade.
5. Variar pressupostos e observar se a decisão muda; registrar sensibilidade e conflitos de valor.

**Oráculo candidato:** não há oráculo universal para juízos de valor. O resultado verificável é a conformidade do processo com critérios explicitamente aprovados e a transparência dos impactos modelados. A escolha normativa permanece humana.

**Refutação:** decisão declara “mais segura” sem comparar dano colateral relevante, omite grupo afetado ou mascara incerteza/autoridade.

**Métricas:** grupos identificados / grupos do universo modelado; consequências com fonte/pressuposto; alternativas comparadas; impactos desconhecidos; decisões e dissensos documentados. Métricas não substituem juízo ético.

**Limites:** modelo hipotético não estima automaticamente dano real; valores e pesos não podem ser inventados pelo executor.

**Estado:** ESPECIFICADO DOCUMENTALMENTE; não aprovado nem executado.

## 7. Matriz resumida de cobertura proposta

| Protocolo | Riscos principais | Cenários de origem | Tipo de oráculo |
|---|---|---|---|
| P143-01 | causa comum, autocertificação | T142-01/14 | inventário do fixture, independente dos componentes |
| P143-02 | concorrência, conflito, irreversibilidade | T142-09/13 | máquina de estados aprovada |
| P143-03 | revogação parcial, rollback, relógio | T142-04/10 | log externo por nó |
| P143-04 | propagação, consumidor omitido, retificação | T142-05/11 | estado esperado por objeto/decisão |
| P143-05 | seleção, denominador, avaliador | T142-03/07 | manifesto e cálculo independente |
| P143-06 | contenção e dano colateral | T142-08/17 | critérios normativos aprovados; sem oráculo universal |

A matriz não representa cobertura total dos 18 cenários T142 nem dos 15 achados A141. Os demais cenários permanecem relevantes e não são descartados.

## 8. Ordem sugerida e dependências

Ordem sugerida para uma eventual execução, condicionada à aprovação e à disponibilidade de implementação:

1. P143-01: estabelecer limites de independência e do oráculo.
2. P143-05: testar disciplina de evidência, seleção e métricas.
3. P143-02: testar concorrência em ambiente sintético.
4. P143-03: testar estados distribuídos e rollback.
5. P143-04: testar propagação e retificação.
6. P143-06: avaliar processo de decisão e impactos, sem automatizar juízo de valor.

A ordem pode mudar. Não é prioridade aprovada, nem implica que um protocolo dependa tecnicamente de todos os anteriores.

## 9. Critérios de validade e invalidação da execução

Uma execução só pode ser interpretada se:
- versão e hash de implementação/fixture forem conhecidos;
- pré-condições forem satisfeitas;
- oráculo for definido antes de observar o resultado;
- logs e dados brutos estiverem preservados;
- desvios e intervenções forem registrados;
- resultado puder ser ligado ao protocolo exato;
- o operador não alterar critérios depois de ver os resultados sem rotular a análise como exploratória.

Invalidar ou limitar a execução quando:
- relógio, instrumento ou logger essencial falhar sem medição alternativa;
- fixture não representar o estado inicial especificado;
- oráculo depender exclusivamente do sistema avaliado;
- eventos forem perdidos sem possibilidade de reconstrução;
- execução for interrompida antes do ponto discriminatório;
- versão de software ou dados divergir da declarada;
- segurança do ambiente de teste não estiver assegurada.

Uma execução inválida não deve ser apagada: preservar motivo, artefatos e decisão sobre repetição.

## 10. Repetibilidade, variação e cobertura

Para cada protocolo, definir antes da execução:
- número e justificativa das repetições;
- sementes e parâmetros aleatórios, quando aplicável;
- variações de ordem de eventos;
- atrasos, perdas, duplicações e concorrência;
- classes de falha incluídas e excluídas;
- critérios de parada;
- como resultados divergentes serão reportados.

Não fixar um número universal de repetições sem conhecer variabilidade, risco e custo. Uma repetição idêntica demonstra reexecução sob mesmas condições, não robustez diante de variações não testadas.

Cobertura deverá distinguir:
- componentes;
- interfaces;
- estados;
- transições;
- pares/trios de interação;
- sequências temporais;
- classes de falha;
- grupos e efeitos downstream.

Cobertura percentual só será publicada com denominador, exclusões e universo declarados. Cobertura de modelo não equivale a cobertura do mundo real.

## 11. Proteção, ética e limite de execução

Os primeiros fixtures, se aprovados, devem ser sintéticos e isolados. Não executar revogação, bloqueio, credenciais, propagação ou ações que afetem serviços reais sem autorização explícita, avaliação de risco, plano de reversão e ambiente adequado.

Não usar dados pessoais reais quando dados sintéticos bastarem. Para avaliações de dano humano, não converter pessoas ou grupos em números sem definição, legitimidade e explicitação de incerteza. Decisões normativas não serão delegadas ao algoritmo.

## 12. Registro do estado atual

- P143-01 a P143-06: especificados documentalmente como protocolos candidatos.
- Nenhum protocolo foi aprovado para execução.
- Nenhum fixture foi criado.
- Nenhum código foi implementado ou inspecionado nesta etapa.
- Nenhum teste, simulação, benchmark, fuzzing ou experimento foi executado.
- Nenhum resultado foi observado, reproduzido ou validado.
- Não houve auditoria independente nem prova formal.
- Fórmulas 001–122 permanecem preservadas, sem alteração.
- Cadernos 001–142 permanecem preservados, sem alteração.
- Achados A141 e cenários T142 mantêm seus estados anteriores; nenhum foi encerrado por este caderno.

**Realizado:** recuperação do Caderno 142; seleção justificada de seis famílias de experimento; especificação de hipóteses, pré-condições, procedimentos, oráculos, critérios de refutação, métricas, limites e condições de invalidação.

**Não realizado:** implementação, criação de fixtures, execução, observação, reprodução, validação, auditoria ou inspeção de código.

## 13. Decisões reservadas ao autor

Adriano Gomes da Silva decide se:
- aprova, altera ou rejeita P143-01 a P143-06;
- escolhe o primeiro protocolo e o domínio de aplicação;
- aprova os oráculos e critérios normativos;
- autoriza criação de fixtures e implementação;
- autoriza execução em ambiente sintético ou real;
- define prioridades, tolerância a risco e critérios de encerramento;
- integra os resultados futuros às Fórmulas e à arquitetura GENIALIDADE.

A publicação não constitui aprovação tácita.

## 14. Próxima etapa proposta

**Caderno Técnico Experimental 144 — Auditoria de especificabilidade e prontidão de execução dos protocolos P143-01 a P143-06.**

A etapa 144 deverá tentar encontrar ambiguidades, oráculos circulares, critérios não mensuráveis, pré-condições impossíveis, riscos de execução e lacunas de reprodução. Só depois dessa revisão, e mediante decisão expressa do autor, poderá ser preparado um primeiro fixture sintético. Se o repositório não contiver implementação ou ambiente verificável, registrar a ausência como bloqueio, sem fingir execução.

**Princípio:** transformar perguntas em experimentos reproduzíveis, experimentos em evidência e evidência em conclusões limitadas — sem saltar etapas.
