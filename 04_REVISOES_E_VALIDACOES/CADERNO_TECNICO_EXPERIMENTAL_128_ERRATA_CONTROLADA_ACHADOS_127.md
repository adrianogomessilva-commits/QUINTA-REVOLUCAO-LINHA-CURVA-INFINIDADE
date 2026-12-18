# Caderno Técnico Experimental 128 — Errata controlada dos achados A127

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental controlada; contratos candidatos; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 127 — Revisão Adversarial Integrada do Caderno 126  
**Objeto examinado:** arquivo integral recuperado; Blob SHA `c4b2a357872d8c3c913fa4c152b18528053784ac`; 32.113 caracteres.

## 1. Objetivo e limites

Este caderno responde individualmente aos dez achados A127-01 a A127-10. Cada resposta propõe refinamentos de contrato, invariantes, estados, evidências exigidas, casos-limite, dependências e critérios para futura reavaliação. A intenção é reduzir ambiguidades sem declarar resolvido aquilo que ainda depende de decisão normativa, implementação ou prova.

Os contratos E128 são propostas candidatas. Não constituem aprovação do autor, especificação congelada, implementação, certificação ou demonstração de segurança. Prioridades e critérios herdados são mantidos como referência documental; nenhuma classificação operacional é inferida.

**Limites:** Caderno 127 recuperado integralmente e examinado. Não houve implementação, execução de código, criação ou execução de fixtures, testes, fuzzing, benchmark, prova formal, comparação diferencial, auditoria independente ou validação operacional, computacional, criptográfica ou de segurança. Os cenários T128 são propostas, não experimentos. Esta revisão não é auditoria integral do repositório.

Preservar Fórmulas 001–122 e Cadernos 001–127, sem apagamento, substituição ou renumeração. O Caderno 128 é aditivo. Autoria e decisões normativas permanecem com Adriano Gomes da Silva.

## 2. Convenções e distinções

- **Contrato candidato:** regra proposta para avaliação e eventual aprovação.
- **Identidade de definição:** identificador e conteúdo versionado de um perfil, política ou esquema; não é identidade de uma implementação.
- **Conformidade declarada:** afirmação de um componente sobre seu comportamento; não equivale a conformidade verificada.
- **Evidência vinculada:** artefatos cuja relação com uma mesma operação é explicitamente demonstrável.
- **INDETERMINADO:** evidência, autoridade, cobertura ou semântica insuficiente para conclusão.
- **ABERTO:** achado sem demonstração suficiente de atendimento aos critérios de reavaliação.
- **Critério de saída:** condição para iniciar reavaliação; não encerra automaticamente achado.
- **Cenário proposto:** descrição para futura especificação e teste; não executado.

Uma assinatura ou digest pode sustentar integridade de bytes sob certas premissas, mas não prova por si só legitimidade, correção, completude, independência ou verdade.

## 3. Erratas controladas E128

### E128-01 — Identidade imutável de perfis, conformidade de consumidores e retirada de versões

**Achado respondido:** A127-01 (P0).

**Objetivo:** reduzir a possibilidade de componentes afirmarem usar o mesmo perfil enquanto interpretam definições materialmente diferentes.

**Contrato candidato:**
1. Cada perfil deve possuir identificador lógico, versão explícita e identificador imutável de conteúdo, calculado sobre uma representação de perfil definida por regra própria.
2. O documento do perfil deve declarar a versão do formato que o descreve, a semântica normativa, as extensões permitidas, as regras de canonicalização, os limites e o status de ciclo de vida.
3. Identidade do perfil e identidade do parser são entidades distintas. O consumidor deve registrar ambos, incluindo versão do componente e configuração efetiva.
4. Uma declaração de conformidade deve indicar escopo: parsing, canonicalização, validação semântica, migração, extensão ou apenas leitura. Não se aceita a expressão genérica “compatível” sem escopo.
5. Vetores normativos devem conter entradas, saídas esperadas, erros esperados e casos ambíguos. A aprovação de vetores não prova ausência de defeitos fora do corpus.
6. A negociação entre produtores e consumidores deve ser explícita. Ausência de acordo sobre perfil ou capacidade material deve resultar em rejeição, modo restrito ou INDETERMINADO, conforme política aprovada.
7. Retirada de perfil deve gerar evento versionado com autoridade, motivo, escopo, data de vigência e política de transição. A retirada não altera retroativamente o conteúdo histórico do perfil.
8. Migrações devem registrar origem, destino, ferramenta, versão, parâmetros, perdas, campos preservados e resultado; transformação não deve sobrescrever bytes originais.
9. Digest do perfil prova correspondência de conteúdo sob o algoritmo e codificação declarados; não prova que o perfil é correto ou foi aprovado pela autoridade legítima.

