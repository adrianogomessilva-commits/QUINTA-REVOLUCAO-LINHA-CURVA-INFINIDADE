# Caderno Técnico Experimental 127 — Revisão adversarial integrada do Caderno 126

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; achados candidatos; não é auditoria independente nem validação operacional  
**Base examinada:** Caderno Técnico Experimental 126 — Errata controlada dos achados A125  
**Arquivo-base:** recuperado integralmente; Blob SHA `d75c1c9916c9d50195e8ea79e60c6a91f91e45f9`; 33.783 caracteres.

## 1. Objetivo, escopo e limites

Este caderno examina adversarialmente os dez contratos candidatos E126-01 a E126-10, suas invariantes, dependências, casos-limite e critérios de saída. O objetivo é procurar condições em que as propostas possam produzir resultados ambíguos, contraditórios, não reproduzíveis ou mais fortes do que a evidência permite.

A análise é documental e limitada ao conteúdo recuperado do Caderno 126. Não se afirma que o repositório inteiro foi auditado, nem que os contratos já estejam implementados. Os achados abaixo descrevem lacunas de especificação, riscos condicionais e perguntas de projeto; não demonstram vulnerabilidades exploráveis em um sistema operacional.

**Limites expressos:** não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, computacional, criptográfica ou de segurança. Os cenários T127 são propostas e não experimentos. A ausência de demonstração não prova segurança nem falha operacional.

Preservar Fórmulas 001–122 e Cadernos 001–126, sem apagar, substituir ou renumerar registros anteriores. Este Caderno 127 é aditivo. Nenhum achado anterior é encerrado por esta revisão.

## 2. Critério de classificação

- **P0:** lacuna que, se materializada em componente central, pode invalidar identidade, interpretação, autoridade, integridade ou uma decisão sistêmica fundamental.
- **P1:** lacuna relevante que pode comprometer cobertura, rastreabilidade, recuperação, comunicação ou governança, sem necessariamente invalidar toda decisão central.
- **Achado documental:** insuficiência ou ambiguidade identificável no texto examinado.
- **Risco condicional:** consequência possível caso uma implementação adote uma interpretação permissiva ou incompleta.
- **Vulnerabilidade operacional comprovada:** exige evidência de implementação, reprodução e condições reais; nenhum achado deste caderno recebe essa classificação.

Prioridades são avaliações documentais provisórias, não medições quantitativas de risco. A severidade operacional dependerá de arquitetura, ameaça, exposição e implementação efetivas.

## 3. Achados adversariais A127

### A127-01 — Perfil canônico sem algoritmo completo de resolução de conflitos entre versões e consumidores
**Prioridade:** P0.

**Referências:** E126-01, com interação de E126-02, E126-03 e E126-10.

**Evidência documental observada:** E126-01 exige perfil, versão de esquema e versão semântica; prevê regras para campos desconhecidos, duplicatas, canonicalização, compatibilidade e preservação das representações. Também estabelece que a forma canônica só deve ser produzida após parsing válido e sem ambiguidades.

**Condição de falha:** dois consumidores reconhecem o mesmo identificador de perfil e versão, mas aplicam tabelas de normalização, limites, extensões ou regras de compatibilidade diferentes; ou uma migração transforma uma entrada válida em outra interpretação sem registrar a transformação semântica. O texto exige equivalência, mas não fixa um mecanismo completo de publicação, identificação imutável, negociação e retirada de perfis divergentes.

**Consequência:** digests canônicos incompatíveis, decisões divergentes, falsa impressão de interoperabilidade ou aceitação de dados por um consumidor e rejeição por outro. Se o resultado alimentar autorização, evidência ou estado de segurança, a divergência pode alcançar uma decisão central.

**Contraexemplo/caso-limite:** Perfil P versão 1 permite uma extensão não crítica. Um consumidor antigo ignora a extensão; outro consumidor interpreta o mesmo campo como material por uma tabela local. Ambos afirmam ter aplicado P/1, mas produzem decisões distintas. Um segundo caso é a normalização Unicode ou numérica implementada por bibliotecas diferentes sem corpus normativo completo.

**Lacuna:** não está especificado como um perfil é identificado por conteúdo imutável, como consumidores provam que carregaram a mesma definição, como divergências são detectadas e como uma versão comprometida é retirada sem apagar o histórico.

