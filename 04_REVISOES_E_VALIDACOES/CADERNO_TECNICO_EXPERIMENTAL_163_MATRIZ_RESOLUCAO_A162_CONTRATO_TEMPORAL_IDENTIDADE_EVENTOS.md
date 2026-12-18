# Caderno Técnico Experimental 163 — Matriz de resolução dos achados A162 e revisão do contrato temporal, identidade dos objetos e consistência dos eventos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** matriz documental e proposta de contrato conceitual; não constitui decisão normativa, implementação, teste ou validação operacional  
**Documento-base:** Caderno Técnico Experimental 162  
**Blob SHA da base recuperada:** `1cbb12935e2d51e3bd6e2fdba1a302ef988273a1`  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo e limites

Este caderno transforma os 36 achados A162 em obrigações de tratamento rastreáveis e propõe um contrato conceitual para identidade, tempo, versões, proveniência e consistência de eventos.

A revisão distingue:
- correção textual;
- definição conceitual;
- decisão normativa;
- evidência empírica;
- implementação;
- teste;
- validação operacional;
- auditoria independente.

Nenhuma dessas categorias é intercambiável. A inclusão de um campo ou regra neste documento não prova que o campo será preservado, que a regra é correta ou que uma implementação futura a cumprirá.

A base Caderno 162 foi recuperada com blob SHA `1cbb12935e2d51e3bd6e2fdba1a302ef988273a1` e 37.535 caracteres. Este caderno não altera os registros anteriores.

A sequência cumulativa das Fórmulas 001–122 e dos Cadernos Técnicos 001–162 permanece preservada, sem apagar, substituir ou renumerar itens.

Não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos. Não houve validação operacional nem auditoria independente.

## 2. Vocabulário de tratamento

- **TD — tratado documentalmente:** existe proposta de redação/estrutura neste caderno.
- **PT — parcialmente tratado:** a direção está indicada, mas há lacunas.
- **PA — pendente de decisão autoral:** envolve escolha de finalidade, princípio, limite ou política.
- **EF — exige evidência futura:** requer fonte, observação, proveniência ou avaliação externa ao texto.
- **IT — exige implementação/teste futuro:** só pode ser verificado em artefato executável ou ambiente.
- **EX — depende de autoridade externa/direitos:** depende de competência, autorização ou direitos que não podem ser presumidos.
- **AB — permanece aberto:** não há resolução suficiente.

As classes podem coexistir. Não constituem pontuação, maturidade nem ranking. Nenhum achado A162 é formalmente fechado neste documento.

## 3. Matriz individual de resolução A162-01..A162-36

