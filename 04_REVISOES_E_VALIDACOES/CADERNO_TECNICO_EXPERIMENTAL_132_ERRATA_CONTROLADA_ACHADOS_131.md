# Caderno Técnico Experimental 132 — Errata controlada dos achados A131

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental controlada; contratos candidatos; não aprovada, não implementada e não validada  
**Base imediata:** Caderno Técnico Experimental 131 — Revisão Adversarial Integrada do Caderno 130  
**Objeto examinado:** arquivo integral recuperado; Blob SHA `7be578a37658d7e0f59524669bdc9b84005a7e08`; 30.532 caracteres.

## 1. Objetivo e limites

Este caderno responde individualmente aos achados A131-01 a A131-10. As erratas E132-01 a E132-10 propõem complementos contratuais para reduzir ambiguidades documentais, explicitar fronteiras e tornar futuras verificações mais reproduzíveis.

As propostas não são decisões do autor, implementação, certificação ou demonstração de segurança. Onde existirem alternativas legítimas, são apresentados tradeoffs sem escolha normativa em nome do autor. Um critério documental não prova que exista mecanismo técnico correspondente.

**Limites:** Caderno 131 recuperado integralmente. Não houve implementação, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, auditoria independente ou validação operacional, computacional, criptográfica ou de segurança. T132 são cenários propostos, não experimentos. Esta revisão não é auditoria integral do repositório.

Preservar Fórmulas 001–122 e Cadernos 001–131 sem apagamento, substituição ou renumeração. O Caderno 132 é aditivo. Autoria e decisões normativas permanecem com Adriano Gomes da Silva.

## 2. Convenções adicionais

- **Especificação normativa:** definição aprovada pelo autor que estabelece comportamento esperado.
- **Perfil:** seleção versionada e identificável de regras aplicáveis a um domínio.
- **Artefato de conformidade:** conjunto versionado de vetores, casos e resultados esperados; sua cobertura é limitada ao que contém.
- **Observação independente:** observação cuja cadeia de confiança não depende exclusivamente do componente ou da raiz que está sendo avaliado.
- **Universo declarado:** população informada por uma fonte; não equivale necessariamente ao universo pretendido.
- **Universo defensável:** população cujo escopo, proveniência e limitações são explicitáveis; não implica completude absoluta.
- **Intenção lógica:** identidade persistente da operação pretendida, distinta de cada tentativa, recibo, efeito e compensação.
- **Núcleo mínimo:** conjunto reduzido de conceitos e transições que pode ser definido sem depender circularmente de todos os módulos.
- **INDETERMINADO:** estado legítimo quando a evidência ou regra não permite conclusão.
- **Contrato candidato:** proposta que só se torna normativa após decisão explícita do autor.

Princípios mantidos: ausência de evidência não é evidência de ausência; desconhecido não é zero, falso ou concluído; digest não prova legitimidade nem causalidade; correção posterior não apaga evento histórico; e nenhuma alegação pode exceder o escopo da evidência.

## 3. Erratas controladas E132

### E132-01 — Cadeia de conformidade entre especificação, perfil, parser e execução
**Achado respondido:** A131-01 (P0).

**Objetivo:** vincular a regra semântica aprovada à implementação efetivamente usada, sem tratar o nome de versão como prova suficiente.

**Contrato candidato:**
1. Separar identificador da especificação, versão normativa, identificador do perfil, versão do artefato de conformidade, identidade do parser, dependências relevantes e identidade da execução.
2. Cada resultado de conformidade deve apontar para os bytes exatos da especificação e do perfil, versão do corpus, configuração, parser e ambiente declarados.
3. A relação entre especificação e corpus deve ser explícita: quais cláusulas são cobertas, quais casos não são cobertos, quais resultados são obrigatórios e quais são informativos.
4. Um resultado positivo significa somente que os casos executados passaram sob o escopo documentado; não prova ausência de divergência em casos não cobertos.
5. Divergência entre implementação e especificação deve ser registrada como não conformidade ou INDETERMINADO, conforme regra previamente aprovada; não se escolhe silenciosamente o comportamento mais permissivo.
6. Implementações distintas devem ser comparadas por corpus comum e relatório de divergências, sem presumir equivalência pela mesma etiqueta de versão.
7. Atualização de Unicode, bibliotecas, parser, regras numéricas ou defaults exige identificação de mudança e análise de compatibilidade; mudança material gera nova versão ou declaração explícita de não equivalência.
8. Downgrade, fallback e negociação devem registrar perfil ofertado, aceito e realmente aplicado. Fallback não pode alterar semântica sem deixar evento rastreável.
9. Vetores normativos devem ter autoridade, processo de publicação, revisão, retirada e histórico de alterações definidos pelo autor ou autoridade por ele reconhecida.
10. Migração preserva entrada original, saída transformada, ferramenta, parâmetros, perdas conhecidas e relatório de conformidade; não sobrescreve a origem.

