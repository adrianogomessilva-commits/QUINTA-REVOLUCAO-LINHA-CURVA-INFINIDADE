# Caderno Técnico Experimental 161 — Matriz de resolução dos achados A160 e revisão do modelo de dependências, estados e decisão

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** matriz documental de resolução e revisão conceitual; não constitui decisão normativa, implementação, teste ou validação operacional  
**Documento-base:** Caderno Técnico Experimental 160  
**Blob SHA da base recuperada:** `9f35efa818dcaa1d05900edeb83392ebaaa26a81`  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo e regra de leitura

Este caderno transforma os 36 achados A160-01..A160-36 em obrigações de tratamento rastreáveis. Em paralelo, propõe uma revisão do modelo de dependências, dos estados e do pacote de decisão.

A palavra **resolução** é usada aqui em sentido de trabalho documental: identificar o que precisa mudar, quem possui autoridade para decidir, que evidência seria necessária e o que continua bloqueado. Ela **não** significa que um achado esteja resolvido na realidade, implementado ou validado.

Quatro distinções são obrigatórias:

1. **Correção textual:** o documento passa a descrever melhor o problema ou a regra.
2. **Resolução conceitual:** a definição é coerente, delimitada e resiste a contraexemplos documentais.
3. **Verificação empírica ou técnica:** evidência externa ao texto demonstra uma propriedade em contexto delimitado.
4. **Validação operacional ou auditoria independente:** atividade própria, com escopo, competência, método e evidência correspondentes.

Uma correção textual nunca promove automaticamente um item aos níveis seguintes. A ausência de dados não equivale a resultado favorável; ausência de objeção conhecida não equivale a ausência de objeção; e decisão do autor não substitui autorização legal, institucional ou de terceiros quando estas forem aplicáveis.

## 2. Base examinada, preservação e limites

O Caderno 160 foi recuperado do repositório. O blob SHA conferido foi `9f35efa818dcaa1d05900edeb83392ebaaa26a81`, com 36.074 caracteres no conteúdo recuperado.

A base contém 36 achados A160, 20 cenários T160 e 36 correções documentais candidatas. Este caderno preserva esses identificadores e não altera retroativamente o documento 160.

A sequência cumulativa das Fórmulas 001–122 e dos Cadernos Técnicos 001–160 permanece preservada. Este documento acrescenta o Caderno 161, sem apagar, substituir ou renumerar registros anteriores.

**Limite da revisão:** não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos. Nenhuma arquitetura foi escolhida. Nenhuma decisão normativa foi tomada em nome do autor. Não há validação operacional nem auditoria independente declarada.

## 3. Vocabulário de tratamento

Cada achado recebe uma classificação de tratamento e uma condição de avanço:

- **TD — tratado documentalmente:** a proposta de redação ou estrutura foi especificada neste caderno; não significa comprovação.
- **PT — parcialmente tratado:** existe direção de correção, mas faltam definições, exemplos, autoridade ou critérios.
- **PA — pendente de decisão do autor:** envolve finalidade, princípios, limites ou escolha normativa reservada ao criador.
- **EF — exige evidência futura:** depende de fontes, proveniência, observação, dados ou avaliação de contexto ainda não disponíveis.
- **IT — exige implementação/teste futuro:** só pode ser verificado em artefato executável ou ambiente real; nenhuma implementação ou teste está autorizado por este registro.
- **EX — depende de autoridade externa ou direitos de terceiros:** não pode ser resolvido por decisão unilateral do autor ou do assistente.
- **AB — aberto:** continua sem resolução suficiente; pode coexistir com qualquer classificação anterior.

Essas classes não formam escala, pontuação ou ranking. Um mesmo achado pode receber mais de uma classe. Nenhuma contagem de TD/PT deve ser interpretada como índice de prontidão.

## 4. Matriz individual de tratamento A160

