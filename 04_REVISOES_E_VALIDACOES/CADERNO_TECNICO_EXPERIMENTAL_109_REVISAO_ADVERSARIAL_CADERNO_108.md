# Caderno Técnico Experimental 109 — Revisão adversarial do Caderno 108

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não aprovada, não congelada, não implementada e não validada computacionalmente  
**Objeto:** Caderno Técnico Experimental 108 — Errata controlada dos achados A107-01 a A107-10  
**Base examinada:** Cadernos 072, 084, 085, 102, 106, 107 e 108, nos caminhos indicados na seção 12.

## 1. Objetivo, método e limites

Esta revisão procura inconsistências internas, ambiguidades residuais, pressupostos não declarados e critérios de saída insuficientemente verificáveis no Caderno 108. Não presume que uma proposta esteja correta por estar organizada em tabelas, nem transforma uma lacuna documental em defeito de implementação.

A revisão é documental. Foram consultados os arquivos-base indicados na seção 12 do repositório. Não foram executados código, parser, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise dinâmica, auditoria independente ou validação de segurança. Portanto, os achados abaixo são achados de especificação e rastreabilidade, não defeitos de software demonstrados.

Preservam-se integralmente as Fórmulas 001–122, os Cadernos 001–108 e o contrato matemático LP/Farkas. Esta revisão não altera fórmula, regra matemática, protocolo, gramática, tecnologia ou decisão reservada ao autor. Nenhum achado A103, A105, A107 ou A109 é encerrado por este documento.

## 2. Sumário dos achados

| ID | Prioridade | Tema | Síntese |
|---|---|---|---|
| A109-01 | P0 | Tipagem de proposição | UNKNOWN e INDETERMINADO aparecem como valores concorrentes sem semântica disjunta. |
| A109-02 | P0 | Identidade e causalidade de eventos | Eventos de fronteira não têm identificador de ocorrência, correlação e regra de duplicação/reordenação suficientemente definidos. |
| A109-03 | P1 | Framing e multiplicidade | A matriz mistura perfis possíveis sem declarar o modelo de transporte/framing ao qual cada cenário pertence. |
| A109-04 | P1 | Evidência e agregação | “Suficiente”, “ausente” e “contraditória” não têm critérios de escopo, independência, temporalidade e agregação. |
| A109-05 | P1 | Equivalência observável | A ficha não exige os axiomas da relação de equivalência nem separa igualdade de saídas, equivalência comportamental e equivalência de execução. |
| A109-06 | P1 | Cobertura e oráculos | “Requisitos aplicáveis” não está ligado a um catálogo versionado; interações entre limites e precedência permanecem subespecificadas. |
| A109-07 | P1 | Trilha histórica | Relação com eventos anteriores não define causalidade, ramificações concorrentes, autoridade temporal nem validação da cadeia. |
| A109-08 | P1 | Grafo de dependências | Identidade/versionamento e ciclos são mencionados, mas faltam semântica formal das arestas e regras reproduzíveis de alcance transitivo. |
| A109-09 | P1 | Estados contextuais | Falta distinguir tempo do evento, tempo de registro e período de validade; coexistência pode deixar múltiplas atribuições incompatíveis sem resolução. |
| A109-10 | P1 | Cenários e proveniência | T106/T108 não têm matriz completa de rastreabilidade para requisitos/oráculos; a matriz histórica lista caminhos, mas não snapshots completos por afirmação. |

Prioridades: **P0** indica bloqueio conceitual que impede tratar o modelo como tipado de forma inequívoca; **P1** indica lacuna relevante que deve ser resolvida antes de alegar especificação completa ou converter os itens afetados em testes conclusivos. A prioridade não representa risco de exploração medido.

## 3. A109-01 — UNKNOWN e INDETERMINADO sem distinção semântica suficiente

**Referência:** Caderno 108, seção 4, bloco `AVALIACAO` e regras 4.1–4.2.  
**Prioridade:** P0.

O campo `proposicao.valor` lista `TRUE | FALSE | UNKNOWN | INDETERMINADO`. O documento não define se UNKNOWN e INDETERMINADO são sinônimos, estados de evidência, resultados de cálculo ou valores lógicos distintos. Ao mesmo tempo, a seção 4.1 usa ausência/contradição de evidência como condição para manter incerteza, o que pode misturar valor da proposição com estado epistêmico.

