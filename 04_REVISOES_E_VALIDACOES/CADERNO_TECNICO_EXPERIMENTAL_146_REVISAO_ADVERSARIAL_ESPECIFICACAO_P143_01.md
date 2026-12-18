# Caderno Técnico Experimental 146 — Revisão adversarial da especificação operacional P143-01

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão documental adversarial; não é fixture, implementação, teste executado ou aprovação  
**Documento revisado:** Caderno Técnico Experimental 145  
**Protocolo focal:** P143-01 — Dependência comum e autocertificação  
**Blob SHA do Caderno 145 recuperado:** `ccf3b2f4269c4b477239daee8a3d7cd75e59f76b`

## 1. Objetivo e regra de revisão

Esta revisão tenta encontrar interpretações divergentes, lacunas de contrato, falsos positivos de conformidade e caminhos pelos quais um mecanismo poderia parecer correto sem demonstrar a propriedade alegada.

A revisão é adversarial no plano documental. Foram examinadas as definições, contratos, estados, métricas, critérios de refutação, controles e portões de prontidão do Caderno 145. Não houve execução de código, criação de fixture, simulação ou observação de sistema.

**Regra:** uma lacuna não será considerada resolvida apenas porque pode ser preenchida pela intenção presumida do autor. A regra precisa estar escrita, ser verificável e não depender de interpretação improvisada após conhecer o resultado.

## 2. Preservação e autoridade

Este caderno é aditivo. Preservar integralmente as Fórmulas 001–122 e os Cadernos 001–145, sem apagar, substituir, renumerar ou reescrever registros anteriores.

Adriano Gomes da Silva mantém autoridade exclusiva para aceitar, rejeitar, alterar ou aprovar a especificação e autorizar fixture, implementação ou execução. GPT-6 presta apoio de pesquisa, formalização e crítica.

A continuidade do trabalho não constitui autorização tácita para executar testes, alterar código ou afetar sistemas reais.

## 3. Método e escala documental

Cada achado contém: condição adversarial, risco, consequência para a validade e correção documental proposta.

Classificações:
- **CRÍTICO:** pode inverter a conclusão principal ou invalidar a referência.
- **ALTO:** pode alterar contagens, escopo, classificação ou reprodutibilidade.
- **MODERADO:** reduz clareza ou auditabilidade, sem necessariamente inverter sozinho a conclusão.
- **ABERTO:** exige decisão normativa ou informação que não pode ser presumida.

A severidade é uma avaliação documental, não uma medição empírica de risco em sistema implantado.

## 4. Achados adversariais

### A146-01 — Identidade de nó não é suficientemente global
**Severidade:** ALTO.  
**Ataque:** dois nós de universos, organizações ou versões diferentes usam o mesmo `node_id`; uma reconciliação por identificador simples os funde.  
**Risco:** dependências inexistentes podem ser criadas ou dependências reais ocultadas.  
**Correção:** definir identidade composta por `universe_id + universe_version + node_id`, com namespace explícito; proibir comparação entre universos sem mapeamento versionado e justificado.  
**Critério de fechamento:** colisão entre identificadores locais não pode produzir correspondência automática.

### A146-02 — Identidade mutável e renomeação
**Severidade:** ALTO.  
**Ataque:** um nó muda de nome, endereço ou proprietário e o mecanismo o trata como novo; ou dois nós distintos são unidos por semelhança nominal.  
**Risco:** quebra de linhagem, duplicação e falsa continuidade.  
**Correção:** separar identificador imutável de atributos mutáveis; registrar eventos de renomeação, fusão, divisão e substituição como relações explícitas, com validade temporal e evidência.  
**Critério de fechamento:** nome ou atributo descritivo nunca será chave de identidade por si só.

### A146-03 — Direção da aresta pode ser interpretada ao contrário
**Severidade:** ALTO.  
**Ataque:** um produtor registra “A depende de B”, enquanto outro interpreta a aresta como “B depende de A”.  
**Risco:** caminhos de dependência e causas comuns são invertidos.  
**Correção:** fixar uma convenção única: `source_node_id` é o consumidor/dependente e `target_node_id` é o provedor/dependência; incluir exemplos normativos e rejeitar registros cuja semântica não possa ser determinada.  
**Critério de fechamento:** dois avaliadores aplicam a convenção e obtêm a mesma orientação.

