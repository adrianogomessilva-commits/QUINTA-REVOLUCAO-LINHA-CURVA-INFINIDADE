# Caderno Técnico Experimental 148 — Revisão adversarial da candidata P143-01-SPEC-CANDIDATE-147.1

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não é aprovação, fixture, implementação, teste executado ou auditoria independente  
**Objeto:** Caderno 147, versão candidata P143-01-SPEC-CANDIDATE-147.1  
**Base documental recuperada:** Caderno 147, blob SHA `c8188d12845e248868d452da7570cea642667d5b`, 23.610 caracteres

## 1. Objetivo e limites

Esta revisão tenta refutar a suficiência das correções textuais incorporadas no Caderno 147. O exame procura contraexemplos, lacunas operacionais, conflitos entre seções, pressupostos não declarados e situações em que duas implementações conformes ao texto poderiam produzir resultados incompatíveis.

A análise foi feita sobre o conteúdo recuperado do Caderno 147. Não representa auditoria completa do repositório, inspeção de código, revisão independente externa ou demonstração sobre sistema real.

Nenhum fixture foi criado. Nenhum código foi escrito, alterado ou inspecionado. Nenhum teste, simulação, benchmark ou experimento foi executado. Não há resultados operacionais observados.

## 2. Método de revisão

Cada regra foi examinada por cinco perguntas:

1. **Determinismo:** duas equipes poderiam aplicar a regra e chegar ao mesmo resultado?
2. **Observabilidade:** os dados necessários podem ser registrados e verificados?
3. **Completude delimitada:** a regra define o que está dentro e fora do escopo?
4. **Resistência adversarial:** existe contraexemplo plausível que contorne a regra sem violar sua redação?
5. **Não extrapolação:** a conclusão permitida é proporcional à evidência?

Classificações usadas:
- **Endereçado textualmente:** há regra diretamente relacionada, mas isso não prova suficiência.
- **Parcialmente endereçado:** a regra reduz o problema, mas deixa uma ambiguidade material.
- **Aberto:** falta regra suficiente ou há contradição relevante.
- **Exige decisão normativa:** a escolha depende de finalidade, risco aceitável ou autoridade do autor; não deve ser resolvida por conveniência técnica.

## 3. Resultado executivo

A candidata 147.1 apresenta avanço documental substancial: identidade versionada, temporalidade, proveniência, independência relativa, estados explícitos, denominadores prévios e qualificadores de conclusão estão descritos com mais precisão do que em versões anteriores.

A revisão, contudo, identifica **28 novos achados A148-01 a A148-28**. Eles não significam que o sistema real falha; significam que a especificação ainda admite interpretações ou lacunas que precisam ser resolvidas antes de transformar o protocolo em fixture.

Conclusão de prontidão: **P143-01 permanece N2 — candidato documental em revisão.** Não há base para declarar N3, aprovação ou prontidão para fixture. A passagem de nível exige resolver os achados que afetam determinismo, validade do oráculo, escopo e interpretação, além das decisões normativas cabíveis.

## 4. Novos achados adversariais

### A148-01 — Identidade da aresta não cobre cardinalidade e papel de participantes
**Problema:** a chave semântica mínima considera dependente, provedor, tipo, escopo, condição, validade e direção. Algumas relações podem envolver mais de dois participantes, papéis assimétricos ou uma relação n-ária.
**Contraexemplo:** uma dependência só existe quando dois provedores atuam conjuntamente. Convertê-la em duas arestas binárias pode sugerir incorretamente que cada provedor, isoladamente, é suficiente.
**Impacto:** representação diferente da semântica original; falsos positivos/negativos em caminhos e composição.
**Regra corretiva proposta:** declarar se P143-01 admite apenas relações binárias. Se admitir relações n-árias, especificar identidade do evento/relação, papéis, cardinalidade e semântica de projeção para grafo binário.
**Fechamento:** exemplos formais demonstram que a representação preserva ou explicitamente limita a semântica; decisão registrada.

