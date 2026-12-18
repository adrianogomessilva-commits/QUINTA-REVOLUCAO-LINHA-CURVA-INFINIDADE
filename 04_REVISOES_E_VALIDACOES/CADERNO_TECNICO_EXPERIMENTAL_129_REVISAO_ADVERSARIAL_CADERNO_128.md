# Caderno Técnico Experimental 129 — Revisão adversarial integrada do Caderno 128

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão documental adversarial; achados novos; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 128 — Errata Controlada dos Achados A127  
**Objeto examinado:** arquivo integral recuperado; Blob SHA `b9c1da800615f0604359f0676f83260d122edf78`; 38.037 caracteres.

## 1. Objetivo, escopo e limites

Esta revisão procura falhas residuais, ambiguidades, dependências circulares, premissas implícitas e condições de falha que podem persistir mesmo se os dez contratos candidatos E128 forem adotados literalmente. O exame é adversarial: considera interpretações desfavoráveis, eventos concorrentes, evidências incompletas, autoridades em conflito, fontes mutáveis e efeitos fora do domínio controlado.

O Caderno 128 foi recuperado e examinado integralmente como documento. Esta atividade não examinou implementação executável, infraestrutura, repositório inteiro, sistemas externos, chaves, configuração de produção ou comportamento operacional. Portanto, os achados abaixo são **achados documentais sobre lacunas de especificação**, não vulnerabilidades operacionais comprovadas.

**Limites explícitos:** não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, computacional, criptográfica ou de segurança. Os cenários T129 são propostas, não experimentos. Não se afirma que qualquer falha descrita tenha ocorrido em sistema real.

Preservar Fórmulas 001–122 e Cadernos 001–128 sem apagamento, substituição ou renumeração. Este Caderno 129 é aditivo. A autoria e todas as decisões normativas permanecem com Adriano Gomes da Silva.

## 2. Critério de prioridade e vocabulário

- **P0:** lacuna transversal que pode invalidar uma garantia central ou permitir decisão irreversível sob premissas inconsistentes; prioridade documental máxima.
- **P1:** lacuna relevante, normalmente dependente de contexto ou de uma combinação de blocos, que pode comprometer rastreabilidade, cobertura ou interpretação.
- **ABERTO:** não há evidência suficiente para considerar o achado atendido.
- **INDETERMINADO:** os dados ou a semântica disponíveis não permitem conclusão segura.
- **Contrato candidato:** proposta para avaliação; não equivale a norma aprovada.
- **Vulnerabilidade comprovada:** exige evidência reproduzível de comportamento em implementação identificada; não é sinônimo de risco teórico.
- **Evidência documental observada:** conteúdo efetivamente localizado no Caderno 128; não prova implementação nem comportamento de runtime.

As prioridades são classificações desta revisão documental e não representam decisão normativa do autor.

## 3. Achados adversariais A129

### A129-01 — Canonicalização, identidade semântica e negociação de versões não possuem uma raiz normativa única

**Prioridade:** P0.  
**Referência:** E128-01, em interação com E128-02, E128-04, E128-08 e E128-10.

**Condição de falha:** produtores e consumidores calculam ou interpretam a identidade de um perfil a partir de representações diferentes; extensões, valores padrão, campos omitidos, ordenação, normalização Unicode, unidades, aliases ou regras de compatibilidade alteram a semântica sem alterar a identidade declarada — ou alteram o digest sem mudança semântica relevante. Um perfil pode ainda ser aceito por negociação enquanto a autoridade que o publicou está contestada.

**Consequência:** duas partes podem afirmar conformidade com o “mesmo” perfil sem compartilhar a mesma interpretação; uma migração ou retirada pode afetar componentes de maneira divergente. Digest, versão e nome lógico podem produzir sinais contraditórios.

**Contraexemplo/caso-limite:** um campo opcional omitido recebe valor padrão 0 em um consumidor e “desconhecido” em outro; ambos registram o mesmo identificador lógico e uma versão nominal idêntica. Outro caso: extensão desconhecida é ignorada por um parser e aplicada por outro.

**Evidência documental observada:** E128-01 exige regra própria de representação/canonicalização, versão do formato, semântica normativa, extensões e identidade separada do parser. Entretanto, o Caderno 128 não estabelece uma única raiz normativa que determine precedência entre especificação semântica, canonicalizador, digest, registro de versões, negociação e autoridade de publicação. E128-01 também remete a E128-04 e E128-10, cujas decisões continuam candidatas.

