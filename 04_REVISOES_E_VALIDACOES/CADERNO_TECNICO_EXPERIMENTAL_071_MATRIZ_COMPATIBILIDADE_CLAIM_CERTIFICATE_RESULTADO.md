# Caderno Técnico Experimental 071 — Matriz normativa de compatibilidade entre afirmação, certificado, campos e resultado

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** especificação documental de compatibilidade e limites de conclusão  
**Dependência:** Cadernos 057–070  
**Escopo:** LP racional contínua na forma padrão de minimização e certificado de inviabilidade de Farkas conforme a convenção do Caderno 068.

## 1. Objetivo

Este caderno fecha, em uma matriz única, a relação entre:
1. a afirmação solicitada (`claim.type`);
2. o tipo de certificado (`certificate.certificate_type`);
3. os campos obrigatórios em `certificate.data`;
4. as condições matemáticas que precisam ser verificadas;
5. o estado final permitido;
6. as conclusões que são expressamente proibidas.

O princípio central é **não ampliar a conclusão além do claim e das condições efetivamente verificadas**. Um vetor presente no pacote não equivale a uma propriedade verificada; uma propriedade verificada não autoriza automaticamente qualquer afirmação mais forte.

Este é um contrato documental proposto. Não é parser, software implementado, teste executado ou validação computacional.

## 2. Convenções matemáticas vinculantes no escopo

Primal:
\[
\min c^{\mathsf T}z\quad\text{sujeito a}\quad Az=b,\quad z\geq0.
\]

Dual:
\[
\max b^{\mathsf T}y\quad\text{sujeito a}\quad A^{\mathsf T}y\leq c,
\]
com \(y\) livre em sinal.

Para candidatos primal e dual viáveis:
\[
L=b^{\mathsf T}y,\qquad U=c^{\mathsf T}z,\qquad G=U-L.
\]

Farkas para inviabilidade de \(Az=b,z\geq0\):
\[
A^{\mathsf T}y\geq0,\qquad b^{\mathsf T}y<0.
\]

Todas as operações são racionais exatas. Nenhuma tolerância de ponto flutuante faz parte desta versão.

## 3. Matriz normativa claim × certificate

A matriz a seguir é a proposta fechada para a versão lógica 0.1.x. Combinações não listadas são rejeitadas antes de qualquer cálculo matemático.

| claim.type | certificate_type aceito | Campos obrigatórios em data | Verificações obrigatórias | Resultado positivo permitido |
|---|---|---|---|---|
| PRIMAL_FEASIBILITY | LP_PRIMAL_DUAL | primal_z, dual_y | validar dimensões; verificar Az=b e z≥0. dual_y é estruturalmente exigido pelo tipo, mas não é usado para ampliar o claim | VERIFIED_PRIMAL_FEASIBLE |
| PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL | primal_z, dual_y | primal viável; dual viável; calcular L e U; confirmar L≤U | VERIFIED_PRIMAL_DUAL_BOUND |
| OPTIMALITY | LP_PRIMAL_DUAL | primal_z, dual_y | primal viável; dual viável; calcular L e U; exigir L=U | VERIFIED_OPTIMAL_EXACT |
| INFEASIBILITY_FARKAS | FARKAS | farkas_y | verificar Aᵀy≥0 e bᵀy<0 | VERIFIED_INFEASIBLE |

### 3.1 Combinações proibidas

- PRIMAL_FEASIBILITY + FARKAS;
- PRIMAL_DUAL_BOUND + FARKAS;
- OPTIMALITY + FARKAS;
- INFEASIBILITY_FARKAS + LP_PRIMAL_DUAL;
- qualquer claim com certificate_type desconhecido;
- qualquer campo de dados não listado para o certificate_type;
- ausência de campo obrigatório;
- campos simultâneos de tipos diferentes, por exemplo primal_z e farkas_y no mesmo certificado.

**Regra de versão:** nesta proposta, PRIMAL_FEASIBILITY utiliza LP_PRIMAL_DUAL por compatibilidade com o esquema 068 atual, embora somente primal_z participe da conclusão. Uma futura versão pode introduzir LP_PRIMAL_ONLY com alteração explícita de versão e novos fixtures. Não aceitar ambos os tipos como sinônimos na mesma versão.

