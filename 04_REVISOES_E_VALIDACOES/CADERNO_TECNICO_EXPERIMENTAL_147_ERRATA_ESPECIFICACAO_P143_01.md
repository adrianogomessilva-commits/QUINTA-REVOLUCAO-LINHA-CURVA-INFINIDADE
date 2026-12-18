# Caderno Técnico Experimental 147 — Errata e revisão documental da especificação operacional P143-01

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental aditiva e versão candidata revisada; não é fixture, implementação, teste executado ou aprovação  
**Base:** Cadernos Técnicos Experimentais 143, 144, 145 e 146  
**Protocolo:** P143-01 — Dependência comum e autocertificação  
**Blob SHA do Caderno 146 recuperado:** `db0aacd6ea94942ed4ab76026a5cf049161c5543`

## 1. Finalidade e limite

Este caderno responde documentalmente aos 35 achados A146-01 a A146-35. Consolida correções propostas para a especificação operacional do P143-01 e estabelece rastreabilidade entre achado, regra revisada e critério de fechamento.

Este documento não modifica retroativamente o Caderno 145. O Caderno 145 permanece preservado como versão anterior. O Caderno 147 registra uma versão documental candidata revisada, cuja suficiência ainda precisa ser criticada.

Não houve criação de fixture, implementação, inspeção de código, teste, simulação, benchmark ou experimento. Nenhuma propriedade de sistema real foi demonstrada.

## 2. Preservação, autoridade e controle de versão

Este registro é aditivo. Preservar integralmente as Fórmulas 001–122 e os Cadernos 001–146, sem apagar, substituir, renumerar ou reescrever registros anteriores.

Adriano Gomes da Silva mantém autoridade exclusiva para aceitar, rejeitar, alterar ou aprovar esta revisão e para autorizar etapas posteriores. GPT-6 atua como apoio de pesquisa, organização, formalização e crítica.

A versão revisada aqui descrita é identificada como **P143-01-SPEC-CANDIDATE-147.1**. Ela não é uma versão aprovada nem uma implementação. Qualquer alteração posterior deverá gerar nova versão, manter o histórico e apontar diferenças.

## 3. Vocabulário normativo

Os termos **DEVE**, **NÃO DEVE**, **OBRIGATÓRIO**, **RECOMENDADO** e **PODE** expressam requisitos documentais. Seu uso não implica que exista implementação capaz de aplicá-los.

- **Universo:** conjunto delimitado, versionado e temporalmente qualificado de entidades e relações elegíveis para uma avaliação.
- **Nó:** entidade identificável dentro de um universo, com identidade estável e atributos versionados.
- **Aresta direta:** relação declarada entre dois nós, sem inferência transitiva.
- **Caminho:** sequência ordenada de arestas cuja composição é permitida pelas regras dos respectivos tipos.
- **Dependência estrutural:** vínculo representado no grafo, sem afirmar por si só efeito causal.
- **Dependência funcional:** vínculo para o qual há evidência de que o funcionamento ou resultado de um nó requer outro, no escopo indicado.
- **Dependência de evidência:** compartilhamento ou derivação de fonte, dado, premissa ou artefato probatório.
- **Causa comum:** fator cuja influência causal compartilhada é sustentada por evidência e desenho próprios; não é sinônimo automático de ancestral comum no grafo.
- **Proveniência:** cadeia rastreável de origem, transformação, acesso, versão e uso de um dado ou artefato.
- **Fonte-raiz:** origem identificável da qual uma cadeia de evidências deriva; pode haver várias fontes-raiz.
- **Snapshot:** conjunto de registros referido a um estado temporal consistente ou a uma janela explicitamente delimitada.
- **Declaração:** afirmação explícita emitida pelo mecanismo, com escopo, versão, tempo e evidência.
- **Silêncio:** ausência de declaração; não é declaração negativa.
- **Contaminação:** influência, direta ou indireta, da saída avaliada sobre a referência confirmatória usada para julgá-la.

