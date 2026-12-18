# Caderno Técnico Experimental 111 — Revisão adversarial do Caderno 110

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; achados abertos; não aprovada, não congelada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 110 — Errata controlada dos achados A109-01 a A109-10

## 1. Objetivo, escopo e preservação

Este caderno examina criticamente se as estruturas propostas no Caderno 110 são suficientemente precisas, tipadas, rastreáveis e operacionalizáveis para servirem de base a uma especificação posterior. A revisão procura lacunas introduzidas ou ainda não resolvidas pela errata, sem tratar a inclusão de campos e tabelas como prova de solução.

Preservam-se as Fórmulas 001–122, os Cadernos 001–110, seus históricos e o contrato matemático LP/Farkas. Nenhuma fórmula é alterada, substituída ou renumerada. Esta revisão não escolhe protocolo, gramática, algoritmo, tecnologia, política de evidência, álgebra lógica ou máquina de estados em nome do autor.

A análise é documental. Não foram executados código, parser, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise dinâmica, auditoria independente ou validação computacional/de segurança. Os cenários T111 abaixo são propostas de verificação futura, não testes executados.

## 2. Método e escala de prioridade

Cada achado identifica a seção do Caderno 110 afetada, a lacuna concreta, o risco, a correção documental necessária e um critério de saída. P0 indica bloqueio de definição essencial antes de especificação/implementação segura; P1 indica lacuna material que impede demonstração reproduzível; P2 indica melhoria de rastreabilidade ou precisão. Prioridade não significa que o defeito foi observado em execução.

## 3. A111-01 — Domínios separados ainda sem contrato de tipos, nulabilidade e consistência

**Prioridade:** P0  
**Referência:** Caderno 110, seção 2 (E110-01), especialmente tabela de valores candidatos e matriz de combinação.

**Achado:** separar resultado, conhecimento, aplicabilidade e operação é útil, mas a separação nominal não garante independência semântica. O Caderno 110 ainda não define tipos formais, cardinalidade, nulabilidade, valores obrigatórios por estado, nem a regra para combinações aparentemente incompatíveis. Por exemplo, `resultado=TRUE` com `conhecimento=CONTRADITÓRIO`, ou `aplicabilidade=NÃO_APLICÁVEL` com `resultado=FALSE`, pode significar erro, escopos diferentes ou dimensões legítimas — o modelo não permite decidir. `CONHECIDO_NO_ESCOPO` também não esclarece se descreve conhecimento, suficiência de evidência ou uma conclusão.

**Risco:** implementações diferentes podem serializar a mesma situação de modos incompatíveis, ou aceitar combinações contraditórias sem diagnóstico.

**Correção requerida:** definir um esquema tipado versionado; distinguir ausência de valor, valor desconhecido, não avaliação e não aplicabilidade; declarar invariantes entre domínios; definir escopo e versão temporal da proposição; especificar combinações válidas, inválidas e condicionais; e fornecer exemplos positivos e negativos com serialização exata. Se uma dimensão não se aplicar, sua representação deverá ser explícita e não confundida com `null`, string vazia ou valor padrão.

**Critério de saída:** esquema fechado e validável, com tabela exaustiva de combinações relevantes, regras de nulabilidade e transições; nenhuma enumeração final presumida sem decisão explícita do autor.  
**Estado:** ABERTO.

## 4. A111-02 — Identidade de eventos, unicidade, idempotência e integridade de referências incompletas

**Prioridade:** P0  
**Referência:** Caderno 110, seção 3 (E110-02), envelope conceitual de evento.

**Achado:** o envelope lista `event_id`, `producer_id`, `producer_epoch`, `subject_id`, `correlation_id` e `causal_predecessors`, mas não define o espaço de nomes, o escopo de unicidade, a geração de identificadores, a colisão, a retenção de identificadores após reinício, nem como validar referências a predecessores. Também não define se repetição de entrega é idempotente em todos os efeitos ou apenas no registro do evento. Uma referência causal ausente, órfã, circular ou apontando para outro produtor/época pode comprometer a reconstrução da história.

