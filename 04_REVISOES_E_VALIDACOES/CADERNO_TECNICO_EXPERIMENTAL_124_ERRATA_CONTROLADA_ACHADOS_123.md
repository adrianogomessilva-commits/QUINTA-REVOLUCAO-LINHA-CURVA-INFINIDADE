# Caderno Técnico Experimental 124 — Errata controlada dos achados A123

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata controlada documental; contratos candidatos; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 123 — Revisão adversarial integrada do Caderno 122  
**Objeto examinado:** arquivo integral recuperado do repositório, Blob SHA `f182292f4f887ab56888ba8f40f8c258bd026afd`.

## 1. Objetivo e limites

Este caderno responde individualmente aos dez achados A123-01 a A123-10. Para cada achado, propõe um bloco E124 correspondente, com objetivo, problema tratado, contrato candidato, invariantes, casos-limite, dependências, riscos remanescentes e critérios de saída.

A errata é documental. Não declara que qualquer achado foi resolvido, não transforma requisitos candidatos em decisões normativas e não autoriza implementação. Os contratos aqui descritos precisam de aprovação explícita do autor e de evidência compatível com a alegação pretendida.

**Limites:** o Caderno 123 foi recuperado integralmente e lido. Não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, criptográfica, computacional ou de segurança. Os cenários T124 são propostas, não experimentos. A revisão não representa auditoria integral do repositório.

Permanecem preservados, sem apagamento, substituição ou renumeração, Fórmulas 001–122 e Cadernos 001–123. Este Caderno 124 é aditivo. A autoria e as decisões normativas permanecem com Adriano Gomes da Silva.

## 2. Convenções

- **Contrato candidato:** especificação proposta, ainda não aprovada.
- **Invariante:** propriedade que deverá permanecer verdadeira se o contrato vier a ser aprovado e implementado.
- **INDETERMINADO:** resultado que não pode ser concluído com os dados, autoridade, cobertura ou contexto disponíveis.
- **ABERTO:** achado sem demonstração suficiente de satisfação.
- **P0/P1:** prioridade documental herdada do achado A123; não é medição de risco operacional.
- **Critério de saída:** condição necessária para reavaliar o achado; não significa encerramento automático.
- **Cenário proposto:** descrição para futura especificação e teste, não executada.

## 3. Erratas controladas E124

### E124-01 — Envelope decisório comum e vinculação contextual

**Achado respondido:** A123-01 (P0).  
**Objetivo:** impedir que evidências, políticas, versões e resultados de contextos diferentes sejam combinados como se sustentassem a mesma decisão.

**Problema original:** os contratos anteriores distribuíam contexto por diferentes campos e blocos, sem um envelope comum obrigatório que identificasse a unidade de decisão e vinculasse suas entradas.

**Contrato candidato:**
1. Toda decisão relevante deve possuir um identificador imutável de decisão e uma referência ao objeto, operação, sujeito/autoridade, escopo e finalidade.
2. O envelope deve registrar separadamente: contexto solicitado; contexto efetivamente utilizado; contexto ausente ou não verificável.
3. Deve identificar as versões de formato, semântica, política e esquema; o namespace e sua versão; o snapshot/geração; referências temporais; conjunto de evidências; cobertura; dependências; regra de agregação; resultado e justificativa.
4. Cada entrada deve ser referenciada por identificador estável e, quando aplicável, digest de integridade. Digest comprova correspondência de bytes, não veracidade, origem legítima ou suficiência.
5. O envelope deve registrar a origem e a autoridade que aprovou ou executou a decisão, distinguindo autoria da evidência, validação e decisão.
6. Campo material ausente, referência incompatível ou contexto não reconstituível impede conclusão afirmativa e exige INDETERMINADO ou estado específico de conflito.
7. Uma reavaliação gera novo registro ligado ao anterior; não altera silenciosamente a decisão histórica.

**Invariantes candidatos:**
- toda decisão aponta para uma única versão identificável do envelope;
- nenhum resultado é separado de suas entradas e regras efetivamente utilizadas;
- contexto desconhecido nunca é preenchido por inferência silenciosa;
- a integridade do envelope não é confundida com verdade da evidência;
- reprodução histórica preserva o contexto conhecido à época.

