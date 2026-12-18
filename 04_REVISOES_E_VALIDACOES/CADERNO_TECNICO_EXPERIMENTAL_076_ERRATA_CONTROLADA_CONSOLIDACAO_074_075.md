# Caderno Técnico Experimental 076 — Errata controlada proposta para consolidação dos Cadernos 074 e 075

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta normativa documental; não aprovada, não congelada e não implementada  
**Documentos-base:** Cadernos 068–075  
**Escopo matemático:** programação linear racional contínua na forma padrão de minimização e certificado de Farkas para (Az=b, z\ge0).

## 1. Finalidade e controle de versão

Este caderno consolida, em uma proposta única e rastreável, as decisões sugeridas nos Cadernos 074 e 075. Não apaga, reescreve ou substitui os registros anteriores. Se aprovada, deverá ser incorporada ao contrato-base por nova errata versionada, mantendo o histórico e a identificação da versão normativa.

A proposta busca:
1. estabelecer uma ordem determinística de validação;
2. separar erro de entrada, incompatibilidade de escopo, limite de recursos e falha matemática;
3. eliminar resultados alternativos para a mesma condição;
4. separar o estado matemático do certificado do estado de conformidade do relatório;
5. definir requisitos verificáveis para fixtures e futuras implementações.

**Limite:** este documento é uma consolidação de especificação. Não demonstra que exista software, nem que qualquer fixture tenha sido executado.

## 2. Convenções matemáticas preservadas

Primal:
[
\min_{z\in\mathbb Q^n} c^{\mathsf T}z
\quad\text{sujeito a}\quad Az=b,\quad z\ge0.
]

Dual:
[
\max_{y\in\mathbb{Q}^m} b^{\mathsf T}y
\quad\text{sujeito a}\quad A^{\mathsf T}y\le c,
]
com (y) livre em sinal.

Quando primal e dual são viáveis:
[
L=b^{\mathsf T}y,\qquad U=c^{\mathsf T}z,\qquad G=U-L.
]
A relação exigida é (L\le U). Se (L=U), há certificado de valor ótimo exato para a instância racional declarada. Se (L<U), há somente um limite primal-dual certificado; não há certificado de otimalidade.

Farkas, na convenção desta arquitetura:
[
A^{\mathsf T}y\ge0,\qquad b^{\mathsf T}y<0.
]
Um testemunho que satisfaz ambas as condições certifica inviabilidade de (Az=b, z\ge0), e somente desse sistema na forma declarada.

A aritmética pretendida é racional exata. Não se autoriza ponto flutuante, arredondamento ou tolerância numérica como substituto de igualdade/desigualdade exata.

## 3. Envelope e escopo da proposta

O envelope continua composto por seis seções obrigatórias:
- `format`
- `instance`
- `claim`
- `certificate`
- `integrity`
- `producer`

A proposta mantém os identificadores candidatos do Caderno 072:
- `schema_id = genialidade.lp-farkas-input`
- `schema_version = 0.1.0` (ainda rascunho documental)
- `problem_class = LP_RATIONAL_STANDARD_MIN`
- `convention_id = LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1`

Nenhum identificador é inferido, corrigido ou substituído silenciosamente. Versão, classe ou convenção não reconhecida no contrato ativo conduz a `REJECTED_UNSUPPORTED_SCOPE`.

## 4. Ordem determinística consolidada

A ordem abaixo é normativa apenas como proposta. A primeira falha terminal determina o estado principal. O verificador não continua para fases posteriores depois de uma falha terminal.

