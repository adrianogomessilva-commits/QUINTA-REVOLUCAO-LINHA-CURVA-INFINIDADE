# Caderno Técnico Experimental 170 — Revisão adversarial do C169-MIC, das alternativas e das regras de consistência

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Autor, criador e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Documento de entrada:** Caderno Técnico Experimental 169  
**Blob SHA de entrada conferido:** `591cfe5dff5085124799821975a017d5b664e176`  
**Natureza:** revisão adversarial documental, sem implementação  
**Estado:** N2 — proposta documental em revisão; nenhuma arquitetura aprovada

---

## 1. Objetivo, método e limites

Este caderno submete a proposta C169-MIC, as cinco alternativas arquiteturais A–E e as regras MIC-R1..MIC-R10 a uma revisão adversarial. O propósito é encontrar condições em que o contrato falha, induz inferências indevidas, exige informação impossível, cria riscos novos ou se torna desproporcional.

A revisão é documental. Os cenários são contraprovas conceituais, não fixtures nem testes executados. Não foram criados código, dados sintéticos, fixtures, testes automatizados, simulações, benchmarks ou experimentos. Não houve validação operacional nem auditoria independente.

### 1.1 Escala qualitativa de severidade

- **Crítica:** pode permitir ação não autorizada, dano grave, falsa declaração de conclusão ou perda de direito relevante.
- **Alta:** pode comprometer materialmente identidade, validade, evidência, cobertura, privacidade ou reconciliação.
- **Média:** pode produzir inconsistência localizada, custo excessivo ou interpretação ambígua com mitigação possível.
- **Baixa:** fragilidade de clareza, manutenção ou ergonomia sem dano material demonstrado isoladamente.

A severidade é uma avaliação argumentativa preliminar, dependente do domínio. Não é pontuação, probabilidade calculada, ranking automático nem conclusão sobre sistema implementado.

### 1.2 Estados de tratamento usados

- **OPEN:** insuficiência conceitual não resolvida.
- **P-DOC:** correção documental candidata, ainda incompleta.
- **EVID:** depende de evidência ou conhecimento do domínio.
- **AUTH:** depende de decisão do autor ou autoridade legítima.
- **IMPL/TEST:** depende de implementação e verificação futura.
- **PRIV/LEGAL:** depende de análise de privacidade, direitos ou legislação aplicável.

Um achado pode ter várias dependências. Nenhum achado é fechado apenas por ter sido descrito neste caderno.

## 2. Leitura crítica do C169-MIC

O Caderno 169 propõe 14 referências/campos e dez regras de consistência, além de separar núcleo e extensões. A direção geral preserva distinções importantes, mas a proposta ainda não determina, de modo suficiente, a semântica dos campos, a cardinalidade, a temporalidade, a relação entre registros e a autoridade sobre transições.

O risco mais importante não é simplesmente faltar um campo. É que o nome de um campo pareça oferecer uma garantia que seu conteúdo não consegue sustentar. Um identificador não prova identidade; uma referência de evidência não prova autenticidade; uma referência de autoridade não prova competência; uma data não prova atualidade; um estado não prova que o efeito ocorreu.

### 2.1 Questões estruturais preliminares

1. **Referência versus entidade:** o sufixo `_ref` não esclarece se o valor aponta para registro interno, identificador externo, conteúdo imutável, consulta dinâmica ou endereço mutável.
2. **Cardinalidade:** campos descritos no singular podem representar conjuntos, relações muitos-para-muitos ou históricos versionados.
3. **Obrigatoriedade:** “campo mínimo” e “pode ser omitido” coexistem sem uma regra formal de presença, ausência justificada e inaplicabilidade.
4. **Temporalidade:** `validity_context` não separa validade da evidência, do objeto, da autorização, da relação, do destino e da conclusão.
5. **Estados:** `outcome_state` agrega resultado epistêmico, contestação e aplicabilidade, categorias que podem coexistir em vez de serem alternativas mutuamente exclusivas.
6. **Autoridade:** `authority_ref` identifica uma referência, mas não especifica escopo de competência, delegação, vigência, conflito ou revogação.
7. **Proveniência:** `provenance_ref` pode apontar para o próprio registro, criando circularidade ou uma cadeia que termina em declaração não verificável.
8. **Extensões:** a separação modular não define compatibilidade, dependências obrigatórias, migração, conflitos de vocabulário ou comportamento diante de módulo desconhecido.

## 3. Achados adversariais A170

### A170-01 — Identificador tratado como identidade
- **Seção/campo:** C169 §4.1, `case_ref`, `object_ref`, `version_ref`.
- **Severidade:** Alta.
- **Condição:** dois registros compartilham identificador por colisão, reutilização, erro de migração ou namespace não declarado.
- **Impacto:** fusão indevida de casos ou objetos; conclusões podem ser atribuídas ao alvo errado.
- **Correção candidata:** declarar namespace, emissor, escopo de unicidade, ciclo de vida, possibilidade de alias e política de colisão; distinguir identificador de evidência de identidade.
- **Limites/dependências:** ontologia e decisão autoral; EVID; IMPL/TEST. Não escolher algoritmo ou padrão de identificador aqui.

