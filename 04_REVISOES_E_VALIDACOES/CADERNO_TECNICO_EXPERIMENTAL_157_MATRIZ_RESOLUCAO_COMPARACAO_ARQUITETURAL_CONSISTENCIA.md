# Caderno Técnico Experimental 157 — Matriz de resolução dos achados A156, comparação arquitetural e contrato de consistência entre planos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** matriz documental de resolução, análise comparativa e proposta de contrato; não constitui decisão normativa nem validação operacional  
**Documento-base:** Caderno Técnico Experimental 156  
**Blob SHA da base recuperada:** `1907131d35f51a64836e30d6232b3e8ddc8e233d`  
**Estado:** N2 — revisão documental; sem fixtures, implementação ou testes

---

## 1. Finalidade e limites

Este caderno transforma os 36 achados A156 em obrigações de projeto rastreáveis, examina as 16 invariantes INV-155 e compara quatro alternativas arquiteturais. Seu propósito não é preservar a qualquer custo a arquitetura de quatro planos. É identificar quais propriedades precisam existir independentemente da arquitetura escolhida e quais custos, riscos e decisões mudam conforme a alternativa.

A matriz distingue:
- **resposta documental candidata:** texto que pode reduzir ambiguidade;
- **decisão normativa:** regra que depende do autor e da governança;
- **dependência técnica:** propriedade que exigiria especificação e implementação;
- **evidência:** demonstração que ainda não existe;
- **estado:** aberto, parcial, condicional ou pendente de decisão/evidência.

Nenhuma correção descrita aqui é considerada implementada. Nenhum achado A156 é fechado. Não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos. Não houve auditoria independente. Os exemplos e cenários são contraprovas documentais hipotéticas.

## 2. Princípio arquitetural central

**A separação de conceitos não exige necessariamente separação física, e a centralização de eventos não garante coerência.** Uma arquitetura aceitável precisa preservar semântica, autoridade, proveniência, tempo, escopo e capacidade de contestação, sem presumir que nomes de planos, tabelas ou serviços produzam essas propriedades.

A unidade de análise não deve ser forçada a coincidir entre domínios. Uma afirmação, uma execução, um efeito, uma autorização e um uso podem ter identidades próprias, conectadas por relações explícitas. Um resultado agregado não deve apagar a condição de seus elementos.

## 3. Vocabulário de tratamento

- **D — documental:** pode ser especificado sem escolher política substantiva.
- **N — normativo:** depende de decisão do autor ou autoridade legitimada.
- **T — técnico:** requer desenho de implementação e prova técnica.
- **E — evidencial:** depende de observação, teste, auditoria ou fonte verificável.
- **P — parcial:** a proposta reduz ambiguidade, mas não demonstra suficiência.
- **A — aberto:** não há solução suficiente.
- **C — condicional:** depende de contexto, classe de risco ou finalidade.

Um item pode ter mais de uma classe. “Tratado documentalmente” não equivale a “resolvido”.

## 4. Matriz de resolução individual dos achados A156

