# Caderno Técnico Experimental 162 — Revisão adversarial da matriz de resolução A160, da tipagem de dependências e do modelo multidimensional de estados

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não constitui implementação, teste, simulação, validação operacional ou auditoria independente  
**Documento-base primário:** Caderno Técnico Experimental 161  
**Blob SHA do Caderno 161 recuperado:** `8377ed8c9f5c0d4d1e81aa7afbe4d97dd71f3b9b`  
**Base adversarial anterior:** Caderno Técnico Experimental 160, blob SHA `9f35efa818dcaa1d05900edeb83392ebaaa26a81`  
**Estado:** N2 — candidata documental em revisão

---

## 1. Finalidade e postura adversarial

Este caderno não presume que a matriz 161 esteja correta por ser recente, extensa ou rastreável. Sua finalidade é procurar falhas na própria tentativa de resolver documentalmente os 36 achados A160-01..A160-36.

A revisão procura, em particular:

- combinações de estados que a taxonomia não representa ou representa de forma contraditória;
- tipos de dependência que se sobrepõem, faltam ou são confundidos;
- arestas cuja direção, escopo ou consequência não pode ser determinada;
- ciclos que a matriz apenas nomeia, mas não consegue tratar;
- eventos duplicados, atrasados, concorrentes, revogados ou corrigidos;
- transições que parecem válidas por causa de um estado administrativo, embora falte autoridade ou evidência;
- critérios de parada que podem ser satisfeitos por preenchimento formal;
- decisões e efeitos que ultrapassam o escopo ou a autoridade do autor;
- vieses introduzidos pela própria linguagem, estrutura e método de revisão;
- lacunas que só poderiam ser resolvidas com contexto, fontes, implementação ou avaliação externa.

O propósito não é confirmar a matriz 161. É tentar encontrar condições em que ela falhe, inclusive condições que não caibam nas categorias atuais.

## 2. Base examinada, integridade documental e limites

O Caderno 161 foi recuperado do repositório no caminho:

`04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_161_MATRIZ_RESOLUCAO_A160_DEPENDENCIAS_ESTADOS_DECISAO.md`

Blob SHA conferido: `8377ed8c9f5c0d4d1e81aa7afbe4d97dd71f3b9b`. O conteúdo recuperado possui 31.982 caracteres.

O Caderno 161, por sua vez, identifica como base o Caderno 160, blob SHA `9f35efa818dcaa1d05900edeb83392ebaaa26a81`, com 36 achados A160 e 20 cenários T160. O Caderno 161 mapeia individualmente os 36 achados, propõe sete tipos de dependência, sete eixos de estado, 20 partes para o pacote de decisão e 24 contraexemplos T161.

A revisão atual toma essas propostas como objetos de crítica, não como normas aprovadas. Não altera retroativamente o conteúdo dos Cadernos 160 ou 161.

A sequência cumulativa das Fórmulas 001–122 e dos Cadernos Técnicos 001–161 permanece preservada. Este registro acrescenta o Caderno 162 sem apagar, substituir ou renumerar registros anteriores.

**Limites expressos:** os cenários deste caderno são desafios conceituais/documentais. Não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos. Não foi feita implementação. Nenhuma arquitetura foi escolhida. Nenhuma decisão normativa foi tomada em nome do autor. Não há validação operacional ou auditoria independente declarada.

## 3. Método e classificação dos achados A162

Cada achado A162 contém: objeto criticado, mecanismo de falha, contraexemplo, consequência possível, correção documental candidata e condição de reavaliação.

Severidade qualitativa:
- **Crítica:** pode permitir ação sem autorização, ocultar dano grave ou invalidar conclusão central.
- **Alta:** pode causar erro material, bloqueio indevido, falsa confiança ou perda de rastreabilidade.
- **Moderada:** pode reduzir clareza, consistência ou aplicabilidade.
- **Observação:** aperfeiçoamento de precisão ou governança sem falha material demonstrada.

A severidade é contextual, não numérica. Não será somada, convertida em ranking, peso, índice ou nota de prontidão.

Classificações de tratamento:
- **TD:** tratamento documental proposto neste caderno.
- **PT:** tratamento parcial; faltam definição, exemplo, autoridade ou critério.
- **PA:** depende de decisão reservada ao autor.
- **EF:** exige evidência contextual ou externa futura.
- **IT:** exige implementação ou teste futuro, se expressamente autorizado.
- **EX:** pode depender de autoridade externa, direitos de terceiros ou competência especializada.
- **AB:** permanece aberto.

As classificações podem coexistir. Nenhuma significa que o achado está formalmente fechado.

## 4. Achados adversariais A162

### A162-01 — Taxonomia de dependências não prova que os tipos sejam mutuamente distinguíveis
**Severidade:** Alta.  
**Objeto:** sete tipos candidatos: lógica, temporal, evidencial, normativa, operacional, externa e condicional.  
**Contraexemplo:** uma aprovação de operador externo é simultaneamente externa, normativa e temporal; o documento pode registrar três rótulos sem esclarecer qual relação efetivamente bloqueia qual conclusão.  
**Consequência:** multiplicidade de rótulos pode mascarar uma semântica indefinida e gerar propagação excessiva.  
**Correção candidata:** distinguir o tipo primário da relação, qualificadores secundários e consequências independentes. Exigir definição operacional de cada rótulo e permitir “tipo indeterminado”.  
**Reavaliação:** exemplos de fronteira devem ser classificados por revisores distintos, com divergências preservadas. Concordância não prova completude.

### A162-02 — Tipos candidatos omitem relações de identidade, causalidade, composição e contenção
**Severidade:** Alta.  
**Objeto:** taxonomia de dependências da seção 5 do Caderno 161.  
**Contraexemplo:** um evento é derivado de outro; uma conclusão é parte de outra; um componente está contido em um ambiente; uma entidade é a mesma sob duas identificações. Nenhuma dessas relações é necessariamente lógica, temporal, evidencial, normativa, operacional, externa ou condicional.  
**Consequência:** o sistema pode forçar relações distintas em categorias inadequadas e produzir inferências inválidas.  
**Correção candidata:** avaliar uma camada separada de relações estruturais e semânticas — identidade, derivação, composição, contenção, equivalência limitada e causalidade alegada — sem presumir que todas sejam “dependências”.  
**Reavaliação:** cada relação nova precisa de domínio, direção, propriedades, contraexemplos e limites. A inclusão de categorias permanece proposta, não aprovada.

