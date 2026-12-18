# Caderno Técnico Experimental 097 — Revisão adversarial do Caderno 096

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão adversarial documental; não é implementação, auditoria independente ou validação computacional  
**Base:** Cadernos 072, 084, 090–096

## 1. Objetivo e método

Esta revisão procura inconsistências introduzidas pelas próprias soluções do Caderno 096. Foram confrontadas suas decisões com o catálogo de estados e a precedência do Caderno 072, com a política de duplicatas do Caderno 084 e com a arquitetura E0a/P0–P3/E0b/P4–P12.

A análise é documental e baseada em casos-limite. Não foram executados parser, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial ou auditoria independente. Os resultados abaixo são achados de especificação, não defeitos observados em software.

Cadernos 001–096 e Fórmulas 001–122 permanecem preservados. Nenhuma condição matemática LP/Farkas é alterada.

## 2. Achados adversariais

### A097-01 — A regra B/EOF continua dependendo de uma noção de framing confiável ainda sem contrato

O Caderno 096 melhora a distinção entre comprimento de mensagem, bytes recebidos e bytes aceitos. Porém, usa “comprimento confiável e vinculado ao enquadramento” sem definir a estrutura de framing, sua origem, integridade, autenticação, limites ou relação com o pacote.

**Casos-limite:** o próprio pacote declara comprimento N, mas o fluxo real contém N+1 bytes; um proxy declara N, mas o transporte entrega menos; o comprimento muda entre a camada que valida e a que entrega; framing informa N>B, mas a mensagem termina antes de N; múltiplos frames somam mais que B.

**Risco:** implementações podem confiar em fontes diferentes e produzir classificações divergentes.

**Correção requerida:** separar comprimento declarado pelo conteúdo, comprimento do frame externo e quantidade efetivamente recebida. Especificar fonte, unidade, integridade, concatenação e divergência. Até a escolha do transporte/framing, nenhuma declaração deve ser chamada confiável por simples nomenclatura. Manter como bloqueador; A095-01 não está fechado.

**Prioridade:** P0.

### A097-02 — EOF após exatamente B octetos é ambíguo em streams e transporte assíncrono

E096-01 permite avaliar a mensagem se EOF for observado após B octetos, mas não distingue fim de mensagem, fim de frame e fim de conexão.

**Casos-limite:** fechamento normal de uma mensagem em protocolo com várias mensagens no mesmo stream; EOF do frame atual, mas não do stream; timeout após B bytes; cancelamento local; EOF do transporte enquanto framing declara mais dados.

**Risco:** uma implementação conclui o parsing e outra classifica indeterminação.

**Correção requerida:** separar END_OF_MESSAGE, END_OF_FRAME e END_OF_STREAM, além de timeout e cancelamento. Timeout/cancelamento não são EOF. Definir a autoridade que emite cada evento e sua precedência frente ao comprimento declarado. Sem término da unidade enquadrada demonstrado, não declarar mensagem completa.

**Prioridade:** P0.

### A097-03 — O bootstrap mínimo circular apontado no Caderno 095 continua sem solução

E096-05 diz que o perfil bootstrap governa E0a/P0–P3, mas não define a camada fixa que lê e valida esse próprio perfil.

**Casos-limite:** bootstrap ausente, versão desconhecida, codificação ambígua, pacote tentando selecionar outro bootstrap, configuração local com ID sem conteúdo verificável, limites excedidos antes da validação da própria identidade.

**Risco:** defaults ocultos e divergência antes mesmo de P0/P1.

**Correção requerida:** definir núcleo bootstrap mínimo incorporado e versionado com o verificador, com gramática e limites fixos para aquela versão. O pacote não pode escolhê-lo. Se o núcleo não puder ser identificado, a execução não inicia; registrar estado administrativo externo, sem criar veredito matemático. E0a não está fechado até existir documento normativo do núcleo.

**Prioridade:** P0.

### A097-04 — A identidade do snapshot não cobre necessariamente o runtime realmente executado

E096-03/04 exigem materialização e verificação no carregamento, mas não fecham a cadeia entre arquivo identificado, biblioteca dinâmica, código carregado, configuração tardia e processo efetivo.

**Casos-limite:** executável identificado por hash, mas biblioteca dinâmica vem de caminho externo; plugin carregado após o snapshot; variável de ambiente consultada tardiamente; módulo carregado antes do snapshot; artefato materializado correto, mas processo executa build diferente já residente.

**Risco:** o relatório vincula arquivos declarados, não necessariamente o código e os valores efetivamente usados.