Também não está definido o valor quando a proposição ainda não foi avaliada, quando a avaliação foi interrompida por limite, quando a evidência é contraditória mas cada fonte responde a escopos diferentes, ou quando a aplicabilidade ainda é indeterminada. A tabela 4.2 usa “Não avaliada” fora do conjunto de valores tipados.

**Correção requerida:** apresentar uma tabela de tipos separados e disjuntos para (a) valor lógico/resultado da proposição, (b) estado epistêmico da avaliação, (c) aplicabilidade e (d) estado operacional. Para cada tipo, definir domínio fechado, nulabilidade, transições permitidas, combinações válidas e exemplos. Se UNKNOWN e INDETERMINADO forem equivalentes, eliminar um deles do domínio ou explicar formalmente a diferença; não manter duplicidade semântica.

**Critério de saída:** esquema conceitual autocontido, com tabela de domínio e combinações coerentes, exemplos para não avaliado, desconhecido, interrompido e contraditório, e aprovação explícita do autor.  
**Estado:** ABERTO; nenhuma álgebra final escolhida.

## 4. A109-02 — Eventos sem identidade de ocorrência, correlação e ordenação causal

**Referência:** Caderno 108, seções 2 e 3, especialmente eventos RECEBIDO, ENTREGUE, CONSUMIDO, ACEITO LEXICALMENTE, DELIMITADO, FINALIZADO e VALIDADO.  
**Prioridade:** P0.

O Caderno 108 exige emissor, camada, escopo, posição, sequência e evidência para eventos de término, e lista identificador para eventos históricos. Entretanto, não estabelece um envelope comum de evento nem esclarece se o identificador nomeia o tipo, a ocorrência ou a entidade. Também não define a correlação entre eventos de camadas distintas que se referem aos mesmos octetos/unidade, nem como tratar repetição, atraso, perda, reordenação, reprocessamento e reinício.

Sem identidade de ocorrência e correlação, não é possível distinguir dois eventos legítimos no mesmo offset de uma duplicata, nem provar que CONSUMIDO corresponde aos mesmos octetos antes ENTREGUES. Uma sequência numérica isolada tampouco demonstra causalidade quando existem produtores concorrentes.

**Correção requerida:** propor envelope mínimo de evento com `event_id`, `event_type`, `producer_id`, `producer_epoch`, `subject_id`/`unit_id`, `correlation_id`, camada, escopo, intervalo de octetos, sequência local, relações causais explícitas, tempo observado e incerteza, evidência e versão do perfil. Definir idempotência, duplicata, evento atrasado, lacuna de sequência, reinício e conflito entre relógio e ordem causal. Manter os campos como proposta até decisão do autor.

**Critério de saída:** esquema de evento e regras de correlação/ordenação capazes de classificar duplicatas, concorrência, reinício e lacunas sem inferir causalidade por timestamp isolado.  
**Estado:** ABERTO; modelo de eventos não aprovado.

## 5. A109-03 — Matriz de término não declara o perfil de framing de cada cenário

**Referência:** Caderno 108, seção 3.1 e seção 3.2.  
**Prioridade:** P1.

A matriz inclui fluxo com múltiplas unidades, unidade completa em conexão aberta e documento sintático completo dentro de unidade ainda aberta. Esses casos podem ser válidos em arquiteturas diferentes, mas não são automaticamente compatíveis com um único perfil. O texto reconhece que o perfil deverá decidir, porém não exige que cada linha da matriz declare se é cenário permitido, proibido, não aplicável ou apenas hipótese de perfil alternativo.

Também não fica claro se “fim de documento” pode ocorrer antes do fim de unidade em qualquer enquadramento, ou apenas quando o documento é uma camada interna de envelope maior. Sem essa relação, a matriz pode comparar eventos que pertencem a níveis de encapsulamento distintos.

**Correção requerida:** acrescentar por cenário: perfil de framing pressuposto, unidade delimitada, cardinalidade de documentos por unidade, cardinalidade de unidades por fluxo, possibilidade de streaming, regra de bytes residuais, camada que emite cada evento e classificação do cenário (válido, inválido, condicional ou não aplicável). Separar matrizes de perfis alternativos em vez de pressupor uma configuração universal.