**Invariantes candidatos:**
- mesmo identificador imutável implica mesmo conteúdo de definição, sob regra de digest declarada;
- mesmo nome lógico com conteúdo diferente nunca é tratado como mesma versão;
- consumidor não declara conformidade fora do escopo efetivamente evidenciado;
- retirada e migração preservam o histórico;
- divergência material de perfil bloqueia conclusão afirmativa de equivalência.

**Casos-limite:** perfil com digest idêntico mas autoridade contestada; colisão de identificador lógico; consumidor que suporta leitura mas não valida extensão; perfil retirado durante processamento; migração com perda de campo; biblioteca de parsing substituída sem mudança da versão nominal.

**Dependências:** E128-02, E128-04 e E128-10.

**Riscos remanescentes:** vetores não cobrem todos os comportamentos; implementação pode divergir apesar de declarar conformidade; digest depende de algoritmo e representação; uma autoridade legítima pode aprovar perfil defeituoso.

**Critérios de saída:** formato de perfil versionado; regra de identidade de conteúdo; matriz de conformidade por escopo; política de negociação e retirada; corpus normativo inicial; regras de migração e preservação; decisão explícita do autor.

**Estado:** A127-01 permanece ABERTO.

### E128-02 — Envelope transacional de execução e associação verificável entre entradas, ambiente e saídas

**Achado respondido:** A127-02 (P0).

**Objetivo:** evitar associação incorreta de evidências pertencentes a execuções distintas ou incompletas.

**Contrato candidato:**
1. Cada execução deve possuir identificador único no escopo declarado, geração/época quando necessário e estado de ciclo de vida.
2. O registro deve vincular, por relação explícita, entrada, parâmetros efetivos, perfil aplicado, ferramenta, ambiente, identidade do executor, início, término, saída e evidências produzidas.
3. Cada artefato vinculado deve ter identidade, digest, tipo, tamanho quando pertinente, origem e relação com a execução. Digest não substitui o vínculo causal.
4. Quando houver atestação, seu conteúdo deve declarar precisamente o que foi medido, por quem ou por qual mecanismo, sob qual raiz de confiança, em qual instante e para qual identificador de execução.
5. Nonce, desafio, contador ou mecanismo ant replay podem ser usados conforme o modelo de ameaça; sua necessidade e semântica devem ser explicitadas, não presumidas.
6. O registro da execução deve distinguir: preparada, iniciada, concluída, falhou, interrompida, evidência incompleta, associação em conflito e estado desconhecido.
7. Um recibo sem execução correspondente permanece órfão; uma execução sem saída ou sem evidência terminal não é concluída por inferência.
8. A associação de evidência deve ser validada antes de qualquer decisão que dependa da alegação de execução. Conflitos não são resolvidos por proximidade temporal ou semelhança de nome.
9. Execuções repetidas são eventos distintos, ainda que usem os mesmos insumos; equivalência de resultados exige critério próprio.

**Invariantes candidatos:**
- cada atestação aceita aponta para uma única execução e escopo;
- artefatos de execuções concorrentes não podem ser combinados silenciosamente;
- estado terminal é sustentado por evidência correspondente;
- interrupção e ausência de recibo não significam sucesso;
- replay ou duplicação de recibo é detectável ou permanece indeterminado.

**Casos-limite:** duas execuções com mesma ferramenta e horários próximos; saída produzida após timeout; recibo tardio; identificador reutilizado após restauração; execução em múltiplos nós; atestação válida para ambiente, mas não para os parâmetros específicos.

**Dependências:** E128-01, E128-04, E128-09 e E128-10.

**Riscos remanescentes:** mecanismo de atestação pode ser comprometido; relógios podem divergir; evidência pode ser incompleta; vínculo correto não prova correção semântica da ferramenta.

**Critérios de saída:** esquema do envelope; regras de unicidade e época; estados de execução; vínculo de artefatos; política de replay e recibos órfãos; modelo de ameaça; aprovação explícita do autor.

**Estado:** A127-02 permanece ABERTO.

### E128-03 — Contrato matemático por classe de grafo, semântica de ponto fixo e tratamento de não convergência

**Achado respondido:** A127-03 (P0).

**Objetivo:** impedir que o uso genérico de “ponto fixo” ou “agregação” oculte diferenças de domínio, ordem, terminação ou resultado parcial.