**Recomendação para Caderno 128:** propor identificador imutável do documento de perfil, digest do próprio perfil, registro de implementação/conformidade por consumidor, negociação explícita de capacidades, política de retirada e migração, vetores normativos de canonicalização e regra para divergência de versão. Separar compatibilidade sintática, semântica e operacional. Não assumir que digest do perfil prova correção do parser.

**Limite da análise:** nenhum parser ou consumidor foi executado; não há demonstração de divergência real.

**Estado:** ABERTO.

### A127-02 — Atestação e evidência de execução sem vínculo transacional completo entre entrada, ambiente, execução e saída
**Prioridade:** P0.

**Referências:** E126-02, E126-01, E126-04 e E126-09.

**Evidência documental observada:** E126-02 enumera ferramenta, versão, binários, bibliotecas, configuração, parâmetros, ambiente, executor, entradas, saídas, procedência e atestação. Reconhece que atestação não prova correção semântica e que a confiança não deve exceder o elo mais fraco relevante.

**Condição de falha:** os registros de entrada, ambiente e saída são coletados em momentos ou canais distintos sem identificador transacional comum e sem vínculo verificável; ou a evidência atesta um ambiente nominal, mas não demonstra que aquela execução específica consumiu exatamente os bytes e parâmetros registrados.

**Consequência:** uma cadeia documental aparentemente completa pode associar a uma execução evidência pertencente a outra execução, permitindo atribuição errada de proveniência ou confiança excessiva.

**Contraexemplo/caso-limite:** duas execuções concorrentes usam a mesma versão da ferramenta. O manifesto de uma registra o digest da entrada A e o recibo de execução da outra registra a saída produzida a partir da entrada B. Sem nonce, identidade de execução, vínculo de sessão e fechamento transacional, os registros podem ser combinados incorretamente.

**Lacuna:** o texto lista campos de proveniência, mas não define o protocolo de vinculação, a atomicidade do registro, a proteção contra troca/replay de atestações nem a semântica de execução interrompida ou parcialmente registrada.

**Recomendação para Caderno 128:** especificar envelope de execução com identificador único, desafio/nonce quando aplicável, digest e versão dos insumos, parâmetros efetivos, ambiente atestado, saída, estado terminal e relações causais. Definir estados para execução incompleta, evidência órfã, recibo repetido e associação conflitante. Exigir verificação de correspondência antes de aceitar uma atestação como referente à transformação alegada.

**Limite da análise:** não foi inspecionado qualquer pipeline ou mecanismo de atestação real.

**Estado:** ABERTO.

### A127-03 — Semântica de ciclos e ponto fixo sem contrato de domínio, terminação e resultado parcial suficientemente fechado
**Prioridade:** P0.

**Referências:** E126-03, em interação com E126-05, E126-07 e E126-09.

**Evidência documental observada:** E126-03 oferece alternativas para ciclos — rejeição, componentes fortemente conexos, ponto fixo ou outro método — e pede ordem parcial/reticulado, monotonicidade, convergência, limite e estado de não convergência quando houver ponto fixo.

**Condição de falha:** a implementação escolhe uma alternativa sem declarar formalmente o domínio de estados, a ordem parcial, a função de transferência, o critério de igualdade, a estratégia de atualização ou a semântica de limite; ou retorna resultado parcial como se fosse agregado final.

**Consequência:** resultados podem depender da ordem de iteração, da estratégia de atualização, do limite de recursos ou da implementação. Estados de dependências cíclicas podem ser apresentados como conclusivos apesar de não convergirem.

**Contraexemplo/caso-limite:** um ciclo A→B→C→A alterna entre dois estados em uma função não monotônica. Um avaliador síncrono detecta oscilação; outro atualiza nós em sequência e alcança um estado aparentemente estável. Ambos usam o mesmo grafo, mas sem semântica normativa não há resultado comparável.

**Lacuna:** a expressão “ponto fixo” não basta para garantir existência, unicidade, terminação ou independência da ordem. O texto não fixa como tratar múltiplos pontos fixos, oscilação, limite atingido, interrupção e resultados aproximados.

**Recomendação para Caderno 128:** exigir contrato matemático por classe de operação: domínio, ordem, monotonicidade, função, política de atualização, existência/uniquidade quando alegadas, limite, detecção de oscilação, resultado parcial e condição de terminação. Se tais propriedades não puderem ser demonstradas, usar estado INDETERMINADO ou método alternativo explicitamente delimitado. Não generalizar uma semântica única a todos os grafos.

