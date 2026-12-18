# Caderno Técnico Experimental 084 — Errata controlada para correção dos achados 083

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 080, 082 e 083  
**Escopo:** contrato documental LP racional contínuo e certificado de Farkas, versão candidata 0.1.0.

## 1. Objetivo e preservação

Este caderno responde aos seis achados A083-01 a A083-06 sem alterar retroativamente os documentos anteriores. Os Cadernos 072, 080, 082 e 083 permanecem como histórico de decisões, propostas e revisões.

A decisão arquitetural desta errata é explícita: **P1 valida sintaticamente o documento JSON inteiro antes de P2/P3; P3 interrompe apenas a validação semântica específica do schema quando o par bootstrap não é suportado.** Portanto, um schema desconhecido não significa que os bytes do payload não foram lidos pelo parser genérico. Significa que o payload não será interpretado segundo um schema não reconhecido.

Esta escolha privilegia JSON integralmente bem formado e detecção global de chaves duplicadas. A alegação anterior de “não percorrer” o payload é restringida: P3 não faz travessia semântica específica do schema, mas o parser genérico P1 já percorreu a sintaxe JSON inteira.

Não houve implementação, parsing executado, fixture, teste automatizado, fuzzing, benchmark ou validação computacional. Este documento é uma proposta de especificação.

## 2. Decisão arquitetural e ordem P0–P12 — A083-01

| Fase | Operação normativa proposta | Resultado terminal |
|---|---|---|
| P0 | Limitar o total de bytes brutos recebidos antes de decodificar. | Excesso: INDETERMINATE_RESOURCE_LIMIT. |
| P1 | Validar UTF-8 estrito e analisar sintaticamente o JSON completo, com detecção global de chaves duplicadas e limites incrementais. Nenhuma regra semântica de schema é aplicada. | Erro UTF-8/JSON ou chave duplicada: REJECTED_MALFORMED. Limite impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| P2 | Confirmar que a raiz é objeto JSON e que os caminhos bootstrap `$.schema_id` e `$.schema_version` existem. Não validar ainda valores semânticos nem percorrer conteúdo de payload. | Raiz não objeto ou caminho ausente: REJECTED_MALFORMED. |
| P3 | Validar tipo string, não vazio e gramática lexical dos dois identificadores; comparar o par exato com a lista de schemas suportados. | Tipo/vazio/gramática inválida: REJECTED_MALFORMED. Par lexicalmente válido, mas não suportado: REJECTED_UNSUPPORTED_SCOPE. |
| P4 | Validar estrutura, tipos, campos obrigatórios e campos permitidos conforme o schema selecionado. | Violação estrutural: REJECTED_MALFORMED. |
| P5 | Validar identificadores semânticos e combinações admitidas: problem_class, convention_id, claim.type, certificate.type, statement_version e target. | Forma lexical inválida: REJECTED_MALFORMED. Valor válido, mas não suportado/incompatível: REJECTED_UNSUPPORTED_SCOPE. |
| P6 | Validar gramática lexical dos racionais, respeitando limites de token/dígitos antes de conversão. | Cadeia inválida: REJECTED_MALFORMED. Limite impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| P7 | Validar canonicalidade racional sem normalização silenciosa, dentro do orçamento de operações. | Não canônico: REJECTED_NONCANONICAL_RATIONAL. Orçamento impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| P8 | Validar dimensões declaradas e limites superiores versionados antes de materialização. | Limite excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P9 | Contar elementos observados durante parsing/streaming e comparar com dimensões declaradas. | Divergência demonstrada: REJECTED_DIMENSION_MISMATCH. |
| P10 | Materializar estruturas aprovadas e validar invariantes internos da representação. | Invariante interno inválido sem divergência P9: REJECTED_MALFORMED. Limite excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P11 | Validar integrity conforme contrato candidato do Caderno 080, distinguindo estrutura inválida de mecanismo não suportado. | Estrutura inválida: REJECTED_MALFORMED. Mecanismo válido não suportado: REJECTED_UNSUPPORTED_SCOPE. |
| P12 | Executar apenas o teste matemático correspondente ao claim selecionado. | Violação matemática: REJECTED_MATHEMATICAL. Recurso insuficiente: INDETERMINATE_RESOURCE_LIMIT. Sucesso: estado positivo específico do claim. |

### 2.1 Significado preciso da parada em P3

A validação integral em P1 é genérica e limitada à sintaxe JSON, UTF-8, estrutura sintática e política global de chaves duplicadas. Ela não atribui significado a campos específicos do schema, não valida dimensões LP, não interpreta racionais nem verifica certificados.

Se P3 encontrar schema_id/schema_version lexicalmente válidos, porém não suportados, a execução termina ali. P4–P12 não são executadas. O payload já foi lido pelo parser genérico em P1, mas não é semanticamente interpretado segundo schema desconhecido.

A telemetria registra fase de parada, par bootstrap e lista de fases não executadas. Não deve registrar payload integral por padrão.