**Lacuna/limite:** não foi examinado código de canonicalização, algoritmo de digest, parser ou negociação real. Não há evidência de colisão ou divergência operacional.

**Recomendação para Caderno 130:** definir um modelo explícito de identidade em camadas: identidade de bytes, identidade da definição semântica, identidade da implementação e identidade da aprovação. Especificar canonicalização determinística e vetores negativos/positivos; regras de campos ausentes, defaults, extensões, unidades e normalização; precedência de autoridade e política de negociação. Definir que igualdade em uma camada não implica igualdade nas demais. Manter decisão final reservada ao autor.

**Estado:** ABERTO.

### A129-02 — Vínculo transacional não define suficientemente causalidade, completude e confiança da evidência

**Prioridade:** P0.  
**Referência:** E128-02, em interação com E128-01, E128-04, E128-06, E128-09 e E128-10.

**Condição de falha:** o envelope de execução registra identificadores e digests válidos, mas não consegue demonstrar que a saída foi produzida a partir das entradas, parâmetros, perfil e ambiente declarados; ou a evidência foi emitida por componente comprometido, relógio inconsistente, processo intermediário ou autoridade não reconhecida.

**Consequência:** associação formalmente íntegra pode ser confundida com causalidade ou correção. Um recibo autêntico pode comprovar apenas que determinado agente emitiu uma declaração, não que a operação alegada ocorreu como descrita.

**Contraexemplo/caso-limite:** uma execução referencia o digest correto da entrada, mas a ferramenta lê um arquivo temporário diferente; a atestação mede o host, não o processo nem os parâmetros efetivos. Outro caso: um recibo assinado é válido, porém a chave foi posteriormente declarada comprometida.

**Evidência documental observada:** E128-02 diferencia digest de vínculo causal, pede atestação com escopo e raiz de confiança e prevê recibos órfãos e evidência incompleta. E128-04 trata autoridade contestada; E128-06 trata proveniência. Não há, contudo, um contrato integrado que defina o que constitui evidência causal suficiente, como se demonstra completude do conjunto de entradas/saídas ou como se reavalia evidência quando a raiz de confiança muda.

**Lacuna/limite:** nenhuma atestação, chave, ferramenta ou execução foi inspecionada. O achado não afirma que a atestação existente seja inválida.

**Recomendação para Caderno 130:** decompor a alegação “execução comprovada” em alegações menores: identidade, integridade, origem, causalidade, completude, ambiente, autoridade e semântica. Para cada uma, definir evidência mínima, limites e estados inconclusivos. Criar modelo de ameaça para componentes de coleta e atestação, incluindo comprometimento posterior, rotação/revogação de chaves e lacunas entre processo medido e processo executado.

**Estado:** ABERTO.

### A129-03 — Semântica de ponto fixo não define suficientemente o significado de resultado admissível sob recursos limitados

**Prioridade:** P0.  
**Referência:** E128-03, em interação com E128-05, E128-07, E128-09 e E128-10.

**Condição de falha:** a avaliação de um grafo é interrompida por limite de tempo, memória, orçamento, indisponibilidade ou alteração concorrente; o sistema retorna um conjunto parcial ou uma aproximação cuja relação com o resultado matemático pretendido não está definida. Diferentes estratégias de atualização podem produzir resultados distintos.

**Consequência:** uma saída parcial pode ser tratada como resultado final, ou resultados não comparáveis podem ser apresentados como equivalentes. A palavra “convergência” pode encobrir convergência numérica, estabilização operacional, ponto fixo matemático ou mera ausência de novas atualizações.

**Contraexemplo/caso-limite:** uma fila de trabalho fica temporariamente vazia enquanto mensagens atrasadas ainda podem chegar; a implementação declara estabilização. Outro caso: um algoritmo aproxima um ponto fixo dentro de tolerância numérica, mas o contrato não define métrica, tolerância ou erro máximo.

**Evidência documental observada:** E128-03 distingue existência, unicidade e terminação; prevê limite de iteração, parcialidade, múltiplos pontos fixos e reprodutibilidade. Não fixa, porém, uma semântica comum para orçamento esgotado, tolerância numérica, filas distribuídas aparentemente vazias, estabilidade temporária, aproximação ou retomada após interrupção.

**Lacuna/limite:** não foram fornecidos grafos, operadores, provas matemáticas ou implementações para análise. Não há resultado numérico a validar.

