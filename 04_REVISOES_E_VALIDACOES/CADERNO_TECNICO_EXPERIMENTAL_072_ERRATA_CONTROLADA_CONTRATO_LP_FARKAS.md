# Caderno Técnico Experimental 072 — Errata controlada proposta para consolidação do contrato LP/Farkas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não é aprovação final nem especificação implementável congelada  
**Dependências:** Cadernos 057–071, especialmente 068–071  
**Escopo:** LP racional contínua em forma padrão de minimização e certificado Farkas para inviabilidade de Az=b, z≥0.

## 1. Objetivo e regra de preservação

Este caderno consolida as decisões documentais sustentadas pelos Cadernos 068–071, identifica quais propostas anteriores foram supersedidas e registra uma errata candidata para a próxima revisão do contrato 068.

O arquivo original do Caderno 068 não é apagado nem reescrito silenciosamente. A errata é anexada como proposta rastreável. A versão 0.1.0 continua identificada como rascunho documental até aprovação explícita e revisão de todos os pontos abertos.

**Regra:** uma decisão documental não equivale a implementação, teste, validação computacional, segurança comprovada ou interoperabilidade demonstrada.

## 2. Base matemática preservada

Primal:
\[
\min_{z\in\mathbb Q^n} c^{\mathsf T}z
\quad\text{sujeito a}\quad Az=b,\quad z\geq0.
\]

Dual:
\[
\max_{y\in\mathbb Q^m} b^{\mathsf T}y
\quad\text{sujeito a}\quad A^{\mathsf T}y\leq c,
\]
com y livre em sinal.

Para primal e dual viáveis:
\[
L=b^{\mathsf T}y,\quad U=c^{\mathsf T}z,\quad G=U-L.
\]
A condição L≤U deve ser satisfeita. Igualdade L=U certifica otimalidade exata da instância declarada; gap positivo sustenta somente o limite primal-dual.

Farkas, na convenção fixada:
\[
A^{\mathsf T}y\geq0,\quad b^{\mathsf T}y<0.
\]

A aritmética é racional exata. Não há tolerância de ponto flutuante nesta versão.

## 3. Matriz consolidada de claims e certificados

| claim.type | certificate_type | Campos em data | Verificações matemáticas | Estado positivo |
|---|---|---|---|---|
| PRIMAL_FEASIBILITY | LP_PRIMAL_DUAL | primal_z, dual_y | Az=b e z≥0; dual_y passa apenas por validação lexical/estrutural/dimensional, não por teste de viabilidade dual | VERIFIED_PRIMAL_FEASIBLE |
| PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL | primal_z, dual_y | Az=b; z≥0; Aᵀy≤c; calcular L,U; exigir L≤U | VERIFIED_PRIMAL_DUAL_BOUND |
| OPTIMALITY | LP_PRIMAL_DUAL | primal_z, dual_y | primal e dual viáveis; calcular L,U; exigir L=U | VERIFIED_OPTIMAL_EXACT |
| INFEASIBILITY_FARKAS | FARKAS | farkas_y | Aᵀy≥0 e bᵀy<0 | VERIFIED_INFEASIBLE |

Combinações não listadas são rejeitadas antes da avaliação matemática. Campos extras ou ausentes são rejeitados. Não se converte automaticamente um claim em outro.

### 3.1 Regra específica de PRIMAL_FEASIBILITY

A versão documental 0.1.x mantém LP_PRIMAL_DUAL por compatibilidade com o envelope existente. Portanto, primal_z e dual_y são campos estruturalmente obrigatórios. Para este claim, o verificador deve validar a forma racional e a dimensão de dual_y, mas não deve testar sua viabilidade matemática nem usá-lo para emitir qualquer conclusão dual.

Um dual_y matematicamente inviável não invalida uma afirmação exclusivamente primal, desde que sua representação e dimensão estejam corretas. Um dual_y malformado, não canônico ou de dimensão incorreta invalida o pacote estruturalmente.

A alternativa LP_PRIMAL_ONLY fica registrada como opção de eficiência para uma versão futura, não como exigência desta errata.

### 3.2 Regra específica de OPTIMALITY

Se primal e dual forem viáveis, mas L<U, o claim OPTIMALITY recebe REJECTED_MATHEMATICAL. Não há downgrade automático para PRIMAL_DUAL_BOUND. O usuário/produtor precisa enviar um novo pacote com claim explícito de bound se essa for a afirmação pretendida.

## 4. Catálogo fechado de statement_version

Para os quatro claims, os identificadores candidatos usados nos pacotes REF-070 são harmonizados assim:

| claim.type | statement_version exato | target |
|---|---|---|
| PRIMAL_FEASIBILITY | LP_PRIMAL_FEASIBILITY_V1 | instance |
| PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL_BOUND_V1 | instance |
| OPTIMALITY | LP_OPTIMALITY_V1 | instance |
| INFEASIBILITY_FARKAS | LP_FARKAS_INFEASIBILITY_V1 | instance |

A versão 0.1.x aceita somente a correspondência exata da tabela. target diferente de instance é rejeitado como incompatível com o escopo. Identificador desconhecido é rejeitado como escopo não suportado. Não inferir statement_version a partir do claim nem preencher valor ausente automaticamente.