### A148-02 — Identidade estável conflita com entidades cuja continuidade é incerta
**Problema:** a regra de continuidade demonstrada não define limiar probatório nem procedimento para identidade incerta.
**Contraexemplo:** um serviço muda de operador, infraestrutura e contrato, mas mantém nome comercial. Uma equipe preserva node_id; outra cria nova identidade.
**Impacto:** comparação longitudinal não determinística.
**Regra corretiva proposta:** estabelecer critérios por classe de entidade, evidência mínima e estado de correspondência desconhecida; impedir que nome ou continuidade administrativa substitua continuidade funcional.
**Fechamento:** dois revisores independentes aplicam os critérios a casos-limite e registram divergências; sem critério universal presumido.

### A148-03 — Mapeamento entre universos carece de regra de cobertura e cardinalidade
**Problema:** estados de equivalente, sucessor, predecessor, dividido e fundido não definem restrições de cardinalidade nem cobertura do mapeamento.
**Contraexemplo:** um nó antigo é mapeado para dois sucessores, mas o relatório escolhe apenas um sem registrar perda de cobertura.
**Impacto:** rastreabilidade incompleta entre versões.
**Regra corretiva proposta:** especificar relações de mapeamento muitos-para-muitos, proporção/cobertura, justificativa e nós sem correspondência; proibir equivalência automática em fusões/divisões.
**Fechamento:** tabela de mapeamento preserva todos os predecessores/sucessores e lacunas.

### A148-04 — Tipos de relação não possuem identificador e compatibilidade formal obrigatórios
**Problema:** taxonomia versionada é exigida, mas não há esquema mínimo de identificador estável, herança, depreciação e compatibilidade entre versões.
**Contraexemplo:** duas versões usam “dependência funcional” com definições diferentes, mas os resultados são agregados como se fossem comparáveis.
**Impacto:** deriva semântica silenciosa.
**Regra corretiva proposta:** cada tipo recebe type_id, versão, definição, critérios, relações de compatibilidade/incompatibilidade, migração e estado de depreciação.
**Fechamento:** nenhuma comparação entre versões ocorre sem mapeamento semântico explícito.

### A148-05 — Composição transitiva pode produzir inferência inválida em relações condicionais
**Problema:** compatibilidade de escopo e sobreposição temporal não bastam quando condições são mutuamente exclusivas ou dependem de variáveis distintas.
**Contraexemplo:** A depende de B quando condição X; B depende de C quando condição não-X. Os intervalos temporais se sobrepõem, mas não há cenário em que o caminho inteiro exista.
**Impacto:** dependência transitiva fictícia.
**Regra corretiva proposta:** composição deve exigir satisfatibilidade conjunta das condições no mesmo contexto, com regra explícita para variáveis, dependências e desconhecidos. Sem avaliador de condições definido, não inferir transitividade.
**Fechamento:** contraexemplos condicionais são resolvidos de modo determinístico ou classificados como desconhecidos.

### A148-06 — Ciclos e componentes fortemente conexos não definem semântica de dependência circular
**Problema:** permitir ciclos e calcular componentes não esclarece se ciclo representa interdependência funcional, feedback, deadlock ou artefato de modelagem.
**Contraexemplo:** A depende de B e B depende de A, mas cada relação vale em estados operacionais mutuamente exclusivos.
**Impacto:** interpretação indevida de ciclo como dependência simultânea.
**Regra corretiva proposta:** distinguir ciclo topológico de ciclo simultaneamente ativo; avaliar condições e tempos de todas as arestas. Não atribuir causalidade ou falha apenas pela presença do ciclo.
**Fechamento:** relatório separa ciclo estrutural, ciclo ativo e ciclo indeterminado.

