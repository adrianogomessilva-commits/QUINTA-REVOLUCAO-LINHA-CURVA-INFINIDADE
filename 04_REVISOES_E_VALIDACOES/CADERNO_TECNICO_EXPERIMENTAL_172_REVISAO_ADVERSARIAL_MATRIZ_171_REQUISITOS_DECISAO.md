# Caderno Técnico Experimental 172 — Revisão adversarial da matriz 171 e dos requisitos de decisão arquitetural

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Autor, criador e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Documento revisado:** Caderno Técnico Experimental 171  
**Blob SHA de entrada conferido:** `9455093aa7f47445e7a01115eacbb4492dfd76f7`  
**Natureza:** revisão adversarial documental  
**Estado:** N2 — proposta documental em revisão; nenhuma arquitetura aprovada

---

## 1. Objetivo, método e limites

Esta revisão submete a matriz de 36 achados A170, os 16 requisitos discriminantes RD-01..RD-16 e os dez portões G171-01..G171-10 a uma crítica adversarial. O objetivo não é confirmar a matriz por repetição, mas tentar demonstrar onde ela pode induzir uma decisão incorreta, ser manipulada, tornar-se inexequível ou omitir uma alternativa legítima.

Foram examinadas: redundância; ambiguidade; verificabilidade; incompatibilidades; dependências circulares; viés em favor de integração ou de determinada arquitetura; pesos ocultos; manipulação de universos e denominadores; custo e capacidade; privacidade e reprodutibilidade; urgência e revisão humana; terceiros e contestação; temporalidade; não adoção; encerramento e reabertura; e a possibilidade de revisar criticamente o próprio método de revisão.

**Limite epistemológico:** esta é análise documental por inspeção lógica e construção de cenários textuais. Os cenários abaixo são contraprovas conceituais, não fixtures, dados sintéticos executáveis, testes, simulações ou resultados empíricos. Não foi feita validação operacional, avaliação jurídica, análise de segurança independente ou auditoria externa.

## 2. Diagnóstico executivo

A matriz 171 tem méritos importantes: inclui a alternativa de não integrar, rejeita pontuação automática, preserva incerteza e reserva decisões normativas ao autor. Entretanto, ainda não oferece um procedimento suficientemente determinado para comparar alternativas incomensuráveis, tratar requisitos conflitantes, distinguir falha impeditiva de preferência, medir capacidade real, ou decidir quando a evidência é insuficiente.

O problema central identificado nesta revisão é a distância entre **perguntas discriminantes** e **regras de decisão**. Um requisito pode ser intelectualmente relevante sem ser verificável; pode ser verificável sem ser legítimo como veto; e pode ser satisfeito documentalmente sem que o sistema real o satisfaça.

Outro risco é a assimetria: a matriz exige que a integração demonstre benefício, mas não define com igual rigor como demonstrar que a não integração é segura ou suficiente. O viés oposto também é possível: requisitos amplos de interoperabilidade, rastreabilidade e contexto podem fazer a integração parecer necessária antes de existir um problema demonstrado.

**Conclusão preliminar:** a matriz 171 é útil como inventário de questões, mas ainda não constitui um método decisório fechado. Nenhum RD ou G171 é considerado validado ou aprovado por este caderno.

## 3. Escala qualitativa de criticidade

- **Crítica:** pode invalidar a decisão, causar dano grave, violar direitos ou criar falsa garantia se não for tratada.
- **Alta:** pode inverter a comparação, ocultar risco material ou produzir bloqueio/adoção inadequados.
- **Moderada:** reduz clareza, comparabilidade ou eficiência e pode acumular efeitos com outros problemas.
- **Exploratória:** hipótese relevante que exige delimitação ou evidência antes de se tornar obrigação.

A criticidade é uma classificação argumentativa desta revisão, não um score quantitativo, probabilidade, severidade operacional medida ou prioridade aprovada pelo autor.

## 4. Achados adversariais A172

Cada achado indica o alvo na matriz 171, a condição problemática, o impacto possível, uma correção candidata e as dependências. “Correção candidata” não significa resolução.