| Achado | Obrigação de resolução candidata | Evidência/critério de reprovação | Classe e estado |
|---|---|---|---|
| A156-01 — falsa independência | Declarar separadamente independência semântica, probatória, organizacional, técnica e de autoridade; mapear fontes e agentes comuns. | Reprovar alegação de independência sem mapa de dependências e justificativa por finalidade. | D/T/E — P |
| A156-02 — identificadores acoplados | Adotar identidades próprias por entidade e relações tipadas N:M, com linhagem, cardinalidade e versão. | Reprovar se fusão, divisão, sucessão ou derivação não puderem ser representadas sem sobrescrita. | D/T — P |
| A156-03 — granularidades incompatíveis | Declarar unidade de análise por registro e granularidade de cada vínculo; não exigir estado global único. | Reprovar se afirmação, lote, operação, alvo e consumidor forem colapsados sem perda detectável. | D/T — P |
| A156-04 — não inferência absoluta | Substituir proibição absoluta por proibição de inferência implícita; permitir derivação apenas por regra explícita, versionada, autorizada e rastreável. | Reprovar dependência automática sem regra ou bloqueio necessário impedido pela formulação. | D/N/T — P |
| A156-05 — estados contraditórios | Definir consistência por classe de operação, divergência visível, janela máxima e comportamento seguro durante conflito. | Reprovar se dois estados incompatíveis puderem ser apresentados como simultaneamente válidos sem qualificação. | N/T/E — A |
| A156-06 — ordem de atualização | Registrar tempo de ocorrência, validade, recepção e decisão; declarar causalidade e janela de propagação. | Reprovar se a ordem de chegada alterar autoridade ou efeito sem regra explícita. | D/T/E — A |
| A156-07 — estados de ação misturados | Separar autorização, despacho, execução por alvo, efeito observado e compensação como dimensões/eventos distintos. | Reprovar se aplicação parcial, revogação e compensação forem reduzidas a um estado linear ambíguo. | D/T — P |
| A156-08 — expiração durante execução | Definir política para validade no início, nos checkpoints e no instante de cada efeito; registrar efeitos anteriores e posteriores à expiração. | Reprovar se efeito posterior não puder ser associado à autoridade vigente naquele instante. | N/T/E — A |
| A156-09 — autoridade ilegítima | Distinguir autenticação, identidade, competência, delegação, conflito de interesses e autorização específica. | Reprovar se credencial válida for tratada como prova suficiente de competência. | N/D/T — A |
| A156-10 — acumulação de papéis | Definir segregação de funções proporcional à criticidade e controles compensatórios excepcionais. | Reprovar autocertificação silenciosa em ação crítica ou irreversível. | N/D/E — A |
| A156-11 — observador comprometido | Registrar método, origem, dependências e independência da observação; qualificar confirmação autodeclarada. | Reprovar se execução e confirmação forem apresentadas como evidências independentes quando derivam do mesmo agente/sistema. | D/T/E — P |
| A156-12 — ausência de observação | Distinguir não observado, não aplicado com evidência e efeito desconhecido; estabelecer prazo e método de observação. | Reprovar conversão automática de ausência de telemetria em ausência de efeito. | D/T/E — P |
| A156-13 — uso obsoleto | Vincular decisão de uso a versão, finalidade, consumidor, contexto, escopo e validade; definir eventos invalidantes. | Reprovar reutilização após mudança material sem reavaliação. | N/D/T — A |
| A156-14 — finalidade declarada falsa | Distinguir finalidade declarada, autorizada e efetivamente observável; explicitar limites de fiscalização. | Reprovar se declaração do consumidor for tratada como prova de uso real. | N/D/E — A |
| A156-15 — desconhecido permanente | Associar pendência a responsável, motivo, próximo passo, prazo de revisão e escalonamento; preservar desconhecido. | Reprovar desconhecido sem responsável/revisão ou sua conversão em sucesso/zero. | N/D/T — P |
| A156-16 — restrição não aplicada | Separar restrição declarada, tecnicamente imposta e verificada; qualificar a permissão quando enforcement falhar. | Reprovar se o consumidor receber o resultado sem restrições essenciais. | D/T/E — A |
| A156-17 — dados duplicados | Definir fonte autoritativa por atributo, referências imutáveis e reconciliação de divergência. | Reprovar cópias conflitantes sem proveniência e regra de resolução. | D/T — P |
| A156-18 — transação mult plano | Classificar operações quanto a atomicidade, consistência eventual, compensação e estado de falha parcial. | Reprovar se persistência parcial puder aparentar conclusão integral. | N/T/E — A |
| A156-19 — identidade de evento | Definir emissor, namespace, identificador, geração, chave de idempotência e política de colisão. | Reprovar deduplicação que confunda eventos de emissores distintos. | D/T/E — P |
| A156-20 — causalidade por timestamp | Distinguir ordem causal conhecida, parcial e desconhecida; timestamp isolado não prova causalidade. | Reprovar inferência causal baseada somente em relógios potencialmente divergentes. | D/T/E — P |
| A156-21 — evento perdido | Definir sequência, checkpoints, reconciliação de lacunas e limites da completude do fluxo. | Reprovar alegação de histórico completo sem mecanismo de detecção de omissão. | T/E — A |
| A156-22 — deduplicação destrutiva | Deduplicar por identidade e semântica de idempotência, não apenas por igualdade de payload. | Reprovar descarte de eventos distintos com conteúdo igual. | D/T/E — P |
| A156-23 — retenção e privacidade | Separar metadados de evento, conteúdo sensível e referências protegidas; definir minimização, retenção e eliminação compatíveis. | Reprovar retenção ilimitada por interpretação literal de append-only. | N/D/T/E — A |
| A156-24 — reexecução não reproduzível | Registrar versão, snapshot, parâmetros, dependências, ambiente e aleatoriedade; diferenciar reprodução exata de reexecução comparativa. | Reprovar rótulo “reproduzido” quando entradas ou dependências mudaram sem declaração. | D/T/E — P |
| A156-25 — dano da compensação | Tratar compensação como nova ação autorizada, com análise de efeitos secundários, dano residual e responsabilidade. | Reprovar presunção de reversão perfeita ou compensação sem avaliação de terceiros afetados. | N/D/T/E — A |
| A156-26 — bloqueio permanente | Registrar motivo, autoridade, início, prazo, revisão e critérios de saída/continuidade. | Reprovar bloqueio sem revisão periódica ou autoridade de extensão. | N/D/T — P |
| A156-27 — permissões conflitantes | Definir escopo, precedência, autoridade e tempo; conflito sem regra inequívoca deve permanecer explícito e não ser resolvido silenciosamente. | Reprovar aplicação arbitrária de permissão geral sobre bloqueio específico ou vice-versa. | N/D/T — A |
| A156-28 — propagação de contestação | Criar evento de contestação com alvo, escopo, gravidade, instante efetivo, destinatários e confirmação de recepção; não presumir propagação completa. | Reprovar se contestação relevante não alcançar consumidores conhecidos ou se alcance desconhecido for omitido. | D/T/E — A |
| A156-29 — dependência circular | Construir grafo tipado de dependências; detectar ciclos; exigir regra de resolução que não dependa do próprio resultado circular. | Reprovar ciclo sem ponto de decisão, prioridade ou estado de bloqueio explícito. | D/T — P |
| A156-30 — validade temporal/contextual | Modelar validade temporal e adequação contextual como dimensões distintas; ambas podem invalidar o uso. | Reprovar uso considerado válido apenas porque está dentro do prazo, apesar de contexto incompatível. | D/N/T — P |
| A156-31 — crença/evidência/decisão misturadas | Distinguir observação, fonte, alegação, inferência, avaliação, adjudicação e decisão, cada qual com autoria e proveniência. | Reprovar conclusão sem trilha que permita reconstruir a passagem de evidência a decisão. | D/N — P |
| A156-32 — falsa precisão de confiança | Só quantificar confiança com semântica, método, calibração e domínio declarados; caso contrário, usar qualificação fundamentada. | Reprovar percentuais sem base de validação ou interpretação definida. | D/E — P |
| A156-33 — agregação oculta contradição | Preservar estados por afirmação e exibir exceções críticas; documentar a regra de agregação. | Reprovar rótulo agregado que oculte afirmação crítica contestada ou desconhecida. | D/T/E — P |
| A156-34 — desproporcionalidade | Comparar custo e benefício por perfil de risco; simplificação deve preservar controles mínimos e registrar limites. | Reprovar arquitetura mais complexa sem ganho justificável ou perfil simples sem avaliação de risco. | N/D/E — A |
| A156-35 — simplificação remove controle | Definir fatores obrigatórios de escalonamento: irreversibilidade, impacto, alcance, exposição e incerteza. | Reprovar dispensa de controle crítico apenas por classificação genérica de simplicidade. | N/D/E — A |
| A156-36 — viés de enquadramento | Avaliar alternativas com critérios simétricos e possibilidade real de rejeitar as quatro opções; permitir alternativa adicional. | Reprovar comparação que favoreça a arquitetura inicialmente proposta sem evidência comparativa. | D/N — P |

