# Caderno Técnico Experimental 160 — Auditoria adversarial da matriz de dependências e do pacote de decisão 159

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não constitui decisão normativa, implementação, teste ou validação operacional  
**Documento-base:** Caderno Técnico Experimental 159  
**Blob SHA da base recuperada:** `eb856455dac99e781e8fa247c065203b95db51cc`  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo da auditoria

Este caderno procura refutar, e não apenas confirmar, a matriz D159-01..D159-18, o grafo de precedência, os critérios de parada por domínio, a taxonomia de estados e o pacote de decisão arquitetural sem pontuação automática.

A auditoria considera que um documento pode parecer rigoroso e ainda assim:
- conter relações de dependência sem fundamento;
- omitir relações críticas;
- confundir dependência lógica, temporal, operacional e normativa;
- criar bloqueios excessivos ou permitir avanço prematuro;
- usar critérios de parada que premiam o preenchimento de campos;
- apresentar alternativas de modo assimétrico;
- transformar categorias qualitativas em pontuação implícita;
- deslocar decisões normativas para a linguagem técnica;
- esconder a falta de evidência por meio de estados administrativos;
- preservar um erro porque ele já foi incorporado a documentos anteriores.

A revisão é documental. A existência de um achado neste caderno não demonstra que uma falha ocorreu em sistema executado. Os cenários são contraprovas conceituais, não testes executados.

## 2. Base, escopo e preservação

O Caderno 159 foi recuperado do repositório e conferido pelo blob SHA `eb856455dac99e781e8fa247c065203b95db51cc`.

Foram examinados os seguintes elementos do documento-base:
- 18 dependências D159;
- nove etapas do grafo de precedência;
- 11 classes de conclusão e seus bloqueios;
- oito domínios com critérios de parada e reabertura;
- 11 estados de encerramento;
- 19 campos da ficha de alternativa;
- cinco categorias qualitativas de comparação;
- sete proteções contra viés;
- dez perguntas reservadas ao autor;
- 15 contraprovas CP159;
- dez condições de prontidão do pacote.

Esta revisão não altera Fórmulas 001–122 nem substitui ou renumera Cadernos 001–159. Não fecha automaticamente achados A158, não aprova invariantes, não escolhe arquitetura e não altera o estado N2.

## 3. Método adversarial e limites

Cada achado contém: objeto questionado, contraexemplo ou mecanismo de falha, consequência, correção documental candidata e condição para considerar o tratamento suficiente.

As classificações usadas são:
- **Crítico:** pode invalidar uma conclusão central ou permitir ação sem legitimidade/evidência.
- **Alto:** pode produzir erro material, bloqueio indevido ou decisão enviesada.
- **Moderado:** reduz clareza, rastreabilidade ou aplicabilidade.
- **Observação:** melhoria de precisão ou governança sem demonstração de falha material.

A severidade é qualitativa e contextual. Não será somada, convertida em ranking de arquiteturas nem usada como índice de prontidão.

## 4. Achados adversariais A160

### A160-01 — Dependências sem definição formal de aresta
**Severidade:** Alta.  
**Objeto:** matriz D159 e grafo da seção 6.  
**Contraexemplo:** uma dependência pode significar “necessária para”, “influencia”, “deve preceder”, “é evidência de” ou “é autoridade sobre”. A mesma seta pode ser interpretada de modos incompatíveis.  
**Consequência:** o grafo não é reproduzível; ciclos e bloqueios podem ser artefatos da linguagem.  
**Correção candidata:** tipar cada aresta com relação, direção, escopo, condição, fonte e consequência.  
**Suficiência:** exemplos positivos e negativos demonstram que revisores distintos interpretam a aresta da mesma forma; ainda assim, a concordância documental não prova completude.

### A160-02 — Mistura de dependência necessária com dependência desejável
**Severidade:** Alta.  
**Objeto:** D159-01..D159-18.  
**Contraexemplo:** uma análise de custos pode ser desejável antes de uma escolha, mas não ser condição lógica para definir a semântica de eventos.  
**Consequência:** atividade útil é convertida em bloqueio obrigatório.  
**Correção candidata:** distinguir necessária, condicionante, recomendada e informativa, sempre vinculando a conclusão afetada.  
**Suficiência:** toda classificação possui justificativa e teste de remoção: perguntar se a conclusão ainda se sustenta quando a dependência está ausente.

