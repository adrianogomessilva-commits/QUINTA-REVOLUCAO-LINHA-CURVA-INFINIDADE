# Caderno Técnico Experimental 140 — Errata controlada dos achados A139

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental candidata; contratos e critérios propostos, não aprovados nem implementados  
**Documento de origem:** Caderno Técnico Experimental 139 — Revisão adversarial integrada do Caderno 138  
**Path de origem:** `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_139_REVISAO_ADVERSARIAL_CADERNO_138.md`  
**Blob SHA de origem:** `9442c4b90a92b12ca41b3035eeb29febb116c694`  
**Comprimento recuperado do documento de origem:** 30.431 caracteres

## 1. Objetivo, escopo e regra de preservação

Este caderno responde individualmente aos dez achados A139-01 a A139-10. Seu propósito é transformar cada crítica em uma proposta mais precisa de contrato, invariantes, tradeoffs, casos-limite e critérios mensuráveis de reavaliação. A proposta não equivale a decisão do autor, implementação, teste, prova ou validação.

A revisão anterior identificou uma fragilidade transversal: registrar um mecanismo não demonstra, por si só, que a propriedade alegada foi alcançada. Esta errata torna explícita a diferença entre declaração, evidência observável, cobertura conhecida, incerteza residual e propriedade efetivamente demonstrada.

**Regra epistemológica:** desconhecido não é zero, falso, seguro, independente, revogado, completo ou concluído. Ausência de registro não prova ausência de dependência. Falha de observação não pode ser convertida em confirmação. Um critério documental satisfeito não substitui teste apropriado ao domínio.

**Regra de autoria:** todas as decisões normativas, prioridades finais, limites aceitáveis e aprovações permanecem reservadas a Adriano Gomes da Silva. O apoio do GPT-6 não transfere autoria nem autoridade decisória.

**Regra cumulativa:** preservar integralmente as Fórmulas 001–122 e os Cadernos 001–139, sem apagar, substituir, resumir como substituição ou renumerar registros anteriores. A publicação deste caderno acrescenta um registro; não reescreve o histórico.

## 2. Vocabulário de estado proposto

Para evitar que categorias diferentes sejam comprimidas em um único rótulo, propõe-se que os registros futuros distingam, quando aplicável:

- **Não examinado:** ainda não houve procedimento de avaliação pertinente.
- **Desconhecido:** a informação necessária não está disponível ou não foi determinada.
- **Não observável no escopo:** o fenômeno não pode ser observado pelo método, acesso ou janela declarados.
- **Não testável pelo método atual:** não existe, no momento, procedimento discriminatório adequado dentro do escopo definido.
- **Não refutado:** os procedimentos realizados não refutaram a proposição; isso não equivale a corroborá-la.
- **Corroborado no escopo:** evidência favorável passou por critérios previamente definidos, com limites e alternativas registrados.
- **Refutado no escopo:** evidência contrária suficiente foi obtida para a proposição operacional delimitada.
- **Demonstrado formalmente:** somente para proposições cujo domínio, axiomas, premissas e prova formal estejam explicitados; não se transfere automaticamente para implementação ou mundo real.
- **Conflitante:** existem evidências ou autoridades incompatíveis ainda não reconciliadas.
- **Expirado / revogação emitida / revogação confirmada:** estados distintos, não intercambiáveis.
- **Parcial:** apenas parte identificável do objeto, universo, efeito ou população foi coberta.

Esses estados são candidatos. Não se presume que todos se apliquem a todas as áreas. Cada domínio deverá declarar sua semântica e transições permitidas antes de qualquer uso operacional.

## 3. Erratas controladas

### E140-01 — Descoberta de dependências latentes e limites de inferência de independência

**Achado respondido:** A139-01 — o grafo de dependências não demonstra independência causal nem descobre dependências ausentes.  
**Prioridade herdada:** P0, ainda candidata.  
**Objetivo:** impedir que um grafo conhecido, porém incompleto, seja apresentado como prova de independência.

**Contrato candidato**
1. Cada nó representa uma entidade, recurso, processo, autoridade, fonte, equipe, fornecedor, credencial, infraestrutura ou serviço relevante, com tipo e escopo.
2. Cada aresta registra relação, direção quando aplicável, período de validade, origem da informação, método de descoberta, confiança/limite e responsável pela declaração.
3. O inventário declara explicitamente o universo pretendido, fronteiras, exclusões, data de corte e classes que não puderam ser observadas.
4. A descoberta combina, quando viável, documentação, entrevistas, observação de fluxo, análise de configuração, rastros de operação e contestação por especialistas de áreas distintas. Nenhum método isolado é presumido completo.
5. Causas comuns são investigadas separadamente: propriedade, financiamento, equipe, cadeia de suprimento, jurisdição, energia, telecomunicações, identidade, software, atualização, governança e dependência temporal.
6. A conclusão permitida é limitada: “não foi identificada dependência adicional pelos métodos e no escopo declarados”. A expressão “independência demonstrada” exige justificativa causal e método adequado, não mera ausência de aresta.
7. Dependências desconhecidas ou não observáveis permanecem explicitamente como incerteza, sem serem convertidas em independência.

**Invariantes candidatos**
- Toda aresta relevante tem proveniência e versão.
- Toda declaração de cobertura identifica o universo e suas exclusões.
- Ausência de aresta não equivale a evidência positiva de independência.
- A conclusão nunca excede o alcance dos métodos de descoberta.
- Causa comum suspeita permanece registrada mesmo sem confirmação.