**Limite da análise:** nenhum algoritmo de grafo foi implementado ou executado.

**Estado:** ABERTO.

### A127-04 — Bootstrap, contestação e recuperação de autoridade sem regra operacional de suspensão e continuidade segura
**Prioridade:** P0.

**Referências:** E126-04 e E126-10, com dependências de E126-02 e E126-09.

**Evidência documental observada:** E126-04 separa confiança técnica, autoridade institucional e legitimidade normativa; exige trilha de âncoras, contestação, rotação e recuperação. E126-10 prevê autoridade, recurso, emergência e separação de funções, mas reserva escolhas de governança ao autor.

**Condição de falha:** uma âncora é contestada durante operação e não há regra aprovada que determine quais ações devem ser suspensas, quais podem continuar em modo restrito, quem pode emitir decisão provisória e como essa decisão será revista.

**Consequência:** bloqueio amplo e indiscriminado ou continuidade sob autoridade possivelmente comprometida. Ambos podem causar perda de disponibilidade, aceitação indevida ou decisões incompatíveis.

**Contraexemplo/caso-limite:** a raiz usada para validar uma delegação é denunciada como comprometida; a autoridade alternativa ainda não foi reconhecida. Um componente aceita a raiz antiga até revogação formal, enquanto outro suspende todas as decisões. Sem protocolo de transição, o sistema bifurca.

**Lacuna:** a proposta identifica o problema de circularidade, mas não define estados operacionais intermediários, limites de poderes emergenciais, quórum ou autoridade substituta, nem a política de preservação e reavaliação de atos praticados durante a contestação.

**Recomendação para Caderno 128:** construir máquina de estados de autoridade (válida, contestada, suspensa, comprometida, em transição, substituída, indeterminada), matriz de operações permitidas por estado, autoridade de emergência previamente designada, prazo/expiração, revisão posterior e tratamento de atos históricos. As opções de legitimidade e governança continuam reservadas ao autor.

**Limite da análise:** não se presume que exista autoridade real ou mecanismo operacional implementado.

**Estado:** ABERTO.

### A127-05 — Completude relativa sem protocolo suficiente para provar consistência de snapshot e cobertura do universo declarado
**Prioridade:** P0.

**Referências:** E126-05, E126-01, E126-02 e E126-06.

**Evidência documental observada:** E126-05 distingue término de coleta, cobertura, completude relativa e consistência temporal; descreve snapshots, cursores, páginas, itens ausentes e fontes mutáveis.

**Condição de falha:** o sistema declara cobertura completa dentro do universo definido com base em contagens e cursores que não possuem garantia de estabilidade, autenticidade, ordenação ou reconciliação independente; ou o próprio universo é definido a partir dos itens retornados pela fonte que deveria ser avaliada.

**Consequência:** a conclusão “completo dentro do universo declarado” pode ser circular: o universo é reduzido ao que foi observado, e a ausência de itens não detectados desaparece da avaliação.

**Contraexemplo/caso-limite:** API paginada retorna 100 registros por página e informa fim da paginação. Durante a coleta, registros são inseridos e removidos; a API não oferece snapshot nem cursor estável. Todas as páginas foram lidas, mas alguns registros nunca foram observados. A coleta terminou, porém não há base para afirmar cobertura completa.

**Lacuna:** a errata reconhece mutabilidade e universo declarado, mas não exige que a origem do universo, a estabilidade do mecanismo de enumeração e a possibilidade de omissões sejam avaliadas separadamente. Contagens podem ser internamente consistentes e ainda assim incompletas.

**Recomendação para Caderno 128:** decompor a alegação em: universo definido por fonte independente ou contrato de origem; capacidade de enumeração; estabilidade temporal; cobertura efetivamente observada; reconciliação; e limites residuais. Criar estados distintos para “todas as páginas disponibilizadas foram percorridas” e “cobertura demonstrada do universo”. Proibir que o conjunto observado defina sozinho o universo cuja completude se pretende afirmar.

**Limite da análise:** nenhum serviço de origem foi consultado; o cenário é hipotético.

**Estado:** ABERTO.

### A127-06 — Reconstrução histórica sem modelo explícito de proveniência da inferência e da mudança de contexto
**Prioridade:** P1.

**Referências:** E126-06, E126-05, E126-04 e E126-10.

**Evidência documental observada:** E126-06 diferencia fato observado, declaração, inferência, informação recebida e recepção não confirmada; reconhece canais não instrumentados, incerteza temporal e avaliação retrospectiva.

