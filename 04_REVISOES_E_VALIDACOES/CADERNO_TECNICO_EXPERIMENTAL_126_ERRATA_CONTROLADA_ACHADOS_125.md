# Caderno Técnico Experimental 126 — Errata controlada dos achados A125

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental controlada; contratos candidatos; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 125 — Revisão Adversarial Integrada do Caderno 124  
**Objeto examinado:** arquivo integral recuperado, Blob SHA `e12199c1ad75d989a72ccd1dc5b93381259c7ce0`, 24.822 caracteres.

## 1. Objetivo e limites

Este caderno responde individualmente aos achados A125-01 a A125-10. Para cada achado, registra uma proposta de correção controlada, contratos candidatos, invariantes, casos-limite, dependências, riscos remanescentes e critérios para futura reavaliação.

A errata não declara os achados resolvidos. Nenhum contrato candidato é decisão normativa até aprovação explícita do autor. Uma proposta documental não demonstra que uma implementação a satisfaz.

**Limites:** Caderno 125 recuperado integralmente e examinado. Não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, criptográfica, computacional ou de segurança. Os cenários T126 são propostas, não experimentos. Esta revisão não é auditoria integral do repositório.

Preservar Fórmulas 001–122 e Cadernos 001–125, sem apagamento, substituição ou renumeração. O Caderno 126 é aditivo. Autoria e decisões normativas permanecem com Adriano Gomes da Silva.

## 2. Convenções de leitura

- **Contrato candidato:** regra proposta para avaliação e eventual aprovação.
- **Bytes recebidos:** sequência efetivamente adquirida; não implica que corresponda integralmente à fonte anterior.
- **Representação canônica:** codificação definida por perfil e versão, quando o perfil puder ser aplicado sem ambiguidade.
- **Interpretação:** significado atribuído segundo esquema, semântica, política e contexto declarados.
- **INDETERMINADO:** não há evidência ou autoridade suficiente para conclusão.
- **ABERTO:** achado ainda não demonstrado como satisfeito.
- **Critério de saída:** requisito para reavaliar; não encerra automaticamente achado.
- **Cenário proposto:** descrição para futura especificação e teste; não executado.

## 3. Erratas controladas E126

### E126-01 — Perfil canônico versionado, parsing estrito e preservação de representações

**Achado respondido:** A125-01 (P0).

**Objetivo:** reduzir divergências de interpretação entre parsers e consumidores, sem confundir bytes recebidos, forma canônica e significado interpretado.

**Contrato candidato:**
1. Cada família de envelope deve declarar identificador do perfil, versão do esquema e versão semântica.
2. O perfil deve definir codificação, normalização permitida, tipos, cardinalidade, nulabilidade, campos obrigatórios/opcionais, ordenação, duplicatas, limites e tratamento de extensões.
3. Campos desconhecidos devem seguir política explícita por versão e criticidade: rejeitar, preservar sem interpretar ou aceitar apenas quando declarados não críticos. Nenhum consumidor pode ignorar silenciosamente campo declarado material.
4. Duplicatas de campos ou identificadores cuja unicidade seja exigida devem resultar em rejeição ou conflito explícito; não se escolhe silenciosamente o primeiro ou o último valor.
5. A representação canônica deve ser produzida somente depois de parsing válido e sem ambiguidades. Se não houver parsing inequívoco, não se inventa forma canônica.
6. Preservar separadamente bytes recebidos, resultado do parsing, representação canônica, interpretação e eventuais avisos/perdas.
7. Digest de bytes recebidos e digest da forma canônica são identificadores de integridade de representações distintas; não provam autenticidade, legitimidade ou verdade.
8. Compatibilidade entre versões deve ser declarada por regra explícita, incluindo migração, rejeição, leitura limitada e preservação de campos não compreendidos.

**Invariantes candidatos:**
- mesma entrada sob mesmo perfil e versão produz parsing e interpretação equivalentes;
- duplicidade material não é resolvida por ordem incidental;
- informação desconhecida não é descartada silenciosamente;
- nenhuma canonicalização altera o registro recebido;
- falha de parsing não gera decisão afirmativa baseada em interpretação parcial.

