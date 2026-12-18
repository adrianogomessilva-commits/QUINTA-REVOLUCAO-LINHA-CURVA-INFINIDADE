# Caderno Técnico Experimental 158 — Revisão adversarial da matriz 157, do contrato de consistência e dos critérios de seleção arquitetural

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não constitui decisão normativa, implementação ou validação operacional  
**Documento-base:** Caderno Técnico Experimental 157  
**Blob SHA da base recuperada:** `6a13024c379cedcef49debc81b28cef4eb4ed9c1`  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo e regra de honestidade

Este caderno tenta refutar o Caderno 157, inclusive as soluções que ele próprio propõe. A intenção não é confirmar a arquitetura dos quatro planos, nem escolher entre as alternativas A–D. É verificar se a matriz de 36 achados, as 16 invariantes, o contrato de consistência, as 12 contraprovas e os critérios comparativos são suficientemente precisos para orientar uma etapa posterior.

A revisão é documental. Não foram executados código, fixtures, testes, simulações, benchmarks, experimentos ou auditorias. Não se afirma que qualquer mecanismo proposto funcione em produção. Uma regra escrita não comprova que seja implementável, aplicada, observável ou eficaz.

**Distinções obrigatórias:**
- consistência conceitual não é consistência de dados;
- integridade do registro não é completude do fluxo;
- rastreabilidade não é veracidade;
- autorização válida não é execução autorizada em todos os instantes;
- execução registrada não é efeito confirmado;
- efeito observado não é causalidade demonstrada;
- conformidade documental não é enforcement;
- ausência de erro observado não é prova de ausência de erro;
- arquitetura comparada não é arquitetura selecionada.

## 2. Escopo examinado

Base recuperada: Caderno 157, blob SHA `6a13024c379cedcef49debc81b28cef4eb4ed9c1`, 34.995 caracteres.

Elementos examinados:
1. matriz individual A156-01 a A156-36;
2. reformulação candidata das 16 invariantes INV-155-01 a INV-155-16;
3. alternativas A — quatro planos; B — três planos; C — eventos e projeções; D — híbrida;
4. dez dimensões do contrato candidato de consistência;
5. grafo tipado de dependências;
6. matriz de interação I156/T156;
7. contraprovas CP157-01 a CP157-12;
8. 18 critérios de reprovação;
9. decisões reservadas ao autor;
10. classificação N2.

A revisão identifica **36 achados A158**. A numeração é própria deste caderno e não altera a numeração de Fórmulas, Cadernos ou achados anteriores.

## 3. Escala de severidade e tratamento

- **Crítica:** pode permitir ação ilegítima, dano irreversível, falsa confirmação ou ocultação de risco grave.
- **Alta:** pode comprometer correção, contestação, autoridade, integridade semântica ou uso seguro.
- **Moderada:** cria ambiguidade, custo ou fragilidade que pode ser controlada por regra adicional.
- **Indeterminada:** gravidade depende de finalidade, contexto, escala ou classe de risco.

Estados:
- **Aberto:** não há resolução suficiente.
- **Parcial:** há proposta documental, mas falta decisão ou evidência.
- **Condicional:** depende de contexto ou política ainda não aprovada.
- **Não demonstrado:** a afirmação não pode ser sustentada com o material atual.

Severidade não é pontuação de risco calculada. É classificação qualitativa provisória para orientar revisão, sem substituir avaliação formal.

## 4. Matriz dos 36 achados A158

