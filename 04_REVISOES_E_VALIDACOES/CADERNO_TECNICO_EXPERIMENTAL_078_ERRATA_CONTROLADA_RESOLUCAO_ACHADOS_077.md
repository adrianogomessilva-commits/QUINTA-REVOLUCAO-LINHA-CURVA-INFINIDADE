# Caderno Técnico Experimental 078 — Errata controlada para resolução dos achados 077

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Documentos-base:** Cadernos 068–077, especialmente 072, 076 e 077  
**Escopo:** LP racional contínua em forma padrão de minimização e certificado de Farkas para inviabilidade de Az=b, z≥0.  
**Preservação:** Fórmulas 001–122 e Cadernos 001–077 permanecem históricos; este caderno não os substitui.

## 1. Objetivo e regra de precedência documental

Esta errata propõe resolver os achados A077-01 a A077-08. Quando uma regra abaixo divergir de formulação anterior ainda não aprovada, esta errata registra a proposta de resolução, mas não altera retroativamente o conteúdo dos cadernos anteriores. A adoção exige aprovação explícita e publicação de uma nova versão do contrato.

A ordem de autoridade para reconstruir a proposta é: contrato-base e erratas versionadas; decisões específicas dos Cadernos 070–072; consolidação 076; revisão adversarial 077; esta proposta 078. Essa ordem não apaga divergências: elas permanecem rastreáveis.

## 2. Bootstrap e seleção inequívoca do schema — A077-01

### 2.1 Pré-condições de leitura

Antes de interpretar campos específicos da versão, o receptor:
1. aplica limite bruto de bytes ao documento;
2. valida UTF-8 estrito e sintaxe JSON, detectando chaves duplicadas;
3. exige objeto JSON no nível superior;
4. exige que exista a chave `format` cujo valor seja objeto;
5. dentro de `format`, lê apenas `schema_id` e `schema_version` como strings JSON não vazias.

A ausência, tipo incorreto, string vazia ou forma lexical inválida de qualquer identificador bootstrap resulta em `REJECTED_MALFORMED`. Um identificador sintaticamente válido, mas não registrado/suportado pelo verificador, resulta em `REJECTED_UNSUPPORTED_SCOPE`.

### 2.2 Seleção exata

O par `(schema_id, schema_version)` seleciona exatamente uma definição registrada. Não há fallback, coerção, negociação automática, tentativa de versões vizinhas ou validação especulativa segundo outro schema. Se o par não existir no registro de schemas suportados, encerra-se a avaliação com `REJECTED_UNSUPPORTED_SCOPE`.

Somente após a seleção exata o verificador valida as seis seções e todos os campos segundo o schema selecionado. Seções ausentes, extras, campos obrigatórios ausentes, tipos incorretos e campos proibidos são `REJECTED_MALFORMED`, salvo quando a própria regra de versão classificar explicitamente um identificador desconhecido como escopo não suportado.

### 2.3 Consequência para P2–P4

A antiga descrição “P2 exige as seis seções antes de P3” fica substituída, nesta proposta, por:
- P2a: validar objeto superior e localizar o objeto `format`;
- P3: validar os dois identificadores bootstrap e selecionar o schema;
- P2b/P4: validar o envelope completo segundo o schema selecionado.

A separação é lógica, não uma autorização para ignorar limites ou sintaxe. O resultado terminal continua sendo determinado pela primeira falha na ordem normativa publicada.

## 3. Matriz fechada de compatibilidade — A077-02 e A077-06

Para o schema candidato `genialidade.lp-farkas-input`, versão `0.1.0`, classe `LP_RATIONAL_STANDARD_MIN`, convenção `LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1` e target `instance`, a matriz de claims/certificados é:

| claim.type | certificate_type | statement_version | Resultado estrutural |
|---|---|---|---|
| PRIMAL_FEASIBILITY | LP_PRIMAL_DUAL | LP_PRIMAL_FEASIBILITY_V1 | Permitido |
| PRIMAL_FEASIBILITY | FARKAS | LP_PRIMAL_FEASIBILITY_V1 | REJECTED_MALFORMED |
| PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL | LP_PRIMAL_DUAL_BOUND_V1 | Permitido |
| PRIMAL_DUAL_BOUND | FARKAS | LP_PRIMAL_DUAL_BOUND_V1 | REJECTED_MALFORMED |
| OPTIMALITY | LP_PRIMAL_DUAL | LP_OPTIMALITY_V1 | Permitido |
| OPTIMALITY | FARKAS | LP_OPTIMALITY_V1 | REJECTED_MALFORMED |
| INFEASIBILITY_FARKAS | FARKAS | LP_FARKAS_INFEASIBILITY_V1 | Permitido |
| INFEASIBILITY_FARKAS | LP_PRIMAL_DUAL | LP_FARKAS_INFEASIBILITY_V1 | REJECTED_MALFORMED |

A matriz acima é fechada para os quatro claims e os dois tipos de certificado conhecidos nesta versão. Não se inferem claims ou certificados adicionais.

Regras de classificação:
- claim, certificate_type ou statement_version desconhecido: `REJECTED_UNSUPPORTED_SCOPE`;
- schema, schema_version, problem_class ou convention_id desconhecido: `REJECTED_UNSUPPORTED_SCOPE`;
- identificadores conhecidos, mas combinação da matriz proibida: `REJECTED_MALFORMED`;
- statement_version conhecido, mas associado a claim diferente da linha correspondente: `REJECTED_MALFORMED`;
- target diferente de `instance`, conhecido como campo permitido mas fora do escopo fixado: `REJECTED_UNSUPPORTED_SCOPE`;
- campo ausente, tipo incorreto ou campo extra proibido: `REJECTED_MALFORMED`.

A ordem de aplicação é: validar tipos e presença pelo schema; reconhecer os identificadores; verificar se cada identificador pertence ao catálogo; por fim verificar a combinação. Não se pode chamar de “desconhecida” uma combinação formada exclusivamente por identificadores conhecidos e explicitamente catalogados.

### 3.1 Oráculo revisado para D076-13

D076-13 passa a usar como caso-base a combinação conhecida e proibida:
`claim.type=PRIMAL_FEASIBILITY`,
`certificate.certificate_type=FARKAS`,
`statement_version=LP_PRIMAL_FEASIBILITY_V1`,
com os demais campos estruturalmente válidos segundo o schema 0.1.0.

Oráculo proposto: `REJECTED_MALFORMED`, por incompatibilidade conhecida da matriz, antes de qualquer avaliação matemática. O fixture só será executável quando o pacote integral, incluindo instância, certificado e envelope, for materializado no conjunto de fixtures. Até lá, permanece `BLOCKED_FIXTURE_PAYLOAD`; esta definição do oráculo não finge que o pacote completo já foi publicado.

## 4. Gramática de reconhecimento e canonicalidade — A077-03

### 4.1 Gramática lexical de reconhecimento

Para separar reconhecimento de canonicalidade, uma cadeia candidata a racional deve primeiro corresponder à gramática ASCII:

```text
rational-candidate = signed-integer "/" signed-integer
signed-integer    = [ "+" | "-" ] 1*DIGIT
DIGIT             = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```

A gramática acima reconhece candidatos, não declara que todos representam racionais válidos. Espaços, Unicode numérico, expoentes, separadores, mais de uma barra, partes vazias ou caracteres adicionais não correspondem à gramática e recebem `REJECTED_MALFORMED`.

### 4.2 Testes de canonicalidade

