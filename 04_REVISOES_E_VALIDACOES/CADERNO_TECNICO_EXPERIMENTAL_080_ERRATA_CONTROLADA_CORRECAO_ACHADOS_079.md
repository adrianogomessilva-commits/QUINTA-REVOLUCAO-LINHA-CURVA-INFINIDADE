# Caderno Técnico Experimental 080 — Errata controlada para correção dos achados 079

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 078 e 079  
**Escopo:** contrato documental LP racional contínuo e certificado de Farkas, versão candidata 0.1.0.

## 1. Objetivo, rastreabilidade e preservação

Este caderno responde explicitamente aos oito achados A079-01 a A079-08. Corrige a documentação por errata controlada, sem editar retroativamente os Cadernos 072, 078 ou 079. Os documentos históricos, seus conteúdos e seus hashes permanecem preservados.

A proposta não equivale a aprovação do contrato, congelamento de schema, implementação, execução de fixtures ou validação computacional. As decisões abaixo devem ser revistas antes de qualquer implementação normativa.

## 2. Bootstrap e ordem de validação corrigidos (A079-02)

A ordem proposta é única e sequencial. Cada fase só começa se a anterior terminar sem falha terminal.

| Fase | Operação | Condição de parada / resultado |
|---|---|---|
| P0 | Aplicar limite bruto de bytes antes de interpretar a entrada. | Limite excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P1 | Validar UTF-8 estrito e sintaxe JSON estrita; detectar chaves duplicadas durante o parsing, antes de perder essa informação. | UTF-8/JSON inválido ou chave duplicada: REJECTED_MALFORMED. Limite de parsing excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P2 | Confirmar que a raiz é objeto JSON e que o envelope-bootstrap mínimo é legível; não validar ainda campos específicos de versão. | Raiz ou bootstrap ausente/malformado: REJECTED_MALFORMED. |
| P3 | Selecionar exatamente schema_id e schema_version suportados, sem coerção, alias ou fallback. | Identificadores bem formados, mas não suportados: REJECTED_UNSUPPORTED_SCOPE. |
| P4 | Validar todos os campos, tipos, objetos e obrigatoriedades contra o schema selecionado. | Violação estrutural/schema: REJECTED_MALFORMED. |
| P5 | Validar problem_class, convention_id, claim.type, certificate.type, statement_version e target pela matriz positiva da seção 3. | Identificadores conhecidos, mas combinação não admitida: REJECTED_UNSUPPORTED_SCOPE. |
| P6 | Reconhecer a gramática lexical dos racionais. | Cadeia fora da gramática: REJECTED_MALFORMED. |
| P7 | Aplicar as regras de canonicalidade racional, sem normalização silenciosa. | Racional reconhecível, mas não canônico: REJECTED_NONCANONICAL_RATIONAL. |
| P8 | Aplicar limites versionados de dimensões, elementos, dígitos, operações e recursos antes de alocação integral. | Limite excedido antes de conclusão: INDETERMINATE_RESOURCE_LIMIT. |
| P9 | Conferir coerência dimensional com contadores limitados e dados efetivamente observados. | Incompatibilidade demonstrada: REJECTED_DIMENSION_MISMATCH. |
| P10 | Materializar apenas estruturas que passaram pelos limites e verificações anteriores; confirmar dimensões observadas. | Incompatibilidade demonstrada: REJECTED_DIMENSION_MISMATCH; limite excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P11 | Validar a representação de integrity conforme a seção 5. | Estrutura malformada: REJECTED_MALFORMED; mecanismo/valor bem formado, mas fora do escopo: REJECTED_UNSUPPORTED_SCOPE. |
| P12 | Executar somente a verificação matemática correspondente ao claim admitido. | Violação matemática: REJECTED_MATHEMATICAL; recurso insuficiente: INDETERMINATE_RESOURCE_LIMIT; certificado válido: estado positivo específico do claim. |

### 2.1 Regra da primeira falha terminal

1. A primeira fase, na ordem P0–P12, que produzir um resultado terminal determina o estado principal.
2. Nenhuma fase posterior será executada após uma falha terminal.
3. Diagnósticos secundários só podem ser registrados se já tiverem sido observados durante a fase corrente sem violar limites ou exigir execução posterior. Eles não alteram o estado principal.
4. Não se escolhe a falha “mais grave” retrospectivamente, não se reordena a entrada e não se tenta adivinhar a intenção do produtor.
5. Quando um limite de recurso impedir decidir uma condição posterior, prevalece INDETERMINATE_RESOURCE_LIMIT; não se inventa erro dimensional ou matemático.
6. O schema é selecionado em P3 antes de validar em P4 qualquer campo cuja obrigatoriedade ou tipo dependa desse schema.
7. A tabela é uma proposta de precedência documental; limites concretos, parser e comportamento em bytes ainda precisam ser especificados e testados.

## 3. Matriz positiva completa, incluindo statement_version (A079-01 e A079-06)

Identificação candidata do envelope: schema_id = genialidade.lp-farkas-input; schema_version = 0.1.0. A compatibilidade positiva proposta é exatamente:

