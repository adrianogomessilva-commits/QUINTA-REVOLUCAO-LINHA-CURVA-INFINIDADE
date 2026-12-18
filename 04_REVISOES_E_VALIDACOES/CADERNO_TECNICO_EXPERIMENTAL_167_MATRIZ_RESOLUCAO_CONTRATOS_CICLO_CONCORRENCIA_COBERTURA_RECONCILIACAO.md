# Caderno Técnico Experimental 167 — Matriz de resolução dos achados A166 e contratos de ciclo, concorrência, cobertura e reconciliação

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Documento-base:** Caderno Técnico Experimental 166  
**Blob SHA da base recuperada:** `d8f9c2b05563c73c4abcb1cf83a8831bd35f5af5`  
**Natureza:** matriz documental de resolução, contratos candidatos e contraprovas; sem implementação ou validação operacional  
**Estado:** N2 — candidata documental em revisão

---

## 1. Finalidade e limites

Este caderno transforma os 36 achados A166 em obrigações de resolução rastreáveis e propõe contratos mínimos para quatro áreas: ciclos e transitividade; concorrência e temporalidade; cobertura e propagação; reconciliação e efeitos externos.

A palavra “resolução” significa aqui tratamento documental proposto, não encerramento comprovado. Um achado só poderá ser considerado fechado após critério explícito, evidência adequada, autoridade competente quando necessária e verificação proporcional. Redação mais detalhada, por si só, não prova que um risco foi eliminado.

**Limite epistemológico:** o Caderno 166 foi recuperado com o blob SHA declarado acima. As contraprovas deste documento são análises conceituais e cenários documentais. Não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos; não houve validação operacional nem auditoria independente.

## 2. Vocabulário de estado — proposta para discussão

Para impedir que palavras semelhantes escondam situações diferentes, propõem-se estados distintos. Eles não formam, por enquanto, uma máquina de estados aprovada.

- **Não avaliado:** ainda não houve exame suficiente.
- **Em investigação:** há trabalho de descoberta ou confirmação em curso.
- **Sustentado:** existe evidência identificada que apoia a afirmação, dentro de escopo declarado.
- **Contestado:** existe contestação identificada ainda não resolvida.
- **Indeterminado:** evidência disponível não permite concluir.
- **Não localizado:** a busca declarada não encontrou o vínculo; isso não prova inexistência.
- **Independente sustentado:** há fundamento positivo e delimitado para independência naquele escopo.
- **Afetado confirmado:** a relação material foi sustentada por evidência suficiente para o uso declarado.
- **Não aplicável:** a relação não se aplica por motivo documentado, não por ausência de dados.
- **Revogado:** uma autorização ou afirmação perdeu vigência por fundamento identificável.
- **Reconciliado:** divergências relevantes foram examinadas e o estado resultante foi registrado, com ressalvas.
- **Encerrado no escopo:** obrigações declaradas foram satisfeitas dentro de um limite explícito; não significa alcance universal.

Nenhum estado deve ser inferido apenas da ausência de mensagem, do decurso de prazo, da ordem de chegada ou da conclusão de uma tarefa administrativa.

## 3. Matriz de resolução dos 36 achados A166

A tabela apresenta referência, obrigação candidata, critério documental de suficiência e dependência externa. “Tratamento proposto” não equivale a fechamento.

