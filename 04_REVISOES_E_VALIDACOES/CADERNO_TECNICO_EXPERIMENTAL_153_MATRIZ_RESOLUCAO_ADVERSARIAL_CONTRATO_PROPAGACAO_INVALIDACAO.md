# Caderno Técnico Experimental 153 — Matriz de resolução adversarial e contrato de propagação/invalidação verificável

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** matriz de resolução documental e contrato candidato; não aprovado  
**Base primária:** Caderno Técnico Experimental 152, recuperado diretamente do repositório  
**Blob SHA da base:** `43c8e2746971c970b71dfab97b2a1ff33ec14225`  
**Escopo:** resolução documental rastreável dos achados A152-01 a A152-35; contrato candidato de completude, propagação, invalidação, reconciliação, proveniência e retificação  
**Estado:** N2 — candidata documental em revisão; nenhuma validação operacional

## 1. Finalidade e regra de não-autocertificação

Este caderno transforma as críticas do Caderno 152 em obrigações documentais candidatas. Não considera que uma crítica foi resolvida apenas porque recebeu uma resposta textual. Cada requisito precisa permanecer ligado ao achado que o motivou, ao contraexemplo que poderia refutá-lo, à evidência necessária e ao limite que continua aberto.

A pergunta central é: **como declarar, de forma limitada e verificável, que uma propagação/invalidação alcançou determinado universo, preservando o que não foi alcançado, conhecido ou demonstrado?**

O contrato proposto precisa também ser capaz de registrar sua própria falha. Se a regra de impacto, o inventário de dependências, o mecanismo de propagação ou o registro de proveniência forem corrigidos, as decisões anteriores produzidas por eles podem precisar de revisão retrospectiva.

Regras deste caderno:
- ausência de registro não prova ausência de dependência;
- ausência de detecção não prova inexistência de impacto;
- hash íntegro não prova autenticidade, verdade ou completude;
- localizar uma dependência não significa tê-la recuperado, validado ou considerado suficiente;
- propagação concluída significa concluída apenas no universo explicitamente declarado e coberto;
- estado histórico não implica atualidade nem autorização de uso;
- texto incorporado não é teste executado;
- decisão normativa permanece reservada ao autor;
- nenhuma conclusão será elevada a N3 por declaração deste documento.

## 2. Base recuperada e limite da revisão

O Caderno 152 foi recuperado do caminho:

`04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_152_REVISAO_ADVERSARIAL_CONTRATO_DEPENDENCIAS.md`

- Blob SHA recuperado: `43c8e2746971c970b71dfab97b2a1ff33ec14225`.
- Conteúdo recuperado: 47.965 caracteres.
- Foram identificados os 35 achados A152-01 a A152-35, as dez interações I152-01 a I152-10 e as tensões sobre os portões G1–G9.
- A presente matriz limita-se ao Caderno 152 recuperado. Não constitui auditoria integral do repositório, das Fórmulas 001–122, de todos os Cadernos anteriores ou de qualquer implementação.

Não foram inspecionados componentes de software. Não foram criados fixtures. Não foram escritos ou alterados códigos. Não foram executados testes, simulações, benchmarks ou experimentos.

## 3. Método e semântica dos estados de resolução

Cada achado recebe neste caderno um estado **documental**, que não deve ser confundido com estado operacional:

| Estado documental | Significado |
|---|---|
| NÃO TRATADO | Não existe resposta candidata suficiente neste caderno. |
| TRATADO PARCIALMENTE | Há requisito candidato, mas permanecem ambiguidades, conflitos ou contraexemplos não resolvidos. |
| TRATADO COM CONDIÇÕES | Há resposta documental delimitada; depende de decisões do autor, evidências futuras ou condições explícitas. |
| PENDENTE DE DECISÃO | A escolha altera a semântica ou os limites normativos e não pode ser tomada pelo GPT-6. |
| PENDENTE DE EVIDÊNCIA | A regra está descrita, mas sua suficiência exige artefato, inspeção ou evidência ainda inexistente. |
| NÃO FECHADO | Não há base suficiente para declarar o achado fechado. |

Nenhum achado A152 é declarado fechado neste caderno. A expressão “tratado” indica somente que o tema recebeu uma proposta rastreável.

## 4. Matriz de resolução dos 35 achados A152

