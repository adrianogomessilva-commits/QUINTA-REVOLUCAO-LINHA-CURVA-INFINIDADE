# Caderno Técnico Experimental 074 — Matriz de decisão dos estados, erros e precedência do verificador LP/Farkas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta normativa documental derivada da revisão adversarial 073; não aprovada, não congelada e não implementada  
**Dependências:** Cadernos 057–073, especialmente 068, 071 e 072  
**Escopo:** LP racional contínua em forma padrão de minimização e certificado Farkas para Az=b, z≥0.

## 1. Objetivo e regra de leitura

Este caderno transforma os achados A073-02 a A073-13 em uma matriz de decisão verificável por revisão humana. Define:
- fases de validação e ordem de precedência;
- condições mínimas para cada estado;
- distinção entre rejeição, não verificação e indeterminação;
- limites das conclusões matemáticas;
- campos e tipos que precisam ser aceitos ou rejeitados.

É uma proposta documental. Não afirma que exista parser, serializador, verificador ou implementação. Os limites numéricos concretos permanecem em aberto porque dependem do perfil de execução, da linguagem, do ambiente e dos recursos disponíveis. Não serão inventados valores.

## 2. Princípios obrigatórios

1. Uma entrada inválida não pode receber estado positivo.
2. Um estado positivo só pode ser emitido depois de todas as verificações aplicáveis ao claim.
3. Falha estrutural não pode ser convertida em falha matemática.
4. Limite de recurso excedido produz indeterminação, nunca aprovação parcial.
5. Ausência de digest operacional não pode ser descrita como integridade verificada.
6. Metadados do produtor não autenticam autoria.
7. Um certificado prova somente a propriedade matemática correspondente ao claim e à classe de problema declarados.
8. Campos desconhecidos não são ignorados silenciosamente.
9. Não há normalização silenciosa de racionais não canônicos.
10. Resultados devem preservar instância, versão do contrato, perfil de limites e trilha de validação.

## 3. Fases determinísticas de validação propostas

A ordem abaixo substitui a leitura ambígua de uma sequência única. Cada fase tem uma fronteira clara entre trabalho pré-alocação e operações sobre estruturas já validadas.

| Fase | Verificação | Condição de avanço | Falha/resultado |
|---|---|---|---|
| P0 | Recepção e limite bruto | tamanho dentro do limite configurado | INDETERMINATE_RESOURCE_LIMIT se excedido |
| P1 | Tokenização e sintaxe JSON estrita | documento sintaticamente válido; chaves duplicadas detectadas | REJECTED_MALFORMED |
| P2 | Envelope superior | exatamente as seis seções obrigatórias; sem seção extra | REJECTED_MALFORMED |
| P3 | Tipos e campos locais | tipos corretos; obrigatórios presentes; extras ausentes | REJECTED_MALFORMED |
| P4 | Schema, versão, classe e convenção | identificadores exatamente suportados | REJECTED_UNSUPPORTED_SCOPE |
| P5 | Tipos lexicais e racionais | inteiros e frações satisfazem gramática | REJECTED_MALFORMED ou REJECTED_NONCANONICAL_RATIONAL |
| P6 | Limites declarados e dimensões pré-alocação | m,n e tamanhos previstos dentro do perfil | INDETERMINATE_RESOURCE_LIMIT ou REJECTED_DIMENSION_MISMATCH |
| P7 | Dimensões materializadas | A, b, c e vetores têm formas exatas | REJECTED_DIMENSION_MISMATCH |
| P8 | Compatibilidade claim/certificate | par exato previsto na matriz 072 | REJECTED_MALFORMED ou REJECTED_UNSUPPORTED_SCOPE, conforme a causa |
| P9 | Estado de integrity | somente NOT_PROVIDED / UNSPECIFIED / null na versão atual | REJECTED_UNSUPPORTED_SCOPE para estado não operacional |
| P10 | Verificação matemática | todas as desigualdades/equações aplicáveis satisfeitas | REJECTED_MATHEMATICAL |
| P11 | Classificação e relatório | nenhuma fase anterior bloqueou; claim satisfeito | estado VERIFIED específico |

