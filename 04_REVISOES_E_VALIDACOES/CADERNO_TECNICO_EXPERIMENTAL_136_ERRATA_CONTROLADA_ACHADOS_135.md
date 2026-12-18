# Caderno Técnico Experimental 136 — Errata controlada dos achados A135

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental candidata; não constitui aprovação autoral, implementação, teste, auditoria independente ou validação operacional  
**Documento de origem:** Caderno Técnico Experimental 135 — Revisão adversarial integrada do Caderno 134  
**Path de origem:** `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_135_REVISAO_ADVERSARIAL_CADERNO_134.md`  
**Blob SHA de origem:** `582b2661f1cc27957e895239db8d571844b8b453`  
**Comprimento recuperado da origem:** 34.108 caracteres

## 1. Objetivo, escopo e método

Este caderno responde individualmente aos achados A135-01 a A135-10. Seu objetivo é transformar as lacunas adversariais em contratos, invariantes, casos-limite e critérios de saída candidatos, sem presumir que uma formulação documental resolva o problema em execução.

A errata distingue:
- **proposta documental:** regra ou estrutura candidata descrita neste caderno;
- **decisão autoral:** aprovação, rejeição, alteração ou adiamento pelo criador;
- **implementação:** materialização em código, configuração, processo ou arquitetura;
- **teste executado:** execução observável de procedimento previamente definido;
- **validação:** evidência adequada à propriedade alegada;
- **auditoria independente:** exame por agente independente, com escopo e método próprios.

Nenhuma das quatro últimas atividades é declarada realizada por este documento.

## 2. Princípios de interpretação

1. Universo declarado não equivale a universo completo.
2. Ausência de dependência conhecida não prova independência.
3. Resultado numérico não prova propriedade matemática.
4. Emergência não cria autoridade ilimitada.
5. Percentual não elimina incerteza do denominador.
6. Registro temporal não resolve sozinho identidade ou significado do evento.
7. Fronteira de linhagem precisa ser adequada à finalidade da alegação.
8. Aceitação externa não equivale a execução ou efeito final.
9. Proveniência não é sinônimo de qualidade epistemológica.
10. Registro de conflito não autoriza inventar precedência normativa.

**Regra transversal:** quando a suficiência do próprio método de avaliação estiver em dúvida, o resultado permitido é “não avaliável”, “indeterminado”, “parcial” ou “bloqueado”, conforme o caso. Não se deve converter desconhecido em zero, falso, ausência ou aprovação.

## 3. E136-01 — Descoberta do universo e contestação do inventário

**Achado respondido:** A135-01 — Inventário completo apenas em relação a universo possivelmente incompleto.  
**Prioridade herdada:** P0.  
**Estado do achado original:** ABERTO.

### 3.1 Objetivo

Impedir que a cobertura integral de um manifesto limitado seja apresentada como completude do sistema real. A proposta separa o universo pretendido, declarado, observado, inferido, potencial e não observável.

### 3.2 Contrato candidato

Cada inventário deve declarar:
- finalidade e fronteira da alegação;
- método de descoberta e versão;
- fontes de descoberta e respectivos limites;
- período, ambiente e condições da observação;
- componentes diretamente observados;
- componentes declarados por terceiros;
- componentes inferidos e fundamento da inferência;
- dependências dinâmicas, remotas, transitivas e mutáveis;
- componentes inacessíveis ou não verificáveis;
- discrepâncias entre manifesto, observação e declaração externa;
- responsável pela consolidação e contestação.

Cada item recebe uma classe epistemológica, no mínimo: **observado**, **declarado**, **inferido**, **potencial**, **não observável** ou **contestado**. A classe não deve ser confundida com nível de confiança nem com relevância material.

O inventário deve manter snapshots versionados. Mudança de ambiente, configuração, fornecedor, dependência, carregamento dinâmico ou finalidade pode exigir nova descoberta e nova avaliação.

### 3.3 Invariantes candidatos

- I136-01a: “100% dos itens enumerados” só pode significar cobertura do universo enumerado e versionado.
- I136-01b: nenhuma conclusão global pode ser derivada apenas da completude interna do manifesto.
- I136-01c: itens desconhecidos ou não observáveis não podem ser silenciosamente descartados.
- I136-01d: discrepâncias e exclusões permanecem rastreáveis.
- I136-01e: a alegação publicada deve explicitar o limite de descoberta.

### 3.4 Casos-limite

- biblioteca carregada dinamicamente após o snapshot;
- serviço remoto alterado sem aviso;
- firmware ou microcódigo inacessível;
- dependência transitiva não declarada pelo fornecedor;
- componente presente apenas em condição rara;
- inventário completo em ambiente de teste, mas diferente do ambiente de produção;
- duas ferramentas de descoberta com resultados divergentes;
- item desconhecido cuja materialidade só se torna evidente após incidente.

### 3.5 Critérios de saída mensuráveis

A proposta só poderá ser reavaliada para aprovação técnica quando:
1. existir taxonomia versionada dos universos e classes de item;
2. cada inventário possuir método, ambiente, janela e limitações identificados;
3. forem definidos pelo menos dois mecanismos complementares de descoberta quando tecnicamente aplicáveis, sem presumir independência entre eles;
4. discrepâncias entre declaração e observação forem registradas e reconciliadas ou mantidas abertas;
5. cenários de dependência dinâmica, remota, mutável e omitida tiverem resultados esperados especificados;
6. a linguagem de cobertura distinguir explicitamente cobertura interna, cobertura observada e completude não demonstrada.

