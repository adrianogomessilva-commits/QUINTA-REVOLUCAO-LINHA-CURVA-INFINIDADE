# Caderno Técnico Experimental 093 — Revisão adversarial do Caderno 092

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão adversarial documental; não é auditoria independente, implementação ou validação computacional  
**Base examinada:** Cadernos 072, 084, 090, 091 e 092  
**Escopo:** prontidão ambiental, perfil de bootstrap, limites de recepção, parsing JSON, política de execução e reprodução histórica do verificador LP/Farkas candidato 0.1.x.

## 1. Objetivo e preservação

Esta revisão procura ambiguidades remanescentes e riscos de implementação divergente no Caderno 092. Não altera retroativamente os Cadernos 072–092. O catálogo de estados e a matriz matemática do Caderno 072 permanecem como referência; as Fórmulas 001–122 permanecem intactas.

A revisão é documental. Não foram executados parser, fixtures, testes automatizados, fuzzing, benchmark ou comparação entre implementações. Não se afirma validação computacional.

## 2. Achados

### A093-01 — P0/P1 dependem de limites de perfil antes de E0b, mas a compatibilidade do perfil só é verificada depois

O Caderno 092 posiciona P0 e P1 antes de P3/E0b e afirma que a recepção e o parsing obedecem a limites de recursos do perfil. Entretanto, E0a apenas seleciona e verifica administrativamente a legibilidade do perfil; E0b só verifica compatibilidade entre perfil e schema depois de P3.

**Risco:** o parser pode aplicar limites de um perfil que não corresponde ao schema recebido. Também não está definido se os limites necessários para reconhecer JSON/bootstrap são comuns a todos os schemas ou específicos de cada um.

**Correção requerida:** separar explicitamente um conjunto mínimo de limites de bootstrap/parser, aplicável antes de conhecer o schema, de limites semânticos específicos do schema, aplicáveis somente após E0b. O conjunto de bootstrap deve ter origem, versão, identidade, valores e política de atualização definidos independentemente do schema do pacote. Se não houver perfil de bootstrap válido, a execução não inicia ou fica bloqueada ambientalmente, sem veredito de pacote. E0b não pode retroativamente invalidar a segurança do parsing já realizado.

**Prioridade:** P0.

### A093-02 — E0a não congela a configuração efetivamente usada

E0a verifica disponibilidade do verificador, seleção/legibilidade administrativa do perfil, configuração e recursos mínimos. Não define se a seleção e os arquivos são imutáveis durante a execução, nem como impedir alteração entre E0a, P0 e E0b.

**Risco:** condição de corrida ou troca de perfil/configuração pode fazer a execução começar sob uma configuração e continuar sob outra. O relatório poderia registrar o perfil selecionado, mas não o efetivamente utilizado.

**Correção requerida:** E0a deve produzir um snapshot imutável de execução contendo identificadores e versões dos perfis, configuração efetiva, limites selecionados e identidade/build do verificador. A execução deve consumir esse snapshot, não reler silenciosamente caminhos mutáveis. Se algum componente mudar ou deixar de estar disponível, interromper sem emitir resultado matemático e registrar divergência ambiental. A identidade criptográfica continua não verificada até existir mecanismo aprovado; snapshot administrativo não é prova criptográfica.

**Prioridade:** P0.

### A093-03 — Tratamento do BOM UTF-8 não está definido

O Caderno 092 manda contar eventual BOM recebido no limite de bytes, mas não declara se o parser JSON o aceita, ignora ou rejeita. A contagem do BOM não determina sua validade sintática.

**Risco:** implementações podem aceitar documentos diferentes sob o mesmo schema e divergir na posição inicial/offset do JSON.

**Correção requerida:** escolher uma única regra normativa para a versão candidata. Proposta conservadora: BOM UTF-8 inicial não é parte da gramática JSON e deve resultar em REJECTED_MALFORMED; seus três bytes, quando presentes na mensagem entregue ao parser, contam no limite P0 e nos offsets brutos. BOM em qualquer outra posição permanece sujeito às regras de UTF-8/JSON e não recebe tratamento especial. Se o projeto preferir tolerar BOM inicial, isso precisa ser uma decisão explícita de versão, com fixtures e offsets definidos, nunca comportamento opcional por biblioteca.

**Prioridade:** P1.

