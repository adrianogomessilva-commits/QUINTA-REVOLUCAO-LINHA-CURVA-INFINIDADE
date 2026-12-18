# Caderno Técnico Experimental 088 — Errata controlada para correção dos achados 087

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 080, 082, 084, 085, 086 e 087  
**Escopo:** contrato candidato LP racional contínuo e certificado de Farkas, versão documental candidata 0.1.0.

## 1. Objetivo e preservação

Este caderno responde aos seis achados A087-01 a A087-06 sem apagar, substituir ou reescrever retroativamente os documentos anteriores. Os Cadernos 086 e 087 permanecem preservados como proposta e revisão adversarial.

Esta errata corrige inconsistências e fecha regras documentais onde é possível fazê-lo sem inventar valores operacionais, algoritmos criptográficos, limites ou resultados experimentais. Quando uma decisão depender de dados ainda não aprovados, o bloqueio permanece explícito.

Não foram executados parsers, regex, fixtures, testes automatizados, fuzzing, benchmarks ou implementações independentes.

## 2. Correção do exemplo schema_id — A087-01

Na seção 2 do Caderno 086, o exemplo lexicalmente válido x.0a está incorreto porque o segundo segmento começa com dígito. A correção proposta é:

- Válidos: a, genialidade, genialidade.lp-farkas-input, x.a0.
- Inválidos: Genialidade, 9schema, schema-, schema--id, schema..id, schema.-id, schema_id, x.0a.

Regra preservada: cada segmento de schema_id começa com letra minúscula ASCII, termina com letra minúscula ou dígito e admite hífen somente como separador interno simples entre caracteres alfanuméricos. Segmentos de um único caractere alfabético são válidos.

A correção é editorial/documental; não representa teste executado de gramática.

## 3. Registro imutável e identificação reproduzível do perfil — A087-02

### 3.1 Registro normativo

Propõe-se um registro de perfis com estas regras:

1. Cada publicação recebe um profile_id globalmente único e uma profile_version explícita.
2. Uma versão publicada é imutável. Correções exigem nova versão; nunca se altera o conteúdo histórico sob o mesmo par ID/versão.
3. O registro conserva o documento integral do perfil, sua data de publicação, status de vigência, compatibilidade de schema/verificador e histórico de substituição ou retirada.
4. Retirada impede novas seleções quando aplicável, mas não apaga o documento nem invalida retroativamente relatórios produzidos sob aquela versão.
5. A implementação registra o par ID/versão efetivamente carregado e a localização/versão do registro consultado.
6. O pacote de entrada não escolhe nem negocia o perfil. A seleção pertence à configuração local do verificador.

### 3.2 Identidade do conteúdo

ID e versão são identificadores administrativos, não prova criptográfica de que duas cópias possuem bytes idênticos. Para auditoria de reprodução, o registro deve preservar o documento integral canônico e, antes de congelamento, definir um mecanismo de identificação do conteúdo com algoritmo, domínio, serialização e vetores de teste.

Não se escolhe nem se inventa neste caderno um algoritmo digest. Enquanto esse mecanismo não for definido, a reprodução documental depende da recuperação do documento arquivado e da conferência de sua versão; não se pode alegar identidade criptograficamente verificada.

### 3.3 Bloqueio de implementação

Sem registro autoritativo, documento integral arquivado, regras de imutabilidade e método de identificação aprovado, não há perfil de recursos interoperável pronto para produção. O Caderno 086 permanece proposta, não contrato congelado.

## 4. Orçamento de memória e custo para duplicatas — A087-03

O perfil de recursos deve cobrir explicitamente o custo da detecção de chaves duplicadas, além dos limites gerais já previstos no Caderno 084.

Para cada objeto JSON e para o documento inteiro, o perfil futuro deverá definir:

- máximo de membros por objeto e máximo agregado de membros;
- máximo de chaves distintas armazenadas simultaneamente;
- máximo de valores escalares e bytes decodificados por chave;
- máximo agregado de bytes/valores escalares retidos em conjuntos de chaves;
- memória auxiliar máxima para estruturas de comparação e buffers;
- orçamento de operações de comparação, inserção e resolução de colisões;
- ponto de medição antes de cada inserção, comparação ou alocação relevante;
- resposta terminal quando qualquer orçamento for excedido.