**Casos-limite:** chaves repetidas; normalização Unicode; números com representações equivalentes; valores nulos versus ausentes; campo desconhecido crítico; versão futura; lista cuja ordem é semântica; tamanho acima do limite; envelope parcialmente truncado.

**Dependências:** E126-02, E126-03, E126-06 e E126-10.

**Riscos remanescentes:** perfis canônicos podem ter bugs; equivalência semântica depende do domínio; regras de compatibilidade podem introduzir diferenças; digest não autentica o emissor.

**Critérios de saída:** especificação completa do perfil; corpus de exemplos válidos, inválidos e ambíguos; comportamento esperado por versão; critérios de interoperabilidade; plano futuro de testes diferenciais; aprovação explícita do autor.

**Estado:** A125-01 permanece ABERTO.

### E126-02 — Proveniência da execução, atestação qualificada e limites da raiz de confiança

**Achado respondido:** A125-02 (P0).

**Objetivo:** distinguir o que foi declarado sobre uma transformação daquilo que possui evidência independente ou tecnicamente verificável de execução.

**Contrato candidato:**
1. Cada transformação deve separar declaração do executor, registro produzido pela ferramenta, evidência do ambiente e verificação independente.
2. Registrar identificadores e versões de ferramenta, binários, bibliotecas, configuração, parâmetros efetivos, ambiente, identidade do executor, entradas e saídas.
3. Quando disponível, registrar evidência de construção, assinatura, procedência de distribuição e atestação de execução; cada mecanismo deve indicar sua raiz de confiança e limites.
4. Atestação válida segundo uma raiz não prova que a raiz é legítima, que o software é correto ou que a transformação é semanticamente adequada.
5. Verificação independente deve ser definida em relação à ameaça: repetir a transformação, inspecionar o artefato, comparar resultados ou usar ferramenta distinta são evidências diferentes e não intercambiáveis.
6. Se a ferramenta ou o ambiente não puderem ser atestados, registrar “execução declarada, não atestada” ou estado equivalente aprovado; não elevar a confiança por inferência.
7. Manter a cadeia de artefatos e seus digests, sem transformar a cadeia em prova automática de confiabilidade.

**Invariantes candidatos:**
- declaração do executor nunca é rotulada como verificação independente;
- evidência de atestação identifica a raiz e o escopo;
- ausência de atestação permanece explícita;
- digest demonstra correspondência de bytes, não correção semântica;
- confiança não excede o elo mais fraco relevante à alegação.

**Casos-limite:** ferramenta assinada mas comprometida; cadeia de construção indisponível; ambiente virtualizado não atestado; parâmetros omitidos; saída não determinística; executor privilegiado; verificador que compartilha a mesma raiz comprometida.

**Dependências:** E126-01, E126-04, E126-09 e E126-10.

**Riscos remanescentes:** atestação depende de hardware, firmware, autoridade certificadora e processos externos; diversidade de ferramentas não garante independência; a ameaça pode exceder o modelo adotado.

**Critérios de saída:** modelo de ameaça; taxonomia de evidência de execução; raízes e cadeia de confiança declaradas; limites e estados de atestação; exemplos de ferramenta comprometida; aprovação do autor.

**Estado:** A125-02 permanece ABERTO.

### E126-03 — Semântica formal de estados, ciclos e agregação de grafos

**Achado respondido:** A125-03 (P0).

**Objetivo:** impedir que a avaliação de um grafo dependa da ordem de percurso, de implementação incidental ou de cache obsoleto.

**Contrato candidato:**
1. Definir conjunto fechado ou extensível de estados e suas dimensões, distinguindo estado do nó, aresta, operação e agregado.
2. Definir por operação quais arestas são obrigatórias, opcionais, condicionais ou apenas informativas.
3. Especificar operadores de agregação e precedência entre estados; não presumir que uma única ordem linear sirva a todos os domínios.
4. Para ciclos, escolher e documentar uma semântica: rejeição, condensação em componentes fortemente conexos, ponto fixo ou outro método formalmente descrito.
5. Quando houver ponto fixo, definir ordem parcial/reticulado, função de transferência, monotonicidade necessária, condição de convergência, limite e estado em não convergência.
6. Distinguir ciclo estruturalmente inválido, ciclo permitido, grafo incompleto e resultado indeterminado.
7. Cada agregado deve registrar versão do grafo, conjunto de nós/arestas, regra, versão do avaliador e resultado.
8. Cache só pode ser reutilizado quando suas dependências e versões forem compatíveis; alterações materiais invalidam ou exigem recomputação.

