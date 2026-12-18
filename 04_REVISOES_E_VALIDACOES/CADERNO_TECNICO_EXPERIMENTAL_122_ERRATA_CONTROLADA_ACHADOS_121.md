# Caderno Técnico Experimental 122 — Errata controlada dos achados A121

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental controlada; contratos candidatos; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 121 — Revisão adversarial integrada do Caderno 120

## 1. Objetivo, escopo e limites

Este caderno responde, de forma rastreável, aos dez achados A121-01 a A121-10. Seu propósito é transformar cada lacuna identificada na revisão adversarial em um contrato candidato mais explícito, incluindo objeto, escopo, invariantes, casos-limite, dependências e critérios de saída.

A errata não declara que os achados foram resolvidos. Cada bloco E122 é uma proposta documental sujeita a revisão e decisão do autor. Não se presume que uma definição candidata seja compatível com todos os cadernos anteriores; conflitos devem ser registrados e encaminhados à governança, nunca corrigidos silenciosamente.

**Limite da evidência:** o Caderno 121 foi recuperado do repositório e lido integralmente. A elaboração deste documento é análise documental. Não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação computacional/de segurança. Os cenários T122 são propostas, não resultados.

Preservam-se Fórmulas 001–122, Cadernos 001–121 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva; GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Convenções de leitura

- **Contrato candidato:** regra proposta para discussão; não é norma aprovada.
- **Invariante:** propriedade que uma implementação futura deverá demonstrar dentro do escopo declarado.
- **INDETERMINADO:** resultado explícito quando evidência, autoridade, cobertura ou ordenação não permitem conclusão segura. Não equivale a falso, zero, ausência ou sucesso.
- **ABERTO:** achado ainda não satisfeito pelos critérios de saída.
- **P0/P1:** prioridades documentais herdadas de A121; não representam probabilidade medida nem risco operacional quantificado.
- **Cenário proposto:** descrição de caso a transformar futuramente em fixture/teste; não implica execução.

## 3. Erratas controladas E122

### E122-01 — Interpretação semântica comum entre parser, canonicalizador e consumidor

**Achado respondido:** A121-01 (P0).  
**Objetivo:** impedir que componentes aceitem os mesmos bytes e atribuam significados incompatíveis, ou que assinaturas/digests protejam uma representação diferente daquela efetivamente consumida.

**Problema original:** o Caderno 121 identificou ausência de contrato formal que conecte formato, gramática, parser, versão, perfil canônico e modelo semântico. Extensões desconhecidas, ambiguidades e diferenças entre parsers podem produzir interpretações divergentes.

**Contrato candidato:**
1. Cada artefato interpretável declara identificador do formato, versão da gramática, perfil de interpretação e versão do modelo semântico.
2. O parser produz uma representação tipada acompanhada da versão do parser e do resultado da validação; a canonicalização opera sobre essa representação tipada, não sobre heurísticas independentes.
3. O consumidor declara quais versões e perfis compreende. Se não houver interseção compatível, a operação é recusada ou marcada INDETERMINADA; não se presume compatibilidade.
4. A equivalência semântica é definida por tipo e perfil. Igualdade de bytes, igualdade canônica e equivalência semântica são relações distintas e não intercambiáveis.
5. Extensões desconhecidas devem ter política explícita: preservar sem interpretar, rejeitar, ou aceitar apenas em modo de compatibilidade restrita. Descartar silenciosamente campos desconhecidos é proibido no contrato candidato.
6. Ambiguidades que alterem identidade, autorização, estado, integridade ou significado crítico devem causar rejeição, não escolha arbitrária de interpretação.
7. Digest e assinatura identificam precisamente a camada protegida e a versão do procedimento; a aplicação deve demonstrar que consome a mesma semântica vinculada à evidência criptográfica.
8. Mudanças de parser, gramática ou canonicalizador geram versão identificável e avaliação de compatibilidade; não reescrevem silenciosamente interpretações históricas.

**Invariantes propostos:** (a) uma combinação declarada de formato/versão/perfil não pode produzir duas interpretações válidas divergentes dentro do mesmo contrato; (b) toda decisão de equivalência identifica o domínio e a versão da regra; (c) incompatibilidade não é convertida em equivalência por conveniência; (d) a representação original permanece recuperável.

**Casos-limite:** campo duplicado; chave repetida com ordem distinta; número fora do intervalo; Unicode com formas visualmente iguais; extensão desconhecida; valor nulo versus campo ausente; parser antigo diante de versão nova; assinatura válida sobre bytes cuja interpretação difere entre consumidores; entrada parcialmente válida.

**Dependências:** identidade e versionamento (E122-03); estados e escopo (E122-02); proveniência e evidência (E122-08); governança de mudanças (E122-10).

**Riscos remanescentes:** equivalência semântica pode ser específica do domínio; parsers formalmente compatíveis ainda podem conter defeitos; assinatura não prova veracidade do conteúdo nem segurança do ambiente.