| Achado | Obrigação de tratamento | Classe | Condição de reavaliação |
|---|---|---|---|
| A162-01 — identidade de objeto | Distinguir projeto, tipo, componente, instância, execução e representação; não reutilizar identificador com semântica alterada. | PT / IT / AB | Identidade única e migração documentadas; colisões e aliases tratados em teste futuro. |
| A162-02 — modelo de tempo | Separar instante, intervalo, validade, ocorrência, registro e conhecimento. | TD / IT / AB | Semântica temporal definida por tipo de evento e contexto; precisão e incerteza registradas. |
| A162-03 — relógios divergentes | Registrar fonte temporal, precisão, sincronização conhecida e incerteza. | PT / EF / IT / AB | Ordenação não depende de relógio não confiável; cenários de divergência verificados futuramente. |
| A162-04 — migração semântica | Versionar esquema e significado; não presumir compatibilidade por igualdade de campos. | PT / PA / IT / AB | Política de migração, conversão, perda e invalidação aprovada e verificada. |
| A162-05 — dependência entre relações | Permitir que uma alegação dependa da validade de outra relação, com rastreabilidade de segunda ordem. | PT / IT / AB | Grafo não confunde relação com nó e identifica ciclos de metarrelações. |
| A162-06 — herança implícita | Tornar explícita a origem e o alcance de escopo herdado. | TD / IT / AB | Regras de herança e exceção demonstradas; expansão indevida detectável. |
| A162-07 — identidade/delegação | Vincular ator, credencial, papel, delegação, validade e ação concreta. | PT / EX / IT / AB | Competência e credencial verificadas no momento relevante por mecanismo confiável. |
| A162-08 — conflito de papéis | Registrar incompatibilidades de funções e controles compensatórios. | PT / PA / EX / AB | Segregação ou exceção fundamentada por autoridade competente. |
| A162-09 — estado agregado | Preservar estados por instância e declarar regra de agregação. | PT / IT / AB | Agregação não oculta instância crítica; regra e perdas são explícitas. |
| A162-10 — generalização amostral | Registrar população-alvo, desenho, seleção, exclusões, tamanho e limitações. | PT / EF / AB | Inferência compatível com desenho e cobertura; generalização limitada. |
| A162-11 — ausência de observação | Separar não observado, observado ausente, observação inconclusiva e evidência contrária. | TD / IT / EF / AB | Exemplos e registros preservam essas distinções sem inferência automática. |
| A162-12 — evento obsoleto | Definir validade, versão, pré-condições e política para evento tardio. | PT / IT / AB | Evento obsoleto não reativa estado sem autorização e reconciliação explícitas. |
| A162-13 — retificação transitiva | Registrar linhagem de derivação e identificar conclusões potencialmente afetadas. | PT / IT / EF / AB | Retificação percorre dependências conhecidas e sinaliza lacunas desconhecidas. |
| A162-14 — compensação danosa | Distinguir compensação, reversão e restauração; registrar dano residual. | PT / PA / EF / EX / AB | Efeitos sobre terceiros avaliados e reparação autorizada por competência adequada. |
| A162-15 — execução parcial | Definir etapas, pontos de não retorno, efeitos parciais e condições de retomada. | PT / IT / AB | Estados parciais e recuperação verificados por testes futuros, sem prometer atomicidade. |
| A162-16 — falha de comunicação | Distinguir comando enviado, recebido, aceito, executado e confirmado. | TD / IT / AB | Resultado desconhecido não dispara repetição insegura; reconciliação verificável. |
| A162-17 — retenção conflitante | Separar obrigação de auditoria, minimização, retenção e eliminação. | PT / PA / EX / IT / AB | Política contextual e legalmente válida; acesso e retenção minimizados. |
| A162-18 — segredo em eventos | Evitar credenciais e dados sensíveis desnecessários; usar referência protegida quando cabível. | TD / IT / EX / AB | Revisão de exposição, acesso, retenção e resposta a incidente. |
| A162-19 — mudança externa sem aviso | Tratar dependência externa não observada como incerteza. | PT / EF / IT / AB | Monitoramento e evidência independente proporcionais; ausência de alerta não prova estabilidade. |
| A162-20 — parada gamificada | Separar preenchimento de campo, suficiência substantiva e encerramento legítimo. | TD / PA / AB | Contraprovas e dissensos são examinados; produtividade não determina fechamento. |
| A162-21 — conflito vs inconsistência | Distinguir divergência legítima de autoridade, erro factual e versões concorrentes. | PT / EF / EX / AB | Critérios de conciliação e autoridade definidos sem apagar registros. |
| A162-22 — execução fora do escopo | Vincular cada efeito a autorização, objeto, finalidade, população e limite exatos. | TD / EX / IT / AB | Correspondência entre autorização e execução demonstrada no contexto. |
| A162-23 — base factual degradada | Definir revalidação quando premissa muda antes ou durante a ação. | PT / EF / IT / AB | Gatilhos e consequências proporcionais definidos e verificados futuramente. |
| A162-24 — risco combinatório | Avaliar interações, dependências comuns e modos de falha conjunta. | PT / EF / IT / AB | Análise do sistema composto; evidência de componentes isolados não é transferida automaticamente. |
| A162-25 — categorias omitidas | Permitir categoria desconhecida, contestação ontológica e reformulação do esquema. | TD / PA / AB | Revisão pode propor categorias fora do vocabulário sem ser descartada por ele. |
| A162-26 — revisor sem evidência | Distinguir revisão de texto, revisão de fonte e revisão de evidência subjacente. | TD / EF / EX / AB | Acesso, competência e limites de revisão declarados; não alegar auditoria independente sem ela. |
| A162-27 — evidência alterada | Preservar versão, proveniência, integridade e estado de revogação da evidência. | PT / IT / EF / AB | Alterações posteriores propagam ressalvas e reabertura às conclusões derivadas. |
| A162-28 — incerteza classificatória | Registrar fundamento, limites e contestação da própria classificação. | PT / PA / AB | Incerteza não é convertida em score ou falsa precisão. |
| A162-29 — severidade divergente | Definir vocabulário orientador e preservar desacordo entre avaliadores. | PT / PA / AB | Divergência material permanece visível e não é resolvida por média automática. |
| A162-30 — emergência como precedente | Limitar precedentes por objeto, prazo, contexto e fundamento excepcional. | TD / PA / EX / AB | Renovação exige nova autorização e revisão explícita. |
| A162-31 — contorno de bloqueio | Examinar caminhos alternativos e equivalentes funcionais, inclusive indiretos. | PT / IT / EF / AB | Modelo de caminhos e fronteiras revisado; cobertura não é presumida completa. |
| A162-32 — proibição que impede reparação | Distinguir ação danosa, contenção, mitigação, correção e reparação. | PT / PA / EX / AB | Exceção reparadora possui finalidade, autoridade e escopo legítimos. |
| A162-33 — conformidade sem efeito | Separar conformidade formal de resultados e danos observados. | PT / EF / IT / AB | Evidência de efeitos e contestação complementa indicadores de processo. |
| A162-34 — registro indisponível | Definir contingência, modo seguro e reconciliação sem inventar estado. | PT / IT / AB | Indisponibilidade mantém estado desconhecido/bloqueado conforme risco; recuperação preserva divergências. |
| A162-35 — síntese que elimina ressalvas | Vincular ressalvas e dependências às alegações em toda representação derivada. | TD / IT / AB | Exportação e síntese preservam vínculos; teste futuro detecta perda semântica. |
| A162-36 — parada da própria revisão | Definir critérios para suspender, reformular ou encerrar revisão sem chamar isso de aprovação. | PT / PA / AB | Motivo, autoridade, valor marginal, riscos e obrigações residuais registrados. |