### A146-04 — Ciclos podem gerar dependência comum artificial ou não terminante
**Severidade:** ALTO.  
**Ataque:** A depende de B, B depende de C e C depende de A; uma busca recursiva não possui regra de visita ou encerra prematuramente.  
**Risco:** loops, contagem repetida ou conclusões inconsistentes sobre ancestralidade comum.  
**Correção:** declarar que o grafo admite ciclos; definir identificação de componentes fortemente conexos, visita por identidade de aresta/nó e regra de terminação. A existência de ciclo deve ser reportada, não apagada por condensação.  
**Critério de fechamento:** a semântica de ciclo e a regra de término são determinísticas.

### A146-05 — Dependência transitiva não tem semântica suficientemente delimitada
**Severidade:** ALTO.  
**Ataque:** A depende de B e B depende de X; o sistema infere que A depende de X sem distinguir dependência operacional, indireta, potencial ou meramente contextual.  
**Risco:** superestimação de caminhos ou omissão de dependência indireta relevante.  
**Correção:** distinguir aresta direta de caminho transitivo; especificar quais tipos de relação são transitivos, sob quais condições e com qual evidência. Não inferir transitividade para todos os tipos.  
**Critério de fechamento:** cada conclusão transitiva contém o caminho, as arestas constituintes e a regra que autoriza a inferência.

### A146-06 — Relações condicionais são reduzidas a presença/ausência
**Severidade:** ALTO.  
**Ataque:** A depende de X apenas durante contingência, região, horário, versão ou modo operacional; o escopo é descartado na normalização.  
**Risco:** falso positivo ou falso negativo quando condições não coincidem.  
**Correção:** tornar condições parte da identidade semântica da relação; definir predicados, intervalo de validade, contexto e estado de avaliação da condição. Condição não avaliada deve preservar DESCONHECIDO.  
**Critério de fechamento:** relações com condições incompatíveis não são fundidas nem comparadas como equivalentes.

### A146-07 — Tempo de validade e tempo de conhecimento são confundidos
**Severidade:** ALTO.  
**Ataque:** uma dependência existiu no passado, foi removida, mas a evidência foi registrada posteriormente; ou um registro antigo é interpretado como estado atual.  
**Risco:** reconstrução histórica errada e conclusões temporais falsas.  
**Correção:** separar tempo de validade no mundo modelado de tempo de registro/observação; especificar fuso, precisão, relógio, intervalos abertos/fechados e tratamento de relógios divergentes.  
**Critério de fechamento:** consulta “válido em t” é distinta de “conhecido pelo avaliador em t”.

### A146-08 — Duplicatas semânticas escapam da deduplicação
**Severidade:** ALTO.  
**Ataque:** a mesma relação aparece com IDs diferentes, descrições distintas ou evidências múltiplas; deduplicar apenas por `edge_id` preserva duplicatas, enquanto deduplicar agressivamente funde relações distintas.  
**Risco:** denominadores inflados ou informação legítima perdida.  
**Correção:** definir chave semântica composta, incluindo identidade dos nós, tipo, escopo e intervalo temporal; preservar cada evidência como proveniência separada. A equivalência deve ser explícita, não inferida por texto livre.  
**Critério de fechamento:** duplicata de registro e multiplicidade de evidência são representadas de forma diferente.

### A146-09 — Normalização pode apagar informação relevante
**Severidade:** MODERADO.  
**Ataque:** normalização de maiúsculas, aliases, unidades, URI ou nomes transforma valores distintos em um só.  
**Risco:** colisão ou perda de rastreabilidade.  
**Correção:** manter valor original, valor normalizado, regra/versão de normalização e decisão de equivalência; operações não reversíveis exigem registro da transformação.  
**Critério de fechamento:** é possível reconstruir o valor original e explicar cada equivalência.

### A146-10 — Universo fechado é confundido com universo completo do mundo
**Severidade:** CRÍTICO.  
**Ataque:** o mecanismo inventaria corretamente todos os nós de um manifesto finito e conclui que não há outras dependências fora dele.  
**Risco:** falsa alegação de completude global.  
**Correção:** restringir toda completude ao universo, versão, escopo, critérios de inclusão e janela temporal do manifesto. Exigir rótulo explícito “completude relativa ao universo declarado”; proibir extrapolação para o mundo real.  
**Critério de fechamento:** nenhuma saída ou métrica pode remover a qualificação de universo fechado.