**Critérios de saída:** gramática e modelo semântico versionados; definição formal das relações de igualdade/equivalência; política para extensões e ambiguidades; corpus de casos positivos/negativos/diferenciais; demonstração futura de concordância entre parser, canonicalizador e consumidor; decisão explícita do autor.

### E122-02 — Composição e agregação de estados por objeto e operação

**Achado respondido:** A121-02 (P0).  
**Objetivo:** impedir que estados locais sejam combinados por prioridade arbitrária ou apresentados como uma conclusão global que os dados não sustentam.

**Problema original:** o vetor multidimensional de estados não define dependências, restrições globais, estados derivados nem agregação por objeto/operação. Um componente pode estar concluído enquanto aquisição, autorização, validade ou cobertura permanecem parciais ou bloqueadas.

**Contrato candidato:**
1. Distinguir estado primário observado, estado derivado por regra, e projeção de apresentação. Cada estado declara sujeito, dimensão, escopo, instante/referência temporal, fonte e regra de derivação, quando aplicável.
2. A agregação é definida por tipo de objeto e operação. Não existe um agregador universal implícito.
3. Uma matriz de compatibilidade declara combinações permitidas, incompatíveis, condicionais e indeterminadas. A matriz deve incluir a condição e a justificativa, não apenas um rótulo.
4. Estados como CONCLUÍDO, VÁLIDO, AUTORIZADO, ÍNTEGRO, COMPLETO e CONFIÁVEL pertencem a dimensões distintas; nenhum implica automaticamente outro.
5. O estado agregado deve preservar os estados componentes e identificar quais deles determinaram o resultado. Se houver conflito sem regra aprovada, o agregado é INDETERMINADO.
6. A conclusão de uma etapa não promove automaticamente o objeto inteiro a concluído. A conclusão global exige escopo de etapas, dependências e evidências satisfeitas.
7. Projeções simplificadas de interface não podem eliminar ressalvas materiais; devem oferecer acesso ao estado composto e à sua proveniência.
8. Mudança de regra de agregação gera nova versão de projeção; não altera retroativamente o registro primário.

**Invariantes propostos:** (a) nenhum estado agregado afirma mais do que os estados e evidências componentes; (b) cada agregado é reproduzível a partir de entradas, regra e versão; (c) dimensões distintas permanecem distinguíveis; (d) ausência de regra não vira aprovação tácita.

**Casos-limite:** processamento concluído com aquisição parcial; dados íntegros mas não autenticados; conteúdo válido sem autorização de uso; consulta vazia por bloqueio de acesso; objeto com componentes em estados conflitantes; operação interrompida após efeito externo; estado antigo exibido após revogação.

**Dependências:** E122-01 para interpretação consistente; E122-04 para completude; E122-05 para temporalidade; E122-06 para autorização e derivados; E122-08 para evidência.

**Riscos remanescentes:** matrizes podem crescer e ficar difíceis de manter; uma projeção excessivamente simples pode induzir interpretação errada; estados derivados dependem da qualidade de suas entradas.

**Critérios de saída:** catálogo tipado de dimensões; escopo de cada estado; matrizes por objeto/operação; regra de propagação de INDETERMINADO; exemplos de conflitos; testes futuros de consistência; decisão do autor sobre vocabulário e precedência.

### E122-03 — Autoridade, delegação, rotação, revogação e transferência de namespaces

**Achado respondido:** A121-03 (P0).  
**Objetivo:** distinguir identidade estável de namespace, controle administrativo e credenciais que provam autoridade em determinado período e escopo.

**Problema original:** o Caderno 120 exige autoridade emissora, mas não define delegação, rotação, comprometimento, transferência legítima, fusão de repositórios nem colisões descobertas retrospectivamente.

**Contrato candidato:**
1. Namespace, titularidade/controle administrativo, autoridade emissora, credencial e objeto identificado são entidades distintas.
2. Cada autoridade possui identificador estável, escopo de competência, cadeia de delegação, período declarado de validade e estado conhecido de revogação/comprometimento.
3. Delegação deve indicar delegador, delegado, escopo, restrições, início/fim de vigência e evidência de autorização. Delegação não pode ampliar a autoridade recebida.
4. Rotação de credencial preserva a continuidade histórica por registro de transição verificável; credenciais antigas não são apagadas do histórico.
5. Revogação e comprometimento possuem tempos distintos: instante alegado do incidente, instante de descoberta, instante de publicação e instante de conhecimento pelo sistema. A incerteza deve ser preservada.
6. Transferência de controle requer prova de autoridade de origem e aceitação da autoridade de destino, com escopo e data efetiva; transferência não reescreve a autoria dos registros anteriores.
7. Fusão de namespaces mantém aliases e proveniência; colisões são resolvidas por procedimento explícito, sem sobrescrever identificadores históricos.
8. Se a cadeia de autoridade for incompleta, contraditória ou comprometida sem janela determinável, o resultado de autenticidade/autoridade é INDETERMINADO no escopo afetado.