## 4. Contrato conceitual de identidade

A proposta distingue quatro entidades que não devem ser confundidas:

1. **Identidade lógica:** o que o objeto significa no modelo.
2. **Identidade de instância:** qual ocorrência concreta está sendo referida.
3. **Identidade de versão:** qual definição, conteúdo ou configuração está em vigor.
4. **Identidade de representação:** qual documento, cópia, exportação ou registro descreve o objeto.

Uma quinta dimensão, **identidade de execução**, pode ser necessária para distinguir tentativas e execuções repetidas da mesma ação.

### 4.1 Campos candidatos

- identificador interno estável;
- tipo de objeto;
- identidade lógica e versão semântica;
- identidade de instância;
- origem e autoridade emissora;
- relação com objeto predecessor/sucessor;
- estado de validade;
- escopo e contexto;
- data de criação e período de validade;
- identificadores externos e qualidade do vínculo;
- histórico de fusão, divisão, alias ou migração.

### 4.2 Regras negativas

- Igualdade de nome não prova identidade.
- Igualdade de hash não prova equivalência semântica.
- Mudança de versão não cria necessariamente novo objeto lógico.
- Nova instância não herda automaticamente autorização da instância anterior.
- Cópia/exportação não se torna fonte original.
- Fusão de registros não pode apagar proveniência ou dissenso.
- Divisão de um objeto exige rastrear quais decisões e evidências passam a cada sucessor.

### 4.3 Colisão, fusão e divisão

Quando dois registros parecem representar o mesmo objeto, o estado inicial é “identidade em conciliação”, não fusão automática. A conciliação deve manter ambos os registros e documentar a evidência, a autoridade e a consequência. Se um objeto for dividido, a relação de sucessão deve indicar quais propriedades foram herdadas, quais não foram e quais permanecem desconhecidas.

## 5. Contrato temporal candidato

### 5.1 Quatro tempos e dois intervalos

Manter a distinção de Caderno 162:
- tempo de ocorrência;
- tempo de registro;
- tempo de conhecimento;
- tempo de validade.

Acrescentar duas noções:
- **intervalo de observação:** período no qual uma fonte foi capaz de observar o fenômeno;
- **intervalo de aplicabilidade:** período e contexto em que uma conclusão pode ser reutilizada.

Esses valores podem ser desconhecidos, aproximados ou contestados. Não inventar precisão temporal que a fonte não fornece.

### 5.2 Representação de incerteza temporal

Um evento pode ter:
- instante exato documentado;
- intervalo conhecido;
- limite inferior ou superior;
- ordem parcial conhecida;
- tempo desconhecido;
- tempo contestado.