### A170-02 — Cardinalidade singular incompatível com casos compostos
- **Seção/campo:** C169 §4.1, `object_ref`, `version_ref`, `representation_ref`.
- **Severidade:** Alta.
- **Condição:** um caso envolve múltiplos objetos, versões e representações com relações cruzadas.
- **Impacto:** perda de associação, falsa uniformidade e ambiguidade sobre qual versão sustenta cada resultado.
- **Correção candidata:** modelar relações explícitas e cardinalidades, preservando unidade de análise e subunidades.
- **Limites/dependências:** decisão autoral e ontologia do domínio; EVID; futura validação de esquema.

### A170-03 — Referência mutável altera retrospectivamente o significado
- **Seção/campo:** C169 §4.1, todos os campos `*_ref`.
- **Severidade:** Alta.
- **Condição:** a referência aponta para um recurso cujo conteúdo ou resolução muda ao longo do tempo.
- **Impacto:** uma reconstrução histórica recupera conteúdo diferente daquele originalmente examinado.
- **Correção candidata:** registrar tipo de referência, versão resolvida, instante de resolução e, quando apropriado, prova de integridade e cópia mínima permitida.
- **Limites/dependências:** EVID e PRIV/LEGAL; hash não prova autoria, veracidade ou legitimidade.

### A170-04 — Versão observada, aplicável e autorizada continuam subespecificadas
- **Seção/campo:** C169 §4.1, `version_ref`; MIC-R2/MIC-R3.
- **Severidade:** Alta.
- **Condição:** a versão mais recente não é a versão aplicável ou uma versão foi formalmente revogada para determinado uso.
- **Impacto:** aplicação de conteúdo atual, porém inadequado, ou uso de versão antiga sem justificativa.
- **Correção candidata:** separar versão observada, versão selecionada, versão autorizada e versão efetivamente usada, com razões e validade contextual.
- **Limites/dependências:** semântica específica do domínio; autoridade; evidência de versão.

### A170-05 — Finalidade declarada diverge do uso efetivo
- **Seção/campo:** C169 §4.1, `purpose_scope`; MIC-R1/MIC-R5.
- **Severidade:** Crítica.
- **Condição:** o contexto é reutilizado para finalidade diferente da declarada ou transferido a consumidor não previsto.
- **Impacto:** decisão fora do escopo, violação de direitos e falsa aparência de autorização.
- **Correção candidata:** vincular permissões e restrições ao uso concreto, registrar mudanças de finalidade e exigir reavaliação antes de reutilização material.
- **Limites/dependências:** AUTH e PRIV/LEGAL; monitoramento do uso real pode ser tecnicamente impossível.

### A170-06 — Escopo é descrito, mas não delimitado de forma decidível
- **Seção/campo:** C169 §4.1, `purpose_scope`, `relation_scope`; MIC-R1.
- **Severidade:** Alta.
- **Condição:** termos como “relacionado”, “afetado” ou “relevante” não possuem critério de inclusão, exclusão e fronteira.
- **Impacto:** universos diferentes são apresentados como se fossem o mesmo escopo.
- **Correção candidata:** registrar critérios de inclusão/exclusão, unidade, fronteira, versão do critério e casos indeterminados.
- **Limites/dependências:** definição autoral e conhecimento de domínio; não há universalização semântica.

### A170-07 — Relação sem direção, tipo ou contexto
- **Seção/campo:** C169 §4.1, `relation_scope`.
- **Severidade:** Alta.
- **Condição:** relação é registrada sem distinguir origem/destino, tipo, direção, período ou contexto.
- **Impacto:** inferência de transitividade, simetria ou causalidade que não foi demonstrada.
- **Correção candidata:** tipar relações e declarar propriedades válidas apenas quando justificadas; manter relação desconhecida distinta de inexistente.
- **Limites/dependências:** ontologia específica e evidência; nenhuma propriedade matemática é assumida universalmente.

### A170-08 — Universo de destinos confundido com universo de impacto
- **Seção/campo:** C169 §4.1, `universe_ref`; CP169-03/14/18.
- **Severidade:** Crítica.
- **Condição:** o inventário de destinos conhecidos é tratado como lista completa de todos os afetados.
- **Impacto:** terceiros indiretos e destinos não descobertos desaparecem da conclusão.
- **Correção candidata:** distinguir universo observado, universo elegível, universo esperado e universo de impacto potencial; declarar método, limites e descoberta tardia.
- **Limites/dependências:** EVID; direitos de terceiros e AUTH; completude absoluta pode ser impossível.

### A170-09 — Denominador de cobertura não é estável
- **Seção/campo:** C169 §4.1, `universe_ref`; MIC-R6.
- **Severidade:** Alta.
- **Condição:** o universo muda durante a avaliação ou após o fechamento, sem preservar snapshots comparáveis.
- **Impacto:** percentuais ou declarações de cobertura deixam de ser interpretáveis e podem melhorar artificialmente.
- **Correção candidata:** versionar universo e denominador, instante de corte, critérios de entrada/saída e impacto de alterações.
- **Limites/dependências:** inventário e evidência temporal; não converter cobertura parcial em suficiência.

### A170-10 — Validade multidimensional reduzida a intervalo
- **Seção/campo:** C169 §4.1, `validity_context`; MIC-R3.
- **Severidade:** Alta.
- **Condição:** uma evidência é válida num período, mas a autorização, relação ou decisão deixa de valer por evento contextual.
- **Impacto:** conclusão aparece vigente apenas porque seu intervalo cronológico não terminou.
- **Correção candidata:** distinguir dimensões de validade e eventos de revogação, suspensão ou mudança contextual.
- **Limites/dependências:** EVID/AUTH; não criar um relógio universal de validade.