| ID | Criticidade | Alvo | Condição adversarial e impacto | Correção candidata | Dependências |
|---|---|---|---|---|---|
| A172-01 | Alta | RD-01, RD-15 | “Propósito real” e “alternativa menor” não têm procedimento comum de delimitação; avaliadores podem definir propósitos diferentes e comparar respostas distintas. | Exigir enunciado de finalidade, beneficiário, dano evitado, fronteira e contrafactual, com divergências preservadas. | R-ONTO, R-EVID, R-AUTH |
| A172-02 | Alta | RD-01, RD-12, RD-16 | Benefício demonstrável pode ser interpretado como benefício já mensurado, inviabilizando qualquer proposta inicial; ou como plausibilidade narrativa, permitindo adoção prematura. | Separar hipótese de benefício, evidência preliminar, evidência de protótipo e evidência operacional; definir o limiar por etapa. | R-EVID, R-IMPL, R-TEST |
| A172-03 | Moderada | RD-02, RD-04 | Unidade, cardinalidade, universo e escopo se sobrepõem sem regra de precedência; o mesmo problema pode ser classificado de modos diferentes. | Criar glossário com exemplos-limite e relação entre unidade, objeto, população, universo e fronteira. | R-ONTO, decisão autoral |
| A172-04 | Alta | RD-03, RD-07 | “Fato”, “declaração”, “inferência” e “evidência independente” podem ser confundidos; a independência absoluta é impossível de demonstrar em muitos domínios. | Usar classes epistêmicas explícitas e graus/limites de dependência conhecidos, sem declarar independência total. | R-EVID, R-ONTO |
| A172-05 | Alta | RD-04, RD-14 | Universo aberto e inclusão de terceiros podem conflitar com minimização de dados e limites legítimos de coleta. | Separar identificação de categoria afetada, necessidade de dados pessoais e possibilidade de participação sem coleta excessiva. | R-PRIV, R-AUTH, R-EVID |
| A172-06 | Alta | RD-05, A170-10 | “Validade contextual” pode crescer em dimensões indefinidas, tornando qualquer registro impossível de interpretar ou encerrar. | Definir conjunto mínimo temporal por domínio e extensões justificadas; proibir campos temporais sem semântica e uso demonstrado. | R-ONTO, R-IMPL |
| A172-07 | Crítica | RD-06, G171-10 | A referência à autoridade do autor e a autoridades do domínio não resolve conflito entre autoridade criadora, operador, pessoa afetada e autoridade legal. | Distinguir autoria do projeto, governança do sistema, competência operacional, direitos de terceiros e autoridade legal; não presumir hierarquia universal. | R-AUTH, análise externa quando aplicável |
| A172-08 | Alta | RD-07, G171-03 | Uma cadeia extensa de proveniência pode aparentar robustez sem validar a qualidade ou veracidade das fontes originais. | Separar integridade da cadeia, autenticidade da fonte, confiabilidade do conteúdo e corroboração independente. | R-EVID, R-TEST |
| A172-09 | Crítica | RD-08, A170-23..25 | Confirmação técnica de recebimento ou aplicação pode não demonstrar efeito real, compreensão ou consequência pretendida. | Separar confirmação do sistema receptor, observação do efeito e avaliação de consequência; registrar limites de observabilidade. | R-EXT, R-EVID, R-TEST |
| A172-10 | Crítica | RD-09, G171-04 | Privacidade e reprodutibilidade aparecem como requisitos paralelos, sem regra para resolver conflito entre retenção, expurgo, contestação e reprodução. | Definir níveis de reprodução, prova residual, minimização, acesso controlado e impossibilidade declarada quando a retenção for vedada. | R-PRIV, R-AUTH, R-EVID |
| A172-11 | Alta | RD-10, G171-06 | “Modelo de ameaça” pode virar checklist genérico sem adversário, ativo, capacidade, incentivo, fronteira ou cenário delimitados. | Exigir modelo de ameaça proporcional ao domínio, declarar ameaças fora do escopo e justificar exclusões. | R-AUTH, R-EVID, R-IMPL, R-TEST |
| A172-12 | Alta | RD-11, RD-16 | Interoperabilidade pode ser tratada como benefício intrínseco mesmo quando não há consumidor, integração ou necessidade demonstrada. | Exigir caso de uso e consumidor identificados; admitir explicitamente não interoperar. | R-EVID, R-EXT |
| A172-13 | Alta | RD-12, G171-08 | Custos são enumerados, mas não há horizonte temporal, custo de oportunidade, distribuição de custos nem responsável pelo ônus. | Registrar custos por ator, ciclo de vida, transição, manutenção e externalidades, inclusive quem paga e quem recebe benefício. | R-EVID, R-AUTH |
| A172-14 | Alta | RD-13 | “Reversibilidade” pode ser confundida com capacidade de restaurar estado técnico, embora danos humanos, reputacionais ou materiais não sejam reversíveis. | Separar reversão técnica, reparação, compensação e dano residual; não usar reversibilidade como substituto de prevenção. | R-ONTO, R-AUTH, R-EVID |
| A172-15 | Crítica | RD-14, A170-20, A170-36 | Contestabilidade formal pode existir sem acesso inteligível, segurança contra retaliação, prazo viável ou poder de alterar o resultado. | Definir acessibilidade, legitimidade, suporte, proteção, recurso e remédio possível; permitir contestação assistida. | R-AUTH, R-PRIV, direitos de terceiros |
| A172-16 | Alta | RD-15, alternativa N | “Simplicidade suficiente” pode favorecer a opção mais barata mesmo quando riscos residuais são transferidos a terceiros ou ficam invisíveis. | Comparar simplicidade pelo custo e risco total, incluindo dano externalizado e grupos não representados. | R-EVID, R-AUTH |
| A172-17 | Crítica | RD-16, G171-09 | “Evidência de prontidão” mistura prontidão documental, protótipo, teste, operação e auditoria; um nível pode ser usado para alegar outro. | Definir níveis separados, artefatos exigidos e proibições explícitas de extrapolação entre níveis. | R-DOC, R-IMPL, R-TEST |
| A172-18 | Alta | RD-01..RD-16 | Requisitos sem prioridade explícita podem carregar pesos ocultos pela ordem, extensão do texto, quantidade de exemplos ou preferência do avaliador. | Declarar que a ordem não é peso; registrar conflitos e justificar qualquer prioridade por finalidade, direitos e risco, sem soma automática. | R-AUTH, R-EVID |
| A172-19 | Alta | G171-01..10 | Dez portões em sequência podem produzir dependência circular: evidência exige protótipo, protótipo exige autorização e autorização exige evidência. | Permitir etapas condicionais, escopo limitado e evidência progressiva; identificar o mínimo necessário para cada etapa. | R-AUTH, R-IMPL, R-TEST |
| A172-20 | Alta | G171-09, RD-16 | Critérios de teste definidos antes da prontidão podem ser insuficientes quando riscos emergentes aparecem durante implementação. | Exigir critérios prévios e mecanismo de revisão versionada; mudança material reabre avaliação sem apagar critério anterior. | R-TEST, R-EVID |
| A172-21 | Alta | Seção 5, alternativas A–N | Alternativas não são necessariamente mutuamente exclusivas; comparar A, B, C, D e E como opções singulares pode criar falso dilema. | Comparar componentes e configurações concretas, sem presumir que combinações sejam automaticamente uma nova arquitetura superior. | R-ONTO, R-IMPL |
| A172-22 | Alta | Seção 5, alternativa E | Revisão humana pode ser apresentada como salvaguarda sem capacidade, competência, independência, tempo ou autoridade efetiva. | Exigir demonstração de capacidade, carga, formação, conflito de interesse, direito de discordar e responsabilidade definida. | R-AUTH, R-EVID, R-TEST |
| A172-23 | Alta | Seção 5, alternativa D | Eventos e projeções podem favorecer rastreabilidade, mas ampliar retenção, exposição e divergência de projeções. | Exigir justificativa de necessidade histórica, minimização, expiração, reconciliação e tratamento de projeções obsoletas. | R-PRIV, R-IMPL, R-TEST |
| A172-24 | Alta | Seção 5, alternativa B | Contexto integrado pode converter vocabulário de referência em esquema universal rígido, impondo categorias inadequadas a domínios locais. | Distinguir semântica nuclear realmente comum de vocabulário de tradução e extensões locais; permitir recusa de campo sem perda de sentido. | R-ONTO, R-IMPL |
| A172-25 | Alta | Seção 5, alternativa C | Extensões tipadas podem explodir em combinações incompatíveis e transferir complexidade aos consumidores. | Limitar perfis suportados, definir negociação e fallback seguro por finalidade, sem obrigar consumidores a implementar tudo. | R-IMPL, R-TEST, R-EXT |
| A172-26 | Alta | Alternativa N, RD-15 | Não integrar pode virar inércia, fragmentação ou justificativa permanente para não corrigir falhas de coordenação comprovadas. | Exigir condições de reavaliação, gatilhos observáveis e prazo de revisão proporcional, sem impor integração automática. | R-EVID, R-AUTH |
| A172-27 | Alta | Seção 6, regras 1–8 | Rejeitar score automático não elimina decisões multicritério; sem registro de trade-offs, a decisão pode esconder pesos subjetivos. | Registrar critérios impeditivos, preferências, compensações recusadas e razões; tornar explícito quem julgou. | R-AUTH, R-EVID |
| A172-28 | Crítica | Seção 6, regra 3 | A expressão “falha crítica” não tem método para determinar criticidade; pode permitir veto arbitrário ou minimizar riscos inconvenientes. | Definir processo de classificação contextual, evidência mínima, contestação e revisão independente quando proporcional. | R-AUTH, R-EVID, R-TEST |
| A172-29 | Alta | Seção 6, regra 4 | Evitar médias não basta para evitar ocultação; agregações por subgrupo podem também escolher categorias convenientes. | Preservar dados desagregados necessários, justificar agrupamentos e mostrar categorias ausentes e intervalos de incerteza. | R-EVID, R-PRIV |
| A172-30 | Alta | G171-08, RD-12, RD-15 | “Comparar alternativa local” pode ser feita com requisitos mais brandos do que os aplicados à integração, favorecendo artificialmente a opção simples. | Aplicar mesma finalidade, cenário, horizonte, direitos e critério de evidência a todas as alternativas. | R-EVID, R-AUTH |
| A172-31 | Alta | G171-04, RD-09, RD-14 | O portão de direitos pode ser declarado satisfeito por análise interna sem consulta ou autoridade competente quando estas forem necessárias. | Diferenciar triagem interna, consulta aos afetados, parecer especializado e decisão legal competente. | R-AUTH, R-PRIV, autoridade externa |
| A172-32 | Alta | Seções 8–9 | Dependências transversais são listadas, mas não há regra para ciclos, dependências negativas ou conflito entre obrigações. | Criar mapa de dependências tipadas e permitir estado “incompatibilidade não resolvida”, sem forçar fechamento. | R-ONTO, R-DOC, R-EVID |
| A172-33 | Moderada | Seção 9 | Critérios de fechamento documental podem premiar redação completa mesmo quando os contraexemplos são frágeis ou escolhidos pelo próprio proponente. | Exigir contraprovas adversariais independentes da formulação original e registrar quem selecionou os casos. | R-EVID, revisão externa proporcional |
| A172-34 | Alta | Seção 10 | Perguntas abertas ao autor podem ser interpretadas como obrigação de decidir tudo antes de qualquer pesquisa limitada, bloqueando aprendizado reversível. | Separar decisões autorais indispensáveis de perguntas exploratórias; permitir investigação não normativa com limites claros. | R-AUTH, R-IMPL |
| A172-35 | Alta | Seções 11–12 | Checks documentais são autorreferentes: o próprio documento declara que verificou sua completude sem protocolo independente de inspeção. | Identificar checks mecânicos, revisão lógica interna e revisão independente como classes diferentes; não chamar nenhum deles de validação ampla. | R-DOC, R-EVID |
| A172-36 | Crítica | Método inteiro | O enquadramento pode omitir alternativas não imaginadas, atores sem representação ou danos que não cabem nas categorias existentes. | Criar mecanismo de revisão do enquadramento, canal para categorias novas e registro de desconhecidos não enumerados. | R-AUTH, R-EVID, R-PRIV |
| A172-37 | Alta | Método inteiro | A própria revisão pode sofrer viés de confirmação: os cenários foram gerados a partir dos requisitos existentes e podem não revelar falhas fora do vocabulário. | Incluir revisão por pergunta aberta, fontes externas pertinentes e possibilidade de invalidar a taxonomia inteira. | R-EVID, revisão independente |
| A172-38 | Alta | RD-05, RD-11, RD-16 | Critérios podem envelhecer com mudança tecnológica, jurídica, social ou operacional; conformidade passada pode ser indevidamente tratada como atual. | Definir validade temporal da avaliação, eventos de reexame e gatilhos contextuais; preservar versão anterior. | R-EVID, R-AUTH, R-TEST |
| A172-39 | Alta | G171-01..10 | Portões podem converter-se em burocracia de passagem, com documentos produzidos para satisfazer forma sem alterar risco real. | Vincular cada evidência à decisão que ela pode mudar; retirar exigências sem consequência decisória demonstrável. | R-DOC, R-EVID, R-AUTH |
| A172-40 | Crítica | Decisão final | Não há regra suficientemente explícita para concluir “nenhuma alternativa avança” quando todas falham, são incomparáveis ou carecem de evidência. | Reconhecer formalmente estados: avançar limitado, manter pesquisa, reduzir escopo, suspender, rejeitar, ou indeterminado; justificar sem score. | R-AUTH, R-EVID, R-TEST |

