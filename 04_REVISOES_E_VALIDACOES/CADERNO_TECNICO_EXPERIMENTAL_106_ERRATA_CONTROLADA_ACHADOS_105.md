# Caderno Técnico Experimental 106 — Errata controlada dos achados A105-01 a A105-10

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada, não implementada e não validada computacionalmente  
**Base:** Cadernos 072, 084, 085, 102, 103, 104 e 105  
**Escopo:** responder aos dez achados A105-01 a A105-10, melhorar a rastreabilidade e tornar explícitas as dependências sem antecipar decisões reservadas ao autor.

## 1. Objetivo e preservação

Este caderno transforma os achados da revisão adversarial 105 em requisitos documentais mais precisos. Não declara os achados encerrados e não converte proposta anterior em decisão aprovada.

Permanecem preservados:
- Fórmulas 001–122, sem alteração ou renumeração;
- Cadernos 001–105 e seus históricos;
- contrato matemático LP/Farkas registrado no Caderno 072;
- distinção entre proposta, decisão do autor, implementação, teste executado, validação e auditoria independente.

Publicação, commit, existência de arquivo ou ausência de objeção não equivalem a aprovação normativa. Nenhum status histórico será reconstruído por inferência.

## 2. Classes documentais e regra de interpretação

Cada item deste caderno deve ser interpretado em uma das classes abaixo:

1. **Esclarecimento proposto:** melhora a precisão sem escolher uma alternativa normativa.
2. **Requisito proposto:** descreve uma condição que uma futura especificação deverá satisfazer.
3. **Decisão reservada:** exige escolha explícita do autor ou autoridade por ele designada.
4. **Evidência pendente:** depende de artefato, registro, execução ou revisão identificável.
5. **Não demonstrado:** a evidência disponível não permite afirmar conformidade.
6. **INDETERMINADO:** não é possível concluir com os elementos disponíveis; não significa aprovação nem reprovação.
7. **Não executado:** o procedimento ou teste ainda não foi realizado.
8. **Demonstrado no escopo declarado:** evidência suficiente foi apresentada para uma propriedade delimitada; não implica validade universal.

Essas classes não formam uma escala única. Uma decisão pode estar registrada enquanto sua implementação não foi executada; um teste pode ter sido executado sem validação independente. Ausência de evidência não equivale a resultado falso.

## 3. E106-01 — Matriz de proveniência documental (responde A105-01)

### 3.1 Registro de fontes

As afirmações históricas relevantes devem apontar para um registro de proveniência contendo:
- identificador da afirmação;
- arquivo e caminho no repositório;
- título e seção específica;
- natureza do documento: proposta, errata, revisão adversarial, decisão, implementação ou relatório de teste;
- versão, commit ou hash, quando disponível;
- proposição exata sustentada;
- limitações da fonte;
- relação com documentos anteriores ou posteriores.

A distinção entre Caderno 084 e Caderno 085 é obrigatória: o 084 é uma errata proposta; o 085 é uma revisão adversarial dessa errata. O Caderno 072 declara que o contrato LP/Farkas é proposta documental, não especificação congelada. O Caderno 102 também declara expressamente que suas respostas são propostas não aprovadas e não implementadas. O Caderno 103 registra achados adversariais; o 104 é a errata proposta desses achados; o 105 é a revisão adversarial do 104.

### 3.2 Referências mínimas já identificadas

| Documento | Caminho no repositório | Natureza documental registrada |
|---|---|---|
| Caderno 072 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_072_ERRATA_CONTROLADA_CONTRATO_LP_FARKAS.md | Errata proposta; não aprovada nem congelada |
| Caderno 084 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_084_ERRATA_CONTROLADA_CORRECAO_ACHADOS_083.md | Errata proposta; não aprovada, congelada ou implementada |
| Caderno 102 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_102_ERRATA_CONTROLADA_ACHADOS_101.md | Resposta documental proposta; não aprovada, congelada ou implementada |
| Caderno 103 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_103_REVISAO_ADVERSARIAL_CADERNO_102.md | Revisão adversarial documental |
| Caderno 104 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_104_ERRATA_CONTROLADA_ACHADOS_103.md | Errata documental proposta |
| Caderno 105 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_105_REVISAO_ADVERSARIAL_CADERNO_104.md | Revisão adversarial documental |