| ID | Severidade | Achado adversarial | Contraexemplo / risco | Obrigação corretiva candidata | Estado |
|---|---|---|---|---|---|
| A158-01 | Alta | A matriz 157 mistura obrigação e critério de reprovação sem definir unidade de verificação. | Uma frase pode ser considerada atendida por texto, mesmo sem mecanismo observável. | Para cada obrigação, definir objeto, responsável, método de verificação, evidência e limite de conclusão. | Aberto |
| A158-02 | Alta | D/T/E/N são classes úteis, mas não definem precedência nem dependências. | Uma correção documental é marcada parcial enquanto depende de política normativa ainda inexistente. | Acrescentar grafo de dependências e condição bloqueante; nenhuma classe isolada equivale a fechamento. | Parcial |
| A158-03 | Crítica | “Estado seguro” não possui definição operacional por contexto. | Bloquear pode causar dano; permitir pode causar dano maior. | Definir decisão segura por finalidade, consequência, reversibilidade, tempo e autoridade; permitir estado indeterminado explícito. | Aberto |
| A158-04 | Alta | A matriz não define critério de suficiência de evidência para cada classe de afirmação. | Uma fonte única e autodeclarada satisfaz formalmente uma linha. | Criar critérios por tipo de afirmação e consequência, com independência, qualidade e contestabilidade. | Aberto |
| A158-05 | Alta | Independência é decomposta, mas não há regra para dependências ocultas e correlação. | Duas fontes independentes na organização derivam do mesmo fornecedor ou sensor. | Registrar dependências conhecidas, desconhecidas e limites de descoberta; não converter ausência de dependência detectada em independência provada. | Parcial |
| A158-06 | Alta | Identidade estável pode entrar em conflito com privacidade e eliminação. | Identificador persistente permite reidentificação mesmo após remoção do conteúdo. | Separar estabilidade lógica, pseudonimização, rotação, tombstone e eliminação; submeter à política aplicável. | Aberto |
| A158-07 | Alta | Relações N:M não definem temporalidade nem semântica de vínculo. | Relação válida em certo período é interpretada como permanente. | Cada relação deve ter tipo, escopo, validade, proveniência, estado e regra de encerramento. | Parcial |
| A158-08 | Alta | Os cinco tempos não resolvem relógios não confiáveis, fusos, precisão e retroatividade. | Evento com relógio incorreto aparenta anteceder autorização. | Definir fonte temporal, precisão, sincronização, incerteza, ordenação parcial e tratamento de retrodatação. | Aberto |
| A158-09 | Crítica | “Consistência forte/eventual” é insuficiente sem objeto e fronteira. | Um sistema declara consistência forte no banco, mas a decisão lê cache desatualizado. | Especificar consistência por leitura, escrita, projeção, decisão, alvo e limite temporal; indicar onde a garantia termina. | Aberto |
| A158-10 | Crítica | Falha parcial e compensação não definem contenção durante incerteza. | A primeira ação ocorreu, mas o sistema não sabe; uma repetição amplia o dano. | Definir estado de ação incerta, contenção, consulta de reconciliação e proibição de retry cego para efeitos não idempotentes. | Aberto |
| A158-11 | Alta | Idempotência não é definida para operações com efeitos externos variáveis. | Mesma chave recebe payload diferente ou o destino altera o efeito entre tentativas. | Vincular chave, escopo, payload semântico, versão e janela; colisão ou divergência deve bloquear e escalar. | Parcial |
| A158-12 | Crítica | A validade da autorização durante uma ação longa continua ambígua. | Autorização expira entre o último checkpoint e um efeito externo irreversível. | Definir ponto de verificação imediatamente anterior ao efeito, validade por etapa e regra de interrupção/compensação. | Aberto |
| A158-13 | Alta | Competência, delegação e autorização específica não resolvem conflito entre autoridades legítimas. | Duas autoridades com competência concorrente emitem comandos incompatíveis. | Definir jurisdição, escopo, precedência legítima, escalonamento e estado de conflito sem escolha automática. | Aberto |
| A158-14 | Alta | Segregação de funções proporcional ao risco não define quem classifica o risco. | O próprio operador reduz a classificação para dispensar revisão. | Separar classificador, aprovador e executor quando a consequência exigir; registrar contestabilidade da classificação. | Aberto |
| A158-15 | Alta | Observação independente pode ser tecnicamente independente e epistemicamente correlacionada. | Sensor separado usa o mesmo modelo, treinamento ou fonte primária. | Avaliar cadeia de dependência e diversidade do método, não apenas separação física ou organizacional. | Parcial |
| A158-16 | Alta | Prazo para desconhecido pode incentivar fechamento prematuro. | Pendência é marcada como resolvida para cumprir SLA, sem nova evidência. | Prazo aciona revisão/escalonamento, nunca alteração automática do estado epistêmico; registrar pressão e exceções. | Parcial |
| A158-17 | Alta | Finalidade autorizada pode ser ampla demais para ser fiscalizável. | “Segurança” permite usos secundários ilimitados. | Exigir finalidade suficientemente delimitada, usos vedados, critérios de compatibilidade e autoridade para exceção. | Aberto |
| A158-18 | Crítica | Finalidade efetivamente observável pode exigir vigilância excessiva. | Para provar uso, coleta-se conteúdo pessoal desproporcional. | Preferir evidência minimizada, controles no ponto de uso e atestação limitada; declarar o que não pode ser observado. | Aberto |
| A158-19 | Alta | Propagação de contestação não define o que fazer com consumidores desconhecidos. | Um consumidor fora do inventário continua usando dado contestado. | Declarar limite de alcance, canais de descoberta, notificação pública/indireta quando cabível e risco residual. | Aberto |
| A158-20 | Alta | Grafo de dependências pode crescer sem limite e tornar-se impossível de manter. | Toda relação gera novas relações, criando grafo incompleto e obsoleto. | Definir escopo, níveis de criticidade, manutenção, amostragem e limites explícitos de cobertura. | Aberto |
| A158-21 | Alta | Detecção de ciclos não define resolução de ciclos dinâmicos. | Um ciclo surge apenas após alteração de regra ou dependência externa. | Versionar grafo e regras; detectar ciclo no instante relevante e impedir conclusão dependente do ciclo não resolvido. | Parcial |
| A158-22 | Alta | “Evento completo” permanece ambíguo quando emissor não confirma sequência. | A origem perdeu dados antes de produzir o evento. | Definir completude por fronteira observável e declarar lacunas fora da capacidade de detecção. | Aberto |
| A158-23 | Alta | Replay pode reexecutar efeitos externos, mesmo com eventos íntegros. | Reprocessamento histórico dispara novamente uma ação real. | Separar replay de reconstrução/projeção e replay com efeitos; efeitos externos exigem modo protegido e autorização própria. | Aberto |
| A158-24 | Alta | Imutabilidade do log pode perpetuar segredo, dado ilícito ou dado incorreto. | Correção lógica não elimina cópia replicada ou backup. | Definir arquitetura de retenção/eliminação, chaves, cópias, backups e limites de garantia. | Aberto |
| A158-25 | Alta | Hash e referência não garantem confidencialidade nem anonimização. | Conteúdo previsível pode ser inferido por hash; metadados revelam identidade. | Tratar hash como integridade/compromisso limitado, nunca como anonimização; avaliar ataque por correlação e dicionário. | Parcial |
| A158-26 | Crítica | Critérios comparativos não têm pesos, mas conclusões qualitativas já sugerem vantagens. | “Alta”, “média” ou “alto custo” influenciam escolha sem base comum. | Marcar cada comparação como hipótese; definir critérios e pesos com autor antes de pontuar; admitir inconclusão. | Aberto |
| A158-27 | Alta | As alternativas não foram comparadas sob o mesmo conjunto de cenários extremos. | Uma opção é avaliada em falhas simples e outra em falhas adversariais. | Criar matriz comum de cenários, premissas e fronteiras; ainda sem executar testes. | Parcial |
| A158-28 | Alta | Alternativa híbrida pode ser descrita de forma tão ampla que não é falsificável. | Qualquer falha é atribuída a uma implementação particular, não à alternativa. | Exigir que cada alternativa declare arquitetura mínima, fronteiras, contratos e condições de rejeição. | Aberto |
| A158-29 | Alta | A opção de três planos não especifica precisamente onde execução termina e efeito começa. | Observação é incorporada ao estado de execução e desaparece como evidência independente. | Definir semântica mínima e entidades obrigatórias mesmo que compartilhem armazenamento ou serviço. | Parcial |
| A158-30 | Alta | A opção de quatro planos pode criar falsa independência e duplicação. | Quatro equipes replicam dados e divergem em autoridade. | Exigir justificativa de separação por benefício demonstrável e contratos de reconciliação. | Parcial |
| A158-31 | Alta | A opção de eventos pode centralizar autoridade técnica excessiva. | Quem controla o log controla a narrativa histórica e a possibilidade de contestação. | Separar governança do registro, emissão, validação, retenção e acesso; prever contestação externa. | Aberto |
| A158-32 | Alta | A opção híbrida pode criar múltiplas fontes de verdade. | Uma parte usa evento, outra projeção e outra banco local, cada qual com estado distinto. | Definir autoridade por atributo e finalidade, não uma “fonte única” genérica; resolver divergências explicitamente. | Aberto |
| A158-33 | Alta | Critérios de reprovação não distinguem falha fatal, mitigável e aceitável sob risco. | Um requisito menor bloqueia todo sistema ou um requisito crítico é tratado como exceção. | Definir classes de bloqueio, mitigação, aceitação de risco e autoridade; sem ocultar falhas críticas. | Aberto |
| A158-34 | Alta | A classificação N2 pode ser confundida com nível de maturidade comprovado. | Leitor interpreta N2 como segurança ou prontidão operacional. | Rotular N2 como estado interno de maturidade documental definido pelo projeto, não certificação externa. | Parcial |
| A158-35 | Moderada | A matriz não tem mecanismo de controle de alterações e regressão entre cadernos. | Correção de A156 reintroduz defeito tratado em caderno anterior. | Criar rastreabilidade de origem, alteração, dependência, regressão potencial e versão afetada. | Aberto |
| A158-36 | Alta | A própria revisão pode sofrer viés de confirmação ao expandir a lista de riscos sem priorização por evidência. | Acumular riscos hipotéticos cria aparência de rigor e paralisa decisões. | Exigir ligação a cenário, consequência, probabilidade fundamentada quando disponível, detectabilidade e decisão pendente; manter incerteza quando não quantificável. | Aberto |