### A148-07 — Regra de terminação não define limite de recursos nem truncamento
**Problema:** regra determinística de visita pode terminar logicamente, mas não define limite de memória, profundidade, tempo ou comportamento em interrupção.
**Contraexemplo:** grafo finito enorme excede limite operacional e o mecanismo retorna subconjunto sem marcar truncamento.
**Impacto:** resultado parcial pode parecer completo.
**Regra corretiva proposta:** definir orçamento de execução, estados de truncamento, cobertura alcançada e proibição de rotular saída truncada como completa.
**Fechamento:** toda limitação de recurso gera estado explícito e métricas de cobertura.

### A148-08 — Modelo temporal não define precisão, incerteza e relógios parcialmente ordenados
**Problema:** formato, fuso e precisão não resolvem incerteza de medição nem eventos sem ordenação total.
**Contraexemplo:** duas observações possuem relógios com deriva maior que a distância temporal entre elas; uma regra força ordem artificial.
**Impacto:** falsa simultaneidade ou falsa precedência.
**Regra corretiva proposta:** permitir intervalo de incerteza, origem/qualidade do relógio e relação temporal “ordem indeterminada”; não impor ordenação total quando os dados não a sustentam.
**Fechamento:** casos de relógios divergentes não são artificialmente ordenados.

### A148-09 — Snapshot consistente não possui critério verificável de consistência distribuída
**Problema:** “estado temporal consistente” permanece abstrato para sistemas distribuídos e fontes com atualização assíncrona.
**Contraexemplo:** snapshot reúne estado novo de um serviço e estado antigo de sua dependência, ambos dentro da janela declarada.
**Impacto:** grafo representa estado que nunca existiu.
**Regra corretiva proposta:** escolher e declarar modelo de consistência aplicável (por exemplo, corte consistente, barreira de coleta ou consistência eventual com incerteza); definir evidência que o comprove.
**Fechamento:** snapshots inconsistentes são detectados ou explicitamente qualificados como aproximação.

### A148-10 — Deduplicação semântica pode apagar multiplicidade real
**Problema:** chave semântica pode tratar relações repetidas como uma única relação, embora ocorram em contextos, contratos ou eventos distintos.
**Contraexemplo:** dois contratos independentes estabelecem dependência entre o mesmo par de nós, com consequências diferentes.
**Impacto:** subcontagem e perda de resiliência/alternativas.
**Regra corretiva proposta:** distinguir identidade da relação abstrata de instâncias/eventos/obrigações que a materializam; preservar multiplicidade e contexto.
**Fechamento:** duplicata técnica e multiplicidade semântica têm regras diferentes e exemplos.

### A148-11 — Múltiplas proveniências não definem independência parcial ou dependência comum
**Problema:** a existência de várias fontes-raiz não determina se elas são efetivamente independentes nem como representar dependência parcial.
**Contraexemplo:** dois relatórios têm fontes-raiz distintas, mas compartilham a mesma amostra, instrumento ou seleção enviesada.
**Impacto:** independência superestimada.
**Regra corretiva proposta:** modelar relações de derivação, compartilhamento de amostras, métodos, seleção e premissas; permitir dependência parcial/indeterminada.
**Fechamento:** o grafo de proveniência inclui ancestrais e fatores comuns relevantes, não apenas documentos de origem.

### A148-12 — “Fonte-raiz” pode ser inalcançável ou deliberadamente opaca
**Problema:** não há regra para origem desconhecida, fonte proprietária, dado sintético ou cadeia interrompida.
**Contraexemplo:** fornecedor informa que seu dado vem de “parceiro externo” sem revelar identidade nem método.
**Impacto:** independência não pode ser confirmada, mas a regra pode induzir encerramento prematuro.
**Regra corretiva proposta:** introduzir estados de proveniência opaca/incompleta e limite máximo de inferência; fonte não identificada nunca conta como independente confirmada.
**Fechamento:** cadeias interrompidas são explicitadas e afetam o estado do oráculo.