**Invariantes candidatos:**
- mesmo nome de versão não implica mesma execução;
- corpus aprovado não prova cobertura universal;
- resultado de conformidade é limitado ao corpus, perfil, implementação e ambiente identificados;
- divergência material nunca é resolvida por default silencioso;
- identidade de bytes e equivalência semântica continuam predicados distintos.

**Tradeoffs reservados:** corpus amplo aumenta custo e cobertura; corpus mínimo facilita execução, mas deixa mais comportamento sem exame. Rejeição estrita favorece consistência, mas reduz compatibilidade. A escolha cabe ao autor.

**Casos-limite:** versões diferentes de tabela Unicode; parser atualizado sem alteração de perfil; caso não coberto pelo corpus; fallback para perfil antigo; resultado positivo em ambiente diferente do de produção.

**Critérios de saída:** cadeia de identidade especificação→perfil→corpus→implementação→execução; matriz de cobertura; política de divergência e fallback; versionamento e governança de vetores; exemplos de migração; decisão explícita do autor.

**Estado:** A131-01 permanece ABERTO.

### E132-02 — Matriz de independência da observação e cobertura da cadeia causal
**Achado respondido:** A131-02 (P0).

**Objetivo:** limitar alegações causais àquilo que foi efetivamente observado e explicitar dependências comuns entre executor, observador e verificador.

**Contrato candidato:**
1. Decompor a cadeia em entrada disponibilizada, entrada consumida, processo, ambiente, saída produzida, coleta, armazenamento e verificação.
2. Para cada elo, registrar componente responsável, raiz de confiança, método de observação, evidência, cobertura e limitações.
3. Classificar a observação como autorrelatada, corroborada por fonte distinta, independente no escopo investigado ou não observável. A classificação é por elo, não por sistema inteiro.
4. Fontes que compartilham a mesma raiz, administrador, credencial, sensor, host ou canal não contam automaticamente como independentes.
5. A independência deve ser avaliada em relação à ameaça declarada. Nenhuma observação é “independente em absoluto”.
6. A matriz de ameaça deve relacionar adversário, capacidade, componente comprometível, evidência esperada, mitigação e risco residual.
7. Quando a entrada realmente consumida não puder ser observada, o sistema deve limitar a alegação a entrada declarada ou disponibilizada.
8. Assinatura, digest e recibo demonstram propriedades específicas de integridade e autoria sob premissas declaradas; não substituem observação do processo.
9. A ausência de observador independente deve ser exposta no resultado e impedir alegações causais mais fortes que a evidência.
10. Alteração posterior da raiz de confiança exige reavaliação do intervalo afetado, preservando a conclusão histórica e o conhecimento posterior em campos distintos.

**Invariantes candidatos:**
- integridade do relato não prova verdade do relato;
- observador e executor com raiz comum não constituem corroboração independente por si sós;
- evidência de um elo não comprova automaticamente os demais;
- alegação não observável deve ser limitada, não presumida.

**Tradeoffs reservados:** observação externa pode aumentar confiança, custo, complexidade e superfície de exposição; autorrelato é mais simples, porém limita a força probatória. Nenhuma arquitetura é selecionada.

**Casos-limite:** executor e coletor comprometidos conjuntamente; sensor independente com relógio incerto; logs íntegros que não registram leitura real; chave revogada após a execução; saída parcialmente produzida.

**Critérios de saída:** matriz ameaça×elo×observador×raiz×evidência; taxonomia de independência; política de alegação limitada; tratamento de raiz compartilhada e comprometimento tardio; decisão explícita do autor.

**Estado:** A131-02 permanece ABERTO.

### E132-03 — Separação formal entre estabilidade observada, quiescência e ponto fixo
**Achado respondido:** A131-03 (P0).

**Objetivo:** evitar que observação transitória, snapshot incompleto ou ausência momentânea de trabalho sejam apresentados como conclusão matemática.

