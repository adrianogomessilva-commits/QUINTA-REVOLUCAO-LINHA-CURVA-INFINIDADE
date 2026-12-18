# Caderno Técnico Experimental 100 — Errata controlada para os achados do Caderno 099

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de resposta documental parcial e controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 084, 090–099

## 1. Objetivo, método e limites

Este caderno propõe respostas aos dez achados A099-01 a A099-10. “Resposta” não significa encerramento integral. Cada item indica o que pode ser especificado agora, o que permanece dependente de arquitetura ou decisão do autor e qual evidência seria necessária para encerrá-lo.

A revisão é documental. Não foram implementados adaptador, parser, bootstrap, gerenciador de recursos ou mecanismo de confiança. Não foram executados fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, validação computacional ou auditoria independente.

Nenhum estado novo de pacote é acrescentado ao catálogo do Caderno 072. Estados de execução, eventos de transporte e resultados matemáticos permanecem categorias distintas. Fórmulas 001–122 e Cadernos 001–099 são preservados; nenhuma condição matemática LP/Farkas é alterada.

## 2. E100-01 — END_OF_MESSAGE é evidência declarada, não prova autônoma (responde A099-01)

### 2.1 Contrato de confiança em camadas

Distinguir:
1. **Evento observado:** o adaptador emitiu END_OF_MESSAGE.
2. **Evento estruturalmente consistente:** o evento respeita a sequência e a delimitação declaradas pelo adaptador.
3. **Enquadramento validado:** a implementação verificou as regras do protocolo de framing selecionado.
4. **Origem autenticada:** existe mecanismo externo apropriado que vincula a unidade ao emissor ou canal esperado.

Essas propriedades não são equivalentes. END_OF_MESSAGE, isoladamente, comprova apenas que o adaptador emitiu esse evento. Não prova integridade, autenticidade, origem ou completude independente.

### 2.2 Pré-condições propostas

Um adaptador só pode marcar uma unidade como estruturalmente encerrada se:
- a unidade tiver identificador local único durante a sessão;
- a regra de delimitação estiver identificada por protocolo e versão;
- todos os octetos atribuídos à unidade estiverem ordenados e contabilizados;
- não houver lacuna, sobreposição, duplicação ou octetos posteriores atribuídos à mesma unidade;
- o critério de término do protocolo tiver sido satisfeito;
- o comprimento, quando existir, for comparado com a quantidade efetivamente entregue;
- erros, truncamentos e timeouts forem preservados como eventos distintos.

Se o protocolo usa comprimento, o adaptador compara comprimento esperado com bytes recebidos. Se usa delimitador, valida o delimitador conforme o protocolo e trata escape/fragmentação. Se usa fechamento do canal, isso só pode terminar a mensagem quando o protocolo declarar expressamente essa semântica. Não presumir estratégia universal.

### 2.3 Rótulos administrativos de evidência, fora do catálogo de pacote

- TERMINATION_EVENT_OBSERVED
- FRAMING_CONSISTENT
- FRAMING_VALIDATED
- ORIGIN_AUTHENTICATED
- FRAMING_UNVERIFIED
- FRAMING_FAILED

São rótulos de evidência do transporte, não resultados do pacote nem estados matemáticos. A implementação deve registrar quais níveis foram alcançados e a evidência associada.

**Permanece pendente:** protocolo, versão, framing concreto, raiz de confiança e mecanismo de autenticação. A099-01 fica parcialmente respondido documentalmente, não encerrado.

## 3. E100-02 — Precedência entre erro demonstrado no prefixo e unidade maior que B (responde A099-02)

### 3.1 Separar quatro perguntas

A implementação deve produzir quatro avaliações logicamente distintas:
- **P — Prefixo:** o prefixo efetivamente aceito já demonstra violação lexical/sintática?
- **C — Completude:** existe evidência válida de que a unidade inteira foi recebida?
- **L — Limite:** o comprimento da unidade excede o orçamento B?
- **V — Veredito do pacote:** qual resultado o contrato normativo autoriza emitir?

P, C e L são fatos/evidências intermediários. Nenhum deve ser confundido automaticamente com V.

### 3.2 Regra conservadora proposta

