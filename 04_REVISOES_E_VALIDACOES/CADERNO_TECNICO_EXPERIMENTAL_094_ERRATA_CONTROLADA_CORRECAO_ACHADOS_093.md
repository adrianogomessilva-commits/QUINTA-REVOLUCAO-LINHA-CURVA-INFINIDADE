# Caderno Técnico Experimental 094 — Errata controlada para correção dos achados 093

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 084, 090–093  
**Escopo:** perfil de bootstrap, snapshot de execução, BOM UTF-8, fronteira byte a byte, igualdade Unicode, governança de perfis e reprodução histórica LP/Farkas candidato 0.1.x.

## 1. Objetivo e preservação

Esta errata responde documentalmente aos oito achados A093-01 a A093-08. Não altera retroativamente os Cadernos 072–093. O catálogo de estados e as condições matemáticas do Caderno 072 permanecem inalterados. Fórmulas 001–122 permanecem intactas.

As decisões abaixo são propostas. Não houve implementação, parser, fixtures executados, testes automatizados, fuzzing, benchmark, comparação diferencial ou validação computacional. Este documento não autoriza congelamento.

## 2. Separação dos perfis de bootstrap e de schema — A093-01

Propõem-se duas camadas distintas de configuração:

### 2.1 Perfil de bootstrap/parser

É selecionado em E0a e contém somente parâmetros necessários para receber e analisar genericamente a mensagem antes de conhecer o schema:
- limite bruto de entrada;
- política de UTF-8 e BOM;
- profundidade e tokens JSON;
- limites genéricos de strings/chaves e retenção para duplicatas;
- regras genéricas de parsing e offsets;
- versão do próprio perfil de bootstrap.

Esse perfil não pode conter limites dimensionais ou regras semânticas exclusivas de uma classe LP/Farkas. Seus valores e identidade precisam ser definidos independentemente do schema do pacote. Sem perfil de bootstrap disponível e legível, E0a não inicia o processamento.

### 2.2 Perfil semântico do schema

Contém somente limites e regras específicos de um schema suportado, por exemplo dimensões LP, tamanho de vetores, dígitos de racionais e orçamento matemático, conforme futura especificação. Só pode ser selecionado/validado em E0b, após P3 identificar um par schema_id/schema_version suportado.

### 2.3 Regra de não retroatividade

P0–P3 usam exclusivamente o perfil genérico de bootstrap. E0b confirma a compatibilidade do perfil semântico com o schema identificado. A incompatibilidade em E0b bloqueia P4–P12, mas não reclassifica retroativamente P0–P3. A execução deve registrar que o bootstrap foi concluído e a semântica do pacote não foi avaliada.

A identidade criptográfica de qualquer perfil continua não comprovada até mecanismo aprovado e implementado. A separação de perfis resolve dependência de ordem, não autentica sua origem.

## 3. Snapshot imutável de execução — A093-02

E0a deve construir um snapshot lógico de execução que fixe:
- identidade declarada e versão do perfil de bootstrap;
- identidade declarada e versão do perfil semântico selecionado, se houver;
- valores efetivos de todos os limites carregados;
- modo/política de execução;
- identidade declarada, versão e build do verificador;
- configuração efetiva relevante;
- referências de ambiente e dependências relevantes.

P0–P12 devem consumir os valores desse snapshot, sem reler silenciosamente arquivos ou caminhos mutáveis. Se uma dependência necessária mudar, ficar indisponível ou divergir do snapshot durante a execução, interromper sem produzir resultado matemático e registrar a divergência no relatório externo.

O snapshot é uma fotografia administrativa da configuração, não uma assinatura nem prova criptográfica de integridade. A forma serializada, o digest e a autenticação permanecem pendentes. Se o snapshot não puder ser criado de forma consistente, E0a não inicia a execução.

## 4. Regra candidata para BOM UTF-8 — A093-03

Para a versão candidata 0.1.x, propõe-se a regra única:

- BOM UTF-8 inicial (bytes EF BB BF) é rejeitado como REJECTED_MALFORMED; não é removido nem ignorado.
- Os bytes do BOM, se entregues na mensagem ao parser, contam no limite P0.
- Os offsets brutos contam a partir do primeiro octeto recebido, começando em zero.
- BOM em posição posterior não recebe tratamento especial e será avaliado como conteúdo conforme UTF-8/JSON; se incompatível com a gramática JSON, resulta em REJECTED_MALFORMED.