**Casos-limite:** decisão sem sujeito identificado; política retirada; snapshot indisponível; evidência substituída; múltiplos objetos em operação composta; envelope parcialmente recuperado; duas fontes com identificadores divergentes.

**Dependências:** E124-02, E124-03, E124-05, E124-07, E124-10; Cadernos 120 e 122, conforme aplicável.

**Riscos remanescentes:** excesso de campos pode criar complexidade; identificadores e digests podem ser mal interpretados como prova de autenticidade; dependências externas podem não ser recuperáveis; envelope completo não garante decisão correta.

**Critérios de saída:** esquema versionado; campos obrigatórios por classe de operação; regras de ausência e conflito; exemplos positivos e negativos; vínculo verificável entre entradas e resultado; aprovação explícita do autor.

**Estado:** A123-01 permanece ABERTO.

### E124-02 — Linhagem de transformações e limites do conceito de original

**Achado respondido:** A123-02 (P0).  
**Objetivo:** tornar explícito o que foi recebido, o que foi transformado e o que não pode ser provado sobre etapas anteriores à observação.

**Problema original:** preservar os bytes recebidos não demonstra que a fonte não perdeu ou modificou informação antes da aquisição. Transformações sucessivas podem eliminar campos, normalizar texto, arredondar valores ou alterar semântica.

**Contrato candidato:**
1. Substituir o uso absoluto de “original” por termos qualificados: artefato na fonte, artefato exportado, artefato recebido, cópia preservada e representação derivada.
2. Registrar cada transformação relevante como evento encadeado, com identificadores de entrada/saída, ferramenta e versão, parâmetros, finalidade, responsável, instante/intervalo conhecido e resultado.
3. Classificar transformação como reversível, parcialmente reversível ou irreversível, justificando a classificação.
4. Registrar campos removidos, normalizações, conversões de tipo, arredondamentos, filtros, truncamentos e perdas conhecidas.
5. Quando a etapa anterior não for observável, registrar explicitamente o limite de observação; não inferir ausência de perda.
6. A equivalência entre entrada e saída deve ser alegação separada, com escopo semântico e evidência apropriada.
7. A cadeia deve permitir detectar elo ausente, transformação não declarada ou artefato sem proveniência conhecida.

**Invariantes candidatos:**
- todo derivado conhecido aponta para suas entradas e transformação;
- nenhuma cópia recebida é chamada de original da fonte sem prova;
- perdas desconhecidas permanecem desconhecidas;
- transformação irreversível não é apresentada como reconstrução fiel;
- cadeia incompleta limita a conclusão.

**Casos-limite:** exportação de terceiros; arquivo compactado; codificação ambígua; campos desconhecidos; transformação sem registro; fonte mutável; ferramenta comprometida; conversão sem parâmetros recuperáveis.

**Dependências:** E124-01, E124-05, E124-09 e E124-10.

**Riscos remanescentes:** sistemas externos podem não expor histórico; registros de transformação podem ser falsificados; equivalência semântica pode depender do domínio; prova de integridade não reconstitui dados perdidos.

**Critérios de saída:** vocabulário de artefatos; esquema de evento de transformação; taxonomia de perdas; regras de equivalência; exemplos de cadeia completa e incompleta; aprovação do autor.

**Estado:** A123-02 permanece ABERTO.

### E124-03 — Grafos versionados, ciclos e propagação de estados

**Achado respondido:** A123-03 (P0).  
**Objetivo:** evitar resultados inconsistentes quando estados são agregados em grafos com ciclos, dependências compartilhadas, falhas parciais e caches.

**Problema original:** regras locais de agregação podem depender da ordem de avaliação, duplicar dependências ou propagar revogação para além do escopo correto.

**Contrato candidato:**
1. Cada grafo de dependências deve possuir identidade, versão, snapshot e escopo.
2. Cada aresta deve identificar tipo de dependência, direção, validade temporal, origem e regra de propagação.
3. Separar estado intrínseco do nó, estado da aresta, estado da operação e estado agregado.
4. Definir explicitamente quais ciclos são inválidos, permitidos ou exigem resolução especial. Ciclo detectado não pode ser tratado como ausência de dependência.
5. Uma dependência compartilhada deve possuir identidade única dentro do contexto; sua reutilização não autoriza contagem duplicada.
6. Propagação deve ser específica à operação: invalidação, suspensão, reavaliação, recomputação ou preservação histórica não são equivalentes.
7. Cache deve registrar versão do grafo, entradas, regra e validade; alteração de dependência invalida ou reavalia os agregados afetados.
8. Falha parcial deve ser representada sem promover estado global a confirmado quando um componente material está indeterminado.

