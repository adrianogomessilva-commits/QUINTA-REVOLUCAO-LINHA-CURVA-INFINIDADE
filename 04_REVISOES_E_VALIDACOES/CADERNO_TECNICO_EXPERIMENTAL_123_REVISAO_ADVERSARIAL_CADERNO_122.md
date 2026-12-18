# Caderno Técnico Experimental 123 — Revisão adversarial integrada do Caderno 122

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; achados e cenários propostos; não aprovada, não implementada e não validada computacionalmente  
**Objeto:** Caderno Técnico Experimental 122 — Errata controlada dos achados A121  
**Base examinada:** conteúdo integral recuperado do arquivo Caderno 122 no repositório GitHub. Blob SHA do objeto examinado: `dc92db8d970fbe18c9a19efcdbf9618ffaf11472`.

## 1. Objetivo, método e limites

Esta revisão examina os dez contratos candidatos E122-01 a E122-10 como um sistema interdependente. O foco não é repetir cada errata, mas procurar ambiguidades residuais, dependências circulares, garantias que ultrapassem suas premissas, lacunas de composição, conflitos temporais, efeitos indiretos e situações em que dois blocos individualmente plausíveis falhem quando combinados.

A análise foi documental e adversarial: leitura do texto recuperado, decomposição de afirmações, comparação entre contratos, construção de contraexemplos conceituais e identificação de condições de saída que ainda não são verificáveis. Não houve execução de código, implementação, criação ou execução de fixtures, testes unitários/de integração/propriedade, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, criptográfica ou de segurança.

**Regra de interpretação:** um achado identifica uma lacuna ou risco documental; não prova a existência de vulnerabilidade em implementação. P0/P1 são prioridades de análise herdadas do contexto do projeto e atribuídas qualitativamente nesta revisão; não são probabilidades, severidades medidas nem resultados de avaliação operacional. Os cenários T123 são propostas, não experimentos.

O Caderno 122 foi recuperado integralmente pelo caminho indicado no repositório. A revisão não afirma ter auditado o repositório inteiro nem todos os cadernos históricos. Fórmulas 001–122 e Cadernos 001–122 são tratados como registros que devem ser preservados, sem apagamento, substituição ou renumeração.

## 2. Síntese executiva

Foram identificados dez achados novos, A123-01 a A123-10. Os principais riscos transversais são:

1. os contratos ainda não definem uma **unidade comum de decisão** que vincule objeto, operação, sujeito, escopo, versão, tempo, evidência e resultado;
2. a separação entre representação original, interpretação, canonicalização e consumo não fecha todos os riscos de transformação, normalização e perda de informação;
3. a agregação de estados não define suficientemente como propagar incerteza, conflito, dependência e resultados parciais em operações compostas;
4. autoridade e namespaces não especificam integralmente a resolução de disputas, a revogação retroativa sob incerteza e a continuidade após comprometimento;
5. aquisição mutável e finalização concorrente ainda não tratam de modo completo a atomicidade entre fonte, manifesto, evidência e publicação de conclusão;
6. políticas temporais e autorização não definem uma decisão reproduzível quando políticas, credenciais e dados são conhecidos em momentos diferentes;
7. revogação, derivados, caches e exportações carecem de um protocolo verificável de propagação e confirmação de recebimento/eliminação;
8. idempotência distribuída não resolve por si só efeitos externos ambíguos, reutilização de chaves e restauração divergente;
9. independência probatória e confiança por componente não especificam um modelo operacional suficiente para dependências correlacionadas e falhas de raiz comum;
10. governança ainda não estabelece um processo de resolução de conflitos entre decisões, versões, exceções, achados e evidências.

Os achados não significam que os dez blocos E122 sejam inúteis. Eles representam uma camada de refinamento necessária antes de qualquer alegação de completude normativa ou de implementação segura.

## 3. Achados adversariais A123

### A123-01 — Ausência de envelope decisório comum e de vínculo integral entre contexto e resultado (P0)

**Blocos relacionados:** E122-01, E122-02, E122-03, E122-05, E122-08 e E122-10.