**Invariantes propostos:** (a) nenhuma delegação cria mais autoridade que a delegadora possui; (b) cada ato de autoridade é verificável no contexto temporal e de escopo; (c) revogação não apaga o passado, mas altera as conclusões que dependem da credencial; (d) colisões não são resolvidas por simples precedência de chegada.

**Casos-limite:** chave roubada mas incidente descoberto meses depois; duas delegações incompatíveis; autoridade expirada que emite registro; transferência sem aceite; namespace duplicado após importação; repositório fundido com IDs coincidentes; autoridade raiz indisponível.

**Dependências:** E122-01 (interpretação de declarações de autoridade); E122-05 (tempo); E122-08 (evidências da cadeia); E122-09 (raízes de confiança); E122-10 (governança).

**Riscos remanescentes:** prova criptográfica pode demonstrar controle de chave, não legitimidade jurídica ou factual; comprometimento pode não ter janela temporal conhecida; disputas de titularidade podem exigir decisão externa.

**Critérios de saída:** modelo de entidades e relações de autoridade; protocolo de delegação/rotação/revogação/transferência; tratamento de comprometimento e colisão; histórico imutável de transições; casos futuros de verificação; decisão do autor.

### E122-04 — Completude relativa à origem mutável e finalização concorrente

**Achado respondido:** A121-04 (P0).  
**Objetivo:** impedir que integridade dos dados adquiridos seja confundida com completude da fonte, e impedir que finalizações concorrentes publiquem conclusões incompatíveis.

**Problema original:** o protocolo de aquisição não demonstra consistência de origem mutável, omissão silenciosa, finalização concorrente ou efeito de correções posteriores no manifesto.

**Contrato candidato:**
1. Toda afirmação de completude declara seu universo de referência: bytes recebidos, conjunto enumerado, intervalo temporal, versão/snapshot da origem ou universo externo observável.
2. Integridade do conjunto adquirido e completude em relação à fonte são propriedades separadas.
3. O registro de aquisição identifica capacidades da origem: snapshot imutável, paginação estável, cursor, versão, contagem declarada, prova de inclusão/exclusão ou ausência dessas garantias.
4. Quando a origem não oferece snapshot ou prova de completude, o resultado deve ser descrito como aquisição observada dentro dos limites documentados, não como cópia integral da fonte.
5. A aquisição usa identificador de geração e manifesto versionado. A finalização deve ser condicional a uma versão esperada (compare-and-swap ou mecanismo com propriedade equivalente formalmente descrita).
6. Duas finalizações concorrentes não podem ambas tornar-se a versão corrente sem relação explícita de sucessão ou bifurcação registrada.
7. Correção de manifesto cria nova versão vinculada à anterior, com motivo, autor, diferença e efeito sobre alegações anteriores. Não há alteração silenciosa.
8. O sistema registra lacunas, páginas repetidas, cursores inválidos, interrupções, mudanças detectadas na origem e tentativas não concluídas.
9. A palavra COMPLETO só pode ser usada com qualificador de escopo e critério verificável.

**Invariantes propostos:** (a) completude nunca excede a capacidade de observação declarada; (b) integridade não implica completude; (c) uma geração tem histórico identificável de finalização; (d) correção posterior não apaga a versão anterior nem sua trilha.

**Casos-limite:** fonte muda durante paginação; item é removido antes da próxima página; cursor expira; páginas sobrepostas; duas instâncias finalizam ao mesmo tempo; manifesto corrigido após exportação; origem declara total incorreto; fonte não fornece contagem ou snapshot.

**Dependências:** E122-01 para interpretação de manifestos; E122-02 para estados de aquisição; E122-05 para janelas temporais; E122-08 para evidência de cobertura; E122-09 para integridade da cadeia de aquisição.

**Riscos remanescentes:** a fonte pode mentir ou omitir dados sem deixar vestígio; mecanismos de concorrência dependem da infraestrutura; completude de universos externos pode ser impossível de provar.

**Critérios de saída:** taxonomia de completude; contrato de capacidades da origem; protocolo de geração/finalização concorrente; versionamento de manifestos; declaração obrigatória de limites; cenários futuros de omissão e concorrência; decisão do autor.

### E122-05 — Incerteza temporal, causalidade e vigência/publicação de políticas

**Achado respondido:** A121-05 (P0).  
**Objetivo:** impedir falsa precisão cronológica e aplicação retroativa ou antecipada de políticas sem evidência suficiente.

**Problema original:** os eixos temporais não especificam relógios divergentes, intervalos de incerteza, causalidade sem timestamp confiável, publicação tardia ou vigência retroativa de políticas.

