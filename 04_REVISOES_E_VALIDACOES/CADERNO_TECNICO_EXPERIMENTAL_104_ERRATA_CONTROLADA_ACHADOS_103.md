# Caderno Técnico Experimental 104 — Errata controlada dos achados adversariais do Caderno 103

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** proposta documental de errata controlada; não aprovada, não congelada, não implementada e não validada computacionalmente  
**Base documental:** Cadernos 072, 084, 102 e 103  
**Escopo:** responder documentalmente aos achados A103-01 a A103-10, separar esclarecimentos de decisões pendentes e estabelecer uma trilha de aceitação sem antecipar escolhas reservadas ao autor.

## 1. Objetivo e regra de preservação

Este caderno dá continuidade à revisão adversarial registrada no Caderno 103. Seu objetivo não é declarar resolvidos os dez achados, mas transformar cada crítica em um conjunto rastreável de: (a) esclarecimento documental que pode ser proposto sem escolher tecnologia; (b) decisão normativa ainda necessária; (c) evidência de implementação ou teste que será exigida; e (d) condição explícita para eventual encerramento.

Os Cadernos 001–103, as Fórmulas 001–122, os registros históricos e as condições matemáticas do contrato LP/Farkas do Caderno 072 permanecem preservados. Este documento não altera fórmulas, não renumera registros, não substitui versões anteriores e não declara aprovada nenhuma proposta anterior apenas por ela estar publicada no repositório.

**Regra de interpretação:** publicação, commit, revisão documental ou ausência de objeção não equivalem a aprovação normativa, implementação, teste, validação independente ou auditoria.

## 2. Vocabulário de estado e força das afirmações

Para impedir que uma resposta textual seja confundida com resultado técnico, cada item deste caderno deve ser lido segundo as seguintes classes:

- **Esclarecimento proposto:** explicita uma distinção ou requisito, sem afirmar que existe implementação.
- **Decisão pendente:** exige escolha explícita do autor ou autoridade formalmente designada.
- **Evidência pendente:** exige artefato, registro histórico, experimento, teste ou revisão identificável.
- **Não demonstrado:** não há evidência suficiente no material examinado para afirmar conformidade.
- **INDETERMINADO:** a informação não pode ser concluída com os elementos disponíveis; não equivale a aprovação, reprovação ou zero.
- **Encerrado:** somente após cumprimento dos critérios previamente definidos e registro explícito da autoridade competente.

Os estados podem coexistir em dimensões diferentes. Um achado pode estar documentalmente respondido em parte e continuar aberto por depender de decisão ou teste.

## 3. E104-01 — Evidência de framing, promoção e revogação (responde A103-01)

### 3.1 Esclarecimento proposto

Toda afirmação sobre framing deve apontar para uma ficha de evidência vinculada, no mínimo, a: identificador da unidade; sessão/época; protocolo e versão declarados; perfil e configuração; versão do adaptador; artefatos de entrada e saída; método de verificação; resultado; limites da conclusão; e referência imutável à execução correspondente.

Os níveis descritos no Caderno 102 continuam sendo categorias distintas: evento observado, consistência estrutural, framing validado e origem autenticada. A existência de evidência em um nível não promove automaticamente a afirmação ao nível seguinte. Um log do próprio componente pode demonstrar que o componente emitiu uma declaração; isoladamente, não demonstra a verdade independente dessa declaração.

Uma revogação deve ser registrada como novo evento, sem apagar a evidência anterior. O evento precisa indicar a regra violada, a versão/configuração afetada, as unidades e conclusões potencialmente dependentes, a justificativa e a necessidade de reprocessamento. Não se presume que uma falha invalide todo o histórico nem que afete apenas uma unidade: o escopo precisa ser demonstrado.

### 3.2 Decisões e evidências pendentes

- Definir quais protocolos e perfis serão suportados.
- Definir os critérios objetivos de promoção entre níveis.
- Definir autoridade para aprovar adaptadores, perfis, raízes de confiança e revogações.
- Definir como identificar dependências e propagar revogações.
- Produzir casos reproduzíveis de promoção legítima, promoção indevida e revogação parcial/ampla.