**Invariantes candidatos:**
- mesma versão, entradas e regra produzem o mesmo agregado, salvo nondeterminismo declarado;
- nenhum ciclo desaparece silenciosamente;
- propagação respeita escopo e direção;
- dependência compartilhada não é contada duas vezes;
- estado derivado conserva referência ao conjunto de nós e arestas utilizados.

**Casos-limite:** ciclo auto-referente; grafo alterado durante avaliação; aresta revogada; nó compartilhado; cache antigo; componente opcional indisponível; ramo sem observação; dois caminhos com estados conflitantes.

**Dependências:** E124-01, E124-05, E124-07, E124-09 e E124-10.

**Riscos remanescentes:** grafos grandes podem exigir limites computacionais; ciclos podem ter semântica específica de domínio; invalidação distribuída pode atrasar; snapshots podem não refletir mudanças simultâneas.

**Critérios de saída:** modelo de nó/aresta; política de ciclos; regras de agregação e propagação; política de cache; exemplos determinísticos e indeterminados; aprovação do autor.

**Estado:** A123-03 permanece ABERTO.

### E124-04 — Disputa de autoridade e comprometimento com intervalo incerto

**Achado respondido:** A123-04 (P0).  
**Objetivo:** impedir que validade de registro seja decidida apenas pela assinatura técnica ou por uma data posterior de revogação.

**Problema original:** uma credencial pode ter sido comprometida em intervalo desconhecido; registros emitidos nesse período podem ser legítimos ou não. Autoridades concorrentes podem reivindicar o mesmo namespace.

**Contrato candidato:**
1. Modelar autoridade por identidade, escopo, namespace, delegação, período declarado de validade, origem da decisão e evidências.
2. Distinguir estados: ativa, contestada, suspensa, revogada, em investigação e indeterminada. Os nomes são candidatos e dependem de aprovação.
3. Modelar comprometimento como intervalo temporal conhecido, estimado ou desconhecido; não converter estimativa em instante exato.
4. Avaliar cada registro no seu contexto: assinatura válida não basta para demonstrar controle legítimo da chave ou autoridade efetiva.
5. Preservar reivindicações conflitantes e evidências de cada parte; não resolver disputa por ordem de chegada, data mais recente ou autodeclaração unilateral.
6. Decisão provisória deve ser marcada como tal, ter escopo e validade delimitados e indicar autoridade responsável.
7. Revogação ou correção posterior gera reavaliação vinculada ao registro anterior, sem apagar a decisão histórica.

**Invariantes candidatos:**
- autoridade não se autoautentica exclusivamente por declaração própria;
- conflito não resolvido permanece explícito;
- intervalo incerto não é reduzido artificialmente;
- registros são avaliados individualmente quando a janela de comprometimento não permite decisão global;
- nenhuma reavaliação apaga evidência contraditória.

**Casos-limite:** duas autoridades com delegações sobrepostas; chave perdida sem instante conhecido; revogação retroativa contestada; autoridade offline; cadeia de delegação incompleta; registro assinado antes da descoberta, mas dentro da janela provável.

**Dependências:** E124-01, E124-02, E124-05, E124-09 e E124-10.

**Riscos remanescentes:** decisão técnica não resolve por si só disputa jurídica ou institucional; fontes de tempo podem divergir; autoridades externas podem não cooperar.

**Critérios de saída:** modelo de autoridade; estados e transições; regra de intervalo incerto; procedimento de contestação; exemplos por registro; aprovação do autor.

**Estado:** A123-04 permanece ABERTO.

### E124-05 — Finalização lógica e publicação consistente de aquisição

**Achado respondido:** A123-05 (P0).  
**Objetivo:** definir quando uma aquisição pode ser considerada finalizada e quando um resultado pode ser publicado sem ocultar componentes pendentes.

**Problema original:** manifesto, evidências e conclusão podem ser persistidos ou publicados em momentos diferentes. “Atomicidade” sem domínio e fronteiras definidos é uma promessa ambígua.

