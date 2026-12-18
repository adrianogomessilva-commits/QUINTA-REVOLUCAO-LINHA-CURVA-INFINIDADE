# Caderno Técnico Experimental 096 — Errata controlada para os achados do Caderno 095

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 084, 090–095  
**Escopo:** fronteira de bytes, BOM/UTF-8, snapshot e dependências, perfil genérico, Unicode, duplicatas, confiança, reprodução e classificação de maturidade.

## 1. Objetivo e limites

Esta errata responde aos dez achados A095-01 a A095-10. O objetivo é reduzir ambiguidades e tornar explícito o que pode ser decidido documentalmente, o que exige valores ainda não definidos e o que depende de arquitetura/implementação.

A errata não transforma requisitos em garantias já realizadas. Não foram executados parsers, fixtures, testes automatizados, fuzzing, benchmarks, comparação diferencial ou auditoria independente. Os dezesseis fixtures do Caderno 095 permanecem propostos e não executados.

Nenhum estado novo é criado. As classificações de pacote permanecem limitadas ao catálogo do Caderno 072. Estados de execução, confiança, ambiente e integridade administrativa permanecem metadados externos, não resultados matemáticos.

Fórmulas 001–122, Cadernos 001–095 e condições matemáticas LP/Farkas permanecem preservados. Esta errata não altera claims, certificados, statement_version, gramática racional ou resultados matemáticos do Caderno 072.

## 2. Resposta controlada aos achados

### E096-01 — Definição normativa de B e tratamento de EOF (responde A095-01)

Substituir a expressão ambígua “limite máximo inclusivo” por **orçamento máximo de octetos aceitos**, denotado `B` ou `max_accepted_bytes`, inteiro não negativo.

- Os offsets de octetos aceitos pertencem ao intervalo `0 ≤ offset < B`.
- Para `B = 0`, nenhum octeto é aceito; uma mensagem vazia pode ser válida no nível de transporte, mas seu conteúdo ainda será avaliado pelas fases aplicáveis.
- O primeiro octeto excedente, se sua existência for demonstrada pelo framing confiável, ocupa offset `B`. Seu valor não é entregue ao parser nem interpretado.
- Distinguir quatro contagens: octetos anunciados pelo framing; octetos disponibilizados/recebidos pela camada de transporte; octetos aceitos pelo parser; octetos excedentes descartados ou não consumidos. Não tratar essas quantidades como equivalentes.

**Regra de EOF/framing:**
1. Se o transporte fornecer, antes da análise, comprimento de mensagem confiável e vinculado ao enquadramento da mensagem, comparar esse comprimento com B sem ler o conteúdo excedente. Comprimento maior que B impede a validação integral sob o orçamento e produz `INDETERMINATE_RESOURCE_LIMIT`.
2. Se houver EOF observável após exatamente B octetos, não há excesso; o parser avalia o documento completo recebido.
3. Se a entrada for um fluxo sem comprimento confiável e sem EOF observado após B octetos, não sondar nem ler o octeto de offset B para descobrir se existe excesso. A execução fica `INDETERMINATE_RESOURCE_LIMIT`, pois não é possível provar que a mensagem terminou dentro do orçamento.
4. Se EOF for observado antes de B, o parser avalia o prefixo como mensagem completa e classifica eventual truncamento sintático/UTF-8 segundo as regras aplicáveis.
5. A camada de framing pode comunicar comprimento e término, mas não pode alterar, truncar ou reinterpretar bytes de modo não registrado.

A expressão “não inspecionar offset B ou superior” significa que o parser não recebe nem interpreta o valor de qualquer octeto além do orçamento. A implementação pode conhecer um comprimento de mensagem fornecido pelo framing, sem ler o conteúdo excedente. Se a arquitetura não oferecer esse metadado, aplica-se a regra conservadora do item 3.

**Pendente:** definir qual transporte/framing será normativo, como sua declaração de comprimento é autenticada/confiável e quais metadados são registrados. Não presumir que qualquer cabeçalho de comprimento fornecido pelo próprio pacote seja confiável.

### E096-02 — BOM, UTF-8 incompleto e precedência da evidência (responde A095-02)

Manter `REJECTED_MALFORMED` para BOM UTF-8 inicial completo e proibido pelo perfil. A sequência BOM só está demonstrada quando os três octetos `EF BB BF` foram aceitos, na posição inicial da mensagem.

