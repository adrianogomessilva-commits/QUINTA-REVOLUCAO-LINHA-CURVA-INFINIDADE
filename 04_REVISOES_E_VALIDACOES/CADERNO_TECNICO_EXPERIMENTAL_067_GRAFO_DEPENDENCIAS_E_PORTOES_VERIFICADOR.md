# Caderno Técnico Experimental 067 — Grafo de dependências e portões de conformidade do verificador

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITUDE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio:** ChatGPT (GPT-6), em pesquisa, organização, formalização e revisão  
**Continuidade:** Cadernos 061–066  
**Natureza:** análise arquitetural, dependências lógicas e critérios de liberação  
**Estado:** grafo e portões especificados documentalmente; implementação, execução e validação computacional não realizadas.

## 1. Objetivo

O Caderno 066 aplicou a rastreabilidade a afirmações e fixtures de LP primal-dual e Farkas. Este Caderno 067 aprofunda a questão anterior à execução: **quais componentes dependem de quais outros, e quais condições precisam ser satisfeitas antes que o verificador possa emitir cada tipo de conclusão?**

A meta é impedir que um módulo posterior seja considerado confiável quando depende de uma camada ainda ambígua, incompleta ou não testada. O grafo é uma especificação de dependências, não evidência de que os módulos foram construídos.

## 2. Escopo e referências

- Caderno 057: fundamentos de certificados primal-dual e Farkas.
- Cadernos 058–060: pacote, conformidade e aritmética racional.
- Caderno 061: integração dos contratos.
- Caderno 062: arquitetura lógica do verificador.
- Caderno 063: comparação independente.
- Caderno 064: geração de casos, cobertura e contraexemplos.
- Caderno 065: rastreabilidade de afirmações e evidências.
- Caderno 066: aplicação piloto a LP e Farkas.

Não se alteram as Fórmulas 001–122. Este documento não escolhe linguagem de programação, biblioteca, algoritmo de hash ou formato binário definitivo.

## 3. Unidades do grafo

Cada nó representa um contrato ou responsabilidade verificável. A dependência \(X\rightarrow Y\) significa que Y pressupõe a conclusão válida de X; não significa que X seja suficiente para provar Y.

| Nó | Unidade | Entrada necessária | Saída/obrigação |
|---|---|---|---|
| N0 | Definição da instância e da classe matemática | Convenção, objetivo, restrições, domínios | Problema inequívoco e escopo declarado |
| N1 | Envelope e versão do pacote | Bytes/objeto recebido | Estrutura identificável e versão reconhecida |
| N2 | Parser seguro | Envelope e limites de entrada | Estrutura tipada; rejeição de sintaxe ambígua |
| N3 | Canonicalidade racional | Tokens racionais e gramática | Frações canônicas ou rejeição explícita |
| N4 | Integridade do pacote | Serialização canônica e algoritmo fixado | Digest recalculado e comparado |
| N5 | Dimensões e tipos | Instância e certificados tipados | Compatibilidade dimensional comprovada |
| N6 | Núcleo de aritmética exata | Racionais válidos e limites de recurso | Operações exatas ou estado de limite/erro |
| N7 | Verificador de viabilidade | Matrizes, vetores e candidatos | Verificação de igualdades e desigualdades |
| N8 | Verificador de teorema/certificado | Viabilidade e convenção matemática | LP primal-dual, Farkas ou outro contrato suportado conferido |
| N9 | Classificador de resultado | Resultados matemáticos e estados de falha | Estado final sem sobreafirmação |
| N10 | Trilha de auditoria | Entradas, versões, decisões e saídas | Registro reconstruível e rastreável |
| N11 | Suíte de testes e cobertura | Requisitos, fixtures e oráculos | Evidência de comportamento testado |
| N12 | Comparação independente | Especificação congelada e duas implementações | Divergências analisadas, não apenas contadas |

## 4. Grafo de dependências

Representação resumida:

\[
N0\rightarrow N5,\quad N1\rightarrow N2\rightarrow N3,\quad
(N0,N2,N3)\rightarrow N4,
\]
\[
(N0,N2,N3)\rightarrow N5,\quad (N3,N5)\rightarrow N6,
\]
\[
(N0,N5,N6)\rightarrow N7,\quad (N7,N8)\rightarrow N9,
\]
\[
(N1,\ldots,N9)\rightarrow N10,\quad
(N0,\ldots,N10)\rightarrow N11,\quad
(N0,\ldots,N11)\rightarrow N12.
\]