**Contrato candidato:**
1. Cada classe de operação sobre grafo deve declarar domínio de estados, relação de ordem, operadores, função de transferência, condição de igualdade e semântica de atualização.
2. Se a operação depender de monotonicidade, o contrato deve indicar em qual ordem e domínio a propriedade é exigida e como será sustentada.
3. Existência, unicidade e terminação são propriedades distintas; não se presume uma a partir da outra.
4. A estratégia de atualização — síncrona, assíncrona, por fila, por componentes ou outra — deve ser parte da definição quando puder afetar o resultado.
5. O contrato deve definir como tratar múltiplos pontos fixos, oscilação, ciclo inválido, ciclo permitido, limite de iteração, limite de recursos, interrupção e atualização concorrente.
6. Resultado parcial deve carregar indicador explícito de incompletude e não pode ser promovido a agregado final.
7. Quando a semântica não garantir convergência ou resultado único, a saída deve ser INDETERMINADO, conjunto de resultados admissíveis ou outro tipo explicitamente aprovado.
8. O resultado agregado deve registrar versão do grafo, conjunto efetivamente avaliado, regra, versão do avaliador e limites encontrados.
9. Reprodutibilidade exige fixar ou registrar todos os parâmetros capazes de alterar o resultado.

**Invariantes candidatos:**
- resultado final não depende de ordem incidental quando a especificação declarar independência de ordem;
- limite atingido não é interpretado como convergência;
- ciclo não é apagado nem convertido em ausência;
- múltiplos resultados possíveis não são reduzidos silenciosamente a um;
- alteração de grafo ou regra invalida agregado incompatível.

**Casos-limite:** função não monotônica; ponto fixo múltiplo; oscilação de período dois; grafo que cresce durante avaliação; atualização de aresta durante cálculo; limite de memória antes do limite de iteração; componente fortemente conexo com dependência externa desconhecida.

**Dependências:** E128-01, E128-05, E128-07 e E128-09.

**Riscos remanescentes:** demonstrações formais podem não cobrir implementação; custo computacional pode impedir avaliação completa; diferentes classes de grafo podem exigir contratos diferentes.

**Critérios de saída:** catálogo de classes; semântica matemática por classe; política de atualização; critérios de convergência e terminação; estados de parcialidade; exemplos resolvidos; aprovação do autor.

**Estado:** A127-03 permanece ABERTO.

### E128-04 — Máquina de estados de autoridade contestada e política de continuidade restrita

**Achado respondido:** A127-04 (P0).

**Objetivo:** definir como preservar segurança e continuidade quando uma raiz ou autoridade está contestada, suspensa ou comprometida, sem escolher arbitrariamente a autoridade legítima.

**Contrato candidato:**
1. Distinguir estados da autoridade: proposta, reconhecida, válida, contestada, suspensa, comprometida, em transição, substituída, revogada e indeterminada. O conjunto final depende de aprovação normativa.
2. Cada transição deve registrar autoridade que a propôs, autoridade que a aprovou, evidência, escopo, instante/intervalo de vigência e componentes afetados.
3. Contestação não equivale automaticamente a prova de comprometimento; ausência de prova também não equivale a garantia de integridade.
4. Para cada estado, uma matriz de capacidade deve definir operações permitidas, proibidas ou restritas. A matriz deve distinguir leitura histórica, novas autorizações, delegações, mudanças de política e operações irreversíveis.
5. Poder emergencial deve ter escopo mínimo, duração ou condição de expiração, trilha de auditoria e revisão posterior. Não deve adquirir permanência por omissão.
6. Se não existir autoridade de transição reconhecida, o sistema deve preservar o conflito e aplicar o modo conservador previamente aprovado; não inventar sucessor.
7. Atos praticados durante janela de contestação devem ser identificáveis e sujeitos a reavaliação, sem apagar seu registro original.
8. Recuperação deve incluir critérios para revalidar credenciais, delegações, componentes e decisões históricas potencialmente afetadas.
9. Confiança técnica, autoridade institucional e legitimidade normativa permanecem dimensões distintas.

**Invariantes candidatos:**
- autoridade contestada não se auto-restabelece por declaração própria;
- decisão provisória tem escopo e expiração;
- conflito de autoridade é visível e rastreável;
- operações irreversíveis não são liberadas por ambiguidade de autoridade;
- atos históricos são preservados e reavaliados, não reescritos.

**Casos-limite:** denúncia falsa de comprometimento; comprometimento confirmado sem sucessor disponível; duas autoridades concorrentes; emergência durante indisponibilidade de revisores; credencial revogada após ação irreversível; transição retroativa alegada.

**Dependências:** E128-02, E128-09 e E128-10.

**Riscos remanescentes:** regras técnicas não resolvem disputas jurídicas, políticas ou institucionais; modo conservador pode reduzir disponibilidade; nenhuma governança elimina erro humano ou conluio.