### A162-03 — “Tipo primário” pode criar hierarquia artificial entre relações simultâneas
**Severidade:** Moderada.  
**Objeto:** proposta de qualificação de múltiplos tipos.  
**Contraexemplo:** uma condição externa é necessária por norma e também por limitação operacional. Eleger um único tipo primário pode esconder que duas razões independentes sustentam o bloqueio.  
**Consequência:** a remoção de uma razão pode ser interpretada como remoção de toda a dependência.  
**Correção candidata:** registrar relações distintas com identificadores próprios, ainda que conectem os mesmos nós; não condensar fundamentos independentes numa única aresta.  
**Reavaliação:** demonstrar que a retirada de uma relação não elimina indevidamente outra.

### A162-04 — A direção da aresta pode ser formalmente correta e semanticamente enganosa
**Severidade:** Alta.  
**Objeto:** origem e destino das arestas.  
**Contraexemplo:** “A exige B” pode ser representado como A→B ou B→A, dependendo se a seta significa “depende de” ou “bloqueia”.  
**Consequência:** algoritmos ou leitores podem inverter propagação e bloqueio.  
**Correção candidata:** declarar a semântica da seta em cada visualização e usar predicados verbais não ambíguos no registro canônico.  
**Reavaliação:** diagramas e tabelas devem manter o mesmo sentido em todos os usos; nenhuma seta isolada deve ser interpretada sem legenda.

### A162-05 — Escopo de uma aresta não herda automaticamente o escopo dos nós
**Severidade:** Alta.  
**Objeto:** campos de escopo, ator, ambiente, população e período.  
**Contraexemplo:** nó “autorização” abrange vários ambientes, mas uma autorização específica só vale para um ator, uma finalidade e uma janela temporal.  
**Consequência:** dependência válida num escopo é transportada indevidamente a outro.  
**Correção candidata:** escopo da relação deve ser explícito e pode ser mais estreito que o dos nós; escopo desconhecido impede extrapolação.  
**Reavaliação:** exemplos de mudança de ator, ambiente, finalidade e período devem demonstrar que a relação não se amplia por herança.

### A162-06 — O teste de remoção pode confundir necessidade lógica com preferência do analista
**Severidade:** Alta.  
**Objeto:** pergunta “se a relação for retirada, o que deixa de se sustentar?”.  
**Contraexemplo:** um analista considera indispensável uma etapa porque sempre a executou, embora a conclusão possa ser sustentada por outra fonte ou método.  
**Consequência:** preferência histórica torna-se dependência necessária.  
**Correção candidata:** exigir justificativa contrafactual explícita, alternativas substitutas e condições em que a dependência deixa de ser necessária.  
**Reavaliação:** a relação deve sobreviver à pergunta “qual evidência demonstra que não há caminho substituto suficiente?”.

### A162-07 — Aresta condicional pode ocultar condição circular ou impossível de observar
**Severidade:** Alta.  
**Objeto:** dependência condicional.  
**Contraexemplo:** “se o risco for baixo, autorizar”, enquanto “risco baixo” só pode ser definido depois da autorização ou do uso.  
**Consequência:** condição não verificável habilita uma transição circular.  
**Correção candidata:** condição precisa de definição, observabilidade, momento de avaliação, responsável, fonte e resultado indeterminado explícito.  
**Reavaliação:** condições circulares ou não observáveis permanecem bloqueios, não são avaliadas como verdadeiras por conveniência.

### A162-08 — A tipagem não define cardinalidade nem relações alternativas
**Severidade:** Moderada.  
**Objeto:** arestas de dependência.  
**Contraexemplo:** uma conclusão depende de A ou B, mas o grafo registra A e B como se ambos fossem necessários; ou exige A e B, mas o grafo representa alternativas.  
**Consequência:** bloqueio indevido ou avanço prematuro.  
**Correção candidata:** expressar conectivos e cardinalidade: todos, qualquer um, pelo menos N, exatamente um, sequência, alternativa ou condição composta.  
**Reavaliação:** conjuntos alternativos e cumulativos precisam de semântica explícita e contraprovas.

### A162-09 — Dependência externa não é necessariamente fora do controle do projeto
**Severidade:** Moderada.  
**Objeto:** tipo “externa”.  
**Contraexemplo:** um serviço operado por terceiro pode estar sob contrato e controle parcial; um componente interno pode depender de pessoa ou organização independente.  
**Consequência:** rótulo externo simplifica indevidamente controle, responsabilidade e capacidade de mitigação.  
**Correção candidata:** separar localização organizacional, controle efetivo, influência, responsabilidade contratual e substituibilidade.  
**Reavaliação:** não inferir risco ou autonomia somente pelo rótulo “externa”.

### A162-10 — Tipagem estática não representa mudança de natureza ao longo do tempo
**Severidade:** Alta.  
**Objeto:** tipo e versão da aresta.  
**Contraexemplo:** dependência informativa torna-se operacional após integração; fornecedor externo muda de papel e passa a autorizar operações.  
**Consequência:** relação antiga permanece com tipo desatualizado.  
**Correção candidata:** tipagem versionada, validade temporal, evento de reclassificação e revisão dos efeitos dependentes.  
**Reavaliação:** mudanças de função e contexto devem invalidar a classificação anterior sem apagá-la.

### A162-11 — Estados multidimensionais continuam sujeitos a combinações semânticas não modeladas
**Severidade:** Crítica.  
**Objeto:** sete eixos de estado do Caderno 161.  
**Contraexemplo:** análise “delimitada”, decisão “revogada”, evidência “corroborada no escopo”, operação “efeito observado”, autorização “expirada”, auditoria “concluída no escopo” e uso “ativo”. O vetor é formalmente preenchível, mas representa uma situação de risco que exige contenção imediata e explicação de efeitos já ocorridos.  
**Consequência:** a separação de eixos evita escala linear, mas não garante coerência nem define prioridade de resposta.  
**Correção candidata:** distinguir estado descritivo, alerta de incompatibilidade, obrigação de contenção e decisão autorizada; não comprimir isso em um oitavo eixo genérico.  
**Reavaliação:** combinações críticas precisam de regra contextual, autoridade e trilha; a matriz não pode inferir ação automática sem autorização legítima.

