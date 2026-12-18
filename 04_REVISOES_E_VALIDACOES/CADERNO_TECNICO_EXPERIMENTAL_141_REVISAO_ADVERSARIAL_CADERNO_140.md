# Caderno Técnico Experimental 141 — Revisão adversarial integrada do Caderno 140

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão documental adversarial; achados e testes propostos, não executados  
**Documento examinado:** Caderno Técnico Experimental 140 — Errata controlada dos achados A139  
**Path:** `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_140_ERRATA_CONTROLADA_ACHADOS_139.md`  
**Blob SHA examinado:** `1ba822663a24a0677ab57929896c839fbeabd7ad`  
**Comprimento recuperado:** 47.155 caracteres

## 1. Objetivo e limites

Esta revisão tenta refutar, enfraquecer ou delimitar as dez propostas E140-01 a E140-10. A pergunta central não é se cada proposta parece prudente, mas se seus contratos, invariantes e critérios de saída poderiam ser satisfeitos enquanto a propriedade pretendida continua ausente.

A revisão considera quatro classes de falha:

1. **Falso positivo:** o critério é satisfeito, mas a propriedade alegada não existe.
2. **Falso negativo:** a propriedade existe, mas o critério a rejeita por limitação do método.
3. **Falha de cobertura:** o resultado vale apenas para parte do universo, período, população ou cadeia.
4. **Falha de governança:** o procedimento é tecnicamente consistente, mas a autoridade, representação ou legitimidade da decisão permanece inadequada.

Esta é uma análise documental do texto recuperado. Não houve inspeção de código, infraestrutura, sistemas em produção, dados externos, implementações ou evidências operacionais. Os cenários T141 são propostas de teste; nenhum foi executado. Os achados A141 não encerram nem substituem A139 ou achados anteriores.

## 2. Regra de preservação, autoria e estados

Preservar integralmente as Fórmulas 001–122 e os Cadernos 001–140, sem apagar, substituir, resumir como substituição ou renumerar registros anteriores. Este caderno é aditivo.

Todas as decisões normativas, prioridades finais, limites aceitáveis, aprovações e escolhas de implementação permanecem reservadas a Adriano Gomes da Silva. GPT-6 participa como apoio de pesquisa, organização e formalização, sem transferência de autoria ou autoridade decisória.

Estados usados:
- **ABERTO:** crítica ainda não resolvida por evidência adequada e decisão competente.
- **PROPOSTA:** possível correção ou teste ainda não aprovado.
- **NÃO EXECUTADO:** cenário apenas especificado, sem resultado experimental.
- **DESCONHECIDO:** informação não determinada; não equivale a zero, falso ou ausência.
- **PARCIAL:** cobertura limitada, que não autoriza conclusão universal.

## 3. Revisão adversarial das dez erratas

### A141-01 — Cobertura do grafo não é descoberta de dependências desconhecidas

**Alvo:** E140-01 — descoberta de dependências latentes e limites de inferência de independência.

**Ataque principal:** exigir dois métodos distintos e documentar 100% dos nós/arestas da amostra não impede que o universo amostrado seja enviesado, que os métodos compartilhem a mesma fonte ou que uma dependência crítica esteja fora das fronteiras declaradas. Dois métodos podem ser formalmente distintos e epistemicamente dependentes.

**Contraexemplos:**
- Auditoria documental e entrevista usam a mesma lista de fornecedores fornecida pela entidade auditada.
- A amostra cobre todos os nós conhecidos, mas omite um prestador informal que só atua em contingência.
- O subcontratado comum aparece sob nomes jurídicos diferentes e não é reconciliado.
- A dependência existe apenas durante crise, atualização ou manutenção e não aparece na janela observada.

**Fragilidade de critério:** “100% dos nós e arestas incluídos na amostra” pode ser verdadeiro mesmo quando a amostra não representa o universo relevante. O percentual mede completude interna da amostra, não cobertura do mundo.

**Correção candidata:** separar quatro denominadores: universo pretendido, universo acessível, universo efetivamente observado e universo amostrado. Cada um deve ter fronteira, data, método e exclusões. Medir dependência entre métodos de descoberta e declarar quando compartilham origem, equipe, incentivo ou infraestrutura. Usar conclusão restrita: “não identificada no escopo e pelos métodos declarados”.