**Contrato candidato:**
1. Cada dado temporal declara tipo (evento, registro, ingestão, publicação, recebimento, validade, revogação ou conhecimento), escala/fuso, fonte do relógio, precisão e incerteza conhecida.
2. Instantes incertos são representados por intervalo ou distribuição/limite formal escolhido pelo perfil; não se reduz intervalo a ponto exato sem justificativa.
3. Ordenação causal e ordenação cronológica são relações diferentes. Relações de precedência causal devem citar o mecanismo que as sustenta; timestamps isolados não provam causalidade.
4. Eventos temporalmente sobrepostos ou sem relação demonstrável permanecem concorrentes/INDETERMINADOS; não se impõe ordem total artificial.
5. Política normativa deve registrar versão, autoridade, data de aprovação, publicação, disponibilização, recebimento/conhecimento e início/fim de vigência.
6. Aplicação histórica de política distingue regra vigente no evento, regra conhecida pelo sistema na decisão e regra consultada em reprodução posterior.
7. Efeito retroativo só é reconhecido quando explicitamente autorizado e modelado; não é inferido de data declarada.
8. Ajustes de relógio, correções de timestamp e mudanças de fuso geram eventos de correção com proveniência, sem apagar valores originais.

**Invariantes propostos:** (a) nenhum timestamp sem origem e semântica; (b) nenhuma causalidade inferida somente por proximidade temporal; (c) incerteza não é descartada; (d) reprodução histórica informa a versão da política e o conhecimento disponível naquele momento.

**Casos-limite:** relógios com desvio; sincronização posterior; timestamp adulterado; política aprovada mas ainda não publicada; política recebida com atraso; vigência retroativa; eventos simultâneos; mudança de fuso; relógio indisponível.

**Dependências:** E122-01 para versão semântica; E122-03 para autoridade; E122-04 para janelas de aquisição; E122-06 para decisões de autorização; E122-08 para evidência temporal; E122-10 para mudança normativa.

**Riscos remanescentes:** fontes de tempo podem compartilhar a mesma falha; causalidade pode permanecer desconhecida; interpretação jurídica da vigência pode depender de jurisdição e contexto.

**Critérios de saída:** vocabulário temporal; modelo de incerteza; regras de causalidade; ciclo de vida de política; exemplos de concorrência e retroatividade; decisão do autor.

### E122-06 — Revogação de acesso, derivação, exportação e caches downstream

**Achado respondido:** A121-06 (P1).  
**Objetivo:** tornar explícito o alcance de uma revogação sobre operações futuras e sobre dados derivados que já foram produzidos ou entregues.

**Problema original:** revalidar ou cancelar páginas futuras não resolve relatórios, agregações, caches, exportações e cópias downstream já existentes, nem divergência de políticas entre fontes.

**Contrato candidato:**
1. Autorização é avaliada separadamente para descoberta, leitura, consulta, agregação, derivação, armazenamento, exportação, compartilhamento e retenção.
2. Cada resultado derivado carrega referência à linhagem, escopo dos dados de origem, política/versão aplicada, instante da decisão e dependências relevantes.
3. Uma consulta paginada declara se usa autorização congelada por snapshot, revalidação por página ou política híbrida; a escolha deve ser explícita e aprovada por perfil.
4. Revogação emergencial impede novas operações não autorizadas e dispara avaliação de derivados conforme política; não se afirma que cópias externas foram apagadas sem recibo/evidência.
5. Caches devem ter escopo, prazo, chave de invalidação e comportamento definido quando a política muda. Falha de invalidação não pode ser apresentada como revogação concluída.
6. Dados exportados ou entregues a terceiros exigem registro do destinatário, base/escopo de autorização e limitações de recolhimento. O sistema distingue bloqueio futuro, solicitação de eliminação, confirmação de eliminação e impossibilidade técnica/jurídica.
7. Retenção legal, preservação probatória e minimização de dados são dimensões distintas; conflito entre elas exige regra de governança, não eliminação automática.
8. Em fontes com políticas incompatíveis, a operação composta aplica regra explicitamente definida para o conjunto; ausência de regra compatível bloqueia ou torna o resultado INDETERMINADO.

**Invariantes propostos:** (a) autorização de leitura não implica autorização de derivação/exportação; (b) todo derivado rastreável aponta para suas fontes e política; (c) revogação futura não é confundida com apagamento retroativo; (d) o estado de invalidação é baseado em evidência.

**Casos-limite:** revogação após primeira página; relatório agregado já enviado; cache offline; destinatário externo desconectado; cópia impressa; retenção legal; política alterada durante consulta; derivado de múltiplas fontes com permissões distintas.

**Dependências:** E122-02 (estados); E122-03 (autoridade); E122-05 (tempo e vigência); E122-07 (efeitos externos); E122-08 (linhagem); E122-10 (governança).

**Riscos remanescentes:** cópias externas podem não ser recuperáveis; políticas legais podem divergir; linhagem incompleta impede identificar todos os derivados.

**Critérios de saída:** matriz de operações/autorização; protocolo de revogação e propagação; modelo de linhagem; estados distintos para bloqueio/invalidação/eliminação confirmada; política de cache e retenção; decisão do autor.

### E122-07 — Idempotência distribuída sob partição, backup e recuperação

**Achado respondido:** A121-07 (P1).  
**Objetivo:** definir precisamente o que o sistema garante quando a mesma solicitação pode chegar a múltiplos participantes ou quando o histórico local é perdido/restaurado.

