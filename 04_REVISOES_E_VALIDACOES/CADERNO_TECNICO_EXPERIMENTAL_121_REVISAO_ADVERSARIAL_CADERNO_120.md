# Caderno Técnico Experimental 121 — Revisão adversarial integrada do Caderno 120

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental integrada; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 120 — Errata controlada dos achados A119-01 a A119-10

## 1. Objetivo e limites

Esta revisão examina os dez contratos E120 como arquitetura integrada. O foco não é apenas encontrar omissões dentro de cada bloco, mas testar mentalmente suas fronteiras: o que acontece quando serialização, identidade, estados, aquisição, tempo, autorização, efeitos externos, evidência, recuperação e governança operam simultaneamente, sob falhas, concorrência, informação parcial ou agentes adversariais.

O Caderno 120 foi recuperado do repositório e lido integralmente. Esta é uma análise documental. Não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T121 são propostas e não resultados.

Preservam-se Fórmulas 001–122, Cadernos 001–120 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva; GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Método e escala

Cada contrato foi examinado quanto a: definição de objeto e escopo; identidade e autoridade; determinismo; atomicidade; concorrência; temporalidade; ausência e indeterminação; autorização; integridade e autenticidade; efeitos internos/externos; privacidade; recuperação; rastreabilidade; e critérios de alegação.

**P0:** lacuna estrutural capaz de comprometer invariantes centrais, segurança ou interpretação. **P1:** lacuna relevante que impede especificação ou operação confiável em parte do escopo. **P2:** refinamento dependente de perfil ou maturidade. As prioridades são avaliações documentais preliminares, não medições de risco operacional.

## 3. Achados adversariais A121

### A121-01 — A canonicalização não define equivalência semântica nem impede divergência entre parser e consumidor

**Prioridade:** P0.  
**Referências:** E120-01, E120-02, E120-03, E120-04, E120-07 e E120-08.

**Constatação documental:** E120 separa bytes originais, envelope, interpretação e forma canônica, mas não define a relação formal entre gramática, modelo semântico, canonicalizador e consumidores. Dois parsers podem aceitar a mesma entrada e construir árvores diferentes; um parser pode rejeitar uma entrada que outro aceita; extensões desconhecidas podem ser preservadas em uma camada e descartadas em outra. Também não há regra para a equivalência entre valores após normalização nem para versões incompatíveis de perfil.

**Risco:** digest e assinatura podem ser corretos sobre B0/B3, mas aplicações discordarem sobre o significado protegido. Uma entrada poliglota ou ambígua pode ser interpretada de modo divergente por componentes diferentes, criando falhas de validação, autorização, deduplicação ou auditoria.

**Correção proposta:** criar contrato de interpretação que vincule formato, gramática, parser, versão, perfil canônico e modelo semântico. Definir equivalência semântica por tipo, comportamento para extensões, rejeição de ambiguidades críticas e regra de interoperabilidade entre versões. Consumidores devem declarar a versão que interpretam e recusar combinações incompatíveis, em vez de adivinhar.

**Critério de saída:** contrato de interpretação completo; conjunto de casos de parser diferencial; regras de compatibilidade e migração; vetores de equivalência e não equivalência; decisão do autor.

### A121-02 — O vetor multidimensional de estados não possui regra de consistência global nem semântica de agregação

**Prioridade:** P0.  
**Referências:** E120-02 e todos os demais E120.

**Constatação documental:** E120-02 propõe dimensões ortogonais, mas não define dependências entre dimensões, restrições globais, estado derivado, precedência contextual ou como agregar estados de componentes em um objeto maior. Exemplo: processamento pode estar CONCLUÍDO enquanto a aquisição está PARCIAL; a validade pode referir-se somente ao trecho disponível; visibilidade pode ser BLOQUEADA enquanto o resultado de consulta é vazio.

**Risco:** consumidores podem calcular um estado global incompatível com os estados locais; uma interface pode exibir “concluído” quando só uma etapa terminou; uma regra de segurança pode tratar “válido” como autorização para uso.