**Constatação:** E122 define metadados e relações relevantes em diferentes blocos, mas não estabelece um envelope decisório comum obrigatório. Uma decisão pode depender simultaneamente de objeto, operação, identidade, autoridade, política, versão semântica, janela temporal, evidências, cobertura e estado agregado. Sem uma estrutura comum, componentes podem avaliar contextos diferentes e ainda produzir resultados aparentemente compatíveis.

**Contraexemplo conceitual:** um consumidor valida a assinatura usando a versão atual do namespace, aplica uma política publicada posteriormente, consulta um snapshot anterior e registra o resultado sem identificar a combinação exata desses contextos. Outro consumidor reproduz a operação com política e autoridade conhecidas à época e chega a conclusão diferente. Ambos podem alegar ter seguido os respectivos contratos.

**Risco:** resultado não reproduzível; mistura de contexto histórico e atual; atribuição indevida de autoridade; rastreabilidade incompleta; falsa equivalência entre decisões.

**Requisitos candidatos:**
- definir envelope de decisão com identificador, objeto, operação, sujeito/autoridade, escopo, versões de formato/semântica/política, referências temporais, snapshot ou geração, evidências, cobertura, dependências e resultado;
- distinguir contexto solicitado, contexto efetivamente utilizado e contexto indisponível;
- vincular o resultado ao digest/identificador das entradas e das regras aplicadas, sem confundir integridade do envelope com veracidade das entradas;
- permitir reprodução histórica sem substituir a decisão original;
- exigir INDETERMINADO quando faltar campo material ou houver incompatibilidade não resolvida.

**Critérios de saída:** esquema versionado; regras de obrigatoriedade por operação; semântica de campos ausentes; vínculo entre decisão e evidências; exemplos de reprodução histórica; decisão explícita do autor.

**Estado:** ABERTO.

### A123-02 — Transformações sucessivas, perda de informação e divergência entre original, forma tipada e forma canônica (P0)

**Blocos relacionados:** E122-01, E122-04, E122-08 e E122-09.

**Constatação:** E122-01 distingue bytes originais, representação tipada e canonicalização, mas não define completamente a cadeia de transformações, a preservação de informação nem como demonstrar que uma transformação não alterou um atributo semanticamente relevante. E122-04 acrescenta manifestos e correções, enquanto E122-08 depende da integridade da coleta. A composição deixa em aberto transformações realizadas antes da aquisição ou fora do componente que registra a proveniência.

**Contraexemplo conceitual:** uma fonte exporta dados em formato intermediário que normaliza Unicode, elimina campos desconhecidos ou arredonda valores. O sistema preserva fielmente os bytes recebidos, mas não consegue demonstrar se esses bytes já haviam perdido informação em etapa anterior.

**Risco:** cadeia de custódia aparentemente íntegra, porém incompleta; equivalência semântica não demonstrada; assinatura válida sobre representação transformada que não conserva a semântica original.

**Requisitos candidatos:**
- registrar cada transformação relevante como evento com entrada, saída, ferramenta/versão, parâmetros, responsável, tempo e finalidade;
- identificar explicitamente o limite de observação: o sistema pode provar o que recebeu, não necessariamente o que existia na fonte antes da exportação;
- distinguir transformação reversível, parcialmente reversível e irreversível;
- registrar perdas, normalizações, filtros e campos descartados;
- impedir que a expressão “original” seja usada sem qualificador de origem e ponto de aquisição.

**Critérios de saída:** modelo de linhagem de transformações; taxonomia de perdas; vínculo verificável entre artefatos; cenários de exportação com perda; decisão do autor.

**Estado:** ABERTO.

### A123-03 — Propagação de estados em grafos de dependência, ciclos e operações compostas (P0)

**Blocos relacionados:** E122-02, E122-04, E122-06, E122-07, E122-08 e E122-09.

**Constatação:** E122-02 propõe agregação por objeto/operação e matriz de compatibilidade, mas não define como a agregação se comporta em grafos com ciclos, dependências compartilhadas, componentes opcionais, falhas parciais ou operações que alteram o próprio grafo. Uma regra local pode produzir resultados diferentes conforme a ordem de avaliação ou a forma de decomposição.

**Contraexemplo conceitual:** dois relatórios dependem do mesmo artefato; um deles é revogado, enquanto o outro permanece válido. Um agregado intermediário é reutilizado em cache por ambos. Sem regra de escopo e propagação, a revogação pode ser aplicada em excesso ou não alcançar o ramo afetado.