| Achado | Obrigação de tratamento neste ciclo | Classe atual | Condição mínima para reavaliação |
|---|---|---|---|
| A160-01 | Definir semântica de cada aresta: relação, direção, escopo, condição, fonte e consequência; fornecer exemplos de arestas válidas e inválidas. | PT / IT / AB | Revisores distinguem tipos sem ambiguidade em exemplos adversariais; implementação futura deve preservar os campos. |
| A160-02 | Separar dependência necessária, condicionante, recomendada e informativa; justificar teste de remoção. | PT / PA / AB | Cada classificação aponta conclusão afetada e explica o que ocorre se a relação for removida. |
| A160-03 | Registrar ciclos, premissas provisórias, ponto de fixação, responsável e gatilho de revisão. | PT / PA / AB | Todo ciclo identificado tem tratamento explícito ou permanece bloqueio declarado. |
| A160-04 | Separar precedência lógica, temporal e operacional; não inferir ordem cronológica a partir de necessidade lógica. | TD / IT / AB | Exemplos demonstram paralelismo permitido e ordem realmente obrigatória. |
| A160-05 | Delimitar cada bloqueio por conclusão, ação, escopo, ator, ambiente e versão. | PT / PA / IT / AB | Não restam bloqueios genéricos sem objeto ou justificativa de exceção. |
| A160-06 | Distinguir autoridade autoral, institucional, operacional, legal e direitos dos afetados. | PT / PA / EX / AB | Competência e limite de cada decisão identificados no contexto concreto. |
| A160-07 | Definir independência por proveniência, cadeia de geração, controle e falhas comuns. | PT / EF / AB | Fontes e dependências comuns examinadas; independência qualificada, nunca presumida por quantidade. |
| A160-08 | Relacionar suficiência ao tipo de afirmação, consequência, reversibilidade, exposição e custo de erro. | PT / PA / EF / AB | Padrão de evidência justificado para cada classe de consequência, sem nota universal. |
| A160-09 | Tornar “não aplicável” justificável, contestável, versionado e sensível a fluxos indiretos. | PT / EF / IT / AB | Fronteira e justificativa examinadas incluindo logs, metadados, cópias e integrações. |
| A160-10 | Preservar qualificadores epistêmicos em tabelas, resumos, exportações e interfaces. | TD / IT / AB | Especificação define invariância dos qualificadores; teste futuro verifica perda ou abreviação indevida. |
| A160-11 | Definir transições com evento, pré-condição, autoridade, evidência, versão e trilha. | PT / IT / AB | Transições válidas, inválidas e excepcionais são distinguíveis e verificáveis. |
| A160-12 | Separar eixos de estado; abolir interpretação como escala linear única. | TD / PA / IT / AB | Combinações possíveis, impossíveis e desconhecidas explicitadas e submetidas a revisão. |
| A160-13 | Acrescentar responsável, data de corte, versão, escopo, evidências e ressalvas aos critérios de parada. | TD / IT / AB | Toda parada registra metadados e autoridade competente, sem inferir suficiência pelo preenchimento. |
| A160-14 | Classificar impacto de reabertura como direto, transitivo, não afetado ou desconhecido. | PT / IT / AB | Casos de mudança local e propagação demonstram rastreabilidade sem presumir ausência de impacto. |
| A160-15 | Limitar alegações ao universo, período, fontes e método efetivamente examinados. | TD / EF / AB | Cobertura, exclusões e incerteza residual são registradas para cada conclusão material. |
| A160-16 | Impedir que volume documental substitua resolução de incompatibilidades e contraprovas. | TD / PT / AB | Critério de parada mostra o que resistiu, o que foi refutado e o que permanece aberto. |
| A160-17 | Separar núcleo comum de comparação e anexos específicos de cada arquitetura. | PT / PA / AB | Diferenças estruturais e campos não comparáveis são justificados sem equivalência artificial. |
| A160-18 | Incluir alternativa zero, reformulação do problema e alternativas novas; declarar conjunto não exaustivo. | TD / PA / AB | Autor decide se o espaço de opções é adequado; nenhuma lista é tratada como exaustiva por padrão. |
| A160-19 | Tratar qualquer combinação como alternativa nova, com identidade, contratos, falhas e contraprovas próprios. | TD / IT / PA / AB | Contratos e dependências da composição são examinados sem herdar validação dos componentes. |
| A160-20 | Distinguir reversibilidade técnica, jurídica, econômica, social, informacional e humana; registrar dano residual. | PT / PA / EX / EF / AB | Efeitos diretos, indiretos e sobre terceiros avaliados no contexto real. |
| A160-21 | Diferenciar custo conhecido, estimado, limite plausível e desconhecido; identificar quem paga e quem se beneficia. | TD / EF / PA / AB | Desconhecidos materiais visíveis; nenhuma ausência de estimativa tratada como zero. |
| A160-22 | Definir modelo de ameaça, ativos, adversários, capacidades, fronteiras, premissas e exclusões. | PT / PA / EF / AB | Modelo contextual validado por competência apropriada; alegações limitadas ao modelo declarado. |
| A160-23 | Identificar pessoas afetadas, direitos, contestação, correção, recurso e reparação. | PT / PA / EX / EF / AB | Avaliação concreta de impacto e competência; aprovação interna não substitui direitos externos. |
| A160-24 | Definir exceção com gatilho, escopo mínimo, autoridade, expiração, revisão e vedação à renovação tácita. | TD / PA / EX / IT / AB | Toda exceção expira, é expressamente reautorizada por autoridade competente ou permanece bloqueada. |
| A160-25 | Associar a cada alegação central uma observação potencialmente refutadora e método de busca. | PT / EF / AB | Contraprovas plausíveis e limites de falsificação são registrados antes de declarar suficiência. |
| A160-26 | Permitir mudança controlada de critério com justificativa, evidência nova, versionamento e reaplicação simétrica. | TD / IT / AB | Histórico preservado e todas as alternativas reavaliadas sob a mesma versão. |
| A160-27 | Mitigar viés de ordem, linguagem, extensão e enquadramento; preservar argumentos contrários. | PT / PA / AB | Revisão adversarial verifica simetria substantiva, não apenas formato idêntico. |
| A160-28 | Registrar conflitos entre requisitos inegociáveis sem ponderação automática; identificar autoridade competente. | PT / PA / EX / AB | Conflito permanece explícito até decisão legítima; IA não inventa hierarquia normativa. |
| A160-29 | Preservar dissenso, fundamentos, evidências, incerteza e mecanismo de resolução. | TD / PT / AB | Nenhuma divergência material desaparece por resumo ou alegação de consenso. |
| A160-30 | Avaliar qualidade dos campos por especificidade, rastreabilidade, evidência, incerteza e contestabilidade. | PT / EF / IT / AB | Revisão substantiva localiza origem e limites de afirmações materiais. |
| A160-31 | Governar suspensão com motivo, lacunas, responsável, evento de revisão e condições de saída. | TD / PA / AB | Suspensão não se converte em aprovação tácita nem em estado sem revisão. |
| A160-32 | Definir preservação, retenção, eliminação, revogação de acesso e transferência de responsabilidade no encerramento. | PT / PA / EX / IT / AB | Obrigações e responsáveis identificados antes do encerramento efetivo. |
| A160-33 | Vincular decisões a contexto, ambiente, população, versão, período e pressupostos. | TD / IT / EF / AB | Mudança material dispara avaliação de aplicabilidade; extrapolação não é automática. |
| A160-34 | Inventariar fornecedores, operadores, infraestrutura, concentração, substituição, contrato e saída. | PT / EF / IT / AB | Dependências externas críticas identificadas e condições reais verificadas. |
| A160-35 | Avaliar gaming, deslocamento de objetivo e efeitos distributivos antes de métricas futuras. | PT / PA / EF / IT / AB | Indicadores não decidem isoladamente; efeitos perversos e indicadores de equilíbrio são examinados. |
| A160-36 | Permitir revisão do próprio enquadramento, vocabulário, método e possibilidade de abandonar a matriz. | PT / PA / AB | Revisão consegue propor categorias externas ao modelo e demonstrar quando a estrutura é inadequada. |