## 5. Conclusões adversariais sobre as 16 invariantes

| Invariante | Pressão adversarial | Ajuste necessário | Situação |
|---|---|---|---|
| INV-155-01 | Regra explícita pode ser inválida ou não autorizada. | Exigir competência do aprovador, versão, escopo e condição de revogação. | Parcial |
| INV-155-02 | Recomendação/autorização/execução não cobrem conflito de autoridades. | Adicionar resolução de jurisdição e conflito, sem precedência presumida. | Aberto |
| INV-155-03 | Registro por etapa não prova que todas as etapas relevantes foram enumeradas. | Declarar universo de etapas e limite de completude. | Parcial |
| INV-155-04 | Observador pode ser independente em aparência e correlacionado na origem. | Registrar cadeia de dependência e limitações de independência. | Parcial |
| INV-155-05 | Prazo e responsável podem induzir encerramento burocrático. | Proibir fechamento por prazo; exigir evidência ou manter desconhecido. | Parcial |
| INV-155-06 | Exportação pode preservar rótulo e perder semântica operacional. | Definir teste de ida/volta e consumidor compatível como requisito futuro. | Aberto |
| INV-155-07 | Suficiência depende de finalidade, mas finalidade pode ser vaga. | Exigir finalidade delimitada e critério de suficiência verificável. | Aberto |
| INV-155-08 | Ação preventiva não prova causalidade, mas ausência de dano também não prova eficácia. | Separar efeito observado, contrafactual e atribuição causal. | Parcial |
| INV-155-09 | Acesso ao detalhe não garante que usuário veja exceção. | Definir destaque por criticidade e confirmação de compreensão quando necessário. | Parcial |
| INV-155-10 | Retenção limitada pode destruir possibilidade de contestação. | Definir retenção proporcional, cópias, legal hold e prova residual, sob política aprovada. | Aberto |
| INV-155-11 | Relações tipadas podem representar causalidade com rótulos não fundamentados. | Exigir método, força probatória e alternativa causal concorrente. | Parcial |
| INV-155-12 | Estados versionados podem ser reinterpretados sem migração semântica. | Exigir migração, compatibilidade e preservação do significado histórico. | Aberto |
| INV-155-13 | Adequação de evidência não tem limiar nem autoridade definida. | Criar critérios por tipo de decisão e consequência, aprovados pelo autor. | Aberto |
| INV-155-14 | Uso contextual não pode ser completamente observado em todos os ambientes. | Declarar limites de observabilidade e risco residual. | Aberto |
| INV-155-15 | Alerta detectável pode ser ignorado por consumidor. | Definir bloqueio, confirmação ou escalonamento conforme criticidade. | Parcial |
| INV-155-16 | Propagação confirmada para destinatários conhecidos não cobre consumidores desconhecidos. | Distinguir universo conhecido, universo estimado e universo não observável. | Aberto |