| Ordem | Fase | Verificação | Falha principal |
|---:|---|---|---|
| 0 | P0 — recepção bruta | Limite máximo de bytes do perfil, antes de parsing | INDETERMINATE_RESOURCE_LIMIT |
| 1 | P1 — sintaxe/tokenização | JSON estrito, UTF-8 conforme perfil, detecção de chaves duplicadas | REJECTED_MALFORMED |
| 2 | P2 — envelope estrutural | Objeto superior e presença das seis seções; nenhuma seção extra | REJECTED_MALFORMED |
| 3 | P3 — identificação do contrato | Ler `schema_id` e `schema_version` sem interpretar campos específicos ainda | REJECTED_MALFORMED se ausentes/malformados; REJECTED_UNSUPPORTED_SCOPE se bem formados mas não suportados |
| 4 | P4 — validação do schema selecionado | Campos obrigatórios, opcionais, proibidos e tipos locais conforme a versão selecionada | REJECTED_MALFORMED |
| 5 | P5 — escopo matemático e claim | Classe, convenção, claim, target, statement_version e tipo de certificado | REJECTED_UNSUPPORTED_SCOPE para identificador/escopo desconhecido; REJECTED_MALFORMED para combinação conhecida mas estruturalmente proibida, conforme catálogo fechado |
| 6 | P6 — gramática lexical | Tipos numéricos e racionais; canonicalidade | REJECTED_MALFORMED ou REJECTED_NONCANONICAL_RATIONAL |
| 7 | P7 — admissibilidade de recursos | Limites do perfil para m, n, elementos, dígitos e tamanhos previstos | INDETERMINATE_RESOURCE_LIMIT |
| 8 | P8 — coerência dimensional | Relações declaradas entre m, n, A, b, c e vetores, sem alocação desnecessária | REJECTED_DIMENSION_MISMATCH |
| 9 | P9 — dimensões materializadas | Conferência das formas efetivamente recebidas após parsing seguro | REJECTED_DIMENSION_MISMATCH |
| 10 | P10 — integrity | Validar a única representação permitida nesta versão documental | REJECTED_UNSUPPORTED_SCOPE se solicitar mecanismo não suportado |
| 11 | P11 — matemática | Verificações exatas do claim, sem extrapolação | REJECTED_MATHEMATICAL |
| 12 | P12 — classificação | Emitir um estado positivo específico somente após todas as fases aplicáveis | VERIFIED_* específico |

### 4.1 Regra de parada e diagnóstico secundário

- O primeiro bloqueio na ordem acima define um único estado principal.
- Um diagnóstico secundário só pode ser registrado se já tiver sido obtido durante a fase corrente sem executar trabalho posterior ou exceder recursos.
- Depois de limite excedido, não continuar parsing, alocação ou aritmética para procurar outros erros.
- Nenhum achado secundário pode alterar o estado principal.
- O relatório deve registrar a fase, o perfil e a regra que determinaram a decisão, sem alegar verificações não realizadas.

### 4.2 Separação entre recurso e dimensão

- Valor ou estrutura acima de limite configurado no perfil: `INDETERMINATE_RESOURCE_LIMIT`.
- Estrutura dentro do perfil, mas incompatível com as dimensões declaradas: `REJECTED_DIMENSION_MISMATCH`.
- Não classificar uma inconsistência dimensional verificável como falta de recursos.
- Não tentar materializar estrutura que já ultrapassou limite.

## 5. Taxonomia lexical e estrutural

### 5.1 `REJECTED_MALFORMED`

Usar quando a entrada não obedece à sintaxe ou à estrutura exigida: JSON inválido, tipo JSON incorreto, seção ausente, campo obrigatório ausente, chave duplicada, campo extra proibido, cadeia racional que não corresponde à gramática lexical ou combinação estrutural não formada.

### 5.2 `REJECTED_NONCANONICAL_RATIONAL`