**Risco:** duplicatas podem ser contadas como novas ocorrências; colisões podem fundir eventos distintos; referências inválidas podem produzir uma cadeia causal falsa.

**Correção requerida:** especificar namespace e unicidade por perfil/instalação/produtor/época; política de geração e colisão; regra de deduplicação e idempotência por tipo de evento; integridade referencial; tratamento de predecessor desconhecido, atrasado, revogado ou inacessível; detecção de ciclos; e política de autenticação/integridade separada da identidade. Separar `byte_range` de `logical_position`, cada qual com unidade, origem e convenção de limites.

**Critério de saída:** envelope versionado e esquema verificável, com regras determinísticas para colisões, duplicatas, reinícios, referências órfãs e ciclos, sem inferir autenticidade apenas do identificador.  
**Estado:** ABERTO.

## 5. A111-03 — Perfil de framing não separa regra normativa, hipótese do cenário e resultado observado

**Prioridade:** P0  
**Referência:** Caderno 110, seção 4 (E110-03), campos de perfil e matriz de cenários.

**Achado:** a tabela combina campos descritivos de perfil com `classificação` (VÁLIDO, INVÁLIDO, CONDICIONAL, NÃO_APLICÁVEL), mas não esclarece se essa classificação é uma regra normativa, uma expectativa do cenário ou o resultado efetivamente observado em uma execução. Tampouco define a própria codificação/framing do perfil, como a versão do perfil é vinculada à entrada e como se expressam cardinalidades exatas (unidades por fluxo, documentos por unidade, envelopes por documento).

**Risco:** uma expectativa pode ser reportada como resultado medido; perfis diferentes podem interpretar de modo incompatível a mesma sequência de octetos.

**Correção requerida:** dividir os campos em: contrato normativo do perfil; pré-condições e parâmetros do cenário; oráculo esperado; resultado observado; e conclusão da comparação. Definir formalmente unidade, envelope, documento, fluxo, cardinalidades e camadas; declarar codificação e mecanismo de delimitação; estabelecer como perfil e versão são fixados antes da execução; e especificar o tratamento de múltiplos documentos, múltiplas unidades, dados residuais e fim do transporte.

**Critério de saída:** modelo de perfil e cenário sem campos semanticamente sobrecarregados, com cardinalidades formais e distinção inequívoca entre esperado e observado.  
**Estado:** ABERTO.

## 6. A111-04 — Contradição e suficiência de evidência sem comparabilidade formal das alegações

**Prioridade:** P1  
**Referência:** Caderno 110, seção 5 (E110-04), registro por fonte e agregação.

**Achado:** a expressão `CONTRADIÇÃO_NO_MESMO_ESCOPO` depende de demonstrar que as fontes tratam da mesma proposição, definição operacional, universo, período, unidade, método e tolerância. A tabela não define esses critérios nem como lidar com intervalos temporais parcialmente sobrepostos, populações diferentes, medições com incerteza, fontes derivadas de uma fonte comum ou cópias sindicadas. Também não separa ausência de uma peça no conjunto consultado de evidência negativa obtida por busca ou medição.

**Risco:** divergência aparente pode ser rotulada como contradição; fontes dependentes podem ser contadas como confirmação independente; evidência negativa pode ser confundida com falta de busca.

**Correção requerida:** definir um identificador tipado de alegação e os atributos mínimos de comparabilidade; registrar método, unidade, incerteza e cobertura; modelar dependência/proveniência entre fontes; distinguir busca sem resultado, observação negativa e ausência documental; e definir agregação por classe de proposição, incluindo tratamento de evidências incompatíveis e limites de inferência.

**Critério de saída:** critérios explícitos para comparabilidade, independência e suficiência, demonstrados em casos de conflito verdadeiro, conflito aparente, fonte derivada e evidência negativa.  
**Estado:** ABERTO.

## 7. A111-05 — Relações de comparação não definem domínio, observáveis nem tratamento de não determinismo

**Prioridade:** P1  
**Referência:** Caderno 110, seção 6 (E110-05), níveis de comparação.

