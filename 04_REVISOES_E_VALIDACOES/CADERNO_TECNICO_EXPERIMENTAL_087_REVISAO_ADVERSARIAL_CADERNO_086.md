# Caderno Técnico Experimental 087 — Revisão adversarial do Caderno 086

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria externa, implementação ou validação computacional  
**Documento examinado:** Caderno Técnico Experimental 086  
**Escopo:** errata proposta para contrato LP/Farkas candidato 0.1.0.

## 1. Objetivo e limites

Esta revisão procura inconsistências, lacunas e pontos de não determinismo no Caderno 086. O exame é textual e lógico. Não foram executados parsers, expressões regulares em software, fixtures, testes automatizados, fuzzing, benchmarks ou implementações independentes.

Os achados abaixo são problemas documentais ou riscos de especificação. Não são bugs observados em software.

## 2. Achados adversariais

### A087-01 — Exemplo x.0a contradiz a própria gramática de schema_id

**Evidência:** a seção 2 do Caderno 086 exige que cada segmento de schema_id comece com letra minúscula ASCII. Entretanto, lista x.0a como exemplo válido, embora o segundo segmento comece com o dígito 0.

**Problema:** a lista de exemplos contradiz a regra normativa e pode levar implementadores ou autores de fixtures a aceitar uma forma lexical que a gramática rejeita.

**Correção proposta:** substituir x.0a por exemplo válido como x.a0 e acrescentar x.0a à lista de inválidos. Conferir os exemplos contra a regra formal antes de publicar qualquer errata posterior.

**Classificação:** inconsistência interna confirmada.

### A087-02 — Identidade e imutabilidade do perfil de recursos não estão suficientemente vinculadas a conteúdo reproduzível

**Evidência:** a seção 7 exige resource_profile_id + resource_profile_version, afirma que o perfil é imutável e manda registrar identificador e versão. Porém, não define registro autoritativo, regra de unicidade, conteúdo normativo recuperável, digest do perfil, política de revogação nem como duas instalações confirmam que o mesmo identificador/versão representa exatamente os mesmos limites e métodos.

**Problema:** duas implementações podem declarar o mesmo nome e versão, mas aplicar valores ou métodos diferentes. Registrar apenas o rótulo não prova identidade do conteúdo nem permite reconstruir a decisão histórica.

**Correção proposta:** definir um registro versionado de perfis, conteúdo canônico imutável, identificador único, política de publicação e preservação histórica e mecanismo de identificação do conteúdo (por exemplo, digest calculado sobre representação canônica, quando o contrato de digest estiver especificado). O verificador deve registrar tanto o identificador/versão quanto a identidade do conteúdo efetivamente carregado. Não inventar agora algoritmo ou digest operacional; manter a implementação bloqueada até a definição.

**Classificação:** lacuna de reprodutibilidade confirmada.

### A087-03 — O parser streaming ainda não fecha o orçamento de memória e custo da detecção global de duplicatas

**Evidência:** a seção 5 exige conjunto de chaves por objeto aberto, stack limitada e detecção global de duplicatas, mas não especifica como o orçamento contabiliza armazenamento de chaves, estruturas de comparação, colisões de hash, buffers de decodificação e custo de comparação de chaves longas.

**Problema:** um parser pode evitar a árvore JSON completa e ainda assim consumir memória ou CPU proporcionalmente elevada ao número total de membros e ao tamanho agregado das chaves. O limite genérico de memória do perfil é necessário, mas não basta para tornar comparáveis as unidades e os pontos de medição entre implementações.

**Correção proposta:** no perfil de recursos, definir orçamento agregado e por objeto para quantidade de chaves, bytes/valores escalares armazenados, memória auxiliar e operações de comparação; definir o ponto em que cada custo é contabilizado e a resposta terminal ao excedente. A estrutura escolhida deve resolver colisões sem falsa igualdade e não pode descartar chaves ainda necessárias à detecção de duplicatas. Valores concretos continuam pendentes e não devem ser inventados.

**Classificação:** lacuna de orçamento operacional e interoperabilidade.

### A087-04 — Offset e primeira evidência ainda não têm semântica operacional única

**Evidência:** a seção 8 pede offset do primeiro byte não aceito ou fronteira definida, mas não fixa se o offset é zero-based ou one-based, se aponta para o byte ofensivo ou para o próximo byte, nem como tratar EOF, escapes incompletos, UTF-8 incompleto e leitura antecipada por buffers.

