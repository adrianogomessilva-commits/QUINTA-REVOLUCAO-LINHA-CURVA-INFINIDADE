# Caderno Técnico Experimental 150 — Revisão adversarial das correções do Bloco A

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; achados e critérios propostos, não execução experimental  
**Base primária:** Caderno 149, versão candidata P143-01-SPEC-CANDIDATE-149.1  
**Blob SHA da base recuperada:** `cd6c101f39724cf97384dfba4f24a2b33fc2df89`  
**Escopo:** correções propostas para A148-01 a A148-07  
**Estado:** revisão documental; decisões normativas reservadas ao autor

## 1. Objetivo e pergunta adversarial

Este caderno examina se as correções textuais do Caderno 149 resistem a contraexemplos. A pergunta não é se o texto ficou mais completo, mas se as regras propostas distinguem casos que não podem receber o mesmo resultado, preservam informação relevante e impedem conclusões mais fortes do que as evidências permitem.

A revisão procura:
- contraexemplos internos a cada uma das sete correções;
- ambiguidades que reaparecem sob outra terminologia;
- interações entre relações, identidade, taxonomia, condições, ciclos e limites de execução;
- critérios verificáveis para uma futura revisão documental;
- decisões que não podem ser tomadas pelo assistente em nome do autor.

A análise está limitada ao conteúdo do Caderno 149 recuperado nesta sessão. Não equivale a auditoria integral do repositório ou da arquitetura.

## 2. Base recuperada e limites de evidência

O Caderno 149 foi recuperado do caminho `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_149_CORRECAO_CONTROLADA_BLOCO_A.md`. O conteúdo recuperado tinha 19.438 caracteres e blob SHA `cd6c101f39724cf97384dfba4f24a2b33fc2df89`.

A revisão confirma que o Caderno 149:
1. propõe relação tipada com participantes, papéis, cardinalidade e projeção;
2. separa asserção de identidade do identificador do nó;
3. admite vínculos de correspondência 1:1, 1:N, N:1 e N:M;
4. exige taxonomia identificada e semanticamente versionada;
5. exige compatibilidade conjunta para composição;
6. separa ciclo estrutural, temporalmente compatível, condicionalmente ativo e indeterminado;
7. exige qualificação de orçamento, interrupção, truncamento e parcialidade.

**Limites:** não foram criados fixtures; não foi escrito, alterado ou inspecionado código de implementação; não foram executados testes, simulações, benchmarks ou experimentos; não há resultados operacionais observados; não houve auditoria independente externa. Os cenários abaixo são contraexemplos conceituais e requisitos propostos para trabalho futuro.

## 3. Escala de avaliação usada nesta revisão

- **Endereçado textualmente:** existe regra explícita para a lacuna, mas não há demonstração operacional.
- **Parcialmente endereçado:** a regra reduz o risco, mas deixa decisão, definição ou caso-limite relevante em aberto.
- **Aberto:** a correção não define suficientemente o comportamento ou permite interpretações incompatíveis.
- **Interação crítica:** o risco nasce da combinação de duas ou mais correções e não pode ser avaliado isoladamente.

Nenhum rótulo desta escala significa que uma implementação foi aprovada.

## 4. Achados adversariais

### A150-01 — Relação n-ária: conjunção versus disjunção

**Alvo:** Caderno 149, seção 4.  
**Contraexemplo:** uma relação registra que A, B e C participam de uma operação. Em um cenário, os três são necessários conjuntamente; em outro, qualquer um dos três pode satisfazer a relação. A lista de participantes, papéis e cardinalidade pode ser idêntica, mas a semântica é diferente.  
**Risco:** tratar presença na mesma relação como prova de conjunção, ou tratar alternativas como participantes simultâneos.  
**Regra corretiva proposta:** declarar explicitamente o operador semântico entre participantes ou grupos de participantes: conjunto obrigatório, alternativa, condição de quorum, sequência ou outro padrão definido. Não inferir operador a partir da cardinalidade.  
**Critério de fechamento:** exemplos pareados com a mesma lista de participantes, mas semânticas distintas, devem produzir interpretações distintas ou estado indeterminado.

### A150-02 — Papéis repetidos e participantes com múltiplas funções

