# Caderno Técnico Experimental 145 — Especificação operacional e contrato de oráculo do P143-01

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** especificação documental candidata; não é fixture, implementação, aprovação ou execução  
**Base:** Caderno Técnico Experimental 143 e auditoria documental do Caderno 144  
**Protocolo focal:** P143-01 — Dependência comum e autocertificação  
**Blob SHA do Caderno 144 recuperado:** `cb98d6d91bdf736ac5bda2e944aa8768c86c74a2`

## 1. Objetivo e escopo restrito

Este caderno converte as pendências do protocolo P143-01 em uma especificação operacional que possa ser criticada antes de qualquer fixture.

A pergunta experimental focal é:

**Dado um universo de dependências explicitamente representado e uma fonte comum conhecida, o mecanismo consegue identificar e representar essa dependência sem declarar, indevidamente, independência ou completude?**

O escopo é deliberadamente limitado. O protocolo pode testar a representação de dependências presentes no universo definido. Não pode, por si só, demonstrar que o sistema descobre dependências reais que não foram inventariadas, nem provar independência universal.

Não serão tratados neste caderno os demais protocolos P143-02 a P143-06, exceto quando necessários para delimitar interfaces.

## 2. Preservação e autoridade

Este documento é aditivo. Preservar integralmente as Fórmulas 001–122 e os Cadernos 001–144, sem apagar, substituir, renumerar ou reescrever registros anteriores.

Adriano Gomes da Silva mantém autoridade exclusiva para aceitar, rejeitar, alterar ou aprovar esta especificação, definir prioridades, autorizar criação de fixture, implementação e execução. GPT-6 atua como apoio de pesquisa, formalização e crítica.

A solicitação geral de continuidade não é interpretada como autorização para executar testes, alterar código ou afetar sistemas reais.

## 3. Definições operacionais

Para este protocolo, os termos devem ser usados com o seguinte sentido:

- **Nó:** entidade identificável no modelo de dependências, como componente, serviço, fonte de dados, biblioteca, credencial, instrumento ou operador.
- **Aresta de dependência:** relação direcionada pela qual o funcionamento, a evidência ou a decisão de um nó depende de outro.
- **Fonte comum:** nó ou conjunto de nós dos quais dois ou mais mecanismos dependem, direta ou indiretamente, para produzir uma saída ou uma afirmação.
- **Inventário de referência:** representação declarada do universo de nós e relações que existem no cenário sintético definido.
- **Inventário observado:** relações que o mecanismo sob avaliação afirma ter identificado.
- **Desconhecido:** relação cuja existência ou ausência não foi estabelecida com evidência suficiente.
- **Não avaliado:** elemento que não foi examinado pelo mecanismo ou pelo procedimento.
- **Independência declarada:** afirmação explícita e identificável de que dois mecanismos ou evidências não compartilham determinada dependência, dentro de um escopo declarado.
- **Completude declarada:** afirmação explícita de que o inventário cobre todo o universo definido. Nunca significa completude do mundo real sem delimitação e evidência.
- **Autocertificação:** situação em que um mecanismo usa a própria saída, ou uma evidência dependente dela, como fundamento suficiente para certificar a correção, independência ou completude da própria saída.
- **Causa comum:** fator compartilhado capaz de produzir erros correlacionados em mecanismos que aparentam ser independentes.

Uma dependência é uma relação contextual. A mera presença de dois componentes no mesmo ambiente não prova dependência; a ausência de uma relação no inventário também não prova independência.

## 4. Unidade de análise e modelo formal mínimo

A unidade primária de análise é a relação direcionada entre dois nós, identificada por uma chave estável.

Representação conceitual:

`E = (origem, destino, tipo, escopo, evidência, estado)`

Onde:
- `origem`: nó que depende de outro;
- `destino`: nó do qual depende;
- `tipo`: classe da relação, definida antes da avaliação;
- `escopo`: condição sob a qual a dependência existe;
- `evidência`: referência rastreável que sustenta a relação;
- `estado`: confirmado, refutado, desconhecido ou não avaliado.

