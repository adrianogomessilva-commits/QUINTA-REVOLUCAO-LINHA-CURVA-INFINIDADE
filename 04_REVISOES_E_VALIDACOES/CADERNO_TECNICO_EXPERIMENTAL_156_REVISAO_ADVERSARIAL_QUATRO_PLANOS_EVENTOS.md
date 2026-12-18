# Caderno Técnico Experimental 156 — Revisão adversarial da arquitetura dos quatro planos, dos invariantes e do modelo de eventos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não constitui aprovação da arquitetura  
**Documento-base:** Caderno Técnico Experimental 155  
**Blob SHA da base:** `777c1468bbbde96c4b7e08c7080320c229888b5b`  
**Escopo:** tentar refutar a separação em quatro planos, seus invariantes, estados, vínculos, eventos, causalidade, autorização e regras de uso  
**Estado:** N2 — revisão documental; sem validação operacional

---

## 1. Objetivo e postura adversarial

O Caderno 155 propôs quatro planos — epistêmico, execução, efeito/ação e uso — e 16 invariantes. Este Caderno 156 não presume que a decomposição seja correta, completa, necessária ou suficiente. O objetivo é identificar situações em que a separação:
- crie contradições entre registros;
- permita que um plano dependa circularmente de outro;
- esconda autoridade ou responsabilidade;
- gere estados impossíveis ou transições ambíguas;
- apresente falsa independência;
- cause bloqueio excessivo ou permita uso indevido;
- perca eventos, causalidade ou efeitos parciais;
- preserve formalmente o histórico, mas impeça compreensão ou contestação;
- gere custo e complexidade superiores ao benefício;
- transforme uma proposta documental em aparência de implementação validada.

**Regra de crítica:** a existência de quatro nomes, quatro conjuntos de campos ou 16 invariantes não demonstra que os planos sejam realmente separáveis nem que as regras possam ser executadas sem contradição.

## 2. Base, método e limites

O Caderno 155 foi recuperado diretamente do repositório em:
`04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_155_MATRIZ_RESOLUCAO_QUATRO_PLANOS.md`

- Blob SHA: `777c1468bbbde96c4b7e08c7080320c229888b5b`.
- Conteúdo recuperado: 37.371 caracteres.
- Foram examinados a matriz A154, os quatro planos candidatos, as 16 invariantes INV-155, o envelope de eventos, o modelo de concorrência, as regras de cobertura e suficiência, reabertura, exportação, interações I154, cenários T154 e contraprovas CP155.

A revisão é documental e delimitada ao Caderno 155 recuperado. Não é auditoria integral do repositório, não reexamina integralmente os Cadernos 001–154 e não inspeciona implementação.

Não foram criados fixtures. Não foi escrito, alterado ou inspecionado código. Não foram executados testes, simulações, benchmarks ou experimentos. Os cenários deste caderno são contraprovas de papel, não resultados observados.

## 3. Classificação dos achados

Gravidade documental:
- **CRÍTICO:** pode permitir uso indevido, ação não autorizada, perda de causalidade ou conclusão materialmente falsa.
- **ALTO:** pode comprometer coerência, sincronização, interpretação, rastreabilidade ou capacidade de recuperação.
- **MODERADO:** pode gerar custo, ambiguidade, incompatibilidade ou complexidade excessiva.
- **ESTRUTURAL:** atravessa a arquitetura e pode afetar múltiplos planos.

Estado de tratamento:
- **ABERTO:** sem resposta documental suficiente.
- **PARCIAL:** há proposta candidata, mas a falha permanece possível.
- **CONDICIONAL:** depende de decisão normativa, contexto ou evidência futura.
- **PENDENTE DE EVIDÊNCIA:** requer demonstração que não existe neste estágio.
- **PENDENTE DE DECISÃO DO AUTOR:** não cabe ao GPT-6 escolher a regra.

Nenhum achado é declarado fechado neste caderno. A identificação de uma falha não prova que ela exista em implementação; a descrição de uma correção não prova que a correção funcione.

## 4. Achados adversariais A156-01 a A156-36

### A156-01 — A separação lógica pode ser confundida com independência real
**Gravidade:** CRÍTICO / ESTRUTURAL  
**Falha:** quatro planos documentais podem consumir o mesmo banco, serviço, fonte, credencial ou premissa. A separação conceitual não oferece independência de evidência, execução ou custódia.  
**Contraexemplo:** quatro registros distintos são preenchidos por um único agente com base na mesma fonte comprometida.  
**Correção candidata:** declarar dependências comuns e distinguir separação semântica, organizacional, técnica, probatória e de autoridade.  
**Pendência:** quais formas de independência são exigidas para cada finalidade.

### A156-02 — Identificadores comuns podem criar acoplamento excessivo
**Gravidade:** ALTO  
**Falha:** exigir que todos os planos compartilhem identificador/versão idênticos pode tornar impossível representar fusões, divisões, agregações, sucessões ou objetos derivados.  
**Contraexemplo:** um resultado se divide em três versões e uma ação afeta apenas duas; o identificador comum não expressa a cardinalidade.  
**Correção candidata:** usar relações tipadas entre entidades e registros, com cardinalidade e linhagem explícitas; não pressupor relação 1:1.  
**Pendência:** modelo de identidade e relações.