Usar quando a cadeia representa uma fração lexicalmente reconhecível, mas viola uma regra de canonicalidade: fração redutível, denominador não positivo, zero fora de `0/1`, sinal positivo explícito, zeros à esquerda ou forma `-0/d). A entrada não é normalizada silenciosamente.

### 5.3 `REJECTED_UNSUPPORTED_SCOPE`

Usar quando o pacote está bem formado o suficiente para identificar uma solicitação, mas pede schema, versão, classe, convenção, claim ou capacidade de contrato que não pertence ao escopo aceito. Não significa falha matemática.

### 5.4 `REJECTED_DIMENSION_MISMATCH`

Usar somente quando as dimensões declaradas/materializadas são internamente incompatíveis, e não por exceder um limite operacional.

### 5.5 `INDETERMINATE_RESOURCE_LIMIT`

Usar quando um limite efetivamente configurado impede concluir a verificação. Não significa que a entrada seja matematicamente falsa ou verdadeira.

### 5.6 `REJECTED_MATHEMATICAL`

Usar somente depois de sintaxe, escopo, recursos e dimensões aprovados, quando o certificado não satisfaz as condições matemáticas do claim. Significa que aquele certificado falhou; não prova automaticamente a afirmação oposta nem a inviabilidade do problema.

## 6. Matriz fechada de claims e certificados

| Claim | Certificado | Campos de dados | Verificações matemáticas | Resultado positivo |
|---|---|---|---|---|
| PRIMAL_FEASIBILITY | LP_PRIMAL_DUAL | primal_z, dual_y | (Az=b), (z\ge0); dual_y somente lexical/estrutural/dimensional | VERIFIED_PRIMAL_FEASIBLE |
| PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL | primal_z, dual_y | primal e dual viáveis; calcular L,U; exigir (L\le U) | VERIFIED_PRIMAL_DUAL_BOUND |
| OPTIMALITY | LP_PRIMAL_DUAL | primal_z, dual_y | primal e dual viáveis; exigir (L=U) | VERIFIED_OPTIMAL_EXACT |
| INFEASIBILITY_FARKAS | FARKAS | farkas_y | (A^{\mathsf T}y\ge0) e (b^{\mathsf T}y<0) | VERIFIED_INFEASIBLE |

### 6.1 Decisão mantida para PRIMAL_FEASIBILITY

Na proposta 0.1.x, `LP_PRIMAL_DUAL` e os campos `primal_z` e `dual_y` continuam estruturalmente exigidos por compatibilidade com o contrato herdado. Para `PRIMAL_FEASIBILITY`, porém, o vetor `dual_y` não participa da verificação matemática nem pode ampliar a conclusão. Sua forma lexical e dimensão são verificadas; sua viabilidade dual não é requisito desse claim.

A alternativa `LP_PRIMAL_ONLY` permanece possibilidade de versão futura e não deve ser introduzida por alteração silenciosa.

### 6.2 Não rebaixar claims automaticamente

Se o claim for `OPTIMALITY` e (L<U), emitir `REJECTED_MATHEMATICAL`. Não converter automaticamente para `VERIFIED_PRIMAL_DUAL_BOUND). Um novo pacote deve declarar expressamente o claim de bound.

## 7. Política de integrity

