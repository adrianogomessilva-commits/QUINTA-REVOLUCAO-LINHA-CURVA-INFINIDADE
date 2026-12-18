# Caderno Técnico Experimental 130 — Errata controlada dos achados A129

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental controlada; propostas candidatas; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 129 — Revisão Adversarial Integrada do Caderno 128  
**Objeto examinado:** arquivo integral recuperado; Blob SHA `8bdcc526e1d137da33cd28ed237e1728fd223670`; 31.717 caracteres.

## 1. Objetivo e limites

Este caderno responde individualmente aos dez achados A129-01 a A129-10. As erratas E130 procuram transformar lacunas documentais em contratos candidatos mais explícitos, com separação de conceitos, invariantes, estados de incerteza, casos-limite, dependências e critérios para futura reavaliação.

As erratas não são decisões do autor, especificações congeladas, implementação, certificação ou demonstração de segurança. A formulação de uma regra neste documento não autoriza presumir sua adoção. Quando houver mais de uma solução normativa plausível, o texto registra opções e tradeoffs sem escolher em nome do autor.

**Limites:** Caderno 129 recuperado integralmente e examinado. Não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, computacional, criptográfica ou de segurança. Os cenários T130 são propostas, não experimentos. Esta revisão não é auditoria integral do repositório.

Preservar Fórmulas 001–122 e Cadernos 001–129 sem apagamento, substituição ou renumeração. O Caderno 130 é aditivo. A autoria e as decisões normativas permanecem com Adriano Gomes da Silva.

## 2. Convenções e princípios de controle

- **Identidade de bytes:** igualdade de uma representação binária exata.
- **Identidade semântica:** equivalência segundo regras normativas explicitamente versionadas; não decorre automaticamente de digest igual ou diferente.
- **Identidade de implementação:** identificação de código, compilação, configuração e ambiente relevantes.
- **Identidade de aprovação:** vínculo com decisão, autoridade, escopo e período de validade.
- **Evidência causal:** evidência que sustenta uma relação entre entradas, processo e saída, dentro de um modelo de ameaça declarado; integridade isolada não basta.
- **Resultado exato/aproximado/parcial:** categorias distintas, não intercambiáveis.
- **INDETERMINADO:** não há base suficiente para uma conclusão afirmativa ou negativa.
- **ABERTO:** achado sem demonstração suficiente de atendimento aos critérios de reavaliação.
- **Contrato candidato:** proposta sujeita à decisão do autor.
- **Critério de saída:** condição para iniciar reavaliação; não encerra automaticamente um achado.

Princípios gerais:
1. ausência de evidência não é evidência de ausência;
2. desconhecido não é zero, falso, vazio ou concluído;
3. digest não prova legitimidade, semântica, causalidade ou completude;
4. evento histórico não é apagado por correção posterior;
5. estados de entidades diferentes não devem ser colapsados em um selo único;
6. nenhuma garantia pode exceder o escopo da evidência;
7. transição bloqueada deve permanecer visível, não ser contornada silenciosamente.

## 3. Erratas controladas E130

### E130-01 — Identidade em camadas, canonicalização semântica e precedência normativa

**Achado respondido:** A129-01 (P0).  
**Objetivo:** impedir que igualdade de nome, digest, versão ou representação seja interpretada como equivalência semântica e aprovação legítima.

**Contrato candidato:**
1. Cada perfil deve declarar separadamente: identificador lógico; versão; representação original; regra e versão de canonicalização; identidade de bytes; identidade semântica; identidade da implementação consumidora; identidade da decisão de aprovação.
2. A regra de canonicalização deve ser determinística e versionada. Deve definir codificação, normalização Unicode quando aplicável, ordenação de campos, representação numérica, unidades, aliases, valores padrão, campos ausentes, campos nulos, extensões e tratamento de campos desconhecidos.
3. A definição deve declarar se campo omitido, nulo, vazio e valor padrão são semanticamente distintos. Não se permite inferir equivalência por conveniência do parser.
4. Extensões devem ter política explícita: rejeitar, preservar sem interpretar, interpretar sob namespace/versionamento ou encaminhar para tratamento específico. Consumidores não podem aplicar silenciosamente semântica divergente.
5. O digest deve identificar a camada que resume: bytes originais, forma canonicalizada ou outro objeto definido. O algoritmo e sua versão são metadados do cálculo, não prova de aprovação.
6. Equivalência semântica só pode ser afirmada segundo relação normativa explícita, com versão, escopo e vetores de conformidade. Digest diferente não prova automaticamente semântica diferente; digest igual não prova correção.
7. A aprovação deve apontar para a definição exata, versão, autoridade, escopo, data/intervalo de validade e eventuais restrições. Uma versão tecnicamente parseável não é necessariamente aprovada.
8. Negociação deve registrar oferta, capacidades declaradas, capacidades verificadas, decisão e perfil efetivamente aplicado. Falha de negociação, incompatibilidade ou autoridade contestada bloqueia a conclusão afirmativa de equivalência.
9. Migração deve preservar original, canonicalizado, ferramenta, versão, parâmetros, resultado e perdas conhecidas. A migração cria novo objeto derivado, não reescreve o original.
10. Vetores de teste devem incluir casos positivos, negativos, ambíguos e adversariais; a aprovação do corpus não prova ausência de defeitos fora dele.

