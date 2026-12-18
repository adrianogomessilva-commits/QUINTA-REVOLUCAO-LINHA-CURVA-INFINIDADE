# Caderno Técnico Experimental 078 — Errata controlada para resolução dos achados 077

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 068–077, especialmente 071–077  
**Escopo:** LP racional contínua em forma padrão de minimização e certificado de Farkas para inviabilidade de Az=b, z≥0.

## 1. Finalidade e preservação

Este caderno responde aos oito achados A077-01 a A077-08. É uma proposta de consolidação e não altera retroativamente os Cadernos 068–077. A versão 0.1.0 continua sendo rascunho documental. Nenhuma implementação deve tratar esta proposta como contrato aprovado.

Decisões de harmonização:
- combinações conhecidas, mas não admitidas pela matriz de compatibilidade, são classificadas como `REJECTED_UNSUPPORTED_SCOPE`, em coerência com a recomendação expressa do Caderno 075;
- `REJECTED_MALFORMED` fica reservado a defeitos sintáticos, estruturais, de tipo ou de campos exigidos;
- reconhecimento lexical e canonicalidade são etapas distintas;
- `REPORT_*` não integra o núcleo 0.1.x;
- a exigência estrutural herdada de `dual_y` permanece na versão 0.1.0, sem adquirir significado matemático no claim primal.

## 2. Bootstrap e seleção exata do schema (A077-01)

### 2.1 Envelope-bootstrap

Depois de JSON estrito e da verificação do objeto superior, P3 pode ler exclusivamente:
- `format.schema_id`;
- `format.schema_version`.

A localização `format` e os nomes acima pertencem ao envelope-bootstrap desta proposta. O objeto `format` deve existir e ser um objeto JSON. Os dois membros devem existir e ser strings não vazias, sem coerção de tipo, trimming, normalização Unicode ou fallback.

Resultados:
- `format` ausente, de tipo incorreto, ou qualquer identificador ausente, vazio ou de tipo incorreto: `REJECTED_MALFORMED`;
- identificadores strings bem formadas, mas sem correspondência exata com contrato suportado: `REJECTED_UNSUPPORTED_SCOPE`;
- correspondência exata: selecionar um único schema e prosseguir a P4.

A comparação é exata, sensível a maiúsculas/minúsculas e byte a byte após decodificação UTF-8 válida. Não há aliases, coerção, tentativa de versão anterior/posterior ou fallback. O verificador não valida campos específicos de outra versão e não tenta inferir qual versão o produtor pretendia.

### 2.2 Identificação atualmente proposta

A única identificação documental candidata continua:
- `schema_id = genialidade.lp-farkas-input`;
- `schema_version = 0.1.0`.

Isso não significa que a versão esteja aprovada ou congelada. Uma versão não catalogada é unsupported, não malformed, desde que os dois valores sejam strings não vazias.

## 3. Matriz fechada de compatibilidade para o escopo 0.1.0 (A077-02 e A077-06)

A matriz abaixo é a lista positiva exaustiva proposta para o escopo matemático deste caderno. Todos os campos de identificação são comparados exatamente, sem aliases.

| schema_version | problem_class | convention_id | claim.type | certificate.type | target |
|---|---|---|---|---|---|
| 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | PRIMAL_FEASIBILITY | LP_PRIMAL_DUAL | instance |
| 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL | instance |
| 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | OPTIMALITY | LP_PRIMAL_DUAL | instance |
| 0.1.0 | LP_RATIONAL_STANDARD_MIN | LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1 | INFEASIBILITY_FARKAS | FARKAS | instance |

Regras de classificação:
1. `schema_id` ou `schema_version` desconhecido/não suportado: `REJECTED_UNSUPPORTED_SCOPE` em P3.
2. `problem_class`, `convention_id`, `claim.type`, `certificate.type` ou `target` com identificador bem formado, mas desconhecido: `REJECTED_UNSUPPORTED_SCOPE` em P5.
3. Todos os identificadores são conhecidos, mas a combinação não corresponde a uma das quatro linhas: `REJECTED_UNSUPPORTED_SCOPE` em P5.
4. Campo obrigatório ausente, tipo incorreto, objeto no lugar de string ou estrutura inválida: `REJECTED_MALFORMED` na fase estrutural/schema correspondente.
5. Não há downgrade automático entre claims. Em particular, OPTIMALITY com gap positivo não se transforma em PRIMAL_DUAL_BOUND.