| Achado | Obrigação de resolução candidata | Critério mínimo para avaliar suficiência | Dependência |
|---|---|---| 
| A166-01 Ciclos | Distinguir ciclo de referência, ciclo causal e ciclo de execução. | Semântica e regra de término definidas por tipo; caso não classificável permanece indeterminado. | Domínio, decisão autoral, teste futuro. |
| A166-02 Transitividade presumida | Não propagar transitivamente sem regra de composição tipada. | Para cada composição, demonstrar compatibilidade de tipo, campo, escopo, tempo e finalidade. | Domínio e evidência. |
| A166-03 Não transitividade | Registrar transformações, filtros e verificações intermediárias. | A independência alegada tem fundamento identificável; não é presumida pelo rótulo. | Evidência e teste. |
| A166-04 Arestas incompatíveis | Permitir relações distintas e coexistentes, sem sobrecarregar uma aresta genérica. | Semântica, direção, escopo e efeito de cada relação não são ambíguos. | Decisão autoral e taxonomia. |
| A166-05 Direção do impacto | Separar dependência, descoberta, notificação e autoridade. | Fluxos distintos são documentados sem inverter causalidade por conveniência. | Modelagem e teste. |
| A166-06 Escopo de campo | Vincular dependência a campos, transformação, versão e intervalo quando conhecidos. | Lacunas de rastreio são explícitas; escopo desconhecido não vira escopo total ou nulo. | Evidência e implementação. |
| A166-07 Desconhecido permanente | Atribuir motivo, responsável, revisão e condição de contenção. | Prazo vencido dispara reavaliação, não conversão automática em verdadeiro/falso. | Governança e autoridade. |
| A166-08 Ausência = independência | Separar “não localizado” de “independente sustentado”. | A conclusão de independência possui evidência positiva e escopo limitado. | Evidência e revisão. |
| A166-09 Sobreposição parcial | Preservar escopo e versão das correções concorrentes. | Composição é demonstrada campo a campo; conflito não é sobrescrito. | Implementação e teste. |
| A166-10 Conflito concorrente | Preservar versões incompatíveis e suspender somente usos justificadamente afetados. | Autoridade de decisão, contestação e efeito provisório definidos. | Autoridade externa e decisão autoral. |
| A166-11 ABA | Identificar versão/evento, não apenas comparar valor final. | A sequência intermediária e seus efeitos permanecem reconstruíveis dentro da retenção legítima. | Especificação e teste. |
| A166-12 Evento tardio | Distinguir chegada, ocorrência, validade, causalidade e versão. | Evento tardio não substitui estado sem reconciliação prevista. | Modelo temporal e teste. |
| A166-13 Retry duplicado | Separar mensagem, tentativa, execução e efeito. | Política identifica quando retry é idempotente e quando exige consulta/reconciliação. | Integração e teste. |
| A166-14 Resultado desconhecido | Preservar estado indeterminado e plano de reconciliação. | Ausência de confirmação não é rotulada sucesso nem falha. | Destinatário e evidência. |
| A166-15 Compensação | Distinguir compensação, reversão e reparação residual. | Efeito original, compensação e dano residual são representados separadamente. | Autoridade e evidência. |
| A166-16 Destino externo | Declarar cobertura observada, declarada, inferida e desconhecida. | Nenhuma afirmação de alcance universal sem prova de alcance correspondente. | Terceiros e evidência. |
| A166-17 Notificação | Separar envio, entrega, recebimento, aplicação e reconciliação. | Cada etapa exige evidência própria; leitura não prova atualização. | Integração e política de evidência. |
| A166-18 Materialidade circular | Exigir fundamento independente e declarar conflitos de interesse. | Justificativa não usa a própria decisão de propagar como prova do impacto. | Governança e decisão autoral. |
| A166-19 Similaridade | Usar similaridade apenas como mecanismo de descoberta. | Nenhum vínculo material é confirmado só por semelhança. | Supervisão e teste. |
| A166-20 Linhagem ausente | Declarar lacuna e investigar proporcionalmente. | Não rastreável não é apresentado como independente; limite e busca são registrados. | Evidência e implementação. |
| A166-21 Criticidade sem retorno | Se níveis forem adotados, definir entrada, saída e revisão. | Toda mudança de nível tem motivo, validade, autoridade e histórico. | Decisão autoral e evidência. |
| A166-22 Migração com perda | Preservar incerteza, contestação, escopo e proveniência na migração. | Perdas semânticas são identificadas, justificadas e aceitas pela autoridade adequada. | Política de dados e teste. |
| A166-23 Conflito entre invariantes | Separar invariantes lógicas de políticas de resposta sob incerteza. | Conflitos e prioridades não são ocultados por uma regra genérica. | Decisão autoral. |
| A166-24 Regra de domínio universalizada | Classificar proposições por natureza e domínio. | Nenhuma regra contextual é declarada universal sem contraexemplos e justificativa. | Pesquisa e decisão autoral. |
| A166-25 Autoridade técnica | Separar registrar, recomendar, conter, aprovar e decidir mérito. | Ação técnica não altera por si só direitos ou validade normativa. | Autoridade competente. |
| A166-26 Segregação nominal | Declarar dimensões de independência e conflitos. | Revisores não são considerados independentes apenas por serem pessoas distintas. | Governança e evidência. |
| A166-27 Contestação decorativa | Definir recebimento, análise, efeito provisório, decisão e recurso. | Contestação tem consequência processual clara e proporcional. | Decisão autoral e autoridade externa. |
| A166-28 Exposição do grafo | Controlar consulta por finalidade, papel e granularidade. | Testar risco de inferência e justificar exposição mínima necessária. | Privacidade e direitos. |
| A166-29 Retenção/minimização | Separar conteúdo, identificador, prova e relação derivada. | Cada classe de dado tem finalidade e retenção justificadas. | Autoridade externa e política. |
| A166-30 Falsa segurança do mínimo | Definir elegibilidade e exclusões do modelo mínimo. | Requisitos essenciais do domínio cabem no modelo sem perda indevida. | Decisão autoral e teste. |
| A166-31 Falsa conformidade do completo | Permitir ausência tipada e qualificar qualidade da evidência. | Campos preenchidos têm proveniência e qualidade declaradas. | Governança e teste. |
| A166-32 Projeções divergentes | Declarar propósito, versão, atualização e pendências por projeção. | Divergência é visível e reconciliada conforme o uso, não escondida por estado global. | Domínio e teste. |
| A166-33 Híbrido sem governança | Definir contrato de extensão, compatibilidade e migração. | Módulos têm responsável, versão e semântica interoperável declarada. | Decisão autoral e governança. |
| A166-34 Trilha externa | Preservar referência, disponibilidade e procedimento de recuperação. | Recuperabilidade é demonstrada periodicamente; indisponibilidade fica explícita. | Implementação e teste. |
| A166-35 Interoperabilidade | Definir vocabulário, versão e resposta a estados não suportados. | Mapeamento não converte estados distintos silenciosamente. | Terceiros e teste. |
| A166-36 Meta-revisão | Incluir busca por categoria ausente e limite do enquadramento. | A revisão registra o que não consegue representar e como isso afeta conclusões. | Pesquisa contínua e revisão externa. |