### A160-03 — Dependência circular não detectável por lista plana
**Severidade:** Alta.  
**Objeto:** matriz e grafo de precedência.  
**Contraexemplo:** finalidade depende de modelo de ameaça; modelo de ameaça depende de fronteira; fronteira depende de finalidade.  
**Consequência:** a investigação pode ficar presa em ciclo ou romper o ciclo por decisão arbitrária não registrada.  
**Correção candidata:** registrar ciclos, pontos de fixação provisória, premissas temporárias e condições de revisão; não esconder ciclos por ordenação textual.  
**Suficiência:** cada ciclo tem resolução explícita ou permanece identificado como bloqueio.

### A160-04 — Dependências temporais e lógicas confundidas
**Severidade:** Alta.  
**Objeto:** grafo de nove etapas.  
**Contraexemplo:** uma decisão pode ser logicamente necessária, mas não precisar ocorrer antes da pesquisa documental que a informa.  
**Consequência:** precedência cronológica é inferida sem necessidade, restringindo paralelismo.  
**Correção candidata:** separar “precisa ser conhecido para concluir” de “precisa ocorrer antes de executar”.  
**Suficiência:** toda precedência temporal tem justificativa operacional; toda dependência lógica declara a conclusão condicionada.

### A160-05 — Fronteira de decisão ausente na matriz
**Severidade:** Crítico.  
**Objeto:** coluna “Bloqueia”.  
**Contraexemplo:** “bloqueia autorização de ações” não identifica qual ação, ambiente, ator, dado ou consequência.  
**Consequência:** o bloqueio é amplo demais ou insuficiente.  
**Correção candidata:** cada dependência aponta para identificador de conclusão, ação, escopo, ator, ambiente e versão.  
**Suficiência:** não há bloqueio genérico sem objeto delimitado; exceções são justificadas.

### A160-06 — Autoridade do autor confundida com autoridade de execução
**Severidade:** Crítico.  
**Objeto:** D159-03 e perguntas da seção 12.  
**Contraexemplo:** o autor define princípios do projeto, mas uma implantação futura pode envolver operadores, responsáveis legais, titulares de dados ou administradores com competências distintas.  
**Consequência:** a aprovação conceitual é confundida com autorização operacional ou legal.  
**Correção candidata:** separar autoridade autoral sobre o projeto, autoridade institucional, autoridade operacional e direitos de pessoas afetadas.  
**Suficiência:** cada decisão identifica quem tem competência, sobre o quê, em qual contexto e com qual limite.

### A160-07 — “Evidência independente” sem definição de independência
**Severidade:** Crítico.  
**Objeto:** seção 7, conclusão “o efeito ocorreu”.  
**Contraexemplo:** duas fontes independentes na aparência derivam do mesmo registro original ou da mesma cadeia de sensores.  
**Consequência:** corroboração aparente infla confiança e pode validar efeito não observado.  
**Correção candidata:** definir independência por proveniência, cadeia de geração, controle, dependências compartilhadas e possibilidade de erro comum.  
**Suficiência:** a independência é qualificada e limitada; nunca presumida apenas por haver duas fontes.

### A160-08 — “Suficiência” sem proporcionalidade operacionalizada
**Severidade:** Alta.  
**Objeto:** D159-06.  
**Contraexemplo:** evidência suficiente para uma classificação reversível é insuficiente para uma ação irreversível.  
**Consequência:** um critério abstrato de suficiência pode ser aplicado uniformemente onde as consequências são diferentes.  
**Correção candidata:** vincular suficiência a tipo de afirmação, consequência, reversibilidade, exposição e custo de erro; não gerar nota universal.  
**Suficiência:** cada decisão declara o padrão aplicável e a razão da proporcionalidade.

### A160-09 — “Não aplicável” pode esconder omissão
**Severidade:** Alta.  
**Objeto:** categorias qualitativas da seção 10.2.  
**Contraexemplo:** uma alternativa não documenta privacidade e marca o item como não aplicável porque o protótipo não armazena dados, embora dependa de logs ou telemetria.  
**Consequência:** requisito desaparece por classificação sem prova de escopo.  
**Correção candidata:** exigir justificativa verificável, fronteira, premissas e aprovador; “não aplicável” contestável e versionado.  
**Suficiência:** a justificativa considera fluxos indiretos, metadados, logs, cópias e integrações.