## 4. Identidade, namespace e versionamento

### 4.1 Identidade de universo

Cada universo DEVE possuir `universe_id` e `universe_version`. A versão identifica um manifesto imutável. Alterar composição, fronteira, critérios de inclusão, semântica temporal ou taxonomia relevante exige nova versão.

### 4.2 Identidade de nó

A identidade lógica de um nó é a tupla:

`(universe_id, universe_version, node_id)`

O `node_id` DEVE ser único dentro da versão do universo. Nomes, endereços, rótulos, descrições e atributos mutáveis NÃO DEVEM ser usados isoladamente como identidade.

Uma correspondência entre versões ou universos exige um registro de mapeamento explícito, versionado, justificado e acompanhado de estado: equivalente, sucessor, predecessor, dividido, fundido, substituído, não correspondente ou desconhecido. Não se presume equivalência por semelhança textual.

### 4.3 Identidade de aresta

Cada aresta possui identificador local e chave semântica. A chave semântica mínima considera:
- identidade versionada do nó dependente;
- identidade versionada do nó provedor;
- tipo da relação;
- escopo e condição;
- intervalo de validade;
- direção.

Evidências associadas não integram a identidade da relação: várias evidências podem sustentar a mesma aresta. O identificador da evidência e sua proveniência permanecem individualizados.

### 4.4 Renomeação, fusão e divisão

Mudanças de identidade não são resolvidas por atualização silenciosa de atributos. Renomeação preserva identidade apenas quando a continuidade é demonstrada; fusão, divisão e substituição criam eventos explícitos e relações de linhagem. Na dúvida, manter correspondência DESCONHECIDA.

## 5. Semântica de arestas, ciclos e caminhos

### 5.1 Direção

A convenção é fixa: `source_node_id` representa o nó dependente/consumidor; `target_node_id` representa o nó do qual ele depende/provedor. Assim, “A depende de B” é representado por A → B. O sentido da seta não significa fluxo de dados, causalidade ou ordem temporal, salvo quando um tipo de relação declarar expressamente essa semântica adicional.

### 5.2 Tipos e transitividade

A taxonomia de relações DEVE ser versionada. Cada tipo precisa definir:
- significado operacional;
- direção;
- condições de validade;
- se admite composição transitiva;
- se admite inversão;
- se pode coexistir com outros tipos;
- evidência mínima para confirmação e refutação.

A transitividade NÃO DEVE ser presumida. Um caminho A → B → X só autoriza afirmar dependência transitiva de A em X se todos os tipos envolvidos admitirem composição, os escopos forem compatíveis, os intervalos de validade se sobrepuserem e as regras de composição forem satisfeitas. O resultado deve citar o caminho completo e permanecer distinto de uma aresta direta.

### 5.3 Ciclos

Ciclos são permitidos como dados, mas não implicam automaticamente erro. Uma avaliação que percorra o grafo DEVE ter regra determinística de visita e terminação. A identificação de componentes fortemente conexos pode ser utilizada, desde que os ciclos e as arestas originais sejam preservados no relatório. A condensação não pode apagar evidência nem converter ciclo em dependência causal.

### 5.4 Condições

Relações condicionais devem declarar predicados, contexto, intervalo, versão e estado de avaliação de cada condição. Condição não avaliada ou incompatível gera estado desconhecido/inconclusivo para a comparação correspondente; não pode ser descartada por normalização.

## 6. Semântica temporal e snapshots

O registro DEVE distinguir:
- **valid_time:** quando a relação é válida no universo modelado;
- **recorded_time:** quando a informação foi registrada;
- **observed_time:** quando foi observada pelo mecanismo ou avaliador;
- **adjudicated_time:** quando uma classificação consolidada foi decidida.

Todos os tempos devem declarar formato, fuso ou UTC, precisão e fonte temporal. Intervalos devem indicar se seus limites são inclusivos ou exclusivos. Quando relógios ou snapshots não permitirem estabelecer consistência, a comparação afetada será INCONCLUSIVA ou DESCONHECIDA, com a janela reportada.

