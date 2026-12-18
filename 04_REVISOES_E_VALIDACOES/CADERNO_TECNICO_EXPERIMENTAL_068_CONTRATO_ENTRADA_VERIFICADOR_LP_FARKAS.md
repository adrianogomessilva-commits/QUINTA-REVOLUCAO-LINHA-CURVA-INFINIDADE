# Caderno Técnico Experimental 068 — Contrato mínimo de entrada para o verificador LP/Farkas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITUDE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio:** ChatGPT (GPT-6), em pesquisa, organização, formalização e revisão  
**Continuidade:** Cadernos 057–067  
**Natureza:** especificação normativa documental de dados e convenções matemáticas  
**Versão do contrato:** LPF-INPUT-1.0-draft  
**Estado:** contrato mínimo definido documentalmente; congelamento sujeito às decisões abertas da Seção 12. Parser, verificador e digest de produção não implementados; testes não executados.

## 1. Objetivo e regra de precedência

Este caderno transforma os pré-requisitos N0, N1, N2, N3 e N5 / portões G0, G1, G2 e G4 do Caderno 067 em um contrato de entrada verificável. A implementação não deve começar enquanto campos, tipos, dimensões, convenções matemáticas e estados não estiverem suficientemente definidos.

A especificação separa:
1. **modelo lógico:** quais informações o pacote precisa representar;
2. **codificação física:** como essas informações serão serializadas em bytes;
3. **integridade:** como uma codificação congelada poderá ser identificada;
4. **verificação matemática:** quais relações exatas o certificado deve satisfazer.

A presente versão define o modelo lógico e a gramática abstrata dos racionais. Não escolhe JSON, CBOR ou outro formato físico; não escolhe algoritmo de digest; não declara um hash válido. Quando houver conflito, a convenção matemática explícita deste caderno prevalece sobre interpretações implícitas do produtor.

## 2. Escopo matemático suportado

A versão LPF-INPUT-1.0-draft contempla somente:

- programação linear contínua em forma padrão de minimização, com igualdades e variáveis não negativas;
- certificado primal-dual de viabilidade, limite ou ótimo exato;
- certificado de inviabilidade por Farkas para o sistema de igualdades com variáveis não negativas.

Não contempla nesta versão: maximização como forma primária independente, desigualdades primárias arbitrárias, limites gerais de variáveis, variáveis inteiras/mistas, programação quadrática, problemas cônicos, tolerâncias numéricas, aritmética de ponto flutuante ou dados incertos. Uma instância fora do escopo deve ser rejeitada como não suportada, nunca reinterpretada silenciosamente.

## 3. Convenção LP normativa

A instância primal é:

\[
\min_{z\in\mathbb Q^n} c^{\mathsf T}z
\quad\text{sujeito a}\quad
Az=b,\qquad z\geq 0,
\]

em que:
- \(A\in\mathbb Q^{m\times n}\);
- \(b\in\mathbb Q^m\);
- \(c\in\mathbb Q^n\);
- \(z\in\mathbb Q^n\).

O dual correspondente é:

\[
\max_{y\in\mathbb Q^m} b^{\mathsf T}y
\quad\text{sujeito a}\quad
A^{\mathsf T}y\leq c.
\]

O vetor dual \(y\) é livre em sinal: não há restrição \(y\geq0\) ou \(y\leq0\), pois as restrições primais são igualdades.

Para um candidato primal \(z\) e dual \(y\), o verificador deve conferir exatamente:
- primal: \(Az=b\) e \(z_j\geq0\) para todo \(j\);
- dual: \(A^{\mathsf T}y\leq c\);
- objetivos: \(U=c^{\mathsf T}z\) e \(L=b^{\mathsf T}y\);
- dualidade fraca: \(L\leq U\).

Se ambos forem viáveis e \(L=U\), o par certifica ótimo primal e dual para a instância declarada. Se \(L<U\), há um limite inferior e um superior certificados; o candidato primal não é declarado ótimo apenas por apresentar um gap. A igualdade e as comparações são exatas, sem tolerância numérica.

## 4. Convenção Farkas normativa

Para a instância de viabilidade:

\[
Az=b,\qquad z\geq0,
\]

um certificado de inviabilidade é um vetor \(y\in\mathbb Q^m\) que satisfaz:

\[
A^{\mathsf T}y\geq0,\qquad b^{\mathsf T}y<0.
\]

A convenção de sinal é fixa nesta versão. O verificador deve calcular ambas as condições exatamente. Um vetor que satisfaz apenas uma delas não é certificado Farkas válido.

O certificado Farkas não é um certificado de ótimo, não fornece por si só uma solução primal e não deve ser aceito para uma classe de problema diferente da declarada. A validade decorre da contradição: se existisse \(z\geq0\) com \(Az=b\), então \(b^{\mathsf T}y=z^{\mathsf T}A^{\mathsf T}y\geq0\), contrariando \(b^{\mathsf T}y<0\).

## 5. Modelo lógico do envelope

O pacote lógico possui seis seções com nomes reservados:

| Seção | Obrigatoriedade | Finalidade |
|---|---|---|
| `format` | Obrigatória | Identificador do contrato e versão |
| `instance` | Obrigatória | Definição completa da instância matemática |
| `claim` | Obrigatória | Tipo de conclusão que o produtor solicita verificar |
| `certificate` | Obrigatória | Vetores e testemunhos apresentados |
| `integrity` | Opcional nesta versão documental | Metadados de integridade; não confere validade matemática |
| `producer` | Opcional | Proveniência do gerador do pacote |

A ausência de uma seção obrigatória resulta em rejeição estrutural. Seções opcionais ausentes não devem ser inventadas pelo parser. Campos obrigatórios ausentes nunca recebem valores padrão implícitos.

### 5.1 `format`

Campos obrigatórios:
- `contract_id`: cadeia literal `LPF-INPUT`;
- `contract_version`: cadeia literal `1.0-draft`;
- `problem_class`: `LP_EQUALITY_NONNEGATIVE`.

A versão define interpretação, não prova que o conteúdo está correto. Uma versão desconhecida ou incompatível deve produzir `REJECTED_UNSUPPORTED_VERSION`.

### 5.2 `instance`

Campos obrigatórios:
- `instance_id`: identificador textual não vazio, sem significado matemático;
- `m`: inteiro positivo, número de linhas/restrições de igualdade;
- `n`: inteiro positivo, número de colunas/variáveis;
- `A`: matriz racional com exatamente `m` linhas e `n` colunas;
- `b`: vetor racional com exatamente `m` elementos;
- `c`: vetor racional com exatamente `n` elementos;
- `variable_domain`: cadeia literal `RATIONAL_NONNEGATIVE`;
- `constraint_sense`: cadeia literal `EQUALITY`;
- `objective_sense`: cadeia literal `MINIMIZE`.

Não se aceitam matrizes ragged, vetores com comprimento diferente, dimensões zero, valores nulos usados como omissão, elementos não racionais ou dimensões inferidas de forma conflitante. O tipo racional significa número exato pertencente a \(\mathbb Q\), não aproximação decimal.

### 5.3 `claim`

Campos obrigatórios:
- `claim_type`: exatamente um de `LP_OPTIMALITY`, `LP_BOUND_PAIR`, `FARKAS_INFEASIBILITY`;
- `scope`: cadeia literal `EXACT_RATIONAL`.

Semântica:
- `LP_OPTIMALITY`: solicita verificar primal e dual viáveis e igualdade exata dos objetivos;
- `LP_BOUND_PAIR`: solicita verificar primal e dual viáveis e a desigualdade exata \(L\leq U\), sem afirmar que o candidato é ótimo quando o gap é positivo;
- `FARKAS_INFEASIBILITY`: solicita verificar o testemunho Farkas da Seção 4.

Não é permitido declarar `LP_OPTIMALITY` se o certificado não contém os dois lados necessários. Não é permitido converter automaticamente um `LP_BOUND_PAIR` com gap positivo em ótimo.

### 5.4 `certificate`

Para `LP_OPTIMALITY` e `LP_BOUND_PAIR`, são obrigatórios:
- `primal_z`: vetor racional de comprimento `n`;
- `dual_y`: vetor racional de comprimento `m`.

Para `FARKAS_INFEASIBILITY`, é obrigatório:
- `farkas_y`: vetor racional de comprimento `m`.

Campos incompatíveis com o tipo de certificado devem ser rejeitados na versão 1.0-draft, em vez de ignorados. Não se aceitam campos ausentes substituídos por vetores zero.