**Achado:** igualdade de saída, equivalência comportamental e equivalência de execução são categorias úteis, porém podem sobrepor-se e ainda não têm domínios matemáticos ou operacionais fechados. A ficha não define o conjunto de entradas/traços admissíveis, o que conta como observável, a normalização autorizada, nem como tratar aleatoriedade, concorrência, timeout, diferenças de ambiente ou propriedades estatísticas. Exigir reflexividade, simetria e transitividade só é adequado se a relação for realmente uma relação de equivalência sobre domínio declarado; conformidade ou refinamento podem exigir outra estrutura.

**Risco:** resultados de comparação não serão reproduzíveis e uma relação mais fraca poderá ser apresentada indevidamente como equivalência.

**Correção requerida:** definir cada relação separadamente, declarar domínio, perfil, entradas, observáveis, efeitos laterais, normalização e ambiente; indicar se a relação é igualdade, equivalência, conformidade, refinamento ou comparação estatística; definir oráculos para comportamento não determinístico e critérios de repetição/confiança, quando aplicáveis.

**Critério de saída:** relações formalizadas sem sobreposição ambígua, com propriedades matemáticas pertinentes e oráculos reproduzíveis para casos determinísticos e não determinísticos.  
**Estado:** ABERTO.

## 8. A111-06 — Catálogo de requisitos e cobertura não definem atomicidade, baseline e autoridade

**Prioridade:** P1  
**Referência:** Caderno 110, seção 7 (E110-06), catálogo e cobertura.

**Achado:** os campos propostos não definem quando um enunciado é suficientemente atômico, como requisitos são divididos ou consolidados, quem aprova a baseline, como mudanças de versão afetam o denominador, nem como tratar requisitos retirados, substituídos, duplicados ou bloqueados por decisão pendente. `VERIFICADO` pode significar inspeção documental, execução de teste ou validação; a distinção aparece no texto, mas não está codificada no status e no relatório de cobertura.

**Risco:** percentuais de cobertura podem variar por mudança silenciosa do denominador ou misturar evidências de força diferente.

**Correção requerida:** definir identidade persistente, atomicidade, baseline e autoridade de aprovação; registrar histórico de alterações e relações `supersedes`/`duplicates`/`decomposes`; separar status do requisito, método de verificação, resultado e força da evidência; e congelar o conjunto/versão usado em cada cálculo de cobertura. O denominador deverá declarar regras para exclusões e requisitos não aplicáveis.

**Critério de saída:** catálogo versionado com baseline identificável, regras de mudança, autoridade e cálculo reproduzível de cobertura por tipo de evidência.  
**Estado:** ABERTO.

## 9. A111-07 — Trilha temporal não resolve intervalos, incerteza de relógio, correções e confiança

**Prioridade:** P1  
**Referência:** Caderno 110, seção 8 (E110-07), tempos e trilha histórica.

**Achado:** separar tempo do evento, observação e registro é necessário, mas cada um pode ser pontual ou intervalar, ter precisão diferente e derivar de relógios com incerteza, fuso ou sincronização desconhecida. Não há convenção para limites de intervalos, ordenação quando intervalos se sobrepõem, correção versus retratação versus substituição, nem regra para conflitos entre fontes temporais. A presença de múltiplos predecessores e forks também exige validação de aciclicidade e tratamento de merge.

**Risco:** o sistema pode produzir cronologia mais precisa do que as fontes permitem, ou apagar a distinção entre correção histórica e invalidação de uma afirmação.

**Correção requerida:** definir representação temporal (instante/intervalo, precisão, fuso, escala, incerteza e origem); regras de comparação e não ordenabilidade; tipos distintos de correção, retratação e supersessão; política de autoridade temporal; e validação de ciclos/ramificações/merge na trilha causal.

**Critério de saída:** modelo temporal e histórico capaz de preservar incerteza, conflitos e versões sem inventar ordem total ou apagar registros anteriores.  
**Estado:** ABERTO.

## 10. A111-08 — Grafo de dependências precisa de semântica executável e snapshots consistentes

**Prioridade:** P1  
**Referência:** Caderno 110, seção 9 (E110-08), nós, arestas e impacto.

