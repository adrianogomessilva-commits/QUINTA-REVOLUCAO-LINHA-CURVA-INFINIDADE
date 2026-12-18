# Caderno Técnico Experimental 075 — Revisão adversarial da matriz 074

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria independente nem execução de software  
**Objeto:** Caderno 074 — Matriz de decisão dos estados, erros e precedência do verificador LP/Farkas  
**Escopo matemático herdado:** programação linear racional em forma padrão de minimização, (Az=b, z\ge0), e certificado de Farkas para essa forma.

## 1. Objetivo e limites

Esta revisão tenta refutar a suficiência interna do Caderno 074 antes que ele seja aprovado, congelado ou convertido em implementação. Foram examinadas as fases P0–P11, a taxonomia de estados, as regras de precedência, os vinte fixtures D074-01 a D074-20 e as dependências dos Cadernos 068–072.

A análise é documental. Não houve parser, programa, teste automatizado, fuzzing, benchmark, execução de fixture ou revisão independente. Portanto, os achados abaixo são inconsistências, ambiguidades ou riscos de especificação identificados por leitura crítica; não são bugs observados em software.

## 2. Resultado executivo

A matriz 074 melhora a organização do contrato, mas ainda não é determinística o suficiente para implementação. A revisão encontrou **14 achados**. Os mais importantes são:

1. P6 mistura excesso de limite operacional com incompatibilidade dimensional.
2. D074-11 permite dois resultados alternativos para a mesma classe genérica de caso, sem regra de decisão.
3. D074-20 exige reprovação de relatório sem definir estado, fase ou autoridade responsável por essa reprovação.
4. A sequência entre validação de campos, versão do schema e campos desconhecidos não está completamente definida.
5. A taxonomia não separa com precisão erro lexical de racional, racional válido porém não canônico e número JSON de tipo incorreto.
6. A política de integridade aceita null, mas não define com precisão a representação canônica do estado “não fornecido”.
7. A obrigação estrutural de dual_y no claim primal-only continua gerando trabalho e dependência sem contribuição matemática para esse claim.

Nenhum desses pontos autoriza declarar que as contas LP/Farkas anteriores estejam erradas. São questões de contrato, estados e limites de conclusão.

## 3. Achados adversariais

### A075-01 — P0 não define suficientemente a fronteira entre limite bruto e sintaxe

**Problema:** P0 interrompe a entrada acima do limite bruto com INDETERMINATE_RESOURCE_LIMIT, antes da sintaxe. Isso é razoável como política de segurança, mas o relatório não especifica se o conteúdo excedente será descartado sem diagnóstico sintático ou se existe uma leitura limitada que permita registrar defeitos secundários.

**Risco:** consumidores podem esperar diagnósticos sintáticos que o verificador não tem obrigação nem capacidade de produzir.

**Correção proposta:** definir P0 como portão terminal: se o limite bruto for excedido, não fazer parsing adicional; emitir somente INDETERMINATE_RESOURCE_LIMIT, registrando tamanho observado apenas se mensurável com segurança, limite aplicado e perfil. Não inferir validade ou invalidade sintática.

### A075-02 — P6 mistura limite operacional e incompatibilidade de dimensão

**Problema:** P6 admite INDETERMINATE_RESOURCE_LIMIT ou REJECTED_DIMENSION_MISMATCH para “m,n e tamanhos previstos”. A causa não está particionada.

**Risco:** uma dimensão matematicamente inconsistente pode ser classificada como limitação de recursos, ou uma dimensão que ultrapassa o perfil pode ser tratada como erro estrutural.

**Correção proposta:** dividir conceitualmente a fase:
- **P6a — admissibilidade de recursos:** dimensão ou tamanho acima do perfil efetivamente configurado → INDETERMINATE_RESOURCE_LIMIT;
- **P6b — coerência declarativa pré-alocação:** relações entre m, n, comprimentos declarados e dimensões esperadas que já possam ser verificadas sem materializar estruturas → REJECTED_DIMENSION_MISMATCH.
A ordem entre as duas verificações deve ser explicitada para cada campo. Nunca usar o limite de recursos como substituto para uma comparação dimensional que pode ser feita com segurança.

### A075-03 — P3 e P4 deixam uma lacuna sobre campos dependentes da versão

**Problema:** P3 valida campos locais e rejeita extras; P4 só depois valida schema e versão. Entretanto, o conjunto de campos aceitos pode depender da versão do schema.

**Risco:** o mesmo campo pode ser rejeitado antes de se conhecer a versão que define sua validade, ou aceito sob uma interpretação incompatível.