## 3. Bootstrap: classificação determinística — A083-02

Os campos obrigatórios ficam no nível raiz:

| Caminho | Regra de P2 | Regra de P3 |
|---|---|---|
| `$.schema_id` | Deve existir. | Deve ser string JSON não vazia e obedecer à gramática da seção 4. |
| `$.schema_version` | Deve existir. | Deve ser string JSON não vazia e obedecer à gramática da seção 4. |

Classificação única:
- raiz não objeto: REJECTED_MALFORMED em P2;
- qualquer caminho ausente: REJECTED_MALFORMED em P2;
- valor que não seja string: REJECTED_MALFORMED em P3;
- string vazia ou fora da gramática: REJECTED_MALFORMED em P3;
- par lexicalmente válido, mas não suportado: REJECTED_UNSUPPORTED_SCOPE em P3.

Não há coerção, alias, fallback, busca recursiva ou inferência. A mesma entrada deve receber a mesma fase e classificação em todas as implementações conformes.

## 4. Gramática lexical versionada de identificadores — A083-03

Para a versão candidata 0.1.0, propõe-se gramática ASCII restrita. O objetivo é tornar a distinção entre malformado e não suportado determinística, não afirmar que esta gramática seja universal.

- **schema_id:** um ou mais segmentos minúsculos separados por ponto; cada segmento começa com `a-z` e pode continuar com `a-z`, `0-9` ou hífen; não pode terminar em hífen.
  - Forma ABNF simplificada: `schema-id = segment *( "." segment )`; `segment = ALPHA-LOW *( ALPHA-LOW / DIGIT / "-" )`; o último caractere do segmento deve ser letra minúscula ou dígito.
  - Exemplo admitido já usado no histórico: `genialidade.lp-farkas-input`.
- **schema_version:** exatamente três componentes decimais não negativos separados por ponto: `major.minor.patch`; cada componente é `0` ou número sem zero inicial; sem sinal, sufixo ou espaços.
  - Exemplo histórico: `0.1.0`.
- **Identificadores semânticos enumerados:** letras ASCII maiúsculas, dígitos e sublinhado; primeiro caractere letra maiúscula; sem espaços ou hífens.
  - Exemplos históricos: `LP_RATIONAL_STANDARD_MIN`, `PRIMAL_FEASIBILITY`, `LP_PRIMAL_DUAL`.
- **target:** letras ASCII minúsculas, dígitos e hífen; primeiro caractere letra minúscula; sem espaços.
  - Exemplo histórico: `instance`.

A gramática lexical é separada da lista de valores suportados. Uma string que obedece à gramática, mas não consta da matriz positiva da versão, é REJECTED_UNSUPPORTED_SCOPE. Uma string fora da gramática é REJECTED_MALFORMED.

Strings JSON são decodificadas antes da verificação lexical. Escape JSON válido que resulte em caractere permitido é avaliado pelo valor decodificado. Caracteres Unicode fora de ASCII, espaços, controles e caracteres invisíveis são rejeitados para esses identificadores nesta versão candidata.

**Ressalva:** a gramática acima é proposta e ainda exige revisão adversarial; não deve ser tratada como contrato congelado.

## 5. Perfil de recursos: unidades e pontos de medição — A083-04

Os valores numéricos máximos não são inventados neste caderno. Devem constar de perfil de recursos versionado associado ao schema. Sem esse perfil preenchido, a especificação não está pronta para implementação interoperável.

| Recurso | Unidade normativa | Ponto de medição | Regra |
|---|---|---|---|
| Entrada bruta | byte octeto | Antes de UTF-8 | Contar todos os bytes recebidos; o byte que excederia o máximo não é aceito. |
| Texto decodificado | ponto de código Unicode | Após UTF-8 estrito | Contar valores escalares Unicode; não usar unidade UTF-16. |
| Tokens JSON | evento/token do parser | Durante P1 | Definir uma tabela de eventos do parser no perfil; cada evento definido conta uma vez. |
| Profundidade | níveis de aninhamento | Ao entrar em array/objeto | Raiz tem profundidade zero; cada container aninhado incrementa um. |
| String JSON | ponto de código Unicode decodificado | Ao decodificar string | Escapes contam pelo caractere resultante, não pelo número de bytes da grafia escapada; bytes brutos continuam cobertos por P0. |
| Racional | dígitos ASCII por numerador/denominador e caracteres por token | Antes de conversão numérica | Contar sinal e separador em contador lexical separado; dígitos contam individualmente. |
| Elementos | número inteiro de elementos | Durante parsing/streaming | Incrementar antes de aceitar cada elemento; não materializar matriz para contar. |
| Operações | unidades de operação definidas | Antes de cada operação custosa | O perfil deve enumerar operações e custo; não usar estimativa dependente de linguagem. |
| Memória | bytes alocados pelo processo verificador | Antes de alocação controlada | Limite operacional; registrar método de medição e overhead incluído no perfil de implementação. |