**Síntese da matriz:** as respostas propostas são contratos candidatos. A maior parte ainda depende de decisões normativas ou evidência técnica. A matriz não fecha nenhum A156.

## 5. Revisão consolidada das 16 invariantes INV-155

| Invariante | Formulação de trabalho após A156 | Situação |
|---|---|---|
| INV-155-01 | Nenhuma inferência implícita entre domínios; derivações permitidas somente por regra explícita, versionada, rastreável e autorizada. | Reformulação necessária; decisão normativa pendente. |
| INV-155-02 | Recomendação, autorização e execução são fatos distintos; autorização inclui autoridade, escopo, validade, delegação e revogação. | Manter com refinamento. |
| INV-155-03 | Autorização não prova execução; execução deve ser registrada por alvo/etapa e não prova efeito. | Manter e detalhar execução parcial. |
| INV-155-04 | Confirmação deve identificar etapa, método, observador, fonte e dependência; autodeclaração deve ser qualificada. | Manter com refinamento. |
| INV-155-05 | Desconhecido não é sucesso nem fracasso; deve possuir responsável, motivo, prazo de revisão e escalonamento. | Manter com política pendente. |
| INV-155-06 | Escopo acompanha toda afirmação, evidência, decisão, ação e uso; exportação preserva qualificadores ou acusa perda. | Manter com teste futuro de interoperabilidade. |
| INV-155-07 | Execução não demonstra suficiência; suficiência depende de finalidade e critério previamente definido. | Manter; critério de suficiência ainda não definido. |
| INV-155-08 | Ação preventiva não confirma hipótese causal; efeitos da ação são evidências separadas. | Manter. |
| INV-155-09 | Estados individuais e exceções críticas não podem ser apagados por agregação; resumo deve permitir acesso ao detalhe. | Manter com refinamento de apresentação. |
| INV-155-10 | Histórico preserva proveniência e correções, respeitando minimização, retenção e privacidade; append-only não significa retenção ilimitada. | Manter com política normativa pendente. |
| INV-155-11 | Causas múltiplas são relações tipadas, não uma causa única presumida; causalidade requer evidência e qualificação. | Manter com semântica causal pendente. |
| INV-155-12 | Desconhecido e não aplicável são estados distintos; estados e extensões devem ser versionados. | Manter. |
| INV-155-13 | Adequação da evidência deve ser avaliada por afirmação, método, fonte, escopo e finalidade, sem autodeclaração suficiente. | Manter com critérios pendentes. |
| INV-155-14 | Uso é contextual e vinculado a finalidade, consumidor, versão, escopo e validade; finalidade declarada não prova uso real. | Manter com fiscalização pendente. |
| INV-155-15 | Perda semântica deve ser detectável e sua consequência definida; detectar não basta se o consumidor ignora o alerta. | Manter com enforcement pendente. |
| INV-155-16 | Revogação deve declarar alcance conhecido, confirmado, não confirmado e inalcançável; não presumir propagação universal. | Manter com protocolo de propagação pendente. |