Esta é uma escolha de contrato proposta, não uma afirmação de que todas as bibliotecas JSON adotam o mesmo comportamento. Uma política diferente exigirá revisão de versão e fixtures próprios.

## 5. Fronteira de recepção, offsets e precedência — A093-04 e A093-06

### 5.1 Unidade e offsets

A unidade é o octeto de 8 bits. O offset bruto é zero-based em relação ao primeiro octeto da mensagem entregue à fronteira do parser. O limite máximo B é inclusivo: somente offsets de 0 até B−1 podem ser aceitos quando B representa o máximo de bytes aceitos.

- bytes_accepted: quantidade de octetos efetivamente aceitos/consumidos, sempre ≤ B.
- first_unaccepted_offset: B, quando existir ao menos um octeto além do limite.
- transport_chunk_size: metadado de transporte, não altera a semântica do parser.
- bytes_discarded_after_boundary: bytes excedentes que não foram interpretados; sua contagem só é registrada se conhecida sem consumir/armazenar conteúdo excedente.

### 5.2 Blocos de I/O

Se um bloco de transporte contiver mais octetos do que o orçamento restante, o parser só pode copiar/inspecionar o prefixo permitido. O restante não pode ser analisado, decodificado ou usado para inferir erro. O transporte pode descartar o restante do bloco ou encerrar a leitura, mas a classificação não pode depender do tamanho do bloco.

### 5.3 Regra de precedência

1. Verificar a fronteira antes de aceitar cada próximo octeto.
2. Não inspecionar octeto cujo offset seja igual ou superior ao limite máximo B.
3. Dentro dos bytes aceitos, validar UTF-8, JSON, escapes e chaves conforme P1.
4. Se erro já estiver demonstrado apenas com bytes aceitos, classificar REJECTED_MALFORMED.
5. Se a fronteira for alcançada antes de a evidência de erro estar completa, classificar INDETERMINATE_RESOURCE_LIMIT, quando o contrato 072 atribuir esse estado à interrupção.
6. Não inferir erro com base em bytes não aceitos.

A tabela completa de eventos simultâneos ainda deve especificar a precedência entre limites de string, profundidade, tokens, retenção de chaves e bytes. A regra acima fecha apenas a fronteira de recepção e não substitui a máquina de estados completa.

## 6. Igualdade Unicode de chaves — A093-05

Para a versão candidata, duas chaves são duplicadas somente quando suas sequências de valores escalares Unicode, após decodificação JSON válida, forem exatamente idênticas.

Não aplicar NFC ou NFD, case folding, comparação visual, remoção de caracteres invisíveis, normalização de espaços ou equivalência por grafia/aparência. Portanto, sequências distintas permanecem distintas para a regra de duplicatas, mesmo que possam parecer iguais ou ser canonicamente equivalentes em Unicode. Escapes JSON diferentes que decodifiquem para a mesma sequência exata são duplicatas.

A política de normalização, caso futuramente desejada, exigirá nova versão, versão Unicode de referência, algoritmo normativo e fixtures. Identificadores do contrato que tenham gramática ASCII continuam sujeitos a essa gramática específica; não se deve inferir a política de chaves JSON a partir dela.

## 7. Governança e ciclo de vida dos perfis — A093-07

Antes de congelamento, o projeto deverá documentar, sem presumir autoridade externa:
- entidade ou papel autorizado a propor e aprovar perfis;
- processo de revisão e publicação;
- identificador e versão imutáveis;
- canal e procedimento de distribuição;
- política de retirada e substituição;
- preservação de versões históricas;
- procedimento de recuperação e registro de divergências;
- mecanismo de autenticação/integridade, quando aprovado e implementado.

Enquanto o mecanismo criptográfico não existir, a origem e a integridade permanecem declaradas/administrativamente conferidas, não comprovadas. Um perfil legível não é necessariamente autorizado. Um perfil selecionado não é necessariamente íntegro. O modo de pesquisa, se aprovado, deve expor essas limitações; o modo de produção deve obedecer à política estrita que vier a ser aprovada.