**Invariantes candidatos:**
- igualdade de bytes, equivalência semântica, compatibilidade de implementação e aprovação são predicados separados;
- nenhum campo material recebe default implícito fora da definição;
- divergência não resolvida produz INDETERMINADO ou rejeição, conforme política aprovada;
- retirada ou revogação de aprovação não reescreve a identidade histórica do perfil;
- consumidor não declara conformidade além do escopo efetivamente demonstrado.

**Opções e tradeoffs reservados:** canonicalização estrita pode facilitar interoperabilidade determinística, mas rejeitar extensões futuras; preservação de extensões desconhecidas pode aumentar compatibilidade, mas exige impedir interpretação silenciosa; equivalência semântica pode ser decidida por regras formais ou por declaração versionada de autoridade. A escolha cabe ao autor.

**Casos-limite:** número representado como 1, 1.0 ou notação exponencial; texto Unicode visualmente equivalente; campo omitido versus nulo; extensão desconhecida; mudança do parser sem alteração do perfil; digest idêntico sob autoridade contestada.

**Dependências:** E130-04 e E130-10; também E130-02.

**Critérios de saída:** modelo de identidade em camadas; especificação versionada de canonicalização; política de defaults/extensões; relação semântica definida; vetores normativos e negativos; registro de aprovação/retirada; decisão explícita do autor.

**Estado:** A129-01 permanece ABERTO.

### E130-02 — Alegações de execução decompostas e evidência causal com modelo de ameaça

**Achado respondido:** A129-02 (P0).  
**Objetivo:** evitar que integridade de recibos ou digests seja apresentada como prova total de causalidade, completude ou correção.

**Contrato candidato:**
1. Toda alegação de execução deve ser decomposta em predicados verificáveis: identidade da execução; integridade dos artefatos; origem; vínculo entre entradas e saídas; parâmetros efetivos; identidade da ferramenta; ambiente; autoridade; completude do registro; e semântica do resultado.
2. Cada predicado deve declarar evidência exigida, fonte, método de verificação, escopo, premissas, limitações e estado. Um predicado não comprovado não pode ser inferido a partir de outro.
3. O envelope deve vincular entradas efetivamente consumidas, não apenas caminhos ou nomes declarados. Quando a leitura real não puder ser observada, a alegação deve ser limitada e marcada como não demonstrada.
4. O registro deve distinguir artefato declarado, artefato disponibilizado, artefato efetivamente consumido e artefato produzido. Cada categoria possui identidade e proveniência próprias.
5. A atestação deve declarar exatamente o que observou, o que não observou, raiz de confiança, versão do mecanismo, escopo de medição, instante ou intervalo, desafio/nonce quando aplicável e limites conhecidos.
6. O modelo de ameaça deve considerar executor comprometido, host comprometido, coletor comprometido, relógio incorreto, chave comprometida, replay, substituição de arquivo, canal intermediário e evidência tardia.
7. Chaves e raízes de confiança devem ter ciclo de vida versionado: criação, escopo, uso, rotação, suspensão, revogação, comprometimento alegado/confirmado e período de validade. A reavaliação histórica deve distinguir validade no momento do evento e conhecimento posterior do comprometimento.
8. Recibo válido demonstra, no máximo, a declaração assinada sob as premissas da chave e do protocolo; não prova automaticamente que o mundo externo corresponde à declaração.
9. Conflito de evidências deve permanecer explícito. Não escolher a evidência mais recente, mais conveniente ou mais assinada sem regra de precedência aprovada.
10. Estados possíveis incluem: evidência íntegra e vinculada; vínculo parcial; origem não demonstrada; conflito; incompleta; revogada; tardia; e INDETERMINADO.

**Invariantes candidatos:**
- digest não substitui vínculo causal;
- assinatura não substitui legitimidade da chave;
- atestação não prova propriedades fora do escopo medido;
- entrada declarada não equivale a entrada consumida;
- evidência ausente não equivale a execução bem-sucedida;
- alteração posterior da confiança gera reavaliação rastreável, não apagamento histórico.

**Casos-limite:** arquivo trocado após hash e antes do consumo; atestação do host sem atestação do processo; chave comprometida após execução; recibo duplicado; coletor que omite erro; saída produzida parcialmente antes de interrupção.

**Dependências:** E130-01, E130-04, E130-06, E130-09 e E130-10.

**Critérios de saída:** catálogo de alegações; matriz alegação/evidência; modelo de ameaça; ciclo de vida de confiança; política de conflito e reavaliação histórica; exemplos de evidência parcial; decisão explícita do autor.

**Estado:** A129-02 permanece ABERTO.

### E130-03 — Semântica de resultados exatos, aproximados, parciais e quiescentes

**Achado respondido:** A129-03 (P0).  
**Objetivo:** impedir que interrupção, estabilização temporária ou limite de recursos sejam confundidos com convergência matemática.