### A093-04 — Precedência de limite versus erro malformado ainda depende de uma regra genérica

O Caderno 092 determina parar no primeiro evento terminal, mas não fecha o que constitui “evento” quando um buffer de entrada contém vários bytes, nem como classificar uma sequência inválida que só ficaria demonstrada após consumir bytes além do limite.

**Risco:** um parser que recebe blocos grandes pode inspecionar bytes além do limite enquanto outro interrompe no primeiro octeto excedente. Os dois podem classificar a mesma entrada de forma diferente.

**Correção requerida:** definir offset bruto zero-based e processamento lógico sequencial. O parser só pode inspecionar bytes com offset menor que o limite inclusivo de bytes aceitos. Se a entrada terminar ou o limite for atingido antes de a evidência de malformação estar completa, o resultado é INDETERMINATE_RESOURCE_LIMIT quando o limite impediu a conclusão; não se pode inferir erro posterior. Se a falha já estiver demonstrada usando apenas bytes aceitos, REJECTED_MALFORMED prevalece. O tamanho do bloco de I/O não pode alterar a classificação. Registrar último offset consumido e primeiro offset não aceito, sem ler semanticamente o conteúdo além da fronteira.

**Prioridade:** P0.

### A093-05 — Igualdade de chaves Unicode precisa declarar o que acontece com formas visualmente equivalentes

O Caderno 092 adota comparação exata de sequência de valores escalares Unicode, sem normalização. Isso é coerente com o Caderno 084, mas a consequência operacional não está explicitada para duas chaves canonicamente equivalentes em Unicode, porém codificadas por sequências distintas.

**Risco:** operadores podem presumir que formas visualmente iguais ou equivalentes por normalização são duplicatas, enquanto implementações conformes as tratam como diferentes.

**Correção requerida:** declarar que, nesta versão candidata, somente sequências idênticas de valores escalares após decodificação são duplicatas. Não aplicar NFC, NFD, case folding, remoção de caracteres invisíveis ou comparação visual. Duas sequências distintas permanecem distintas para a regra de duplicatas, ainda que pareçam iguais. Se essa escolha não for adequada ao domínio, alterar por nova versão e definir normalização formal, Unicode version e testes. Não misturar política de chaves JSON com gramática ASCII de identificadores semânticos.

**Prioridade:** P1.

### A093-06 — Contagem de bytes “oferecidos” versus bytes aceitos não está operacionalmente fechada

O Caderno 092 pede quantidade total oferecida, aceita e primeiro octeto não aceito, mas não define como tratar um bloco de I/O que entrega de uma só vez mais bytes do que o limite restante.

**Risco:** a contagem de bytes pode depender do tamanho dos buffers, e a memória pode ser alocada para dados que não poderiam ser aceitos.

**Correção requerida:** separar:
- offset lógico do documento, contado byte a byte;
- bytes aceitos pelo parser, limitados ao máximo;
- bytes presentes em um bloco de transporte, que não autorizam inspeção além do limite;
- bytes excedentes descartados sem interpretação, sem incorporá-los ao documento analisado.

O parser deve limitar a leitura/cópia ao orçamento restante antes de armazenar o bloco. O primeiro byte cujo offset excederia o máximo marca a fronteira. A forma de descartar o restante do bloco ou encerrar o fluxo é decisão de transporte, mas não pode alterar o veredito. O relatório externo registra apenas contagens e offsets necessários, não conteúdo sensível.

**Prioridade:** P0.

### A093-07 — Política de perfil de bootstrap e perfil semântico ainda não separa identidade de autoridade

Mesmo com perfis separados, o Caderno 092 não define quem pode publicar, selecionar, retirar ou atualizar o perfil de bootstrap e o perfil específico do schema.

**Risco:** um perfil administrativamente legível, mas alterado ou escolhido por fonte não autorizada, pode definir limites permissivos ou incompatíveis. O problema não se resolve apenas com snapshot.

**Correção requerida:** especificar governança documental dos perfis: autoridade responsável, canal de distribuição, identificador/versionamento imutável, política de retirada, histórico e procedimento de aprovação. Até existir autenticação/integridade implementada, a origem permanece declarada, não comprovada. O modo de pesquisa deve exibir essa limitação; o modo de produção deve permanecer bloqueado se a política estrita exigir prova ainda inexistente. Não inventar uma autoridade externa ou mecanismo criptográfico.