- `EF BB BF` integralmente aceito no início: `REJECTED_MALFORMED`.
- `EF BB` seguido de EOF: UTF-8 incompleto; `REJECTED_MALFORMED`.
- `EF BB` sem EOF, quando B impede aceitar o próximo octeto: `INDETERMINATE_RESOURCE_LIMIT`.
- `EF` seguido, dentro do orçamento, de octeto incompatível com UTF-8: `REJECTED_MALFORMED`, pois a invalidade já está demonstrada.
- Se o limite ocorrer antes de a sequência poder ser decidida, não inferir BOM completo nem erro UTF-8 não demonstrado.
- BOM em posição diferente do início é tratado como conteúdo UTF-8 e depois avaliado pela gramática JSON; não se cria regra especial adicional.

**Precedência:** somente evidência completa dentro do orçamento pode sustentar uma rejeição por malformação. Um limite que impede obter a evidência necessária conduz a `INDETERMINATE_RESOURCE_LIMIT`. A ordem de eventos simultâneos será consolidada na tabela de transições do futuro contrato do parser; esta regra define o princípio, não todos os desempates.

### E096-03 — Snapshot: separar requisito de consistência, registro e garantia (responde A095-03)

Adotar três conceitos distintos:

1. **Snapshot lógico:** registro imutável em memória dos valores efetivamente selecionados para a execução.
2. **Conjunto materializado:** cópias/artefatos concretos usados na execução, evitando reabertura de caminhos mutáveis.
3. **Evidência de identidade:** hashes, assinaturas ou outros mecanismos cuja cobertura e confiança precisam ser especificadas separadamente.

Um snapshot lógico, isoladamente, não prova atomicidade, integridade, autenticidade nem que os componentes executados correspondem aos identificadores declarados.

Requisitos para futura implementação:
- capturar e materializar o perfil, o verificador e dependências antes da validação do pacote;
- calcular a identidade do conteúdo sobre os bytes efetivamente materializados/carregados;
- registrar a identidade real do executável/build e das dependências efetivamente usadas;
- impedir que fases posteriores reabram caminhos mutáveis para buscar novamente valores da configuração;
- vincular o relatório aos artefatos realmente consumidos;
- se a captura consistente não puder ser garantida, registrar bloqueio ambiental fora do veredito do pacote e não alegar reprodução exata.

Não prescrever algoritmo de hash, assinatura, chave, autoridade ou mecanismo de isolamento nesta errata. São decisões de arquitetura e confiança ainda pendentes.

### E096-04 — Dependências: remover promessa genérica de detectar toda mudança (responde A095-04)

Substituir “interromper se qualquer dependência mudar” por uma obrigação verificável e limitada:

- A execução deve usar artefatos imutáveis ou materializados antes do início das fases de validação.
- A identidade deve ser calculada/verificada no ponto em que o artefato é efetivamente carregado.
- A dependência não pode ser substituída silenciosamente entre identificação e uso.
- Se a plataforma não puder garantir esse vínculo, a execução não pode declarar snapshot consistente ou reprodução exata.
- Alterações posteriores em caminhos externos não afetam a cópia materializada já usada; se o processo voltar a consultar o caminho externo, essa consulta deve ser tratada como nova dependência e registrada.

A especificação não deve prometer detectar mudanças em recursos que o processo não observa. Monitoramento por timestamp, caminho ou metadado, sem vínculo ao conteúdo efetivamente usado, não é prova suficiente.

### E096-05 — Perfil genérico e orçamento do parser (responde A095-05)

O perfil de bootstrap deve governar integralmente E0a, P0, P1, P2 e P3, inclusive quando o schema é desconhecido. O perfil semântico só pode governar P4–P12, após E0b. E0b não altera retroativamente decisões de parsing genérico.

O perfil genérico deverá especificar, antes de implementação interoperável, limites com unidades e pontos de contabilização para:
- octetos aceitos;
- profundidade máxima;
- quantidade de tokens/eventos sintáticos;
- comprimento de string em bytes de origem e em valores decodificados;
- quantidade de membros por objeto;
- quantidade agregada de membros/chaves;
- retenção de chaves por objeto e total;
- memória auxiliar máxima;
- custo máximo de comparação ou uma operação limitada equivalente.