Estas formulações são candidatas de trabalho, não substituem as formulações originais nem as aprovam. A eventual alteração normativa exige decisão expressa do autor e histórico de versão.

## 6. Comparação arquitetural das quatro alternativas

### 6.1 Critérios comuns

A comparação usa critérios iguais para todas as opções:
1. preservação de semântica e granularidade;
2. consistência temporal e tratamento de concorrência;
3. autoridade e segregação de funções;
4. rastreabilidade, contestação e proveniência;
5. falhas parciais, idempotência e compensação;
6. privacidade, retenção e minimização;
7. latência e disponibilidade;
8. custo de implementação e operação;
9. compreensibilidade para pessoas e consumidores;
10. proporcionalidade e possibilidade de evolução.

Não há pesos ou pontuação numérica porque não existem critérios normativos aprovados nem dados empíricos para sustentar uma classificação quantitativa.

### 6.2 Quadro comparativo qualitativo

| Critério | A — quatro planos explícitos | B — três planos | C — eventos + projeções tipadas | D — híbrida |
|---|---|---|---|---|
| Separação semântica | Alta em princípio; exige vínculos claros. | Média; execução e efeito podem se confundir. | Alta se eventos e projeções tiverem tipos rigorosos. | Variável conforme fronteiras escolhidas. |
| Granularidade N:M | Possível, mas precisa de modelo relacional explícito. | Possível; fronteiras agregadas podem ocultar diferenças. | Natural em relações de eventos, se identificadores forem bem definidos. | Possível, com risco de exceções heterogêneas. |
| Consistência | Coordenação entre quatro domínios é complexa. | Menos fronteiras, mas domínio combinado pode concentrar conflitos. | Projeções podem atrasar; registro central também pode falhar. | Pode adaptar consistência por classe, aumentando governança. |
| Causalidade | Exige protocolo entre planos. | Exige protocolo entre três domínios. | Potencialmente forte na trilha, mas timestamp não basta e eventos podem faltar. | Depende da escolha de componentes e contratos. |
| Falha parcial | Requer transações/compensações mult plano. | Menos fronteiras, mas ainda há efeitos parciais. | Requer consumidores idempotentes, replay seguro e reconciliação. | Pode selecionar mecanismos por risco; maior variabilidade. |
| Autoridade | Papéis podem ser explicitados por plano. | Pode simplificar, mas risco de acúmulo no domínio combinado. | Autoridade é metadado/regra dos eventos, não consequência do log. | Pode adaptar segregação por classe de operação. |
| Privacidade | Dados replicados podem aumentar superfície de exposição. | Menos cópias potenciais, conforme desenho. | Log imutável pode dificultar minimização e eliminação. | Flexível, mas exige política consistente entre componentes. |
| Compreensibilidade | Boa separação conceitual; risco de excesso de planos. | Mais simples no diagrama; fronteiras menos nítidas. | Exige domínio de eventos e projeções; pode ser difícil de explicar. | Pode refletir necessidades reais, mas tornar-se difícil de auditar. |
| Custo | Potencialmente alto em sincronização e governança. | Potencialmente menor; custo de acoplamento pode surgir depois. | Alto custo inicial de plataforma e manutenção de projeções. | Custo variável e risco de exceções. |
| Principal refutação | Quatro planos não entregam independência nem justificam custo. | A fusão torna impossível distinguir execução de efeito com segurança. | Log não garante completude, causalidade, privacidade ou projeções corretas. | Flexibilidade vira conjunto incoerente de exceções e regras. |