### 3.1 Regra de interrupção e achados secundários

A primeira falha conforme a precedência determina o estado principal. A implementação pode registrar achados secundários já conhecidos, mas não pode continuar uma operação que aumente risco de recurso após o bloqueio. Não deve haver cálculo matemático sobre pacote que falhou em fases anteriores.

Uma verificação de segurança antecipada só pode interromper o processamento com INDETERMINATE_RESOURCE_LIMIT quando o recurso realmente exceder um limite declarado no perfil. Não pode reordenar arbitrariamente erros sem registrar a política aplicada.

## 4. Gramática lexical proposta

### 4.1 Inteiros JSON

Para m e n:
- aceitar somente token JSON inteiro decimal positivo;
- rejeitar fração decimal, expoente, sinal negativo, zero, -0, booleano, null e string numérica;
- rejeitar valor acima do limite do perfil antes de alocar matriz ou vetor;
- não converter por ponto flutuante;
- o parser deve preservar a distinção entre número, string e booleano.

Exemplos: 2 aceito como forma lexical; 2.0, 2e0, 0, -0, true e "2" rejeitados para m/n.

A gramática final de inteiros para outros campos numéricos deverá ser declarada campo a campo. Não presumir que todo número JSON seja inteiro.

### 4.2 Racionais

Preservar a gramática do Caderno 072: cadeia ASCII n/d, denominador estritamente positivo, fração irredutível, zero apenas 0/1, sem sinal positivo, sem zeros à esquerda, sem espaços, sem expoente e sem -0/d. Rejeitar em vez de normalizar silenciosamente.

### 4.3 Strings e nomes de campos

A versão estrita rejeita campos desconhecidos em todas as seis seções. Nomes de campos são sensíveis a maiúsculas/minúsculas e devem coincidir exatamente com o contrato. Não aplicar normalização Unicode aos nomes. A política byte a byte de UTF-8, BOM, escapes e canonicalização permanece pendente e bloqueia qualquer digest operacional.

## 5. Matriz de decisão dos estados

| Estado | Emitir somente quando | Não significa |
|---|---|---|
| REJECTED_MALFORMED | sintaxe, envelope, tipo, campo, chave duplicada ou combinação estrutural inválida | que a afirmação matemática é falsa |
| REJECTED_NONCANONICAL_RATIONAL | racional viola a gramática canônica | que o valor racional pretendido foi calculado |
| REJECTED_UNSUPPORTED_SCOPE | schema, versão, classe, convenção, claim ou statement_version fora do escopo aceito | falha matemática da instância |
| REJECTED_DIMENSION_MISMATCH | formas/dimensões efetivas não correspondem a m,n e às regras | inviabilidade matemática |
| REJECTED_INTEGRITY | somente se existir mecanismo de integridade habilitado e sua verificação falhar | estado operacional nesta versão 0.1.x |
| REJECTED_MATHEMATICAL | entrada estruturalmente válida, escopo suportado, mas certificado não satisfaz as condições do claim | prova de que o problema não possui solução, salvo claim Farkas validado |
| VERIFIED_PRIMAL_FEASIBLE | Az=b e z≥0 verificados exatamente | otimalidade, dualidade ou inviabilidade de outras formulações |
| VERIFIED_PRIMAL_DUAL_BOUND | primal e dual viáveis; L≤U verificado exatamente | otimalidade quando L<U |
| VERIFIED_OPTIMAL_EXACT | primal e dual viáveis; L=U verificado exatamente | unicidade, estabilidade, qualidade dos dados ou adequação do modelo |
| VERIFIED_INFEASIBLE | Aᵀy≥0 e bᵀy<0 verificados exatamente para Az=b,z≥0 | inviabilidade de modelos com outras restrições ou domínios |
| INDETERMINATE_RESOURCE_LIMIT | limite concreto do perfil impediu conclusão | aprovação, rejeição matemática ou ausência de solução |
| NOT_VERIFIED_UNSUPPORTED | implementação não dispõe de capacidade operacional para verificar um recurso que está dentro do contrato, sem que a entrada seja incompatível | que a entrada é inválida ou que a afirmação é falsa |