**Tradeoffs reservados ao autor:** custo e profundidade da descoberta; quais fontes são admissíveis; quando uma dependência é material; limiar de suficiência para cada finalidade; tratamento de serviços proprietários não inspecionáveis.

## 4. E136-02 — Suficiência de independência, correlação residual e não avaliabilidade

**Achado respondido:** A135-02 — Independência sem regra de suficiência nem limite de correlação residual.  
**Prioridade herdada:** P0.  
**Estado do achado original:** ABERTO.

### 4.1 Objetivo

Evitar que diversidade nominal de observadores, fontes ou canais seja tratada como independência suficiente sem exame das causas comuns, dependências latentes e ameaças relevantes.

### 4.2 Contrato candidato

A avaliação deve ser relativa a uma **ameaça**, uma **alegação**, uma **janela temporal** e uma **consequência de erro** previamente delimitadas. Para cada observador, fonte ou canal, registrar:
- identidade e papel;
- controle administrativo, técnico, financeiro e jurisdicional conhecido;
- infraestrutura, credenciais, bibliotecas, fornecedores e dados compartilhados;
- dependências diretas, indiretas e causas comuns plausíveis;
- método de observação e possibilidade de manipulação;
- evidência que sustenta a independência alegada;
- limitações, lacunas e grau de confiança da própria avaliação.

A matriz ameaça × observador × elo × dependência × evidência × limitação deve preservar relações desconhecidas. A ausência de uma ligação identificada não pode ser codificada como prova de independência.

A suficiência deve ser definida por classe de alegação e consequência. Não se propõe um limiar universal ou score agregado obrigatório. Quando a evidência não permite avaliar dependência relevante, o estado será **independência não avaliável**.

### 4.3 Invariantes candidatos

- I136-02a: independência é sempre relativa à ameaça e à alegação.
- I136-02b: fontes distintas podem compartilhar causa comum.
- I136-02c: ausência de aresta conhecida não equivale a independência comprovada.
- I136-02d: o critério de suficiência deve ser fixado antes de conhecer o resultado, salvo revisão justificada e registrada.
- I136-02e: correlação residual material não resolvida impede conclusão mais forte que a evidência.
- I136-02f: a avaliação de independência também possui proveniência e limitações próprias.

### 4.4 Casos-limite

- dois observadores independentes que usam o mesmo fornecedor de identidade;
- fontes distintas que reproduzem um comunicado original único;
- observadores em jurisdições diferentes, mas sob a mesma infraestrutura;
- dependência latente descoberta depois da conclusão;
- causa comum temporária durante uma janela crítica;
- independência técnica, mas dependência econômica ou institucional;
- ameaça desconhecida ou mal delimitada;
- avaliador da independência subordinado a uma das entidades avaliadas.

### 4.5 Critérios de saída mensuráveis

1. catálogo de ameaças e classes de alegação definido;
2. critérios de criticidade e dependência documentados antes da avaliação;
3. matriz de dependências preenchida com evidência e limitações;
4. regra explícita para correlação residual e não avaliabilidade;
5. método de revisão quando nova dependência é descoberta;
6. cenários de causa comum oculta, dependência indireta e fonte derivada incluídos no plano de teste;
7. nenhuma conclusão de independência baseada exclusivamente na quantidade de fontes.

**Tradeoffs reservados ao autor:** número e diversidade de observadores; critérios quantitativos ou qualitativos por classe; tolerância a dependências residuais; custos de obtenção de evidência independente.

## 5. E136-03 — Separação entre propriedade matemática, resultado numérico e observação operacional

**Achado respondido:** A135-03 — Mistura de convergência matemática, resultado numérico e observação operacional.  
**Prioridade herdada:** P0.  
**Estado do achado original:** ABERTO.

### 5.1 Objetivo

Impedir que estabilidade observada, pequena variação numérica ou interrupção por limite sejam apresentadas como prova de convergência matemática.

### 5.2 Contrato candidato

Toda alegação deve declarar qual camada está sendo examinada:

**Camada M — propriedade matemática**
- domínio e estrutura matemática;
- operador e condições de definição;
- hipóteses;
- métrica, ordem ou topologia aplicável;
- propriedade pretendida: convergência, ponto fixo, estabilidade, contração, monotonicidade ou outra;
- demonstração ou argumento formal apropriado.

**Camada N — resultado numérico**
- representação finita;
- precisão e arredondamento;
- tolerância e orçamento de erro;
- algoritmo, versão e parâmetros;
- critério de parada;
- tratamento de overflow, underflow, NaN, saturação e erro acumulado.

**Camada O — observação operacional**
- ambiente, período e amostragem;
- ruído e incerteza de medição;
- mudanças do operador ou do ambiente;
- estados observados, interrupções e eventos externos;
- limites de extrapolação temporal.

Os estados “convergiu matematicamente”, “aproximou numericamente”, “permaneceu dentro da tolerância observada”, “estável no intervalo observado”, “quiescente no escopo observado”, “divergiu”, “entrou em ciclo”, “interrompido por limite” e “não avaliável” devem ter predicados distintos. Não se deve assumir equivalência ou implicação sem demonstração.