Esta errata não nomeia uma entidade responsável nem escolhe a política final em nome do autor.

## 8. Proveniência do fluxo e reprodução histórica — A093-08

Para uma reprodução de execução, o registro deverá distinguir, quando disponíveis:
1. mensagem bruta entregue à fronteira do parser;
2. prefixo efetivamente aceito/consumido;
3. metadados de framing/transporte que afetem a definição da mensagem;
4. offset final consumido e primeiro offset não aceito;
5. motivo/fase da interrupção;
6. snapshot de perfil/configuração;
7. versão/build do verificador e ambiente relevante.

Se a mensagem bruta completa não foi preservada, não declarar reprodução byte a byte fiel. Pode-se declarar reprodução do prefixo preservado, reprodução matemática sobre os dados recuperados ou inspeção documental, conforme o procedimento efetivamente realizado.

A preservação de conteúdo bruto deve obedecer à minimização de dados, controle de acesso e proteção de conteúdo sensível. O relatório pode registrar hashes ou referências somente quando o mecanismo e a cobertura desses hashes estiverem formalmente definidos; não inventar digest nem tratá-lo como prova antes de implementação.

## 9. Matriz de resolução dos achados

| Achado | Resposta proposta | Estado |
|---|---|---|
| A093-01 | Perfis de bootstrap e semântico separados; P0–P3 usam somente bootstrap. | Resolvido conceitualmente; valores e identidade pendentes. |
| A093-02 | Snapshot lógico fixo em E0a, consumido até o fim. | Resolvido conceitualmente; serialização/integridade pendentes. |
| A093-03 | BOM inicial rejeitado; bytes e offsets contabilizados. | Decisão documental proposta; requer aprovação e fixtures. |
| A093-04 | Offset zero-based e limite inclusivo; não inspecionar além da fronteira. | Resolvido conceitualmente; máquina completa pendente. |
| A093-05 | Igualdade exata de escalares Unicode, sem normalização. | Esclarecido; requer fixtures Unicode. |
| A093-06 | Blocos de I/O não alteram classificação; excedente não é interpretado. | Resolvido conceitualmente; integração de transporte pendente. |
| A093-07 | Governança e ciclo de vida documentados como requisitos. | Parcial; autoridade e política final pendentes. |
| A093-08 | Fluxo bruto, prefixo aceito e metadados de transporte separados. | Resolvido conceitualmente; retenção e relatório pendentes. |

## 10. Pendências antes de congelamento

1. Aprovação explícita da regra de BOM.
2. Definição dos valores e identidade do perfil de bootstrap.
3. Definição dos valores do perfil semântico LP/Farkas.
4. Snapshot serializado, política de integridade e controle de alteração.
5. Governança, autoridade e ciclo de vida dos perfis.
6. Máquina de estados completa e precedência para todos os limites simultâneos.
7. Definição de captura, retenção e proteção do fluxo bruto.
8. Fixtures para BOM, limites de bytes, buffers de tamanhos distintos, Unicode, duplicatas escapadas, mudanças de configuração e perfis incompatíveis.
9. Implementação e testes independentes, fuzzing e comparação diferencial.
10. Aprovação do autor e revisão independente antes de congelamento.

## 11. Estado real e conclusão

**Realizado:** resposta documental proposta aos oito achados A093; separação de perfil de bootstrap e perfil semântico; snapshot lógico de execução; regra candidata de BOM; fronteira de bytes e offsets; igualdade Unicode; requisitos de governança; e distinção entre mensagem bruta e prefixo consumido.

**Não realizado:** aprovação do autor, valores de perfis, mecanismo criptográfico, snapshot serializado, governança final, parser, fixtures executados, testes automatizados, fuzzing, benchmark, comparação diferencial, reprodução histórica, validação computacional, auditoria independente ou congelamento.

**Conclusão:** o Caderno 094 é proposta de errata documental. Reduz ambiguidades de ordem, fronteira e proveniência, mas mantém explícitos os bloqueadores de valores, governança, implementação e testes. Fórmulas 001–122 e Cadernos 001–093 permanecem preservados; nenhuma fórmula principal foi criada, alterada ou renumerada.

**Próxima etapa:** Caderno Técnico Experimental 095 — revisão adversarial do Caderno 094.