**Contrato candidato:**
1. Definir estados distintos para preparação, aquisição, validação, fechamento do conjunto, commit lógico, publicação, confirmação e compensação.
2. Identificar o conjunto mínimo de artefatos exigido por cada perfil de aquisição.
3. O fechamento do conjunto deve declarar universo pretendido, itens observados, itens ausentes, erros, páginas/partições pendentes e limite de completude.
4. O commit lógico deve vincular manifesto, artefatos, evidências, transformações e envelope decisório a uma geração imutável.
5. Publicação só pode declarar “final” quando as pré-condições do perfil estiverem satisfeitas; caso contrário, publicar como parcial ou pendente.
6. Timeout de publicação produz resultado desconhecido, não sucesso presumido nem falha presumida.
7. Repetição deve reutilizar identidade da operação e reconciliar recibos, sem duplicar efeitos.
8. Correção posterior gera nova geração e preserva a anterior.

**Invariantes candidatos:**
- nenhuma conclusão final precede o fechamento do conjunto requerido;
- geração finalizada é imutável, salvo nova geração explicitamente vinculada;
- ausência de confirmação não equivale a confirmação;
- publicação parcial é rotulada como parcial;
- toda transição é rastreável.

**Casos-limite:** evidência chega após fechamento; origem muda durante paginação; timeout após publicação; manifesto duplicado; persistência parcial; correção concorrente; destino externo indisponível.

**Dependências:** E124-01, E124-02, E124-06, E124-08 e E124-10.

**Riscos remanescentes:** atomicidade distribuída pode não ser garantível entre sistemas externos; definição de universo depende do domínio; fechamento técnico não prova completude da fonte.

**Critérios de saída:** máquina de estados; perfis de completude; pré-condições de publicação; protocolo de recuperação; cenários de falha por fronteira; aprovação do autor.

**Estado:** A123-05 permanece ABERTO.

### E124-06 — Reprodução histórica e reavaliação de autorização

**Achado respondido:** A123-06 (P0).  
**Objetivo:** separar a decisão tomada com conhecimento disponível à época da reavaliação feita com informações posteriores.

**Problema original:** políticas, credenciais, dados e revogações podem ser conhecidos em tempos diferentes. Uma reprodução atual pode reescrever indevidamente a decisão histórica.

**Contrato candidato:**
1. Cada autorização deve registrar sujeito, autoridade, recurso, operação, finalidade, política e versão aplicadas, evidências consultadas, contexto temporal e resultado.
2. Preservar o conhecimento efetivamente disponível ao decisor no momento da operação, sem substituir por fatos descobertos depois.
3. Reavaliação posterior deve criar registro novo, com referência à decisão original, novos fatos, política utilizada e motivo.
4. Distinguir validade normativa alegada, decisão técnica tomada, execução efetiva e avaliação retrospectiva.
5. Políticas publicadas tardiamente ou com vigência retroativa alegada devem manter separadas data de publicação, vigência declarada e conhecimento pelo sistema.
6. Credencial revogada posteriormente exige análise contextual e temporal; não invalida automaticamente toda operação anterior nem prova sua legitimidade.
7. Efeitos externos não reversíveis devem ser registrados como tal; eventual compensação é evento separado.

**Invariantes candidatos:**
- decisão histórica não é sobrescrita;
- reavaliação não é apresentada como decisão original;
- tempo de evento, conhecimento e publicação permanecem distintos;
- ausência de evidência sobre política/credencial resulta em conclusão limitada;
- efeitos irreversíveis são explicitados.

**Casos-limite:** política retroativa; credencial comprometida em intervalo incerto; relógio divergente; dado corrigido após execução; autorização delegada; operação iniciada antes e concluída depois de revogação.

**Dependências:** E124-01, E124-04, E124-05, E124-07 e E124-10.

**Riscos remanescentes:** a arquitetura não determina validade jurídica; registros de conhecimento podem estar incompletos; decisões humanas podem não ser totalmente reproduzíveis.

**Critérios de saída:** modelo de decisão temporal; distinção entre decisão original e reavaliação; regras para políticas tardias; exemplos de operações em curso; aprovação do autor.

**Estado:** A123-06 permanece ABERTO.