**Contrato candidato:**
1. Cada classe de operação sobre grafo deve declarar domínio, ordem, operador, função de transferência, atualização, critério de igualdade, métrica quando aplicável, condição de terminação e semântica de resultado.
2. O resultado deve ser tipado como: exato demonstrado; aproximado com limite de erro declarado; parcial; interrompido; estável sob snapshot específico; não convergente; ou INDETERMINADO. O vocabulário final depende de aprovação.
3. Resultado aproximado deve indicar métrica, tolerância, método de estimativa de erro, limites de validade e se o limite é provado ou apenas observado empiricamente.
4. Quiescência operacional exige definição de universo de trabalho, filas, mensagens em trânsito, produtores ativos, retries e janela de observação. Fila momentaneamente vazia não prova ausência de trabalho futuro.
5. O snapshot do grafo deve identificar versão, universo, janela temporal e política para mutações concorrentes. Sem snapshot consistente, resultado deve declarar o limite.
6. Limite de tempo, memória, iteração, custo ou recursos deve produzir estado parcial/interrompido, salvo se a classe de operação demonstrar formalmente que o critério de conclusão já foi satisfeito.
7. Retomada deve indicar se continua o mesmo cálculo, cria nova execução ou recalcula; preservar checkpoint, versão do grafo, operador, estado e parâmetros.
8. Múltiplos pontos fixos, ciclos, oscilação e não unicidade devem ser tratados segundo semântica específica. Não selecionar arbitrariamente um resultado sem regra aprovada.
9. A ordem de atualização deve ser especificada quando afetar resultado. Se independência de ordem for alegada, deve existir justificativa matemática e teste apropriado futuro.
10. Painéis devem apresentar tipo de resultado e cobertura, nunca somente um número agregado sem qualificação.

**Invariantes candidatos:**
- parcial não é final;
- limite atingido não é convergência;
- quiescência depende do contrato do sistema distribuído;
- aproximação não é exatidão;
- alteração do grafo invalida resultado incompatível;
- nenhum ponto fixo é presumido sem definição e critério de verificação.

**Opções e tradeoffs reservados:** interromper conservadoramente preserva rigor, mas reduz disponibilidade; aproximação pode permitir uso prático, mas exige tolerância e erro explícitos; cálculo por snapshot melhora reprodutibilidade, mas pode não representar estado mais recente. O autor decide a política por domínio.

**Casos-limite:** fila vazia com mensagem em trânsito; limite de memória antes de estabilização; operador não monotônico; múltiplos pontos fixos; atualização concorrente de aresta; tolerância numérica não especificada; retomada a partir de checkpoint incompatível.

**Dependências:** E130-05, E130-07, E130-09 e E130-10.

**Critérios de saída:** catálogo de tipos de resultado; semântica por classe de grafo; contrato de snapshot/quiescência; política de limites e retomada; métrica/tolerância quando aplicável; exemplos formais; decisão explícita do autor.

**Estado:** A129-03 permanece ABERTO.

### E130-04 — Bootstrap de autoridade, escopos e suspensão segura sem sucessor presumido

**Achado respondido:** A129-04 (P0).  
**Objetivo:** impedir autoproclamação de sucessor ou resolução técnica indevida de conflito institucional.

**Contrato candidato:**
1. Distinguir autoridade técnica, autoridade normativa, autoridade operacional e legitimidade institucional. Uma dimensão não prova automaticamente as demais.
2. Cada autoridade deve declarar escopo, domínio, poderes, limites, origem de reconhecimento, período de validade e processo de contestação.
3. O mecanismo de bootstrap deve ser documentado antes de depender de uma cadeia de autoridade já estabelecida. Se não houver raiz inicial reconhecida, o sistema deve declarar essa ausência, não fabricá-la.
4. Sucessão exige regra anterior, evidência de cumprimento, escopo e registro de dissenso. Assinatura tecnicamente válida não resolve, por si só, legitimidade ou jurisdição.
5. Autoridades com escopos sobrepostos devem ser tratadas por regra de precedência previamente aprovada ou como conflito não resolvido.
6. Contestação deve distinguir alegação, indício, evidência corroborada e comprometimento confirmado. A contestação não prova automaticamente comprometimento; ausência de prova não restaura automaticamente confiança.
7. Quando não houver autoridade legítima demonstrável, o modo seguro pode ser suspensão, leitura histórica, preservação de evidência ou operação estritamente limitada; não deve permitir novas ações irreversíveis por omissão.
8. Poder emergencial deve ter escopo, responsável, justificativa, prazo ou condição de expiração, trilha de auditoria e revisão. Expiração não pode depender de relógio sem confiança adequada.
9. Recuperação fora de banda só pode ser reconhecida se sua legitimidade, integridade e escopo tiverem sido definidos previamente; “fora de banda” não significa automaticamente confiável.
10. Atos históricos praticados durante contestação permanecem registrados e são reavaliados sob critérios explícitos; não são apagados nem automaticamente anulados.