A notação de agrupamento indica que todos os pré-requisitos listados precisam ser satisfeitos para a etapa dependente. A trilha N10 deve registrar também falhas e rejeições, não apenas resultados positivos.

### 4.1 Ordem lógica de construção

Uma ordem candidata, sujeita à revisão de implementação, é:
1. congelar a definição da instância e as convenções matemáticas (N0);
2. especificar envelope, versão e parser (N1–N2);
3. fechar gramática e canonicalidade racional (N3);
4. congelar serialização e integridade (N4);
5. implementar dimensões e tipos (N5);
6. implementar e testar o núcleo racional com limites (N6);
7. implementar verificações de viabilidade (N7);
8. implementar os contratos LP/Farkas (N8);
9. classificar resultados e falhas (N9);
10. produzir trilha de auditoria (N10);
11. executar testes e medir cobertura (N11);
12. realizar comparação independente (N12).

A ordem não impede testes unitários antecipados em módulos isolados. Ela impede apenas que uma conclusão final dependa de um pré-requisito não satisfeito.

## 5. Portões de conformidade

Um portão é uma condição de passagem. “Não avaliado” e “bloqueado” não equivalem a aprovado.

| Portão | Condição mínima de passagem | Evidência exigida | Situação atual |
|---|---|---|---|
| G0 — Escopo | Instância, forma padrão, domínio e convenções de sinal definidos | Especificação versionada e exemplos de fronteira | Parcialmente documentado; congelamento pendente |
| G1 — Entrada | Parser rejeita sintaxe inválida, campos duplicados e estruturas fora do esquema | Testes positivos/negativos e logs | Não implementado |
| G2 — Racionais | Canonicalidade e operações exatas obedecem ao contrato | Testes unitários e propriedades algébricas | Não implementado |
| G3 — Integridade | Serialização e digest são determinísticos e reproduzíveis | Vetores de digest e testes de alteração | Algoritmo/serialização ainda não congelados |
| G4 — Dimensões | Toda operação valida dimensões e tipos antes de calcular | Casos dimensionais válidos e inválidos | Não implementado |
| G5 — Matemática | Viabilidade, dualidade e Farkas são verificados corretamente | Fixtures analíticas e testes executados | Derivações manuais disponíveis; software não implementado |
| G6 — Falhas e recursos | Erros, escopo não suportado e limites não geram falsa aprovação | Testes de falha, limites e entradas adversariais | Não executado |
| G7 — Auditoria | Resultado pode ser reconstruído a partir de entradas, versões e trilha | Logs completos e esquema de auditoria | Não implementado |
| G8 — Independência | Implementações distintas concordam nos casos comuns e divergências são explicadas | Execução diferencial e análise independente | Não iniciado |

### 5.1 Estados de portão

- **PASS:** todos os critérios e evidências definidos para o portão foram satisfeitos na versão identificada.
- **FAIL:** ao menos um critério obrigatório foi violado.
- **BLOCKED:** falta pré-requisito ou dependência anterior.
- **NOT_EVALUATED:** ainda não foi executado ou analisado.
- **NOT_APPLICABLE:** o portão não se aplica ao escopo declarado, com justificativa.

Não usar “PASS” com base apenas em documento de projeto ou resultado esperado escrito manualmente.

## 6. Regras de propagação de falhas

1. Se G0 falhar, conclusões matemáticas posteriores ficam BLOCKED: não existe instância inequívoca para verificar.
2. Se G1 falhar, o pacote deve ser rejeitado antes de operações matemáticas.
3. Se G2 falhar, resultados que dependem de comparação ou igualdade exata ficam BLOCKED ou REJECTED conforme a natureza da falha.
4. Se G3 falhar, a integridade do pacote não pode ser afirmada. Isso não prova que os números estejam matematicamente errados; significa que a identidade do conteúdo não foi estabelecida pelo mecanismo declarado.
5. Se G4 falhar, nenhuma operação dimensionalmente incompatível deve prosseguir.
6. Se G5 falhar, o certificado matemático correspondente deve ser rejeitado; não emitir conclusão de ótimo ou inviabilidade.
7. Se G6 falhar, o sistema não é seguro para emitir aprovações sob as condições de recurso testadas.
8. Se G7 falhar, o resultado pode até ter sido calculado, mas não satisfaz o requisito de reconstrução auditável.
9. Se G8 falhar, a divergência exige investigação; não escolher automaticamente a saída majoritária nem presumir qual implementação está correta.