Nenhum valor numérico é inventado nesta errata. Até a publicação de valores concretos, unidade, regra de contagem e precedência, o perfil genérico permanece incompleto e o contrato não pode ser declarado implementável/interoperável.

Ao atingir limite necessário para concluir uma garantia, interromper com `INDETERMINATE_RESOURCE_LIMIT`. Não descartar chaves, truncar tokens, reduzir precisão ou continuar com garantia degradada sem declarar a perda. Um erro sintático só pode prevalecer se já estiver demonstrado por bytes aceitos, segundo a tabela normativa de primeira evidência; limites que impedem completar a análise não podem ser convertidos em malformação presumida.

### E096-06 — Decodificação de strings JSON e Unicode (responde A095-06)

Para o perfil estrito proposto:
- bytes literais de string devem ser UTF-8 válido;
- escapes JSON devem obedecer à gramática de escape definida pelo perfil;
- um par surrogate alto/baixo válido em escapes `\uXXXX` deve ser convertido em um único valor escalar Unicode;
- surrogate alto isolado, surrogate baixo isolado ou par inválido deve ser rejeitado como `REJECTED_MALFORMED`;
- sequências literais UTF-8 e sequências escapadas que resultem nos mesmos valores escalares são equivalentes para comparação de chaves;
- escapes hexadecimais com diferenças de caixa que decodifiquem para os mesmos valores são equivalentes;
- não aplicar NFC, NFD, NFKC, NFKD, case folding ou equivalência visual;
- U+0000 escapado é valor escalar válido em string JSON e deve ser preservado sem truncamento por terminador NUL interno.

A comparação deve operar sobre a sequência completa de valores escalares decodificados, nunca sobre bytes da grafia escapada, unidades UTF-16 isoladas ou prefixos truncados. O perfil deverá fixar a gramática JSON e a versão/referência normativa usada. Se a implementação não puder representar ou comparar os valores sem perda, deve interromper por limite/recurso, não substituir caracteres silenciosamente.

### E096-07 — Duplicatas: escopo por objeto e orçamento sem truncamento (responde A095-07)

Fixar a regra de semântica JSON: nomes de membros são comparados **dentro do mesmo objeto**. A mesma chave em objetos diferentes, inclusive objetos aninhados ou irmãos, não é duplicata por esse critério.

Para cada objeto:
- comparar nomes após decodificação completa para sequência de valores escalares;
- detectar duplicata antes de aceitar o objeto como estruturalmente válido;
- manter estado suficiente até o fechamento do objeto;
- liberar estado daquele objeto somente após seu encerramento válido;
- contabilizar retenção por objeto e agregada segundo limites do perfil;
- nunca comparar prefixos de chaves, nunca truncar silenciosamente e nunca descartar entradas ainda necessárias à garantia;
- se a chave ou a tabela não puder ser mantida/comparada integralmente dentro do orçamento, interromper com `INDETERMINATE_RESOURCE_LIMIT`.

**Reconciliação com Caderno 084:** a expressão “proibição global de chaves duplicadas” deve ser interpretada como obrigação de detectar duplicatas em todos os objetos do documento, não como proibição de repetir um nome em objetos distintos. Se a redação do Caderno 084 for lida como unicidade global no documento, esta errata a restringe e corrige para semântica por objeto. A interpretação não deve ser ocultada; deve constar em revisão e no futuro texto consolidado.

### E096-08 — Confiança e governança de perfis permanecem bloqueadores (responde A095-08)

Separar explicitamente:
- identidade do conteúdo do perfil;
- autenticidade do emissor;
- autorização para publicar/alterar;
- distribuição e seleção confiáveis;
- revogação/retirada;
- preservação e reprodução de versões históricas.

O pacote não pode escolher nem substituir a âncora de confiança ou o perfil bootstrap. A âncora deverá ser configurada fora do pacote e protegida por mecanismo independente, cuja escolha ainda depende de decisão arquitetural e governança.

Hash identifica conteúdo sob um algoritmo e cobertura definidos; por si só não autentica emissor nem autoriza publicação. Sem âncora de confiança e governança definidas, qualquer execução deve registrar o perfil como seleção administrativa não autenticada. Não alegar conformidade de produção, autenticidade ou cadeia de confiança estabelecida.

### E096-09 — Níveis de reprodução e registro de evidências (responde A095-09)

Separar quatro afirmações que não podem ser usadas como sinônimos:

1. **Inspeção documental:** análise dos registros disponíveis; não prova reexecução.
2. **Reprodução matemática:** recalcular condições LP/Farkas a partir da instância e do certificado preservados; não prova identidade do parser nem do ambiente original.
3. **Reprodução do parsing:** reprocessar bytes suficientes com versão do parser e perfil genérico identificados; não prova que o ambiente original foi reproduzido.
4. **Reprodução byte a byte da execução:** exige mensagem integral, framing, perfil/configuração, artefatos executáveis e dependências identificados, além de relatório cuja integridade/cobertura sejam verificáveis.

O relatório deverá, em futura versão, distinguir: mensagem original; framing; bytes recebidos; bytes aceitos; evento terminal; fase; perfil e configuração; artefatos realmente executados; estado de execução; veredito do pacote; resultado matemático. Campos ausentes devem ser marcados como não disponíveis, nunca preenchidos por inferência ou zero.

A canonicalização, o schema versionado do relatório, o algoritmo de digest, o domínio de cobertura e a política de retenção ainda não foram definidos. Portanto, esta errata estabelece os níveis conceituais, mas não autoriza alegação de identidade criptográfica ou reprodução byte a byte.

### E096-10 — Estados de maturidade documental e técnica (responde A095-10)

Adotar a seguinte escala descritiva, que não é catálogo de vereditos do pacote:

- **DRAFT:** redação inicial;
- **PROPOSED:** decisão redigida, ainda não aprovada;
- **DOCUMENTALLY_REVIEWED:** coerência confrontada documentalmente; não implica teste;
- **FIXTURE_SPECIFIED:** caso de teste definido, não executado;
- **FIXTURE_EXECUTED:** fixture efetivamente executado, com ambiente e resultado registrados;
- **IMPLEMENTATION_TESTED:** implementação executou a suíte registrada;
- **DIFFERENTIALLY_TESTED:** duas ou mais implementações independentes comparadas;
- **INDEPENDENTLY_REVIEWED:** revisão independente documentada;
- **FROZEN:** versão aprovada e congelada segundo governança definida.

Não avançar de estado por inferência. Um fixture proposto não é executado; uma execução não implica aprovação; testes de uma implementação não provam interoperabilidade; revisão documental não é auditoria independente. A governança de aprovação e congelamento continua pendente, logo nenhum documento atual pode receber FROZEN.

## 3. Tabela de transições: decisões que já podem ser afirmadas

| Situação demonstrada dentro do orçamento | Classificação/ação proposta |
|---|---|
| BOM completo EF BB BF na posição inicial | REJECTED_MALFORMED |
| Prefixo UTF-8 inválido já demonstrado | REJECTED_MALFORMED |
| UTF-8 incompleto e EOF efetivamente observado | REJECTED_MALFORMED |
| UTF-8 incompleto porque B impediu obter os bytes restantes e EOF não foi observado | INDETERMINATE_RESOURCE_LIMIT |
| JSON incompleto e EOF efetivamente observado | REJECTED_MALFORMED |
| JSON ainda incompleto em B, sem EOF/framing conclusivo | INDETERMINATE_RESOURCE_LIMIT |
| Comprimento confiável de mensagem maior que B | INDETERMINATE_RESOURCE_LIMIT |
| Exatamente B bytes e EOF observado | avaliar JSON/UTF-8 integral; não declarar excesso |
| Exatamente B bytes, sem EOF nem comprimento confiável | INDETERMINATE_RESOURCE_LIMIT |
| Limite de memória/tokens/chaves impede concluir parsing | INDETERMINATE_RESOURCE_LIMIT |
| Surrogate isolado ou par inválido sob o perfil estrito | REJECTED_MALFORMED |
| Duplicata de nome no mesmo objeto, após decodificação completa | REJECTED_MALFORMED |
| Mesmo nome em objetos distintos | não é duplicata por si só |
| Schema válido sintaticamente, mas não suportado | REJECTED_UNSUPPORTED_SCOPE, somente após fases genéricas aplicáveis |

Esta tabela não resolve toda simultaneidade entre eventos. A ordem completa de primeira evidência, com offsets, fase e limite, continua pendente de uma máquina de estados normativa. Nenhum estado fora do catálogo 072 é introduzido.

## 4. Matriz de resposta aos achados