### E124-07 — Propagação downstream de revogação e qualificação do alcance

**Achado respondido:** A123-07 (P1).  
**Objetivo:** impedir que revogação local seja apresentada como eliminação global ou recolhimento confirmado de cópias externas.

**Problema original:** a origem pode revogar acesso e invalidar caches internos, mas não controlar destinatários offline, exportações ou derivados externos.

**Contrato candidato:**
1. Distinguir: revogação de autorização; bloqueio de acesso; invalidação de derivado; notificação; solicitação de eliminação; confirmação de eliminação; impossibilidade de verificar.
2. Manter inventário de destinos conhecidos, relações de derivação e limite declarado de completude.
3. Registrar envio, entrega, recebimento, processamento, confirmação, falha e ausência de resposta como eventos distintos.
4. Definir prazo e política de repetição sem presumir que silêncio seja confirmação.
5. A interface deve qualificar o alcance por destino e por classe de dado: confirmado, solicitado, pendente, falhou, não verificável ou fora do controle.
6. Cache deve carregar validade e referência de autorização; quando não puder revalidar, aplicar comportamento de segurança previamente aprovado para a classe de operação.
7. Evidência de eliminação deve ser proporcional e não expor conteúdo desnecessário.

**Invariantes candidatos:**
- revogação local não equivale a eliminação externa;
- destinatário sem resposta permanece pendente ou não verificável;
- cada derivado conhecido mantém vínculo com origem e versão;
- status global não pode exceder o estado mais forte demonstrado em cada destino;
- limitações do inventário são visíveis.

**Casos-limite:** destinatário offline por longo período; cópia sem registro de destino; backup imutável; derivado agregado com múltiplas origens; destinatário confirma recebimento mas não eliminação; obrigação de retenção.

**Dependências:** E124-01, E124-03, E124-05, E124-06, E124-08, E124-09 e E124-10.

**Riscos remanescentes:** não é possível garantir recolhimento de cópias desconhecidas; provas de eliminação podem ser limitadas; retenção pode conflitar com eliminação e deve ser tratada por política legítima.

**Critérios de saída:** máquina de estados downstream; modelo de destinatários; semântica de confirmação e silêncio; qualificação de alcance; cenários de destino offline e cópia não inventariada; aprovação do autor.

**Estado:** A123-07 permanece ABERTO.

### E124-08 — Idempotência vinculada à operação e reconciliação após restauração

**Achado respondido:** A123-08 (P1).  
**Objetivo:** evitar repetição ou supressão indevida de efeitos externos quando há timeout, colisão de chave, restauração ou divergência entre regiões.

**Problema original:** chave idempotente isolada não define unicidade, vínculo de conteúdo, autoridade, retenção ou estado externo após recuperação.

**Contrato candidato:**
1. Vincular chave a sujeito/autoridade, operação, destino, parâmetros relevantes, conteúdo/solicitação e escopo temporal.
2. Definir domínio de unicidade e período de retenção por classe de efeito; expiração não autoriza reutilização ambígua.
3. Mesma chave com parâmetros divergentes é conflito, nunca nova operação silenciosa.
4. Persistir estados de preparado, enviado, confirmado, falha confirmada, resultado desconhecido, compensado e reconciliado.
5. Restauração deve preservar registros de idempotência, tombstones e recibos necessários para impedir repetição.
6. Divergência entre regiões ou backups exige reconciliação com fonte de verdade explicitamente identificada; sem confirmação, manter INDETERMINADO.
7. Para provedor externo sem garantia de consulta/reconciliação, declarar limite e não prometer exatamente-uma-vez.
8. Compensação é novo efeito e deve ter identidade e trilha próprias.

**Invariantes candidatos:**
- chave não pode ser reutilizada com payload divergente;
- timeout não autoriza repetição cega;
- restauração não apaga memória de efeito externo conhecido;
- recibo está vinculado à operação e ao destino;
- garantia declarada não excede a oferecida pelo sistema externo.

**Casos-limite:** chave expirada; backup anterior ao envio; duas regiões executam simultaneamente; recibo tardio; provedor sem consulta de status; operação parcialmente compensada; destino muda de identidade.

**Dependências:** E124-01, E124-05, E124-06, E124-07, E124-09 e E124-10.