**Risco:** estado global enganoso; dupla contagem; propagação incompleta; resultados não determinísticos; dependências circulares sem resolução.

**Requisitos candidatos:**
- definir grafo versionado de dependências com identidade de aresta, tipo, escopo e validade temporal;
- especificar ciclos permitidos, proibidos e tratamento de ciclos detectados;
- separar estado intrínseco do componente, estado da relação e estado derivado da operação;
- definir propagação por operação, incluindo invalidação, recomputação e preservação de resultados históricos;
- garantir que uma dependência compartilhada não seja contada ou invalidada duas vezes sem regra explícita;
- exigir determinismo ou registrar a razão formal para resultado não determinístico.

**Critérios de saída:** semântica de grafo; política de ciclos; algoritmo/contrato de propagação; regras de cache; cenários de dependência compartilhada e falha parcial; decisão do autor.

**Estado:** ABERTO.

### A123-04 — Disputas de autoridade e revogação sob incerteza temporal ou comprometimento prolongado (P0)

**Blocos relacionados:** E122-03, E122-05, E122-08, E122-09 e E122-10.

**Constatação:** E122-03 distingue tempos de incidente, descoberta, publicação e conhecimento, mas não fecha o procedimento de disputa entre autoridades concorrentes nem o tratamento de registros emitidos durante janela de comprometimento desconhecida. E122-05 preserva incerteza temporal, porém não define como uma decisão deve agir quando o intervalo de comprometimento cruza o instante de emissão.

**Contraexemplo conceitual:** uma credencial é declarada comprometida em data posterior, sem ser possível determinar quando o controle foi perdido. Existem registros assinados antes da descoberta e depois da provável, mas não comprovada, intrusão. A cadeia criptográfica é válida, mas a autoridade efetiva no instante permanece incerta.

**Risco:** aceitar indevidamente registros comprometidos ou invalidar em bloco registros legítimos; disputa de titularidade resolvida por precedência técnica; retroatividade arbitrária.

**Requisitos candidatos:**
- modelar janelas de comprometimento como intervalos incertos e permitir conclusão diferenciada por registro;
- definir estados de autoridade contestada, suspensa, revogada e sob investigação;
- preservar declarações conflitantes e respectivas evidências;
- impedir que uma autoridade resolva unilateralmente disputa sobre sua própria legitimidade sem mecanismo de contestação;
- definir consequências temporais por operação, sem apagar histórico nem presumir validade.

**Critérios de saída:** procedimento de disputa; modelo de janela incerta; regra de decisão por registro e escopo; cadeia de evidências; decisão do autor.

**Estado:** ABERTO.

### A123-05 — Atomicidade lógica entre aquisição, manifesto, evidência e publicação do resultado (P0)

**Blocos relacionados:** E122-04, E122-05, E122-07, E122-08 e E122-10.

**Constatação:** E122-04 trata geração e finalização concorrente; E122-07 trata idempotência; E122-08 trata evidência. Ainda falta um contrato transversal que determine quando a aquisição, seu manifesto, as evidências e a conclusão passam a constituir uma unidade lógica consistente. Uma parte pode ser publicada enquanto outra permanece pendente.

**Contraexemplo conceitual:** o manifesto é finalizado e a conclusão disponibilizada, mas uma página de origem ainda não foi persistida; em paralelo, uma correção é registrada e a operação externa de publicação é repetida após timeout. O sistema pode expor uma conclusão sem conjunto probatório fechado.

**Risco:** conclusão prematura; estado parcialmente publicado; duplicação ou perda de eventos; divergência entre o que foi adquirido e o que foi declarado.

**Requisitos candidatos:**
- definir estados de preparação, validação, commit lógico, publicação, confirmação e compensação;
- identificar o conjunto mínimo de artefatos que compõe uma geração finalizável;
- estabelecer pré-condições para publicação e comportamento diante de falha parcial;
- manter registro de tentativas, resultados desconhecidos e reconciliação;
- não usar “atômico” sem especificar o domínio e a garantia efetivamente oferecida.

**Critérios de saída:** protocolo de finalização; invariantes de consistência; estados intermediários; política de recuperação; cenários de falha em cada fronteira; decisão do autor.

