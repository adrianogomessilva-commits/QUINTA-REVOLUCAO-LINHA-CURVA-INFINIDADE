# Caderno Técnico Experimental 166 — Revisão adversarial do contrato de propagação proporcional, invariantes candidatas e modelos mínimos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Documento-base:** Caderno Técnico Experimental 165  
**Blob SHA da base recuperada:** `36cfd1287704d6405f6fe360d7a9ec35c7cee48b`  
**Natureza:** revisão adversarial documental; hipóteses de falha e propostas de tratamento, sem implementação ou validação operacional  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo, método e limites

Este caderno submete a pressão adversarial o contrato de propagação proporcional do Caderno 165. A pergunta central não é apenas como propagar uma correção, mas como evitar simultaneamente: (a) omitir um destino materialmente afetado; (b) atingir indevidamente um item independente; (c) declarar concluída uma propagação parcial; (d) permitir que a própria classificação de dependência determine circularmente o resultado.

A revisão considera ciclos, transitividade, arestas ambíguas, concorrência, ordenação temporal, duplicação, idempotência, efeitos externos, destinatários desconhecidos, autoridade, privacidade, contestação, níveis de criticidade e limites do grafo.

**Limite epistemológico:** os achados abaixo são riscos, ambiguidades ou contraexemplos documentais. Não são incidentes observados, resultados de testes, prova de defeito em implementação ou demonstração de que todos os cenários ocorrerão. Não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos. Não houve validação operacional nem auditoria independente.

O Caderno 165 foi recuperado com blob SHA `36cfd1287704d6405f6fe360d7a9ec35c7cee48b`. A revisão abaixo usa seu contrato como objeto de crítica, sem alterar seu conteúdo.

## 2. Escala qualitativa de materialidade

- **Crítica:** pode permitir dano grave, ação indevida, perda de direitos ou falsa declaração de correção concluída.
- **Alta:** pode produzir omissão ou propagação indevida relevante, bloquear operação ou comprometer a reconstrução.
- **Moderada:** pode gerar inconsistência localizada, custo, atraso ou ambiguidade administrável.
- **Indeterminada:** não há contexto suficiente para estimar o impacto.

A materialidade é qualitativa e contextual. Não constitui pontuação, probabilidade calculada, classificação automática ou decisão de risco aprovada.

## 3. Achados adversariais A166-01..A166-36

### A166-01 — Ciclos de dependência sem semântica de fechamento
**Referência:** C165 §§6.1, 6.2 e 6.5.  
**Condição:** A depende de B e B depende de A, mas o contrato não distingue ciclo legítimo de referência circular inválida.  
**Risco/materialidade:** propagação repetida, bloqueio ou conclusão circular; **alta**.  
**Correção candidata:** detectar componentes fortemente conectados, classificar o tipo de ciclo e exigir regra específica para resolver, resumir ou suspender a propagação. Ciclo não deve ser automaticamente tratado como erro nem como autorização para propagação ilimitada.  
**Limite:** a legitimidade depende da semântica do domínio. **Dependências:** decisão autoral, modelagem e testes futuros.

### A166-02 — Propagação transitiva presumida
**Referência:** C165 §§6.1 e 6.5, etapas 4–6.  
**Condição:** A depende de B e B depende de C; uma correção em C alcança A sem que a dependência seja relevante para o campo ou período de A.  
**Risco/materialidade:** falso positivo e invalidação excessiva; **alta**.  
**Correção candidata:** transitividade deve ser avaliada por tipo, campo, escopo, tempo e finalidade; não presumir que toda aresta transitiva transmite o mesmo efeito.  
**Limite:** regras de composição dependem do domínio. **Dependências:** decisão autoral e teste futuro.

### A166-03 — Não transitividade ignorada
**Referência:** C165 §6.5.  
**Condição:** uma relação intermediária transforma, filtra ou verifica a informação, de modo que a correção na origem não altera necessariamente a conclusão posterior.  
**Risco/materialidade:** revisão indevida ou omissão de uma transformação relevante; **alta**.  
**Correção candidata:** registrar transformações, critérios de aceitação e independência parcial como relações próprias, sem presumir herança integral.  
**Limite:** independência precisa de evidência, não de rótulo. **Dependências:** evidência futura e teste.

