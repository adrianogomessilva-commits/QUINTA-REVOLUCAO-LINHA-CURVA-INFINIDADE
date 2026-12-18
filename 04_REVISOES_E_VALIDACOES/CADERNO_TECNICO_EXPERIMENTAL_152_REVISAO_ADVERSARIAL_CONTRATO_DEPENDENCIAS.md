# Caderno Técnico Experimental 152 — Revisão adversarial do contrato integrado de dependências e da política de invalidação

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não aprovada  
**Base primária:** Caderno Técnico Experimental 151, recuperado diretamente do repositório  
**Blob SHA da base:** `68aebcd1a3be9183f5350ffd3c917497f54e7691`  
**Escopo:** contrato integrado de dependências, manifesto de resultados, grafo, política de invalidação, estados, portões G1–G9 e riscos residuais  
**Estado:** N2 — revisão documental; nenhuma validação operacional

## 1. Finalidade e postura adversarial

Este caderno submete o próprio contrato proposto no Caderno 151 a uma crítica adversarial. Não se presume que a matriz de dependências, o manifesto, as classes de impacto, os estados ou os nove portões sejam corretos apenas porque foram organizados de forma coerente.

A pergunta central não é se o contrato descreve uma arquitetura plausível, mas se ele consegue evitar conclusões indevidas diante de mudanças, omissões, contradições, falhas de propagação, perda de evidências e estados parcialmente conhecidos.

A revisão procura, em especial:
- dependências reais não registradas ou registradas com granularidade inadequada;
- ciclos, recursão e propagação não terminante;
- invalidação excessiva, insuficiente ou seletiva;
- conflitos de versão e alterações semanticamente indiretas;
- snapshots inconsistentes e dependências externas;
- cópias, caches, exportações e consumidores que não recebem retificações;
- resultados históricos que precisam permanecer reproduzíveis sem serem apresentados como atuais;
- mudanças retroativas em fontes e evidências;
- colisões entre estados epistêmicos, de execução, dependência, cobertura e decisão normativa;
- situações em que reavaliar não é possível por perda ou transformação irreversível das entradas;
- integridade criptográfica confundida com autenticidade, completude ou correção semântica.

**Regra de honestidade:** encontrar uma falha documental não prova que uma implementação real já falhou. Da mesma forma, acrescentar uma regra textual não demonstra que a falha foi corrigida operacionalmente.

## 2. Base recuperada e limites de escopo

O Caderno 151 foi recuperado diretamente do caminho:
`04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_151_MATRIZ_RESOLUCAO_CONTRATO_DEPENDENCIAS.md`.

- Blob SHA recuperado: `68aebcd1a3be9183f5350ffd3c917497f54e7691`.
- Comprimento retornado: 24.795 caracteres.
- Título e conteúdo correspondem à matriz de resolução e ao contrato integrado de dependências.
- A revisão limita-se ao conteúdo recuperado do Caderno 151; não declara auditoria integral do repositório, das fórmulas, dos cadernos anteriores ou de código.

Não foram inspecionados componentes de implementação. Não foram criados fixtures. Não foram executados testes, simulações, benchmarks ou experimentos.

## 3. Método de revisão

Cada achado contém:
1. **Alvo:** trecho ou mecanismo conceitual do Caderno 151.
2. **Contraexemplo:** situação concreta que pode produzir comportamento incorreto ou conclusão não sustentada.
3. **Falha potencial:** o que o contrato não impede ou não determina.
4. **Impacto:** consequência sobre validade, rastreabilidade, reprodutibilidade ou uso.
5. **Regra corretiva candidata:** requisito documental a considerar, sem convertê-lo em decisão normativa final.
6. **Critério de fechamento documental:** evidência textual que uma futura revisão precisaria apresentar.

Os critérios de fechamento não significam que os achados estejam fechados neste caderno. A revisão é uma etapa de descoberta e formulação de obrigações, não uma autocertificação.

## 4. Achados adversariais

### A152-01 — Dependências ocultas fora do grafo declarado

**Alvo:** seções 3, 7.4, 8.4 e 13 do Caderno 151.  
**Contraexemplo:** um resultado depende de uma configuração global, biblioteca, tabela de conversão, política de acesso ou variável ambiental que não aparece em `dependency_refs`. A fonte declarada permanece inalterada, mas a configuração externa muda o resultado.  
**Falha potencial:** o grafo parece completo dentro do universo que conhece, sem conseguir provar que esse universo contém todas as dependências relevantes.  
**Impacto:** resultado pode continuar marcado como atual apesar de alteração causal não rastreada.  
**Regra corretiva candidata:** distinguir dependências declaradas, dependências descobertas, dependências presumidas e dependências desconhecidas; declarar a fronteira de observabilidade do inventário. Ausência de dependência registrada não pode ser interpretada como prova de ausência de dependência.  
**Critério de fechamento:** exemplos que cubram dependência ambiental, implícita, transitiva e externa, com política explícita para dependência não observável.

### A152-02 — Circularidade e ciclos no grafo de dependências

**Alvo:** seção 7.4 e regra de impacto transitivo da seção 8.  
**Contraexemplo:** A depende de B e B depende de A; ou A depende de B, B de C e C de A. Uma alteração em A dispara reavaliação circular, ordem instável ou repetição infinita.  
**Falha potencial:** o contrato orienta a propagação, mas não define se ciclos são proibidos, permitidos, agrupados ou tratados como unidade de dependência fortemente conectada.  
**Impacto:** invalidação não terminante, resultados intermediários inconsistentes ou falsa impressão de conclusão da cascata.  
**Regra corretiva candidata:** definir política para ciclos: detecção, classificação, ponto fixo quando formalmente justificável, bloqueio quando não resolvido e registro da ordem de processamento. Não presumir que todo ciclo possa ser resolvido por iteração.  
**Critério de fechamento:** regras distintas para ciclo estrutural, ciclo de dependência de versão e ciclo de cálculo; critério de parada e estado de falha explícitos.