Esta tabela identifica documentos, mas não substitui a recuperação integral do histórico Git nem prova que não existam decisões em outros locais. O estado histórico de aprovação do Caderno 084 permanece INDETERMINADO até evidência explícita suficiente.

**Critério de saída:** cada afirmação histórica material tem referência granular e a fonte é classificada corretamente.  
**Estado:** parcialmente estruturado; inventário integral e confirmação histórica pendentes. A105-01 permanece aberto.

## 4. E106-02 — Definições candidatas autocontidas de P, C, L e B (responde A105-02)

### 4.1 Origem documental

O Caderno 102, seção 3, registrou as seguintes definições candidatas:
- P: o prefixo efetivamente aceito demonstra violação lexical ou sintática?
- C: há evidência confiável de que a unidade delimitada foi recebida integralmente?
- L: a quantidade total da unidade, quando conhecida por framing validado, excede o limite aplicável?
- B: orçamento máximo de octetos que o parser pode aceitar/processar conforme o perfil; não é, por definição, o comprimento da mensagem nem o limite de transporte.

O Caderno 104 exigiu que P/C/L não mudassem de significado entre documentos ou camadas. O Caderno 105 identificou que a definição não estava reproduzida de forma autocontida.

### 4.2 Tabela de definição documental candidata

| Símbolo | Definição candidata | Condição de uso | Limitação |
|---|---|---|---|
| P | Existência de evidência de violação lexical/sintática no prefixo efetivamente aceito | A evidência deve identificar camada e offset em octetos | P=TRUE não prova que a unidade inteira chegou |
| C | Evidência confiável de recebimento integral da unidade delimitada | Exige delimitação e término segundo protocolo/perfil identificados | Sem framing suficiente, C não pode ser TRUE |
| L | Evidência de que o comprimento total da unidade excede o limite aplicável | O comprimento total deve ser conhecido por framing confiável | Se o comprimento total é desconhecido, L=UNKNOWN, não FALSE |
| B | Orçamento máximo de octetos do parser, definido por perfil | Deve declarar unidade, ponto de medição e comportamento ao exceder | Não confundir com tamanho total da unidade ou limite do transporte |

Esta reprodução é uma consolidação documental de definições já propostas no Caderno 102. Não é aprovação normativa nem definição de algoritmo.

### 4.3 Separação dos domínios

Quatro domínios devem ser representados separadamente:
1. valor da proposição: TRUE, FALSE ou UNKNOWN, quando aplicável;
2. aplicabilidade: aplicável ou não aplicável, com justificativa;
3. evidência: presente, ausente, contraditória ou insuficiente, com referência;
4. estado operacional: não iniciado, em andamento, aguardando entrada, concluído ou interrompido, conforme perfil futuro.

NOT_APPLICABLE não pode ser tratado como valor lógico verdadeiro ou falso. UNKNOWN não pode ser convertido em FALSE. A ausência de evidência não prova ausência do fenômeno.

### 4.4 Invariantes documentais candidatos

- C=TRUE exige evidência de framing e término conforme protocolo identificado.
- C=UNKNOWN quando a delimitação ou o término não puder ser demonstrado.
- L=TRUE exige comprimento total conhecido e superior ao limite aplicável.
- L=UNKNOWN quando o comprimento total não for conhecido.
- P=TRUE pode coexistir com C=UNKNOWN, pois um prefixo pode demonstrar erro antes da chegada integral da unidade.
- B deve ser aplicado no ponto de medição declarado pelo perfil.

**Decisões reservadas:** semântica final de cada predicado, perfil de framing, política de precedência, tabela combinatória e mapeamento para estados finais. Não se cria nem modifica estado do catálogo LP/Farkas.

**Critério de saída:** definições versionadas, domínios separados e tabela combinatória aprovada pelo autor antes de qualquer implementação.  
**Estado:** definições candidatas consolidadas; álgebra e aprovação pendentes. A105-02 permanece aberto.

## 5. E106-03 — Regra de encerramento e estados multidimensionais (responde A105-03)

Até decisão explícita do autor, nenhum achado será marcado CLOSED apenas por publicação, resposta documental, ausência de objeção ou cumprimento parcial de uma dimensão.