**Contrato candidato:**
1. Definir por classe de operação o domínio, estado, operador, ordem, atualização, igualdade, entradas mutáveis e condição de terminação.
2. Distinguir quatro predicados: estabilidade observada durante janela; quiescência operacional sob universo e barreira definidos; ponto fixo demonstrado segundo operador; e resultado exato demonstrado segundo especificação.
3. Um predicado não implica outro sem prova ou regra explícita para a classe de operação.
4. Snapshot deve possuir identidade, versão, instante/intervalo, conjunto de entradas, política de consistência e tratamento de mutações concorrentes.
5. Quiescência exige regra para produtores, filas, mensagens em trânsito, retries, agendamentos e eventos futuros conhecidos. Fila vazia isoladamente não basta.
6. Para operadores monotônicos, não monotônicos ou aproximados, declarar propriedades aplicáveis e condições de validade; não generalizar prova de uma classe para outra.
7. Múltiplos pontos fixos, ciclos, oscilação e não unicidade devem resultar em estado explícito, sem escolha arbitrária.
8. Checkpoint deve vincular snapshot, operador, versão de código, estado interno, parâmetros e proveniência. Retomada incompatível inicia novo cálculo ou é bloqueada.
9. Alteração material de entrada invalida ou limita o resultado conforme política previamente definida; a decisão deve ser rastreável.
10. Painel deve exibir tipo de conclusão, escopo, cobertura, versão do snapshot e limitações.

**Invariantes candidatos:**
- estabilidade observada não prova ponto fixo;
- quiescência operacional não prova exatidão matemática;
- limite de recursos não prova conclusão;
- checkpoint incompatível não pode ser retomado silenciosamente;
- mutação fora do snapshot não pode ser ocultada em alegação sobre o estado atual.

**Tradeoffs reservados:** barreiras fortes melhoram reprodutibilidade, mas podem reduzir disponibilidade; aproximações podem ser úteis, mas exigem erro e domínio explícitos. O autor decide por domínio.

**Casos-limite:** produtor ativo sem mensagem na fila; mensagem em trânsito; operador oscilante; múltiplos pontos fixos; checkpoint de versão anterior; snapshot parcialmente enumerado.

**Critérios de saída:** semântica por classe de operação; definição verificável de snapshot e barreira; política de mutação e retomada; distinção de predicados; exemplos matemáticos e operacionais; decisão explícita do autor.

**Estado:** A131-03 permanece ABERTO.

### E132-04 — Protocolo de desacordo, suspensão e recuperação de autoridade contestada
**Achado respondido:** A131-04 (P0).

**Objetivo:** impedir que uma parte crie autoridade ad hoc durante crise e, ao mesmo tempo, preservar estado, evidência e operações limitadas.

**Contrato candidato:**
1. Definir previamente os estados: autoridade reconhecida; contestada; suspensa; expirada; revogada; sucessão pendente; conflito entre autoridades; e recuperação em análise.
2. Definir, antes da crise, quem pode iniciar contestação, quais evidências são aceitas, como preservar evidência e quais atos ficam bloqueados.
3. Separar medidas de preservação reversíveis de ações normativas ou externas irreversíveis.
4. Durante contestação, permitir somente operações explicitamente autorizadas pelo modo de suspensão; nenhuma permissão nova nasce do silêncio ou da indisponibilidade.
5. Recuperação fora de banda exige canal, participantes, método de autenticação, escopo e regra de revisão previamente estabelecidos e não alteráveis unilateralmente durante a crise.
6. Quórum, sucessão e resolução de conflito são opções de governança, não inferências técnicas. Devem ser submetidos à decisão explícita do autor.
7. Quando relógio confiável não estiver disponível, registrar intervalos e ordem parcial; não inventar cronologia exata.
8. Decisões conflitantes permanecem preservadas; a resolução posterior acrescenta evento e justificativa, sem apagar versões anteriores.
9. A política deve contemplar ausência de quórum, participantes inacessíveis, canal comprometido, suspeita não confirmada e emergência prolongada.
10. A saída da suspensão exige critérios observáveis e registro de autoridade, escopo, evidência e dissenso.

**Invariantes candidatos:**
- contestação não prova comprometimento;
- falta de prova não restaura automaticamente confiança;
- canal alternativo não é confiável apenas por ser alternativo;
- emergência não cria autoridade ilimitada;
- suspensão não autoriza novas ações irreversíveis por omissão.

**Tradeoffs reservados:** autoridade única, múltiplas autoridades e quórum apresentam diferentes riscos de captura, indisponibilidade e conflito. Nenhuma opção é aprovada neste caderno.

**Casos-limite:** duas sucessões assinadas; relógio indisponível; raiz comprometida; canal alternativo definido depois do incidente; quórum incompleto; emergência sem prazo confiável.

