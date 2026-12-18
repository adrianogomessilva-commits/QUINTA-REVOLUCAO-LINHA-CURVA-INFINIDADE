# Caderno Técnico Experimental 095 — Revisão adversarial do Caderno 094

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão adversarial documental; não é auditoria independente, implementação ou validação computacional  
**Base examinada:** Cadernos 072, 084, 090–094  
**Escopo:** perfis de bootstrap e semânticos, snapshot de execução, BOM UTF-8, fronteira de recepção, parsing incremental, Unicode, governança e reprodução histórica LP/Farkas candidato 0.1.x.

## 1. Objetivo, método e preservação

Esta revisão procura falhas nas próprias correções propostas pelo Caderno 094. O foco não é apenas verificar se cada parágrafo parece coerente isoladamente, mas se as regras permanecem determinísticas diante de fronteiras, interrupções, mudanças concorrentes, diferenças de transporte e implementações independentes.

Foram confrontadas as propostas do Caderno 094 com o catálogo de estados, a precedência e o escopo matemático do Caderno 072; com as decisões de parsing, Unicode e duplicatas do Caderno 084; e com a separação E0a/P0–P3/E0b/P4–P12 dos Cadernos 090–093.

Esta é uma revisão documental por leitura e raciocínio de casos-limite. Não foram executados parser, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial ou revisão independente. Não se afirma validação computacional.

Não há alteração retroativa dos Cadernos 072–094. As Fórmulas 001–122 e as condições matemáticas primal, dual, bound, optimalidade e Farkas permanecem fora do escopo desta revisão e não são modificadas.

## 2. Achados

### A095-01 — A fronteira B mistura limite de quantidade com índice de offset

O Caderno 094 chama B de “limite máximo inclusivo”, mas define como aceitáveis os offsets de 0 até B−1 e identifica B como primeiro offset não aceito. Essas duas descrições só são coerentes se B significar **quantidade máxima de octetos**, não offset máximo inclusivo.

**Casos-limite:**
- B=1 permite apenas o octeto no offset 0; chamar B de offset inclusivo sugeriria incorretamente aceitar também o offset 1.
- B=0 deve permitir mensagem vazia sem aceitar qualquer octeto; a expressão “0 até B−1” precisa ter tratamento explícito para conjunto vazio.
- Com exatamente B octetos seguidos de EOF, não houve excesso.
- Com B+1 octetos, o octeto de offset B é o primeiro não aceito; sua existência pode ser detectada, mas seu conteúdo não pode ser interpretado.
- Se o transporte entrega um bloco maior que o espaço restante, a implementação precisa distinguir bytes fisicamente recebidos pelo buffer de bytes aceitos pelo parser.

**Risco:** duas implementações podem divergir em um byte, ou classificar como excesso uma mensagem de exatamente B bytes que termina em EOF.

**Correção requerida:** renomear B como `max_accepted_bytes` (quantidade inteira não negativa). Definir offsets aceitos como 0 ≤ offset < B; primeiro offset excedente, se sua existência for observável sem interpretar seu conteúdo, é B. Definir separadamente bytes oferecidos, recebidos pelo transporte, aceitos pelo parser e descartados. A especificação deve dizer como a camada de transporte sinaliza excesso sem entregar semanticamente o conteúdo excedente.

**Prioridade:** P0.

### A095-02 — A regra de BOM pode conflitar com a precedência entre limite e malformação

O Caderno 094 propõe que BOM UTF-8 inicial resulte em REJECTED_MALFORMED e que seus três bytes contem no limite. Porém, não fixa completamente quando a presença do BOM pode ser afirmada diante de um limite curto ou de recepção fragmentada.

**Casos-limite:**
- B=0, B=1 ou B=2: o prefixo recebido não basta para demonstrar o BOM completo.
- B=3 com exatamente EF BB BF e EOF: o BOM está completo; não há documento JSON válido após ele, portanto a regra proposta pode ser aplicada.
- B=2 e o terceiro octeto existe fora do orçamento: não se pode inspecioná-lo para completar a evidência de BOM.
- EF BB seguido de EOF: sequência UTF-8 incompleta no fim da mensagem, não BOM completo.
- EF seguido de outro byte incompatível: a sequência inválida pode ser demonstrada dentro do prefixo permitido.