**Prioridade:** P0.

### A093-08 — Reprodução histórica não distingue o pacote recebido do fluxo efetivamente consumido

O Caderno 092 exige pacote original byte a byte para reprodução de execução, mas não define se isso significa o fluxo completo originalmente recebido, somente o prefixo aceito, ou a mensagem após remoção de framing de transporte.

**Risco:** uma reprodução pode usar bytes normalizados ou truncados e ainda ser descrita como fiel, embora a fronteira de recepção e a condição terminal original tenham sido diferentes.

**Correção requerida:** preservar separadamente, quando legal e tecnicamente possível: (a) mensagem bruta entregue à fronteira do parser; (b) prefixo efetivamente aceito/consumido; (c) metadados de transporte/framing relevantes; (d) offset e motivo de interrupção; (e) snapshot de perfil/configuração. Se o fluxo completo não foi capturado, não declarar reprodução byte a byte; limitar a afirmação à reprodução do prefixo ou reprodução matemática, conforme os artefatos disponíveis. A preservação de dados deve respeitar minimização e proteção de conteúdo sensível.

**Prioridade:** P1.

## 3. Matriz de prioridade

| Achado | Prioridade | Consequência |
|---|---|---|
| A093-01 | P0 | Limites de bootstrap e semânticos precisam ser separados antes de implementar P0/P1. |
| A093-02 | P0 | Configuração deve ser congelada por execução. |
| A093-03 | P1 | Regra de BOM deve ser única e testável. |
| A093-04 | P0 | Precedência e offsets devem independer de buffers de I/O. |
| A093-05 | P1 | Igualdade Unicode precisa ter consequência explícita. |
| A093-06 | P0 | Fronteira de bytes e buffers precisam ser determinísticos. |
| A093-07 | P0 | Governança e autoridade dos perfis permanecem abertas. |
| A093-08 | P1 | Proveniência histórica precisa preservar fluxo e fronteiras. |

## 4. Verificações de consistência

1. A separação E0a/E0b do Caderno 090 e a ordem do Caderno 092 foram mantidas; o achado A093-01 identifica dependência adicional de limites de bootstrap antes de E0b.
2. A regra de chaves duplicadas após decodificação e sem normalização é consistente com o Caderno 084; A093-05 explicita a consequência para sequências Unicode distintas.
3. A contagem de bytes do Caderno 092 foi refinada conceitualmente, sem alterar a unidade octeto.
4. As condições matemáticas e os quatro pares claim/certificate do Caderno 072 não foram alterados nem recalculados.
5. Nenhum novo estado do catálogo matemático 072 foi criado.

Estas são verificações documentais, não testes de implementação.

## 5. Pendências bloqueadoras

1. Definir perfil mínimo de bootstrap independente de schema e seus valores de recursos.
2. Definir snapshot imutável de execução e regras para mudanças durante o processamento.
3. Aprovar regra única de BOM.
4. Formalizar máquina de parsing byte a byte, offsets e precedência independente de buffers.
5. Fixar semântica de igualdade Unicode e versão de referência.
6. Definir contagem de bytes oferecidos/aceitos e descarte de excedentes.
7. Definir governança, autoridade e ciclo de vida dos perfis.
8. Definir artefatos de fluxo necessários para reprodução histórica.
9. Criar fixtures e executar testes em implementações independentes antes de qualquer declaração de conformidade.

## 6. Estado real e conclusão

**Realizado:** revisão adversarial documental; oito achados registrados, cinco P0 e três P1; comparação com os Cadernos 072, 084, 090–092; preservação das condições matemáticas e do catálogo de estados.

**Não realizado:** implementação, parser, fixtures executados, testes automatizados, fuzzing, benchmark, comparação diferencial, validação computacional, auditoria independente, aprovação do autor ou congelamento.

**Conclusão:** o Caderno 092 melhora a organização das fases e das fronteiras conceituais, mas ainda não fecha a origem dos limites de bootstrap, o congelamento da configuração, o tratamento do BOM, a precedência byte a byte, a semântica Unicode, a contagem de buffers, a governança dos perfis e a proveniência do fluxo histórico. O contrato permanece documental e não implementável de forma interoperável.

**Próxima etapa:** Caderno Técnico Experimental 094 — errata controlada para resolução dos achados A093-01 a A093-08.