O registro de cada achado deve separar, no mínimo, estas dimensões:
- resposta documental;
- decisão normativa;
- implementação;
- teste;
- validação;
- revisão independente, quando exigida pelo escopo.

Cada dimensão recebe seu próprio estado e evidência. “Não aplicável” exige justificativa vinculada ao escopo; não significa automaticamente requisito satisfeito.

### 5.1 Proposta de pré-condições para futura regra CLOSED

Antes de habilitar CLOSED, uma política aprovada deverá identificar:
1. classe e escopo do achado;
2. critérios de saída definidos antes da execução;
3. decisões necessárias e autoridade responsável;
4. evidências exigidas e seus identificadores;
5. dimensões aplicáveis e justificativas para as não aplicáveis;
6. tratamento de contradições e limitações;
7. dependências e impacto sobre outros achados;
8. possibilidade e procedimento de reabertura;
9. registro imutável do ato de encerramento e de sua autoridade.

A lista é requisito proposto para futura política; não estabelece que todas as classes de achado precisem da mesma combinação de validação ou auditoria. Essa diferenciação depende de decisão do autor.

**Critério de saída:** regra específica por classe, aprovada, versionada e testável; sem transição automática para CLOSED.  
**Estado:** CLOSED permanece indisponível nesta proposta. A105-03 e A103-10 permanecem abertos.

## 6. E106-04 — Referência de execução, integridade e imutabilidade (responde A105-04)

A expressão “referência imutável” não deve ser usada como propriedade presumida de um caminho, URL, nome ou identificador.

O registro futuro deve distinguir:
- **identificador:** como localizar ou nomear o artefato;
- **integridade:** se o conteúdo corresponde aos bytes previamente registrados;
- **autenticidade:** se a origem ou emissor foi autenticado por mecanismo declarado;
- **temporalidade:** o que se sabe sobre momento e sequência de aquisição;
- **retenção/disponibilidade:** se o artefato continua acessível durante o prazo declarado;
- **resistência à alteração:** quais ameaças de substituição ou exclusão foram consideradas.

Um digest pode ajudar a detectar alteração do conteúdo comparado, mas não prova isoladamente autoria, origem, data, completude, disponibilidade futura ou segurança do ambiente.

**Requisito proposto:** toda referência de execução deverá identificar o artefato, o método de aquisição, o escopo de integridade, a versão do perfil, as limitações e as lacunas conhecidas. A tecnologia e a raiz de confiança permanecem pendentes de modelo de ameaças.

**Critério de saída:** mecanismo escolhido após análise de ameaças e evidência reproduzível de cada propriedade reivindicada.  
**Estado:** requisito documental proposto; mecanismo não escolhido. A105-04 permanece aberto.

## 7. E106-05 — Ordenação e determinismo de eventos concorrentes (responde A105-05)

“Mesmo conjunto de eventos” não é necessariamente “mesma sequência”. Para avaliar determinismo, cada perfil futuro deve declarar qual traço lógico será comparado e qual informação de ordenação é confiável.

O perfil deverá especificar:
- fonte da ordem: chegada, sequência do protocolo, dependência causal ou outra regra declarada;
- escopo da ordem: sessão, unidade, fluxo ou sistema;
- tratamento de eventos simultâneos e empates;
- tratamento de evento atrasado, repetido, ausente ou fora de ordem;
- condição de término e evento posterior ao término;
- comportamento após crash, retomada ou reinício;
- resultado quando a ordem necessária não puder ser demonstrada.

A ordem observada pelo escalonador do runtime não pode ser tratada automaticamente como ordem lógica do protocolo. Se os dados não determinarem uma ordem suficiente, o sistema não deve inventá-la silenciosamente: deverá aguardar, rejeitar ou produzir estado inconclusivo conforme regra futura aprovada.

**Critério de saída:** perfil define traço lógico e oráculos; execuções com o mesmo traço produzem resultado observável equivalente, independentemente do escalonamento, ou resultado inconclusivo explicitamente previsto.

**Decisões reservadas:** protocolo, algoritmo de sequência, política de reordenação e estados finais.  
**Estado:** requisitos propostos; perfil e testes pendentes. A105-05 e A103-03 permanecem abertos.