**Resultado da matriz:** os 36 achados foram mapeados a obrigações candidatas. Nenhum é declarado formalmente fechado. Alguns tratamentos dependem de escolhas normativas, evidência que ainda não existe, autoridades externas ou futura implementação.

## 4. Contrato candidato C167-CYC — ciclos e transitividade

### 4.1 Unidade da relação

Uma relação candidata deve identificar, quando disponível:
- origem e destino, com identidade e versão;
- tipo semântico da relação;
- direção e justificativa;
- campos ou atributos envolvidos;
- transformação ou operação intermediária;
- intervalo temporal e finalidade;
- proveniência e qualidade da evidência;
- estado de contestação e limitações conhecidas.

Campos desconhecidos devem permanecer desconhecidos. Um registro parcial não autoriza inferir que a relação é total.

### 4.2 Ciclos

A detecção de um ciclo é uma observação estrutural, não uma decisão semântica. O contrato distingue:
1. **ciclo referencial:** A menciona B e B menciona A, sem derivação causal;
2. **ciclo de derivação:** cada item depende do resultado do outro;
3. **ciclo operacional:** uma ação desencadeia outra que retorna à primeira;
4. **ciclo de revisão:** decisões de revisão se condicionam mutuamente;
5. **ciclo aparente:** identidade, versão ou granularidade incorreta cria aparência de ciclo.

Para cada tipo, a política de domínio deve definir se o ciclo é permitido, como é analisado e qual condição interrompe o processamento. Não se propõe uma regra universal de rejeição.

### 4.3 Limite de propagação

A propagação deve manter um conjunto de trabalho e registrar quais relações já foram examinadas em determinada versão da análise. Isso pode impedir repetição infinita, mas não prova que a análise está completa. Um limite de passos ou orçamento esgotado deve resultar em “interrompido/incompleto”, nunca em “sem impacto”.

### 4.4 Composição de relações

A composição de A→B e B→C só pode sustentar A→C quando:
- os tipos admitem composição;
- os escopos são compatíveis;
- os campos e transformações não introduzem quebra;
- os intervalos de validade são compatíveis;
- a finalidade da conclusão permite o uso;
- a evidência sustenta a cadeia;
- não há contestação ou lacuna impeditiva não resolvida.

Se uma condição falhar ou for desconhecida, o resultado é “composição não demonstrada”, não “relação inexistente”.

## 5. Contrato candidato C167-CON — concorrência, versões e temporalidade

### 5.1 Identidade de alteração