### 6.3 Condições de rejeição por alternativa

**A — quatro planos explícitos:** rejeitar se os planos não tiverem unidades, contratos e responsabilidades distintos; se sincronização gerar estados não interpretáveis; ou se custo não produzir ganho verificável.

**B — três planos:** rejeitar se fundir execução e efeito impedir a distinção entre tentativa, aplicação, observação e compensação; ou se a redução de fronteiras não reduzir complexidade real.

**C — eventos com projeções:** rejeitar se o registro central não puder demonstrar integridade/completude dentro do escopo declarado; se projeções atrasadas induzirem decisões inseguras; ou se retenção conflitar com privacidade sem solução aceitável.

**D — híbrida:** rejeitar se não houver regras uniformes de identidade, proveniência, autorização e reconciliação; se exceções tornarem a auditoria mais difícil do que a arquitetura original.

### 6.4 Critérios para admitir uma quinta alternativa

Uma alternativa adicional deve ser admitida se:
- resolver uma falha que as quatro não resolvem;
- não depender de premissas ocultas;
- apresentar semântica e fronteiras compreensíveis;
- explicar migração, coexistência e reversibilidade;
- declarar custos, riscos e condições de reprovação;
- ser comparada com os mesmos critérios, sem privilégio de origem.

**Resultado comparativo:** não há vencedor demonstrado. A escolha depende de critérios e prioridades que ainda não foram definidos pelo autor. Não se atribui pontuação nem se recomenda uma arquitetura como decisão final.

## 7. Contrato candidato de consistência entre domínios

O termo “plano” é mantido provisoriamente para facilitar a leitura. O contrato abaixo pode ser aplicado a planos, projeções ou domínios lógicos, independentemente da arquitetura final.

### 7.1 Identidade e linhagem

1. Cada entidade relevante recebe identidade estável dentro de um namespace declarado.
2. Identidade de afirmação, evidência, execução, efeito, autorização, decisão de uso e evento não deve ser presumida idêntica.
3. Relações devem declarar tipo, direção, cardinalidade, validade e proveniência.
4. Fusão, divisão, sucessão e derivação criam relações de linhagem; não apagam a identidade anterior.
5. Colisão de identificadores não pode ser resolvida por descarte silencioso.

### 7.2 Granularidade e escopo

1. Cada registro declara sua unidade de análise.
2. Relações N:M são permitidas e devem ser navegáveis.
3. Agregações declaram população, denominador, exclusões, janela temporal e regra.
4. O estado agregado não substitui os estados individuais.
5. Escopo inclui, quando pertinente, alvo, consumidor, finalidade, contexto, território, versão e período.

### 7.3 Tempo e causalidade

