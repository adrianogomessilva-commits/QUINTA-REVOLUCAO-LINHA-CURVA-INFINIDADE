# Caderno Técnico Experimental 099 — Revisão adversarial do Caderno 098

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão adversarial documental; não é implementação, auditoria independente ou validação computacional  
**Base:** Cadernos 072, 084, 090–098

## 1. Objetivo e método

Esta revisão procura falhas nas próprias soluções propostas pelo Caderno 098. O confronto é documental e orientado a casos-limite. Não foram executados parser, adaptador de transporte, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial ou auditoria independente.

Os achados indicam ambiguidades de especificação, não defeitos observados em software. Cadernos 001–098, Fórmulas 001–122 e condições matemáticas LP/Farkas permanecem preservados.

## 2. Achados adversariais

### A099-01 — O adaptador pode declarar END_OF_MESSAGE sem provar completude da unidade

E098-01/02 atribui ao adaptador a emissão de END_OF_MESSAGE, mas não define como esse evento é vinculado a uma delimitação real e não adulterada. Um adaptador incorreto ou comprometido poderia emitir o evento após um prefixo e fazer o parser aceitar mensagem truncada como completa.

**Casos-limite:** comprimento externo N, entrega N−1 e evento final; frame truncado com marcador de fim; adaptador recebe EOF e converte automaticamente em END_OF_MESSAGE; múltiplas mensagens concatenadas sem delimitador inequívoco.

**Risco:** o nome do evento passa a ser tratado como prova de completude, embora seja apenas uma declaração do componente.

**Correção requerida:** definir contrato de confiança do adaptador, pré-condições de END_OF_MESSAGE e vínculo entre identidade da unidade, comprimento, sequência de bytes e marcador terminal. Diferenciar evento observado de evento validado. Até existir especificação de framing, END_OF_MESSAGE é metadado fornecido por componente, não prova criptográfica ou independente.

**Prioridade:** P0.

### A099-02 — Comprimento maior que B e erro sintático no prefixo continuam sem precedência definida

E098-01 informa que comprimento enquadrado maior que B impede validação integral, enquanto E098-08 deixa em aberto se isso prevalece sobre erro sintático já demonstrado nos primeiros B bytes.

**Caso-limite:** framing confiável declara B+1; dentro dos primeiros bytes aceitos existe token inválido demonstrável. Uma implementação reporta malformação; outra reporta limite/framing.

**Risco:** resultado divergente para a mesma unidade e relatório.

**Correção requerida:** escolher uma regra normativa única. Separar pelo menos: (a) validade do prefixo observado; (b) completude da unidade; (c) conformidade ao orçamento; (d) veredito final do pacote. Não converter uma evidência parcial em resultado final sem regra. A tabela do Caderno 072 deve ser atualizada por errata formal, não por interpretação local.

**Prioridade:** P0.

### A099-03 — Eventos simultâneos e ordenação de chunks não possuem semântica temporal estável

A interface MESSAGE_DATA/END_OF_MESSAGE não determina se os eventos podem ser emitidos juntos, reordenados, repetidos ou entregues em buffers diferentes. Duas implementações podem receber os mesmos bytes em blocos diferentes e observar eventos terminais em momentos diferentes.

**Casos-limite:** MESSAGE_DATA(B bytes) e END_OF_MESSAGE no mesmo callback; END_OF_MESSAGE duplicado; dados após END_OF_MESSAGE; evento terminal antes do último chunk; chunks vazios; reordenação concorrente.

**Risco:** resultados dependentes do tamanho do buffer ou escalonamento.

**Correção requerida:** especificar sequência total por unidade, proibir dados após terminal, definir tratamento de evento duplicado, chunk vazio, ordem e atomicidade. A mesma sequência lógica de octetos e eventos deve produzir o mesmo resultado independentemente do agrupamento em buffers.

**Prioridade:** P0.

### A099-04 — O núcleo bootstrap “incorporado” ainda depende de uma raiz de identidade não definida

E098-03 evita circularidade ao propor bootstrap incorporado, mas não define como o usuário ou sistema verifica qual build está executando, como a versão é autenticada, nem o que ocorre com builds diferentes que declaram o mesmo identificador.

**Casos-limite:** binário adulterado declara ID legítimo; build recompilado com mesmos campos e regras diferentes; atualização parcial; dois builds com mesmo número de versão; downgrade para bootstrap vulnerável.