### 5.1 Regras comuns dos limites

1. Limite máximo é inclusivo: valor igual ao máximo é aceito; o próximo incremento que o ultrapassaria causa INDETERMINATE_RESOURCE_LIMIT.
2. Contadores devem usar representação capaz de detectar overflow; overflow do contador é tratado como INDETERMINATE_RESOURCE_LIMIT, nunca como valor pequeno por wraparound.
3. Contadores incrementam antes de aceitar o item que excederia o limite.
4. A primeira condição terminal observada prevalece; após ela, não se continua lendo para procurar erro posterior.
5. Métricas operacionais informativas não podem alterar classificação normativa.
6. O perfil precisa especificar números máximos, tabela de tokens e método de memória antes de qualquer declaração de conformidade.

## 6. Taxonomia P10 — A083-05

A classificação fica restrita aos estados já existentes; esta errata não cria novo código de resultado:

- **REJECTED_DIMENSION_MISMATCH:** reservado exclusivamente a divergência demonstrada em P9 entre dimensão declarada e contagem efetivamente observada.
- **REJECTED_MALFORMED:** usado em P10 quando a representação materializada viola invariante estrutural interno, referência obrigatória, consistência de objeto ou forma de dados, sem que P9 tenha demonstrado divergência dimensional.
- **INDETERMINATE_RESOURCE_LIMIT:** materialização interrompida por limite de memória, operações ou outro orçamento.
- **REJECTED_MATHEMATICAL:** não é usado em P10; fica reservado à avaliação matemática P12.

Se P10 detectar uma inconsistência que deveria ter sido capturada em P9, registra-se defeito de implementação/protocolo para investigação, mas o resultado externo continua sendo REJECTED_MALFORMED se a estrutura materializada não puder ser aceita. Não se reclassifica retroativamente como DIMENSION_MISMATCH sem contagem demonstrada.

## 7. Política global para chaves JSON duplicadas — A083-06

Na versão candidata 0.1.0, **chaves duplicadas são proibidas em qualquer objeto JSON do documento inteiro**, inclusive em subárvores que seriam semanticamente ignoradas após seleção de schema.

A comparação ocorre sobre o nome da chave após decodificação de escapes JSON. Assim, duas grafias diferentes que decodifiquem para a mesma sequência de pontos de código são duplicatas. Não se aplica normalização Unicode; de todo modo, identificadores do contrato são restritos à gramática ASCII.

A duplicata é detectada em P1 e resulta em REJECTED_MALFORMED. Esta regra é independente de schema_id e evita comportamento variável entre validadores. Um schema futuro que deseje permitir duplicatas precisará de nova versão e revisão explícita; não há exceção local nesta versão candidata.

## 8. Rastreabilidade dos achados

| Achado | Resolução proposta | Seção |
|---|---|---|
| A083-01 | P1 valida JSON inteiro; P3 interrompe apenas semântica específica do schema desconhecido. | 2 |
| A083-02 | Fase e resultado fixos para raiz, ausência, tipo, vazio e não suporte. | 3 |
| A083-03 | Gramática lexical ASCII proposta para schema, versão, identificadores semânticos e target. | 4 |
| A083-04 | Unidades, pontos de medição, inclusividade, overflow e interrupção definidos; valores máximos continuam pendentes. | 5 |
| A083-05 | P9 exclusivo para divergência dimensional; P10 estrutural inválido recebe MALFORMED. | 6 |
| A083-06 | Duplicatas proibidas globalmente, após decodificação da chave, em P1. | 7 |

## 9. Pendências antes de implementação

1. Revisão adversarial desta errata e aprovação explícita da arquitetura de parsing integral.
2. Fixação dos valores numéricos do perfil de recursos, tabela exata de eventos/tokens e método de medição de memória.
3. Revisão da gramática lexical e compatibilidade com todos os identificadores já registrados nos Cadernos 072/080.
4. Pacotes completos serializados de referência para cada claim, com envelopes e integrity definidos.
5. Testes de conformidade para JSON inválido, duplicatas com escapes equivalentes, schema desconhecido com payload semanticamente inválido, limites inclusivos e overflow.
6. Implementações independentes e comparação diferencial antes de qualquer declaração de conformidade.

## 10. Estado final

**Estado:** errata documental proposta; seis achados A083-01 a A083-06 tratados; ainda não aprovada nem congelada; perfil numérico de recursos incompleto; sem implementação e sem testes computacionais executados.

A decisão central elimina a ambiguidade: o JSON inteiro é analisado sintaticamente em P1; schema desconhecido encerra a validação semântica específica em P3, não a leitura sintática já realizada. A gramática lexical e as unidades de medição ficam propostas, mas a ausência dos valores máximos de recursos impede declarar o contrato implementável.

**Próxima etapa:** Caderno Técnico Experimental 085 — revisão adversarial independente do Caderno 084.