1. Se o prefixo aceito demonstra erro sintático inequívoco, registrar PREFIX_ERROR_PROVEN como diagnóstico de parsing.
2. Se o enquadramento validado informa comprimento total maior que B, registrar UNIT_EXCEEDS_BUDGET.
3. Se a unidade não foi integralmente recebida ou validada, registrar UNIT_COMPLETENESS_UNPROVEN.
4. Não emitir resultado final de pacote até que a tabela normativa do Caderno 072/erratas determine a precedência entre esses fatos.
5. Não chamar a unidade de integralmente malformada apenas com base no prefixo se o contrato exigir validação integral; também não ocultar evidência lexical já demonstrada.
6. Não converter exceder B em erro sintático. Não converter erro sintático em falha de recurso.

### 3.3 Matriz intermediária de evidências

| Prefixo inválido demonstrado | Unidade completa validada | Comprimento maior que B | Conclusão permitida nesta errata |
|---|---|---|---|
| Não | Sim | Não | Prosseguir pelas fases normativas |
| Sim | Sim | Não | Erro de conteúdo pode seguir a regra de rejeição do contrato |
| Sim | Não | Sim | Registrar ambos os fatos; veredito final bloqueado pela precedência normativa |
| Não | Não | Sim | Registrar excedente e incompletude; não declarar conteúdo válido |
| Não | Não | Não | Incompletude/terminação pendente; não declarar validação integral |
| Sim | Não | Não | Registrar erro do prefixo; aplicação ao pacote depende da regra de completude |

Esta matriz não substitui a tabela normativa de estados. Para fechar o achado, deve ser incorporada ao catálogo e à precedência do Caderno 072 por errata controlada e depois testada com fixtures byte a byte.

**Status:** parcialmente especificado; veredito final bloqueado até harmonização formal com o Caderno 072.

## 4. E100-03 — Sequência total de eventos por unidade e invariância à fragmentação (responde A099-03)

### 4.1 Modelo lógico

Para cada unidade, o adaptador deverá fornecer uma sequência ordenada de eventos. A sequência lógica de octetos é a concatenação, na ordem protocolar, dos blocos de dados pertencentes à unidade. A divisão física em chunks não pode alterar o conteúdo lógico.

Regras propostas:
- cada unidade tem exatamente um início e, no máximo, um evento terminal;
- chunks de dados são ordenados e não se sobrepõem;
- depois de um evento terminal, nenhum dado adicional pode pertencer à mesma unidade;
- evento terminal duplicado é erro de protocolo do adaptador;
- chunk vazio não altera conteúdo nem offsets;
- callbacks simultâneos precisam ser serializados numa ordem definida pelo adaptador;
- offsets são relativos ao primeiro octeto da unidade e contam octetos, não caracteres;
- evento terminal só pode aparecer depois de todos os dados da unidade terem sido entregues;
- mensagens diferentes não compartilham offsets nem estado de parser.

### 4.2 Invariância

Dada a mesma sequência lógica de octetos, a mesma versão de framing, o mesmo perfil normativo e a mesma configuração efetiva, diferentes segmentações em chunks devem produzir os mesmos offsets lógicos, resultados de decodificação, primeira evidência de erro e resultado normativo quando a unidade estiver completa. Diferenças ambientais devem ser registradas separadamente.

A propriedade é obrigação de teste futuro, não resultado já demonstrado.

### 4.3 Concorrência

A especificação de implementação deverá declarar se o adaptador é single-threaded ou concorrente. Em modo concorrente, deve existir ponto de serialização por unidade. Não usar relógio de parede ou ordem de chegada de threads como substituto da ordem protocolar.

**Status:** regras lógicas propostas; mecanismo de serialização e teste de invariância pendentes.

## 5. E100-04 — Identidade, integridade e autenticidade do bootstrap (responde A099-04)

Separar quatro afirmações:
1. **Identificador de versão:** nome/versionamento declarado do bootstrap.
2. **Digest do artefato:** identifica conteúdo de bytes sob algoritmo explicitamente declarado; não autentica sozinho.
3. **Assinatura/autenticidade:** vincula o artefato a uma autoridade por chave e política de confiança verificadas.
4. **Proteção contra rollback:** impede ou detecta execução de versão retirada/incompatível segundo política externa.

Não inventar algoritmo de hash, algoritmo de assinatura, chave, autoridade certificadora ou raiz de confiança. Essas escolhas exigem análise de ameaças, suporte de plataforma e governança.

### 5.1 Perfil mínimo de alegações