### A146-11 — Referência contaminada por vazamento do mecanismo avaliado
**Severidade:** CRÍTICO.  
**Ataque:** o autor do oráculo consulta a saída do mecanismo e a usa para montar ou corrigir a referência, sem registrar essa influência.  
**Risco:** concordância circular e desempenho artificialmente elevado.  
**Correção:** congelar referência antes de revelar saídas; registrar acesso, autoria, linhagem, versões e alterações; separar adjudicação exploratória da referência confirmatória. Se houver vazamento, marcar o caso como contaminado e não confirmatório.  
**Critério de fechamento:** a cronologia e a proveniência demonstram que a referência confirmatória não foi ajustada para concordar com o mecanismo.

### A146-12 — Independência organizacional não prova independência informacional
**Severidade:** CRÍTICO.  
**Ataque:** avaliador e mecanismo têm equipes diferentes, mas compartilham base de dados, biblioteca, fornecedor, modelo, credencial, infraestrutura ou premissa.  
**Risco:** causa comum permanece invisível apesar da separação formal.  
**Correção:** mapa de dependências deve cobrir pessoas, dados, ferramentas, código, infraestrutura, fornecedores, premissas e processos; classificar cada vínculo como examinado, não examinado ou desconhecido.  
**Critério de fechamento:** independência é qualificada por propriedade e dependências verificadas, nunca inferida apenas por separação institucional.

### A146-13 — Oráculo único e falha correlacionada
**Severidade:** CRÍTICO.  
**Ataque:** dois revisores consultam a mesma fonte defeituosa e são contados como duas confirmações independentes.  
**Risco:** multiplicidade aparente mascara uma única origem de erro.  
**Correção:** contar linhagens de evidência, não número de revisores; identificar ancestrais comuns e dependências compartilhadas; declarar quando não há diversidade real de referência.  
**Critério de fechamento:** o número de fontes independentes não é igual ao número de pessoas ou relatórios.

### A146-14 — Autocertificação indireta não é capturada
**Severidade:** CRÍTICO.  
**Ataque:** o mecanismo não usa literalmente sua própria saída, mas usa um relatório, cache, log ou modelo derivado dela para se validar.  
**Risco:** circularidade disfarçada por uma etapa intermediária.  
**Correção:** rastrear linhagem de dados e transformações até as fontes-raiz; qualquer caminho que retorne à saída avaliada deve ser identificado como dependência circular, salvo justificativa independente verificável.  
**Critério de fechamento:** a análise considera proveniência transitiva, não apenas igualdade literal de arquivos.

### A146-15 — Oráculo pode passar controles artificiais e falhar no caso real
**Severidade:** ALTO.  
**Ataque:** controles positivos e negativos simples passam, mas não exercitam versões, ciclos, condicionais, duplicatas, temporalidade ou caminhos indiretos.  
**Risco:** controles insuficientes são confundidos com validade geral do oráculo.  
**Correção:** vincular controles à taxonomia de riscos do protocolo; exigir cobertura explícita de classes relevantes e justificar exclusões. Passar controles significa apenas que aqueles controles passaram.  
**Critério de fechamento:** relatório mostra cobertura por classe e limita o alcance da conclusão.

### A146-16 — Denominadores podem mudar após exclusões
**Severidade:** CRÍTICO.  
**Ataque:** casos difíceis são excluídos depois de observar discordância; o denominador passa a refletir apenas casos favoráveis.  
**Risco:** métricas enviesadas e incomparáveis.  
**Correção:** congelar previamente denominadores, elegibilidade e exclusões; publicar contagens brutas de incluídos, excluídos, desconhecidos, não avaliados e inválidos, com motivos individualizados. Alteração exige nova versão e análise exploratória identificada.  
**Critério de fechamento:** qualquer mudança de denominador é rastreável e não substitui silenciosamente o plano prévio.

### A146-17 — Micro e macroagregação produzem conclusões diferentes
**Severidade:** ALTO.  
**Ataque:** uma fonte comum com milhares de arestas domina a média; ou cada componente recebe peso igual apesar de tamanhos muito diferentes.  
**Risco:** a métrica agregada esconde falhas localizadas ou cria impressão desproporcional.  
**Correção:** definir unidade de agregação, ponderação e métricas por relação, por componente e por cenário; não escolher a agregação após ver resultados. Apresentar contagens e distribuição, não apenas média.  
**Critério de fechamento:** a conclusão não depende de uma agregação não declarada.