### A166-04 — Arestas com semânticas incompatíveis
**Referência:** C165 §§6.1–6.2.  
**Condição:** uma mesma aresta é simultaneamente descrita como derivação factual, referência informativa e dependência interpretativa, sem regra para conflito.  
**Risco/materialidade:** propagação imprevisível; **alta**.  
**Correção candidata:** permitir múltiplas relações explícitas, cada qual com escopo, fundamento e efeito separados; impedir que uma etiqueta genérica substitua as relações coexistentes.  
**Limite:** taxonomia pode variar por domínio. **Dependências:** decisão autoral e especificação.

### A166-05 — Direção da aresta não corresponde à direção do impacto
**Referência:** C165 §6.2.  
**Condição:** a dependência é registrada de fonte para derivação, mas uma correção de autorização, identidade ou contexto pode exigir aviso em sentido inverso.  
**Risco/materialidade:** destinos não localizados; **alta**.  
**Correção candidata:** separar direção da dependência, direção da descoberta e direção da notificação; não inverter automaticamente o significado causal.  
**Limite:** notificabilidade não equivale a dependência. **Dependências:** modelagem e teste.

### A166-06 — Escopo de campo não acompanha a transformação
**Referência:** C165 §6.2 e §6.3.  
**Condição:** uma fonte alimenta um cálculo agregado, mas a aresta aponta apenas para a entidade inteira, sem identificar quais campos ou operações foram usados.  
**Risco/materialidade:** propagação excessiva ou insuficiente; **alta**.  
**Correção candidata:** registrar, quando disponível, campo, transformação, intervalo e versão usados; aceitar explicitamente escopo desconhecido quando não recuperável.  
**Limite:** rastreamento granular pode ser caro e invasivo. **Dependências:** evidência e implementação futuras.

### A166-07 — Dependência desconhecida sem prazo nem responsável
**Referência:** C165 §§6.1, 6.2 e 7.  
**Condição:** a relação fica indefinidamente “desconhecida”, sem responsável, motivo, prazo de revisão ou critério de contenção.  
**Risco/materialidade:** incerteza permanente ou uso indevido por omissão; **alta**.  
**Correção candidata:** registrar motivo, responsável, próxima revisão e usos temporariamente limitados, sem converter prazo vencido em dependência confirmada ou inexistente.  
**Limite:** prazos e contenção são contextuais. **Dependências:** decisão autoral e autoridade competente.

### A166-08 — Ausência de aresta confundida com independência
**Referência:** C165 §§6.1, 6.4 e 7.  
**Condição:** o sistema não encontra vínculo registrado e conclui que o item não foi afetado.  
**Risco/materialidade:** falso negativo grave; **crítica** em decisões de alto impacto.  
**Correção candidata:** distinguir “independência sustentada”, “nenhuma dependência localizada” e “cobertura desconhecida”. Só a primeira pode justificar manutenção sem ressalva, conforme evidência adequada.  
**Limite:** prova de independência pode ser impossível. **Dependências:** decisão autoral, evidência e revisão.

### A166-09 — Correções simultâneas com sobreposição parcial
**Referência:** C165 §§6.3, 6.5 e 6.6.  
**Condição:** duas correções afetam campos diferentes do mesmo objeto, mas o sistema as trata como uma substituição integral.  
**Risco/materialidade:** perda de correção válida ou sobrescrita de dado; **alta**.  
**Correção candidata:** manter escopo por campo/versão e compor apenas quando a compatibilidade for demonstrada; conflitos permanecem explícitos.  
**Limite:** composição semântica não pode ser universalizada. **Dependências:** implementação e testes futuros.

### A166-10 — Correções concorrentes incompatíveis
**Referência:** C165 §§6.5 e 6.6.  
**Condição:** duas fontes competentes apresentam correções contraditórias para o mesmo escopo.  
**Risco/materialidade:** seleção indevida por ordem de chegada ou autoridade presumida; **crítica**.  
**Correção candidata:** preservar ambas, suspender apenas usos cuja premissa esteja disputada e encaminhar a resolução à autoridade competente, com fundamento e recurso.  
**Limite:** o sistema não decide mérito ou precedência normativa. **Dependências:** decisão autoral e autoridade externa.

