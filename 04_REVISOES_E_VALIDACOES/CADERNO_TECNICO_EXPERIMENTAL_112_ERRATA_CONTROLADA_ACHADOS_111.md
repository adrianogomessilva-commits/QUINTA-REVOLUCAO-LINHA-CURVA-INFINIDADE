# Caderno Técnico Experimental 112 — Errata controlada dos achados A111-01 a A111-10

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 111 — Revisão adversarial do Caderno 110

## 1. Objetivo, preservação e limites

Esta errata responde individualmente aos dez achados A111. O objetivo é converter cada crítica em requisitos documentais mais precisos, explicitar dependências e preparar uma futura especificação. A inclusão de uma proposta nesta errata não significa que a lacuna foi resolvida, que uma regra foi aprovada ou que o sistema está pronto para implementação.

Preservam-se as Fórmulas 001–122, os Cadernos 001–111, seus históricos e o contrato matemático LP/Farkas. Nenhuma fórmula é alterada, substituída ou renumerada. Nenhuma decisão normativa, tecnológica ou matemática é tomada em nome do autor.

Não foram executados código, parser, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise dinâmica, auditoria independente ou validação computacional/de segurança. Os cenários T112 são propostas documentais, não resultados experimentais.

## 2. E112-01 — Contrato tipado dos domínios de avaliação (responde A111-01)

### 2.1 Estrutura proposta

Manter separados os seguintes objetos, sem presumir que a separação nominal resolva suas relações:

| Objeto | Pergunta | Conteúdo mínimo proposto |
|---|---|---|
| Proposição | Qual afirmação está sendo avaliada? | Identificador, texto/definição, escopo, versão e validade temporal |
| Resultado | Qual conclusão foi atribuída à proposição? | Valor tipado ou ausência explícita de atribuição |
| Estado epistêmico | Qual é a condição do conhecimento disponível? | Estado, método, conjunto de evidências e limitações |
| Aplicabilidade | A regra de avaliação se aplica ao escopo? | Estado e justificativa vinculada ao escopo |
| Operação | Em que fase está a atividade? | Estado operacional e histórico de transições |

### 2.2 Ausência de valor e nulabilidade

Não se deve usar um único `null` para representar situações diferentes. Propõe-se distinguir, como conceitos ainda sujeitos à decisão:
- campo não fornecido no registro;
- campo não aplicável àquele tipo de objeto;
- avaliação ainda não realizada;
- avaliação realizada sem conclusão atribuível;
- valor desconhecido por insuficiência de informação;
- valor indeterminado por conflito ou impossibilidade de decidir;
- valor removido/substituído por nova versão, preservando histórico.

Uma futura serialização deverá declarar se cada campo é obrigatório, opcional ou condicional; quais estados permitem ausência; e como leitores antigos tratam valores desconhecidos. Valor omitido, `null`, string vazia, zero e `FALSE` não são intercambiáveis.

### 2.3 Invariantes candidatos

1. Resultado atribuído deve referir-se a uma proposição identificada, delimitada e versionada.
2. `NÃO_APLICÁVEL` deve ser acompanhado de escopo e justificativa; não equivale a resultado TRUE/FALSE.
3. `NÃO_AVALIADO` não pode ser convertido em FALSE nem em INDETERMINADO sem regra explícita.
4. Estado CONTRADITÓRIO exige identificação das alegações incompatíveis e do escopo em que a incompatibilidade foi demonstrada.
5. Uma conclusão histórica e uma conclusão revisada devem coexistir como versões relacionadas, não como sobrescrita silenciosa.
6. Qualquer combinação entre resultado, estado epistêmico, aplicabilidade e operação deve ser validada por regra explícita.

Não se escolhe aqui a enumeração final nem a semântica definitiva de UNKNOWN, INDETERMINADO ou NÃO_ESTABELECIDO.