**Invariantes candidatos:**
- permutação da ordem de visita não altera resultado quando a semântica declarar ordem irrelevante;
- ciclo não desaparece nem é tratado como ausência;
- não convergência não produz estado afirmativo;
- dependência compartilhada não é contada em duplicidade;
- cache não prevalece sobre versão incompatível.

**Casos-limite:** auto-ciclo; ciclos aninhados; dois ciclos conectados; aresta revogada durante avaliação; estado desconhecido; dependência opcional; atualização concorrente; grafo que excede limite de processamento.

**Dependências:** E126-01, E126-05, E126-07 e E126-09.

**Riscos remanescentes:** semântica formal pode ser custosa; limites de recursos podem interromper avaliação; domínios diferentes podem exigir operadores distintos.

**Critérios de saída:** vocabulário de estados; tabelas de agregação; política formal de ciclos; argumento de terminação quando aplicável; política de cache; cenários determinísticos e não convergentes; aprovação do autor.

**Estado:** A125-03 permanece ABERTO.

### E126-04 — Bootstrap explícito, âncoras de confiança e recuperação de autoridade

**Achado respondido:** A125-04 (P0).

**Objetivo:** tornar explícito como uma autoridade inicial é reconhecida e como o sistema reage quando essa base é contestada ou comprometida.

**Contrato candidato:**
1. Definir processo de bootstrap separado da validação ordinária de delegações.
2. Registrar a origem de cada âncora de confiança, autoridade que a introduziu, escopo, justificativa, evidência, data/intervalo e procedimento de contestação.
3. Nenhuma âncora pode ser considerada legítima apenas porque se declara legítima; sua aceitação depende de processo externo ou decisão explícita de governança, a ser definido pelo autor.
4. Separar confiança técnica, autoridade institucional e legitimidade normativa; uma não substitui automaticamente as demais.
5. Definir rotação, substituição, suspensão, revogação e recuperação de âncoras, incluindo o tratamento de registros históricos emitidos sob raiz posteriormente comprometida.
6. Em raízes concorrentes sem regra de resolução válida, preservar o conflito e impedir decisão afirmativa que dependa da escolha arbitrária de uma delas.
7. Quórum, autoridade colegiada ou terceiro independente são opções de governança, não escolhas feitas por esta errata.

**Invariantes candidatos:**
- cadeia de delegação termina em âncora identificada;
- bootstrap não depende circularmente da própria autoridade contestada;
- mudança de âncora deixa trilha histórica;
- conflito de raízes não é resolvido por data ou conveniência;
- confiança retroativa é reavaliada sem apagar decisões anteriores.

**Casos-limite:** raiz comprometida; autoridade inicial inacessível; duas raízes distribuídas por canais diferentes; rotação durante operação; delegação cruzada; ausência de autoridade superior.

**Dependências:** E126-02, E126-09 e E126-10.

**Riscos remanescentes:** a arquitetura não resolve disputas políticas ou jurídicas; processo de bootstrap pode depender de confiança humana ou institucional; nenhuma estrutura elimina todos os riscos de comprometimento.

**Critérios de saída:** processo de bootstrap documentado; matriz de autoridade; modelo de ameaça; procedimento de recuperação e contestação; cenários de raiz comprometida; aprovação explícita do autor.

**Estado:** A125-04 permanece ABERTO.

### E126-05 — Completude relativa, snapshot e consistência temporal da aquisição

**Achado respondido:** A125-05 (P0).

**Objetivo:** separar término de coleta, cobertura observada, completude relativa ao universo declarado e consistência temporal da fonte.