**Problema original:** a chave de idempotência não possui autoridade única, retenção, comportamento sob partição, concorrência entre regiões, restauração de backup antigo ou reconciliação após perda de registro.

**Contrato candidato:**
1. Cada operação com efeito identifica escopo de idempotência, chave, identidade do solicitante, objeto-alvo, versão da intenção e classe do efeito.
2. A reserva da chave possui autoridade/coordenação declarada. Se não houver autoridade alcançável, o sistema não presume que a operação é inédita nem executa automaticamente efeito não repetível.
3. Estados mínimos candidatos: NÃO_RESERVADA, RESERVADA, EM_EXECUÇÃO, CONCLUÍDA, FALHA_CONFIRMADA, RESULTADO_DESCONHECIDO e EM_RECONCILIAÇÃO. Transições devem ser versionadas e auditáveis.
4. RESULTADO_DESCONHECIDO não equivale a falha nem a sucesso; exige consulta/reconciliação antes de repetição de efeito potencialmente irreversível.
5. A retenção da chave deve cobrir a janela de repetição plausível e obrigações de auditoria. Expiração não autoriza repetição sem verificar se o efeito original persiste.
6. Backup e restauração devem preservar ou reconciliar registros de idempotência com sistemas externos. Restauração de estado antigo coloca operações afetadas em estado de reconciliação, não em estado “nunca executado”.
7. Sob partição, o contrato declara se a operação bloqueia, aceita execução em um único domínio de autoridade ou admite risco explícito. Não se promete exatamente-uma-vez sem prova do mecanismo e do limite operacional.
8. Efeitos externos devem produzir recibos ou evidências de confirmação sempre que disponíveis; compensação é uma nova operação rastreável, não apagamento do efeito original.
9. Concorrência entre regiões deve ter regra de arbitragem e detecção de split-brain; conflitos não são resolvidos apenas pelo relógio local.

**Invariantes propostos:** (a) uma chave não pode autorizar duas execuções concorrentes do mesmo efeito dentro do escopo garantido; (b) estado desconhecido não é convertido em falha; (c) restauração não reabre automaticamente operações concluídas; (d) compensação mantém a história do efeito.

**Casos-limite:** partição após envio ao provedor; timeout sem recibo; duas regiões recebem a mesma chave; restauração de backup anterior à operação; expiração desigual; provedor executa mas não responde; compensação concorrente com operação original.

**Dependências:** E122-02 para estados; E122-03 para autoridade; E122-05 para temporalidade; E122-06 para autorização; E122-09 para recuperação confiável; E122-10 para governança.

**Riscos remanescentes:** sistemas externos podem não oferecer consulta idempotente; recibos podem ser perdidos; garantias distribuídas dependem de hipóteses de rede e persistência.

**Critérios de saída:** contrato de chave e autoridade; máquina de estados; retenção e expiração; política de partição; recuperação/reconciliação; distinção entre garantias e melhor esforço; testes futuros de concorrência e restauração; decisão do autor.

### E122-08 — Evidência negativa, cobertura, ausência e seleção

**Achado respondido:** A121-08 (P1).  
**Objetivo:** evitar que silêncio, lacunas de coleta ou seleção enviesada sejam apresentados como prova de inexistência ou como corroboração independente.

**Problema original:** a linhagem não distingue ausência de evidência, evidência de ausência, falha de coleta, janela sem observação, censura, seleção de fontes e critérios de inclusão/exclusão.

**Contrato candidato:**
1. Cada observação declara universo-alvo, janela, método de coleta, capacidade de detecção, cobertura estimada/conhecida, limitações e critérios de seleção.
2. Ausência de registro é classificada, no mínimo, como: não procurado; procurado sem cobertura suficiente; coleta falhou; não observado apesar de cobertura declarada; evento explicitamente negado por fonte; ou dado indisponível.
3. Evidência negativa só pode sustentar uma alegação delimitada quando o método tinha capacidade de detectar o evento relevante, a janela é adequada e a cobertura/limite de detecção está documentado.
4. A ausência de observação não prova ausência do evento. Se a capacidade de observação for desconhecida, a conclusão permanece INDETERMINADA.
5. Fontes que compartilham origem, coleta, financiamento, infraestrutura, seleção ou dependência informacional devem ter correlação modelada; quantidade de fontes não equivale a independência.
6. Critérios de inclusão/exclusão e mudanças no conjunto de fontes são versionados. Análises de sensibilidade devem mostrar como exclusões e lacunas afetam a conclusão.
7. Denominadores e populações observadas são declarados. Não se extrapola de amostra selecionada para universo maior sem hipótese e justificativa explícitas.
8. Contradições e dados censurados permanecem visíveis no registro; não são descartados por conveniência.

**Invariantes propostos:** (a) ausência de evidência não se transforma em evidência de ausência; (b) toda inferência negativa tem escopo, janela e capacidade de detecção; (c) dependência entre fontes é registrada; (d) denominador e mecanismo de seleção são reproduzíveis.