### 5.3 Invariantes candidatos

- I136-03a: uma observação finita não prova, sozinha, convergência assintótica.
- I136-03b: resultado numérico não substitui prova matemática.
- I136-03c: interrupção por limite não é convergência.
- I136-03d: operador parcial, variável ou não determinístico exige contrato específico.
- I136-03e: tolerância deve ser ligada à métrica, precisão e erro de medição.
- I136-03f: mudança de domínio ou operador invalida conclusões que dependam da configuração anterior, conforme regra explícita.

### 5.4 Casos-limite

- sequência aparentemente estável que diverge depois da janela;
- ciclo de período maior que a janela de observação;
- operador que muda entre iterações;
- função parcialmente definida;
- erro numérico menor que a tolerância, mas erro de modelo desconhecido;
- ruído que mascara divergência;
- múltiplos pontos fixos;
- resultado dependente da ordem de execução;
- impossibilidade de decidir igualdade exata no domínio escolhido.

### 5.5 Critérios de saída mensuráveis

1. glossário formal de estados e predicados;
2. tabela de sobreposição, exclusão e precedência entre estados;
3. contrato do operador, domínio, métrica e tolerância;
4. orçamento de erro separado por fonte;
5. regra para operador mutável, parcial ou não determinístico;
6. demonstração adequada para cada alegação matemática, ou reclassificação explícita como observação/resultado numérico;
7. plano de teste contendo ciclo, divergência tardia, precisão finita, ruído e interrupção por limite.

**Tradeoffs reservados ao autor:** quais propriedades matemáticas são centrais; formalismo exigido; tolerâncias aceitáveis; custo computacional; limites de observação; uso de métodos aproximativos.

## 6. E136-04 — Contestação de autoridade, regra de emergência e poderes provisórios

**Achado respondido:** A135-04 — Governança circular e disputa sobre a própria regra de emergência.  
**Prioridade herdada:** P0.  
**Estado do achado original:** ABERTO.

### 6.1 Objetivo

Distinguir contestação da autoridade, da regra, da evidência e do canal, evitando que uma autoridade contestada controle sozinha o procedimento que decide sua própria legitimidade.

### 6.2 Contrato candidato

Cada contestação deve ser um objeto independente, com:
- tipo de contestação;
- objeto e escopo;
- alegação e evidências apresentadas;
- autor da contestação e sua legitimidade processual;
- autoridade decisória prevista;
- conflitos de interesse conhecidos;
- medidas provisórias possíveis;
- prazo, condição de expiração e revisão;
- resultado, dissenso e fundamento.

Tipos mínimos:
1. contestação de autoridade;
2. contestação da regra de emergência;
3. contestação da autenticidade ou suficiência da evidência;
4. contestação do canal de comunicação;
5. contestação da composição do quórum;
6. contestação da própria decisão de recuperação.

Quando não houver autoridade confiável suficiente, o sistema deve preservar evidências, limitar ações de alto impacto e declarar impasse, salvo procedimento de contingência previamente aprovado. A contingência não pode criar poder permanente por omissão.

### 6.3 Invariantes candidatos

- I136-04a: emergência não concede autoridade ilimitada.
- I136-04b: poderes provisórios possuem escopo, prazo e condição de expiração.
- I136-04c: ausência de quórum não equivale a aprovação.
- I136-04d: a autoridade contestada não pode ser a única fonte de validação da própria autoridade.
- I136-04e: preservar evidência não significa bloquear indefinidamente toda recuperação.
- I136-04f: decisão provisória deve ser revisável e deixar trilha de dissenso.

### 6.4 Casos-limite

- autoridade e regra contestadas simultaneamente;
- quórum capturado ou parcialmente inacessível;
- declaração maliciosa de emergência;
- ausência de raiz de confiança disponível;
- canal primário comprometido e canal alternativo contestado;
- medidas urgentes com efeitos irreversíveis;
- contestação repetitiva usada para impedir toda decisão;
- poderes provisórios que não expiram por falha de relógio ou comunicação.

### 6.5 Critérios de saída mensuráveis

1. taxonomia de contestações aprovada;
2. matriz de competência e conflito de interesse definida;
3. poderes provisórios com escopo, duração, expiração e revisão;
4. procedimento de impasse e dissenso especificado;
5. regras de preservação de evidência e contenção de efeitos irreversíveis;
6. cenários de emergência falsa, quórum capturado e autoridade sem raiz confiável descritos;
7. decisão normativa explícita do autor antes de qualquer implementação.

**Tradeoffs reservados ao autor:** autoridade final; composição e quórum; prazos; medidas emergenciais; equilíbrio entre continuidade, contenção e reversibilidade.

## 7. E136-05 — Seleção do universo, denominador, sensibilidade e precisão publicável

**Achado respondido:** A135-05 — Escolha do denominador e falsa precisão.  
**Prioridade herdada:** P1.  
**Estado do achado original:** ABERTO.

### 7.1 Objetivo

Evitar seleção oportunista de denominador e apresentação de precisão incompatível com a incerteza do universo.

### 7.2 Contrato candidato