| Achado | Requisito candidato neste caderno | Tratamento documental | Pendência / possível refutação |
|---|---|---|---|
| A152-01 Dependências ocultas | Inventário deve distinguir declaradas, descobertas, presumidas e desconhecidas; declarar fronteira de observabilidade. | Parcial | Uma dependência causal pode permanecer invisível ao inventário; exige análise do método de descoberta e limites. |
| A152-02 Ciclos | Detectar e classificar ciclos; definir política explícita por tipo, sem presumir convergência. | Parcial | Ponto fixo, bloqueio e agrupamento exigem semântica e decisão; falta evidência de terminação. |
| A152-03 Propagação parcial | Toda execução de propagação tem identidade, geração, alvo, progresso, falhas e reconciliação. | Parcial | Atomicidade e consistência distribuída não demonstradas; critérios operacionais ausentes. |
| A152-04 Granularidade excessiva | Registrar granularidade da dependência e justificativa; fallback conservador quando desconhecida. | Parcial | A granularidade fina pode criar falsa precisão ou ocultar efeitos cruzados. |
| A152-05 Dependência semântica indireta | Incluir dependências de significado, convenção, interpretação, default e transformação. | Parcial | A semântica pode ser disputada; requer proveniência e adjudicação contextual. |
| A152-06 Versão versus conteúdo | Separar identidade, versão declarada, hash, metadados e evento de publicação. | Tratado com condições | Hash/versionamento não resolvem significado; política de republicação precisa ser decidida. |
| A152-07 Compatibilidade contextual | Compatibilidade deve carregar escopo, direção, condições, exceções e evidência. | Parcial | Compatibilidade não é necessariamente simétrica ou transitiva; matriz completa ainda não existe. |
| A152-08 Snapshot inconsistente | Declarar consistência transacional/causal, política de captura, relógios e lacunas. | Parcial | Não há mecanismo demonstrado que comprove coerência do snapshot. |
| A152-09 Dependência externa | Distinguir referência, captura, preservação, disponibilidade, recuperabilidade e restrições. | Parcial | Retenção pode ser impossível ou vedada; reprodutibilidade pode permanecer limitada. |
| A152-10 Cache e materialização | Incluir instâncias e caminhos de leitura no mapa de distribuição, não apenas no grafo lógico. | Parcial | Universo de caches pode ser aberto e mutável; confirmação de invalidação não demonstrada. |
| A152-11 Exportações | Exportação deve portar identidade, versão, corte, estado e mecanismo de retificação, quando aplicável. | Parcial | Cópias externas podem ser irrecuperáveis; não prometer revogação universal. |
| A152-12 Consumidor que ignora estados | Valor e qualificadores devem ser inseparáveis no contrato de consumo; consumidor incompatível deve ser sinalizado. | Parcial | Não há prova de que todo consumidor preservará metadados. |
| A152-13 Estados ortogonais | Manter dimensões atômicas e definir projeção de apresentação por finalidade sem apagá-las. | Parcial | A taxonomia e as regras de projeção são decisões ainda abertas. |
| A152-14 Reavaliação impossível | Distinguir reavaliação exata, parcial, estimativa, reconstrução e impossibilidade. | Tratado com condições | Critérios de classificação exigem exemplos e evidência sobre perda de informação. |
| A152-15 Histórico versus atual | Separar validade referencial, atualidade e finalidade; exibir corte temporal. | Tratado com condições | “Atual” precisa de janela e política por domínio/finalidade. |
| A152-16 Correção retroativa | Registrar tempo do evento, publicação, captura e conhecimento; preservar versões e retificações permitidas. | Parcial | Modelo bitemporal ou equivalente depende de decisão e requisitos do domínio. |
| A152-17 Hash versus autenticidade | Separar integridade, autenticidade, custódia, autoridade, independência e correção semântica. | Tratado com condições | Métodos de autenticação e níveis de confiança não foram definidos nem verificados. |
| A152-18 Mecanismo que invalida a si próprio | Versionar regra, mecanismo, configuração e decisão; mudança gera revisão retrospectiva. | Parcial | Busca retrospectiva pode não localizar todo resultado; universo e cobertura devem ser declarados. |
| A152-19 Dependência “resolvida” | Decompor identificação, localização, recuperação, integridade, autenticação, compatibilidade e suficiência. | Tratado com condições | Critérios específicos de cada dimensão dependem do tipo de dependência. |
| A152-20 Universo de impacto | Declarar universo conhecido, monitorado, excluído e não observável; conclusão sempre qualificada. | Parcial | Universo aberto impede alegar completude global. |
| A152-21 Decisão humana/normativa | Versionar decisão, autoria, justificativa, escopo, vigência e resultados dependentes. | Pendente de decisão | Conteúdo e autoridade das decisões pertencem ao autor; GPT-6 não adjudica. |
| A152-22 Fontes conflitantes | Preservar fontes concorrentes e estado de conflito; não escolher apenas por recência ou hierarquia genérica. | Pendente de decisão | Autoridade contextual e regra de adjudicação dependem do domínio e do autor. |
| A152-23 Denominador e cobertura | Registrar unidade, denominador, inclusão/exclusão, deduplicação, ponderação e método. | Parcial | Mudança de população pode invalidar comparabilidade; faltam critérios por aplicação. |
| A152-24 Retenção/eliminação | Registrar estado de retenção, minimização, remoção e prova residual permitida; qualificar reprodutibilidade. | Pendente de decisão | Requisitos legais, privacidade e segurança não são resolvidos por regra genérica. |
| A152-25 Histórico da conclusão | Nova avaliação gera nova versão ligada à anterior; preservar conclusão e apresentação históricas quando permitido. | Tratado com condições | Retenção e apresentação histórica podem ter limites jurídicos ou de privacidade. |
| A152-26 Incerteza/abstenção | Diferenciar impacto confirmado, refutado, possível, desconhecido e não avaliado. | Parcial | Limiar de evidência e custo do falso positivo/negativo dependem da finalidade. |
| A152-27 Proveniência comprometida | Registrar origem do manifesto, mecanismo, controles, verificação independente e limitações. | Parcial | Independência real não é demonstrada por declaração ou hash isolado. |
| A152-28 Corrida atualização-cálculo | Fixar snapshot e validar dependências antes da publicação; qualificar concorrência não resolvida. | Parcial | Semântica de concorrência e publicação condicional não foi implementada/testada. |
| A152-29 Revalidação por rollback | Não revalidar por reversão isolada; exigir equivalência do contexto integral ou nova avaliação. | Tratado com condições | Equivalência completa pode ser indecidível ou não demonstrável. |
| A152-30 Erro de origem versus transformação | Separar camadas de origem, captura, normalização, transformação, agregação e apresentação. | Parcial | Cadeia de transformação precisa de instrumentação e proveniência efetivas. |
| A152-31 Portões sem evidência | Cada G1–G9 exige ficha com critério, evidência, escopo, responsável, pendências e reabertura. | Parcial | Independência de revisão e suficiência da evidência permanecem abertas. |
| A152-32 Fechamento circular | Critério de fechamento deve indicar como pode falhar, quais contraexemplos o reabrem e limites residuais. | Tratado com condições | Um critério ainda pode ser fraco ou tautológico; revisão adversarial contínua necessária. |
| A152-33 Validade/uso | Separar validade referencial, atualidade, adequação, suficiência e autorização por finalidade. | Pendente de decisão | Autorização e finalidades permitidas são normativas, não inferíveis pelo GPT-6. |
| A152-34 Relógios divergentes | Distinguir tempo de parede, sequência local, ordem causal e ordem desconhecida. | Parcial | Relógios e causalidade não podem ser reconstruídos sempre; evidência futura necessária. |
| A152-35 Dependência descoberta tardiamente | Evento de descoberta gera revisão do manifesto e busca retrospectiva com universo e lacunas declarados. | Parcial | Não se pode garantir que todos os resultados afetados serão localizados. |

