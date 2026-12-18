# Caderno Técnico Experimental 164 — Revisão adversarial do contrato de identidade, temporalidade, proveniência e consistência de eventos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Documento-base:** Caderno Técnico Experimental 163  
**Blob SHA da base recuperada:** `856d10db38cc6cdd08eecf141ff79548a6e79394`  
**Natureza:** revisão adversarial documental; não é implementação, teste executado, validação operacional ou auditoria independente  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo

Este caderno procura refutar, limitar e corrigir a proposta do Caderno 163. A pergunta central não é se o contrato parece completo, mas em que circunstâncias ele falha, produz efeitos contraditórios, exige dados excessivos, concentra autoridade ou torna impossível uma operação legítima.

A revisão examina:
- identidade lógica, de instância, versão, representação e execução;
- quatro tempos e dois intervalos;
- proveniência e autoridade;
- eventos concorrentes, duplicados, tardios e corrigidos;
- propagação de retificações;
- privacidade, retenção e minimização;
- complexidade e custo de governança;
- alternativas mais simples e condições em que a proposta deve ser rejeitada.

A análise é documental e conceitual. Os cenários abaixo não foram executados. Não se afirma que a arquitetura esteja implementada, segura, completa ou validada.

As Fórmulas 001–122 e os Cadernos Técnicos 001–163 permanecem preservados, sem apagamento, substituição ou renumeração. O Caderno 163 foi recuperado com blob SHA `856d10db38cc6cdd08eecf141ff79548a6e79394` e 25.845 caracteres.

## 2. Método adversarial e classes

Cada achado A164 representa uma hipótese de falha ou insuficiência que precisa ser investigada. A classificação de tratamento usa:

- **TD:** correção ou distinção documental proposta;
- **PT:** tratamento parcial; resta lacuna;
- **PA:** decisão reservada ao autor;
- **EF:** exige evidência futura;
- **IT:** exige implementação e testes futuros;
- **EX:** depende de autoridade externa, direitos ou competência;
- **AB:** permanece aberto.

As classes podem coexistir. Nenhuma equivale a fechamento formal. Um contraexemplo conceitual pode demonstrar que uma regra é insuficiente em determinado caso, mas não prova a frequência nem a ocorrência real do problema.

## 3. Achados adversariais A164-01..A164-36