### 4.1 Leitura consolidada da matriz

A matriz não declara nenhum A160 formalmente fechado. As classes TD indicam que há uma resposta documental candidata neste caderno; PT indica que a resposta continua incompleta; PA e EX reservam decisões a quem possui competência; EF e IT apontam dependências que não podem ser satisfeitas por redação.

A classificação é deliberadamente conservadora. Não se converte “proposta descrita” em “problema resolvido”. A reavaliação de cada linha exige evidência específica e registro de versão. Achados relacionados podem compartilhar uma obrigação, mas não podem ser fundidos de modo a perder rastreabilidade individual.

## 5. Proposta candidata de tipagem das dependências

A taxonomia abaixo é uma proposta de linguagem para revisão. Não está aprovada pelo autor e não deve ser tratada como ontologia definitiva.

### 5.1 Tipos candidatos

- **Lógica:** uma conclusão não decorre validamente sem determinada premissa ou definição.
- **Temporal:** um evento precisa ocorrer antes de outro por razão cronológica demonstrável.
- **Evidencial:** uma afirmação depende de fonte, observação, proveniência ou verificação.
- **Normativa:** uma decisão depende de princípio, regra, autorização ou competência legítima.
- **Operacional:** uma atividade depende de recurso, capacidade, interface, ambiente ou condição de execução.
- **Externa:** a relação depende de fornecedor, instituição, infraestrutura, pessoa ou entidade fora do controle direto do projeto.
- **Condicional:** a relação só se ativa sob uma condição explicitada e testável.