**Contrato candidato:**
1. Cada aquisição declara finalidade, universo pretendido, critério de inclusão/exclusão, origem, método, intervalo temporal e limites conhecidos.
2. Registrar separadamente itens esperados, observados, repetidos, rejeitados, ausentes, inacessíveis e ainda pendentes.
3. Quando a fonte oferecer snapshot ou versão imutável, vincular a aquisição a esse identificador e registrar sua semântica.
4. Quando não houver snapshot, declarar método de paginação/cursor, ordenação, estabilidade, janela de coleta e possibilidade de mutação concorrente.
5. Registrar contagens, partições, cursores e reconciliações quando disponíveis; divergências devem permanecer explícitas.
6. O encerramento técnico da coleta não significa completude. Estados candidatos: processo encerrado, cobertura parcial, completude demonstrada dentro do universo declarado, ou indeterminado.
7. A alegação de completude deve ser limitada ao universo observável e ao método documentado; não pode afirmar que a fonte contém tudo o que existe no mundo.
8. Evidência posterior gera nova geração ou adendo rastreável, sem reescrever manifesto histórico.

**Invariantes candidatos:**
- processo concluído não equivale a universo completo;
- fonte mutável sem snapshot impõe limite explícito;
- item não observado não é automaticamente inexistente;
- contagem divergente bloqueia declaração de completude;
- cada conclusão declara o universo a que se refere.

**Casos-limite:** inserção entre páginas; exclusão durante coleta; cursor repetido; página omitida; origem sem ordenação estável; fonte indisponível; partição sem acesso; item duplicado.

**Dependências:** E126-01, E126-02, E126-06, E126-07 e E126-10.

**Riscos remanescentes:** fonte pode ocultar registros; universo pode ser mal definido; snapshot pode ter semântica incompleta; evidência de cobertura não prova correção da origem.

**Critérios de saída:** perfis de aquisição; regras de universo e cobertura; modelo de snapshot/mutação; matriz de estados de fechamento; cenários de paginação concorrente; aprovação do autor.

**Estado:** A125-05 permanece ABERTO.

### E126-06 — Reconstrução histórica qualificada e limites do conhecimento observável

**Achado respondido:** A125-06 (P1).

**Objetivo:** impedir que a reprodução de registros seja apresentada como prova absoluta de tudo o que uma pessoa ou componente sabia.

**Contrato candidato:**
1. Usar a expressão “reconstrução baseada nos registros disponíveis” quando a cobertura de canais e eventos não for demonstravelmente completa.
2. Registrar, quando aplicável, evento, tempo declarado, tempo de recepção, fonte, destinatário, canal, confirmação e incerteza do relógio.
3. Distinguir fato observado, declaração de agente, inferência, informação recebida e informação cuja recepção não pôde ser confirmada.
4. Declarar quais canais foram instrumentados e quais ficaram fora da observação.
5. Não presumir que ausência de registro prova ausência de conhecimento.
6. Reavaliação retrospectiva deve identificar fatos posteriores, política utilizada e diferença em relação ao contexto histórico.
7. Relatos humanos podem ser registrados como evidência declaratória, mas não automaticamente tratados como prova independente ou completa.

**Invariantes candidatos:**
- reconstrução nunca excede a cobertura demonstrada;
- ausência de evento registrado não equivale a evento não ocorrido;
- tempos incertos permanecem intervalos ou estados de incerteza;
- conhecimento contemporâneo e avaliação posterior são separados;
- fontes e canais têm proveniência.

**Casos-limite:** aviso verbal; mensagem não confirmada; canal offline; relógio incorreto; operador com conhecimento externo; informação recebida mas não aberta; evento com intervalo temporal desconhecido.

**Dependências:** E126-01, E126-04, E126-05 e E126-10.

**Riscos remanescentes:** conhecimento humano é parcialmente observável; instrumentação pode ser incompleta; relatos podem ser contestados; reconstrução não substitui investigação contextual.

**Critérios de saída:** esquema de eventos de conhecimento; política de cobertura; semântica temporal; linguagem de conclusão; exemplos de canais não instrumentados; aprovação do autor.

**Estado:** A125-06 permanece ABERTO.