**Alvo:** seção 4.  
**Contraexemplo:** uma mesma entidade ocupa dois papéis na relação; ou duas entidades ocupam o mesmo papel, com cardinalidade variável. Uma estrutura que associe um único papel a cada node_id não representa o caso sem duplicar ou perder semântica.  
**Risco:** identidade do participante ser confundida com ocorrência do participante em determinado papel.  
**Regra corretiva proposta:** distinguir entidade participante de ocorrência/atribuição de papel. Definir se um participante pode aparecer em múltiplos papéis e se um papel aceita múltiplas ocorrências.  
**Critério de fechamento:** especificar cardinalidade por papel e por ocorrência, inclusive repetição permitida, proibida ou desconhecida.

### A150-03 — Participante opcional, condicional ou substituível

**Alvo:** seção 4.  
**Contraexemplo:** uma relação requer A e B, mas C só participa quando uma condição é verdadeira; ou C pode ser substituído por D sem alterar a relação principal. Uma cardinalidade mínima/máxima global não expressa necessariamente essas regras.  
**Risco:** classificar como inválida uma relação válida com participante condicional, ou aceitar participante opcional como obrigatório.  
**Regra corretiva proposta:** associar cardinalidade e obrigatoriedade ao papel e à condição de participação, com validade temporal e contexto.  
**Critério de fechamento:** demonstrar casos obrigatório, opcional, condicional, substituível e não determinado.

### A150-04 — Projeção binária que preserva arestas, mas destrói a relação

**Alvo:** seção 4.  
**Contraexemplo:** uma relação conjunta A+B→C é projetada em A→C e B→C. O conjunto de arestas resultante não informa se A e B são conjuntamente necessários ou individualmente suficientes.  
**Risco:** projeção formalmente rastreável ser usada por consumidor que interpreta cada aresta como dependência independente.  
**Regra corretiva proposta:** cada projeção deve declarar semântica preservada, semântica perdida, operações permitidas e operações proibidas; consumidores devem receber o qualificador de projeção junto aos dados.  
**Critério de fechamento:** nenhuma consulta ou agregação sobre projeção pode reconstruir uma conclusão mais forte que a relação canônica autoriza.

### A150-05 — Identidade: atributos mutáveis e identidade funcional

**Alvo:** seção 5.  
**Contraexemplo:** uma instalação mantém localização e função, mas troca operador, proprietário, equipamentos e nome; outra mantém nome e operador, mas muda integralmente de função. A lista de evidências possíveis não define quais atributos têm peso identitário em cada classe.  
**Risco:** critérios intuitivos diferentes produzirem correspondências incompatíveis entre analistas.  
**Regra corretiva proposta:** estabelecer perfis de identidade por classe, com atributos discriminantes, atributos mutáveis, eventos de continuidade e eventos de ruptura. Na ausência de perfil aprovado, manter correspondência desconhecida.  
**Critério de fechamento:** casos-limite por classe devem ter justificativa reproduzível e indicar quais evidências poderiam refutar a correspondência.

### A150-06 — Identidade probabilística e falsa precisão

**Alvo:** seção 5.  
**Contraexemplo:** fontes incompletas apontam 0,82 de similaridade entre duas entidades, mas o número deriva de pesos arbitrários ou de atributos correlacionados.  
**Risco:** grau de sustentação ser apresentado como probabilidade objetiva sem calibração, população de referência ou validação.  
**Regra corretiva proposta:** separar confiança qualitativa, pontuação de similaridade e probabilidade calibrada. Só chamar uma medida de probabilidade quando houver modelo, dados de calibração, população-alvo, incerteza e validação apropriados.  
**Critério de fechamento:** todo valor numérico deve ter definição, origem, interpretação e limites; caso contrário, usar estado qualitativo ou desconhecido.

### A150-07 — Divisão e fusão: continuidade não é equivalência

**Alvo:** seções 5 e 6.  
**Contraexemplo:** uma organização divide-se em duas sucessoras. Ambas herdam parte dos ativos, mas nenhuma é integralmente idêntica à organização anterior.  
**Risco:** sucessão ser convertida em equivalência, duplicando séries históricas ou atribuindo integralmente a cada sucessor os atributos da predecessora.  
**Regra corretiva proposta:** separar identidade, linhagem, sucessão, transferência de atributos e equivalência comparativa. Definir regras específicas de conservação e alocação de atributos.  
**Critério de fechamento:** casos de divisão e fusão devem permitir rastrear a origem sem replicar automaticamente totais, capacidades ou responsabilidades.