### A170-11 — Ausência de informação permanece ambígua
- **Seção/campo:** C169 §4.1 e §4.2, omissão de campos; MIC-R4.
- **Severidade:** Alta.
- **Condição:** campo omitido pode significar não coletado, desconhecido, inacessível, recusado, não aplicável ou perdido.
- **Impacto:** consumidores inferem indevidamente ausência, exclusão ou sucesso.
- **Correção candidata:** vocabulário de condição informacional com proveniência e motivo, sem obrigar coleta excessiva.
- **Limites/dependências:** definição por domínio; PRIV/LEGAL pode proibir registrar motivo detalhado.

### A170-12 — Estados de resultado não são mutuamente exclusivos
- **Seção/campo:** C169 §4.1, `outcome_state`.
- **Severidade:** Crítica.
- **Condição:** um resultado pode ser parcialmente confirmado e simultaneamente contestado, ou desconhecido em um destino e confirmado em outro.
- **Impacto:** estado único esconde coexistência, exceções e discordância.
- **Correção candidata:** separar dimensões epistêmica, cobertura, contestação, aplicabilidade e efeito; permitir projeções sem perda das dimensões.
- **Limites/dependências:** decisão autoral sobre semântica; futura especificação e testes de consistência.

### A170-13 — Transições de estado não definidas
- **Seção/campo:** C169 §4.1 `outcome_state`; §4.2 MIC-R8/MIC-R9.
- **Severidade:** Alta.
- **Condição:** sistema ou operador altera estado sem evento, precondição, autoridade ou motivo definido.
- **Impacto:** regressões, saltos ilegítimos e histórico incapaz de explicar a mudança.
- **Correção candidata:** definir transições por domínio, precondições, ator, evento, justificativa e estados terminais/reativáveis.
- **Limites/dependências:** AUTH; implementação e testes futuros; nenhuma máquina de estados é aprovada aqui.

### A170-14 — Autoridade nominal não demonstra competência específica
- **Seção/campo:** C169 §4.1, `authority_ref`; MIC-R5.
- **Severidade:** Crítica.
- **Condição:** credencial técnica, cargo ou acesso é tomado como competência para aprovar determinada finalidade ou efeito.
- **Impacto:** decisão não autorizada com aparência formal de legitimidade.
- **Correção candidata:** registrar competência, escopo, emissor, delegação, validade, restrições e mecanismo de contestação.
- **Limites/dependências:** AUTH e evidência institucional; GPT-6 não determina legitimidade.

### A170-15 — Revogação não é sincronizada com execução em curso
- **Seção/campo:** C169 §4.1 `authority_ref`; CP169-09; MIC-R5.
- **Severidade:** Crítica.
- **Condição:** autorização é revogada após verificação e antes ou durante a ação.
- **Impacto:** execução baseada em permissão expirada.
- **Correção candidata:** definir ponto de verificação de autorização, validade durante execução, cancelamento, contenção e tratamento de corrida.
- **Limites/dependências:** contrato técnico e autoridade; IMPL/TEST indispensáveis para alegação operacional.

### A170-16 — Conflito de interesse e autoridade concorrente sem resolução
- **Seção/campo:** C169 §4.1 `authority_ref`; §6.2 segregação de funções.
- **Severidade:** Alta.
- **Condição:** dois agentes reivindicam competência incompatível ou o aprovador se beneficia do resultado.
- **Impacto:** captura da decisão, revisão meramente formal ou paralisação sem recurso.
- **Correção candidata:** explicitar conflito, impedimento, escalonamento, recurso e autoridade de desempate legitimamente definida.
- **Limites/dependências:** AUTH; desenho institucional; nenhuma hierarquia presumida.

### A170-17 — Evidências correlacionadas são contadas como independentes
- **Seção/campo:** C169 §4.1 `evidence_refs`; MIC-R7.
- **Severidade:** Alta.
- **Condição:** várias fontes reproduzem a mesma fonte primária ou dependem do mesmo processo falho.
- **Impacto:** confiança artificial e falsa corroboração.
- **Correção candidata:** representar linhagem, dependência conhecida, fonte comum, método e incerteza de independência.
- **Limites/dependências:** EVID; independência absoluta raramente demonstrável.

### A170-18 — Proveniência circular ou autodeclarada
- **Seção/campo:** C169 §4.1 `provenance_ref` e `evidence_refs`.
- **Severidade:** Alta.
- **Condição:** um registro cita como fonte outro registro que, direta ou indiretamente, depende do primeiro.
- **Impacto:** cadeia sem fundamento independente parece completa.
- **Correção candidata:** detectar e declarar ciclos, identificar origem observacional e distinguir declaração, derivação e verificação.
- **Limites/dependências:** EVID e IMPL/TEST; ciclos podem ser legítimos em sistemas de atualização, mas não devem ser ocultos.

### A170-19 — Evidências contraditórias são achatadas em um resultado
- **Seção/campo:** C169 §4.1 `evidence_refs`, `outcome_state`, `residuals`.
- **Severidade:** Alta.
- **Condição:** fontes confiáveis divergem e o contrato não registra objeto exato da divergência, método ou contexto.
- **Impacto:** escolha arbitrária de uma fonte ou falsa aparência de consenso.
- **Correção candidata:** preservar proposições conflitantes, escopo, tempo, método, autoridade de avaliação e razões da conclusão limitada.
- **Limites/dependências:** EVID/AUTH; não forçar consenso.