**Contagem:** 40 achados A172 registrados. Nenhum é declarado resolvido ou fechado. A criticidade é qualitativa e não determina automaticamente a ordem de trabalho.

## 5. Contraprovas e cenários combinatórios T172

Os cenários abaixo procuram pressionar a matriz, não provar empiricamente que uma arquitetura falha.

| Cenário | Combinação e pergunta adversarial | Resposta que a matriz deveria permitir |
|---|---|---|
| T172-01 | Benefício de integração plausível, mas sem medida confiável. | Pesquisa limitada ou indeterminação; não adoção automática nem alegação de benefício comprovado. |
| T172-02 | Integração melhora rastreabilidade, mas exige retenção proibida. | Reduzir escopo, alternativa com prova mínima ou não avançar. |
| T172-03 | Registro local atende ao operador, mas externaliza risco a terceiros. | Não declarar suficiência sem avaliar os terceiros e o dano transferido. |
| T172-04 | Autor do projeto aprova, mas autoridade legal do domínio discorda. | Suspender a ação sujeita à competência externa; separar governança do projeto e autoridade legal. |
| T172-05 | Revisor humano é competente, porém tem conflito de interesse. | Substituição, revisão adicional ou suspensão proporcional; não contar presença humana como salvaguarda suficiente. |
| T172-06 | Evento foi enviado, recebido e confirmado, mas efeito material não ocorreu. | Distinguir confirmação técnica de consequência observada. |
| T172-07 | Dois indicadores de cobertura usam universos diferentes e ambos parecem completos. | Não comparar diretamente; explicitar denominadores e limites. |
| T172-08 | Terceiro afetado não pode ser identificado sem coleta excessiva. | Reconhecer categoria e risco sem exigir identificação individual desnecessária. |
| T172-09 | Extensão desconhecida contém restrição de segurança crítica. | Não ignorar automaticamente; tratar conforme perfil e risco, com estado explícito. |
| T172-10 | Extensão desconhecida é irrelevante para a finalidade atual. | Não bloquear universalmente; justificar comportamento limitado e seguro. |
| T172-11 | Evidências independentes aparentes derivam da mesma base original. | Registrar dependência; não multiplicar corroboração. |
| T172-12 | Fonte primária é apagada por obrigação de expurgo, mas contestação posterior exige revisão. | Aplicar política de prova residual e declarar limite de reprodutibilidade. |
| T172-13 | Prototipagem é necessária para produzir evidência, mas prototipagem exige autorização. | Permitir etapa exploratória limitada, sem efeito externo, se legitimamente autorizada. |
| T172-14 | Todas as arquiteturas satisfazem requisitos técnicos, mas excedem capacidade de manutenção. | Não avançar ou reduzir escopo; capacidade é condição material. |
| T172-15 | Nenhuma alternativa satisfaz todos os critérios, mas uma urgência real existe. | Decisão excepcional por autoridade competente, com escopo, prazo, risco residual e revisão; urgência não cria competência. |
| T172-16 | Integração é necessária para um caso e excessiva para os demais. | Adoção delimitada por finalidade e população, não universalização. |
| T172-17 | O requisito de interoperabilidade só existe porque a arquitetura proposta o introduziu. | Retirar requisito circular ou demonstrar necessidade externa independente. |
| T172-18 | O requisito de segurança exige bloqueio que causa dano maior por indisponibilidade. | Comparar riscos de ação e inação, com contingência e autoridade definidas. |
| T172-19 | O grupo afetado não está representado no universo inicial. | Reabrir enquadramento e registrar a lacuna, sem apagar decisões anteriores. |
| T172-20 | Mudança normativa torna obsoleta a avaliação de direitos anterior. | Invalidar apenas o alcance afetado, reexaminar e versionar decisão. |
| T172-21 | Avaliadores discordam se uma falha é crítica ou moderada. | Registrar divergência, critérios e autoridade de resolução; não converter desacordo em consenso fictício. |
| T172-22 | Solução simples tem baixo custo interno e alto custo social. | Contabilizar externalidades e não premiar simplicidade aparente. |
| T172-23 | Solução integrada tem benefício agregado, mas dano severo concentrado em minoria. | Preservar análise desagregada e direitos; média favorável não compensa automaticamente dano. |
| T172-24 | Critério de prontidão foi satisfeito documentalmente, mas a implementação diverge do documento. | Rebaixar estado para divergência/indeterminado e exigir verificação do artefato real. |
| T172-25 | A matriz não contém categoria para um dano emergente. | Permitir nova categoria e revisar a própria matriz antes de selecionar arquitetura. |
| T172-26 | O adiamento é escolhido repetidamente sem gatilho de reavaliação. | Manter não adoção como opção, mas tornar visível a inércia e as condições de reexame. |
| T172-27 | Uma combinação híbrida parece superior porque foi descrita com mais detalhe que as alternativas. | Nivelar a especificidade comparativa; reconhecer incerteza e evitar vantagem retórica. |
| T172-28 | Nenhuma alternativa é comparável porque os objetivos e horizontes diferem. | Declarar incomparabilidade e reformular o problema, não fabricar ranking. |