## 4. Matriz de campos, dimensões e uso

| Campo | Tipo | Dimensão | Usado em | Condição |
|---|---|---:|---|---|
| m | inteiro positivo | escalar | todos | número de linhas de A |
| n | inteiro positivo | escalar | todos | número de colunas de A |
| A | matriz racional | m×n | todos | retangular, sem linhas irregulares |
| b | vetor racional | m | todos | lado direito |
| c | vetor racional | n | todos | objetivo primal |
| primal_z | vetor racional | n | claims primal-dual | coordenadas ≥0 e Az=b |
| dual_y | vetor racional | m | claims primal-dual | livre em sinal; Aᵀy≤c quando o claim exigir verificação dual |
| farkas_y | vetor racional | m | Farkas | Aᵀy≥0 e bᵀy<0 |

Para PRIMAL_FEASIBILITY, o campo dual_y permanece obrigatório por causa do certificate_type escolhido, mas o contrato determina que ele não é avaliado para o resultado solicitado. Essa regra é menos econômica, porém evita uma alteração silenciosa do esquema 0.1.x. A presença de dual_y não autoriza reportar dual feasibility, bound ou optimality.

## 5. Matriz de resultados e limites de conclusão

| Claim | Resultado positivo | Não pode concluir | Motivo |
|---|---|---|---|
| PRIMAL_FEASIBILITY | VERIFIED_PRIMAL_FEASIBLE | dual viável, limite inferior, gap, otimalidade, unicidade | o claim verifica apenas Az=b e z≥0 |
| PRIMAL_DUAL_BOUND | VERIFIED_PRIMAL_DUAL_BOUND | otimalidade se L<U; unicidade; solução ótima única | bound válido não implica igualdade |
| OPTIMALITY | VERIFIED_OPTIMAL_EXACT | unicidade do ótimo; estabilidade; condicionamento; validade fora da instância | igualdade certifica valor ótimo, não unicidade |
| INFEASIBILITY_FARKAS | VERIFIED_INFEASIBLE | inviabilidade de outra instância, outra convenção ou problema ampliado | testemunho vale para A,b declarados e convenção fixada |

### 5.1 Distinção entre conteúdo e conclusão

- Um campo preenchido é dado recebido, não fato matemático.
- Um vetor dual presente no pacote não é dual viável até que o verificador confira todas as desigualdades.
- Um valor L ou U informado pelo produtor não é aceito como resultado; o verificador deve recalculá-lo.
- Um digest declarado pelo produtor não prova autenticidade nem correção matemática.
- Um certificado matematicamente válido não autentica quem o produziu.
- Um resultado positivo é restrito à instância exata recebida e validada.

## 6. Procedimentos de verificação por claim

### 6.1 PRIMAL_FEASIBILITY

1. Confirmar compatibilidade claim/certificate.
2. Validar dimensões de A, b, c, primal_z e dual_y conforme o esquema.
3. Interpretar cada racional somente após validação de canonicalidade.
4. Calcular exatamente Az.
5. Exigir Az=b coordenada a coordenada.
6. Exigir z_i≥0 para todo i.
7. Emitir VERIFIED_PRIMAL_FEASIBLE somente se todas as condições passarem.

Não avaliar dual_y para inferir propriedades adicionais. Uma implementação pode validar sua sintaxe e dimensão por exigência estrutural, mas não deve transformá-lo em conclusão dual.

### 6.2 PRIMAL_DUAL_BOUND

1. Verificar primal: Az=b e z≥0.
2. Verificar dual: Aᵀy≤c.
3. Calcular L=bᵀy e U=cᵀz com aritmética racional exata.
4. Exigir L≤U.
5. Emitir VERIFIED_PRIMAL_DUAL_BOUND.
6. Informar G=U−L como diferença exata, sem chamá-la de erro numérico.

Se L>U, rejeitar matematicamente o certificado; não inverter sinais nem trocar os vetores.

### 6.3 OPTIMALITY