## 5. Contrato candidato de dependência e completude do grafo

### 5.1 Tipos de dependência

O contrato deve permitir classificar, sem presumir que a lista seja exaustiva:
- **dependência de dado:** registro, arquivo, tabela, série, documento ou conjunto de dados;
- **dependência de significado:** taxonomia, unidade, convenção, definição, regra de interpretação;
- **dependência de transformação:** código, algoritmo, parâmetro, normalização, agregação ou método;
- **dependência de execução:** ambiente, biblioteca, configuração, serviço, modelo, relógio ou recurso;
- **dependência normativa:** decisão humana, política, critério ou autorização;
- **dependência de distribuição:** cache, réplica, exportação, cópia, consumidor ou materialização;
- **dependência de evidência:** fonte, captura, cadeia de custódia, declaração ou adjudicação;
- **dependência desconhecida:** dependência possível ainda não identificada ou cuja existência/escopo não pode ser determinado.

Um objeto pode possuir mais de um tipo de dependência. A classificação deve permitir múltiplos vínculos sem reduzir uma relação complexa a um único rótulo.

### 5.2 Estados de conhecimento da dependência

| Estado | Definição mínima | O que não autoriza concluir |
|---|---|---|
| DECLARADA | Foi registrada por um agente ou artefato identificado. | Que foi descoberta de forma independente ou é completa. |
| DESCOBERTA | Há evidência de sua participação ou influência. | Que todo seu escopo foi identificado. |
| PRESUMIDA | É considerada possível por modelo, convenção ou inferência explicitada. | Que sua existência foi confirmada. |
| DESCONHECIDA | Há lacuna ou impossibilidade de determinar a dependência. | Que não existe dependência. |
| REFUTADA NO ESCOPO | Evidência limita sua influência a um escopo e refuta a relação dentro dele. | Que a relação é impossível fora do escopo ou em outra versão. |

A ausência de aresta no grafo significa somente “não registrada neste inventário”, salvo se houver prova específica de completude para o universo e método declarados.

### 5.3 Contrato de completude

Toda declaração de completude deve identificar:

1. **Universo-alvo:** conjunto de resultados, fontes, processos, consumidores ou artefatos que se pretende cobrir.
2. **Fronteira de observação:** sistemas, ambientes, versões, períodos e canais observados.
3. **Método de descoberta:** inspeção, declaração, rastreamento, análise de linhagem ou outro método identificado.
4. **Cobertura conhecida:** partes observadas e evidências associadas.
5. **Lacunas:** componentes não observáveis, inacessíveis, não examinados ou ambíguos.
6. **Exclusões:** itens deliberadamente fora do universo, com justificativa e autoridade.
7. **Data/corte e versão:** quando o inventário foi produzido e sob qual esquema.
8. **Limite da afirmação:** completude apenas relativa ao universo, fronteira e método declarados.

Formulação permitida:

> “O inventário foi examinado para o universo U, pela fronteira F e pelo método M, no corte temporal T. A cobertura demonstrada é C; as lacunas e exclusões são L. Não se afirma completude fora desses limites.”

Formulações não permitidas sem prova adicional:
- “todas as dependências foram encontradas”;
- “não existem outras dependências”;
- “o grafo está completo globalmente”;
- “nenhum resultado externo foi afetado”.

### 5.4 Campos mínimos candidatos do registro de dependência

- dependency_id estável;
- tipo(s) de dependência;
- versão/esquema do registro;
- origem e agente declarante;
- relação e papel no resultado;
- granularidade conhecida;
- escopo temporal e contextual;
- estado de conhecimento;
- referências de evidência;
- condição de acesso/recuperação;
- integridade e autenticidade, separadamente;
- compatibilidade e restrições;
- limitações e lacunas;
- evento de criação, descoberta, alteração ou refutação.