1. Distinguir pelo menos: instante de ocorrência, instante de validade, instante de emissão, instante de recepção e instante de decisão.
2. Cada timestamp declara fonte e qualidade temporal quando isso for relevante.
3. Causalidade não é inferida apenas da ordem de chegada nem de relógio isolado.
4. Relações causais podem ser conhecidas, parciais, contestadas ou desconhecidas.
5. Eventos tardios não podem reativar silenciosamente estados revogados ou supersedidos.
6. Divergência temporal deve possuir política de janela e comportamento seguro.

### 7.4 Consistência e atualização

1. Cada classe de operação declara se exige consistência forte, eventual ou reconciliação compensatória.
2. Operações mult domínio declaram atomicidade esperada e comportamento em falha parcial.
3. A interface deve expor divergência relevante, atraso, fonte indisponível e reconciliação pendente.
4. Nenhuma apresentação deve transformar ausência de atualização em confirmação.
5. O sistema deve distinguir “não recebido”, “recebido e não processado”, “processado”, “falhou” e “estado desconhecido”, conforme aplicável.
6. O prazo de divergência tolerável deve ser definido pela finalidade e criticidade, não presumido universal.

### 7.5 Autorização e autoridade

1. Autenticação não equivale a competência.
2. Competência não equivale a delegação.
3. Delegação não equivale a autorização específica.
4. Autorização deve indicar agente/autoridade, ação, alvo, escopo, finalidade, validade, condições e versão.
5. A política deve declarar o que ocorre quando a autorização expira ou é revogada durante execução.
6. A separação de funções deve ser definida por risco; exceções precisam de justificativa e controle compensatório.
7. A execução deve registrar qual autorização sustentou cada efeito relevante.

### 7.6 Eventos, idempotência e reconciliação

1. Evento tem identidade própria, emissor, tipo, versão, instante, escopo e proveniência.
2. Chave de idempotência é distinta da identidade do evento e deve declarar sua semântica.
3. Repetição de mensagem não deve duplicar efeito não idempotente.
4. Payload igual não prova identidade igual.
5. Sequência, checkpoint ou mecanismo equivalente deve permitir detectar lacunas dentro do limite declarado.
6. O sistema deve declarar o que não consegue provar sobre completude.
7. Eventos fora de ordem devem ser tratados por causalidade, versão e regra de supersessão, não por timestamp isolado.

### 7.7 Efeitos parciais e compensação

1. Efeitos são registrados por alvo/etapa quando a granularidade exigir.
2. “Despachado” não significa “recebido”; “recebido” não significa “aplicado”; “aplicado” não significa “efeito confirmado”.
3. Compensação é nova ação, com autoridade, escopo e efeitos próprios.
4. Não se presume reversibilidade perfeita.
5. Dano secundário, dano residual e terceiros afetados devem permanecer visíveis.
6. Estado desconhecido não pode ser convertido em sucesso por esgotamento de tentativas.

### 7.8 Evidência, contestação e decisão

1. Observação, fonte, alegação, inferência, adjudicação e decisão são tipos distintos.
2. Contestação identifica o objeto contestado, motivo, escopo, autoridade, instante efetivo e alcance da propagação.
3. A propagação registra destinatários conhecidos, confirmação, falha e alcance desconhecido.
4. A decisão de uso é contextual; validade temporal não substitui adequação contextual.
5. Confiança quantitativa exige método e calibração; números sem semântica são proibidos como aparência de precisão.
6. Agregação preserva exceções críticas e estados heterogêneos.

### 7.9 Privacidade e retenção

1. Append-only não significa retenção ilimitada.
2. Dados pessoais/sensíveis devem ser minimizados e separados quando possível da prova de integridade.
3. Retenção, acesso, anonimização e eliminação devem ser definidos por finalidade e obrigação aplicável.
4. Uma referência ou hash não deve ser apresentado como solução automática para privacidade.
5. Correções devem preservar rastreabilidade sem perpetuar conteúdo indevido.

### 7.10 Desconhecido e escalonamento

1. Desconhecido permanece distinto de falso, zero, não aplicável e falha confirmada.
2. Toda pendência material deve identificar responsável, causa da incerteza, ação seguinte e revisão.
3. O vencimento do prazo aciona escalonamento, não conversão automática do estado.
4. Bloqueio preventivo deve ter fundamento, escopo, prazo e revisão.
5. A decisão de prosseguir sob incerteza é normativa e deve registrar autoridade, risco aceito e limites.

## 8. Grafo de dependências e prevenção de ciclos