### A148-13 — Congelamento não define controle de acesso e prova de não exposição
**Problema:** hashes e registro de acesso ajudam, mas não provam que ninguém viu a saída antes do congelamento.
**Contraexemplo:** integrante recebe saída por canal informal não registrado e influencia critérios antes da data formal.
**Impacto:** contaminação não detectada.
**Regra corretiva proposta:** definir controles de segregação, declaração de acesso, trilha de auditoria, canais abrangidos e limitações; reconhecer que ausência de log não prova ausência de acesso.
**Fechamento:** relatório classifica garantia de não exposição como comprovada, limitada ou desconhecida, conforme evidência.

### A148-14 — Adjudicação pode introduzir autoridade concentrada e viés correlacionado
**Problema:** papéis e desempate prévios não garantem imparcialidade nem competência técnica.
**Contraexemplo:** adjudicador único decide todas as divergências com base na mesma premissa contestada.
**Impacto:** consenso aparente e circularidade.
**Regra corretiva proposta:** critérios de qualificação, declaração de conflitos, dissenso preservado e revisão proporcional ao risco; não pressupor que maioria ou senioridade torna decisão verdadeira.
**Fechamento:** decisão e dissenso permanecem rastreáveis, com fundamento e limitações.

### A148-15 — Estados primários não resolvem evidência contraditória dentro da mesma fonte
**Problema:** estado por fonte/versão/avaliação é útil, mas uma fonte pode conter afirmações incompatíveis ou corrigir-se parcialmente.
**Contraexemplo:** relatório confirma relação para um período e a nega para outro; consolidação atribui um único estado.
**Impacto:** perda de granularidade temporal e contextual.
**Regra corretiva proposta:** estado deve ser associado à proposição atômica, escopo, intervalo e versão; uma fonte não é unidade indivisível de verdade.
**Fechamento:** evidências contraditórias coexistem sem colapso prematuro.

### A148-16 — “Refutada” exige prova de ausência delimitada, não mera busca negativa
**Problema:** a definição exige evidência suficiente de ausência, mas não especifica sensibilidade do método de observação.
**Contraexemplo:** consulta a registro incompleto não encontra dependência e classifica REFUTADA.
**Impacto:** falso negativo de referência.
**Regra corretiva proposta:** exigir capacidade de detecção, cobertura e taxa de omissão conhecida ou delimitada para a fonte/método; caso contrário, DESCONHECIDA.
**Fechamento:** cada refutação apresenta justificativa de observabilidade e limites de detecção.

### A148-17 — “Não classificada” e “inválida” podem ser confundidas
**Problema:** falta precedência e regra para registros simultaneamente não enquadráveis e defeituosos.
**Contraexemplo:** aresta possui tipo novo e também endpoint inexistente na versão do universo.
**Impacto:** contagens e exclusões variam entre avaliadores.
**Regra corretiva proposta:** definir estados ortogonais (validade estrutural, classificação taxonômica, avaliação probatória) ou precedência explícita, sem perder múltiplas falhas.
**Fechamento:** casos multiestado têm representação inequívoca.

### A148-18 — Consolidação “por regra predefinida” ainda é uma caixa-preta
**Problema:** a regra não define agregador, unidade, ordem de precedência ou tratamento de evidência correlacionada.
**Contraexemplo:** duas fontes confirmam, uma refuta; uma equipe usa maioria, outra pondera qualidade.
**Impacto:** resultado consolidado não reproduzível.
**Regra corretiva proposta:** especificar tabela de decisão por tipo de relação, independência, qualidade, temporalidade e conflito; se não houver regra aprovada, não consolidar.
**Fechamento:** todos os padrões de conflito têm resultado predefinido ou ficam inconclusivos.