A obrigatoriedade de cada campo deve ser definida por classe de dependência. Campo ausente precisa ser classificado como NÃO APLICÁVEL, DESCONHECIDO, NÃO COLETADO ou PENDENTE, com justificativa; campo omitido não pode ser interpretado silenciosamente como inexistente.

## 6. Contrato candidato de propagação e invalidação

### 6.1 Identidade da operação

Cada tentativa de propagação deve possuir um identificador próprio e imutável, independente do identificador do resultado afetado. Campos candidatos:

- propagation_id;
- geração ou sequência;
- evento-gatilho e sua identidade;
- instante de registro e informação de relógio;
- universo-alvo e fronteira;
- versão do inventário/grafo;
- versão da regra de impacto;
- versão do mecanismo de propagação;
- configuração relevante;
- conjunto inicial de dependências alteradas;
- conjunto de resultados candidatos;
- método de descoberta dos descendentes;
- orçamento e limites;
- responsável/agente que iniciou;
- estado e histórico de transições;
- evidências, exceções e lacunas.

Não se presume que um identificador de operação prove sua execução. O registro deve distinguir operação planejada, iniciada, observada e concluída.

### 6.2 Eventos que podem iniciar revisão

A propagação pode ser iniciada por:
- alteração de conteúdo;
- alteração de versão ou esquema;
- mudança semântica;
- correção retroativa;
- descoberta de dependência antes desconhecida;
- alteração de decisão normativa;
- mudança de compatibilidade;
- mudança de método, algoritmo, configuração ou mecanismo de invalidação;
- descoberta de falha, corrupção ou comprometimento de proveniência;
- mudança de universo, denominador ou cobertura;
- revogação, indisponibilidade ou eliminação de fonte;
- falha de cache, exportação ou consumidor;
- detecção de concorrência ou snapshot inconsistente.

O evento-gatilho deve ser registrado mesmo quando seu impacto permanece desconhecido ou não avaliado.

### 6.3 Estados da propagação

Estados candidatos, não aprovados:

| Estado | Significado | Condição mínima para transição |
|---|---|---|
| REGISTRADA | Evento e pedido de análise foram registrados. | Identidade do evento e origem disponíveis. |
| DELIMITANDO_UNIVERSO | Universo, fronteira e exclusões estão sendo definidos. | Declaração de escopo e lacunas. |
| PLANEJADA | Alvos e método foram definidos; ainda não significa execução. | Plano versionado e orçamento explícito. |
| EM_CURSO | Há evidência de processamento iniciado. | Registro de início e agente/mecanismo. |
| PARCIAL | Parte do universo foi processada, outra parte não. | Itens concluídos, pendentes e falhos discriminados. |
| BLOQUEADA | Não é possível prosseguir sem decisão, acesso ou evidência. | Motivo e condição de desbloqueio registrados. |
| FALHA | A operação terminou sem alcançar a condição de conclusão. | Erro, alcance e efeitos parciais documentados. |
| INTERROMPIDA | Execução foi interrompida deliberadamente ou por limite. | Ponto de interrupção e efeitos conhecidos. |
| EM_RECONCILIACAO | Busca divergências entre plano, execução e estado observado. | Diferenças e universo de reconciliação declarados. |
| CONCLUIDA_NO_ESCOPO | Critérios foram atendidos dentro do universo declarado. | Evidências por alvo, pendências e limites registrados. |
| CONCLUIDA_COM_LACUNAS | Não há mais processamento previsto, mas existem lacunas não resolvidas. | Lacunas aceitas/pendentes claramente expostas; não equivale a conclusão plena. |
| NAO_DETERMINADA | Evidência insuficiente para classificar o resultado da propagação. | Razão da indeterminação registrada. |

Não há transição automática de PARCIAL, FALHA, BLOQUEADA ou INTERROMPIDA para CONCLUIDA_NO_ESCOPO apenas pelo encerramento do processo ou pelo esgotamento do orçamento.

### 6.4 Estados dos resultados afetados

O estado da operação de propagação não substitui o estado individual de cada resultado. Cada resultado candidato deve receber uma disposição rastreável:

- IMPACTO_CONFIRMADO;
- IMPACTO_REFUTADO_NO_ESCOPO;
- IMPACTO_POSSIVEL;
- IMPACTO_DESCONHECIDO;
- NAO_AVALIADO;
- INACESSIVEL;
- NAO_LOCALIZADO;
- PENDENTE_DE_DECISAO;
- PENDENTE_DE_REAVALIACAO;
- INVALIDADO_PARA_FINALIDADE_DECLARADA;
- SEM_ALTERACAO_DE_ESTADO, com justificativa e escopo.

Estes rótulos são candidatos. A taxonomia final depende de decisão do autor. “Impacto refutado” sempre exige escopo, evidência e método; não significa ausência universal de impacto.

### 6.5 Regra de não promoção

Uma operação pode ser concluída dentro de um universo delimitado e ainda assim deixar:
- consumidores externos não enumerados;
- cópias não controladas;
- dependências desconhecidas;
- resultados não localizados;
- fontes inacessíveis;
- decisões pendentes;
- falhas de sincronização;
- cobertura insuficiente.