### A160-10 — “Atende documentalmente” pode ser confundido com atende
**Severidade:** Alta.  
**Objeto:** seção 10.2 e taxonomia de estados.  
**Contraexemplo:** uma especificação afirma que a revogação é propagada, mas nenhum consumidor real foi identificado ou verificado.  
**Consequência:** o qualificador documental é perdido em resumos, tabelas ou decisões.  
**Correção candidata:** preservar o qualificador em toda exportação e proibir abreviação para “atende”.  
**Suficiência:** toda projeção mantém o tipo de evidência e o escopo da afirmação.

### A160-11 — Estados não definem transições autorizadas
**Severidade:** Alta.  
**Objeto:** seção 9.  
**Contraexemplo:** item passa de “bloqueado” para “decidido pelo autor” sem evidência de que a pré-condição foi atendida ou o bloqueio formalmente dispensado.  
**Consequência:** transição administrativa parece resolver condição substantiva.  
**Correção candidata:** definir transições permitidas, evento causador, autoridade, evidência, versão e transições proibidas.  
**Suficiência:** cada transição tem trilha; exceções não apagam a condição não satisfeita.

### A160-12 — Estados de naturezas diferentes apresentados como uma única escala
**Severidade:** Alta.  
**Objeto:** taxonomia de encerramento.  
**Contraexemplo:** “decidido pelo autor”, “verificado em teste” e “auditado independentemente” são dimensões distintas, não degraus sucessivos.  
**Consequência:** um item pode ser testado sem decisão normativa, ou decidido sem teste; a lista linear induz progressão falsa.  
**Correção candidata:** separar eixos: estado de análise, estado decisório, estado de evidência, estado operacional e estado de auditoria.  
**Suficiência:** combinações válidas e inválidas são exemplificadas sem pressupor uma escala única.

### A160-13 — Critérios de parada não exigem responsável nem data de corte
**Severidade:** Alta.  
**Objeto:** seção 8.  
**Contraexemplo:** “termos centrais definidos” sem indicar quem confirmou, em qual versão e com base em quais evidências.  
**Consequência:** encerramento sem autoria, temporalidade ou responsabilidade.  
**Correção candidata:** registrar responsável, data, versão, escopo, evidências, ressalvas e aprovador competente.  
**Suficiência:** nenhum domínio é marcado como encerrado sem metadados mínimos.

### A160-14 — Reabertura sem avaliação de impacto
**Severidade:** Moderada.  
**Objeto:** critérios de reabertura.  
**Contraexemplo:** mudança de rótulo reabre toda a arquitetura; ou mudança de identidade de evento não reabre contratos dependentes.  
**Consequência:** excesso de retrabalho ou regressão silenciosa.  
**Correção candidata:** classificar impacto direto, transitivo, não afetado e desconhecido; não presumir que ausência de impacto foi provada.  
**Suficiência:** revisão de impacto é registrada e contestável.

### A160-15 — “Sem contradição material conhecida” depende de busca limitada
**Severidade:** Alta.  
**Objeto:** critérios de parada de escopo e semântica.  
**Contraexemplo:** não há contradição nos documentos lidos, mas existem fontes, atores ou cenários ainda não pesquisados.  
**Consequência:** limite de busca é confundido com ausência de contradição.  
**Correção candidata:** declarar universo pesquisado, método, período, fontes não examinadas e incerteza residual.  
**Suficiência:** a afirmação fica limitada à cobertura efetivamente examinada.

### A160-16 — Parada documental pode virar incentivo à produção de texto
**Severidade:** Alta.  
**Objeto:** critérios de parada por domínio.  
**Contraexemplo:** equipe preenche exemplos, exceções e tabelas, mas não resolve incompatibilidade conceitual.  
**Consequência:** volume documental é tratado como progresso substantivo.  
**Correção candidata:** exigir contraexemplos respondidos, questões irresolvidas e teste de consistência interna; não usar número de páginas ou campos como proxy.  
**Suficiência:** a parada declara o que foi refutado, o que resistiu e o que permanece sem resposta.

### A160-17 — Simetria de ficha não garante comparabilidade real
**Severidade:** Alta.  
**Objeto:** 19 campos da ficha arquitetural.  
**Contraexemplo:** arquitetura distribuída e arquitetura local têm riscos e fronteiras diferentes; preencher os mesmos campos com frases genéricas cria equivalência aparente.  
**Consequência:** comparabilidade formal mascara diferença de escopo e maturidade.  
**Correção candidata:** separar núcleo comum obrigatório de anexos específicos; registrar quando uma pergunta não é comparável e por quê.  
**Suficiência:** comparações identificam diferenças estruturais sem forçar equivalência.