**Risco:** o bootstrap fixo resolve a dependência lógica, mas não a autenticidade e integridade do próprio verificador.

**Correção requerida:** separar identificador de versão, digest do artefato, assinatura/autenticidade e política de atualização/rollback. Definir raiz de confiança fora do pacote. Se não houver raiz de confiança, limitar a afirmação a “bootstrap incorporado ao artefato executado”, sem declarar autenticidade. Permanecer como bloqueador de governança/segurança.

**Prioridade:** P0.

### A099-05 — A política A/B de duplicatas não define escopo de nomes equivalentes e colisões de hash

E098-05 compara políticas por objeto e global, mas não detalha que a identidade de chave deve ser baseada na sequência integral de valores escalares, nem como implementações baseadas em hash garantem igualdade sem colisão.

**Casos-limite:** duas grafias de escape equivalentes; UTF-8 literal versus escape; strings com U+0000; chaves longas; hash collision; Unicode sem normalização; política B com mesma chave em diferentes profundidades.

**Risco:** comparações por hash, bytes de origem ou normalização podem discordar.

**Correção requerida:** tornar normativa a comparação por sequência completa de valores escalares após uma única decodificação. Hash pode acelerar busca, mas igualdade final exige comparação integral, nunca aceitar colisão como igualdade nem ignorá-la. Não aplicar normalização. A escolha A/B permanece decisão do autor e deve preceder fixtures oficiais.

**Prioridade:** P0.

### A099-06 — A proposta de limites normativos ainda não é portável sem semântica de contagem

E098-06 lista membros, octetos de nomes, escalares, profundidade e entradas retidas, mas não define o instante exato de contagem, inclusive em parsing incremental, objetos aninhados, escapes e rejeição.

**Casos-limite:** nome com UTF-8 multibyte; escape \uXXXX que resulta em um escalar; par surrogate válido; nome rejeitado antes de fechamento; chave repetida no último token; objeto fechado no mesmo limite de contagem.

**Risco:** valores iguais de limite podem ser aplicados em pontos diferentes por parsers independentes.

**Correção requerida:** definir contadores e pontos de incremento/decremento, bytes de origem versus escalares decodificados, profundidade antes/depois de abrir delimitador e retenção antes/depois de fechar objeto. Valores numéricos continuam pendentes, mas as regras de contagem devem preceder sua escolha.

**Prioridade:** P0.

### A099-07 — Limites locais de memória e tempo ainda podem tornar a mesma validação não determinística

E098-06 separa limites normativos e locais, mas não define o efeito de esgotamento de memória, CPU, quota ou pressão ambiental. Um ambiente interrompe antes; outro conclui.

**Risco:** resultado de execução diferente para mesma entrada, sem classificação reproduzível.

**Correção requerida:** distinguir resultado normativo do pacote de execução incompleta por limite local. Registrar perfil normativo e limites locais efetivos. Um bloqueio local não pode ser reportado como malformação ou inviabilidade matemática. Definir estado administrativo de execução fora do catálogo 072 e regra de repetição/retomada; não inventar novo estado de pacote.

**Prioridade:** P0.

### A099-08 — A política de Unicode não fixa ainda a versão da gramática nem os limites da decodificação única

E098-07 descreve camadas e proíbe dupla decodificação, mas não fixa referência normativa de JSON, regras exatas de escape e comportamento para sequências inválidas nos limites de chunk.

**Casos-limite:** barra invertida termina um chunk; \u começa no chunk seguinte; par surrogate dividido entre chunks; UTF-8 multibyte fragmentado; escape inválido no último byte B; U+0000 em chave.

**Risco:** parser incremental e parser em árvore podem divergir.

**Correção requerida:** fixar gramática/versionamento e máquina lexical incremental, com estado explícito entre chunks; mesma sequência de bytes deve produzir mesma sequência escalar independentemente da fragmentação. Incluir fixtures byte a byte. A política estrita continua proposta até versão normativa ser escolhida.

**Prioridade:** P1.

### A099-09 — O vetor de maturidade continua sem regras de dependência e evidência mínima

E098-09 separa dimensões, mas não define quando cada estado pode ser atribuído, qual evidência mínima o sustenta, se pode regredir, ou como versões substituídas são registradas.

**Risco:** classificações arbitrárias e não reproduzíveis.