### E126-07 — Universo de destinatários, agregação downstream e alegações limitadas de revogação

**Achado respondido:** A125-07 (P1).

**Objetivo:** impedir que estados individuais de destinos sejam convertidos em alegação global de eliminação ou revogação além do que foi demonstrado.

**Contrato candidato:**
1. Declarar universo de destinatários conhecidos, método de descoberta, cobertura e limitações do inventário.
2. Distinguir bloqueio de acesso, revogação de autorização, invalidação de derivado, notificação, solicitação de eliminação, confirmação de recebimento e evidência de eliminação.
3. Definir estado por destino e por classe de dado, com tempo da última observação e evidência associada.
4. Definir agregação global por perfil, sem permitir que destinos desconhecidos sejam tratados como concluídos.
5. Quando o inventário não for comprovadamente completo, limitar o resultado a “destinos conhecidos e rastreados”.
6. Diferenciar retenção legítima, retenção técnica, backup pendente, cópia offline, falha permanente e destino não verificável.
7. Definir prazos e escalonamento sem converter expiração do prazo em confirmação.
8. A interface deve apresentar cobertura do inventário junto com qualquer status agregado.

**Invariantes candidatos:**
- silêncio não significa eliminação;
- confirmação de recebimento não significa confirmação de apagamento;
- destino desconhecido limita alegação global;
- revogação de acesso não é sinônimo de eliminação;
- agregação conserva estados pendentes e não verificáveis.

**Casos-limite:** destino offline; cópia exportada; backup imutável; destino não inventariado; derivado com múltiplas origens; retenção obrigatória; confirmação sem evidência verificável.

**Dependências:** E126-03, E126-05, E126-08, E126-09 e E126-10.

**Riscos remanescentes:** cópias desconhecidas podem ser impossíveis de localizar; prova de eliminação pode ser limitada; regras de retenção dependem de autoridade e contexto.

**Critérios de saída:** inventário e cobertura; máquina de estados; tabela de agregação; política de prazo; vocabulário público de status; cenários de destino desconhecido e offline; aprovação do autor.

**Estado:** A125-07 permanece ABERTO.

### E126-08 — Reconciliação de efeitos externos, retenção de idempotência e recuperação conservadora

**Achado respondido:** A125-08 (P1).

**Objetivo:** reduzir repetição ou supressão indevida de efeitos após expiração, restauração, partição ou indisponibilidade do provedor.

**Contrato candidato:**
1. Cada operação externa deve ter identidade estável, sujeito/autoridade, destino, parâmetros, payload relevante, escopo e política de retenção.
2. Definir retenção da chave e de tombstones em relação à janela máxima de retry, restauração, atraso de recibos e política do provedor.
3. Expiração local não prova que o efeito remoto deixou de existir.
4. Restauração de backup deve identificar seu ponto temporal e reconciliar operações posteriores antes de autorizar repetição de efeito irreversível.
5. Definir autoridade de reconciliação por destino e evidências aceitas: consulta autenticada, recibo verificável, log externo ou confirmação humana autorizada.
6. Quando a consulta externa estiver indisponível ou a evidência for conflitante, manter estado desconhecido/quarentena e impedir repetição automática de efeito irreversível, salvo política explicitamente aprovada para o risco.
7. Mesma chave com parâmetros divergentes é conflito; compensação é nova operação vinculada à original.
8. Não declarar garantia “exatamente uma vez” se o provedor não oferecer suporte e evidência compatíveis.

**Invariantes candidatos:**
- restauração não apaga memória conhecida de efeitos;
- timeout não autoriza repetição cega;
- expiração de chave não implica expiração do efeito;
- estado externo desconhecido permanece desconhecido;
- garantia declarada não excede o contrato verificável do destino.

**Casos-limite:** backup anterior ao envio; recibo tardio; chave expirada; provedor sem consulta; duas regiões concorrentes; compensação parcial; destino renomeado ou migrado.

**Dependências:** E126-01, E126-05, E126-07 e E126-10.

**Riscos remanescentes:** provedores podem não expor evidência; retenção longa tem custos; reconciliação pode permanecer inconclusiva; intervenção humana também pode falhar.