**Critério de saída:** cada linha da matriz possui pré-condições e perfil explícitos; não há combinação de eventos considerada válida sem regra de framing que a sustente.  
**Estado:** ABERTO; framing e cardinalidade permanecem decisões reservadas.

## 6. A109-04 — Suficiência e contradição de evidência sem regra de escopo e agregação

**Referência:** Caderno 108, seção 4.1 e tabela 4.2, especialmente casos A, D e E.  
**Prioridade:** P1.

Os rótulos PRESENTE, AUSENTE_NO_ESCOPO, CONTRADITÓRIA e INSUFICIENTE não definem o que torna a evidência suficiente para uma proposição. A suficiência depende do tipo de afirmação, do método, da fonte, da independência, da cobertura temporal e do universo observado. Duas fontes aparentemente contraditórias podem tratar de períodos, populações ou definições diferentes e, portanto, não constituir contradição lógica.

O caso E considera TRUE com evidência ausente uma combinação a bloquear ou reclassificar. Isso pode ser correto quando a evidência exigida para aquele registro está ausente, mas não pode ser uma regra universal: a proposição pode ter sido demonstrada anteriormente por uma fonte ou prova válida que não foi anexada ao conjunto consultado nesta avaliação. O documento precisa separar ausência no registro atual de inexistência de fundamento probatório.

**Correção requerida:** definir registro por fonte e registro agregado separadamente; exigir escopo, período, universo, método, qualidade, independência, data de aquisição e limitações; definir critério de suficiência por classe de proposição; e estabelecer como fontes de escopos diferentes são conciliadas. Distinguir “evidência não anexada”, “não localizada na busca”, “ausente no conjunto consultado”, “contraditória no mesmo escopo” e “insuficiente para o critério declarado”.

**Critério de saída:** política de evidência com regra de agregação reproduzível e sem inferir inexistência do fenômeno a partir da ausência no conjunto consultado.  
**Estado:** ABERTO; critérios de suficiência não definidos.

## 7. A109-05 — Relação de equivalência sem axiomas e sem níveis de comparação

**Referência:** Caderno 108, seção 5.  
**Prioridade:** P1.

O texto exige uma “relação de equivalência versionada”, mas não define suas propriedades formais. Se o termo for usado no sentido matemático usual, a relação deve declarar e satisfazer reflexividade, simetria e transitividade sobre um conjunto e escopo definidos. Se a intenção for uma comparação observacional mais fraca, o nome e a propriedade precisam ser especificados.

A ficha também reúne campos de decisão, diagnóstico, offsets, contadores, efeitos laterais e sequência lógica, sem separar três perguntas diferentes: (i) igualdade exata de saídas; (ii) equivalência de comportamento sob entradas/traços comparáveis; (iii) equivalência de execuções apesar de escalonamento, fragmentação ou ambiente distintos. Normalizar campos pode ocultar diferenças relevantes, inclusive ordem de eventos e diagnósticos.

**Correção requerida:** distinguir os níveis de comparação; definir domínio, escopo, entradas equivalentes, campos observáveis obrigatórios, normalizações autorizadas e exclusões; declarar se a relação é equivalência matemática, pré-ordem, refinamento ou critério de conformidade; e justificar qualquer campo ignorado. A normalização deve preservar diferenças que o contrato considere semanticamente relevantes.

**Critério de saída:** definição formal e versionada do tipo de relação, com exemplos de pares equivalentes e não equivalentes, e propriedades verificáveis antes de alegar determinismo.  
**Estado:** ABERTO; não há equivalência formal demonstrada.

## 8. A109-06 — Catálogo de requisitos e cobertura combinatória incompletos

**Referência:** Caderno 108, seção 6 e critérios de saída das matrizes A–E.  
**Prioridade:** P1.

A expressão “requisitos aplicáveis dos Cadernos 084, 085 e 102–107” não aponta para um catálogo de requisitos com IDs estáveis, versão, escopo e status. A cobertura futura pode, assim, ser declarada completa sem que seja possível identificar o universo de requisitos usado na contagem.