**Recomendação para Caderno 130:** separar formalmente resultado exato, resultado aproximado com limite de erro demonstrado, estado estável sob snapshot, resultado parcial, interrompido e indeterminado. Definir orçamento, métrica, tolerância, condição de quiescência, snapshot do grafo e semântica de retomada por classe de operação. Não permitir promoção automática de parcial para final.

**Estado:** ABERTO.

### A129-04 — Governança de autoridade não fecha o problema de bootstrap, sucessão e conflito entre domínios

**Prioridade:** P0.  
**Referência:** E128-04, em interação com E128-01, E128-02, E128-08 e E128-10.

**Condição de falha:** a autoridade necessária para validar uma transição é justamente a autoridade contestada; não existe raiz alternativa previamente reconhecida, ou diferentes domínios possuem autoridades válidas com escopos sobrepostos e decisões incompatíveis.

**Consequência:** o sistema pode ficar sem capacidade legítima de recuperação, aceitar sucessor autoproclamado ou manter operações críticas em estado ambíguo. Uma regra técnica de emergência pode resolver disponibilidade à custa de legitimidade não demonstrada.

**Contraexemplo/caso-limite:** duas autoridades apresentam cadeias de sucessão distintas, ambas com assinaturas tecnicamente válidas; não existe regra anterior que determine qual jurisdição ou escopo prevalece. Outro caso: a autoridade de recuperação está offline e a política de emergência expirou.

**Evidência documental observada:** E128-04 prevê autoridade contestada, sucessão, emergência, expiração, operações restritas e revalidação histórica, mas deixa o conjunto final de estados e a autoridade de transição sujeitos à aprovação normativa. E128-10 exige autoridade e evidência para transições, sem resolver a raiz de bootstrap quando as próprias regras de autoridade são contestadas.

**Lacuna/limite:** nenhuma estrutura institucional, jurídica ou operacional de autoridade foi fornecida para exame. Não cabe a esta revisão escolher uma autoridade legítima.

**Recomendação para Caderno 130:** formular explicitamente o problema de bootstrap e os limites do sistema quando não houver decisão legítima demonstrável. Definir domínios, escopos, precedência, reconhecimento mútuo, dissenso, quorum se aplicável, recuperação fora de banda e operações proibidas durante conflito. Incluir a possibilidade válida de suspensão prolongada/INDETERMINADO, sem inventar sucessor.

**Estado:** ABERTO.

### A129-05 — Completude e cobertura não definem suficientemente o denominador, a mutabilidade e a população inacessível

**Prioridade:** P1.  
**Referência:** E128-05, em interação com E128-02, E128-06, E128-07, E128-08 e E128-09.

**Condição de falha:** o universo declarado muda durante a coleta, os identificadores são reutilizados, itens são removidos ou ocultados, ou a origem fornece contagens incompatíveis com os registros adquiridos. A cobertura é calculada sobre um denominador que não representa o universo relevante.

**Consequência:** percentual de cobertura aparentemente preciso, porém sem significado estável; omissões podem desaparecer do relatório por alteração do denominador ou por falta de acesso.

**Contraexemplo/caso-limite:** um inventário informa 1.000 itens, mas 100 são removidos durante paginação e 50 são criados; a coleta termina com 950 itens distintos. O relatório apresenta 100% porque usa apenas o conjunto retornado como denominador. Outro caso: itens inacessíveis são excluídos da contagem sem registro.

**Evidência documental observada:** E128-05 distingue universo declarado, enumeração, itens adquiridos, validados, lacunas e classes não observáveis; alerta contra universo circular. Ainda não especifica como versionar denominadores mutáveis, reconciliar identidades reutilizadas ou quantificar população inacessível sem convertê-la em zero.

**Lacuna/limite:** não foi examinada API ou fonte concreta; não se conhece universo real nem taxa de omissão.

**Recomendação para Caderno 130:** exigir identificador e versão do universo, janela temporal, política de inclusão/exclusão, tratamento de tombstones, identidade de item, snapshot ou limites de consistência, reconciliação de contagens e categoria explícita para inacessíveis. Toda métrica de cobertura deve apresentar numerador, denominador, data, método e limites; quando o denominador não for demonstrável, não publicar percentual conclusivo.

**Estado:** ABERTO.

### A129-06 — Reconstrução temporal mistura tempo do evento, tempo de registro e tempo de conhecimento sem regra de conflito