- Sem verificação de digest: declarar somente versão/identificador informado, não integridade.
- Com digest recalculado e comparado a referência não autenticada: declarar correspondência de conteúdo com essa referência, não autenticidade do emissor.
- Com assinatura validada por chave confiável e política definida: pode-se declarar autenticidade segundo aquela raiz e política.
- Sem proteção contra rollback: não declarar resistência a downgrade.
- Se a cadeia de confiança estiver ausente, inválida ou revogada: não declarar bootstrap autenticado.

A raiz de confiança deve estar fora do pacote analisado e fora do mecanismo que o próprio pacote pode escolher. A atualização precisa definir versionamento, revogação, rollback e recuperação.

**Status:** taxonomia documental esclarecida; tecnologias, raiz de confiança, governança e implementação são bloqueadores arquiteturais.

## 6. E100-05 — Igualdade integral de nomes e colisões de hash; política A/B ainda aberta (responde A099-05)

### 6.1 Regra comum às duas políticas

A identidade de uma chave deve ser a sequência completa de valores escalares Unicode após:
1. decodificação UTF-8 estrita dos octetos literais;
2. análise lexical dos escapes JSON exatamente uma vez;
3. validação de pares surrogate conforme perfil estrito aprovado;
4. produção da sequência escalar final.

Não comparar somente bytes de origem, prefixos, hash, forma visual ou string parcialmente decodificada. Não aplicar normalização Unicode ou case folding, salvo decisão expressa e versionada do perfil.

### 6.2 Uso de hash

Hash pode ser índice auxiliar para acelerar a busca. Colisão de hash não significa igualdade. Ao encontrar hash coincidente, comparar a sequência integral de escalares. Se a comparação integral não puder ser realizada por limite de recurso, interromper conforme política de recursos; nunca assumir igualdade nem diferença.

### 6.3 Alternativas preservadas

- **Política A:** nomes únicos dentro de cada objeto; repetição em objetos distintos permitida.
- **Política B:** nomes únicos em todo o documento; repetição em qualquer objeto rejeitada.

A escolha continua pertencendo ao autor. O histórico contém tensão documental entre a regra global registrada no Caderno 084 e a regra por objeto proposta no Caderno 096. Antes do congelamento, a governança deve decidir explicitamente se a regra global do 084 é requisito histórico vinculante ou se está sendo proposta uma mudança normativa. Não apagar essa divergência.

### 6.4 Consequências

A exige estruturas de detecção por objeto aberto; B exige histórico documental global e maior orçamento potencial. A escolha muda custo, compatibilidade e conjunto de entradas aceitas. Não existe base para escolher sem decisão do autor e avaliação do objetivo do contrato.

**Status:** igualdade de nomes parcialmente especificada; política A/B bloqueada por decisão do autor e reconciliação histórica.

## 7. E100-06 — Contadores normativos e pontos de atualização (responde A099-06)

Definir unidades antes de definir números. Proposta:

| Contador | Unidade | Momento de atualização | Escopo |
|---|---|---|---|
| accepted_octets | octetos | ao aceitar cada octeto para a unidade | por mensagem |
| source_name_octets | octetos da representação original | ao consumir octetos que compõem o nome, incluindo escapes e delimitadores conforme regra futura | por nome e agregado |
| decoded_name_scalars | valores escalares Unicode | após decodificação completa de cada escalar | por nome |
| object_members | membros reconhecidos | quando o par nome/valor é estruturalmente reconhecido conforme gramática | por objeto |
| document_members | membros | no mesmo ponto de reconhecimento | por documento |
| nesting_depth | níveis estruturais | incremento ao abrir objeto/array; decremento ao fechar validamente | por unidade |
| retained_name_entries | entradas de nomes mantidas | incremento ao inserir nome na estrutura de detecção; decremento quando seu escopo termina, se aplicável | por objeto ou documento, conforme A/B |

Regras:
- contadores não podem depender do tamanho do buffer;
- octetos de origem e escalares decodificados são unidades distintas;
- escapes são contados como octetos consumidos na origem e como escalar(es) após decodificação;
- par surrogate válido representa um escalar decodificado, mas seus caracteres de escape contam integralmente na origem;
- nome incompleto no fim da unidade não é nome concluído;
- contagem de membros não pode ser incrementada duas vezes em retry;
- decremento só ocorre quando a estrutura correspondente foi fechada e liberada conforme política de retenção.

