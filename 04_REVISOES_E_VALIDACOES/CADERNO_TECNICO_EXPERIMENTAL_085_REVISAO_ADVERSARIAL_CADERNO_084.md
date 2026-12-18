# Caderno Técnico Experimental 085 — Revisão adversarial do Caderno 084

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria externa, implementação ou validação computacional  
**Documento examinado:** Caderno Técnico Experimental 084  
**Escopo:** errata proposta para contrato LP/Farkas candidato 0.1.0.

## 1. Objetivo e limites

Esta revisão tenta refutar a consistência interna e a implementabilidade documental do Caderno 084. O exame concentra-se em gramática lexical, Unicode, parsing completo, limites de recursos, bootstrap e classificação de falhas.

A revisão é documental. Não foram executados parsers, fixtures, testes automatizados, fuzzing, benchmarks ou implementações independentes. Os achados indicam lacunas ou ambiguidades no texto, não defeitos observados em software.

## 2. Achados adversariais

### A085-01 — Gramática do schema_id não exclui formalmente hífen terminal

**Evidência:** a seção 4 descreve segmentos que não podem terminar em hífen, mas a produção ABNF simplificada permite que o último caractere de segment seja hífen.

**Problema:** a regra em prosa e a gramática formal não são equivalentes. Uma implementação que siga apenas a produção aceita valores como `genialidade.lp-`, enquanto outra que siga a prosa rejeita.

**Correção proposta:** substituir a produção por regra formal que imponha caractere final alfanumérico, por exemplo: segmento começa com letra minúscula, contém zero ou mais letras minúsculas/dígitos/hífens e termina obrigatoriamente em letra minúscula ou dígito. Fixar também se segmentos de um único caractere são válidos.

**Classificação:** inconsistência interna confirmada.

### A085-02 — Gramática de target também permite hífen terminal

**Evidência:** target é descrito como letras minúsculas, dígitos e hífen, com início minúsculo, mas não há regra explícita que proíba hífen final ou hífens consecutivos.

**Problema:** a linguagem aceita não está inteiramente determinada. Isso pode classificar de forma diferente o mesmo valor entre validadores.

**Correção proposta:** fechar a produção formal, incluindo regra de início, final, hífens consecutivos e comprimento máximo. A lista de valores semanticamente suportados continua sendo verificada separadamente.

**Classificação:** lacuna lexical confirmada.

### A085-03 — Escapes Unicode podem produzir surrogate isolado mesmo com entrada UTF-8 válida

**Evidência:** P1 valida UTF-8 estrito e JSON, e a seção 4 avalia strings após decodificação de escapes. A seção 5 mede pontos de código Unicode, mas não especifica como tratar escapes JSON `\uD800` a `\uDFFF` sem par substituto válido.

**Problema:** a sequência de bytes pode ser UTF-8 válida e o JSON pode passar por parsers permissivos, mas o escape pode representar surrogate isolado, que não é valor escalar Unicode. Isso afeta contagem de caracteres, comparação de chaves duplicadas e gramática de identificadores.

**Correção proposta:** exigir que toda string decodificada seja sequência de valores escalares Unicode; rejeitar surrogate isolado e pares inválidos como REJECTED_MALFORMED em P1. Definir explicitamente a combinação válida de pares surrogate em escapes `\uXXXX` e a contagem do caractere suplementar resultante como um valor escalar.

**Classificação:** lacuna de interoperabilidade Unicode confirmada.

### A085-04 — P1 não define se mantém a árvore completa em memória ou faz parsing em streaming

**Evidência:** P1 analisa o JSON completo antes de P3; P0/P1 aplicam limites incrementais; P8/P9 falam em contagens em fluxo; P10 materializa estruturas.

**Problema:** não está especificado se o parser precisa materializar uma árvore JSON genérica completa para validar sintaxe e duplicatas, ou se pode validar em streaming e manter apenas o bootstrap e metadados mínimos. A primeira alternativa aumenta memória e pode conflitar com a proposta de orçamento; a segunda requer uma estratégia de reconhecimento dos campos raiz sem perder semântica ou duplicatas.

**Correção proposta:** definir a arquitetura mínima do parser: leitura sequencial de tokens, stack limitada de containers, detecção de chaves duplicadas por objeto, extração dos campos bootstrap da raiz e descarte/armazenamento controlado de valores genéricos; sem materialização de árvore completa antes de P3. A implementação precisa documentar como mantém contagem global de duplicatas e sintaxe completa.

