# Caderno Técnico Experimental 083 — Revisão adversarial do Caderno 082

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria externa, implementação ou validação computacional  
**Documento examinado:** Caderno Técnico Experimental 082  
**Escopo:** errata documental do contrato LP/Farkas candidato 0.1.0.

## 1. Objetivo e limites

Esta revisão tenta refutar a consistência interna do Caderno 082. O foco é a compatibilidade entre parsing JSON estrito, seleção precoce de schema, limites de recursos, classificação de erros e afirmações de parada em P3.

A revisão é exclusivamente documental. Não foram executados parser, fixtures, testes automatizados, fuzzing, benchmarks ou implementações independentes. Os achados abaixo são problemas de especificação observados no texto, não defeitos de software demonstrados.

## 2. Achados adversariais

### A083-01 — A parada em P3 não está conciliada com o parsing JSON completo em P1

**Evidência:** P1 exige parsing JSON estrito e detecção de chaves duplicadas; P3 declara que um schema desconhecido encerra a execução sem percorrer ou interpretar o payload.

**Problema:** a expressão “parsing JSON estrito” pode significar que o documento inteiro já foi sintaticamente analisado antes de P3. Nesse caso, o payload foi necessariamente lido e tokenizado, embora não tenha sido validado semanticamente. O texto não define essa distinção. Se P1 fizer parsing completo, a alegação de encerramento precoce pode ser entendida incorretamente como não leitura do payload. Se P1 fizer apenas parsing parcial, não fica claro como garante sintaxe JSON estrita e detecção de chaves duplicadas em todo o documento.

**Correção proposta:** separar explicitamente:
1. decodificação/validação lexical e parsing estrutural genérico do JSON;
2. extração limitada dos dois campos bootstrap;
3. seleção de schema;
4. travessia/validação semântica específica do payload.

Definir se P1 valida a sintaxe de todo o documento antes de P3 ou se o protocolo permite interromper a leitura após bootstrap. Não afirmar simultaneamente validação integral de JSON e ausência de leitura do payload. Se a sintaxe integral for requisito, dizer que schema desconhecido impede somente a inspeção semântica/schema-specific após P3, não o parsing genérico já concluído.

**Classificação:** ambiguidade de arquitetura confirmada.

### A083-02 — A ordem P2/P3 não fixa a classificação de bootstrap ausente ou com tipo incorreto

**Evidência:** P2 confirma presença/legibilidade do bootstrap; P3 lê schema_id/schema_version. A seção 4 afirma que ausências, tipos incorretos ou strings vazias podem ser classificados em P2/P3 “conforme o momento”.

**Problema:** a expressão “conforme o momento” permite resultados diferentes para a mesma entrada, dependendo da implementação. A fase responsável por cada falha precisa ser determinística.

**Correção proposta:** P2 verifica apenas raiz objeto e existência dos caminhos bootstrap sem coerção; P3 valida os tipos string, não vazio e gramática lexical mínima dos dois identificadores. Alternativamente, P2 pode validar tudo isso, mas a escolha deve ser única. Em ambos os casos, ausência/tipo inválido/vazio deve resultar em REJECTED_MALFORMED, sempre na mesma fase.

**Classificação:** precedência insuficientemente especificada.

### A083-03 — Gramática lexical dos identificadores continua aberta

**Evidência:** o Caderno 082 exige strings não vazias e comparação exata, mas remete a gramática lexical completa para trabalho futuro.

**Problema:** não está definido se espaços, caracteres de controle escapados, caracteres Unicode, barras, pontos, hífens ou caracteres fora de ASCII são aceitos. Isso afeta a fronteira entre REJECTED_MALFORMED e REJECTED_UNSUPPORTED_SCOPE.

**Correção proposta:** definir gramática lexical versionada para schema_id, schema_version e identificadores semânticos. Até que a gramática seja fixada, marcar o contrato como incompleto para implementação interoperável; não inventar uma gramática retroativamente nesta revisão.

**Classificação:** lacuna de especificação confirmada.

### A083-04 — Limites incrementais não possuem unidade normativa e ponto de medição uniforme

**Evidência:** o Caderno 082 lista bytes, caracteres, tokens, profundidade, strings, dígitos, operações, memória e elementos, mas não define a unidade exata e quando cada contador é incrementado.