### A148-19 — Obrigação contratual e capacidade declarada podem divergir
**Problema:** matriz separa obrigação e capacidade, mas não define consequência quando mecanismo promete capacidade sem obrigação contratual ou quando interface não expõe saída.
**Contraexemplo:** documentação comercial promete detectar dependências; contrato técnico não prevê campo de saída.
**Impacto:** critério de falso negativo e escopo da avaliação ficam ambíguos.
**Regra corretiva proposta:** separar obrigação normativa, declaração pública, capacidade técnica demonstrada e observabilidade da interface. Não usar uma categoria como substituta de outra.
**Fechamento:** cada avaliação identifica qual alegação está sendo testada e sua fonte de autoridade.

### A148-20 — Capacidade declarada não é capacidade demonstrada
**Problema:** texto reconhece declaração, mas pode permitir avaliação de alegação sem teste observável ou sem cenário representativo.
**Contraexemplo:** mecanismo declara “detecção de todas as dependências”, sem definir universo, condições ou interface verificável.
**Impacto:** alegação ampla pode ser tratada como compromisso testável sem delimitação.
**Regra corretiva proposta:** exigir escopo, métrica, condições, versão e interface para transformar declaração em hipótese testável; alegações vagas permanecem não avaliáveis.
**Fechamento:** cada alegação testada é operacionalizada sem ampliar seu sentido original.

### A148-21 — Denominadores congelados podem tornar-se inadequados após invalidação legítima
**Problema:** congelamento prévio evita manipulação, mas não resolve mudança de validade de instâncias ou descoberta de erro de amostragem.
**Contraexemplo:** parte da população elegível é comprovadamente duplicada ou fora do universo após o plano.
**Impacto:** manter denominador incorreto ou alterá-lo seletivamente.
**Regra corretiva proposta:** preservar denominador original e criar análise versionada de sensibilidade; definir gatilhos objetivos para correção e reportar ambos os resultados.
**Fechamento:** nenhuma revisão apaga o denominador original; impacto é quantificado.

### A148-22 — Cobertura multidimensional não define limiares de suficiência
**Problema:** listar dimensões de cobertura não estabelece cobertura mínima nem justificativa do limiar.
**Contraexemplo:** 100% dos tipos cobertos, mas apenas um exemplo trivial por tipo.
**Impacto:** aparência de cobertura sem representatividade.
**Regra corretiva proposta:** limiares devem ser justificados por risco, finalidade e diversidade de cenários; ausência de limiar aprovado impede alegação de suficiência.
**Fechamento:** cobertura e justificativa são pré-registradas e apresentadas separadamente.

### A148-23 — “Não refutado” depende de controles aplicáveis não enumerados
**Problema:** seção 16 exige controles aplicáveis aprovados e cobertura mínima, mas não define catálogo fechado nem como lidar com controle inaplicável.
**Contraexemplo:** avaliador exclui um controle difícil como “não aplicável” depois de ver o resultado.
**Impacto:** conclusão favorável por seleção de controles.
**Regra corretiva proposta:** pré-registrar catálogo, justificativa de aplicabilidade, responsável e efeito de cada exclusão; controles desconhecidos não podem ser descartados.
**Fechamento:** cada controle tem estado, justificativa e efeito no rótulo final.

### A148-24 — Qualificação obrigatória pode ser perdida em exportação e comunicação
**Problema:** a regra exige rótulo completo em exportação, mas não define mecanismos para impedir truncamento, extração ou exibição parcial.
**Contraexemplo:** painel mostra apenas “NÃO REFUTADO”, ocultando “no cenário especificado”.
**Impacto:** usuários interpretam resultado contextual como selo global.
**Regra corretiva proposta:** definir identificador persistente de escopo e metadados obrigatórios em toda representação; se não houver espaço, exibir alerta de truncamento e link para contexto integral.
**Fechamento:** testes de comunicação e exportação demonstram preservação de qualificadores quando futuramente autorizados.