**Critérios de saída:** máquina de estados de autoridade; opções de governança e tradeoffs; protocolo prévio de recuperação; lista de atos permitidos/proibidos na suspensão; critérios de retorno; decisão explícita do autor.

**Estado:** A131-04 permanece ABERTO.

### E132-05 — Métricas de cobertura com proveniência do denominador e limite de observabilidade
**Achado respondido:** A131-05 (P1).

**Objetivo:** impedir que cobertura do universo declarado seja apresentada como cobertura do universo pretendido sem base independente.

**Contrato candidato:**
1. Toda métrica declara qual universo mede: pretendido, declarado pela fonte, enumerável, observado ou outro escopo precisamente definido.
2. O denominador recebe identidade, versão, proveniência, método de construção, filtros, permissões, janela temporal e limitações.
3. Relatar separadamente itens conhecidos, observados, adquiridos, validados, inacessíveis, excluídos, duplicados, desconhecidos e não enumeráveis.
4. Percentual de cobertura só pode ser calculado quando numerador e denominador pertencem ao mesmo universo e janela, com regra de inclusão explícita.
5. Cobertura do universo declarado não pode ser rotulada como cobertura total do universo pretendido sem evidência independente de equivalência.
6. Quando a fonte controla a enumeração, a métrica deve indicar dependência da fonte e possível circularidade.
7. Reconciliação externa, amostragem ou fontes alternativas podem reduzir incerteza, mas seus próprios vieses e escopos devem ser declarados.
8. Se o denominador não for defensável, reportar contagens e limites sem percentual global.
9. Mudança de paginação, filtros, permissões ou universo gera nova versão e impede comparação direta sem reconciliação.
10. Painéis devem apresentar a definição do denominador junto do percentual.

**Invariantes candidatos:**
- denominador desconhecido não é zero;
- universo declarado não equivale automaticamente ao pretendido;
- 100% do universo declarado não prova completude global;
- percentual sem escopo e proveniência não é métrica interpretável.

**Tradeoffs reservados:** exigir fonte independente aumenta rigor e custo; aceitar universo declarado permite métricas limitadas mais acessíveis. A escolha de suficiência é do autor.

**Casos-limite:** API oculta registros por permissão; paginação mutável; identificadores reutilizados; registros removidos durante coleta; fonte declara contagem sem lista auditável.

**Critérios de saída:** taxonomia de universos; regra de denominador; critérios de percentual; relatório de observabilidade; exemplos de cobertura limitada e indeterminada; decisão explícita do autor.

**Estado:** A131-05 permanece ABERTO.

### E132-06 — Consultas temporais “válido em” e “conhecido em” com ordem parcial e correções
**Achado respondido:** A131-06 (P1).

**Objetivo:** permitir reconstrução histórica sem misturar momento do evento com momento em que a informação se tornou conhecida.

**Contrato candidato:**
1. Cada registro temporal deve distinguir, quando aplicável: instante/intervalo do evento; criação do registro; recepção; validação; publicação; correção; e período em que a informação é considerada válida.
2. Registrar precisão, fuso, fonte do relógio, incerteza e método de sincronização. Não converter data sem hora em instante exato.
3. Consultas históricas devem declarar duas dimensões mínimas: “válido no período” e “conhecido pelo sistema até o corte”.
4. Correção cria nova versão relacionada à anterior; não sobrescreve o registro histórico nem altera silenciosamente relatórios previamente emitidos.
5. Quando relógios divergem ou não há ordenação confiável, preservar ordem parcial e relação causal demonstrável; não impor ordem total artificial.
6. Evidência tardia pode alterar conhecimento atual sobre evento passado, mas não deve ser inserida em relatório “como conhecido” antes de sua recepção.
7. Regras de precedência entre fontes e correções devem ser específicas por domínio e aprovadas; data mais recente não vence automaticamente.
8. Relatórios devem identificar a política temporal, o corte de conhecimento e a versão de evidência.
9. Comparações entre sistemas exigem normalização documentada e preservação do valor original.
10. Incerteza temporal relevante deve propagar-se para conclusões dependentes.

**Invariantes candidatos:**
- tempo do evento não é tempo de conhecimento;
- correção não apaga versão anterior;
- precisão ausente não pode ser inventada;
- ordenação parcial não deve ser convertida silenciosamente em cronologia exata.

**Tradeoffs reservados:** modelos temporais ricos aumentam custo e complexidade, mas preservam reconstrução; modelos simplificados reduzem custo, mas limitam as alegações históricas.