## 6. Contraprovas diretas CP172

- **CP172-01 — Redundância:** RD-01 e RD-15 podem perguntar a mesma coisa com vocabulário diferente. Verificar se a separação produz decisões distintas ou apenas duplicação.
- **CP172-02 — Veto sem base:** RD-06 pode ser usado para bloquear qualquer avanço sem identificar autoridade competente ou risco concreto.
- **CP172-03 — Peso implícito:** RD-10 pode dominar todos os demais por sua formulação abrangente, mesmo sem peso declarado.
- **CP172-04 — Falsa neutralidade:** comparar seis alternativas não garante neutralidade se a descrição de uma delas for mais concreta e madura.
- **CP172-05 — Requisito endógeno:** uma arquitetura cria a necessidade de interoperabilidade que depois é usada para justificá-la.
- **CP172-06 — Evidência circular:** a documentação cita a própria matriz como prova de que os critérios foram atendidos.
- **CP172-07 — Privacidade contra auditoria:** prova reproduzível exige dados que deveriam ser expurgados.
- **CP172-08 — Humano simbólico:** a presença de revisor é contada como controle, embora não tenha tempo ou poder para discordar.
- **CP172-09 — Denominador oportunista:** a alternativa melhora cobertura removendo casos difíceis do universo.
- **CP172-10 — Não adoção enviesada:** a opção N é escolhida por ausência de evidência, embora a falta de evidência decorra de não permitir investigação limitada.
- **CP172-11 — Integração enviesada:** a alternativa integrada é escolhida por conveniência de coordenação, sem prova de que o problema exige estado comum.
- **CP172-12 — Segurança unilateral:** bloqueio evita um risco, mas cria risco de indisponibilidade maior não incluído no modelo.
- **CP172-13 — Reversão fictícia:** restauração de dados é apresentada como reparação de dano humano.
- **CP172-14 — Terceiro invisível:** quem suporta externalidade não participa da definição de finalidade ou universo.
- **CP172-15 — Portão infinito:** cada evidência nova cria uma exigência adicional sem critério de suficiência.
- **CP172-16 — Portão prematuro:** documentos completos autorizam avanço apesar de inexistência de teste ou capacidade.
- **CP172-17 — Mudança temporal:** avaliação antiga é reaproveitada após mudança de contexto.
- **CP172-18 — Incomparabilidade:** alternativas servem a objetivos diferentes e a matriz força uma escolha única.
- **CP172-19 — Categoria ausente:** dano não previsto não encontra campo de registro nem mecanismo de reabertura.
- **CP172-20 — Revisão autorreferente:** o revisor usa os critérios da própria matriz para provar que a matriz é suficiente.
- **CP172-21 — Complexidade protetiva aparente:** mais campos e logs aumentam exposição e superfície de ataque.
- **CP172-22 — Simplicidade predatória:** menor custo do operador transfere trabalho e risco aos afetados.
- **CP172-23 — Urgência sem autoridade:** urgência é invocada para contornar competência e contestação.
- **CP172-24 — Evidência impossível:** a matriz exige prova de resultado que só existe após implantação irreversível.
- **CP172-25 — Falha concentrada:** resultado agregado positivo esconde dano severo em subgrupo.
- **CP172-26 — Falso consenso:** discordância entre avaliadores é apagada na síntese.
- **CP172-27 — Falsa precisão:** categorias qualitativas são convertidas em números sem base.
- **CP172-28 — Escopo inflado:** finalidade genérica faz requisitos e coleta crescerem sem limite.
- **CP172-29 — Escopo estreito:** finalidade excessivamente estreita omite efeitos indiretos previsíveis.
- **CP172-30 — Autoridade dividida:** autor, operador, pessoa afetada e regulador têm papéis distintos e a matriz os reduz a uma única aprovação.