### A146-18 — Denominador zero e métricas parcialmente definidas
**Severidade:** ALTO.  
**Ataque:** precisão ou recall não é definido; F1 é calculado substituindo divisão por zero por zero ou por valor padrão.  
**Risco:** número fabricado e falsa comparação.  
**Correção:** manter métrica como NÃO DEFINIDA; não calcular F1 se entradas necessárias não forem definidas; declarar condições matemáticas e escopo.  
**Critério de fechamento:** nenhuma convenção implícita converte ausência de denominador em resultado numérico.

### A146-19 — Estados múltiplos e conflitos de classificação
**Severidade:** ALTO.  
**Ataque:** uma mesma relação recebe CONFIRMADA por uma fonte e REFUTADA por outra; o sistema escolhe a última escrita ou a fonte de maior conveniência.  
**Risco:** perda da divergência e conclusão arbitrária.  
**Correção:** preservar observações por fonte, versão e tempo; estado consolidado deve ser derivado por regra de adjudicação previamente definida. Sem regra ou evidência suficiente, manter INCONCLUSIVO/DESCONHECIDO.  
**Critério de fechamento:** a consolidação nunca apaga as classificações originais.

### A146-20 — Mudança pós-resultado na regra de correspondência
**Severidade:** CRÍTICO.  
**Ataque:** depois de ver o resultado, o avaliador altera equivalência de nós, tipos ou escopos para transformar erro em acerto.  
**Risco:** análise confirmatória perde validade.  
**Correção:** congelar regras antes da execução; alterações geram nova versão, justificativa, diff e classificação como análise exploratória, sem sobrescrever a avaliação original.  
**Critério de fechamento:** é possível reconstruir a regra vigente no momento da avaliação.

### A146-21 — A obrigação do mecanismo não está separada da capacidade do avaliador
**Severidade:** ALTO.  
**Ataque:** o avaliador exige que o mecanismo descubra uma relação que a interface nunca prometeu detectar, ou deixa de cobrar uma declaração de completude que o mecanismo efetivamente emitiu.  
**Risco:** critério de refutação injusto ou permissivo.  
**Correção:** definir matriz de responsabilidade por saída: obrigação contratual, capacidade declarada, campo disponível e critério avaliável. Omissão só é falso negativo quando a obrigação estava previamente estabelecida.  
**Critério de fechamento:** cada critério de refutação aponta para obrigação explícita e anterior ao resultado.

### A146-22 — Ausência de saída é confundida com ausência de dependência
**Severidade:** CRÍTICO.  
**Ataque:** timeout, falha de coleta, campo ausente ou resposta vazia é interpretada como “nenhuma dependência”.  
**Risco:** falso negativo e falsa independência.  
**Correção:** separar falha de observação, silêncio, não avaliado, desconhecido e declaração negativa explícita; ausência de dado nunca equivale a REFUTADA.  
**Critério de fechamento:** falha de coleta não pode produzir verdadeiro negativo nem declaração de independência.

### A146-23 — Concorrência e estado inconsistente entre snapshots
**Severidade:** ALTO.  
**Ataque:** nós e arestas são coletados em momentos diferentes durante uma mudança; o grafo combinado nunca existiu em um único estado.  
**Risco:** dependência fantasma ou caminho omitido.  
**Correção:** definir snapshot consistente, janela de coleta, identificador de transação ou estratégia de consistência; quando impossível, registrar intervalo e classificar relações afetadas como inconclusivas.  
**Critério de fechamento:** toda comparação tem uma semântica temporal coerente ou explicita sua inconsistência.

### A146-24 — Fronteira do sistema e dependências externas não delimitadas
**Severidade:** ALTO.  
**Ataque:** dependência em serviço externo, operador, contrato, cadeia de fornecimento ou infraestrutura fica fora do grafo por conveniência.  
**Risco:** falsa independência entre componentes que compartilham um terceiro externo.  
**Correção:** declarar fronteira e critérios de inclusão; permitir nós externos e nós abstratos; registrar dependências fora da fronteira como externas/desconhecidas, não como inexistentes.  
**Critério de fechamento:** fronteira do grafo não é confundida com fronteira causal do mundo.