Uma relação pode ter mais de um tipo, mas cada tipo adicional precisa de justificativa própria. Não usar rótulos múltiplos para esconder ambiguidade. Se o tipo não puder ser determinado, registrar **tipo desconhecido**, sem adivinhar.

### 5.2 Campos mínimos de uma aresta candidata

Cada relação deveria registrar:

1. Identificador único e versão.
2. Nó de origem e nó de destino.
3. Tipo de relação e direção.
4. Semântica explícita: “necessária para”, “condiciona”, “precede”, “informa”, “autoriza”, “é evidência de” ou outra definição controlada.
5. Conclusão, ação ou objeto afetado.
6. Escopo: ator, ambiente, população, dado, finalidade e período.
7. Condição de ativação e condição de desativação.
8. Fonte e proveniência.
9. Responsável pela proposta e autoridade de aprovação, quando aplicável.
10. Consequência da ausência: bloqueio, ressalva, redução de escopo, pesquisa adicional ou nenhuma consequência.
11. Evidência que sustenta a relação e evidência que poderia refutá-la.
12. Estado de conhecimento: confirmado no escopo, candidato, contestado, desconhecido ou revogado.
13. Ciclo associado e premissas provisórias, quando houver.
14. Data de revisão e evento que exige reavaliação.

### 5.3 Necessidade, força e remoção

Não usar “dependência” como sinônimo automático de obrigação. A relação deve declarar se é necessária, condicionante, recomendada ou informativa. A pergunta de remoção é: **se esta relação for retirada, qual conclusão deixa de ser válida, qual ação fica insegura ou qual incerteza aumenta?**

Se a resposta não puder ser identificada, a aresta pode estar descrevendo associação, preferência ou conveniência, não dependência. A ausência de relação também não prova independência.

### 5.4 Ciclos e premissas provisórias

Um ciclo não deve ser eliminado por ordenação editorial. Registrar:
- membros do ciclo;
- tipos das arestas;
- conclusão que fica circular;
- premissa provisória introduzida, se alguma;
- autoridade que aceitou a premissa para fins limitados;
- escopo e prazo da premissa;
- evidência necessária para substituí-la;
- consequências se a premissa falhar.

Premissa provisória não é fato confirmado, nem autorização geral. Se não houver modo legítimo de romper o ciclo, mantê-lo como bloqueio explícito.

