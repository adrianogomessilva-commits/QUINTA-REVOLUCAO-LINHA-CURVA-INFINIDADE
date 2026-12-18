# Caderno Técnico Experimental 092 — Errata controlada para correção dos achados 091

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 074, 080, 082, 084 e 086–091  
**Escopo:** sequência de fases, estados de relatório, política de pesquisa, reprodução histórica, recursos e parsing LP/Farkas candidato 0.1.x.

## 1. Objetivo e preservação

Esta errata responde documentalmente aos achados A091-01 a A091-08. Não altera retroativamente os Cadernos 072–091. O catálogo de estados e a matriz matemática do Caderno 072 permanecem como referência; as Fórmulas 001–122 permanecem intactas.

As decisões deste documento são propostas de especificação. Não houve parser, fixtures executados, testes automatizados, fuzzing, benchmark, implementação ou validação computacional. A errata não autoriza congelamento.

## 2. Sequência normativa de fases — A091-01

A ordem fica explicitada sem sobreposição:

| Ordem | Fase | Escopo permitido | Condição de parada |
|---|---|---|---|
| 0 | E0a | Prontidão local independente do pacote: disponibilidade do verificador, seleção/legibilidade administrativa do perfil, configuração e recursos mínimos para iniciar. Não consome bytes do pacote. | Falha: execução não iniciada; nenhuma fase P0–P12 e nenhum veredito do pacote. |
| 1 | P0 | Recepção limitada por bytes brutos, conforme perfil de recursos. | Limite impeditivo: INDETERMINATE_RESOURCE_LIMIT, se o contrato 072 e a matriz de precedência permitirem classificar a interrupção. |
| 2 | P1 | Parsing lexical/sintático incremental de JSON completo, UTF-8 estrito, escapes, valores escalares Unicode e detecção global de chaves duplicadas. | Falha demonstrada de UTF-8/JSON/escape/duplicata: REJECTED_MALFORMED; limite impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| 3 | P2 | Confirmar raiz objeto e localizar os campos bootstrap no nível raiz. | Raiz ou caminho obrigatório inválido/ausente: REJECTED_MALFORMED. |
| 4 | P3 | Validar gramática lexical de schema_id/schema_version e consultar catálogo de schemas suportados. | Forma inválida: REJECTED_MALFORMED; par válido mas não suportado: REJECTED_UNSUPPORTED_SCOPE. |
| 5 | E0b | Somente após P3 identificar schema suportado: comparar schema e versão com perfil/verificador locais. Não reinterpreta fases anteriores. | Incompatibilidade ambiental: bloqueio de execução, sem novo código de veredito e sem resultado matemático. |
| 6 | P4–P12 | Validar semântica específica do schema, estrutura, racionais, dimensões, claims, integrity e matemática, conforme contrato vigente. | Usar exclusivamente estados e precedência documentados no Caderno 072 e erratas compatíveis. |

Regras de precedência:
- E0a falha antes de qualquer leitura do pacote.
- P0–P3 são executadas somente após E0a.
- E0b só é avaliada após conclusão positiva de P3 para schema suportado.
- Se P0–P3 produzirem estado terminal, E0b não executa.
- E0b não converte erro estrutural em ambiental nem converte schema não suportado em bloqueio de perfil.
- P4–P12 não executam após bloqueio E0b.
- O relatório pode registrar fases não executadas, mas isso não cria estados de pacote.

## 3. Estados de execução fora do catálogo matemático — A091-02 e A091-07

Até a aprovação de um schema externo de relatório, os estados de execução permanecem metadados administrativos, não normativos e fora do envelope matemático LP/Farkas. Não se adicionam valores ao catálogo 072.

Vocabulário descritivo provisório, sem força de enumeração interoperável:
- execução não iniciada;
- execução bloqueada por condição ambiental;
- execução concluída até uma fase identificada;
- execução interrompida por limite de recurso.

Essas expressões não são novos códigos do pacote. Em particular, INDETERMINATE_RESOURCE_LIMIT continua sendo o estado do catálogo 072 quando e somente quando a precedência normativa o atribuir ao processamento do pacote; não se reutiliza o mesmo literal como novo estado matemático para E0a/E0b.

Um futuro relatório deverá versionar separadamente:
1. status administrativo da execução;
2. fase alcançada e fases não executadas;
3. veredito do pacote, preenchido somente com um estado permitido pelo catálogo 072 quando efetivamente produzido;
4. resultado matemático, preenchido somente após a verificação matemática aplicável;
5. proveniência e limitações.