**Critérios de saída:** máquina de estados; matriz de operações; processo de contestação e recuperação; autoridade e escopo de emergência; revisão de atos históricos; aprovação explícita do autor.

**Estado:** A127-04 permanece ABERTO.

### E128-05 — Separação entre universo, capacidade de enumeração, cobertura observada e completude demonstrável

**Achado respondido:** A127-05 (P0).

**Objetivo:** impedir que o conjunto retornado pela própria coleta defina circularmente o universo cuja completude será alegada.

**Contrato candidato:**
1. Toda alegação de completude deve identificar o universo pretendido e a fonte independente, contrato, inventário ou regra externa que define esse universo.
2. Registrar separadamente: universo declarado, capacidade da origem de enumerá-lo, itens disponibilizados, itens adquiridos, itens validados, lacunas conhecidas e classes não observáveis.
3. A capacidade de enumeração deve ser qualificada: snapshot consistente, cursor estável, paginação mutável, exportação parcial, acesso limitado ou método desconhecido.
4. “Todas as páginas disponibilizadas foram percorridas” é uma afirmação sobre o processo de coleta; não é, isoladamente, prova de que a origem disponibilizou todos os itens do universo.
5. Contagens e totais só sustentam cobertura quando sua semântica, escopo, momento e origem forem conhecidos e quando houver reconciliação apropriada.
6. Sem snapshot ou mecanismo de consistência, registrar janela de aquisição, mutações conhecidas, limitações e risco de omissão.
7. Universo inferido exclusivamente a partir dos resultados observados não sustenta alegação de completude do universo externo.
8. Novos itens descobertos posteriormente geram adendo versionado, preservando o estado e manifesto anterior.
9. A conclusão deve usar linguagem proporcional: processo encerrado, enumeração concluída, cobertura parcial, cobertura demonstrada sob contrato definido ou INDETERMINADO.

**Invariantes candidatos:**
- fim da paginação não equivale automaticamente a completude externa;
- ausência de item não prova inexistência;
- universo observado não define sozinho o universo pretendido;
- divergência de contagens bloqueia alegação não qualificada;
- completude sempre declara escopo, método, período e limites.

**Casos-limite:** API sem snapshot; registros inseridos e removidos entre páginas; exportação com filtro oculto; total informado pela mesma origem mutável; partição de rede; item sem permissão de leitura; inventário externo desatualizado.

**Dependências:** E128-01, E128-02, E128-06 e E128-10.

**Riscos remanescentes:** fonte pode omitir deliberadamente dados; contrato de origem pode ser incorreto; universo externo pode ser impossível de conhecer integralmente.

**Critérios de saída:** taxonomia de universos; perfis de enumeração; matriz de cobertura; linguagem de alegações; regras de reconciliação e adendo; aprovação do autor.

**Estado:** A127-05 permanece ABERTO.

### E128-06 — Proveniência versionada de inferências e reconstruções temporais

**Achado respondido:** A127-06 (P1).

**Objetivo:** preservar a distinção entre evento, relato, inferência e conhecimento demonstrável em diferentes momentos.

**Contrato candidato:**
1. Inferência deve ser registrada como objeto derivado, separado dos eventos e declarações que a sustentam.
2. Cada inferência declara alegação, premissas, fontes, método, autor ou agente responsável, momento de produção, versão, escopo, limitações e estado de contestação.
3. A relação entre inferência e premissas deve ser rastreável; alteração material de premissa gera nova versão ou invalidação explícita da inferência anterior.
4. Reconstrução atual e reconstrução histórica devem ser objetos versionados distintos.
5. O sistema deve distinguir “informação disponível no registro”, “recepção demonstrada”, “conhecimento declarado”, “inferência retrospectiva” e “conhecimento não determinável”.
6. A ausência de confirmação de leitura ou recepção não prova desconhecimento; relato posterior não prova automaticamente conhecimento contemporâneo.
7. Toda mudança de conclusão deve registrar o que mudou, por quê, quando, com qual nova evidência e qual versão anterior permanece preservada.
8. Intervalos temporais incertos não devem ser convertidos em instantes exatos sem regra e evidência justificadas.

**Invariantes candidatos:**
- inferência nunca é armazenada como evento observado;
- revisão posterior não altera silenciosamente o registro contemporâneo;
- premissas e método permanecem identificáveis;
- ausência de log não prova ausência de conhecimento;
- incerteza temporal permanece explícita.

**Casos-limite:** relato oral tardio; mensagem enviada sem confirmação; canal offline; relógio divergente; testemunho contraditório; inferência dependente de fonte posteriormente revogada; reconstrução alterada por evidência descoberta anos depois.

