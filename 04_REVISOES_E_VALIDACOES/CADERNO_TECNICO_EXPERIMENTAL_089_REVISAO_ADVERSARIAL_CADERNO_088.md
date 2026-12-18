# Caderno Técnico Experimental 089 — Revisão adversarial do Caderno 088

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria externa, implementação ou validação computacional  
**Documento examinado:** Caderno Técnico Experimental 088  
**Referência de estados e precedência:** Caderno 072 e erratas posteriores.

## 1. Objetivo e limites

Esta revisão examina coerência interna, dependências e determinismo das decisões propostas no Caderno 088. O trabalho é documental. Não foram executados parsers, testes de gramática, fixtures, testes automatizados, fuzzing, benchmarks ou implementações.

Os achados identificam lacunas da especificação; não são falhas observadas em software.

## 2. Achados adversariais

### A089-01 — E0 exige compatibilidade com schema antes de conhecer o schema do pacote

**Evidência:** a seção 7 do Caderno 088 coloca E0 antes da leitura e validação do pacote, mas exige que E0 confirme compatibilidade do perfil com o schema/verificador pretendido. O schema efetivo é identificado dentro do próprio envelope do pacote, após a leitura e validação sintática inicial.

**Problema:** a pré-condição tenta verificar uma propriedade que ainda não foi observada. Se o schema for conhecido apenas após P1/P2, não é possível concluir compatibilidade schema-perfil antes de iniciar a leitura. Se o sistema usa um schema esperado por configuração externa, essa origem e sua autoridade não estão especificadas.

**Correção proposta:** dividir a verificação em duas partes. E0a, anterior à leitura do pacote, valida apenas a existência, identificação, versão, disponibilidade e consistência local do perfil e do verificador, sem afirmar compatibilidade com schema ainda desconhecido. Após P1/P2 identificar e validar lexicalmente o bootstrap, executar uma barreira de compatibilidade E0b antes de qualquer interpretação semântica específica do schema. Se houver schema esperado externamente, especificar sua origem, autoridade e regra de confronto com o schema declarado no pacote.

**Classificação:** dependência circular/ordem de validação não resolvida.

### A089-02 — E0 exige integridade do perfil por mecanismo que o próprio Caderno 088 declara pendente

**Evidência:** a seção 7 diz que E0 confirma perfil íntegro conforme mecanismo aprovado. A seção 3.2, porém, afirma que o mecanismo de identificação do conteúdo, incluindo algoritmo, domínio, serialização e vetores, ainda precisa ser definido. A seção 3.3 mantém implementação bloqueada até essa definição.

**Problema:** E0 depende de uma garantia cuja base normativa ainda não existe. Assim, a condição de entrada não pode ser avaliada de modo interoperável. Uma comparação manual de arquivo ou ID/versão não equivale a verificação criptográfica de integridade.

**Correção proposta:** até existir mecanismo aprovado, E0a deve limitar-se a verificar disponibilidade e correspondência administrativa do registro e da versão, declarando explicitamente que a integridade criptográfica do perfil não foi verificada. Se a política exigir integridade criptográfica como pré-requisito obrigatório, a execução deve permanecer bloqueada e o relatório deve indicar que a condição ambiental não foi satisfeita, sem atribuir falha ao pacote.

**Classificação:** pré-condição não operacional por dependência de mecanismo pendente.

### A089-03 — NOT_VERIFIED_UNSUPPORTED pode confundir condição ambiental com classificação do pacote

**Evidência:** o Caderno 072 define NOT_VERIFIED_UNSUPPORTED para mecanismo/escopo operacional não suportado quando a entrada não puder ser classificada como malformada. O Caderno 088 propõe usar o mesmo estado quando perfil local estiver ausente, desconhecido, retirado ou incompatível, antes de começar a processar o pacote.

**Problema:** quando o pacote nem foi lido, o estado pode ser interpretado como conclusão sobre o próprio pacote. Também não está definido como distinguir relatório de execução bloqueada, veredito sobre pacote, e resultado matemático. O Caderno 072 já exige que estados não sejam apresentados como sucesso.

**Correção proposta:** manter o estado existente apenas se a taxonomia permitir explicitamente resultado de execução não realizada, mas separar campos do relatório: `execution_status`/motivo ambiental e `package_verdict` não avaliado. Não criar novo estado matemático nem atribuir REJECTED_* ao pacote. Se não for possível ampliar o envelope sem alterar a versão, registrar o bloqueio ambiental fora do veredito do pacote e harmonizar formalmente a taxonomia antes de congelar.

**Classificação:** ambiguidade semântica do resultado e separação insuficiente entre ambiente e pacote.

### A089-04 — Estado retirado do perfil carece de política de seleção histórica e reprodutibilidade

**Evidência:** a seção 3.1 do Caderno 088 diz que a retirada impede novas seleções quando aplicável, mas preserva relatórios históricos. A seção 7 trata perfil retirado como falha E0, sem distinguir uso novo de reprodução de uma execução histórica.