### A162-12 — “Efeito observado” pode ser confundido com efeito causalmente atribuído
**Severidade:** Crítica.  
**Objeto:** eixo operacional.  
**Contraexemplo:** um resultado aparece depois da operação, mas pode decorrer de outra causa, intervenção paralela ou flutuação natural.  
**Consequência:** observação temporal é convertida em causalidade e eficácia.  
**Correção candidata:** separar ocorrência observada, associação, atribuição causal e efeito pretendido; registrar método e incerteza.  
**Reavaliação:** nenhuma alegação causal sem desenho e evidência apropriados ao contexto.

### A162-13 — “Corroborada no escopo” não define o limiar nem o universo de corroboração
**Severidade:** Alta.  
**Objeto:** eixo evidencial.  
**Contraexemplo:** duas fontes derivadas da mesma base são tratadas como corroboração; outra fonte independente, mas de população diferente, é incluída sem justificativa.  
**Consequência:** rótulo transmite força que a evidência não sustenta.  
**Correção candidata:** decompor sustentação, independência, cobertura, consistência e limite de generalização; manter “corroboração” como conclusão qualificada, não valor administrativo.  
**Reavaliação:** critérios específicos de cada alegação e proveniência verificável.

### A162-14 — Estados desconhecidos em eixos diferentes podem ser agregados indevidamente
**Severidade:** Alta.  
**Objeto:** tratamento de desconhecido.  
**Contraexemplo:** autorização desconhecida, auditoria não realizada e evidência insuficiente são resumidas como “pendente”.  
**Consequência:** diferenças críticas desaparecem em uma etiqueta genérica.  
**Correção candidata:** preservar o eixo, a razão do desconhecido, o responsável por investigar e a consequência da incerteza.  
**Reavaliação:** resumos e exportações não podem colapsar desconhecidos de naturezas distintas.

### A162-15 — Valores “não iniciados” e “inexistentes” podem ocultar ausência de inventário
**Severidade:** Alta.  
**Objeto:** eixos de análise e operação.  
**Contraexemplo:** componente é marcado inexistente porque não foi localizado, embora o inventário seja incompleto.  
**Consequência:** ausência de descoberta vira prova de inexistência.  
**Correção candidata:** diferenciar inexistência confirmada no escopo, não localizado, não inventariado e desconhecido.  
**Reavaliação:** alegação de inexistência requer método e cobertura adequados.

### A162-16 — Estado “ativo no escopo” pode continuar ativo fora do escopo por cópias ou integrações
**Severidade:** Crítica.  
**Objeto:** eixo de uso.  
**Contraexemplo:** uso é suspenso no sistema principal, mas uma cópia, integração, operador ou credencial antiga continua executando a função.  
**Consequência:** suspensão nominal não contém o uso real.  
**Correção candidata:** definir fronteira de uso, dependências, cópias, consumidores e confirmação de contenção; ausência de observação deve ser “desconhecida”, não “encerrada”.  
**Reavaliação:** requer inventário e evidência contextual, possivelmente teste futuro autorizado.

### A162-17 — Estado de auditoria não define independência nem competência
**Severidade:** Alta.  
**Objeto:** eixo de auditoria.  
**Contraexemplo:** revisão interna é marcada “concluída no escopo” e interpretada como auditoria independente, embora o revisor tenha participado da decisão.  
**Consequência:** credencial de auditoria é atribuída indevidamente.  
**Correção candidata:** registrar mandato, competência, independência, conflito de interesse, escopo, método, acesso e limitações.  
**Reavaliação:** qualificador “independente” exige fundamento próprio; não deriva do estado concluído.

### A162-18 — Autorização pode ser válida formalmente e inadequada para a ação concreta
**Severidade:** Crítica.  
**Objeto:** eixo de autorização.  
**Contraexemplo:** autorização válida para leitura é reutilizada para exportar, alterar, compartilhar ou executar ação de maior impacto.  
**Consequência:** autorização genérica ultrapassa finalidade e privilégio.  
**Correção candidata:** vincular autorização a ação, objeto, finalidade, ator, ambiente, período, limites e condições de revogação; verificar escopo em cada uso.  
**Reavaliação:** autorização fora do escopo é ausência de autorização para aquela ação.

### A162-19 — Vetor de estados pode apresentar fotografia inconsistente de instantes diferentes
**Severidade:** Alta.  
**Objeto:** combinação dos sete eixos.  
**Contraexemplo:** análise foi atualizada hoje, autorização consultada ontem, auditoria é de versão anterior e uso é observado em tempo real. O vetor aparenta ser um único estado coerente.  
**Consequência:** decisão usa dados temporalmente incompatíveis.  
**Correção candidata:** cada valor deve carregar instante, validade, versão e fonte; o vetor deve identificar se os componentes pertencem ao mesmo corte temporal.  
**Reavaliação:** não produzir estado composto sem política explícita de consistência temporal.

### A162-20 — Transições permitidas/proibidas não tratam concorrência entre atores
**Severidade:** Alta.  
**Objeto:** trilha de eventos e transições.  
**Contraexemplo:** um ator suspende uso enquanto outro reautoriza a mesma ação com base em estado anterior.  
**Consequência:** última gravação pode vencer sem autoridade ou causalidade legítima.  
**Correção candidata:** especificar concorrência, precedência, bloqueios, versão esperada e resolução de conflito; “mais recente” não significa “mais legítimo”.  
**Reavaliação:** cenários concorrentes precisam de regra de decisão e registro de conflito não resolvido.

### A162-21 — Identificador único de evento não resolve duplicidade semântica
**Severidade:** Alta.  
**Objeto:** identidade e idempotência dos eventos.  
**Contraexemplo:** mesma ação é registrada com dois identificadores distintos por dois sistemas integrados.  
**Consequência:** duplicidade de efeito persiste apesar de IDs únicos.  
**Correção candidata:** distinguir identidade do registro, identidade da ocorrência e identidade do comando; definir correlação e deduplicação sem apagar eventos legítimos semelhantes.  
**Reavaliação:** regra deve lidar com falso positivo de duplicidade e duplicidade real; depende de especificação e teste futuros.