### A152-03 — Propagação recursiva sem transação ou fronteira atômica

**Alvo:** seções 8.1, 8.3 e 8.4.  
**Contraexemplo:** uma atualização alcança alguns descendentes e o processo falha antes de alcançar os demais. Parte dos resultados aparece invalidada e parte continua apresentada como atual.  
**Falha potencial:** a política não define se a invalidação é atômica, transacional, incremental ou eventualmente consistente, nem como expor progresso parcial.  
**Impacto:** consumidores podem combinar resultados de gerações diferentes.  
**Regra corretiva candidata:** registrar geração de invalidação, conjunto-alvo, estado de propagação, progresso, falhas e reconciliação. Enquanto a propagação relevante não estiver concluída ou delimitada, declarar estado parcial/indeterminado nos resultados afetados.  
**Critério de fechamento:** ciclo de vida documental completo para propagação iniciada, interrompida, retomada, concluída e falha permanente.

### A152-04 — Invalidação excessiva por dependência meramente nominal

**Alvo:** seção 8.  
**Contraexemplo:** um artefato depende de um catálogo de unidades, mas a alteração em uma unidade que não é usada pelo resultado dispara invalidação de todos os resultados que referenciam o catálogo.  
**Falha potencial:** dependência no nível de artefato inteiro pode ser grosseira demais para representar dependência por elemento, intervalo, campo ou regra efetivamente utilizada.  
**Impacto:** reprocessamento desnecessário, custo elevado e fadiga de alertas; pode induzir operadores a ignorar invalidações legítimas.  
**Regra corretiva candidata:** permitir granularidade de dependência por artefato, versão, componente, registro, intervalo ou regra, quando comprovável; preservar fallback conservador quando a granularidade não puder ser demonstrada.  
**Critério de fechamento:** pares de exemplos em que uma mudança local afeta e não afeta resultados diferentes, com justificativa reproduzível da granularidade.

### A152-05 — Invalidação insuficiente por dependência semântica indireta

**Alvo:** seções 7.4 e 8.3.  
**Contraexemplo:** uma regra de normalização muda. Nenhum arquivo diretamente listado como entrada do resultado muda, mas a interpretação de um campo e o significado do resultado são alterados.  
**Falha potencial:** a política pode rastrear dependências técnicas diretas sem reconhecer dependências semânticas mediadas por convenções, defaults, taxonomias ou interpretação humana.  
**Impacto:** resultado semanticamente obsoleto continua com aparência de atual.  
**Regra corretiva candidata:** registrar dependências de significado e de interpretação, não apenas dependências de arquivo ou artefato; alterações semânticas exigem análise de impacto mesmo quando o valor bruto não muda.  
**Critério de fechamento:** exemplos de alteração semântica sem alteração de dado bruto e regra explícita para classificar o impacto.

### A152-06 — Mudança de versão sem mudança de conteúdo e mudança de conteúdo sem mudança de versão

**Alvo:** manifesto da seção 7.2 e imutabilidade da seção 7.3.  
**Contraexemplo:** uma versão é incrementada sem alteração material, ou o conteúdo muda mantendo o mesmo identificador/versão por erro de publicação.  
**Falha potencial:** a política não define a relação entre identidade lógica, versão declarada, hash de conteúdo e revisão editorial.  
**Impacto:** invalidações falsas ou ausência de invalidação; referências históricas ambíguas.  
**Regra corretiva candidata:** separar ID estável, número/identificador de versão, hash do conteúdo e evento de publicação; definir tratamento para republicação idêntica, correção de metadados e mutação indevida.  
**Critério de fechamento:** matriz de casos que distinga mudança de identidade, versão, conteúdo, metadados e significado.

### A152-07 — Compatibilidade declarada sem prova contextual

**Alvo:** campos de versão e compatibilidade das seções 7.2 e 7.3.  
**Contraexemplo:** versão B é declarada compatível com A em geral, mas não para certo tipo de relação, intervalo temporal, perfil de identidade ou modalidade.  
**Falha potencial:** compatibilidade global pode ocultar restrições condicionais e escopos de validade.  
**Impacto:** combinações inválidas aceitas silenciosamente.  
**Regra corretiva candidata:** compatibilidade deve indicar contexto, escopo, direção, condições, exceções, autoridade da declaração e evidência; não presumir simetria ou transitividade.  
**Critério de fechamento:** exemplos de compatibilidade assimétrica, condicional, não transitiva e parcialmente aplicável.

### A152-08 — Snapshot identificável, porém internamente inconsistente

**Alvo:** `input_snapshot_id`, `scope_id` e `created_at` na seção 7.2.  
**Contraexemplo:** o snapshot reúne tabela A de um instante e tabela B de outro, embora cada arquivo tenha hash e timestamp próprios. A combinação nunca existiu como estado coerente do sistema de origem.  
**Falha potencial:** identificabilidade dos componentes é confundida com consistência temporal e transacional do conjunto.  
**Impacto:** resultado calculado sobre estado impossível ou contraditório.  
**Regra corretiva candidata:** registrar política de captura, fronteira transacional, relógios, offsets, consistência causal e lacunas de sincronização. Se a consistência global não puder ser demonstrada, qualificá-la como desconhecida ou parcial.  
**Critério de fechamento:** distinção entre snapshot imutável, snapshot consistente, coleção de versões e fotografia aproximada.

### A152-09 — Dependências externas mutáveis e indisponíveis

**Alvo:** manifesto e dependências da seção 7.  
**Contraexemplo:** um serviço externo, API, modelo remoto, lista de revogação ou fonte de dados muda sem fornecer versão histórica recuperável. O resultado antigo não pode ser reconstruído.  
**Falha potencial:** `evidence_refs` e `dependency_refs` podem identificar a fonte, mas não garantir acesso ao conteúdo exato utilizado.  
**Impacto:** reprodutibilidade impossível, mesmo com registro aparentemente completo.  
**Regra corretiva candidata:** distinguir referência, cópia preservada, prova de captura, disponibilidade futura e direito de retenção; declarar explicitamente quando o conteúdo não foi arquivado ou não pode ser reproduzido.  
**Critério de fechamento:** estados para fonte recuperável, fonte indisponível, fonte mutável sem histórico e fonte cuja preservação é vedada.