Distinguir pelo menos:
- identidade do objeto;
- identidade da versão;
- identidade da proposta de correção;
- identidade do evento que comunica a proposta;
- identidade da tentativa de processamento;
- identidade do efeito externo, quando observável.

Essas identidades não são intercambiáveis. O mesmo conteúdo pode reaparecer em versões diferentes; eventos distintos podem carregar o mesmo conteúdo; tentativas diferentes podem corresponder ao mesmo efeito ou a efeitos duplicados.

### 5.2 Concorrência

Quando duas correções atingirem o mesmo objeto:
1. delimitar campos e escopos;
2. verificar se são disjuntas, compatíveis, sobrepostas ou contraditórias;
3. preservar as propostas originais;
4. não escolher pelo horário de chegada como regra universal;
5. registrar a autoridade e a base de cada proposta;
6. suspender apenas usos cuja premissa esteja efetivamente em disputa, quando houver competência e fundamento;
7. encaminhar conflitos de mérito à autoridade legítima;
8. registrar decisão, dissenso, recurso e eventual revisão.

A composição automática de correções disjuntas só é admissível quando a independência entre os campos e os efeitos derivados estiver demonstrada para aquele domínio.

### 5.3 Tempo e ordem

Separar:
- instante declarado de ocorrência;
- instante de registro;
- instante em que a informação se tornou conhecida por determinado agente;
- intervalo de validade alegado;
- intervalo de aplicabilidade a um uso;
- ordem causal conhecida, desconhecida ou parcial.

Relógios podem divergir e timestamps podem ser imprecisos. O contrato não deve converter todos os eventos em uma sequência total fictícia. Em caso de ordem parcial, preservar a incomparabilidade.

### 5.4 Condição ABA e reabertura

Retorno ao mesmo valor não equivale a retorno ao mesmo estado histórico. Uma correção deve referenciar a versão ou evento examinado. Se uma alteração intermediária puder afetar decisões, o estado anterior não deve ser restaurado apenas por igualdade de conteúdo.

Reabertura não deve apagar encerramento anterior: registra novo ciclo de análise, motivo, objeto e relação com a conclusão anterior.

## 6. Contrato candidato C167-COV — cobertura e alcance

### 6.1 Dimensões da cobertura

Não reduzir cobertura a um único percentual. Distinguir:
- **cobertura de inventário:** destinos identificados dentro de um universo declarado;
- **cobertura de rastreabilidade:** destinos com vínculo de proveniência conhecido;
- **cobertura de contato:** destinatários que receberam comunicação;
- **cobertura de confirmação:** destinatários que confirmaram recebimento;
- **cobertura de aplicação:** destinos cuja revisão/aplicação foi evidenciada;
- **cobertura de reconciliação:** efeitos e divergências examinados;
- **cobertura de universo:** qualidade do próprio denominador e conhecimento de destinos externos.

Cobertura elevada de contato não prova cobertura de aplicação. Cobertura de inventário não prova que o inventário inclua todos os destinos existentes.

### 6.2 Universo conhecido e desconhecido

Toda afirmação de cobertura deve declarar:
- universo considerado;
- método de identificação;
- período da busca;
- fontes consultadas;
- exclusões;
- limitações;
- destinos não observáveis ou desconhecidos.

Se o universo não puder ser delimitado, não apresentar proporção como medida de alcance total. Pode-se relatar contagens observadas, mas com qualificação explícita.

### 6.3 Estados de destino

Cada destino pode estar, conforme aplicável, em um dos estados: não identificado; identificado; comunicação pendente; enviado; entrega confirmada; recebimento confirmado; aplicação declarada; aplicação verificada; reconciliação pendente; reconciliado; inacessível; recusado; desconhecido. Esses estados não são uma sequência obrigatória nem equivalem entre si.

### 6.4 Declaração de alcance

Formulação recomendada: “A comunicação foi confirmada para os destinos identificados no inventário X, atualizado no período Y. A aplicação foi verificada nos destinos A e B. Permanecem não observáveis os destinos C e as cópias externas não inventariadas.”

É vedado substituir essa declaração por “todos foram corrigidos” sem evidência de alcance universal.

## 7. Contrato candidato C167-REC — reconciliação e efeitos externos

### 7.1 Camadas separadas