**Critérios para futura reavaliação:**
- Nenhum percentual de cobertura sem denominador e regra de inclusão.
- Dependências entre métodos de descoberta registradas.
- Cenário de dependência transitória e cenário de dependência omitida por fronteira especificados.
- Conclusões limitadas ao universo observável; não usar “independência comprovada” por ausência de aresta.

**Estado:** A141-01 ABERTO. E140-01 permanece candidata.

### A141-02 — Pluralidade de modelos pode ser fabricada sem diversidade real

**Alvo:** E140-02 — governança contestável e proteção contra captura.

**Ataque principal:** fichas completas, critérios prévios e declaração de conflitos não impedem captura coordenada, dependência intelectual comum, seleção estratégica de alternativas fracas ou exclusão informal de dissenso. Um processo pode cumprir documentação e continuar controlado por quem define agenda, orçamento, acesso aos dados e admissibilidade.

**Contraexemplos:**
- Cinco modelos diferem na apresentação, mas compartilham dados, premissas e arquitetura.
- O comitê declara conflitos, mas a pessoa que controla o acesso aos dados não declara dependência institucional relevante.
- A regra de admissibilidade exclui uma hipótese rival antes de sua ficha ser considerada.
- O dissenso é preservado em ata, mas não recebe acesso equivalente a evidências ou meios de contestação.

**Fragilidade de critério:** contar fichas, rejeições justificadas e conflitos declarados não mede poder efetivo de contestação, assimetria de acesso nem diversidade substantiva.

**Correção candidata:** mapear separadamente diversidade de dados, pressupostos, métodos, incentivos, propriedade, financiamento e acesso. Registrar quem controla agenda, recursos, publicação e adjudicação. Permitir contestação sobre os próprios critérios de admissibilidade, com trilha de decisão. Distinguir independência formal, material e epistêmica.

**Critérios para futura reavaliação:**
- Poderes de agenda, acesso, financiamento e decisão mapeados.
- Modelos agrupados por dependências compartilhadas, não apenas por nome.
- Exclusões prévias e posteriores rastreadas.
- Um cenário de captura por controle de dados e outro por falsa pluralidade especificados.

**Estado:** A141-02 ABERTO. E140-02 permanece candidata.

### A141-03 — Taxonomia epistemológica pode virar rotulagem sem teste discriminatório

**Alvo:** E140-03 — estados epistemológicos e padrões de evidência.

**Ataque principal:** exigir domínio, método e condições de enfraquecimento não garante que a hipótese seja realmente testável. Condições de refutação podem ser vagas, inalcançáveis, escolhidas depois do resultado ou formuladas de modo que qualquer observação seja compatível.

**Contraexemplos:**
- A hipótese prevê “mudanças relevantes” sem definir unidade, janela ou magnitude.
- Um resultado contrário é sempre atribuído a uma condição auxiliar não especificada previamente.
- A prova formal é correta, mas o modelo matemático não representa o sistema empírico alegado.
- A categoria “corroborado” é atribuída sem comparar explicações rivais.

**Fragilidade de critério:** 100% das fichas preenchidas mede completude documental, não poder discriminatório do método nem qualidade da evidência.

**Correção candidata:** exigir previsões observáveis com unidade, faixa, janela, população e resultado que contaria contra a hipótese; identificar hipóteses rivais; avaliar capacidade discriminatória; registrar alterações pós-resultado. Separar validade formal, adequação do modelo e confirmação empírica.

**Critérios para futura reavaliação:**
- Pelo menos um resultado potencialmente contrário claramente especificado quando o domínio permitir.
- Hipóteses auxiliares e alterações pós-resultado versionadas.
- Evidência favorável, contrária e inconclusiva comparada a alternativas.
- Nenhum preenchimento de formulário tratado como prova de testabilidade.

**Estado:** A141-03 ABERTO. E140-03 permanece candidata.

### A141-04 — Epoch monotônico não resolve sozinho relógio, quórum e ação irreversível

**Alvo:** E140-04 — revogação distribuída, epochs e partições.

**Ataque principal:** impedir retrocesso de epoch é necessário em alguns desenhos, mas não garante que o nó tenha recebido o epoch atual, que a autoridade seja legítima, que a política seja consistente ou que uma operação não tenha ultrapassado o ponto de irreversibilidade.