**Limite:** a lista de valores admitidos para `statement_version` não está integralmente recuperada/consolidada neste caderno. Portanto, a validação desse campo permanece bloqueada para implementação até publicação de catálogo versionado próprio. Não inventar valores nem aceitar qualquer string por padrão. Esse bloqueio impede declarar completa a matriz total de identificadores, embora as quatro combinações claim/certificate acima estejam enumeradas.

## 4. Reconhecimento lexical e canonicalidade racional (A077-03)

Os valores racionais são strings JSON. Números JSON nativos não são aceitos como substitutos.

### 4.1 Gramática de reconhecimento

Para separar sintaxe de canonicalidade, a proposta reconhece a seguinte gramática ASCII de tentativa de fração:

```text
fraction-attempt = signed-integer "/" signed-integer
signed-integer   = [ "+" | "-" ] 1*DIGIT
DIGIT            = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```

A gramática é deliberadamente mais ampla que a forma canônica. Não aceita espaços, separadores de milhar, ponto decimal, expoente, algarismos Unicode, barra alternativa ou caracteres adicionais.

- string que não corresponde à gramática: `REJECTED_MALFORMED`;
- string que corresponde à gramática, mas viola qualquer regra abaixo: `REJECTED_NONCANONICAL_RATIONAL`.

### 4.2 Regras de canonicalidade

Uma fração reconhecida é canônica somente quando:
1. o numerador não contém sinal positivo explícito;
2. o numerador não contém zeros à esquerda, exceto o próprio zero;
3. o denominador contém apenas dígitos sem sinal;
4. o denominador é estritamente positivo;
5. numerador e denominador são coprimos;
6. zero é representado exclusivamente por `0/1`;
7. o sinal negativo aparece somente no numerador e nunca em zero.

Não normalizar silenciosamente. Não converter cadeia não canônica para forma canônica antes de classificar.

### 4.3 Tabela obrigatória de classificação

| Cadeia | Reconhecimento | Resultado |
|---|---|---|
| `1/2` | reconhecida | aceita lexicalmente, sujeita à canonicalidade (canônica) |
| `+1/2` | reconhecida | REJECTED_NONCANONICAL_RATIONAL |
| `02/3` | reconhecida | REJECTED_NONCANONICAL_RATIONAL |
| `2/4` | reconhecida | REJECTED_NONCANONICAL_RATIONAL |
| `1/0` | reconhecida | REJECTED_NONCANONICAL_RATIONAL |
| `1/-2` | reconhecida | REJECTED_NONCANONICAL_RATIONAL |
| `-0/3` | reconhecida | REJECTED_NONCANONICAL_RATIONAL |
| `0/1` | reconhecida | canônica |
| `-3/5` | reconhecida | canônica |
| `1.5` | não reconhecida | REJECTED_MALFORMED |
| `1 /2` | não reconhecida | REJECTED_MALFORMED |
| `1/2x` | não reconhecida | REJECTED_MALFORMED |

A gramática de reconhecimento é uma decisão proposta e deve ser harmonizada com a gramática byte a byte final de JSON/UTF-8 antes do congelamento.

## 5. Parsing incremental, limites e dimensões (A077-04)

O parser futuro deve operar incrementalmente/streaming ou demonstrar mecanismo equivalente que respeite os mesmos limites. A proposta não prescreve uma biblioteca ou linguagem.

Ordem mínima:
1. P0 aplica limite bruto de bytes antes de parsing. Acima do limite: interromper e emitir somente `INDETERMINATE_RESOURCE_LIMIT`.
2. P1 valida UTF-8 e sintaxe JSON estrita incrementalmente, aplicando limite de profundidade e contagem de tokens/chaves.
3. P2 verifica envelope e seções obrigatórias sem materializar matrizes ou vetores completos.
4. P3 seleciona exatamente um schema pelo bootstrap.
5. P4 valida campos e tipos locais do schema selecionado.
6. P5 valida os identificadores e a matriz de compatibilidade.
7. P6 reconhece cadeias racionais e aplica canonicalidade.
8. P7 aplica os limites versionados de m, n, elementos, dígitos, tokens e memória estimada.
9. P8 compara dimensões declaradas e comprimentos observados por contadores limitados, sem alocação integral.
10. P9 confirma as dimensões na estrutura materializada somente depois que parsing e limites permitirem essa materialização.