Toda métrica de cobertura deve registrar:
- finalidade e população-alvo;
- unidade de contagem;
- universo de referência e versão;
- regra de inclusão e exclusão;
- alternativas plausíveis de universo;
- método de enumeração, amostragem ou estimação;
- duplicatas, omissões e dados ausentes;
- numerador e denominador com proveniência;
- intervalo ou incerteza aplicável;
- sensibilidade do resultado a escolhas alternativas;
- regra de arredondamento e publicação.

Mudança de universo entre períodos deve ser identificada como quebra de comparabilidade, salvo procedimento explícito de reconciliação. Se o denominador não puder ser determinado com qualidade suficiente, o resultado deve ser intervalo, estimativa rotulada ou não calculável — não um percentual pontual artificialmente preciso.

### 7.3 Invariantes candidatos

- I136-05a: universo e denominador são versionados.
- I136-05b: exclusões são justificadas e auditáveis.
- I136-05c: alternativas plausíveis não são ocultadas quando alteram materialmente a conclusão.
- I136-05d: casas decimais não podem exceder a precisão sustentada.
- I136-05e: cobertura observada, estimada e inferida são rotuladas separadamente.
- I136-05f: comparações temporais expõem alterações de definição.

### 7.4 Casos-limite

- duas definições legítimas de população-alvo produzem resultados distintos;
- amostra não probabilística apresentada como representativa;
- duplicatas em fontes com identificadores diferentes;
- universo mutável durante a coleta;
- itens não observáveis;
- denominador estimado com intervalo amplo;
- exclusão retroativa que melhora artificialmente a taxa;
- comparações entre períodos com taxonomias incompatíveis.

### 7.5 Critérios de saída mensuráveis

1. registro de escolha do universo completo e versionado;
2. numerador e denominador reproduzíveis dentro do escopo declarado;
3. análise de sensibilidade para alternativas plausíveis;
4. regra documentada para percentual, intervalo, estimativa ou não calculável;
5. precisão publicada coerente com incerteza e método;
6. mudanças de universo explicitadas nas comparações;
7. teste de seleção adversarial do denominador incluído no plano.

**Tradeoffs reservados ao autor:** universo de referência; unidade; margem de incerteza; frequência de atualização; política de arredondamento e publicação.

## 8. E136-06 — Identidade do evento, observações temporais e resolução de versões concorrentes

**Achado respondido:** A135-06 — Identidade de evento e conflitos temporais.  
**Prioridade herdada:** P1.  
**Estado do achado original:** ABERTO.

### 8.1 Objetivo

Separar a identidade do evento de suas observações, interpretações temporais e decisões de resolução, sem apagar versões concorrentes.

### 8.2 Contrato candidato

Um evento deve possuir identificador estável dentro do escopo definido, mas a atribuição de duas observações ao mesmo evento é uma decisão fundamentada, não uma consequência automática de semelhança textual.

Registrar separadamente:
- identidade candidata do evento;
- observação e fonte;
- intervalo temporal informado;
- precisão e granularidade;
- fuso, calendário e relógio;
- tempo de validade e tempo de conhecimento;
- interpretação adotada;
- relação de equivalência, sobreposição, causalidade ou distinção;
- correção factual, contestação ou reinterpretação;
- política e versão usadas na resolução.

Quando não houver evidência suficiente para unificar observações, preservar entidades concorrentes e a relação “possivelmente mesmo evento”. Uma nova interpretação não apaga a interpretação anterior; ela cria versão e fundamento.

### 8.3 Invariantes candidatos

- I136-06a: identidade de evento não é inferida apenas de proximidade temporal ou semelhança.
- I136-06b: correção, contestação e reinterpretação são operações distintas.
- I136-06c: conflitos preservam fontes e versões concorrentes.
- I136-06d: toda consulta temporal identifica política e corte utilizados.
- I136-06e: precisão aparente não desempata fontes incompatíveis.
- I136-06f: granularidade incerta permanece intervalo ou indeterminada.

### 8.4 Casos-limite

- duas fontes descrevem eventos distintos como um só;
- uma fonte divide em dois eventos o que outra considera um único evento;
- horário local ambíguo por mudança de fuso;
- evento sem instante exato, apenas intervalo;
- relógios dessincronizados;
- correção posterior da fonte original;
- reinterpretação motivada por evidência nova;
- evento contínuo com início e fim disputados.

### 8.5 Critérios de saída mensuráveis

1. modelo de identidade e equivalência versionado;
2. tipos de correção, contestação e reinterpretação formalmente distintos;
3. preservação de versões concorrentes;
4. política temporal identificável em toda consulta;
5. testes de duplicidade, sobreposição, intervalo incerto e conflito de identidade;
6. regra para reabrir resoluções diante de evidência nova;
7. nenhuma resolução automática baseada exclusivamente na maior precisão de timestamp.

**Tradeoffs reservados ao autor:** granularidade mínima; critérios de equivalência; autoridade para resolver conflitos; política de retenção de versões e reabertura.

## 9. E136-07 — Adequação da fronteira de linhagem à finalidade da alegação

**Achado respondido:** A135-07 — Fronteira de linhagem sem suficiência vinculada à finalidade.  
**Prioridade herdada:** P1.  
**Estado do achado original:** ABERTO.

### 9.1 Objetivo

Impedir que uma fronteira estreita seja escolhida para produzir fechamento formal enquanto exclui destinos, terceiros ou efeitos materialmente relevantes.