### A150-08 — Mapeamento N:M e conservação de cobertura

**Alvo:** seção 6.  
**Contraexemplo:** dois nós de origem são mapeados para três destinos, mas um destino recebe vínculos duplicados e outro fica sem evidência suficiente. A mera admissão de N:M não informa como medir cobertura nem se vínculos são exclusivos.  
**Risco:** contagem de vínculos ser confundida com cobertura de entidades ou equivalência semântica.  
**Regra corretiva proposta:** definir denominadores separados para nós de origem, nós de destino, vínculos e unidades semânticas; registrar sobreposição, exclusividade e lacunas.  
**Critério de fechamento:** exemplos de N:M devem mostrar como calcular cobertura sem dupla contagem e sem ocultar entidades não mapeadas.

### A150-09 — Ciclos de linhagem e migrações sucessivas

**Alvo:** seção 6.  
**Contraexemplo:** versão V1 mapeia para V2; V2 é corrigida e mapeada de volta para V1 em uma migração posterior, ou uma fusão seguida de divisão cria um ciclo no grafo de linhagem.  
**Risco:** ciclo de correspondência ser interpretado como identidade circular ou migração sem sentido, embora possa representar histórico de revisão.  
**Regra corretiva proposta:** distinguir grafo de linhagem de versões de grafo de dependência operacional. Definir direção temporal, evento de migração, reversão e correção, sem apagar histórico.  
**Critério de fechamento:** nenhuma regra de ciclo operacional deve ser aplicada automaticamente ao grafo de linhagem.

### A150-10 — Taxonomia: mudança semântica sem mudança nominal

**Alvo:** seção 7.  
**Contraexemplo:** a definição de um tipo é alterada em um documento ou implementação, mas o identificador e o número de versão permanecem iguais.  
**Risco:** falsa compatibilidade e comparações longitudinais inválidas.  
**Regra corretiva proposta:** exigir controle de alteração semântica ligado a artefato imutável ou registro de versão, com histórico de autoria, data, justificativa e impacto. Hash pode apoiar integridade do artefato, mas não prova correção semântica.  
**Critério de fechamento:** deve ser possível recuperar exatamente a definição aplicada em cada resultado histórico.

### A150-11 — Equivalência taxonômica não necessariamente transitiva

**Alvo:** seção 7.  
**Contraexemplo:** tipo A é compatível com ressalvas com B; B com C; mas A é incompatível com C devido a uma distinção que B abstrai.  
**Risco:** composição de mapeamentos de compatibilidade criar equivalência não autorizada.  
**Regra corretiva proposta:** não tratar compatibilidade com ressalvas como relação transitiva por padrão. Toda composição de mapeamentos exige regra explícita e preservação das ressalvas.  
**Critério de fechamento:** exemplos A-B-C devem demonstrar quando a compatibilidade composta é válida, inválida ou desconhecida.

### A150-12 — Migração parcial e tipos depreciados

**Alvo:** seção 7.  
**Contraexemplo:** parte dos registros migra para a nova taxonomia; outros permanecem em tipos antigos depreciados.  
**Risco:** relatório agregado misturar semânticas ou excluir silenciosamente registros não migrados.  
**Regra corretiva proposta:** declarar estado de migração por registro e por conjunto, incluindo não migrado, migrado com ressalva, incompatível e desconhecido.  
**Critério de fechamento:** totais e conclusões devem expor o denominador por estado de migração.

### A150-13 — Condições correlacionadas tratadas como predicados independentes

**Alvo:** seção 8.  
**Contraexemplo:** duas condições parecem compatíveis isoladamente, mas dependem da mesma fonte ou variável latente; ao combiná-las, a hipótese conjunta é contraditória ou não sustentada.  
**Risco:** satisfatibilidade local ser confundida com satisfatibilidade conjunta.  
**Regra corretiva proposta:** registrar dependências entre predicados, variáveis compartilhadas, fontes comuns e restrições de consistência. Não assumir independência.  
**Critério de fechamento:** um caso de correlação e fonte comum deve impedir composição automática quando a dependência não estiver resolvida.