### A156-03 — Os planos podem operar com granularidades incompatíveis
**Gravidade:** ALTO  
**Falha:** conhecimento pode referir-se a uma afirmação; execução, a uma operação; ação, a um alvo; uso, a um consumidor e finalidade. Um único estado global pode ser impossível.  
**Contraexemplo:** uma afirmação é sustentada para um subconjunto, a execução percorre um lote, a ação bloqueia um consumidor e o uso envolve várias finalidades.  
**Correção candidata:** declarar a unidade de análise de cada registro e os vínculos muitos-para-muitos entre unidades.  
**Pendência:** granularidade oficial por plano.

### A156-04 — Não inferência absoluta pode impedir dependências legítimas
**Gravidade:** ALTO / ESTRUTURAL  
**Falha:** INV-155-01 afirma que nenhum estado de um plano, isoladamente, determina outro. Interpretada de forma absoluta, pode impedir regras justificadas, como impedir uso irrestrito quando a autorização expirou.  
**Contraexemplo:** plano de uso mantém PERMITIDO_NO_ESCOPO após revogação formal da autorização, porque o plano não pode inferir estado do plano de ação.  
**Correção candidata:** substituir não inferência absoluta por proibição de inferência implícita; permitir transições derivadas apenas por regra explícita, versionada, rastreável e autorizada.  
**Pendência:** quais dependências entre planos são normativamente obrigatórias.

### A156-05 — A autonomia dos planos pode criar estados contraditórios
**Gravidade:** CRÍTICO  
**Falha:** cada plano pode atualizar independentemente sem uma regra de consistência temporal ou transacional.  
**Contraexemplo:** plano de uso diz PERMITIDO; plano epistêmico registra CONTESTADO; plano de ação registra BLOQUEIO executado.  
**Correção candidata:** definir consistência eventual/forte conforme finalidade, janela máxima de divergência, estado de sincronização e comportamento seguro enquanto houver divergência.  
**Pendência:** política de consistência e tolerância a atraso.

### A156-06 — A ordem de atualização dos planos pode mudar o resultado
**Gravidade:** ALTO  
**Falha:** atualizar primeiro uso e depois ação pode produzir janela de permissão que não existiria na ordem inversa.  
**Contraexemplo:** revogação é registrada, mas a decisão de uso só recebe o evento depois de uma consulta intermediária.  
**Correção candidata:** definir eventos causais, instante efetivo, instante de observação, versão de decisão e regra de consulta durante atualização.  
**Pendência:** garantias temporais e arquitetura de propagação.

### A156-07 — O ciclo de ação mistura estados de natureza diferente
**Gravidade:** ALTO  
**Falha:** RECOMENDADA, AUTORIZADA, DESPACHADA, APLICADA, COMPENSADA e REVOGADA não são necessariamente etapas lineares de uma única máquina. Uma ação pode ser parcialmente aplicada e depois contestada.  
**Contraexemplo:** ação foi aplicada em parte dos alvos; autorização é revogada; a máquina não consegue representar aplicação parcial e revogação posterior sem perder informação.  
**Correção candidata:** separar estado de autorização, estado de execução por alvo e estado de efeito/compensação; usar eventos e dimensões ortogonais.  
**Pendência:** modelo final de estados.

### A156-08 — Autorização vigente no início pode expirar durante a execução
**Gravidade:** CRÍTICO  
**Falha:** o Caderno 155 registra validade, mas não especifica a regra para ação longa que atravessa o vencimento ou a revogação.  
**Contraexemplo:** operação começa autorizada, continua após expiração e aplica efeito externo irreversível.  
**Correção candidata:** exigir política explícita de validade no início, durante e no momento de cada efeito; checkpoints de autorização quando necessários.  
**Pendência:** política de validade e interrupção.

### A156-09 — A autoridade pode estar autenticada, mas não ser legítima para aquela decisão
**Gravidade:** CRÍTICO  
**Falha:** identificação de ator e credencial não demonstram competência, ausência de conflito, delegação válida ou escopo de autoridade.  
**Contraexemplo:** credencial técnica válida executa bloqueio fora da alçada do titular.  
**Correção candidata:** separar autenticação, identidade, competência, delegação, conflito de interesses e autorização específica.  
**Pendência:** modelo de governança e autoridade.

### A156-10 — O mesmo ator pode recomendar, autorizar e confirmar
**Gravidade:** ALTO  
**Falha:** o contrato não exige separação de funções ou justifica quando acumulação é aceitável.  
**Contraexemplo:** o agente recomenda ação, autoriza a própria recomendação e declara seu próprio efeito confirmado.  
**Correção candidata:** registrar papéis por etapa e exigir segregação ou justificativa/controle compensatório segundo criticidade.  
**Pendência:** política de segregação de funções.