**Invariantes candidatos:**
- autoridade não se legitima exclusivamente por declarar-se legítima;
- ausência de sucessor não autoriza inventar sucessor;
- conflito de escopo permanece visível;
- operação irreversível exige autoridade demonstrável;
- suspensão pode ser estado válido e duradouro;
- validade técnica e legitimidade normativa permanecem separadas.

**Opções e tradeoffs reservados:** múltiplas autoridades podem aumentar resiliência, mas complicam resolução de conflitos; autoridade única pode simplificar governança, mas criar ponto de falha; suspensão conservadora reduz risco de decisão ilegítima, mas afeta disponibilidade. Nenhuma opção é selecionada neste caderno.

**Casos-limite:** duas cadeias de sucessão assinadas; raiz comprometida sem sucessor; autoridade offline; emergência após expiração; jurisdições sobrepostas; recuperação por canal alternativo sem prova suficiente.

**Dependências:** E130-01, E130-02, E130-08 e E130-10.

**Critérios de saída:** modelo de autoridade e escopos; bootstrap documentado; processo de contestação/sucessão; regra de conflito; política de suspensão e emergência; reavaliação histórica; decisão explícita do autor.

**Estado:** A129-04 permanece ABERTO.

### E130-05 — Universo versionado, denominador auditável e tratamento explícito de inacessibilidade

**Achado respondido:** A129-05 (P1).  
**Objetivo:** impedir métricas de cobertura sem denominador estável ou com população inacessível ocultada.

**Contrato candidato:**
1. Cada universo deve possuir identificador, versão, definição, proprietário ou fonte de autoridade, escopo, período de validade e regra de inclusão/exclusão.
2. Registrar separadamente universo pretendido, universo declarado pela fonte, universo enumerável, itens observados, adquiridos, validados, inacessíveis, excluídos, duplicados, removidos e desconhecidos.
3. Cada item deve ter identidade estável no escopo declarado e tratamento de reutilização de identificador, tombstone, fusão, divisão e reclassificação.
4. A coleta deve registrar janela temporal, método, filtros, permissões, cursor/paginação, snapshot, consistência e mutações conhecidas.
5. Quando não houver snapshot consistente, declarar que a coleta representa uma janela mutável; não inferir completude instantânea.
6. Contagens fornecidas pela própria origem devem ser identificadas como declarações da origem e reconciliadas quando possível; não são denominador independente por si só.
7. Inacessível, desconhecido, não enumerado e inexistente são estados diferentes. Nenhum pode ser convertido silenciosamente em zero ou excluído do denominador.
8. Toda métrica de cobertura deve expor numerador, denominador, definição, versão do universo, instante/janela, método, itens excluídos e limites.
9. Se o denominador não puder ser demonstrado, não publicar percentual de cobertura conclusivo. Pode-se apresentar contagem observada com qualificação.
10. Descobertas posteriores geram nova versão ou adendo, preservando manifesto e resultado anteriores.

**Invariantes candidatos:**
- universo observado não define sozinho o universo pretendido;
- item inacessível não equivale a inexistente;
- fim da paginação não prova completude;
- denominador mutável exige versão e janela;
- cobertura sem denominador demonstrável permanece INDETERMINADA.

**Casos-limite:** item removido durante paginação; identificador reutilizado; filtro invisível; total divergente; snapshot expirado; permissão parcial; itens criados e removidos dentro da janela; inventário externo desatualizado.

**Dependências:** E130-02, E130-03, E130-06, E130-07, E130-08 e E130-09.

**Critérios de saída:** modelo versionado de universo; taxonomia de itens e inacessibilidade; política de snapshot e mutação; fórmula e apresentação de cobertura; reconciliação de contagens; exemplos de universo incompleto; decisão explícita do autor.

**Estado:** A129-05 permanece ABERTO.

### E130-06 — Modelo temporal multidimensional e reconstrução histórica sem sobrescrita

**Achado respondido:** A129-06 (P1).  
**Objetivo:** impedir que data declarada, evento, recepção, registro, validação e conhecimento sejam confundidos.

**Contrato candidato:**
1. Para cada evento ou evidência, registrar separadamente quando aplicável: tempo alegado do evento; tempo observado; tempo de recepção; tempo de registro; tempo de validação; tempo da inferência; e tempo de alteração do registro.
2. Cada marca temporal deve declarar origem, fuso/escala, precisão, método de sincronização e incerteza conhecida. Se desconhecidos, registrar desconhecido.
3. Quando a precisão não permitir ordenação total, representar intervalo ou relação de ordem parcial; não inventar sequência exata.
4. “Conhecido por agente” exige evidência apropriada de disponibilidade/recepção e deve identificar agente, escopo e momento. Data impressa em documento não prova recepção naquela data.
5. Reconstrução contemporânea e reconstrução retrospectiva são objetos distintos. A retrospectiva deve indicar evidências posteriores que a alteraram.
6. Correções criam nova versão ou evento de correção com autor, motivo, evidência, momento e relação com versão anterior. O registro histórico original permanece preservado.
7. Conflitos de relógio, fusos, fontes ou testemunhos não são resolvidos apenas pela data mais precisa ou mais recente.
8. Uma conclusão temporal deve distinguir fato temporal sustentado, alegação temporal, inferência e indeterminação.
9. Evidência tardia pode alterar interpretação atual sem afirmar que a informação era conhecida anteriormente.
10. Painéis devem indicar o referencial temporal e a incerteza quando isso afetar a conclusão.