**Correção requerida:** definir inventário de dependências em runtime e política de módulos dinâmicos, ou restringir a arquitetura a conjunto fechado e previamente materializado. Registrar artefatos declarados, materializados e efetivamente carregados. Sem prova do runtime completo, limitar a alegação à identidade dos arquivos materializados.

**Prioridade:** P0.

### A097-05 — A política de duplicatas por objeto altera decisão anterior sem resolver a intenção normativa

O Caderno 084 dizia que chaves duplicadas eram proibidas em qualquer objeto JSON do documento inteiro. E096-07 interpreta “global” como varredura de todos os objetos, mas permite repetir a mesma chave em objetos diferentes.

A semântica JSON usual trata nomes repetidos dentro do mesmo objeto. Porém, o contrato 0.1.0 pode deliberadamente escolher uma restrição mais forte. É necessário distinguir semântica JSON de política adicional do projeto.

**Casos-limite:** duplicata dentro do mesmo objeto; mesma chave em objetos irmãos; mesmo nome em níveis diferentes; repetição em objetos de elementos de array; duplicata em subárvore de schema desconhecido.

**Risco:** E096 pode enfraquecer silenciosamente uma restrição deliberada, ou implementações podem adotar políticas diferentes.

**Correção requerida:** manter duas opções explícitas para decisão:
- **Opção A:** duplicatas proibidas apenas dentro de cada objeto, alinhada à semântica usual dos nomes de membros JSON.
- **Opção B:** unicidade de nomes em todo o documento, restrição adicional do perfil GENIALIDADE, com memória global e escopo definido.

Comparar custos, benefícios e compatibilidade. Não decidir apenas pela palavra “global”. Até decisão explícita do autor, manter a política como bloqueador; A095-07 não está plenamente resolvido.

**Prioridade:** P0.

### A097-06 — O orçamento agregado de retenção não define como objetos aninhados coexistem em memória

E096-07 manda manter a tabela de chaves de cada objeto até seu fechamento e contabilizar retenção agregada. Em objetos profundamente aninhados, muitas tabelas permanecem simultaneamente ativas. Não está claro se o orçamento agrega quantidade de chaves, bytes de origem, bytes decodificados, overhead ou custo de comparação.

**Risco:** parsers distintos ultrapassam o orçamento em momentos diferentes.

**Correção requerida:** definir unidade abstrata de orçamento e o que ela inclui. Limites normativos de quantidade/bytes de conteúdo devem ser separados de limites locais de memória. Atingir limite normativo que impeça garantir duplicatas resulta INDETERMINATE_RESOURCE_LIMIT. Métricas locais não podem mudar classificação normativa sem perfil/versionamento explícito.

**Prioridade:** P0.

### A097-07 — A regra de surrogate pair depende de uma gramática JSON ainda não fixada

E096-06 escolhe rejeitar surrogate isolado e par inválido, mas também diz que o perfil fixará a gramática JSON futuramente.

**Casos-limite:** high surrogate isolado; high seguido de caractere não-low; low surrogate isolado; par válido não-BMP; caractere literal UTF-8 equivalente; barra invertida escapada antes de u.

**Risco:** uma implementação pode preservar unidades substitutas conforme gramática permissiva; outra aplica validação Unicode escalar estrita.

**Correção requerida:** marcar rejeição de surrogate isolado como decisão proposta de perfil estrito, não como regra universal do JSON. Fixar formalmente gramática e camada que converte escapes em escalares. Especificar barras invertidas e escapes literais para impedir decodificação dupla. Incluir bytes exatos nos fixtures.

**Prioridade:** P1.

### A097-08 — A precedência para UTF-8, JSON e limite no mesmo prefixo continua incompleta

A tabela de E096 não define eventos atômicos e ordem temporal suficiente quando um byte inválido coincide com o último byte aceito; token ultrapassa limite e a sintaxe fica inválida; EOF fecha UTF-8 e JSON incompletos; duplicata só é demonstrada quando a chave termina no limite; ou o framing declara comprimento maior que B, mas o prefixo aceito já contém erro sintático.

**Risco:** implementações podem priorizar erro sintático, limite, framing ou duplicata de forma diferente.

**Correção requerida:** definir eventos do parser, offsets de início/fim e precedência. Distinguir erro demonstrado no prefixo aceito de erro que exigiria bytes além do limite. Especificar se comprimento externo maior que B prevalece sobre erro sintático já observado no prefixo. A tabela atual não é máquina de estados completa.

**Prioridade:** P0.

### A097-09 — A escala de maturidade mistura estado de artefato, suíte e governança

E096-10 apresenta uma escala única com estados que não são necessariamente lineares. Um fixture pode ser executado antes de revisão documental; uma implementação pode ser testada sem revisão independente; congelamento depende de governança.