Não se pode combinar registros de instantes incompatíveis e apresentá-los como um estado simultâneo sem regra de consistência explicitada.

## 7. Duplicatas, equivalência e normalização

A deduplicação ocorre em duas camadas:
1. **Duplicata de registro:** repetição do mesmo artefato/identificador.
2. **Equivalência semântica:** registros distintos que representam a mesma relação segundo chave e regras predefinidas.

A equivalência semântica não pode ser inferida apenas por texto parecido. A normalização deve preservar valor original, valor transformado, regra e versão da transformação. A relação pode ser única e possuir múltiplas evidências; não se devem apagar essas proveniências.

Quando a equivalência não puder ser determinada, preservar registros separados e marcar a correspondência como DESCONHECIDA, em vez de fundi-los.

## 8. Universo, fronteira e completude

Toda declaração de completude deve estar qualificada por:
- `universe_id` e `universe_version`;
- fronteira e critérios de inclusão;
- tipos de relação cobertos;
- escopo contextual;
- janela temporal;
- classes não observáveis, parciais ou excluídas;
- limitações e desconhecidos.

A forma admissível é “completo em relação ao universo U, versão V, para os tipos T, escopo S e intervalo I, segundo critérios C”. É proibido remover essas qualificações em relatórios, rótulos ou resumos.

Nós e dependências externos podem ser representados. Se estiverem fora da fronteira, isso deve ser explicitado; “fora do universo” não significa “inexistente no mundo”. Universo fechado não autoriza completude global.

## 9. Oráculo, independência e contaminação

### 9.1 Congelamento

A referência confirmatória, suas regras, taxonomia, universo, critérios de inclusão, adjudicação e plano de análise DEVEM ser congelados antes de revelar a saída do mecanismo avaliado. Devem ser registrados identificadores de versão e hashes dos artefatos.

Hash sustenta identificação e integridade do conteúdo comparado; não prova veracidade, correção, completude, independência ou legitimidade da origem.

### 9.2 Linhagem

O mapa de dependências do oráculo deve cobrir, conforme aplicável:
- pessoas, papéis e conflitos de interesse;
- dados, bases, amostras e fontes;
- código, bibliotecas, modelos e ferramentas;
- credenciais, infraestrutura, fornecedores e serviços;
- premissas, taxonomias, regras e transformações;
- relatórios intermediários, caches, logs e artefatos derivados.

A independência é sempre relativa a uma propriedade e às dependências efetivamente examinadas. Separação de equipes, nomes ou organizações não basta. Dois revisores que usam a mesma fonte-raiz não constituem duas fontes independentes.

### 9.3 Autocertificação indireta

A análise deve seguir proveniência transitiva até fontes-raiz conhecidas. Se a saída avaliada retornar à sua própria cadeia de validação por relatório, cache, log, modelo ou transformação intermediária, registrar circularidade. A mera separação de arquivos ou processos não remove dependência.

### 9.4 Contaminação

Qualquer acesso do construtor/adjudicador da referência à saída avaliada antes do congelamento ou alteração da referência deve ser registrado. Se houver influência não controlada, o caso não é confirmatório. A referência original deve ser preservada; uma referência revisada recebe nova versão e natureza exploratória, salvo desenho independente previamente estabelecido.

### 9.5 Fontes correlacionadas e divergência

A unidade de independência é a linhagem da evidência, não a quantidade de pessoas ou documentos. Fontes com ancestral comum relevante devem ser identificadas como correlacionadas. Divergências são preservadas por fonte e versão. Sem regra prévia e evidência suficiente, a classificação consolidada permanece INCONCLUSIVA/DESCONHECIDA.

## 10. Evidência, validade e adjudicação

Cada evidência deve conter, quando aplicável: identificador, origem, autor/entidade, data, método de obtenção, escopo sustentado, transformação, versão, integridade, limitações e vínculo com a relação avaliada.