**Casos-limite:** sistema de monitoramento desligado; registros apagados; amostra voluntária; fonte com baixa sensibilidade; evento fora da janela; fontes que replicam o mesmo comunicado; resultado negativo sem controle positivo; censura por privacidade.

**Dependências:** E122-01 para semântica dos registros; E122-04 para completude; E122-05 para janelas temporais; E122-09 para integridade da coleta; E122-10 para critérios de avaliação.

**Riscos remanescentes:** cobertura pode ser impossível de quantificar; mecanismos de seleção podem ser desconhecidos; ausência de observação pode ter múltiplas causas não distinguíveis.

**Critérios de saída:** taxonomia aprovada de ausência/negação; metadados de cobertura e seleção; regra para alegações negativas; modelo de correlação/independência; exemplos com denominadores; validação futura; decisão do autor.

### E122-09 — Cadeia de confiança por componente e dependência externa

**Achado respondido:** A121-09 (P1).  
**Objetivo:** impedir que integridade de backup ou de artefato seja confundida com confiança no ambiente inteiro usado para produzir, armazenar, interpretar ou recuperar esse artefato.

**Problema original:** a recuperação não define confiança por firmware, hardware, hipervisor, identidade, relógio, DNS, repositório, pipeline de build, dependências e prestadores externos.

**Contrato candidato:**
1. Manter inventário de componentes e dependências relevantes, com função, versão, origem, responsável, criticidade e relações de dependência.
2. Avaliar separadamente integridade, autenticidade, configuração conhecida, atualização, isolamento, disponibilidade e confiança operacional. Uma propriedade não substitui outra.
3. Cada componente declara evidências exigidas e limites de atestação. Ausência de evidência suficiente produz estado não confiável/INDETERMINADO no escopo correspondente.
4. Raízes de confiança são identificadas, protegidas e sujeitas a procedimento de rotação/comprometimento. Dependências circulares ou raízes não verificáveis devem ser explicitadas.
5. Build e implantação devem vincular fonte, revisão, dependências, processo, artefato resultante e ambiente. Reprodutibilidade, quando alegada, requer critérios e evidência.
6. Recuperação deve validar componentes antes de confiar neles; backup íntegro não basta se o sistema que o restaura, autentica ou interpreta estiver comprometido.
7. Credenciais e segredos são tratados como dependências críticas com inventário, revogação, substituição e validação pós-incidente.
8. Dependências externas indisponíveis, alteradas ou não verificadas são registradas; a operação pode ser limitada até que a confiança seja restabelecida.

**Invariantes propostos:** (a) confiança é avaliada por componente e relação; (b) integridade criptográfica não equivale a confiança operacional; (c) raiz comprometida invalida conclusões dependentes dentro de escopo temporal definido; (d) recuperação só é declarada concluída após verificação dos componentes críticos definidos.

**Casos-limite:** backup íntegro com firmware comprometido; relógio adulterado; serviço de identidade indisponível; dependência removida; pacote com origem ambígua; pipeline comprometido; credencial antiga restaurada; fornecedor altera artefato sem mudança de versão.

**Dependências:** E122-01 para identidade/versão; E122-03 para autoridade; E122-04 para aquisição; E122-07 para restauração e idempotência; E122-08 para evidência de cobertura; E122-10 para governança.

**Riscos remanescentes:** atestação pode ser incompleta ou depender da mesma raiz; inventários envelhecem; hardware/firmware podem não oferecer evidência verificável; confiança absoluta não é alegada.

**Critérios de saída:** inventário e grafo de dependências; raízes de confiança e ameaças; evidências mínimas por componente; procedimento de recuperação e comprometimento; critérios para declarar confiança restabelecida; testes futuros; decisão do autor.

### E122-10 — Governança de mudanças, exceções e reabertura de avaliações

**Achado respondido:** A121-10 (P1).  
**Objetivo:** preservar continuidade normativa, histórico decisório e rastreabilidade quando contratos, critérios, exceções ou interpretações mudarem.

**Problema original:** não há ciclo completo de mudança normativa, aprovação, compatibilidade, exceção temporária, registro de dissenso ou reabertura de achados encerrados após alteração de requisitos.

**Contrato candidato:**
1. Toda mudança identifica proposta, autor, justificativa, escopo, versão anterior, versão candidata, impacto, dependências, riscos e evidências consideradas.
2. A mudança passa por estados documentais distintos: proposta, em revisão, aprovada por autoridade designada, rejeitada, suspensa ou retirada. A publicação não equivale automaticamente a aprovação.
3. A autoridade que aprova deve estar explicitamente definida pelo autor para cada classe de decisão; o sistema não presume poderes normativos.
4. Cada versão declara data de publicação, data de vigência, compatibilidade, migração, descontinuação e regras de reprodução histórica.
5. Exceções registram motivo, autoridade, escopo, beneficiários, controles compensatórios, risco residual, início, expiração e condição de revogação. Exceção expirada não se renova automaticamente.
6. Dissenso, ressalvas e decisões não adotadas são preservados no histórico, com justificativa e autoria.
7. Mudança de contrato ou de evidência reabre achados afetados quando altera premissas, escopo, critérios ou resultado. O encerramento anterior permanece como registro histórico, não como verdade imutável.
8. A matriz de impacto identifica fórmulas, cadernos, requisitos, cenários, implementações e resultados potencialmente afetados; a ausência de análise de impacto impede alegação de compatibilidade.
9. Relatórios de conformidade identificam versão exata do contrato, escopo avaliado, evidências, exclusões, limitações e responsável pela decisão.
10. Revisão interna, execução de testes, validação independente e certificação são categorias distintas e não podem ser apresentadas como equivalentes.