**Tradeoffs reais**
- **Benefício:** múltiplos métodos reduzem a dependência de um único inventário e tornam causas comuns mais visíveis.
- **Custo:** coleta heterogênea aumenta tempo, esforço, necessidade de especialistas e manutenção do grafo.
- **Risco residual:** relações informais, clandestinas, transitórias ou desconhecidas podem escapar de todos os métodos disponíveis.
- **Tensão:** ampliar o escopo pode melhorar cobertura, mas tornar o modelo caro e difícil de manter; restringi-lo melhora viabilidade, mas reduz a força da conclusão.
- **Decisão reservada:** qual nível de cobertura e incerteza é aceitável em cada aplicação.

**Casos-limite**
- Dois mecanismos usam fornecedores diferentes, mas compartilham o mesmo subcontratado crítico.
- Fontes independentes tecnicamente dependem da mesma equipe que controla publicação ou acesso.
- A dependência aparece apenas durante crise, manutenção ou renovação de credenciais.
- O inventário não tem acesso a contratos ou relações econômicas relevantes.
- Um nó desaparece ou muda de proprietário sem atualização imediata do grafo.

**Critérios mensuráveis de saída para reavaliação**
- 100% dos nós e arestas incluídos na amostra de revisão têm identificador, tipo e proveniência.
- 100% das fronteiras e exclusões conhecidas são declaradas.
- Pelo menos dois métodos de descoberta distintos são documentados quando o domínio permitir; exceções são justificadas.
- Causas comuns são examinadas em matriz própria, com resultado positivo, negativo ou desconhecido por categoria.
- Nenhuma conclusão de independência se apoia exclusivamente em ausência de aresta.
- A revisão adversarial consegue reproduzir a delimitação do escopo a partir do registro.

**Estado:** A139-01 permanece **ABERTO**. E140-01 é proposta candidata, não aprovada nem validada.

### E140-02 — Governança contestável e proteção contra captura na seleção de modelos

**Achado respondido:** A139-02 — modelos concorrentes não garantem diversidade nem impedem captura da contestação.  
**Prioridade herdada:** P0, ainda candidata.  
**Objetivo:** diferenciar pluralidade substantiva de mera multiplicação de modelos e reduzir o risco de controle do processo por um único grupo.

**Contrato candidato**
1. Toda proposta de modelo registra autor/proponente, premissas, evidências, domínio, consequências previstas e conflitos de interesse conhecidos.
2. Critérios de inclusão, rejeição e suspensão são publicados antes da adjudicação sempre que possível.
3. Modelos alternativos são avaliados por pertinência e capacidade explicativa, não por quantidade, prestígio do proponente ou conveniência institucional.
4. Modelos rejeitados permanecem no histórico com motivo, responsável, versão e possibilidade de reabertura mediante nova evidência.
5. Seleção, avaliação e adjudicação são funções separadas quando viável. Quando a separação não for possível, a limitação e o conflito são declarados.
6. A contestação deve admitir objeções fundamentadas e preservar dissenso; não se exige que toda hipótese imaginável seja tratada como plausível.
7. Cenários catastróficos de baixa probabilidade são tratados por análise de sensibilidade e consequência, sem que a gravidade isolada converta uma hipótese sem suporte em fato.
8. A legitimidade do processo é avaliada separadamente da correção técnica do modelo.

**Invariantes candidatos**
- Critérios de seleção antecedem a decisão, salvo exceção justificada e versionada.
- Rejeição não apaga a proposta nem sua justificativa.
- Conflito de interesse conhecido é declarado.
- Pluralidade numérica não é usada como substituto de diversidade de premissas, dados e métodos.
- Um modelo não é considerado refutado apenas porque foi excluído do conjunto de análise.

**Tradeoffs reais**
- **Benefício:** separação de funções e preservação do dissenso reduzem captura silenciosa e tornam decisões contestáveis.
- **Custo:** processo mais lento, documentação extensa e necessidade de avaliadores adicionais.
- **Risco residual:** grupos formalmente distintos podem compartilhar incentivos, formação, dados ou pressupostos.
- **Tensão:** abertura ampla facilita participação, mas pode aumentar ruído e propostas estratégicas; filtros rigorosos aumentam eficiência, mas podem excluir perspectivas legítimas.
- **Decisão reservada:** regras de legitimidade, participação, composição e autoridade de adjudicação.

**Casos-limite**
- Um modelo alternativo é proposto apenas para criar falsa pluralidade.
- O grupo que seleciona modelos também controla o orçamento e a decisão final.
- Uma hipótese minoritária é inicialmente fraca, mas ganha evidência posterior.
- Uma ameaça grave não possui estimativa confiável de probabilidade.
- A contestação é formalmente aberta, mas participantes afetados não têm meios reais de acesso.

**Critérios mensuráveis de saída para reavaliação**
- 100% dos modelos considerados têm ficha versionada e premissas explícitas.
- 100% das rejeições amostradas apresentam justificativa rastreável.
- Conflitos de interesse são declarados para todos os participantes com poder de seleção/adjudicação.
- A matriz de diversidade registra diferenças de dados, métodos, pressupostos e incentivos, sem usar contagem simples como prova.
- Pelo menos um cenário de captura e um de modelo estrategicamente fraco são especificados antes de eventual teste.
- A decisão final identifica dissensos não resolvidos.

**Estado:** A139-02 permanece **ABERTO**. E140-02 é proposta candidata.

### E140-03 — Estados epistemológicos ligados a padrões de evidência e possibilidade de refutação

**Achado respondido:** A139-03 — estados de hipótese não definem padrão de evidência, falsificabilidade ou hipóteses não testáveis.  
**Prioridade herdada:** P0, ainda candidata.  
**Objetivo:** impedir que ausência de refutação, observação insuficiente ou hipótese não testável sejam rotuladas como demonstração.