Os limites numéricos, limites agregados e inclusão de delimitadores precisam de decisão normativa. Esta tabela fixa pontos conceituais, mas requer exemplos byte a byte e testes antes de congelar.

**Status:** unidades e pontos propostos; valores e semântica final de delimitadores pendentes.

## 8. E100-07 — Limites locais e estado administrativo de execução (responde A099-07)

Separar:
- **Resultado do pacote:** catálogo normativo do Caderno 072.
- **Resultado matemático:** conclusão sobre claim/certificate após validação apropriada.
- **Estado de execução:** se a execução começou, terminou ou foi interrompida.
- **Diagnóstico ambiental:** recurso local, transporte, configuração ou plataforma.

Interrupção por memória, CPU, quota, cancelamento ou timeout não deve ser convertida automaticamente em REJECTED_MALFORMED, INDETERMINATE_RESOURCE_LIMIT ou inviabilidade LP/Farkas. O mapeamento para INDETERMINATE_RESOURCE_LIMIT só é permitido quando o limite é o limite normativo definido pelo contrato, não qualquer limitação ambiental arbitrária.

Registro administrativo mínimo proposto:
- motivo de interrupção;
- fase atingida;
- bytes aceitos;
- contadores observados;
- perfil normativo e perfil local;
- versão do verificador;
- se a unidade estava completa;
- se houve resultado matemático antes da interrupção;
- possibilidade ou não de repetição.

O registro não cria estado novo de pacote. Não declarar repetibilidade determinística se ambiente, estado externo ou dependências não forem controlados. Não retomar parsing no meio de uma unidade sem snapshot completo e autenticado do estado; por padrão, reiniciar a unidade desde o início.

**Status:** distinção conceitual esclarecida; schema administrativo e regras de retry pendentes.

## 9. E100-08 — Gramática versionada e máquina lexical incremental (responde A099-08)

A implementação futura deverá manter estado lexical explícito entre chunks. O estado inclui, no mínimo, se está dentro/fora de string, progresso de escapes, sequência Unicode escapada, estado de UTF-8 multibyte e eventual primeiro surrogate aguardando par válido.

Regras propostas:
- fragmentar chunks não reinicia estado lexical;
- UTF-8 multibyte dividido entre chunks é acumulado até completar ou falhar;
- escape iniciado em um chunk continua no próximo;
- par surrogate escapado pode atravessar fronteira de chunk;
- fim de unidade com sequência incompleta é avaliado como incompletude/erro lexical segundo gramática normativa;
- limite B no meio de sequência não autoriza ler além de B;
- o mesmo fluxo de bytes deve gerar o mesmo resultado independentemente do particionamento.

A gramática JSON e o perfil estrito Unicode precisam de versão/referência formal aprovada. Esta errata não inventa versão normativa nem afirma que a política estrita é universal. Fixtures devem conter bytes exatos, offsets esperados e estado lexical esperado em cada fronteira.

**Status:** máquina conceitual proposta; gramática versionada e implementação pendentes.

## 10. E100-09 — Evidência mínima, transições e regressão da maturidade (responde A099-09)

O vetor de maturidade do Caderno 098 permanece multidimensional. Acrescentar contrato de evidência:

| Dimensão | Evidência mínima para avançar | Regressão possível |
|---|---|---|
| Documento | arquivo versionado, escopo, autor, data e revisão registrada | Sim, se errata invalidar afirmação anterior |
| Fixtures | casos especificados com entradas e resultados esperados | Sim, se fixture for inválido ou insuficiente |
| Implementação | artefato identificável e escopo de funcionalidades | Sim, se build/escopo mudar |
| Testes | logs, versão, ambiente, comando, resultado e cobertura declarada | Sim, se reprodução falhar |
| Comparação | implementações independentes, entradas idênticas e divergências registradas | Sim, se dependência ou versão mudar |
| Revisão | revisor, escopo, método, achados e resposta | Sim, se revisão for retirada ou invalidada |
| Governança | autoridade, decisão, versão aprovada e histórico | Sim, por revogação/supersessão |

Não inferir maturidade técnica de qualidade documental. Não inferir independência de revisão interna. Não apagar versões substituídas: marcar SUPERSEDED e preservar vínculo com sucessora e motivo. FROZEN só pode ser atribuído mediante autoridade e procedimento formal definidos; até lá, usar estado documental sustentado.