**Classificação:** arquitetura de parsing insuficientemente determinada.

### A085-05 — Perfil de recursos continua sem um identificador/versionamento concreto

**Evidência:** seção 5 requer perfil versionado, mas não define campo, identificador, localização, valor default ou como o verificador escolhe o perfil. Os valores numéricos e a tabela de eventos também permanecem pendentes.

**Problema:** duas implementações podem aplicar limites diferentes sem que o pacote ou a configuração permita saber qual perfil foi usado. Não é possível reproduzir a decisão INDETERMINATE_RESOURCE_LIMIT.

**Correção proposta:** adicionar ao contrato uma referência explícita e versionada ao perfil de recursos, com identificador imutável, regras de seleção e publicação dos valores. Definir se o perfil é fixado pelo schema, pela configuração local declarada ou por negociação; não permitir escolha silenciosa pelo produtor do pacote.

**Classificação:** requisito de reprodutibilidade ainda aberto.

### A085-06 — Classificação de erro em P1 versus limites de recursos ainda depende de ordem de observação não formalizada para parser em streaming

**Evidência:** o Caderno 084 conserva a regra de primeira condição terminal, mas a proposta de parser e a detecção global de duplicatas dependem de leitura completa.

**Problema:** ao atingir limite de profundidade, tokens ou string antes do fim, pode existir erro sintático posterior ou chave duplicada posterior. O documento corretamente impede leitura além do limite, mas não define um evento observável uniforme para registrar a fronteira, nem distingue bytes consumidos, token incompleto e token completo.

**Correção proposta:** especificar que o resultado é INDETERMINATE_RESOURCE_LIMIT quando o orçamento impede concluir o parsing e nenhuma falha já foi demonstrada; REJECTED_MALFORMED somente quando UTF-8, JSON ou duplicata já tiver sido demonstrado antes do limite. Registrar offset em bytes, estado lexical/parser e contador que atingiu o limite. Não inferir validade do sufixo não lido.

**Classificação:** protocolo de diagnóstico incompleto.

### A085-07 — Comparação de chaves duplicadas precisa especificar equivalência após decodificação

**Evidência:** seção 7 compara nomes de chave após decodificação de escapes e não aplica normalização Unicode.

**Problema:** é necessário fixar se a comparação é por sequência exata de valores escalares Unicode, por bytes UTF-8 canônicos ou por normalização. A ausência de normalização é declarada, mas o caso de pares surrogate e representação suplementar precisa ser harmonizado com A085-03. Também deve ser definido se escapes hexadecimais em maiúsculas/minúsculas produzem a mesma chave após decodificação.

**Correção proposta:** comparar sequências exatas de valores escalares Unicode após decodificação completa dos escapes; não aplicar NFC/NFD/case folding; escapes diferentes que produzam a mesma sequência são duplicatas. Rejeitar qualquer string com surrogate isolado antes da comparação.

**Classificação:** regra parcialmente especificada; depende de A085-03.

## 3. Aspectos preservados

1. A decisão de validar a sintaxe JSON completa em P1 e limitar P3 à seleção semântica do schema remove a contradição principal identificada em A083-01.
2. A classificação determinística de campos bootstrap ausentes, tipos incorretos, vazios e não suportados é conceitualmente adequada.
3. A separação entre REJECTED_DIMENSION_MISMATCH em P9 e REJECTED_MALFORMED para invariantes internos de P10 é mais precisa.
4. A proibição global de chaves duplicadas é uma política clara, desde que a semântica Unicode seja fechada.

## 4. Prioridade

| Prioridade | Achados | Motivo |
|---|---|---|
| P0 | A085-03, A085-04, A085-05, A085-06 | Afetam correção de parsing, memória, reprodutibilidade e resultado determinístico. |
| P1 | A085-01, A085-02, A085-07 | Afetam precisão lexical e equivalência de chaves. |

## 5. Estado e próxima etapa

**Estado:** revisão documental adversarial concluída; sete achados registrados; nenhum teste computacional executado; contrato ainda não pronto para congelamento ou implementação interoperável.

**Próximo passo:** Caderno Técnico Experimental 086 — errata controlada para resolver A085-01 a A085-07, com gramáticas formais fechadas, política Unicode escalar, parser streaming sem árvore completa obrigatória, perfil de recursos identificável e protocolo de parada/diagnóstico reproduzível.