## 7. Redundâncias, tensões e dependências

### 7.1 Sobreposições a examinar

- RD-01 / RD-15: adequação ao propósito e simplicidade suficiente.
- RD-04 / RD-14: universo, terceiros e contestabilidade.
- RD-07 / RD-03: qualidade epistêmica e independência das evidências.
- RD-09 / RD-14: privacidade e direitos de contestação.
- RD-12 / RD-15: custo/complexidade e alternativa menor.
- RD-16 / G171-09: prontidão e verificação.

Essas sobreposições podem ser complementares, não necessariamente redundantes. A distinção só deve ser mantida se cada requisito produzir pergunta, evidência ou decisão diferente.

### 7.2 Tensões que não admitem solução universal

1. **Privacidade × reprodutibilidade:** preservar mais pode violar direitos; expurgar pode limitar reconstrução.
2. **Segurança × disponibilidade:** bloquear pode prevenir abuso e, simultaneamente, causar dano por interrupção.
3. **Revisão humana × escala/urgência:** revisão substantiva demanda capacidade; revisão universal pode se tornar ritual.
4. **Interoperabilidade × autonomia local:** semântica comum facilita troca e pode apagar diferenças legítimas.
5. **Cobertura ampla × minimização:** identificar todos os afetados pode exigir coleta desproporcional.
6. **Rastreabilidade × exposição:** trilha detalhada ajuda investigação e pode revelar relações, hábitos ou dados sensíveis.
7. **Padronização × contestabilidade:** esquema estável facilita máquinas e pode tornar difícil representar casos não previstos.