**Risco:** uma implementação pode classificar como malformado com base em bytes além do limite; outra pode retornar indeterminação de recurso.

**Correção requerida:** especificar a detecção incremental do prefixo BOM e a precedência exata: somente uma sequência EF BB BF inteiramente aceita pode acionar a regra específica de BOM. Se o limite impedir completar a evidência, usar INDETERMINATE_RESOURCE_LIMIT conforme a regra de interrupção do catálogo 072; se EOF concluir uma sequência UTF-8 incompleta ou um documento JSON incompleto, classificar conforme a regra sintática/UTF-8 aplicável. Confirmar que REJECTED_MALFORMED já é o estado correto do catálogo 072, sem criar novo código.

**Prioridade:** P0.

### A095-03 — O snapshot lógico não define captura atômica nem prova que todos os componentes vieram da mesma configuração

O Caderno 094 exige snapshot lógico contendo identificadores, versões, limites efetivos, configuração, build e referências ambientais. Também manda interromper se dependências mudarem. Não define, contudo, como E0a captura um conjunto consistente enquanto arquivos, symlinks, variáveis, dependências ou configurações podem mudar durante a leitura.

**Casos-limite:**
- O perfil é lido antes de uma atualização e seus limites depois dela.
- Um caminho aponta para um arquivo diferente entre duas leituras.
- O verificador registra versão/build declarados, mas executa binário diferente.
- Uma dependência é substituída depois de capturada a referência, mas antes de ser carregada.
- O snapshot é imutável em memória, porém foi construído a partir de uma mistura de estados temporais.

**Risco:** o registro pode ser internamente imutável e ainda assim não representar uma configuração coerente realmente executada.

**Correção requerida:** definir protocolo de captura consistente: materializar/copiar os bytes necessários para um espaço privado de execução; calcular identidade de conteúdo sobre bytes efetivamente carregados; fixar referências por identificador imutável; registrar versão/build real do artefato em execução; impedir reabertura por caminhos mutáveis; e validar que todos os componentes usados correspondem ao snapshot. Até existir mecanismo concreto, descrever isso como requisito, não como garantia já obtida. Digest não autentica origem por si só; assinatura/confiança e integridade são questões separadas.

**Prioridade:** P0.

### A095-04 — “Interromper se uma dependência mudar” não define o instante de detecção nem o efeito de uma mudança não observável

O Caderno 094 diz para interromper se uma dependência mudar, ficar indisponível ou divergir. Não define o mecanismo de monitoramento, os pontos de verificação nem como tratar alterações que não podem ser observadas pelo processo.

**Risco:** a regra promete uma garantia maior que a arquitetura descrita. Uma implementação pode monitorar timestamps; outra, hashes; outra, não detectar troca de conteúdo por trás de um mesmo caminho.

**Correção requerida:** substituir a garantia genérica por um contrato explícito de dependências imutáveis/materializadas e de verificação de identidade no momento do carregamento. Se o mecanismo não existir, registrar a limitação e bloquear alegação de snapshot consistente; não declarar que toda mudança será detectada.

**Prioridade:** P0.

### A095-05 — O limite de bytes não cobre suficientemente os limites do parser genérico

O perfil de bootstrap lista profundidade, tokens, strings/chaves e retenção para duplicatas, mas o Caderno 094 não fecha valores, unidades, momento de contabilização ou precedência para limites simultâneos. O limite de bytes, isoladamente, não limita necessariamente memória auxiliar, número de objetos, comprimento de chave já decodificada ou custo de comparação.

**Casos-limite:**
- Muitos objetos vazios e pequenos dentro do limite de bytes.
- Um objeto com enorme quantidade de chaves curtas.
- Chaves longas repetidas em muitos objetos aninhados.
- Profundidade máxima atingida no mesmo evento em que o parser identifica erro sintático.
- Token que cruza a fronteira B.
- JSON válido sintaticamente, mas que exige retenção de chaves acima do orçamento.

**Risco:** implementações podem consumir recursos não limitados ou discordar entre REJECTED_MALFORMED e INDETERMINATE_RESOURCE_LIMIT.

**Correção requerida:** definir um perfil genérico versionado com limites numéricos e unidades para profundidade, tokens, strings, chaves por objeto, chaves agregadas, retenção total, memória e custo de comparação; definir ponto exato de medição e precedência por evento. Enquanto valores e algoritmo não existirem, o perfil continua incompleto e não interoperável.