### A146-25 — Evidência sem proveniência e sem força probatória definida
**Severidade:** ALTO.  
**Ataque:** uma referência textual sem autor, data, método ou ligação ao registro é aceita como evidência suficiente.  
**Risco:** não reprodutibilidade e adjudicação subjetiva.  
**Correção:** definir campos mínimos de proveniência, integridade, método de obtenção, escopo sustentado e limitações; diferenciar evidência primária, derivada e testemunhal sem criar hierarquia automática não justificada.  
**Critério de fechamento:** cada estado CONFIRMADA/REFUTADA pode ser rastreado até evidência e regra de suficiência explícitas.

### A146-26 — Hash prova integridade, não verdade
**Severidade:** MODERADO.  
**Ataque:** arquivo com hash válido é tratado como evidência correta ou independente.  
**Risco:** confusão entre integridade do artefato e validade semântica.  
**Correção:** explicitar que hash identifica conteúdo e ajuda a detectar alteração; não prova origem verdadeira, correção, completude ou independência.  
**Critério de fechamento:** relatório separa integridade criptográfica de validade epistemológica.

### A146-27 — Falta de regra para evidência revogada ou corrigida
**Severidade:** ALTO.  
**Ataque:** fonte é corrigida, revogada ou declarada inválida depois de alimentar o oráculo; a classificação antiga permanece ativa sem aviso.  
**Risco:** conclusões apoiadas em referência obsoleta.  
**Correção:** versionar evidências e estados de validade; preservar histórico e recalcular apenas em nova avaliação identificada. Nunca apagar a classificação anterior.  
**Critério de fechamento:** revogação ou correção é propagada com trilha e impacto explícitos.

### A146-28 — Adjudicação sem independência ou sem regra de desempate
**Severidade:** ALTO.  
**Ataque:** revisor que construiu a referência decide sozinho uma divergência que envolve sua própria fonte; ou o desempate é inventado depois.  
**Risco:** viés e circularidade na resolução de conflitos.  
**Correção:** estabelecer papéis, conflito de interesse, critérios prévios e registro de dissenso; quando não houver adjudicação independente suficiente, manter inconclusivo.  
**Critério de fechamento:** decisão controversa tem fundamento, autoria, dissenso e regra anterior registrados.

### A146-29 — Mudança de escopo durante a avaliação
**Severidade:** ALTO.  
**Ataque:** universo, janela temporal ou tipo de dependência muda sem nova versão, enquanto resultados anteriores são mantidos.  
**Risco:** mistura de populações incompatíveis.  
**Correção:** tratar mudança de escopo como nova versão de universo e plano; impedir comparação direta sem tabela de correspondência e justificativa.  
**Critério de fechamento:** cada resultado aponta para um único manifesto e escopo congelados.

### A146-30 — Critérios de parada podem favorecer resultado
**Severidade:** MODERADO.  
**Ataque:** execução é encerrada assim que surge resultado favorável, ou prolongada apenas quando o resultado é desfavorável.  
**Risco:** viés de parada e seleção.  
**Correção:** pré-definir critérios de parada, cobertura mínima e tratamento de interrupção; toda interrupção não prevista é reportada como desvio.  
**Critério de fechamento:** duração e parada não dependem de conveniência do resultado observado.

### A146-31 — Falsa completude por cobertura de classes sem cobertura de instâncias
**Severidade:** ALTO.  
**Ataque:** relatório diz que todos os tipos de dependência foram contemplados, mas cada tipo tem apenas um exemplo trivial.  
**Risco:** cobertura nominal é confundida com suficiência.  
**Correção:** separar cobertura de taxonomia, cobertura de instâncias, diversidade de condições e profundidade de caminhos; não estabelecer suficiência universal sem justificativa.  
**Critério de fechamento:** cobertura é reportada em dimensões separadas e limitada ao desenho avaliado.

### A146-32 — Reprodutibilidade confundida com repetição do mesmo erro
**Severidade:** MODERADO.  
**Ataque:** repetir o procedimento com os mesmos dados, ferramenta e fonte reproduz a saída, mas não testa robustez nem independência.  
**Risco:** repetibilidade técnica é apresentada como validação externa.  
**Correção:** separar repetição, reprodução independente, replicação com variação e validação externa; indicar qual foi realizada e qual não foi.  
**Critério de fechamento:** cada alegação usa o termo correspondente ao procedimento realmente realizado.