**Critérios de saída:** política de retenção; autoridade por destino; matriz de restauração; máquina de estados; protocolo de conflito; cenários de provedor não consultável; aprovação do autor.

**Estado:** A125-08 permanece ABERTO.

### E126-09 — Independência probatória relativa à alegação, dimensões e cobertura

**Achado respondido:** A125-09 (P1).

**Objetivo:** impedir que independência seja atribuída genericamente a uma fonte ou inferida pela quantidade de documentos.

**Contrato candidato:**
1. Toda avaliação de independência deve declarar a alegação específica, período, dimensão examinada e finalidade probatória.
2. Avaliar separadamente, quando pertinente: origem dos dados, coleta, transformação, custódia, relógio, autoridade, infraestrutura, financiamento e método de validação.
3. Para cada relação, registrar dependência conhecida, independência sustentada ou correlação desconhecida, com evidência e escopo.
4. Uma fonte pode ser independente em uma dimensão e dependente em outra; não atribuir rótulo global sem qualificação.
5. Identificar raízes comuns e dependências transitivas conhecidas; registrar limites de descoberta.
6. Cópias, republicações e derivados não aumentam o número de origens independentes.
7. Não produzir escore numérico de independência sem método, pesos, validação e aprovação explícitos.
8. Quando a cobertura do grafo for incompleta, declarar que a independência não pôde ser plenamente avaliada.

**Invariantes candidatos:**
- independência é relativa à alegação e dimensão;
- correlação desconhecida não é independência;
- cópias não contam como corroboração independente;
- dependências comuns relevantes são explicitadas;
- quantidade não substitui qualidade, pertinência e cobertura.

**Casos-limite:** fontes com coletas distintas e mesmo relógio; bases distintas alimentadas pelo mesmo dataset; auditorias que usam o mesmo fornecedor; evidência primária e cópia; dependência oculta; independência em conteúdo mas não em data.

**Dependências:** E126-01, E126-02, E126-04, E126-05, E126-07 e E126-10.

**Riscos remanescentes:** dependências ocultas podem permanecer; fronteiras dimensionais dependem da alegação; modelos de causa comum podem ser incompletos.

**Critérios de saída:** taxonomia dimensional; modelo de grafo e cobertura; exemplos contrastivos; regras contra dupla contagem; limites de inferência; aprovação do autor.

**Estado:** A125-09 permanece ABERTO.

### E126-10 — Governança operacional, separação de funções e mudança emergencial controlada

**Achado respondido:** A125-10 (P1).

**Objetivo:** transformar a governança proposta em processo rastreável sem presumir autoridade ou escolher em nome do autor o modelo institucional.

**Contrato candidato:**
1. Definir papéis separados para propor, revisar, aprovar, publicar, implementar, verificar e encerrar achados; acumulações de função devem ser declaradas e justificadas.
2. Toda decisão registra autoridade, escopo, versão, justificativa, evidência, dissenso, data/intervalo, vigência e relação com decisões anteriores.
3. Conflito de interesses deve ser declarado; procedimento de impedimento ou revisão alternativa depende de decisão do autor.
4. Mudança ordinária e emergencial devem ter processos distintos. A emergência exige justificativa, escopo mínimo, duração/condição de expiração, registro, revisão posterior e plano de retorno.
5. Publicação, aprovação, vigência, adoção operacional e verificação são estados distintos.
6. Compatibilidade e transição entre versões devem indicar componentes afetados, prazo, comportamento de versões antigas e risco de bifurcação.
7. Recurso, contestação, suspensão, dissenso e reabertura devem preservar histórico e evidência.
8. Nenhuma autoridade pode encerrar achado além de seu escopo ou declarar maturidade superior à evidência.
9. A autoridade de bootstrap e a autoridade de governança devem ser explicitamente relacionadas, sem circularidade presumida.

**Invariantes candidatos:**
- publicação não implica aprovação ou implementação;
- decisão emergencial não se torna permanente por inércia;
- dissenso e contestação não são apagados;
- mudança normativa possui autoridade e escopo rastreáveis;
- estado de maturidade reflete evidência, não intenção.