**Estado:** ABERTO.

### A123-06 — Reprodução histórica de autorização com políticas, credenciais e dados conhecidos em tempos diferentes (P0)

**Blocos relacionados:** E122-01, E122-03, E122-05, E122-06, E122-08 e E122-10.

**Constatação:** E122-05 separa regra vigente, regra conhecida e regra consultada posteriormente; E122-06 separa operações de autorização. Contudo, não há procedimento completo para reconstruir a decisão original quando a política foi publicada tardiamente, a credencial foi revogada depois, o dado foi corrigido e a fonte recebeu informação em tempos diferentes.

**Contraexemplo conceitual:** uma exportação ocorreu sob política conhecida pelo serviço, mas uma política anterior foi publicada tardiamente com alegada vigência retroativa. Meses depois, a credencial do solicitante é revogada por comprometimento cuja janela temporal é incerta. A reprodução precisa distinguir legitimidade original, decisão operacional à época e reavaliação atual.

**Risco:** reescrita retroativa de decisões; confusão entre autorização histórica e atual; incapacidade de explicar por que uma operação foi permitida.

**Requisitos candidatos:**
- preservar decisão original e contexto conhecido naquele instante;
- produzir reavaliação separada, identificada como tal, com política e evidências posteriores;
- registrar diferença entre validade jurídica/normativa alegada e conhecimento técnico disponível;
- definir quais operações podem ser reavaliadas e quais efeitos não são reversíveis;
- manter trilha de quem autorizou, quem executou e qual política foi aplicada.

**Critérios de saída:** procedimento de reprodução e reavaliação; modelo de conhecimento temporal; separação de resultados originais e atuais; casos de política tardia e credencial revogada; decisão do autor.

**Estado:** ABERTO.

### A123-07 — Propagação verificável de revogação para derivados, caches, exportações e destinatários externos (P1)

**Blocos relacionados:** E122-06, E122-07, E122-08, E122-09 e E122-10.

**Constatação:** E122-06 reconhece limites de recolhimento e exige linhagem, mas não especifica um protocolo completo de notificação, confirmação, falha, expiração e evidência de propagação. A declaração de revogação no sistema de origem não prova que cópias externas foram eliminadas, bloqueadas ou atualizadas.

**Contraexemplo conceitual:** um relatório derivado foi exportado para um destinatário offline. A origem revoga a autorização, invalida o cache interno e registra a solicitação de recolhimento. O destinatário não confirma recebimento. A interface apresenta “revogado” sem qualificar o alcance real da revogação.

**Risco:** falsa alegação de eliminação; uso continuado de cópias; divergência entre estado de origem e estado downstream; exposição de dados após revogação.

**Requisitos candidatos:**
- distinguir revogação de autorização, bloqueio de acesso, invalidação de derivado, solicitação de eliminação e eliminação confirmada;
- manter inventário de destinatários e dependências downstream conhecido, com limite de completude;
- registrar envio, recebimento, processamento, confirmação, falha e ausência de resposta;
- qualificar o alcance: confirmado, solicitado, pendente, impossível de verificar ou fora do controle;
- impedir declaração global de eliminação quando só há evidência local.

**Critérios de saída:** máquina de estados de propagação; protocolo de confirmação; semântica de ausência de resposta; inventário downstream; cenários de destinatário offline; decisão do autor.

**Estado:** ABERTO.

### A123-08 — Semântica operacional de idempotência, reutilização de chave e reconciliação após restauração (P1)

**Blocos relacionados:** E122-02, E122-03, E122-05, E122-06, E122-07, E122-09 e E122-10.

**Constatação:** E122-07 diferencia resultado desconhecido, recibo, compensação e chave idempotente, mas não define suficientemente o escopo de unicidade da chave, a vinculação ao conteúdo e à autoridade, a retenção após restauração nem a reconciliação entre regiões com históricos divergentes.

**Contraexemplo conceitual:** uma chave idempotente é reutilizada após expiração ou restauração de backup antigo. Uma região acredita que a operação não ocorreu; o provedor externo já a executou. A mesma chave, associada a parâmetros diferentes, produz resultado inesperado.