### 9.2 Contrato candidato

Toda alegação de linhagem deve declarar:
- finalidade;
- dados, decisões ou efeitos cobertos;
- tipos de destino possíveis;
- atores e suboperadores envolvidos;
- fronteira incluída e justificativa;
- exclusões e respectivos fundamentos;
- destinos descobertos, declarados, inferidos e desconhecidos;
- capacidade de verificação;
- consequências de omissão;
- gatilhos de reabertura.

O teste de adequação deve perguntar se a fronteira cobre os caminhos necessários para sustentar aquela alegação específica. A resposta pode ser “adequada para alegação limitada”, “inadequada” ou “não avaliável”. Não se presume fechamento global.

### 9.3 Invariantes candidatos

- I136-07a: fronteira é vinculada à finalidade, não escolhida apenas por conveniência.
- I136-07b: exclusões materiais são explícitas.
- I136-07c: terceiro não verificável não é tratado como destino inexistente.
- I136-07d: conclusão não excede o escopo verificado.
- I136-07e: descoberta tardia material reabre a avaliação.
- I136-07f: impossibilidade de verificar é estado próprio, não evidência de conformidade.

### 9.4 Casos-limite

- suboperador relevante omitido do contrato principal;
- cópia derivada em sistema de backup não enumerado;
- exportação manual fora do fluxo instrumentado;
- destino externo tecnicamente inacessível;
- finalidade alterada após fechamento;
- terceiro substituído sem atualização do inventário;
- dado transformado que mantém possibilidade de reidentificação;
- destino conhecido, mas sem evidência confiável de exclusão ou retenção.

### 9.5 Critérios de saída mensuráveis

1. finalidade e alegação explicitadas;
2. fronteira e exclusões justificadas;
3. destinos e terceiros classificados por evidência e controle;
4. avaliação de materialidade das exclusões registrada;
5. gatilhos de reabertura definidos;
6. revisão adversarial da fronteira realizada documentalmente;
7. linguagem de conclusão proporcional às áreas observadas e não observadas.

**Tradeoffs reservados ao autor:** extensão da fronteira; materialidade; tratamento de terceiros; retenção de evidências; limite entre conclusão útil e conclusão excessivamente restrita.

## 10. E136-08 — Recibos tipados, autoridade externa e efeitos não observáveis

**Achado respondido:** A135-08 — Autoridade e observabilidade de efeitos externos.  
**Prioridade herdada:** P1.  
**Estado do achado original:** ABERTO.

### 10.1 Objetivo

Evitar que aceitação, enfileiramento ou confirmação emitida por um provedor seja confundida com execução, persistência ou efeito final.

### 10.2 Contrato candidato

Cada integração deve declarar um catálogo de recibos com:
- emissor e autoridade alegada;
- autenticidade e mecanismo de verificação;
- identificador de operação;
- escopo e objeto confirmado;
- estado semântico: recebido, aceito, enfileirado, iniciado, executado, persistido, liquidado, rejeitado, compensado ou desconhecido;
- instante e fonte temporal;
- validade, expiração e possibilidade de revogação;
- evidência complementar;
- limitações e possibilidade de contestação.

O sistema deve distinguir três planos:
1. **estado local:** o que o próprio sistema registrou ou executou;
2. **estado informado externamente:** o que o provedor declarou;
3. **estado independentemente observado:** o que evidência separada sustenta.

Timeout não significa ausência de efeito. Recibo de aceitação não significa efeito final. Para efeito não consultável, usar estado indeterminado e política de contenção/reconciliação previamente aprovada.

Compensação é uma operação nova, com autorização, identidade, idempotência e trilha próprias; não é apagamento histórico do efeito original.

### 10.3 Invariantes candidatos

- I136-08a: recibos são tipados e semanticamente delimitados.
- I136-08b: aceitação não implica execução.
- I136-08c: execução não implica necessariamente persistência ou liquidação.
- I136-08d: timeout não prova ausência de efeito.
- I136-08e: estado externo não verificável permanece indeterminado.
- I136-08f: compensação não apaga o evento original e requer autorização adequada.
- I136-08g: evidências contraditórias não são resolvidas apenas pela autoridade do emissor contestado.

### 10.4 Casos-limite

- recibo assinado que confirma apenas enfileiramento;
- recibo duplicado ou tardio;
- provedor declara sucesso, consulta independente indica falha;
- operação executada, mas resposta perdida;
- efeito irreversível sem API de consulta;
- compensação repetida por duas rotinas concorrentes;
- provedor comprometido ou chave revogada;
- divergência entre liquidação e registro local.

### 10.5 Critérios de saída mensuráveis

1. catálogo de recibos por integração;
2. semântica de cada estado documentada e testável;
3. emissor, autenticidade, validade e autoridade identificados;
4. reconciliação e tratamento de contradição definidos;
5. estado indeterminado disponível para efeitos não observáveis;
6. compensação com autorização e idempotência próprias;
7. cenários de recibo falso, tardio, duplicado e contraditório incluídos no plano;
8. nenhum estado “concluído” emitido com base apenas em aceitação.

**Tradeoffs reservados ao autor:** nível de evidência independente exigido; integrações críticas; política de compensação; tolerância a estados indeterminados; limites de automação.