**Prioridade:** P0.

### A095-06 — Igualdade de chaves Unicode ainda precisa de contrato completo de decodificação de surrogate pairs

O Caderno 094 define igualdade por sequência de valores escalares Unicode e diz que escapes distintos que decodifiquem para a mesma sequência são duplicatas. Isso é uma regra adequada em alto nível, mas não especifica todos os casos de escapes UTF-16 da gramática JSON.

**Casos-limite:**
- Par surrogate válido em duas formas de escape equivalentes.
- High surrogate sem low surrogate.
- Low surrogate isolado.
- Dois high surrogates consecutivos.
- Caractere Unicode literal UTF-8 comparado ao mesmo caractere representado por escape.
- NUL escapado em chave, se permitido pela gramática JSON, e seu armazenamento interno.
- Escapes hexadecimais com letras maiúsculas/minúsculas.

**Risco:** parsers podem comparar unidades UTF-16, bytes da grafia escapada ou escalares decodificados e produzir respostas diferentes.

**Correção requerida:** especificar decodificação normativa: validar UTF-8 estrito para caracteres literais; validar escapes JSON; exigir par surrogate completo e bem formado quando aplicável; converter pares válidos em um único valor escalar; rejeitar surrogate isolado; comparar sequências de escalares decodificados sem normalização Unicode. Fixar a versão Unicode ou declarar que a regra depende apenas da validade escalar definida pelo formato, sem tabelas de normalização. Acrescentar fixtures para todas as classes acima.

**Prioridade:** P0.

### A095-07 — A regra de duplicatas não fecha custo, escopo de objeto e chave parcialmente decodificada

A regra de igualdade exata não define se a memória de chaves é liberada ao fechar cada objeto, como se calcula retenção total, nem como agir quando o limite de chave ou memória é atingido antes de concluir a comparação.

**Risco:** uma implementação pode reter todas as chaves globalmente; outra apenas as chaves do objeto atual; outra pode truncar e comparar prefixos, produzindo falso positivo ou falso negativo.

**Correção requerida:** declarar que duplicatas são detectadas dentro de cada objeto JSON, não entre objetos distintos; a tabela de chaves de um objeto pode ser descartada somente quando o objeto for encerrado e validado; nunca comparar chaves truncadas; se a chave não puder ser completamente decodificada/comparada dentro do orçamento, interromper com INDETERMINATE_RESOURCE_LIMIT. Definir custo e memória de estruturas de comparação, limites por objeto e agregados.

**Prioridade:** P0.

### A095-08 — A governança de perfis permanece circular e sem bootstrap de confiança

O Caderno 094 exige autoridade, publicação, retirada, preservação e mecanismo de autenticação, mas não define como uma implementação identifica o perfil inicial confiável antes de usar esse próprio perfil para interpretar o pacote ou verificar sua identidade.

**Risco:** “perfil autorizado” pode depender de uma lista de confiança que não tem origem autenticada. O requisito de governança não resolve a cadeia de confiança nem o ataque de substituição do perfil.

**Correção requerida:** manter explicitamente a governança como bloqueador. A futura especificação deve separar: identidade do conteúdo, autenticidade do emissor, autorização para publicar, distribuição confiável, revogação e recuperação histórica. Definir uma âncora de confiança configurada fora do pacote e protegida por mecanismo independente. Não permitir que o pacote escolha ou substitua o perfil de bootstrap. Não alegar autenticidade apenas por hash ou conferência administrativa.

**Prioridade:** P0.

### A095-09 — A reprodução histórica não especifica a canonicalização do registro de evidências

O Caderno 094 separa mensagem bruta, prefixo aceito, framing, offsets, snapshot e ambiente. Ainda não define como os metadados são serializados, ordenados, versionados e vinculados à execução.

**Risco:** dois registros podem descrever a mesma execução com campos diferentes; ou registros idênticos podem ocultar diferença de framing, bytes recebidos e bytes aceitos. Hashes sem domínio/cobertura definidos não resolvem a ambiguidade.