**Estado:** esclarecimento proposto; critérios operacionais, governança e testes pendentes. A103-01 permanece aberto.

## 4. E104-02 — Semântica de P/C/L e quatro estados (responde A103-02)

### 4.1 Separação obrigatória de dimensões

A enumeração TRUE, FALSE, UNKNOWN e NOT_APPLICABLE não define, sozinha, uma álgebra de combinação. Antes de construir tabela exaustiva, a especificação deverá separar explicitamente:

1. **Proposição:** o que está sendo afirmado por P, C ou L.
2. **Evidência:** qual observação sustenta ou não sustenta a proposição.
3. **Aplicabilidade:** se o teste faz sentido para aquela unidade e perfil.
4. **Estado operacional:** em que etapa o processamento se encontra e se foi interrompido.

P, C e L não podem mudar de significado entre documentos ou camadas. UNKNOWN não significa FALSE; NOT_APPLICABLE não significa TRUE; ausência de dado não prova ausência do fenômeno. Contradição entre fontes deve ser representada como conflito ou indeterminação segundo regra versionada, e nunca resolvida silenciosamente.

O orçamento B do parser continua conceitualmente distinto do comprimento total da unidade e do limite do transporte, conforme a distinção registrada no Caderno 102. O significado de B, sua unidade e seu ponto de medição precisam permanecer explícitos em qualquer perfil.

### 4.2 Artefato exigido antes de congelamento

A futura tabela de combinação deve conter todas as combinações possíveis para os predicados efetivamente definidos, indicar combinações impossíveis, resultado ou estado indeterminado, justificativa e mapeamento para o catálogo normativo do Caderno 072. A tabela não poderá criar códigos de resultado por conveniência nem alterar o catálogo matemático sem errata própria.

### 4.3 Pendências

- Fixar formalmente os predicados P, C e L.
- Definir tratamento de conflito entre fontes e evidências insuficientes.
- Produzir a tabela exaustiva e demonstrar consistência com o catálogo 072.
- Submeter a tabela à decisão do autor antes de tratá-la como normativa.

**Estado:** separação conceitual proposta; álgebra, tabela e aprovação pendentes. A103-02 permanece aberto.

## 5. E104-03 — Identidade, sequência, replay, concorrência e reinício (responde A103-03)

### 5.1 Invariantes propostos, independentes de tecnologia

Qualquer perfil de transporte ou adaptador deverá demonstrar:

- associação inequívoca entre evento, sessão e unidade;
- escopo e regra de geração dos identificadores;
- unidade dos offsets, quando existentes, expressa em octetos;
- regra de ordenação, lacuna, repetição e sobreposição;
- distinção entre retransmissão legítima e replay;
- isolamento do estado de parsing entre unidades;
- comportamento determinístico diante de eventos concorrentes;
- recuperação após interrupção sem reutilização ambígua de estado;
- política explícita para evento recebido após término da unidade.

A especificação deverá distinguir identidade lógica da unidade, identidade da sessão e identidade do evento. Um identificador isolado não prova autenticidade nem continuidade. A recuperação após falha não poderá ser presumida segura apenas porque uma nova sessão recebeu outro nome.

### 5.2 Decisões pendentes

A escolha entre sequência monotônica, offsets, identificadores aleatórios, nonce, época ou combinação desses mecanismos depende do protocolo e do modelo de ameaças. Este caderno não escolhe algoritmo, tamanho de identificador, janela de replay nem política temporal.

### 5.3 Evidência exigida

Casos de execução deverão cobrir duplicação, reordenação, lacuna, sobreposição, reinício, crash, retransmissão e concorrência. A mesma sequência lógica de eventos deverá produzir o mesmo resultado sob o perfil fixado; estados de unidades distintas nunca poderão ser misturados.

**Estado:** invariantes propostos; perfil concreto e testes pendentes. A103-03 permanece aberto.

## 6. E104-04 — Modelo de ameaças e aceitação de risco (responde A103-04)

### 6.1 Estrutura mínima proposta

Antes de selecionar mecanismo criptográfico, armazenamento, atualização ou rollback, cada ameaça deverá ser documentada por uma linha rastreável contendo:

| Campo | Conteúdo exigido |
|---|---|
| Ativo | O que precisa ser protegido |
| Propriedade | Integridade, autenticidade, confidencialidade, disponibilidade ou outra propriedade definida |
| Adversário | Perfil e capacidades considerados |
| Pré-condições | Acesso e condições necessárias |
| Superfície | Componente, interface ou fronteira afetada |
| Cenário | Sequência plausível de abuso ou falha |
| Impacto | Consequência técnica e operacional |
| Controle | Medida proposta e sua finalidade |
| Evidência | Teste, análise ou artefato que demonstra o controle |
| Risco residual | O que continua possível após o controle |
| Aceitação | Autoridade e justificativa para aceitar o risco residual |

O modelo deverá declarar exclusões e pressupostos, inclusive dependências externas, comprometimento de ambiente, administrador malicioso, perda de credencial, falha de relógio, indisponibilidade, backup e cadeia de distribuição.

Digest, assinatura, autenticação, armazenamento de chaves e rollback são propriedades e mecanismos distintos. Nenhum deve ser descrito como proteção absoluta. Integridade de conteúdo não prova, por si só, autoria, origem, data correta ou segurança do ambiente.

### 6.2 Pendências

- Elaborar o modelo de ameaças concreto para o escopo real do sistema.
- Identificar controles e critérios de teste.
- Definir quem pode aceitar risco residual.
- Obter revisão especializada antes de qualquer declaração de segurança.

**Estado:** estrutura proposta; análise concreta, decisão de risco e revisão especializada pendentes. A103-04 permanece aberto.

## 7. E104-05 — Recuperação histórica do Caderno 084 e decisão nova (responde A103-05)

### 7.1 Regra de não retroatividade

A recuperação histórica e a decisão normativa nova são processos diferentes e não podem ser fundidos.

**Reconstrução histórica:** examina texto, commits, mensagens e registros disponíveis para determinar o que efetivamente foi proposto, decidido, aprovado ou congelado no passado. Cada conclusão deve citar a evidência. Ausência de registro não autoriza inferir aprovação.

**Decisão nova:** se o status histórico não puder ser comprovado, o estado histórico permanece INDETERMINADO. O autor poderá tomar uma decisão nova, datada e versionada, com justificativa, escopo, alternativas consideradas e efeitos prospectivos. Essa decisão não poderá ser descrita como se fosse a aprovação original do Caderno 084.

**Migração:** qualquer alteração futura deverá preservar a versão anterior, indicar compatibilidade, artefatos afetados e plano de transição. A migração não reescreve o histórico.

### 7.2 Estado documental

O Caderno 084 contém decisões propostas para uma versão candidata, inclusive a proposta sobre chaves duplicadas. O Caderno 072 registra o contrato LP/Farkas como proposta documental não congelada e mantém decisões abertas. A presença dessas propostas não comprova, por si só, aprovação formal posterior.

### 7.3 Pendências

- Concluir busca documental por registro explícito de aprovação/congelamento.
- Registrar a conclusão com referências verificáveis.
- Se não houver prova suficiente, manter INDETERMINADO.
- Solicitar ao autor decisão nova apenas quando as alternativas e consequências estiverem apresentadas com clareza.

**Estado:** reconstrução conclusiva não demonstrada; nenhuma decisão nova tomada por este caderno. A103-05 permanece INDETERMINADO/aberto.

## 8. E104-06 — Contadores, transações, rollback e concorrência (responde A103-06)

### 8.1 Distinções propostas

Os contadores já distinguidos no Caderno 102 não devem ser somados ou usados como substitutos uns dos outros: octetos recebidos, aceitos e consumidos; escalares decodificados; nomes lexicais completos; membros sintaticamente completos; entradas retidas e liberadas.

Cada contador deverá declarar unidade, escopo, evento que autoriza incremento, ponto de confirmação, política de overflow, concorrência, persistência, recuperação e natureza normativa ou diagnóstica. A especificação deve diferenciar liberação lógica de memória, remoção de estrutura e devolução física de memória ao ambiente.

A atualização de estado e o incremento associado precisam ter uma fronteira transacional definida. Se houver falha entre operações, a recuperação deverá ser idempotente ou registrar compensação verificável. Reprocessar o mesmo bloco não poderá duplicar efeitos confirmados. Overflow jamais poderá produzir wraparound que pareça um valor menor válido.