**Casos-limite:** autoridade contestada; aprovação em conflito de interesse; emergência sem quórum definido; componente offline; rollback incompatível; decisão publicada sem aprovação; recurso apresentado após adoção.

**Dependências:** todos os blocos E126-01 a E126-09.

**Riscos remanescentes:** governança documental não resolve legitimidade externa; separação de funções pode ser inviável em equipes pequenas; urgência pode exigir decisões provisórias sob incerteza.

**Critérios de saída:** matriz de papéis e autoridade; processo ordinário e emergencial; política de conflito de interesses; ciclo de vida de versões; recurso e reabertura; critérios de evidência por maturidade; aprovação explícita do autor.

**Estado:** A125-10 permanece ABERTO.

## 4. Matriz de rastreabilidade A125 → E126

| Achado | Errata | Resposta central | Estado |
|---|---|---|---|
| A125-01 | E126-01 | perfil canônico e parsing sem ambiguidade | ABERTO |
| A125-02 | E126-02 | proveniência e atestação qualificada | ABERTO |
| A125-03 | E126-03 | semântica formal de grafos e ciclos | ABERTO |
| A125-04 | E126-04 | bootstrap e recuperação de confiança | ABERTO |
| A125-05 | E126-05 | completude relativa e consistência da fonte | ABERTO |
| A125-06 | E126-06 | reconstrução histórica qualificada | ABERTO |
| A125-07 | E126-07 | universo downstream e agregação limitada | ABERTO |
| A125-08 | E126-08 | reconciliação e idempotência após restauração | ABERTO |
| A125-09 | E126-09 | independência por alegação e dimensão | ABERTO |
| A125-10 | E126-10 | governança e mudança controlada | ABERTO |

A correspondência um-para-um é apenas mecanismo de rastreabilidade. As erratas possuem dependências cruzadas e não devem ser aprovadas ou avaliadas como se fossem módulos totalmente independentes.

## 5. Matriz de dependências E126

| Errata | Dependências principais | Razão |
|---|---|---|
| E126-01 | E126-02, 03, 06, 10 | formato comum condiciona evidência, agregação, reprodução e governança |
| E126-02 | E126-01, 04, 09, 10 | atestação depende de formatos, raízes, independência e autoridade |
| E126-03 | E126-01, 05, 07, 09 | grafos dependem de semântica, snapshots, propagação e proveniência |
| E126-04 | E126-02, 09, 10 | raízes dependem de evidência, independência e governança |
| E126-05 | E126-01, 02, 06, 07, 10 | aquisição depende de envelope, ferramentas, tempo e destinos |
| E126-06 | E126-01, 04, 05, 10 | reconstrução depende de identidade, autoridade, aquisição e governança |
| E126-07 | E126-03, 05, 08, 09, 10 | revogação depende de grafo, inventário, efeitos e evidência |
| E126-08 | E126-01, 05, 07, 10 | reconciliação depende de identidade, aquisição, destinos e autoridade |
| E126-09 | E126-01, 02, 04, 05, 07, 10 | independência depende de proveniência, raízes e cobertura |
| E126-10 | todos os blocos | governança define autoridade, aprovação, transição e maturidade |

**Ordem sugerida de análise:** E126-10 e E126-04 para esclarecer autoridade e governança; E126-01 como contrato de representação; E126-02 e E126-05 para proveniência e aquisição; E126-03 para semântica de estados; E126-06 a E126-09 para reprodução, revogação, recuperação e evidência; por fim, revisão integrada. A ordem é recomendação, não decisão normativa.

## 6. Cenários T126 — propostas, não executadas