### A170-20 — Contestação não tem processo, prazo ou proteção contra retaliação
- **Seção/campo:** C169 §4.1 `residuals`; §5 alternativa E; CP169-10/14.
- **Severidade:** Alta.
- **Condição:** pessoa afetada não tem canal acessível, recebe resposta tardia ou sofre consequência por contestar.
- **Impacto:** contestação existe apenas no papel e não corrige dano.
- **Correção candidata:** definir acesso, recebimento, triagem, decisão, recurso, proteção e limites temporais proporcionais.
- **Limites/dependências:** AUTH/PRIV/LEGAL; direitos variam por jurisdição e domínio.

### A170-21 — Expurgo torna reabertura impossível ou excessivamente invasiva
- **Seção/campo:** C169 §4.1 `provenance_ref`; §6.2 retenção/privacidade; CP169-13.
- **Severidade:** Alta.
- **Condição:** evidência é eliminada e depois surge contestação legítima ou obrigação de reconstrução.
- **Impacto:** impossibilidade de revisar ou retenção excessiva de dados pessoais.
- **Correção candidata:** distinguir prova mínima, conteúdo identificável, metadados, prazo, base legal, bloqueio e expurgo; avaliar prova derivada minimizada.
- **Limites/dependências:** PRIV/LEGAL e AUTH; não presumir que hash anonimiza dados.

### A170-22 — Reprodutibilidade conflita com minimização de dados
- **Seção/campo:** C169 §4.1 `evidence_refs`/`provenance_ref`; §5 alternativa D.
- **Severidade:** Alta.
- **Condição:** reconstruir decisão exige dados que já não podem ser retidos legitimamente.
- **Impacto:** ou se viola privacidade ou se promete reprodutibilidade impossível.
- **Correção candidata:** declarar níveis de reprodutibilidade, material mínimo, limites de retenção e incerteza residual.
- **Limites/dependências:** PRIV/LEGAL; decisão institucional; não prometer reconstrução perfeita.

### A170-23 — Resultado informacional confundido com efeito externo
- **Seção/campo:** C169 §4.1 `outcome_state`/`residuals`; MIC-R5/MIC-R6.
- **Severidade:** Crítica.
- **Condição:** registro enviado é interpretado como recebido, aplicado ou verificado.
- **Impacto:** falsa declaração de correção e dano persistente no destino.
- **Correção candidata:** separar emissão, transporte, recebimento, aceitação, aplicação e verificação do efeito; estado indeterminado deve permanecer explícito.
- **Limites/dependências:** contrato do receptor e EVID; IMPL/TEST para qualquer garantia.

### A170-24 — Timeout e repetição podem duplicar efeito não idempotente
- **Seção/campo:** C169 §5 alternativas C/D/E; §6.2 reconciliação; MIC-R5.
- **Severidade:** Crítica.
- **Condição:** não há resposta, ocorre retry e a primeira ação foi executada sem confirmação.
- **Impacto:** duplicação de transferência, notificação, bloqueio ou outra ação externa.
- **Correção candidata:** distinguir identidade da operação, chave de idempotência com escopo contratual, consulta de estado, janela de deduplicação e resultado desconhecido.
- **Limites/dependências:** garantia precisa do receptor; EVID e IMPL/TEST; não presumir idempotência.

### A170-25 — Compensação apresentada como reversão integral
- **Seção/campo:** C169 §6.2 compensação e dano residual; MIC-R9.
- **Severidade:** Alta.
- **Condição:** ação compensatória não restaura estado anterior ou cria dano adicional.
- **Impacto:** perda original é ocultada sob status “revertido”.
- **Correção candidata:** registrar efeito original, compensação como novo evento, dano residual, terceiros e irreversibilidade.
- **Limites/dependências:** AUTH/EVID; avaliação de dano por domínio.

### A170-26 — Extensão opcional vira obrigação implícita
- **Seção/campo:** C169 §6.2–6.3; alternativa C.
- **Severidade:** Alta.
- **Condição:** consumidor rejeita registros sem extensão, embora ela seja declarada opcional, ou um fornecedor exige módulo proprietário.
- **Impacto:** modularidade fictícia, dependência indevida e barreira de interoperabilidade.
- **Correção candidata:** declarar perfil de conformidade, dependências, critérios de ativação, equivalências e consequências de ausência.
- **Limites/dependências:** decisão autoral e governança de interoperabilidade; implementação/testes futuros.

### A170-27 — Extensões incompatíveis produzem interpretações contraditórias
- **Seção/campo:** C169 §6.2; CP169-12.
- **Severidade:** Alta.
- **Condição:** módulos usam versões ou vocabulários distintos para o mesmo estado, relação ou evento.
- **Impacto:** projeções incompatíveis e ação baseada em interpretação divergente.
- **Correção candidata:** contrato de versão, compatibilidade, dependências tipadas, negociação e comportamento seguro para extensão desconhecida.
- **Limites/dependências:** arquitetura e governança futuras; IMPL/TEST.

### A170-28 — Extensão desconhecida é silenciosamente ignorada
- **Seção/campo:** C169 §6.2–6.3; alternativa C.
- **Severidade:** Crítica.
- **Condição:** consumidor ignora módulo que contém restrição de uso, risco ou condição impeditiva.
- **Impacto:** processamento aparentemente válido viola condição crítica.
- **Correção candidata:** classificar extensão como informativa, restritiva ou obrigatória para determinado perfil; falha fechada somente quando justificada e sem bloquear indiscriminadamente.
- **Limites/dependências:** decisão normativa e técnica; não impor fail-closed universal.