## 5. Envelope e política de campos

As seis seções do envelope permanecem obrigatórias: format, instance, claim, certificate, integrity e producer.

### 5.1 format

Valores fixos no escopo atual:
- schema_id: genialidade.lp-farkas-input
- schema_version: 0.1.0, ainda rascunho documental
- problem_class: LP_RATIONAL_STANDARD_MIN
- convention_id: LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1

O campo extensions é removido da proposta estrita desta errata. Chave extensions presente, mesmo vazia, é rejeitada como campo não permitido. Uma extensão futura requer registro, revisão de versão, escopo próprio e testes.

### 5.2 instance

Campos: m, n, A, b, c. m e n são inteiros positivos; A tem exatamente m linhas e n colunas; b tem tamanho m; c tem tamanho n. Limites máximos de m, n e bytes continuam abertos e devem ser definidos antes da implementação.

### 5.3 claim

Campos: type, target, statement_version. A combinação deve coincidir exatamente com a tabela da seção 4.

### 5.4 certificate

Campos: certificate_type e data. LP_PRIMAL_DUAL admite exclusivamente primal_z e dual_y. FARKAS admite exclusivamente farkas_y. Não aceitar campos adicionais.

### 5.5 integrity

A seção permanece obrigatória. Enquanto não houver algoritmo de digest, serialização e verificador de integridade implementados, o único estado aceito nesta versão documental é:
- status = NOT_PROVIDED
- algorithm_id = UNSPECIFIED
- digest = null

DECLARED e VERIFIED não são estados operacionais autorizados nesta versão. Se recebidos, devem ser classificados como REJECTED_UNSUPPORTED_SCOPE, pois o mecanismo que lhes daria significado ainda não existe; não classificá-los como REJECTED_INTEGRITY, que fica reservado à falha de um mecanismo previamente definido e habilitado. Nunca alegar que a integridade foi verificada. A presença de integrity não é prova de autenticidade, autoria ou validade matemática.

### 5.6 producer

Campos obrigatórios: name e version. build_id permanece opcional. Os valores devem ser strings não vazias; limites máximos de comprimento, gramática e política de caracteres permanecem pendentes. Metadados do produtor são informativos e não conferem autoridade matemática.

## 6. Gramática racional consolidada

A representação externa é uma cadeia decimal n/d:
- n é inteiro decimal com sinal negativo opcional;
- d é inteiro decimal estritamente positivo;
- gcd(|n|,d)=1;
- zero é exclusivamente 0/1;
- sem sinal positivo explícito;
- sem zeros à esquerda, exceto o próprio zero;
- sem espaços, separadores de milhar, notação exponencial ou caracteres adicionais;
- dígitos ASCII apenas;
- -0/d é rejeitado;
- não normalizar silenciosamente entrada inválida.

Exemplos aceitos: 0/1, 3/1, -2/5, 17/9.  
Exemplos rejeitados: 0/5, 2/4, +1/2, 01/2, 1/0, 1/-2, -0/1, 1e-3, espaços e dígitos Unicode visualmente semelhantes.

Limites de comprimento e dígitos são decisão operacional ainda aberta. A implementação deve impor limite antes de alocar estruturas grandes.

## 7. Precedência determinística proposta

A primeira falha aplicável determina o estado principal; achados adicionais podem ser registrados em trilha separada, sem alterar o estado principal.

1. Limite bruto de bytes/recursos na recepção.
2. Sintaxe do documento e detecção de chaves duplicadas.
3. Presença das seis seções, tipos, campos obrigatórios e proibição de campos extras.
4. Identificador, versão, classe e convenção suportados.
5. Gramática/canonicalidade de todos os racionais presentes no pacote.
6. Dimensões de m, n, A, b, c e vetores do certificado.
7. Compatibilidade exata entre claim, target, statement_version e certificate_type.
8. Estado de integrity, aceitando somente NOT_PROVIDED / UNSPECIFIED / null nesta versão.
9. Verificações matemáticas específicas do claim.
10. Classificação final.

A implementação pode antecipar verificações de segurança que não dependam da interpretação do pacote, mas não pode emitir aprovação matemática antes de completar as etapas aplicáveis. Limite de recurso excedido produz INDETERMINATE_RESOURCE_LIMIT, nunca sucesso parcial.

## 8. Catálogo consolidado de estados

- REJECTED_MALFORMED: sintaxe, seção, tipo, chave, campo ou combinação estrutural inválida.
- REJECTED_NONCANONICAL_RATIONAL: racional fora da gramática canônica.
- REJECTED_UNSUPPORTED_SCOPE: schema, versão, classe, convenção ou statement_version não suportado.
- REJECTED_DIMENSION_MISMATCH: dimensões inconsistentes.
- REJECTED_INTEGRITY: falha em mecanismo de integridade previamente definido e habilitado; não operacional nesta versão.
- REJECTED_MATHEMATICAL: certificado não satisfaz as condições matemáticas do claim.
- VERIFIED_PRIMAL_FEASIBLE: viabilidade primal exata verificada.
- VERIFIED_PRIMAL_DUAL_BOUND: primal e dual viáveis e L≤U.
- VERIFIED_OPTIMAL_EXACT: primal e dual viáveis e L=U.
- VERIFIED_INFEASIBLE: testemunho Farkas verificado.
- INDETERMINATE_RESOURCE_LIMIT: limite impediu conclusão.
- NOT_VERIFIED_UNSUPPORTED: mecanismo/escopo operacional não suportado, quando a entrada não puder ser classificada como malformada.