### 5.5 `integrity` e `producer`

`integrity` é opcional enquanto codificação e digest não forem congelados. A presença de metadados não autoriza o verificador a afirmar integridade: só poderá fazê-lo após especificação, implementação e recálculo independentes do digest. Campos de digest não padronizados nesta versão são metadados não confiáveis e não participam da conclusão matemática.

`producer` é opcional e pode conter identificador e versão do gerador. A identidade declarada pelo produtor é informação de proveniência, não prova de autoria, confiabilidade ou correção.

## 6. Gramática racional canônica

Cada escalar racional será representado, no modelo lógico, por uma cadeia com a forma:

`numerador/denominador`

Regras obrigatórias:
1. numerador é inteiro decimal com sinal opcional `-`; sinal `+` é proibido;
2. denominador é inteiro decimal estritamente positivo, sem sinal;
3. numerador e denominador não possuem zeros à esquerda, exceto o algarismo isolado `0`;
4. \(\gcd(|p|,q)=1\);
5. zero é representado exclusivamente por `0/1`;
6. denominador nunca é zero;
7. espaços, separadores locais, expoentes, notação científica, `NaN`, infinito e decimais não são aceitos;
8. uma forma equivalente, porém não canônica, é rejeitada; o parser não normaliza silenciosamente.

Exemplos canônicos: `0/1`, `1/1`, `-3/2`, `17/5`.

Exemplos inválidos: `0/2` (zero não canônico), `2/4` (não reduzida), `1/0` (denominador zero), `+1/2` (sinal positivo explícito), `01/2` (zero à esquerda), `1/-2` (denominador negativo), `0.5` (decimal), `1` (inteiro sem denominador, nesta interface).

O núcleo interno poderá usar pares inteiros normalizados, conforme Caderno 060, mas a interface externa rejeita a representação não canônica em vez de corrigi-la.

## 7. Tipos, dimensões e validação estrutural

| Elemento | Tipo lógico | Dimensão exata |
|---|---|---|
| `m`, `n` | Inteiro positivo | Escalar |
| `A` | Matriz de racionais | (m\times n) |
| `b` | Vetor de racionais | (m) |
| `c` | Vetor de racionais | (n) |
| `primal_z` | Vetor de racionais | (n) |
| `dual_y` | Vetor de racionais | (m) |
| `farkas_y` | Vetor de racionais | (m) |

A validação estrutural deve preceder qualquer produto matricial. A ordem mínima é:
1. reconhecer envelope e versão;
2. verificar presença e tipo de cada campo obrigatório;
3. validar `m` e `n` e limites de recursos;
4. conferir as dimensões de `A`, `b`, `c` e dos vetores do certificado;
5. validar a gramática e canonicalidade de cada racional;
6. conferir compatibilidade entre `claim_type` e os campos de `certificate`;
7. somente então permitir operações matemáticas.

Nenhuma dimensão deve ser corrigida por truncamento, preenchimento, transposição automática ou inferência silenciosa.

## 8. Chaves desconhecidas, duplicadas e ambiguidade

No modelo lógico desta versão, cada seção tem um catálogo fechado de campos. Campos desconhecidos em seções normativas devem resultar em `REJECTED_UNKNOWN_FIELD`; não devem ser ignorados, pois podem indicar erro de versão ou interpretação divergente.

Chaves duplicadas devem resultar em `REJECTED_DUPLICATE_KEY`. Como alguns formatos textuais permitem que parsers sobrescrevam silenciosamente uma ocorrência anterior, a futura codificação física deverá escolher uma representação/parsing que permita detectar duplicatas antes da construção do objeto lógico. Se a biblioteca escolhida não conseguir detectar duplicatas, ela não satisfaz este contrato.

Ordem de campos não tem significado matemático no modelo lógico. A regra de codificação byte a byte ainda está em aberto; portanto, não se pode inferir uma serialização canônica nem calcular digest de produção a partir deste documento.

## 9. Estados de rejeição, bloqueio e resultado

O verificador deverá distinguir pelo menos:

| Estado | Significado |
|---|---|
| `REJECTED_MALFORMED` | Envelope ou estrutura sintaticamente inválida |
| `REJECTED_MISSING_FIELD` | Campo obrigatório ausente |
| `REJECTED_UNKNOWN_FIELD` | Campo não previsto no contrato |
| `REJECTED_DUPLICATE_KEY` | Chave repetida detectada |
| `REJECTED_NONCANONICAL_RATIONAL` | Racional inválido ou não canônico |
| `REJECTED_DIMENSION_MISMATCH` | Tipo/dimensão incompatível |
| `REJECTED_CLAIM_CERTIFICATE_MISMATCH` | Tipo de conclusão incompatível com os dados fornecidos |
| `REJECTED_UNSUPPORTED_VERSION` | Versão ou classe não suportada |
| `REJECTED_MATHEMATICAL` | Certificado matematicamente falso sob a convenção declarada |
| `INDETERMINATE_RESOURCE_LIMIT` | Limite de recurso atingido; nenhuma aprovação parcial |
| `INDETERMINATE_INTERNAL_ERROR` | Falha interna que impede conclusão confiável |
| `VERIFIED_PRIMAL_DUAL_FEASIBLE` | Primal e dual viáveis; limites conferidos, sem alegar ótimo se gap positivo |
| `VERIFIED_OPTIMAL_EXACT` | Primal e dual viáveis e objetivos exatamente iguais |
| `VERIFIED_INFEASIBLE_FARKAS` | Testemunho Farkas válido para a instância declarada |

Uma entrada malformada é rejeitada; uma entrada válida cujo certificado viola a matemática é rejeitada matematicamente; um limite de recurso ou falha interna gera indeterminação. Nenhum desses estados pode ser convertido em zero, sucesso parcial ou aprovação presumida.

## 10. Fixtures lógicos de referência

Os exemplos abaixo são fixtures do modelo lógico, não JSON de produção. A codificação física permanece pendente.

### 10.1 Válido — ótimo exato

Instância: (m=1,n=2), (A=[1/1,1/1]), (b=[1/1]), (c=[1/1,2/1]).  
Primal (z=[1/1,0/1]); dual (y=[1/1]).  
Verificação: (Az=1=b), (z\geq0), (A^{\mathsf T}y=(1,1)\leq(1,2)=c), (U=1), (L=1).  
Resultado esperado: `VERIFIED_OPTIMAL_EXACT`.

### 10.2 Válido — par de limites com gap positivo

Mesma instância; primal (z=[0/1,1/1]); dual (y=[1/1]).  
Verificação: primal e dual viáveis, (U=2), (L=1), (L\leq U).  
Resultado esperado: `VERIFIED_PRIMAL_DUAL_FEASIBLE` com gap (G=1); não declarar ótimo.

### 10.3 Válido — Farkas

Instância: (m=1,n=1), (A=[-1/1]), (b=[1/1]), (c=[0/1]); testemunho (y=[-1/1]).  
Verificação: (A^{\mathsf T}y=1/1\geq0) e (b^{\mathsf T}y=-1/1<0).  
Resultado esperado: `VERIFIED_INFEASIBLE_FARKAS`. O vetor (c) é mantido para completar o esquema da instância, embora a conclusão Farkas use (A,b,y).

### 10.4 Inválido — primal viola igualdade

Mesma instância do item 10.1; (z=[0/1,0/1]).  
Como (Az=0\ne1=b), resultado esperado: `REJECTED_MATHEMATICAL`.

### 10.5 Inválido — dual viola desigualdade

Mesma instância do item 10.1; (y=[2/1]).  
Como (A^{\mathsf T}y=(2,2)\nleq(1,2)=c), resultado esperado: `REJECTED_MATHEMATICAL`.

### 10.6 Inválido — dimensão incompatível

Declarar (m=1,n=2), mas fornecer duas linhas em (A), ou vetor (b) com dois elementos.  
Resultado esperado: `REJECTED_DIMENSION_MISMATCH`, antes de qualquer produto matricial.

### 10.7 Inválido — racional não canônico