### A148-25 — Alteração de referência e análise exploratória não definem impacto em resultados anteriores
**Problema:** nova versão exploratória é prevista, mas não há regra de comparação entre referências nem gestão de conclusões conflitantes.
**Contraexemplo:** referência revisada muda CONFIRMADA para DESCONHECIDA; relatório antigo continua circulando sem aviso.
**Impacto:** conclusões desatualizadas permanecem operantes.
**Regra corretiva proposta:** estabelecer cadeia de versões, relação substitui/corrige/suspende, análise de impacto e aviso de conclusão superada, sem apagar histórico.
**Fechamento:** cada revisão de referência aponta quais resultados anteriores são afetados e como devem ser interpretados.

### A148-26 — Escopo de segurança e privacidade dos dados de proveniência está ausente
**Problema:** mapa de pessoas, credenciais, infraestrutura e acessos pode expor dados pessoais, segredos ou informações sensíveis.
**Contraexemplo:** registro de linhagem armazena nomes, credenciais ou detalhes de segurança desnecessários.
**Impacto:** o próprio protocolo cria risco de exposição.
**Regra corretiva proposta:** minimização, pseudonimização, controle de acesso, retenção, segregação de segredos e registro de finalidade; evidência de auditoria sem divulgar segredo.
**Fechamento:** modelo de dados identifica campos sensíveis, controles e justificativas de retenção.

### A148-27 — Modelo não define ameaça de manipulação adversarial dos registros
**Problema:** integridade por hash não trata autoria falsa, omissão deliberada, adulteração antes do hash ou comprometimento da origem.
**Contraexemplo:** evidência é alterada antes de ser incorporada ao repositório e recebe hash válido.
**Impacto:** integridade técnica confundida com autenticidade.
**Regra corretiva proposta:** separar autenticidade, integridade, proveniência e veracidade; declarar controles de assinatura, cadeia de custódia, confiança e limites.
**Fechamento:** nenhuma propriedade é inferida apenas do hash; ameaças e controles são explicitados.

### A148-28 — Critérios N2/N3 não estão definidos como portões verificáveis
**Problema:** os cadernos citam N2 e N3, mas o Caderno 147 não apresenta critérios completos, evidências exigidas, autoridade decisória e condições de retorno.
**Contraexemplo:** uma equipe considera especificação suficientemente detalhada para N3; outra exige fechamento de toda pendência normativa.
**Impacto:** transição de maturidade subjetiva.
**Regra corretiva proposta:** criar matriz de maturidade com critérios necessários, evidências verificáveis, pendências bloqueantes, decisão humana e possibilidade de rebaixamento. N3 não deve significar aprovação ou segurança.
**Fechamento:** critérios de cada nível são explícitos e aplicados sem autoaprovação do sistema.

## 5. Matriz de reavaliação dos 35 achados A146

A classificação abaixo mede o estado documental observado na candidata 147.1, não o funcionamento de qualquer implementação.