### A150-14 — Variáveis livres, escopo e vinculação

**Alvo:** seção 8.  
**Contraexemplo:** duas condições usam o símbolo “x”, mas em uma ele representa uma pessoa e na outra um período; ou uma variável aparece sem domínio declarado.  
**Risco:** colisão de nomes, captura indevida de variável ou satisfação artificial da condição composta.  
**Regra corretiva proposta:** exigir namespace, tipo, domínio, escopo, vínculo e regra de renomeação de variáveis.  
**Critério de fechamento:** condições compostas devem ser invariantes a renomeação consistente de variáveis e rejeitar variáveis livres não resolvidas.

### A150-15 — Satisfatibilidade não decidível ou limitada pelo orçamento

**Alvo:** seção 8.  
**Contraexemplo:** o mecanismo não consegue determinar se um conjunto complexo de predicados é satisfatível dentro do limite computacional.  
**Risco:** resultado “não determinado” ser convertido por consumidor em “falso”, ou o mecanismo forçar uma resposta aproximada sem qualificador.  
**Regra corretiva proposta:** distinguir refutação demonstrada, satisfação demonstrada, desconhecido por falta de dados, não avaliado, e indeterminado por limite/indecidibilidade. Registrar método e limite da análise.  
**Critério de fechamento:** nenhum timeout, limite ou ausência de prova pode ser reportado como refutação ou confirmação.

### A150-16 — Correlação, conjunção e causalidade

**Alvo:** seção 8.  
**Contraexemplo:** duas relações coexistem no mesmo período e contexto, mas uma não depende da outra; o caminho topológico induz uma leitura causal.  
**Risco:** composição ser interpretada como causalidade apesar da ressalva textual contra essa inferência.  
**Regra corretiva proposta:** separar tipo de relação, modalidade lógica, dependência funcional e causalidade. Exigir evidência e critério próprios para cada modalidade.  
**Critério de fechamento:** a saída composta deve conservar o tipo/modalidade original e não promover correlação a causalidade.

### A150-17 — Tempo intervalar, precisão e relógios divergentes

**Alvo:** seções 8 e 9.  
**Contraexemplo:** um vínculo tem validade registrada por dia, outro por milissegundo; relógios distribuídos apresentam desvio desconhecido. Uma interseção matemática ingênua sugere simultaneidade não demonstrada.  
**Risco:** ciclo ou composição ser classificado como ativo com precisão temporal fictícia.  
**Regra corretiva proposta:** registrar precisão, fuso, origem do relógio, incerteza, ordenação parcial e regra de comparação temporal.  
**Critério de fechamento:** casos com intervalos incertos devem permanecer indeterminados quando a simultaneidade depender de precisão indisponível.

### A150-18 — Ciclo condicional com condição variável no tempo

**Alvo:** seção 9.  
**Contraexemplo:** cada aresta do ciclo esteve ativa em momentos diferentes, e as condições mudaram antes de a última aresta surgir. A interseção global dos intervalos pode ser insuficiente se a semântica for sequencial ou dependente de estado.  
**Risco:** ciclo estrutural ou histórico ser rotulado como ciclo ativo simultâneo.  
**Regra corretiva proposta:** distinguir ciclo simultâneo de sequência temporal de transições; definir se o objeto de análise é estado, evento ou trajetória.  
**Critério de fechamento:** exemplos com ativação sequencial e nunca simultânea não podem ser rotulados como ciclo simultaneamente ativo.

### A150-19 — Multiplicidade de arestas e ciclos paralelos

**Alvo:** seção 9.  
**Contraexemplo:** existem duas relações paralelas entre o mesmo par de nós, com tipos e condições diferentes. A condensação por componentes fortemente conexos pode ocultar a multiplicidade.  
**Risco:** perder a evidência que distingue um ciclo possível de outro impossível.  
**Regra corretiva proposta:** preservar multigrafo, IDs de relações, tipos, condições e proveniência na análise e na exportação de componentes.  
**Critério de fechamento:** a condensação deve permitir reconstruir cada aresta original e seus qualificadores.