1. Executar integralmente as verificações primal e dual.
2. Calcular L e U.
3. Exigir L=U.
4. Emitir VERIFIED_OPTIMAL_EXACT.

Se L<U, o certificado pode sustentar um bound, mas não o claim de otimalidade: resultado REJECTED_MATHEMATICAL para o claim recebido. Não rebaixar silenciosamente o claim para PRIMAL_DUAL_BOUND.

### 6.4 INFEASIBILITY_FARKAS

1. Confirmar certificate_type=FARKAS.
2. Validar dimensão de farkas_y igual a m.
3. Calcular Aᵀy.
4. Exigir todas as coordenadas de Aᵀy não negativas.
5. Calcular bᵀy.
6. Exigir bᵀy estritamente negativo.
7. Emitir VERIFIED_INFEASIBLE.

Se qualquer desigualdade falhar, emitir REJECTED_MATHEMATICAL. Não aceitar desigualdade estrita substituída por igualdade.

## 7. Matriz de rejeição estrutural e matemática

| Situação | Estado proposto | Camada |
|---|---|---|
| claim/certificate incompatíveis | REJECTED_MALFORMED | esquema |
| campo obrigatório ausente ou campo extra | REJECTED_MALFORMED | esquema |
| vetor com tamanho incorreto | REJECTED_DIMENSION_MISMATCH | dimensão |
| racional não canônico | REJECTED_NONCANONICAL_RATIONAL | representação |
| escopo/convenção desconhecida | REJECTED_UNSUPPORTED_SCOPE | versão/escopo |
| Az≠b | REJECTED_MATHEMATICAL | primal |
| alguma coordenada de z<0 | REJECTED_MATHEMATICAL | primal |
| alguma coordenada de Aᵀy>c em claim dual | REJECTED_MATHEMATICAL | dual |
| L>U | REJECTED_MATHEMATICAL | dualidade |
| claim OPTIMALITY com L<U | REJECTED_MATHEMATICAL | otimalidade |
| Aᵀy tem coordenada negativa em Farkas | REJECTED_MATHEMATICAL | Farkas |
| bᵀy≥0 em Farkas | REJECTED_MATHEMATICAL | Farkas |
| limite de recurso impede conclusão | INDETERMINATE_RESOURCE_LIMIT | execução |
| mecanismo necessário não suportado | NOT_VERIFIED_UNSUPPORTED | escopo operacional |

A ordem determinística deve seguir a precedência do contrato 068, refinada para: recepção/limites → sintaxe e duplicidade → envelope/campos → versão/escopo → racionais → dimensões → compatibilidade claim/certificate → integridade operacional, se habilitada → aritmética do claim → classificação.

## 8. Vetores de teste derivados da matriz

Os vetores abaixo são especificações de testes futuros, não testes executados.

| ID | Base | Mutação | Resultado esperado |
|---|---|---|---|
| T071-01 | REF-070-01 | manter z=[1,0] | VERIFIED_PRIMAL_FEASIBLE |
| T071-02 | REF-070-01 | trocar z por [0,0] | REJECTED_MATHEMATICAL |
| T071-03 | REF-070-01 | dual_y com dimensão errada | REJECTED_DIMENSION_MISMATCH |
| T071-04 | REF-070-01 | dual_y dimensionalmente correto, mas dual inviável | claim primal continua verificável; não inferir dual |
| T071-05 | REF-070-02 | manter z=[0,1], y=[1] | VERIFIED_PRIMAL_DUAL_BOUND |
| T071-06 | REF-070-02 | trocar y por [2] | REJECTED_MATHEMATICAL |
| T071-07 | REF-070-03 | trocar z por [0,1] mantendo y=[1] | REJECTED_MATHEMATICAL para OPTIMALITY |
| T071-08 | REF-070-04 | manter y=[-1] | VERIFIED_INFEASIBLE |
| T071-09 | REF-070-04 | trocar y por [1] | REJECTED_MATHEMATICAL |
| T071-10 | qualquer | combinar claim Farkas com LP_PRIMAL_DUAL | REJECTED_MALFORMED |
| T071-11 | qualquer | adicionar campo não permitido em data | REJECTED_MALFORMED |
| T071-12 | qualquer | limite de recurso excedido | INDETERMINATE_RESOURCE_LIMIT |