**Problema:** uma reprodução independente de um relatório antigo pode precisar carregar exatamente o perfil retirado que foi usado originalmente. Bloquear qualquer uso do perfil retirado impediria reprodução; permitir uso irrestrito pode autorizar novas execuções com perfil obsoleto.

**Correção proposta:** distinguir `new_execution` de `historical_replay`. Perfil retirado não pode ser selecionado para nova execução após a data/condição de retirada, mas pode ser carregado em modo de reprodução histórica, explicitamente não autorizador de nova decisão operacional, desde que o conteúdo histórico esteja preservado e sua identidade possa ser conferida. Se essa identidade ainda não puder ser conferida, a reprodução deve ser marcada como não verificada, não como reprodução fiel confirmada.

**Classificação:** política incompleta de ciclo de vida do perfil.

### A089-05 — Orçamento de operações de comparação não define unidade determinística

**Evidência:** a seção 4 exige orçamento de operações de comparação, inserção e resolução de colisões, mas permite hash, árvore ou outra estrutura. O número de operações internas depende da estrutura, implementação, estratégia de balanceamento, distribuição de chaves e até da arquitetura.

**Problema:** um limite contado como operações internas pode produzir resultados diferentes para o mesmo documento em implementações conformes, comprometendo interoperabilidade. O perfil não define se mede passos abstratos da especificação, operações de alto nível, tempo ou instruções reais.

**Correção proposta:** separar limites normativos determinísticos (número de membros, tamanho agregado das chaves, profundidade, bytes e comparações lógicas definidas pelo protocolo) de limites locais de proteção (tempo, memória física e instruções internas). Limites locais podem interromper execução com INDETERMINATE_RESOURCE_LIMIT, mas não devem ser apresentados como orçamento interoperável idêntico entre máquinas. Definir unidade e ponto de contabilização antes de estabelecer valores.

**Classificação:** unidade de recurso não portável/indeterminada.

### A089-06 — A regra de primeira evidência ainda não define a ordem entre eventos simultaneamente detectáveis

**Evidência:** a seção 5 define classificação conforme primeira condição terminal e eventos lógicos, mas não define ordem canônica quando o mesmo byte/evento lógico permite detectar mais de uma condição, por exemplo, uma chave que excede limite de comprimento e também é duplicata após decodificação, ou um token cuja conclusão excede contagem e revela simultaneamente erro sintático.

**Problema:** dois parsers podem priorizar verificações locais diferentes e produzir estados distintos sem violar literalmente a regra de primeira evidência. A expressão “antes de qualquer limite impeditivo” não resolve eventos com o mesmo ponto de detecção.

**Correção proposta:** criar uma tabela normativa de ordem intrínseca de verificações para cada evento lógico e fronteira: validação de byte/UTF-8, estado lexical/JSON, decodificação Unicode, igualdade de chave, contadores de recurso e transição de fase. Definir quais verificações podem ser concluídas sem consumir recurso adicional e qual precedência se aplica quando duas falhas se tornam demonstráveis no mesmo evento. Não improvisar uma ordem parcial por implementação.

**Classificação:** precedência intraevento ainda indeterminada.

## 3. Aspectos preservados

1. A correção de x.0a para x.a0 é consistente com a regra de que cada segmento de schema_id começa com letra minúscula ASCII.
2. A retirada da regex auxiliar da referência normativa reduz o risco de duas fontes de verdade divergentes.
3. A exigência de resolver colisões de hash por comparação exata das sequências escalares Unicode preserva a regra de igualdade de chaves.
4. A convenção de offsets zero-based em bytes da entrada original é útil, desde que EOF e eventos lógicos sejam fechados nos casos fronteiriços.
5. A matriz matemática do Caderno 072 não é alterada pelo Caderno 088. Permanecem as verificações: primal Az=b e z≥0; dual Aᵀy≤c nos claims que exigem viabilidade dual; bound L≤U; optimalidade L=U; Farkas Aᵀy≥0 e bᵀy<0.
6. Nenhuma conclusão matemática positiva ou negativa deve ser emitida quando a execução não alcança a fase matemática.

## 4. Prioridade

| Prioridade | Achados | Motivo |
|---|---|---|
| P0 | A089-01, A089-02, A089-03, A089-06 | Bloqueiam a ordem de execução, a verificabilidade do perfil, a semântica do resultado e a classificação determinística. |
| P1 | A089-04, A089-05 | Afetam reprodução histórica e portabilidade dos limites de recursos. |

## 5. Estado e próxima etapa

**Estado:** revisão documental adversarial concluída; seis achados registrados; nenhum teste computacional executado. O Caderno 088 requer errata controlada antes de congelamento ou implementação interoperável.

**Próxima etapa:** Caderno Técnico Experimental 090 — errata controlada para resolver A089-01 a A089-06, preservando o histórico e sem alterar as Fórmulas 001–122.