**Casos-limite:** evento em dezembro publicado em janeiro, recebido em fevereiro e corrigido em março; relógios divergentes; data sem hora; correção retroativa; eventos concorrentes sem relação causal conhecida.

**Critérios de saída:** esquema temporal; semântica de consultas; política de correção e precedência; representação de incerteza; exemplos reproduzíveis “válido em/conhecido em”; decisão explícita do autor.

**Estado:** A131-06 permanece ABERTO.

### E132-07 — Escopo de alegação downstream e cobertura explícita da linhagem conhecida
**Achado respondido:** A131-07 (P1).

**Objetivo:** impedir que confirmação local seja promovida a conclusão global quando destinos ou derivados permanecem desconhecidos.

**Contrato candidato:**
1. Toda alegação de ação concluída declara objeto, operação, destino, período, linhagem considerada e fronteira de controle.
2. Classificar o grafo de linhagem como fechado sob evidência, parcialmente conhecido ou aberto/desconhecido; não presumir fechamento por ausência de destinos registrados.
3. Separar estados por destino: não identificado, identificado, solicitado, recebido, processado, concluído segundo declaração do destino, verificado independentemente, falhou, parcialmente concluído ou indeterminado.
4. Confirmação de um destino não se propaga para cópias, backups, caches, exportações ou derivados sem vínculo e evidência específicos.
5. Agregação deve informar quantidade e proporção de destinos conhecidos, desconhecidos e não verificáveis, se o denominador for defensável.
6. Se a linhagem estiver aberta, a conclusão global deve permanecer limitada ou indeterminada.
7. Retenção legal, impossibilidade técnica e exceção operacional são estados distintos de conclusão; exigem fundamento e escopo.
8. Relatórios devem distinguir invalidação lógica, inacessibilidade, eliminação física e declaração do provedor.
9. Mudança de destino ou descoberta tardia cria evento de linhagem e pode reabrir a avaliação.
10. Linguagem de painel deve refletir o escopo exato, sem selo global mais forte que a evidência.

**Invariantes candidatos:**
- confirmação local não prova conclusão global;
- destino desconhecido não é destino concluído;
- pedido aceito não é execução confirmada;
- linhagem incompleta limita a força da conclusão.

**Tradeoffs reservados:** inventário abrangente aumenta cobertura e custo; escopo limitado é viável, mas deve ser comunicado sem ambiguidade.

**Casos-limite:** backup imutável; exportação de usuário; terceiro não integrado; destino descoberto depois da confirmação; retenção obrigatória; provedor confirma apenas o objeto primário.

**Critérios de saída:** taxonomia de linhagem; escopo padrão de alegação; regra de agregação; vocabulário de status; tratamento de descoberta tardia e retenção; decisão explícita do autor.

**Estado:** A131-07 permanece ABERTO.

### E132-08 — Identidade persistente da intenção lógica e reconciliação de tentativas, efeitos e compensações
**Achado respondido:** A131-08 (P1).

**Objetivo:** impedir duplicação ou compensação equivocada em retries, migração de provedor e restauração.

**Contrato candidato:**
1. Separar identificador da intenção lógica, identificador de cada tentativa, identificador de recibo, identificador de efeito remoto e identificador de compensação.
2. A intenção lógica persiste através de retries e migrações; cada tentativa registra provedor, operação, chave de idempotência, janela, parâmetros e resultado conhecido.
3. A chave de idempotência é propriedade contratual do provedor e deve registrar escopo, duração, reutilização, garantias e limitações.
4. Timeout mantém resultado remoto como desconhecido até reconciliação; não autoriza presumir falha ou repetir sem política compatível.
5. Migração de provedor exige reconciliação da intenção anterior e avaliação do risco de duplicação; nova chave não transforma a intenção em operação nova.
6. Compensação é operação independente ligada ao efeito que pretende neutralizar; declara alcance, parcialidade, dependências e efeitos residuais.
7. Restauração de backup deve reconciliar intenções, tentativas e recibos posteriores ao ponto restaurado antes de reenviar operações.
8. Concorrência sobre a mesma intenção exige mecanismo de exclusão, serialização ou fencing documentado.
9. “Exatamente uma vez” só pode ser alegado no escopo em que o contrato do provedor e as evidências sustentem essa propriedade.
10. Painel deve distinguir intenção pendente, tentativa desconhecida, efeito confirmado e compensação confirmada.

**Invariantes candidatos:**
- retry não cria nova intenção lógica;
- timeout não prova ausência de efeito;
- compensação não apaga o efeito original;
- chave nova não prova operação nova;
- restauração não pode descartar recibos tardios conhecidos.