**Critério de saída:** esquema tipado versionado; regras de nulabilidade e combinações; exemplos serializados válidos e inválidos; compatibilidade entre versões; aprovação explícita do autor.  
**Estado:** proposta documental; A111-01 permanece ABERTO.

## 3. E112-02 — Identidade, idempotência e integridade referencial dos eventos (responde A111-02)

### 3.1 Separação de identidades

Propõe-se distinguir identificador do evento, identidade do produtor, época do produtor, identidade do sujeito, correlação e referência causal. Nenhum desses campos substitui os demais.

| Campo conceitual | Contrato que deverá ser definido |
|---|---|
| event_id | Escopo de unicidade, geração, colisão e persistência |
| producer_id | Namespace, autoridade e ciclo de vida do produtor |
| producer_epoch | Regra de criação e relação com reinício/recuperação |
| subject_id | Tipo e identidade da unidade/objeto afetado |
| correlation_id | Associação entre eventos sem implicar causalidade |
| causal_predecessors | Referências verificáveis a eventos predecessores |

### 3.2 Duplicatas e idempotência

É necessário distinguir: (a) reentrega do mesmo evento; (b) repetição idêntica do identificador e conteúdo; (c) mesmo identificador com conteúdo divergente; (d) eventos distintos com conteúdo igual; e (e) evento reapresentado após reinício. A política de idempotência deve ser definida por tipo de evento e por efeito: deduplicar o registro não prova que efeitos externos também foram executados uma única vez.

### 3.3 Integridade referencial e posição

Referências a predecessores devem ser classificadas como resolvidas, pendentes, inexistentes no snapshot, inacessíveis, inválidas ou revogadas, conforme vocabulário futuro. Ciclos causais devem ser detectados segundo regra declarada. Uma referência pendente não deve ser convertida automaticamente em predecessor inexistente.

Separar os conceitos `byte_range` e `logical_position`. Cada um deverá declarar unidade, origem, base de contagem, convenção de limites, camada e transformação aplicada. Não usar uma posição lógica como se fosse offset de octetos.

Identidade, integridade, autenticidade e autorização são propriedades distintas. Um ID único não autentica o produtor; um digest não prova autoria; e uma assinatura, se futuramente adotada, exige política de chaves, escopo, validade e revogação.

**Critério de saída:** esquema e regras versionados; casos de colisão, duplicata, reinício, evento órfão e ciclo especificados; política de identidade separada de autenticação/integridade.  
**Estado:** proposta documental; A111-02 permanece ABERTO.

## 4. E112-03 — Separação entre perfil normativo, cenário, oráculo e observação (responde A111-03)

Propõe-se dividir o modelo em cinco artefatos logicamente distintos:

1. **Perfil normativo:** contrato aplicável, versão, codificação, framing, cardinalidade, limites e semântica.
2. **Cenário:** pré-condições, entrada, fragmentação, sequência de eventos, ambiente e parâmetros.
3. **Oráculo:** resultado esperado por camada, incluindo erros, offsets, efeitos e estados.
4. **Observação:** o que uma execução ou inspeção efetivamente produziu, com evidência.
5. **Avaliação:** comparação entre oráculo e observação, incluindo divergências e limitações.

Os rótulos VÁLIDO, INVÁLIDO, CONDICIONAL e NÃO_APLICÁVEL deverão ser associados a um domínio específico: regra normativa, cenário, oráculo ou resultado. Não devem ocupar um único campo sobrecarregado.

### 4.1 Cardinalidade e camadas

Cada perfil deverá declarar explicitamente a cardinalidade permitida entre fluxo, unidade de transporte, envelope, documento e valor sintático. Relações um-para-um, um-para-muitos, muitos-para-um ou cardinalidade variável precisam de definição e limites. Também deverá especificar qual camada delimita cada unidade e como bytes residuais são interpretados.

### 4.2 Fixação de versão

Antes de avaliar um cenário, o registro deverá fixar o identificador e a versão do perfil, além da configuração efetiva. A atualização posterior do perfil não altera retroativamente o oráculo usado em execução anterior.