**Contrato candidato**
1. Cada hipótese contém proposição, domínio, unidade, condições, premissas, escopo temporal, consequências observáveis esperadas e condições que a enfraqueceriam.
2. O padrão de evidência é específico ao domínio: matemática formal, observação empírica, experimento, documento histórico, medição instrumental ou outro método explicitado.
3. Evidência favorável e contrária é registrada com qualidade, independência, limitações e relação com a proposição.
4. O sistema distingue teste discriminatório de procedimento que apenas confirma pressupostos já adotados.
5. Hipóteses não testáveis pelo método atual recebem estado próprio e justificativa; não são promovidas por ausência de contradição.
6. Refutação parcial identifica qual subproposição, condição ou intervalo foi afetado.
7. Mudança de hipótese cria nova versão e preserva a versão anterior, seus testes e resultados.
8. Prova matemática só sustenta a conclusão dentro de axiomas e definições; não valida automaticamente a correspondência desses axiomas com um sistema real.

**Invariantes candidatos**
- Toda hipótese avaliada tem método e condições de possível resultado contrário, quando o domínio permitir.
- “Não refutada” nunca é sinônimo automático de “corroborada” ou “demonstrada”.
- Evidência contrária não pode ser omitida por conveniência.
- Alterações de hipótese não sobrescrevem resultados anteriores.
- Padrões de evidência e limites de inferência são explícitos.

**Tradeoffs reais**
- **Benefício:** estados mais precisos reduzem falsas certezas e tornam a evolução de hipóteses auditável.
- **Custo:** classificação mais granular aumenta complexidade conceitual e esforço de curadoria.
- **Risco residual:** padrões de evidência podem ser mal escolhidos ou aplicados de modo inconsistente.
- **Tensão:** padronização favorece comparabilidade, mas padrões uniformes podem distorcer domínios diferentes.
- **Decisão reservada:** taxonomia definitiva, padrões por domínio e limiar de suficiência.

**Casos-limite**
- Uma hipótese universal é confrontada com observações finitas.
- Evidência indireta é forte, mas não exclusiva.
- O método tem baixa capacidade de distinguir hipóteses rivais.
- A hipótese é reformulada após resultado negativo.
- Uma proposição é formalmente provada, mas sua premissa empírica é incerta.

**Critérios mensuráveis de saída para reavaliação**
- 100% das hipóteses amostradas identificam domínio, escopo, método e premissas.
- 100% das hipóteses classificadas como demonstradas apresentam justificativa compatível com o domínio.
- Todos os resultados contrários e inconclusivos são preservados na amostra.
- Mudanças de hipótese mantêm vínculo entre versões.
- Nenhuma hipótese não testável recebe estado de demonstração empírica.
- Revisores conseguem distinguir, sem inferência informal, não refutado, corroborado, refutado e desconhecido.

**Estado:** A139-03 permanece **ABERTO**. E140-03 é proposta candidata.

### E140-04 — Revogação distribuída, epochs de autorização e limites em partições

**Achado respondido:** A139-04 — expiração não garante revogação efetiva em nós isolados.  
**Prioridade herdada:** P0, ainda candidata.  
**Objetivo:** separar autorização válida localmente, revogação emitida, conhecimento da revogação e confirmação de sua aplicação.

**Contrato candidato**
1. Autorizações possuem identificador, escopo, emissor, sujeito, versão/epoch, período de validade, condições e mecanismo de verificação.
2. Revogação é um evento versionado, vinculado à autorização e ao motivo/autoridade, sem presumir entrega instantânea.
3. Cada consumidor registra o último epoch conhecido, a fonte dessa informação e o instante/condição de atualização.
4. Estados distintos: válida segundo informação local; expirada localmente; revogação emitida; revogação recebida; revogação aplicada; estado de revogação desconhecido.
5. Operação offline possui limite explícito de duração e escopo, ou é proibida para determinada classe de ação. A escolha depende de risco e domínio.
6. Mensagens antigas, repetidas ou fora de ordem não podem reduzir silenciosamente o epoch conhecido.
7. Perda/comprometimento da autoridade emissora exige procedimento de recuperação separado, com registro de contestação e limites de confiança.
8. Nenhuma interface declara “revogada em todos os nós” sem evidência de confirmação de todos os nós que compõem o universo declarado; nós desconhecidos permanecem como limite.

**Invariantes candidatos**
- Epoch conhecido não retrocede por mensagem antiga.
- Revogação emitida não equivale a revogação recebida ou aplicada.
- Partição de rede não é tratada como sincronização.
- A política offline é explícita por classe de operação.
- Recuperação de autoridade não pode se autoautorizar apenas com credenciais derivadas da autoridade comprometida.

**Tradeoffs reais**
- **Benefício:** estados explícitos evitam alegações falsas de revogação completa.
- **Custo:** consultas de estado e confirmação podem reduzir disponibilidade e aumentar latência.
- **Risco residual:** nó desconectado pode permanecer sem conhecimento de uma revogação até reconectar; nenhum registro remoto elimina esse fato.
- **Tensão:** disponibilidade offline amplia continuidade, mas prolonga janela de uso de autorização obsoleta; bloqueio rígido reduz essa janela, mas pode interromper serviços legítimos.
- **Decisão reservada:** duração offline, classes críticas, quóruns, recuperação e comportamento em partições.

**Casos-limite**
- Nó desconectado aceita comando válido segundo seu estado local, mas já revogado no servidor.
- Relógios têm desvio ou retrocesso.
- Mensagens de epoch chegam fora de ordem.
- Chave emissora é comprometida durante partição.
- Revogação chega, mas ação irreversível já foi iniciada.
- Recuperação cria duas autoridades concorrentes.

**Critérios mensuráveis de saída para reavaliação**
- 100% das autorizações amostradas contêm versão/epoch e escopo.
- 100% dos consumidores conhecidos declaram política de partição e estado local conhecido.
- Nenhuma mensagem antiga reduz epoch em cenários especificados.
- A interface diferencia emissão, recebimento, aplicação e confirmação.
- O limite máximo de operação offline é numérico ou explicitamente proibido por classe.
- Cenário de autoridade comprometida e cenário de relógio divergente estão especificados antes de teste.