**Correção proposta:** distinguir estados primários, estados derivados e projeções de apresentação. Definir regras de composição por tipo de objeto e operação, com escopo explícito. Nenhum estado global deve ser inferido por simples prioridade lexical. Quando não houver regra aprovada ou informação suficiente, o resultado agregado deve ser INDETERMINADO.

**Critério de saída:** catálogo de tipos; matriz de compatibilidade; regras de agregação por objeto/operação; exemplos contraditórios; critérios de bloqueio e decisão do autor.

### A121-03 — Namespace e autoridade emissora não resolvem delegação, comprometimento, transferência e colisão retroativa

**Prioridade:** P0.  
**Referências:** E120-03, E120-05, E120-07, E120-08, E120-09 e E120-10.

**Constatação documental:** E120-03 exige autoridade emissora, mas não especifica delegação de emissão, rotação de chaves, revogação, comprometimento de namespace, transferência legítima de controle, fusão de repositórios ou descoberta tardia de colisão.

**Risco:** IDs historicamente aceitos podem passar a ser contestados; registros assinados por autoridade comprometida podem continuar parecendo válidos; migrações podem atribuir a um novo controlador autoridade sobre objetos que não lhe pertencem.

**Correção proposta:** separar identidade do namespace, autoridade administrativa e credenciais de autenticação. Modelar delegações com escopo, prazo e cadeia verificável; registrar rotação/revogação e janela de comprometimento; estabelecer procedimento para colisão retroativa e transferência de controle sem reescrever histórico.

**Critério de saída:** ciclo de vida de autoridade e delegação; recuperação após comprometimento; regras de transferência/fusão; tratamento de colisão histórica; decisão do autor.

### A121-04 — O protocolo de aquisição não protege contra origem mutável, omissão silenciosa e finalização concorrente

**Prioridade:** P0.  
**Referências:** E120-01, E120-02, E120-03, E120-04, E120-05 e E120-09.

**Constatação documental:** E120-04 descreve blocos e manifesto, mas não define como provar a consistência de uma origem que não oferece snapshot imutável, como detectar omissão deliberada de blocos, como resolver duas finalizações concorrentes nem como invalidar conclusão se o manifesto for corrigido depois.

**Risco:** aquisição pode ser internamente íntegra e ainda assim representar uma visão incompleta ou inconsistente da fonte; duas tentativas concorrentes podem publicar estados incompatíveis; correção tardia pode alterar o significado de “completo”.

**Correção proposta:** distinguir integridade do conjunto adquirido de completude em relação à fonte. Registrar capacidade de snapshot da origem e limites de observabilidade. Definir identificador de geração, compare-and-swap ou mecanismo equivalente de finalização concorrente, manifesto versionado, correção como nova versão e política explícita para fontes sem prova de completude.

**Critério de saída:** modelo de origem mutável; protocolo de concorrência/finalização; tratamento de manifesto corrigido; limites de completude declarados; decisão do autor.

### A121-05 — Os snapshots temporais não especificam consistência entre relógios, causalidade e versões de política

**Prioridade:** P0.  
**Referências:** E120-01, E120-03, E120-04, E120-05, E120-06, E120-07 e E120-08.

**Constatação documental:** E120-05 lista eixos temporais e componentes do snapshot, mas não define como tratar relógios não sincronizados, intervalos de incerteza sobrepostos, ordenação causal sem timestamp confiável, política publicada com atraso ou versões que entram em vigor retroativamente.

**Risco:** decisões podem ser ordenadas incorretamente; uma política pode ser aplicada antes de estar observável; evidências podem parecer independentes ou contraditórias por diferenças de relógio; reprodução histórica pode produzir falsa precisão.

**Correção proposta:** modelar tempo como valor com escala, fonte, precisão e intervalo de incerteza; separar ordenação causal de ordenação cronológica; registrar quando uma política foi publicada, recebida, conhecida e considerada vigente. Se a ordem não puder ser demonstrada, preservar concorrência/indeterminação em vez de inventar sequência total.

**Critério de saída:** contrato de relógio e incerteza; regras de causalidade; semântica de publicação/vigência de políticas; casos de eventos concorrentes e decisão do autor.

### A121-06 — A autorização por página não resolve consistência do conjunto, revogação emergencial e dados derivados já entregues