**Risco:** duplicação de efeitos irreversíveis; supressão indevida de operação legítima; associação errada entre recibo e solicitação; reconciliação impossível.

**Requisitos candidatos:**
- vincular chave a sujeito/autoridade, operação, destino, parâmetros, conteúdo e janela de validade;
- definir escopo de unicidade e retenção mínima coerente com o risco de repetição;
- proibir reutilização ambígua e tratar colisão como conflito;
- preservar tombstones ou registros equivalentes após restauração;
- definir reconciliação com provedor e estado INDETERMINADO quando não houver confirmação;
- documentar limites de garantia por sistema externo.

**Critérios de saída:** contrato de chave; política de retenção e restauração; máquina de estados; reconciliação multirregional; testes futuros de colisão e repetição; decisão do autor.

**Estado:** ABERTO.

### A123-09 — Independência probatória, dependência comum e confiança correlacionada entre fontes/componentes (P1)

**Blocos relacionados:** E122-08, E122-09, E122-01, E122-03 e E122-10.

**Constatação:** E122-08 reconhece correlação entre fontes e E122-09 confiança por componente, mas não define como tratar dependências comuns que contaminam simultaneamente evidência e infraestrutura de verificação. Duas fontes aparentemente independentes podem depender do mesmo relógio, serviço de identidade, pipeline, fornecedor, dataset ou raiz de confiança.

**Contraexemplo conceitual:** duas fontes fornecem confirmações distintas, mas ambas derivam de uma base replicada por um único pipeline comprometido. A cadeia de confiança de ambas também depende da mesma autoridade. A contagem de duas fontes não representa duas linhas probatórias independentes.

**Risco:** falsa corroboração; confiança superestimada; falha comum não detectada; independência declarada sem fundamento.

**Requisitos candidatos:**
- modelar grafo de dependências probatórias e técnicas, com origem, transformação e componentes compartilhados;
- distinguir independência conhecida, dependência conhecida e correlação desconhecida;
- impedir multiplicação de peso probatório apenas pela quantidade de réplicas;
- identificar raízes comuns e cenários de falha correlacionada;
- manter conclusão limitada quando a independência não puder ser estabelecida.

**Critérios de saída:** modelo de dependência comum; critérios de independência; tratamento de correlação desconhecida; cenários de raiz compartilhada; decisão do autor.

**Estado:** ABERTO.

### A123-10 — Resolução de conflitos entre versões, decisões, exceções e estados de achados (P1)

**Blocos relacionados:** E122-01 a E122-10, especialmente E122-10.

**Constatação:** E122-10 prevê governança, dissenso, exceções e reabertura, mas não define uma ordem completa de resolução quando documentos diferentes registram decisões incompatíveis, quando uma exceção conflita com uma regra posterior, quando uma versão é publicada sem aprovação ou quando dois responsáveis reivindicam autoridade decisória.

**Contraexemplo conceitual:** uma decisão aprovada em um registro, uma exceção publicada em outro e uma errata posterior apresentam escopos parcialmente sobrepostos. O sistema não dispõe de regra explícita para precedência, suspensão ou contestação. Uma implementação pode escolher a versão mais recente, embora ela não tenha autoridade ou vigência comprovada.

**Risco:** mudança normativa silenciosa; precedência baseada apenas em data; reabertura inconsistente; divergência entre documentação e comportamento operacional.

**Requisitos candidatos:**
- distinguir publicação, aprovação, vigência, adoção operacional e revogação;
- definir autoridade e escopo de cada decisão;
- registrar conflitos como estado explícito, sem resolver por data ou ordem de chegada;
- definir processo de contestação, suspensão e decisão substitutiva;
- vincular cada achado ao contrato e à versão sob a qual foi avaliado;
- preservar histórico de encerramentos, reaberturas, dissensos e exceções.

**Critérios de saída:** protocolo de conflito; matriz de autoridade; regra de precedência contextual; estados de contestação/suspensão; exemplos de conflito entre versões; decisão do autor.

**Estado:** ABERTO.

## 4. Matriz de rastreabilidade A123 → E122