**Prioridade:** P1.  
**Referência:** E128-06, em interação com E128-02, E128-04, E128-05, E128-09 e E128-10.

**Condição de falha:** fontes registram horários divergentes, fusos ou relógios não confiáveis; uma evidência chega tardiamente, é corrigida ou contestada; o sistema reconstrói retrospectivamente o que era conhecido sem distinguir o que ocorreu, o que foi registrado e o que estava disponível a cada agente.

**Consequência:** cronologia pode aparentar precisão inexistente; inferências históricas podem ser alteradas retroativamente sem explicitar a incerteza e o ponto de vista temporal.

**Contraexemplo/caso-limite:** um documento é datado em 10 de maio, recebido em 14 de maio e autenticado em 20 de maio; uma reconstrução afirma que a informação era conhecida no dia 10. Outro caso: dois relógios com desvio desconhecido ordenam eventos de maneira oposta.

**Evidência documental observada:** E128-06 separa evento, relato, inferência, recepção demonstrada e reconstrução histórica, e exige versionamento. O documento não fixa um modelo temporal comum para relógios incertos, intervalos, ordem parcial, correções retroativas ou divergência entre tempos declarados e tempos comprovados.

**Lacuna/limite:** não foram examinados registros de eventos ou fontes temporais reais. Nenhuma cronologia concreta foi validada.

**Recomendação para Caderno 130:** adotar modelo temporal com campos distintos para tempo do evento, tempo de observação/recepção, tempo de registro, tempo de validação e tempo da inferência. Permitir intervalos e ordem parcial; registrar fonte e incerteza do relógio; preservar versões “conhecido naquele momento” e “reconstruído com evidência posterior”. Definir política de correção sem sobrescrita histórica.

**Estado:** ABERTO.

### A129-07 — Linhagem de derivados não estabelece fronteira observável nem semântica de confirmação externa

**Prioridade:** P1.  
**Referência:** E128-07, em interação com E128-05, E128-08, E128-09 e E128-10.

**Condição de falha:** um sistema registra transformações e destinos conhecidos, mas cópias, capturas, exportações, memória transitória, treinamento, backups ou derivados fora do domínio controlado não são observáveis; um destino confirma recebimento de pedido, não a execução da ação.

**Consequência:** uma declaração de alcance global pode exceder a evidência disponível. “Eliminado”, “revogado”, “inutilizado” e “não acessível” podem ser confundidos apesar de representarem efeitos distintos.

**Contraexemplo/caso-limite:** um provedor confirma que recebeu uma solicitação de eliminação, mas não fornece confirmação por objeto/versão; um backup imutável conserva cópia até expiração. Outro caso: um derivado agregado não permite reconstruir quais entradas contribuíram para ele.

**Evidência documental observada:** E128-07 distingue bloqueio, revogação, invalidação, notificação, solicitação e confirmação de eliminação; inclui destinos desconhecidos e cobertura da linhagem. Não define, porém, uma fronteira de observabilidade, níveis de garantia do provedor, nem como relatar derivações sem proveniência completa.

**Lacuna/limite:** não foram acessados sistemas downstream, provedores, backups ou caches. Não se afirma que qualquer dado esteja retido.

**Recomendação para Caderno 130:** definir fronteira de controle e observabilidade por destino; níveis de confirmação (pedido aceito, ação iniciada, ação concluída, verificação independente ou não verificável); escopo temporal; classes de retenção; e linguagem permitida para cada evidência. Quando a linhagem for incompleta, declarar alcance limitado, sem generalização global.

**Estado:** ABERTO.

### A129-08 — Semântica de operação distribuída não resolve efeitos externos não idempotentes e compensações ambíguas

**Prioridade:** P1.  
**Referência:** E128-08, em interação com E128-02, E128-04, E128-05, E128-07 e E128-10.

**Condição de falha:** uma operação externa é aceita, mas a confirmação se perde; uma restauração ou retry emite novo pedido; o provedor não oferece idempotência nem consulta conclusiva; uma compensação posterior não desfaz completamente o efeito inicial.

**Consequência:** duplicação de efeito, efeito omitido, compensação parcial ou estado remoto impossível de determinar. A identidade global da operação, isoladamente, não garante que o provedor a respeite.

**Contraexemplo/caso-limite:** solicitação de pagamento ou publicação é processada externamente, mas a resposta expira; o sistema repete a operação com novo identificador e depois recebe dois recibos. Outro caso: o provedor confirma cancelamento, mas a ação já desencadeou processo downstream irreversível.