## 6. Modelo multidimensional de estados

A proposta abandona a ideia de que todos os itens avançam por uma única sequência linear. Um objeto pode estar documentalmente analisado, normativamente indecidido, empiricamente desconhecido e operacionalmente inexistente ao mesmo tempo.

### 6.1 Eixos candidatos

| Eixo | Pergunta que responde | Valores candidatos |
|---|---|---|
| Análise | O objeto foi examinado? | não iniciado; em análise; análise delimitada; análise reaberta |
| Decisório | Existe decisão competente? | não submetido; pendente; decidido; suspenso; revogado |
| Evidencial | Qual é a sustentação da afirmação? | desconhecida; alegada; documentada; corroborada no escopo; contradita; insuficiente |
| Operacional | O que existe na prática? | inexistente; especificado; implementado; executado; efeito observado; interrompido |
| Autorização | Há permissão válida para esta ação? | não solicitada; pendente; autorizada no escopo; expirada; negada; revogada |
| Auditoria | Houve revisão independente adequada? | não realizada; planejada; em curso; concluída com ressalvas; concluída no escopo; contestada |
| Uso | Qual é a situação de uso? | proibido; não habilitado; limitado; ativo no escopo; suspenso; encerrado |

Os valores são rótulos candidatos, não uma escala de maturidade. “Concluída no escopo” nunca significa verdade absoluta ou segurança universal. “Documentada” não equivale a “comprovada”. “Autorizada” não significa que a ação foi executada. “Executada” não significa que o efeito pretendido ocorreu.

### 6.2 Estado desconhecido e ausência

Cada eixo admite **desconhecido** quando a informação não está disponível ou não pode ser determinada. Desconhecido não é sinônimo de não iniciado, falso, zero ou não aplicável.

“Não aplicável” exige:
- justificativa explícita;
- delimitação de fronteira;
- exame de efeitos indiretos;
- autor da classificação;
- versão e data;
- possibilidade de contestação.

### 6.3 Coerência entre eixos

A coerência não exige que todos os eixos tenham o mesmo valor. Exige que combinações incompatíveis sejam detectadas. Exemplos:
- autorização expirada + uso ativo: conflito que exige bloqueio ou revisão;
- efeito observado + operação inexistente: requer explicação de proveniência e temporalidade;
- auditoria concluída + evidência contradita posterior: auditoria histórica permanece registrada, mas atualidade da conclusão deve ser reavaliada;
- decisão pendente + uso ativo: não inferir legitimidade a partir do uso;
- implementação existente + autorização ausente: existência técnica não concede permissão.

## 7. Transições e trilha de eventos

A transição de estado deve ser representada como evento, não como simples edição de campo. A proposta mínima de evento inclui:
- identificador único;
- objeto e eixo afetados;
- estado anterior e estado posterior;
- instante e referência temporal;
- ator que iniciou e ator que autorizou;
- motivo;
- evidência associada;
- versão das regras e do objeto;
- escopo;
- resultado da transição;
- ressalvas, efeitos colaterais e dependências;
- relação com evento anterior ou evento que corrige.

### 7.1 Transições que não podem ser inferidas

- “documentado” → “comprovado” não pode ocorrer apenas porque o texto foi revisado.
- “decidido” → “autorizado” exige competência e autorização próprias.
- “autorizado” → “executado” exige registro de execução.
- “executado” → “efeito confirmado” exige observação do efeito e nexo sustentado.
- “suspenso” → “ativo” exige evento de retomada e reavaliação das condições.
- “revogado” → “autorizado” exige nova autorização; não se restaura por simples reversão de interface.
- “auditoria concluída” → “auditoria atual” não é automático após mudança de versão ou contexto.

### 7.2 Transições excepcionais

Toda exceção deve ter escopo mínimo, autoridade, motivo, expiração, revisão posterior e registro imutável de que a condição normal não foi satisfeita. Exceção não reescreve a história nem apaga bloqueio residual.