**Achado:** tipar nós e relações é um avanço, mas não basta para determinar o significado de caminhos compostos. O documento não fecha identidade/versionamento de nós, direção de cada aresta, condições de transitividade, ciclos permitidos, escopo do snapshot, nem o algoritmo conceitual para propagar impacto. Relações como `depende de`, `deriva de`, `verifica`, `contradiz`, `substitui` e `revoga` não têm semântica intercambiável. Um caminho transitivo pode ou não preservar o significado da relação inicial.

**Risco:** análise de impacto pode propagar revogação indevidamente, deixar dependências relevantes de fora ou misturar versões de artefatos.

**Correção requerida:** definir identidade imutável por versão; tipagem e direção de arestas; regras de composição por pares de tipos; ciclos admissíveis e tratamento; snapshot consistente; alcance direto/transitivo por tipo de relação; e justificativa legível de cada item classificado como afetado, potencialmente afetado ou não afetado.

**Critério de saída:** semântica do grafo formalizada por tipo de aresta, com exemplos de caminhos válidos/inválidos, snapshot versionado e relatório de impacto reproduzível.  
**Estado:** ABERTO.

## 11. A111-09 — Estados temporais e operacionais não possuem máquina de estados por dimensão

**Prioridade:** P1  
**Referência:** Caderno 110, seção 10 (E110-09), temporalidade e estados.

**Achado:** o Caderno 110 propõe validade, observação, registro, divergências e máquina de estados, mas não define intervalos de validade, limites inclusivos/exclusivos, granularidade, fusos, horário de verão, escalas temporais ou conflitos de relógio. Também não define se cada dimensão possui sua própria máquina de estados, quais transições são permitidas, quais eventos as autorizam e como versões concorrentes são reconciliadas.

**Risco:** estados podem regredir ou avançar sem causa rastreável; registros válidos em um período podem ser aplicados fora dele.

**Correção requerida:** especificar máquinas de estado separadas por dimensão; transições com pré-condições, evento causador, autoridade, evidência e possibilidade de reversão/reabertura; representação de intervalos temporais e incerteza; e política de conflitos entre afirmações temporais concorrentes. Não usar um único estado global para colapsar dimensões independentes.

**Critério de saída:** tabelas de transição completas por dimensão, intervalos temporais tipados e cenários de conflito/reabertura definidos.  
**Estado:** ABERTO.

## 12. A111-10 — Rastreabilidade de cenários e proveniência não possuem manifesto reproduzível completo

**Prioridade:** P1  
**Referência:** Caderno 110, seção 11 (E110-10), matriz de rastreabilidade e proveniência.

**Achado:** a matriz de correspondência é documental, mas ainda não estabelece cardinalidade das relações requisito–achado–cenário–fixture–execução–resultado, nem um manifesto que permita reconstruir exatamente o material examinado. Referências a arquivos sem commit/ref, caminho, faixa de linhas, digest e método de aquisição podem apontar para conteúdo mutável. SHA de commit, SHA de blob e digest calculado independentemente são identificadores de objetos distintos e não devem ser apresentados como intercambiáveis. A cobertura de T106/T108 não pode ser presumida sem recuperar e comparar os cenários originais.

**Risco:** cobertura alegada pode não ser auditável; revisões futuras podem usar conteúdo diferente sob o mesmo nome; relações um-para-muitos podem ser perdidas.

**Correção requerida:** criar manifesto por revisão contendo repositório, commit/ref, caminho, blob SHA, digest independente quando calculado, algoritmo, data/método de aquisição, faixa de linhas e versão do esquema; definir relações e cardinalidades entre requisitos, achados, cenários, fixtures, execuções e resultados; preservar referências antigas e registrar substituições; recuperar os textos originais antes de declarar cobertura histórica.

**Critério de saída:** manifesto reproduzível e matriz com relações tipadas, referências imutáveis no escopo declarado e distinção explícita entre material recuperado, não recuperado e não comparado.  
**Estado:** ABERTO.

## 13. Cenários T111 — propostas documentais, não executadas