**Prioridade:** P1.  
**Referências:** E120-02, E120-03, E120-05, E120-06, E120-07 e E120-10.

**Constatação documental:** E120-06 oferece congelamento, revalidação ou cancelamento, mas não define o que fazer quando uma consulta já entregou páginas, gerou agregações, relatórios, cache downstream ou derivados que persistem após revogação. Também não define coerência de autorização quando fontes distribuídas usam políticas distintas.

**Risco:** revogação pode bloquear páginas futuras sem tratar cópias e derivados já produzidos; conjunto final pode misturar decisões de autorização incompatíveis; sistemas downstream podem reter dados que deixaram de poder ser acessados.

**Correção proposta:** separar autorização de leitura, autorização de derivação, autorização de exportação e política de retenção. Cada resultado derivado deve carregar linhagem, escopo e política de origem. Definir política para revogação emergencial, cancelamento, invalidação de cache downstream, retenção legal e impossibilidade de recolher cópias já entregues.

**Critério de saída:** matriz de operações e autorizações; protocolo de revogação/propagação; consistência entre fontes; política de derivados e retenção; decisão do autor.

### A121-07 — A semântica de idempotência permanece ambígua diante de concorrência, partição e recuperação de estado

**Prioridade:** P1.  
**Referências:** E120-03, E120-04, E120-05, E120-06, E120-07 e E120-09.

**Constatação documental:** E120-07 define classes de efeito e chave de idempotência, mas não estabelece autoridade única para reservar a chave, comportamento em partição de rede, concorrência entre regiões, restauração de backup antigo, expiração desigual entre participantes ou reconciliação após perda do registro local.

**Risco:** duas instâncias podem executar o mesmo efeito; uma chave pode ser esquecida após restauração; participantes podem discordar sobre se a operação ocorreu; compensação pode ser acionada enquanto a operação original ainda está em andamento.

**Correção proposta:** definir escopo da garantia de idempotência, autoridade/coordenação da chave, retenção mínima, estados de reserva e conclusão, comportamento sob partição, recuperação e reconciliação externa. Explicitar quando o sistema só oferece “melhor esforço” e bloqueia alegação de exatamente-uma-vez.

**Critério de saída:** modelo de concorrência e partição; contrato de reserva/expiração; recuperação após backup; matriz de resultados incertos; decisão do autor.

### A121-08 — Independência probatória não modela adequadamente evidência negativa, ausência de observação e seleção enviesada

**Prioridade:** P1.  
**Referências:** E120-02, E120-04, E120-05, E120-08 e E120-10.

**Constatação documental:** E120-08 trata linhagem e dependência, mas não distingue evidência de ausência, ausência de evidência, falha de coleta, janela sem observação, censura de dados, seleção de fontes e critérios de inclusão/exclusão.

**Risco:** silêncio documental pode ser interpretado como refutação; fontes selecionadas por um mesmo mecanismo podem aparentar corroboração independente; agregações podem ignorar casos não observados e superestimar confiança.

**Correção proposta:** classificar observabilidade, cobertura, mecanismo de seleção, taxa/causa de ausência, janela e critérios de inclusão. Evidência negativa só pode sustentar alegação quando o método tinha capacidade de observar o evento e a cobertura é suficiente. Separar ausência de evento observada, evento não observado e impossibilidade de observação.

**Critério de saída:** taxonomia de evidência negativa e ausência; modelo de cobertura/seleção; regras de agregação; exemplos de censura e decisão do autor.

### A121-09 — Recuperação confiável carece de critérios de confiança por componente e de controle de dependências externas

**Prioridade:** P1.  
**Referências:** E120-01, E120-03, E120-04, E120-07, E120-09 e E120-10.

**Constatação documental:** E120-09 prevê reconstrução e validação, mas não define cadeia de confiança para firmware, hipervisor, hardware, serviço de identidade, relógio, DNS, repositório de código, pipeline de build, dependências e prestadores externos.

**Risco:** restauração a partir de backup íntegro pode reintroduzir componente comprometido; logs podem depender de relógio ou identidade comprometidos; ambiente reconstruído pode herdar confiança não demonstrada.