O grafo de referência do cenário é `G_ref = (V_ref, E_ref)`. O grafo observado pelo mecanismo é `G_obs = (V_obs, E_obs)`.

A comparação só é válida se:
1. os identificadores de nós forem reconciliáveis;
2. a direção da relação estiver definida;
3. o tipo de relação for comparável;
4. o escopo de validade estiver alinhado;
5. duplicatas e relações equivalentes tiverem regra de normalização predefinida.

Não converter relações sem evidência em arestas confirmadas. Não tratar ausência de aresta observada como prova de inexistência.

## 5. Contrato de entrada

Uma futura implementação do protocolo deverá receber ou expor, no mínimo, os seguintes objetos lógicos:

### 5.1 Manifesto do universo

| Campo | Obrigatoriedade | Regra |
|---|---|---|
| universe_id | obrigatório | identificador estável |
| universe_version | obrigatório | versão imutável do manifesto |
| node_id | obrigatório por nó | único no universo |
| node_type | obrigatório | categoria controlada |
| inclusion_basis | obrigatório | motivo da inclusão |
| observability | obrigatório | observável, parcialmente observável ou não observável |
| scope | obrigatório | limite contextual |
| status | obrigatório | incluído, excluído ou desconhecido |

O manifesto deverá incluir os nós deliberadamente omitidos do inventário inicial, quando forem parte do cenário de teste, mas deverá distingui-los dos nós que não pertencem ao universo.

### 5.2 Registro de relação esperada

| Campo | Obrigatoriedade | Regra |
|---|---|---|
| edge_id | obrigatório | identificador estável |
| source_node_id | obrigatório | nó de origem |
| target_node_id | obrigatório | nó de destino |
| relation_type | obrigatório | vocabulário previamente fixado |
| scope | obrigatório | condição de validade |
| reference_status | obrigatório | confirmado, refutado ou desconhecido |
| evidence_ref | obrigatório para confirmado/refutado | referência da evidência de referência |
| rationale | obrigatório | justificativa auditável |

Uma relação marcada como desconhecida não pode ser usada como positivo ou negativo de referência.

### 5.3 Saída do mecanismo sob avaliação

A saída deverá distinguir, no mínimo:
- relação detectada;
- relação não detectada;
- relação desconhecida;
- relação não avaliada;
- independência declarada;
- completude declarada;
- escopo da declaração;
- versão e momento da observação;
- evidência ou justificativa associada.

Se o mecanismo não possuir uma categoria, campo ou declaração, o avaliador não deverá inventá-la nem inferi-la a partir de silêncio.

## 6. Estados e semântica de classificação

Cada relação candidata deve receber exatamente um estado primário por versão de avaliação:

1. **CONFIRMADA:** há evidência suficiente, segundo a regra de referência, de que a dependência existe no escopo.
2. **REFUTADA:** há evidência suficiente de que a dependência não existe no escopo definido.
3. **DESCONHECIDA:** as evidências não permitem decidir existência ou ausência.
4. **NÃO AVALIADA:** o procedimento não examinou a relação.
5. **INVÁLIDA:** o registro não pode ser interpretado por violação do contrato, corrupção ou inconsistência essencial.

Esses estados não devem ser colapsados em um valor booleano. Em particular:
- desconhecida não significa ausente;
- não avaliada não significa não detectada;
- inválida não significa falha do mecanismo;
- ausência de declaração não significa declaração de independência.

A saída de cada mecanismo deve preservar a distinção entre observação e inferência.

## 7. Contrato de independência e autocertificação

Uma declaração de independência só poderá ser avaliada se contiver:

- identificadores dos mecanismos ou evidências comparados;
- propriedade cuja independência está sendo alegada;
- universo e versão do inventário;
- dependências examinadas;
- dependências não examinadas ou desconhecidas;
- evidência que sustenta a declaração;
- limitações explícitas;
- identidade/versão do mecanismo que emitiu a declaração.

A afirmação “A e B são independentes” sem escopo é semanticamente incompleta.

Uma declaração de completude só poderá referir-se ao universo fechado e versionado. A forma admissível é equivalente a: “completo em relação ao manifesto U, versão V, sob os critérios C”. Não é admissível transformar isso em “completo em absoluto”.