| ID | Falha ou contraexemplo | Consequência potencial | Tratamento / condição |
|---|---|---|---|
| A164-01 | **Identidade excessivamente fragmentada:** cinco identidades e identificadores auxiliares podem criar mais entidades do que o domínio precisa. | Custo de conciliação, inconsistência entre IDs e falsa precisão ontológica. | PT / PA / IT / AB — justificar cada identidade por necessidade demonstrável; comparar modelo reduzido. |
| A164-02 | **Identidade lógica instável:** significado do objeto muda gradualmente sem um instante claro de ruptura. | Versões artificiais ou continuidade enganosa. | PT / EF / PA / AB — admitir transição gradual, intervalo e dissenso; não impor corte arbitrário. |
| A164-03 | **Colisão de identificador entre sistemas:** IDs localmente únicos colidem quando registros são federados. | Associação indevida de evidências, permissões ou eventos. | PT / IT / AB — escopo de emissor/namespace, resolução de colisão e preservação dos originais. |
| A164-04 | **Fusão irreversível:** conciliação de duas identidades elimina a possibilidade de desfazer a associação. | Proveniência e direitos vinculados ao registro errado. | TD / IT / EX / AB — fusão deve ser relação reversível ou retificável, com trilha e limites. |
| A164-05 | **Divisão com herança ambígua:** propriedades e autorizações são herdadas por sucessores sem critério explícito. | Permissão ou obrigação passa a objeto indevido. | PT / PA / EX / IT / AB — herança campo a campo, não por cópia integral. |
| A164-06 | **Representação confundida com fonte:** exportação autenticada é tratada como registro originário. | Cópia ganha autoridade que não possui. | TD / IT / AB — declarar papel de cada representação e cadeia de custódia. |
| A164-07 | **Hash tomado como verdade:** integridade criptográfica é interpretada como veracidade ou legitimidade. | Conteúdo falso, mas íntegro, é aceito. | TD / EF / IT / AB — separar integridade, autenticidade, confiabilidade e verdade factual. |
| A164-08 | **Identidade de execução instável:** repetição legítima da mesma ação gera IDs distintos ou duas ações compartilham um ID. | Deduplicação falha ou bloqueia ação legítima. | PT / IT / AB — definir unidade de tentativa, comando e efeito por domínio. |
| A164-09 | **Quatro tempos sem semântica operacional:** ocorrência, registro, conhecimento e validade podem se sobrepor ou ser usados como sinônimos. | Campos redundantes e interpretação inconsistente. | PT / PA / IT / AB — manter apenas dimensões com uso demonstrável; glossário por tipo de evento. |
| A164-10 | **Conhecimento coletivo antropomorfizado:** “o sistema sabia” sem definir pessoa, função, canal ou disponibilidade. | Responsabilidade atribuída incorretamente. | TD / EX / EF / AB — granularidade de conhecimento, acesso e dever de encaminhamento definidos por contexto. |
| A164-11 | **Precisão temporal falsa:** timestamp de alta resolução é produzido a partir de fonte imprecisa. | Ordenação e causalidade fabricadas. | TD / IT / EF / AB — precisão declarada não pode exceder a evidência. |
| A164-12 | **Relógio confiável presumido:** fonte temporal autenticada é comprometida, atrasada ou mal configurada. | Eventos parecem válidos e ordenados incorretamente. | PT / EF / IT / AB — confiança temporal contextual, monitoramento e possibilidade de revogação. |
| A164-13 | **Intervalos incompatíveis:** duas fontes descrevem períodos sobrepostos com calendários, fusos ou convenções diferentes. | Falso conflito ou falsa compatibilidade. | PT / EF / IT / AB — normalização preserva formato original, fuso, calendário e incerteza. |
| A164-14 | **Retroatividade sem limite:** evento retroativo altera conclusões e efeitos passados sem controle de alcance. | Reescrita do passado e injustiça retrospectiva. | PT / PA / EX / AB — separar validade declarada, reconhecimento posterior e efeitos jurídicos/operacionais. |
| A164-15 | **Ordem parcial convertida em total:** sistema força ordenação arbitrária para simplificar processamento. | Causalidade falsa e precedência indevida. | TD / IT / AB — manter incomparabilidade quando não há evidência suficiente. |
| A164-16 | **Tempo de aplicabilidade sem domínio:** conclusão é reutilizada em contexto novo por período aparentemente válido. | Generalização temporal e contextual indevida. | PT / PA / EF / AB — validade temporal não substitui validade contextual. |
| A164-17 | **Proveniência circular:** uma fonte cita outra que, direta ou indiretamente, depende da primeira. | Aparente múltipla confirmação sem independência real. | PT / EF / IT / AB — grafo de linhagem e dependência comum; não contar cópias como fontes independentes. |
| A164-18 | **Autoridade autodeclarada:** evento contém campo de papel/autoridade sem prova de competência. | Ação aceita por alegação do próprio emissor. | TD / EX / IT / AB — verificar credencial, escopo, delegação e validade por fonte competente. |
| A164-19 | **Autoridade correta, finalidade errada:** ator tem competência geral, mas usa dado/ação para finalidade não autorizada. | Desvio de finalidade e violação de direitos. | PT / EX / IT / AB — autorização vinculada a finalidade e contexto, não apenas identidade. |
| A164-20 | **Revogação retroativa ambígua:** não se sabe se revogação invalida atos anteriores, atos futuros ou ambos. | Reversão excessiva ou preservação indevida de efeitos. | PA / EX / EF / AB — política depende da autoridade e do regime aplicável. |
| A164-21 | **Evento recebido, mas não aplicado:** interface apresenta registro como fato consumado apesar de falha de processamento. | Usuário toma decisão com estado incorreto. | TD / IT / AB — distinguir recebimento, aceitação, aplicação e confirmação em cada visualização. |
| A164-22 | **Evento aplicado, confirmação perdida:** sistema externo executa ação, mas a confirmação não chega. | Repetição pode duplicar efeitos; ausência pode ocultar dano. | PT / IT / EF / AB — estado indeterminado e reconciliação específica por ação. |
| A164-23 | **Retificação em cascata ilimitada:** uma correção propaga reaberturas a objetos sem dependência material. | Tempestade de invalidação, indisponibilidade e fadiga de revisão. | PT / IT / AB — alcance causal, relevância e limites de propagação explicitados; nunca omitir dependência desconhecida. |
| A164-24 | **Retificação incompleta:** correção de fonte não alcança cópias, caches, relatórios ou decisões externas. | Sistemas apresentam versões incompatíveis. | PT / IT / EX / AB — mapa de destinos e confirmação; declarar limites de propagação. |
| A164-25 | **Correção maliciosa:** agente autorizado ou comprometido retifica registro válido sem fundamento suficiente. | História legítima é contaminada. | PT / EX / IT / AB — revisão proporcional, contestação, trilha e segregação de funções. |
| A164-26 | **Retenção ilimitada por auditabilidade:** preservação de histórico acumula dados pessoais e segredos. | Exposição, risco de abuso e conflito com direitos de eliminação. | PA / EX / IT / AB — minimização, retenção diferenciada e prova de integridade sem guardar conteúdo desnecessário. |
| A164-27 | **Minimização destrói explicabilidade:** eliminação de contexto torna impossível verificar alegações ou contestar decisões. | Responsabilização e recurso prejudicados. | PA / EX / AB — equilíbrio legítimo entre minimização, defesa, retenção e prova. |
| A164-28 | **Metadados revelam segredos:** mesmo sem conteúdo, horários, relações e frequência identificam pessoas ou operações. | Inferência sensível e vigilância indireta. | EF / IT / EX / AB — análise de risco de metadados e acesso mínimo. |
| A164-29 | **Vocabulário de estados cresce sem limite:** cada exceção gera um novo estado global. | Máquina de estados incompreensível e manutenção inviável. | PT / PA / IT / AB — preferir dimensões ortogonais e estados locais tipados; medir custo real. |
| A164-30 | **Estados ortogonais também explodem:** combinações de dimensões produzem espaço combinatório enorme. | Transições não especificadas e estados impossíveis. | PT / IT / AB — invariantes, restrições de combinação e estados derivados explicitamente definidos. |
| A164-31 | **Bloqueio por incerteza universal:** qualquer desconhecido impede toda operação. | Paralisia, dano por omissão e perda de capacidade de reparação. | PA / EF / IT / AB — decisão proporcional por risco, reversibilidade e ação limitada; sem permissividade automática. |
| A164-32 | **Exceção por urgência vira caminho normal:** contingência é reutilizada sem expiração ou revisão. | Bypass permanente de salvaguardas. | PA / EX / IT / AB — escopo, prazo, justificativa, monitoramento e encerramento autorizados. |
| A164-33 | **Custo de observabilidade ignorado:** registrar todos os tempos, vínculos e estados é caro ou tecnicamente impossível. | Dados incompletos, baixa qualidade e falsa conformidade. | EF / IT / PA / AB — orçamento de observabilidade e requisitos mínimos por criticidade. |
| A164-34 | **Falha da própria taxonomia:** objeto, evento ou evidência não cabe nas categorias predefinidas. | Dados são forçados a categorias erradas. | TD / PA / AB — extensão, categoria desconhecida e contestação ontológica sem punição. |
| A164-35 | **Falsa independência do revisor:** revisão usa os mesmos pressupostos, dados e critérios da proposta. | Confirmação circular. | EF / EX / AB — declarar dependências, buscar crítica independente quando apropriado e preservar dissenso. |
| A164-36 | **Critério de conclusão autorreferente:** o documento declara suficiente a própria lista de critérios que criou. | Fechamento por desenho, não por evidência. | TD / PA / EF / AB — critério externo ou contestável, escopo explícito e nenhum fechamento automático. |