**Correção requerida:** especificar schema de relatório versionado e separar explicitamente:
1. bytes originais da mensagem;
2. fronteira/framing que define a mensagem;
3. prefixo aceito pelo parser;
4. evento terminal e fase;
5. perfil/configuração efetivos;
6. artefatos realmente executados;
7. resultado do pacote e resultado matemático, apenas quando existentes.
Definir canonicalização, campos obrigatórios/opcionais, ordem, codificação, domínio de digest e cobertura antes de alegar identidade de relatório. Preservação de conteúdo deve continuar sujeita à minimização e proteção de dados.

**Prioridade:** P1.

### A095-10 — A matriz de resolução do Caderno 094 classifica achados como “resolvidos” antes de existir critério verificável

A tabela da seção 9 usa expressões como “resolvido conceitualmente” para fronteira, snapshot e proveniência, embora a própria seção 10 mantenha máquina de estados, integridade, captura e fixtures pendentes.

**Risco:** leitores podem interpretar a matriz como fechamento técnico, apesar de o corpo reconhecer pendências essenciais.

**Correção requerida:** substituir “resolvido conceitualmente” por estados controlados como “proposta redigida; consistência ainda não demonstrada”, “parcial; depende de especificação” ou “pendente”. A matriz deve distinguir decisão textual, coerência interna revisada, fixture especificado, fixture executado, implementação interoperável e validação independente.

**Prioridade:** P1.

## 3. Confronto com o catálogo e a arquitetura anteriores

1. **Estados:** não introduzir códigos novos. REJECTED_MALFORMED, REJECTED_UNSUPPORTED_SCOPE e INDETERMINATE_RESOURCE_LIMIT são usados somente nos limites previstos pelo Caderno 072. Bloqueio E0a/E0b permanece metadado administrativo externo, não veredito matemático.
2. **BOM:** REJECTED_MALFORMED existe no catálogo 072; a questão pendente é a precedência quando a evidência do BOM não cabe no prefixo aceito, não a criação de estado.
3. **Parsing:** a decisão do Caderno 084 permanece: P1 valida sintaxe JSON integral e duplicatas globalmente antes de P2/P3; P3 interrompe somente a validação semântica específica de schema não suportado. O parser genérico precisa, portanto, ter orçamento e comportamento definidos mesmo para schema desconhecido.
4. **Fases:** E0a → P0 → P1 → P2 → P3 → E0b → P4–P12. E0b não pode reclassificar retroativamente falhas anteriores.
5. **Matemática:** as condições LP/Farkas, os quatro pares claim/certificate, statement_version e estados positivos do Caderno 072 não são alterados.

## 4. Matriz de achados e prioridade

| Achado | Tema | Prioridade | Estado após esta revisão |
|---|---|---|---|
| A095-01 | B como quantidade versus offset; EOF e excesso | P0 | Requer errata |
| A095-02 | BOM versus limite e evidência parcial | P0 | Requer errata |
| A095-03 | Snapshot sem captura atômica/coerente | P0 | Requer errata |
| A095-04 | Detecção de mudança de dependências | P0 | Requer errata |
| A095-05 | Perfil genérico e limites simultâneos | P0 | Requer errata |
| A095-06 | Decodificação Unicode/surrogates | P0 | Requer errata |
| A095-07 | Duplicatas, escopo e orçamento | P0 | Requer errata |
| A095-08 | Governança e âncora de confiança | P0 | Bloqueador de arquitetura |
| A095-09 | Registro reproduzível e canonicalização | P1 | Requer especificação |
| A095-10 | Classificação prematura de resolução | P1 | Requer correção documental |

## 5. Fixtures adversariais propostos — não executados

Os seguintes casos devem integrar uma futura suíte comum para pelo menos duas implementações independentes. Os resultados abaixo são expectativas condicionais às regras propostas, não resultados observados.