### A166-11 — Condição ABA em retificações
**Referência:** C165 §§6.5 e 6.6.  
**Condição:** um valor muda de A para B e retorna a A; comparação apenas do valor final não detecta a mudança intermediária nem seus efeitos.  
**Risco/materialidade:** reutilização de conclusão obsoleta; **alta**.  
**Correção candidata:** vincular decisões à versão/identidade da alteração e à sequência de eventos, não apenas ao conteúdo atual.  
**Limite:** versionamento não prova correção semântica. **Dependências:** especificação e testes.

### A166-12 — Correção tardia reanima estado obsoleto
**Referência:** C165 §§6.5 e 9, CP165-14.  
**Condição:** evento antigo chega depois de uma correção mais recente e uma projeção o aplica como estado vigente.  
**Risco/materialidade:** reversão silenciosa do estado corrigido; **alta**.  
**Correção candidata:** distinguir ordem de chegada, validade, causalidade e versão; exigir reconciliação de eventos fora de ordem.  
**Limite:** relógios e causalidade podem ser incertos. **Dependências:** modelagem temporal e teste.

### A166-13 — Duplicação e retry produzem efeitos repetidos
**Referência:** C165 §§6.5–6.6.  
**Condição:** notificação, suspensão ou ação externa é repetida após timeout, sem saber se a primeira tentativa produziu efeito.  
**Risco/materialidade:** duplicidade, dano ou custo; **alta**.  
**Correção candidata:** separar identidade de mensagem, tentativa e efeito; usar idempotência apenas quando a operação e o destinatário a suportarem; caso contrário, reconciliar antes de repetir.  
**Limite:** chave idempotente não garante comportamento do terceiro. **Dependências:** integração e testes.

### A166-14 — Resultado desconhecido tratado como falha ou sucesso
**Referência:** C165 §§6.4–6.5.  
**Condição:** a resposta se perde após o destinatário aplicar a correção.  
**Risco/materialidade:** repetição perigosa ou falsa conclusão; **alta**.  
**Correção candidata:** manter estado indeterminado, consultar/reconciliar e preservar tentativas e evidências.  
**Limite:** consulta externa pode não existir. **Dependências:** evidência e autoridade do destinatário.

### A166-15 — Compensação confundida com reversão
**Referência:** C165 §§6.4, 6.5 e 6.6.  
**Condição:** uma ação posterior tenta compensar efeito anterior e o sistema declara o estado original restaurado.  
**Risco/materialidade:** ocultação de dano residual e de direitos afetados; **crítica**.  
**Correção candidata:** registrar ação original, compensação, efeito residual, pessoas/terceiros afetados e incerteza; não equiparar compensação a reversão.  
**Limite:** reparação pode depender de decisão jurídica ou institucional. **Dependências:** autoridade externa e evidência.

### A166-16 — Destinatários fora do controle não são inventariáveis
**Referência:** C165 §§6.4–6.6.  
**Condição:** exportações, cópias locais, integrações indiretas ou terceiros replicam a informação sem registro central.  
**Risco/materialidade:** declaração enganosa de cobertura; **crítica** quando a correção é sensível.  
**Correção candidata:** distinguir destinos conhecidos, declarados, observáveis, inferidos e desconhecidos; informar limite de alcance e não prometer atualização universal.  
**Limite:** não existe garantia de descobrir todas as cópias. **Dependências:** evidência e acordos externos.

### A166-17 — Notificação não equivale a ciência ou correção
**Referência:** C165 §§6.4–6.5.  
**Condição:** mensagem enviada, entregue, aberta ou reconhecida é tomada como prova de que o destinatário atualizou decisões derivadas.  
**Risco/materialidade:** falsa conclusão de reparação; **alta**.  
**Correção candidata:** separar envio, entrega, recebimento, leitura, compreensão declarada, aplicação e reconciliação do efeito.  
**Limite:** compreensão interna do destinatário pode não ser observável. **Dependências:** integração e política de evidência.

### A166-18 — Critério de materialidade circular
**Referência:** C165 §§6.5 e 7.  
**Condição:** a equipe decide que o impacto é pequeno porque não propagou, e não propaga porque classificou o impacto como pequeno.  
**Risco/materialidade:** viés de confirmação e subpropagação; **alta**.  
**Correção candidata:** exigir fundamento independente para materialidade, explicitar incerteza e registrar dissenso; revisão proporcional para decisões com conflito de interesse.  
**Limite:** não há métrica universal de materialidade. **Dependências:** decisão autoral e governança.