**Riscos remanescentes:** sistemas externos podem não fornecer idempotência; retenção de chaves tem custo; reconciliação pode permanecer inconclusiva.

**Critérios de saída:** esquema de chave; política de unicidade/retenção; máquina de estados; protocolo de restauração; tratamento de divergência e provedor não consultável; aprovação do autor.

**Estado:** A123-08 permanece ABERTO.

### E124-09 — Grafo de dependências comuns e independência probatória

**Achado respondido:** A123-09 (P1).  
**Objetivo:** impedir que múltiplas fontes correlacionadas sejam contadas como confirmações independentes.

**Problema original:** fontes distintas podem compartilhar pipeline, relógio, dataset, autoridade, fornecedor ou infraestrutura de verificação. A quantidade de documentos não prova independência.

**Contrato candidato:**
1. Modelar dependências técnicas e probatórias em grafo com nós, arestas, origem, período, transformação e papel na alegação.
2. Classificar relação como independência sustentada, dependência conhecida ou correlação desconhecida; não forçar binário quando a evidência é insuficiente.
3. Identificar raízes comuns, componentes compartilhados e falhas de causa comum.
4. Distinguir replicação, cópia, corroboracão independente e confirmação derivada.
5. Não somar peso probatório pelo número de réplicas ou saídas que compartilham origem material.
6. A conclusão deve explicitar quais fontes sustentam a alegação e quais dependências limitam a independência.
7. Quando o grafo de dependências estiver incompleto, preservar a incerteza.

**Invariantes candidatos:**
- cada fonte possui proveniência identificável ou limitação declarada;
- cópias não são contadas como fontes independentes;
- raiz comum relevante é propagada para a avaliação;
- correlação desconhecida não é tratada como independência;
- quantidade de fontes não substitui qualidade, cobertura ou pertinência.

**Casos-limite:** fontes com nomes diferentes e mesmo fornecedor; bases replicadas; relógio compartilhado; dataset público comum; auditor independente usando ferramenta comprometida comum; dependência não documentada.

**Dependências:** E124-01, E124-02, E124-04, E124-08 e E124-10.

**Riscos remanescentes:** dependências ocultas podem não ser detectáveis; independência é relativa à alegação e ao período; o grafo pode crescer e exigir abstração sem perder informação material.

**Critérios de saída:** esquema de dependências; critérios de independência; regras de causa comum; exemplos de replicação e corroboração; tratamento de correlação desconhecida; aprovação do autor.

**Estado:** A123-09 permanece ABERTO.

### E124-10 — Governança de versões, autoridade, conflitos e estados de achados

**Achado respondido:** A123-10 (P1).  
**Objetivo:** impedir precedência silenciosa baseada apenas em data, ordem de chegada ou publicação, e separar mudança documental de aprovação e adoção operacional.

**Problema original:** decisões, exceções, erratas e versões podem conflitar. A publicação de um documento não demonstra aprovação, vigência ou autoridade.

**Contrato candidato:**
1. Cada decisão normativa deve registrar identificador, autor/autoridade, escopo, versão, estado, data de proposta, aprovação, vigência e eventual revogação.
2. Distinguir estados documentais: rascunho, proposto, submetido, aprovado, rejeitado, suspenso, substituído e revogado; a taxonomia final depende do autor.
3. Distinguir publicação, aprovação, vigência declarada, adoção operacional e verificação.
4. Conflitos devem ser registrados explicitamente; não resolvê-los apenas pela data mais recente ou ordem de chegada.
5. Definir autoridade competente e procedimento de contestação, suspensão, decisão substitutiva e registro de dissenso.
6. Exceções devem ter escopo, justificativa, autoridade, prazo/condição de expiração e relação com a regra afetada.
7. Estados de achados devem distinguir aberto, resposta documental proposta, decisão do autor pendente, aprovado documentalmente, implementado, testado, verificado independentemente e encerrado no escopo definido.
8. Encerramento de uma pendência documental não pode ser apresentado como validação de segurança operacional.
9. Toda reabertura preserva o histórico do encerramento anterior e a evidência que o sustentou.

**Invariantes candidatos:**
- publicação não implica aprovação;
- versão mais recente não prevalece sem autoridade e escopo;
- conflito material permanece explícito até decisão autorizada;
- cada achado mantém histórico de estados e evidências;
- maturidade declarada não excede a evidência apresentada.