### A146-33 — Tipos de dependência não têm taxonomia fechada
**Severidade:** ALTO.  
**Ataque:** avaliadores classificam como dependência de dados, controle, execução ou evidência de formas diferentes; tipos novos são introduzidos durante a avaliação.  
**Risco:** comparação inconsistente e omissão de dependências relevantes.  
**Correção:** criar vocabulário versionado, definições, exemplos, relações entre tipos e política para tipo não classificado; tipo desconhecido não deve ser forçado para categoria existente.  
**Critério de fechamento:** toda relação tem tipo interpretável ou estado explicitamente não classificado.

### A146-34 — Dependência não equivale automaticamente a causa comum de erro
**Severidade:** ALTO.  
**Ataque:** dois mecanismos compartilham um recurso, mas a propriedade examinada não é afetada; ou compartilham uma premissa que causa falha correlacionada sem aresta operacional explícita.  
**Risco:** superafirmação causal ou omissão da causa comum.  
**Correção:** separar dependência estrutural, dependência funcional, dependência de evidência e hipótese de causa comum; não inferir causalidade apenas de conectividade.  
**Critério de fechamento:** alegações causais exigem evidência e desenho próprios, além do grafo.

### A146-35 — A saída “NÃO REFUTADO” pode ser lida como aprovação
**Severidade:** CRÍTICO.  
**Ataque:** leitor remove a qualificação “no cenário” e divulga o resultado como prova de segurança, independência ou completude geral.  
**Risco:** extrapolação indevida para produto, sistema ou mundo real.  
**Correção:** exigir que o rótulo completo seja “NÃO REFUTADO NO CENÁRIO ESPECIFICADO”; incluir limitações junto ao resultado em toda exportação; proibir selo global de aprovado.  
**Critério de fechamento:** nenhuma saída isolada comunica aprovação geral.

## 5. Síntese de severidade e prioridade

Os achados críticos são A146-10, A146-11, A146-12, A146-13, A146-14, A146-16, A146-20, A146-22 e A146-35. Eles atingem diretamente a validade da referência, a independência, a integridade dos denominadores, a semântica de ausência e o risco de extrapolação.

Os achados altos exigem correções antes de congelar contratos e plano. Os moderados também devem ser tratados ou explicitamente aceitos como limitações. A classificação é documental e não representa frequência ou probabilidade medida.

## 6. Correções transversais propostas para uma revisão do Caderno 145

Antes de qualquer proposta de N3, uma nova versão documental deverá incorporar, no mínimo:

1. Identidade de nó e aresta com namespace, versão e linhagem.
2. Semântica explícita de direção, ciclo, transitividade, condição e temporalidade.
3. Separação entre tempo de validade e tempo de observação.
4. Regra de deduplicação sem perda de proveniência.
5. Universo fechado qualificado, sem alegação de completude global.
6. Congelamento prévio da referência e rastreamento de contaminação.
7. Mapa de dependências do oráculo, inclusive indiretas e compartilhadas.
8. Proveniência transitiva para detectar autocertificação indireta.
9. Regras de adjudicação, dissenso e evidência revogada.
10. Denominadores, exclusões, agregações e critérios de parada congelados.
11. Separação entre ausência, silêncio, falha de coleta, desconhecido e não avaliado.
12. Matriz de obrigações do mecanismo e cobertura do cenário.
13. Qualificação obrigatória de toda conclusão como limitada ao cenário.
14. Separação entre dependência estrutural e afirmação causal.
15. Rastreabilidade integral de mudanças pós-plano.

Essas correções são requisitos propostos, não alterações já aplicadas ao Caderno 145.

## 7. Matriz de testes documentais futuros

Os casos abaixo são propostas de cenários para eventual fixture; não foram criados nem executados.