| Achado | Blocos E122 principalmente envolvidos | Tema central | Prioridade | Estado |
|---|---|---|---|---|
| A123-01 | 01, 02, 03, 05, 08, 10 | envelope decisório comum | P0 | ABERTO |
| A123-02 | 01, 04, 08, 09 | transformações e perda de informação | P0 | ABERTO |
| A123-03 | 02, 04, 06, 07, 08, 09 | propagação em grafos e ciclos | P0 | ABERTO |
| A123-04 | 03, 05, 08, 09, 10 | disputa de autoridade e comprometimento incerto | P0 | ABERTO |
| A123-05 | 04, 05, 07, 08, 10 | atomicidade lógica da finalização | P0 | ABERTO |
| A123-06 | 01, 03, 05, 06, 08, 10 | reprodução histórica de autorização | P0 | ABERTO |
| A123-07 | 06, 07, 08, 09, 10 | propagação downstream de revogação | P1 | ABERTO |
| A123-08 | 02, 03, 05, 06, 07, 09, 10 | idempotência e restauração | P1 | ABERTO |
| A123-09 | 01, 03, 08, 09, 10 | independência e raízes comuns | P1 | ABERTO |
| A123-10 | 01–10 | conflitos normativos e governança | P1 | ABERTO |

A matriz indica relações principais, não exclusividade. Um achado pode depender de mais de um bloco e uma errata pode contribuir para vários achados.

## 5. Matriz de dependências e propagação

| Achado | Depende de | Pode afetar |
|---|---|---|
| A123-01 | identidade, versões, tempo, evidência e governança | todas as decisões e relatórios |
| A123-02 | aquisição, transformações, canonicalização e custódia | integridade, equivalência e proveniência |
| A123-03 | grafo, estados, caches e operações compostas | agregação, revogação e relatórios |
| A123-04 | autoridade, tempo incerto e evidência | validade de registros e assinaturas |
| A123-05 | aquisição, manifesto, idempotência e publicação | completude e conclusões finais |
| A123-06 | políticas, credenciais e conhecimento temporal | autorização histórica e reavaliação |
| A123-07 | linhagem, destinatários e confirmação | confidencialidade, retenção e revogação |
| A123-08 | identidade da operação, persistência e provedor externo | efeitos duplicados ou omitidos |
| A123-09 | proveniência e grafo de dependências comuns | força e independência das conclusões |
| A123-10 | autoridade normativa, versões e dissenso | todos os encerramentos e mudanças |

**Dependência crítica transversal:** A123-01 e A123-10 condicionam a interpretação dos demais, pois sem contexto decisório e governança de versões não é possível saber qual contrato foi aplicado, por quem, em que escopo e sob qual autoridade. Isso não autoriza encerrar os demais achados; apenas indica precedência de análise.

## 6. Cenários T123 — propostas documentais, não executadas

| ID | Cenário adversarial combinado | Achados examinados |
|---|---|---|
| T123-01 | dois consumidores interpretam o mesmo artefato com versões distintas; a decisão não registra a política, o namespace e o snapshot efetivamente usados | A123-01, A123-02, A123-06 |
| T123-02 | exportação de origem normaliza e elimina campos; bytes recebidos são preservados e assinados, mas a cadeia anterior não é documentada | A123-02, A123-09 |
| T123-03 | grafo com dependência compartilhada e ciclo parcial recebe revogação enquanto um agregado está em cache | A123-03, A123-07 |
| T123-04 | credencial comprometida em intervalo incerto assina registros sob duas autoridades que reivindicam o mesmo namespace | A123-04, A123-10 |
| T123-05 | manifesto finalizado antes da persistência de uma evidência; timeout gera repetição de publicação e correção concorrente | A123-05, A123-08 |
| T123-06 | política retroativa é publicada depois de uma exportação; credencial é revogada posteriormente e os dados de origem são corrigidos | A123-06, A123-10 |
| T123-07 | destinatário externo permanece offline após revogação; cache interno é invalidado, mas não há confirmação de eliminação externa | A123-07, A123-09 |
| T123-08 | chave idempotente é reutilizada após restauração de backup antigo e o provedor externo apresenta recibo tardio | A123-05, A123-08 |
| T123-09 | várias fontes aparentemente independentes compartilham pipeline, relógio e raiz de confiança comprometidos | A123-02, A123-04, A123-09 |
| T123-10 | exceção, errata e decisão de aprovação conflitantes são publicadas em sequência diferente em duas réplicas | A123-01, A123-10 |