**Critério de saída:** modelo sem sobreposição semântica; cardinalidades e camadas formais; perfil imutavelmente identificado no escopo de cada cenário; oráculo e observação separados.  
**Estado:** proposta documental; A111-03 permanece ABERTO.

## 5. E112-04 — Comparabilidade de alegações, dependência de fontes e evidência negativa (responde A111-04)

### 5.1 Identidade da alegação

Cada alegação deverá identificar, quando aplicável: variável/propriedade, definição operacional, população/universo, unidade de análise, localização, período, método, unidade de medida, tolerância e incerteza. Dois registros não serão considerados contraditórios apenas porque apresentam valores ou descrições diferentes.

### 5.2 Relação entre fontes

Registrar relações conhecidas de derivação, citação, reprodução, sindicância, cópia, dependência metodológica ou independência não demonstrada. Contagem de documentos não equivale a contagem de fontes independentes.

### 5.3 Ausência e evidência negativa

Manter distinções entre:
- peça não anexada ao registro;
- peça não localizada na busca descrita;
- ausência no conjunto consultado;
- busca sem resultado, com método e cobertura declarados;
- observação/medição negativa, com método, sensibilidade e limites;
- evidência positiva;
- evidência conflitante ou insuficiente.

Uma observação negativa só sustenta inferência dentro dos limites do método, cobertura, sensibilidade e período. Busca sem resultado não prova inexistência universal.

### 5.4 Agregação

A agregação deverá declarar regra, escopo, fontes incluídas/excluídas, dependências, incerteza, critérios de suficiência e tratamento de divergências. Critérios podem variar por classe de alegação, mas cada variação precisa ser justificada e versionada.

**Critério de saída:** esquema de alegação e proveniência; critérios de comparabilidade; política de dependência e suficiência por classe; exemplos de contradição verdadeira, divergência aparente, busca negativa e medição negativa.  
**Estado:** proposta documental; A111-04 permanece ABERTO.

## 6. E112-05 — Tipagem das relações de comparação e oráculos para não determinismo (responde A111-05)

Não se deve tratar igualdade, equivalência, conformidade, refinamento e comparação estatística como sinônimos. Propõe-se uma ficha independente para cada relação:

- nome e definição formal;
- domínio e tipos de objetos comparáveis;
- perfil, versão e ambiente;
- entradas, traços e condições de execução;
- observáveis, efeitos laterais e ordem relevante;
- normalização permitida e justificativa;
- falhas, timeouts, interrupções e saídas parciais;
- aleatoriedade, concorrência e fontes de não determinismo;
- oráculo e critério de decisão;
- propriedades matemáticas exigidas pela categoria escolhida.

Se a relação for equivalência matemática, reflexividade, simetria e transitividade deverão ser demonstradas no domínio definido. Se for conformidade ou refinamento, deverão ser especificadas as relações de direção e preservação correspondentes. Se for comparação estatística, deverão ser definidos desenho experimental, hipótese, métrica, amostra, incerteza e critério de decisão; não se converterá resultado probabilístico em certeza absoluta.

Normalização não poderá eliminar observáveis relevantes sem autorização expressa do contrato. Resultados não determinísticos deverão preservar distribuição, variação ou limites, conforme método futuro aprovado.

**Critério de saída:** catálogo formal de relações, domínios e oráculos; demonstração das propriedades pertinentes; casos determinísticos e não determinísticos descritos sem confusão terminológica.  
**Estado:** proposta documental; A111-05 permanece ABERTO.

## 7. E112-06 — Baseline, atomicidade e histórico de requisitos (responde A111-06)

### 7.1 Atomicidade

Um requisito candidato deverá expressar uma obrigação verificável principal. Enunciados com múltiplas obrigações independentes deverão ser decompostos, mantendo relação de origem e sem apagar o requisito anterior. A decomposição não poderá alterar silenciosamente o significado nem o peso da cobertura.

### 7.2 Baseline e autoridade