**Dependências:** E128-04, E128-05 e E128-10.

**Riscos remanescentes:** conhecimento humano é parcialmente observável; inferências dependem de contexto; preservar versões não resolve divergência entre testemunhos.

**Critérios de saída:** esquema de inferência; vocabulário temporal; versionamento de reconstruções; trilha de alteração; exemplos de recepção incerta e evidência tardia; aprovação do autor.

**Estado:** A127-06 permanece ABERTO.

### E128-07 — Identidade de derivados, linhagem muitos-para-muitos e alcance verificável das ações downstream

**Achado respondido:** A127-07 (P1).

**Objetivo:** impedir que uma ação sobre um objeto ou destino seja confundida com tratamento completo de todos os derivados e cópias relevantes.

**Contrato candidato:**
1. Cada objeto e derivado deve ter identidade estável no escopo definido, versão, origem e relação de transformação.
2. Linhagem deve admitir relações muitos-para-muitos, agregações, divisões, resumos, caches, exportações e cópias quando forem relevantes ao domínio.
3. Cada transformação registra entradas, saídas, ferramenta, versão, regra, momento e perdas conhecidas.
4. Ações downstream devem distinguir bloqueio de uso, revogação de autorização, invalidação lógica, notificação, solicitação de eliminação e confirmação de eliminação física.
5. A confirmação deve apontar para objeto, versão, destino, escopo, método e evidência; confirmação genérica não é prova de tratamento de todos os derivados.
6. Caches, backups, cópias offline e destinos externos devem possuir classes e estados explícitos, inclusive não observável e desconhecido.
7. Agregação global deve expor cobertura do grafo de linhagem e destinos; nós desconhecidos ou não inventariados impedem alegação global irrestrita.
8. Exceções de retenção devem indicar autoridade, base, escopo, prazo, salvaguarda e revisão, sem converter retenção em eliminação.
9. Evidência posterior atualiza o estado por evento aditivo, preservando o histórico.

**Invariantes candidatos:**
- confirmação por destino não se propaga automaticamente a todos os derivados;
- identidade de objeto inclui versão/escopo suficiente para evitar confirmação sobre objeto errado;
- destino desconhecido não é contado como concluído;
- invalidação lógica não equivale a apagamento físico;
- cobertura do grafo acompanha toda alegação agregada.

**Casos-limite:** resumo de múltiplas fontes; cache offline; backup imutável; exportação por usuário; derivado sem metadados de origem; identificador reutilizado; destino que confirma recebimento mas não execução.

**Dependências:** E128-03, E128-05, E128-08, E128-09 e E128-10.

**Riscos remanescentes:** derivados não rastreados podem existir fora do controle; prova de eliminação física pode ser limitada; retenção depende de regras externas.

**Critérios de saída:** esquema de identidade e linhagem; taxonomia de destinos; estados por classe de ação; regra de agregação; política de exceções; exemplos de cobertura incompleta; aprovação do autor.

**Estado:** A127-07 permanece ABERTO.

### E128-08 — Coordenação distribuída, identidade global de operação e reconciliação após partição

**Achado respondido:** A127-08 (P1).

**Objetivo:** reduzir duplicação, supressão ou associação incorreta de efeitos externos quando múltiplos controladores atuam sob partição, restauração ou migração.

**Contrato candidato:**
1. Cada operação possui identidade global no escopo declarado, incluindo origem, destino, tipo, parâmetros relevantes, geração/época e relação com tentativas anteriores.
2. O contrato define qual entidade ou mecanismo possui autoridade para serializar operações por escopo. Se não houver autoridade única, a estratégia de coordenação e seus limites devem ser explícitos.
3. Fencing, geração de época, lease ou mecanismo equivalente só pode ser usado se sua semântica, autoridade e limites forem definidos.
4. Uma tentativa, um pedido aceito pelo provedor e um efeito externo confirmado são estados distintos.
5. Recibos tardios devem ser associados à operação e geração corretas; conflitos de identidade ou de parâmetros permanecem em quarentena.
6. Restauração deve identificar ponto temporal, estado remoto conhecido e operações potencialmente posteriores ao backup.
7. Migração de destino preserva vínculo entre identidade anterior e nova; renomear destino não cria permissão automática para repetir efeito.
8. Garantias de unicidade são limitadas ao escopo e às capacidades demonstráveis do provedor.
9. Se o provedor não permitir consulta ou idempotência verificável, a política de retry de efeito irreversível exige decisão explícita e registro do risco.