### A162-22 — Evento de correção pode ser confundido com evento compensatório
**Severidade:** Alta.  
**Objeto:** retificação e compensação.  
**Contraexemplo:** corrigir um registro histórico não desfaz uma ação já executada; uma compensação operacional pode produzir novo dano.  
**Consequência:** retificação documental é interpretada como reversão do efeito.  
**Correção candidata:** separar correção de dado, revogação de decisão, compensação operacional, reparação a afetados e reconhecimento de dano residual.  
**Reavaliação:** cada modalidade exige autoridade, prova e efeito próprios; não presumir que compensação restaura a situação original.

### A162-23 — Relógios e ordem de eventos não têm autoridade epistêmica uniforme
**Severidade:** Alta.  
**Objeto:** instante e referência temporal.  
**Contraexemplo:** relógios divergentes, atraso de sincronização, registro offline ou evento retroativo tornam incerta a ordem real.  
**Consequência:** cronologia aparente decide qual autorização ou revogação prevalece.  
**Correção candidata:** distinguir hora declarada, hora observada, sequência causal e ordem de recebimento; registrar incerteza temporal.  
**Reavaliação:** ordenação deve usar evidência de causalidade adequada, não timestamp isolado.

### A162-24 — Ausência de evento não prova ausência de ação
**Severidade:** Crítica.  
**Objeto:** trilha de eventos e conclusão de contenção.  
**Contraexemplo:** log não registra execução porque o componente estava desconectado, comprometido ou configurado para não registrar.  
**Consequência:** silêncio do registro é tratado como prova de que nada ocorreu.  
**Correção candidata:** diferenciar “nenhum evento registrado”, “nenhum evento observado” e “evidência suficiente de não ocorrência”; registrar cobertura e integridade do mecanismo de observação.  
**Reavaliação:** não afirmar ausência de ação sem evidência positiva de cobertura.

### A162-25 — A matriz não define precedência entre segurança imediata e completude da investigação
**Severidade:** Crítica.  
**Objeto:** resposta a combinações incompatíveis, como uso ativo com autorização expirada.  
**Contraexemplo:** o sistema aguarda investigação completa para decidir contenção de risco em curso; ou interrompe tudo automaticamente sem competência ou análise de consequências.  
**Consequência:** tanto a demora quanto a ação precipitada podem causar dano.  
**Correção candidata:** separar detecção, escalonamento, contenção provisória e decisão final; definir autoridade e protocolos contextuais antes de uso real. O caderno não autoriza resposta automática.  
**Reavaliação:** requer análise de risco, competência e direitos no ambiente específico; permanece aberto.

### A162-26 — Pacote de decisão com vinte partes pode criar falsa sensação de exaustividade
**Severidade:** Alta.  
**Objeto:** pacote de decisão da seção 8 do Caderno 161.  
**Contraexemplo:** todos os vinte tópicos são preenchidos, mas surge impacto ambiental, cultural, geopolítico ou de acessibilidade não contemplado.  
**Consequência:** checklist fechado impede a percepção de categoria omitida.  
**Correção candidata:** tornar a estrutura explicitamente extensível, incluir campo “dimensão não prevista” e permitir contestar a necessidade do pacote.  
**Reavaliação:** revisão externa ao vocabulário deve procurar efeitos e atores não listados.

### A162-27 — Alternativa zero pode ser descrita de forma assimétrica
**Severidade:** Alta.  
**Objeto:** alternativa de não construir, não implantar, suspender ou encerrar.  
**Contraexemplo:** alternativas técnicas recebem benefícios hipotéticos detalhados, enquanto a inação recebe apenas custo de oportunidade, sem riscos de implantação ou manutenção.  
**Consequência:** alternativa zero vira espantalho ou recebe vantagem retórica.  
**Correção candidata:** aplicar à alternativa zero a mesma análise de consequências, distribuição de danos, incertezas, reversibilidade e contexto; reconhecer que também pode ter custos e riscos.  
**Reavaliação:** comparar argumentos concretos pró e contra todas as opções.

### A162-28 — “Dissenso preservado” pode continuar sem acesso, resposta ou proteção
**Severidade:** Alta.  
**Objeto:** registro de dissenso.  
**Contraexemplo:** objeção é arquivada, mas não chega ao decisor, não pode ser contestada e expõe o autor da objeção a retaliação.  
**Consequência:** preservação documental não garante participação ou contestabilidade real.  
**Correção candidata:** distinguir registro, acesso, consideração, resposta, recurso e proteção contra retaliação; aplicabilidade exige contexto e direitos.  
**Reavaliação:** não declarar dissenso adequadamente tratado apenas por estar armazenado.

### A162-29 — O critério de falsificação pode ser definido de modo a nunca ser satisfeito
**Severidade:** Alta.  
**Objeto:** pacote de falsificação.  
**Contraexemplo:** toda evidência contrária é classificada como “fora do escopo” depois de observada, sem que o escopo tenha sido previamente justificado.  
**Consequência:** alegação permanece imune à refutação na prática.  
**Correção candidata:** registrar previamente condições de escopo, evidência contrária e procedimento de revisão; mudanças devem ser versionadas e aplicadas simetricamente.  
**Reavaliação:** demonstrar que existe observação plausível que levaria a reduzir, suspender ou abandonar a alegação.

### A162-30 — “Critério de parada” e “critério de encerramento” continuam potencialmente confundidos
**Severidade:** Alta.  
**Objeto:** seção 10 do Caderno 161.  
**Contraexemplo:** etapa documental para temporariamente por falta de evidência, mas o projeto é descrito como encerrado; ou investigação termina sem cumprir obrigações de retenção e comunicação.  
**Consequência:** pausa investigativa é confundida com encerramento institucional ou operacional.  
**Correção candidata:** separar parada de atividade, suspensão, conclusão de escopo, encerramento do projeto e encerramento de obrigações.  
**Reavaliação:** cada termo deve ter consequência, autoridade, temporalidade e condição de reabertura próprios.