**Problema:** implementações podem medir bytes UTF-8 antes ou depois de decodificação, caracteres Unicode como pontos de código ou unidades UTF-16, tokens antes ou depois de escapes, memória estimada ou efetivamente alocada. Assim, o mesmo documento pode exceder um limite em uma implementação e não em outra.

**Correção proposta:** criar perfil versionado de recursos com unidade, ponto de medição, regra de incremento, inclusividade do limite, overflow do contador e comportamento de interrupção. Separar limites normativos de entrada de métricas operacionais informativas.

**Classificação:** lacuna de interoperabilidade confirmada.

### A083-05 — P10 mistura falha de representação com incompatibilidade dimensional

**Evidência:** P10 admite REJECTED_DIMENSION_MISMATCH ou REJECTED_MALFORMED “conforme a natureza”, sem tabela de decisão.

**Problema:** a expressão não estabelece qual classe usar quando a dimensão declarada e a contagem em P9 já coincidiram, mas a estrutura materializada apresenta vetor interno truncado, referência inválida ou comprimento inconsistente. Algumas dessas condições podem ser erro de representação; outras podem indicar incompatibilidade dimensional. A classificação fica aberta.

**Correção proposta:** restringir REJECTED_DIMENSION_MISMATCH a divergência demonstrada entre dimensão declarada e contagem observada em P9. Em P10, invariantes internos violados sem divergência dimensional demonstrada devem ser classificados por taxonomia estrutural específica, a ser definida no contrato; até lá, não escolher silenciosamente entre MALFORMED e DIMENSION_MISMATCH.

**Classificação:** taxonomia de falhas incompleta.

### A083-06 — O tratamento de chaves duplicadas exige política de escopo explícita

**Evidência:** P1 detecta chaves duplicadas durante parsing, antes de perder essa informação, mas o texto não esclarece se a proibição vale para todo objeto JSON ou somente para o envelope e objetos semanticamente consumidos.

**Problema:** aceitar duplicatas em subárvores ignoradas e rejeitá-las em subárvores consumidas cria comportamento dependente do schema e pode exigir inspeção antes da seleção. Rejeitar globalmente é mais simples, mas precisa ser declarado como regra do formato.

**Correção proposta:** decidir explicitamente se chaves duplicadas são proibidas em qualquer objeto JSON do documento. Se proibidas globalmente, P1 deve detectar a condição durante parsing genérico; se a política for local, especificar os objetos e as consequências para schema desconhecido. A regra escolhida deve ser única e testável.

**Classificação:** regra de parsing incompleta.

## 3. Pontos preservados na revisão

1. A distinção entre estado positivo por claim permanece matematicamente coerente com a convenção primal/dual/Farkas documentada.
2. A reclassificação do antigo D080-01 como exemplo algébrico ilustrativo evita tratá-lo indevidamente como fixture serializado integral.
3. A separação conceitual entre limites, contagem em fluxo e materialização é adequada, mas ainda depende de unidades e regras operacionais fechadas.
4. A regra de primeira evidência observada para erro sintático versus limite é útil, desde que o escopo do parsing e os offsets sejam definidos de modo uniforme.

## 4. Prioridade dos achados

| Prioridade | Achados | Justificativa |
|---|---|---|
| P0 | A083-01, A083-02, A083-04, A083-06 | Afetam arquitetura de parsing, determinismo e comportamento de recursos. |
| P1 | A083-03, A083-05 | Afetam interoperabilidade e classificação de falhas após seleção de schema/materialização. |

## 5. Estado e próxima etapa

**Estado:** revisão documental adversarial concluída; seis achados registrados; nenhum teste computacional executado; nenhuma implementação validada; contrato ainda não pronto para congelamento.

**Próximo passo:** Caderno Técnico Experimental 084 — errata controlada para resolver A083-01 a A083-06. A errata deverá decidir expressamente se P1 valida o JSON completo ou somente a estrutura necessária ao bootstrap, fixar a classificação única de campos bootstrap, definir ou versionar a gramática de identificadores, especificar unidades e pontos de medição dos limites, fechar a taxonomia de P10 e decidir a política global de chaves duplicadas.