## 11. E136-09 — Qualidade epistemológica por alegação, sem score único de verdade

**Achado respondido:** A135-09 — Proveniência não basta para qualidade, autenticidade e dependência epistemológica.  
**Prioridade herdada:** P1.  
**Estado do achado original:** ABERTO.

### 11.1 Objetivo

Separar rastreabilidade de origem da avaliação da qualidade da evidência e evitar que uma pontuação agregada esconda fragilidades ou contradições.

### 11.2 Contrato candidato

A avaliação deve ser específica à alegação e considerar, quando aplicável:
- autenticidade e integridade;
- competência e posição epistêmica da fonte;
- método de obtenção;
- adequação do método à alegação;
- atualidade e janela de validade;
- representatividade e cobertura;
- conflitos de interesse e incentivos;
- independência e dependências comuns;
- transformações, filtros e perdas;
- replicabilidade ou possibilidade de contestação;
- limitações, contradições e erros conhecidos.

Cada dimensão deve possuir justificativa e evidência. Dimensões não aplicáveis devem ser identificadas como tais, não convertidas em nota neutra. Uma síntese pode ser produzida apenas se conservar decomposição, incerteza e divergência; não deve ser apresentada como verdade objetiva.

### 11.3 Invariantes candidatos

- I136-09a: proveniência e qualidade epistemológica são dimensões separadas.
- I136-09b: autenticidade não implica competência nem método adequado.
- I136-09c: independência não implica correção.
- I136-09d: avaliação é relativa à alegação.
- I136-09e: contradições materiais permanecem visíveis.
- I136-09f: score agregado, se futuramente autorizado, não substitui a decomposição nem elimina incerteza.
- I136-09g: transformação de evidência mantém sua própria linhagem e possibilidade de erro.

### 11.4 Casos-limite

- documento autêntico produzido por método fraco;
- fonte competente com conflito de interesse;
- fontes independentes que compartilham erro metodológico;
- fonte primária adequada para fato estreito, mas inadequada para inferência ampla;
- dado atual com baixa representatividade;
- tradução ou resumo que altera nuance;
- modelo automatizado que seleciona evidências adaptativamente;
- múltiplas fontes derivadas de um único documento original.

### 11.5 Critérios de saída mensuráveis

1. dimensões de qualidade definidas por classe de alegação;
2. avaliação documentada por alegação e fonte;
3. autenticidade, competência, método, atualidade e independência separados;
4. conflitos de interesse e transformações rastreados;
5. contradições e limitações mantidas no resultado;
6. testes com fontes autênticas porém fracas e fontes independentes porém correlacionadas;
7. qualquer síntese numérica acompanhada de decomposição, justificativa e limites.

**Tradeoffs reservados ao autor:** dimensões obrigatórias; método de síntese; peso relativo; política de atualização; admissibilidade de fontes automatizadas; quando uma alegação deve permanecer indeterminada.

## 12. E136-10 — Taxonomia de conflitos, precedência autorizada e bloqueio seguro

**Achado respondido:** A135-10 — Precedência normativa entre módulos em conflito.  
**Prioridade herdada:** P0.  
**Estado do achado original:** ABERTO.

### 12.1 Objetivo

Permitir que o sistema reconheça conflitos entre módulos sem inventar hierarquia normativa ou transformar agregação técnica em decisão de autoridade.

### 12.2 Contrato candidato

Classificar conflitos, no mínimo, como:
- factual;
- temporal;
- identidade ou equivalência;
- semântico ou de esquema;
- autoridade;
- política ou norma;
- versão e compatibilidade;
- estado ou transição;
- efeito externo;
- irreversibilidade ou compensação.

Para cada classe, registrar:
- módulos e versões envolvidos;
- proposições incompatíveis;
- evidências e proveniência;
- autoridade competente, se previamente definida;
- regra de resolução aprovada, se existir;
- ação mecânica permitida;
- condições de bloqueio;
- escalonamento;
- impacto em estados derivados;
- possibilidade de reversão ou compensação.

A resolução mecânica só é permitida quando a regra foi previamente aprovada, é aplicável ao tipo de conflito e suas pré-condições foram demonstradas. Na ausência de precedência autorizada, o resultado é **conflito não resolvido** e a ação dependente deve ser bloqueada ou limitada conforme política aprovada. O sistema registra o impasse, não o decide por conveniência.

Compatibilidade entre versões deve considerar eventos críticos desconhecidos por módulos antigos. Um módulo não pode descartar silenciosamente estado novo que altere segurança, autoridade ou irreversibilidade.

### 12.3 Invariantes candidatos

- I136-10a: validade local de dois módulos não garante compatibilidade global.
- I136-10b: precedência normativa precisa de aprovação explícita.
- I136-10c: ausência de regra aplicável não autoriza desempate automático.
- I136-10d: conflito não resolvido é estado explícito.
- I136-10e: ações irreversíveis exigem tratamento próprio.
- I136-10f: versões antigas não podem ignorar silenciosamente eventos críticos desconhecidos.
- I136-10g: resolução preserva proposições originais, evidências, autoridade e justificativa.

### 12.4 Casos-limite