**Tradeoffs reservados:** suspender operação incerta reduz duplicação, mas pode reduzir disponibilidade; retry melhora disponibilidade, mas pode repetir efeitos. Política por classe de impacto requer decisão do autor.

**Casos-limite:** chave expirada; troca de provedor; resposta perdida após execução; compensação parcial; restauração antiga; duas tentativas concorrentes.

**Critérios de saída:** modelo de identidade da operação; ciclo de vida de tentativa/recibo/efeito/compensação; política de migração e restauração; semântica de incerteza; decisão explícita do autor.

**Estado:** A131-08 permanece ABERTO.

### E132-09 — Proveniência, seleção de fontes e independência não avaliável
**Achado respondido:** A131-09 (P1).

**Objetivo:** evitar que diversidade institucional ou ausência de dependência encontrada seja convertida em independência probatória universal.

**Contrato candidato:**
1. A avaliação declara alegação, dimensão probatória, universo selecionado, período, critérios de inclusão/exclusão e método de busca.
2. Construir grafo de proveniência por alegação, ligando fontes primárias, intermediárias, derivadas, datasets, modelos, sensores, financiamento e transformação, quando conhecidos.
3. Classificar cada relação como demonstrada, provável/suspeita, não investigada, não observável, contraditória ou não aplicável.
4. Independência é uma conclusão limitada a dimensão, período, universo e método; não se propaga automaticamente a outras dimensões.
5. Diversidade institucional, editorial ou geográfica não equivale à independência da base factual.
6. Universo inacessível, seleção enviesada ou relações não verificáveis devem limitar a conclusão; “independência não avaliável” é resultado válido.
7. Busca negativa registra termos, fontes, período, cobertura, restrições de acesso e sensibilidade conhecida; não prova inexistência de dependência.
8. Contradições e evidências contrárias permanecem visíveis; não são eliminadas por maioria de fontes.
9. Contagem de fontes não gera escore de confiança sem método, pesos, validação e decisão explícita do autor.
10. Atualização de proveniência pode reclassificar o conhecimento atual, preservando o estado e a justificativa histórica.

**Invariantes candidatos:**
- número de fontes não prova independência;
- desconhecido não é independente;
- relação não observada não é relação inexistente;
- seleção do universo integra a avaliação probatória;
- síntese não apaga contradições.

**Tradeoffs reservados:** investigação profunda aumenta custo e pode continuar incompleta; critérios limitados são aceitáveis somente com escopo e incerteza explícitos.

**Casos-limite:** três relatórios compartilham fornecedor de dados; auditorias compartilham consultoria; fontes independentes editorialmente usam o mesmo sensor; relações societárias não públicas; amostra exclui fontes críticas.

**Critérios de saída:** grafo de proveniência; política de seleção; taxonomia de dependência; declaração de cobertura e limites; estado “não avaliável”; decisão explícita do autor.

**Estado:** A131-09 permanece ABERTO.

### E132-10 — Núcleo mínimo de estados e resolução explícita de dependências circulares
**Achado respondido:** A131-10 (P0).

**Objetivo:** reduzir circularidade sem instituir uma autoridade ou regra superior não aprovada pelo autor.

**Contrato candidato:**
1. Separar um núcleo descritivo mínimo de eventos, identidades, versões, evidências e estados provisórios dos módulos normativos que dependem de autoridade, matemática, universo, tempo ou efeitos externos.
2. O núcleo mínimo registra fatos declarados e proveniência; não decide sozinho legitimidade, conformidade, exatidão ou aprovação.
3. Cada módulo declara entradas, saídas, pré-condições, estados que consome, eventos que produz e dependências. Dependências devem ser versionadas.
4. O grafo de dependências deve identificar ciclos, componentes fortemente conectados e quais contratos precisam de decisão conjunta.
5. Ciclo não é resolvido por ordenação arbitrária. Deve resultar em alternativa explícita: núcleo provisório limitado, estado INDETERMINADO, quarentena ou decisão normativa do autor.
6. Definir precedência somente para conflitos previamente classificados e aprovados. Sem regra aplicável, preservar conflito e bloquear transição material.
7. Eventos concorrentes preservam ordem parcial, origem, versão e conflito; não usar “última gravação vence” implicitamente.
8. Estados históricos e atuais são separados. Reavaliação acrescenta evento e não reescreve o registro anterior.
9. Rollback descreve mudança interna e não presume reversão de efeitos externos. Efeitos externos exigem reconciliação própria.
10. Nenhum módulo pode validar sua própria autoridade exclusivamente por uma transição cuja validade dependa desse mesmo módulo.
11. Exceções e emergências devem declarar escopo, autoridade, duração/condição, evidência e revisão; não podem satisfazer silenciosamente requisitos bloqueantes.
12. Painéis apresentam estado por dimensão e dependências abertas; síntese global somente sob regra aprovada e cobertura declarada.