| ID | Cenário combinado proposto | Blocos |
|---|---|---|
| T126-01 | envelope com campos repetidos, extensão desconhecida, nulidade e versões incompatíveis chega a parsers diferentes | E126-01 |
| T126-02 | ferramenta assinada executa transformação adulterada e o verificador compartilha a mesma raiz comprometida | E126-02, E126-04 |
| T126-03 | grafo cíclico exige ponto fixo, mas limite de iteração é atingido com estados conflitantes | E126-03 |
| T126-04 | duas âncoras de confiança concorrentes reivindicam autoridade após comprometimento da raiz anterior | E126-04, E126-10 |
| T126-05 | fonte mutável altera páginas durante aquisição sem snapshot consistente | E126-05 |
| T126-06 | aviso de revogação chega por canal não instrumentado antes da decisão reproduzida | E126-06 |
| T126-07 | destinos conhecidos confirmam eliminação, mas inventário é incompleto e há cópia offline | E126-07 |
| T126-08 | restauração de backup antigo encontra efeito remoto cuja consulta está indisponível | E126-08 |
| T126-09 | duas fontes são independentes em conteúdo, mas compartilham relógio e raiz de certificação | E126-09 |
| T126-10 | alteração emergencial é publicada por autoridade contestada e adotada de forma divergente | E126-10, E126-04, E126-01 |

**Estado dos T126:** dez cenários propostos para futura especificação. Nenhum fixture foi criado; nenhum teste foi executado; não há resultado experimental.

## 7. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor:
- aprovar, rejeitar, alterar ou adiar cada contrato E126;
- escolher perfil canônico, versões e compatibilidade;
- definir modelo de atestação e raízes de confiança;
- aprovar semântica formal de estados, ciclos e agregação;
- estabelecer bootstrap e recuperação de autoridade;
- definir critérios de completude por classe de aquisição;
- aprovar vocabulário e limites da reconstrução histórica;
- definir agregação e comunicação de revogação downstream;
- estabelecer retenção e reconciliação de operações externas;
- aprovar critérios de independência probatória;
- escolher modelo de governança, recurso e mudança emergencial.

Este caderno não seleciona tecnologia, algoritmo criptográfico, infraestrutura, fornecedor, padrão regulatório, jurisdição ou certificação.

## 8. Estado dos achados e preservação histórica

A125-01 a A125-10 permanecem **ABERTOS**. E126-01 a E126-10 são respostas documentais candidatas, não aprovação nem resolução.

A123-01 a A123-10 permanecem conforme o histórico anterior; este caderno não os encerra. Achados anteriores não mencionados conservam seus estados previamente registrados.

Fórmulas 001–122 e Cadernos 001–125 devem permanecer preservados sem apagamento, substituição ou renumeração. Caderno 126 é aditivo.

## 9. Estado real do trabalho e limitações

**Realizado documentalmente:**
- recuperação e leitura integral do Caderno 125;
- resposta estruturada aos dez achados A125;
- dez erratas E126 com contratos candidatos;
- invariantes, casos-limite, dependências, riscos e critérios de saída;
- matriz A125→E126;
- matriz de dependências;
- dez cenários T126 propostos;
- registro de decisões reservadas e limites.

**Não realizado:**
- aprovação normativa do autor;
- implementação;
- criação ou execução de fixtures;
- testes unitários, integração, propriedade, fuzzing ou testes de segurança;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A125 ou de achados anteriores.

## 10. Conclusão e próxima etapa

O Caderno 126 organiza respostas candidatas aos dez achados A125. As propostas reforçam a separação entre bytes recebidos, canonicalização e interpretação; declaração e atestação de execução; semântica de grafos; bootstrap de confiança; encerramento e completude de aquisição; reconstrução histórica; alcance de revogação; reconciliação de efeitos externos; independência probatória contextual; e governança de mudanças.

A cautela central permanece: uma especificação documental pode reduzir ambiguidades, mas não comprova implementação correta, segurança, interoperabilidade ou maturidade. Essas alegações exigirão decisões explícitas, implementação identificada e evidências proporcionais.

**Estado final:** dez erratas E126 registradas como propostas; A125-01 a A125-10 permanecem ABERTOS; dez cenários T126 propostos e não executados; decisões normativas reservadas ao autor; nenhuma validação computacional ou independente realizada.

**Próxima etapa recomendada:** Caderno Técnico Experimental 127 — Revisão Adversarial Integrada do Caderno 126, examinando contradições, lacunas, dependências circulares, semântica de estados, autoridade, completude, recuperação e critérios de saída. Preservar integralmente todos os registros anteriores.