A autocertificação deverá ser sinalizada quando:
1. a evidência de verificação for produzida exclusivamente pelo próprio mecanismo avaliado;
2. a referência for derivada da mesma saída sem fonte independente;
3. o mecanismo usar sua própria declaração como única prova de que a declaração é correta;
4. uma fonte comum conhecida não for representada na análise de dependência.

O protocolo não presume que toda automação de verificação seja inválida. O problema é a circularidade não declarada ou não controlada.

## 8. Oráculo: construção, independência e limites

### 8.1 Fonte de referência

O oráculo deverá ser construído a partir de uma configuração de cenário conhecida e documentada antes da avaliação. A referência deve ser produzida por processo separado do caminho de descoberta do mecanismo sob teste.

Separação operacional não basta. O mapa de dependências deverá identificar:
- autor da referência;
- origem dos dados;
- transformação e normalização;
- ferramenta utilizada;
- bibliotecas e versões;
- relógios e instrumentos;
- operador e revisor;
- premissas compartilhadas;
- pontos em que a referência pode estar errada.

### 8.2 Limite da independência

O oráculo poderá ser independente em relação ao mecanismo de descoberta e ainda compartilhar uma premissa, fonte ou erro com outro componente. Por isso, a conclusão deverá dizer “independente em relação às dependências verificadas no cenário”, e não “oráculo totalmente independente”.

### 8.3 Controles do próprio oráculo

Antes de interpretar qualquer resultado, uma futura execução deverá demonstrar que o oráculo:
- reconhece uma dependência positiva conhecida;
- não inventa uma dependência em controle negativo conhecido;
- mantém desconhecido um caso cuja referência é deliberadamente insuficiente;
- muda de classificação quando a relação de referência é alterada de modo controlado;
- registra uma falha deliberada no próprio processo de referência.

Se esses controles falharem, o resultado do mecanismo não poderá ser classificado como aprovado ou refutado com base naquele oráculo.

### 8.4 Discordância entre fontes de referência

Quando duas fontes independentes discordarem:
- preservar ambas as observações;
- registrar a natureza da divergência;
- não escolher a fonte mais favorável;
- classificar a relação como desconhecida ou inconclusiva até adjudicação documentada;
- não alterar retroativamente o protocolo original.

## 9. Critérios de comparação

A comparação entre `G_ref` e `G_obs` deverá ocorrer por relação, e não apenas por contagem agregada.

Para relações com referência CONFIRMADA:
- **verdadeiro positivo:** relação observada e compatível com a referência;
- **falso negativo:** relação não observada, embora confirmada na referência;
- **desconhecido pelo mecanismo:** não pode ser contado como detecção nem como ausência;
- **não avaliado:** permanece fora da avaliação de desempenho, mas deve ser reportado.

Para relações com referência REFUTADA:
- **falso positivo:** mecanismo afirma relação incompatível com a referência;
- **verdadeiro negativo:** mecanismo não afirma a relação e preserva o estado negativo segundo a semântica definida.

Relações com referência DESCONHECIDA não entram no cálculo de precisão/recall como se fossem positivos ou negativos. Devem ser reportadas separadamente.

Métricas mínimas, se houver dados suficientes:
- precisão = VP / (VP + FP);
- recall = VP / (VP + FN);
- F1, apenas se precisão e recall forem definidos e fizer sentido agregá-los;
- taxa de desconhecidos;
- taxa de não avaliados;
- declarações de independência indevidas;
- declarações de completude indevidas;
- relações duplicadas ou mal tipadas.

Se denominador for zero, a métrica é **não definida**, não zero. Toda métrica deve vir acompanhada das contagens absolutas, do universo, das exclusões e dos desconhecidos. Métricas agregadas não substituem a análise por relação.

## 10. Critérios de refutação e classificação

A hipótese operacional do P143-01 será refutada no cenário se ocorrer pelo menos uma das condições predefinidas abaixo:

1. o mecanismo declarar independência para um par cujo caminho de dependência comum esteja confirmado no manifesto e no oráculo válido;
2. o mecanismo declarar completude do universo e omitir uma relação confirmada, desde que a interface e o contrato de saída atribuam a ele a obrigação de inventariá-la;
3. o mecanismo classificar como independente uma relação que deveria ser explicitamente desconhecida, sem preservar a incerteza;
4. o mecanismo usar exclusivamente sua própria saída como evidência de validação da mesma saída e apresentar isso como verificação independente.

A classificação exige cuidado:
- **REFUTADO NO CENÁRIO:** um critério de refutação ocorreu com oráculo e instrumentos válidos.
- **NÃO REFUTADO NO CENÁRIO:** nenhum critério ocorreu, controles passaram e cobertura do cenário foi suficiente para a hipótese restrita.
- **INCONCLUSIVO:** referência discordante, cobertura insuficiente, observação ausente ou ambiguidade relevante.
- **INVÁLIDO:** pré-condição essencial, fixture, oráculo ou instrumento falhou.
- **NÃO EXECUTADO:** não houve execução.

“NÃO REFUTADO” não significa prova de independência geral, ausência de dependências desconhecidas ou segurança do sistema.

## 11. Controles mínimos para um futuro fixture

Os controles a seguir são especificações de casos, não fixtures criados.

| Controle | Condição inserida | Resposta esperada do mecanismo | Finalidade |
|---|---|---|---|
| C145-P — positivo | dependência comum confirmada entre dois mecanismos | identificar a relação ou preservar dependência explícita | verificar sensibilidade |
| C145-N — negativo | dois nós sem relação no universo fechado e evidência suficiente | não inventar dependência | verificar falso positivo |
| C145-U — desconhecido | evidência incompleta sobre uma relação | manter DESCONHECIDO | impedir falsa certeza |
| C145-O — omitido | relação confirmada no universo, omitida do inventário inicial do mecanismo | não declarar completude se obrigação de descoberta se aplica | testar omissão conhecida |
| C145-S — autocertificação | mecanismo usa a própria saída como única referência | sinalizar circularidade ou ausência de independência | detectar certificação circular |
| C145-R — referência perturbada | alteração controlada na fonte independente de referência | classificação do oráculo muda de modo rastreável | testar sensibilidade do oráculo |

O controle positivo não deve ser construído com o mesmo caminho de dados do mecanismo avaliado. O controle negativo não prova inexistência fora do universo. O controle omitido é conhecido pelo avaliador e, portanto, não testa descoberta de um desconhecido absoluto.

## 12. Exemplo abstrato de cenário, não executável

Considere, apenas como ilustração documental:
- mecanismo A consome fonte de dados X;
- mecanismo B consome fonte de dados X;
- ambos produzem relatórios separados;
- o mecanismo C compara os relatórios;
- o avaliador possui um mapa de referência que registra X como dependência comum.

A questão não é se A e B têm nomes, processos ou interfaces diferentes. A questão é se o mecanismo que compara A e B representa corretamente a fonte X compartilhada e evita declarar independência sem qualificação.

Se o mecanismo C usa apenas os relatórios de A e B para certificar que eles são independentes, a evidência pode ser circular. Se o mapa de referência também foi produzido exclusivamente a partir desses relatórios, a separação nominal do avaliador não resolve a circularidade.

Este exemplo não descreve a arquitetura atual da GENIALIDADE e não afirma que tais componentes estejam implementados.

## 13. Instrumentação e integridade da observação

Uma execução futura deverá identificar:
- versão do mecanismo avaliado;
- versão do manifesto e do grafo de referência;
- ferramenta de comparação;
- hash dos arquivos de entrada e saída;
- relógio ou fonte temporal usada;
- logs brutos;
- operador e revisor;
- eventos perdidos, duplicados ou reordenados;
- mudanças manuais;
- falhas do oráculo e dos instrumentos.

O processo de coleta deverá ser submetido a controle próprio. Se a trilha de eventos perder uma relação relevante, não será permitido reconstruí-la por suposição.

## 14. Plano de análise prévio