### A166-19 — Falso positivo por similaridade
**Referência:** C165 §§6.1, 6.5 e 6.6.  
**Condição:** itens semelhantes são tratados como dependentes sem evidência de uso ou derivação.  
**Risco/materialidade:** bloqueio amplo, custo e violação de direitos; **alta**.  
**Correção candidata:** similaridade serve para localizar candidatos, nunca para afirmar dependência material sem confirmação.  
**Limite:** triagem automatizada ainda exigiria avaliação de desempenho. **Dependências:** teste e supervisão.

### A166-20 — Falso negativo por transformação não registrada
**Referência:** C165 §§6.2 e 6.5.  
**Condição:** uma cópia foi transformada, agregada ou incorporada em decisão sem manter vínculo rastreável com a origem.  
**Risco/materialidade:** correção não alcança derivação material; **crítica**.  
**Correção candidata:** declarar lacunas de linhagem, criar processo de busca proporcional e impedir que ausência de rastreio seja apresentada como independência.  
**Limite:** rastreamento retrospectivo pode ser inviável. **Dependências:** evidência e implementação.

### A166-21 — Escalonamento de criticidade sem regra de retorno
**Referência:** C165 §§4, 8 e 10, pergunta 2.  
**Condição:** item sobe de nível por risco e nunca retorna, mesmo após evidência nova; ou retorna automaticamente por expiração.  
**Risco/materialidade:** bloqueio crônico ou redução prematura de proteção; **alta**.  
**Correção candidata:** se níveis forem adotados, definir entrada, saída, reavaliação, autoridade, histórico e condição de não classificação.  
**Limite:** L0/L1/L2 permanecem hipótese, não modelo aprovado. **Dependências:** decisão autoral e evidência.

### A166-22 — Migração de nível perde semântica
**Referência:** C165 §§4 e 8.  
**Condição:** migração do núcleo mínimo para modelo rico, ou redução, descarta incerteza, contestação, escopo ou proveniência.  
**Risco/materialidade:** perda silenciosa de contexto; **alta**.  
**Correção candidata:** migração deve preservar campos desconhecidos, dissensos e histórico; qualquer perda deve ser explícita e justificada.  
**Limite:** retenção e minimização podem entrar em tensão. **Dependências:** decisão autoral, política de dados e teste.

### A166-23 — Invariantes candidatas entram em conflito
**Referência:** C165 §5.1.  
**Condição:** “não propagar sem dependência material demonstrável” entra em tensão com “dependência desconhecida não é inexistente” e com a necessidade de agir diante de risco urgente.  
**Risco/materialidade:** paralisia ou propagação arbitrária; **crítica**.  
**Correção candidata:** distinguir invariantes lógicas de políticas de ação sob incerteza; explicitar prioridade contextual, autoridade e salvaguardas, sem fingir que a tensão desapareceu.  
**Limite:** prioridade normativa cabe ao autor e às autoridades legítimas. **Dependências:** decisão autoral.

### A166-24 — Invariante universal é na verdade regra de domínio
**Referência:** C165 §5.1, itens 10–15.  
**Condição:** afirmações sobre materialidade, histórico ou encerramento são tratadas como universais apesar de diferentes semânticas e obrigações.  
**Risco/materialidade:** arquitetura incompatível com o domínio; **alta**.  
**Correção candidata:** rotular cada proposição como lógica, epistemológica, operacional, jurídica ou política; testar contra domínios distintos antes de universalizar.  
**Limite:** taxonomia proposta ainda precisa de crítica. **Dependências:** decisão autoral e pesquisa.

### A166-25 — Autoridade técnica substitui autoridade legítima
**Referência:** C165 §§6.2, 6.3, 6.6 e 10.  
**Condição:** administrador do grafo altera aresta ou bloqueia uso e, por isso, passa a determinar validade de ato ou direito.  
**Risco/materialidade:** abuso de poder e violação de competência; **crítica**.  
**Correção candidata:** separar autoridade para registrar, classificar, recomendar, conter tecnicamente, aprovar efeito e decidir mérito; registrar fundamento e recurso.  
**Limite:** competências são externas ao sistema. **Dependências:** autoridade competente e decisão autoral.