## 8. E106-06 — Classificação dos cenários T104 e T105 (responde A105-06)

Os itens T104-01 a T104-10 e T105-01 a T105-10 são cenários documentais propostos. Não são fixtures completos, testes executados ou resultados aprovados.

A nomenclatura obrigatória até a conversão é:
**“cenário de aceitação a detalhar — não executado”.**

Para se tornar fixture reproduzível, cada caso deverá conter:
1. identificador estável;
2. requisito e achado cobertos;
3. versão do perfil e configuração;
4. bytes exatos de entrada;
5. fragmentação ou sequência exata de eventos;
6. estado inicial;
7. ambiente e versão da implementação;
8. resultado esperado por camada;
9. offsets e unidades;
10. contadores e efeitos laterais esperados;
11. código/diagnóstico esperado;
12. critério binário de aprovação/reprovação;
13. resultado real, data e artefato de execução, após execução.

Um cenário só poderá ser chamado “fixture criado” quando a entrada e o oráculo estiverem preservados. Só poderá ser chamado “teste executado” quando houver execução identificável. “Aprovado” exige comparação do resultado real com o oráculo e registro de ambiente e limitações.

**Estado:** cenários anteriores não executados; nenhum teste é declarado aprovado. A105-06 permanece aberto até conversão e execução adequadas.

## 9. E106-07 — EOF, entrada incompleta e diagnóstico invariável (responde A105-07)

### 9.1 Distinção de estados

A análise incremental deve distinguir:
- **entrada ainda aberta e prefixo incompleto:** pode ser completado por bytes futuros;
- **entrada finalizada com EOF:** não haverá novos bytes; a incompletude pode então ser classificada como truncamento;
- **erro já demonstrável no prefixo:** existe violação que não pode ser corrigida por bytes futuros;
- **limite de recurso:** a avaliação foi interrompida sem conclusão semântica.

Não se deve classificar prefixo incompleto como truncamento antes de receber sinal confiável de fim de fluxo. Tampouco se deve ignorar erro já demonstrável apenas porque a unidade ainda não terminou.

### 9.2 Matriz mínima de posições de EOF

A futura gramática/perfil deverá definir oráculos para EOF:
- antes de qualquer valor raiz;
- dentro de sequência UTF-8 multibyte;
- após caractere de escape e antes do caractere escapado;
- dentro de sequência Unicode escapada;
- dentro de string;
- dentro de número;
- dentro de literal;
- após valor raiz, mas antes de concluir a regra de trailing data;
- após separador que exige outro membro/valor;
- dentro de objeto ou array antes do fechamento.

A lista é uma cobertura mínima proposta, não uma gramática completa nem um catálogo de códigos de erro.

### 9.3 Offsets e fragmentação

Offsets de diagnóstico devem declarar unidade em octetos e posição relativa ao fluxo lógico da unidade. Para o mesmo fluxo final de octetos, fragmentações distintas devem produzir o mesmo resultado final e offsets, sob o mesmo perfil, limites e sinalização de EOF.

O primeiro erro observado pelo runtime não deve ser confundido com o primeiro erro normativamente reportável. A regra de precedência precisa ser definida antes de implementar códigos finais. Limite de recurso impeditivo não pode ser apresentado como validação bem-sucedida.

**Critério de saída:** matriz de EOF e precedência aprovada, seguida de fixtures para cada camada e comparação de fragmentações.  
**Estado:** requisitos propostos; gramática, precedência e códigos pendentes. A105-07 e A103-08 permanecem abertos.

## 10. E106-08 — Lacunas anteriores à primeira aquisição verificável (responde A105-08)

Toda cadeia de custódia deverá declarar o ponto inicial efetivamente verificável e não sugerir continuidade anterior sem evidência.

Campos documentais propostos:
- primeiro evento de aquisição conhecido;
- fonte e responsável pela aquisição, se comprováveis;
- timestamp, fuso e incerteza, quando disponíveis;
- método de aquisição e integridade;
- primeira verificação independente ou interna, identificada pelo escopo;
- período anterior sem evidência, se existente;
- contradições, transformações e transferências conhecidas.

Estados candidatos para o início temporal/probatório:
- conhecido e sustentado por evidência;
- estimado, com método e incerteza;
- desconhecido;
- contraditório.