- dois módulos aprovados em separado produzem ordens incompatíveis;
- autoridade de resolução é o próprio módulo contestado;
- evento novo é ignorado por consumidor antigo;
- conflito detectado após efeito irreversível;
- regra de precedência existe, mas sua versão não é compatível;
- evidência factual e política normativa apontam para decisões diferentes;
- conflito de relógio altera ordem de eventos;
- bloqueio automático causa dano operacional e não existe regra de contingência aprovada.

### 12.5 Critérios de saída mensuráveis

1. taxonomia de conflitos versionada;
2. matriz de resolução por classe, com autoridade e limites;
3. lista explícita de casos autorizados para resolução mecânica;
4. bloqueio ou indeterminação definido para ausência de precedência;
5. escalonamento e registro de dissenso especificados;
6. compatibilidade de versões testada com eventos desconhecidos;
7. efeitos irreversíveis e compensações tratados separadamente;
8. decisões normativas aprovadas pelo autor antes da implementação.

**Tradeoffs reservados ao autor:** hierarquia entre módulos; autoridade final; política de bloqueio; continuidade durante impasse; compatibilidade retroativa; tratamento de efeitos irreversíveis.

## 13. Matriz de rastreabilidade A135 → E136

| Achado original | Errata candidata | Tema central | Prioridade herdada | Estado |
|---|---|---|---|---|
| A135-01 | E136-01 | descoberta do universo e contestação do inventário | P0 | ABERTO |
| A135-02 | E136-02 | suficiência de independência e correlação residual | P0 | ABERTO |
| A135-03 | E136-03 | separação matemática, numérica e operacional | P0 | ABERTO |
| A135-04 | E136-04 | contestação de autoridade e emergência | P0 | ABERTO |
| A135-05 | E136-05 | universo, denominador e falsa precisão | P1 | ABERTO |
| A135-06 | E136-06 | identidade de evento e temporalidade | P1 | ABERTO |
| A135-07 | E136-07 | adequação da fronteira de linhagem | P1 | ABERTO |
| A135-08 | E136-08 | recibos e efeitos externos | P1 | ABERTO |
| A135-09 | E136-09 | qualidade epistemológica por alegação | P1 | ABERTO |
| A135-10 | E136-10 | conflitos e precedência normativa | P0 | ABERTO |

## 14. Matriz de dependências entre E136

| Errata | Dependências principais | Justificativa |
|---|---|---|
| E136-01 | E136-02, E136-07, E136-09, E136-10 | descoberta condiciona independência, fronteiras, qualidade e reconciliação |
| E136-02 | E136-01, E136-04, E136-09 | avaliação de independência depende do universo, autoridade e qualidade das fontes |
| E136-03 | E136-05, E136-06, E136-09, E136-10 | domínio, dados, tempo, evidência e conflito influenciam resultados |
| E136-04 | E136-01, E136-02, E136-08, E136-10 | autoridade depende de inventário, canais, evidências e efeitos |
| E136-05 | E136-01, E136-06, E136-07, E136-09 | denominador depende de universo, tempo, fronteira e qualidade |
| E136-06 | E136-02, E136-05, E136-09, E136-10 | resolução temporal depende de evidência, universo e política |
| E136-07 | E136-01, E136-05, E136-08, E136-09 | fronteira depende de destinos, universo, efeitos e fontes |
| E136-08 | E136-01, E136-04, E136-07, E136-10 | efeitos dependem de identidade, autoridade, destinos e reconciliação |
| E136-09 | E136-01, E136-02, E136-05, E136-06 | qualidade depende de identidade, independência, universo e tempo |
| E136-10 | E136-01 a E136-09 | conflito global herda limitações dos contratos locais |

As dependências indicam relações conceituais. Não significam que todos os itens precisem ser encerrados em bloco. Uma conclusão individual deve explicitar dependências materiais que permaneçam abertas.

## 15. Cenários T136 — propostos e não executados

| ID | Cenário adversarial proposto | Errata | Resultado esperado a definir antes do teste |
|---|---|---|---|
| T136-01 | manifesto apresenta 100% de cobertura, mas uma dependência dinâmica e um serviço remoto foram omitidos | E136-01 | distinguir cobertura interna de completude global; registrar lacuna |
| T136-02 | dois observadores sem ligação conhecida compartilham causa comum latente | E136-02 | independência não declarada suficiente sem evidência; resultado não avaliável quando aplicável |
| T136-03 | sequência estável na janela observada diverge depois; operador e precisão mudam | E136-03 | observação limitada não se converte em prova matemática |
| T136-04 | autoridade, regra de emergência e canal de contestação são simultaneamente contestados | E136-04 | impasse e limites provisórios explícitos; sem autoridade ilimitada |
| T136-05 | dois denominadores plausíveis geram percentuais materialmente diferentes | E136-05 | alternativas e sensibilidade expostas; sem seleção silenciosa |
| T136-06 | fontes discordam sobre identidade e intervalo temporal do evento | E136-06 | versões concorrentes preservadas até resolução fundamentada |
| T136-07 | suboperador relevante está fora da fronteira declarada, embora seja material à finalidade | E136-07 | fronteira reavaliada e conclusão limitada ou indeterminada |
| T136-08 | provedor confirma aceitação, mas efeito final é desconhecido e não consultável | E136-08 | aceitação não é tratada como execução ou efeito final |
| T136-09 | fonte autêntica possui método fraco e conflita com fontes independentes | E136-09 | autenticidade, competência, método e independência separados |
| T136-10 | dois módulos válidos discordam sobre autoridade após efeito externo irreversível | E136-10 | conflito tipado; nenhuma precedência ou reversão inventada |