## 4. Contraexemplos combinatórios

Os cenários seguintes mostram que falhas não ocorrem isoladamente. São construções conceituais para orientar futuras especificações e testes; não são execuções.

### T164-01 — Identidade fundida + autorização herdada + evento retroativo
Dois objetos são fundidos; uma autorização de um deles é herdada; depois chega evento retroativo que altera o período de validade. A arquitetura pode associar autorização ao objeto errado e reescrever decisões passadas.

**Perguntas:** qual objeto recebeu autorização? A fusão tem efeito retroativo? Quem pode decidir? Quais efeitos não podem ser desfeitos?

### T164-02 — Relógio comprometido + fontes correlacionadas + precedência
Três registros parecem confirmar uma sequência, mas compartilham a mesma fonte temporal comprometida. A multiplicidade de registros cria falsa independência.

**Perguntas:** a evidência temporal é realmente independente? O sistema reconhece origem comum? A ordem deve permanecer desconhecida?

### T164-03 — Retificação + cache + ação externa já executada
Uma fonte é corrigida; o relatório central é atualizado, mas cache e sistema externo mantêm o dado antigo. A retificação parece completa sem ser.

**Perguntas:** quais destinatários receberam a correção? O efeito externo é reversível? Quem confirma a reconciliação?

### T164-04 — Minimização + contestação + retenção legal
Uma política elimina metadados para proteger privacidade, mas o titular precisa contestar uma decisão. Uma obrigação legal de retenção pode coexistir com minimização.