### 7.3 Duplicação, ordem e correção

Eventos repetidos, atrasados ou fora de ordem não devem produzir transições contraditórias. A especificação futura precisará definir identidade, idempotência, causalidade, correção, compensação e tratamento de eventos ausentes. A correção de um registro não deve apagar o evento original; deve produzir relação explícita entre o registro original e sua retificação.

## 8. Pacote de decisão revisado — estrutura candidata

O pacote de decisão deve informar, não induzir uma escolha. A estrutura candidata é:

1. **Identidade e versão:** problema, objeto, autor da proposta, data, versão e histórico.
2. **Pergunta decisória:** o que exatamente precisa ser decidido e o que está fora da decisão.
3. **Finalidade e limites:** benefícios pretendidos, usos vedados, população e contexto.
4. **Alternativa zero:** não construir, não implantar, suspender ou encerrar; custos e consequências da inação.
5. **Alternativas abertas:** A–D, opções novas e reformulações; declarar que o conjunto não é necessariamente exaustivo.
6. **Modelo de ameaça:** ativos, adversários, capacidades, superfícies, fronteiras, premissas e exclusões.
7. **Dependências:** arestas tipadas, fornecedores, operadores, infraestrutura e pontos únicos de falha.
8. **Evidência:** fontes, proveniência, independência, cobertura, contradições e limites.
9. **Efeitos e pessoas afetadas:** impactos diretos/indiretos, distribuição de benefícios e danos, direitos, contestação e reparação.
10. **Reversibilidade:** técnica, jurídica, econômica, social, informacional e humana; dano residual.
11. **Custos e incertezas:** valores conhecidos, estimados, limites plausíveis e desconhecidos; quem suporta cada custo.
12. **Critérios e conflitos:** critérios, justificativa, versão, conflitos entre requisitos e autoridade competente.
13. **Falsificação:** observações que enfraqueceriam as alegações centrais e método para procurá-las.
14. **Dissenso:** posições divergentes, evidência contrária e questões não resolvidas.
15. **Exceções e urgência:** gatilhos, expiração, escopo, revisão e proibição de renovação tácita.
16. **Opções de saída:** prosseguir sob condições, limitar, suspender, pesquisar, reformular ou encerrar.
17. **Preservação e encerramento:** retenção, eliminação, revogação de acesso e transferência de obrigações.
18. **Autoridade e autorização:** quem decide cada matéria, competência e limites.
19. **Riscos residuais:** o que permanece desconhecido, aceito, mitigado ou bloqueado.
20. **Registro da decisão:** decisão, justificativa, dissenso, escopo, prazo e condições de reabertura.

### 8.1 Proibição de pontuação automática

Não somar critérios heterogêneos em nota global de arquitetura. Não converter severidade qualitativa em ranking. Não usar pesos, médias ou cores para substituir julgamento legítimo. Se futuramente o autor desejar métricas, sua finalidade, validade, limites e efeitos de incentivo precisarão de decisão e estudo próprios.

### 8.2 Simetria sem falsa equivalência

As alternativas devem responder ao núcleo comum, mas podem exigir anexos específicos. Campo não comparável deve ser identificado como tal. Texto igualmente longo não prova tratamento equivalente; uma opção pode exigir mais explicação por ter mais dependências ou riscos.

## 9. Autoridade e decisões reservadas

### 9.1 Matérias reservadas ao autor

Permanecem reservadas ao criador/proponente:
- finalidade última do projeto;
- princípios e valores que pretende incorporar;
- limites normativos e usos proibidos;
- aceitação ou rejeição de alternativas;
- escolha de arquitetura;
- autorização para implementação, criação de fixtures e execução de testes;
- decisão de prosseguir, suspender, reformular ou encerrar;
- aprovação de qualquer mudança normativa no registro cumulativo.

O assistente pode apresentar opções, consequências, lacunas, objeções e contraexemplos; não pode transformar uma proposta em decisão do autor.

### 9.2 Competências que podem ser externas