Fornecer `2/4`, `0/2`, `1/0`, `+1/2` ou `01/2) em qualquer posição racional.  
Resultado esperado: `REJECTED_NONCANONICAL_RATIONAL`; não normalizar para uma fração equivalente.

### 10.8 Inválido — campos ambíguos

Fornecer chave obrigatória duplicada ou campo não previsto em seção normativa.  
Resultado esperado: `REJECTED_DUPLICATE_KEY` ou `REJECTED_UNKNOWN_FIELD`, conforme o caso, sem escolher silenciosamente um valor.

## 11. Critérios de aceitação do contrato

O contrato só poderá ser considerado congelado quando:
- [ ] todos os campos obrigatórios e opcionais estiverem definidos sem conflito com os Cadernos 058–067;
- [ ] as convenções LP e Farkas forem revisadas algebricamente e mantidas com a mesma orientação de sinais;
- [ ] tipos e dimensões tiverem exemplos válidos e inválidos;
- [ ] a gramática racional e os casos de fronteira estiverem inequívocos;
- [ ] a política de campos desconhecidos e duplicados estiver ligada à codificação física escolhida;
- [ ] todos os estados tiverem precedência e transições definidos;
- [ ] fixtures positivos e negativos forem conferidos por revisão independente;
- [ ] as decisões de serialização, digest e limites forem registradas em versão própria;
- [ ] o Caderno 067, índice, Registro Mestre e README forem atualizados sem apagar histórico.

A aprovação documental destes itens não substitui testes de parser, aritmética ou verificador. Após congelamento, a etapa seguinte será implementar o parser mínimo; depois, executar testes unitários e adversariais, procurar contraexemplos e revisar os resultados antes de qualquer alegação de conformidade.

## 12. Decisões deliberadamente abertas

Este caderno não fecha prematuramente:
1. **Codificação física:** JSON, CBOR ou outra; incluindo codificação UTF-8, regras de escape e representação byte a byte.
2. **Digest:** algoritmo, domínio de hash, bytes cobertos, exclusão/inclusão do próprio campo de digest e vetores de teste.
3. **Canonicalização física:** ordenação de chaves, espaços, normalização textual e tratamento de Unicode.
4. **Limites concretos:** tamanho máximo do pacote, (m,n), dígitos por inteiro, bytes por racional, operações, memória e tempo.
5. **Linguagem/runtime:** linguagem, compilador, bibliotecas, ambiente e política de build reproduzível.
6. **Catálogo final de erros:** códigos internos detalhados e precedência completa quando múltiplas falhas coexistirem.
7. **Identidade e proveniência:** formato de identificador de instância e conteúdo permitido em `producer`.

Até essas decisões serem formalizadas, `integrity` permanece opcional e nenhum digest poderá ser rotulado como verificado. Os limites devem ser escolhidos com testes e análise de risco, não arbitrariamente para produzir aprovações.

## 13. Relação com os Cadernos 057–067

- 057 fornece os fundamentos da dualidade fraca e Farkas.
- 058 define a estrutura inicial de certificados e racionais.
- 059 organiza conformidade e fixtures.
- 060 define obrigações do núcleo racional.
- 061 integra os contratos e a ordem de validação.
- 062 separa módulos e fronteiras de confiança.
- 063 define comparação independente.
- 064 organiza geração de casos, cobertura e contraexemplos.
- 065 estabelece rastreabilidade de afirmações e evidências.
- 066 aplica a rastreabilidade aos fixtures LP/Farkas.
- 067 define dependências e portões; este caderno detalha o contrato de entrada correspondente a N0/N1/N2/N3/N5 e G0/G1/G2/G4.

## 14. Estado final e próxima etapa

**Definido neste caderno:** modelo lógico do envelope; campos obrigatórios/opcionais; classes de problema; convenções LP e Farkas; tipos e dimensões; gramática racional canônica; política abstrata de chaves desconhecidas/duplicadas; estados mínimos; fixtures válidos/inválidos e critérios de aceitação.

**Ainda não concluído:** congelamento da codificação física, digest, limites numéricos de recursos, linguagem/runtime e precedência exaustiva de erros.

**Não realizado:** parser, serializador, digest de produção, núcleo racional, verificador, testes automatizados, fuzzing, benchmark, comparação independente ou validação computacional.

**Próxima etapa:** revisão crítica do contrato e resolução documentada das decisões abertas. Só depois deve ser congelada uma versão implementável e iniciada a implementação do parser. Nenhum teste é considerado executado apenas porque seu resultado esperado está escrito aqui.

Este caderno não cria fórmula principal, não modifica nem renumera as Fórmulas 001–122 e não declara o verificador validado.