Cada baseline deverá possuir identificador, versão, data de referência, escopo, conteúdo congelado e autoridade de aprovação. A errata ou alteração posterior cria nova versão; não modifica a baseline histórica.

### 7.3 Ciclo de vida e cobertura

Separar estado do requisito, método de verificação, resultado, evidência e decisão de aprovação. Estados candidatos como PROPOSTO, APROVADO, IMPLEMENTADO, VERIFICADO, BLOQUEADO, SUBSTITUÍDO e REVOGADO precisam de definições e transições. `VERIFICADO` não significa automaticamente `APROVADO`.

Cada relatório de cobertura deverá indicar baseline, conjunto de requisitos, numerador, denominador, exclusões, não aplicáveis, itens bloqueados, método e classe de evidência. Requisitos divididos, consolidados ou substituídos exigem regra de contabilização explícita para impedir mudanças silenciosas no denominador.

**Critério de saída:** catálogo atômico e versionado, baseline com autoridade identificada, histórico de alterações e cálculo reproduzível de cobertura por classe de evidência.  
**Estado:** proposta documental; A111-06 permanece ABERTO.

## 8. E112-07 — Modelo temporal com intervalos, incerteza e tipos de revisão histórica (responde A111-07)

### 8.1 Representação temporal

Cada tempo deverá declarar se representa instante ou intervalo; escala; fuso quando aplicável; precisão; incerteza; origem do relógio; método de aquisição; e convenção dos limites do intervalo. Instantes e intervalos com incerteza sobreposta podem não permitir ordenação.

Não se deve inventar ordem total a partir de timestamps incompatíveis ou imprecisos. Relações temporais devem poder registrar ANTERIOR, POSTERIOR, SOBREPOSTO ou NÃO_DETERMINÁVEL, caso essas categorias venham a ser aprovadas e formalizadas.

### 8.2 Tipos de alteração histórica

Separar ao menos conceitualmente:
- correção: retifica informação anterior, com motivo e vínculo;
- retratação: retira sustentação de uma afirmação, preservando o registro anterior;
- supersessão: uma versão posterior passa a ser a referência vigente, sem apagar a anterior;
- revogação: invalida autorização, chave, decisão ou evidência dentro de escopo declarado;
- anotação: acrescenta contexto sem alterar a afirmação anterior.

Cada tipo exige autoridade, escopo, tempo efetivo, tempo de registro, justificativa e regra de impacto. Esses nomes são candidatos e não constituem política aprovada.

### 8.3 Causalidade

Relações causais devem ser validadas separadamente de referências documentais. Forks e merges precisam preservar os ramos de origem; ciclos causais devem ser identificados; timestamps isolados não provam causalidade.

**Critério de saída:** modelo temporal intervalar, regras de comparabilidade e não ordenabilidade, tipos de revisão histórica e validação de causalidade aprovados e testáveis.  
**Estado:** proposta documental; A111-07 permanece ABERTO.

## 9. E112-08 — Semântica de arestas, composição e snapshots do grafo (responde A111-08)

Cada aresta deverá identificar: edge_id, tipo, origem e versão, destino e versão, direção, escopo, validade temporal, evidência, autoridade, estado e versão do vocabulário. A identidade de um nó não poderá apontar ambiguamente para várias versões.

### 9.1 Composição

Construir uma matriz de composição que declare, para cada par de tipos de aresta, se a composição é permitida, proibida ou indeterminada, e qual significado possui. Não se presume transitividade para `depende de`, `verifica`, `deriva de`, `contradiz`, `substitui` ou `revoga`.

### 9.2 Ciclos e impacto

Definir quais tipos admitem ciclos, como detectar e reportar componentes cíclicos e quais ciclos representam erro, recursão legítima ou indeterminação. O impacto deve ser calculado sobre snapshot identificado e distinguir caminho direto, caminho transitivo autorizado, caminho potencial e ausência de caminho no snapshot.