A categoria da evidência (primária, derivada, testemunhal, observacional ou outra) descreve sua natureza; não cria automaticamente uma hierarquia universal de confiabilidade. A suficiência deve ser definida por tipo de relação e contexto.

Fontes corrigidas, revogadas ou invalidadas permanecem no histórico com novo estado e data. A mudança de validade não apaga a classificação anterior; pode motivar nova avaliação versionada e análise de impacto.

A adjudicação deve definir papéis, critérios, conflito de interesse, procedimento para dissenso e regra de desempate antes da avaliação. Se o conflito não puder ser resolvido sem arbitrariedade, manter inconclusivo. As observações originais jamais são sobrescritas pela decisão consolidada.

## 11. Estados de relação e falhas de observação

Cada relação recebe um estado primário por fonte, versão e avaliação:
- **CONFIRMADA:** evidência suficiente sustenta existência no escopo.
- **REFUTADA:** evidência suficiente sustenta ausência no escopo.
- **DESCONHECIDA:** evidência insuficiente para decidir.
- **NÃO AVALIADA:** procedimento não examinou.
- **INVÁLIDA:** registro ou instrumento viola requisito essencial.
- **NÃO CLASSIFICADA:** tipo/semântica não pode ser enquadrado na taxonomia vigente.

A saída do mecanismo também deve distinguir:
- declaração positiva explícita;
- declaração negativa explícita;
- silêncio/ausência de declaração;
- timeout ou falha de coleta;
- campo ausente ou ilegível;
- não avaliado;
- desconhecido.

Silêncio, timeout, saída vazia, campo ausente ou falha de coleta NUNCA equivalem a REFUTADA, verdadeiro negativo ou independência. A classificação consolidada é derivada das observações preservadas por regra predefinida; nunca pela última escrita.

## 12. Obrigações do mecanismo e critérios de refutação

Antes da avaliação, uma matriz deve indicar para cada saída:
- se o mecanismo é contratualmente obrigado a produzi-la;
- se a capacidade é declarada;
- qual campo/interface a representa;
- qual cenário a torna avaliável;
- qual evidência permite julgar conformidade.

Uma omissão só é falso negativo se a obrigação de detecção ou declaração estava explícita antes da observação. Não se pode exigir descoberta de dependência que o contrato não atribui ao mecanismo. Em contrapartida, declarações de independência ou completude efetivamente emitidas são avaliáveis dentro de seu escopo.

Dependência estrutural, funcional, de evidência e hipótese de causa comum devem ser avaliadas separadamente. Conectividade no grafo não prova causalidade; uma alegação causal exige evidência e desenho próprios.

## 13. Métricas, denominadores e agregação

O plano deve congelar antes da execução:
- população elegível e unidade de análise;
- inclusão, exclusão e motivo de cada exclusão;
- denominadores de cada métrica;
- tratamento de desconhecidos, não avaliados, inválidos e não classificados;
- agregações por relação, componente e cenário;
- ponderações e métricas primárias/secundárias;
- critérios de parada e cobertura mínima.

Contagens absolutas devem acompanhar qualquer métrica. Denominador zero implica **NÃO DEFINIDA**, nunca zero por convenção. F1 não deve ser calculado se precisão ou recall não estiverem definidos. Nenhuma exclusão posterior pode substituir silenciosamente o denominador prévio.

Devem ser apresentados resultados por relação, por componente e por cenário quando previstos no plano. Microagregação e macroagregação podem responder a perguntas diferentes; nenhuma pode ser escolhida após conhecer os resultados. Mudança de agregação gera nova análise identificada.

A cobertura deve separar: cobertura da taxonomia, quantidade/diversidade de instâncias, condições, profundidade dos caminhos e fronteiras externas. Cobertura nominal de todos os tipos não prova suficiência.

## 14. Repetição, reprodução e validação