**Condição de falha:** uma inferência retrospectiva é armazenada no mesmo campo ou nível de autoridade de um evento observado; ou uma reconstrução é atualizada com informação posterior sem preservar a versão anterior e o contexto temporal da decisão original.

**Consequência:** revisores podem confundir o que ocorreu, o que foi comunicado, o que foi inferido depois e o que era conhecido no momento. A trilha deixa de permitir reconstrução fiel da evolução das conclusões.

**Contraexemplo/caso-limite:** uma mensagem foi enviada, mas não há confirmação de leitura. Anos depois, um relato afirma que o destinatário tomou conhecimento por outro canal. A reconstrução atual passa a dizer “conhecia”, sem distinguir o relato posterior da evidência contemporânea.

**Lacuna:** há categorias gerais, mas não um esquema completo de proveniência para inferências, premissas, autor, método, confiança, versão, contestação e dependência de fatos posteriores.

**Recomendação para Caderno 128:** modelar inferências como objetos derivados, com premissas, método, autor, data de produção, versão, escopo e evidência de suporte; preservar snapshots das reconstruções e separar “estado de conhecimento estimado hoje” de “estado de conhecimento demonstrável à época”. Exigir trilha de revisão quando uma inferência for alterada.

**Limite da análise:** não há caso histórico real examinado neste caderno.

**Estado:** ABERTO.

### A127-07 — Revogação downstream sem fechamento de identidade, propagação, prova e exceções por classe de derivado
**Prioridade:** P1.

**Referências:** E126-07, em interação com E126-03, E126-05, E126-08 e E126-09.

**Evidência documental observada:** E126-07 distingue bloqueio, revogação, invalidação, notificação, solicitação e confirmação de eliminação; exige inventário de destinatários, estados por destino e limites de alegações globais.

**Condição de falha:** o grafo de derivados não identifica todas as transformações, cópias, agregados ou caches relevantes; ou um destino confirma uma ação sobre um identificador que não corresponde inequivocamente à versão e ao conteúdo objeto da solicitação.

**Consequência:** uma revogação pode ser declarada concluída para um universo que não inclui derivados relevantes, ou a evidência pode referir-se a objeto diferente. A alegação pública torna-se mais ampla que a cobertura demonstrada.

**Contraexemplo/caso-limite:** um registro é transformado em resumo, incorporado a um índice e depois copiado para cache offline. O inventário rastreia o registro e o índice, mas não a cópia derivada; o destino principal confirma eliminação. O estado agregado não pode ser global sem reconhecer o derivado desconhecido.

**Lacuna:** a errata não fixa identificadores persistentes de linhagem, granularidade por versão/conteúdo, regra para derivado agregado de múltiplas origens, nem tratamento uniforme de caches e cópias desconectadas.

**Recomendação para Caderno 128:** especificar identidade e linhagem de derivados, relação muitos-para-muitos, versões e transformações; separar obrigação de notificar, bloqueio de uso, invalidação lógica e eliminação física; definir exceções justificadas e prazo de rechecagem. Agregação deve incluir cobertura do grafo e classes de destino não observáveis.

**Limite da análise:** não foi examinado sistema real de armazenamento ou propagação.

**Estado:** ABERTO.

### A127-08 — Reconciliação de efeitos externos sem protocolo de prova suficiente contra duplicação entre regiões e autoridades concorrentes
**Prioridade:** P1.

**Referências:** E126-08, com E126-01, E126-05 e E126-10.

**Evidência documental observada:** E126-08 prevê identidade estável, retenção de chaves/tombstones, reconciliação após restauração, consulta autenticada, recibos, quarentena e cautela com garantias “exatamente uma vez”.

**Condição de falha:** duas regiões ou controladores reconciliam o mesmo efeito externo com visões divergentes e não existe autoridade de serialização ou protocolo de resolução de conflito; ou a identidade estável não permanece estável após migração de destino, mudança de escopo ou reprocessamento.

**Consequência:** repetição de efeito irreversível, supressão de operação legítima ou associação de recibo ao destino/escopo errado. A quarentena pode ser contornada por um caminho alternativo não coordenado.

**Contraexemplo/caso-limite:** após partição, região A considera operação sem recibo e prepara retry; região B recebe recibo tardio e marca sucesso. Uma restauração recupera estado anterior em A, que reenvia a operação com chave local diferente. O provedor aceita ambas.