**Invariantes candidatos:**
- tempo do evento não é tempo de recepção;
- registro posterior não reescreve conhecimento anterior;
- ausência de confirmação de recepção não prova desconhecimento;
- ordem parcial não deve ser convertida em cronologia exata;
- correção preserva versões e justificativas.

**Casos-limite:** documento datado antes de ser recebido; relógio com desvio desconhecido; evento com duração; evidência retroativa; fuso incorreto; dois testemunhos conflitantes; correção feita após decisão.

**Dependências:** E130-02, E130-04, E130-05, E130-09 e E130-10.

**Critérios de saída:** esquema temporal; vocabulário de conhecimento/recepção; política de incerteza e ordem parcial; versionamento de reconstrução; tratamento de conflito e evidência tardia; decisão explícita do autor.

**Estado:** A129-06 permanece ABERTO.

### E130-07 — Fronteira de controle downstream e níveis de confirmação por destino

**Achado respondido:** A129-07 (P1).  
**Objetivo:** limitar declarações sobre derivados e efeitos externos ao que pode ser observado e evidenciado.

**Contrato candidato:**
1. Cada objeto deve declarar domínio de controle, destinos conhecidos, destinos desconhecidos, relações de derivação e limites de observabilidade.
2. A linhagem deve admitir múltiplas origens, transformações, agregações, divisões, exportações, caches, backups e cópias externas, quando relevantes.
3. Cada destino deve ter identidade, versão, responsável ou provedor, interface, escopo contratual, política de retenção conhecida e grau de observabilidade.
4. Ações devem ser tipadas separadamente: impedir novo uso; revogar acesso; invalidar logicamente; solicitar eliminação; confirmar recebimento; confirmar execução; verificar resultado; e confirmar eliminação física, quando demonstrável.
5. Confirmação deve indicar objeto/versão, destino, ação, escopo, método, momento, evidência e limitações. Confirmação genérica não se propaga automaticamente a derivados.
6. Estados de confirmação devem incluir: não solicitado; solicitado; recebido; em processamento; concluído segundo declaração do destino; verificado independentemente; falhou; parcialmente concluído; não observável; e INDETERMINADO.
7. Cópias fora do domínio controlado devem ser reportadas como fora da fronteira, não presumidas inexistentes nem concluídas.
8. Exceções de retenção devem indicar base, escopo, prazo, autoridade, salvaguarda e revisão; retenção não equivale a eliminação.
9. Agregação global deve declarar cobertura do grafo de linhagem e destinos. Destino desconhecido impede alegação global irrestrita.
10. A linguagem pública de status deve corresponder ao nível de evidência, evitando “apagado” quando só existe protocolo de solicitação.

**Invariantes candidatos:**
- pedido aceito não equivale a ação concluída;
- ação concluída segundo provedor não equivale automaticamente a verificação independente;
- destino desconhecido não é concluído;
- invalidação lógica não equivale a eliminação física;
- confirmação não se propaga para todos os derivados sem prova de alcance.

**Casos-limite:** backup imutável; cache offline; exportação por usuário; derivado agregado sem linhagem completa; provedor sem recibo por objeto; confirmação de recebimento sem conclusão; obrigação externa de retenção.

**Dependências:** E130-05, E130-08, E130-09 e E130-10.

**Critérios de saída:** modelo de fronteira e destinos; taxonomia de ações e confirmações; política de linhagem incompleta; regra de agregação; vocabulário de status; decisão explícita do autor.

**Estado:** A129-07 permanece ABERTO.

### E130-08 — Operações externas classificadas por idempotência, reversibilidade e incerteza remota

**Achado respondido:** A129-08 (P1).  
**Objetivo:** impedir retry ou compensação automática quando o efeito remoto é desconhecido ou irreversível.

**Contrato candidato:**
1. Cada classe de operação deve declarar idempotência, reversibilidade, observabilidade, impacto, escopo, provedor e possibilidade de consulta conclusiva.
2. Distinguir pedido preparado, enviado, recebido, aceito, processado, efeito confirmado, efeito parcialmente aplicado, falha confirmada e efeito remoto desconhecido.
3. Timeout ou perda de resposta não equivale a falha remota; retry não deve ser automático sem política compatível com a classe.
4. Se o provedor oferecer chave de idempotência, registrar escopo, duração, regras de reutilização e evidência de que o provedor a aplica. Não presumir garantia além do contrato documentado.
5. Se não houver consulta conclusiva nem idempotência verificável, operações potencialmente irreversíveis entram em estado de incerteza e exigem contenção ou decisão humana conforme política aprovada.
6. Compensação é novo evento, com identidade e evidência próprias; não apaga nem reescreve o efeito anterior.
7. A compensação deve declarar se é completa, parcial, aproximada ou impossível, bem como efeitos downstream já desencadeados.
8. Restauração e retry devem reconciliar recibos tardios, operações pendentes e eventos posteriores ao backup. Não gerar nova identidade lógica para contornar ambiguidade.
9. Operações concorrentes sobre o mesmo recurso devem declarar mecanismo de serialização, fencing ou política de conflito.
10. Relatórios devem preservar estados desconhecidos e evitar alegação “exatamente uma vez” sem garantia demonstrável no escopo do provedor.