O sistema não deve forçar uma ordenação total quando as fontes só sustentam uma ordem parcial. “A ocorreu antes de B” exige base temporal compatível; o horário de chegada ao sistema não basta.

### 5.3 Validade e conhecimento tardio

A validade de uma decisão e o momento em que o sistema tomou conhecimento dela são dimensões distintas. Um registro tardio pode descrever uma decisão que já produzia efeitos. A análise retrospectiva deve preservar:
- o que era válido;
- o que foi registrado;
- o que cada ator sabia ou poderia saber no momento;
- quando a informação foi corrigida;
- quais efeitos ocorreram no intervalo.

Não usar conhecimento posterior para fingir que todos os atores já o possuíam. Também não usar desconhecimento alegado para apagar deveres de diligência que possam existir.

## 6. Contrato de evento e proveniência

### 6.1 Estrutura mínima candidata

Cada evento deve considerar:

1. identificador do evento;
2. identidade do objeto e da instância;
3. tipo de evento e versão do esquema;
4. ator emissor, papel e delegação;
5. origem e canal;
6. tempo de ocorrência e precisão;
7. tempo de registro;
8. tempo de conhecimento, quando relevante;
9. validade temporal;
10. escopo e finalidade;
11. estado anterior conhecido e sua versão;
12. fato ou alegação registrada;
13. evidência e proveniência;
14. autoridade para produzir o evento;
15. relação causal ou de correção com outros eventos;
16. status de confirmação;
17. integridade e método de verificação;
18. ressalvas, incertezas e contestação;
19. classificação de sensibilidade e retenção;
20. versão do objeto após o evento, quando aplicável.

Campos não disponíveis devem ser marcados como desconhecidos ou não aplicáveis com justificativa; nunca preenchidos por inferência silenciosa.

### 6.2 Ciclo de vida do evento

A proposta distingue:
- proposto;
- emitido;
- recebido;
- validado quanto à estrutura;
- autenticado quanto à origem;
- aceito para processamento;
- aplicado ao estado;
- confirmado por fonte apropriada;
- contestado;
- retificado;
- revogado;
- arquivado conforme política.

Esses rótulos não são uma sequência obrigatória. Um evento pode ser recebido sem ser autenticado, autenticado sem ser aceito, contestado após aplicação ou retificado depois de arquivado. As transições e autoridades precisam ser definidas por tipo.

### 6.3 Eventos de correção

Uma correção não apaga o evento anterior. Deve referenciá-lo e declarar:
- qual afirmação é corrigida;
- qual parte permanece válida;
- qual parte é substituída;
- motivo e evidência;
- autoridade e instante de conhecimento;
- efeitos derivados potencialmente afetados;
- necessidade de reabrir decisões.

## 7. Consistência, concorrência e reconciliação

### 7.1 Não existe regra universal de “último evento vence”

A ordem de recebimento não determina automaticamente precedência. A reconciliação deve considerar tipo de evento, autoridade, validade, escopo, identidade, causalidade, versão e possibilidade de contestação. Se esses fatores não resolverem a divergência, preservar o conflito e impedir conclusão permissiva por omissão.

### 7.2 Duplicação e idempotência

Distinguir:
- duplicação de mensagem;
- duplicação de evento;
- repetição de processamento;
- repetição de comando;
- repetição de efeito externo;
- repetição de confirmação;
- repetição de compensação.

Uma chave de deduplicação pode reduzir duplicação técnica, mas não prova que duas mensagens semanticamente semelhantes representam o mesmo fato. A identidade do evento deve ser sustentada por emissor, objeto, escopo, tipo e contexto; a regra exata é dependente de domínio.

### 7.3 Concorrência

Dois eventos podem ser simultaneamente válidos em escopos distintos ou incompatíveis no mesmo escopo. A especificação futura deverá definir:
- detecção de conflito;
- preservação de versões concorrentes;
- resolução autorizada;
- efeitos enquanto a conciliação está pendente;
- política de segurança quando a ordem é desconhecida.

Não presumir que consistência eventual seja aceitável em qualquer domínio. Também não presumir que bloqueio total seja sempre proporcional.

### 7.4 Falha parcial e resultado desconhecido