Esses rótulos não autenticam a fonte. Uma integridade verificada a partir de determinado ponto não prova integridade anterior. Datas ou autoria não podem ser inventadas para preencher lacunas.

**Critério de saída:** cada cadeia explicita seu ponto inicial verificável e suas lacunas.  
**Estado:** requisito proposto; processo de aquisição e controles pendentes. A105-08 e A103-09 permanecem abertos.

## 11. E106-09 — Registro de dependências e alcance de revogações (responde A105-09)

Propõe-se um registro de dependências para permitir análise de impacto sem presumir propagação automática.

Tipos candidatos de nós:
- artefato;
- versão;
- perfil/configuração;
- execução;
- evidência;
- decisão;
- requisito;
- fixture/teste;
- achado;
- conclusão derivada.

Tipos candidatos de relação:
- deriva de;
- depende de;
- verifica;
- contradiz;
- substitui;
- revoga;
- é afetado por.

Cada relação deverá possuir origem, destino, escopo, justificativa e evidência. A relação “revoga” não deve ser inferida apenas porque dois documentos citam o mesmo componente.

Quando uma evidência for revogada, o procedimento deverá:
1. identificar o artefato e a regra afetada;
2. localizar dependências diretas conhecidas;
3. examinar dependências transitivas;
4. classificar cada item como afetado, potencialmente afetado, não afetado com justificativa ou indeterminado;
5. preservar a conclusão anterior e acrescentar evento de reavaliação;
6. registrar limitações da busca de dependências.

Não se escolhe banco de dados, algoritmo de grafo ou mecanismo criptográfico nesta errata.

**Critério de saída:** dependências relevantes são rastreáveis e o escopo da revogação é reproduzível dentro dos limites documentados.  
**Estado:** estrutura conceitual proposta; mecanismo e testes pendentes. A105-09 permanece aberto.

## 12. E106-10 — Vocabulário tipado de ausência, incerteza e resultado (responde A105-10)

Os termos abaixo devem ser usados com dimensão e escopo explícitos:

| Termo | Significado documental proposto | Não significa |
|---|---|---|
| NÃO INICIADO | Trabalho ainda não começou | Resultado inconclusivo |
| EM ANDAMENTO | Trabalho começou e não terminou | Sucesso parcial |
| EVIDÊNCIA NÃO APRESENTADA | Não foi fornecida no registro examinado | Evidência inexistente no mundo |
| EVIDÊNCIA NÃO LOCALIZADA | Busca declarada não encontrou evidência dentro do escopo pesquisado | Prova de que nunca existiu |
| EVIDÊNCIA CONTRADITÓRIA | Fontes relevantes sustentam afirmações incompatíveis | Escolha automática de uma fonte |
| INCONCLUSIVO POR LIMITE | Recursos ou limites impediram concluir | Aprovação ou reprovação |
| NÃO APLICÁVEL | Requisito não se aplica ao escopo, com justificativa | Requisito satisfeito automaticamente |
| DEMONSTRADO NO ESCOPO | Evidência sustenta propriedade delimitada | Validade universal |
| REFUTADO NO ESCOPO | Evidência contradiz propriedade delimitada | Refutação de propriedades não examinadas |
| INDETERMINADO | Dados insuficientes ou incompatíveis impedem conclusão | Falso, zero ou rejeitado |

O registro deverá acrescentar: dimensão, escopo, motivo, evidência consultada, responsável e data/versão quando conhecidos. O vocabulário é uma proposta de harmonização documental e não substitui estados técnicos específicos do parser ou do contrato LP/Farkas.

**Critério de saída:** uso consistente e tipado em todos os novos registros, sem converter ausência em falsidade ou incerteza em sucesso.  
**Estado:** vocabulário proposto; adoção normativa pendente. A105-10 permanece aberto.

## 13. Matriz de correspondência dos achados