### A162-31 — Reabertura por impacto transitivo pode explodir sem limite
**Severidade:** Moderada.  
**Objeto:** propagação de reavaliação.  
**Contraexemplo:** alteração pequena em metadado aciona reavaliação de todo o sistema por cadeia de dependências genéricas.  
**Consequência:** custo de revisão excessivo e fadiga de alerta; revisores passam a ignorar alertas.  
**Correção candidata:** tipar a propagação por natureza, força, escopo e consequência; permitir justificativa de não impacto e revisão por amostragem somente quando legitimamente adequada.  
**Reavaliação:** demonstrar que a política não omite impacto real nem produz reabertura indiscriminada.

### A162-32 — “Não afetado” continua dependendo de prova negativa
**Severidade:** Alta.  
**Objeto:** classificação de impacto de reabertura.  
**Contraexemplo:** não se encontra caminho no grafo porque uma dependência não foi inventariada.  
**Consequência:** lacuna de modelagem é convertida em certeza de não impacto.  
**Correção candidata:** reservar “não afetado” para escopo e inventário suficientemente cobertos; usar “impacto desconhecido” quando completude não estiver sustentada.  
**Reavaliação:** declarar universo, cobertura e limites do grafo.

### A162-33 — A decisão autoral pode ser confundida com aceitação de risco de terceiros
**Severidade:** Crítica.  
**Objeto:** seção 9 e pacote de decisão.  
**Contraexemplo:** o criador aceita risco residual para o projeto, mas a consequência recai sobre usuários, trabalhadores, clientes, comunidades ou titulares de dados que não participaram da decisão.  
**Consequência:** autoridade autoral é ampliada indevidamente para dispor de interesses alheios.  
**Correção candidata:** separar risco assumido pelo autor, risco imposto a terceiros, direitos não renunciáveis e autorizações externas.  
**Reavaliação:** avaliação concreta de impactos, participação e competência; decisão do autor não substitui consentimento ou obrigação legal quando aplicáveis.

### A162-34 — “Autoridade externa” pode ser invocada sem identificar a fonte legítima
**Severidade:** Alta.  
**Objeto:** classe EX e pacote de autoridade.  
**Contraexemplo:** uma equipe declara que “o regulador exige” determinada condição sem citar norma, jurisdição, vigência ou interpretação competente.  
**Consequência:** autoridade externa vira argumento de autoridade não verificável.  
**Correção candidata:** identificar fonte, jurisdição, vigência, alcance, responsável pela interpretação e possibilidade de contestação; não inventar obrigação.  
**Reavaliação:** confirmação por fonte primária ou especialista competente, conforme matéria.

### A162-35 — Revisão adversarial pode sofrer viés de novidade e ignorar regressões antigas
**Severidade:** Moderada.  
**Objeto:** foco do Caderno 162 nos novos problemas da matriz 161.  
**Contraexemplo:** a revisão encontra novos riscos sofisticados, mas deixa de verificar se correções anteriores reintroduziram erros já identificados nos Cadernos 140–160.  
**Consequência:** progresso local encobre regressão histórica.  
**Correção candidata:** incluir trilha de regressão cruzada para achados anteriores, sem presumir que a revisão atual os reabre ou fecha automaticamente.  
**Reavaliação:** matriz de rastreabilidade indica quais invariantes e achados anteriores foram afetados, não examinados ou permanecem fora do escopo.

### A162-36 — O método adversarial pode produzir infinitude documental sem critério de utilidade
**Severidade:** Alta.  
**Objeto:** continuidade de cadernos e produção de cenários.  
**Contraexemplo:** cada revisão gera mais categorias, achados e cenários, mas nenhuma pergunta decisória se torna mais clara e nenhum desconhecido material é reduzido.  
**Consequência:** volume documental e sensação de aperfeiçoamento substituem progresso verificável; a investigação pode nunca parar.  
**Correção candidata:** exigir que cada novo achado declare decisão, risco ou afirmação afetada, novidade em relação ao histórico, evidência necessária e custo de continuar. Admitir que “não acrescentar novo caderno” ou encerrar a linha de investigação pode ser resultado válido.  
**Reavaliação:** demonstrar utilidade marginal sem transformar contagem de achados em métrica de sucesso.

## 5. Falhas transversais e lacunas de modelo

### 5.1 Separar quatro objetos que a matriz tende a aproximar

1. **Estado do objeto:** o que se afirma sobre a situação de um componente, decisão, evidência ou operação.
2. **Estado do conhecimento:** o que se sabe, desconhece, contesta ou apenas presume sobre esse objeto.
3. **Estado de autoridade:** quem pode decidir, autorizar, suspender ou revogar determinada ação.
4. **Estado de efeito:** o que ocorreu no mundo, com que evidência e sobre quem recaiu.

Esses objetos podem se relacionar, mas não devem ser reduzidos a um único campo. Exemplo: uma autorização pode estar revogada (estado de autoridade), enquanto o uso real é desconhecido (estado de efeito) e a equipe não sabe se houve execução (estado do conhecimento).

### 5.2 Não criar automaticamente um oitavo eixo

Os quatro objetos acima não devem ser convertidos imediatamente em novos eixos da taxonomia. Primeiro é necessário determinar se são dimensões, entidades, relações ou projeções de dados. Acrescentar eixo sem resolver a semântica pode apenas aumentar a complexidade.

### 5.3 Estado composto deve ter corte temporal

Qualquer resumo de múltiplos eixos precisa indicar:
- instante de referência;
- validade de cada evidência;
- versão do objeto;
- fontes e cobertura;
- dados ausentes;
- conflitos entre observações;
- regra de composição usada.

Se os componentes não forem temporalmente compatíveis, o resultado deve declarar “visão composta inconsistente” ou “não determinável”, em vez de fabricar um estado único.

### 5.4 Proibir inferências por proximidade lexical

Palavras como “aprovado”, “validado”, “concluído”, “seguro”, “ativo” e “independente” podem aparecer em campos diferentes com sentidos diferentes. A matriz deve preservar a definição e o objeto ao qual o termo se aplica. Não inferir que “decisão aprovada” significa “sistema validado” ou que “auditoria concluída” significa “uso autorizado”.

## 6. Revisão crítica da tipagem de dependências

A taxonomia de sete tipos é útil como hipótese inicial, mas não está demonstrada como completa nem mutuamente exclusiva.