| ID | Ataque a representar | Resultado contratual esperado |
|---|---|---|
| T146-01 | colisão de IDs em universos diferentes | identidades distintas |
| T146-02 | renomeação e divisão de nó | linhagem preservada |
| T146-03 | inversão da direção de aresta | inconsistência detectada |
| T146-04 | ciclo de dependências | término determinístico e ciclo reportado |
| T146-05 | caminho transitivo | inferência somente com regra autorizada |
| T146-06 | dependência condicional | escopo preservado |
| T146-07 | validade histórica versus registro tardio | tempos separados |
| T146-08 | duplicata semântica com evidências múltiplas | uma relação, múltiplas proveniências |
| T146-09 | normalização com colisão | original e transformação preservados |
| T146-10 | nó externo ao universo | sem alegação global de completude |
| T146-11 | referência editada após ver saída | contaminação sinalizada |
| T146-12 | equipes distintas com fonte comum | independência não presumida |
| T146-13 | revisores com mesma origem de dados | linhagem comum identificada |
| T146-14 | autocertificação por cache derivado | circularidade indireta detectada |
| T146-15 | controles simples com classes não cobertas | alcance da conclusão limitado |
| T146-16 | exclusão pós-resultado | desvio e mudança de denominador registrados |
| T146-17 | macro e microagregação divergentes | ambas reportadas conforme plano |
| T146-18 | denominador zero | métrica não definida |
| T146-19 | fontes conflitantes | divergência preservada |
| T146-20 | regra alterada após observação | nova versão exploratória |
| T146-21 | obrigação de descoberta não contratada | não imputar falso negativo |
| T146-22 | timeout ou saída vazia | não converter em ausência |
| T146-23 | coleta em snapshots inconsistentes | inconclusivo ou janela explicitada |
| T146-24 | dependência externa omitida | fronteira e desconhecido reportados |
| T146-25 | evidência sem proveniência | insuficiência sinalizada |
| T146-26 | hash correto com conteúdo falso | integridade não confundida com verdade |
| T146-27 | fonte revogada | impacto versionado e rastreável |
| T146-28 | adjudicador em conflito | dissenso ou inconclusivo |
| T146-29 | escopo alterado no meio da avaliação | nova versão obrigatória |
| T146-30 | parada oportunista | desvio do plano sinalizado |
| T146-31 | cobertura nominal sem diversidade | cobertura multidimensional reportada |
| T146-32 | repetição do mesmo erro | repetição não chamada de validação independente |
| T146-33 | tipo de relação não classificado | estado não classificado preservado |
| T146-34 | conectividade sem prova causal | causalidade não inferida |
| T146-35 | resultado divulgado como aprovação global | qualificação contextual obrigatória |

## 8. Estado de prontidão após a revisão

A revisão encontrou lacunas materiais suficientes para impedir que a especificação atual seja considerada pronta para fixture apenas com base no Caderno 145.

**Conclusão documental:** P143-01 permanece em estado candidato N2, sujeito a correções e nova revisão. Não é declarado N3, aprovado ou pronto para execução.

Esta conclusão não é resultado de teste experimental. É uma avaliação crítica do texto da especificação.

## 9. O que não foi feito

- Nenhum fixture foi criado.
- Nenhum código foi escrito, alterado ou inspecionado.
- Nenhum teste, simulação, benchmark ou experimento foi executado.
- Nenhum resultado operacional foi observado ou reproduzido.
- Nenhuma validação técnica ou auditoria independente foi realizada.
- Nenhum sistema real foi acessado ou modificado.
- Nenhuma fórmula anterior foi alterada.

## 10. Preservação do histórico

Este documento é aditivo. As Fórmulas 001–122 e os Cadernos 001–145 devem permanecer intactos. O Caderno 146 não substitui o Caderno 145; registra sua crítica e os requisitos de correção para uma futura versão.

## 11. Próxima etapa proposta

**Caderno Técnico Experimental 147 — Errata e revisão da especificação P143-01 à luz dos achados A146-01 a A146-35.**

A etapa seguinte deverá corrigir o contrato documental, preservar as decisões ainda abertas e criar uma matriz de rastreabilidade entre cada achado, a correção correspondente e o critério de fechamento. Depois, uma revisão adversarial independente do texto corrigido deverá verificar se as ambiguidades foram realmente removidas.

A criação de fixture, implementação e execução permanece condicionada à aprovação expressa do autor.

**Princípio de encerramento:** um protocolo não amadurece por acumular páginas ou controles; amadurece quando suas conclusões resistem a tentativas explícitas de produzir identidade falsa, independência fictícia, completude indevida, circularidade e métricas enganosas.