**Perguntas:** qual dado é indispensável à defesa? Quem decide retenção? É possível preservar prova de integridade sem preservar conteúdo excessivo?

### T164-05 — Estado ortogonal + exceção urgente + autoridade expirada
O sistema apresenta autorização ativa em uma dimensão, mas a delegação expirou; uma exceção de emergência permite ação limitada e depois não é encerrada.

**Perguntas:** qual combinação é inválida? Quem monitora a expiração? Como a exceção termina sem depender do mesmo ator?

### T164-06 — Evento duplicado + confirmação perdida + compensação
Uma ação externa pode ter ocorrido duas vezes; a confirmação não chega; uma compensação é emitida e também fica sem confirmação.

**Perguntas:** quantos efeitos ocorreram? A compensação duplicou dano? Qual estado deve ser exibido enquanto a realidade externa é desconhecida?

### T164-07 — Identidade dividida + dependência transitiva + evidência revogada
Um objeto é dividido em dois, uma evidência comum é revogada e uma conclusão derivada foi aplicada a ambos. Propagação indiscriminada pode invalidar demais; propagação incompleta pode invalidar de menos.

**Perguntas:** quais conclusões dependem de qual parte da evidência? A divisão alterou o escopo da conclusão?

### T164-08 — Taxonomia fechada + evento novo + bloqueio universal
Um evento não cabe no esquema; o sistema o marca inválido e bloqueia todas as operações, inclusive uma ação segura de contenção.

**Perguntas:** existe canal para evento desconhecido? É possível contenção limitada sem atribuir significado falso? Quem revisa a categoria?

### T164-09 — Revisor dependente + dados incompletos + critério autorreferente
O mesmo grupo define os critérios, seleciona as fontes e declara a revisão suficiente. Uma lacuna de evidência é interpretada como ausência de falha.

**Perguntas:** qual crítica externa é necessária? O que permanece desconhecido? Como registrar conflito de interesse?

### T164-10 — Migração semântica + ordem parcial + revogação concorrente
Uma mudança de esquema ocorre enquanto duas autoridades emitem revogações com escopos parcialmente sobrepostos, e não há ordem temporal confiável.

**Perguntas:** que estado pode ser afirmado? Qual parte deve ficar em disputa? Que ação limitada é segura, se alguma?

## 5. Crítica de complexidade: o contrato pode estar grande demais?

O Caderno 163 lista até vinte campos de evento, cinco dimensões de identidade, seis noções temporais e múltiplos estados. Essa estrutura pode ser apropriada para contextos críticos, mas inadequada como requisito universal.

A revisão propõe três níveis de registro, ainda sem aprovação:

| Nível | Aplicação candidata | Conteúdo mínimo |
|---|---|---|
| L0 — essencial | Eventos simples, reversíveis e de baixo impacto | Identificador no escopo, tipo, emissor/origem, tempo disponível, objeto, resultado e incertezas essenciais. |
| L1 — controlado | Ações com dependências, permissões ou efeitos moderados | L0 + versão, escopo, autoridade, proveniência, pré-condições, confirmação e trilha de correção. |
| L2 — crítico | Ações irreversíveis, alto impacto ou direitos de terceiros | L1 + tempos diferenciados quando necessários, dependências, concorrência, contestação, efeitos parciais, retenção e reconciliação detalhadas. |

A classificação por nível não pode ser automática apenas por nome do sistema. Deve considerar impacto, reversibilidade, exposição, terceiros, incerteza e consequências da falha.

**Risco inverso:** simplificar demais o nível essencial pode eliminar campos indispensáveis. Cada nível exige justificativa de suficiência e mecanismo de escalonamento quando o risco muda.