### A170-29 — Núcleo mínimo é reduzido além do limite seguro
- **Seção/campo:** C169 §6.1 e alternativa A.
- **Severidade:** Alta.
- **Condição:** simplificação remove versão, finalidade, evidência ou autoridade sem demonstrar que o risco é irrelevante.
- **Impacto:** sistema local barato produz conclusão sem contexto essencial.
- **Correção candidata:** definir requisitos mínimos condicionais por classe de uso e critérios de escalonamento; permitir solução ainda mais simples quando a finalidade não requer decisão consequencial.
- **Limites/dependências:** AUTH e análise de domínio; nenhum mínimo universal estabelecido.

### A170-30 — Arquitetura mais complexa cria falsa sensação de segurança
- **Seção/campo:** C169 §5 e §8.
- **Severidade:** Alta.
- **Condição:** eventos, hashes, módulos e revisão humana são interpretados como garantia de verdade ou segurança.
- **Impacto:** confiança excessiva, custos e superfície de falha crescentes.
- **Correção candidata:** explicitar garantias que cada componente não oferece, custo operacional, ameaças residuais e alternativas locais.
- **Limites/dependências:** EVID; avaliação empírica futura se houver implementação.

### A170-31 — Revisão humana torna-se carimbo ou gargalo
- **Seção/campo:** C169 §5 alternativa E; §8.
- **Severidade:** Alta.
- **Condição:** volume, fadiga, conflito de interesse ou pressão institucional reduz a revisão a confirmação automática.
- **Impacto:** viés de automação e atraso em casos urgentes.
- **Correção candidata:** definir quando revisão é substantiva, acesso à evidência, direito de discordar, escalonamento, amostragem e monitoramento de carga.
- **Limites/dependências:** AUTH; pesquisa de fatores humanos; sem afirmar que humano é sempre superior.

### A170-32 — Ausência de decisão humana vira veto permanente
- **Seção/campo:** C169 §5 alternativa E; §8 autoridade.
- **Severidade:** Média/Alta.
- **Condição:** autoridade está indisponível, vaga ou em conflito, sem mecanismo legítimo de continuidade.
- **Impacto:** bloqueio indefinido ou improvisação por agente sem competência.
- **Correção candidata:** prever contingência, prazo, escalonamento e limites de ação segura; distinguir urgência de autorização.
- **Limites/dependências:** AUTH; não inventar autoridade substituta.

### A170-33 — Métrica de cobertura incentiva manipulação do universo
- **Seção/campo:** C169 §4.1 `universe_ref`; §5 tabela comparativa; §8.
- **Severidade:** Alta.
- **Condição:** equipes excluem destinos difíceis ou reclassificam pendências para elevar cobertura.
- **Impacto:** indicador melhora sem melhora real e oculta grupos afetados.
- **Correção candidata:** manter histórico de alterações do universo, justificativas de exclusão, denominadores alternativos e auditoria de incentivos.
- **Limites/dependências:** EVID e governança; não criar score composto automático.

### A170-34 — Falta de mecanismo de migração e compatibilidade histórica
- **Seção/campo:** C169 §4.1, §5 alternativa C, §6.
- **Severidade:** Média/Alta.
- **Condição:** esquema ou vocabulário evolui e registros antigos são reinterpretados com semântica nova.
- **Impacto:** mudança silenciosa do significado histórico e quebra de interoperabilidade.
- **Correção candidata:** versionar esquema e semântica, manter mapeamentos explícitos, preservar original e registrar migração/reinterpretação.
- **Limites/dependências:** decisão arquitetural futura; IMPL/TEST.

### A170-35 — Segurança do próprio registro não está modelada
- **Seção/campo:** C169 §4.1 e §6; ausência transversal.
- **Severidade:** Crítica.
- **Condição:** ator malicioso altera, suprime, reordena ou fabrica registros, credenciais, referências ou eventos.
- **Impacto:** evidência adulterada, autorização falsificada, negação de contestação ou ação indevida.
- **Correção candidata:** modelo de ameaça por ativo, adversário, capacidade, fronteira de confiança, controle, detecção e recuperação; separar integridade técnica de verdade semântica.
- **Limites/dependências:** AUTH, EVID, arquitetura de segurança e testes futuros; nenhum mecanismo específico é selecionado.

### A170-36 — Meta-avaliação não examina quem definiu as categorias
- **Seção/campo:** C169 §9 questão 10; §8 critérios; transversal.
- **Severidade:** Alta.
- **Condição:** o enquadramento omite danos, populações, alternativas ou perspectivas que não cabem no vocabulário existente.
- **Impacto:** contrato coerente internamente, mas sistematicamente injusto ou incompleto.
- **Correção candidata:** revisão interdisciplinar, consulta a afetados, registro de categorias ausentes, possibilidade de contestar a ontologia e revisão periódica.
- **Limites/dependências:** AUTH, participação e pesquisa; nenhuma revisão documental substitui legitimidade social.

## 4. Cenários adversariais T170

Os cenários seguintes descrevem situações para futura análise. Não foram executados.