Depois do reconhecimento lexical, aplicar na ordem:
1. denominador numericamente diferente de zero; denominador zero resulta em `REJECTED_MALFORMED`, pois não representa racional;
2. sinal positivo explícito não permitido;
3. ausência de zeros à esquerda em numerador e denominador, exceto o token zero;
4. denominador estritamente positivo;
5. representação de zero exclusivamente `0/1`, sem sinal negativo;
6. fração irredutível: `gcd(|n|,d)=1).

Qualquer candidato lexicalmente reconhecido que viole os itens 2–6 recebe `REJECTED_NONCANONICAL_RATIONAL`. Nenhuma normalização silenciosa é permitida.

### 4.3 Tabela determinística de classificação

| Cadeia | Reconhecimento | Resultado |
|---|---|---|
| `0/1` | Candidato reconhecido e canônico | Aceitar lexicalmente |
| `3/1` | Candidato reconhecido e canônico | Aceitar lexicalmente |
| `-2/5` | Candidato reconhecido e canônico | Aceitar lexicalmente |
| `+1/2` | Candidato reconhecido | REJECTED_NONCANONICAL_RATIONAL |
| `02/3` | Candidato reconhecido | REJECTED_NONCANONICAL_RATIONAL |
| `2/4` | Candidato reconhecido | REJECTED_NONCANONICAL_RATIONAL |
| `0/5` | Candidato reconhecido | REJECTED_NONCANONICAL_RATIONAL |
| `-0/3` | Candidato reconhecido | REJECTED_NONCANONICAL_RATIONAL |
| `1/-2` | Candidato reconhecido | REJECTED_NONCANONICAL_RATIONAL |
| `1/0` | Candidato reconhecido, mas denominador zero | REJECTED_MALFORMED |
| `1e-3` | Fora da gramática | REJECTED_MALFORMED |
| ` 1/2` | Fora da gramática | REJECTED_MALFORMED |
| `١/٢` | Fora da gramática ASCII | REJECTED_MALFORMED |

A gramática de candidatos é uma regra de reconhecimento de entrada. A representação aceita permanece a cadeia canônica `n/d`, com inteiros decimais ASCII, denominador positivo, redução por MDC e zero apenas `0/1`. Limites de dígitos continuam dependentes do perfil de recursos.

## 5. Parsing limitado, recursos e dimensões — A077-04

### 5.1 Regra de segurança

O parser deve operar incrementalmente (streaming) ou por mecanismo equivalente com memória limitada. Não pode materializar matriz, vetores ou inteiros arbitrariamente grandes antes de aplicar os limites do perfil. Limites de bytes, profundidade, comprimento de token, dígitos, quantidade de elementos e operações aritméticas devem ser aplicados durante a leitura, não apenas depois.

### 5.2 Regra de precedência P7/P8/P9

- P7 define e aplica o perfil concreto de recursos. Se qualquer limite for excedido, o estado terminal é `INDETERMINATE_RESOURCE_LIMIT`.
- Durante a leitura limitada, o parser mantém contadores de linhas, colunas e elementos, sem alocar a matriz integral. Pode registrar uma incompatibilidade dimensional provisória, mas não a emite ainda.
- Se a leitura terminar dentro dos limites, P8 decide dimensões usando as contagens observadas. Uma incompatibilidade demonstrada resulta em `REJECTED_DIMENSION_MISMATCH`.
- P9 só materializa as estruturas depois de P7 e P8 aprovados; confirma que as formas materializadas correspondem às contagens previamente verificadas.
- Se o documento estiver truncado, malformado ou não puder ser contado integralmente dentro dos limites, aplica-se a classificação da primeira falha terminal conforme a precedência global. Não se declara mismatch com base em estrutura incompleta.

Assim, o limite de recursos tem precedência sobre uma incompatibilidade apenas provisória encontrada durante o parsing. O parser pode interromper imediatamente ao exceder limite; não pode continuar para descobrir outros erros. A especificação ainda exige valores concretos e versionados para todos os limites antes de qualquer implementação conforme.

### 5.3 Dimensões declaradas

Para `m,n` positivos:
- A deve conter exatamente m linhas;
- cada linha de A deve conter exatamente n elementos;
- b deve conter exatamente m elementos;
- c deve conter exatamente n elementos;
- `primal_z` deve conter exatamente n elementos;
- `dual_y` deve conter exatamente m elementos;
- `farkas_y` deve conter exatamente m elementos.

As dimensões são avaliadas apenas para os campos exigidos pelo par claim/certificate selecionado. Campos extras não se tornam válidos por terem dimensões coerentes.

## 6. Schema fechado de integrity — A077-05

Na versão candidata 0.1.0, a seção `integrity` é obrigatória e deve ser exatamente um objeto com estas três propriedades:
- `status`: string JSON exatamente `NOT_PROVIDED`;
- `algorithm_id`: string JSON exatamente `UNSPECIFIED`;
- `digest`: valor JSON null.

As três propriedades são obrigatórias. Não aceitar propriedade ausente, propriedade adicional, tipo diferente, string literal `"null"`, digest vazio ou qualquer estado alternativo. O objeto não pode conter campos extras.

Essa forma significa somente que nenhum mecanismo de integridade está sendo fornecido. Não autentica produtor, não prova autoria, não protege contra alteração e não valida matemática. Valores que solicitem algoritmo ou estado não suportado são classificados segundo o catálogo de escopo; formas/tipos incompatíveis com o schema são `REJECTED_MALFORMED`. Uma futura implementação de digest exige nova versão, definição byte a byte da serialização, domínio de hash, cobertura, algoritmo e fixtures específicos.

## 7. Camada REPORT_* fora do núcleo 0.1.x — A077-07

A proposta 078 retira `REPORT_NOT_EVALUATED`, `REPORT_SCOPE_CONFORMANT` e `REPORT_REJECTED_SCOPE_EXTRAPOLATION` do conjunto de estados do verificador matemático 0.1.x. Esses rótulos não podem alterar, complementar ou rebaixar os estados matemáticos.

Se a avaliação de relatórios for retomada, deverá ser especificada como módulo separado e versionado, com:
- entrada estruturada e proveniência do relatório;
- afirmações atômicas declaradas, sem inferência automática silenciosa;
- vínculo explícito de cada afirmação à instância, claim, certificado e versão;
- taxonomia de escopo e regras determinísticas publicadas;
- evidência rastreável por decisão;
- tratamento explícito de ambiguidade e estado indeterminado;
- revisão humana quando a regra não for conclusiva.

Ausência de alerta automático não equivale a conformidade. Texto livre, paráfrase, citação ou omissão não deve ser classificado como conforme sem regra demonstrável. O módulo futuro não faz parte do escopo implementável do contrato 0.1.x.

## 8. Decisão de compatibilidade sobre dual_y — A077-08

A proposta mantém integralmente o contrato candidato 0.1.x herdado:
- `PRIMAL_FEASIBILITY` continua usando `certificate_type=LP_PRIMAL_DUAL`;
- `primal_z` e `dual_y` continuam estruturalmente obrigatórios;
- `dual_y` passa por validação lexical e dimensional;
- `dual_y` não participa da verificação matemática nem da conclusão de viabilidade primal.

A exigência é uma restrição de formato herdada, não uma condição matemática para provar (Az=b, zgeq0). Não aceitar omissão de `dual_y` em 0.1.x sem nova versão aprovada.

Migração futura candidata: novo tipo de certificado `LP_PRIMAL_ONLY`, com apenas `primal_z` para `PRIMAL_FEASIBILITY`. A migração requer nova versão do schema, regra explícita de compatibilidade, fixtures positivos/negativos, política de leitores antigos e teste de que os estados matemáticos permanecem idênticos para entradas equivalentes. Não é parte desta errata 0.1.x.

## 9. Reexame matemático e correspondência dos certificados

As condições matemáticas não são alteradas:
- primal: (Az=b) e (zgeq0);
- dual: (A^{mathsf T}yleq c), com y livre em sinal;
- limite inferior (L=b^{mathsf T}y), limite superior (U=c^{mathsf T}z);
- com primal e dual viáveis, exigir (Lleq U);
- (L=U) certifica valor ótimo exato para a instância racional declarada;
- Farkas: (A^{mathsf T}ygeq0) e (b^{mathsf T}y<0), na convenção declarada, certifica inviabilidade de (Az=b, zgeq0).

A matriz de compatibilidade não substitui os testes matemáticos. Para cada claim permitido, o verificador deve usar somente os campos e as condições associados àquela linha. Não converter falha de um claim em outro claim automaticamente. Não inferir unicidade do ótimo, solução única ou propriedades não cobertas pelo certificado.

## 10. Fixtures e plano de aceitação

| Fixture/grupo | Decisão nesta errata |
|---|---|
| D076-05/D076-06 | Atualizar com casos bootstrap ausente, malformado, conhecido e desconhecido |
| D076-08/D076-09 | Substituir oráculos pela tabela lexical/canonicalidade da seção 4 |
| D076-10/D076-11 | Exigir perfil de recursos concreto; até então BLOCKED_PROFILE |
| D076-13 | Oráculo estrutural definido na seção 3.1; payload integral ainda BLOCKED_FIXTURE_PAYLOAD |
| D076-14 | Atualizar com as três propriedades integrity obrigatórias e mutações |
| D076-22/D076-23 | Retirar do núcleo matemático; reservar para eventual módulo REPORT separado |
| D076-24 | Criar pares de entrada integrais para conflitos entre limite, sintaxe e dimensão |

REF-070-01 a REF-070-04 e T071-01 a T071-12 devem ser reexaminados contra esta matriz antes de implementação. A correspondência matemática descrita nos cadernos anteriores permanece a referência; esta errata não afirma que os fixtures tenham sido executados.

## 11. Matriz de rastreabilidade dos achados

| Achado 077 | Resolução proposta | Evidência necessária para encerramento |
|---|---|---|
| A077-01 | Seções 2.1–2.3 | Fixtures bootstrap completos |
| A077-02 | Seção 3 | Matriz incorporada ao schema e testes de todas as combinações |
| A077-03 | Seção 4 | Parser lexical e testes de fronteira |
| A077-04 | Seção 5 | Perfil versionado, parser streaming e testes de limite |
| A077-05 | Seção 6 | Schema executável e fixtures de mutação |
| A077-06 | Seção 3.1 | Payload integral D076-13 |
| A077-07 | Seção 7 | Módulo separado, se aprovado futuramente |
| A077-08 | Seção 8 | Nova versão e migração, se a opção primal-only for adotada |

## 12. Decisões ainda abertas e bloqueios

Esta errata reduz ambiguidades, mas não fecha o contrato para congelamento. Permanecem pendentes:
1. aprovação explícita do autor;
2. limites concretos, versionados, de bytes, profundidade, m, n, dígitos, elementos, inteiros intermediários, memória, tempo e operações;
3. serialização/canonicalização byte a byte do documento completo;
4. algoritmo de digest e sua cobertura, caso venha a ser implementado;
5. gramática JSON estrita e estratégia concreta de detecção de chaves duplicadas;
6. limites e gramática de `producer.name`, `producer.version` e `build_id`;
7. linguagem, runtime, dependências, build reproduzível e formato de log;
8. payloads integrais de fixtures ainda bloqueados;
9. revisão independente do contrato e dos oráculos;
10. decisão futura, versionada, sobre eventual `LP_PRIMAL_ONLY`.

Sem limites concretos, não se pode alegar que P7 esteja operacionalmente definido. Sem serialização e digest reais, integrity continua NOT_PROVIDED. Sem fixtures executados, não há conformidade de software demonstrada.

## 13. Estado real

**Realizado nesta etapa:** recuperação dos Cadernos 072, 076 e 077; elaboração de proposta de errata para os oito achados; fechamento documental da matriz de compatibilidade; definição de gramática de candidatos e tabela de canonicalidade; especificação proposta de bootstrap, parsing limitado, integrity e separação de REPORT; preservação da exigência estrutural de dual_y em 0.1.x.

**Não realizado:** aprovação formal; congelamento; implementação; parser; serializador; digest; verificador; execução de D076, REF-070 ou T071; testes automatizados; fuzzing; benchmark; revisão independente; validação computacional.

**Conclusão:** o Caderno 078 é proposta documental controlada, não contrato aprovado ou implementável pronto. Nenhuma condição matemática de primal, dual ou Farkas foi alterada. Nenhuma fórmula principal foi criada, modificada ou renumerada. Fórmulas 001–122 e Cadernos 001–077 são preservados.