**Casos-limite:** duas decisões com mesma autoridade; autoridade contestada; exceção expirada; errata publicada sem aprovação; versão posterior incompatível; decisão suspensa; reabertura por evidência nova.

**Dependências:** todos os blocos E124-01 a E124-09.

**Riscos remanescentes:** governança documental não resolve disputas externas; autoridade pode depender de estrutura institucional ainda não definida; aprovação humana não substitui validação técnica.

**Critérios de saída:** taxonomia de estados; matriz de autoridade; protocolo de conflito; tratamento de exceções e vigência; histórico de reabertura; critérios de evidência por nível de maturidade; aprovação explícita do autor.

**Estado:** A123-10 permanece ABERTO.

## 4. Matriz de rastreabilidade A123 → E124

| Achado original | Errata correspondente | Resposta central | Estado |
|---|---|---|---|
| A123-01 | E124-01 | envelope decisório e contexto comum | ABERTO |
| A123-02 | E124-02 | linhagem de transformações e limite do original | ABERTO |
| A123-03 | E124-03 | grafos, ciclos e propagação de estados | ABERTO |
| A123-04 | E124-04 | disputa de autoridade e comprometimento incerto | ABERTO |
| A123-05 | E124-05 | finalização lógica e publicação consistente | ABERTO |
| A123-06 | E124-06 | reprodução histórica e reavaliação | ABERTO |
| A123-07 | E124-07 | revogação downstream e alcance demonstrável | ABERTO |
| A123-08 | E124-08 | idempotência e restauração | ABERTO |
| A123-09 | E124-09 | dependências comuns e independência probatória | ABERTO |
| A123-10 | E124-10 | governança, conflitos e estados de maturidade | ABERTO |

A correspondência um-para-um facilita rastreabilidade, mas não implica independência: as erratas possuem dependências cruzadas e precisam ser avaliadas em conjunto.

## 5. Matriz de dependências E124

| Bloco | Dependências principais | Motivo |
|---|---|---|
| E124-01 | E124-02, 03, 04, 05, 06, 09, 10 | contexto precisa de identidade, tempo, proveniência e governança |
| E124-02 | E124-01, 05, 09, 10 | transformações vinculadas a decisão, aquisição e proveniência |
| E124-03 | E124-01, 05, 07, 09, 10 | grafos dependem de snapshots, revogação e regras de estado |
| E124-04 | E124-01, 02, 05, 09, 10 | autoridade depende de contexto, evidência e confiança |
| E124-05 | E124-01, 02, 06, 08, 10 | finalização depende de evidência, reprocessamento e governança |
| E124-06 | E124-01, 04, 05, 07, 10 | autorização histórica depende de autoridade, tempo e efeitos |
| E124-07 | E124-01, 03, 05, 06, 08, 09, 10 | revogação afeta derivados, destinos e efeitos externos |
| E124-08 | E124-01, 05, 06, 07, 09, 10 | idempotência depende de identidade e reconciliação |
| E124-09 | E124-01, 02, 04, 08, 10 | independência exige contexto, proveniência e raízes |
| E124-10 | todos os blocos | governança determina aprovação, vigência e encerramento |

**Ordem sugerida de análise:** E124-01 e E124-10 como bases de contexto e governança; depois E124-02, E124-04 e E124-05; em seguida E124-03, E124-06, E124-07, E124-08 e E124-09; por fim, revisão integrada de todas as interfaces. Esta ordem é recomendação, não decisão normativa.

## 6. Cenários T124 — propostas, não executadas