| Achado | Avaliação adversarial | Estado |
|---|---|---|
| A146-01 | Namespace e identidade composta existem; relações n-árias ainda não tratadas. | Parcialmente endereçado |
| A146-02 | Linhagem de identidade existe; limiar de continuidade e cardinalidade de mapeamento faltam. | Parcialmente endereçado |
| A146-03 | Direção da aresta é inequívoca no modelo binário. | Endereçado textualmente |
| A146-04 | Ciclos e terminação foram abordados; ciclo ativo e limite de recursos faltam. | Parcialmente endereçado |
| A146-05 | Composição exige condições compatíveis; satisfatibilidade conjunta não foi definida. | Parcialmente endereçado |
| A146-06 | Condições são preservadas; interação lógica entre predicados não está especificada. | Parcialmente endereçado |
| A146-07 | Quatro tempos são separados; incerteza e ordenação parcial faltam. | Parcialmente endereçado |
| A146-08 | Relação e evidência são separadas; multiplicidade de instâncias precisa de regra. | Parcialmente endereçado |
| A146-09 | Original e transformação são preservados; autenticidade da origem não é garantida. | Parcialmente endereçado |
| A146-10 | Completude é qualificada por universo; critérios de cobertura suficiente faltam. | Parcialmente endereçado |
| A146-11 | Congelamento e contaminação estão descritos; prova de não exposição não está resolvida. | Parcialmente endereçado |
| A146-12 | Mapa de dependências é amplo; proveniência opaca permanece sem estado próprio. | Parcialmente endereçado |
| A146-13 | Linhagem é unidade de independência; dependência parcial entre raízes requer modelagem. | Parcialmente endereçado |
| A146-14 | Proveniência transitiva é exigida; origem desconhecida e ciclos de proveniência precisam de regra. | Parcialmente endereçado |
| A146-15 | Cobertura por classe é mencionada; limiares e suficiência ainda não são demonstráveis. | Parcialmente endereçado |
| A146-16 | Denominadores são congelados; correção legítima posterior exige análise versionada. | Parcialmente endereçado |
| A146-17 | Agregações prévias são exigidas; regra de consolidação de conflitos ainda é insuficiente. | Parcialmente endereçado |
| A146-18 | Denominador zero não vira zero; outros estados de indefinição precisam de regra uniforme. | Endereçado textualmente |
| A146-19 | Observações e dissenso são preservados; contradição interna de uma fonte não está resolvida. | Parcialmente endereçado |
| A146-20 | Alterações geram versão e justificativa; impacto em resultados anteriores precisa de regra. | Parcialmente endereçado |
| A146-21 | Matriz de obrigações foi introduzida; conflito entre promessa, contrato e capacidade permanece. | Parcialmente endereçado |
| A146-22 | Silêncio e falha são separados; falha de observabilidade ainda precisa de efeito por cenário. | Parcialmente endereçado |
| A146-23 | Snapshot e tempos estão descritos; consistência distribuída não possui critério verificável. | Parcialmente endereçado |
| A146-24 | Fronteira externa é explícita; relação entre fronteiras e projeções requer maior formalização. | Endereçado textualmente |
| A146-25 | Campos de proveniência são enumerados; privacidade e autenticidade ainda não estão cobertas. | Parcialmente endereçado |
| A146-26 | Limite do hash está corretamente declarado. | Endereçado textualmente |
| A146-27 | Revogação e invalidação são versionadas; impacto e propagação de correções faltam. | Parcialmente endereçado |
| A146-28 | Adjudicação e dissenso são previstos; competência, conflitos e viés concentrado requerem critérios. | Parcialmente endereçado |
| A146-29 | Mudança de escopo exige nova versão; compatibilidade semântica entre versões falta. | Parcialmente endereçado |
| A146-30 | Parada e desvios são rastreados; limites operacionais e truncamento não foram definidos. | Parcialmente endereçado |
| A146-31 | Cobertura multidimensional foi descrita; suficiência e representatividade não foram estabelecidas. | Parcialmente endereçado |
| A146-32 | Repetição, reprodução, replicação e validação são distinguidas. | Endereçado textualmente |
| A146-33 | Taxonomia versionada e não classificado existem; migração e compatibilidade entre tipos faltam. | Parcialmente endereçado |
| A146-34 | Causalidade é separada da conectividade. | Endereçado textualmente |
| A146-35 | Conclusões são qualificadas e selo global proibido; preservação em todas as interfaces falta. | Parcialmente endereçado |

**Síntese da matriz:** nenhum achado é declarado operacionalmente fechado. Os itens classificados como “endereçado textualmente” têm redação direta na candidata, mas ainda dependem de verificação em fixture e de contexto de aplicação. A maioria permanece parcial por falta de critérios determinísticos ou de prova de observabilidade.

## 6. Dependências entre os novos achados