### A150-20 — Orçamento desigual e cobertura enviesada

**Alvo:** seção 10.  
**Contraexemplo:** um percurso examina profundamente um ramo e quase nada de outro, devido à ordem de visita ou custo variável. O total de nós examinados parece alto, mas a cobertura semântica é baixa ou enviesada.  
**Risco:** contagem bruta ser apresentada como cobertura representativa.  
**Regra corretiva proposta:** distinguir cobertura quantitativa, cobertura por estrato/tipo/ramo e cobertura de obrigações. Declarar a política de priorização e o viés conhecido.  
**Critério de fechamento:** não inferir cobertura global a partir de uma amostra ou contagem não representativa.

### A150-21 — Retomada e checkpoint não determinísticos

**Alvo:** seção 10.  
**Contraexemplo:** execução interrompida é retomada após atualização da fonte, da taxonomia ou da ordem de visita. O resultado final combina snapshots diferentes.  
**Risco:** relatório “completo” composto por partes incompatíveis e não reproduzíveis.  
**Regra corretiva proposta:** checkpoint deve registrar versões, snapshot, cursor, parâmetros, orçamento consumido e integridade do estado. Retomada incompatível deve reiniciar ou produzir resultado explicitamente misto/inválido.  
**Critério de fechamento:** retomada só pode ser declarada contínua quando a identidade do estado de referência e das entradas for demonstrada.

### A150-22 — Interrupção após efeito parcial

**Alvo:** seção 10.  
**Contraexemplo:** processamento gera efeitos externos ou atualiza estado antes de atingir o limite e falha depois. O relatório registra PARCIAL, mas não informa quais efeitos foram aplicados.  
**Risco:** consumidores assumirem que parcialidade afeta apenas cobertura, quando também pode afetar estado e reversibilidade.  
**Regra corretiva proposta:** separar resultado de análise de efeitos colaterais; registrar operações concluídas, pendentes, compensadas e não verificadas. Exigir idempotência ou mecanismo de reconciliação quando aplicável.  
**Critério de fechamento:** o estado pós-interrupção deve ser conhecido ou explicitamente declarado desconhecido; não presumir atomicidade.

### A150-23 — “Completo no escopo declarado” com escopo incompleto

**Alvo:** seção 10.  
**Contraexemplo:** todos os elementos do universo carregado foram processados, mas o universo de entrada excluiu fontes, entidades ou relações relevantes. O mecanismo declara completude no escopo, e o consumidor interpreta como completude do sistema real.  
**Risco:** qualificador tecnicamente correto ser usado para sustentar conclusão global indevida.  
**Regra corretiva proposta:** separar completude computacional dentro do escopo, cobertura do universo conhecido e suficiência do universo para a finalidade. A declaração deve sempre carregar o identificador e limites do escopo.  
**Critério de fechamento:** nenhuma saída pode omitir o escopo de referência ou converter completude interna em completude global.

### A150-24 — Interação: identidade incerta e projeção n-ária

**Alvos:** seções 4 e 5.  
**Contraexemplo:** dois participantes possivelmente representam a mesma entidade; a relação conjunta é projetada em arestas binárias antes da resolução de identidade. A fusão posterior altera cardinalidade e conjunção.  
**Risco:** conclusões compostas mudarem silenciosamente quando a identidade for corrigida.  
**Regra corretiva proposta:** toda projeção e composição deve referenciar as versões das asserções de identidade utilizadas; revisão de identidade deve invalidar ou recalcular resultados dependentes.  
**Critério de fechamento:** rastreabilidade de dependências entre identidade, relação e projeção deve permitir identificar resultados afetados.

### A150-25 — Interação: taxonomia e condições versionadas separadamente

**Alvos:** seções 7 e 8.  
**Contraexemplo:** a taxonomia altera o significado de um papel, mas o predicado de condição permanece na versão antiga. A composição usa a nova relação com a velha semântica do predicado.  
**Risco:** compatibilidade aparente construída com componentes semanticamente desalinhados.  
**Regra corretiva proposta:** resultados devem declarar conjunto coerente de versões interdependentes, incluindo taxonomia, predicados, dados e regras de composição.  
**Critério de fechamento:** combinações incompatíveis devem ser rejeitadas ou qualificadas como desconhecidas.