| Achado | Resposta neste caderno | Resultado após a errata |
|---|---|---|
| A105-01 | Seção 3 | Estrutura de proveniência proposta; inventário completo pendente |
| A105-02 | Seção 4 | Definições candidatas reproduzidas; álgebra e aprovação pendentes |
| A105-03 | Seção 5 | Pré-condições propostas; CLOSED não habilitado |
| A105-04 | Seção 6 | Propriedades separadas; mecanismo não escolhido |
| A105-05 | Seção 7 | Requisitos de ordenação propostos; protocolo pendente |
| A105-06 | Seção 8 | Cenários classificados; nenhum fixture/teste declarado executado |
| A105-07 | Seção 9 | Requisitos de EOF propostos; gramática e oráculos pendentes |
| A105-08 | Seção 10 | Lacunas explicitadas; aquisição e prova pendentes |
| A105-09 | Seção 11 | Modelo de dependências proposto; mecanismo pendente |
| A105-10 | Seção 12 | Vocabulário tipado proposto; adoção normativa pendente |

Nenhum A105 é encerrado por esta errata. Os achados A103 continuam abertos conforme a matriz do Caderno 103 e a resposta documental do Caderno 104. A errata não encerra retroativamente achados anteriores.

## 14. Cenários de aceitação a detalhar — não executados

| ID | Cenário | Resultado documental esperado |
|---|---|---|
| T106-01 | Afirmação histórica sem caminho e seção da fonte | Marcar proveniência incompleta |
| T106-02 | P/C/L usados com significados diferentes em dois módulos | Bloquear consolidação até definição versionada |
| T106-03 | Achado marcado CLOSED apenas por resposta documental | Não aceitar encerramento sem regra e evidências exigidas |
| T106-04 | Digest usado como única prova de autenticidade e retenção | Separar propriedades e limitar a alegação |
| T106-05 | Eventos concorrentes sem ordem lógica demonstrável | Não inventar ordem; aplicar estado definido pelo perfil futuro |
| T106-06 | Cenário T104 descrito como teste aprovado sem execução | Reclassificar como cenário não executado |
| T106-07 | Prefixo incompleto recebe EOF e passa a ser truncado | Distinguir estado provisório de resultado final |
| T106-08 | Cadeia começa após período de origem desconhecida | Registrar lacuna anterior sem alegação retroativa |
| T106-09 | Evidência revogada sustenta múltiplas conclusões | Registrar dependências e alcance conhecido/indeterminado |
| T106-10 | Ausência de evidência é registrada como refutação | Corrigir estado e preservar escopo da busca |

**Estado:** dez cenários documentais propostos; não são fixtures executáveis e não foram executados.

## 15. Pendências e decisões reservadas ao autor

Permanecem pendentes, entre outras:
1. aprovação ou revisão das definições candidatas de P/C/L/B;
2. perfil de transporte e framing;
3. política de ordenação, replay, reinício e concorrência;
4. gramática JSON, limites, precedência e códigos de diagnóstico;
5. regra de encerramento por classe de achado;
6. política de proveniência, retenção e confiança;
7. modelo de ameaças e aceitação de risco residual;
8. mecanismo de integridade, autenticação e armazenamento;
9. formato e mecanismo do registro de dependências;
10. eventual decisão nova sobre questões históricas cujo status permaneça INDETERMINADO.

Nenhuma dessas decisões é tomada em nome do autor por este caderno.

## 16. Estado real e conclusão

**Realizado:** consolidação documental dos dez achados A105; reprodução das definições candidatas P/C/L/B do Caderno 102; separação de propriedades de integridade e autenticidade; esclarecimento de EOF, concorrência, encerramento, proveniência, dependências e vocabulário de status; criação de dez cenários de aceitação a detalhar.

**Não realizado:** aprovação do autor; congelamento normativo; recuperação integral do histórico Git; escolha de protocolo ou tecnologia; implementação; fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança.

**Conclusão:** esta errata reduz ambiguidades e organiza as dependências, mas não torna o sistema pronto para implementação. Os dez achados A105 permanecem abertos até que seus critérios sejam satisfeitos com decisões e evidências adequadas. Os achados A103 também permanecem abertos. Fórmulas 001–122, Cadernos 001–105 e o contrato matemático LP/Farkas permanecem preservados.

**Próxima etapa recomendada:** revisão adversarial do próprio Caderno 106, seguida de uma matriz de decisões reservadas ao autor. Somente depois de revisão e aprovação explícita deverá ser avaliada a conversão de cenários em fixtures executáveis.