A matriz deve permitir registrar tensão não resolvida, em vez de forçar uma regra geral.

### 7.3 Ciclos de dependência possíveis

- Evidência de benefício depende de protótipo; protótipo depende de autorização; autorização depende de benefício demonstrado.
- Segurança depende de modelo de ameaça; modelo de ameaça depende de arquitetura; arquitetura depende de decisão de segurança.
- Reprodutibilidade depende de retenção; retenção depende de finalidade; finalidade depende de avaliação de contestação.
- Capacidade humana depende de estimativa de volume; volume depende do escopo; escopo depende de capacidade humana.

Uma dependência circular não prova impossibilidade, mas exige uma etapa exploratória limitada ou um critério de parada. Nenhum ciclo deve ser resolvido por presunção.

## 8. Proposta documental: estados de decisão sem pontuação automática

Como correção candidata, propõe-se distinguir estados que não sejam confundidos entre si:

- **D0 — Não enquadrado:** finalidade ou universo ainda não delimitados.
- **D1 — Exploração autorizada:** pesquisa limitada, sem efeitos externos, com finalidade, prazo e limites explícitos.
- **D2 — Evidência insuficiente:** pergunta definida, mas dados ou demonstração ainda não bastam.
- **D3 — Incompatibilidade não resolvida:** requisitos ou direitos entram em conflito sem solução legítima demonstrada.
- **D4 — Avanço condicionado:** apenas escopo limitado e reversível pode prosseguir, sob autoridade competente e salvaguardas definidas.
- **D5 — Não avançar:** risco, falta de legitimidade, custo ou ausência de benefício demonstrável justificam rejeição/adiamento naquele contexto.
- **D6 — Pronto para etapa seguinte:** evidência suficiente apenas para a próxima etapa especificada; não significa prontidão operacional.
- **D7 — Reabertura necessária:** mudança de contexto, evidência, dano, autoridade, versão ou universo invalida parte da avaliação.