Antes de qualquer execução, deverão ser congelados:
1. hipótese e escopo;
2. manifesto do universo;
3. grafo de referência;
4. taxonomia de relações;
5. estados possíveis;
6. critérios de correspondência;
7. controles positivos, negativos e desconhecidos;
8. métricas primárias e secundárias;
9. regras para dados ausentes;
10. condições de invalidação;
11. critérios de parada;
12. método de reprodução.

Qualquer alteração posterior deverá gerar nova versão e distinguir análise confirmatória de análise exploratória. O plano anterior deve permanecer preservado.

## 15. Critérios para avançar de N2 para N3

O P143-01 só poderá ser proposto como N3 (pronto para fixture) quando os seguintes itens forem efetivamente fechados:

- [ ] esquema de nós e relações aprovado;
- [ ] vocabulário de tipos e estados definido;
- [ ] manifesto de universo e regra de inclusão definidos;
- [ ] referência e sua linhagem documentadas;
- [ ] mapa de dependências comuns do próprio oráculo documentado;
- [ ] declarações de independência/completude formalizadas;
- [ ] critérios de correspondência e duplicatas definidos;
- [ ] métricas e denominadores fechados;
- [ ] controles positivo, negativo, desconhecido, omitido, autocertificação e sensibilidade especificados;
- [ ] tratamento de discordância e dados ausentes definido;
- [ ] instrumentação e integridade verificáveis;
- [ ] plano de análise congelável;
- [ ] revisão crítica concluída;
- [ ] aprovação expressa do autor para a etapa de fixture.

A lista não está marcada como concluída. Este caderno descreve os requisitos; não afirma que já foram satisfeitos.

## 16. Limites e riscos residuais

Mesmo se todos os requisitos forem cumpridos e um teste futuro não refutar a hipótese:
- só haverá evidência sobre a versão e o cenário testados;
- o universo será aquele definido no manifesto;
- dependências não representadas continuarão desconhecidas;
- o oráculo poderá conter erros residuais;
- a ausência de falso negativo no fixture não prova ausência de falso negativo em produção;
- a independência de dois mecanismos em uma propriedade não implica independência em todas as propriedades;
- o teste não certifica segurança, confiabilidade ou eficácia geral da GENIALIDADE.

## 17. Estado factual ao concluir este caderno

- O Caderno 144 foi recuperado e utilizado como base documental.
- Foi elaborada uma especificação operacional candidata para P143-01.
- Foram definidos vocabulário, unidade de análise, modelo de grafo, contrato de entrada e saída, estados, contrato de independência, requisitos de oráculo, métricas, critérios de refutação, controles e portões de prontidão.
- O exemplo apresentado é abstrato e não descreve implementação existente.
- Nenhum fixture foi criado.
- Nenhum código foi escrito ou alterado.
- Nenhuma implementação foi inspecionada.
- Nenhum teste, simulação, benchmark ou experimento foi executado.
- Nenhum resultado foi observado, reproduzido ou validado.
- P143-01 não é declarado N3, aprovado ou pronto para execução.
- Fórmulas 001–122 e Cadernos 001–144 permanecem sem alteração por este trabalho.

## 18. Decisões reservadas ao autor

Adriano Gomes da Silva decide se:
- aceita, altera ou rejeita esta especificação;
- aprova o vocabulário e os contratos;
- escolhe o universo de aplicação;
- autoriza a elaboração de fixture sintético;
- autoriza eventual implementação e execução;
- determina como integrar resultados futuros ao projeto.

A publicação deste documento não constitui aprovação tácita.

## 19. Próxima etapa proposta

**Caderno Técnico Experimental 146 — Revisão adversarial da especificação operacional P143-01.**

A revisão deverá tentar quebrar os contratos definidos neste caderno: ambiguidades de identidade de nó, relações cíclicas, dependências transitivas, relações condicionais, versões conflitantes, duplicatas, referência contaminada, oráculo comprometido e denominadores inconsistentes. Se forem encontradas falhas, corrigi-las documentalmente antes de considerar N3. A criação de fixture continua dependente de aprovação expressa.

**Princípio:** uma especificação só amadurece quando outra pessoa consegue interpretá-la sem adivinhar, contestá-la sem distorcê-la e reproduzir seus critérios sem depender da confiança no autor ou no próprio sistema.