**Invariantes candidatos:**
- timeout não prova ausência de efeito;
- retry não é seguro por padrão;
- compensação não apaga histórico;
- efeito remoto desconhecido não equivale a falha;
- idempotência é relativa ao provedor, chave, operação e janela.

**Opções e tradeoffs reservados:** retry automático melhora disponibilidade, mas pode duplicar efeitos; suspensão conservadora reduz duplicação, mas pode atrasar operações; reconciliação manual exige recursos e governança. A política final deve ser definida por classe de impacto pelo autor.

**Casos-limite:** publicação externa processada com resposta perdida; cancelamento após efeito downstream; chave de idempotência expirada; restauração antiga; recibo tardio; compensação parcial; provedor que não oferece consulta.

**Dependências:** E130-02, E130-04, E130-05, E130-07 e E130-10.

**Critérios de saída:** taxonomia de operações; política de retry; estados remotos; semântica de compensação; reconciliação após restauração; classes de impacto e aprovação humana; decisão explícita do autor.

**Estado:** A129-08 permanece ABERTO.

### E130-09 — Dependência probatória desconhecida, evidência negativa e independência por dimensão

**Achado respondido:** A129-09 (P1).  
**Objetivo:** evitar que quantidade de fontes ou ausência de dependência encontrada seja convertida em independência demonstrada.

**Contrato candidato:**
1. A avaliação deve declarar alegação, dimensão, período, finalidade, universo de fontes, método de busca e limites de acesso.
2. Relações entre fontes devem ser classificadas como: dependência demonstrada; dependência provável/suspeita; independência sustentada no escopo investigado; não investigada; evidência contraditória; ou não aplicável. Vocabulário final depende de aprovação.
3. A ausência de dependência encontrada deve ser relatada como resultado de uma busca com cobertura e método definidos, nunca como prova universal de ausência.
4. Dependências podem envolver origem de dados, coleta, sensor, modelo, equipe, financiamento, propriedade, infraestrutura, autoridade, método, publicação, tradução ou cadeia de transformação.
5. Fontes derivadas, republicações e relatórios que compartilham a mesma base primária não contam automaticamente como confirmações independentes.
6. A investigação deve registrar profundidade, período, fontes consultadas, lacunas de acesso e relações não verificáveis.
7. Evidência negativa deve especificar qual hipótese foi testada, em qual universo, com qual sensibilidade e limites. “Não encontrado” não equivale a “não existe”.
8. Contradições devem ser preservadas por alegação e dimensão; não se deve descartá-las por maioria numérica.
9. A síntese deve apresentar cobertura e dependências desconhecidas. Não gerar escore agregado sem método, pesos, validação e aprovação explícitos.
10. Uma fonte pode ser independente em uma dimensão e dependente em outra; a classificação não se propaga entre dimensões.

**Invariantes candidatos:**
- número de documentos não substitui independência de origem;
- desconhecido não é independente;
- ausência de evidência não é evidência de ausência;
- dependência parcial não elimina automaticamente todo valor probatório, mas limita o escopo da conclusão;
- síntese não apaga contradições nem lacunas de cobertura.

**Casos-limite:** múltiplas instituições reproduzem uma base; auditorias compartilham fornecedor; sensores distintos usam mesma infraestrutura; relações societárias inacessíveis; fontes parcialmente independentes; busca negativa com universo incompleto.

**Dependências:** E130-01, E130-02, E130-04, E130-05, E130-06 e E130-07.

**Critérios de saída:** matriz por alegação/dimensão; taxonomia de dependências; protocolo de busca e evidência negativa; cobertura e limites; regra de síntese; decisão explícita do autor.

**Estado:** A129-09 permanece ABERTO.

### E130-10 — Máquina de estados por eventos, concorrência e invariantes globais versionadas

**Achado respondido:** A129-10 (P0).  
**Objetivo:** impedir que transições localmente válidas produzam estado global incoerente ou que decisões antigas permaneçam válidas após mudança material de dependência.