| Achado | Resposta nesta errata | Situação real |
|---|---|---|
| A095-01 | E096-01 define B, offsets e regra conservadora de EOF | Proposta documental; framing concreto pendente |
| A095-02 | E096-02 define evidência completa de BOM e UTF-8 parcial | Proposta documental; tabela completa pendente |
| A095-03 | E096-03 separa snapshot, materialização e identidade | Requisito definido; mecanismo não implementado |
| A095-04 | E096-04 limita promessa de detecção de mudanças | Requisito definido; mecanismo não implementado |
| A095-05 | E096-05 exige orçamento genérico integral | Valores e unidades pendentes |
| A095-06 | E096-06 fixa semântica estrita de decodificação | Proposta; parser/fixtures não executados |
| A095-07 | E096-07 fixa escopo por objeto e proíbe truncamento | Correção documental proposta; verificar consolidação do Caderno 084 |
| A095-08 | E096-08 mantém confiança/governança como bloqueadores | Não resolvido arquiteturalmente |
| A095-09 | E096-09 separa quatro níveis de reprodução | Schema/canonicalização pendentes |
| A095-10 | E096-10 define escala de maturidade | Proposta documental |

## 5. Fixtures adicionais e revisão da suíte

Os dezesseis fixtures F095-01 a F095-16 continuam válidos como propostas. Acrescentar os seguintes casos:

- F096-01: B=0 com framing de comprimento zero, framing de comprimento um e stream sem framing.
- F096-02: B bytes com EOF, B bytes sem EOF e comprimento confiável maior que B.
- F096-03: mesmo fluxo entregue em diferentes tamanhos de bloco; resultado invariável.
- F096-04: EF BB BF completo; EF BB com EOF; EF BB sem EOF e limite atingido.
- F096-05: nome de membro repetido dentro do mesmo objeto versus repetido em objetos irmãos.
- F096-06: par surrogate válido, surrogate isolado, escape equivalente a UTF-8 literal e U+0000 em nome.
- F096-07: chave maior que o orçamento e duplicata potencial após truncamento; deve interromper sem comparar prefixos.
- F096-08: perfil com identidade de conteúdo igual, mas emissor não autenticado; não declarar autenticidade.
- F096-09: artefato substituído entre identificação e carregamento; detectar divergência ou bloquear alegação de consistência.
- F096-10: relatório sem mensagem bruta, sem framing ou sem build; limitar explicitamente o nível de reprodução permitido.

Todos os fixtures F095 e F096 permanecem **não executados**.

## 6. Decisões que permanecem bloqueadas

Não preencher por suposição:
1. Valores numéricos dos limites de bytes, profundidade, tokens, strings, chaves, memória e custo.
2. Transporte/framing normativo e fonte confiável de comprimento.
3. Máquina de estados completa e precedência para todos os eventos simultâneos.
4. Algoritmo de hash, assinatura, identidade e canonicalização do relatório.
5. Âncora de confiança, autoridade, governança, distribuição e revogação de perfis.
6. Mecanismo de isolamento/materialização e prova de identidade do executável/dependências.
7. Schema versionado do relatório.
8. Aprovação do autor, revisão independente e critérios de congelamento.

## 7. Estado real e conclusão

**Realizado neste caderno:** resposta documental aos dez achados A095; definição proposta de B como quantidade máxima de octetos aceitos; regra conservadora para EOF sem framing confiável; esclarecimento de BOM/UTF-8; separação entre snapshot lógico, materialização e identidade; delimitação das dependências; exigência de orçamento genérico; semântica de Unicode e duplicatas por objeto; separação dos níveis de reprodução; escala de maturidade; dez novos fixtures propostos.

**Não realizado:** implementação, execução de fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, autenticação de perfil, verificação criptográfica, auditoria independente, aprovação ou congelamento.

**Conclusão:** a errata responde documentalmente aos dez achados, mas não fecha a especificação implementável. Permanecem bloqueadores os valores de recursos, o framing normativo, a máquina de estados completa, a confiança/governança, o schema de relatório e os mecanismos concretos de snapshot. A proposta não deve ser chamada de validada, interoperável ou pronta para produção.

Fórmulas 001–122, Cadernos 001–095 e condições matemáticas LP/Farkas permanecem preservados. Nenhum resultado computacional é alegado.

**Próxima etapa:** Caderno Técnico Experimental 097 — revisão adversarial do Caderno 096, com foco especial em ambiguidades introduzidas pelas próprias decisões desta errata.