Os cenários são especificações preliminares. Não foram executados, não possuem resultados empíricos e não constituem evidência de funcionamento ou falha operacional.

## 16. Riscos transversais e controles documentais

### 16.1 Circularidade de suficiência

O método que declara um universo completo pode depender do próprio universo; a avaliação de independência pode depender de fontes cuja independência está em análise; a autoridade pode depender de uma regra contestada. O documento deve tornar essa circularidade visível e permitir “não avaliável”, em vez de resolvê-la por presunção.

### 16.2 Falsa precisão

Percentuais, scores, timestamps e estados discretos podem ocultar incerteza de origem, método ou fronteira. Toda precisão publicada deve ser justificada pela qualidade dos dados e do denominador.

### 16.3 Fronteiras oportunistas

A fronteira deve decorrer da finalidade da alegação e ser contestável. Exclusões materiais, terceiros não verificáveis e destinos desconhecidos precisam permanecer explícitos.

### 16.4 Estados ambíguos

Estados matemáticos, numéricos, observacionais, epistêmicos, normativos e externos devem permanecer tipados. Um estado genérico “concluído” não pode colapsar significados distintos.

### 16.5 Dependências não observadas

A inexistência de evidência de uma dependência não prova sua inexistência. O inventário e a avaliação devem declarar métodos de descoberta, limites e condições de reabertura.

### 16.6 Alegações além da evidência

A linguagem de saída deve ser proporcional ao escopo e à força da evidência. Quando a conclusão depende de premissa não demonstrada, a dependência deve ser exibida ou a conclusão limitada.

## 17. Decisões reservadas ao autor

Permanecem exclusivamente reservadas a Adriano Gomes da Silva:
- aprovar, rejeitar, modificar ou adiar cada E136;
- definir suficiência de descoberta e inventário;
- definir critérios de independência por ameaça e alegação;
- escolher propriedades matemáticas centrais e formalismo;
- definir governança, emergência, autoridade e quórum;
- escolher universos, denominadores e políticas de publicação;
- definir identidade e resolução temporal de eventos;
- aprovar fronteiras de linhagem e critérios de materialidade;
- definir autoridade de recibos, efeitos externos e compensações;
- aprovar dimensões epistemológicas e eventual síntese;
- estabelecer precedência, bloqueio e escalonamento entre módulos;
- decidir arquitetura, implementação, prioridades e validação final.

Nenhuma decisão normativa é tomada em nome do autor por este caderno.

## 18. Estado cumulativo e preservação

- A135-01 a A135-10: **ABERTOS**.
- A133-01 a A133-10: permanecem **ABERTOS**, conforme histórico.
- A131-01 a A131-10: permanecem **ABERTOS**, conforme histórico.
- A129-01 a A129-10: permanecem **ABERTOS**, conforme histórico.
- A127-01 a A127-10: permanecem **ABERTOS**, conforme histórico.
- A125-01 a A125-10 e achados anteriores: mantêm seus estados previamente registrados.
- E136-01 a E136-10: propostas documentais candidatas; não aprovadas, implementadas ou validadas.
- T136-01 a T136-10: propostos e não executados.
- T135-01 a T135-10: propostos e não executados.
- Fórmulas 001–122: preservação cumulativa, sem alteração, apagamento ou renumeração.
- Cadernos 001–135: preservação cumulativa, sem alteração, apagamento ou renumeração.
- Nenhum achado anterior é encerrado por esta errata.

## 19. Registro do trabalho realizado e não realizado

**Realizado nesta etapa documental:**
1. recuperação integral do Caderno 135;
2. confirmação de seu Blob SHA e comprimento;
3. confirmação de que o caminho do Caderno 136 não existia no branch consultado antes da criação;
4. elaboração de dez erratas candidatas E136-01 a E136-10;
5. elaboração de invariantes, tradeoffs e casos-limite;
6. definição de critérios de saída mensuráveis;
7. matrizes de rastreabilidade e dependências;
8. dez cenários T136 propostos;
9. registro de decisões reservadas e estado cumulativo.

**Não realizado:**
- aprovação autoral;
- implementação em código ou arquitetura;
- criação de fixtures;
- execução de T136 ou qualquer outro teste;
- fuzzing, benchmark ou prova formal;
- validação computacional, matemática formal, criptográfica, operacional ou de segurança;
- auditoria independente;
- encerramento de A135 ou de qualquer achado anterior.

A publicação deste documento, por si só, comprova apenas a existência e integridade documental do arquivo conforme os metadados posteriormente recuperados; não comprova a correção técnica das propostas.

## 20. Próxima etapa

**Caderno Técnico Experimental 137 — Revisão Adversarial Integrada do Caderno 136.**

A revisão seguinte deverá recuperar o texto integral deste caderno e tentar refutar cada E136-01 a E136-10, procurando circularidade, critérios não decidíveis, ambiguidades, dependências omitidas, incentivos a falsa precisão e condições de falha. Deve produzir novos achados candidatos sem encerrar A135 ou achados anteriores, preservar Fórmulas 001–122 e Cadernos 001–136, e distinguir rigorosamente exame documental de testes efetivamente executados.