### 5.1 Distinção crítica: REJECTED_UNSUPPORTED_SCOPE × NOT_VERIFIED_UNSUPPORTED

- REJECTED_UNSUPPORTED_SCOPE é decisão sobre o próprio pacote: ele solicita schema, versão, classe, convenção ou claim que não pertence ao escopo aceito.
- NOT_VERIFIED_UNSUPPORTED é decisão sobre a capacidade do verificador: o pacote pode estar dentro do contrato, mas a implementação em execução não oferece uma capacidade exigida ou habilitada.
- Se o pacote pede algoritmo de integridade DECLARED/VERIFIED enquanto a versão 0.1.x só aceita NOT_PROVIDED, o resultado é REJECTED_UNSUPPORTED_SCOPE, não NOT_VERIFIED_UNSUPPORTED.
- Se a implementação declara não suportar uma operação permitida pela especificação, deve emitir NOT_VERIFIED_UNSUPPORTED, sem simular sucesso.
- Nenhum dos dois estados pode ser apresentado como aprovação.

## 6. Matriz claim × resultado e texto autorizado

| Claim | Condição exata | Estado positivo | Texto autorizado |
|---|---|---|---|
| PRIMAL_FEASIBILITY | Az=b e z≥0 | VERIFIED_PRIMAL_FEASIBLE | “Viabilidade primal verificada exatamente para a instância declarada.” |
| PRIMAL_DUAL_BOUND | primal e dual viáveis; L≤U | VERIFIED_PRIMAL_DUAL_BOUND | “Limites primal-dual verificados para a instância declarada: L≤ótimo≤U.” |
| OPTIMALITY | primal e dual viáveis; L=U | VERIFIED_OPTIMAL_EXACT | “Valor ótimo exato certificado para a instância racional declarada.” |
| INFEASIBILITY_FARKAS | Aᵀy≥0 e bᵀy<0 | VERIFIED_INFEASIBLE | “Inviabilidade certificada para o sistema Az=b, z≥0, conforme a convenção declarada.” |

### 6.1 Valores que o relatório deve exibir

Para PRIMAL_DUAL_BOUND, apresentar L, U e G=U−L como racionais exatos, além dos candidatos verificados quando permitido pelo contrato. Se G>0, não chamar o candidato primal de ótimo.

Para OPTIMALITY, apresentar igualdade exata L=U. Não declarar solução única, estabilidade ou robustez.

Para Farkas, apresentar as verificações exatas Aᵀy≥0 e bᵀy<0. Não generalizar para desigualdades, variáveis livres, limites adicionais ou variáveis inteiras sem transformação equivalente documentada.

Para todo estado positivo, identificar explicitamente a instância e a versão do contrato. A autenticidade do produtor e a qualidade dos dados de origem permanecem fora do que esses certificados demonstram.

## 7. Política de limites e recursos

Nenhum número máximo é fixado neste caderno. A fixação sem linguagem, runtime, ambiente e perfil de implantação seria arbitrária. Antes da implementação, deverá existir um perfil versionado com, no mínimo:

- tamanho máximo do documento bruto em bytes;
- máximo de m e n;
- máximo de elementos m×n;
- máximo de dígitos por numerador e denominador;
- máximo de bytes por inteiro intermediário;
- máximo de operações aritméticas;
- máximo de memória e tempo;
- política para cancelamento e interrupção;
- comportamento exatamente no limite e acima dele;
- identificador do perfil e registro dos limites efetivamente usados.

Os limites devem ser checados antes de alocação sempre que possível e rechecados durante operações cujo crescimento não possa ser previsto com segurança. Não usar ponto flutuante, truncamento, arredondamento ou aproximação para contornar limites. Se não for possível concluir exatamente, emitir INDETERMINATE_RESOURCE_LIMIT.

## 8. Versionamento e campos desconhecidos

Na versão 0.1.x:
- somente as seis seções conhecidas;
- somente campos explicitamente enumerados;
- nenhuma extensão implícita;
- nenhum campo desconhecido ignorado;
- nenhum alias de nomes;
- nenhum fallback automático de versão;
- nenhuma migração silenciosa.