**Invariantes candidatos:**
- duas regiões não criam identidades independentes para o mesmo efeito lógico sem regra de coordenação;
- timeout não é prova de falha remota;
- restauração não apaga recibos posteriores conhecidos;
- recibo conflitante não é descartado por conveniência;
- garantia “exatamente uma vez” não é declarada sem contrato demonstrável.

**Casos-limite:** partição entre regiões; retry simultâneo; recibo atrasado; provedor sem consulta; migração de conta; restauração antiga; operação parcialmente compensada; autoridade de coordenação indisponível.

**Dependências:** E128-01, E128-05, E128-07 e E128-10.

**Riscos remanescentes:** provedor externo pode não oferecer semântica suficiente; coordenação pode reduzir disponibilidade; eventos remotos podem ser impossíveis de reconciliar completamente.

**Critérios de saída:** identidade global e escopo; autoridade de coordenação; máquina de estados; protocolo de restauração e migração; tratamento de recibos tardios; limites do provedor; aprovação do autor.

**Estado:** A127-08 permanece ABERTO.

### E128-09 — Matriz probatória por alegação e dimensão, com agregação conservadora e cobertura explícita

**Achado respondido:** A127-09 (P1).

**Objetivo:** impedir que independência parcial, desconhecida ou não avaliada seja convertida em rótulo global de independência.

**Contrato candidato:**
1. Toda avaliação declara uma alegação específica, período, finalidade, fontes consideradas e dimensões relevantes.
2. A matriz mínima deve cruzar alegação, fonte, dimensão, relação de dependência, evidência, cobertura e estado de avaliação.
3. Estados candidatos por dimensão: dependência demonstrada, independência sustentada dentro do escopo, correlação desconhecida, não avaliada, contraditória ou não aplicável. Vocabulário final depende de aprovação.
4. Independência em uma dimensão não se propaga para outras dimensões.
5. Dependências transitivas e raízes comuns devem ser registradas quando conhecidas; ausência de descoberta não prova ausência de dependência.
6. Cópias, republicações e derivados da mesma origem não contam como novas origens independentes.
7. Qualquer síntese deve preservar dimensões não avaliadas e cobertura; rótulo global só pode ser usado se houver regra aprovada e escopo explícito.
8. Não produzir escore numérico sem método, pesos, validação e aprovação explícitos.
9. A conclusão deve indicar o que a matriz permite afirmar e o que permanece indeterminado.

**Invariantes candidatos:**
- independência é relativa à alegação e dimensão;
- correlação desconhecida nunca é convertida em independência;
- quantidade de documentos não substitui independência de origem;
- cobertura insuficiente limita a conclusão;
- resumo não apaga dependências comuns.

**Casos-limite:** coleta independente com mesma origem de dados; infraestrutura comum; autoridade temporal compartilhada; fontes com financiamento comum; auditorias que compartilham fornecedor; dimensão não avaliada por falta de acesso.

**Dependências:** E128-01, E128-02, E128-04, E128-05, E128-07 e E128-10.

**Riscos remanescentes:** dependências ocultas podem permanecer; dimensões dependem da alegação; a matriz não substitui julgamento probatório ou investigação independente.

**Critérios de saída:** formato da matriz; taxonomia de estados; regras de dependência transitiva; política de síntese; exemplos de independência parcial e desconhecida; aprovação do autor.

**Estado:** A127-09 permanece ABERTO.

### E128-10 — Máquina de estados integrada, transições bloqueantes e evidência de maturidade

**Achado respondido:** A127-10 (P1).

**Objetivo:** evitar que critérios locais sejam interpretados como aprovação, adoção ou maturidade global sem dependências e evidências satisfeitas.

**Contrato candidato:**
1. Definir entidades separadas para achado, proposta, contrato, perfil, implementação, teste, evidência, decisão, cenário e componente operacional. Cada entidade possui ciclo de vida próprio, ligado por relações explícitas.
2. Definir estados comuns quando semanticamente aplicáveis: rascunho, proposto, em revisão, aprovado normativamente, especificado, implementado, testado, verificado, adotado, suspenso, substituído e encerrado.
3. Não presumir que todos os estados sejam lineares ou que uma entidade precise atravessar todos; transições válidas dependem do tipo de entidade.
4. Cada transição deve registrar autoridade, escopo, versão, justificativa, evidência, instante, dependências e eventuais dissensos.
5. Dependência bloqueante não satisfeita impede a transição que dela depende; exceção deve ser explicitamente autorizada, limitada e registrada.
6. “Publicado”, “aprovado”, “implementado”, “testado”, “verificado independentemente” e “adotado” são estados distintos.
7. Critérios de saída de cada bloco devem distinguir documentação completa, decisão normativa, implementação, teste e validação externa.
8. Mudança emergencial deve ter expiração verificável, responsável pela revisão, condição de rollback e registro de adoção. Expiração não pode ser presumida apenas pela passagem do tempo se o relógio ou o mecanismo de expiração não for confiável.
9. Reabertura preserva estado anterior, motivo, evidência nova e relação com decisões anteriores.
10. Painéis e relatórios devem exibir estado, escopo, data da evidência e limitações; não resumir estados heterogêneos em um único selo de maturidade sem regra aprovada.