A implementação pode usar hash, árvore ou outra estrutura, mas hash igual não significa chave igual: toda colisão deve ser resolvida por comparação exata da sequência de valores escalares Unicode. A implementação não pode descartar chave ainda necessária à detecção de duplicatas.

Se um orçamento impedir a conclusão da detecção global, o resultado é INDETERMINATE_RESOURCE_LIMIT, não sucesso parcial. Se duplicata já tiver sido demonstrada antes do limite, prevalece REJECTED_MALFORMED segundo a regra de primeira evidência.

Os valores máximos, custos unitários e método de medição continuam pendentes. Não são estimados ou inventados nesta errata.

## 5. Semântica normativa de offsets e eventos lógicos — A087-04

Propõe-se a seguinte convenção única:

1. Offset é absoluto, zero-based, em bytes da entrada original.
2. Para erro demonstrado em um byte, registrar o offset do primeiro byte que demonstra a violação.
3. Para condição incompleta descoberta em EOF, registrar o offset imediatamente após o último byte recebido.
4. Para limite impeditivo, registrar o offset/fronteira do primeiro byte ou evento lógico que não pode ser aceito sem exceder o limite.
5. Contadores de bytes referem-se à entrada original; contadores de caracteres referem-se a valores escalares Unicode após decodificação; unidades de tokens/elementos seguem a tabela normativa ainda pendente do perfil.
6. Bytes fisicamente pré-carregados em buffer não são, por si, bytes logicamente consumidos. O resultado deve depender da sequência de eventos lógicos do parser, não do tamanho do buffer, read-ahead ou estratégia de I/O.
7. O parser deve parar de produzir eventos lógicos assim que a condição terminal for determinada. Não pode examinar sufixo não autorizado pelo limite para procurar erro posterior.

### 5.1 Primeira evidência e classificação

- Se UTF-8 inválido, JSON malformado ou chave duplicada tiver sido demonstrado antes de qualquer limite impeditivo, resultado REJECTED_MALFORMED.
- Se um limite impedir demonstrar se a entrada é válida ou malformada, resultado INDETERMINATE_RESOURCE_LIMIT.
- Se o documento for analisado integralmente sem falha P1, prosseguir para P2.
- Eventos apenas potencialmente presentes no sufixo não consumido não podem alterar a classificação.

### 5.2 Casos que precisam de fixtures

Devem existir casos para erro no byte de fronteira, EOF em string/escape/UTF-8, limite exatamente atingido, primeiro evento acima do limite, duplicata antes do limite, duplicata somente depois de uma fronteira não alcançável e diferentes tamanhos de buffer com resultado idêntico.

Esta errata fixa convenções documentais; os fixtures não foram criados nem executados.

## 6. Gramática normativa versus regex auxiliar — A087-05

A descrição lexical em prosa/formalização é a única fonte normativa. A expressão regular auxiliar apresentada no Caderno 086 fica retirada como artefato de referência normativa e não deve ser usada para definir conformidade.

Uma implementação pode usar regex internamente, mas deve demonstrar conformidade com a gramática normativa e com uma suíte comum de casos positivos, negativos e fronteiriços. A suíte deverá cobrir segmento unitário, múltiplos segmentos, hífen interno, hífen inicial/final/consecutivo, ponto duplicado, dígito inicial de segmento e caracteres não ASCII.

Não se declara equivalência entre gramática e regex sem execução de testes. A futura revisão deverá publicar a tabela de casos e os resultados reproduzíveis.

## 7. Classificação de perfil local incompatível — A087-06

A incompatibilidade do perfil local é uma condição do ambiente de execução, não uma propriedade matemática do pacote.

Propõe-se uma verificação de pré-condição ambiental E0, anterior à leitura/validação do pacote P0–P12:

- E0 confirma que existe perfil local identificado, versionado, íntegro conforme mecanismo aprovado, e compatível com o schema/verificador pretendido.
- Se E0 falhar por perfil ausente, desconhecido, retirado ou incompatível, o processamento do pacote não começa e o resultado usa o estado existente NOT_VERIFIED_UNSUPPORTED, com motivo explícito de configuração/ambiente.
- Não usar REJECTED_MALFORMED, pois a entrada ainda não foi demonstrada malformada.
- Não usar REJECTED_UNSUPPORTED_SCOPE, que permanece reservado a schema, versão, classe, convenção ou afirmação do pacote lexicalmente reconhecidos, porém fora do escopo suportado.
- Não criar estado novo nem emitir resultado positivo/negativo matemático.
- Registrar E0 como fase de pré-condição ambiental; P0–P12 mantêm a ordem e o significado do contrato de entrada.

Se o perfil local for válido e compatível, P0 inicia a validação normal. A regra de precedência entre falhas internas do pacote permanece a definida nas erratas anteriores.

Esta classificação é proposta para harmonização com o catálogo do Caderno 072. Antes do congelamento, deverá ser verificada em uma matriz única de estados/fases que inclua também os Cadernos 074, 080, 082 e 084.

## 8. Matriz de resolução

| Achado | Resposta documental | Situação |
|---|---|---|
| A087-01 | Corrigido exemplo x.0a para x.a0; x.0a passa a inválido. | Correção documental proposta. |
| A087-02 | Registro imutável, ID/versão únicos, arquivo integral e identidade de conteúdo a definir sem inventar digest. | Parcial; registro/mecanismo concreto pendentes. |
| A087-03 | Orçamento por objeto e agregado para chaves, memória auxiliar e operações de comparação. | Requisitos definidos; valores e medição pendentes. |
| A087-04 | Offset zero-based, EOF e fronteira definidos; eventos lógicos independentes do buffer. | Regra documental proposta; fixtures pendentes. |
| A087-05 | Regex auxiliar retirada da referência normativa; gramática textual prevalece. | Resolvido documentalmente; testes futuros necessários. |
| A087-06 | E0 ambiental usa NOT_VERIFIED_UNSUPPORTED; REJECTED_UNSUPPORTED_SCOPE permanece para escopo do pacote. | Proposta sujeita à matriz integrada de estados. |

## 9. Pendências que impedem congelamento

1. Definir e publicar registro concreto de perfis, política de imutabilidade, arquivo histórico e mecanismo de identificação do conteúdo.
2. Definir valores máximos, custos, unidades e método de medição para todos os recursos, inclusive conjuntos de chaves.
3. Completar a tabela normativa de eventos do parser e os casos de fronteira.
4. Criar fixtures comuns para gramática, Unicode, duplicatas, limites, offsets e E0.
5. Harmonizar E0 e NOT_VERIFIED_UNSUPPORTED com a matriz integral de estados/fases.
6. Implementar parser e verificadores independentes, executar testes, fuzzing e comparação diferencial.
7. Realizar revisão independente antes de congelamento.

## 10. Estado real e próxima etapa

**Realizado:** correção documental do exemplo lexical; regras para registro/versionamento de perfil; requisitos de orçamento para duplicatas; convenção de offsets e eventos lógicos; retirada da regex auxiliar da referência normativa; proposta de classificação ambiental E0.

**Não realizado:** aprovação do autor, congelamento, registro concreto de perfis, digest, limites numéricos, parser, fixtures executados, testes automatizados, fuzzing, benchmark, auditoria independente ou validação computacional.

**Conclusão:** o Caderno 088 é uma errata documental proposta. A087-01 e A087-05 recebem correção textual; A087-02, A087-03, A087-04 e A087-06 recebem regras mais determinadas, mas conservam dependências operacionais que bloqueiam implementação interoperável. Fórmulas 001–122 e Cadernos 001–087 permanecem preservados; nenhuma fórmula principal foi criada, alterada ou renumerada.

**Próxima etapa:** Caderno Técnico Experimental 089 — revisão adversarial do Caderno 088.