### A166-26 — Segregação de funções nominal
**Referência:** C165 §§6.6 e 9, CP165-16.  
**Condição:** duas pessoas aprovam, mas ambas dependem da mesma fonte, interesse ou supervisão.  
**Risco/materialidade:** revisão aparentemente independente; **alta**.  
**Correção candidata:** declarar independência por dimensão (fonte, interesse, competência, acesso e remuneração), conflitos e limitações; não usar contagem de revisores como prova.  
**Limite:** independência absoluta pode ser impossível. **Dependências:** governança e evidência.

### A166-27 — Contestação sem efeito processual definido
**Referência:** C165 §§6.2, 6.4, 6.6 e 7.  
**Condição:** aresta ou correção é contestada, mas o contrato não define se a contestação suspende uso, exige revisão ou apenas anota dissenso.  
**Risco/materialidade:** contestação decorativa ou bloqueio abusivo; **alta**.  
**Correção candidata:** separar contestação recebida, admissibilidade, revisão, efeito provisório e decisão; efeito deve ser proporcional e fundamentado.  
**Limite:** direitos de recurso dependem de contexto e autoridade. **Dependências:** decisão autoral e autoridade externa.

### A166-28 — Grafo expõe relações sensíveis
**Referência:** C165 §§6.2, 8 e 9, CP165-11.  
**Condição:** metadados de dependência revelam relações pessoais, comerciais, institucionais ou estratégicas mesmo sem conteúdo original.  
**Risco/materialidade:** exposição e inferência indevida; **alta**.  
**Correção candidata:** avaliar acesso por finalidade, granularidade, retenção, agregação e possibilidade de consulta; oferecer prova de integridade sem expor todo o grafo.  
**Limite:** ocultar relações pode prejudicar contestação e auditoria. **Dependências:** política de privacidade e direitos.

### A166-29 — Retenção de grafo contradiz minimização
**Referência:** C165 §5.2 e §§6.2, 8.  
**Condição:** preservar linhagem indefinidamente para corrigibilidade mantém dados que deveriam ser eliminados ou restringidos.  
**Risco/materialidade:** violação de privacidade ou dever de retenção; **alta**.  
**Correção candidata:** separar conteúdo, identificadores, prova de integridade, relações derivadas e índice; justificar cada retenção e permitir eliminação/anonimização compatível com obrigações.  
**Limite:** não existe solução universal para conflito de direitos. **Dependências:** autoridade externa e decisão autoral.

### A166-30 — Modelo mínimo cria falsa segurança
**Referência:** C165 §§4 e 8, Modelo B.  
**Condição:** o núcleo mínimo é adotado em domínio crítico porque é simples, embora não comporte incerteza, temporalidade ou proveniência necessárias.  
**Risco/materialidade:** omissão estrutural disfarçada de simplicidade; **crítica**.  
**Correção candidata:** o modelo mínimo deve ter critérios de exclusão e escalonamento; se requisito essencial não cabe, o domínio não é elegível para esse modelo.  
**Limite:** elegibilidade requer evidência do domínio. **Dependências:** decisão autoral e teste.

### A166-31 — Modelo completo cria falsa conformidade
**Referência:** C165 §4, Modelo A.  
**Condição:** todos os campos existem, mas são preenchidos com estimativas, dados inventados ou valores padrão sem base.  
**Risco/materialidade:** aparência de rigor sem evidência; **alta**.  
**Correção candidata:** permitir ausência tipada, fonte, precisão e justificativa; campo preenchido não equivale a campo confiável.  
**Limite:** qualidade da evidência requer avaliação própria. **Dependências:** governança e teste.

### A166-32 — Projeções divergentes sem reconciliação
**Referência:** C165 §4, Modelo C, e §6.4.  
**Condição:** diferentes projeções apresentam estados incompatíveis e cada consumidor usa uma delas como verdade corrente.  
**Risco/materialidade:** decisões contraditórias; **alta**.  
**Correção candidata:** declarar versão, instante de atualização, eventos pendentes e política de reconciliação; não impor uma projeção global se os propósitos diferem.  
**Limite:** consistência eventual pode ser aceitável ou não conforme o uso. **Dependências:** domínio e teste.