Uma versão futura deverá possuir schema/versionamento explícito, regras de migração documentadas, novos fixtures e política de compatibilidade. Um produtor antigo não pode presumir que o consumidor reinterpretará o pacote sob regras futuras.

## 9. Casos mínimos adicionais derivados da revisão 073

Os seguintes casos passam a ser requisitos propostos de fixture, ainda não executados:

| ID proposto | Entrada/condição | Resultado esperado |
|---|---|---|
| D074-01 | m=2 inteiro lexical | prossegue para limites/dimensões |
| D074-02 | m=2.0 ou 2e0 | REJECTED_MALFORMED |
| D074-03 | m=true ou m="2" | REJECTED_MALFORMED |
| D074-04 | m=0 ou m=-0 | REJECTED_MALFORMED |
| D074-05 | chave duplicada | REJECTED_MALFORMED |
| D074-06 | seção obrigatória ausente | REJECTED_MALFORMED |
| D074-07 | campo extra em seção estrita | REJECTED_MALFORMED |
| D074-08 | dimensão declarada excede perfil | INDETERMINATE_RESOURCE_LIMIT |
| D074-09 | dimensão materializada incompatível | REJECTED_DIMENSION_MISMATCH |
| D074-10 | versão desconhecida | REJECTED_UNSUPPORTED_SCOPE |
| D074-11 | claim/certificate não listado | REJECTED_MALFORMED ou REJECTED_UNSUPPORTED_SCOPE conforme catálogo fechado |
| D074-12 | integrity DECLARED na versão atual | REJECTED_UNSUPPORTED_SCOPE |
| D074-13 | verificador sem capacidade para recurso permitido | NOT_VERIFIED_UNSUPPORTED |
| D074-14 | racional não canônico | REJECTED_NONCANONICAL_RATIONAL |
| D074-15 | certificado primal inválido | REJECTED_MATHEMATICAL |
| D074-16 | bound com L<U | VERIFIED_PRIMAL_DUAL_BOUND, nunca VERIFIED_OPTIMAL_EXACT |
| D074-17 | claim optimality com L<U | REJECTED_MATHEMATICAL |
| D074-18 | Farkas com sinal contrário | REJECTED_MATHEMATICAL |
| D074-19 | limite de operação excedido durante produto racional | INDETERMINATE_RESOURCE_LIMIT |
| D074-20 | Farkas válido para Az=b,z≥0, mas relatório generaliza para modelo inteiro | relatório reprovado por extrapolação de escopo |

Os resultados acima são expectativas normativas propostas, não saídas observadas de um programa.

## 10. Pendências que permanecem bloqueadoras

1. Definir valores concretos de limites por perfil de execução.
2. Fechar a gramática completa do envelope e a política de UTF-8/JSON.
3. Definir serialização/canonicalização byte a byte antes de qualquer digest.
4. Definir implementação de detecção de chaves duplicadas.
5. Fechar a tabela de erro para cada campo e todas as combinações simultâneas.
6. Definir linguagem, runtime, dependências, build reproduzível e trilha de auditoria.
7. Revisar os 20 fixtures propostos e ampliar casos degenerados.
8. Revalidar REF-070 e T071 com a matriz final.
9. Resolver formalmente a dívida de desenho de dual_y em PRIMAL_FEASIBILITY, mantendo LP_PRIMAL_ONLY como versão futura possível.
10. Submeter a proposta à aprovação explícita e revisão independente antes do congelamento.

## 11. Estado e conclusão

**Realizado:** matriz documental de fases, precedência, estados, textos autorizados, limites, versionamento e 20 fixtures adicionais propostos.

**Não realizado:** implementação, execução de fixtures, parser, serializador, digest, verificador, testes automatizados, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** a matriz reduz a ambiguidade dos achados 073, mas ainda não fecha o contrato implementável. Os limites numéricos, a gramática byte a byte, a canonicalização e a implementação permanecem bloqueadores. A proposta não deve ser congelada nem tratada como aprovada.

**Preservação:** Fórmulas 001–122 permanecem intactas. Nenhuma fórmula principal foi criada, alterada ou renumerada.