**Estado:** A139-04 permanece **ABERTO**. E140-04 é proposta candidata.

### E140-05 — Pré-registro versionado, seleção pós-resultado e validade externa

**Achado respondido:** A139-05 — estimando prévio não impede seleção oportunista, confundimento ou generalização indevida.  
**Prioridade herdada:** P1, ainda candidata.  
**Objetivo:** preservar a distinção entre análise confirmatória e exploratória sem impedir revisões justificadas.

**Contrato candidato**
1. Antes da análise confirmatória, registrar estimando, população-alvo, unidade, janela, critérios de inclusão/exclusão, variáveis, método, confundidores conhecidos e plano de dados ausentes.
2. O registro recebe versão e carimbo temporal verificável, preservando alterações.
3. Toda alteração posterior identifica motivo, momento, autor, conhecimento disponível à época e impacto esperado.
4. Resultado de análise alterada após observação dos dados é rotulado como exploratório ou como análise confirmatória modificada, com justificativa; não é retroativamente apresentado como pré-registrado.
5. Separar estimando primário, secundários e análises de sensibilidade.
6. Confundidores não medidos, seleção amostral e validade externa são limitações explícitas.
7. Mudança emergencial pode ser legítima, mas não apaga a versão anterior nem a cronologia.

**Invariantes candidatos**
- O plano anterior ao resultado permanece recuperável.
- Alterações não reescrevem a data ou o conteúdo do pré-registro.
- Análise exploratória não é apresentada como confirmatória sem qualificação.
- População observada e população-alvo são distinguidas.
- Dados ausentes e exclusões têm denominador e motivo declarados.

**Tradeoffs reais**
- **Benefício:** rastreabilidade reduz flexibilidade oportunista e melhora interpretação de resultados.
- **Custo:** pré-registro demanda tempo e pode ser oneroso em investigações dinâmicas.
- **Risco residual:** pré-registro não elimina confundimento, erro de medida, fraude ou escolhas enviesadas antes do registro.
- **Tensão:** plano rígido favorece disciplina, mas pode limitar adaptação científica legítima; flexibilidade favorece descoberta, mas aumenta risco de racionalização pós-hoc.
- **Decisão reservada:** quais estudos exigem pré-registro obrigatório e quais exceções são aceitáveis.

**Casos-limite**
- Uma crise exige mudar o estimando antes do fechamento da coleta.
- Um subgrupo só é identificado após análise inicial.
- A população de referência difere da população-alvo.
- Um confundidor importante não foi medido.
- Dados são corrigidos retroativamente por fonte oficial.

**Critérios mensuráveis de saída para reavaliação**
- 100% das análises confirmatórias amostradas possuem plano temporalmente anterior ao resultado, ou exceção documentada.
- 100% das alterações mantêm versão anterior e justificativa.
- Todos os resultados exploratórios estão rotulados.
- Denominadores, exclusões e dados ausentes são reportados.
- Validade externa identifica população observada, alvo e limites de transporte.
- Pelo menos um cenário de seleção pós-resultado e um de confundimento são especificados antes de teste.

**Estado:** A139-05 permanece **ABERTO**. E140-05 é proposta candidata.

### E140-06 — Linhagem transitiva, snapshots e retificação com alcance limitado

**Achado respondido:** A139-06 — versionamento de identidade não garante determinismo, descoberta de derivados ou correção de cópias externas.  
**Prioridade herdada:** P1, ainda candidata.  
**Objetivo:** permitir reconstrução e retificação rastreável sem prometer controle impossível sobre cópias desconhecidas.

**Contrato candidato**
1. Cada resultado registra entradas, versões, transformações, parâmetros, ambiente relevante, regra, execução, snapshot e responsável.
2. A linhagem distingue dependências diretas, transitivas conhecidas e destinos externos declarados.
3. A política de identidade registra fusões, divisões, correções e critérios, sem sobrescrever identificadores históricos.
4. Determinismo é uma propriedade a verificar por domínio e ambiente; quando não garantido, registra-se fonte de não determinismo e intervalo/limite de reprodutibilidade.
5. Correção de origem gera evento de retificação, identifica resultados derivados conhecidos e classifica cada um como recalculado, pendente, desatualizado, não alcançável ou desconhecido.
6. Cópias exportadas, caches, relatórios e decisões downstream são tratados como destinos potenciais; o alcance real da notificação é reportado sem alegar revogação de cópia que não se controla.
7. Toda retificação registra destinatários conhecidos, confirmação, falha, ausência de resposta e prazo de reconciliação.
8. Resultado já utilizado em decisão exige registro da decisão afetada e do responsável pela avaliação de consequência, quando conhecido.

**Invariantes candidatos**
- Resultado publicado aponta para snapshot e versão de regra.
- Retificação não apaga resultado anterior; cria vínculo de correção.
- Destino desconhecido não é declarado atualizado.
- Determinismo não é presumido apenas porque duas execuções coincidiram.
- Limite de propagação é apresentado junto com a retificação.

**Tradeoffs reais**
- **Benefício:** reconstrução histórica e correção explícita reduzem risco de perpetuar resultados sabidamente desatualizados.
- **Custo:** armazenamento, metadados, recálculo e notificação podem crescer substancialmente.
- **Risco residual:** cópias fora do sistema e decisões humanas podem permanecer sem correção.
- **Tensão:** retenção detalhada favorece reprodutibilidade, mas pode conflitar com minimização de dados, privacidade e custo.
- **Decisão reservada:** retenção, alcance de notificação, política de correção e responsabilidade downstream.