**Lacuna:** o texto descreve retenção e reconciliação, mas não define autoridade única ou consenso por escopo, identidade de operação em migrações, nem como reconciliar múltiplas regiões que podem produzir efeitos simultâneos.

**Recomendação para Caderno 128:** definir escopo de unicidade, autoridade de coordenação, identidade global de operação, fencing/geração de época quando pertinente, regras de migração de destino, resolução de recibos tardios e reconciliação pós-partição. Sem suporte do provedor, declarar explicitamente o limite e exigir aprovação para qualquer política de retry de efeito irreversível.

**Limite da análise:** nenhum provedor externo ou fluxo distribuído foi testado.

**Estado:** ABERTO.

### A127-09 — Independência probatória dimensional sem regra de agregação que impeça conclusão global indevida
**Prioridade:** P1.

**Referências:** E126-09, em interação com E126-02, E126-04, E126-05 e E126-07.

**Evidência documental observada:** E126-09 trata independência como relativa à alegação e dimensão, diferencia dependência conhecida, independência sustentada e correlação desconhecida, e proíbe escore sem método aprovado.

**Condição de falha:** um relatório resume dimensões diferentes em uma expressão única como “fontes independentes” sem explicar quais dimensões foram avaliadas, quais não foram, como dependências transitivas foram tratadas ou qual cobertura foi alcançada.

**Consequência:** leitores podem interpretar independência parcial como independência integral, superestimar corroboração e contar como múltiplas confirmações fontes que compartilham uma raiz relevante.

**Contraexemplo/caso-limite:** duas organizações coletam dados separadamente, mas usam a mesma autoridade de tempo, a mesma infraestrutura de nuvem e o mesmo conjunto de dados inicial. Um relatório observa independência de coleta e omite dependências de origem e infraestrutura.

**Lacuna:** o texto enumera dimensões, mas não define formato mínimo de relatório, regra de agregação qualitativa, limiar para declarar cobertura suficiente nem linguagem padronizada para dimensões não avaliadas.

**Recomendação para Caderno 128:** exigir matriz por alegação × dimensão × fonte, com estados e evidências separados; proibir rótulo global sem qualificação; definir como dependências comuns afetam cada alegação; registrar cobertura e dimensões não avaliadas. Não converter matriz em escore sem decisão normativa e validação próprias.

**Limite da análise:** nenhuma fonte ou cadeia probatória externa foi auditada.

**Estado:** ABERTO.

### A127-10 — Governança e critérios de saída sem máquina de estados integrada, autoridade de transição e prova de cumprimento
**Prioridade:** P1.

**Referências:** E126-10, transversal a E126-01 a E126-09.

**Evidência documental observada:** E126-10 separa proposta, revisão, aprovação, publicação, implementação, verificação e encerramento; prevê mudança emergencial, recurso, dissenso, transição e rollback. Os demais blocos definem critérios de saída próprios e aprovação do autor.

**Condição de falha:** um bloco satisfaz seus critérios documentais locais, mas depende de outro bloco ainda aberto; ou uma mudança emergencial é publicada e adotada sem prova de expiração, revisão posterior ou retorno; ou diferentes registros usam estados semelhantes com significados incompatíveis.

**Consequência:** maturidade superestimada, encerramento prematuro, adoção parcial contraditória ou perda de rastreabilidade sobre quem autorizou uma transição.

**Contraexemplo/caso-limite:** E126-01 é marcado como concluído porque o perfil foi escrito, embora E126-10 ainda não tenha definido autoridade de aprovação e E126-02 não tenha definido verificação dos consumidores. Um painel resume o bloco como “aprovado”, embora apenas exista texto candidato.

**Lacuna:** não há uma máquina de estados única para artefatos, contratos, achados, cenários e componentes implementados; tampouco uma regra explícita de dependência bloqueante, evidência mínima de transição ou rollback entre estados.

**Recomendação para Caderno 128:** definir taxonomia comum de estados e transições para proposta, revisão, aprovação normativa, especificação congelada, implementação, teste, verificação independente, adoção, suspensão e encerramento. Cada transição deve apontar autoridade, evidência, escopo, versão e dependências satisfeitas. Critérios locais não podem sobrepor bloqueios transversais. Mudanças emergenciais devem ter expiração verificável e revisão obrigatória.

**Limite da análise:** não há processo de governança operacional observado; a crítica incide sobre a especificação documental.