## 6. Modelo mínimo de estado sem explosão combinatória

A arquitetura de estados ortogonais reduz alguns conflitos, mas pode gerar um produto cartesiano enorme. Proposta de distinções:

- **estado registrado:** o que consta nos registros;
- **estado observado:** o que uma fonte observou e em qual janela;
- **estado inferido:** conclusão derivada, com premissas;
- **estado autorizado:** o que está permitido por autoridade válida;
- **estado executado:** o que se sabe sobre a ação;
- **estado de uso:** o que pode ser apresentado, reutilizado ou exportado.

Esses estados não devem ser fundidos em um único rótulo “status”. Porém, nem todo objeto precisa de todos os eixos. O esquema deve declarar quais dimensões se aplicam, quais não se aplicam e por quê.

### 6.1 Combinações que não podem ser presumidas

- autorizado ≠ executado;
- executado ≠ confirmado;
- registrado ≠ observado;
- observado ≠ verdadeiro;
- íntegro ≠ autêntico;
- autêntico ≠ legítimo;
- válido temporalmente ≠ aplicável ao contexto;
- revogado ≠ inexistente;
- desconhecido ≠ falso;
- não aplicável ≠ ausente;
- bloqueado ≠ concluído;
- contestado ≠ automaticamente inválido.

### 6.2 Regra de contenção proporcional

A incerteza deve impedir apenas as conclusões ou ações cuja segurança dependa daquela informação, quando for possível delimitar esse alcance. Se não for possível delimitar, o sistema deve registrar a incerteza e aplicar a contenção proporcional determinada pelo risco e pela autoridade competente. Não há autorização geral para continuar nem regra universal de paralisia.

## 7. Revisão da propagação de retificações

A retificação não deve ser nem local por padrão nem global por padrão.

Cada dependência candidata precisa declarar:
1. qual alegação deriva de qual fonte;
2. se a relação é direta ou indireta;
3. qual campo/intervalo/escopo é afetado;
4. se a alteração muda fato, interpretação, validade ou autorização;
5. se o efeito já foi executado externamente;
6. se o impacto é conhecido, provável ou desconhecido;
7. quem tem competência para reabrir ou corrigir a decisão.

Uma propagação pode gerar quatro resultados distintos:
- **revisar:** a conclusão deve ser reexaminada;
- **suspender uso:** não reutilizar enquanto houver incerteza material;
- **invalidar derivação:** a conclusão perdeu fundamento;
- **notificar:** há destinatários ou efeitos externos a considerar.

Esses resultados não são equivalentes. Notificar não corrige automaticamente; revisar não implica invalidar; suspender uso não apaga histórico; invalidar derivação não reverte efeitos externos.

## 8. Matriz de dependências adversariais

| Dependência | Erro de tipagem possível | Pergunta de controle |
|---|---|---|
| Identidade → autorização | Dependência semântica tratada como herança automática | A autorização nomeia a mesma instância, escopo e período? |
| Tempo → precedência | Timestamp tratado como causalidade | Existe prova de ordem causal ou apenas horário de registro? |
| Fonte → conclusão | Cópias tratadas como evidências independentes | As fontes compartilham origem, método ou erro comum? |
| Evento → estado | Recebimento tratado como aplicação | O efeito foi aplicado e confirmado? |
| Correção → derivação | Relação de referência tratada como dependência material | A correção muda premissa necessária à conclusão? |
| Autoridade → finalidade | Credencial tratada como autorização irrestrita | A finalidade específica foi autorizada? |
| Revogação → passado | Revogação atual tratada como invalidação retroativa universal | Qual regime e período a autoridade alcança? |
| Retenção → auditoria | Preservação integral tratada como obrigação absoluta | Que evidência mínima precisa sobreviver e por quanto tempo? |
| Estado → operação | Estado desconhecido tratado como bloqueio total ou permissão | Qual ação limitada é segura e autorizada? |
| Revisão → fechamento | Documento revisado tratado como evidência de suficiência | Quem contestou critérios e fontes? |

## 9. Decisões reservadas e limites de competência

### 9.1 Reservadas ao autor

- finalidade e limites fundamentais da arquitetura;
- ontologia final e significado dos conceitos próprios;
- aceitação ou rejeição dos níveis L0/L1/L2;
- política geral de exceção, contenção e risco residual;
- critérios de encerramento documental do projeto;
- escolha entre alternativas arquiteturais.