Ausência de veredito deve ser representada por ausência/indicação externa de não avaliação, nunca por novo valor inserido no catálogo 072. A matriz única de conformidade deverá mapear fase, condição, pacote lido, código permitido, existência de resultado matemático e metadado administrativo. Até que essa matriz esteja completa, nenhuma implementação pode alegar conformidade integral.

## 4. Política de perfil e uso de pesquisa — A091-03

Esta errata não escolhe pelo autor entre política permissiva e estrita. Registra os limites mínimos caso a política permissiva seja posteriormente aprovada:

- uso restrito a pesquisa controlada, não operacional;
- proibição de uso como certificação de produção, prova de autenticidade, atestado de integridade criptográfica ou garantia de reprodutibilidade forte;
- registro externo do ID/versão declarados do perfil, origem e método de recuperação administrativa, versão/build do verificador, configuração, data/hora e ambiente relevante;
- indicação visível de que a integridade criptográfica do perfil não foi verificada;
- proibição de promover o resultado a produção sem reexecução sob política estrita e perfil cuja identidade tenha sido verificada por mecanismo aprovado.

A política estrita exige mecanismo de identidade/integridade aprovado e implementado antes de iniciar execução de produção. Conferência administrativa não substitui digest, assinatura ou autenticação. Nenhuma destas propostas demonstra segurança por si só. A decisão formal permanece pendente.

## 5. Níveis de exame histórico — A091-04

Os termos ficam separados:

### 5.1 Inspeção documental histórica

Consulta de relatórios, perfil e artefatos preservados. Não executa novamente o verificador e não afirma reprodução do resultado.

### 5.2 Reprodução matemática

Recalcula as condições matemáticas sobre a mesma instância e certificado, registrando dados de entrada, convenção, aritmética, algoritmo e implementação usados. Pode confirmar a mesma conclusão matemática, mas não prova que a execução original foi reproduzida nem que a saída byte a byte será idêntica.

### 5.3 Reprodução de execução

Para ser declarada fiel, exige preservação e identidade verificável de:
- pacote original byte a byte;
- perfil completo e sua identidade;
- versão e build exatos do verificador;
- configuração efetiva;
- dependências e versões;
- dados externos utilizados;
- runtime, sistema e ambiente relevantes;
- procedimento determinístico de execução;
- especificação dos campos de saída determinísticos e tratamento de metadados variáveis.

Se qualquer elemento necessário estiver ausente ou divergente, classificar apenas como reprodução parcial ou inspeção documental, conforme o que efetivamente ocorreu. Coincidência de veredito não equivale a identidade de execução. Perfis retirados podem ser consultados historicamente, sem autorização para nova decisão operacional.

## 6. Limites de recursos e bytes de entrada — A091-05

A ausência de valores numéricos impede declarar o perfil completo e impede alegar interoperabilidade de limites. Permanecem pendentes: valores máximos, fronteiras, algoritmo de medição e versão do perfil.

Para o contador de entrada, propõe-se:
- unidade: octeto de 8 bits;
- contar todos os octetos que compõem o documento recebido pelo parser, incluindo whitespace e eventual BOM recebido;
- não incluir bytes de transporte externo que não integrem a mensagem entregue ao parser;
- registrar separadamente quantidade total oferecida, quantidade aceita e posição do primeiro octeto não aceito;
- limite inclusivo: o octeto que faria o total exceder o máximo não é aceito nem interpretado;
- não continuar lendo após a interrupção terminal apenas para procurar erros posteriores.

A fronteira exata do fluxo/mensagem e a forma de contabilizar leituras parciais devem ser fixadas no perfil versionado. Para limites de operações matemáticas, há duas opções ainda não decididas: definir algoritmo abstrato e contagem determinística comum, ou declarar o orçamento como proteção local não interoperável. Não inventar valores nem apresentar proteções locais como limites universais.

## 7. Parsing, escapes, Unicode e duplicatas — A091-06

P1 é uma máquina de estados incremental única, não uma série de passes independentes sobre um JSON já aceito. A sequência de dependências proposta:

1. Antes de aceitar cada octeto, verificar a fronteira P0.
2. Validar UTF-8 estrito dos octetos consumidos.
3. Reconhecer gramática JSON e escapes durante a análise lexical/sintática.
4. Decodificar strings para sequências de valores escalares Unicode; rejeitar escapes inválidos, surrogate isolado e sequência inválida.
5. Quando o nome de uma chave estiver completamente decodificado, compará-lo com as chaves anteriores do mesmo objeto por igualdade exata de sequência de valores escalares; não normalizar Unicode.
6. Só depois da conclusão da chave atualizar contadores de chave/membro e avançar o estado do objeto.
7. Encerrar no primeiro evento terminal conforme a tabela de precedência aprovada.