Regras de segurança:
- nunca alocar a matriz completa antes de verificar o limite de elementos;
- contar linhas e elementos à medida que são recebidos, interrompendo no primeiro limite excedido;
- não confiar em dimensão declarada pelo produtor sem confrontá-la com a estrutura efetivamente recebida;
- emitir `REJECTED_DIMENSION_MISMATCH` somente quando os dados já observados demonstrarem incompatibilidade e nenhum limite anterior tiver sido excedido;
- se o limite for atingido antes de ser possível decidir a coerência dimensional, emitir `INDETERMINATE_RESOURCE_LIMIT`;
- estrutura truncada ou JSON incompleto dentro dos limites é `REJECTED_MALFORMED`;
- após qualquer falha terminal, não continuar parsing, alocação ou aritmética.

**Bloqueio:** os valores concretos dos limites ainda não existem. Portanto, a arquitetura de parsing está especificada em princípio, mas P7 não é executável até que um perfil versionado seja publicado.

## 6. Schema fechado de integrity (A077-05)

A única representação proposta para a versão documental 0.1.0 é um objeto `integrity` com exatamente estes três membros:

```json
{
  "status": "NOT_PROVIDED",
  "algorithm_id": "UNSPECIFIED",
  "digest": null
}
```

Regras:
- `integrity` é obrigatório e deve ser objeto JSON;
- `status` é obrigatório, string exata `NOT_PROVIDED`;
- `algorithm_id` é obrigatório, string exata `UNSPECIFIED`;
- `digest` é obrigatório e deve ser JSON null;
- nenhum membro adicional é permitido;
- omissão de qualquer membro, `digest` como string "null", `algorithm_id` como null, ou valores `DECLARED`/`VERIFIED` não correspondem à representação admitida.

O objeto descreve ausência de mecanismo de integridade, não uma verificação bem-sucedida. Não prova autoria, autenticidade, integridade criptográfica ou proveniência. Não calcular digest enquanto serialização canônica e algoritmo não estiverem aprovados.

## 7. Fixture D076-13 e matriz de rastreabilidade (A077-06)

D076-13 passa a ser definido como família parametrizada, não como fixture executável único.

Cada instância futura da família deverá conter:
- identificador de uma combinação claim/certificate não admitida;
- schema_version e demais identificadores completos;
- pacote JSON integral;
- indicação de que todos os identificadores são conhecidos;
- linha de referência da matriz positiva que demonstra a incompatibilidade;
- estado esperado único: `REJECTED_UNSUPPORTED_SCOPE`.

Até que os pacotes integrais sejam escritos e revisados, D076-13 recebe status `BLOCKED_SPECIFICATION`. Não contar como fixture executável nem como cobertura concluída.

Matriz mínima de rastreabilidade proposta:

| Requisito | Fase | Estado/critério | Fixture | Oráculo | Situação |
|---|---|---|---|---|---|
| Bootstrap ausente/tipo incorreto | P3 | REJECTED_MALFORMED | D078-01 | estrutura do envelope | proposto |
| Schema/version desconhecido | P3 | REJECTED_UNSUPPORTED_SCOPE | D078-02 | comparação exata com catálogo | proposto |
| Quatro pares admitidos | P5 | compatibilidade positiva | D078-03 a D078-06 | matriz da seção 3 | proposto |
| Par conhecido incompatível | P5 | REJECTED_UNSUPPORTED_SCOPE | família D076-13 | matriz da seção 3 | bloqueado até pacote integral |
| Racional lexicalmente inválido | P6 | REJECTED_MALFORMED | D078-07 | gramática 4.1 | proposto |
| Racional reconhecido não canônico | P6 | REJECTED_NONCANONICAL_RATIONAL | D078-08 | regras 4.2/4.3 | proposto |
| Integrity exato | P10 | representação admitida | D078-09 | objeto fechado seção 6 | proposto |
| Integrity com campo omitido/extra/tipo errado | P10 | REJECTED_MALFORMED | D078-10 | schema fechado seção 6 | proposto |
| Limite antes de dimensão | P7/P8 | INDETERMINATE_RESOURCE_LIMIT | D078-11 | perfil versionado | bloqueado até perfil |
| Dimensão incompatível dentro do perfil | P8/P9 | REJECTED_DIMENSION_MISMATCH | D078-12 | contagem declarada/observada | proposto, requer pacote |
| Dual ausente no claim primal 0.1.0 | P4 | REJECTED_MALFORMED | D078-13 | schema herdado | proposto |
| Dual presente, mas matematicamente inviável, claim primal válido | P11 | VERIFIED_PRIMAL_FEASIBLE se primal satisfaz Az=b,z≥0 | D078-14 | REF-070/T071 e conta exata | proposto, requer pacote integral |