**Evidência documental observada:** E128-08 distingue tentativa, aceitação e efeito confirmado, alerta contra “exatamente uma vez” e pede política explícita para provedores sem consulta/idempotência. O contrato ainda não estabelece classes de reversibilidade, semântica de compensação, janela de incerteza nem procedimento de contenção após efeito possivelmente duplicado.

**Lacuna/limite:** nenhum provedor ou efeito real foi testado. Os exemplos são hipotéticos.

**Recomendação para Caderno 130:** classificar operações por reversibilidade, idempotência, observabilidade e impacto; definir política de retry por classe; manter estado “efeito remoto desconhecido” quando necessário; especificar compensação como novo evento, nunca como apagamento do evento original; e exigir aprovação humana para repetir ações potencialmente irreversíveis quando não houver consulta conclusiva.

**Estado:** ABERTO.

### A129-09 — Independência probatória não define adequadamente dependência desconhecida e evidência negativa

**Prioridade:** P1.  
**Referência:** E128-09, em interação com E128-01, E128-02, E128-04, E128-05, E128-06 e E128-07.

**Condição de falha:** várias fontes parecem distintas, mas compartilham dados, infraestrutura, financiadores, sensores, modelos, autoridades ou cadeia de transformação; relações não conhecidas são tratadas como inexistentes. Evidência contrária ou ausência de evidência não recebe tratamento simétrico.

**Consequência:** multiplicidade documental pode ser confundida com confirmação independente; a síntese pode superestimar confiança e esconder dependências ou contradições.

**Contraexemplo/caso-limite:** cinco relatórios citam cinco instituições, mas todos reproduzem a mesma base primária; a matriz conta cinco fontes. Outro caso: uma busca não encontra dependência, mas o acesso às relações societárias ou à cadeia de dados é incompleto.

**Evidência documental observada:** E128-09 exige alegação e dimensão, raízes comuns, dependências transitivas, estados desconhecidos e proíbe escore sem método. Não fixa critérios de evidência negativa, profundidade mínima de investigação, representação de dependência desconhecida ou regra para fontes parcialmente independentes.

**Lacuna/limite:** não foram investigadas fontes concretas nem suas relações. Nenhuma conclusão de independência foi produzida.

**Recomendação para Caderno 130:** modelar dependências conhecidas, suspeitas, descartadas sob evidência e não investigadas; registrar profundidade e cobertura da investigação; diferenciar ausência de evidência de evidência de ausência; preservar contradições; e apresentar a conclusão por alegação/dimensão, sem escore agregado até aprovação de método e validação.

**Estado:** ABERTO.

### A129-10 — Máquina integrada de estados carece de semântica formal para concorrência, revogação e invariantes transversais

**Prioridade:** P0.  
**Referência:** E128-10, em interação com todos os blocos E128-01 a E128-09.

**Condição de falha:** entidades distintas avançam em paralelo e cada bloco aplica transições localmente válidas, mas a combinação produz estado global incoerente; uma aprovação é revogada durante uma operação, evidência expira ou uma dependência muda depois de uma decisão ter sido tomada.

**Consequência:** painel ou consumidor pode exibir maturidade, autorização ou conclusão que já não é válida no contexto atualizado. Uma sequência de eventos válida localmente pode violar uma invariante transversal.

**Contraexemplo/caso-limite:** um perfil é aprovado, uma execução inicia, a autoridade é contestada e a aprovação do perfil é suspensa antes da emissão do resultado; o contrato não define se a execução termina, é congelada ou fica em quarentena. Outro caso: evidência é aceita sob uma versão anterior do universo e reutilizada após alteração do denominador.

**Evidência documental observada:** E128-10 distingue entidades e estados, exige dependências bloqueantes, expiração, rollback e reabertura, e adverte contra selo global de maturidade. Ainda não apresenta uma semântica de concorrência, ordem de eventos, invalidação por mudança de dependência, revalidação de decisões derivadas ou invariantes globais verificáveis.

**Lacuna/limite:** não existe máquina de estados implementada examinada; não foram executadas transições nem testes de concorrência.

**Recomendação para Caderno 130:** especificar modelo de eventos e transições com versões/épocas, precondições, pós-condições e invariantes globais; definir o que acontece quando autoridade, perfil, universo, evidência ou dependência muda durante operação; distinguir validade histórica da validade atual; estabelecer revalidação, quarentena, suspensão e rollback sem apagar eventos anteriores. Incluir matriz de conflitos e transições concorrentes.