T071-04 é especialmente importante: o pacote PRIMAL_FEASIBILITY contém dual_y porque o tipo de certificado o exige, mas um dual matematicamente inválido não pode invalidar nem ampliar uma afirmação que depende exclusivamente do primal. O contrato deve dizer explicitamente se a verificação de conteúdo não utilizado se limita à sintaxe/dimensão. A proposta deste caderno é essa: validar estrutura e dimensão de dual_y, mas não sua viabilidade para esse claim.

## 9. Compatibilidade com os Cadernos 068–070

- Caderno 068: preserva os quatro claims, dois certificate_type e as convenções matemáticas. Este caderno fecha a matriz de compatibilidade proposta, sem alterar retroativamente o texto 068.
- Caderno 069: os achados sobre target, statement_version, integrity, gramática racional, extensão, precedência e reconciliação documental continuam pendentes até errata formal. A revisão de A069-01 no Caderno 070 é mantida.
- Caderno 070: os quatro pacotes REF-070-01 a REF-070-04 são mapeados diretamente à matriz. A matriz não afirma que os pacotes foram executados.
- Cadernos 057–067: contratos, certificados, estados, arquitetura e rastreabilidade permanecem referências documentais; nenhum status de implementação é inferido.

## 10. Critérios para aceitar esta matriz

A matriz só pode ser considerada aprovada documentalmente depois de:
- [ ] confirmar que PRIMAL_FEASIBILITY exige LP_PRIMAL_DUAL na versão 0.1.x, embora só avalie primal;
- [ ] confirmar que campos não utilizados no claim são validados apenas estruturalmente/dimensionalmente;
- [ ] confirmar a rejeição de combinações não listadas;
- [ ] confirmar que OPTIMALITY com gap positivo é rejeitado, sem downgrade automático;
- [ ] confirmar os quatro estados positivos e seus limites de conclusão;
- [ ] harmonizar os nomes de statement_version no Caderno 068;
- [ ] incorporar a precedência refinada por errata;
- [ ] revisar os doze vetores T071-01 a T071-12 antes de transformá-los em testes automatizados.

## 11. Decisões ainda abertas

Este caderno não fecha:
1. serialização byte a byte e canonicalização completa;
2. algoritmo e domínio do digest;
3. limites numéricos de m, n, dígitos e memória;
4. gramática e limites de metadados do produtor;
5. política definitiva de extensions;
6. linguagem/runtime e parser capaz de detectar chaves duplicadas;
7. política operacional de integridade e autenticação;
8. política de relatório de múltiplos erros simultâneos.

Essas decisões permanecem explicitamente abertas; não são preenchidas por suposição.

## 12. Estado real e conclusão

**Realizado:** matriz claim × certificate × campos × verificações × resultado; limites de conclusão; procedimentos por claim; catálogo de rejeições; doze vetores de teste especificados; reconciliação conceitual com os Cadernos 068–070.

**Não realizado:** implementação, parser, digest, execução de testes, fuzzing, benchmark, comparação independente ou validação computacional.

**Conclusão:** a matriz fornece uma proposta normativa mais precisa para impedir que um resultado limitado seja apresentado como conclusão mais forte. O contrato 068 ainda requer errata controlada para incorporar os pontos pendentes; não está congelado e não deve ser usado como especificação final de implementação até essa revisão. Fórmulas 001–122 permanecem intactas; nenhum novo número de fórmula principal foi criado ou renumerado.


## Consolidação posterior — Caderno 072

A matriz deste caderno foi incorporada à errata controlada proposta no [Caderno 072](CADERNO_TECNICO_EXPERIMENTAL_072_ERRATA_CONTROLADA_CONTRATO_LP_FARKAS.md). A incorporação preserva: quatro claims; LP_PRIMAL_DUAL para PRIMAL_FEASIBILITY com dual_y estruturalmente validado, mas matematicamente não avaliado para esse claim; ausência de downgrade automático de OPTIMALITY com gap positivo; rejeição de combinações não listadas. A errata ainda depende de aprovação e não congela o contrato.