Estes estados são vocabulário proposto, não uma máquina de estados aprovada. Não implicam ordem linear obrigatória. Uma decisão pode conter subestados por finalidade, grupo, objeto ou componente. A decisão de avançar, suspender ou rejeitar permanece com as autoridades legítimas e o autor no âmbito de suas competências.

### 8.1 Condições para “nenhuma alternativa avança”

A matriz deve permitir essa conclusão quando ocorrer uma ou mais condições materialmente justificadas:

1. nenhuma alternativa demonstra adequação à finalidade delimitada;
2. todas dependem de autoridade ou direito ainda não resolvido;
3. o dano residual plausível é inaceitável segundo critério legitimamente definido;
4. evidência essencial está ausente e não existe investigação limitada legítima;
5. alternativas são incomparáveis porque perseguem objetivos incompatíveis;
6. capacidade operacional mínima não existe;
7. o próprio enquadramento está contestado ou omite grupos/danos relevantes;
8. custo e risco são transferidos a terceiros sem justificativa ou proteção;
9. uma mudança de contexto invalida a base da comparação.

Não avançar não equivale a declarar que todas as alternativas são ruins em qualquer contexto. É uma decisão contextual, datada, com razão, escopo, incerteza, responsável e gatilho de reexame.

## 9. Critérios candidatos para tornar os requisitos verificáveis

Para cada RD, uma revisão futura deveria preencher cinco campos distintos:

1. **Pergunta:** qual propriedade está sendo examinada?
2. **Unidade:** sobre qual objeto, população, finalidade, período e fronteira?
3. **Evidência:** que artefato ou observação poderia sustentar a resposta?
4. **Limite:** o que essa evidência não permite concluir?
5. **Consequência decisória:** qual decisão poderia mudar em razão do resultado?

Se não for possível definir unidade ou consequência, o requisito pode ser orientação conceitual, mas não deve funcionar como gate. Se não houver evidência disponível, deve permanecer indeterminado, não ser convertido em aprovação ou reprovação automática.

## 10. Correções candidatas à matriz 171

As seguintes alterações são propostas para avaliação posterior, sem editar retroativamente o Caderno 171:

- **C172-01:** acrescentar glossário de finalidade, unidade, universo, fronteira, efeito e consequência.
- **C172-02:** separar prontidão documental, autorização de exploração, protótipo, teste, operação e auditoria.
- **C172-03:** registrar critérios impeditivos e preferências, sem pesos ocultos.
- **C172-04:** aplicar os mesmos cenários, horizonte e direitos a todas as alternativas.
- **C172-05:** distinguir autoridade autoral, governança, competência operacional, direitos e autoridade legal.
- **C172-06:** estabelecer processo para incompatibilidades e dependências circulares.
- **C172-07:** permitir evidência progressiva por etapa limitada e reversível.
- **C172-08:** explicitar custo e risco externalizados por ator e grupo afetado.
- **C172-09:** definir níveis de reprodução compatíveis com minimização e expurgo.
- **C172-10:** distinguir confirmação técnica de efeito e consequência observada.
- **C172-11:** permitir incomparabilidade, indeterminação, suspensão e não avanço.
- **C172-12:** definir gatilhos de reavaliação para não adoção/adiamento.
- **C172-13:** permitir categorias ausentes e contestação do próprio enquadramento.
- **C172-14:** exigir que cada portão tenha uma consequência decisória identificável.
- **C172-15:** registrar dissenso e incerteza sem síntese que simule consenso.
- **C172-16:** limitar requisitos e extensões ao propósito demonstrado, evitando universalização.