**Risco:** um rótulo único pode ocultar dimensões distintas de evidência.

**Correção requerida:** substituir escala linear por vetor de maturidade com dimensões independentes: maturidade documental; status dos fixtures; status da implementação; comparação diferencial/independente; governança/aprovação/congelamento. Cada dimensão deve ter estados e evidências próprios. FROZEN não é etapa automática após testes.

**Prioridade:** P1.

### A097-10 — A linguagem “responde aos dez achados” pode superestimar o fechamento

E096 responde documentalmente aos achados, mas framing, valores de recursos, confiança, schema e política de duplicatas permanecem pendentes.

**Correção requerida:** classificar cada achado como corrigido documentalmente, parcialmente especificado, decisão pendente, bloqueador arquitetural ou aguardando teste. A095-01, A095-05, A095-08 e A095-09 não podem ser marcados como resolvidos; A095-07 depende da decisão global/per-objeto.

**Prioridade:** P1.

## 3. Matriz consolidada

| Achado | Prioridade | Estado da solução 096 |
|---|---|---|
| A097-01 | P0 | Framing não definido |
| A097-02 | P0 | Fim de mensagem/EOF ambíguo |
| A097-03 | P0 | Bootstrap mínimo circular |
| A097-04 | P0 | Identidade do runtime incompleta |
| A097-05 | P0 | Política global/per-objeto não decidida |
| A097-06 | P0 | Orçamento agregado não operacional |
| A097-07 | P1 | Surrogate depende da gramática futura |
| A097-08 | P0 | Precedência simultânea incompleta |
| A097-09 | P1 | Maturidade não linear |
| A097-10 | P1 | Linguagem de resolução superestima fechamento |

## 4. Reconciliação com catálogo e fases

- Não criar estados novos; resultados de pacote continuam limitados ao Caderno 072.
- Framing ausente, snapshot incompleto e confiança não estabelecida são condições administrativas/ambientais, não vereditos matemáticos.
- INDETERMINATE_RESOURCE_LIMIT só se aplica quando um limite de recurso impede concluir validação conforme o contrato; não é rótulo genérico para qualquer falha de configuração.
- REJECTED_MALFORMED exige evidência de bytes/estrutura inválidos dentro do orçamento.
- REJECTED_UNSUPPORTED_SCOPE exige que fases genéricas aplicáveis tenham sido concluídas e que o schema/versão tenha sido identificado como válido, porém não suportado.
- E0a/P0/P1 continuam sem especificação completa; nenhuma conclusão matemática LP/Farkas foi alterada.

## 5. Fixtures propostos — não executados

1. Comprimento declarado pelo pacote versus comprimento do frame externo versus bytes efetivamente entregues.
2. END_OF_MESSAGE versus END_OF_STREAM versus timeout/cancelamento.
3. Múltiplas mensagens no mesmo stream, cada uma com seu limite B.
4. Bootstrap ausente, corrompido, versão desconhecida e tentativa de seleção pelo pacote.
5. Biblioteca dinâmica/plugin carregado após snapshot.
6. Duplicatas no mesmo objeto e nomes repetidos em objetos irmãos, aninhados e em arrays.
7. Orçamento de retenção com objetos profundamente aninhados.
8. Escapes surrogate e sequência de barras invertidas com bytes exatos.
9. Erro sintático no prefixo aceito combinado com framing que declara comprimento total maior que B.
10. Mesma evidência documental com dimensões de maturidade diferentes.

Todos os fixtures permanecem propostos e não executados.

## 6. Estado real e conclusão

**Realizado:** confronto documental do Caderno 096 com 072, 084 e 090–095; dez achados adversariais (sete P0 e três P1); casos-limite para framing, fim de mensagem, bootstrap, runtime, duplicatas, Unicode, precedência e maturidade.

**Não realizado:** implementação, execução de fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, auditoria independente, decisão de governança ou congelamento.

**Conclusão:** o Caderno 096 melhora a clareza, mas não fecha o contrato. Framing e fim de mensagem precisam de contrato concreto; bootstrap mínimo continua indefinido; a política global/per-objeto de duplicatas exige decisão explícita; e o orçamento do parser precisa de unidades abstratas e valores. O Caderno 096 permanece proposta documental, não validada nem interoperável. Os dez achados requerem errata controlada.

Fórmulas 001–122, Cadernos 001–096 e condições matemáticas LP/Farkas preservados.

**Próxima etapa:** Caderno Técnico Experimental 098 — errata controlada para os achados A097-01 a A097-10.