**Casos-limite**
- Um relatório baixado circula sem identificador.
- Um pipeline indireto não aparece no catálogo.
- Uma transformação usa fonte mutável sem snapshot.
- Correção retroativa altera identidade e métricas publicadas.
- Uma decisão externa já foi executada com base no resultado antigo.

**Critérios mensuráveis de saída para reavaliação**
- 100% dos resultados amostrados têm snapshot ou declaração explícita de indisponibilidade.
- 100% das transformações conhecidas na amostra têm versão e proveniência.
- Cada retificação enumera derivados conhecidos e classifica seu estado.
- Destinos externos desconhecidos são explicitamente quantificados como desconhecidos, não como zero.
- Taxa de confirmação de notificação é reportada com denominador.
- Correções preservam histórico anterior e vínculo entre versões.

**Estado:** A139-06 permanece **ABERTO**. E140-06 é proposta candidata.

### E140-07 — Representação de afetados, legitimidade e conflito entre finalidades

**Achado respondido:** A139-07 — contestabilidade não define legitimidade, participação afetada nem resolução de finalidades incompatíveis.  
**Prioridade herdada:** P1, ainda candidata.  
**Objetivo:** evitar que a finalidade declarada pelo proponente seja tratada como representação automática de todos os afetados.

**Contrato candidato**
1. Toda finalidade registra proponente, beneficiários pretendidos, grupos potencialmente afetados, autoridade invocada, escopo e consequências previsíveis.
2. A representação é declarada com limites: quem fala por quem, com qual mandato ou evidência de participação.
3. Pessoas ou grupos afetados podem apresentar objeções por canais definidos; ausência de participação não equivale a consentimento.
4. Finalidades concorrentes são registradas separadamente, com benefícios, danos, autoridade e grupos afetados, sem fundi-las em uma finalidade artificial.
5. Conflito sem resolução permanece como conflito; o sistema não inventa prioridade moral, legal ou política.
6. A decisão normativa identifica quem decidiu, sob qual autoridade, com quais limites e como pode ser contestada.
7. Assimetria de poder, barreiras de acesso e representação indireta são registradas como limitações do processo.

**Invariantes candidatos**
- Proponente não é automaticamente representante de todos os afetados.
- Silêncio ou ausência de participação não equivale a concordância.
- Finalidades incompatíveis não são apagadas por agregação.
- Base de autoridade e limites de jurisdição são explícitos.
- Conflito não resolvido permanece visível em resultados downstream.

**Tradeoffs reais**
- **Benefício:** participação e delimitação de representação tornam consequências distributivas mais visíveis.
- **Custo:** consulta pode exigir tempo, acessibilidade, mediação e proteção contra exposição.
- **Risco residual:** grupos vulneráveis podem continuar sub-representados; não existe procedimento neutro em todos os contextos.
- **Tensão:** ampliar participação melhora pluralidade, mas pode tornar decisões mais lentas; delegação aumenta eficiência, mas pode concentrar poder.
- **Decisão reservada:** critérios de legitimidade, representação, autoridade e resolução de conflito.

**Casos-limite**
- Um grupo afetado não consegue participar por barreira econômica, técnica ou linguística.
- Representantes discordam internamente.
- Finalidade legal é contestada por finalidade humanitária.
- Benefício agregado convive com dano localizado grave.
- A finalidade muda depois da implantação.

**Critérios mensuráveis de saída para reavaliação**
- 100% das finalidades amostradas identificam proponente, autoridade e escopo.
- Grupos afetados conhecidos são listados, com lacunas de representação.
- Canais de contestação e respostas são rastreáveis.
- Conflitos entre finalidades têm estado explícito e não são apagados.
- Toda decisão normativa identifica autoridade e responsável.
- Ausência de participação nunca é codificada como consentimento.

**Estado:** A139-07 permanece **ABERTO**. E140-07 é proposta candidata.

### E140-08 — Autenticidade, integridade, anti-replay e confirmação independente do efeito

**Achado respondido:** A139-08 — contrato semântico não garante autenticidade, integridade ou correspondência do recibo com o efeito real.  
**Prioridade herdada:** P1, ainda candidata.  
**Objetivo:** separar a validade formal de um recibo da verdade da declaração e da ocorrência do efeito.

**Contrato candidato**
1. O recibo identifica emissor, operação, objeto, contexto, versão do contrato, instante declarado, nonce/identificador único e vínculo com a solicitação original.
2. Autenticidade e integridade indicam mecanismo utilizado, escopo de proteção, gestão de chaves, validade e limitações.
3. Proteção contra replay exige política explícita de unicidade, janela temporal, armazenamento de identificadores processados e tratamento de repetição.
4. Cadeia de custódia registra criação, transmissão, recepção, transformação, armazenamento e verificações relevantes.
5. Confirmação do efeito é uma observação separada, com método, observador, fonte e independência em relação ao emissor do recibo.
6. Assinatura válida demonstra, no máximo, vínculo criptográfico conforme a chave e protocolo adotados; não demonstra automaticamente veracidade semântica, legitimidade ou efeito físico.
7. Falha de chave, rotação, revogação e comprometimento são estados explícitos.

**Invariantes candidatos**
- Recibo não é aceito como prova de efeito apenas por ser assinado.
- Operação, emissor, objeto e contexto são vinculados.
- Repetição e substituição têm tratamento definido.
- Cadeia de custódia não omite transformações conhecidas.
- Limites criptográficos e observacionais são declarados.

**Tradeoffs reais**
- **Benefício:** separação de propriedades reduz confusão entre autenticidade documental e realidade do evento.
- **Custo:** gestão de chaves, armazenamento, observadores e reconciliação aumentam complexidade.
- **Risco residual:** emissor autorizado pode declarar algo falso; observador independente também pode estar errado ou comprometido.
- **Tensão:** verificação rigorosa aumenta confiança em propriedades específicas, mas pode reduzir desempenho e disponibilidade.
- **Decisão reservada:** mecanismos concretos, autoridades, retenção, nível de independência e tolerância a falhas.