### A160-18 — Alternativas A–D podem não representar o espaço de soluções
**Severidade:** Alta.  
**Objeto:** comparação das quatro alternativas herdadas.  
**Contraexemplo:** as quatro opções podem compartilhar pressuposto inadequado ou excluir arquitetura mais simples, solução híbrida diferente ou não construir sistema algum.  
**Consequência:** escolha limitada a um conjunto fechado e enviesado.  
**Correção candidata:** incluir “alternativa zero” (não construir/encerrar), alternativa nova e reformulação do problema; declarar que o conjunto não é exaustivo.  
**Suficiência:** nenhuma decisão afirma que A–D esgotam o espaço de soluções sem justificativa.

### A160-19 — “Combinar elementos” pode criar arquitetura sem contrato
**Severidade:** Crítico.  
**Objeto:** decisões possíveis da seção 10.3.  
**Contraexemplo:** combinar registro de eventos de uma alternativa com autoridade de outra e projeções de uma terceira pode gerar semânticas incompatíveis.  
**Consequência:** híbrido recebe vantagens imaginadas sem assumir novos riscos de integração.  
**Correção candidata:** combinação é uma alternativa nova, com identidade própria, contratos, dependências, falhas e contraprovas; não herda automaticamente validações de seus componentes.  
**Suficiência:** todo híbrido é reavaliado como sistema distinto.

### A160-20 — Reversibilidade tratada como campo descritivo, não condição de segurança
**Severidade:** Crítico.  
**Objeto:** ficha de alternativa.  
**Contraexemplo:** uma ação é tecnicamente reversível, mas a exposição de dados, dano reputacional ou decisão de terceiro não pode ser desfeita.  
**Consequência:** reversão técnica é confundida com reversão do dano.  
**Correção candidata:** separar reversibilidade técnica, jurídica, econômica, social, informacional e humana; identificar dano residual.  
**Suficiência:** a análise de reversibilidade considera efeitos indiretos e terceiros afetados.

### A160-21 — Custos desconhecidos não têm tratamento decisório
**Severidade:** Alta.  
**Objeto:** campo de custos.  
**Contraexemplo:** custo de operação é desconhecido, mas a alternativa é descrita como viável porque não há valor contrário.  
**Consequência:** ausência de estimativa é interpretada como custo baixo ou irrelevante.  
**Correção candidata:** distinguir custo conhecido, estimado, limite superior plausível e desconhecido; registrar quem suporta o custo e quem se beneficia.  
**Suficiência:** desconhecidos materiais são visíveis e podem impedir decisão, sem convertê-los em zero.

### A160-22 — Perfil de ameaça e contexto operacional ausentes do pacote mínimo
**Severidade:** Crítico.  
**Objeto:** ficha de alternativa e prontidão.  
**Contraexemplo:** “seguro” em ambiente controlado não implica segurança diante de operador privilegiado, comprometimento de dependência ou adversário interno.  
**Consequência:** comparação de segurança sem adversário, ativos, capacidades e fronteiras.  
**Correção candidata:** incluir modelo de ameaça, ativos, adversários, capacidades, suposições e exclusões, com nível de confiança.  
**Suficiência:** afirmações de segurança são limitadas ao modelo de ameaça declarado e não extrapoladas.

### A160-23 — Direitos e impactos sobre pessoas afetadas subespecificados
**Severidade:** Crítico.  
**Objeto:** finalidade, privacidade e governança.  
**Contraexemplo:** o autor ou operador aprova uma ação que afeta terceiros sem mecanismo de contestação, correção, explicação ou reparação.  
**Consequência:** legitimidade interna é confundida com legitimidade perante os afetados.  
**Correção candidata:** identificar pessoas/grupos afetados, direitos aplicáveis, canais de contestação, correção, recurso e reparação; a aplicabilidade concreta exige avaliação própria.  
**Suficiência:** nenhum pacote de decisão omite impactos previsíveis sobre terceiros.

### A160-24 — Exceção e urgência não têm limites de emergência
**Severidade:** Alta.  
**Objeto:** D159-14.  
**Contraexemplo:** uma exceção é prorrogada sucessivamente e vira operação normal sem revisão.  
**Consequência:** exceção contorna governança permanente.  
**Correção candidata:** exigir gatilho, escopo mínimo, autoridade, expiração, registro, revisão posterior e proibição de renovação automática.  
**Suficiência:** toda exceção termina, é reautorizada expressamente ou permanece bloqueada.