Propõe-se que dependências sejam representadas como relações tipadas em um grafo dirigido. Cada aresta declara:
- origem e destino;
- tipo de dependência (evidencial, temporal, autorização, execução, uso, apresentação);
- condição de ativação;
- versão da regra;
- autoridade que aprovou a regra;
- possibilidade de ciclo;
- comportamento em indisponibilidade;
- evidência necessária para considerar a dependência satisfeita.

Um ciclo não é automaticamente erro: pode representar feedback legítimo. Contudo, um ciclo que exige que A seja confirmado por B e B por A, sem fonte externa ou regra de inicialização, é insolúvel. Nesses casos, a arquitetura deve bloquear a conclusão, declarar o ciclo e exigir um ponto de decisão independente ou uma regra normativa explícita.

Não se deve “resolver” ciclo por prioridade implícita, ordem de chegada ou escolha arbitrária de um estado.

## 9. Matriz de interação com I156 e T156

| Elementos da revisão 156 | Requisito de resposta no desenho 157 | Situação |
|---|---|---|
| I156-01 / T156-01 — expiração durante ação | autorização por efeito e fronteira temporal | Aberto; requer decisão normativa e evidência |
| I156-02 / T156-02 — contestação atrasada | janela de propagação e contenção contextual | Aberto |
| I156-03 / T156-03 — fonte comum | mapa de dependências e independência qualificada | Parcial documental |
| I156-04 / T156-04 — finalidade divergente | finalidade declarada/autorizada/observada | Aberto |
| I156-05 / T156-05 — retry e duplicidade | identidade, idempotência e reconciliação | Parcial documental |
| I156-06 / T156-06 — evento fora de ordem | causalidade, geração e supersessão | Parcial documental |
| I156-07 / T156-07 — compensação e dano | compensação como nova ação e dano secundário | Aberto |
| I156-08 / T156-08 — desconhecido vencido | responsável, prazo e escalonamento | Parcial documental |
| I156-09 / T156-09 — escopos sobrepostos | precedência e conflito explícito | Aberto |
| I156-10 / T156-10 — persistência parcial | atomicidade por classe e reconciliação | Aberto |
| I156-11 / T156-11 — granularidade distinta | identidade própria e relações N:M | Parcial documental |
| I156-12 / T156-24 — simplificação perigosa | escalonamento por consequência | Aberto |

Os 24 cenários T156 permanecem casos de refutação propostos. Este caderno não declara cobertura completa, nem que a matriz garante aprovação futura dos cenários.

## 10. Contraprovas contra a própria matriz 157

- **CP157-01 — Solução textual sem enforcement:** todos os contratos estão documentados, mas o consumidor não os aplica. A matriz não pode ser considerada suficiente.
- **CP157-02 — Regra explícita, autoridade inválida:** a derivação entre domínios é rastreável, mas aprovada por ator sem competência. A rastreabilidade não sana ilegitimidade.
- **CP157-03 — Identidade correta, conteúdo errado:** eventos têm IDs únicos, mas a origem emite conteúdo falso. Unicidade não prova veracidade.
- **CP157-04 — Log íntegro, fluxo incompleto:** todos os eventos recebidos estão preservados, mas uma origem omitiu eventos. Integridade não prova completude.
- **CP157-05 — Projeção consistente, finalidade inadequada:** a projeção está sincronizada, mas o consumidor usa o resultado fora da finalidade. Consistência não prova legitimidade de uso.
- **CP157-06 — Compensação autorizada, dano ampliado:** compensação cumpre o contrato e ainda causa dano maior. Procedimento correto não garante resultado benéfico.
- **CP157-07 — Revisão independente aparente:** revisores usam a mesma fonte contaminada. Número de revisores não prova independência.
- **CP157-08 — Prazo de desconhecido vencido:** escalonamento ocorre, mas autoridade decide sem evidência suficiente. Escalonar não transforma incerteza em certeza.
- **CP157-09 — Perfil de risco mal classificado:** ação irreversível recebe perfil simples. A política de proporcionalidade depende de classificação contestável.
- **CP157-10 — Arquitetura híbrida sem fronteira:** exceções acumuladas tornam impossível saber qual contrato prevalece. Flexibilidade pode degradar coerência.
- **CP157-11 — Retenção minimizada, prova perdida:** dados são eliminados e não resta evidência suficiente para contestar a decisão. Privacidade e prestação de contas exigem equilíbrio explícito.
- **CP157-12 — Estado agregado correto, exceção invisível:** o indicador geral está matematicamente correto, mas oculta caso crítico. Correção agregada não garante comunicação adequada.