### 8.2 Pendências

- Definir máquina de estados e fronteiras de confirmação.
- Definir política de overflow e persistência.
- Definir comportamento concorrente e recuperação após crash.
- Criar testes de repetição, interrupção, retomada, cancelamento e rollback.
- Demonstrar invariantes entre parser incremental e execução de referência.

**Estado:** requisitos documentais propostos; modelo transacional e testes pendentes. A103-06 permanece aberto.

## 9. E104-07 — Privacidade, retenção e integridade dos logs (responde A103-07)

### 9.1 Política mínima a especificar

Cada campo de log deverá ter finalidade, classificação, necessidade, acesso autorizado, retenção e método de descarte. A política deverá distinguir dados operacionais, identificadores, metadados, conteúdo analisado, segredos e evidências externas.

Não se presume que hash ou pseudônimo torne um dado anônimo. Hashes de conteúdo previsível podem permitir confirmação por tentativa; identificadores persistentes e timestamps podem facilitar correlação. Payload integral, credenciais, tokens e segredos não devem ser registrados por padrão.

A integridade do registro, a identidade do emissor, a confiabilidade do relógio e a cadeia de custódia são requisitos separados. Uma cadeia de hashes, se futuramente adotada, precisará de modelo de ameaça, gestão de chaves, proteção contra truncamento e política de ancoragem; não provará automaticamente autoria ou tempo verdadeiro.

### 9.2 Pendências

- Aprovar schema de logs e lista de campos permitidos/proibidos.
- Definir acesso, retenção, descarte, backup, exportação e resposta a incidentes.
- Avaliar riscos de reidentificação e exposição.
- Definir e testar mecanismo de integridade compatível com o modelo de ameaças.

**Estado:** política proposta em nível de requisitos; schema, prazos e mecanismos pendentes. A103-07 permanece aberto.

## 10. E104-08 — Gramática JSON, Unicode, limites e precedência (responde A103-08)

### 10.1 Separação de camadas

A futura especificação deverá distinguir: recepção de octetos; decodificação UTF-8; análise lexical; análise sintática; validação estrutural do envelope; validação semântica do schema; e avaliação matemática. Um erro em uma camada não deve ser descrito como se tivesse sido detectado por outra.

O mesmo fluxo lógico de octetos, sob o mesmo perfil e limites, deverá produzir o mesmo resultado e os mesmos offsets, independentemente da fragmentação de transporte. A implementação poderá adiar diagnóstico enquanto faltar informação para decidir; não poderá escolher diagnóstico diferente apenas porque os blocos chegaram em tamanhos distintos.

### 10.2 Decisões que precisam constar explicitamente no perfil

- BOM no início do documento;
- UTF-8 inválido e sequências incompletas;
- escapes Unicode e surrogate isolado ou em par;
- igualdade de nomes de chaves após decodificação;
- política de chaves duplicadas, global ou restrita;
- números extremos e limites numéricos;
- profundidade máxima, quantidade de tokens e tamanho de strings;
- limite de octetos e comportamento em fronteira de bloco;
- tipos permitidos na raiz;
- espaços permitidos;
- dados residuais após o valor raiz;
- precedência entre erros lexicais, sintáticos, semânticos e limites de recurso;
- diferença entre primeiro erro demonstrável e primeiro erro reportado.

O Caderno 084 registra uma proposta de proibição global de chaves duplicadas após decodificação para a versão candidata 0.1.0. Este Caderno 104 preserva esse registro como proposta histórica; não o declara aprovado nem o substitui por outra política. O status deverá ser resolvido na trilha de governança do E104-05.

### 10.3 Gramática e oráculos

Antes de implementar, deverá ser selecionada e identificada a gramática JSON de referência, com perfil versionado que declare as restrições próprias do projeto. Cada caso de conformidade deverá conter bytes exatos, fragmentação, perfil, limites, estado inicial, resultado esperado, camada, offset e código de diagnóstico esperado.

### 10.4 Pendências

Todas as escolhas da seção 10.2, a gramática de referência, a precedência formal e a suíte de oráculos continuam pendentes. Nenhuma política de parser é considerada aprovada por este texto.