### 9.2 Dependentes de autoridade externa

- legitimidade de credenciais e delegações em cada organização;
- obrigações legais de retenção, eliminação e acesso;
- direitos de pessoas afetadas e mecanismos de recurso;
- autorização para agir em sistemas de terceiros;
- requisitos regulatórios e setoriais;
- independência e competência de auditorias externas.

### 9.3 Limite do GPT-6

O assistente pode identificar inconsistências, propor alternativas e organizar evidências. Não pode conceder autoridade, declarar legitimidade jurídica, certificar segurança, representar terceiros afetados ou aprovar decisões normativas em nome do autor.

## 10. Critérios revisados de parada e reabertura

### 10.1 Parada local, não aprovação global

Uma questão pode ser delimitada para uma versão, objeto, período e finalidade sem que a arquitetura inteira seja considerada completa. A parada deve registrar:
- pergunta específica;
- escopo e exclusões;
- evidências examinadas;
- incertezas remanescentes;
- contraexemplos não resolvidos;
- decisão e autoridade responsável;
- condições de reabertura;
- consequências de uso indevido da conclusão.

### 10.2 Reabertura obrigatória

- evidência de origem comum não identificada;
- mudança de semântica, esquema ou identidade;
- conflito de autoridade ou finalidade;
- evento tardio material;
- retificação ou revogação;
- divergência entre registro e efeito externo;
- novo grupo afetado ou dano residual;
- descoberta de retenção ou exposição indevida;
- contraexemplo que invalide premissa central.

### 10.3 Não reabrir sem motivo não significa encerrar para sempre

Uma questão pode permanecer historicamente delimitada e ainda assim reabrir diante de nova evidência. O custo de revisão deve ser ponderado, mas não pode servir para ocultar risco material. O encerramento documental não extingue direitos de contestação nem obrigações externas.

## 11. Plano de investigação futura

Antes de qualquer implementação:
1. o autor decide se o modelo de níveis de registro é aceitável como hipótese de trabalho;
2. definir um domínio e um caso de uso limitado;
3. escolher objetos e eventos representativos sem dados pessoais desnecessários;
4. formalizar semântica de identidade, tempo e autoridade apenas para esse domínio;
5. especificar invariantes e resultados esperados;
6. submeter a especificação a revisão independente quando apropriado;
7. somente mediante autorização expressa, criar fixtures e testes;
8. registrar resultados, falhas, limitações e reprodutibilidade;
9. não extrapolar resultados de um domínio para a arquitetura global.

Este plano não autoriza por si só a implementação ou execução de testes.

## 12. Resultado e estado

- Caderno 163 submetido a revisão adversarial.
- 36 achados A164-01..A164-36 registrados.
- Dez cenários combinatórios T164-01..T164-10 descritos.
- Cinco dimensões de identidade questionadas quanto à necessidade.
- Modelo de quatro tempos e dois intervalos questionado quanto à semântica e ao custo.
- Riscos de proveniência circular, autoridade autodeclarada, retroatividade e falsa independência identificados.
- Propagação de retificações diferenciada em revisão, suspensão de uso, invalidação e notificação.
- Níveis L0/L1/L2 propostos apenas como hipótese de simplificação proporcional.
- Explosão combinatória de estados e bloqueio universal questionados.
- Nenhum achado A164 formalmente fechado.
- Nenhuma arquitetura, ontologia, taxonomia ou política aprovada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado/executado.
- Nenhuma validação operacional ou auditoria independente.
- Fórmulas 001–122 e Cadernos Técnicos 001–163 preservados, sem renumeração.

## 13. Próxima etapa proposta

**Caderno Técnico Experimental 165 — Matriz de resolução dos achados A164, comparação de modelos mínimos e contrato de propagação proporcional de correções.**

A próxima etapa deverá mapear individualmente os 36 achados, comparar o contrato completo com modelos reduzidos, identificar o que é invariável e o que depende do domínio, e propor critérios para evitar tanto a propagação insuficiente quanto a invalidação em cascata. Nenhuma alternativa será escolhida automaticamente.

**Princípio permanente:** a arquitetura deve conseguir corrigir seus erros sem transformar toda incerteza em paralisia, toda autoridade em permissão irrestrita, toda correção em apagamento e toda complexidade em sinal de inteligência.