Estas contraprovas demonstram limites da própria proposta; não são testes executados.

## 11. Critérios de reprovação da arquitetura, qualquer que seja a opção

Uma arquitetura não deve avançar se:
1. não representar identidades e granularidades distintas;
2. não preservar relações de linhagem e cardinalidade;
3. inferir causalidade apenas por timestamp;
4. não declarar limites de completude do fluxo de eventos;
5. não distinguir autorização, execução, efeito e uso;
6. não tratar expiração/revogação durante execução;
7. permitir autocertificação crítica sem controle compensatório;
8. não representar conflito entre permissões;
9. converter desconhecido em sucesso, zero ou não aplicável;
10. ocultar divergência ou exceção crítica em agregação;
11. não oferecer reconciliação de falhas parciais;
12. presumir compensação reversível;
13. usar finalidade declarada como prova de finalidade real;
14. não declarar política de privacidade e retenção;
15. tornar impossível contestar a origem ou a transformação de uma decisão;
16. usar complexidade como substituto de evidência;
17. simplificar controles sem considerar irreversibilidade e impacto;
18. impedir comparação justa com alternativas.

## 12. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor:
- escolher A, B, C, D ou uma alternativa adicional;
- decidir se os quatro planos são entidades persistentes, domínios lógicos ou projeções;
- aprovar vocabulário, identidades, granularidades e relações;
- escolher política de consistência, latência e divergência;
- definir competência, delegação, segregação e autoridade;
- estabelecer precedência de permissões e política de revogação;
- definir finalidade, fiscalização e consequências de uso indevido;
- aprovar retenção, privacidade e critérios de minimização;
- escolher perfis de risco e limiares de escalonamento;
- autorizar fixtures, implementação, testes e experimentos;
- definir os critérios para eventual mudança de N2 para N3.

O GPT-6 apresenta alternativas, impactos, riscos e contraprovas; não substitui a decisão do autor.

## 13. Estado e preservação

- Caderno 156 recuperado diretamente do repositório, com blob SHA `1907131d35f51a64836e30d6232b3e8ddc8e233d` e 39.310 caracteres.
- 36 achados A156 mapeados individualmente.
- 16 invariantes INV-155 revisadas e reformuladas como candidatas.
- Quatro arquiteturas comparadas por critérios comuns, sem pontuação ou seleção.
- Contrato candidato de consistência elaborado em dez dimensões.
- Interações I156 e cenários T156 relacionados à matriz.
- 12 contraprovas CP157 propostas.
- Nenhum achado declarado fechado.
- Nenhuma arquitetura aprovada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado/executado.
- Nenhum resultado operacional observado ou validado.
- Nenhuma auditoria independente.
- P143-01 permanece **N2 — candidata documental em revisão**.

Este caderno não altera, substitui, renumera ou apaga as Fórmulas 001–122 nem os Cadernos Técnicos Experimentais 001–156.

## 14. Próxima etapa documental

**Caderno Técnico Experimental 158 — Revisão adversarial da matriz 157, do contrato de consistência e dos critérios de seleção arquitetural.**

A próxima revisão deverá tentar refutar:
1. a suficiência da matriz A156;
2. a coerência das 16 invariantes reformuladas;
3. a possibilidade de contratos conflitantes entre domínios;
4. a adequação dos dez blocos do contrato de consistência;
5. a comparabilidade real das quatro arquiteturas;
6. a ausência de pesos e limiares normativos;
7. as contraprovas CP157 e suas lacunas;
8. a possibilidade de uma alternativa arquitetural não contemplada;
9. os riscos de privacidade, autoridade e finalidade;
10. qualquer aparência de validação decorrente apenas da completude documental.

Não criar fixtures, não implementar código e não executar testes sem autorização expressa do autor.

**Princípio final:** uma arquitetura não é superior porque parece mais organizada, centralizada ou sofisticada. Ela precisa preservar aquilo que importa sob conflito, incerteza, falha parcial, contestação e mudança de contexto. Se nenhuma alternativa satisfizer os critérios, a conclusão correta é manter a decisão em aberto — não escolher a menos refutada por conveniência.