**Correção proposta:** estabelecer inventário de dependências críticas, níveis de confiança e evidências por componente; separar integridade, autenticidade, configuração conhecida e confiança operacional; documentar raízes de confiança, verificação cruzada, substituição de credenciais e limites de atestação. Dependência sem verificação suficiente permanece não confiável/indeterminada.

**Critério de saída:** mapa de dependências e raízes de confiança; evidência de build/implantação; critérios por componente; plano de recuperação e decisão do autor.

### A121-10 — A governança não define como mudanças normativas, exceções e evidências de conformidade são versionadas

**Prioridade:** P1.  
**Referências:** E120-01 a E120-10.

**Constatação documental:** E120-10 exige relatório e critérios, mas não define ciclo de mudança dos próprios contratos, exceções temporárias, compatibilidade entre versões, autoridade para aprovar alterações, registro de dissenso nem como uma alteração afeta achados já encerrados.

**Risco:** requisitos podem mudar sem trilha; exceções podem virar regra permanente; versões diferentes podem ser declaradas conformes sob critérios incompatíveis; decisão anterior pode ser reinterpretada sem histórico.

**Correção proposta:** instituir governança de mudanças com proposta, justificativa, impacto, revisão, decisão autorizada, versão efetiva, período de transição, compatibilidade, exceções com prazo/escopo/risco e registro de dissenso. Mudança de contrato reabre avaliações afetadas, sem apagar resultados anteriores.

**Critério de saída:** processo de mudança e aprovação; versionamento de requisitos; gestão de exceções; matriz de impacto e reabertura; decisão do autor.

## 4. Achados integrados e contradições potenciais

Os dez achados formam um conjunto interdependente. A121-01 precede qualquer garantia baseada em digest ou assinatura; A121-02 impede que estados locais sejam agregados de modo arbitrário; A121-03 sustenta a autoridade de todos os registros; A121-04 limita o que se pode afirmar sobre completude; A121-05 limita a reconstrução histórica; A121-06 e A121-07 tratam efeitos de decisões em sistemas distribuídos; A121-08 impede inferências indevidas a partir de silêncio; A121-09 limita a confiança no ambiente; A121-10 protege a continuidade normativa.

Contradições que precisam ser explicitamente resolvidas:

1. **Completo versus observável:** uma aquisição pode estar completa em relação aos bytes recebidos e incompleta em relação à fonte. O sistema deve nomear o escopo da completude.
2. **Válido versus utilizável:** validade estrutural não significa autorização, confiabilidade ou adequação ao propósito.
3. **Histórico versus atual:** reprodução de decisão histórica não é o mesmo que autorização atual para revelar o resultado.
4. **Idempotência versus expiração:** expirar uma chave não extingue o efeito nem autoriza repetição.
5. **Integridade versus confiança:** hash correto não prova origem confiável, ambiente íntegro ou conteúdo verdadeiro.
6. **Ausência versus evidência negativa:** falta de registro não é prova de que o evento não ocorreu.
7. **Revogação versus cópia derivada:** bloquear acesso futuro não apaga automaticamente dados já entregues ou derivados.
8. **Revisão versus validação:** um documento detalhado não demonstra implementação nem eficácia.

## 5. Matriz de dependências A121

| Achado | Blocos E120 afetados | Dependência crítica |
|---|---|---|
| A121-01 | E120-01, 02, 03, 04, 07, 08 | semântica comum entre parser e consumidor |
| A121-02 | E120-02 e todos os demais | composição e agregação contextual de estados |
| A121-03 | E120-03, 05, 07, 08, 09, 10 | autoridade e ciclo de vida do namespace |
| A121-04 | E120-01, 02, 03, 04, 05, 09 | completude relativa à capacidade da origem |
| A121-05 | E120-01, 03, 04, 05, 06, 07, 08 | incerteza temporal e causalidade |
| A121-06 | E120-02, 03, 05, 06, 07, 10 | propagação de revogação a derivados |
| A121-07 | E120-03, 04, 05, 06, 07, 09 | coordenação distribuída e recuperação |
| A121-08 | E120-02, 04, 05, 08, 10 | observabilidade, seleção e ausência |
| A121-09 | E120-01, 03, 04, 07, 09, 10 | cadeia de confiança de dependências |
| A121-10 | E120-01 a E120-10 | governança de versões, exceções e reabertura |