Separar o ciclo em:
1. proposta de correção;
2. avaliação de evidência e autoridade;
3. decisão de iniciar uma propagação;
4. emissão de comunicação ou comando;
5. resultado de transporte;
6. efeito declarado pelo destinatário;
7. verificação independente ou reconciliação;
8. tratamento de divergência e dano residual;
9. encerramento limitado ao escopo comprovado.

Nem todo domínio exigirá todas as etapas, mas qualquer etapa omitida deve ser justificada por finalidade, risco e autoridade.

### 7.2 Timeout e resultado indeterminado

Timeout é ausência de resposta dentro do prazo, não prova de ausência de efeito. Antes de repetir uma ação potencialmente não idempotente, consultar o estado do destinatário ou usar mecanismo de reconciliação. Se isso não for possível, manter indeterminação e escalar conforme política aprovada.

### 7.3 Idempotência

Idempotência é propriedade da operação no contexto do destinatário, não mera propriedade do identificador da mensagem. Uma chave repetida pode ajudar a evitar duplicação apenas se o sistema receptor a implementar corretamente e mantiver o estado necessário. O emissor deve registrar a garantia conhecida e seus limites.

### 7.4 Compensação e dano residual

A compensação cria um novo evento; não apaga o anterior. Registrar:
- efeito inicial;
- fundamento da compensação;
- agente e autoridade;
- efeito esperado;
- efeito observado;
- parte não compensada;
- pessoas ou terceiros afetados, com proteção de dados;
- possibilidade de recurso e reparação adicional.

“Compensado” não deve ser traduzido como “sem dano”.

## 8. Contrato de autoridade e contestação

Uma ação técnica e uma decisão legítima são coisas diferentes. A arquitetura candidata separa:
- quem registra evidência;
- quem propõe uma relação;
- quem classifica provisoriamente;
- quem autoriza contenção técnica;
- quem aprova comunicação externa;
- quem decide mérito ou validade normativa;
- quem revisa a decisão;
- quem recebe contestação e recurso.

Uma única pessoa ou entidade pode exercer mais de uma função em determinados contextos, mas o acúmulo deve ser declarado e justificado, não escondido sob rótulos de independência.

Contestação deve gerar registro acessível ao contestante, dentro dos limites legítimos de privacidade, com protocolo, objeto, fundamento, situação, responsável, prazo ou razão da ausência de prazo, efeito provisório e via de revisão. O recebimento não significa procedência; tampouco pode ser ignorado silenciosamente.

## 9. Contraprovas documentais CP167-01..CP167-20

Estas contraprovas procuram quebrar os contratos propostos; não foram executadas como testes.

1. **CP167-01 — ciclo sem causalidade:** o detector encontra ciclo, mas a classificação causal é falsa.
2. **CP167-02 — ciclo que cresce:** cada iteração cria nova versão e evita a deduplicação simplista.
3. **CP167-03 — composição inválida:** relação A→B é financeira e B→C é temporal; composição não preserva significado.
4. **CP167-04 — transformação validante:** B revalida independentemente C, quebrando a transmissão automática.
5. **CP167-05 — escopo incompleto:** campo usado não foi registrado, embora o vínculo geral seja conhecido.
6. **CP167-06 — concorrência disjunta com efeito comum:** campos distintos afetam a mesma conclusão agregada.
7. **CP167-07 — conflito com autoridade contestada:** dois emissores alegam competência e um deles é contestado.
8. **CP167-08 — ABA com efeito externo:** conteúdo retorna ao valor anterior, mas uma decisão intermediária já foi executada.
9. **CP167-09 — relógio divergente:** timestamp anterior representa registro posterior por diferença de relógio.
10. **CP167-10 — evento duplicado com IDs diferentes:** deduplicação por identificador não reconhece mesmo efeito.
11. **CP167-11 — mesma chave, efeitos diferentes:** idempotência presumida esconde duas execuções legítimas.
12. **CP167-12 — timeout após aplicação:** destinatário aplica e a confirmação se perde.
13. **CP167-13 — notificação sem revisão:** aviso é recebido, mas permanece em fila sem responsável.
14. **CP167-14 — universo incompleto:** relatório mostra 100% dos destinos conhecidos, mas há cópia externa não inventariada.
15. **CP167-15 — cobertura de contato confundida com aplicação:** todos receberam mensagem e nenhum atualizou o uso.
16. **CP167-16 — compensação com dano persistente:** operação é revertida tecnicamente, mas direito ou oportunidade já foi perdido.
17. **CP167-17 — contenção indevida:** risco incerto é usado para suspender todo o sistema, embora só um uso seja afetado.
18. **CP167-18 — omissão perigosa:** dependência não demonstrada é tratada como inexistente em contexto de dano grave plausível.
19. **CP167-19 — contestação sensível:** resposta pública revela dado pessoal que deveria ser protegido.
20. **CP167-20 — encerramento prematuro:** todos os destinos registrados foram reconciliados, mas o universo e a linhagem continuam incompletos.