Por isso, a interface e os relatórios devem apresentar lado a lado: estado da operação, cobertura, lacunas, resultados individuais e limite de uso. Não reduzir tudo a um único selo “concluído”.

## 7. Fronteiras do universo de invalidação

O contrato deve distinguir pelo menos quatro universos:

1. **Universo lógico:** resultados e artefatos conectados por dependências conhecidas no grafo.
2. **Universo de execução:** processos, ambientes, serviços e transformações que produziram ou recalcularam os resultados.
3. **Universo de distribuição:** caches, réplicas, exportações, cópias, integrações e consumidores conhecidos.
4. **Universo externo/desconhecido:** usos, cópias ou dependências que não podem ser enumerados ou observados.

Uma declaração de propagação concluída precisa dizer quais desses universos foram examinados, quais foram excluídos e por quê. Não se deve usar “todos os consumidores” quando apenas consumidores registrados foram alcançados.

### 7.1 Classes de cobertura

- **ENUMERADA:** todos os elementos do universo declarado foram identificados.
- **OBSERVADA:** há evidência de inspeção/consulta dos elementos.
- **PROCESSADA:** existe evidência de aplicação da regra ou ação a cada elemento.
- **CONFIRMADA:** existe evidência de que o estado esperado foi observado após a ação.
- **PARCIAL:** pelo menos um elemento relevante permanece sem observação ou processamento.
- **DESCONHECIDA:** não há base suficiente para medir cobertura.
- **NÃO APLICÁVEL:** justificada para aquele universo específico.

Essas classes não são sinônimas. Enumerar não é observar; observar não é processar; processar não é confirmar.

### 7.2 Métricas e denominadores

Qualquer percentual de cobertura deve informar:
- numerador e denominador;
- unidade contada;
- regra de inclusão/exclusão;
- deduplicação;
- versão do universo;
- itens não localizados;
- itens sem resposta;
- método de confirmação.

Se o denominador for desconhecido, não publicar percentual de cobertura como se fosse completo. Se o universo mudar, a métrica anterior permanece vinculada ao denominador histórico e não deve ser sobrescrita.

## 8. Ciclos, concorrência, interrupção e retomada

### 8.1 Ciclos

O contrato diferencia:
- ciclo estrutural no grafo;
- ciclo temporalmente compatível;
- ciclo ativo no snapshot;
- ciclo de cálculo;
- ciclo de propagação;
- ciclo de proveniência.

A presença de um ciclo estrutural não demonstra que ele esteja ativo no contexto temporal analisado. Da mesma forma, um ciclo ativo não demonstra que exista solução por ponto fixo.

Candidatos de tratamento:
- detectar e registrar o ciclo;
- identificar os nós e arestas envolvidos;
- classificar se é estrutural, condicional, temporal ou operacional;
- determinar se a política permite análise por componente fortemente conectado;
- bloquear quando não houver semântica de resolução definida;
- registrar limite de iteração e condição de parada, se aplicável;
- nunca declarar convergência apenas por atingir limite de iterações.

A escolha entre proibir ciclos, permitir ciclos com regras específicas ou adotar outro modelo é decisão arquitetônica do autor.

### 8.2 Concorrência e snapshots

A operação deve declarar o ponto de corte das entradas. Se uma dependência muda durante a propagação ou cálculo:
- registrar a alteração concorrente;
- identificar quais etapas usaram qual versão;
- impedir mistura silenciosa de gerações;
- reavaliar o plano de impacto;
- manter resultado como indeterminado/parcial quando a consistência não puder ser demonstrada.

Timestamp de parede isolado não prova ordem causal. Quando a ordem for desconhecida, deve permanecer desconhecida.

### 8.3 Interrupção e retomada

Retomada não é continuação presumidamente idêntica. Deve registrar:
- operação original e operação de retomada;
- checkpoint e versão;
- entradas e dependências verificadas novamente;
- alterações ocorridas desde a interrupção;
- itens já processados e evidência de seu estado;
- itens pendentes;
- duplicações ou efeitos parciais possíveis;
- regra de idempotência, se existente e demonstrada.

Se a idempotência não estiver demonstrada, não repetir ação potencialmente irreversível como se fosse segura. A operação pode exigir reconciliação antes de qualquer retomada.

## 9. Proveniência da decisão de impacto

Toda decisão de impacto — inclusive “não afetado” — deve poder apontar para um registro de decisão com:

- decision_id;
- resultado e dependência analisados;
- evento-gatilho;
- versão do grafo/inventário;
- versão da regra e mecanismo de impacto;
- configuração e parâmetros relevantes;
- universo e fronteira considerados;
- evidências consultadas;
- fontes conflitantes;
- método e limitações;
- resultado da análise;
- incerteza e hipóteses;
- agente que produziu a decisão;
- eventual adjudicador humano;
- data/ordem de eventos com incerteza de relógio;
- condição de revisão e reabertura.

O registro não deve declarar independência apenas porque foi produzido por componente separado. É necessário declarar a relação de dependência entre o decisor, as fontes, o mecanismo e o próprio registro.

A decisão “não afetado” é uma conclusão positiva limitada: significa que o impacto foi refutado dentro do universo, método, versão e evidência declarados. Não significa “não existe impacto”.