| ID | Cenário combinado proposto | Blocos examinados |
|---|---|---|
| T124-01 | decisão mistura política atual, snapshot antigo e namespace cuja autoridade está contestada; envelope deve expor a incompatibilidade | E124-01, E124-04, E124-06, E124-10 |
| T124-02 | fonte exporta dados com normalização e perda de campos antes da aquisição; cadeia registra apenas os bytes recebidos | E124-02, E124-05, E124-09 |
| T124-03 | grafo contém ciclo e dependência compartilhada; revogação atinge apenas uma aresta enquanto agregado permanece em cache | E124-03, E124-07 |
| T124-04 | credencial tem janela de comprometimento incerta e duas autoridades reivindicam delegação sobreposta | E124-04, E124-01, E124-10 |
| T124-05 | manifesto é fechado antes da persistência de evidência material e publicação sofre timeout | E124-05, E124-01, E124-08 |
| T124-06 | política retroativa é publicada após operação já executada e credencial é posteriormente revogada | E124-06, E124-04, E124-10 |
| T124-07 | destinatário externo offline mantém derivado após revogação; origem não recebe confirmação | E124-07, E124-03, E124-08 |
| T124-08 | chave idempotente reaparece após restauração de backup antigo, enquanto provedor externo confirma execução anterior | E124-08, E124-05, E124-07 |
| T124-09 | três fontes aparentam independência, mas compartilham pipeline, relógio e raiz de confiança | E124-09, E124-02, E124-04 |
| T124-10 | errata publicada, exceção aprovada e decisão suspensa entram em conflito entre réplicas | E124-10, E124-01 e todos os blocos dependentes |

**Estado dos T124:** dez cenários propostos para futura especificação. Nenhum fixture foi criado; nenhum teste foi executado; não há resultado experimental.

## 7. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor:
- aprovar, rejeitar, modificar ou adiar cada contrato candidato;
- definir esquema e campos obrigatórios do envelope decisório;
- escolher vocabulário de artefatos e taxonomia de transformação;
- aprovar semântica de grafos, ciclos, estados e caches;
- definir autoridade, delegação, contestação e consequências de comprometimento;
- decidir garantias e limites de finalização/publicação;
- aprovar o modelo de reprodução histórica de autorização;
- definir alcance e terminologia de revogação downstream;
- escolher escopo, retenção e garantias de idempotência;
- estabelecer critérios de independência probatória;
- aprovar governança, estados de maturidade e autoridade de encerramento.

Este documento não escolhe tecnologia, algoritmo criptográfico, infraestrutura, fornecedor, padrão regulatório, jurisdição ou certificação.

## 8. Estado dos achados e preservação histórica

A123-01 a A123-10 permanecem **ABERTOS**. A elaboração de E124-01 a E124-10 significa apenas que há respostas documentais candidatas registradas. Não significa que os achados foram aprovados ou resolvidos.

A121-01 a A121-10 permanecem conforme o histórico anterior; este documento não os encerra nem os reclassifica. Achados anteriores não mencionados continuam com seus estados previamente registrados.

Fórmulas 001–122 e Cadernos 001–123 devem permanecer preservados sem apagamento, substituição ou renumeração. Caderno 124 é registro aditivo.

## 9. Estado real do trabalho e limitações

**Realizado documentalmente:**
- recuperação e leitura integral do Caderno 123;
- resposta estruturada a A123-01 a A123-10;
- dez contratos candidatos E124-01 a E124-10;
- invariantes, casos-limite, dependências, riscos e critérios de saída;
- matriz A123→E124;
- matriz de dependências;
- dez cenários T124 propostos;
- registro de decisões reservadas e limites.

**Não realizado:**
- aprovação normativa do autor;
- implementação;
- criação ou execução de fixtures;
- testes unitários, integração, propriedade, fuzzing ou testes de segurança;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A123 ou de achados anteriores.

## 10. Conclusão e próxima etapa

O Caderno 124 organiza respostas candidatas para os dez achados A123. O conjunto propõe uma estrutura de contexto decisório, linhagem de transformações, semântica de grafos, disputa de autoridade, finalização lógica, reprodução histórica, revogação downstream, idempotência após restauração, independência probatória e governança de conflitos.

A principal cautela permanece: contratos documentais coerentes não demonstram, por si sós, que uma implementação satisfaz esses contratos. Cada alegação futura deve ser vinculada à evidência adequada e ao nível real de maturidade.

**Estado final:** dez erratas E124 registradas como propostas; A123-01 a A123-10 permanecem ABERTOS; dez cenários T124 propostos e não executados; decisões normativas reservadas ao autor.

**Próxima etapa recomendada:** Caderno Técnico Experimental 125 — revisão adversarial integrada do Caderno 124, buscando contradições entre as erratas, dependências circulares, lacunas de escopo, falhas de composição e critérios de saída não verificáveis. Preservar todos os registros anteriores.