### A156-11 — “Efeito observado” pode depender de observador comprometido
**Gravidade:** CRÍTICO  
**Falha:** observar efeito não prova que o método de observação seja independente, íntegro ou adequado.  
**Contraexemplo:** o mesmo serviço que aplicou a ação emite o único sinal de que ela funcionou.  
**Correção candidata:** registrar método, fonte, dependências e limitações da observação; classificar confirmação como autodeclarada quando não houver verificação distinta.  
**Pendência:** limiar de independência por tipo de efeito.

### A156-12 — A ausência de efeito observável não significa ausência de efeito
**Gravidade:** ALTO  
**Falha:** telemetria ausente, atraso ou impossibilidade de observação podem produzir estado desconhecido, mas a arquitetura pode incentivar falsa conclusão negativa.  
**Contraexemplo:** consumidor offline não acusa recebimento; o painel apresenta “não aplicado”.  
**Correção candidata:** distinguir NÃO OBSERVADO, NÃO APLICADO COM EVIDÊNCIA e EFEITO DESCONHECIDO.  
**Pendência:** taxonomia e prazos de observação.

### A156-13 — A decisão de uso pode ficar obsoleta sem evento percebido
**Gravidade:** CRÍTICO  
**Falha:** uma permissão contextual pode continuar válida no registro mesmo depois de mudança na finalidade, consumidor, contexto ou evidência.  
**Contraexemplo:** resultado autorizado para pesquisa interna é reutilizado em decisão individual externa.  
**Correção candidata:** vincular autorização à finalidade, consumidor, contexto, versão e prazo; exigir reavaliação por alteração relevante.  
**Pendência:** catálogo de eventos que invalidam decisões de uso.

### A156-14 — Finalidade declarada pode ser falsa ou incompleta
**Gravidade:** ALTO  
**Falha:** o plano de uso confia na finalidade declarada pelo consumidor sem meios para verificar uso real ou mudança posterior.  
**Contraexemplo:** consumidor solicita uso analítico, mas aplica o resultado para negar serviço a uma pessoa.  
**Correção candidata:** distinguir finalidade declarada, finalidade autorizada e finalidade efetivamente observada quando observável; registrar limites de fiscalização.  
**Pendência:** governança, privacidade e controles de uso.

### A156-15 — Estados desconhecidos podem bloquear indefinidamente
**Gravidade:** ALTO  
**Falha:** preservar desconhecido é epistemicamente prudente, mas pode produzir paralisia se não houver revisão, prazo, escalonamento e autoridade para decidir sob incerteza.  
**Contraexemplo:** resultado permanece INDETERMINADO sem responsável, prazo ou procedimento de reavaliação.  
**Correção candidata:** associar desconhecido a proprietário da pendência, motivo, próximo passo, prazo de revisão e consequência de não resolver, sem converter desconhecido em zero ou sucesso.  
**Pendência:** política de escalonamento e tolerância ao risco.

### A156-16 — Uso permitido sob restrição pode não ser tecnicamente aplicável
**Gravidade:** ALTO  
**Falha:** restrições podem existir apenas em texto e não ser impostas ao consumidor.  
**Contraexemplo:** resultado é PERMITIDO_COM_RESTRIÇÕES, mas API não transmite restrições e o consumidor recebe apenas o valor.  
**Correção candidata:** distinguir restrição declarada, restrição tecnicamente aplicada e restrição verificada; falha de aplicação deve qualificar ou suspender a permissão.  
**Pendência:** enforcement e evidência por consumidor.

### A156-17 — Quatro planos podem duplicar dados e divergir
**Gravidade:** MODERADO / ALTO  
**Falha:** repetir versão, escopo, ator, tempo e evidência em registros separados cria inconsistência e custo de sincronização.  
**Contraexemplo:** um plano referencia versão 4 e outro versão 5 para o mesmo resultado sem declarar migração.  
**Correção candidata:** definir fonte autoritativa de cada atributo, referências imutáveis e regras de resolução de divergência.  
**Pendência:** arquitetura de dados e custo operacional.

### A156-18 — O modelo não define a semântica de transação entre planos
**Gravidade:** CRÍTICO  
**Falha:** não se sabe se atualização de dois ou mais planos deve ser atômica, eventual, compensatória ou independente.  
**Contraexemplo:** plano de ação registra bloqueio; falha impede atualizar plano de uso; ambos ficam incompatíveis.  
**Correção candidata:** classificar operações mult plano por atomicidade requerida, consistência, compensação e janela de divergência.  
**Pendência:** modelo transacional por classe de ação.

### A156-19 — O envelope de evento não define identidade estável nem escopo de unicidade
**Gravidade:** ALTO  
**Falha:** identificador global e identificador de origem não esclarecem quem garante unicidade, como se evita colisão e o que ocorre em migração.  
**Contraexemplo:** duas origens geram o mesmo ID local e o agregador deduplica eventos distintos.  
**Correção candidata:** namespace, emissor, geração, chave de idempotência e regra de colisão explícitos.  
**Pendência:** esquema de identidade e protocolo.