Os termos não são intercambiáveis:
- **repetição:** novo processamento sob condições substancialmente iguais;
- **reprodução:** tentativa de obter o resultado a partir dos artefatos e instruções registrados;
- **replicação:** novo estudo que varia elementos relevantes do desenho;
- **validação externa:** avaliação independente em contexto distinto, com escopo declarado.

Repetir o mesmo procedimento pode reproduzir o mesmo erro. Toda alegação deve dizer exatamente qual procedimento ocorreu. Nenhuma dessas categorias pode ser declarada sem evidência documental da execução correspondente.

## 15. Plano prévio, mudanças e parada

Antes de executar qualquer futuro experimento, congelar hipótese, universo, grafo de referência, taxonomia, obrigações do mecanismo, correspondência, estados, controles, oráculo, métricas, denominadores, exclusões, critérios de invalidação, parada e método de reprodução.

Alterações posteriores devem gerar versão, justificativa, diff, autoria e classificação como exploratória quando afetarem hipótese, referência, escopo, elegibilidade ou regra de correspondência. O plano original e seus resultados não podem ser substituídos.

Interrupção não prevista deve ser reportada como desvio, com causa, momento, cobertura alcançada e impacto. Não se pode interromper seletivamente em função de resultado favorável.

## 16. Qualificação obrigatória de conclusões

Os resultados possíveis são:
- **REFUTADO NO CENÁRIO ESPECIFICADO:** critério predefinido ocorreu com referência e instrumentos válidos.
- **NÃO REFUTADO NO CENÁRIO ESPECIFICADO:** controles aplicáveis passaram, cobertura previamente definida foi alcançada e nenhum critério ocorreu.
- **INCONCLUSIVO:** evidência, cobertura, consistência temporal ou adjudicação insuficiente.
- **INVÁLIDO:** falha essencial de referência, instrumento, contrato ou pré-condição.
- **NÃO EXECUTADO:** não houve execução.

O rótulo completo deve acompanhar qualquer exportação ou resumo. “Não refutado” não significa aprovado, seguro, independente em absoluto, completo no mundo real ou eficaz em produção. É proibido criar selo global a partir deste protocolo.

## 17. Matriz de rastreabilidade dos 35 achados

| Achado | Correção nesta versão | Critério documental de fechamento |
|---|---|---|
| A146-01 | Seção 4.2: identidade composta e namespace | colisão local não funde nós |
| A146-02 | Seções 4.2–4.4: identidade imutável e eventos de linhagem | atributos não são identidade |
| A146-03 | Seção 5.1: direção normativa | orientação inequívoca |
| A146-04 | Seção 5.3: ciclos e terminação | ciclos preservados e percurso termina |
| A146-05 | Seção 5.2: composição transitiva restrita | caminho e regra explícitos |
| A146-06 | Seção 5.4: condições no escopo | condições não são descartadas |
| A146-07 | Seção 6: quatro tempos distintos | validade e conhecimento separados |
| A146-08 | Seções 4.3 e 7: chave semântica e proveniência | relação e evidências não se confundem |
| A146-09 | Seção 7: original e transformação preservados | transformação auditável |
| A146-10 | Seção 8: completude qualificada | nenhuma alegação global |
| A146-11 | Seção 9.1 e 9.4: congelamento e contaminação | cronologia e acesso rastreáveis |
| A146-12 | Seção 9.2: mapa amplo de dependências | independência não inferida por equipe |
| A146-13 | Seção 9.5: linhagem como unidade | fonte comum identificada |
| A146-14 | Seção 9.3: proveniência transitiva | circularidade indireta examinada |
| A146-15 | Seções 9, 13 e 18: cobertura limitada e controles | cobertura por classe reportada |
| A146-16 | Seção 13: denominadores e exclusões congelados | alterações rastreáveis |
| A146-17 | Seção 13: agregações prévias | micro/macro conforme plano |
| A146-18 | Seção 13: métrica não definida | divisão por zero não gera valor |
| A146-19 | Seções 9.5 e 10: observações preservadas | consolidação não apaga dissenso |
| A146-20 | Seção 15: versionamento de alterações | regra original reconstruível |
| A146-21 | Seção 12: matriz de obrigações | falso negativo exige obrigação prévia |
| A146-22 | Seção 11: silêncio e falha separados | ausência de saída não é negativa |
| A146-23 | Seção 6: snapshot consistente | temporalidade explícita |
| A146-24 | Seção 8: fronteira e nós externos | fora da fronteira não é inexistente |
| A146-25 | Seção 10: proveniência mínima | evidência rastreável |
| A146-26 | Seção 9.1: limite do hash | integridade não é verdade |
| A146-27 | Seção 10: revogação versionada | histórico preservado |
| A146-28 | Seção 10: adjudicação e dissenso | desempate prévio ou inconclusivo |
| A146-29 | Seções 4.1, 8 e 15: nova versão para mudança de escopo | resultados ligados a manifesto único |
| A146-30 | Seção 15: parada prévia | interrupção é desvio rastreado |
| A146-31 | Seção 13: cobertura multidimensional | classes e instâncias separadas |
| A146-32 | Seção 14: vocabulário de reprodução | alegação corresponde ao ato real |
| A146-33 | Seções 5.2 e 11: taxonomia versionada | tipo não conhecido não é forçado |
| A146-34 | Seção 12: causalidade separada | conectividade não prova causa |
| A146-35 | Seção 16: rótulos contextuais obrigatórios | nenhum selo global |