Um relatório de impacto deverá apresentar a cadeia de arestas que sustenta cada conclusão e a versão de cada nó. A ausência de caminho no snapshot não prova inexistência de dependência fora dele.

**Critério de saída:** catálogo de arestas e matriz de composição; política de ciclos; snapshot versionado; algoritmo e explicação reproduzíveis de impacto.  
**Estado:** proposta documental; A111-08 permanece ABERTO.

## 10. E112-09 — Máquinas de estado independentes e transições justificadas (responde A111-09)

Não se deve colapsar resultado, evidência, aplicabilidade, operação, aprovação e validade temporal em um único estado global. Cada dimensão deverá possuir máquina própria ou declarar formalmente por que compartilha uma máquina.

Para cada transição, especificar:
1. estado de origem e destino;
2. evento causador e pré-condições;
3. autoridade habilitada;
4. evidência e justificativa obrigatórias;
5. efeitos sobre estados relacionados;
6. comportamento diante de repetição, concorrência e evento atrasado;
7. reversão, suspensão, reabertura ou impossibilidade de retorno;
8. registro histórico preservado.

Validade temporal deverá permanecer separada do momento em que o estado foi observado e registrado. A transição não pode apagar atribuições anteriores. Conflitos simultâneos devem ser mantidos até processo de resolução definido.

**Critério de saída:** tabelas completas de transição por dimensão, regras de concorrência e reabertura, intervalos temporais e autoridade aprovados; cenários de fronteira especificados.  
**Estado:** proposta documental; A111-09 permanece ABERTO.

## 11. E112-10 — Manifesto reproduzível e cardinalidade da rastreabilidade (responde A111-10)

### 11.1 Relações de rastreabilidade

Definir relações tipadas e cardinalidades entre requisito, achado, decisão, cenário, fixture, execução, observação e conclusão. Relações um-para-muitos e muitos-para-muitos deverão possuir identificadores próprios; nenhuma ligação será inferida apenas pela proximidade de nomes.

Um cenário exploratório sem requisito pode permanecer no repositório, mas deverá ser identificado como exploração e não contado como cobertura formal. Cenário, fixture e execução são objetos distintos.

### 11.2 Manifesto por revisão

Cada revisão deverá registrar, quando efetivamente obtidos:
- repositório e caminho;
- branch/ref e commit completo consultado;
- SHA do blob retornado pelo GitHub;
- digest independente dos bytes, algoritmo e procedimento, somente se calculado;
- faixa de linhas ou seção examinada;
- data e método de aquisição;
- versão do esquema/manifesto;
- arquivos esperados, recuperados, não recuperados e não comparados;
- limitações de acesso, truncamento ou conteúdo.

SHA de commit, SHA de blob e digest independente são identificadores diferentes. Uma URL para branch mutável não substitui referência ao commit. Recuperar um arquivo confirma a recuperação daquele conteúdo naquele momento, não a completude de todo o histórico nem sua autenticidade universal.

### 11.3 Cenários históricos

T106 e T108 só poderão ser declarados recuperados ou cobertos após localizar e comparar seus conteúdos originais. Se o material não estiver disponível, registrar a lacuna e manter a cobertura como indeterminada. Não reconstruir cenário histórico por inferência.

**Critério de saída:** manifesto versionado; relações e cardinalidades explícitas; snapshots identificáveis; lacunas históricas reportadas; matriz reproduzível sem cobertura presumida.  
**Estado:** proposta documental; A111-10 permanece ABERTO.

## 12. Matriz de correspondência dos achados A111