As cinco famílias de matriz são úteis, mas não descrevem interações combinatórias entre limites de bytes, profundidade, tokens, memória, tempo, EOF, erro sintático, framing e precedência de diagnósticos. Também não especificam quando a precedência é uma regra normativa e quando é apenas consequência de interrupção por recurso. A advertência de que “matriz mínima não significa exaustividade” é correta, mas ainda falta um método mensurável de cobertura.

**Correção requerida:** criar catálogo versionado de requisitos com identificador estável e origem exata; ligar cada linha de matriz a um ou mais requisitos; declarar cobertura por requisito, combinações selecionadas, exclusões, justificativa e lacunas; definir estratégia de combinação (por exemplo, pares, classes de equivalência ou cobertura dirigida por risco) sem presumir que qualquer técnica é suficiente para todos os requisitos.

**Critério de saída:** relatório de rastreabilidade que permita reconstruir o denominador de cobertura e identifique explicitamente o que foi e não foi coberto; nenhuma alegação de exaustividade sem demonstração.  
**Estado:** ABERTO; catálogo e método de cobertura pendentes.

## 9. A109-07 — Trilha histórica não define causalidade, ramificações e confiança temporal

**Referência:** Caderno 108, seção 7.  
**Prioridade:** P1.

A proposta de preservar versões e acrescentar eventos de correção é prudente, mas a expressão “relação com eventos anteriores” não define se a relação é sequência, dependência, causa, substituição ou mera referência. Em concorrência, um evento pode depender de dois eventos anteriores; duas ramificações podem divergir; uma correção pode referir-se a evento que ainda não estava disponível ao autor; e uma reabertura pode invalidar uma conclusão sem apagar o histórico.

A seção menciona instante e incerteza temporal, mas não separa tempo de ocorrência, tempo de aquisição e tempo de registro. Tampouco define como verificar a autoridade do emissor, como registrar perda de chave/credencial ou como limitar alegações quando o relógio não é confiável. “Preservação de versões” não equivale, por si só, a append-only ou resistência à adulteração, o que o próprio texto reconhece.

**Correção requerida:** separar referências causais e não causais; prever múltiplos predecessores e ramificações; definir campos distintos para tempo do evento, tempo de observação e tempo de registro, cada qual com fonte e incerteza; e registrar autoridade, mecanismo de autenticação, período de validade e revogação, sem inferir autenticidade apenas de autoria declarada. Definir como conflitos e correções são representados.

**Critério de saída:** modelo de eventos históricos que represente forks, múltiplos predecessores, correções e incerteza temporal, com garantias de autenticidade/integridade limitadas ao mecanismo efetivamente escolhido e testado.  
**Estado:** ABERTO; governança e mecanismo não definidos.

## 10. A109-08 — Grafo de dependências sem semântica formal de arestas e fechamento transitivo

**Referência:** Caderno 108, seção 8.  
**Prioridade:** P1.

O Caderno 108 lista tipos de nós e relações e afirma que ciclos podem ser permitidos, inválidos ou inconclusivos conforme política futura. Entretanto, não define domínio e semântica de cada relação, nem como o algoritmo de impacto lida com ciclos, arestas contestadas/revogadas, versões incompatíveis e dependências temporais.

A frase “análise transitiva” não esclarece se o alcance é calculado por todas as arestas, apenas arestas confirmadas, relações de determinado tipo ou composição de relações. Uma cadeia A depende de B e B verifica C não implica necessariamente que A dependa de C. Da mesma forma, “revoga” e “substitui” podem ter efeitos distintos e não devem ser propagados por uma regra transitiva genérica.

**Correção requerida:** definir cada tipo de aresta como relação tipada com direção, domínio, significado, validade temporal, estado e regra de composição; especificar quais relações admitem transitividade; definir tratamento de ciclos por classe; e produzir caminho explicativo completo com versões e estados das arestas. O resultado deve distinguir impacto confirmado, potencial, indeterminado e não encontrado no snapshot.

**Critério de saída:** semântica de relações e algoritmo reproduzível aprovados, com casos de ciclo, aresta revogada, versão substituída e composição inválida; cada resultado identifica snapshot e caminho.  
**Estado:** ABERTO; grafo formal e algoritmo pendentes.