## 10. Mudança do próprio mecanismo e revisão retrospectiva

O mecanismo de invalidação é uma dependência de suas próprias decisões. Uma nova versão de regra, código, configuração, taxonomia ou método pode exigir revisão das decisões anteriores.

Procedimento documental candidato:
1. registrar mudança do mecanismo e a razão;
2. identificar intervalo de versões e decisões produzidas;
3. declarar universo histórico pesquisado;
4. identificar decisões que podem ter sido afetadas;
5. separar localizadas, não localizadas, inacessíveis e desconhecidas;
6. recalcular ou reexaminar somente quando as entradas e condições permitirem;
7. preservar decisões antigas e sua proveniência;
8. emitir novas versões sem apagar o histórico;
9. declarar cobertura e lacunas da revisão retrospectiva.

Não se deve presumir que a busca retrospectiva localizou todos os falsos negativos da regra anterior. Uma revisão sem acesso às entradas originais pode resultar em impossibilidade de reavaliação exata.

## 11. Validade histórica, atualidade, adequação e autorização

Estas dimensões devem permanecer separadas:

| Dimensão | Pergunta respondida | Não implica |
|---|---|---|
| Validade referencial | O resultado corresponde às entradas, regras e snapshot identificados? | Atualidade presente. |
| Atualidade | O resultado reflete o estado relevante no corte temporal declarado? | Adequação para qualquer finalidade. |
| Adequação | O método, cobertura e evidência servem à finalidade especificada? | Autorização normativa. |
| Suficiência de evidência | Há evidência suficiente segundo critérios explicitados? | Verdade absoluta ou ausência de erro. |
| Reprodutibilidade | É possível reconstruir/reexecutar o resultado com as entradas preservadas? | Correção semântica. |
| Autorização de uso | O uso foi permitido pela autoridade competente para aquela finalidade? | Validade técnica universal. |

A decisão sobre quais finalidades são autorizadas e por quem é reservada ao autor e às autoridades pertinentes. O GPT-6 não concede autorização.

Um resultado histórico pode permanecer válido para seu snapshot e, simultaneamente, estar desatualizado para uma decisão atual. Uma retificação deve criar novo registro ligado ao anterior, não apagar a conclusão histórica.

## 12. Reavaliação, perda de informação e retenção

Classificações candidatas:
- **REAVALIAÇÃO EXATA:** entradas, regras e contexto necessários estão preservados e a identidade da execução pode ser reconstruída.
- **REAVALIAÇÃO PARCIAL:** parte das entradas ou etapas não está disponível; o alcance parcial é declarado.
- **ESTIMATIVA:** valor inferido por método aproximativo, explicitamente rotulado.
- **RECONSTRUÇÃO APROXIMADA:** reconstituição a partir de evidências indiretas, sem equivalência com a entrada original.
- **IMPOSSIBILIDADE DE REAVALIAÇÃO EXATA:** faltam entradas ou condições essenciais.
- **NÃO DETERMINADA:** não há evidência suficiente para classificar a possibilidade.

A remoção legal, minimização, privacidade e segurança podem impedir a retenção de dados originais. O contrato deve registrar o evento de remoção e o que ainda pode ser demonstrado sem reter indevidamente dados. Não deve exigir preservação irrestrita nem afirmar reprodutibilidade depois da eliminação.

## 13. Caches, exportações e consumidores

Cada cópia controlada ou materialização conhecida deve ter, quando aplicável:
- identificador da cópia;
- origem e versão;
- instante de geração;
- estado e qualificadores herdados;
- consumidor/destino conhecido;
- mecanismo de atualização ou retificação;
- confirmação ou falha de entrega;
- limite de controle;
- estado de reconciliação.

Para cópias não controladas, a declaração correta pode ser “retificação não confirmada fora do universo controlado”. Não se deve prometer apagar ou atualizar cópias que não podem ser alcançadas.

Um consumidor incapaz de preservar qualificadores deve ser classificado como incompatível ou limitado para usos que dependam desses qualificadores. A decisão sobre bloquear ou permitir o consumo é normativa e permanece aberta.

## 14. Fichas de evidência dos portões G1–G9

Cada portão deve possuir uma ficha versionada com:
- identificador e versão do portão;
- requisito avaliado;
- escopo e exclusões;
- critério de aprovação e reprovação;
- evidências citadas e sua proveniência;
- contraexemplos testados documentalmente;
- contraexemplos pendentes;
- decisão e responsável;
- conflitos de interesse/dependência conhecidos;
- limitações e riscos residuais;
- condição de reabertura;
- data e versão do contrato avaliado.

A ficha deve admitir estados como NÃO AVALIADO, EM AVALIAÇÃO, ATENDIDO DOCUMENTALMENTE, PARCIAL, REPROVADO, BLOQUEADO e REABERTO, sempre como estados candidatos.

**Nenhum portão é considerado aprovado neste caderno.** A ficha proposta não cria independência por si só. Uma revisão independente pode ser necessária conforme o risco, mas sua exigência é decisão reservada ao autor.

### 14.1 Tensão dos portões