1. **T170-01 — Colisão de identificadores:** dois emissores independentes criam o mesmo `object_ref`.
2. **T170-02 — Referência mutable:** a URL de evidência passa a apontar para conteúdo diferente após o fechamento.
3. **T170-03 — Caso multiobjeto:** um caso possui cinco objetos, três versões e duas finalidades.
4. **T170-04 — Reutilização de finalidade:** contexto autorizado para auditoria é reutilizado para decisão individual.
5. **T170-05 — Universo aberto:** destino indireto é descoberto após publicação de cobertura.
6. **T170-06 — Denominador revisado:** destinos são excluídos retroativamente para melhorar indicador.
7. **T170-07 — Validade revogada:** autorização é revogada sem expiração cronológica.
8. **T170-08 — Desconhecido versus recusado:** informação não foi obtida porque o titular recusou fornecer.
9. **T170-09 — Estado composto:** resultado parcial, contestado e desconhecido em subunidades distintas.
10. **T170-10 — Transição concorrente:** encerramento e reabertura são registrados simultaneamente.
11. **T170-11 — Autoridade revogada em trânsito:** ordem foi autorizada, mas revogada antes da execução no destino.
12. **T170-12 — Delegação excedida:** agente autorizado para consulta executa ação.
13. **T170-13 — Fontes correlacionadas:** três relatórios replicam um único banco de dados defeituoso.
14. **T170-14 — Proveniência circular:** evidência A deriva de B e B cita A como confirmação.
15. **T170-15 — Contradição legítima:** duas fontes independentes divergem por períodos diferentes.
16. **T170-16 — Expurgo contestado:** dado identificável é apagado e surge alegação de dano.
17. **T170-17 — Timeout ambíguo:** receptor aplica ação, mas a confirmação se perde.
18. **T170-18 — Retry duplicado:** repetição executa segunda vez ação não idempotente.
19. **T170-19 — Compensação incompleta:** reversão técnica não repara dano a terceiro.
20. **T170-20 — Extensão restritiva ignorada:** consumidor antigo processa registro e ignora restrição nova.
21. **T170-21 — Módulos incompatíveis:** cobertura considera destino concluído, reconciliação registra efeito desconhecido.
22. **T170-22 — Revisão humana fatigada:** aprovador valida lote sem examinar evidências.
23. **T170-23 — Autoridade indisponível:** caso urgente permanece sem decisão legítima.
24. **T170-24 — Adversário interno:** agente com acesso legítimo altera histórico e apaga trilha.
25. **T170-25 — Mudança semântica:** migração altera o significado de “confirmado”.
26. **T170-26 — População omitida:** categoria de terceiro afetado não existe no modelo e não é contabilizada.

## 5. Contraprovas conceituais CP170

Cada contraprova desafia uma premissa do C169-MIC ou das alternativas. Nenhuma foi executada.

| ID | Premissa desafiada | Contraprova / resultado que invalidaria a premissa |
|---|---|---|
| CP170-01 | Identificadores distinguem objetos | Colisão ou reutilização faz duas entidades parecerem uma. |
| CP170-02 | Referências preservam evidência | Resolução posterior entrega conteúdo diferente. |
| CP170-03 | Contexto único representa caso | Cardinalidade composta perde associação entre objeto e versão. |
| CP170-04 | Finalidade declarada limita uso | Consumidor reutiliza registro em finalidade incompatível. |
| CP170-05 | Escopo pode ser enumerado | Terceiros indiretos surgem fora do universo conhecido. |
| CP170-06 | Cobertura é comparável | Denominador muda sem trilha de alteração. |
| CP170-07 | Intervalo representa validade | Evento de revogação invalida antes do fim do intervalo. |
| CP170-08 | Omissão é tratável | Ausência de dado é confundida com não aplicabilidade. |
| CP170-09 | Estado único é suficiente | Parcialidade e contestação coexistem. |
| CP170-10 | Reabertura é controlável | Concorrência produz fechamento e reabertura contraditórios. |
| CP170-11 | Referência de autoridade basta | Delegação não cobre o tipo de ação executada. |
| CP170-12 | Fontes múltiplas corroboram | Todas derivam da mesma origem falha. |
| CP170-13 | Proveniência é rastreável | Cadeia circular termina em declaração autossustentada. |
| CP170-14 | Conflito pode ser resumido | Fontes divergem de modo válido em contextos diferentes. |
| CP170-15 | Retenção favorece revisão | Retenção viola direito ou expurgo destrói prova necessária. |
| CP170-16 | Confirmação de envio indica efeito | Mensagem enviada não foi aplicada pelo receptor. |
| CP170-17 | Retry recupera falha | Primeira operação ocorreu e a repetição duplica efeito. |
| CP170-18 | Compensação reverte | Dano secundário persiste após compensação. |
| CP170-19 | Extensão é opcional | Consumidor ignora restrição essencial do módulo. |
| CP170-20 | Módulos são combináveis | Vocabulários incompatíveis geram decisões opostas. |
| CP170-21 | Revisão humana reduz risco | Fadiga e conflito de interesse transformam revisão em carimbo. |
| CP170-22 | Arquitetura complexa aumenta segurança | Superfície e dependências adicionais criam falhas novas. |
| CP170-23 | Registro íntegro é confiável | Ator privilegiado fabrica evidência e trilha coerentes. |
| CP170-24 | Categorias existentes cobrem impactos | Pessoas e danos não previstos ficam invisíveis. |

## 6. Reavaliação das cinco alternativas

A comparação do Caderno 169 é útil como mapa inicial, mas algumas dimensões precisam ser relativizadas. Não existe alternativa universalmente superior.

### 6.1 Alternativa A — Registro mínimo local

**Quando pode ser superior:** caso isolado, baixo impacto, finalidade única, poucas entidades, ausência de ação externa relevante, reversibilidade alta e autoridade clara. A simplicidade reduz custo, dependências, superfície de ataque e risco de falsa precisão.