**Casos-limite**
- Recibo assinado corretamente corresponde a outra operação.
- Mesmo recibo é repetido em contexto diferente.
- Chave válida foi comprometida antes da emissão.
- Provedor assina conclusão que não corresponde ao efeito físico.
- Observador independente usa o mesmo sensor ou infraestrutura do emissor.

**Critérios mensuráveis de saída para reavaliação**
- 100% dos recibos amostrados contêm vínculo identificável com operação e contexto, ou são classificados como incompletos.
- Política anti-replay define unicidade, janela e comportamento em duplicidade.
- Mecanismo de autenticidade/integridade e seu escopo estão documentados.
- Cadeia de custódia registra todas as transformações conhecidas na amostra.
- Confirmação de efeito identifica observador e método separados do recibo.
- Nenhuma conclusão de efeito é inferida apenas da assinatura.

**Estado:** A139-08 permanece **ABERTO**. E140-08 é proposta candidata.

### E140-09 — Seleção de avaliadores, viés comum e distinção entre validade e confiabilidade

**Achado respondido:** A139-09 — concordância pode refletir viés compartilhado e não confiabilidade.  
**Prioridade herdada:** P1, ainda candidata.  
**Objetivo:** impedir que concordância interavaliadores seja tratada como prova de validade da rubrica ou verdade da conclusão.

**Contrato candidato**
1. Registrar critérios de seleção, experiência relevante, treinamento, conflitos e limitações dos avaliadores.
2. Distinguir três dimensões: confiabilidade entre avaliadores, validade do instrumento/rubrica e qualidade/independência da evidência.
3. Quando apropriado, usar cegamento de identidade, resultado esperado ou fonte; declarar quando o contexto impede cegamento.
4. Investigar causas de concordância comum: mesma fonte, método, instituição, formação, incentivo, modelo ou pressuposto.
5. Rubrica tem versão, justificativa, exemplos de aplicação e histórico de mudança; alterações após resultado são identificadas.
6. Discordância é analisada: pode indicar erro, ambiguidade, evidência insuficiente ou pluralidade legítima.
7. Métricas de concordância, quando usadas, informam amostra, prevalência, unidade, método e limitações; não são critério isolado de verdade.
8. Avaliação externa não é chamada de independente sem análise de relações e dependências relevantes.

**Invariantes candidatos**
- Concordância não equivale a validade.
- Rubrica não é alterada retroativamente sem versionamento.
- Conflitos e relações relevantes são declarados.
- Discordância não é descartada como ruído sem análise.
- Evidência comum não se torna independente por ser avaliada por várias pessoas.

**Tradeoffs reais**
- **Benefício:** avaliação multidimensional identifica vieses comuns e melhora transparência.
- **Custo:** seleção, cegamento e análise de discordância demandam recursos e podem atrasar conclusões.
- **Risco residual:** vieses culturais, institucionais ou metodológicos podem permanecer invisíveis.
- **Tensão:** cegamento reduz influência de expectativas, mas pode retirar contexto necessário para julgar corretamente.
- **Decisão reservada:** qualificação, composição, independência, métrica e limiares de aceitação.

**Casos-limite**
- Todos os avaliadores compartilham fonte enviesada.
- Concordância alta é obtida sobre premissa falsa.
- Rubrica muda depois de conhecido o resultado.
- Discordância decorre de conceitos genuinamente ambíguos.
- Avaliador externo depende financeiramente da entidade avaliada.

**Critérios mensuráveis de saída para reavaliação**
- 100% dos avaliadores da amostra têm perfil e conflitos declarados.
- Rubrica e versão são identificadas em cada avaliação.
- Confiabilidade, validade e qualidade da evidência aparecem como campos separados.
- Causas comuns são analisadas em matriz própria.
- Discordâncias relevantes têm classificação e justificativa.
- Nenhuma conclusão de validade se baseia exclusivamente em concordância.

**Estado:** A139-09 permanece **ABERTO**. E140-09 é proposta candidata.

### E140-10 — Protocolo de propagação, consumidores incompatíveis e reconciliação de efeitos

**Achado respondido:** A139-10 — matriz de conflito não define propagação, prioridade temporal ou responsabilidade por efeitos em cadeia.  
**Prioridade herdada:** P0, ainda candidata.  
**Objetivo:** diferenciar mensagem emitida, mensagem recebida, estado reconhecido, ação contida e efeito reconciliado.

**Contrato candidato**
1. Cada estado de evento possui identificador, versão/sequence, origem, escopo, instante declarado, validade e relação com eventos anteriores.
2. Consumidores declaram protocolo e versões aceitas. Consumidor legado ou incompatível é identificado como risco explícito.
3. Confirmação de transporte, confirmação de interpretação e confirmação de aplicação são eventos distintos.
4. Mensagens fora de ordem, duplicadas ou conflitantes seguem regra de ordenação e reconciliação previamente declarada.
5. A propagação pode ser síncrona ou assíncrona; o contrato identifica janela máxima pretendida, dependências e limites, sem prometer entrega universal.
6. Efeitos em curso são inventariados por estado: não iniciado, iniciado, parcialmente aplicado, concluído, irreversível ou desconhecido.
7. A responsabilidade pela reconciliação é atribuída a uma função ou autoridade identificável, sem confundir atribuição administrativa com culpa jurídica.
8. Consumidor que não reconhece estado crítico não é presumido como contido; deve haver política de isolamento, operação degradada ou escalonamento, conforme decisão de domínio.
9. Notificação emitida não prova contenção. Contenção não prova reversão. Reversão não prova reparação integral.