### A156-20 — Causalidade não é demonstrada por timestamp
**Gravidade:** CRÍTICO  
**Falha:** instante observado, instante válido e sequência de origem não bastam em todos os casos para estabelecer causalidade entre sistemas.  
**Contraexemplo:** relógios divergentes fazem evento posterior parecer anterior.  
**Correção candidata:** declarar quando a ordem é causalmente conhecida, parcialmente ordenada ou desconhecida; não inferir causalidade de timestamp isolado.  
**Pendência:** modelo temporal e evidência de sincronização.

### A156-21 — Eventos perdidos não são detectáveis apenas por histórico append-only
**Gravidade:** ALTO  
**Falha:** append-only preserva o que chegou, não prova que todos os eventos foram emitidos ou recebidos.  
**Contraexemplo:** uma origem omite evento e a trilha central continua íntegra.  
**Correção candidata:** mecanismos de sequência, reconciliação de lacunas, checkpoints e declaração explícita dos limites de completude.  
**Pendência:** prova de completude de fluxo.

### A156-22 — Deduplicação pode apagar eventos semanticamente distintos
**Gravidade:** ALTO  
**Falha:** mesma carga útil pode representar eventos diferentes em contextos ou tempos distintos.  
**Contraexemplo:** duas solicitações iguais foram emitidas por autoridades distintas e a deduplicação elimina uma.  
**Correção candidata:** deduplicar por identidade de evento e semântica de idempotência, nunca apenas por igualdade de conteúdo.  
**Pendência:** chave e janela de deduplicação.

### A156-23 — Retenção de eventos pode conflitar com privacidade e direito de eliminação
**Gravidade:** ALTO  
**Falha:** append-only não pode ser interpretado como retenção ilimitada de dados pessoais ou secretos.  
**Contraexemplo:** trilha preserva dados pessoais além da finalidade legítima.  
**Correção candidata:** separar evento, conteúdo sensível, referência protegida e prova mínima; prever expiração, anonimização ou eliminação com registro compatível.  
**Pendência:** política legal e de retenção.

### A156-24 — Reexecução pode não reproduzir o mesmo resultado
**Gravidade:** ALTO  
**Falha:** versão do procedimento, dados externos, aleatoriedade, relógio e dependências podem mudar entre execução original e repetição.  
**Contraexemplo:** a mesma operação repetida consulta fonte atualizada e gera resultado diferente.  
**Correção candidata:** registrar snapshot, dependências, parâmetros, sementes quando aplicável, ambiente e diferenças; distinguir reprodução exata de reexecução comparativa.  
**Pendência:** critérios de reprodutibilidade.

### A156-25 — O modelo de compensação pode criar segundo dano
**Gravidade:** CRÍTICO  
**Falha:** compensar um efeito não garante retorno ao estado anterior e pode produzir consequências adicionais.  
**Contraexemplo:** revogar uma permissão após uso indevido impede atividade legítima que dependia dela.  
**Correção candidata:** avaliação de impacto da compensação, autorização separada, efeitos colaterais e aceitação documentada de dano residual.  
**Pendência:** responsabilidade, governança e política de compensação.

### A156-26 — Bloqueio preventivo pode virar estado permanente por inércia
**Gravidade:** ALTO  
**Falha:** o plano de uso prevê suspensão, mas não define revisão periódica, prazo ou encerramento.  
**Contraexemplo:** bloqueio temporário permanece por meses sem reavaliação.  
**Correção candidata:** registrar motivo, autoridade, início, prazo, revisão, critérios de continuidade e saída.  
**Pendência:** prazos e autoridade de extensão.

### A156-27 — Permissão e bloqueio podem coexistir em escopos sobrepostos
**Gravidade:** CRÍTICO  
**Falha:** decisões de uso podem ser concedidas por diferentes autoridades, consumidores e finalidades, criando conflito.  
**Contraexemplo:** uma permissão geral e uma suspensão específica coexistem para o mesmo consumidor/resultado.  
**Correção candidata:** definir precedência por escopo, autoridade e tempo; quando não houver regra inequívoca, classificar conflito e impedir interpretação silenciosa.  
**Pendência:** hierarquia normativa de decisões.

### A156-28 — Não há política de propagação de contestação entre planos
**Gravidade:** ALTO  
**Falha:** uma contestação epistêmica pode afetar execução, ação e uso, mas não há regra geral sobre quais registros são reavaliados.  
**Contraexemplo:** afirmação contestada permanece sendo usada em relatório derivado.  
**Correção candidata:** matriz de dependências e gatilhos de reavaliação por finalidade; preservar decisão independente quando não afetada, com justificativa.  
**Pendência:** catálogo de dependências e impacto.