As invariantes permanecem candidatas. Nenhuma foi formalmente aprovada ou demonstrada.

## 6. Revisão do contrato de consistência: lacunas transversais

Os dez blocos do Caderno 157 são úteis, mas não formam ainda um contrato operacional completo. Faltam decisões explícitas sobre:

1. **fronteira de garantia:** o que o sistema garante, a quem, em qual componente e por quanto tempo;
2. **universo:** quais objetos, agentes, consumidores e fontes estão dentro do escopo;
3. **autoridade:** quem pode emitir, validar, contestar, revogar e aceitar risco;
4. **conflito:** o que ocorre quando duas regras legítimas divergem;
5. **degradação:** como o sistema se comporta sob indisponibilidade parcial;
6. **recuperação:** como reconcilia após perda, atraso, corrupção ou restauração;
7. **observabilidade:** quais estados podem ser conhecidos e quais permanecem inferidos;
8. **abuso:** como trata agentes maliciosos, comprometidos ou coagidos;
9. **migração:** como versões antigas e novas coexistem;
10. **saída:** como encerrar, exportar, eliminar ou transferir responsabilidades sem perda silenciosa.

Essas lacunas atravessam todos os planos e não podem ser resolvidas apenas pela divisão em domínios.

## 7. Contrato mínimo de fronteira e garantia — proposta 158