## 11. A109-09 — Temporalidade e coexistência de estados ainda insuficientes

**Referência:** Caderno 108, seção 9.  
**Prioridade:** P1.

A seção exige instante, fuso e incerteza, mas não distingue quando um estado era válido no mundo, quando foi observado e quando foi registrado. Uma evidência recebida tardiamente pode alterar o conhecimento atual sobre um período anterior sem significar que o registro histórico já continha essa informação.

A regra de que estados contraditórios na mesma dimensão/escopo exigem resolução, preservação da divergência ou estado inconclusivo não diz como selecionar a alternativa aplicável nem como representar simultaneamente duas afirmações incompatíveis de autores/autoridades diferentes. Também falta regra para relógios sem sincronização, timestamp ausente e ordenação baseada em sequência.

**Correção requerida:** distinguir `valid_time`, `observed_time` e `recorded_time` (ou equivalentes conceituais); definir origem e incerteza de cada tempo; preservar atribuições concorrentes com autoria e escopo; e estabelecer processo explícito de resolução, sem sobrescrita. Para status operacionais, definir transições permitidas por dimensão e condições de reabertura.

**Critério de saída:** modelo temporal que permita reconstruir o que era válido, conhecido e registrado em cada momento, preservando divergências e histórico de resolução.  
**Estado:** ABERTO; modelo temporal e máquina de estados não aprovados.

## 12. A109-10 — Rastreabilidade de cenários e snapshots de proveniência incompletos

**Referência:** Caderno 108, seções 10, 11 e 14.  
**Prioridade:** P1.

A seção 10 define bons campos para detalhar T106, mas não apresenta mapeamento individual de T106-01 a T106-10 para requisito, achado, camada e oráculo. A seção 14 introduz T108-01 a T108-10 sem uma matriz que vincule cada cenário às decisões D108, às seções correspondentes e ao critério esperado por domínio. Por isso, os cenários continuam úteis como ideias de teste, mas não permitem medir cobertura nem identificar lacunas sem reconstrução manual.

A matriz de proveniência da seção 11 agora inclui os caminhos de 072, 084, 085 e 102–107. Nesta revisão, os caminhos declarados para 072, 084, 085 e 102 foram localizados no repositório e os arquivos puderam ser recuperados. Isso confirma a existência atual desses caminhos, mas não comprova por si só que o inventário histórico é completo, que cada afirmação do texto deriva da seção indicada ou que o conteúdo permaneceu idêntico em todas as consultas anteriores. A tabela também não apresenta, por linha, commit completo/ref, SHA do blob, digest independente dos bytes, data de aquisição e seção efetivamente utilizada.

**Correção requerida:** criar matriz T106/T108 com colunas para ID do cenário, achado, requisito estável, seção-fonte, perfil, camada, pré-condições, entrada, oráculo por domínio, resultado esperado, estado (proposto/fixture/executado) e evidência de execução. Para proveniência, registrar por afirmação material o ref/commit, caminho, seção/linhas, SHA do blob, digest independente se calculado, data de aquisição e limitações. Não declarar snapshot ou digest quando não tiver sido efetivamente obtido.

**Critério de saída:** cada cenário tem rastreabilidade bidirecional para requisito e achado; cada afirmação histórica relevante é recuperável em versão identificada ou traz limitação explícita.  
**Estado:** ABERTO; cenários não executados e inventário histórico não integralmente reconstruído.

## 13. Matriz de correspondência e estado dos achados

| Achado | Parte do Caderno 108 examinada | Correção requerida | Estado após Caderno 109 |
|---|---|---|---|
| A109-01 | Seção 4 | Separar tipos e eliminar ambiguidade UNKNOWN/INDETERMINADO | ABERTO |
| A109-02 | Seções 2, 3 e 7 | Envelope de evento, identidade, correlação e causalidade | ABERTO |
| A109-03 | Seção 3 | Perfil e pré-condições por cenário de framing | ABERTO |
| A109-04 | Seção 4 | Critério de suficiência e agregação de evidência | ABERTO |
| A109-05 | Seção 5 | Definição formal dos níveis e da relação de equivalência | ABERTO |
| A109-06 | Seção 6 | Catálogo versionado e método de cobertura | ABERTO |
| A109-07 | Seção 7 | Causalidade, forks, autoridade e temporalidade | ABERTO |
| A109-08 | Seção 8 | Semântica de arestas e algoritmo de impacto | ABERTO |
| A109-09 | Seção 9 | Modelo temporal e transições de estados | ABERTO |
| A109-10 | Seções 10, 11 e 14 | Matriz de rastreabilidade e snapshots por afirmação | ABERTO |