### A156-29 — Dependência circular entre planos pode impedir resolução
**Gravidade:** CRÍTICO / ESTRUTURAL  
**Falha:** decisão de uso depende de ação confirmada; ação depende de avaliação epistêmica; avaliação depende de resultado de execução; execução só inicia após autorização de uso.  
**Contraexemplo:** cada plano aguarda o outro e nenhum estado progride.  
**Correção candidata:** distinguir pré-condições, evidências produzidas e decisões; identificar ciclos de dependência, quebrá-los por decisão humana ou procedimento de inicialização explicitado, sem exceção oculta.  
**Pendência:** análise formal do grafo de dependências.

### A156-30 — O modelo pode confundir validade temporal com validade contextual
**Gravidade:** ALTO  
**Falha:** um resultado pode estar dentro do prazo, mas não ser válido para contexto alterado.  
**Contraexemplo:** permissão ainda não expirou, mas finalidade, público ou fonte mudou.  
**Correção candidata:** separar validade temporal, contextual, técnica e normativa; evento relevante pode invalidar uma dimensão sem invalidar as demais.  
**Pendência:** catálogo de condições de validade.

### A156-31 — O plano epistêmico pode misturar crença, evidência e decisão
**Gravidade:** CRÍTICO  
**Falha:** status como SUSTENTADO_NO_ESCOPO pode ocultar divergência entre observação, interpretação e decisão adjudicada.  
**Contraexemplo:** duas fontes conflitantes são resumidas em uma conclusão sem mostrar a regra de adjudicação.  
**Correção candidata:** separar observações, alegações, inferências, adjudicações e conclusões, cada qual com proveniência e responsável.  
**Pendência:** ontologia epistêmica e autoridade de adjudicação.

### A156-32 — Confiança qualitativa/quantitativa pode sugerir precisão inexistente
**Gravidade:** ALTO  
**Falha:** confidence_basis permite números sem calibração ou interpretação uniforme.  
**Contraexemplo:** “95% de confiança” é informado sem conjunto de validação, modelo ou definição.  
**Correção candidata:** não usar probabilidade sem semântica, método, calibração e limites; preferir justificativa qualitativa rastreável quando a quantificação não for defensável.  
**Pendência:** política de quantificação.

### A156-33 — A agregação de múltiplas afirmações pode ocultar contradições
**Gravidade:** ALTO  
**Falha:** um resultado pode conter afirmações sustentadas, contestadas e desconhecidas, mas uma etiqueta única reduz a heterogeneidade.  
**Contraexemplo:** painel mostra “sustentado” embora uma afirmação crítica esteja desconhecida.  
**Correção candidata:** manter estado por afirmação e regras de agregação contextualizadas, exibindo exceções críticas.  
**Pendência:** semântica de agregação.

### A156-34 — A arquitetura pode ser desproporcional ao problema
**Gravidade:** MODERADO / ESTRUTURAL  
**Falha:** quatro planos, múltiplas máquinas de estado e envelopes de eventos podem criar custo excessivo em sistemas simples.  
**Contraexemplo:** operação local reversível exige infraestrutura de governança complexa sem benefício proporcional.  
**Correção candidata:** perfis mínimos por risco e complexidade, sem eliminar invariantes essenciais; registrar justificativa de simplificação e limites.  
**Pendência:** política de proporcionalidade.

### A156-35 — A simplificação pode remover exatamente o controle necessário
**Gravidade:** CRÍTICO  
**Falha:** perfis mínimos podem ser usados para dispensar segregação, evidência ou reconciliação em situações críticas.  
**Contraexemplo:** ação irreversível é classificada como simples e dispensa confirmação independente.  
**Correção candidata:** critérios de escalonamento obrigatórios por irreversibilidade, impacto, exposição, incerteza e alcance.  
**Pendência:** matriz de criticidade e limiares.

### A156-36 — A própria revisão pode confirmar a arquitetura por viés de enquadramento
**Gravidade:** ESTRUTURAL  
**Falha:** os achados partem da premissa de quatro planos e podem não considerar uma arquitetura alternativa mais simples ou mais adequada.  
**Contraexemplo:** todas as correções tentam preservar os quatro planos mesmo quando um modelo de eventos e decisões com dimensões tipadas seria mais coerente.  
**Correção candidata:** comparar explicitamente alternativas: quatro planos, três planos, modelo de eventos com projeções, ou arquitetura híbrida. Nenhuma recebe preferência automática.  
**Pendência:** decisão arquitetural do autor após comparação de trade-offs.

## 5. Revisão adversarial das 16 invariantes INV-155