**Estado:** ABERTO.

## 4. Matriz de rastreabilidade E128 → A129

| Bloco de origem | Achado novo | Núcleo da lacuna | Prioridade |
|---|---|---|---|
| E128-01 | A129-01 | identidade semântica e canonicalização | P0 |
| E128-02 | A129-02 | causalidade e confiança da evidência | P0 |
| E128-03 | A129-03 | parcialidade e semântica de convergência | P0 |
| E128-04 | A129-04 | bootstrap e conflito de autoridade | P0 |
| E128-05 | A129-05 | denominador e universo mutável | P1 |
| E128-06 | A129-06 | modelo temporal e conhecimento histórico | P1 |
| E128-07 | A129-07 | fronteira de observabilidade downstream | P1 |
| E128-08 | A129-08 | efeitos externos e compensação | P1 |
| E128-09 | A129-09 | dependência desconhecida e evidência negativa | P1 |
| E128-10 | A129-10 | concorrência e invariantes globais | P0 |

A matriz indica o bloco principal de origem, não exclusividade. Cada achado envolve dependências cruzadas; nenhum deve ser considerado resolvido por uma alteração isolada.

## 5. Matriz de dependências cruzadas A129

| Achado | Dependências relevantes | Motivo |
|---|---|---|
| A129-01 | A129-02, A129-04, A129-10 | identidade depende de autoridade, execução e transições |
| A129-02 | A129-01, A129-04, A129-06, A129-09, A129-10 | causalidade, confiança, tempo e proveniência |
| A129-03 | A129-05, A129-07, A129-09, A129-10 | universo do grafo, derivados, evidência e estado |
| A129-04 | A129-01, A129-02, A129-08, A129-10 | raiz de confiança, atestação e efeitos |
| A129-05 | A129-02, A129-06, A129-07, A129-08, A129-09 | aquisição, temporalidade, linhagem e cobertura |
| A129-06 | A129-02, A129-04, A129-05, A129-09, A129-10 | confiança temporal, autoridade e revisão |
| A129-07 | A129-05, A129-08, A129-09, A129-10 | cobertura, operações externas e síntese |
| A129-08 | A129-02, A129-04, A129-05, A129-07, A129-10 | recibos, autoridade, destinos e estados |
| A129-09 | A129-01, A129-02, A129-04, A129-05, A129-06, A129-07 | proveniência e dependência de fontes |
| A129-10 | todos os achados | coerência global e concorrência |

**Risco de circularidade:** A129-10 depende de contratos e estados definidos pelos demais; os demais, por sua vez, dependem de autoridade, identidade e transições de A129-10. Caderno 130 deve tratar primeiro de um núcleo mínimo de vocabulário e invariantes, sem fingir que a circularidade desaparece por escolher uma ordem linear. Uma opção é estabelecer dependências provisórias e explicitamente não normativas para análise, aguardando decisão do autor.

## 6. Cenários T129 — propostas para futura especificação, não executadas

| ID | Cenário adversarial combinado | Blocos principais |
|---|---|---|
| T129-01 | dois consumidores interpretam defaults e extensões de forma diferente, embora aceitem o mesmo identificador de perfil | A129-01, A129-10 |
| T129-02 | atestação íntegra aponta para execução cujo processo consumiu entrada temporária diferente da declarada | A129-02, A129-01 |
| T129-03 | cálculo distribuído atinge quiescência aparente com mensagens atrasadas e limite de recursos | A129-03, A129-05 |
| T129-04 | duas autoridades tecnicamente válidas reivindicam sucessão e escopos sobrepostos | A129-04, A129-01 |
| T129-05 | universo muda durante paginação e itens inacessíveis são excluídos do denominador | A129-05, A129-06 |
| T129-06 | evidência tardia contradiz cronologia anterior com relógios de incerteza diferente | A129-06, A129-02 |
| T129-07 | provedor confirma recebimento de solicitação, mas não comprova ação sobre cópias e derivados | A129-07, A129-05 |
| T129-08 | efeito externo ocorre, confirmação se perde e retry/compensação produz estado remoto ambíguo | A129-08, A129-04 |
| T129-09 | múltiplos relatórios compartilham fonte primária não identificada e evidência contrária é inacessível | A129-09, A129-05 |
| T129-10 | autoridade e perfil são suspensos durante execução enquanto evidência e painel avançam em paralelo | A129-10, A129-01, A129-02, A129-04 |