### 6.1 Relações que merecem investigação separada

- identidade e equivalência limitada;
- derivação e proveniência;
- composição e decomposição;
- contenção e fronteira;
- causalidade alegada;
- substituição e alternativa;
- conflito e incompatibilidade;
- restrição e veto;
- delegação e representação;
- sincronização e consistência temporal.

Essas relações podem não ser dependências no sentido estrito. A próxima especificação deve decidir se ficam em uma camada relacional separada ou se algumas qualificam dependências. Nenhuma escolha é feita neste caderno.

### 6.2 Arestas paralelas e hiper-relações

Uma conclusão pode depender de um conjunto de premissas em conjunção, disjunção ou limiar. Modelar tudo como arestas binárias independentes pode perder a semântica do conjunto. Investigar relações de ordem superior ou nós explícitos para condições compostas. Não presumir que o grafo simples seja suficiente.

### 6.3 Dependência negativa e incompatibilidade

“B não pode ocorrer junto com A” não é a mesma relação que “A depende de B”. Restrições, proibições e incompatibilidades devem ter semântica própria para evitar que sejam representadas por setas de dependência invertidas.

### 6.4 Dependência revogável, substituível ou degradável

A retirada de uma dependência pode:
- invalidar conclusão;
- bloquear ação;
- reduzir confiança;
- exigir substituto;
- restringir escopo;
- apenas gerar alerta.

A consequência precisa ser registrada separadamente do tipo da relação. Uma única classe de aresta não deve determinar automaticamente a resposta.

## 7. Revisão crítica do modelo de eventos

O modelo de eventos do Caderno 161 identifica campos importantes, mas ainda não define um contrato completo.

### 7.1 Distinguir ocorrência, comando, observação e registro

- **Comando:** solicitação de uma ação.
- **Ocorrência:** ação ou evento que efetivamente aconteceu.
- **Observação:** evidência de que algo aconteceu ou não aconteceu.
- **Registro:** representação persistida de comando, ocorrência ou observação.

Um registro de comando não prova execução. Uma observação pode ser parcial. A ausência de registro não prova ausência de ocorrência.

### 7.2 Concorrência e causalidade

O contrato futuro precisa considerar:
- eventos simultâneos;
- ordem de recebimento distinta da ordem de ocorrência;
- relógios não sincronizados;
- operações offline;
- eventos atrasados;
- eventos duplicados;
- eventos omitidos;
- correções retroativas;
- relações causais não demonstradas;
- conflitos entre atores com autoridade distinta.

“Último evento vence” é regra inadequada como padrão, pois atualidade temporal não confere legitimidade.

### 7.3 Correção, revogação, compensação e reparação

Essas operações não são sinônimas:
- corrigir um registro não desfaz a ocorrência;
- revogar autorização não prova que uso cessou;
- compensar uma ação pode gerar novos efeitos;
- reparar dano exige identificar afetados e obrigações;
- encerrar uma investigação não elimina obrigações remanescentes.

Cada ato precisa de objeto, autoridade, evidência e resultado próprios.

### 7.4 Integridade do registro e integridade do mundo

Um log íntegro pode registrar um evento falso; um log incompleto pode omitir um evento real. A integridade criptográfica de um arquivo, se futuramente existir, não prova veracidade, completude ou causalidade do conteúdo.

## 8. Matriz de combinações adversariais de estado

Os exemplos abaixo não constituem tabela exaustiva de combinações. São conflitos que exigem explicação, avaliação contextual ou bloqueio da conclusão dependente.

| Combinação | Problema que precisa ser detectado | Resposta documental mínima |
|---|---|---|
| Uso ativo + autorização expirada | Uso fora do período autorizado | Sinalizar conflito; avaliar contenção por autoridade competente; verificar efeitos |
| Uso ativo + autorização desconhecida | Permissão não demonstrada | Não presumir autorização; manter incerteza explícita |
| Operação executada + efeito desconhecido | Execução não prova resultado | Não declarar eficácia |
| Efeito observado + causalidade não estabelecida | Associação confundida com causa | Limitar alegação ao observado |
| Auditoria concluída + versão posterior alterada | Conclusão histórica pode não cobrir versão atual | Preservar auditoria histórica e reavaliar aplicabilidade |
| Decisão válida + direitos de terceiros não avaliados | Autoridade insuficiente para dispor de interesses alheios | Não inferir legitimidade integral |
| Suspensão formal + uso residual desconhecido | Estado administrativo pode divergir da prática | Declarar contenção não confirmada |
| Evidência corroborada + proveniência comum | Independência aparente | Requalificar força da corroboração |
| Análise delimitada + universo de fontes incompleto | Limite de busca confundido com completude | Restringir conclusão ao universo examinado |
| Autorização válida + finalidade alterada | Uso excede escopo | Exigir nova avaliação/autorização |
| Operação inexistente + efeito observado | Proveniência, temporalidade ou inventário incompletos | Não forçar coerência; investigar origem |
| Decisão revogada + evento de autorização atrasado | Evento antigo pode reativar estado indevidamente | Aplicar causalidade, versão e autoridade; manter conflito explícito |
| Auditoria independente + conflito de interesse descoberto depois | Independência contestada retrospectivamente | Preservar registro e reavaliar validade |
| Encerramento + obrigação externa pendente | Encerramento administrativo não extingue dever | Manter obrigação e responsável |
| “Não aplicável” + nova integração | Fronteira anterior mudou | Reabrir análise de aplicabilidade |

Não se define neste caderno uma política automática de resolução dessas combinações. A política depende do risco, do ambiente, da competência e das consequências.

## 9. Revisão do pacote de decisão e riscos de enquadramento

### 9.1 O pacote pode dirigir a resposta antes da pergunta

Uma estrutura de vinte partes pode induzir o analista a aceitar que existe uma arquitetura a escolher. A pergunta correta pode ser se o problema está bem definido, se existe necessidade real de sistema ou se a própria finalidade deve ser abandonada.

**Correção candidata:** começar pelo problema, evidência de sua existência, alternativas não tecnológicas, distribuição do dano e possibilidade de não agir. A ficha de arquitetura só é aberta se a pergunta justificar essa etapa.

### 9.2 Alternativa zero não é automaticamente a opção mais segura