**Problema:** implementações podem reportar offsets diferentes para a mesma entrada. A regra de primeira condição terminal também pode divergir se uma implementação fizer read-ahead e outra processar byte a byte, especialmente quando limite e erro estão próximos.

**Correção proposta:** fixar offsets absolutos zero-based em bytes da entrada original; para erro, apontar o primeiro byte que demonstra a violação; para EOF inesperado, apontar o offset imediatamente após o último byte recebido; para limite, apontar a fronteira do primeiro byte/evento que não pode ser aceito. Distinguir bytes fisicamente lidos em buffer de bytes logicamente consumidos pelo parser. A classificação deve depender da sequência normativa de eventos lógicos, não do tamanho do buffer ou do read-ahead da implementação. A tabela completa de eventos e precedência precisa ser fechada em errata posterior.

**Classificação:** protocolo de diagnóstico ainda insuficientemente determinado.

### A087-05 — O uso de expressão regular auxiliar não tem teste de equivalência formal associado

**Evidência:** a seção 2 declara a descrição lexical como normativa e a expressão regular como auxiliar, mas não apresenta uma tabela de equivalência ou casos de fronteira que demonstrem que a expressão corresponde integralmente à regra de segmentos, separadores e hífens.

**Problema:** a expressão pode ser implementada como se fosse a especificação normativa, embora ainda dependa de revisão. Uma diferença entre regra textual e expressão produziria validadores divergentes.

**Correção proposta:** manter a regra textual como fonte normativa, retirar a expressão regular do núcleo normativo ou acompanhá-la de tabela de casos positivos/negativos e testes de equivalência gerados a partir da gramática. Não declarar equivalência verificada sem executar os testes em implementações concretas.

**Classificação:** risco de divergência entre representação auxiliar e regra normativa.

### A087-06 — A fronteira entre perfil incompatível e escopo não suportado precisa ser ligada à taxonomia existente

**Evidência:** a seção 7 afirma que, se o perfil configurado não satisfizer requisitos mínimos do schema, o verificador deve recusar como escopo/configuração não suportada, mas não fixa o estado exato nem a precedência em relação à validação do pacote.

**Problema:** a taxonomia do Caderno 072 distingue REJECTED_UNSUPPORTED_SCOPE e NOT_VERIFIED_UNSUPPORTED. A nova descrição pode introduzir classificação diferente entre implementações ou confundir configuração local inadequada com conteúdo do pacote não suportado.

**Correção proposta:** declarar que incompatibilidade do ambiente/perfil local é condição de execução não realizada, não defeito do pacote e não resultado matemático. Selecionar um estado já existente somente após harmonização explícita com os Cadernos 072, 074, 080 e 084; não criar um novo estado informal nem classificar como REJECTED_MALFORMED. Definir fase e precedência em tabela única antes da implementação.

**Classificação:** lacuna de taxonomia e precedência.

## 3. Aspectos preservados

1. A decisão de validar JSON integralmente em P1 antes da seleção semântica P3 permanece coerente com o Caderno 084.
2. Rejeitar surrogate isolado e comparar chaves após decodificação para valores escalares Unicode é uma direção consistente; ainda requer fixtures e definição operacional de parser.
3. Não aplicar normalização Unicode evita equivalências não autorizadas pelo contrato.
4. A separação entre gramática lexical e lista de valores semanticamente suportados permanece adequada.
5. A preservação das condições matemáticas e dos quatro pares claim/certificate do Caderno 072 é mantida nesta revisão. Não foi identificada razão documental, neste escopo, para alterar as desigualdades primal, dual ou Farkas.
6. O Caderno 086 declara corretamente que perfil numérico, parser e testes continuam pendentes; esta revisão não transforma propostas em resultados experimentais.

## 4. Prioridade

| Prioridade | Achados | Motivo |
|---|---|---|
| P0 | A087-02, A087-03, A087-04, A087-06 | Afetam reprodução, consumo de recursos, determinismo dos diagnósticos e classificação de resultados. |
| P1 | A087-01, A087-05 | Afetam consistência dos exemplos e equivalência entre gramática e representação auxiliar. |

## 5. Estado e próxima etapa

**Estado:** revisão documental adversarial concluída; seis achados registrados; nenhum teste computacional executado; o Caderno 086 requer errata controlada antes de qualquer congelamento.

**Próximo passo:** Caderno Técnico Experimental 088 — errata controlada para resolver A087-01 a A087-06, preservando os Cadernos 072, 080, 082, 084, 085, 086 e o histórico anterior.