### A152-10 — Caches e resultados intermediários fora da cadeia de invalidação

**Alvo:** seções 7.4 e 8.4.  
**Contraexemplo:** um resultado final é recalculado, mas um cache ou materialização intermediária antiga continua sendo servida por um consumidor.  
**Falha potencial:** o grafo lógico não inclui necessariamente todas as instâncias de armazenamento e caminhos de leitura.  
**Impacto:** valores obsoletos reaparecem mesmo após invalidação declarada como concluída.  
**Regra corretiva candidata:** separar dependência lógica de dependência de distribuição/materialização; identificar caches, réplicas, cópias e políticas de expiração ou revogação.  
**Critério de fechamento:** demonstração documental de como cada classe de cópia recebe, confirma ou falha em receber uma retificação.

### A152-11 — Exportações e cópias sem mecanismo de retificação

**Alvo:** seção 8.4 e risco residual da seção 13.  
**Contraexemplo:** um relatório PDF, CSV, planilha ou captura foi exportado e enviado a terceiros. Uma dependência muda posteriormente, mas a cópia permanece circulando sem aviso.  
**Falha potencial:** o contrato pode controlar o repositório original, não o ciclo de vida das cópias distribuídas.  
**Impacto:** terceiros continuam usando conclusão obsoleta sem conhecer a mudança.  
**Regra corretiva candidata:** cada exportação deve, quando aplicável, carregar identificador, versão, instante de corte, estado, limitações e referência de verificação; definir mecanismo de aviso/retificação e declarar limites de revogação de cópias não controladas.  
**Critério de fechamento:** distinguir cópia controlada, cópia rastreável, cópia não controlada e cópia cuja retificação não pode ser confirmada.

### A152-12 — Consumidor que ignora qualificadores e estados

**Alvo:** seção 9 e exportação mencionada na seção 13.  
**Contraexemplo:** um consumidor lê o valor numérico de um resultado, mas ignora que seu estado de dependência é POTENCIALMENTE OBSOLETO ou que a cobertura é parcial.  
**Falha potencial:** manter dimensões separadas no modelo não garante que todos os consumidores as preservem ou respeitem.  
**Impacto:** uma conclusão qualificada é apresentada como definitiva.  
**Regra corretiva candidata:** definir contrato de consumo: valor e qualificadores inseparáveis; proibir promoção automática de estado; exigir comportamento explícito para consumidor incompatível ou incapaz de preservar metadados.  
**Critério de fechamento:** exemplos de consumidor fiel, consumidor que perde metadados, consumidor legado e consumidor que deliberadamente ignora estados.

### A152-13 — Estados ortogonais sem regra de composição

**Alvo:** seção 9.  
**Contraexemplo:** resultado epistemicamente CONFIRMADO para uma versão histórica, execução COMPLETA no escopo, dependência INVALIDADA para a finalidade atual e cobertura DESCONHECIDA. O contrato lista dimensões, mas não determina qual status composto deve ser exibido.  
**Falha potencial:** estados independentes podem gerar combinações contraditórias ou interpretações divergentes entre interfaces.  
**Impacto:** o mesmo resultado pode ser apresentado como válido, inválido ou indeterminado conforme o consumidor.  
**Regra corretiva candidata:** manter estados atômicos e definir projeções de apresentação por finalidade; nenhuma projeção pode apagar dimensões. Criar precedência somente para uso operacional claramente delimitado, sem transformar precedência de interface em verdade epistêmica.  
**Critério de fechamento:** tabela de combinações relevantes e regras de apresentação que preservem os estados de origem.

### A152-14 — Reavaliação impossível por perda de entradas ou transformação irreversível

**Alvo:** estado REAVALIADO da seção 8.2 e manifesto da seção 7.2.  
**Contraexemplo:** um dado original foi descartado após transformação com perda; a nova regra exige detalhe que já não existe. Ou a fonte externa deixou de existir e não houve captura preservada.  
**Falha potencial:** a palavra reavaliação pode sugerir que recalcular sempre é possível, mesmo quando faltam entradas essenciais.  
**Impacto:** aproximação ou reconstrução especulativa pode ser confundida com reavaliação fiel.  
**Regra corretiva candidata:** distinguir reavaliação exata, reavaliação parcial, estimativa, reconstrução aproximada e impossibilidade de reavaliação; registrar informação perdida e limites irrecuperáveis.  
**Critério de fechamento:** critérios que impeçam chamar estimativa ou reconstrução de reexecução/reavaliação exata.

### A152-15 — Resultados históricos confundidos com resultados atuais

**Alvo:** estados VÁLIDO NA VERSÃO REFERENCIADA e REAVALIADO, seção 8.2.  
**Contraexemplo:** um resultado antigo continua correto em relação ao snapshot e às regras da época, mas não representa o estado atual. Um painel exibe o resultado histórico sem destacar o corte temporal.  
**Falha potencial:** a expressão “válido na versão referenciada” é semanticamente adequada, porém pode ser interpretada como validade presente.  
**Impacto:** anacronismo, uso decisório de dados históricos como atuais e perda de contexto.  
**Regra corretiva candidata:** separar validade histórica, atualidade temporal, adequação à finalidade e estado de dependência; exibir instante de referência e finalidade de uso.  
**Critério de fechamento:** exemplos em que o resultado permanece historicamente válido, mas não atual, e em que continua atual para uma finalidade limitada.

### A152-16 — Correções retroativas de fontes sem política de temporalidade do conhecimento