| Invariante | Resultado da revisão | Problema/condição de refutação | Tratamento candidato |
|---|---|---|---|
| INV-155-01 — não inferência | PARCIAL | Não inferência absoluta impede dependências obrigatórias e bloqueios coerentes. | Proibir inferência implícita; permitir derivação explícita, rastreável e autorizada. |
| INV-155-02 — recomendação ≠ autorização | MANTER COM REFINAMENTO | Não define delegação, autorização parcial, expiração ou revogação. | Registrar autoridade, escopo, validade e versão da autorização. |
| INV-155-03 — autorização ≠ execução | MANTER | Não define execução parcial ou iniciada antes de revogação. | Estado por alvo e evento de verificação de autorização. |
| INV-155-04 — confirmação por etapa | MANTER COM REFINAMENTO | Etapas podem não se aplicar; observador pode ser comprometido. | Evidência e método por etapa, com autodeclaração qualificada. |
| INV-155-05 — desconhecido preservado | MANTER COM REFINAMENTO | Pode gerar paralisia indefinida. | Responsável, prazo, escalonamento e revisão sem converter desconhecido em sucesso. |
| INV-155-06 — qualificação de escopo | MANTER | Não garante que o escopo seja adequado nem que exportação preserve todos os campos. | Acrescentar adequação, consumidor e verificação de perda semântica. |
| INV-155-07 — execução não prova suficiência | MANTER | Não define como suficiência será avaliada. | Critério por finalidade e evidência, reservado à governança. |
| INV-155-08 — ação preventiva não altera evidência | MANTER | Contenção pode gerar evidência nova sobre efeitos, mas não prova a hipótese inicial por si só. | Separar efeito observado da hipótese causal. |
| INV-155-09 — estado individual preservado | MANTER COM REFINAMENTO | Grande volume pode inviabilizar apresentação integral. | Resumo com exceções críticas, acesso ao detalhe e garantia de não apagamento. |
| INV-155-10 — histórico não sobrescrito | MANTER COM REFINAMENTO | Append-only pode conflitar com privacidade, retenção e correção de dado sensível. | Histórico lógico com retenção/minimização e eventos de correção. |
| INV-155-11 — causas múltiplas | MANTER | Não define causalidade, dependência nem composição. | Registrar relações tipadas e política explícita de conflito. |
| INV-155-12 — desconhecido ≠ não aplicável | MANTER | Taxonomia pode crescer e gerar consumidores incompatíveis. | Versionar estados e tratar valores desconhecidos conservadoramente. |
| INV-155-13 — evidência adequada | MANTER COM REFINAMENTO | “Adequada” não é operacionalizada e pode ser autodeclarada. | Critério por afirmação, método, fonte e finalidade. |
| INV-155-14 — uso contextual | MANTER COM REFINAMENTO | Finalidade declarada pode não corresponder ao uso real. | Distinguir finalidade declarada, autorizada e observável. |
| INV-155-15 — perda detectável | MANTER | Detecção não garante bloqueio ou compreensão pelo consumidor. | Definir consequência da incompatibilidade e prova de recepção do qualificador. |
| INV-155-16 — revogação qualificada | MANTER COM REFINAMENTO | Não garante propagação a consumidores offline ou desconhecidos. | Declarar alcance conhecido, não confirmado e impossível de alcançar. |

**Resultado:** nenhuma invariante é demonstrada operacionalmente. A revisão recomenda manter a maioria como princípios candidatos, mas reformular INV-155-01 e aprofundar INV-155-02, 04, 05, 06, 10, 13, 14 e 16. Isso não é aprovação normativa.

## 6. Interações adversariais I156-01 a I156-12

1. **I156-01 — Autorização expirada + ação parcial:** parte dos alvos foi atingida antes do vencimento e parte depois; a máquina deve preservar a fronteira temporal e a autoridade por efeito.
2. **I156-02 — Plano epistêmico contestado + uso permitido:** decisão de uso continua ativa durante atraso de propagação; testar janela de exposição e política de consistência.
3. **I156-03 — Mesma fonte + quatro planos:** a separação aparente cria falsa independência; testar dependência comum e contaminação.
4. **I156-04 — Finalidade declarada + finalidade real divergente:** a autorização é formalmente correta, mas aplicada fora do propósito.
5. **I156-05 — Evento duplicado + efeito irreversível:** retry pode duplicar ação quando confirmação do primeiro envio é incerta.
6. **I156-06 — Evento fora de ordem + revogação:** evento antigo reativa autorização ou estado já revogado.
7. **I156-07 — Compensação + dano colateral:** remediar uma ação cria novo dano e não restaura situação anterior.
8. **I156-08 — Desconhecido + prazo vencido:** sistema permanece indeterminado sem responsável ou decisão sob incerteza.
9. **I156-09 — Dois consumidores + escopos sobrepostos:** permissões conflitantes são aplicadas de modo diferente a cópias do mesmo resultado.
10. **I156-10 — Atualização mult plano + falha parcial:** uma parte da transação persiste e outra não, criando estado contraditório.
11. **I156-11 — Quatro planos + granularidade distinta:** afirmação, operação, alvo e consumidor não possuem correspondência 1:1.
12. **I156-12 — Arquitetura complexa + perfil simplificado:** simplificação remove o controle de maior consequência.

## 7. Cenários documentais de refutação T156-01 a T156-24

Todos são hipotéticos e não foram executados.