**Contrato candidato:**
1. Cada entidade possui identidade, versão, ciclo de vida e eventos próprios. Entidades diferentes não compartilham estados por simples conveniência.
2. Toda transição deve declarar estado anterior, estado posterior, precondições, autoridade, escopo, versão das dependências, evidência, instante/intervalo, justificativa e eventuais dissensos.
3. Eventos são aditivos e ordenados segundo semântica temporal declarada. Quando a ordem total não puder ser demonstrada, preservar ordem parcial e conflitos.
4. Invariantes globais devem ser expressos como condições verificáveis sobre entidades e relações, com versão, escopo e dependências.
5. Mudança material de perfil, autoridade, universo, evidência, ferramenta ou dependência deve disparar avaliação de validade das decisões derivadas. Não se presume que aprovação anterior continue válida sem reavaliação.
6. Decisões devem distinguir validade histórica no momento em que foram tomadas e validade atual sob evidência e regras vigentes.
7. Transições concorrentes devem ter política explícita: serialização, rejeição, resolução por autoridade, quarentena ou INDETERMINADO. Não aceitar “última gravação vence” como regra implícita.
8. Revogação, expiração, suspensão e rollback devem ser eventos com escopo e efeito definidos. Rollback não apaga evento nem prova que efeitos externos foram revertidos.
9. Exceções devem declarar autoridade, justificativa, prazo/condição de expiração, dependências afetadas e revisão. Exceção não pode satisfazer silenciosamente requisito bloqueante.
10. Painéis devem mostrar estados por dimensão, dependências abertas, versão da evidência e data de validade; qualquer síntese global exige regra aprovada e explicitação de limitações.
11. Reabertura preserva o estado anterior, registra evidência nova e determina quais decisões dependentes precisam ser reavaliadas.
12. A máquina deve admitir estados não resolvidos duradouros, sem forçar avanço artificial para “aprovado”, “concluído” ou “maduro”.

**Invariantes candidatos:**
- publicação não equivale a aprovação;
- aprovação não equivale a implementação;
- implementação não equivale a teste;
- teste interno não equivale a validação independente;
- dependência bloqueante não é ignorada;
- validade histórica não implica validade atual;
- transição concorrente conflitante não é resolvida silenciosamente;
- rollback não apaga o histórico nem garante reversão externa.

**Dependências:** E130-01 a E130-09. A dependência é transversal e pode gerar circularidade; o núcleo de estados aqui descrito é apenas um contrato candidato de coordenação, não uma decisão normativa superior aos demais.

**Casos-limite:** autoridade suspensa durante execução; perfil revogado após início; universo alterado após cálculo; evidência expirada durante aprovação; duas regiões atualizam o mesmo estado; rollback após efeito externo irreversível; reabertura de achado já encerrado.

**Critérios de saída:** modelo de entidades/eventos; catálogo de transições; invariantes globais; política de concorrência e revalidação; semântica histórica/atual; regras de exceção, rollback e reabertura; exemplos de conflitos; decisão explícita do autor.

**Estado:** A129-10 permanece ABERTO.

## 4. Matriz de rastreabilidade A129 → E130

| Achado | Errata | Resposta central | Prioridade herdada | Estado |
|---|---|---|---|---|
| A129-01 | E130-01 | identidade em camadas e canonicalização | P0 | ABERTO |
| A129-02 | E130-02 | alegações de execução e causalidade | P0 | ABERTO |
| A129-03 | E130-03 | resultados exatos, aproximados e parciais | P0 | ABERTO |
| A129-04 | E130-04 | bootstrap e suspensão de autoridade | P0 | ABERTO |
| A129-05 | E130-05 | universo versionado e denominador | P1 | ABERTO |
| A129-06 | E130-06 | modelo temporal multidimensional | P1 | ABERTO |
| A129-07 | E130-07 | fronteira downstream e confirmação | P1 | ABERTO |
| A129-08 | E130-08 | idempotência e compensação externa | P1 | ABERTO |
| A129-09 | E130-09 | dependência desconhecida e evidência negativa | P1 | ABERTO |
| A129-10 | E130-10 | estados por eventos e invariantes globais | P0 | ABERTO |

A correspondência um-para-um facilita a rastreabilidade, mas as erratas não são independentes. A129 permanece aberto até reavaliação com evidência apropriada.

## 5. Matriz de dependências E130

| Errata | Dependências principais | Justificativa |
|---|---|---|
| E130-01 | E130-02, E130-04, E130-10 | identidade depende de confiança, autoridade e estados |
| E130-02 | E130-01, E130-04, E130-06, E130-09, E130-10 | execução depende de identidade, confiança, tempo e proveniência |
| E130-03 | E130-05, E130-07, E130-09, E130-10 | resultado de grafo depende de universo, derivados e evidência |
| E130-04 | E130-01, E130-02, E130-08, E130-10 | autoridade afeta identidade, atestação e efeitos |
| E130-05 | E130-02, E130-03, E130-06, E130-07, E130-08, E130-09 | cobertura conecta aquisição, tempo, linhagem e evidência |
| E130-06 | E130-02, E130-04, E130-05, E130-09, E130-10 | tempo depende de origem, autoridade e reconstrução |
| E130-07 | E130-05, E130-08, E130-09, E130-10 | destino, cobertura, operações e estados |
| E130-08 | E130-02, E130-04, E130-05, E130-07, E130-10 | efeitos externos dependem de execução, autoridade e destino |
| E130-09 | E130-01, E130-02, E130-04, E130-05, E130-06, E130-07 | independência depende de identidade, proveniência e cobertura |
| E130-10 | E130-01 a E130-09 | coordenação de estados e invariantes transversais |

**Circularidade controlada:** E130-10 depende dos contratos específicos para verificar invariantes, enquanto os contratos específicos dependem de estados e autoridade. Esta circularidade não é resolvida pela ordem da tabela. Uma futura etapa pode propor um núcleo mínimo de eventos, identidade e estados provisórios, explicitamente sujeito à aprovação do autor. Não declarar a arquitetura livre de circularidade até demonstrar que as dependências foram fechadas.