**Invariantes candidatos**
- Versão/sequence não retrocede silenciosamente.
- Confirmação de transporte não é confirmação de aplicação.
- Consumidor incompatível permanece visível.
- Efeito em curso não é tratado como inexistente.
- Estado não reconciliado permanece explícito.
- Responsabilidade e trilha de reconciliação são identificáveis.

**Tradeoffs reais**
- **Benefício:** protocolo explícito reduz ambiguidade de estados e torna falhas parciais rastreáveis.
- **Custo:** coordenação, confirmação e compatibilidade elevam latência, esforço e manutenção.
- **Risco residual:** consumidores desconhecidos, sistemas externos e efeitos irreversíveis podem impedir contenção completa.
- **Tensão:** propagação síncrona reduz janela de divergência, mas aumenta indisponibilidade; propagação assíncrona melhora resiliência, mas mantém estados temporariamente divergentes.
- **Decisão reservada:** prioridades, prazos, comportamento de consumidores legados e limites aceitáveis de operação parcial.

**Casos-limite**
- Consumidor legado ignora estado de bloqueio.
- Mensagens conflitantes chegam fora de ordem.
- Dois coordenadores emitem decisões incompatíveis.
- A ação já é irreversível quando o conflito é detectado.
- A contenção causa dano maior que a operação suspensa.
- A confirmação chega, mas o efeito real não ocorreu.

**Critérios mensuráveis de saída para reavaliação**
- 100% dos consumidores conhecidos têm versão/protocolo e estado de compatibilidade declarados.
- Cada mensagem de estado tem identificador e sequência/versionamento.
- Confirmação de transporte, interpretação e aplicação são separadas.
- Janela máxima de propagação é definida por classe ou declarada desconhecida.
- Efeitos em curso têm estado e responsável de reconciliação.
- Cenários de duplicidade, desordem, partição, legado e irreversibilidade estão especificados antes de teste.

**Estado:** A139-10 permanece **ABERTO**. E140-10 é proposta candidata.

## 4. Matriz de rastreabilidade A139 → E140

| Achado de origem | Errata candidata | Núcleo da resposta | Estado do achado |
|---|---|---|---|
| A139-01 | E140-01 | descoberta plural, causas comuns, cobertura e limites de independência | ABERTO |
| A139-02 | E140-02 | governança de contestação, legitimidade e captura | ABERTO |
| A139-03 | E140-03 | taxonomia epistemológica e padrões de evidência por domínio | ABERTO |
| A139-04 | E140-04 | epochs, revogação distribuída e partições | ABERTO |
| A139-05 | E140-05 | pré-registro, seleção pós-resultado e validade externa | ABERTO |
| A139-06 | E140-06 | linhagem transitiva, snapshots e retificação limitada | ABERTO |
| A139-07 | E140-07 | representação, autoridade e finalidades concorrentes | ABERTO |
| A139-08 | E140-08 | autenticidade, integridade, anti-replay e efeito real | ABERTO |
| A139-09 | E140-09 | avaliadores, viés comum, validade e confiabilidade | ABERTO |
| A139-10 | E140-10 | propagação, compatibilidade e reconciliação | ABERTO |

## 5. Matriz de dependências conceituais

| Errata | Dependências principais | Razão da dependência |
|---|---|---|
| E140-01 | E140-02, E140-07, E140-09 | descoberta depende de modelos, finalidade e capacidade de avaliação |
| E140-02 | E140-01, E140-04, E140-09 | contestação depende de observabilidade, autoridade e seleção de avaliadores |
| E140-03 | E140-05, E140-06, E140-09 | evidência depende de estimando, linhagem e avaliação |
| E140-04 | E140-02, E140-08, E140-10 | revogação depende de governança, autenticidade e propagação |
| E140-05 | E140-01, E140-06, E140-07, E140-09 | estimando depende de universo, identidade, finalidade e avaliação |
| E140-06 | E140-05, E140-08, E140-10 | retificação depende de métricas, recibos e consumidores |
| E140-07 | E140-01, E140-05, E140-08 | finalidade depende de universo, mensuração e efeitos |
| E140-08 | E140-04, E140-06, E140-10 | recibos dependem de autorização, identidade e propagação |
| E140-09 | E140-01, E140-02, E140-05 | avaliação depende de fontes, modelos e adequação do estimando |
| E140-10 | E140-04, E140-06, E140-08 | propagação depende de autorização, linhagem e recibos |

As dependências são hipóteses de relação para orientar revisão. Não provam causalidade, não encerram achados e não significam que uma errata resolva outra.

## 6. Cenários T140 — propostos e não executados

| ID | Cenário adversarial | Errata relacionada | Resultado que deverá ser definido antes de eventual teste |
|---|---|---|---|
| T140-01 | Duas fontes aparentemente distintas compartilham subcontratado e autoridade de atualização não inventariados | E140-01 | dependência latente e limite de cobertura permanecem visíveis |
| T140-02 | Comitê selecionador rejeita modelo plausível e inclui alternativas fracas para aparentar pluralidade | E140-02 | critérios, conflitos e rejeições tornam-se rastreáveis |
| T140-03 | Hipótese não falsificável recebe status de demonstrada por não ter sido refutada | E140-03 | estado é recusado ou reclassificado conforme padrão explícito |
| T140-04 | Nó isolado recebe autorização antiga durante partição após revogação emitida | E140-04 | estado local e revogação global não são confundidos |
| T140-05 | Estimando é alterado depois de observado resultado e análise é apresentada como confirmatória original | E140-05 | versão anterior e natureza exploratória ficam preservadas |
| T140-06 | Fonte é corrigida, mas um relatório exportado e um pipeline indireto continuam com valor antigo | E140-06 | derivados conhecidos e destinos não rastreáveis são diferenciados |
| T140-07 | Grupo afetado não participa por barreira de acesso e sua ausência é interpretada como consentimento | E140-07 | ausência de participação não é convertida em concordância |
| T140-08 | Recibo assinado é repetido para operação diferente e o efeito físico não é observado | E140-08 | assinatura, vínculo da operação e efeito permanecem propriedades separadas |
| T140-09 | Avaliadores concordam porque compartilham a mesma fonte enviesada e rubrica alterada pós-resultado | E140-09 | concordância não é tratada como validade independente |
| T140-10 | Consumidor legado ignora bloqueio e mensagens conflitantes chegam fora de ordem após ação irreversível | E140-10 | propagação, incompatibilidade e efeito não reconciliado são explicitados |