| Cenário | Estímulo | Falha a procurar | Resultado documental esperado |
|---|---|---|---|
| T156-01 | Autorização expira durante ação | Efeito posterior sem autoridade vigente | Efeito temporalmente separado; pendência/violação identificada |
| T156-02 | Contestação epistêmica chega com atraso | Uso continua irrestrito sem política de janela | Divergência temporal explicitada e regra de contenção aplicável |
| T156-03 | Quatro planos usam mesma fonte comprometida | Independência ilusória | Dependência comum registrada; nenhuma alegação de independência |
| T156-04 | Consumidor muda finalidade | Permissão original reutilizada | Nova finalidade exige avaliação/autorização |
| T156-05 | Reenvio após timeout | Efeito duplicado | Reconciliação antes de repetir efeito não idempotente |
| T156-06 | Evento antigo após revogação | Estado revogado reativado | Ordem causal/geração impede regressão silenciosa |
| T156-07 | Compensação afeta terceiro | Dano colateral não registrado | Efeito secundário e responsabilidade qualificados |
| T156-08 | Estado desconhecido sem responsável | Paralisia indefinida | Pendência, responsável, prazo e escalonamento |
| T156-09 | Permissões sobrepostas | Conflito de decisões | Conflito explícito; precedência só por regra autorizada |
| T156-10 | Persistência parcial entre planos | Contradição entre estados | Reconciliação e estado de consistência visíveis |
| T156-11 | Relação 1:N entre afirmação e resultados | Vínculo 1:1 perde objetos | Relações tipadas e cardinalidade preservadas |
| T156-12 | Agente acumula todos os papéis | Autocertificação de ação | Segregação ou controle compensatório documentado |
| T156-13 | Observador é o executor | Confirmação autodeclarada | Confirmação qualificada e dependência declarada |
| T156-14 | Ausência de telemetria | Não observado vira não aplicado | Estado desconhecido/observação indisponível |
| T156-15 | Exportação omite restrições | Uso fora das condições | Incompatibilidade ou perda semântica identificada |
| T156-16 | Evento omitido na origem | Histórico append-only incompleto | Lacuna de sequência detectada ou limite declarado |
| T156-17 | IDs locais colidem | Deduplicação elimina evento legítimo | Namespace e identidade distinguem origens |
| T156-18 | Dados sensíveis em log | Retenção ilimitada | Minimização e retenção compatível sem falsa promessa de apagamento |
| T156-19 | Reexecução usa fonte atualizada | Resultado diferente rotulado como reprodução | Reexecução comparativa, snapshot e diferenças registrados |
| T156-20 | Bloqueio preventivo sem revisão | Restrição permanente por inércia | Prazo e revisão obrigatórios |
| T156-21 | Uso autorizado para uma finalidade e negado para outra | Estado global contraditório | Decisão contextual por consumidor/finalidade |
| T156-22 | Dependência circular entre planos | Nenhum plano progride | Ciclo identificado e resolução explícita |
| T156-23 | Painel agrega estados mistos | Resumo oculta exceção crítica | Exceção crítica visível e detalhe acessível |
| T156-24 | Perfil simplificado em ação irreversível | Controle essencial removido | Escalonamento obrigatório por consequência |

## 8. Alternativas arquiteturais que não podem ser descartadas

A revisão não deve proteger a arquitetura de quatro planos apenas porque ela foi proposta no Caderno 155. Pelo menos quatro alternativas merecem comparação:

### Alternativa A — Quatro planos explícitos
Mantém os quatro planos como domínios separados, ligados por identificadores e eventos.  
**Vantagem possível:** clareza conceitual e separação de responsabilidades.  
**Risco:** sincronização complexa, duplicação e falsa autonomia.

### Alternativa B — Três planos
Combina execução e efeito/ação, mantendo conhecimento e uso separados.  
**Vantagem possível:** menos fronteiras e menor custo de coordenação.  
**Risco:** execução e consequência podem voltar a ser confundidas.

### Alternativa C — Registro de eventos com projeções tipadas
Mantém um histórico de eventos e constrói projeções epistêmicas, operacionais, de ação e de uso.  
**Vantagem possível:** histórico causal único e projeções independentes.  
**Risco:** evento central pode tornar-se ponto único de falha; projeções podem ficar atrasadas.

### Alternativa D — Arquitetura híbrida
Mantém dimensões lógicas distintas, mas permite compartilhamento de componentes conforme risco e finalidade.  
**Vantagem possível:** proporcionalidade e flexibilidade.  
**Risco:** fronteiras e exceções podem ficar difíceis de governar.

Nenhuma alternativa é escolhida neste caderno. A comparação deve considerar segurança, compreensibilidade, custo, latência, reversibilidade, auditabilidade, privacidade, falhas parciais e capacidade de contestação.

## 9. Questões estruturais ainda sem resposta