**Invariantes candidatos:**
- publicação não equivale a aprovação;
- aprovação normativa não equivale a implementação;
- implementação não equivale a teste;
- teste interno não equivale a auditoria independente;
- dependência bloqueante não é ignorada silenciosamente;
- encerramento é rastreável, limitado ao escopo e reversível por processo de reabertura.

**Casos-limite:** bloco documental concluído com dependência aberta; teste executado em versão diferente da publicada; emergência sem revisor disponível; expiração de política durante falha de relógio; reabertura após nova evidência; componente implementado sem aprovação normativa.

**Dependências:** todos os blocos E128-01 a E128-09.

**Riscos remanescentes:** governança formal pode ser impraticável em equipe pequena; autoridade legítima depende de decisão humana/institucional; evidência de maturidade pode ficar desatualizada.

**Critérios de saída:** modelo de entidades e estados; matriz de transições; regras de bloqueio e exceção; modelo de evidência por maturidade; política emergencial e de rollback; regras de reabertura; aprovação explícita do autor.

**Estado:** A127-10 permanece ABERTO.

## 4. Matriz de rastreabilidade A127 → E128

| Achado | Errata | Resposta central | Estado |
|---|---|---|---|
| A127-01 | E128-01 | identidade imutável e conformidade de perfis | ABERTO |
| A127-02 | E128-02 | vínculo transacional da execução e atestação | ABERTO |
| A127-03 | E128-03 | contrato matemático por classe de grafo | ABERTO |
| A127-04 | E128-04 | autoridade contestada e continuidade restrita | ABERTO |
| A127-05 | E128-05 | universo, enumeração e completude | ABERTO |
| A127-06 | E128-06 | proveniência de inferências e reconstruções | ABERTO |
| A127-07 | E128-07 | identidade e linhagem downstream | ABERTO |
| A127-08 | E128-08 | coordenação distribuída e reconciliação | ABERTO |
| A127-09 | E128-09 | independência por alegação e dimensão | ABERTO |
| A127-10 | E128-10 | estados integrados e evidência de maturidade | ABERTO |

A correspondência um-para-um facilita rastreabilidade, mas não torna as erratas independentes. A aprovação isolada de um bloco não satisfaz automaticamente suas dependências.

## 5. Matriz de dependências E128

| Errata | Dependências principais | Razão |
|---|---|---|
| E128-01 | E128-02, E128-04, E128-10 | identidade do perfil, execução e autoridade de versão |
| E128-02 | E128-01, E128-04, E128-09, E128-10 | vínculo de execução, confiança e evidência |
| E128-03 | E128-01, E128-05, E128-07, E128-09 | grafo, versão, cobertura e agregação |
| E128-04 | E128-02, E128-09, E128-10 | autoridade, atestação e transições |
| E128-05 | E128-01, E128-02, E128-06, E128-10 | perfil de aquisição, proveniência e histórico |
| E128-06 | E128-04, E128-05, E128-10 | autoridade, cobertura e versionamento |
| E128-07 | E128-03, E128-05, E128-08, E128-09, E128-10 | linhagem, cobertura, efeitos e evidência |
| E128-08 | E128-01, E128-05, E128-07, E128-10 | identidade, destino e coordenação |
| E128-09 | E128-01, E128-02, E128-04, E128-05, E128-07, E128-10 | proveniência, raízes e cobertura |
| E128-10 | todos os blocos | governança e transições transversais |

**Ordem sugerida de análise:** E128-10 para vocabulário de estados e autoridade; E128-01 para identidade dos contratos; E128-04 para governança de confiança; E128-02 e E128-05 para execução e aquisição; E128-03 para semântica de grafos; E128-06 a E128-09 para histórico, derivados, operações distribuídas e evidência; por fim, revisão integrada. A ordem é sugestão, não decisão normativa.

## 6. Cenários T128 — propostas, não executadas