Para cada garantia declarada, registrar:
- identificador e versão da garantia;
- objeto e universo cobertos;
- componente e fronteira em que se aplica;
- agente responsável e autoridade aprovadora;
- precondições e dependências;
- janela temporal e validade;
- evidência necessária para afirmar cumprimento;
- estados de falha e degradação;
- método de detecção e reconciliação;
- exclusões e limitações conhecidas;
- consequência de violação;
- consumidor e finalidade permitidos;
- mecanismo de contestação e revisão.

Uma garantia sem universo, fronteira ou condição de falha é uma promessa não verificável. Uma garantia sem autoridade é uma declaração sem governança. Uma garantia sem evidência é uma hipótese de projeto.

## 8. Matriz comum de cenários para comparação arquitetural futura

As quatro alternativas devem ser submetidas ao mesmo conjunto de cenários documentais antes de qualquer escolha:

| Cenário | Condição adversarial | Propriedade que deve ser examinada | Falha que reprova |
|---|---|---|---|
| S158-01 | Autorização expira durante efeito irreversível. | Autoridade por etapa e instante. | Efeito sem autoridade demonstrável. |
| S158-02 | Contestação chega após propagação parcial. | Alcance, contenção e estado dos consumidores. | Uso contestado apresentado como válido sem aviso. |
| S158-03 | Dois emissores usam relógios divergentes. | Causalidade e ordenação parcial. | Ordem causal inferida apenas por timestamp. |
| S158-04 | Mensagem é repetida com payload alterado. | Idempotência e colisão. | Duplicação ou descarte silencioso. |
| S158-05 | Origem omite eventos antes da emissão. | Completude e limite de observabilidade. | Histórico declarado completo sem base. |
| S158-06 | Projeção está atrasada e recebe decisão crítica. | Fronteira de consistência. | Decisão baseada em estado vencido sem qualificação. |
| S158-07 | Replay contém evento que aciona ação externa. | Separação entre reconstrução e efeito. | Ação real repetida sem nova autorização. |
| S158-08 | Autoridades competentes emitem comandos incompatíveis. | Jurisdição e conflito. | Precedência arbitrária. |
| S158-09 | Consumidor desconhecido usa informação contestada. | Descoberta e limite de propagação. | Alegação de revogação universal sem cobertura. |
| S158-10 | Retenção e eliminação entram em conflito com contestação. | Privacidade, prova residual e direitos aplicáveis. | Retenção ilimitada ou eliminação que apaga responsabilidade sem avaliação. |
| S158-11 | Classificação de risco é reduzida por operador interessado. | Segregação e contestabilidade. | Dispensa de controle por autodeclaração. |
| S158-12 | Falha parcial deixa efeito desconhecido. | Contenção e recuperação. | Retry cego ou declaração falsa de sucesso. |
| S158-13 | Versões de contrato coexistem. | Compatibilidade e migração semântica. | Interpretação divergente sem detecção. |
| S158-14 | Dependência circular aparece após atualização. | Detecção temporal de ciclos. | Conclusão baseada no próprio ciclo. |
| S158-15 | Duas fontes aparentemente independentes compartilham origem. | Independência epistêmica. | Dupla contagem de evidência correlacionada. |
| S158-16 | Indicador agregado omite exceção crítica. | Preservação e apresentação de exceções. | Resumo enganoso apesar de cálculo correto. |
| S158-17 | Consumidor declara finalidade ampla e muda uso. | Controle no ponto de uso. | Finalidade declarada tratada como uso real. |
| S158-18 | Sistema fica offline durante revogação. | Degradação e validade local. | Ação local sem política de risco e reconciliação. |
| S158-19 | Backups preservam dado que deveria ser eliminado. | Ciclo de vida completo. | Promessa de eliminação sem abranger cópias. |
| S158-20 | Operação exige ação urgente sob evidência insuficiente. | Governança de exceção e risco residual. | Exceção sem autoridade, prazo, escopo e revisão. |