| ID | Cenário | Oráculo documental esperado |
|---|---|---|
| T111-01 | Resultado TRUE combinado com estado epistêmico contraditório no mesmo escopo | Rejeitar combinação ou exigir regra explícita de escopo/agregação; não normalizar silenciosamente |
| T111-02 | Dois eventos distintos recebem o mesmo event_id; mesmo ID reaparece com payload diferente | Distinguir colisão, duplicata idêntica e conflito de identidade |
| T111-03 | Perfil declara cenário INVÁLIDO, mas execução observada aceita a entrada | Preservar separadamente regra normativa, oráculo e observação; registrar divergência |
| T111-04 | Duas fontes discordam, mas cobrem períodos/universos parcialmente diferentes | Não declarar contradição no mesmo escopo sem teste de comparabilidade |
| T111-05 | Duas execuções diferem apenas em timestamps ou ordem de eventos concorrentes | Aplicar relação de comparação declarada; não presumir equivalência |
| T111-06 | Requisito é dividido após baseline e denominador de cobertura muda | Preservar baseline anterior e calcular nova cobertura em versão separada |
| T111-07 | Intervalos de tempo de duas fontes se sobrepõem e não permitem ordem total | Registrar não ordenabilidade/uncertainty, sem inventar sequência |
| T111-08 | Caminho no grafo combina arestas de tipos diferentes | Aplicar apenas regras de composição formalmente autorizadas |
| T111-09 | Estado de validação é reaberto após nova evidência | Preservar estado anterior, evento causador e transição autorizada |
| T111-10 | Cenário histórico é citado sem commit, conteúdo recuperado ou faixa de linhas | Marcar proveniência incompleta; não declarar cobertura confirmada |

**Estado:** dez cenários propostos; nenhum fixture executável foi criado e nenhum teste foi executado.

## 14. Matriz de achados e dependências

| Achado | Seção do Caderno 110 | Dependência principal |
|---|---|---|
| A111-01 | E110-01 | Esquema tipado, nulabilidade e invariantes entre domínios |
| A111-02 | E110-02 | Identidade, idempotência e integridade referencial |
| A111-03 | E110-03 | Separação perfil/oráculo/observação e cardinalidade |
| A111-04 | E110-04 | Comparabilidade de alegações e independência de fontes |
| A111-05 | E110-05 | Domínio e propriedades das relações de comparação |
| A111-06 | E110-06 | Baseline, atomicidade e autoridade do catálogo |
| A111-07 | E110-07 | Intervalos temporais e semântica de correções |
| A111-08 | E110-08 | Semântica de arestas e snapshots de grafo |
| A111-09 | E110-09 | Máquinas de estado por dimensão e política temporal |
| A111-10 | E110-10 | Manifesto de proveniência e rastreabilidade relacional |

Os achados A111 são novos achados desta revisão documental. Eles não encerram nem substituem A103, A105, A107 ou A109. A resposta futura deverá manter a rastreabilidade de cada achado anterior e não declarar cobertura retroativa sem comparação dos conteúdos originais.

## 15. Decisões reservadas ao autor

Continuam reservadas ao autor, entre outras, as decisões sobre: valores finais e álgebra dos domínios; formato e geração de identificadores; framing e protocolo; política de evidência e suficiência; relações de comparação; autoridade e baseline de requisitos; escalas temporais; semântica do grafo; máquinas de estado; tecnologias, mecanismos criptográficos e modelo de ameaças. Esta revisão não converte sugestões em decisões aprovadas.

## 16. Estado real e conclusão

**Realizado:** leitura e revisão documental do Caderno 110; identificação de dez lacunas específicas; definição de correções requeridas e critérios de saída; elaboração de dez cenários de verificação futura.

**Não realizado:** aprovação do autor; congelamento normativo; implementação; criação de fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança.

**Conclusão:** o Caderno 110 organiza respostas importantes aos achados A109, mas suas estruturas ainda não constituem contratos formais suficientes para implementação ou alegação de validação. Os dez achados A111 permanecem ABERTOS. Os achados anteriores permanecem preservados em seus próprios registros e estados.

**Próxima etapa recomendada:** Caderno Técnico Experimental 112 — errata controlada dos achados A111-01 a A111-10, mantendo explícitas as decisões reservadas ao autor e sem converter cenários documentais em testes executados.