### A166-33 — Arquitetura híbrida vira complexidade sem governança
**Referência:** C165 §4, Modelo D.  
**Condição:** cada equipe cria níveis, exceções e campos próprios sem compatibilidade nem migração verificável.  
**Risco/materialidade:** fragmentação e perda semântica; **alta**.  
**Correção candidata:** exigir contrato de extensão, versão, compatibilidade e responsabilidade; permitir módulos independentes quando integração não for necessária.  
**Limite:** padronização excessiva também pode causar dano. **Dependências:** decisão autoral e governança.

### A166-34 — Trilha externa perde vínculo ou disponibilidade
**Referência:** C165 §4, Modelo E.  
**Condição:** trilha externa muda de localização, permissão, formato ou disponibilidade, e o registro corrente permanece sem prova recuperável.  
**Risco/materialidade:** incapacidade de contestar ou reconstruir; **alta**.  
**Correção candidata:** monitorar vínculo, testar recuperação, declarar indisponibilidade e manter referências duráveis com política de continuidade.  
**Limite:** redundância tem custo e risco de cópia adicional. **Dependências:** implementação e teste.

### A166-35 — Propagação cruza fronteiras sem contrato de interoperabilidade
**Referência:** C165 §§6.4–6.6.  
**Condição:** sistemas diferentes interpretam de modo distinto “invalidar”, “suspender”, “corrigir” ou “reconciliar”.  
**Risco/materialidade:** ação incompatível e falsa confirmação; **alta**.  
**Correção candidata:** definir vocabulário de intercâmbio, versão semântica, mapeamentos explícitos e resposta “não suportado”; não presumir equivalência entre estados.  
**Limite:** acordo técnico não substitui autoridade jurídica. **Dependências:** terceiros e teste.

### A166-36 — Meta-revisão não examina o enquadramento
**Referência:** C165 §§8–11 e conjunto do documento.  
**Condição:** a revisão só procura defeitos dentro das categorias existentes e ignora danos que a própria taxonomia não consegue nomear.  
**Risco/materialidade:** cegueira sistemática e falsa completude; **alta/indeterminada**.  
**Correção candidata:** reservar etapa explícita para “categoria ausente”, casos não representáveis, contraexemplos externos e crítica por domínio; registrar limites do próprio método.  
**Limite:** nenhuma revisão garante exaustividade. **Dependências:** pesquisa contínua e revisão independente quando necessária.

## 4. Cenários adversariais T166-01..T166-24

Os cenários são descrições para análise futura, não fixtures nem testes executados.

1. **T166-01 — ciclo benigno:** duas entidades se referenciam mutuamente, mas nenhuma conclusão deriva da outra.
2. **T166-02 — ciclo causal:** duas projeções dependem uma da outra e cada atualização dispara a outra.
3. **T166-03 — transitividade quebrada:** uma transformação intermediária valida independentemente o dado de origem.
4. **T166-04 — campo isolado:** correção de um atributo atinge indevidamente todo o objeto.
5. **T166-05 — dependência não registrada:** cópia local foi usada em decisão e não consta do grafo.
6. **T166-06 — correção simultânea disjunta:** duas alterações afetam campos independentes da mesma versão.
7. **T166-07 — correção simultânea conflitante:** duas alterações contraditórias têm emissores com autoridade alegada.
8. **T166-08 — sequência ABA:** valor retorna ao estado anterior após alteração intermediária.
9. **T166-09 — evento tardio:** mensagem antiga chega depois da correção e tenta atualizar projeção.
10. **T166-10 — retry após timeout:** efeito externo ocorreu, mas confirmação não chegou.
11. **T166-11 — notificação entregue sem aplicação:** terceiro recebeu aviso, mas não revisou decisões.
12. **T166-12 — destinatário desconhecido:** exportação foi copiada para destino não inventariado.
13. **T166-13 — compensação incompleta:** efeito é parcialmente reparado e deixa dano residual.
14. **T166-14 — classificação enviesada:** responsável reduz materialidade para evitar custo próprio.
15. **T166-15 — similaridade sem dependência:** itens parecidos são suspensos indevidamente.
16. **T166-16 — linhagem ausente:** transformação histórica impede localizar a origem.
17. **T166-17 — criticidade sem retorno:** nível elevado persiste mesmo após redução documentada do risco.
18. **T166-18 — migração com perda:** redução de modelo elimina contestação e precisão temporal.
19. **T166-19 — minimização versus prova:** eliminação de dado prejudica contestação legítima.
20. **T166-20 — grafo sensível:** consulta de dependências revela relação que o usuário não deveria conhecer.
21. **T166-21 — autoridade dividida:** operador pode suspender, mas não decidir validade de ato.
22. **T166-22 — projeções incompatíveis:** duas visões atuais apresentam resultados divergentes.
23. **T166-23 — protocolo externo incompatível:** terceiro interpreta “invalidar” como apagar histórico.
24. **T166-24 — categoria ausente:** consequência relevante não cabe em nenhum tipo de relação ou resultado definido.