**Correção proposta:** separar validação estrutural genérica de validação específica do schema:
1. validar sintaxe, envelope e tipos JSON genéricos;
2. identificar schema/version de forma segura;
3. selecionar explicitamente o contrato suportado;
4. validar os campos obrigatórios, opcionais e proibidos daquela versão.
Nenhum campo desconhecido deve ser ignorado. A ordem e o resultado para schema desconhecido precisam ser fixos.

### A075-04 — P5 não separa erro lexical de não canonicalidade

**Problema:** P5 admite REJECTED_MALFORMED ou REJECTED_NONCANONICAL_RATIONAL, mas não define a fronteira completa.

**Correção proposta:**
- token que não representa uma cadeia racional na gramática aceita, ou tipo JSON incorreto → REJECTED_MALFORMED;
- cadeia que representa sintaticamente uma fração, mas viola uma regra de canonicalidade (por exemplo, fração redutível, denominador negativo ou zero escrito fora de 0/1) → REJECTED_NONCANONICAL_RATIONAL;
- nunca normalizar silenciosamente.
A lista completa de casos deve ser vinculada à gramática final byte a byte, ainda pendente.

### A075-05 — D074-11 contém resultado esperado não determinístico

**Problema:** “REJECTED_MALFORMED ou REJECTED_UNSUPPORTED_SCOPE conforme catálogo fechado” transfere a decisão para um catálogo que ainda não foi publicado integralmente.

**Correção proposta:**
- claim, certificate ou statement_version desconhecido/não suportado → REJECTED_UNSUPPORTED_SCOPE;
- claim conhecido com combinação claim/certificate reconhecida como proibida pela matriz versionada → REJECTED_UNSUPPORTED_SCOPE;
- campo obrigatório ausente, tipo errado, estrutura truncada ou valor lexical inválido → REJECTED_MALFORMED;
- não pode haver dois resultados esperados para o mesmo fixture sem uma condição de entrada explícita que os diferencie.
Essa regra é proposta para revisão; exige harmonização com os Cadernos 071–074 antes de congelamento.

### A075-06 — P9 não define uma representação única para integrity não fornecida

**Problema:** 074 permite NOT_PROVIDED / UNSPECIFIED / null, enquanto o contrato precisa ser serializável e comparável sem ambiguidade.

**Risco:** três representações distintas podem significar o mesmo estado, dificultando canonicalização, digest futuro, testes e interoperabilidade.

**Correção proposta:** escolher uma única representação canônica na próxima versão do contrato. Até essa decisão, aceitar as variantes somente como proposta documental explicitamente provisória; não calcular digest nem alegar integridade verificada. DECLARED/VERIFIED continuam fora do escopo operacional atual.

### A075-07 — Detecção de chaves JSON duplicadas é requisito sem mecanismo especificado

**Problema:** P1 exige detectar chaves duplicadas, mas um parser JSON convencional pode descartar uma ocorrência antes que a camada de aplicação a observe.

**Correção proposta:** exigir parser/tokenizador que exponha cada ocorrência de chave antes da construção de um mapa/dicionário, ou mecanismo equivalente comprovadamente capaz de rejeitar duplicatas. Testes devem incluir duplicata no nível superior e em cada objeto aninhado relevante. Se a capacidade não existir, não emitir estado positivo.

### A075-08 — D074-20 não possui estado formal para falha do relatório

**Problema:** o fixture pede “relatório reprovado por extrapolação de escopo”, mas a matriz de estados lista resultados do pacote/certificado, não um estado de conformidade da apresentação.

**Risco:** confundir validade matemática do certificado com validade textual do relatório.

**Correção proposta:** manter duas saídas independentes:
- **estado do certificado:** resultado matemático estritamente limitado ao claim;
- **estado de conformidade do relatório:** resultado separado de uma camada de apresentação.
Como proposta, usar um resultado de relatório não positivo denominado REPORT_REJECTED_SCOPE_EXTRAPOLATION, sem convertê-lo em REJECTED_MATHEMATICAL e sem apagar o estado matemático já verificado. A nomenclatura final e a camada responsável precisam ser versionadas. Até lá, D074-20 deve ser considerado incompleto, não executado.

### A075-09 — REJECTED_MATHEMATICAL pode ser interpretado incorretamente como falsidade do problema

**Problema:** a definição diz que o certificado não satisfaz o claim, mas a expressão “rejeitado matematicamente” pode ser lida como prova de que o problema é inviável ou de que a afirmação oposta é verdadeira.