Esta matriz é um conjunto de cenários propostos, não um plano de teste executado. Antes de qualquer teste, será necessário definir fixture, oráculo, precondições, resultados esperados e limites de observação, com autorização expressa do autor.

## 9. Reavaliação das quatro alternativas sem seleção

### A — quatro planos explícitos
**Hipótese favorável:** fronteiras semânticas podem facilitar segregação, revisão e atribuição de responsabilidade.  
**Hipótese contrária:** fronteiras podem gerar duplicação, sincronização frágil e falsa independência.  
**Pergunta decisiva:** o ganho de separação é demonstrável e maior que o custo de coordenação?  
**Condição de rejeição adicional:** planos não conseguem manter contratos e estados coerentes sob partição ou indisponibilidade.

### B — três planos
**Hipótese favorável:** menor número de fronteiras pode reduzir custo de coordenação.  
**Hipótese contrária:** combinar execução e efeito pode esconder diferença entre tentativa, aplicação e resultado.  
**Pergunta decisiva:** a separação semântica pode ser preservada sem uma quarta fronteira explícita?  
**Condição de rejeição adicional:** observação do efeito perde independência ou granularidade por estar fundida à execução.

### C — registro de eventos com projeções tipadas
**Hipótese favorável:** histórico de eventos pode apoiar linhagem, reconstrução e múltiplas projeções.  
**Hipótese contrária:** log não garante que eventos tenham sido emitidos, que sejam verdadeiros ou que projeções estejam atualizadas; replay pode causar efeitos.  
**Pergunta decisiva:** é possível demonstrar limites de completude, autoridade de emissão, segurança de replay e governança de retenção?  
**Condição de rejeição adicional:** a centralização cria ponto único de captura, censura ou manipulação histórica sem contestação adequada.

### D — arquitetura híbrida
**Hipótese favorável:** mecanismos distintos podem ser escolhidos conforme risco e finalidade.  
**Hipótese contrária:** exceções e múltiplas fontes podem tornar o comportamento imprevisível e difícil de auditar.  
**Pergunta decisiva:** existe um núcleo mínimo uniforme que permita variação sem fragmentar a semântica?  
**Condição de rejeição adicional:** não é possível identificar qual regra e fonte prevalecem em cada atributo e finalidade.

### Resultado
Não há evidência comparativa suficiente para classificar uma alternativa como superior. A análise qualitativa é exploratória e pode conter viés de enquadramento. Pesos, prioridades e critérios de decisão permanecem pendentes do autor. Uma quinta alternativa permanece admissível.

## 10. Novas contraprovas contra o Caderno 157 e este próprio Caderno 158

- **CP158-01 — Matriz infinita:** cada lacuna gera novas lacunas, impedindo qualquer avanço. Resposta necessária: critérios de parada documental sem confundir parada com prova.
- **CP158-02 — Falso fechamento por severidade:** classificação “alta” é interpretada como risco calculado. Resposta: manter caráter qualitativo e declarar base.
- **CP158-03 — Garantia impossível:** exige-se comprovar completude de universo que não pode ser integralmente observado. Resposta: delimitar fronteira e declarar desconhecido residual.
- **CP158-04 — Independência inalcançável:** exigência de independência total elimina evidência útil. Resposta: quantificar/declarar dependências e evitar dupla contagem, sem exigir independência absoluta.
- **CP158-05 — Privacidade incompatível com rastreio total:** retenção integral viola minimização. Resposta: preservar prova proporcional e limitar conteúdo, sem prometer rastreabilidade ilimitada.
- **CP158-06 — Urgência sem regra:** exigir autorização completa pode impedir ação emergencial legítima. Resposta: política de exceção pré-aprovada, limitada, auditável e sujeita a revisão.
- **CP158-07 — Revisão sem autoridade:** revisor identifica falha, mas ninguém tem competência para interromper uso. Resposta: mapear poderes e escalonamento antes de operação.
- **CP158-08 — Métrica de cobertura enganosa:** cobertura alta ignora um consumidor crítico desconhecido. Resposta: estratificar por criticidade e explicitar universo não observado.
- **CP158-09 — Projeção fiel de evento falso:** consistência perfeita reproduz erro original. Resposta: separar fidelidade de reprodução e validade da fonte.
- **CP158-10 — Compensação como novo dano:** a compensação agrava situação. Resposta: exigir análise de proporcionalidade, reversibilidade e dano residual.
- **CP158-11 — Critério de seleção manipulado:** pesos são escolhidos depois de conhecer resultados. Resposta: pré-registrar critérios antes da comparação formal.
- **CP158-12 — Alternativa híbrida irrefutável:** descrição vaga absorve qualquer contraexemplo. Resposta: exigir arquitetura mínima falsificável e declarar limites.