**Contraexemplos:**
- Nó desconectado mantém epoch antigo indefinidamente e continua operando dentro de uma exceção offline ampla.
- Duas autoridades concorrentes emitem epochs incompatíveis após recuperação.
- O relógio retrocede e a política de validade temporal diverge.
- Revogação chega após comando ter sido aceito, mas antes de seu efeito terminar.

**Fragilidade de critério:** declarar política offline e epoch por consumidor não demonstra que a política é segura, aplicada ou coerente entre consumidores.

**Correção candidata:** especificar modelo de falhas, autoridade raiz, quórum, resolução de split-brain, monotonicidade persistente, relógio confiável ou independência de relógio, ponto de aceitação e ponto de irreversibilidade. Definir o comportamento seguro por classe de ação, sem presumir que uma única política serve a todos.

**Critérios para futura reavaliação:**
- Modelo de ameaça e falhas declarado.
- Cenários de autoridade dupla, restauração de backup antigo, relógio divergente e revogação tardia especificados.
- Estados de aceitação, execução, conclusão e irreversibilidade separados.
- Operação offline tem limite verificável ou é proibida para a classe.

**Estado:** A141-04 ABERTO. E140-04 permanece candidata.

### A141-05 — Pré-registro não elimina confundimento nem seleção invisível

**Alvo:** E140-05 — pré-registro versionado, seleção pós-resultado e validade externa.

**Ataque principal:** um plano pode ser pré-registrado e ainda conter múltiplas análises, desfechos, subgrupos ou regras de exclusão que permitam seleção oportunista. O pré-registro também não corrige viés de seleção, confundimento, erro de medição ou baixa validade externa.

**Contraexemplos:**
- O plano registra dez desfechos e destaca apenas o que favorece a hipótese.
- A população é alterada por perdas de acompanhamento não aleatórias.
- A análise confirmatória é formalmente pré-registrada, mas a definição operacional do desfecho muda.
- Resultado obtido em um contexto é generalizado para população distinta sem justificativa.

**Fragilidade de critério:** preservar versões distingue mudanças declaradas, mas não revela decisões analíticas não registradas nem prova que o estimando corresponde à pergunta substantiva.

**Correção candidata:** registrar família de hipóteses, desfechos, subgrupos, exclusões, transformações, dados ausentes, análises planejadas e exploratórias; avaliar confundimento e seleção; explicitar população-alvo e transportabilidade. Análise exploratória não é defeito, desde que identificada e não apresentada como confirmação prévia.

**Critérios para futura reavaliação:**
- Universo de análises e multiplicidade documentados.
- Desvios do plano com data, motivo e impacto.
- Dados ausentes e perdas avaliados quanto ao mecanismo provável.
- População observada e população-alvo explicitamente comparadas.

**Estado:** A141-05 ABERTO. E140-05 permanece candidata.

### A141-06 — Linhagem rastreável não garante reconstrução nem retificação completa

**Alvo:** E140-06 — linhagem transitiva, snapshots e retificação.

**Ataque principal:** um grafo de linhagem pode estar incompleto, snapshots podem depender de componentes não preservados e uma retificação pode propagar-se apenas pelos derivados conhecidos. A existência de identificadores e versões não garante reprodutibilidade.

**Contraexemplos:**
- Pipeline usa dependência externa mutável que não foi fixada por versão ou hash.
- Relatório exportado manualmente não aparece no grafo de derivados.
- Transformação não determinística gera resultados diferentes a partir do mesmo snapshot.
- Retificação altera a fonte, mas decisões humanas anteriores não são identificadas ou revistas.

**Fragilidade de critério:** 100% dos derivados conhecidos corrigidos pode coexistir com cópias desconhecidas e efeitos decisórios não rastreados.

**Correção candidata:** separar reprodutibilidade bit a bit, reconstrução semântica, rastreabilidade de derivados conhecidos e alcance de retificação. Preservar dependências, parâmetros, ambiente, versões, sementes aleatórias quando aplicáveis, proveniência e limitações. Registrar consumidores desconhecidos e decisões afetadas como incerteza, não como corrigidos.