Dependendo do contexto real, podem ser necessárias autorizações e avaliações de instituições, operadores, especialistas, titulares de direitos, autoridades regulatórias ou pessoas afetadas. A identidade e competência dessas entidades não são presumidas neste documento. A aprovação autoral não substitui obrigações externas aplicáveis.

## 10. Critérios de parada e reabertura

### 10.1 Parada documental

Uma etapa pode ser descrita como documentalmente delimitada apenas quando:
- objeto, versão, escopo e período estão identificados;
- fontes examinadas e não examinadas estão declaradas;
- contraprovas relevantes foram registradas;
- contradições e dissensos permanecem visíveis;
- desconhecidos materiais não foram convertidos em zero;
- dependências e bloqueios têm objeto definido;
- o resultado não extrapola a cobertura examinada;
- há responsável, data de corte e justificativa.

Isso não significa que o problema foi resolvido ou que o sistema está pronto para uso.

### 10.2 Parada por insuficiência

A investigação deve permanecer suspensa ou limitada quando:
- uma premissa crítica não possui sustentação;
- uma autoridade necessária não foi identificada ou não autorizou;
- direitos de terceiros permanecem sem avaliação;
- o modelo de ameaça não corresponde ao ambiente;
- uma alegação central não pode ser falsificada ou observada;
- custos ou danos desconhecidos podem ser materiais;
- conflito normativo não tem autoridade legítima para resolvê-lo;
- a alternativa zero não foi considerada;
- a mudança de contexto invalida a aplicabilidade do material anterior.

### 10.3 Reabertura

Reabrir quando houver:
- nova evidência ou evidência contraditória;
- mudança de finalidade, população, contexto, ambiente ou ameaça;
- mudança de versão, dependência, fornecedor ou operador;
- alteração de critério ou autoridade;
- incidente, efeito inesperado ou dano residual;
- revogação, expiração ou contestação de autorização;
- descoberta de ciclo, dependência ou categoria omitida;
- erro na própria metodologia de análise.

A avaliação de impacto deve classificar dependências diretas, transitivas, possivelmente afetadas, não afetadas com justificativa ou desconhecidas. “Não afetado” não pode ser presumido pela ausência de alerta.

## 11. Contraexemplos para testar a própria matriz 161

Os casos abaixo são desafios documentais, não testes executados:

- **T161-01 — Aresta semanticamente ambígua:** duas equipes interpretam “depende de” como relação lógica e temporal, respectivamente. A matriz deve detectar a ambiguidade.
- **T161-02 — Ciclo oculto por premissa:** uma premissa provisória é copiada para documentos posteriores sem o rótulo. A trilha deve revelar a perda.
- **T161-03 — Independência aparente:** fontes diferentes compartilham o mesmo dado primário. A matriz não pode contar fontes como independência.
- **T161-04 — Estado multidimensional inconsistente:** uso ativo, autorização expirada e decisão antiga ainda válida no arquivo. O conflito precisa ser visível.
- **T161-05 — Evento duplicado:** a mesma autorização chega duas vezes. A especificação futura deve evitar duplicação de efeito.
- **T161-06 — Evento fora de ordem:** revogação chega antes de um evento atrasado de autorização. O estado final não pode reativar indevidamente o uso.
- **T161-07 — Terceiro invisível:** a ficha não identifica uma população afetada indireta. A revisão deve permitir categoria nova.
- **T161-08 — Alternativa zero omitida:** todas as alternativas pressupõem construir. O pacote deve rejeitar o enquadramento fechado.
- **T161-09 — Custo desconhecido tratado como baixo:** a falta de estimativa não pode ser vantagem comparativa.
- **T161-10 — Reversão sem reparação:** dado é apagado localmente, mas cópias e decisões de terceiros persistem.
- **T161-11 — Métrica como alvo:** o indicador melhora porque os registros foram suprimidos.
- **T161-12 — Exceção permanente:** prorrogações sucessivas convertem urgência em rotina.
- **T161-13 — Critério alterado seletivamente:** uma regra é modificada para beneficiar uma alternativa sem reavaliar as demais.
- **T161-14 — Auditoria dentro do próprio vocabulário:** a matriz não reconhece um tipo de dano que suas categorias não contemplam.
- **T161-15 — Decisão sem autoridade:** uma decisão tecnicamente bem documentada é tomada por ator sem competência.
- **T161-16 — Prontidão por preenchimento:** todos os campos estão presentes, mas são vagos e sem proveniência.
- **T161-17 — Bloqueio excessivo:** uma dependência informativa impede atividade que poderia ocorrer em paralelo.
- **T161-18 — Bloqueio insuficiente:** dependência externa crítica não identificada permite conclusão prematura.
- **T161-19 — Contexto alterado:** resultado de laboratório é aplicado a população e ambiente diferentes.
- **T161-20 — Suspensão sem saída:** a decisão fica suspensa sem evento ou condição de revisão.
- **T161-21 — Retificação que apaga história:** registro corrigido substitui o original e elimina a cadeia de responsabilidade.
- **T161-22 — Dissenso resumido como consenso:** objeção minoritária desaparece na síntese executiva.
- **T161-23 — Requisito inegociável conflitante:** o pacote tenta resolver conflito de direitos por soma implícita.
- **T161-24 — Dano residual distribuído:** quem recebe o benefício não é quem suporta o dano de reversão.