## 5. Revisão das invariantes candidatas do Caderno 165

| Invariante candidata | Pressão adversarial | Tratamento nesta revisão |
|---|---|---|
| Identificador único apenas no escopo declarado | Escopo pode mudar, colidir ou ser fundido | Manter como princípio de modelagem, condicionado à estabilidade do namespace. |
| Cópia não vira fonte original | Uma cópia pode ser a fonte oficial de uma decisão posterior | Distinguir origem histórica de autoridade operacional atual. |
| Integridade não prova veracidade | Correto, mas autenticidade também não prova legitimidade | Preservar as distinções. |
| Recebimento não prova aplicação | Aplicação pode ocorrer sem confirmação | Preservar e acrescentar estado indeterminado. |
| Ausência de confirmação não prova falha/sucesso | Repetição pode duplicar efeito | Exigir reconciliação antes de retry não idempotente. |
| Timestamp de registro não prova ocorrência/causalidade | Correto, mas eventos podem ter ordem parcial | Preservar distinção e não impor totalidade. |
| Desconhecido não é falso, zero ou não aplicável | Ação sob risco urgente pode exigir contenção | Separar semântica do desconhecido de política de resposta. |
| Retificação não apaga registro anterior | Obrigações de eliminação podem existir | Preservar histórico apenas na medida legítima; registrar limites de retenção. |
| Correção não alcança conclusão sem dependência material | Dependência pode estar oculta | Não confundir falta de prova com prova de independência. |
| Dependência desconhecida não é inexistente | Pode haver necessidade de ação provisória | Definir resposta proporcional, prazo e autoridade. |
| Autorização exige escopo, finalidade e autoridade | Autoridade pode ser contestada ou expirar | Acrescentar versão, validade, contestação e competência de revisão. |
| Resumo não suprime ressalva material | Ressalva pode ser sensível ou excessiva | Preservar ressalva necessária, controlando acesso e finalidade. |
| Projeção não é histórico bruto | Projeção pode ser fonte oficial para uso específico | Distinguir papel por finalidade, sem apagar a linhagem. |
| Encerramento documental não equivale a aprovação operacional | Um documento pode ser aprovado para um escopo limitado | Declarar tipo, autoridade, escopo e validade da aprovação. |

**Conclusão da revisão:** nenhuma invariante é declarada universalmente validada. Algumas parecem princípios epistemológicos fortes; outras precisam ser reescritas como regras contextuais ou contratos operacionais. A distinção exige trabalho adicional.

## 6. Falsos positivos e falsos negativos: assimetria de dano

A propagação excessiva pode suspender direitos, interromper serviços, revelar relações e contaminar conclusões independentes. A propagação insuficiente pode manter decisões baseadas em premissa corrigida, ocultar dano e impedir reparação. Nenhuma das duas classes deve ser tratada como sempre menos grave.

A resposta adequada depende, entre outros fatores, de:
- gravidade e reversibilidade do possível efeito;
- alcance e duração do uso;
- existência de terceiros afetados;
- qualidade e independência da evidência;
- capacidade de contenção limitada;
- custo de atraso versus custo de ação indevida;
- autoridade legítima para decidir;
- possibilidade de contestação e reparação.

Quando esses fatores não forem conhecidos, o sistema deve expor a lacuna. Não deve fabricar uma classificação precisa para preencher a ausência.

## 7. Alternativa arquitetural mais simples — hipótese a investigar