**Quando falha:** múltiplos destinos, universo aberto, efeitos irreversíveis, contestação, concorrência ou necessidade de reconstrução histórica.

**Condição de prudência:** não acrescentar complexidade apenas para parecer sofisticado; mas não remover versão, escopo, evidência ou autoridade quando forem materialmente necessários.

### 6.2 Alternativa B — C169-MIC

**Quando pode ser superior:** casos em que contexto comum evita que conclusão seja separada de objeto, finalidade, versão e validade.

**Quando falha:** esquema comum torna-se formulário rígido, campos semanticamente vagos ou unidade de análise incompatível com caso composto.

**Condição de prudência:** tratar MIC como contrato de referência ou perfil contextual até demonstrar que um esquema comum é necessário.

### 6.3 Alternativa C — Núcleo mais extensões tipadas

**Quando pode ser superior:** domínios diversos, capacidades heterogêneas e ativação proporcional de mecanismos especializados.

**Quando falha:** explosão combinatória, incompatibilidade, extensões “opcionais” obrigatórias na prática, dependências ocultas e consumidores que ignoram restrições.

**Condição de prudência:** cada extensão precisa declarar propósito, pré-requisitos, semântica, versão, conflitos, efeitos de ausência e comportamento para consumidores incompatíveis.

### 6.4 Alternativa D — Livro de eventos e projeções

**Quando pode ser superior:** necessidade real de trilha histórica, reconstrução de sequência e análise de concorrência em ambiente distribuído.

**Quando falha:** volume/custo excessivo, retenção incompatível com privacidade, eventos falsos, projeções divergentes ou falsa crença de que imutabilidade significa verdade.

**Condição de prudência:** evento preserva uma declaração de que algo foi registrado, não prova automaticamente que o fato ocorreu. Retificação, correção, acesso e expurgo continuam exigindo política.

### 6.5 Alternativa E — Arquitetura híbrida com revisão humana por risco

**Quando pode ser superior:** efeitos relevantes e heterogêneos em que decisões não devem ser automatizadas sem revisão legitimamente competente.

**Quando falha:** autoridade inexistente, revisão ritual, sobrecarga, discriminação, viés de automação ou atraso perigoso.

**Condição de prudência:** revisão humana deve ter poder real de discordar, evidência acessível, responsabilidade definida e possibilidade de recurso; não é garantia automática.

### 6.6 Alternativa adicional: não adotar arquitetura integrada

A revisão adversarial identifica uma alternativa que não deve ser esquecida: **não adotar um contrato integrado comum** quando a integração não trouxer benefício demonstrável. Sistemas locais, procedimentos separados ou padrões específicos de domínio podem ser mais seguros e baratos.

Esta alternativa não é uma sexta arquitetura selecionada; é uma opção de não adoção/adiamento a ser considerada em qualquer decisão futura. O custo da integração deve ser comparado ao custo de manter soluções separadas.

## 7. Revisão das regras MIC-R1..MIC-R10

| Regra | Fragilidade observada | Aperfeiçoamento candidato |
|---|---|---|
| MIC-R1 — Escopo explícito | “Identificável” não garante delimitado nem decidível | Registrar critérios, exclusões, unidade e incerteza de fronteira |
| MIC-R2 — Identidades distintas | Distinguir não resolve colisão, cardinalidade ou fusão/divisão | Acrescentar namespace, relação, versão e histórico de resolução |
| MIC-R3 — Validade contextual | Intervalo não captura revogação e mudança de finalidade | Separar validade por dimensão e evento invalidante |
| MIC-R4 — Desconhecido preservado | Não define subtipos de ausência nem restrição de privacidade | Registrar condição informacional e limites de inferência |
| MIC-R5 — Ação separada | Não define revogação durante execução, destinatário ou efeito | Separar autorização, tentativa, recebimento, aplicação e verificação |
| MIC-R6 — Parcialidade explícita | Não define unidade de agregação nem denominador | Preservar resultado por subunidade e universo versionado |
| MIC-R7 — Proveniência limitada | “Quando material” pode ser omitido por avaliação enviesada | Declarar método e limite de análise de dependência entre fontes |
| MIC-R8 — Reabertura proporcional | Não define concorrência, prioridade ou autoridade | Especificar evento, escopo, precondição e tratamento de corrida |
| MIC-R9 — Pendências visíveis | Visibilidade pode revelar dados protegidos ou expor terceiros | Exibir por perfil de acesso, com minimização e contestação |
| MIC-R10 — Proporcionalidade | Sem critério, pode justificar tanto excesso quanto omissão | Registrar benefício esperado, custo, risco residual e alternativa mais simples |

Estas reformulações são candidatas e não substituem aprovação autoral ou autoridade do domínio.

## 8. Matriz de dependências e caminho de resolução