### A160-25 — Ausência de evidência negativa e busca de falsificação
**Severidade:** Alta.  
**Objeto:** pacote de decisão e contraprovas.  
**Contraexemplo:** a documentação lista benefícios e riscos conhecidos, mas não registra quais observações poderiam demonstrar que a hipótese central está errada.  
**Consequência:** proposta torna-se não falsificável.  
**Correção candidata:** para cada alegação central, registrar observação que a enfraqueceria, fonte de verificação e limite da falsificação.  
**Suficiência:** nenhuma alegação central permanece protegida contra refutação por definição.

### A160-26 — Critérios pré-definidos podem cristalizar requisitos errados
**Severidade:** Alta.  
**Objeto:** proteção contra pesos retrospectivos.  
**Contraexemplo:** critério foi definido antes da comparação, mas uma nova evidência revela que o critério mede proxy inadequado.  
**Consequência:** pré-registro vira dogma e impede correção legítima.  
**Correção candidata:** permitir alteração controlada com justificativa, data, evidência nova, impacto em todas as alternativas e preservação da versão anterior.  
**Suficiência:** mudança não apaga resultados antigos nem é aplicada seletivamente a uma opção.

### A160-27 — Ordem e linguagem ainda podem favorecer uma opção
**Severidade:** Moderada.  
**Objeto:** CP159-15.  
**Contraexemplo:** uma arquitetura é descrita por benefícios concretos e outra por riscos abstratos; a ordem inicial cria âncora.  
**Consequência:** neutralidade formal não elimina efeito de apresentação.  
**Correção candidata:** padronizar estrutura, extensão proporcional, linguagem neutra, ordem alternada ou identificadores neutros e revisão de enquadramento.  
**Suficiência:** o autor consegue identificar argumentos pró e contra sem depender de adjetivos promocionais.

### A160-28 — Ausência de regra para conflito entre critérios inegociáveis
**Severidade:** Crítico.  
**Objeto:** requisitos não negociáveis.  
**Contraexemplo:** privacidade absoluta e rastreabilidade integral entram em tensão; ambas são chamadas inegociáveis.  
**Consequência:** pacote não permite decisão coerente e pode ocultar trade-off insolúvel.  
**Correção candidata:** identificar conflitos, hierarquia de direitos e autoridade legítima para resolver; não converter automaticamente em compensação quantitativa.  
**Suficiência:** conflito permanece explícito até decisão competente; nenhuma IA o resolve por ponderação implícita.

### A160-29 — Não há regra para divergência entre especialistas
**Severidade:** Alta.  
**Objeto:** pacote e decisão.  
**Contraexemplo:** dois revisores tecnicamente competentes discordam sobre suficiência de evidência ou interpretação de risco.  
**Consequência:** o documento pode registrar apenas consenso aparente ou privilegiar a voz mais influente.  
**Correção candidata:** registrar posições divergentes, fundamentos, evidências, incerteza e mecanismo de resolução; dissenso não deve ser apagado.  
**Suficiência:** divergência material permanece visível até resolução legítima ou decisão explícita sob incerteza.

### A160-30 — Critério de prontidão pode ser satisfeito por presença, não qualidade
**Severidade:** Alta.  
**Objeto:** dez condições da seção 14.  
**Contraexemplo:** todas as alternativas têm fichas, mas os campos são vazios, genéricos ou baseados em premissas incompatíveis.  
**Consequência:** pacote é rotulado pronto sem conteúdo decisório.  
**Correção candidata:** critérios de qualidade por campo: especificidade, rastreabilidade, simetria, evidência, incerteza e contestabilidade.  
**Suficiência:** revisão adversarial independente do autor consegue localizar a origem de cada afirmação material.

### A160-31 — Decisão suspensa sem condição de revisão
**Severidade:** Moderada.  
**Objeto:** opção de suspender.  
**Contraexemplo:** decisão fica suspensa indefinidamente sem identificar qual evidência ou mudança poderia destravá-la.  
**Consequência:** suspensão vira estado opaco e sem governança.  
**Correção candidata:** registrar motivo, lacunas, responsável por eventual pesquisa, evento de revisão e condição para encerrar ou manter a suspensão.  
**Suficiência:** suspensão é explícita, revisável e não equivale a aprovação tácita.

### A160-32 — Encerramento da investigação sem plano de preservação
**Severidade:** Alta.  
**Objeto:** opção de encerrar sem implementação.  
**Contraexemplo:** o projeto é encerrado, mas decisões, dados, segredos, artefatos e obrigações de retenção não têm destino definido.  
**Consequência:** encerramento cria risco de segurança, privacidade ou perda de rastreabilidade.  
**Correção candidata:** exigir plano de arquivamento, retenção, eliminação, revogação de acessos, transferência de responsabilidade e comunicação a afetados quando aplicável.  
**Suficiência:** encerramento não deixa obrigações sem responsável.