| ID | Cenário combinado proposto | Blocos |
|---|---|---|
| T128-01 | consumidores declaram o mesmo perfil, mas o digest da definição, o escopo de conformidade ou a versão efetiva divergem | E128-01 |
| T128-02 | recibo de atestação de uma execução concorrente é associado a outra entrada após restauração | E128-02 |
| T128-03 | ciclo possui múltiplos pontos fixos ou oscilação e o limite de iteração é atingido | E128-03 |
| T128-04 | autoridade é contestada durante operação irreversível e não há sucessor reconhecido | E128-04 |
| T128-05 | paginação termina normalmente, mas universo externo não é enumerável de modo estável | E128-05 |
| T128-06 | nova evidência altera inferência histórica e precisa preservar a reconstrução anterior | E128-06 |
| T128-07 | derivado de múltiplas origens permanece em cache offline após confirmação no destino principal | E128-07 |
| T128-08 | regiões isoladas emitem operações concorrentes e recebem recibos em ordem invertida | E128-08 |
| T128-09 | fontes independentes em coleta compartilham origem, infraestrutura e autoridade temporal | E128-09 |
| T128-10 | um bloco atende ao critério documental local, mas depende de contrato não aprovado e de implementação não testada | E128-10 |

**Estado dos T128:** dez cenários propostos para futura especificação. Nenhum fixture foi criado; nenhum teste foi executado; não há resultado experimental.

## 7. Decisões reservadas ao autor

Permanecem exclusivamente reservadas ao autor:
- aprovar, rejeitar, alterar ou adiar cada contrato E128;
- escolher formatos de perfil, algoritmos de digest, regras de compatibilidade e políticas de retirada;
- definir mecanismo de atestação, modelo de ameaça e raízes de confiança;
- aprovar semânticas matemáticas por classe de grafo;
- definir autoridade de bootstrap, contestação, emergência e recuperação;
- estabelecer o que pode ser considerado universo e completude em cada domínio;
- aprovar vocabulário de inferência e reconstrução histórica;
- definir alcance e exceções de ações downstream;
- estabelecer política de coordenação de operações externas;
- aprovar matriz probatória e qualquer síntese de independência;
- escolher máquina de estados, governança, critérios de maturidade e encerramento.

Este caderno não seleciona tecnologia, algoritmo criptográfico, infraestrutura, fornecedor, padrão regulatório, jurisdição ou certificação. Não atribui ao autor decisões que ainda não foram explicitamente tomadas.

## 8. Estado dos achados e preservação histórica

A127-01 a A127-10 permanecem **ABERTOS**. E128-01 a E128-10 são respostas documentais candidatas, não aprovação, implementação ou resolução.

A125-01 a A125-10 permanecem conforme o histórico anterior; este caderno não os encerra. Achados anteriores não mencionados conservam seus estados previamente registrados.

Fórmulas 001–122 e Cadernos 001–127 devem permanecer preservados sem apagamento, substituição ou renumeração. Caderno 128 é aditivo.

## 9. Estado real do trabalho e limitações

**Realizado documentalmente:**
- recuperação e leitura integral do Caderno 127;
- resposta estruturada aos dez achados A127;
- dez erratas E128 com contratos candidatos;
- invariantes, casos-limite, dependências, riscos e critérios de saída;
- matriz A127→E128;
- matriz de dependências;
- dez cenários T128 propostos;
- registro de decisões reservadas e limites.

**Não realizado:**
- aprovação normativa do autor;
- implementação;
- criação ou execução de fixtures;
- testes unitários, integração, propriedade, fuzzing ou testes de segurança;
- benchmark, prova formal ou comparação diferencial;
- auditoria independente;
- validação operacional, computacional, criptográfica ou de segurança;
- encerramento de A127 ou de achados anteriores.

## 10. Conclusão e próxima etapa

O Caderno 128 organiza respostas candidatas aos dez achados A127. Os refinamentos enfatizam identidade imutável e conformidade de perfis; associação transacional de evidências de execução; semântica matemática de grafos; estados de autoridade contestada; separação entre universo e cobertura; proveniência de inferências; identidade de derivados; coordenação distribuída; independência probatória dimensional; e governança integrada.

A regra central permanece: um contrato mais detalhado reduz ambiguidades documentais, mas não demonstra que uma implementação o cumpra. Qualquer alegação de funcionamento, segurança, interoperabilidade ou maturidade dependerá de decisões explícitas, implementação identificada e evidência proporcional.

**Estado final:** dez erratas E128 registradas como propostas; A127-01 a A127-10 permanecem ABERTOS; dez cenários T128 propostos e não executados; decisões normativas reservadas ao autor; nenhuma validação computacional ou independente realizada.

**Próxima etapa recomendada:** Caderno Técnico Experimental 129 — Revisão Adversarial Integrada do Caderno 128, examinando conflitos entre os contratos, estados, autoridade, identidade, cobertura, execução distribuída e critérios de saída. Preservar integralmente todos os registros anteriores.