Os achados A103, A105 e A107 permanecem abertos conforme os respectivos cadernos. A revisão 109 não encerra nem substitui esses registros.

## 14. Cenários de aceitação a detalhar — não executados

| ID | Cenário documental | Resultado esperado para futura especificação |
|---|---|---|
| T109-01 | Mesmo registro usa UNKNOWN e INDETERMINADO sem regra | Exigir domínio tipado inequívoco ou equivalência explicitada |
| T109-02 | Eventos repetidos, fora de ordem e após reinício | Distinguir duplicata, atraso, nova época e lacuna causal |
| T109-03 | Fluxo com várias unidades sob perfis de framing distintos | Aplicar somente pré-condições do perfil identificado |
| T109-04 | Fontes aparentemente contraditórias tratam períodos diferentes | Preservar escopos sem produzir contradição artificial |
| T109-05 | Comparação normaliza campo que altera ordem semântica | Não declarar equivalência se o campo for observável obrigatório |
| T109-06 | Requisito não possui ID no catálogo de cobertura | Não contar requisito como coberto sem rastreabilidade |
| T109-07 | Trilha possui dois predecessores e correção retroativa | Preservar ramificações, causalidade e tempos distintos |
| T109-08 | Grafo contém ciclo e relações de tipos diferentes | Aplicar apenas composições de arestas autorizadas |
| T109-09 | Estado registrado tardiamente sobre período anterior | Distinguir validade, observação e registro |
| T109-10 | Cenário sem requisito/oráculo e fonte sem snapshot | Classificar como ideia documental e proveniência incompleta |

Todos os T109 são cenários documentais propostos. Não são fixtures executáveis, não foram executados e não possuem resultado de teste.

## 15. Decisões reservadas ao autor

Os achados apontam lacunas que precisam de tratamento, mas não escolhem soluções normativas. Permanecem reservadas ao autor, entre outras, as decisões sobre:

1. domínio final de valores de proposição, evidência e aplicabilidade;
2. envelope de eventos, identidade, correlação e ordenação;
3. perfis de framing e cardinalidade de unidades/documentos;
4. critérios de suficiência e agregação de evidência;
5. significado formal de equivalência observável;
6. catálogo de requisitos e método de cobertura;
7. política de causalidade, autoridade, correção e reabertura;
8. semântica das arestas e alcance de revogações;
9. modelo temporal e máquina de estados;
10. requisitos de snapshot, retenção e proveniência.

Este quadro não exige resposta imediata e não autoriza o apoio técnico a selecionar alternativas em nome do autor.

## 16. Estado real e conclusão

**Realizado:** leitura documental do Caderno 108 e consulta aos arquivos-base identificados; identificação de dez achados novos, com prioridades, referências, correções requeridas e critérios de saída; criação de dez cenários documentais não executados.

**Não realizado:** aprovação do autor; congelamento normativo; implementação; criação de fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento dos achados A103, A105, A107 ou A109.

**Conclusão:** o Caderno 108 melhora a organização documental, mas ainda deixa lacunas importantes em tipagem, identidade de eventos, framing, evidência, equivalência, cobertura, causalidade, grafos, temporalidade e rastreabilidade. O Caderno 109 registra essas lacunas sem escolher soluções e sem declarar prontidão para implementação.

**Preservação:** Fórmulas 001–122, Cadernos 001–108 e o contrato matemático LP/Farkas permanecem preservados, sem renumeração ou substituição.

**Próxima etapa recomendada:** Caderno Técnico Experimental 110 — errata controlada dos achados A109-01 a A109-10, mantendo as decisões normativas explicitamente reservadas ao autor.