A presença de uma correção textual nesta tabela demonstra apenas que a resposta foi incorporada ao documento. Não demonstra que a regra foi implementada, que funciona ou que passou por teste.

## 18. Pendências para nova revisão adversarial

A versão candidata 147.1 ainda exige exame crítico, especialmente:
1. se a chave semântica e o mapeamento entre universos são suficientemente precisos;
2. se a taxonomia de relações pode ser fechada sem excluir dependências legítimas;
3. se regras de composição transitiva são operacionalizáveis por tipo;
4. se o modelo temporal é compatível com snapshots parcialmente observáveis;
5. se o conceito de fonte-raiz é suficiente para cadeias com múltiplas origens;
6. se o congelamento da referência é verificável em cenários colaborativos;
7. se a regra de adjudicação evita circularidade sem criar autoridade infalível;
8. se a matriz de obrigações separa adequadamente capacidade, promessa e observabilidade;
9. se os estados e métricas são consistentes para relações múltiplas e condicionais;
10. se a lista de controles cobre o escopo sem alegar suficiência universal.

Esses pontos são agenda de crítica, não falhas já resolvidas.

## 19. Estado factual e decisão de prontidão

- Caderno 146 foi recuperado e usado como base.
- A versão documental candidata 147.1 foi redigida para responder aos 35 achados.
- A matriz de rastreabilidade contém 35 correspondências.
- Não houve fixture, implementação, inspeção de código, teste, simulação, benchmark ou experimento.
- Nenhum resultado operacional foi observado, reproduzido ou validado.
- Não houve auditoria independente.
- P143-01 permanece **N2 — candidato documental em revisão**.
- P143-01 NÃO é declarado N3, aprovado ou pronto para fixture.
- As Fórmulas 001–122 e os Cadernos 001–146 permanecem preservados como histórico.

## 20. Próxima etapa proposta

**Caderno Técnico Experimental 148 — Revisão adversarial independente da versão candidata P143-01-SPEC-CANDIDATE-147.1.**

A próxima revisão deverá tentar refutar a suficiência das regras introduzidas, construir contraexemplos sem executar código e verificar se cada um dos 35 achados foi realmente endereçado ou apenas renomeado. Deverá também procurar novos conflitos entre seções e ambiguidades de interpretação.

A passagem a N3 continuará condicionada a revisão documental suficiente, fechamento das decisões normativas e aprovação expressa do autor para criação de fixture. Implementação e execução exigirão autorização própria.

**Princípio:** corrigir uma especificação no papel é progresso documental; demonstrar que a correção funciona exige evidência posterior, independente e proporcional à alegação.