**Invariantes propostos:** (a) nenhuma alteração normativa sem trilha; (b) exceção tem prazo e escopo; (c) mudança que afeta premissa reabre avaliação; (d) histórico não é apagado; (e) autoridade de aprovação é explícita.

**Casos-limite:** exceção não expira por falha do relógio; regra publicada sem aprovação; mudança retroativa; dissenso omitido; achado encerrado sob versão antiga; requisito removido que sustentava certificação; relatório copiado sem sua versão.

**Dependências:** todos os blocos E122-01 a E122-09; preservação de fórmulas e cadernos; registro de decisões do autor.

**Riscos remanescentes:** governança documental pode não ser aplicada na operação; autoridade pode ser contestada; compatibilidade pode depender de implementação não disponível.

**Critérios de saída:** processo de mudança aprovado; autoridade por classe de decisão; versionamento e migração; modelo de exceção; regra de reabertura; matriz de impacto; modelo de relatório e dissenso; decisão explícita do autor.

## 4. Matriz de rastreabilidade A121 → E122

| Achado A121 | Prioridade | Errata correspondente | Resposta central | Estado |
|---|---:|---|---|---|
| A121-01 | P0 | E122-01 | interpretação semântica e equivalência | ABERTO |
| A121-02 | P0 | E122-02 | composição/agregação de estados | ABERTO |
| A121-03 | P0 | E122-03 | autoridade e ciclo de vida de namespaces | ABERTO |
| A121-04 | P0 | E122-04 | completude relativa à origem e finalização | ABERTO |
| A121-05 | P0 | E122-05 | incerteza temporal e causalidade | ABERTO |
| A121-06 | P1 | E122-06 | revogação e dados derivados | ABERTO |
| A121-07 | P1 | E122-07 | idempotência distribuída e recuperação | ABERTO |
| A121-08 | P1 | E122-08 | evidência negativa, cobertura e seleção | ABERTO |
| A121-09 | P1 | E122-09 | confiança por componente/dependência | ABERTO |
| A121-10 | P1 | E122-10 | governança, exceções e reabertura | ABERTO |

A correspondência um-para-um facilita rastreabilidade, mas não significa independência: E122-01, E122-03, E122-05, E122-08 e E122-10 atravessam múltiplos contratos.

## 5. Matriz de dependências entre E122

| Bloco | Depende principalmente de | Pode afetar |
|---|---|---|
| E122-01 | E122-03, E122-08, E122-10 | todos os contratos que interpretam registros |
| E122-02 | E122-01, E122-04, E122-05, E122-06, E122-08 | estados e relatórios globais |
| E122-03 | E122-01, E122-05, E122-08, E122-09, E122-10 | identidade, assinatura, delegação e histórico |
| E122-04 | E122-01, E122-05, E122-08, E122-09 | aquisição, manifesto e completude |
| E122-05 | E122-01, E122-03, E122-04, E122-06, E122-08, E122-10 | validade temporal, causalidade e reprodução |
| E122-06 | E122-02, E122-03, E122-05, E122-07, E122-08, E122-10 | consulta, derivação, exportação e retenção |
| E122-07 | E122-02, E122-03, E122-05, E122-06, E122-09, E122-10 | efeitos internos/externos e recuperação |
| E122-08 | E122-01, E122-04, E122-05, E122-09, E122-10 | inferência, confiança e alegações |
| E122-09 | E122-01, E122-03, E122-04, E122-07, E122-08, E122-10 | confiança ambiental e recuperação |
| E122-10 | todos os demais | versões, exceções, aprovação e reabertura |

**Ordem documental sugerida para revisão:** E122-01 e E122-03 estabelecem interpretação/autoridade; E122-04 e E122-05 delimitam aquisição/tempo; E122-02 formaliza estados compostos; E122-06 e E122-07 tratam decisões e efeitos distribuídos; E122-08 e E122-09 tratam evidência/confiança; E122-10 governa mudanças. Essa ordem é sugestão técnica, não decisão normativa.

## 6. Cenários T122 — propostas documentais, não executadas