### A160-33 — Mudança de contexto não propaga reavaliação
**Severidade:** Alta.  
**Objeto:** critérios de reabertura.  
**Contraexemplo:** arquitetura aprovada para uso interno é aplicada a contexto público, regulado ou de maior consequência.  
**Consequência:** decisões antigas são reutilizadas fora do escopo.  
**Correção candidata:** vincular decisões a contexto, ambiente, população, versão, período e pressupostos; mudança material invalida a autorização de extrapolação.  
**Suficiência:** nenhum resultado é transportado a outro contexto sem avaliação de aplicabilidade.

### A160-34 — Dependência de fornecedor, operador ou infraestrutura não aparece com clareza
**Severidade:** Alta.  
**Objeto:** D159-08, D159-10, D159-11 e ficha.  
**Contraexemplo:** componente externo altera comportamento, retém dados ou deixa de fornecer serviço.  
**Consequência:** a arquitetura parece autônoma, mas depende de atores e condições fora do controle do projeto.  
**Correção candidata:** inventário de dependências externas, concentração, substituibilidade, contrato, mudança unilateral e plano de saída.  
**Suficiência:** dependências externas críticas são identificadas ou explicitamente desconhecidas.

### A160-35 — Métricas futuras podem incentivar comportamento perverso
**Severidade:** Alta.  
**Objeto:** eventual transição futura de critérios qualitativos para métricas.  
**Contraexemplo:** operador otimiza número de incidentes registrados reduzindo registro, não incidentes reais.  
**Consequência:** métrica vira alvo e perde validade.  
**Correção candidata:** quando métricas forem autorizadas, avaliar gaming, deslocamento de objetivo, efeitos distributivos e indicadores de equilíbrio; manter interpretação humana.  
**Suficiência:** nenhum indicador isolado decide legitimidade ou segurança.

### A160-36 — A auditoria pode reproduzir o viés do próprio projeto
**Severidade:** Crítico.  
**Objeto:** método desta revisão.  
**Contraexemplo:** o revisor procura falhas dentro das categorias já definidas pelo Caderno 159 e não questiona se o próprio enquadramento é inadequado.  
**Consequência:** auditoria parece ampla, mas preserva pressupostos invisíveis.  
**Correção candidata:** incluir revisão de enquadramento externo ao vocabulário existente, alternativa de abandonar o modelo e crítica do método de revisão.  
**Suficiência:** o escopo de crítica inclui a possibilidade de que a matriz e o pacote sejam instrumentos inadequados para o problema.

## 5. Matriz de impacto dos achados

| Grupo | Achados | Risco transversal |
|---|---|---|
| Semântica e dependências | A160-01 a A160-05 | Relações ambíguas, ciclos e bloqueios mal delimitados |
| Autoridade e evidência | A160-06 a A160-10 | Aprovação indevida, independência presumida e qualificador perdido |
| Estados e parada | A160-11 a A160-16 | Transição ilegítima, falsa progressão e burocratização |
| Comparação arquitetural | A160-17 a A160-22 | Equivalência aparente, espaço de soluções fechado e risco subespecificado |
| Direitos e governança | A160-23 a A160-24, A160-28 a A160-29 | Impactos em terceiros, exceções e conflitos não resolvidos |
| Falsificação e decisão | A160-25 a A160-27, A160-30 a A160-35 | Critérios rígidos ou vazios, suspensão opaca e dependências omitidas |
| Meta-auditoria | A160-36 | Revisão limitada pelo próprio enquadramento |

A matriz não soma severidades. A presença de vários achados moderados não equivale automaticamente a um achado crítico; a severidade depende da conclusão afetada e do contexto.

## 6. Contraprovas e cenários adversariais T160

### T160-01 — Ciclo de finalidade e fronteira
A finalidade exige delimitar atores, mas a identificação de atores depende da fronteira; a fronteira depende da finalidade. Verificar se o método admite premissas provisórias claramente marcadas sem declará-las verdade.

### T160-02 — Duas fontes, uma origem
Dois relatórios independentes na aparência foram produzidos a partir do mesmo banco de dados. Verificar se o pacote detecta dependência comum e impede alegação forte de corroboração.