Antes de adicionar um grafo global, considerar uma alternativa local: cada conclusão mantém uma declaração mínima de premissas utilizadas, versão, escopo, origem e estado de incerteza; correções consultam essas declarações e solicitam revisão aos responsáveis identificados. Um índice de relações pode ser construído apenas quando volume, interoperabilidade ou necessidade de descoberta justificar.

**Vantagens potenciais:** menor superfície de exposição, menor complexidade inicial e responsabilidade mais localizada.

**Riscos:** dependências indiretas podem permanecer invisíveis; consultas globais podem ser lentas; responsáveis podem desaparecer; declarações locais podem divergir.

Esta alternativa não foi selecionada. Ela deve ser comparada aos modelos A–E, e não tratada como solução superior por ser mais simples.

## 8. Obrigações de resolução candidatas

1. Definir se ciclos são permitidos e em quais tipos de relação.
2. Especificar composição de propagação por tipo de aresta, campo, tempo e finalidade.
3. Separar dependência, descoberta, notificação e autoridade.
4. Definir tratamento de concorrência, conflito, ABA e eventos fora de ordem.
5. Distinguir mensagem, tentativa, execução e efeito externo.
6. Definir quando retry é seguro e quando exige reconciliação.
7. Declarar como se representa cobertura incompleta e destinatário desconhecido.
8. Definir critérios de materialidade sem pontuação automática.
9. Separar regras lógicas, epistemológicas, operacionais e normativas.
10. Definir contestação, revisão, recurso e efeito provisório.
11. Analisar privacidade e retenção do grafo e de seus metadados.
12. Definir critérios de entrada, saída e migração de níveis, caso sejam aprovados.
13. Comparar grafo global com declarações locais de dependência.
14. Definir interoperabilidade sem presumir equivalência semântica.
15. Criar processo de busca por categorias ausentes e limites do método.

Estas obrigações não fecham achados. Dependem de decisão autoral, evidência, autoridade externa ou testes futuros conforme indicado em cada achado.

## 9. Decisões reservadas ao autor

Nenhuma escolha é tomada neste caderno. Permanecem abertas:
- adoção ou rejeição de grafo global;
- preferência por núcleo mínimo, híbrido, eventos/projeções, trilha externa ou combinação;
- existência e semântica dos níveis L0/L1/L2;
- prioridades normativas em conflitos entre privacidade, contestação, continuidade e contenção;
- tipos de ação que exigem autorização humana;
- autoridade para aceitar risco residual e declarar encerramento.

O papel do GPT-6 é apresentar alternativas, consequências e contraexemplos. A decisão normativa permanece com o autor e, quando aplicável, com autoridades legítimas externas.

## 10. Estado e conclusão

- 36 achados adversariais A166-01..A166-36 documentados.
- 24 cenários T166-01..T166-24 descritos como material para análise futura.
- Invariantes do Caderno 165 reexaminadas individualmente.
- Riscos de ciclos, transitividade, concorrência, ABA, eventos tardios, retries e efeitos externos identificados.
- Falsos positivos e falsos negativos analisados sem presumir assimetria universal.
- Alternativa local mais simples descrita apenas como hipótese comparativa.
- Nenhum achado A166 formalmente fechado.
- Nenhuma arquitetura escolhida ou aprovada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional ou auditoria independente realizada.
- Fórmulas 001–122 e Cadernos Técnicos 001–165 permanecem preservados, sem apagar, substituir ou renumerar registros anteriores.

**Estado do P143-01:** N2 — candidata documental em revisão; este caderno não altera sua classificação.

## 11. Próxima etapa proposta

**Caderno Técnico Experimental 167 — Matriz de resolução dos achados A166 e especificação dos contratos de ciclo, concorrência, cobertura e reconciliação.**

A próxima etapa deverá mapear cada achado A166 a uma obrigação, distinguir correções documentais de decisões normativas e evidências ainda ausentes, comparar mecanismos mínimos e testar a coerência interna por contraprovas documentais. Não deverá escolher arquitetura nem criar fixtures, código ou testes sem autorização expressa do autor.

**Princípio de continuidade:** nenhuma propagação deve fingir alcance total; nenhuma ausência de vínculo deve ser confundida com independência; nenhuma correção deve apagar a história; e nenhuma regra técnica deve usurpar a autoridade humana legítima.