**Alvo:** `evidence_refs`, `created_at` e invalidação por impacto temporal.  
**Contraexemplo:** uma fonte oficial corrige retrospectivamente um dado de meses atrás. O conteúdo novo altera uma série histórica e todos os resultados derivados, mas a data de publicação da correção não coincide com o período a que o dado se refere.  
**Falha potencial:** o contrato não distingue tempo do evento, tempo de publicação, tempo de captura e tempo em que o sistema tomou conhecimento.  
**Impacto:** reconstruções históricas inconsistentes e incapacidade de explicar o que era conhecido em determinada data.  
**Regra corretiva candidata:** avaliar a necessidade de temporalidade bitemporal ou equivalente: validade no domínio e registro/conhecimento no sistema; preservar versões anteriores e o evento de retificação.  
**Critério de fechamento:** casos de correção retroativa, republicação, atraso de divulgação e reconstrução “conhecido naquela data”.

### A152-17 — Hash e integridade confundidos com autenticidade e veracidade

**Alvo:** seção 7.3 e observação de risco do Caderno 151.  
**Contraexemplo:** arquivo malicioso ou incorreto é preservado perfeitamente e tem hash íntegro; ou uma fonte falsificada é capturada sem alteração posterior.  
**Falha potencial:** o contrato reconhece que hash não prova correção, mas ainda não estabelece as dimensões independentes de autenticidade, cadeia de custódia e confiabilidade da fonte.  
**Impacto:** integridade técnica pode ser promovida indevidamente a confiança factual.  
**Regra corretiva candidata:** separar integridade do conteúdo, autenticidade da origem, cadeia de custódia, autoridade da fonte, independência, confiabilidade e correção semântica.  
**Critério de fechamento:** matriz que mostre o que cada propriedade prova e o que não prova.

### A152-18 — Alteração do mecanismo de invalidação não invalida seus próprios resultados

**Alvo:** política de invalidação da seção 8.  
**Contraexemplo:** uma regra de impacto defeituosa classificou um conjunto de resultados como não afetado. Posteriormente, a própria regra é corrigida, mas os resultados classificados pela regra antiga não são reavaliados.  
**Falha potencial:** o mecanismo que decide a invalidação não está explicitamente incluído como dependência dos estados que ele próprio produziu.  
**Impacto:** erro sistemático persiste porque a política de detecção não revisa suas decisões anteriores.  
**Regra corretiva candidata:** registrar versão do mecanismo, regra de impacto, configuração e evidência de decisão em cada evento de invalidação; mudança do mecanismo deve gerar análise retrospectiva do universo de decisões afetadas.  
**Critério de fechamento:** cadeia de proveniência para decisão de impacto e procedimento de reavaliação após correção do próprio mecanismo.

### A152-19 — Falsa segurança por declaração de dependência resolvida

**Alvo:** seção 7.4, item “evidência de que a dependência foi resolvida”.  
**Contraexemplo:** uma dependência está marcada como resolvida porque o identificador foi encontrado, mas o conteúdo está incompleto, a versão não é recuperável ou a fonte é contraditória.  
**Falha potencial:** “resolvida” pode misturar localização, disponibilidade, integridade, compatibilidade e suficiência.  
**Impacto:** manifesto aparenta completude sem sustentar a conclusão.  
**Regra corretiva candidata:** decompor estado de dependência em identificada, localizada, recuperável, íntegra, autenticada, compatível, suficiente e semanticamente avaliada, conforme aplicabilidade.  
**Critério de fechamento:** definições que impeçam tratar localização ou hash como suficiência da dependência.

### A152-20 — Escopo e universo de impacto não fechados

**Alvo:** `scope_id`, `budget_and_coverage` e classe de impacto de escopo.  
**Contraexemplo:** o resultado declara escopo de uma base local, mas uma regra comum também afeta um serviço externo ou uma cópia derivada que não integra esse escopo.  
**Falha potencial:** o contrato não define se o universo de consumidores e descendentes é fechado, enumerável ou parcialmente desconhecido.  
**Impacto:** invalidação é declarada concluída em um universo menor que o universo real de uso.  
**Regra corretiva candidata:** cada declaração de propagação deve indicar universo conhecido, universo monitorado, universo excluído e limite de descoberta; conclusão “propagação concluída” deve ser qualificada pelo universo.  
**Critério de fechamento:** cenários de universo fechado, aberto, parcialmente observável e externo não enumerável.

### A152-21 — Dependência de decisão humana e contexto normativo não versionados

**Alvo:** dependência normativa e seção 11 do Caderno 151.  
**Contraexemplo:** um resultado depende de decisão interpretativa do autor. A decisão é revista, mas não há vínculo formal entre a decisão, sua versão, justificativa, escopo e os resultados que a utilizaram.  
**Falha potencial:** a decisão é reconhecida como dependência, porém não há contrato mínimo de registro e impacto para sua revisão.  
**Impacto:** resultados permanecem ligados a premissa normativa que já não está vigente ou que foi reinterpretada.  
**Regra corretiva candidata:** registrar decisão normativa como artefato versionado, com autoria, data, justificativa, escopo, vigência, estado e referências aos resultados dependentes. Não delegar ao GPT-6 a decisão reservada ao autor.  
**Critério de fechamento:** exemplos de decisão pendente, vigente, substituída, revogada e de escopo limitado.

### A152-22 — Conflito entre autoridade de fontes e versões concorrentes

**Alvo:** evidências e compatibilidade do manifesto.  
**Contraexemplo:** duas fontes autorizadas publicam valores divergentes para o mesmo período; uma é atualizada depois, mas não necessariamente substitui a outra para a finalidade analisada.  
**Falha potencial:** o contrato rastreia fontes, mas não define como representar concorrência, conflito, precedência contextual ou ausência de adjudicação.  
**Impacto:** seleção silenciosa de uma fonte e falsa aparência de consenso.  
**Regra corretiva candidata:** preservar versões concorrentes, finalidade, autoridade contextual e estado de conflito; não resolver conflito apenas pela data mais recente ou por hierarquia genérica.  
**Critério de fechamento:** exemplos de fontes conflitantes, corrigidas, complementares e não comparáveis, com decisão de adjudicação explicitamente atribuída.