| schema_id | schema_version | problem_class | convention_id | claim.type | statement_version | certificate.type | target |
|---|---|---|---|---|---|---|---|
| genialidade.lp-farkas-input | 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | PRIMAL_FEASIBILITY | LP_PRIMAL_FEASIBILITY_V1 | LP_PRIMAL_DUAL | instance |
| genialidade.lp-farkas-input | 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL_BOUND_V1 | LP_PRIMAL_DUAL | instance |
| genialidade.lp-farkas-input | 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | OPTIMALITY | LP_OPTIMALITY_V1 | LP_PRIMAL_DUAL | instance |
| genialidade.lp-farkas-input | 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | INFEASIBILITY_FARKAS | LP_FARKAS_INFEASIBILITY_V1 | FARKAS | instance |

O catálogo statement_version reproduz os quatro valores do Caderno 072, seção 4. Todos os campos de identificação devem coincidir exatamente. Não inferir statement_version a partir do claim; campo ausente ou tipo incorreto é REJECTED_MALFORMED em P4. Um identificador bem formado, mas não catalogado, ou uma combinação incompatível entre valores conhecidos, é REJECTED_UNSUPPORTED_SCOPE em P5.

A matriz é uma lista positiva para o escopo candidato 0.1.0, não uma declaração de que o contrato esteja aprovado ou congelado.

## 4. Condições matemáticas preservadas e notação corrigida (A079-03)

A notação desta errata é escrita em texto matemático simples para evitar corrupção de escapes:

- **Primal:** A z = b e z ≥ 0.
- **Dual:** Aᵀ y ≤ c; y é livre em sinal.
- **Limites:** L = bᵀ y; U = cᵀ z; exigir L ≤ U.
- **Otimalidade exata:** L = U.
- **Farkas para inviabilidade de A z = b, z ≥ 0:** Aᵀ y ≥ 0 e bᵀ y < 0.

Essas condições não alteram as convenções documentadas nos Cadernos 070–072. Para PRIMAL_FEASIBILITY, o certificado LP_PRIMAL_DUAL continua exigindo primal_z e dual_y estrutural, lexical e dimensionalmente válidos conforme o contrato candidato; a verificação matemática desse claim limita-se a A z = b e z ≥ 0. Não testar viabilidade dual nesse claim e não ampliar a conclusão para otimalidade.

Para PRIMAL_DUAL_BOUND, verificar viabilidade primal e dual e L ≤ U. Para OPTIMALITY, exigir também L = U; não rebaixar automaticamente um gap positivo para outro claim. Para INFEASIBILITY_FARKAS, verificar as duas desigualdades de Farkas indicadas.

Esta seção é uma correção de representação documental e uma conferência das convenções já registradas; não é prova independente de todo o contrato nem execução de verificador.

## 5. Classificação de integrity (A079-05)

A representação candidata única continua sendo a indicada no Caderno 072:

- status = NOT_PROVIDED;
- algorithm_id = UNSPECIFIED;
- digest = null.

| Condição observada | Classificação proposta |
|---|---|
| Objeto integrity ausente, quando obrigatório | REJECTED_MALFORMED |
| integrity não é objeto | REJECTED_MALFORMED |
| Membro obrigatório ausente, tipo incorreto ou membro extra | REJECTED_MALFORMED |
| status ou algorithm_id com tipo não textual, ou digest com tipo incompatível | REJECTED_MALFORMED |
| status = NOT_PROVIDED, algorithm_id = UNSPECIFIED e digest = null | Representação admitida; prosseguir |
| status = DECLARED ou VERIFIED, com estrutura e tipos válidos | REJECTED_UNSUPPORTED_SCOPE |
| status/algorithm_id textuais e bem formados, mas valores diferentes dos únicos valores admitidos, sem mecanismo suportado | REJECTED_UNSUPPORTED_SCOPE |
| digest é string ou outro valor não nulo, embora estruturalmente bem formado | REJECTED_UNSUPPORTED_SCOPE nesta versão, pois a única representação admitida exige null |
| digest com estrutura/tipo malformado | REJECTED_MALFORMED |

Não declarar digest verificado, autenticidade, autoria ou integridade criptográfica. DECLARED e VERIFIED permanecem fora do escopo candidato, conforme Caderno 072. A tabela distingue defeito estrutural de funcionalidade/valor não suportado; não introduz mecanismo criptográfico.

## 6. Fixture D080-01 — dual_y estruturalmente válido, mas matematicamente inviável no claim primal (A079-07)

Instância ilustrativa:
- A = [[1]];
- b = [1];
- c = [0];
- primal_z = [1];
- dual_y = [1].

Verificação primal:
- A z = [1] = b;
- z = [1] ≥ 0;
- portanto, o vetor primal é viável.

Verificação dual que deliberadamente falha:
- Aᵀ y = [1];
- c = [0];
- a condição Aᵀ y ≤ c é falsa, pois 1 ≤ 0 é falsa.