**Status:** proposta de critérios; governança e schema de evidência pendentes.

## 11. E100-10 — Linguagem e classificação de resposta parcial (responde A099-10)

O Caderno 100 é uma **proposta de resposta documental parcial**, não uma resolução integral dos achados 099.

| Achado 099 | Resposta neste caderno | Estado |
|---|---|---|
| A099-01 | Níveis de evidência e pré-condições do adaptador | Parcialmente especificado; framing concreto pendente |
| A099-02 | Separação P/C/L/V e matriz intermediária | Bloqueador até errata formal do catálogo 072 |
| A099-03 | Sequência lógica e invariância à fragmentação | Parcialmente especificado; mecanismo/testes pendentes |
| A099-04 | Separação versão/digest/assinatura/rollback | Bloqueador arquitetural e de confiança |
| A099-05 | Igualdade integral de escalares e colisões de hash | Parcial; escolha A/B e reconciliação histórica pendentes |
| A099-06 | Unidades e pontos conceituais de contagem | Parcial; delimitadores/valores pendentes |
| A099-07 | Separação pacote/matemática/execução/ambiente | Parcial; schema e retry pendentes |
| A099-08 | Estado lexical incremental proposto | Parcial; gramática versionada/testes pendentes |
| A099-09 | Evidência mínima e regressão por dimensão | Parcial; governança/schema pendentes |
| A099-10 | Linguagem de resposta parcial explicitada | Esclarecido documentalmente |

Nenhum achado é classificado como plenamente resolvido. “Parcialmente especificado” não significa implementado ou testado.

## 12. Fixtures propostos — não executados

- F100-01: adaptador emite END_OF_MESSAGE após truncamento; distinguir evento observado e framing validado.
- F100-02: prefixo sintaticamente inválido combinado com comprimento validado maior que B; registrar P/C/L e bloquear V.
- F100-03: mesma mensagem entregue em chunks de um byte, chunks variáveis e bloco único; verificar invariância.
- F100-04: digest correto sem assinatura; assinatura com raiz não confiável; versão com rollback; verificar limites das alegações.
- F100-05: colisão artificial de hash entre nomes diferentes; comparação integral deve distingui-los.
- F100-06: contadores para UTF-8 multibyte, escape, par surrogate, nome incompleto e objetos aninhados.
- F100-07: esgotamento local de memória/CPU versus limite normativo B; não confundir diagnóstico ambiental e resultado do pacote.
- F100-08: UTF-8, barra invertida e escape Unicode divididos em todas as posições possíveis de chunk.
- F100-09: maturidade com evidência ausente, revisão retirada, build substituído e estado SUPERSEDED.
- F100-10: relatório que mostra respostas parciais sem declarar achados resolvidos.

Todos os fixtures F100 são propostas, não executados.

## 13. Estado real, bloqueios e conclusão

**Realizado:** proposta documental de níveis de evidência para framing; separação entre validade do prefixo, completude, orçamento e veredito; regras lógicas para ordenação de eventos e invariância à fragmentação; distinção entre versão, digest, assinatura e rollback; igualdade integral de nomes; pontos conceituais de contagem; separação de estados de pacote, execução e ambiente; estado lexical incremental; evidência de maturidade; e classificação de resposta parcial.

**Não realizado:** implementação, execução de fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, autenticação do bootstrap, escolha de algoritmo/chaves/raiz de confiança, escolha A/B, aprovação, auditoria independente ou congelamento.

**Decisões e bloqueios preservados:**
1. protocolo e versão de framing;
2. tabela normativa de precedência e reconciliação formal com o Caderno 072;
3. raiz de confiança, autenticação e política de rollback;
4. decisão do autor entre política A e B para duplicatas, reconciliando explicitamente o Caderno 084 com o 096;
5. valores e semântica final dos limites de recursos;
6. gramática JSON/Unicode versionada;
7. schema administrativo e política de repetição;
8. autoridade e procedimento de governança.

**Conclusão:** o Caderno 100 melhora a separação conceitual e reduz ambiguidades, mas não fecha um contrato implementável. As propostas precisam ser revisadas adversarialmente e convertidas em especificações aprovadas antes de qualquer alegação de interoperabilidade. Não houve validação computacional.

Fórmulas 001–122 e Cadernos 001–099 preservados.

**Próxima etapa:** Caderno Técnico Experimental 101 — revisão adversarial do Caderno 100.