### A152-23 — Denominadores e cobertura mudam sem invalidar conclusões derivadas

**Alvo:** manifesto e seção 9, com referência aos A150-20, A150-23 e A150-27.  
**Contraexemplo:** uma revisão de linhagem altera a unidade de contagem ou remove duplicatas; o valor agregado muda mesmo que os registros numéricos individuais permaneçam iguais.  
**Falha potencial:** o contrato reconhece escopo e cobertura, mas não especifica a dependência do resultado em relação à definição do denominador e à regra de agregação.  
**Impacto:** métricas comparadas como se tivessem a mesma base quando o universo efetivo mudou.  
**Regra corretiva candidata:** declarar denominador, unidade, regra de inclusão/exclusão, deduplicação, ponderação e versão do método como dependências explícitas.  
**Critério de fechamento:** exemplos de alteração de denominador sem alteração dos valores elementares e seus efeitos em resultados agregados.

### A152-24 — Falta de política para dependência revogada, apagada ou legalmente inacessível

**Alvo:** imutabilidade, evidências e dependências externas.  
**Contraexemplo:** uma fonte precisa ser removida por obrigação legal, privacidade, segurança ou pedido legítimo; o resultado histórico permanece, mas a entrada original não pode mais ser mantida.  
**Falha potencial:** preservar integralmente tudo não é sempre possível nem apropriado; o contrato não trata a tensão entre reprodutibilidade, minimização e retenção legítima.  
**Impacto:** ou se retém indevidamente dado que deveria ser eliminado, ou se afirma reprodutibilidade impossível sem preservar prova suficiente do evento de remoção.  
**Regra corretiva candidata:** definir política de retenção e eliminação compatível com requisitos aplicáveis, minimização, evidência residual permitida, tombstones e qualificação da reprodutibilidade após remoção. A decisão jurídica concreta não é resolvida por este caderno.  
**Critério de fechamento:** estados para dependência retida, minimizada, eliminada, inacessível e preservada apenas por prova derivada autorizada.

### A152-25 — Reavaliação retroativa sem preservação da conclusão anterior

**Alvo:** estado REAVALIADO e imutabilidade da seção 7.3.  
**Contraexemplo:** uma nova avaliação substitui a anterior no painel e apaga a conclusão que foi efetivamente usada em uma decisão passada.  
**Falha potencial:** o contrato exige preservar artefatos semânticos, mas não determina que versões anteriores do resultado e suas apresentações permaneçam recuperáveis.  
**Impacto:** perda de auditabilidade histórica e incapacidade de reconstruir decisões tomadas com informação disponível na época.  
**Regra corretiva candidata:** resultados reavaliados devem gerar nova versão ligada à anterior; manter relação entre conclusão original, retificação, motivo, dependências alteradas e momento em que cada versão foi apresentada.  
**Critério de fechamento:** histórico que permita responder “o que foi concluído, com quais dados e qualificação, em cada momento?”.

### A152-26 — Regras de impacto sem limiar de incerteza e sem abstenção explícita

**Alvo:** classes de impacto da seção 8.3.  
**Contraexemplo:** uma mudança tem efeito possivelmente relevante, mas a regra não consegue provar se o resultado foi afetado. O sistema escolhe manter ou invalidar sem indicar incerteza.  
**Falha potencial:** as classes descrevem tipos de impacto, mas não definem o que fazer quando a evidência de impacto é incompleta ou contraditória.  
**Impacto:** decisão binária injustificada, falsa certeza ou excesso de invalidação.  
**Regra corretiva candidata:** introduzir abstenção/impacto indeterminado, com justificativa, escopo da incerteza e próxima evidência necessária; separar “não detectado” de “demonstrado inexistente”.  
**Critério de fechamento:** tabela de decisão para impacto confirmado, refutado, possível, desconhecido e não avaliado.

### A152-27 — Ausência de contrato para falha ou comprometimento do próprio registro de proveniência

**Alvo:** manifesto, hash, proveniência e estado de dependência.  
**Contraexemplo:** o registro que contém os hashes, versões e dependências é corrompido, adulterado ou produzido pelo mesmo componente que deveria ser verificado, sem fonte independente.  
**Falha potencial:** a cadeia de proveniência pode ser circular: o manifesto atesta a si mesmo sem mecanismo independente de verificação.  
**Impacto:** incapacidade de confiar no inventário usado para decidir atualidade e invalidação.  
**Regra corretiva candidata:** registrar a origem do manifesto, mecanismo de geração, controles de integridade, possibilidade de verificação independente e limitações de confiança; não aceitar autocertificação como prova suficiente.  
**Critério de fechamento:** distinguir proveniência autodeclarada, verificada por controle independente e não verificável.

### A152-28 — Corrida entre atualização, cálculo e invalidação

**Alvo:** seções 7 e 8.  
**Contraexemplo:** um cálculo começa com versão A; durante a execução, a dependência muda para B. O cálculo termina e publica resultado sem perceber que sua entrada foi alterada durante a execução.  
**Falha potencial:** o contrato menciona snapshot e execução, mas não define validação de leitura, ponto de corte, concorrência ou publicação condicional.  
**Impacto:** resultado produzido sobre mistura de versões ou publicado como atual após já estar obsoleto.  
**Regra corretiva candidata:** definir semântica de snapshot fixo, leitura versionada, verificação antes da publicação e política para alteração concorrente; se não houver garantia, publicar como estado temporalmente incerto ou potencialmente obsoleto.  
**Critério de fechamento:** cenários de alteração antes, durante e depois do cálculo, com regra inequívoca de publicação.

### A152-29 — Invalidação não monotônica e revalidação indevida