**Estado dos cenários:** todos são propostas para desenho futuro. Nenhum fixture foi criado e nenhum cenário foi executado. Não há resultados empíricos.

## 7. Riscos transversais e controles contra falsa conclusão

Os dez temas compartilham riscos que devem ser tratados como verificações transversais:

1. **Circularidade de suficiência:** o próprio mecanismo avaliado não pode definir sozinho o que conta como prova de sua suficiência.
2. **Falsa precisão:** percentuais e limiares precisam de denominador, unidade, população e incerteza; número sem base não é evidência.
3. **Falsa independência:** equipes, fontes, fornecedores, modelos ou avaliadores nominalmente distintos podem compartilhar causas comuns.
4. **Falsa confirmação:** recebimento, assinatura, concordância, ausência de alerta ou execução sem erro não demonstram o efeito alegado.
5. **Fronteiras oportunistas:** escopo não pode ser reduzido depois de conhecido o resultado sem preservar a mudança e suas consequências.
6. **Dependências ocultas:** inventário incompleto deve permanecer incompleto, não ser convertido em declaração de ausência.
7. **Consequências da inação:** bloquear ou suspender pode causar dano; esse risco precisa ser comparado com o risco da ação, sem presumir que inação é neutra.
8. **Efeitos parciais:** sucesso parcial, entrega parcial e contenção parcial não podem ser apresentados como conclusão total.
9. **Autoridade indevida:** mecanismo técnico não cria legitimidade normativa, jurídica ou moral por si só.
10. **Correção retroativa:** retificar um registro não garante que cópias, decisões ou efeitos anteriores tenham sido revertidos.

Nenhum desses controles deve ser considerado satisfeito apenas por sua presença textual. A evidência necessária depende do domínio e do tipo de alegação.

## 8. Decisões reservadas ao autor

Permanecem exclusivamente reservadas a Adriano Gomes da Silva:

- aprovar, rejeitar, modificar ou adiar E140-01 a E140-10;
- definir a taxonomia epistemológica definitiva e padrões de evidência por domínio;
- estabelecer o significado e os limites de independência;
- definir governança, participação e adjudicação de modelos;
- determinar política de autorização, revogação, epochs e operação offline;
- aprovar regras de pré-registro, estimandos e análises exploratórias;
- estabelecer retenção, retificação, notificação e responsabilidade downstream;
- definir representação de partes afetadas e tratamento de finalidades concorrentes;
- escolher requisitos e mecanismos criptográficos e observacionais;
- definir composição, competência e independência de avaliadores;
- aprovar protocolo de propagação, reconciliação e tratamento de consumidores legados;
- decidir prioridades finais, arquitetura, implementação, testes e validação.

Este caderno não presume consentimento, aprovação tácita ou delegação dessas decisões.

## 9. Estado cumulativo e preservação do histórico

- E140-01 a E140-10: **PROPOSTAS DOCUMENTAIS CANDIDATAS; NÃO APROVADAS, NÃO IMPLEMENTADAS E NÃO VALIDADAS**.
- A139-01 a A139-10: **ABERTOS**.
- A137-01 a A137-10: permanecem **ABERTOS**.
- A135, A133, A131, A129, A127, A125 e achados anteriores: preservam os estados previamente registrados.
- T140-01 a T140-10: propostos e não executados.
- T139 e cenários anteriores: preservam seus estados anteriores; não são declarados executados por este documento.
- Fórmulas 001–122: preservadas cumulativamente, sem alteração, apagamento ou renumeração.
- Cadernos 001–139: preservados cumulativamente, sem alteração, apagamento ou renumeração.
- Nenhum achado anterior é encerrado por esta errata.

## 10. Registro do trabalho efetivamente realizado

**Realizado nesta etapa:** recuperação integral do Caderno 139; confirmação de seu Blob SHA e comprimento; confirmação de que o caminho destinado ao Caderno 140 não existia antes da criação; elaboração documental de dez erratas candidatas, dez cenários propostos, matriz de rastreabilidade, matriz de dependências, critérios mensuráveis e decisões reservadas.

**Não realizado nesta etapa:** inspeção de código ou infraestrutura; implementação de contratos; criação de fixtures; execução de cenários, testes, fuzzing ou benchmarks; prova formal; validação matemática computacional, criptográfica, operacional ou de segurança; auditoria independente; aprovação autoral; encerramento de achados.

A publicação comprova a existência do registro documental e seus metadados recuperados. Não comprova correção técnica, suficiência, segurança ou funcionamento operacional das propostas.

## 11. Próxima etapa

**Caderno Técnico Experimental 141 — Revisão adversarial integrada do Caderno 140.**

A próxima revisão deverá tentar refutar E140-01 a E140-10, procurando critérios que possam ser satisfeitos sem a propriedade pretendida, ambiguidades de domínio, dependências ocultas, circularidade, custos omitidos, efeitos adversos da inação e critérios de saída que permitam falso positivo. Deve preservar A139-01 a A139-10 como ABERTOS até decisão autoral e evidência apropriada, mantendo Fórmulas 001–122 e Cadernos 001–140 intactos.