**Estado dos T129:** dez cenários propostos para futura formalização. Nenhum fixture foi criado; nenhum teste foi executado; não há resultado experimental.

## 7. Separação entre achado documental e vulnerabilidade operacional

Os dez itens A129 descrevem condições em que os contratos documentais do Caderno 128 ainda deixam espaço para interpretações incompatíveis ou garantias excessivas. Isso permite classificá-los como achados de especificação.

Não há, neste trabalho, demonstração de que uma implementação real:
- execute canonicalização divergente;
- associe recibos à execução errada;
- produza falso ponto fixo;
- aceite autoridade ilegítima;
- calcule cobertura incorretamente;
- reconstrua cronologia falsa;
- deixe cópias sem tratamento;
- duplique efeitos externos;
- superestime independência probatória;
- ou viole transições globais.

Qualquer afirmação dessa natureza exigirá sistema identificado, versão, configuração, evidência reproduzível, método de teste e análise dos limites. Até lá, usar “risco”, “condição de falha” ou “lacuna documental”, não “vulnerabilidade comprovada”.

## 8. Decisões reservadas ao autor

Permanecem reservadas ao autor a aprovação, rejeição, alteração ou priorização das recomendações; a escolha de modelo de identidade, algoritmos, autoridades, semântica matemática, política temporal, limites de observabilidade, coordenação externa, método probatório, máquina de estados e critérios de maturidade.

Este caderno não escolhe tecnologia, algoritmo criptográfico, fornecedor, infraestrutura, jurisdição, padrão regulatório, certificação ou autoridade institucional. Nenhuma recomendação é considerada aprovada por ter sido registrada.

## 9. Estado dos achados e preservação histórica

- **A129-01 a A129-10:** novos achados documentais, todos ABERTOS.
- **A127-01 a A127-10:** permanecem ABERTOS, conforme Caderno 128.
- **A125-01 a A125-10:** conservam os estados previamente registrados; não foram reavaliados nem encerrados por este caderno.
- Achados anteriores não mencionados conservam seus estados históricos.
- E128-01 a E128-10 permanecem propostas candidatas; esta revisão não as aprova nem as substitui.
- Fórmulas 001–122 e Cadernos 001–128 devem permanecer preservados sem apagamento, substituição ou renumeração. Caderno 129 é aditivo.

## 10. Estado real do trabalho

**Realizado documentalmente:**
- recuperação do Caderno 128 integral, com 38.037 caracteres;
- leitura e revisão adversarial de seus dez blocos E128;
- identificação de dez lacunas residuais A129;
- classificação documental P0/P1 com justificativas;
- registro de condições de falha, consequências, contraexemplos, evidências documentais e limites;
- matriz E128→A129;
- matriz de dependências cruzadas;
- dez cenários T129 propostos;
- distinção expressa entre achados documentais e vulnerabilidades operacionais comprovadas.

**Não realizado:**
- aprovação normativa do autor;
- implementação de qualquer recomendação;
- criação ou execução de fixtures;
- testes unitários, integração, concorrência, propriedade, fuzzing ou segurança;
- prova formal, benchmark ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A129, A127, A125 ou de qualquer achado anterior.

## 11. Conclusão e próxima etapa

A revisão identifica dez pontos em que contratos mais detalhados ainda precisam de fechamento: identidade semântica; causalidade e confiança da evidência; resultados parciais e convergência; bootstrap de autoridade; denominador e universo mutável; reconstrução temporal; fronteira downstream; efeitos externos e compensação; dependência probatória desconhecida; e coerência de estados sob concorrência.

A conclusão não é que o sistema apresente essas falhas em operação. A conclusão é mais restrita: o Caderno 128, como documento, ainda não define todas as condições necessárias para excluir interpretações incompatíveis nesses pontos.

**Estado final:** A129-01 a A129-10 registrados e ABERTOS; A127-01 a A127-10 permanecem ABERTOS; achados anteriores preservados; T129 propostos e não executados; nenhuma implementação, teste ou validação foi realizada.

**Próxima etapa recomendada:** Caderno Técnico Experimental 130 — Errata Controlada dos Achados A129, respondendo individualmente aos dez achados, sem encerrar nenhum deles antes de decisão do autor e evidência adequada.