**Alvo:** estados da seção 8.2.  
**Contraexemplo:** uma dependência muda e o resultado é invalidado; depois a dependência volta ao conteúdo anterior. O sistema remove a invalidação automaticamente, embora outras entradas, decisões ou condições possam ter mudado no intervalo.  
**Falha potencial:** não há regra sobre reversão, restauração de versão e prova de equivalência do contexto completo.  
**Impacto:** revalidação indevida baseada apenas na reversão de um componente.  
**Regra corretiva candidata:** não revalidar automaticamente por rollback de uma dependência isolada; exigir correspondência do conjunto completo de dependências, snapshot, regra de impacto e finalidade, ou produzir nova avaliação.  
**Critério de fechamento:** distinguir restauração de conteúdo, restauração de contexto e nova avaliação.

### A152-30 — Falta de distinção entre erro de origem e erro de transformação

**Alvo:** seções 7.2, 7.3 e 8.3.  
**Contraexemplo:** o dado de origem está correto, mas a transformação aplicou unidade ou regra errada; ou a transformação está correta, mas a fonte publicou dado incorreto.  
**Falha potencial:** a invalidação pode marcar o resultado sem preservar a camada em que o erro surgiu.  
**Impacto:** correções incompletas, retrabalho e atribuição incorreta de causa.  
**Regra corretiva candidata:** registrar camadas de origem, captura, normalização, transformação, agregação e apresentação, com eventos de correção ligados à camada pertinente.  
**Critério de fechamento:** exemplos em que a mesma saída incorreta decorre de causas diferentes e exige alcance de invalidação diferente.

### A152-31 — Portões G1–G9 sem independência e evidência mínima de passagem

**Alvo:** seção 12.  
**Contraexemplo:** o mesmo autor da proposta define os critérios, declara que foram atendidos e usa a própria declaração como evidência de passagem. Ou um portão é marcado como concluído sem referência a artefatos e contraexemplos examinados.  
**Falha potencial:** os portões podem se tornar checklist declaratório, sem trilha de evidência, revisor, escopo e condição de reabertura.  
**Impacto:** progresso documental aparente sem demonstração suficiente; autocertificação.  
**Regra corretiva candidata:** cada portão deve ter estado, critérios aplicáveis, evidências citadas, contraexemplos pendentes, responsável pela declaração, limites e condição de reabertura. Revisão independente pode ser recomendada conforme risco, mas não é imposta aqui como decisão do autor.  
**Critério de fechamento:** ficha verificável para cada portão, sem inferir aprovação a partir da mera existência da seção.

### A152-32 — Critério de fechamento documental circular ou impossível de refutar

**Alvo:** critérios de fechamento dos achados e G9.  
**Contraexemplo:** um achado é considerado fechado porque foi incorporada uma regra que afirma que o risco está controlado; não há cenário que possa demonstrar falha da regra.  
**Falha potencial:** fechamento pode ser baseado na intenção ou na repetição da proposta, e não em condição observável de suficiência documental.  
**Impacto:** riscos são renomeados como resolvidos sem que a vulnerabilidade seja enfrentada.  
**Regra corretiva candidata:** critérios de fechamento devem ser falsificáveis no plano documental: exigir contraexemplo respondido, caso-limite, limite residual e condição explícita de reabertura. Fechamento documental não equivale a fechamento operacional.  
**Critério de fechamento:** cada critério deve indicar que tipo de evidência o reprovaria.

### A152-33 — Mistura de validade, atualidade, adequação e autorização de uso

**Alvo:** estados das seções 8 e 9.  
**Contraexemplo:** um resultado é historicamente válido e atual para pesquisa, mas não está autorizado para decisão operacional; outro está autorizado para uma finalidade limitada, mas tem cobertura insuficiente para generalização.  
**Falha potencial:** “validade” e “uso” podem ser interpretados como uma propriedade única.  
**Impacto:** conclusão correta em um contexto é extrapolada para outro.  
**Regra corretiva candidata:** separar validade referencial, atualidade, adequação à finalidade, suficiência de evidência e autorização de uso. Não presumir que uma dimensão implique as demais.  
**Critério de fechamento:** exemplos cruzados e regras de apresentação/consumo por finalidade.

### A152-34 — Ausência de política para divergência entre relógios e ordem de eventos de invalidação

**Alvo:** `created_at`, execução e propagação.  
**Contraexemplo:** duas alterações são registradas em sistemas com relógios divergentes; a ordenação por timestamp coloca a correção antes da alteração que a causou, ou não consegue estabelecer ordem.  
**Falha potencial:** timestamp isolado pode não representar ordem causal.  
**Impacto:** cadeia de invalidação e reconstrução histórica ficam ambíguas.  
**Regra corretiva candidata:** distinguir tempo de parede, sequência local, ordem causal e ordem desconhecida; registrar origem e incerteza do relógio.  
**Critério de fechamento:** cenários de relógios divergentes, eventos simultâneos e ordem parcial.

### A152-35 — Falta de tratamento para dependência nova descoberta depois da publicação

**Alvo:** seções 7.4, 8.4 e 13.  
**Contraexemplo:** após meses, descobre-se que um resultado utilizou uma tabela auxiliar que nunca foi registrada. O contrato não determina como incorporar a dependência retroativamente nem identificar todo resultado afetado.  
**Falha potencial:** inventário inicialmente incompleto pode não ter mecanismo formal de correção retrospectiva.  
**Impacto:** resultados potencialmente afetados permanecem sem qualificação.  
**Regra corretiva candidata:** evento de descoberta de dependência deve gerar revisão do manifesto, classificação de incerteza e busca retrospectiva no universo de resultados; não presumir que todos os resultados afetados foram localizados.  
**Critério de fechamento:** procedimento para dependência descoberta, universo pesquisado, lacunas e estado dos resultados não localizados.

## 5. Interações críticas entre achados