**Invariantes candidatos:**
- registro de evento não equivale a aprovação do evento;
- núcleo descritivo não cria autoridade normativa;
- ciclo não se resolve por conveniência;
- conflito não é sucesso nem falha sem critério;
- histórico não é apagado por rollback;
- transição bloqueada não é contornada por agregação.

**Tradeoffs reservados:** núcleo pequeno facilita independência, mas oferece pouca semântica; núcleo rico pode recriar circularidade. Quarentena preserva integridade, mas reduz disponibilidade. O autor decide o equilíbrio.

**Casos-limite:** autoridade revogada durante transição; duas réplicas recebem eventos em ordens diferentes; módulo valida a própria autoridade; rollback após efeito externo; ciclo de dependência sem raiz normativa; exceção expirada sem relógio confiável.

**Critérios de saída:** definição do núcleo mínimo; grafo de dependências com ciclos; catálogo de conflitos e transições bloqueadas; separação descritivo/normativo; política de concorrência e histórico; decisão explícita do autor.

**Estado:** A131-10 permanece ABERTO.

## 4. Matriz de rastreabilidade A131 → E132

| Achado | Errata | Resposta central | Prioridade | Estado |
|---|---|---|---|---|
| A131-01 | E132-01 | cadeia especificação-perfil-corpus-implementação-execução | P0 | ABERTO |
| A131-02 | E132-02 | independência e cobertura da observação causal | P0 | ABERTO |
| A131-03 | E132-03 | estabilidade, quiescência, ponto fixo e snapshot | P0 | ABERTO |
| A131-04 | E132-04 | desacordo, suspensão e recuperação de autoridade | P0 | ABERTO |
| A131-05 | E132-05 | proveniência do denominador e observabilidade | P1 | ABERTO |
| A131-06 | E132-06 | consultas temporais e correções históricas | P1 | ABERTO |
| A131-07 | E132-07 | escopo de alegação e linhagem downstream | P1 | ABERTO |
| A131-08 | E132-08 | identidade lógica e reconciliação de operações | P1 | ABERTO |
| A131-09 | E132-09 | proveniência, seleção e independência limitada | P1 | ABERTO |
| A131-10 | E132-10 | núcleo mínimo e ciclos de dependência | P0 | ABERTO |

A correspondência um-para-um é uma convenção de rastreabilidade, não prova de independência entre erratas.

## 5. Matriz de dependências E132

| Errata | Dependências | Justificativa |
|---|---|---|
| E132-01 | E132-02, E132-04, E132-10 | conformidade depende de observação, autoridade e estados |
| E132-02 | E132-01, E132-04, E132-06, E132-09, E132-10 | causalidade depende de identidade, confiança, tempo e proveniência |
| E132-03 | E132-05, E132-06, E132-10 | resultado depende de universo, tempo e estado |
| E132-04 | E132-01, E132-02, E132-06, E132-08, E132-10 | autoridade afeta identidade, evidência, tempo e efeitos |
| E132-05 | E132-02, E132-06, E132-07, E132-09 | cobertura depende de aquisição, tempo, linhagem e fontes |
| E132-06 | E132-02, E132-04, E132-05, E132-09, E132-10 | reconstrução depende de proveniência, autoridade e eventos |
| E132-07 | E132-05, E132-08, E132-09, E132-10 | destino e confirmação dependem de universo, operação e estado |
| E132-08 | E132-02, E132-04, E132-07, E132-10 | efeitos dependem de execução, autoridade e destino |
| E132-09 | E132-01, E132-02, E132-05, E132-06, E132-07 | independência depende de identidade, observação, universo e linhagem |
| E132-10 | E132-01 a E132-09 | coordenação transversal |

**Controle de circularidade:** E132-10 propõe núcleo descritivo mínimo que registra eventos e proveniência sem decidir legitimidade ou aprovação. Isso é uma alternativa documental para análise futura, não prova de que a circularidade foi resolvida. A dependência deve ser reavaliada após decisão do autor e formalização de contratos.

## 6. Cenários T132 — propostas, não executadas