| ID | Caso | Propriedade a verificar |
|---|---|---|
| F095-01 | B=0; mensagem vazia e mensagem com um octeto | Nenhum octeto aceito; distinguir EOF de excesso observável |
| F095-02 | B=1; um octeto e depois EOF | Aceitar exatamente um octeto; não declarar excesso |
| F095-03 | B octetos completos versus B+1 | A fronteira não depende do tamanho do bloco I/O |
| F095-04 | BOM EF BB BF com B=0,1,2,3 e EOF | Não completar evidência usando octetos não aceitos |
| F095-05 | EF BB EOF e EF seguido de byte inválido | Distinguir sequência incompleta no EOF de falha já demonstrada |
| F095-06 | JSON incompleto exatamente em B e EOF | Aplicar regra de sintaxe ao EOF, sem inventar excesso |
| F095-07 | Mesmo fluxo dividido em chunks de 1, 2, 3, B−1, B e B+1 | Resultado idêntico para mesmo fluxo e framing |
| F095-08 | Perfil alterado entre leitura de metadados e carga de limites | Captura consistente ou bloqueio; nunca snapshot misto silencioso |
| F095-09 | Troca de symlink/caminho após captura | Execução usa artefato materializado e identificado |
| F095-10 | Surrogate válido, isolado, invertido e duplicado | Decodificação escalar e erro determinísticos |
| F095-11 | Chave literal versus escape equivalente | Duplicata exata após decodificação |
| F095-12 | Chaves visualmente iguais, mas escalares distintos | Não normalizar; não declarar duplicata |
| F095-13 | Duplicata em objeto interno e mesma chave em objetos irmãos | Escopo por objeto, não global entre objetos |
| F095-14 | Orçamento de retenção esgotado antes de completar chave | Indeterminação de recurso; nunca comparar prefixos |
| F095-15 | Schema desconhecido com JSON válido e com JSON malformado | P1 genérico completo; P3 sem semântica específica |
| F095-16 | Dois limites atingidos no mesmo evento | Primeira falha conforme precedência normativa única |

## 6. Protocolo mínimo de confronto entre implementações independentes

Antes de declarar interoperabilidade:

1. Publicar um perfil bootstrap concreto, versionado, com limites e unidades.
2. Publicar a máquina de estados completa do parser e a precedência para todos os eventos simultâneos.
3. Criar fixtures byte a byte, incluindo framing, EOF, chunks e limites.
4. Implementar dois parsers/verificadores independentes sem compartilhar o mesmo núcleo de parsing.
5. Executar cada fixture em ambos, variando tamanhos de bloco sem alterar a sequência de bytes.
6. Comparar estado terminal, fase, offsets, bytes aceitos, diagnóstico e campos de relatório determinísticos.
7. Executar fuzzing diferencial e registrar corpus, sementes, versões, ambiente e falhas.
8. Corrigir divergências por nova revisão controlada; não apagar fixtures que revelem falhas.
9. Manter o contrato não congelado até que os critérios de aceitação sejam aprovados e demonstrados.

Este protocolo é proposta. Nenhuma das etapas foi executada neste caderno.

## 7. Pendências consolidadas antes de implementação interoperável

1. Corrigir a semântica de B e EOF.
2. Fechar precedência de BOM, UTF-8 incompleto, JSON incompleto e limites.
3. Definir captura consistente e identidade dos artefatos realmente executados.
4. Definir perfil bootstrap com valores numéricos, unidades, memória e custos.
5. Fechar decodificação Unicode e retenção/escopo de duplicatas.
6. Definir âncora de confiança, governança e distribuição de perfis.
7. Definir schema/canonicalização do relatório e evidências.
8. Produzir fixtures e implementações independentes.
9. Executar testes, fuzzing e comparação diferencial.
10. Obter aprovação do autor e revisão independente antes de congelamento.

## 8. Estado real e conclusão

**Realizado:** confronto documental do Caderno 094 com os Cadernos 072, 084 e 090–093; identificação de dez achados (oito P0 e dois P1); construção de dezesseis fixtures adversariais propostos; esclarecimento de que a arquitetura P1 integral/P3 semântica permanece vigente; confirmação documental de que os estados citados já pertencem ao catálogo 072.

**Não realizado:** implementação, execução de fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, captura de snapshot em runtime, verificação criptográfica, auditoria independente, aprovação ou congelamento.

**Conclusão:** o Caderno 094 melhora a organização documental, mas não fecha ainda a fronteira de bytes, a captura consistente de configuração, a precedência de evidências parciais, o orçamento do parser, a decodificação Unicode e a cadeia de confiança. A especificação permanece não congelada e não deve ser tratada como interoperável. Os dez achados exigem errata controlada. Fórmulas 001–122 e condições matemáticas LP/Farkas permanecem preservadas.

**Próxima etapa:** Caderno Técnico Experimental 096 — errata controlada para os achados A095-01 a A095-10.