**Estado:** plano de especificação proposto; decisões normativas e fixtures executáveis pendentes. A103-08 permanece aberto.

## 11. E104-09 — Aquisição, proveniência e cadeia de custódia (responde A103-09)

### 11.1 Registro de aquisição proposto

A proveniência deverá começar no primeiro ato de aquisição conhecido, não apenas quando o artefato entra no repositório interno. O registro deverá distinguir:

- fonte e responsável declarado;
- método e contexto da aquisição;
- data/hora, fuso e incerteza conhecida;
- identificação da cópia recebida;
- verificação de integridade realizada e seu alcance;
- armazenamento e controle de acesso;
- cópias, transferências, transformações e revisões;
- incidentes, lacunas e revogações;
- relação entre original preservado e derivados.

Integridade do arquivo, autenticidade da fonte, confiabilidade do relógio e independência do revisor são afirmações diferentes. Um digest pode apoiar a detecção de alteração após um ponto de referência, mas não prova que o artefato já estava íntegro antes da aquisição.

### 11.2 Classificação de revisão

As expressões autoinspeção, revisão interna, revisão externa e auditoria independente deverão ser usadas conforme evidências de identidade, competência, escopo, método, conflitos e independência. A revisão documental realizada durante a elaboração dos Cadernos 103–104 não deve ser promovida a auditoria independente.

### 11.3 Pendências

- Definir processo de aquisição e preservação de originais.
- Definir relógio, incerteza temporal e cadeia de custódia.
- Definir proteção contra comprometimento do repositório e da conta.
- Estabelecer critérios verificáveis para qualificar revisão externa ou auditoria independente.

**Estado:** requisitos propostos; processo e evidência de cadeia de custódia pendentes. A103-09 permanece aberto.

## 12. E104-10 — Máquina de estados, transições e autoridade de encerramento (responde A103-10)

### 12.1 Dimensões que não devem ser confundidas

Os rótulos OPEN, DOCUMENTALLY_RESPONDED, DECISION_RECORDED, IMPLEMENTED, TESTED, VALIDATED e CLOSED não devem ser tratados automaticamente como uma única sequência linear. Um texto pode estar respondido documentalmente sem estar aprovado; uma implementação pode existir sem teste suficiente; um teste pode passar sem validação independente.

Propõe-se registrar separadamente, para cada achado:

1. estado documental;
2. estado da decisão normativa;
3. estado da implementação;
4. estado dos testes;
5. estado da validação;
6. estado de encerramento;
7. autoridade responsável;
8. evidências e versões que sustentam cada estado.

### 12.2 Regra de transição

Toda transição deve registrar estado anterior, estado novo, data, responsável, justificativa, evidência, escopo e dependências. Publicação de caderno não altera automaticamente os estados de implementação, teste ou validação. Reabertura acrescenta novo evento e preserva o encerramento anterior e sua base documental.

Os critérios de saída precisam ser definidos antes da execução do trabalho correspondente. Quando a decisão depende do autor, não pode ser inferida pelo assistente, por um commit ou por silêncio.

### 12.3 Pendências

- Escolher e aprovar o modelo de estados.
- Definir autoridade para cada classe de decisão.
- Aplicar o modelo aos dez achados e aos itens históricos relevantes.
- Demonstrar trilha de auditoria e reabertura sem perda de histórico.

**Estado:** modelo multidimensional proposto; governança e aplicação pendentes. A103-10 permanece aberto.

## 13. Casos de aceitação propostos para a próxima etapa — não executados

Os casos abaixo são requisitos de desenho de testes. Não são fixtures executáveis completos e não foram executados.