| Portão | Exigência candidata reforçada | Falha que deve reprovar |
|---|---|---|
| G1 — Vocabulário e identidade | Dependências e identidades qualificadas, inclusive desconhecidas. | Campo ausente tratado como inexistência. |
| G2 — Semântica relacional | Relações, papéis, granularidade e semântica explícitos. | Projeção ou deduplicação elimina distinção relevante. |
| G3 — Versionamento | Conteúdo, versão, publicação e tempo separados. | Conteúdo alterado sem evento rastreável. |
| G4 — Condições e modalidades | Condições, conflito e abstenção representados. | Incerteza convertida em decisão binária sem justificativa. |
| G5 — Tempo e ciclos | Ordem causal e consistência qualificadas. | Timestamp isolado usado como prova de causalidade. |
| G6 — Escopo e execução | Universo, cobertura, falhas e retomada rastreáveis. | Conclusão global derivada de universo parcial. |
| G7 — Integração | Dependências do próprio mecanismo e distribuição incluídas. | Mudança do mecanismo não revisa decisões anteriores. |
| G8 — Decisão do autor | Decisões normativas versionadas e atribuídas corretamente. | GPT-6 ou mecanismo técnico assume decisão reservada ao autor. |
| G9 — Prontidão documental | Critérios falsificáveis, evidências e reabertura. | Portão aprovado por autodeclaração circular. |

## 15. Contraexemplos compostos obrigatórios para a próxima revisão

A próxima revisão deve tentar refutar o contrato, no mínimo, com os cenários documentais seguintes. São cenários propostos, não testes executados.

1. Dependência ambiental desconhecida altera um resultado depois de a propagação ter sido declarada concluída no grafo conhecido.
2. Ciclo de três dependências contém uma condição temporal que muda durante a propagação.
3. Uma operação processa 99% do universo enumerado, mas o 1% restante inclui uma dependência de alto impacto.
4. Um consumidor externo não registrado continua servindo exportação antiga.
5. O mecanismo de impacto muda e a busca retrospectiva não encontra parte dos resultados antigos.
6. Uma fonte publica correção retroativa enquanto relógios de dois sistemas divergem.
7. Um dado é removido por obrigação legítima, impedindo reavaliação exata, mas o painel continua exibindo o resultado antigo sem qualificador.
8. Um rollback restaura o hash de uma entrada, mas não restaura decisão normativa, configuração ou snapshot.
9. O grafo declara compatibilidade geral, embora a relação seja válida apenas para uma modalidade.
10. O inventário de dependências é assinado e íntegro, mas foi gerado por fonte comprometida.
11. A regra de deduplicação elimina duas ocorrências legítimas e altera o denominador.
12. Uma operação é interrompida após efeitos externos irreversíveis e retomada repete a ação.
13. Um portão G7 é marcado como atendido usando evidência gerada pelo mesmo mecanismo que ele avalia.
14. Uma retificação chega a cache primário, mas não a réplica regional nem exportação offline.
15. Um resultado é historicamente correto, atual para pesquisa retrospectiva e inadequado para decisão operacional.
16. Uma dependência descoberta tardiamente não pode ser vinculada a todos os resultados históricos por falta de proveniência.
17. Uma declaração de impacto refutado usa escopo estreito e é exibida como “não afetado” sem revelar a fronteira.
18. Uma operação atinge o limite de orçamento e é encerrada como concluída, embora existam alvos não processados.

Para cada cenário, a revisão futura deve indicar: requisito atingido, falha, estado correto, evidência que faltou, impacto e condição de reabertura. Não basta afirmar que o cenário “seria tratado”.

## 16. Critérios falsificáveis de fechamento documental

Um achado A152 só poderá ser considerado documentalmente fechado em revisão futura se:
- houver ligação explícita entre achado, requisito, contraexemplo e evidência;
- a regra proposta não depender de uma definição circular;
- houver pelo menos um contraexemplo que a regra deve reprovar;
- houver caso-limite em que a regra deve se abster;
- houver limite de escopo e risco residual declarado;
- a decisão normativa necessária estiver atribuída ao autor;
- a evidência citada existir e puder ser recuperada;
- a revisão adversarial não encontrar contradição material pendente.

Um achado não pode ser fechado quando:
- a resposta apenas repete a regra proposta;
- o critério não admite resultado negativo;
- a evidência foi produzida pelo mesmo mecanismo sem qualificação de independência;
- o universo pesquisado é desconhecido;
- uma dependência crítica permanece não localizada;
- a regra exige uma decisão normativa ainda não tomada;
- o requisito depende de implementação ou teste que não foi executado.

Fechamento documental não equivale a validação operacional, segurança, eficácia, conformidade ou auditoria independente.

## 17. Matriz de dependências entre os blocos de resolução

A ordem de trabalho sugerida, ainda não aprovada, é:

| Bloco | Conteúdo | Depende de |
|---|---|---|
| B1 — Identidade e completude | Dependências, universo, fronteira, evidência e desconhecidos. | Decisões sobre vocabulário e escopo. |
| B2 — Semântica e temporalidade | Dependência semântica, versão, compatibilidade, snapshots e relógios. | B1 e modelo temporal. |
| B3 — Propagação | Ciclos, concorrência, geração, interrupção, retomada e reconciliação. | B1 e B2. |
| B4 — Impacto e uso | Estados, incerteza, validade histórica, atualidade, adequação e autorização. | B1–B3 e decisões normativas. |
| B5 — Distribuição e revisão retrospectiva | Caches, exportações, consumidores e mudança do próprio mecanismo. | B1–B4 e universo de distribuição. |
| B6 — Evidência e portões | Fichas G1–G9, critérios falsificáveis e reabertura. | Todos os blocos anteriores. |