Os IDs D078 são especificações propostas. Nenhum foi executado.

## 8. Camada REPORT_* e avaliação textual (A077-07)

Os estados `REPORT_NOT_EVALUATED`, `REPORT_SCOPE_CONFORMANT` e `REPORT_REJECTED_SCOPE_EXTRAPOLATION` não integram o núcleo matemático 0.1.x e ficam retirados da sequência de validação do certificado.

Se a camada for retomada, deverá ter documento e versão próprios, com:
- entrada estruturada de afirmações atômicas, não apenas texto livre;
- vínculo de cada afirmação à instância, schema, claim, convenção e certificado;
- taxonomia explícita de escopo e regras determinísticas;
- evidência e regra que justificam cada classificação;
- estado indeterminado para ambiguidade ou insuficiência;
- revisão humana quando não houver classificação segura.

Nenhum texto livre pode ser declarado conforme apenas porque um detector não encontrou extrapolação. A camada de relatório jamais altera o estado matemático do certificado.

## 9. Decisão versionada sobre dual_y (A077-08)

Para a versão documental 0.1.0:
- `PRIMAL_FEASIBILITY` continua associado ao tipo `LP_PRIMAL_DUAL`;
- `primal_z` e `dual_y` permanecem campos estruturais obrigatórios por compatibilidade herdada;
- ambos passam por validação de tipo, gramática e dimensão;
- somente `primal_z) participa da conclusão matemática deste claim, por meio de Az=b e z≥0;
- não verificar viabilidade dual, objetivo dual ou desigualdade Aᵀy≤c para esse claim;
- ausência ou defeito estrutural de `dual_y` impede aceitação nesta versão, sem implicar insuficiência matemática do vetor primal.

A dívida de desenho fica registrada para versão futura: avaliar `LP_PRIMAL_ONLY` em schema_version distinto, com política de migração, fixtures de compatibilidade e decisão explícita. Não aceitar omissão de dual_y por exceção local ou alteração silenciosa.

## 10. Condições matemáticas preservadas

Primal:
[
Az=b,qquad zge0.
]

Dual:
[
A^{mathsf T}yle c,qquad yinmathbb Q^m 	ext{livre em sinal}.
]

Para primal e dual viáveis:
[
L=b^{mathsf T}y,qquad U=c^{mathsf T}z,qquad Lle U.
]
Igualdade L=U certifica valor ótimo exato para a instância racional declarada. L<U sustenta somente o limite primal-dual.

Farkas, na convenção declarada:
[
A^{mathsf T}yge0,qquad b^{mathsf T}y<0.
]
As duas condições em conjunto certificam inviabilidade de Az=b, z≥0. Não transferir essa conclusão para modelos inteiros, desigualdades diferentes, restrições adicionais ou outra convenção sem transformação matemática demonstrada.

## 11. Pontos que permanecem bloqueados

Este caderno não fecha:
- catálogo completo de `statement_version`;
- perfil concreto e versionado de recursos;
- gramática byte a byte completa de JSON/UTF-8 e política de normalização;
- serialização/canonicalização física;
- algoritmo de digest e seu domínio;
- linguagem, runtime, dependências e build reproduzível;
- parser capaz de detectar chaves duplicadas e respeitar os limites;
- metadados/proveniência do produtor e autenticação;
- pacotes integrais dos fixtures D078;
- revisão independente;
- aprovação explícita do contrato.

Não iniciar implementação de produção nem declarar interoperabilidade antes de resolver os bloqueios aplicáveis.

## 12. Estado real e preservação

**Realizado:** proposta documental para resolver os oito achados 077; bootstrap; matriz positiva claim/certificate; regra de classificação de combinações não admitidas; separação lexical/canonicalidade; schema integrity; parsing incremental em nível arquitetural; retirada de REPORT_* do núcleo; registro da dívida de dual_y; matriz inicial de rastreabilidade.

**Não realizado:** aprovação, congelamento, parser, serializador, canonicalização byte a byte, digest, verificador, execução de fixtures, testes automatizados, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** o Caderno 078 melhora a determinância documental, mas ainda não constitui contrato aprovado ou pronto para implementação. A matriz de quatro pares está enumerada; o catálogo statement_version e os limites continuam bloqueadores. Os D078 são testes propostos, não executados.

**Preservação:** Fórmulas 001–122 e Cadernos 001–077 permanecem intactos. Nenhuma fórmula principal foi criada, alterada ou renumerada. Este caderno é cumulativo e não substitui registros anteriores.
