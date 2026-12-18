# Caderno Técnico Experimental 090 — Errata controlada para correção dos achados 089

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 074, 080, 082, 084, 086, 087, 088 e 089  
**Escopo:** pré-condições ambientais, perfis de recursos e determinismo do parser LP/Farkas candidato 0.1.0.

## 1. Objetivo e preservação

Este caderno responde documentalmente aos achados A089-01 a A089-06. Não substitui nem altera retroativamente os Cadernos 072–089. As Fórmulas 001–122 e os registros anteriores permanecem preservados.

Não foram executados parsers, fixtures, testes automatizados, fuzzing, benchmarks, comparações diferenciais ou implementações. As decisões abaixo são propostas documentais.

## 2. Separação entre pré-condição local e compatibilidade com schema — A089-01

Fica substituída a ideia de uma única E0 que verificaria tudo antes da leitura. A pré-condição passa a ter duas barreiras distintas:

### 2.1 E0a — prontidão local, antes de ler o pacote

E0a pode verificar somente propriedades independentes do conteúdo do pacote:
- existência e disponibilidade do verificador;
- existência do perfil local selecionado por configuração administrativa;
- presença de identificador e versão do perfil;
- legibilidade do documento do perfil e conformidade estrutural com o formato de registro já definido;
- disponibilidade dos recursos locais necessários para iniciar a execução.

E0a não pode afirmar compatibilidade com o schema do pacote, porque esse schema ainda não foi lido. Também não pode declarar integridade criptográfica do perfil enquanto o mecanismo correspondente não estiver aprovado e implementado.

Se E0a falhar, o pacote não é lido e não recebe veredito de validade ou invalidade. O relatório registra execução não iniciada e motivo ambiental.

### 2.2 P1/P2 — leitura e identificação do bootstrap

Se E0a for satisfeito, P0/P1 executam os limites de recepção, UTF-8 e sintaxe JSON integral, conforme contrato vigente. P2 identifica raiz e campos bootstrap, sem interpretar semanticamente o payload de schema desconhecido.

### 2.3 E0b — compatibilidade após bootstrap e antes da semântica do schema

Depois de P2, o verificador já conhece o par schema_id/schema_version declarado. Antes de P4 e de qualquer interpretação semântica específica, E0b confronta esse par com o perfil e o verificador locais.

- Se o schema for lexicalmente inválido, aplica-se a classificação estrutural/lexical pertinente conforme a precedência consolidada.
- Se o par for válido, mas não suportado pelo catálogo, aplica-se REJECTED_UNSUPPORTED_SCOPE conforme o Caderno 072; não se tenta compatibilidade específica do perfil para um schema que o verificador não suporta.
- Se o schema for suportado, mas o perfil local não for compatível, a execução é bloqueada como condição ambiental, sem veredito matemático sobre o pacote.
- Se perfil e schema forem compatíveis, prossegue-se para P4–P12.

Se uma configuração externa declarar schema esperado, sua origem, autoridade e finalidade devem ser explicitadas. O schema declarado pelo pacote não pode ser silenciosamente sobrescrito. Divergência entre schema esperado e declarado precisa ser registrada separadamente da gramática do pacote e harmonizada com a matriz de estados antes do congelamento.

## 3. Integridade do perfil enquanto o mecanismo não existe — A089-02

Até que algoritmo, domínio, serialização canônica, vetores e verificador independente sejam definidos e implementados, o sistema não pode declarar integridade criptográfica do perfil.

Para E0a, a conferência administrativa pode confirmar apenas que o documento recuperado corresponde ao registro e à versão selecionada por meio do procedimento de distribuição/arquivo disponível. Essa conferência deve ser rotulada como administrativa, não criptográfica.

Há duas políticas possíveis, que precisam ser escolhidas formalmente antes do congelamento:

1. **Política permissiva de pesquisa:** permite execução documental/experimental com perfil recuperado administrativamente, registrando `profile_integrity = NOT_CRYPTOGRAPHICALLY_VERIFIED`; não autoriza alegação de reprodutibilidade criptográfica nem uso em produção.
2. **Política estrita de produção:** exige mecanismo de integridade aprovado; enquanto ele não existir, E0a falha e nenhuma execução de produção começa.

Esta errata não escolhe silenciosamente entre as duas políticas. A configuração deve identificar explicitamente o modo de execução e sua política. Nenhum modo pode transformar conferência administrativa em digest verificado.

## 4. Separação entre estado de execução e veredito do pacote — A089-03

O estado NOT_VERIFIED_UNSUPPORTED do catálogo 072 não deve ser apresentado como se fosse um veredito matemático ou uma rejeição do conteúdo quando o pacote nem foi lido.

Propõe-se separar, no relatório de execução, três dimensões conceituais:

- `execution_status`: NOT_STARTED, BLOCKED_ENVIRONMENT, COMPLETED ou INDETERMINATE_RESOURCE_LIMIT, como categorias de relatório de execução propostas, não como novos estados matemáticos do pacote;
- `package_verdict`: um estado do catálogo do Caderno 072 somente quando o pacote tiver sido efetivamente processado até uma conclusão classificável; caso não tenha sido lido, registrar NOT_EVALUATED fora do catálogo de vereditos matemáticos;
- `mathematical_result`: preenchido exclusivamente quando a verificação matemática aplicável for concluída; caso contrário, ausente/não avaliado, nunca inferido.

Os rótulos de execução acima são campos de relatório candidatos, não novos valores para o catálogo matemático do pacote. Se o envelope/relatório 0.1.x não comportar esses campos, mantê-los em metadados externos de execução até uma revisão formal de versão.

Para pacote efetivamente lido, NOT_VERIFIED_UNSUPPORTED continua disponível somente nos limites já definidos no Caderno 072. Para perfil ambiental incompatível após bootstrap, registrar bloqueio ambiental e ausência de veredito matemático, sem converter isso automaticamente em REJECTED_UNSUPPORTED_SCOPE ou REJECTED_MALFORMED.

## 5. Ciclo de vida do perfil e reprodução histórica — A089-04

Propõem-se dois modos explícitos:

### 5.1 NEW_EXECUTION

Modo para iniciar uma nova verificação. Perfil retirado não pode ser selecionado para nova execução após a data/condição de retirada definida no registro. A tentativa é bloqueada ambientalmente. A retirada não apaga a versão nem altera relatórios históricos.

### 5.2 HISTORICAL_REPLAY

Modo de reprodução documental de execução anterior. Pode carregar uma versão retirada exclusivamente para reproduzir e examinar a decisão histórica, sem autorização para uma nova decisão operacional ou para declarar o perfil vigente.

Condições:
- deve existir referência inequívoca ao relatório histórico e ao par ID/versão utilizado;
- o documento integral do perfil histórico deve estar preservado;
- o sistema deve distinguir conteúdo recuperado de identidade criptograficamente verificada;
- se a identidade do conteúdo não puder ser confirmada pelo mecanismo aprovado, a reprodução será marcada como não verificada;
- divergência entre perfil recuperado e relatório histórico impede declarar reprodução fiel confirmada.

Até o mecanismo de identidade do conteúdo existir, HISTORICAL_REPLAY pode ser apenas conferência documental/administrativa e não reprodução criptograficamente comprovada.

## 6. Recursos determinísticos versus limites locais — A089-05

Fica estabelecida a separação entre:

### 6.1 Limites normativos determinísticos

Devem ser definidos no perfil versionado por unidades observáveis e independentes da estrutura de dados escolhida:
- bytes totais de entrada;
- profundidade máxima de containers;
- quantidade máxima de tokens e membros JSON;
- comprimento máximo de string em bytes e em valores escalares Unicode, quando ambos forem relevantes;
- quantidade máxima de chaves por objeto e agregada;
- total máximo de valores escalares/bytes de chaves retidos para detecção de duplicatas;
- dígitos máximos por racional e dimensões máximas da instância;
- número máximo de operações matemáticas abstratas, se houver uma definição algorítmica comum.

Esses limites são candidatos a perfil; valores numéricos, pontos de medição e fronteiras permanecem pendentes.

### 6.2 Proteções locais não interoperáveis

Tempo de parede, memória física disponível, instruções de máquina, chamadas internas de hash, rotações de árvore, cache e outras métricas dependentes de implementação/ambiente são proteções locais. Podem interromper uma execução com INDETERMINATE_RESOURCE_LIMIT, mas devem ser relatadas com a configuração local e não podem ser apresentadas como limites universais idênticos entre máquinas.

### 6.3 Comparação de chaves

A igualdade semântica continua sendo comparação exata da sequência de valores escalares Unicode após decodificação, sem normalização. O perfil limita quantidade e tamanho agregado de chaves, independentemente de hash/árvore/varredura.

Não se fixa neste caderno um contador de operações internas de comparação como métrica interoperável, porque sua contagem depende da estrutura escolhida. Caso o projeto deseje limite normativo de comparações, deverá primeiro especificar um algoritmo abstrato de comparação e uma contagem de custo reproduzível.

## 7. Precedência intraevento e primeira evidência — A089-06

Propõe-se a seguinte regra geral: o parser só pode consumir/aceitar um novo byte ou evento se o limite correspondente permitir; uma vez dentro da fronteira permitida, deve validar integralmente a evidência disponível antes de concluir um contador de recurso associado à conclusão daquele mesmo token/evento.

Ordem candidata por evento:

1. **Fronteira de recepção:** verificar se o próximo byte pode ser consumido sem exceder o limite bruto de entrada. Se não puder, parar sem inspecionar o byte seguinte.
2. **Validade do byte:** validar UTF-8 estrito para os bytes consumidos; sequência inválida já demonstrada resulta em REJECTED_MALFORMED.
3. **Sintaxe JSON:** processar a transição lexical/sintática disponível; erro já demonstrado resulta em REJECTED_MALFORMED.
4. **Decodificação de string:** validar escapes e sequência de valores escalares Unicode; surrogate inválido resulta em REJECTED_MALFORMED.
5. **Igualdade de chave:** quando uma chave de objeto estiver completamente decodificada e dentro dos limites que permitiram sua retenção/comparação, verificar duplicata exata; duplicata demonstrada resulta em REJECTED_MALFORMED.
6. **Contadores de evento concluído:** ao concluir token, membro ou container, atualizar o contador correspondente; se o limite for excedido e nenhuma falha malformada já tiver sido demonstrada, resultado INDETERMINATE_RESOURCE_LIMIT.
7. **Transição de fase:** somente após completar as validações exigidas na fase atual.

Se um limite de tamanho de string/chave for excedido antes que a string possa ser completamente decodificada ou comparada, interromper com INDETERMINATE_RESOURCE_LIMIT; não afirmar que não existe duplicata. Se uma falha sintática/UTF-8/escape já tiver sido demonstrada dentro dos bytes permitidos antes da fronteira impeditiva, prevalece REJECTED_MALFORMED.

Esta ordem é uma proposta de alto nível. Antes de congelamento, deve ser convertida em tabela de estados do parser com transições e exemplos de fronteira para todos os casos, especialmente quando dois contadores atingem o máximo no mesmo evento.

## 8. Matriz de resolução

| Achado | Resposta documental proposta | Situação |
|---|---|---|
| A089-01 | E0a valida prontidão local; E0b verifica compatibilidade depois de P1/P2 e antes da semântica específica. | Resolvido conceitualmente; schema externo esperado ainda requer regra. |
| A089-02 | Integridade administrativa separada de criptográfica; modos de pesquisa e produção explicitados. | Política de modo precisa de decisão formal. |
| A089-03 | Separação entre status de execução, veredito do pacote e resultado matemático. | Modelo de relatório proposto; integração de versão pendente. |
| A089-04 | NEW_EXECUTION e HISTORICAL_REPLAY com política para perfis retirados. | Regra documental proposta; identidade histórica ainda pendente. |
| A089-05 | Limites determinísticos separados de proteções locais dependentes da máquina. | Categorias definidas; valores e medição pendentes. |
| A089-06 | Ordem candidata de validação por evento e fronteira de consumo. | Proposta; tabela completa de transições/fixtures pendente. |

## 9. Pendências que impedem congelamento

1. Escolher formalmente política permissiva de pesquisa, política estrita de produção ou ambas com separação de modos.
2. Definir o formato do relatório que separa execução, veredito do pacote e resultado matemático, sem alterar silenciosamente o catálogo 072.
3. Decidir se haverá schema esperado por configuração externa e especificar sua autoridade.
4. Definir registro de perfis, mecanismo de identidade do conteúdo e preservação de versões históricas.
5. Definir valores, unidades, pontos de medição e comportamento de fronteira para limites determinísticos.
6. Formalizar máquina de estados do parser e precedência para eventos simultâneos.
7. Criar fixtures para E0a/E0b, schema suportado/não suportado, perfil retirado, replay histórico, falha de integridade, duplicatas e limites simultâneos.
8. Implementar e executar testes em verificadores independentes, fuzzing e comparação diferencial.

## 10. Estado real e próxima etapa

**Realizado:** revisão documental dos seis achados do Caderno 089; separação E0a/E0b; distinção entre integridade administrativa e criptográfica; separação conceitual entre execução, veredito e resultado matemático; modos NEW_EXECUTION/HISTORICAL_REPLAY; distinção entre limites normativos e proteções locais; e ordem candidata de validação intraevento.

**Não realizado:** aprovação do autor, congelamento, decisão final de política, registro concreto de perfis, digest, valores de limites, parser, fixtures executados, testes automatizados, fuzzing, benchmark, auditoria independente ou validação computacional.

**Conclusão:** o Caderno 090 é proposta de errata documental. Ele resolve conceitualmente circularidades e separações semânticas, mas conserva pendências operacionais que impedem implementação interoperável e congelamento. Fórmulas 001–122 e Cadernos 001–089 permanecem preservados; nenhuma fórmula principal foi criada, alterada ou renumerada.

**Próxima etapa:** Caderno Técnico Experimental 091 — revisão adversarial do Caderno 090.