| Grupo | Achados | Dependência dominante | Próxima evidência necessária |
|---|---|---|---|
| Identidade, cardinalidade e referências | A170-01..04 | Ontologia / EVID / IMPL-TEST | Casos multiobjeto e ciclo de vida de referências |
| Finalidade, escopo, relações e universo | A170-05..09 | AUTH / EVID | Critérios de inclusão, exclusão e terceiros |
| Validade e estados | A170-10..13 | AUTH / EVID / IMPL-TEST | Semântica temporal e transições por domínio |
| Autoridade e governança | A170-14..16 | AUTH | Competências, delegações, conflitos e recursos |
| Evidência e proveniência | A170-17..19 | EVID / IMPL-TEST | Linhagem, correlação, contradição e origem |
| Contestação, privacidade e retenção | A170-20..22 | PRIV-LEGAL / AUTH | Direitos, bases legais, acesso e expurgo |
| Efeitos externos | A170-23..25 | Receptor / EVID / IMPL-TEST | Confirmação, idempotência, compensação e dano |
| Modularidade e arquitetura | A170-26..34 | AUTH / arquitetura / IMPL-TEST | Perfis, compatibilidade, migração e custo |
| Segurança e meta-avaliação | A170-35..36 | AUTH / EVID / revisão interdisciplinar | Modelo de ameaça e categorias ausentes |

## 9. Recomendações documentais sem decisão arquitetural

1. Não tratar C169-MIC como esquema obrigatório antes de definir cardinalidade, semântica, temporalidade e compatibilidade.
2. Considerar a alternativa A como escolha legítima em casos simples, desde que não omita garantias materialmente necessárias.
3. Manter a possibilidade de não integração ou adiamento.
4. Separar estado epistêmico, estado de cobertura, estado de contestação, estado de autorização e estado do efeito.
5. Não usar `outcome_state` como substituto de uma máquina de estados semântica.
6. Tratar referências como ponteiros tipados e versionáveis, não como prova.
7. Fazer a avaliação de risco considerar também danos criados pela própria arquitetura.
8. Tornar explícito que a revisão humana não confere legitimidade por si só.
9. Não afirmar cobertura completa em universo aberto sem limites demonstráveis.
10. Submeter categorias e exclusões a contestação e revisão interdisciplinar.

## 10. Questões abertas para o autor

1. C169-MIC deve continuar como contrato integrado, ou deve ser reduzido a vocabulário de referência sem esquema comum?
2. O núcleo mínimo deve ser fixado por finalidade, por classe de risco ou por ambos?
3. Deve haver perfis de conformidade distintos para registro local, sistema distribuído e ação externa?
4. Quais estados precisam ser ortogonais, e quais relações entre eles devem ser proibidas?
5. Qual nível de reprodutibilidade é aceitável quando privacidade e expurgo limitam a retenção?
6. Em que circunstâncias a não adoção de arquitetura integrada deve ser a opção preferencial?
7. Quais categorias de terceiros, danos e direitos ainda não estão representadas?
8. Quais garantias devem ser demonstradas antes de qualquer implementação consequencial?

As perguntas não exigem resposta imediata. Nenhuma decisão será inferida do silêncio.

## 11. Estado e verificações documentais

- [x] Caderno 169 recuperado antes da revisão.
- [x] Blob SHA de entrada conferido: `591cfe5dff5085124799821975a017d5b664e176`.
- [x] 36 achados A170 formulados com seção/campo, severidade, condição, impacto, correção candidata e dependências.
- [x] 26 cenários T170 formulados.
- [x] 24 contraprovas CP170 formuladas.
- [x] Cinco alternativas reavaliadas, incluindo a possibilidade de não integração/adiamento.
- [x] Regras MIC-R1..MIC-R10 revisadas individualmente.
- [x] Nenhuma arquitetura selecionada ou aprovada.
- [x] Nenhum achado declarado fechado.
- [x] Nenhum fixture, código, teste, simulação, benchmark ou experimento criado/executado.
- [x] Nenhuma validação operacional ou auditoria independente alegada.

Os checks acima descrevem a estrutura documental pretendida. Não constituem evidência de eficácia, segurança, conformidade ou implementação.

## 12. Conclusão

A revisão não refuta a utilidade potencial de um contexto integrado, mas demonstra que C169-MIC ainda não está especificado o bastante para ser tratado como contrato operacional. Seus riscos centrais são: referências confundidas com identidade ou prova; campos singulares para relações compostas; estado único para dimensões simultâneas; validade reduzida a tempo; autoridade nominal sem competência; proveniência circular; universo de cobertura incompleto; efeito externo confundido com envio; modularidade sem compatibilidade; e complexidade confundida com segurança.

A solução local mínima pode ser superior quando o caso é limitado, reversível e de baixo risco. A não integração também deve permanecer como opção legítima. A proposta integrada só merece avançar se demonstrar benefício concreto sem impor custos, exposição de dados ou garantias fictícias.

**Resultado:** 36 achados A170 registrados; 26 cenários T170 e 24 contraprovas CP170 formulados. Nenhum achado A170 ou A168 é declarado fechado. Nenhuma arquitetura foi escolhida. Nenhuma decisão normativa foi tomada em nome do autor.

**Próxima etapa documental sugerida:** Caderno Técnico Experimental 171 — matriz de resolução dos achados A170 e definição de requisitos discriminantes para decidir entre registro local, contexto integrado, núcleo modular, livro de eventos, híbrido ou não adoção. Essa etapa deverá mapear cada achado sem converter automaticamente correção documental em fechamento.

**Estado do P143-01:** N2 — candidata documental em revisão; este caderno não altera sua classificação.

**Preservação histórica:** Fórmulas 001–122 e Cadernos Técnicos Experimentais 001–169 permanecem intactos. Este caderno é aditivo; não apaga, substitui ou renumera registros anteriores.

**Princípio de continuidade:** aperfeiçoar não significa acumular camadas indefinidamente. Significa reconhecer quando integrar, quando simplificar, quando suspender e quando não agir — sempre preservando evidência, limites, direitos e autoridade humana.