Enquanto não existir serialização canônica, algoritmo de digest e verificador operacional:
- a seção `integrity` é obrigatória;
- a representação proposta única é `status=NOT_PROVIDED`, `algorithm_id=UNSPECIFIED), `digest=null`;
- qualquer `DECLARED` ou `VERIFIED` é `REJECTED_UNSUPPORTED_SCOPE`;
- não afirmar que integridade, autoria ou autenticidade foram verificadas.

A escolha dessa representação única ainda depende de aprovação e da definição exata do schema. Não calcular digest sobre representação ambígua.

## 8. Duas dimensões de resultado: matemática e relatório

O resultado matemático do certificado e a conformidade do texto que o apresenta são dimensões distintas.

### 8.1 Estado matemático

O estado matemático pode ser um dos estados de rejeição, indeterminação ou verificação definidos neste caderno. Ele responde somente se o certificado apresentado satisfaz o claim matemático declarado.

### 8.2 Estado do relatório

Propõe-se uma classificação separada:
- `REPORT_NOT_EVALUATED`: relatório não examinado;
- `REPORT_SCOPE_CONFORMANT`: texto não ultrapassa a conclusão certificada;
- `REPORT_REJECTED_SCOPE_EXTRAPOLATION`: texto atribui ao certificado uma conclusão além do escopo demonstrado.

Uma reprovação do relatório não altera nem apaga o estado matemático. Exemplo: Farkas pode estar matematicamente verificado para (Az=b, z\ge0), enquanto um relatório que afirma inviabilidade de um modelo inteiro diferente recebe `REPORT_REJECTED_SCOPE_EXTRAPOLATION`.

Esses estados de relatório são uma proposta nova de camada de apresentação; não fazem parte do contrato matemático LP/Farkas até aprovação e versionamento.

## 9. Requisitos mínimos de parser, recursos e aritmética

### 9.1 Chaves duplicadas

O parser deve detectar chaves duplicadas antes de construir uma estrutura que descarte ocorrências repetidas. A capacidade precisa ser demonstrada por testes em objetos de todos os níveis relevantes. Se não puder detectar duplicatas, não emitir estado positivo.

### 9.2 Perfil de recursos

Antes de implementação, definir perfil versionado contendo, no mínimo:
- bytes máximos de entrada;
- máximos de m e n;
- máximo de elementos de A;
- dígitos máximos por numerador/denominador;
- bytes máximos por inteiro intermediário;
- operações aritméticas máximas;
- memória e tempo máximos;
- política de cancelamento;
- comportamento no limite e acima dele;
- identificador do perfil.

Não inventar limites neste caderno. O perfil deve corresponder ao runtime e ao ambiente efetivos.

### 9.3 Operações racionais

Uma operação deve verificar limites antes de alocação quando previsível e monitorar crescimento intermediário. Se exceder o perfil, descartar o resultado parcial e emitir `INDETERMINATE_RESOURCE_LIMIT`. Nunca truncar, aproximar ou reutilizar valor parcial como certificado.

## 10. Matriz de fixtures consolidada

Os casos são especificações de teste, não execuções. A matriz final de cobertura deverá ligar requisito, fase, fixture, oráculo e resultado observado após implementação.

| ID | Condição | Resultado esperado |
|---|---|---|
| D076-01 | Entrada excede limite bruto, mesmo contendo JSON malformado | INDETERMINATE_RESOURCE_LIMIT; sem diagnóstico sintático posterior |
| D076-02 | JSON inválido dentro do limite | REJECTED_MALFORMED |
| D076-03 | Chave duplicada em objeto aninhado | REJECTED_MALFORMED |
| D076-04 | Uma das seis seções ausente ou seção extra | REJECTED_MALFORMED |
| D076-05 | Schema/version ausente ou de tipo errado | REJECTED_MALFORMED |
| D076-06 | Schema/version bem formado, mas não suportado | REJECTED_UNSUPPORTED_SCOPE |
| D076-07 | Campo extra proibido no schema selecionado | REJECTED_MALFORMED |
| D076-08 | Racional lexicalmente inválido | REJECTED_MALFORMED |
| D076-09 | Racional reconhecível, mas não canônico | REJECTED_NONCANONICAL_RATIONAL |
| D076-10 | Dimensão excede limite configurado | INDETERMINATE_RESOURCE_LIMIT |
| D076-11 | Dimensões incoerentes dentro do perfil | REJECTED_DIMENSION_MISMATCH |
| D076-12 | Claim/certificate desconhecido e bem formado | REJECTED_UNSUPPORTED_SCOPE |
| D076-13 | Claim conhecido com combinação explicitamente proibida | REJECTED_MALFORMED, segundo catálogo fechado |
| D076-14 | integrity diferente da única representação permitida | REJECTED_UNSUPPORTED_SCOPE |
| D076-15 | PRIMAL_FEASIBILITY com dual_y estruturalmente válido, mas dual inviável | avaliar somente (Az=b) e (z\ge0) |
| D076-16 | Certificado primal viola (Az=b) ou (z\ge0) | REJECTED_MATHEMATICAL |
| D076-17 | Bound com (L<U) | VERIFIED_PRIMAL_DUAL_BOUND |
| D076-18 | OPTIMALITY com (L<U) | REJECTED_MATHEMATICAL; sem downgrade |
| D076-19 | Farkas com (A^{\mathsf T}y\ge0) e (b^{\mathsf T}y<0) | VERIFIED_INFEASIBLE |
| D076-20 | Farkas falha em uma das condições | REJECTED_MATHEMATICAL |
| D076-21 | Limite de inteiro intermediário excedido | INDETERMINATE_RESOURCE_LIMIT; descartar parcial |
| D076-22 | Certificado matemático válido; relatório extrapola para outro domínio | estado matemático preservado; REPORT_REJECTED_SCOPE_EXTRAPOLATION |
| D076-23 | Certificado válido; relatório respeita o claim | estado matemático preservado; REPORT_SCOPE_CONFORMANT |
| D076-24 | Duas falhas em fases distintas | primeira falha pela ordem; diagnóstico secundário só se já conhecido com segurança |

## 11. Rastreabilidade e critérios de aceitação

Antes de congelar o contrato:
1. cada requisito deverá ter identificador estável;
2. cada requisito deverá apontar para uma ou mais fixtures;
3. cada fixture deverá ter entrada exata, resultado esperado único e justificativa;
4. cada resultado positivo deverá possuir oráculo matemático independente da implementação sob teste;
5. cada mutação negativa deverá demonstrar qual regra é violada;
6. casos de limite deverão testar abaixo, no limite e acima do limite;
7. execução deverá registrar versão de código, contrato, perfil, ambiente e saída;
8. divergências deverão ser preservadas e investigadas, nunca apagadas por atualização do esperado.

Uma fixture especificada não é fixture executada. Um resultado esperado calculado manualmente não é resultado observado. Cobertura de requisitos não é cobertura de código.

## 12. Pontos ainda abertos e bloqueios

A consolidação não resolve, por si só:
- aprovação explícita do autor;
- limites concretos do perfil de execução;
- gramática byte a byte de UTF-8/JSON;
- serialização e canonicalização físicas;
- algoritmo de digest e seu domínio;
- linguagem, runtime, dependências e build reproduzível;
- parser efetivamente capaz de detectar chaves duplicadas;
- comprimento e gramática de metadados do produtor;
- trilha de auditoria e política de autenticação;
- revisão independente;
- implementação e execução de fixtures.

A classificação `REPORT_*` também exige aprovação, contrato de apresentação e versionamento próprio antes de ser tratada como normativa.

## 13. Próximos passos técnicos

1. Revisar adversarialmente o próprio Caderno 076, procurando contradições na ordem P0–P12, nas taxonomias e nos 24 fixtures.
2. Comparar a proposta com REF-070-01 a REF-070-04 e T071-01 a T071-12, preservando os originais.
3. Construir uma matriz requisito–fase–estado–fixture–oráculo–evidência.
4. Só depois de resolver as divergências, preparar errata versionada para o Caderno 068.
5. Não iniciar implementação enquanto os limites, a gramática, a canonicalização e a aprovação do contrato estiverem pendentes.

## 14. Estado real e preservação

**Realizado:** consolidação documental proposta dos Cadernos 074 e 075; ordem de validação P0–P12; separação entre recursos e dimensões; taxonomia lexical; matriz de claims; camada independente para conformidade do relatório; 24 fixtures propostos; critérios de rastreabilidade.

**Não realizado:** aprovação explícita, congelamento, parser, serializador, canonicalização byte a byte, digest, verificador, testes automatizados, execução dos fixtures, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** o Caderno 076 é uma proposta de errata controlada mais precisa, mas ainda não é contrato aprovado nem implementável. A próxima etapa é tentar refutá-lo, não presumir que esteja correto.

**Preservação:** Fórmulas 001–122 permanecem intactas. Nenhuma fórmula principal foi criada, alterada ou renumerada. Cadernos 001–075 permanecem preservados, sem substituição silenciosa.