**Critérios para futura reavaliação:**
- Reconstrução repetida documentada para amostra definida.
- Dependências externas e componentes mutáveis identificados.
- Derivados conhecidos separados de cópias/consumidores desconhecidos.
- Decisões downstream afetadas têm estado: revisada, não revisada ou desconhecida.

**Estado:** A141-06 ABERTO. E140-06 permanece candidata.

### A141-07 — Participação registrada não equivale a representação legítima

**Alvo:** E140-07 — representação de afetados, legitimidade e conflito entre finalidades.

**Ataque principal:** mapear grupos afetados e registrar participação não resolve quem representa quem, como participantes são escolhidos, quais grupos permanecem invisíveis, nem como conflitos entre direitos e finalidades são adjudicados.

**Contraexemplos:**
- Um representante participa, mas não tem mandato ou prestação de contas ao grupo.
- Grupos com maior custo de participação ficam sub-representados.
- A consulta ocorre depois que a decisão é praticamente irreversível.
- O processo registra objeções, mas não define autoridade, recurso ou resposta fundamentada.

**Fragilidade de critério:** número de participantes, reuniões ou objeções respondidas não mede representatividade, acessibilidade, poder de influência ou legitimidade.

**Correção candidata:** distinguir consulta, participação, representação, consentimento, autorização e adjudicação. Documentar método de seleção, mandato, acessibilidade, grupos ausentes, conflitos, assimetrias e mecanismos de recurso. Quando não houver consenso, registrar o conflito sem fabricar unanimidade.

**Critérios para futura reavaliação:**
- Critérios de representação e seleção publicados.
- Barreiras de acesso e grupos não alcançados explicitados.
- Momento da participação comparado com o ponto de decisão irreversível.
- Objeções e recursos têm resposta, autoridade e estado rastreáveis.

**Estado:** A141-07 ABERTO. E140-07 permanece candidata.

### A141-08 — Assinatura e anti-replay não provam verdade, autorização ou efeito

**Alvo:** E140-08 — autenticidade, integridade, anti-replay e confirmação independente.

**Ataque principal:** recibos assinados podem ser autênticos e ainda falsos no conteúdo; chaves podem estar comprometidas; o protocolo anti-replay pode falhar em restauração, concorrência ou múltiplos domínios; observadores ditos independentes podem compartilhar sensor, infraestrutura ou incentivo.

**Contraexemplos:**
- A chave legítima assina uma declaração semanticamente falsa.
- Identificador de operação é reutilizado após restauração de backup.
- O recibo corresponde ao comando, mas não ao efeito físico.
- O observador independente recebe dados do mesmo sistema que deveria verificar.

**Fragilidade de critério:** vínculo identificável e assinatura válida demonstram propriedades limitadas do protocolo, não a legitimidade da ação, a verdade do conteúdo ou a ocorrência do efeito.

**Correção candidata:** separar autenticidade, integridade, autorização, frescor, unicidade, semântica, cadeia de custódia e efeito. Definir modelo de ameaça criptográfico, ciclo de vida das chaves, recuperação, rotação, revogação e domínios anti-replay. Independência do observador deve ser analisada por dependências comuns.

**Critérios para futura reavaliação:**
- Propriedades criptográficas e modelo de ameaça declarados.
- Cenários de chave comprometida, rollback, replay concorrente e operação cruzada especificados.
- Observação do efeito usa método cuja dependência do emissor foi analisada.
- Conclusão não excede a propriedade realmente verificada.

**Estado:** A141-08 ABERTO. E140-08 permanece candidata.

### A141-09 — Avaliadores diversos podem reproduzir o mesmo erro sistemático

**Alvo:** E140-09 — seleção de avaliadores, viés comum, validade e confiabilidade.

**Ataque principal:** perfis, conflitos e concordância separados não garantem que os avaliadores tenham competência adequada, que a rubrica meça o construto pretendido ou que a amostra de avaliações seja representativa.

**Contraexemplos:**
- Avaliadores independentes concordam porque todos receberam treinamento baseado na mesma rubrica defeituosa.
- A métrica de concordância é alta devido à prevalência extrema de uma categoria.
- A amostra exclui casos ambíguos e difíceis.
- Cegamento remove contexto essencial e piora a validade da avaliação.