## 6. Cenários T130 — propostas, não executadas

| ID | Cenário proposto | Erratas |
|---|---|---|
| T130-01 | perfil com campo omitido, default divergente, extensão desconhecida e digest de camadas diferentes | E130-01 |
| T130-02 | recibo assinado íntegro, mas ferramenta consome arquivo substituído após a coleta do digest | E130-02 |
| T130-03 | cálculo aproximado atinge tolerância observada sem limite de erro demonstrado e com mensagens em trânsito | E130-03 |
| T130-04 | duas autoridades reivindicam sucessão; nenhuma regra de bootstrap resolve escopos sobrepostos | E130-04 |
| T130-05 | universo muda durante aquisição; itens inacessíveis e removidos alteram o denominador | E130-05 |
| T130-06 | documento é datado, recebido e validado em momentos diferentes, com relógios incertos | E130-06 |
| T130-07 | destino confirma recebimento de pedido, mas não comprova execução sobre backups e derivados | E130-07 |
| T130-08 | operação externa pode ter ocorrido após timeout; retry e compensação têm resultado incerto | E130-08 |
| T130-09 | fontes múltiplas compartilham raiz de dados não identificada e busca de dependência é incompleta | E130-09 |
| T130-10 | revogação de autoridade e perfil ocorre durante transições concorrentes e afeta decisão derivada | E130-10 |

**Estado dos T130:** dez cenários propostos para futura especificação e execução. Nenhum fixture foi criado; nenhum teste foi executado; não há resultado experimental.

## 7. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor:
- aprovar, rejeitar, alterar ou adiar cada E130;
- escolher modelo de identidade e equivalência semântica;
- definir canonicalização, digest e política de extensões;
- definir modelo de ameaça, atestação e ciclo de vida de confiança;
- aprovar semânticas matemáticas, métricas, tolerâncias e políticas de interrupção;
- escolher bootstrap, autoridade, sucessão, emergência e suspensão;
- definir universos, denominadores e métricas de cobertura;
- aprovar modelo temporal e semântica de conhecimento;
- estabelecer fronteiras de controle e níveis de confirmação downstream;
- definir políticas de retry, idempotência e compensação;
- aprovar método probatório e critérios de independência;
- escolher máquina de estados, invariantes, concorrência e reabertura.

Este caderno não seleciona tecnologia, algoritmo criptográfico, fornecedor, infraestrutura, jurisdição, padrão regulatório, certificação ou autoridade institucional. As opções e tradeoffs descritos não são decisões tomadas.

## 8. Estado dos achados e preservação histórica

A129-01 a A129-10 permanecem **ABERTOS**. E130-01 a E130-10 são respostas documentais candidatas, não aprovadas, implementadas ou validadas.

A127-01 a A127-10 permanecem **ABERTOS**, conforme Caderno 128. A125-01 a A125-10 e achados anteriores conservam os estados previamente registrados; este caderno não os encerra nem altera.

Fórmulas 001–122 e Cadernos 001–129 devem permanecer preservados sem apagamento, substituição ou renumeração. O Caderno 130 é aditivo.

## 9. Estado real do trabalho e limitações

**Realizado documentalmente:**
- recuperação e leitura integral do Caderno 129;
- resposta estruturada aos dez achados A129;
- dez erratas E130 com contratos candidatos;
- invariantes, casos-limite, dependências, tradeoffs e critérios de saída;
- matriz A129→E130;
- matriz de dependências;
- dez cenários T130 propostos;
- registro de decisões reservadas e limites;
- preservação expressa dos estados abertos.

**Não realizado:**
- aprovação normativa do autor;
- implementação;
- criação ou execução de fixtures;
- testes unitários, integração, concorrência, propriedade, fuzzing ou testes de segurança;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A129, A127, A125 ou de achados anteriores.

## 10. Conclusão e próxima etapa

O Caderno 130 responde documentalmente aos dez achados A129. As erratas reforçam separação entre identidades; decomposição de alegações de execução; semântica de resultados matemáticos; bootstrap de autoridade; universo e denominador; reconstrução temporal; fronteira downstream; operações externas; independência probatória; e estados globais sob concorrência.

A principal regra de controle é que maior detalhamento documental não equivale a implementação ou validação. Nenhum contrato se torna obrigatório sem decisão explícita do autor, e nenhuma alegação de funcionamento ou segurança pode exceder a evidência efetivamente obtida.

**Estado final:** dez erratas E130 registradas como propostas; A129-01 a A129-10 permanecem ABERTOS; A127-01 a A127-10 permanecem ABERTOS; achados anteriores preservados; dez cenários T130 propostos e não executados; nenhuma validação computacional ou independente realizada.

**Próxima etapa recomendada:** Caderno Técnico Experimental 131 — Revisão Adversarial Integrada do Caderno 130, examinando coerência entre as dez erratas, lacunas residuais, conflitos, dependências circulares e critérios de saída, preservando todos os registros anteriores.