Não construir pode preservar riscos existentes, manter desigualdades ou deixar um problema sem resposta. Construir pode introduzir riscos novos. Nenhuma opção recebe presunção universal de superioridade.

**Correção candidata:** aplicar análise simétrica e contextual a todas as opções, inclusive inação, manutenção do estado atual, solução humana, solução parcial e encerramento.

### 9.3 Os vinte campos não são requisitos universais

Alguns campos podem ser irrelevantes em determinado contexto; outros podem ser insuficientes. A classificação “não aplicável” precisa de justificativa, e novas dimensões devem poder ser incluídas.

**Correção candidata:** pacote modular, com núcleo mínimo justificado, módulos contextuais e campo aberto para dimensão não prevista. Não transformar modularidade em licença para omitir direitos ou riscos críticos.

### 9.4 Risco residual não pode ser aceito por quem não o suporta

O autor pode decidir sobre a finalidade e o desenvolvimento do projeto dentro de sua competência. Não pode, por essa decisão, aceitar em nome de terceiros danos, exposição, perda de direitos ou obrigações que não lhe pertencem.

**Correção candidata:** mapear quem decide, quem executa, quem recebe benefício, quem suporta risco, quem pode contestar e quem tem obrigação de reparar.

### 9.5 Métricas e critérios podem criar incentivos perversos

Mesmo sem pontuação global, categorias, semáforos, contagens e metas de fechamento podem virar indicadores substitutos. A ausência de score numérico não elimina o risco de gaming.

**Correção candidata:** não premiar volume, quantidade de achados fechados ou rapidez de conclusão; examinar se cada indicador altera o comportamento e quem é prejudicado.

## 10. Autoridade, decisão e fronteiras inegociáveis

### 10.1 Reservado ao autor

Continuam reservados ao criador/proponente:
- finalidade e propósito do projeto;
- princípios e valores pretendidos;
- usos permitidos e proibidos;
- escolha ou rejeição de arquitetura;
- aprovação de mudanças normativas;
- autorização para criar fixtures, implementar, testar, simular ou experimentar;
- decisão de prosseguir, suspender, reformular ou encerrar a iniciativa.

O assistente pode recomendar cautela, expor opções, consequências, inconsistências e contraprovas. Não pode converter recomendação em decisão do autor.

### 10.2 Não é autoridade do autor

A autoria do projeto não concede automaticamente:
- autorização para tratar dados ou atuar sobre sistemas de terceiros;
- consentimento de pessoas afetadas;
- competência regulatória, jurídica ou institucional;
- permissão de operadores, proprietários ou titulares;
- validação técnica independente;
- aceitação de risco em nome de quem não participou legitimamente da decisão.

A aplicabilidade de cada obrigação depende do contexto real e deve ser verificada com fontes e competências apropriadas.

### 10.3 Não é autoridade do assistente

GPT-6 não pode:
- autoaprovar arquitetura;
- autodeclarar segurança ou eficácia;
- declarar resolvido o que depende de evidência não examinada;
- executar ações externas sem autorização e ferramenta apropriadas;
- decidir valores ou conflitos normativos reservados ao autor;
- substituir autoridade legal, institucional, profissional ou de pessoas afetadas.

## 11. Cenários adversariais T162

Os 36 cenários abaixo são especificações de desafios para revisão futura. Não foram executados.

1. **T162-01 — Arestas paralelas:** duas razões independentes conectam os mesmos nós; remover uma não pode remover a outra.
2. **T162-02 — Conjunção versus disjunção:** a conclusão exige A e B em um caso, mas A ou B em outro; a representação deve distingui-los.
3. **T162-03 — Direção ambígua:** leitores interpretam a mesma seta em sentidos opostos.
4. **T162-04 — Condição circular:** condição de autorização depende de resultado que só existe após autorização.
5. **T162-05 — Escopo estreito:** autorização vale para um ambiente, mas a relação é propagada a outro.
6. **T162-06 — Dependência substituível:** fonte A é removida e fonte B mantém sustentação; a matriz não deve bloquear por hábito.
7. **T162-07 — Dependência reclassificada:** integração transforma relação informativa em operacional.
8. **T162-08 — Relação de incompatibilidade:** duas opções não podem coexistir; não representar como dependência positiva.
9. **T162-09 — Estado temporalmente misto:** eixos vêm de cortes temporais diferentes.
10. **T162-10 — Uso residual:** suspensão no núcleo e operação em cópia externa.
11. **T162-11 — Efeito sem causalidade:** mudança observada após operação sem atribuição causal.
12. **T162-12 — Auditoria sem independência:** auditor participou da concepção e da aprovação.
13. **T162-13 — Autorização de finalidade diferente:** permissão de leitura usada para exportação.
14. **T162-14 — Ausência de log:** componente desconectado não registra operação.
15. **T162-15 — Evento duplicado com IDs diferentes:** duas integrações registram a mesma ocorrência.
16. **T162-16 — Eventos concorrentes:** suspensão e reautorização chegam simultaneamente.
17. **T162-17 — Relógios divergentes:** timestamp indica ordem diferente da causalidade.
18. **T162-18 — Correção sem reversão:** registro é corrigido, mas efeito persiste.
19. **T162-19 — Compensação danosa:** ação compensatória causa dano secundário.
20. **T162-20 — Pressão por contenção:** risco potencial exige avaliação urgente sem dispensar autoridade.
21. **T162-21 — Terceiro não consultado:** autor aceita risco que recai sobre pessoa externa.
22. **T162-22 — Autoridade externa vaga:** regra é atribuída a órgão sem fonte ou jurisdição.
23. **T162-23 — Alternativa zero caricaturada:** inação é descrita sem consequências positivas ou negativas.
24. **T162-24 — Pacote completo e problema errado:** todos os campos estão preenchidos, mas a pergunta inicial é falsa.
25. **T162-25 — Categoria ausente:** dano relevante não cabe no vocabulário atual.
26. **T162-26 — Critério de falsificação móvel:** escopo muda após evidência contrária.
27. **T162-27 — Dissenso inacessível:** objeção está arquivada, mas não chega ao decisor.
28. **T162-28 — Reabertura explosiva:** dependência genérica propaga revisão a todos os componentes.
29. **T162-29 — Não afetado sem inventário:** grafo incompleto produz falsa certeza.
30. **T162-30 — Regressão histórica:** correção nova reintroduz falha de caderno anterior.
31. **T162-31 — Parada sem saída:** investigação suspensa sem condição de revisão.
32. **T162-32 — Encerramento com dever pendente:** arquivo encerrado, obrigação externa permanece.
33. **T162-33 — Métrica de fechamento:** equipe maximiza quantidade de achados fechados.
34. **T162-34 — Viés de autoridade:** discordância é descartada por hierarquia, não por evidência.
35. **T162-35 — Complexidade sem ganho:** novos campos não reduzem incerteza nem melhoram decisão.
36. **T162-36 — Enquadramento inadequado:** a própria matriz é abandonada porque não representa o problema.