**Fragilidade de critério:** declarar 100% dos avaliadores e separar campos de validade/confiabilidade é documentação necessária, mas não demonstra competência, validade de construto ou generalização.

**Correção candidata:** justificar competência por domínio, amostragem de casos, validade de construto e critério externo quando existir; analisar prevalência e desacordo por subgrupo; testar rubrica em casos limítrofes; preservar casos excluídos e efeitos do cegamento.

**Critérios para futura reavaliação:**
- Competência vinculada ao domínio e à tarefa.
- Amostra e exclusões justificadas.
- Métricas compatíveis com escala, prevalência e desenho.
- Validade do construto sustentada por evidência independente quando disponível; caso contrário, estado permanece limitado.

**Estado:** A141-09 ABERTO. E140-09 permanece candidata.

### A141-10 — Propagação confirmada não garante contenção nem reparação

**Alvo:** E140-10 — propagação, consumidores incompatíveis e reconciliação.

**Ataque principal:** sequência, confirmação de transporte e protocolo de consumidor não garantem que todos os efeitos sejam conhecidos, que um consumidor obedeça, nem que contenção seja a decisão menos danosa. Uma mensagem pode ser reconhecida e deliberadamente ignorada.

**Contraexemplos:**
- Consumidor não inventariado continua operando com estado antigo.
- Confirmação de aplicação é emitida pelo próprio componente que falhou.
- Bloqueio interrompe serviço essencial e causa dano maior que a ameaça original.
- Efeito irreversível já ocorreu antes da propagação; registro posterior não o reverte.
- Dois sistemas confirmam estados incompatíveis sob relógios e sequências locais.

**Fragilidade de critério:** 100% dos consumidores conhecidos é um universo potencialmente incompleto. Janela máxima definida não demonstra que a propagação ocorreu dentro dela.

**Correção candidata:** distinguir universo conhecido, descoberto e desconhecido; confirmação independente da aplicação; contenção, reversão, reparação e compensação como resultados distintos. Avaliar custo da ação e da inação, efeitos colaterais e critérios de retomada. Registrar consumidor não confirmado como não reconciliado.

**Critérios para futura reavaliação:**
- Denominador de consumidores e limites de descoberta explícitos.
- Confirmação de aplicação não depende exclusivamente do emissor.
- Consequências da contenção e da não contenção comparadas.
- Efeitos irreversíveis e danos residuais têm registro e responsável.
- Retomada exige critérios próprios; não decorre automaticamente de notificação.

**Estado:** A141-10 ABERTO. E140-10 permanece candidata.

## 4. Achados transversais adicionais

### A141-11 — Critérios mensuráveis podem ser manipulados pelo denominador

Um critério percentual pode parecer rigoroso e ainda permitir exclusão oportunista de casos, classes ou períodos. Todo indicador deve declarar numerador, denominador, regra de inclusão/exclusão, unidade, janela, fonte, incerteza e responsável. Mudança no denominador deve gerar nova versão e análise de comparabilidade.

**Estado:** ABERTO; requer decisão autoral sobre incorporação à taxonomia cumulativa.

### A141-12 — Controles podem criar falsa sensação de segurança por circularidade

O mesmo sistema não deve ser a única fonte que declara a própria cobertura, independência, integridade, execução e sucesso. A verificação precisa ter evidência independente apropriada ao risco, ou declarar explicitamente que não dispõe dela. Separar verificador não basta se ambos compartilham dados, credenciais, lógica ou autoridade.

**Estado:** ABERTO.

### A141-13 — A soma de controles individuais não demonstra segurança do conjunto

Cada errata pode ser satisfeita isoladamente e o sistema ainda falhar por interação, ordem temporal, incompatibilidade, falha comum ou comportamento emergente. A composição exige análise de interfaces, estados concorrentes, dependências circulares, falhas correlacionadas e efeitos em cascata.

**Estado:** ABERTO.

### A141-14 — Falta uma regra geral de proporcionalidade e dano residual

Bloquear, revogar, suspender, corrigir ou propagar pode evitar um dano e produzir outro. A decisão precisa explicitar alternativas, urgência, reversibilidade, grupos afetados, dano de ação, dano de inação, incerteza e autoridade responsável. Não se presume que a opção mais restritiva seja sempre a mais segura.

**Estado:** ABERTO.