Se o sistema não sabe se uma ação externa ocorreu, o estado é “resultado desconhecido”, não “falhou” nem “teve sucesso”. Uma nova tentativa exige estratégia própria de reconciliação e avaliação do risco de duplicação. O comportamento deve ser especificado por ação e verificado antes de qualquer alegação operacional.

## 8. Matriz de transições e salvaguardas candidatas

| Situação | Transição proibida por inferência | Tratamento candidato |
|---|---|---|
| Evento tardio de autorização após revogação válida | Reativar uso automaticamente | Conciliar validade, autoridade, escopo e causalidade; manter bloqueio quando irresolvido. |
| Confirmação ausente após comando | Marcar sucesso ou falha | Estado desconhecido e reconciliação. |
| Retificação de fonte | Apagar decisões derivadas | Marcar dependências afetadas e reabrir. |
| Migração de versão | Declarar equivalência semântica | Exigir contrato de migração e perdas explícitas. |
| Identidade em disputa | Fundir registros | Preservar ambos e abrir conciliação. |
| Delegação expirada | Aceitar ação por papel histórico | Verificar validade no tempo relevante e competência. |
| Ação parcial | Marcar concluída | Registrar etapas e efeitos residuais. |
| Registro indisponível | Assumir estado anterior como atual | Estado desconhecido, modo de contingência e reconciliação. |
| Evento duplicado | Repetir efeito externo | Separar deduplicação de mensagem e idempotência da ação. |
| Fonte revogada | Tratar todas as conclusões anteriores como falsas automaticamente | Avaliar alcance, período e dependências; preservar história e reexaminar aplicabilidade. |

Esta tabela é salvaguarda documental proposta, não política implementada.

## 9. Matriz de perguntas para decisão do autor e autoridades externas

| Tema | Pergunta que exige decisão ou competência | Não cabe ao assistente |
|---|---|---|
| Identidade | Qual entidade é a unidade fundamental de identidade no sistema? | Definir unilateralmente a ontologia final. |
| Temporalidade | Quais fontes temporais são aceitáveis para cada domínio? | Declarar confiança sem evidência. |
| Eventos | Quais eventos podem alterar estado e quais exigem autorização? | Conceder autoridade a um tipo de evento por conveniência. |
| Conflitos | Que conflitos bloqueiam, permitem operação limitada ou exigem autoridade externa? | Inventar hierarquia normativa universal. |
| Retenção | Quais dados devem ser preservados, minimizados ou eliminados conforme lei e finalidade? | Substituir parecer jurídico ou direitos de titulares. |
| Delegação | Quem pode delegar e revogar competência em cada contexto? | Presumir legitimidade de credencial ou cargo. |
| Efeitos externos | Quem responde por ação parcial, duplicada ou compensatória? | Declarar reparação suficiente sem avaliação dos afetados. |
| Auditoria | Qual independência e competência são necessárias? | Autodeclarar auditoria independente. |

## 10. Critérios de parada, reabertura e invalidação

### 10.1 Parada documental específica

Uma análise de identidade/tempo/eventos só pode ser descrita como delimitada quando:
- o objeto e a versão estão identificados;
- os tempos conhecidos e desconhecidos estão separados;
- a proveniência e as lacunas da fonte estão registradas;
- conflitos e eventos tardios foram tratados ou mantidos abertos;
- as regras de identidade e validade estão explicitadas;
- conclusões derivadas estão vinculadas às fontes;
- o escopo e as exclusões estão declarados.

Isso não comprova integridade operacional nem prontidão.

### 10.2 Reabertura

Reabrir quando houver:
- colisão, fusão ou divisão de identidade;
- correção ou revogação de fonte;
- mudança de esquema ou semântica;
- nova evidência temporal;
- relógio ou fonte temporal comprometida;
- evento atrasado, duplicado ou fora de ordem;
- alteração de delegação ou autoridade;
- ação parcial ou efeito externo não conciliado;
- perda de registro ou indisponibilidade;
- descoberta de dependência derivada omitida.

### 10.3 Invalidação seletiva

Uma alteração não invalida automaticamente todo o histórico. Deve-se identificar quais afirmações dependem da parte alterada, em qual período e sob qual versão. Se a relação não puder ser reconstruída, marcar impacto desconhecido e evitar declarar “não afetado”.

## 11. Contraexemplos adicionais T163

Estes são cenários conceituais, não testes executados:

1. **T163-01 — Identificador reutilizado:** mesmo ID é atribuído a instância nova após exclusão.
2. **T163-02 — Alias ambíguo:** dois nomes externos apontam para objetos distintos em contextos diferentes.
3. **T163-03 — Fusão prematura:** dois registros são unidos e a proveniência de um desaparece.
4. **T163-04 — Divisão sem herança explícita:** objeto é separado e uma autorização antiga é copiada a ambos.
5. **T163-05 — Tempo aproximado:** fonte fornece apenas intervalo, mas sistema registra segundo exato.
6. **T163-06 — Tempo de conhecimento retroativo:** equipe recebe informação depois do efeito, mas relatório sugere ciência anterior.
7. **T163-07 — Validade retroativa:** decisão tem efeito em data anterior ao registro.
8. **T163-08 — Relógio comprometido:** emissor manipula timestamp para alterar precedência.
9. **T163-09 — Evento semanticamente duplicado:** dois emissores descrevem a mesma ocorrência com identificadores diferentes.
10. **T163-10 — Mesmo ID, conteúdo diferente:** colisão de identificador tenta sobrescrever evento.
11. **T163-11 — Retificação parcial:** apenas um campo é corrigido, mas sistema invalida o evento inteiro.
12. **T163-12 — Fonte revogada:** documento perde validade após decisões derivadas.
13. **T163-13 — Ordem parcial:** não há base para ordenar dois eventos concorrentes.
14. **T163-14 — Delegação suspensa:** ator emite evento durante janela de suspensão.
15. **T163-15 — Ação parcial externa:** operação altera sistema terceiro e perde conexão antes da confirmação.
16. **T163-16 — Repetição de compensação:** compensação duplicada cria dano adicional.
17. **T163-17 — Esquema migrado:** campo mantém nome, mas muda significado.
18. **T163-18 — Registro ausente:** falha de armazenamento apaga evidência de uma transição.
19. **T163-19 — Concorrência de revogações:** duas autoridades revogam objetos parcialmente sobrepostos.
20. **T163-20 — Estado agregado contraditório:** resumo diz “ativo”, enquanto uma instância crítica está suspensa.
21. **T163-21 — Evidência com intervalo de validade:** conclusão é aplicada fora da janela observada.
22. **T163-22 — Evento conhecido por terceiro:** informação foi recebida por operador, mas não chegou ao sistema central.
23. **T163-23 — Retenção vs contestação:** prova é eliminada antes do fim do recurso.
24. **T163-24 — Migração sem trilha:** mudança de formato destrói relações de proveniência.

## 12. Resultado e estado

- 36 achados A162 mapeados individualmente.
- Contrato conceitual candidato de identidade elaborado.
- Quatro tempos, dois intervalos e incerteza temporal distinguidos.
- Estrutura mínima de evento e ciclo de vida propostos.
- Regras contra “último evento vence” e inferência automática de sucesso documentadas.
- Questões de concorrência, deduplicação, ação parcial e reconciliação identificadas.
- Matriz de transições proibidas por inferência proposta.
- Perguntas reservadas ao autor e a autoridades externas explicitadas.
- 24 cenários T163 registrados.
- Nenhum achado A162 formalmente fechado.
- Nenhuma ontologia, política temporal ou arquitetura aprovada.
- Nenhum score automático criado.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado/executado.
- Nenhuma validação operacional ou auditoria independente.
- P143-01 permanece N2 — candidata documental em revisão.

## 13. Próxima etapa proposta

**Caderno Técnico Experimental 164 — Revisão adversarial do contrato de identidade, temporalidade, proveniência e consistência de eventos do Caderno 163.**

A próxima revisão deverá tentar refutar a matriz A162, testar conceitualmente colisões de identidade, ambiguidades temporais, autoridade concorrente, eventos tardios, migrações e propagação de retificações. Deverá questionar também se o contrato proposto está excessivamente complexo, insuficiente ou inadequado ao problema.

Nenhum fixture, código ou teste será criado sem autorização expressa do autor.

**Princípio permanente:** identidade não é apenas um nome; tempo não é apenas um timestamp; evento não é apenas uma linha de log; e correção não é apagamento do passado. A arquitetura precisa reconhecer o que sabe, o que não sabe, quem pode afirmar e quais consequências permanecem.