Chaves duplicadas são proibidas globalmente, em todos os objetos, conforme Caderno 084. Grafias escapadas diferentes que decodifiquem para a mesma sequência são duplicatas. Não se declara ausência de duplicata se a chave não pôde ser integralmente decodificada ou comparada.

O perfil deve limitar, com valores explícitos, quantidade de chaves por objeto, quantidade agregada, comprimento de chave e retenção agregada em bytes/valores escalares. Se o orçamento impedir a conclusão da comparação, interromper como indeterminação de recurso, sem afirmar que a entrada não contém duplicata.

A tabela completa de transições, offsets, eventos simultâneos e primeira evidência continua pendente. Esta seção não substitui fixtures de fronteira nem testes de conformidade.

## 8. Preservação do contrato matemático — A091-08

Nenhuma condição matemática ou nome de estado positivo é alterado. Permanecem:
- primal: (Az=b) e (z\geq0);
- dual: (A^{\mathsf T}y\leq c), com (y) livre em sinal;
- bound: primal e dual viáveis, (L=b^{\mathsf T}y), (U=c^{\mathsf T}z), (L\leq U);
- optimalidade exata: primal e dual viáveis e (L=U);
- Farkas: (A^{\mathsf T}y\geq0) e (b^{\mathsf T}y<0).

Os quatro pares claim/certificate, statement_version e estados positivos permanecem exatamente os do Caderno 072. Para PRIMAL_FEASIBILITY, dual_y é validado lexical, estrutural e dimensionalmente, mas não recebe teste de viabilidade dual nem sustenta conclusão dual. Execução concluída não equivale a resultado matemático positivo.

## 9. Matriz de resolução dos achados

| Achado | Resposta proposta | Estado |
|---|---|---|
| A091-01 | Sequência E0a, P0–P3, E0b e P4–P12 sem sobreposição. | Resolvido documentalmente; máquina de estados a testar. |
| A091-02 | Status de execução externos, sem ampliar catálogo 072. | Resolvido conceitualmente; schema de relatório pendente. |
| A091-03 | Restrições mínimas para eventual modo permissivo; decisão do autor preservada. | Parcial; política final pendente. |
| A091-04 | Três níveis: inspeção, reprodução matemática e reprodução de execução. | Resolvido conceitualmente; artefatos e testes pendentes. |
| A091-05 | Unidade e fronteira de bytes esclarecidas; valores e algoritmo de operações pendentes. | Parcial; perfil incompleto. |
| A091-06 | Parsing incremental unificado e comparação após decodificação integral de chave. | Resolvido conceitualmente; tabela de transições/limites pendente. |
| A091-07 | Proibida ampliação do catálogo; exige matriz única antes de congelar. | Parcial; matriz completa pendente. |
| A091-08 | Condições matemáticas e vínculo claim/resultado preservados. | Conferência documental; sem execução. |

## 10. Pendências que impedem congelamento

1. Decisão formal sobre política permissiva, estrita ou ambas em modos separados.
2. Schema externo versionado de relatório e matriz completa fase/estado.
3. Perfil de recursos com valores numéricos, limites inclusivos e fronteiras.
4. Algoritmo abstrato de custo matemático ou classificação como proteção local.
5. Máquina de estados completa do parser, offsets e precedência para eventos simultâneos.
6. Orçamento de memória e algoritmo de retenção/comparação de chaves.
7. Registro de perfis e mecanismo aprovado de identidade/integridade.
8. Fixtures de todos os casos e fronteiras; implementação independente e testes.
9. Aprovação explícita do autor e revisão independente antes de congelamento.

## 11. Estado real e conclusão

**Realizado:** resposta documental proposta aos oito achados A091; ordem de fases esclarecida; estados de execução mantidos fora do catálogo matemático; níveis de exame histórico separados; unidade de entrada explicitada; parsing e duplicatas organizados como máquina incremental; contrato matemático LP/Farkas preservado.

**Não realizado:** decisão final de política, schema de relatório, valores de recursos, máquina de estados completa, implementação, parser, fixtures executados, testes automatizados, fuzzing, benchmark, reprodução histórica, validação computacional, auditoria independente, aprovação ou congelamento.

**Conclusão:** o Caderno 092 é proposta de errata documental. Resolve conceitualmente parte das ambiguidades do Caderno 091, mas conserva bloqueadores explícitos para implementação interoperável e congelamento. Fórmulas 001–122 e Cadernos 001–091 permanecem preservados; nenhuma fórmula principal foi criada, alterada ou renumerada.

**Próxima etapa:** Caderno Técnico Experimental 093 — revisão adversarial do Caderno 092.