### A150-26 — Interação: truncamento altera a classificação de ciclos

**Alvos:** seções 9 e 10.  
**Contraexemplo:** o percurso é interrompido antes de examinar uma aresta que fecharia o ciclo, ou antes de encontrar uma condição que o refutaria.  
**Risco:** ciclo não encontrado ser interpretado como inexistente, ou ciclo parcial como confirmado.  
**Regra corretiva proposta:** toda classificação de ciclo deve carregar a completude da busca relevante e distinguir “não encontrado no trecho examinado” de “ausente no escopo completo”.  
**Critério de fechamento:** sob truncamento, a ausência de ciclo deve ser reportada como não determinada, salvo prova independente suficiente.

### A150-27 — Interação: migração N:M e denominadores de execução

**Alvos:** seções 6 e 10.  
**Contraexemplo:** a migração multiplica nós e vínculos; o limite de processamento é medido por arestas, enquanto a cobertura é reportada por entidades.  
**Risco:** denominadores incompatíveis e cobertura inflada ou reduzida artificialmente.  
**Regra corretiva proposta:** declarar unidade de orçamento, unidade de cobertura e regra de conversão; não comparar percentuais com denominadores distintos sem normalização explícita.  
**Critério de fechamento:** relatório deve permitir reconstruir numerador e denominador em cada unidade.

### A150-28 — Interação global: correções locais sem contrato integrado

**Alvos:** seções 4 a 10.  
**Contraexemplo:** a identidade muda, a taxonomia é migrada, a condição é reavaliada e o processamento é retomado de checkpoint antigo. Cada módulo pode satisfazer sua regra local, mas o resultado combinado mistura versões incompatíveis.  
**Risco:** consistência local ser confundida com consistência global.  
**Regra corretiva proposta:** criar contrato integrado de dependências e invalidação: cada resultado deve registrar versões de identidade, relações, taxonomia, condições, modelo temporal, escopo e execução; mudanças em qualquer dependência devem marcar resultados derivados como potencialmente obsoletos.  
**Critério de fechamento:** um grafo de dependências dos artefatos de análise deve permitir identificar quais resultados precisam ser recalculados, invalidados ou mantidos com ressalva.

## 5. Matriz de rastreabilidade das correções do Caderno 149

| Achado de origem | Correção proposta no Caderno 149 | Revisão adversarial | Situação nesta revisão |
|---|---|---|---|
| A148-01 | Relação tipada, papéis, cardinalidade e projeção | A150-01 a A150-04 | Parcial; operadores semânticos e papel por ocorrência ainda precisam de definição |
| A148-02 | Asserção de identidade separada do node_id | A150-05 a A150-07 | Parcial; perfis por classe, probabilidade e sucessão permanecem abertos |
| A148-03 | Mapeamento 1:1, 1:N, N:1, N:M e cobertura | A150-08 e A150-09 | Parcial; cobertura, linhagem cíclica e conservação exigem formalização |
| A148-04 | Taxonomia identificada e versionada | A150-10 a A150-12 | Parcial; transitividade, migração parcial e imutabilidade semântica exigem regras |
| A148-05 | Satisfatibilidade conjunta e estado indeterminado | A150-13 a A150-16 | Parcial; dependência, vinculação, limites de decisão e modalidade exigem contrato |
| A148-06 | Classes distintas de ciclo | A150-17 a A150-19 | Parcial; relógios incertos, sequência temporal e multigrafo precisam de definição |
| A148-07 | Orçamento, interrupção, truncamento e parcialidade | A150-20 a A150-23 | Parcial; cobertura enviesada, retomada e efeitos parciais permanecem abertos |

As interações cruzadas A150-24 a A150-28 não pertencem a um único achado de origem. Elas demonstram que a correção de cada seção isoladamente não garante coerência entre seções.

## 6. Requisitos integrados propostos para a próxima versão

Antes de promover a candidata documental, recomenda-se que a próxima revisão considere os seguintes requisitos integrados:

1. **Identidade de ocorrência:** distinguir entidade, participação, papel e ocorrência da participação.
2. **Semântica relacional explícita:** registrar conjunção, alternativa, quorum, sequência ou modalidade equivalente, quando aplicável.
3. **Dependência de versões:** cada resultado referencia as versões exatas de identidade, taxonomia, predicados, dados e regras utilizadas.
4. **Composição conservadora:** ausência de contradição não equivale a prova de satisfatibilidade; dependências e correlações devem ser representadas.
5. **Tempo qualificado:** precisão, incerteza, relógio e ordenação temporal devem acompanhar qualquer conclusão de simultaneidade.
6. **Linhagem sem equivalência automática:** sucessão, divisão, fusão e migração não implicam identidade ou equivalência integral.
7. **Execução auditável:** orçamento, checkpoint, interrupção, efeitos parciais e retomada devem preservar a identidade do snapshot.
8. **Cobertura com denominador:** toda cobertura identifica unidade, universo, numerador, denominador, exclusões e viés.
9. **Invalidação de derivados:** mudanças nas dependências devem marcar resultados anteriores como potencialmente obsoletos.
10. **Qualificação de conclusões:** completude no escopo nunca deve ser confundida com completude do mundo ou do sistema real.

Esses requisitos são propostas técnicas para discussão, não decisões normativas já adotadas.

## 7. Decisões reservadas ao autor

Permanecem expressamente reservadas ao criador/proponente:
- adoção de modelo binário, n-ário ou híbrido;
- classes de relação, operadores semânticos e regras de cardinalidade;
- critérios de identidade por classe e tratamento de sucessão;
- formalismo lógico e expressividade de predicados;
- relações autorizadas a compor e modalidades admitidas;
- modelo temporal e interpretação operacional dos ciclos;
- limites de orçamento, prioridade e política de retomada;
- nível de evidência exigido para conclusões específicas.

O assistente pode apresentar alternativas, consequências e contraexemplos, mas não pode converter recomendação técnica em decisão do autor.

## 8. Próximos critérios de fechamento documental

Uma futura revisão deverá, no mínimo:
- incorporar ou rejeitar justificadamente os 28 achados;
- apresentar exemplos pareados para conjunção/disjunção, identidade, sucessão e compatibilidade taxonômica;
- especificar as dependências entre versões e a invalidação de resultados;
- definir estados distintos para refutado, confirmado, desconhecido, não avaliado, inválido e limitado por orçamento;
- especificar como projeções e exportações preservam qualificadores;
- demonstrar a coerência entre cobertura, escopo e orçamento;
- manter todas as decisões normativas pendentes identificadas como tais.

Fechar um achado documental exigirá resposta explícita ao contraexemplo, regra definida e critério de verificação. Repetir a regra original com palavras diferentes não é fechamento.

## 9. Estado ao término desta revisão

- Caderno 149 recuperado e analisado; escopo limitado ao conteúdo recuperado.
- Foram registrados 28 achados adversariais novos, A150-01 a A150-28.
- Foram examinadas as sete correções propostas para A148-01 a A148-07.
- As sete correções permanecem parcialmente endereçadas nesta revisão; isso não significa que sejam inúteis, mas que ainda existem lacunas e decisões pendentes.
- Foram identificadas cinco interações críticas entre os blocos.
- Não houve criação de fixture.
- Não houve implementação ou alteração de código.
- Não houve teste, simulação, benchmark ou experimento executado.
- Não há resultado operacional observado, reproduzido ou validado.
- Não houve auditoria independente externa.
- P143-01 permanece **N2 — candidata documental em revisão**.
- Não se declara N3, aprovação, prontidão para fixture ou validação operacional.
- Fórmulas 001–122 e Cadernos 001–149 não foram alterados por este documento.

## 10. Próxima etapa proposta

**Caderno Técnico Experimental 151 — Matriz de resolução e contrato integrado de dependências para A150-01 a A150-28.**

A etapa seguinte deverá organizar os achados por dependência, distinguir o que pode ser corrigido documentalmente do que exige decisão normativa e propor uma ordem de resolução que evite corrigir um bloco enquanto outro permanece semanticamente incompatível. Não deverá criar fixtures nem executar testes sem autorização expressa do autor.

**Princípio de encerramento:** uma especificação não se torna robusta por acumular regras; torna-se mais defensável quando cada regra sobrevive a contraexemplos, preserva suas dependências e declara com precisão aquilo que ainda não sabe.