## 6. Cenários T121 — propostas documentais, não executadas

| ID | Cenário adversarial | Propriedade a especificar |
|---|---|---|
| T121-01 | parsers distintos aceitam a mesma entrada, mas constroem estruturas semânticas diferentes | interpretação inequívoca e compatibilidade |
| T121-02 | estados locais coerentes produzem agregado global enganoso | composição tipada e escopo |
| T121-03 | namespace é comprometido e colisão histórica descoberta após migração | autoridade, revogação e preservação do histórico |
| T121-04 | origem mutável omite bloco e duas instâncias tentam finalizar manifestos concorrentes | completude relativa e commit concorrente |
| T121-05 | relógios divergentes e política publicada tardiamente alteram ordem aparente dos eventos | incerteza temporal e causalidade |
| T121-06 | revogação após primeira página, com relatório derivado e cache downstream | propagação de autorização e retenção |
| T121-07 | partição de rede, restauração de backup e chave de idempotência esquecida | prevenção de efeito duplicado e reconciliação |
| T121-08 | ausência de registros em sistema com cobertura parcial é usada como evidência negativa | observabilidade e seleção |
| T121-09 | backup íntegro contém dependência externa comprometida | confiança por componente e reconstrução |
| T121-10 | exceção temporária expira, mas sistema continua operando sob ela e relatório antigo é reutilizado | governança de mudanças e reabertura |

**Estado dos T121:** dez cenários propostos; nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais.

## 7. Relação com achados anteriores

A119-01 a A119-10 permanecem ABERTOS: E120 oferece respostas candidatas, mas não demonstra satisfação dos critérios de saída. A121 não encerra A119. Os novos A121-01 a A121-10 também permanecem ABERTOS. Achados A117 e anteriores mantêm os estados registrados em seus respectivos cadernos. Esta revisão não altera nem baixa achados anteriores.

## 8. Decisões reservadas ao autor

Continuam reservadas ao autor: semântica de equivalência e perfis canônicos; regras de composição de estados; autoridades e delegações de namespaces; garantias de completude de aquisição; modelo de tempo/causalidade; política de revogação e derivados; garantias de idempotência; taxonomia de evidência negativa; raízes de confiança; processo de mudança normativa e exceções.

Esta revisão não escolhe parser, formato, algoritmo criptográfico, banco de dados, protocolo distribuído, mecanismo de coordenação, arquitetura de confiança, padrão de autorização, política de retenção ou certificação.

## 9. Estado real e conclusão

**Realizado documentalmente:** recuperação e leitura integral do Caderno 120; revisão adversarial dos dez contratos E120; identificação de dez achados A121; análise de contradições e dependências; elaboração de dez cenários T121.

**Não realizado:** aprovação do autor; implementação; fixtures executáveis; execução de testes; fuzzing; benchmark; prova formal; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de A119 ou A121.

**Conclusão:** o Caderno 120 melhora a precisão dos contratos, mas não resolve por si só as garantias sistêmicas. As lacunas mais relevantes agora estão nas interfaces: equivalência semântica entre parsers; agregação de estados; autoridade de namespaces; completude em origens mutáveis; causalidade temporal; propagação de revogação; idempotência sob partição; evidência negativa; confiança em dependências; e governança de mudanças. A arquitetura deve preservar incerteza onde a observação não permite conclusão.

**Estado:** A119-01 a A119-10 permanecem ABERTOS; A121-01 a A121-10 permanecem ABERTOS. Os cenários T121 são propostas documentais, não testes executados.

**Preservação:** Fórmulas 001–122, Cadernos 001–120 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por esta revisão.

**Próxima etapa recomendada:** Caderno Técnico Experimental 122 — errata controlada dos achados A121, com contratos explícitos para interpretação semântica, composição de estados, autoridade/delegação, completude relativa à origem, causalidade temporal, revogação de derivados, idempotência distribuída, evidência negativa, raízes de confiança e governança de mudanças. Decisões normativas permanecem reservadas ao autor.