## 10. Critérios candidatos de suficiência e fechamento

Um achado não deve ser fechado apenas porque:
- existe uma regra escrita;
- um campo foi acrescentado;
- um responsável foi nomeado;
- uma mensagem foi enviada;
- um prazo expirou;
- uma projeção foi atualizada;
- a equipe declarou o risco baixo;
- o cenário não foi reproduzido uma vez.

Para avaliar fechamento, exigir, conforme a natureza do achado:
1. definição inequívoca do problema e do escopo;
2. correção ou justificativa de não correção;
3. evidência adequada à afirmação;
4. contraprova relevante considerada;
5. autoridade legítima para a decisão;
6. limites residuais declarados;
7. rastreabilidade entre achado, obrigação, evidência e decisão;
8. verificação proporcional, independente quando necessária;
9. critério de reabertura diante de mudança de contexto ou nova evidência.

Estados sugeridos: **não tratado**, **tratamento proposto**, **tratamento documental parcial**, **aguardando decisão**, **aguardando evidência**, **aguardando implementação**, **verificado no escopo**, **fechado no escopo**, **reaberto**. Nenhum desses estados deve ser atribuído sem evidência do respectivo requisito.

## 11. Questões ainda abertas

- Como determinar a granularidade mínima de relação sem tornar o sistema impraticável?
- Quais tipos de ciclo podem ser semanticamente válidos?
- Quando uma transformação intermediária quebra a transitividade?
- Como demonstrar independência sem exigir prova impossível?
- Como limitar contenção quando o universo de dependências é desconhecido?
- Quais efeitos podem ser executados automaticamente, se algum?
- Como conciliar contestação, privacidade, retenção e transparência?
- Como medir a qualidade do universo de destinos sem inventar denominador?
- Que garantias podem ser exigidas de terceiros fora do controle da GENIALIDADE?
- Quando uma alternativa local é suficiente e quando a descoberta global é indispensável?
- Como impedir que o próprio mecanismo de classificação de materialidade gere o resultado que depois usa como evidência?
- Como representar desacordo legítimo sem forçar uma falsa síntese?

## 12. Estado e conclusão

- 36 achados A166 mapeados individualmente a obrigações de resolução.
- Quatro contratos candidatos descritos: C167-CYC, C167-CON, C167-COV e C167-REC.
- Vocabulário de estados proposto sem aprovação normativa.
- 20 contraprovas documentais CP167-01..CP167-20 registradas.
- Critérios candidatos de suficiência, fechamento e reabertura descritos.
- Nenhum achado A166 formalmente fechado.
- Nenhuma arquitetura ou política normativa escolhida ou aprovada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional ou auditoria independente realizada.
- Fórmulas 001–122 e Cadernos Técnicos 001–166 permanecem preservados, sem apagar, substituir ou renumerar registros anteriores.

**Estado do P143-01:** N2 — candidata documental em revisão; este caderno não altera sua classificação.

## 13. Próxima etapa proposta

**Caderno Técnico Experimental 168 — Revisão adversarial integrada dos contratos C167-CYC, C167-CON, C167-COV e C167-REC.**

A próxima revisão deve procurar contradições entre os quatro contratos, estados inalcançáveis, estados que nunca terminam, loops de reabertura, divergência entre escopo e cobertura, garantias impossíveis em sistemas externos, colisões de autoridade e formas de declarar conclusão sem prova. Deve também investigar se a arquitetura proposta é excessivamente complexa frente a uma alternativa local e modular.

**Princípio de continuidade:** uma correção só pode ser declarada tão abrangente quanto a evidência permite; um ciclo só pode ser interrompido sem ocultar trabalho pendente; uma ausência só pode significar aquilo que foi efetivamente demonstrado; e a decisão técnica jamais substitui autoridade humana legítima.