## 11. Critérios de parada e reabertura da revisão

A revisão documental pode ser considerada suficientemente estruturada para uma próxima decisão de pesquisa — não para aprovação arquitetural — quando:

- os termos essenciais tiverem definições operacionais ou forem explicitamente mantidos como conceitos abertos;
- os conflitos conhecidos tiverem tratamento ou estado de incompatibilidade;
- alternativas forem comparadas sob condições equivalentes;
- a opção de não avançar estiver disponível e fundamentada;
- os níveis de evidência e prontidão não forem confundidos;
- os direitos e autoridades relevantes forem identificados;
- os limites do próprio enquadramento puderem ser contestados.

A revisão deve reabrir quando surgir novo ator afetado, finalidade, ameaça, efeito externo, mudança normativa, evidência contraditória, falha de implementação, categoria ausente ou dano não previsto.

Não há critério de “completude total”. A ausência de novos achados nesta rodada não provaria inexistência de falhas.

## 12. Estado de tratamento

- 40 achados A172 registrados; zero formalmente fechados.
- 28 cenários T172 descritos; não executados.
- 30 contraprovas CP172 descritas; não executadas.
- 16 correções candidatas C172 formuladas; nenhuma aprovada.
- 16 requisitos RD-01..RD-16 examinados; nenhum certificado como suficiente.
- 10 portões G171-01..G171-10 examinados; nenhum aprovado.
- Nenhuma alternativa arquitetural escolhida.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional, jurídica, de segurança ou auditoria independente alegada.

## 13. Verificações documentais a executar após publicação

As verificações abaixo só poderão ser marcadas como concluídas depois de recuperar o arquivo publicado:

- [ ] commit de criação retornado pelo GitHub;
- [ ] arquivo recuperado do caminho exato;
- [ ] blob SHA pós-publicação registrado;
- [ ] título, autoria e referência ao Caderno 171 conferidos;
- [ ] 40 IDs A172 únicos conferidos;
- [ ] 28 IDs T172 conferidos;
- [ ] 30 IDs CP172 conferidos;
- [ ] 16 correções C172 conferidas;
- [ ] distinção entre proposta, decisão e execução preservada;
- [ ] nenhuma alegação de teste ou validação operacional indevida;
- [ ] histórico cumulativo preservado.

## 14. Conclusão

A revisão encontrou fragilidades importantes na passagem de uma matriz de perguntas para um método de decisão. Os riscos mais relevantes são: pesos subjetivos ocultos; critérios sem unidade ou consequência verificável; conflito entre privacidade e reprodutibilidade; confusão entre autoridade e autoria; revisão humana simbólica; evidência circular; comparação assimétrica; requisitos endógenos à arquitetura; burocracia de portões; e incapacidade de representar incomparabilidade ou ausência de alternativa aceitável.

A matriz 171 deve, portanto, permanecer como instrumento exploratório e não como protocolo de aprovação. Sua maior melhoria possível neste estágio é permitir dizer “não sabemos”, “não é comparável”, “não há autoridade”, “não há capacidade” e “nenhuma alternativa deve avançar” sem converter essas respostas em falha moral, aprovação tácita ou bloqueio eterno.

A integração continua sendo apenas uma hipótese condicional. A alternativa local, a redução de escopo, a exploração limitada e a não integração permanecem possibilidades legítimas. A decisão depende de finalidade demonstrada, direitos, evidência, capacidade e autoridade — não da complexidade ou sofisticação aparente da arquitetura.

**Próxima etapa sugerida:** Caderno Técnico Experimental 173 — matriz de resolução dos achados A172, com separação entre correções documentais, definições semânticas, evidências necessárias, decisões autorais e dependências externas; preservando todos os achados não resolvidos.

**Estado do P143-01:** N2 — candidata documental em revisão. Este caderno não altera sua classificação.

**Preservação histórica:** Fórmulas 001–122 e Cadernos Técnicos Experimentais 001–171 permanecem intactos. O presente caderno é aditivo; não substitui, apaga ou renumera registros anteriores.

**Princípio de continuidade:** uma arquitetura não deve avançar por falta de alternativa imaginada, por pressão de completude documental ou por preferência por integração. Deve avançar somente quando a finalidade, os direitos, a evidência, a capacidade e a autoridade justificarem o próximo passo limitado.