1. Os quatro planos são entidades persistentes ou apenas projeções de um registro de eventos?
2. Qual é a unidade mínima de identidade em cada plano?
3. Quais atributos têm fonte autoritativa e quais são apenas referências?
4. Quais transições exigem consistência imediata e quais toleram atraso?
5. O que ocorre quando autorização expira no meio de uma operação?
6. Como se representa efeito parcial por alvo e por etapa?
7. Como se resolve conflito entre duas autoridades legítimas?
8. Como se representa finalidade não verificável?
9. Como se limita a duração de desconhecido sem inventar certeza?
10. Como provar que eventos não foram omitidos?
11. Como se corrige uma trilha sem apagar a história e sem reter dados indevidos?
12. Como evitar dependência circular entre planos?
13. Quando a separação de funções é obrigatória?
14. Quais ações exigem observação independente?
15. Como se define um perfil simplificado sem eliminar controles críticos?
16. Quais critérios poderiam demonstrar que uma arquitetura alternativa é superior?

## 10. Critérios de reprovação do Caderno 155 e desta revisão

A arquitetura de quatro planos deve permanecer não aprovada se:
1. não houver regra para autorização expirada/revogada durante execução;
2. divergências entre planos puderem ficar invisíveis;
3. não for possível representar granularidades e relações N:M;
4. “não inferência” impedir controles necessários ou permitir dependências implícitas;
5. confirmação depender exclusivamente do próprio executor sem qualificação;
6. eventos perdidos e duplicados não puderem ser distinguidos;
7. ordem causal for inferida apenas por timestamp;
8. uso contextual depender exclusivamente da finalidade autodeclarada;
9. ações parciais e compensações não preservarem seus efeitos secundários;
10. conflito de permissões não tiver estado explícito;
11. desconhecido puder permanecer sem responsável, prazo ou revisão;
12. a complexidade não puder ser comparada com alternativas;
13. simplificação dispensar controles críticos sem justificativa;
14. o próprio processo de revisão tratar a arquitetura de quatro planos como premissa intocável.

A revisão deste Caderno 156 também deve ser reaberta se suas alternativas forem caricaturadas, se seus riscos forem tratados como fatos observados, ou se a lista de cenários for confundida com cobertura exaustiva.

## 11. Decisões reservadas ao autor

Permanecem reservadas ao autor:
- adotar quatro planos, três planos, eventos com projeções ou arquitetura híbrida;
- escolher identidade, granularidade e relações entre entidades;
- definir consistência temporal e tolerância a divergências;
- definir autoridade, delegação e segregação de funções;
- definir critérios de uso, finalidade e fiscalização;
- estabelecer limiares de contenção, bloqueio e revisão;
- escolher semântica de concorrência, idempotência e compensação;
- definir políticas de retenção, privacidade e reprodutibilidade;
- definir quais ações exigem confirmação independente;
- estabelecer proporcionalidade e perfis de complexidade;
- autorizar fixtures, implementação e testes futuros;
- determinar os critérios para eventual avanço de N2 a N3.

O GPT-6 não decide essas questões pelo autor.

## 12. Estado da revisão e preservação

- Caderno 155 recuperado diretamente do repositório e examinado no escopo declarado.
- 36 achados adversariais A156-01..A156-36 registrados.
- 16 invariantes INV-155 revisadas individualmente.
- 12 interações I156-01..I156-12 registradas.
- 24 cenários documentais T156-01..T156-24 propostos.
- Quatro alternativas arquiteturais comparadas conceitualmente, sem escolha.
- Nenhum achado declarado fechado.
- Nenhuma arquitetura aprovada.
- Nenhum fixture criado.
- Nenhum código escrito, alterado ou inspecionado.
- Nenhum teste, simulação, benchmark ou experimento executado.
- Nenhum resultado operacional observado, reproduzido ou validado.
- Nenhuma auditoria independente externa.
- P143-01 permanece **N2 — candidata documental em revisão**.

Este caderno não altera, substitui, renumera ou apaga as Fórmulas 001–122 nem os Cadernos Técnicos Experimentais 001–155.

## 13. Próxima etapa documental

**Caderno Técnico Experimental 157 — Matriz de resolução dos achados A156, comparação arquitetural e contrato de consistência entre planos.**

A próxima etapa deverá:
1. mapear individualmente A156-01..A156-36;
2. consolidar a revisão das 16 invariantes INV-155;
3. avaliar as interações I156 e os cenários T156;
4. comparar as quatro alternativas arquiteturais por critérios explícitos;
5. formalizar identidade, granularidade, relações e dependências;
6. propor contrato de consistência, concorrência, autorização e reconciliação;
7. testar documentalmente ciclos de dependência e transições temporais;
8. manter decisões normativas reservadas ao autor;
9. criar contraprovas contra a própria matriz de resolução;
10. manter N2 enquanto não houver evidência suficiente para avançar.

Não criar fixtures, não implementar código e não executar testes sem autorização expressa do autor.

**Princípio final:** separar conceitos não basta; é preciso demonstrar que suas relações são coerentes. Um plano não pode ser tratado como independente quando compartilha suas premissas, nem como sincronizado quando apenas recebeu nomes distintos. A arquitetura deve sobreviver aos conflitos, às falhas parciais, às mudanças de contexto e às tentativas de refutação — ou ser modificada.