| ID | Cenário proposto | Erratas |
|---|---|---|
| T132-01 | mesmo perfil nominal com parsers e tabelas Unicode divergentes; corpus incompleto e fallback | E132-01 |
| T132-02 | executor, coletor e armazenamento compartilham raiz; observar limites da alegação causal | E132-02 |
| T132-03 | snapshot muda com produtor ativo, mensagem em trânsito e checkpoint antigo | E132-03 |
| T132-04 | sucessão conflitante, relógio incerto, canal alternativo contestado e quórum incompleto | E132-04 |
| T132-05 | universo declarado pela fonte não coincide com universo pretendido; filtros ocultos | E132-05 |
| T132-06 | evento, recepção e correção em datas diferentes; consulta “válido em/conhecido em” | E132-06 |
| T132-07 | confirmação local com exportação e backup não inventariados | E132-07 |
| T132-08 | timeout, expiração de chave, troca de provedor, restauração e compensação parcial | E132-08 |
| T132-09 | fontes distintas compartilham base factual e seleção exclui relações não observáveis | E132-09 |
| T132-10 | ciclo entre autoridade, transição e revogação com eventos concorrentes | E132-10 |

**Estado dos T132:** dez cenários propostos; nenhum fixture criado; nenhum teste executado; nenhum resultado experimental produzido.

## 7. Decisões reservadas ao autor

Permanecem reservadas ao autor:
- aprovar, rejeitar, alterar ou adiar cada E132;
- reconhecer autoridade normativa para especificações, perfis e vetores;
- definir suficiência de corpus e política de interoperabilidade;
- aprovar modelos de observação, independência e ameaças;
- escolher semânticas de snapshot, quiescência, ponto fixo e aproximação;
- definir governança, sucessão, quórum, emergência e recuperação;
- aprovar universo, denominador e métricas de cobertura;
- definir política temporal e consultas históricas;
- estabelecer fronteiras downstream e linguagem de confirmação;
- definir identidade de operação, retry, migração e compensação;
- aprovar método de proveniência e avaliação de independência;
- decidir núcleo mínimo, conflitos, precedência e estados globais.

Este caderno não seleciona tecnologia, algoritmo criptográfico, fornecedor, infraestrutura, jurisdição, certificação ou autoridade institucional.

## 8. Estado dos achados e preservação histórica

- A131-01 a A131-10 permanecem **ABERTOS**.
- A129-01 a A129-10 permanecem **ABERTOS**.
- A127-01 a A127-10 permanecem **ABERTOS**, conforme registro anterior.
- A125-01 a A125-10 e achados anteriores mantêm seus estados prévios.
- E132-01 a E132-10 são propostas candidatas, não aprovadas, implementadas ou validadas.
- Fórmulas 001–122 e Cadernos 001–131 devem permanecer preservados sem apagamento, substituição ou renumeração.

Nenhum achado anterior é encerrado por este documento.

## 9. Estado real do trabalho e limitações

**Realizado documentalmente:**
- recuperação e leitura integral do Caderno 131;
- resposta estruturada aos dez achados A131;
- dez erratas E132 com contratos candidatos, invariantes, tradeoffs e casos-limite;
- critérios de saída;
- matriz A131→E132;
- matriz de dependências;
- dez cenários T132 propostos;
- registro de decisões reservadas, estados e preservação histórica.

**Não realizado:**
- aprovação normativa do autor;
- implementação;
- criação ou execução de fixtures;
- testes unitários, integração, concorrência, propriedade, fuzzing ou segurança;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A131, A129, A127, A125 ou achados anteriores.

## 10. Conclusão e próxima etapa

O Caderno 132 responde documentalmente aos dez achados A131. As erratas tornam mais explícitas as cadeias de conformidade, a independência da observação, a semântica de resultados, a recuperação de autoridade, a proveniência dos denominadores, a reconstrução temporal, o alcance downstream, a identidade de operações, a independência probatória e o núcleo mínimo de estados.

Esses complementos reduzem ambiguidades textuais, mas não demonstram que as soluções sejam suficientes, implementáveis ou seguras. A circularidade permanece objeto de análise, e nenhum contrato se torna obrigatório sem decisão explícita do autor.

**Estado final:** dez erratas E132 registradas como propostas; A131-01 a A131-10 permanecem ABERTOS; A129, A127, A125 e achados anteriores preservados; dez cenários T132 propostos e não executados; nenhuma validação computacional ou independente realizada.

**Próxima etapa recomendada:** Caderno Técnico Experimental 133 — Revisão Adversarial Integrada do Caderno 132.