**Correção requerida:** definir critérios de entrada/saída por dimensão, evidência obrigatória, autoria, data/versão, possibilidade de regressão e trilha histórica. FROZEN exige autoridade e procedimento formal; SUPERSEDED não apaga histórico.

**Prioridade:** P1.

### A099-10 — A errata mantém linguagem de resposta que pode ser lida como resolução integral

E098 diz “resposta documental aos dez achados”, mas A097-01/03/04/05/06/08 mantêm bloqueadores relevantes. A matriz melhora a transparência, porém a abertura deve evitar sugerir que todos os achados foram resolvidos.

**Correção requerida:** nomear o documento como proposta de resposta parcial controlada; registrar para cada achado se foi esclarecido, parcialmente especificado, decisão pendente, bloqueador ou aguardando teste. Não usar “resolvido” quando falta requisito de encerramento.

**Prioridade:** P1.

## 3. Matriz consolidada

| Achado | Prioridade | Situação encontrada em 098 |
|---|---|---|
| A099-01 | P0 | END_OF_MESSAGE sem prova definida |
| A099-02 | P0 | Precedência limite versus erro parcial pendente |
| A099-03 | P0 | Ordenação/atomicidade de eventos indefinida |
| A099-04 | P0 | Identidade/autenticidade do bootstrap pendente |
| A099-05 | P0 | Igualdade de chaves e colisões de hash insuficientemente especificadas |
| A099-06 | P0 | Contadores sem pontos normativos de atualização |
| A099-07 | P0 | Esgotamento local sem regra administrativa reproduzível |
| A099-08 | P1 | Gramática/estado lexical incremental pendente |
| A099-09 | P1 | Evidência e transições do vetor de maturidade pendentes |
| A099-10 | P1 | Linguagem pode sugerir resolução integral |

## 4. Reconciliação com o catálogo do Caderno 072

- Não criar estados de pacote novos.
- Falha de framing, bootstrap, confiança ou configuração é condição administrativa/ambiental; não é, por si só, REJECTED_MALFORMED.
- REJECTED_MALFORMED exige evidência de violação de conteúdo conforme gramática e orçamento normativos.
- INDETERMINATE_RESOURCE_LIMIT só pode ser aplicado segundo o contrato normativo de recurso, não como substituto genérico para timeout, cancelamento ou erro de transporte.
- Resultado matemático LP/Farkas só pode ser produzido após entrada e certificado passarem pelas fases pertinentes.
- A precedência final precisa ser consolidada no contrato 072 e em suas erratas, sem alterar condições matemáticas dos claims.

## 5. Fixtures propostos — não executados

1. END_OF_MESSAGE emitido após prefixo menor que comprimento declarado.
2. Erro sintático nos bytes aceitos combinado com comprimento total maior que B.
3. Mesmo fluxo entregue em chunks diferentes, incluindo eventos terminais simultâneos e duplicados.
4. Build bootstrap adulterado com identificador de versão legítimo.
5. Colisão de hash entre nomes distintos, com comparação integral de escalares.
6. Contadores em nomes UTF-8, escapes, pares surrogate e objetos aninhados.
7. Esgotamento local de memória/tempo sem converter em veredito matemático.
8. Escapes e UTF-8 fragmentados entre chunks.
9. Transições de maturidade com evidência ausente, regressão e supersessão.
10. Relatório que diferencia resposta parcial documental de achado resolvido.

Todos os fixtures permanecem propostos e não executados.

## 6. Estado real e conclusão

**Realizado:** confronto documental do Caderno 098 com 072, 084 e 090–097; dez achados adversariais (sete P0 e três P1); casos-limite de framing, término, ordenação de eventos, bootstrap, duplicatas, contagem de recursos, Unicode e maturidade.

**Não realizado:** implementação, execução de fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, autenticação/atestação, revisão independente ou congelamento.

**Conclusão:** o Caderno 098 organiza decisões importantes, mas não fecha o contrato. O evento END_OF_MESSAGE ainda precisa de pré-condições verificáveis; framing e precedência precisam de semântica única; o bootstrap precisa de identidade e raiz de confiança; contadores precisam de pontos normativos; limites locais precisam ser separados de resultados do pacote; e a escolha A/B de duplicatas permanece pendente do autor. O Caderno 098 não é interoperável nem validado.

Fórmulas 001–122, Cadernos 001–098 e condições matemáticas LP/Farkas preservados.

**Próxima etapa:** Caderno Técnico Experimental 100 — errata controlada para os achados A099-01 a A099-10.