**Estado dos T123:** cenários apenas descritos. Não foram transformados em fixtures, executados ou avaliados por ferramenta.

## 7. Recomendações de sequência documental

1. Tratar A123-01 como questão estrutural para definir o envelope decisório comum, sem presumir que ele substituirá os contratos específicos.
2. Tratar A123-10 como governança transversal: autoridade, publicação, aprovação, vigência, contestação e reabertura.
3. Refinar A123-02 e A123-05 para fechar a cadeia entre aquisição, transformações, manifesto, evidência e publicação.
4. Refinar A123-03, A123-06 e A123-07 para compor estados, autorização, grafos, derivados e revogação.
5. Refinar A123-04, A123-08 e A123-09 para autoridade incerta, efeitos distribuídos, recuperação e dependências comuns.

Esta ordem é recomendação técnica documental, não aprovação normativa nem autorização para implementação.

## 8. Decisões reservadas ao autor

Permanecem reservadas ao autor:
- aprovar ou rejeitar cada achado e cada requisito candidato;
- decidir se será adotado um envelope decisório comum e qual será seu esquema;
- escolher modelos de transformação, canonicalização e preservação;
- aprovar semântica de grafos, ciclos, propagação e agregação;
- definir procedimento de disputa de autoridade e tratamento de comprometimento;
- escolher o significado e as garantias de atomicidade lógica;
- definir a reprodução histórica de decisões de autorização;
- aprovar o alcance e a terminologia de revogação downstream;
- definir escopo, retenção e garantias de idempotência;
- aprovar critérios de independência probatória e confiança correlacionada;
- estabelecer autoridade e precedência para conflitos normativos.

Nenhuma escolha de algoritmo, tecnologia, infraestrutura, padrão jurídico, certificação ou fornecedor é feita por este documento.

## 9. Preservação e relação com o histórico

Este caderno é aditivo. Não substitui nem renumera Fórmulas 001–122 ou Cadernos 001–122. Os achados A121 permanecem conforme o estado registrado no Caderno 122: ABERTOS. Os achados A123 também permanecem ABERTOS até que existam critérios aprovados, evidências adequadas e decisão explícita.

Nenhum achado anterior é encerrado por inferência. A identificação de um novo achado não prova que exista defeito implementado; indica que o contrato documental ainda não eliminou a ambiguidade ou o risco conceitual descrito.

## 10. Estado real e limitações

**Realizado:**
- recuperação do conteúdo do Caderno 122 no GitHub;
- revisão adversarial documental dos dez blocos E122;
- formulação de dez achados A123;
- matrizes de rastreabilidade e dependências;
- dez cenários T123 propostos;
- registro de limites e decisões reservadas ao autor.

**Não realizado:**
- aprovação normativa;
- implementação;
- criação ou execução de fixtures;
- testes automatizados, fuzzing ou testes de segurança;
- prova formal ou análise matemática de propriedades;
- benchmark ou comparação diferencial;
- auditoria independente;
- validação operacional, criptográfica ou computacional;
- encerramento de A121 ou A123.

A revisão depende do texto documental recuperado. Não constitui auditoria completa do repositório, da arquitetura implementada ou de sistemas em produção.

## 11. Conclusão e próxima etapa

O Caderno 122 tornou mais explícitos os contratos candidatos para interpretação, estados, autoridade, aquisição, tempo, autorização, idempotência, evidência, confiança e governança. A revisão integrada mostra que ainda é necessário fechar as interfaces entre esses contratos: contexto decisório comum, cadeia de transformações, propagação em grafos, autoridade sob incerteza, atomicidade lógica, reprodução histórica, revogação downstream, idempotência após restauração, dependências comuns e resolução de conflitos normativos.

**Estado final:** dez achados A123-01 a A123-10 registrados e ABERTOS; dez cenários T123 propostos e não executados; nenhuma errata E122 declarada aprovada ou resolvida por esta revisão.

**Próxima etapa recomendada:** Caderno Técnico Experimental 124 — errata controlada dos achados A123, com respostas candidatas, invariantes, casos-limite, dependências, riscos remanescentes, critérios de saída e decisões reservadas ao autor. Preservar integralmente os registros anteriores.