O vetor dual_y é numericamente representável, tem dimensão correta e é estruturalmente válido. Sua inviabilidade matemática não é avaliada no claim PRIMAL_FEASIBILITY.

**Envelope lógico esperado:** schema e identificadores positivos da seção 3; claim.type = PRIMAL_FEASIBILITY; statement_version = LP_PRIMAL_FEASIBILITY_V1; certificate.type = LP_PRIMAL_DUAL; target = instance; integrity na representação única admitida.

**Resultado esperado:** VERIFIED_PRIMAL_FEASIBLE.

**Limite da conclusão:** este resultado afirma somente viabilidade primal. Não afirma viabilidade dual, limite primal-dual, otimalidade ou unicidade.

### 6.1 Fixture negativo estrutural separado

Criar um caso negativo independente no qual dual_y esteja ausente, tenha tipo incorreto, dimensão incompatível ou racional não canônico. O resultado depende da primeira falha:
- ausência/tipo/estrutura inválida: REJECTED_MALFORMED;
- dimensão incompatível demonstrada em P9/P10: REJECTED_DIMENSION_MISMATCH;
- cadeia racional reconhecida, mas não canônica: REJECTED_NONCANONICAL_RATIONAL.

Não misturar esse teste estrutural negativo com D080-01.

## 7. Correção editorial de primal_z (A079-04)

A grafia normativa do campo é `primal_z`, sem parêntese excedente. Esta errata corrige a ocorrência editorial registrada no Caderno 078, sem modificar o nome do campo, o schema ou o significado matemático.

## 8. Casos documentais adicionais e rastreabilidade

Os casos abaixo são especificações propostas, não fixtures executados:

- D080-01: primal viável e dual_y estruturalmente válido, porém matematicamente inviável; esperado VERIFIED_PRIMAL_FEASIBLE.
- D080-02: dual_y ausente no claim PRIMAL_FEASIBILITY; esperado REJECTED_MALFORMED.
- D080-03: schema_id/schema_version bem formados, mas não suportados; esperado REJECTED_UNSUPPORTED_SCOPE em P3, sem validação de campos específicos de outro schema.
- D080-04: schema suportado e campo obrigatório específico ausente; esperado REJECTED_MALFORMED em P4.
- D080-05: statement_version conhecido, mas pertencente a outro claim; esperado REJECTED_UNSUPPORTED_SCOPE em P5.
- D080-06: integrity com DECLARED ou VERIFIED, estruturalmente válido; esperado REJECTED_UNSUPPORTED_SCOPE em P11.
- D080-07: integrity com digest não nulo e tipos corretos; esperado REJECTED_UNSUPPORTED_SCOPE em P11.
- D080-08: integrity com membro obrigatório ausente ou tipo incorreto; esperado REJECTED_MALFORMED em P11.
- D080-09: JSON com chave duplicada; esperado REJECTED_MALFORMED em P1.
- D080-10: limite bruto excedido; esperado INDETERMINATE_RESOURCE_LIMIT em P0.

Os casos D080-01 a D080-10 precisam ser convertidos em pacotes integrais no formato de entrada final quando envelope, schema, serialização e limites forem aprovados. Não preencher campos com valores inventados para aparentar completude.

## 9. Itens ainda abertos

Esta errata não resolve os bloqueios técnicos que dependem de decisões e implementação:
1. aprovação formal do contrato e da matriz;
2. limites numéricos concretos e versionados para bytes, profundidade, tokens, m, n, elementos, dígitos, operações, tempo e memória;
3. gramática byte a byte de UTF-8/JSON, incluindo política completa de números, escapes e duplicatas;
4. serialização física e canonicalização byte a byte;
5. algoritmo de digest, domínio e cobertura de bytes;
6. parser incremental que demonstre a precedência e os limites;
7. linguagem, runtime, dependências e build reproduzível;
8. testes automatizados, testes de fronteira, fuzzing e benchmark;
9. trilha de auditoria e autenticação do produtor, distintas de digest;
10. revisão independente e aprovação explícita antes de congelamento.

A ausência de limites concretos não autoriza inventá-los. A ausência de implementação não autoriza afirmar que os resultados esperados foram testados.

## 10. Estado real, conclusão e preservação

**Realizado neste caderno:** correção documental dos oito achados A079-01 a A079-08; reprodução do catálogo statement_version já existente no Caderno 072; reorganização P0–P12; tabela única de precedência; matriz completa; distinção de integrity; notação matemática textual corrigida; fixture D080-01 especificado e conferido algebricamente.

**Não realizado:** aprovação formal, congelamento, implementação, parsing, serialização, digest, execução de D080, testes automatizados, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** o Caderno 080 é uma proposta de errata documental controlada. Ele resolve os oito pontos no plano da documentação, mas não fecha o contrato para implementação. O próximo passo é uma revisão adversarial independente do conteúdo do Caderno 080, registrada no Caderno 081.

**Preservação:** Fórmulas 001–122 e Cadernos 001–079 permanecem intactos. Nenhuma fórmula principal foi criada, alterada, apagada ou renumerada.