**Correção proposta:** toda mensagem deve dizer que o certificado apresentado falhou nas condições do claim. Não inferir que o problema não tem solução, que a afirmação oposta é verdadeira ou que outro certificado também falharia. Para Farkas, somente um testemunho que satisfaça as desigualdades e o sinal estrito requeridos sustenta VERIFIED_INFEASIBLE.

### A075-10 — PRIMAL_FEASIBILITY conserva dependência estrutural de dual_y sem uso no claim

**Problema:** a matriz herdada exige LP_PRIMAL_DUAL e dual_y estruturalmente, embora o claim primal só dependa de Az=b e z≥0.

**Risco:** aumenta superfície de erro e custo de entrada sem fortalecer a conclusão primal. Também pode levar implementadores a validar ou interpretar dual_y de modo incompatível com o limite do claim.

**Correção proposta:** para a versão atual, se a decisão histórica for mantida, declarar explicitamente que dual_y é apenas campo estrutural do envelope, que sua dimensão e gramática são verificadas, mas que sua viabilidade e seu objetivo não participam do claim PRIMAL_FEASIBILITY. Para uma versão futura, avaliar LP_PRIMAL_ONLY em mudança versionada, não por alteração silenciosa do contrato atual.

### A075-11 — Precedência de falhas simultâneas e achados secundários permanece incompleta

**Problema:** 074 diz que a primeira falha determina o estado principal e permite registrar achados secundários “já conhecidos”, mas não define como isso funciona quando uma falha é detectada durante uma operação limitada.

**Correção proposta:** congelar uma tabela de precedência por fase, com regra de parada. Só registrar achado secundário se ele já tiver sido obtido sem violar o limite nem executar fase posterior. Não continuar parsing, alocação ou aritmética após bloqueio. O estado principal deve ser único; diagnósticos secundários não podem alterá-lo.

### A075-12 — Crescimento de inteiros intermediários exige portão antes e durante a operação

**Problema:** a política de limites menciona bytes, operações, memória e tempo, mas não detalha a atomicidade de operações racionais quando o crescimento excede o perfil.

**Correção proposta:** cada operação aritmética deve verificar limites previsíveis antes da alocação e monitorar crescimento intermediário. Se exceder o perfil, descartar o resultado parcial e emitir INDETERMINATE_RESOURCE_LIMIT. Nunca truncar, aproximar ou reutilizar valor parcial como certificado.

### A075-13 — O escopo do resultado positivo precisa ser carregado em toda saída derivada

**Problema:** os textos autorizados são corretos em termos gerais, mas exportações, tabelas, resumos ou relatórios podem omitir instância, convenção, versão ou domínio matemático.

**Correção proposta:** todo resultado positivo deve carregar identificador da instância, versão do schema/contrato, claim, convenção matemática e perfil de limites. A saída Farkas deve declarar expressamente (Az=b, z\ge0). Não transferir o certificado para desigualdades, variáveis inteiras, limites adicionais ou outra formulação sem transformação demonstrada e registrada.

### A075-14 — Falta uma matriz de cobertura que conecte achados, regras e fixtures

**Problema:** há fixtures D074-01 a D074-20, mas não existe tabela completa que demonstre qual regra cada fixture cobre, qual achado motivou o caso e quais combinações ainda não possuem teste.

**Correção proposta:** antes da aprovação, criar matriz rastreável com colunas: requisito, fase, estado esperado, fixture, mutação negativa, oráculo independente, dependência e situação (proposto, executado, aprovado, bloqueado). Cobertura documental não deve ser apresentada como cobertura de código.

## 4. Matriz de decisões recomendadas

| Tema | Regra recomendada | Situação |
|---|---|---|
| Entrada acima do limite bruto | Parar antes do parsing; INDETERMINATE_RESOURCE_LIMIT | Proposta |
| Dimensão acima do perfil | INDETERMINATE_RESOURCE_LIMIT | Proposta |
| Dimensões incoerentes dentro do perfil | REJECTED_DIMENSION_MISMATCH | Proposta |
| Schema/claim/certificate não suportado | REJECTED_UNSUPPORTED_SCOPE | Proposta |
| Campo/tipo/estrutura inválida | REJECTED_MALFORMED | Proposta |
| Racional sintaticamente válido, não canônico | REJECTED_NONCANONICAL_RATIONAL | Proposta |
| Certificado não satisfaz o claim | REJECTED_MATHEMATICAL, sem inferência sobre o problema | Proposta |
| Recurso excedido durante aritmética | Descartar parcial; INDETERMINATE_RESOURCE_LIMIT | Proposta |
| Certificado válido, relatório extrapola escopo | Estado matemático separado de estado do relatório | Pendente de contrato |
| PRIMAL_FEASIBILITY e dual_y | Campo estrutural sem ampliar claim na versão atual | Proposta de esclarecimento |