Os riscos não são independentes. As seguintes combinações merecem atenção especial:

| Interação | Combinação | Contraexemplo composto | Risco emergente |
|---|---|---|---|
| I152-01 | A152-01 + A152-18 + A152-35 | Dependência oculta é descoberta após uma regra de impacto ter classificado resultados como não afetados | A própria política pode deixar de revisar falsos negativos históricos |
| I152-02 | A152-02 + A152-03 + A152-28 | Ciclo de dependências durante atualização concorrente e propagação interrompida | Não há ordem estável nem fronteira clara de conclusão |
| I152-03 | A152-04 + A152-05 + A152-26 | Dependência granular é desconhecida e impacto semântico não pode ser medido | O sistema oscila entre cascata excessiva e manutenção indevida |
| I152-04 | A152-08 + A152-16 + A152-34 | Snapshot composto recebe correção retroativa com relógios divergentes | Não é possível reconstruir com segurança o estado conhecido em certo momento |
| I152-05 | A152-09 + A152-14 + A152-24 | Fonte externa desaparece e dado original foi transformado com perda | Reavaliação exata torna-se impossível; retenção também pode ser limitada |
| I152-06 | A152-10 + A152-11 + A152-12 | Cache antigo alimenta exportação que ignora qualificadores | Resultado obsoleto sobrevive fora do repositório e parece atual |
| I152-07 | A152-13 + A152-15 + A152-33 | Resultado histórico confirmado, cobertura desconhecida e uso atual não autorizado | Interface reduz estados multidimensionais a selo enganoso |
| I152-08 | A152-17 + A152-27 + A152-31 | Manifesto autocertificado por mecanismo cuja integridade é apenas autodeclarada | Portões parecem aprovados sem prova independente suficiente |
| I152-09 | A152-21 + A152-22 + A152-30 | Decisão normativa muda enquanto fontes divergem e transformação contém erro | Não se sabe qual camada e qual decisão justificam o resultado antigo |
| I152-10 | A152-25 + A152-29 + A152-32 | Reavaliação substitui histórico e rollback é tratado como restauração automática | O sistema perde a trilha do que foi conhecido e usa fechamento circular |

## 6. Matriz de rastreabilidade dos portões G1–G9

A matriz não declara portões reprovados em implementação; indica lacunas documentais observadas nesta revisão.

| Portão do Caderno 151 | Achados que o tensionam | Questão adversarial central | Requisito documental adicional candidato |
|---|---|---|---|
| G1 — Vocabulário e identidade | A152-01, 05, 17, 19, 21, 27, 30, 35 | A identidade e a proveniência incluem dependências implícitas, decisões e camadas de transformação? | Vocabulário para dependência observável/não observável, proveniência e decisão versionada |
| G2 — Semântica relacional | A152-04, 05, 07, 23, 30 | Mudança local ou indireta altera a semântica e o denominador? | Escopo e granularidade da dependência semântica |
| G3 — Versionamento | A152-06, 07, 16, 21, 22, 25, 29, 34 | Versão, conteúdo, contexto e tempo são distintos e recuperáveis? | Contrato de versões, compatibilidade contextual e temporalidade |
| G4 — Condições e modalidades | A152-05, 07, 13, 21, 22, 26, 33 | A alteração de condição ou decisão normativa alcança resultados pertinentes? | Regras de impacto condicionado e abstenção |
| G5 — Tempo e ciclos | A152-02, 08, 16, 28, 34 | Ciclos, snapshots e eventos concorrentes têm ordem e consistência qualificadas? | Política de ciclo, corte temporal e ordem causal |
| G6 — Escopo e execução | A152-03, 08, 09, 10, 11, 14, 20, 24, 28, 35 | O universo propagado e as entradas recuperáveis estão delimitados? | Fronteira de propagação, estado parcial e reprodutibilidade |
| G7 — Integração | A152-01 a A152-30, A152-33 a A152-35 | O contrato cobre seus próprios mecanismos, cópias e consumidores? | Proveniência da invalidação e revisão retroativa |
| G8 — Decisão do autor | A152-21, A152-22, A152-24, A152-33 | Decisões, conflitos e limites de uso estão explícitos sem delegação indevida? | Registro de decisão, conflito e autorização por finalidade |
| G9 — Prontidão documental | A152-31, A152-32, além dos demais | Os critérios podem reprovar a própria proposta e ser reabertos? | Ficha de evidência e critério de refutação por portão |

## 7. Matriz de alcance da política de invalidação

Uma política robusta não deve produzir apenas um rótulo. Deve declarar o que foi analisado e o que ficou fora do alcance.

| Situação | Estado candidato | Conduta documental mínima |
|---|---|---|
| Dependência alterada e impacto demonstrado | INVALIDADO ou PENDENTE DE REAVALIAÇÃO, conforme finalidade | Identificar regra, evidência e descendentes alcançados |
| Dependência alterada, impacto refutado dentro de escopo demonstrado | VÁLIDO NA VERSÃO REFERENCIADA, com decisão de não impacto registrada | Declarar universo, método e limites da refutação |
| Dependência alterada, impacto desconhecido | NÃO DETERMINADO ou POTENCIALMENTE OBSOLETO | Abster-se de afirmar atualidade |
| Propagação iniciada, mas parcial | Estado de propagação parcial associado ao estado de dependência | Não declarar conclusão global |
| Dependência externa indisponível | NÃO DETERMINADO para reprodutibilidade, conforme finalidade | Distinguir resultado histórico preservado de reexecução possível |
| Reavaliação impossível por perda de entrada | IMPOSSIBILIDADE DE REAVALIAÇÃO EXATA, como qualificador candidato | Preservar resultado anterior e explicitar a perda |
| Resultado antigo correto para seu snapshot | VÁLIDO NA VERSÃO REFERENCIADA, não necessariamente atual | Exibir corte temporal e finalidade |
| Mecanismo de invalidação corrigido | PENDENTE DE REVISÃO RETROSPECTIVA | Identificar decisões produzidas pela regra antiga |
| Cópias externas não rastreáveis | PROPAGAÇÃO NÃO CONFIRMADA FORA DO UNIVERSO CONTROLADO | Não declarar retificação universal |
| Rollback de uma dependência | Não revalidar automaticamente | Comparar contexto completo e, se necessário, reavaliar |