Os achados não são independentes. Resolver um isoladamente pode deixar o problema intacto:
- A148-01 a A148-06 afetam identidade, semântica e composição do grafo.
- A148-07 a A148-09 afetam cobertura e validade temporal.
- A148-10 a A148-14 afetam multiplicidade, proveniência e independência do oráculo.
- A148-15 a A148-18 afetam estados, refutação e consolidação.
- A148-19 e A148-20 afetam a definição do objeto efetivamente avaliado.
- A148-21 a A148-24 afetam métricas, suficiência e comunicação dos resultados.
- A148-25 a A148-27 afetam governança, privacidade e confiança na evidência.
- A148-28 afeta a própria transição de maturidade.

Uma correção que altere identidade, taxonomia, escopo, estado ou denominador pode exigir reavaliar os demais itens. A matriz de dependências deverá acompanhar qualquer revisão futura.

## 7. Decisões normativas que não devem ser automatizadas

As seguintes escolhas exigem decisão expressa do autor, após apresentação de alternativas e consequências:
1. Se o protocolo aceitará apenas relações binárias ou também relações n-árias.
2. Qual nível de incerteza de identidade será tolerado antes de bloquear correspondência.
3. Quais classes de dependência podem ser compostas transitivamente.
4. Qual modelo temporal/consistência será obrigatório para cada classe de cenário.
5. Qual evidência mínima autoriza classificar uma relação como REFUTADA.
6. Quais critérios de independência são suficientes para a finalidade do protocolo.
7. Quais níveis de cobertura são necessários para cada alegação.
8. Qual estrutura de adjudicação é proporcional ao risco e ao custo.
9. Quais dados de proveniência devem ser minimizados ou protegidos.
10. Quais critérios verificáveis distinguem N2 de N3.

GPT-6 não deve escolher essas políticas em nome do autor nem transformar uma preferência técnica em decisão normativa implícita.

## 8. Plano de correção documental proposto

A próxima revisão deve trabalhar por blocos, sem criar fixture:
- **Bloco A — Semântica do grafo:** A148-01 a A148-07.
- **Bloco B — Tempo e observação:** A148-08 e A148-09.
- **Bloco C — Proveniência e oráculo:** A148-10 a A148-14.
- **Bloco D — Estados e consolidação:** A148-15 a A148-18.
- **Bloco E — Contrato e avaliação:** A148-19 a A148-24.
- **Bloco F — Governança e maturidade:** A148-25 a A148-28.

Cada correção deverá conter: texto anterior, texto substitutivo ou aditivo, justificativa, contraexemplo resolvido, risco residual, critério de fechamento e dependências. A correção textual não deverá ser apresentada como validação funcional.

## 9. Estado factual e decisão de prontidão

- O Caderno 147 foi recuperado do repositório e seu conteúdo integral foi examinado nesta revisão.
- Foram identificados 28 novos achados documentais A148-01 a A148-28.
- Os 35 achados A146 foram reavaliados individualmente em matriz.
- Não houve criação de fixture, código, teste, simulação, benchmark ou experimento.
- Não houve inspeção de implementação.
- Nenhuma propriedade de sistema real foi demonstrada.
- Não houve auditoria independente externa.
- P143-01 permanece **N2 — candidato documental em revisão**.
- P143-01 não é declarado N3, aprovado ou pronto para fixture.
- Fórmulas 001–122 e Cadernos 001–147 permanecem preservados; este caderno é aditivo e não os substitui.

## 10. Próxima etapa

**Caderno Técnico Experimental 149 — Correção documental controlada dos achados A148-01 a A148-28, com decisões normativas pendentes explicitamente separadas.**

A etapa 149 deverá começar pelo Bloco A, porque identidade, tipos de relação, direção, condições e composição determinam a semântica sobre a qual os demais blocos dependem. Não deverá resolver decisões normativas por inferência. Nenhum fixture ou teste será criado sem autorização expressa do autor.

**Princípio de encerramento:** uma especificação mais detalhada reduz ambiguidades, mas não demonstra que um mecanismo a cumpre. Maturidade documental, implementação, execução, reprodução e validação permanecem estados distintos.