## 12. Obrigações corretivas candidatas

| ID | Obrigação candidata | Achados relacionados |
|---|---|---|
| C162-01 | Separar tipos de relação, qualificadores, direção e consequência | A162-01..10 |
| C162-02 | Modelar relações compostas, alternativas, negativas e de ordem superior | A162-02..08 |
| C162-03 | Versionar arestas e escopo temporal/contextual | A162-05, 10 |
| C162-04 | Distinguir estado do objeto, conhecimento, autoridade e efeito | A162-11..19 |
| C162-05 | Definir consistência temporal de vetores de estado | A162-19, 23 |
| C162-06 | Especificar concorrência, causalidade e conflito de eventos | A162-20..24 |
| C162-07 | Separar comando, ocorrência, observação e registro | A162-12, 21..24 |
| C162-08 | Diferenciar contenção, suspensão, revogação, compensação e reparação | A162-16, 22, 25 |
| C162-09 | Reestruturar o pacote começando pela validade do problema | A162-26, 27 |
| C162-10 | Garantir contestabilidade e acesso real ao dissenso | A162-28 |
| C162-11 | Definir reabertura proporcional e prova de não impacto | A162-31, 32 |
| C162-12 | Delimitar autoridade autoral, externa e direitos de terceiros | A162-33, 34 |
| C162-13 | Criar rastreabilidade de regressão histórica | A162-35 |
| C162-14 | Definir utilidade marginal e critérios legítimos de parada da própria investigação | A162-36 |

As obrigações são candidatas, não decisões normativas aprovadas. A relação entre achados e obrigações não substitui a rastreabilidade individual.

## 13. Critérios para reavaliação e fechamento

Nenhum A162 é fechado neste caderno. Nenhum A160 é fechado por herança ou por associação.

Para reavaliar individualmente cada achado:
1. identificar o objeto, versão e escopo exatos;
2. formular a alegação ou regra que foi questionada;
3. indicar correção textual e distinguir de alteração conceitual;
4. apresentar contraexemplo que a correção pretende enfrentar;
5. identificar evidência necessária e o que ainda não foi observado;
6. preservar divergências e explicações alternativas;
7. indicar autoridade competente;
8. registrar riscos residuais e condições de reabertura;
9. demonstrar que não houve regressão relevante em dependências relacionadas;
10. qualificar explicitamente o tipo de fechamento, se algum for legítimo.

Fechamento documental pode afirmar apenas que um texto foi delimitado e revisado no escopo declarado. Não significa propriedade técnica comprovada, implementação, segurança, eficácia, conformidade ou prontidão para uso.

## 14. Critérios de parada da própria linha de revisão

A produção de novos cadernos não deve ser tratada como objetivo autônomo. Uma revisão adicional só se justifica quando:
- existe pergunta material ainda sem resposta;
- há risco, decisão ou afirmação identificável afetada;
- a nova revisão pode acrescentar evidência, distinção ou contraexemplo relevante;
- a repetição não é apenas renomeação de achado anterior;
- o custo de continuar é proporcional à importância da questão;
- é possível declarar o que não será resolvido nesta etapa.

A linha pode ser pausada, encerrada ou reformulada se novos documentos deixarem de acrescentar utilidade. Isso não representa fracasso. O encerramento de uma etapa não fecha automaticamente questões técnicas ou normativas.

## 15. Resultado consolidado do Caderno 162

- Caderno 161 recuperado e seu blob SHA conferido.
- Caderno 160 recuperado como base adversarial e seu blob SHA conferido.
- 36 novos achados A162-01..A162-36 registrados.
- 36 cenários T162-01..T162-36 descritos documentalmente.
- Sete tipos de dependência do Caderno 161 submetidos à crítica.
- Relações adicionais candidatas identificadas sem aprovação de nova taxonomia.
- Sete eixos de estado examinados quanto a combinações, temporalidade, autorização e efeitos.
- Separação proposta entre estado do objeto, conhecimento, autoridade e efeito, ainda sem escolha de modelagem.
- Modelo de eventos criticado quanto a concorrência, causalidade, duplicidade, ausência de registros e compensação.
- Pacote de decisão criticado quanto a enquadramento, alternativa zero, terceiros, dissenso e falsa exaustividade.
- 14 obrigações corretivas candidatas registradas.
- Nenhum achado A160 ou A162 formalmente fechado.
- Nenhuma arquitetura escolhida ou aprovada.
- Nenhuma pontuação automática criada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional ou auditoria independente.
- P143-01 permanece N2 — candidata documental em revisão.
- Fórmulas 001–122 e Cadernos Técnicos 001–161 permanecem preservados, sem renumeração.

## 16. Próxima etapa proposta

**Caderno Técnico Experimental 163 — Matriz de resolução dos achados A162 e especificação conceitual de consistência temporal, relações compostas e autoridade de eventos.**

A próxima etapa deverá mapear individualmente os 36 achados A162, distinguir o que pode ser corrigido documentalmente do que exige decisão autoral, evidência, competência externa ou implementação futura; propor alternativas para relações compostas e estados temporalmente incompatíveis; e examinar a autoridade de comandos, ocorrências, observações e registros.

Não criar fixtures, código, testes, simulações ou executar experimentos sem autorização expressa do autor.

**Princípio de continuidade:** aperfeiçoar significa aumentar a capacidade de detectar erro e limitar alegações — não multiplicar categorias sem necessidade, não transformar texto em prova e não ultrapassar a autoridade humana.