Os rótulos adicionais desta tabela são candidatos conceituais, não estados aprovados pelo autor. A tabela também não substitui a decisão normativa sobre a taxonomia final de estados.

## 8. Falhas estruturais do próprio Caderno 151

Além dos 35 achados, há quatro limitações de arquitetura documental que atravessam o contrato:

1. **O manifesto é descrito como mínimo, mas não define o que torna um campo obrigatório.** “Conforme aplicabilidade” pode permitir omissões sem justificativa. É necessário distinguir obrigatório, condicional, não aplicável e desconhecido, com justificativa e autoridade para cada escolha.
2. **O grafo não tem contrato de completude.** O documento admite dependências omitidas, mas não define como estimar ou limitar a completude do inventário.
3. **A invalidação não tem ciclo de vida operacional documental suficientemente detalhado.** Há estados de resultado, mas faltam estados da própria propagação: descoberta, planejada, em curso, parcial, bloqueada, falha, reconciliada e concluída dentro de um universo declarado.
4. **Os portões não têm fichas de evidência obrigatórias.** Os nomes G1–G9 são úteis, mas ainda podem ser interpretados como checklist de autodeclaração.

Essas limitações não são prova de defeito em implementação; são lacunas da proposta textual recuperada.

## 9. Propostas de aperfeiçoamento para uma revisão posterior

Sem decidir pelo autor, recomenda-se que uma próxima versão documental avalie:

- um manifesto com cardinalidade, obrigatoriedade condicional e justificativa para campos ausentes;
- um contrato de completude e observabilidade do grafo;
- uma política de ciclos e propagação parcial;
- separação entre dependência lógica, dependência semântica, dependência de execução e dependência de distribuição;
- granularidade configurável e justificada para impacto;
- estados independentes para atualidade, validade histórica, adequação, reprodutibilidade e autorização de uso;
- proveniência da própria decisão de invalidar;
- temporalidade de evento, publicação, captura e conhecimento;
- ciclo de vida de exportações, caches e consumidores externos;
- preservação histórica com limitações de retenção e privacidade;
- critérios de abstenção e impossibilidade de reavaliação;
- fichas verificáveis para G1–G9.

A revisão seguinte não deve simplesmente incorporar todas essas sugestões. Deve submetê-las a novos contraexemplos, identificar conflitos e deixar decisões normativas em aberto.

## 10. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor, entre outras:
- quais classes de dependência são obrigatórias;
- qual grau de conservadorismo deve ser adotado diante de incerteza;
- quando uma invalidação pode ser automática ou exige adjudicação;
- quais cópias e sistemas externos integram o universo de responsabilidade;
- quais requisitos de retenção, privacidade e eliminação serão adotados;
- quais estados finais serão oficiais;
- quais critérios autorizam uso de resultados em cada finalidade;
- se e quando revisão independente será exigida;
- quais portões podem ser considerados suficientes para avançar de nível.

O GPT-6 apresenta críticas e alternativas; não transforma essas alternativas em decisões atribuídas ao autor.

## 11. Estado dos achados

Foram formulados **35 achados adversariais novos (A152-01 a A152-35)**, **10 interações críticas (I152-01 a I152-10)** e uma matriz de tensão para os nove portões G1–G9.

Nenhum achado é declarado fechado neste caderno. A existência de regra corretiva candidata não demonstra sua suficiência. A matriz de rastreabilidade demonstra apenas que os temas foram relacionados documentalmente.

## 12. Estado técnico e limites de validação

- Caderno 151 recuperado diretamente do GitHub e usado como base.
- Caderno 151 revisado no escopo documental descrito.
- 35 achados adversariais formulados.
- 10 interações críticas registradas.
- Portões G1–G9 reexaminados documentalmente.
- Matriz de alcance da invalidação proposta.
- Nenhum fixture criado.
- Nenhum código implementado, alterado ou inspecionado.
- Nenhum teste, simulação, benchmark ou experimento executado.
- Nenhum resultado operacional observado, reproduzido ou validado.
- Nenhuma auditoria independente externa.
- Não há evidência para declarar prontidão operacional ou avanço para N3.
- P143-01 permanece **N2 — candidata documental em revisão**.

## 13. Preservação do histórico cumulativo

Este caderno é um novo registro documental. Não altera, substitui, renumera ou apaga:
- Fórmulas 001–122;
- Cadernos Técnicos Experimentais 001–151;
- registros históricos anteriores do projeto.

O Caderno 152 não reescreve o Caderno 151. As críticas ficam registradas em documento separado, preservando a rastreabilidade entre proposta e revisão.

## 14. Próxima etapa documental

**Caderno Técnico Experimental 153 — Matriz de resolução adversarial e contrato de propagação/invalidação verificável.**

A etapa seguinte deverá transformar os achados A152-01 a A152-35 em requisitos candidatos rastreáveis, sem declarar resolução por simples incorporação textual. Deve priorizar:
1. contrato de completude do grafo e dependências desconhecidas;
2. ciclos e propagação parcial;
3. fronteiras do universo de invalidação;
4. distinção entre validade histórica, atualidade e uso;
5. proveniência da decisão de impacto;
6. impossibilidade de reavaliação;
7. retificação de caches, exportações e consumidores;
8. critérios de fechamento que possam reprovar a própria proposta.

Não criar fixtures nem executar testes sem autorização expressa do autor.

**Princípio final:** a política de invalidação também precisa ser invalidável, revisável e rastreável. Nenhum mecanismo deve receber confiança apenas por ser o mecanismo que declara a confiança dos demais.