| ID | Cenário adversarial proposto | Propriedade a examinar |
|---|---|---|
| T122-01 | dois parsers aceitam bytes idênticos, mas interpretam campo crítico de modo diferente; extensão desconhecida é descartada por um consumidor | equivalência semântica, rejeição e preservação |
| T122-02 | processamento concluído, aquisição parcial, autorização revogada e validade limitada a subconjunto | agregação contextual sem falso estado global |
| T122-03 | credencial de namespace comprometida, delegação antiga e transferência concorrente após descoberta tardia | autoridade, janela de comprometimento e preservação histórica |
| T122-04 | origem mutável altera itens durante paginação; dois clientes finalizam manifestos de gerações diferentes | completude relativa, geração e finalização concorrente |
| T122-05 | eventos com relógios divergentes coincidem com publicação tardia de política e alegação de vigência retroativa | incerteza, causalidade e reprodução histórica |
| T122-06 | revogação após exportação parcial, com agregados em cache e destinatário externo offline | propagação, retenção e limites de recolhimento |
| T122-07 | operação externa executada sem recibo, rede particionada e restauração de backup anterior à reserva da chave | resultado desconhecido, idempotência e reconciliação |
| T122-08 | ausência de registros em amostra enviesada é usada para afirmar inexistência do evento | cobertura, seleção e validade de evidência negativa |
| T122-09 | backup íntegro é restaurado em ambiente com identidade, relógio ou dependência de build comprometidos | confiança por componente e recuperação |
| T122-10 | exceção expirada continua em uso; mudança de contrato não é propagada a relatório e achado anteriormente encerrado | governança, impacto e reabertura |

**Estado dos T122:** dez cenários descritos como propostas. Nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais derivados deste caderno.

## 7. Decisões expressamente reservadas ao autor

Permanecem reservadas ao autor, entre outras:
- escolher gramática, formatos, parsers, perfis e definição normativa de equivalência;
- aprovar vocabulário, dimensões e regras de agregação de estados;
- definir autoridades, delegações, titularidade e governança de namespaces;
- escolher garantias de aquisição e o significado permitido de “completo”;
- aprovar modelo temporal, causalidade e vigência de políticas;
- decidir políticas de autorização, revogação, derivados, exportação e retenção;
- definir garantias de idempotência, coordenação distribuída e compensação;
- aprovar taxonomia de evidência, cobertura, ausência e independência;
- escolher raízes de confiança, dependências críticas e critérios de recuperação;
- aprovar autoridades de mudança, exceções, dissenso e reabertura.

Este documento não escolhe algoritmo criptográfico, protocolo de consenso, banco de dados, infraestrutura, padrão regulatório, fornecedor, certificação ou política jurídica.

## 8. Relação com achados anteriores e preservação

A121-01 a A121-10 permanecem **ABERTOS**. E122 oferece respostas candidatas e critérios de saída, mas não demonstra satisfação. A errata não encerra automaticamente A119-01 a A119-10 nem achados de cadernos anteriores. Estados anteriores permanecem os registrados em seus documentos correspondentes.

Preservação declarada: Fórmulas 001–122, Cadernos 001–121 e contrato matemático LP/Farkas devem permanecer sem apagamento, substituição ou renumeração. Este novo Caderno 122 é aditivo e não altera o conteúdo dos registros anteriores.

## 9. Estado real do trabalho

**Realizado documentalmente neste caderno:**
- recuperação e leitura integral do Caderno 121;
- elaboração de dez respostas candidatas E122-01 a E122-10;
- registro de invariantes, casos-limite, dependências, riscos remanescentes e critérios de saída;
- matriz A121→E122;
- matriz de dependências;
- dez cenários T122 propostos;
- registro de decisões reservadas ao autor e limites da análise.

**Não realizado:**
- aprovação normativa do autor;
- implementação de qualquer contrato;
- criação ou execução de fixtures;
- testes unitários, integração, propriedade, fuzzing ou testes adversariais executáveis;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação computacional, criptográfica, operacional ou de segurança;
- encerramento de qualquer A121 ou achado anterior.

## 10. Conclusão e próxima etapa

O Caderno 121 identificou lacunas nas interfaces entre interpretação, estados, autoridade, aquisição, tempo, autorização, efeitos distribuídos, evidência, recuperação e governança. O Caderno 122 transforma essas lacunas em dez contratos candidatos interligados. O principal cuidado transversal é não permitir que uma propriedade local seja promovida a garantia global: bytes íntegros não garantem significado comum; etapa concluída não garante objeto concluído; assinatura não prova legitimidade; aquisição íntegra não prova completude da fonte; timestamp não prova causalidade; revogação não apaga cópias; chave idempotente não resolve sozinha uma partição; silêncio não prova inexistência; backup não prova confiança ambiental; publicação não equivale a aprovação.

**Estado final deste documento:** errata documental elaborada; E122-01 a E122-10 são propostas; A121-01 a A121-10 permanecem ABERTOS; T122 não executados; decisões normativas reservadas ao autor.

**Próxima etapa recomendada:** Caderno Técnico Experimental 123 — revisão adversarial integrada do Caderno 122, examinando contradições entre E122, dependências transversais, falhas combinadas, condições de reabertura e critérios de evidência, sem presumir aprovação ou implementação.