**Estado:** ABERTO.

## 4. Matriz de rastreabilidade E126 → A127

| Bloco examinado | Achado principal | Interações relevantes | Prioridade |
|---|---|---|---|
| E126-01 | A127-01 — identidade e conformidade de perfil | E126-02, 03, 10 | P0 |
| E126-02 | A127-02 — vínculo transacional da atestação | E126-01, 04, 09 | P0 |
| E126-03 | A127-03 — terminação e semântica de ciclos | E126-05, 07, 09 | P0 |
| E126-04 | A127-04 — suspensão e continuidade sob autoridade contestada | E126-02, 09, 10 | P0 |
| E126-05 | A127-05 — universo e prova de cobertura | E126-01, 02, 06 | P0 |
| E126-06 | A127-06 — proveniência de inferências históricas | E126-04, 05, 10 | P1 |
| E126-07 | A127-07 — identidade e linhagem downstream | E126-03, 05, 08, 09 | P1 |
| E126-08 | A127-08 — coordenação de efeitos distribuídos | E126-01, 05, 10 | P1 |
| E126-09 | A127-09 — agregação de independência por dimensão | E126-02, 04, 05, 07 | P1 |
| E126-10 | A127-10 — estados e transições integrados | todos | P1 |

A matriz indica o foco primário de cada achado; não implica que cada bloco possa ser corrigido isoladamente.

## 5. Matriz de dependências e riscos transversais

| Achado | Dependências críticas | Bloqueio que precisa ser tratado |
|---|---|---|
| A127-01 | A127-02, A127-10 | identidade do perfil, compatibilidade e autoridade de versão |
| A127-02 | A127-01, A127-04, A127-09 | vínculo de execução, confiança e independência do verificador |
| A127-03 | A127-01, A127-05, A127-07 | domínio de estados, snapshot e propagação |
| A127-04 | A127-02, A127-09, A127-10 | raiz, evidência e autoridade de transição |
| A127-05 | A127-01, A127-02, A127-06 | origem do universo, aquisição e reconstrução |
| A127-06 | A127-04, A127-05, A127-10 | autoridade, cobertura e versionamento histórico |
| A127-07 | A127-03, A127-05, A127-08, A127-09 | grafo, inventário, efeitos e evidência |
| A127-08 | A127-01, A127-05, A127-10 | identidade, reconciliação e autoridade distribuída |
| A127-09 | A127-02, A127-04, A127-05, A127-07 | raízes comuns e cobertura das dependências |
| A127-10 | todos | estados, autoridade, evidência e dependências |

### Riscos transversais identificados

1. **Circularidade de confiança:** a evidência de um mecanismo pode depender da mesma raiz cuja legitimidade pretende sustentar.
2. **Circularidade de completude:** o universo pode ser definido pelo conjunto que a própria aquisição conseguiu observar.
3. **Circularidade de independência:** fontes podem ser declaradas independentes usando metadados cuja origem é compartilhada.
4. **Divergência semântica:** perfis e estados podem ter o mesmo nome, mas definições ou versões diferentes.
5. **Falsa finalização:** critérios locais podem ser satisfeitos sem dependências transversais.
6. **Perda temporal:** restauração, reprocessamento e atualização retrospectiva podem apagar a distinção entre estado histórico e conhecimento atual.
7. **Agregação excessiva:** um resultado global pode esconder dimensões desconhecidas, destinos não inventariados ou nós não avaliados.
8. **Confusão entre documentação e operação:** um contrato escrito pode ser apresentado como capacidade implementada sem evidência de adoção.

## 6. Cenários T127 — propostas para futura especificação e teste

| ID | Cenário adversarial proposto | Blocos/achados |
|---|---|---|
| T127-01 | dois consumidores afirmam usar o mesmo perfil, mas possuem definições de canonicalização divergentes | E126-01 / A127-01 |
| T127-02 | atestação válida é associada por engano a outra execução concorrente com entradas distintas | E126-02 / A127-02 |
| T127-03 | grafo cíclico não monotônico alterna estados e atinge limite de iteração | E126-03 / A127-03 |
| T127-04 | raiz é contestada durante operação e não existe autoridade alternativa previamente reconhecida | E126-04, 10 / A127-04 |
| T127-05 | API mutável informa fim de paginação, mas omite registros durante alterações concorrentes | E126-05 / A127-05 |
| T127-06 | inferência posterior altera reconstrução sem preservar o que era demonstrável no momento original | E126-06 / A127-06 |
| T127-07 | derivado agregado e cache offline permanecem fora do inventário de destinos conhecidos | E126-07 / A127-07 |
| T127-08 | duas regiões retomam operação após partição e repetem efeito externo com chaves divergentes | E126-08 / A127-08 |
| T127-09 | fontes independentes em coleta compartilham origem de dados, relógio ou infraestrutura | E126-09 / A127-09 |
| T127-10 | critérios locais são marcados como satisfeitos apesar de dependência transversal aberta e mudança emergencial sem expiração | E126-10 / A127-10 |