A sequência não obriga implementação nessa ordem e não substitui decisões do autor. Uma dependência circular entre blocos deve ser registrada, não escondida por uma ordem artificial.

## 18. Riscos introduzidos pelo próprio contrato candidato

O contrato deste caderno também pode falhar:

1. **Excesso de estados:** muitos rótulos podem tornar o sistema incompreensível ou inconsistentes entre componentes.
2. **Burocracia documental:** campos obrigatórios podem aumentar custo sem melhorar evidência.
3. **Falsa precisão:** cobertura percentual pode sugerir completude quando o denominador é incompleto.
4. **Dependência de inventário:** o contrato depende do próprio inventário cuja completude está em questão.
5. **Circularidade da proveniência:** a decisão depende do manifesto e o manifesto depende da decisão.
6. **Conservadorismo excessivo:** classificar tudo como desconhecido pode paralisar o sistema e ocultar diferenças reais de risco.
7. **Automação indevida:** regras de propagação podem executar ações fora do escopo ou sem autoridade.
8. **Retenção excessiva:** preservar histórico pode conflitar com privacidade, segurança ou obrigação de eliminação.
9. **Perda de contexto:** separar estados pode dificultar a interpretação se as projeções forem mal definidas.
10. **Falsa independência:** separar componentes ou responsáveis não garante independência epistemológica.
11. **Universo impossível de fechar:** sistemas abertos podem tornar inviável qualquer declaração global.
12. **Fechamento prematuro:** a matriz pode parecer completa porque todos os 35 achados receberam uma linha, embora as respostas sejam parciais.

Esses riscos impedem tratar este caderno como solução final.

## 19. Decisões expressamente reservadas ao autor

Permanecem reservadas ao autor, entre outras:
- taxonomia oficial de dependências e estados;
- nível de conservadorismo diante de incerteza;
- exigência de revisão independente e em quais situações;
- tratamento permitido para ciclos;
- política de retenção, minimização e eliminação;
- universo de consumidores e cópias sob responsabilidade do sistema;
- limiares de impacto e suficiência;
- regras de adjudicação entre fontes;
- finalidades autorizadas e seus critérios;
- condições para passagem de N2 a N3;
- autorização para criar fixtures, implementar ou executar testes.

O GPT-6 pode criticar, comparar alternativas e apontar consequências. Não pode converter uma alternativa em decisão atribuída ao autor.

## 20. Estado técnico e limites de validação

- Caderno 152 recuperado diretamente do GitHub e utilizado como base.
- 35 achados A152-01 a A152-35 mapeados em matriz.
- Requisitos candidatos de completude, propagação, invalidação e proveniência formulados.
- Estados candidatos da operação e dos resultados separados.
- Fronteiras de universo e classes de cobertura distinguidas.
- 18 contraexemplos compostos propostos para revisão futura.
- Critérios falsificáveis de fechamento documental propostos.
- Nenhum achado declarado fechado.
- Nenhum fixture criado.
- Nenhum código implementado, alterado ou inspecionado.
- Nenhum teste, simulação, benchmark ou experimento executado.
- Nenhum resultado operacional observado, reproduzido ou validado.
- Nenhuma auditoria independente externa.
- Nenhum portão G1–G9 aprovado.
- P143-01 permanece **N2 — candidata documental em revisão**.

## 21. Preservação do histórico cumulativo

Este caderno é um novo registro documental e não altera, substitui, renumera ou apaga:
- Fórmulas 001–122;
- Cadernos Técnicos Experimentais 001–152;
- registros históricos anteriores do projeto.

O Caderno 153 não reescreve o Caderno 152. A matriz de resolução mantém a rastreabilidade entre crítica e resposta candidata.

## 22. Próxima etapa documental

**Caderno Técnico Experimental 154 — Revisão adversarial do contrato de propagação/invalidação e dos critérios de fechamento.**

A próxima etapa deverá procurar falhas nas próprias regras propostas neste Caderno 153, especialmente:
1. se os estados de propagação são mutuamente distinguíveis e operacionalmente interpretáveis;
2. se “concluída no escopo” pode ocultar um universo mal delimitado;
3. se a separação de universos lógico, execução, distribuição e externo é suficiente ou cria lacunas;
4. se a classificação de cobertura pode produzir percentuais enganosos;
5. se a retomada pode duplicar efeitos ou misturar gerações;
6. se a proveniência da decisão de impacto é circular;
7. se o mecanismo consegue reconhecer a própria falha retrospectivamente;
8. se as fichas G1–G9 são falsificáveis e não burocráticas;
9. se a política de retenção e privacidade torna a reavaliação impossível sem preservar dados indevidos;
10. se os 18 contraexemplos propostos são suficientes, enviesados ou redundantes.

Não criar fixtures, não implementar código e não executar testes sem autorização expressa do autor.

**Princípio final:** a propagação deve declarar não apenas o que alcançou, mas também o que não conseguiu observar, localizar, processar, confirmar ou retificar. Uma conclusão limitada e honesta é preferível a uma conclusão universal sem evidência.