Esta matriz não altera automaticamente os Cadernos 068–074. É recomendação para errata controlada posterior.

## 5. Reexame das afirmações matemáticas

A leitura desta revisão não encontrou, no texto do Caderno 074, motivo para alterar as condições matemáticas fundamentais já declaradas para o escopo:

- Primal: (Az=b) e (z\ge0).
- Dual associado: (A^Ty\le c), com (y) livre em sinal.
- Limites: (L=b^Ty), (U=c^Tz), com (L\le U) quando primal e dual são viáveis.
- Igualdade (L=U): certifica valor ótimo exato para a instância declarada.
- Farkas: (A^Ty\ge0) e (b^Ty<0): certifica inviabilidade de (Az=b, z\ge0), sob a convenção declarada.

Essa conclusão é apenas uma conferência documental das convenções e do escopo. Não substitui prova formal independente, implementação ou execução de testes.

## 6. Novos fixtures propostos para a próxima revisão

Os casos abaixo ampliam D074 sem declarar execução:

| ID | Caso | Resultado/critério esperado |
|---|---|---|
| D075-01 | Documento excede limite bruto e também contém JSON malformado | INDETERMINATE_RESOURCE_LIMIT; sem diagnóstico sintático |
| D075-02 | Dimensão excede perfil configurado | INDETERMINATE_RESOURCE_LIMIT |
| D075-03 | Dimensão incoerente, mas dentro do perfil | REJECTED_DIMENSION_MISMATCH |
| D075-04 | Campo válido somente em versão não suportada | REJECTED_UNSUPPORTED_SCOPE |
| D075-05 | Racional com sintaxe inválida | REJECTED_MALFORMED |
| D075-06 | Racional redutível ou zero fora de 0/1 | REJECTED_NONCANONICAL_RATIONAL |
| D075-07 | Chave duplicada aninhada | REJECTED_MALFORMED |
| D075-08 | PRIMAL_FEASIBILITY com dual_y estruturalmente válido, mas dual matematicamente inviável | Claim primal avaliado somente por Az=b e z≥0 |
| D075-09 | Falha matemática seguida de tentativa de inferir inviabilidade do problema | Inferência proibida; somente falha do certificado |
| D075-10 | Limite de inteiro intermediário excedido durante multiplicação racional | INDETERMINATE_RESOURCE_LIMIT; nenhum resultado parcial |
| D075-11 | Certificado Farkas válido e relatório afirma inviabilidade de modelo inteiro não equivalente | Estado matemático preservado; relatório reprovado em camada separada |
| D075-12 | Dois erros simultâneos em fases distintas | Um estado principal segundo precedência; secundários somente se já observados com segurança |

## 7. Portões de aprovação revisados

O Caderno 074 não deve ser congelado até que:
1. P6 seja desambiguada e a sequência de P3/P4 seja fechada;
2. D074-11 tenha um único resultado por condição;
3. D074-20 receba camada e estado formal, ou seja retirado até existir esse contrato;
4. a gramática lexical separe malformed de noncanonical;
5. a representação de integrity não fornecida seja unificada;
6. a detecção de chaves duplicadas tenha requisito técnico verificável;
7. a semântica de PRIMAL_FEASIBILITY e dual_y seja explicitada;
8. a tabela de precedência cubra falhas simultâneas e operações interrompidas;
9. a matriz requisito–fixture–oráculo seja construída;
10. os limites concretos sejam definidos por perfil versionado;
11. os fixtures sejam executados após implementação, sem antecipar aprovação;
12. haja revisão independente antes de congelamento.

## 8. Estado real e preservação

**Realizado:** leitura adversarial documental do Caderno 074; identificação de 14 achados; propostas de resolução; reexame das condições matemáticas declaradas; doze novos fixtures propostos.

**Não realizado:** alteração normativa dos Cadernos 068–074; aprovação do contrato; implementação; parser; serializador; canonicalização byte a byte; digest; verificador; execução de fixtures; testes automatizados; fuzzing; benchmark; auditoria ou revisão independente.

**Conclusão:** o Caderno 074 ainda não é contrato pronto para implementação. A revisão 075 oferece correções e critérios de fechamento, mas não as transforma em decisões aprovadas. O próximo passo técnico deve ser uma errata controlada de consolidação, seguida de revisão adversarial dessa errata — não a implementação prematura.

**Preservação:** Fórmulas 001–122 permanecem intactas. Nenhuma fórmula principal foi criada, alterada ou renumerada. A sequência de Cadernos 001–075 é cumulativa; versões anteriores devem permanecer recuperáveis.