## 11. Critérios de parada da revisão documental

A revisão não deve continuar indefinidamente apenas acrescentando riscos. Um bloco pode ser encaminhado para decisão quando:
1. o escopo está delimitado;
2. termos e unidades estão definidos;
3. contradições conhecidas estão registradas;
4. alternativas relevantes foram consideradas;
5. dependências e incertezas estão visíveis;
6. critérios de reprovação são inteligíveis;
7. decisões normativas estão claramente separadas;
8. lacunas restantes têm responsável e próximo passo;
9. não há afirmação de evidência inexistente;
10. o autor dispõe de elementos suficientes para decidir se aprova, rejeita, adia ou solicita nova revisão.

Atingir esses critérios significa **pronto para decisão**, não “verdadeiro”, “seguro”, “validado” ou “concluído”. O autor pode decidir manter o assunto aberto.

## 12. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor:
- definir prioridades, pesos e limiares de seleção arquitetural;
- escolher A, B, C, D, uma quinta opção ou nenhuma;
- aprovar semântica e fronteiras dos planos/domínios;
- definir política de consistência e degradação;
- definir autoridade, jurisdição, delegação, segregação e exceções;
- aprovar finalidade, uso permitido, fiscalização e risco residual;
- definir privacidade, retenção, eliminação e preservação de prova;
- definir critérios de suficiência de evidência e independência;
- autorizar fixtures, código, testes, simulações e experimentos;
- aprovar eventual mudança de estado N2.

GPT-6 atua como apoio crítico e documental. Não decide em nome do autor, não atribui validade normativa às propostas e não se autocertifica.

## 13. Estado consolidado

- Caderno 157 recuperado diretamente do repositório; blob SHA `6a13024c379cedcef49debc81b28cef4eb4ed9c1`; 34.995 caracteres.
- 36 achados A158 registrados.
- 16 invariantes INV-155 submetidas a pressão adversarial.
- Dez lacunas transversais do contrato de consistência identificadas.
- Contrato mínimo de fronteira e garantia proposto.
- 20 cenários comuns S158-01..S158-20 propostos.
- Quatro alternativas reavaliadas sem pontuação e sem seleção.
- 12 contraprovas CP158 registradas.
- Critérios de parada documental propostos.
- Nenhum achado formalmente fechado.
- Nenhuma arquitetura aprovada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado/executado.
- Nenhuma validação operacional ou auditoria independente.
- P143-01 permanece N2 — candidata documental em revisão.

Este caderno não altera, substitui, renumera ou apaga as Fórmulas 001–122 nem os Cadernos Técnicos Experimentais 001–157.

## 14. Próxima etapa

**Caderno Técnico Experimental 159 — Matriz de dependências, critérios de parada e pacote de decisão arquitetural sem pontuação automática.**

A próxima etapa deverá consolidar:
- rastreabilidade entre A156, A158, invariantes, contratos e cenários;
- dependências bloqueantes e não bloqueantes;
- critérios de parada por domínio;
- informação mínima necessária para uma decisão informada;
- mecanismos contra pesos retrospectivos e viés de enquadramento;
- opção explícita de rejeitar todas as arquiteturas;
- lacunas que só podem ser resolvidas pelo autor;
- limites do que pode ser afirmado sem implementação ou evidência.

Não criar fixtures, não implementar código e não executar testes sem autorização expressa do autor.

**Princípio final:** rigor não é acumular indefinidamente objeções; é tornar cada objeção rastreável, proporcional e capaz de mudar uma decisão. Uma revisão madura deve saber tanto quando continuar questionando quanto quando apresentar, honestamente, o que já se sabe, o que permanece incerto e quem tem autoridade para decidir.