## 12. Condições para um futuro fechamento formal

Nenhum achado A160 é fechado por este caderno. Para eventual fechamento individual, exigir:
1. identificador e versão exatos do achado;
2. descrição precisa da alegação que está sendo encerrada;
3. escopo e contexto;
4. correção aplicada e sua natureza;
5. evidência que sustenta a correção;
6. contraprova relevante e resultado;
7. limitações e riscos residuais;
8. autoridade competente para aceitar a conclusão;
9. critério de reabertura;
10. registro de dissenso, se houver.

Um achado documental pode ser fechado apenas quanto à qualidade e suficiência do texto, sem declarar resolvida a propriedade técnica ou operacional correspondente. O tipo de fechamento deve ser explícito. Fechamento documental não deve ser exportado como “resolvido” sem qualificador.

## 13. Resultado deste caderno

- Caderno 160 recuperado como base, com blob SHA conferido.
- 36 achados A160 mapeados individualmente.
- Cada linha recebeu obrigação de tratamento e condição mínima de reavaliação.
- Proposta candidata de sete tipos de dependência elaborada.
- Campos mínimos de aresta, tratamento de ciclos e teste de remoção especificados.
- Sete eixos multidimensionais de estado propostos.
- Regras candidatas de transição e trilha de eventos descritas.
- Pacote de decisão reorganizado em 20 partes, incluindo alternativa zero, modelo de ameaça, terceiros afetados, custos desconhecidos, falsificação, dissenso, reversibilidade e saída.
- Critérios de parada, insuficiência e reabertura revisados.
- 24 contraexemplos T161 registrados para questionar também a própria matriz.
- Nenhum achado A160 formalmente fechado.
- Nenhuma arquitetura escolhida ou aprovada.
- Nenhuma pontuação automática criada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional ou auditoria independente.
- P143-01 permanece N2 — candidata documental em revisão.

## 14. Próxima etapa proposta

**Caderno Técnico Experimental 162 — Revisão adversarial da matriz de resolução A160, da tipagem de dependências e do modelo multidimensional de estados.**

A próxima revisão deverá tentar refutar cada classificação da matriz 161, procurar tipos de dependência omitidos, combinações de estados não cobertas, transições contraditórias, efeitos de eventos fora de ordem e vieses introduzidos pelo próprio pacote de decisão. Deve manter abertas as decisões autorais e externas.

**Princípio de continuidade:** aperfeiçoar não é acumular texto nem declarar vitória; é tornar as afirmações mais delimitadas, as incertezas mais visíveis, as decisões mais legítimas e os erros mais fáceis de detectar.