| ID | Requisito | Cenário mínimo | Evidência necessária |
|---|---|---|---|
| T104-01 | Promoção e revogação de framing | Adaptador muda de versão e uma unidade depende da regra alterada | Ficha de evidência, escopo de impacto e decisão de revogação |
| T104-02 | Semântica P/C/L | Combinações com UNKNOWN, NOT_APPLICABLE e fontes contraditórias | Tabela aprovada e oráculo por combinação |
| T104-03 | Replay e reinício | Evento repetido antes/depois de crash e em sessão concorrente | Estado esperado, sequência e prova de isolamento |
| T104-04 | Modelo de ameaças | Digest íntegro com emissor não autenticado e chave comprometida | Matriz ameaça-controle-risco residual |
| T104-05 | Histórico 084 | Não há evidência suficiente de aprovação anterior | Registro INDETERMINADO e decisão nova separada, se houver |
| T104-06 | Atomicidade | Crash entre atualização de estado e incremento de contador | Recuperação idempotente e contagens esperadas |
| T104-07 | Privacidade | Log contém identificador persistente e digest de dado previsível | Classificação, regra de retenção e teste de redação |
| T104-08 | Gramática JSON | UTF-8 fragmentado, surrogate isolado, duplicata e dados residuais | Perfil versionado, bytes exatos e diagnóstico esperado |
| T104-09 | Cadeia de custódia | Artefato alterado antes do primeiro registro confiável | Lacuna explicitada; nenhuma alegação de integridade original |
| T104-10 | Ciclo de vida | Achado encerrado recebe evidência contraditória | Reabertura rastreável sem apagar encerramento anterior |

**Estado dos testes:** 10 cenários propostos; 0 executados. Não há resultado de software a reportar.

## 14. Matriz consolidada de rastreabilidade

| Achado de origem | Resposta neste caderno | Dependência ainda necessária | Estado |
|---|---|---|---|
| A103-01 | Seção 3 | Critérios, autoridade, perfil e testes | Aberto |
| A103-02 | Seção 4 | Definições formais, tabela e aprovação | Aberto |
| A103-03 | Seção 5 | Protocolo concreto e testes de replay/recuperação | Aberto |
| A103-04 | Seção 6 | Modelo de ameaças e aceitação de risco | Aberto |
| A103-05 | Seção 7 | Evidência histórica ou decisão nova do autor | INDETERMINADO/aberto |
| A103-06 | Seção 8 | Modelo transacional e testes | Aberto |
| A103-07 | Seção 9 | Política aprovada, schema e validação | Aberto |
| A103-08 | Seção 10 | Decisões normativas, gramática e fixtures | Aberto |
| A103-09 | Seção 11 | Processo de aquisição e cadeia de custódia | Aberto |
| A103-10 | Seção 12 | Governança, máquina de estados e aplicação | Aberto |

## 15. O que foi e o que não foi realizado

**Realizado nesta entrega documental:**
- organização das dez respostas aos achados A103-01 a A103-10;
- separação explícita entre esclarecimento, decisão, evidência e encerramento;
- preservação da distinção entre reconstrução histórica e decisão nova;
- registro das dependências de governança, implementação e testes;
- definição de dez cenários de aceitação para detalhamento posterior;
- preservação expressa das Fórmulas 001–122 e do contrato matemático LP/Farkas do Caderno 072.

**Não realizado:**
- aprovação do autor ou congelamento normativo;
- recuperação conclusiva de eventual decisão histórica do Caderno 084;
- escolha de protocolo, algoritmo, gramática final ou política de chaves duplicadas;
- implementação de parser, adaptador, logs ou verificador;
- execução dos casos T104-01 a T104-10;
- testes automatizados, fuzzing, benchmark ou comparação diferencial;
- auditoria independente ou validação de segurança.

## 16. Próxima etapa recomendada

A próxima etapa deve ser uma revisão adversarial do próprio Caderno 104, com foco em contradições internas, dependências omitidas e afirmações que possam ser interpretadas como decisões já aprovadas. Em paralelo, deve ser preparado um quadro curto de decisões reservadas ao autor, sem preenchê-las por inferência.

Somente depois dessa revisão e das decisões de governança será adequado converter os requisitos em fixtures executáveis e, em etapa separada, iniciar implementação. A prioridade não é aumentar a quantidade de documentos: é aumentar a verificabilidade sem perder a identidade, o histórico ou o rigor do projeto.

**Estado final do Caderno 104:** proposta de errata documental elaborada; dez achados respondidos em nível de requisitos; nenhum achado declarado encerrado; dez cenários de aceitação propostos e não executados; sem implementação, testes computacionais, validação independente ou auditoria. Fórmulas 001–122 preservadas.