**Estado dos T127:** cenários propostos; nenhum fixture criado; nenhum teste executado; nenhum resultado experimental obtido.

## 7. Recomendações estruturais para o Caderno 128

A próxima errata deve evitar simplesmente acrescentar mais declarações genéricas. Recomenda-se organizar cada correção em cinco níveis:

1. **Vocabulário normativo:** termos, estados, identidades, escopos e distinções inequívocas.
2. **Contrato verificável:** entradas, saídas, pré-condições, pós-condições, erros, limites e invariantes.
3. **Evidência exigida:** artefatos, proveniência, vínculo causal, integridade e limites de confiança.
4. **Critérios de transição:** autoridade, dependências, condições de bloqueio, expiração e reabertura.
5. **Plano de validação futuro:** cenários, fixtures, oráculos, testes diferenciais e critérios de aceitação — todos identificados como planejados até serem realmente executados.

Para cada A127, o Caderno 128 deverá manter o achado aberto até que exista resposta documental rastreável e critérios de reavaliação. Uma errata posterior não equivale a resolução automática.

## 8. Decisões reservadas ao autor

Permanecem reservadas ao autor: aprovação ou rejeição dos achados; escolha de modelos de confiança e governança; definição de perfis e semânticas; seleção de algoritmos, protocolos, tecnologias e fornecedores; critérios normativos de aceitação; e qualquer decisão de maturidade ou encerramento.

As prioridades P0/P1 deste caderno são avaliações documentais provisórias. Não constituem decisão normativa nem classificação operacional certificada.

## 9. Estado dos achados e preservação histórica

- A125-01 a A125-10 permanecem **ABERTOS**; este caderno não os encerra.
- A127-01 a A127-10 são novos achados documentais e permanecem **ABERTOS**.
- E126-01 a E126-10 permanecem propostas documentais, não aprovadas e não implementadas.
- T127-01 a T127-10 são cenários propostos, não executados.
- Achados anteriores mantêm os estados registrados em seus respectivos cadernos.
- Fórmulas 001–122 e Cadernos 001–126 devem permanecer preservados, sem apagamento, substituição ou renumeração.

## 10. Estado real do trabalho

**Realizado nesta revisão documental:**
- recuperação integral do Caderno 126;
- leitura e análise adversarial dos dez blocos E126;
- formulação de dez achados A127 com prioridade, referência, condição de falha, consequência, caso-limite, lacuna e recomendação;
- matriz E126→A127;
- matriz de dependências e riscos transversais;
- dez cenários T127 propostos;
- registro dos limites e das decisões reservadas ao autor.

**Não realizado:**
- implementação de qualquer contrato;
- criação ou execução de fixtures;
- testes unitários, integração, propriedade, fuzzing ou segurança;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A125 ou A127.

## 11. Conclusão e próxima etapa

A revisão identificou dez lacunas documentais principais: identidade e conformidade de perfis; vínculo transacional da atestação; semântica de ciclos e terminação; continuidade segura sob autoridade contestada; prova de cobertura do universo; proveniência de inferências históricas; identidade e linhagem downstream; coordenação de efeitos externos; agregação de independência probatória; e estados integrados de governança.

O resultado não demonstra que exista falha operacional. Demonstra que, no texto examinado, ainda faltam definições ou vínculos suficientes para sustentar algumas garantias pretendidas sem risco de interpretações divergentes.

**Estado final:** A125 permanece aberto; A127-01 a A127-10 permanecem abertos; T127 propostos e não executados; nenhuma implementação ou validação computacional realizada; Fórmulas 001–122 e Cadernos 001–126 preservados como requisito de continuidade.

**Próxima etapa recomendada:** Caderno Técnico Experimental 128 — Errata Controlada dos Achados A127, mantendo a cadeia cumulativa, sem renumerar ou substituir registros anteriores.