Uma falha de digest não deve ser rotulada como refutação do teorema de dualidade. Uma falha de aritmética do verificador não refuta a matemática convencional; refuta a implementação examinada. A distinção entre objeto matemático, especificação, implementação e evidência deve permanecer explícita.

## 7. Relação com os testes do Caderno 066

| Teste 066 | Nó/portão primário | Dependências relevantes |
|---|---|---|
| T066-01 — LP-OPT-01 | N7/N8, G5 | N0, N3, N5, N6 |
| T066-02 — LP-GAP-01 | N7/N8, G5 | N0, N3, N5, N6 |
| T066-03 — FARKAS-INF-01 | N8, G5 | N0, N3, N5, N6 |
| T066-04 — PRIMAL-INVALID | N7, G5 | N0, N5, N6 |
| T066-05 — DUAL-INVALID | N7, G5 | N0, N5, N6 |
| T066-06 — Fração não canônica | N2/N3, G1/G2 | N1, gramática |
| T066-07 — Dimensões incompatíveis | N5, G4 | N0, N2 |
| T066-08 — Limite de recurso | N6/N9, G2/G6 | limites e política de estado |
| T066-09 — Digest divergente | N4, G3 | N1, N2, serialização |
| T066-10 — Classe não suportada | N0/N9, G0/G6 | catálogo de escopo |

Essa tabela associa cada teste a seu principal portão; não significa que um único teste seja suficiente para aprovar o portão inteiro.

## 8. Análise de riscos e controles

| Risco | Efeito possível | Controle necessário |
|---|---|---|
| Convenção matemática ambígua | Certificado válido para outro problema ser aceito incorretamente | Instância e convenção versionadas |
| Parser permissivo | Interpretações diferentes do mesmo pacote | Gramática estrita e rejeição de ambiguidade |
| Fração não canônica | Comparação de conteúdo e digest inconsistentes | Canonicalidade verificável |
| Overflow ou crescimento excessivo | Falha, travamento ou resultado incorreto | Inteiros exatos e limites explícitos |
| Verificação parcial tratada como sucesso | Falsa aprovação | Estados separados e bloqueio por dependência |
| Digest tratado como prova matemática | Confusão entre integridade e validade | Separar G3 de G5 |
| Duas implementações com erro comum | Concordância enganosa | Independência por dimensões e oráculos |
| Log incompleto | Impossibilidade de reconstrução | Trilha estruturada e versionada |

## 9. Critérios para atualização do grafo

O grafo deve receber nova versão quando:
- um contrato de entrada ou de certificado mudar;
- uma classe matemática nova for adicionada;
- uma operação aritmética passar a ser suportada;
- um novo estado de resultado for introduzido;
- uma dependência for removida ou adicionada;
- uma falha de teste revelar dependência omitida;
- uma implementação demonstrar que a ordem de execução precisa ser alterada.

Toda alteração deve indicar o nó afetado, os nós descendentes, os testes impactados e a evidência que motivou a mudança. Não atualizar o grafo silenciosamente.

## 10. Estado e próxima etapa

**Concluído neste caderno:** definição dos nós N0–N12, grafo de dependências, ordem candidata de construção, portões G0–G8, regras de propagação de falhas e ligação dos testes T066-01 a T066-10.

**Não realizado:** implementação, execução de testes, medição de cobertura, fuzzing, benchmark, comparação independente e validação computacional.

**Continuidade após os Cadernos 068–069:** o Caderno 068 propôs o contrato mínimo de entrada; a auditoria documental do Caderno 069 identificou ambiguidades e inconsistências que impedem declarar o contrato congelado. A próxima etapa é revisar e incorporar erratas controladas ao Caderno 068, reconciliar os documentos de referência e só então definir serialização/canonicalização e digest de produção. Parser e verificador continuam bloqueados.

Este caderno não cria fórmula principal, não modifica as Fórmulas 001–122 e não declara o verificador validado.


**Continuidade após o Caderno 070:** quatro pacotes completos de referência foram documentados e conferidos algebricamente no Caderno 070. O contrato 068 continua em rascunho; a implementação permanece bloqueada até o fechamento dos critérios documentais e da matriz claim/certificate. Os exemplos ainda não foram executados por software.