A taxonomia final e a distinção entre REJECTED_UNSUPPORTED_SCOPE e NOT_VERIFIED_UNSUPPORTED devem ser implementadas de forma consistente. Nenhum desses estados pode ser apresentado como sucesso.

## 9. Reconciliação dos Cadernos 069–071

1. A proposta A069-01 de introduzir LP_PRIMAL_ONLY é mantida como alternativa futura, mas não como requisito atual. A reavaliação do Caderno 070 e a matriz 071 prevalecem para a proposta 0.1.x.
2. integrity é obrigatória como seção; operacionalmente, somente NOT_PROVIDED / UNSPECIFIED / null é aceito até existir mecanismo real. Registros históricos que a chamavam opcional ficam marcados como supersedidos, sem apagar proveniência.
3. target fica fixado em instance.
4. statement_version passa a usar o catálogo fechado da seção 4.
5. A gramática racional do Caderno 069 é incorporada, inclusive rejeição de -0/d e dígitos não ASCII.
6. Os quatro pacotes REF-070 permanecem fixtures documentais e não foram executados.
7. A matriz T071-01 a T071-12 permanece especificação de testes, não resultados.
8. extensions é removido da proposta estrita; não se aceita nem mesmo lista vazia.
9. A precedência da seção 7 substitui a ordem preliminar anterior para a próxima revisão do contrato.
10. A reconciliação de nomes e links do Caderno 068 preserva histórico e evita exclusão de arquivos sem análise.

## 10. Verificações manuais de consistência realizadas nesta revisão

- Os quatro statement_version da seção 4 coincidem com os nomes usados nos pacotes REF-070.
- Os quatro pares claim/certificate coincidem com a matriz do Caderno 071.
- A regra primal-only não foi incorporada contraditoriamente: LP_PRIMAL_DUAL permanece o tipo atual para PRIMAL_FEASIBILITY, com dual_y ignorado matematicamente nesse claim.
- A igualdade L=U continua necessária para OPTIMALITY; gap positivo não é reclassificado automaticamente.
- A convenção de Farkas mantém Aᵀy≥0 e bᵀy<0.
- integrity continua explicitamente não verificada; nenhum digest fictício é criado.
- Os pontos não resolvidos são listados na seção 11, em vez de receber valores inventados.

Estas são conferências documentais e algébricas por leitura; não são execução de software nem revisão independente.

## 11. Decisões que continuam abertas

Não congelar ainda:
1. serialização física e canonicalização byte a byte;
2. algoritmo de digest, domínio, cobertura de bytes e tratamento de versões;
3. limites máximos de bytes, m, n, dígitos, inteiros intermediários, operações, tempo e memória;
4. gramática completa e limites de producer.name, producer.version e build_id;
5. parser que detecte chaves duplicadas antes de materializar objetos;
6. linguagem, runtime, dependências e build reproduzível;
7. formato de logs e trilha de auditoria;
8. autenticação do produtor e gerenciamento de chaves, que são problemas distintos do digest;
9. política final para erros simultâneos e distinção operacional entre escopo não suportado e entrada rejeitada;
10. revisão independente do contrato e aprovação formal.

## 12. Plano de aceitação antes de congelamento

- [ ] Aprovar explicitamente as decisões documentais das seções 3–9.
- [ ] Resolver ou registrar formalmente todos os itens da seção 11.
- [ ] Corrigir o Caderno 068 por errata versionada, sem apagar a versão anterior.
- [ ] Revalidar os quatro pacotes REF-070 contra a errata.
- [ ] Revisar os doze vetores T071 e ampliar casos negativos para cada campo e precedência.
- [ ] Criar fixtures para estados de integridade não autorizados e campos extras.
- [ ] Fazer revisão independente do contrato.
- [ ] Só então declarar versão documental congelada e iniciar implementação.

A aprovação desta lista não substitui testes de software, auditoria de segurança nem validação matemática de implementações.

## 13. Estado real e conclusão

**Realizado:** consolidação documental das propostas 068–071; harmonização de claims, certificados, campos, statement_version, target, integrity, racionais e precedência; identificação das decisões ainda abertas; conferência manual de consistência entre os documentos.

**Não realizado:** aprovação explícita do autor, congelamento formal, parser, serializador, canonicalização byte a byte, digest, núcleo racional implementado, verificador, testes automatizados, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** esta é uma errata controlada proposta, não uma especificação final congelada. Ela reduz ambiguidades e torna as decisões rastreáveis, mas não autoriza implementação até que os itens de aceitação e as decisões abertas sejam resolvidos. Fórmulas 001–122 permanecem intactas; nenhuma fórmula principal foi criada, alterada ou renumerada.