| Achado | Resposta documental | Resultado após a errata |
|---|---|---|
| A111-01 | Seção 2 | Contrato de tipos e invariantes proposto; aprovação pendente |
| A111-02 | Seção 3 | Identidade e idempotência estruturadas; regras finais pendentes |
| A111-03 | Seção 4 | Perfil/cenário/oráculo/observação separados; cardinalidades pendentes |
| A111-04 | Seção 5 | Comparabilidade e dependência de fontes estruturadas; suficiência pendente |
| A111-05 | Seção 6 | Relações de comparação tipadas; formalização e oráculos pendentes |
| A111-06 | Seção 7 | Baseline e cobertura estruturadas; autoridade e catálogo pendentes |
| A111-07 | Seção 8 | Tempos e revisões históricas estruturados; política pendente |
| A111-08 | Seção 9 | Composição e snapshots propostos; semântica final pendente |
| A111-09 | Seção 10 | Máquinas por dimensão propostas; transições pendentes |
| A111-10 | Seção 11 | Manifesto e cardinalidade propostos; recuperação histórica pendente |

Nenhum A111 é encerrado por esta errata. A103, A105, A107 e A109 permanecem em seus estados documentados; não há encerramento retroativo.

## 13. Cenários T112 — propostas documentais, não executadas

| ID | Cenário | Resultado documental esperado |
|---|---|---|
| T112-01 | Campo obrigatório omitido, campo não aplicável e campo desconhecido serializados de forma idêntica | Exigir distinção tipada ou rejeitar serialização ambígua |
| T112-02 | Mesmo event_id em payloads divergentes e evento repetido após reinício | Distinguir colisão, duplicata e nova ocorrência |
| T112-03 | Oráculo normativo difere da observação de execução | Registrar expectativa e observação separadamente, com divergência |
| T112-04 | Fontes derivadas de uma mesma origem são apresentadas como independentes | Registrar dependência e impedir contagem automática como confirmações independentes |
| T112-05 | Relação de comparação chamada equivalência sem domínio definido | Bloquear a alegação até definição e propriedades aplicáveis |
| T112-06 | Requisito de baseline é dividido em nova versão | Preservar baseline anterior e explicitar regra do novo denominador |
| T112-07 | Intervalos temporais sobrepostos não determinam ordem | Registrar não ordenabilidade, sem criar sequência artificial |
| T112-08 | Caminho do grafo combina arestas sem regra de composição | Não inferir impacto transitivo |
| T112-09 | Transição de estado ocorre sem autoridade ou evento causador | Marcar transição inválida ou indeterminada conforme política futura |
| T112-10 | Referência histórica aponta para branch mutável sem snapshot | Marcar proveniência incompleta para reprodução histórica |

**Estado:** dez cenários documentais; nenhum fixture foi criado e nenhum teste foi executado.

## 14. Decisões reservadas ao autor

Continuam reservadas ao autor as escolhas finais sobre: enumerações e álgebra dos domínios; esquema de eventos e identidade; protocolo/framing; política de evidência; relações de comparação; baseline e governança de requisitos; representação temporal; semântica do grafo; máquinas de estado; manifesto, retenção, autenticação e tecnologias. Esta errata não seleciona alternativas em nome do autor.

## 15. Estado real e conclusão

**Realizado documentalmente:** resposta estruturada aos dez achados A111; propostas de contratos tipados, identidade e idempotência de eventos, separação perfil/oráculo/observação, comparabilidade de evidências, relações de comparação, baseline de requisitos, temporalidade, semântica de grafo, máquinas de estado e manifesto de proveniência; dez cenários T112.

**Não realizado:** aprovação do autor; congelamento normativo; implementação; criação de fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de qualquer achado.

**Conclusão:** o Caderno 112 torna as respostas aos A111 mais explícitas e rastreáveis, mas permanece uma proposta documental. Não demonstra implementação, correção operacional ou segurança. Os dez achados A111 continuam ABERTOS até cumprimento dos critérios de saída e decisões necessárias.

**Preservação:** Fórmulas 001–122, Cadernos 001–111 e o contrato matemático LP/Farkas permanecem preservados, sem renumeração, substituição ou alteração por esta errata.

**Próxima etapa recomendada:** Caderno Técnico Experimental 113 — revisão adversarial do Caderno 112, verificando consistência entre os dez blocos, conflitos entre regras propostas, ambiguidades de serialização e dependências ainda não explicitadas.