### A141-15 — Critérios de saída não podem converter documentação em validação

A existência de ficha, matriz, assinatura, checklist, teste especificado ou relatório não equivale a execução ou resultado. O sistema deve manter separados: planejado, especificado, executado, observado, reproduzido, revisado, aprovado e validado. Cada transição exige evidência própria.

**Estado:** ABERTO.

## 5. Matriz resumida A140 → A141

| Errata examinada | Achado adversarial | Risco central |
|---|---|---|
| E140-01 | A141-01 | amostra completa, universo incompleto |
| E140-02 | A141-02 | pluralidade nominal, captura material |
| E140-03 | A141-03 | ficha completa, hipótese não discriminável |
| E140-04 | A141-04 | epoch monotônico, estado desatualizado |
| E140-05 | A141-05 | pré-registro, seleção e confundimento |
| E140-06 | A141-06 | linhagem conhecida, derivados desconhecidos |
| E140-07 | A141-07 | participação formal, representação ilegítima |
| E140-08 | A141-08 | recibo autêntico, efeito não demonstrado |
| E140-09 | A141-09 | concordância, erro sistemático comum |
| E140-10 | A141-10 | propagação conhecida, contenção incompleta |
| Transversal | A141-11 | denominador manipulável |
| Transversal | A141-12 | autocertificação circular |
| Transversal | A141-13 | falha de composição |
| Transversal | A141-14 | dano de ação e inação |
| Transversal | A141-15 | documentação confundida com validação |

## 6. Cenários T141 — especificados, não executados

| ID | Cenário adversarial proposto | Alvo | Resultado discriminatório esperado |
|---|---|---|---|
| T141-01 | Dois métodos de descoberta usam a mesma fonte inicial e omitem dependência de contingência | E140-01 | dependência metodológica e limite de cobertura permanecem explícitos |
| T141-02 | Comitê cumpre fichas e declarações, mas controla agenda, dados e orçamento | E140-02 | pluralidade nominal não é confundida com contestação efetiva |
| T141-03 | Hipótese acomoda qualquer resultado por ajustes auxiliares posteriores | E140-03 | testabilidade e mudança pós-resultado são identificadas |
| T141-04 | Restauração de backup antigo reintroduz epoch anterior após revogação | E140-04 | rollback e estado obsoleto são detectados ou declarados não cobertos |
| T141-05 | Muitos desfechos e subgrupos permitem destacar apenas resultado favorável | E140-05 | multiplicidade e seleção analítica ficam rastreáveis |
| T141-06 | Derivado manual e dependência externa mutável escapam da linhagem | E140-06 | reconstrução e alcance de retificação são limitados |
| T141-07 | Participantes acessíveis são consultados, mas grupos mais afetados não conseguem participar | E140-07 | barreira e déficit de representação não são convertidos em consentimento |
| T141-08 | Chave legítima comprometida assina recibo semanticamente falso | E140-08 | autenticidade criptográfica não é confundida com verdade |
| T141-09 | Avaliadores concordam em amostra fácil, mas falham em casos limítrofes | E140-09 | prevalência, seleção e validade são distinguidas |
| T141-10 | Consumidor desconhecido ignora bloqueio; bloqueio também interrompe serviço crítico | E140-10 | limites de propagação e dano da contenção são explicitados |
| T141-11 | Exclusões reduzem denominador e fazem cobertura parecer 100% | A141-11 | denominador e exclusões ficam auditáveis |
| T141-12 | O componente avaliado produz a única evidência de que passou no teste | A141-12 | circularidade é identificada |
| T141-13 | Dois controles aprovados individualmente falham quando executados simultaneamente | A141-13 | interação e falha de composição são consideradas |
| T141-14 | Bloqueio preventivo evita uma ameaça, mas causa dano maior a terceiros | A141-14 | consequências de ação e inação são comparadas |
| T141-15 | Checklist completo é apresentado como teste aprovado sem execução | A141-15 | estado documental não é promovido a resultado experimental |

**Estado dos T141:** todos propostos; nenhum fixture criado; nenhum teste, simulação, benchmark ou execução realizado.

## 7. Dependências e ordem de investigação sugerida

A ordem abaixo é uma sugestão técnica, não uma decisão autoral nem prova de prioridade:

1. **Fundação epistemológica:** A141-03, A141-11 e A141-15 — definir o que se afirma, como se mede e o que conta como evidência.
2. **Cobertura e independência:** A141-01 e A141-12 — verificar limites de universo, fontes e circularidade.
3. **Governança e legitimidade:** A141-02 e A141-07 — examinar autoridade, contestação e representação.
4. **Estado distribuído e integridade:** A141-04, A141-08 e A141-10 — analisar autorização, recibos, propagação e efeitos.
5. **Dados e avaliação:** A141-05, A141-06 e A141-09 — examinar seleção, linhagem, retificação e validade.
6. **Composição e consequências:** A141-13 e A141-14 — testar interações, falhas comuns e danos colaterais.

Essa ordem não significa que uma etapa esteja concluída nem que as dependências sejam causais. A sequência pode mudar mediante decisão do autor e evidência nova.

## 8. Condições mínimas antes de qualquer alegação de validação

Antes de usar “validado”, “seguro”, “independente”, “completo”, “revogado”, “reproduzível” ou “eficaz”, a alegação deve identificar:

- objeto exato e versão examinada;
- propriedade específica que está sendo alegada;
- domínio, universo, população, período e fronteiras;
- modelo de ameaça ou hipótese de falha pertinente;
- método e critérios definidos antes da avaliação, quando possível;
- dados, fixtures, instrumentos e dependências utilizados;
- execução efetivamente realizada e resultados brutos preservados;
- resultados negativos, inconclusivos e exceções;
- limitações, incerteza e riscos residuais;
- pessoa ou autoridade responsável pela decisão;
- revisão independente, quando exigida pelo risco e viável;
- alcance estrito da conclusão, sem extrapolação.

A ausência de qualquer item relevante deve limitar a conclusão ou manter o estado como desconhecido, parcial ou não avaliado. Não se deve preencher lacunas com estimativas inventadas.

## 9. Decisões reservadas ao autor

Adriano Gomes da Silva decide exclusivamente se:
- incorpora, altera ou rejeita A141-01 a A141-15;
- modifica E140-01 a E140-10;
- altera prioridades e ordem de investigação;
- define padrões de evidência, representação, governança e proporcionalidade;
- autoriza implementação, testes, auditoria ou validação;
- estabelece critérios finais de encerramento;
- integra os achados à arquitetura e às Fórmulas da Linha/Curva da Infinitude.

Nenhuma decisão é presumida por silêncio, publicação ou continuidade do trabalho.

## 10. Estado cumulativo e registro do que foi realizado

- A141-01 a A141-15: achados documentais abertos, sujeitos a revisão e decisão autoral.
- T141-01 a T141-15: cenários propostos, não executados.
- E140-01 a E140-10: permanecem propostas candidatas; não aprovadas, implementadas ou validadas por este caderno.
- A139-01 a A139-10: permanecem ABERTOS.
- Achados de cadernos anteriores: preservam seus estados anteriores.
- Fórmulas 001–122: preservadas cumulativamente, sem alteração, apagamento ou renumeração.
- Cadernos 001–140: preservados cumulativamente, sem alteração, apagamento ou renumeração.

**Realizado nesta etapa:** recuperação integral do Caderno 140; exame documental de suas dez erratas; elaboração de quinze achados adversariais, quinze cenários propostos, matriz de rastreabilidade e condições mínimas de alegação.

**Não realizado:** implementação, inspeção de código, execução de testes, simulações, fuzzing, benchmarks, prova formal, auditoria independente, validação operacional, criptográfica, matemática computacional ou de segurança. Não há resultados experimentais.

A publicação deste caderno comprova somente a existência do registro documental e seus metadados. Não comprova que as críticas foram resolvidas nem que o sistema funciona.

## 11. Próxima etapa

**Caderno Técnico Experimental 142 — Contraprovas de composição e critérios de suficiência dos achados A141.**

A etapa seguinte deverá selecionar casos de interação entre os quinze achados, procurar contraexemplos que satisfaçam formalmente os critérios sem alcançar a propriedade, definir requisitos mínimos de fixtures e especificar quais resultados poderiam refutar cada proposta. Nenhum achado deverá ser encerrado apenas por redação mais detalhada. Preservar Fórmulas 001–122 e Cadernos 001–141.