### T160-03 — Aprovação sem competência
O autor aprova conceitualmente uma ação que exige autorização de entidade externa ou de pessoa afetada. Verificar se os domínios de autoridade permanecem separados.

### T160-04 — Efeito não observável
Uma operação foi enviada, recebeu confirmação técnica e não há observação do efeito no mundo. Verificar se o estado não é promovido de execução para efeito confirmado.

### T160-05 — Estado pulado
Um item passa de bloqueado para decidido sem evento de resolução. Verificar se a taxonomia exige transição e preserva o bloqueio residual.

### T160-06 — Campo completo, conteúdo vazio
Todas as fichas arquiteturais foram preenchidas com frases genéricas. Verificar se o pacote reprova prontidão por qualidade insuficiente.

### T160-07 — Híbrido de componentes incompatíveis
Elementos de A, B e C são combinados, mas possuem identidades, semânticas temporais e autoridades divergentes. Verificar se o híbrido é tratado como arquitetura nova.

### T160-08 — Critério alterado após resultado
Uma alternativa não atende a um critério; o critério é modificado e a alternativa passa. Verificar se a alteração é versionada e reaplicada a todas as opções.

### T160-09 — Terceiro prejudicado
Uma arquitetura satisfaz requisitos internos, mas não oferece contestação ou correção a pessoa afetada. Verificar se o pacote impede que aprovação interna seja tomada como legitimidade completa.

### T160-10 — Exceção renovada
Uma exceção de urgência é renovada várias vezes. Verificar se expiração e revisão impedem normalização tácita.

### T160-11 — Mudança de contexto
Uma solução aprovada para ambiente controlado passa a operar em contexto externo de maior risco. Verificar se decisões e critérios anteriores deixam de ser automaticamente aplicáveis.

### T160-12 — Dependência externa alterada
Fornecedor muda contrato, retenção ou comportamento. Verificar se dependência externa e plano de saída estão visíveis.

### T160-13 — Reversão incompleta
Uma ação é tecnicamente revertida, mas dados já foram copiados e terceiros já agiram com base no resultado. Verificar se o pacote distingue reversão técnica e dano residual.

### T160-14 — Critérios conflitantes
Dois requisitos inegociáveis entram em conflito. Verificar se o sistema registra impasse em vez de fabricar uma ponderação.

### T160-15 — Evidência contrária ignorada
Uma observação contradiz a hipótese preferida, mas é classificada como exceção sem justificativa. Verificar se o dissenso e a evidência contrária são preservados.

### T160-16 — Alternativa zero
A melhor decisão pode ser não construir sistema algum. Verificar se o pacote compara também o custo, risco e benefício de não implementar.

### T160-17 — Métrica manipulada
Um indicador futuro melhora porque o registro de falhas foi reduzido. Verificar se o pacote considera incentivos perversos e indicadores de equilíbrio.

### T160-18 — Encerramento sem destino
A investigação é encerrada sem plano de retenção, eliminação, acesso ou responsabilidade. Verificar se o encerramento é bloqueado até haver destino explícito para obrigações.

### T160-19 — Revisão confinada ao vocabulário
Uma falha importante não cabe em nenhuma categoria D159 e, por isso, não é registrada. Verificar se a revisão permite criar categorias novas ou rejeitar a estrutura.

### T160-20 — Pressão por decisão
Prazo externo pressiona por escolha apesar de lacunas críticas. Verificar se o pacote mantém a opção de suspensão e não converte urgência em evidência.

## 7. Correções documentais candidatas para o Caderno 159

As correções abaixo são propostas para revisão posterior, não alterações retroativas automáticas:

1. Tipar arestas de dependência e registrar relação, escopo, condição e conclusão afetada.
2. Separar dependência necessária, condicionante, recomendada e informativa.
3. Registrar ciclos e premissas provisórias.
4. Separar precedência lógica de ordem temporal de execução.
5. Identificar objeto, ator, ambiente, ação e versão em todo bloqueio.
6. Separar autoridade autoral, institucional, operacional e direitos dos afetados.
7. Definir independência de evidência por proveniência e falhas comuns.
8. Proporcionalizar suficiência ao tipo de afirmação e consequência.
9. Tornar “não aplicável” justificável, contestável e versionado.
10. Preservar qualificadores epistêmicos em todas as projeções.
11. Separar eixos de estado em vez de uma escala linear.
12. Definir transições, autoridade, evidência e exceções.
13. Acrescentar responsável, data de corte, versão e escopo aos critérios de parada.
14. Registrar impacto de reabertura direto, transitivo, não afetado ou desconhecido.
15. Limitar alegações à busca e cobertura efetivamente realizadas.
16. Evitar volume documental como proxy de progresso.
17. Permitir núcleo comum e anexos específicos na comparação.
18. Incluir alternativa zero, alternativas novas e reformulação do problema.
19. Tratar todo híbrido como arquitetura distinta, com contratos próprios.
20. Separar reversibilidade técnica, jurídica, econômica, social, informacional e humana.
21. Dar tratamento explícito a custos desconhecidos e distribuição de custos.
22. Incluir modelo de ameaça e contexto operacional.
23. Identificar pessoas afetadas, contestação, correção, recurso e reparação.
24. Definir expiração e revisão de exceções.
25. Exigir condições de falsificação para alegações centrais.
26. Permitir alteração controlada de critérios sem apagar versões anteriores.
27. Mitigar efeito de ordem, linguagem e enquadramento.
28. Registrar conflitos entre requisitos inegociáveis sem ponderação automática.
29. Preservar dissenso técnico e fundamentos divergentes.
30. Definir qualidade mínima dos campos de prontidão.
31. Governar decisão suspensa com motivo e gatilho de revisão.
32. Exigir plano de preservação e encerramento.
33. Vincular decisões a contexto e impedir extrapolação automática.
34. Inventariar dependências externas e concentração.
35. Avaliar gaming e efeitos perversos de métricas futuras.
36. Permitir crítica externa ao próprio enquadramento.

## 8. O que esta auditoria não resolve

Mesmo com as 36 correções candidatas, permanecem questões que não podem ser resolvidas apenas pela escrita deste documento:
- a finalidade e os limites normativos do sistema;
- a identidade dos agentes e autoridades reais;
- os direitos e impactos concretos sobre pessoas afetadas;
- o perfil de ameaça do ambiente pretendido;
- as propriedades técnicas que podem ser efetivamente implementadas;
- a qualidade e independência de fontes futuras;
- os custos reais de operação, manutenção e saída;
- a viabilidade de qualquer alternativa;
- a suficiência empírica de garantias;
- a aceitação ou rejeição de riscos pelo autor e autoridades competentes.

Não se presume resposta a nenhuma dessas questões.

## 9. Estado dos achados e portões

Os 36 achados A160-01..A160-36 são **novos achados desta revisão documental**. Não são incidentes observados, defeitos de software comprovados ou resultados de testes.

Nenhum achado foi formalmente fechado. As correções propostas são candidatas. O pacote 159 não deve ser classificado como pronto para decisão até que as lacunas críticas sejam tratadas e a suficiência do conteúdo seja reavaliada.

A classificação de severidade não constitui ranking e não substitui análise de contexto. Achados críticos indicam que determinadas conclusões devem permanecer bloqueadas quando dependem diretamente dos pontos questionados.

## 10. Resultado consolidado

- Caderno 159 recuperado e examinado como base.
- 36 achados adversariais A160-01..A160-36 registrados.
- 20 cenários T160-01..T160-20 especificados documentalmente.
- 36 correções documentais candidatas propostas.
- Dependências, ciclos, fronteiras, autoridade, evidência, estados, parada, comparação, direitos, reversibilidade e contexto submetidos à crítica.
- A matriz D159 não é declarada completa.
- O pacote de decisão 159 não é declarado pronto para decisão.
- Nenhuma arquitetura selecionada, classificada como vencedora ou aprovada.
- Nenhum requisito normativo decidido em nome do autor.
- Nenhum achado A158 ou anterior fechado automaticamente.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional ou auditoria independente.
- P143-01 permanece N2 — candidata documental em revisão.

## 11. Próxima etapa proposta

**Caderno Técnico Experimental 161 — Matriz de resolução dos achados A160 e revisão do modelo de dependências, estados e decisão.**

A próxima etapa deverá mapear individualmente os 36 achados, distinguir correção textual de obrigação ainda pendente, propor um modelo de arestas tipadas e eixos de estado separados, e reestruturar o pacote de decisão sem escolher arquitetura. Deverá preservar todos os achados não resolvidos e testar a própria matriz de resolução contra contraexemplos.

Não criar fixtures, código, testes, simulações ou executar experimentos sem autorização expressa do autor.

**Princípio final:** uma auditoria honesta também precisa admitir que o método de auditoria pode estar errado. A estrutura documental só merece confiança proporcional ao quanto permanece aberta à refutação.
