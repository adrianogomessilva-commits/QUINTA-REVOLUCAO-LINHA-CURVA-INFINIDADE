# Caderno Técnico Experimental 113 — Revisão adversarial do Caderno 112

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 112 — Errata controlada dos achados A111-01 a A111-10

## 1. Objetivo, escopo e limites

Esta revisão examina se as dez respostas E112-01 a E112-10 são coerentes entre si, se os termos e identificadores podem ser serializados sem perda semântica e se existem dependências cruzadas ainda não explicitadas. A revisão procura conflitos, pressupostos ocultos, ambiguidades e critérios de saída que ainda não são verificáveis.

O exame é documental e baseado no conteúdo recuperado do Caderno 112. Não equivale a execução de parser, implementação, teste, prova formal, auditoria independente ou validação de segurança. Os achados abaixo são riscos e lacunas identificados na especificação textual; não são falhas observadas em software.

Preservam-se as Fórmulas 001–122, os Cadernos 001–112 e o contrato matemático LP/Farkas. Nenhum conteúdo anterior é apagado, substituído ou renumerado. A autoria permanece atribuída a Adriano Gomes da Silva; GPT-6 atua como apoio à pesquisa, organização e formalização.

## 2. Método de revisão

Foram examinados: (i) consistência interna de cada E112; (ii) compatibilidade entre domínios, eventos, perfis, evidências, comparações, requisitos, tempo, grafo, estados e manifesto; (iii) determinismo e perda de informação na serialização; (iv) identidade e versionamento de objetos; (v) dependências entre critérios de saída; e (vi) possibilidade de reprodução histórica.

Classificação de prioridade: **P0** indica bloqueio estrutural potencial para qualquer especificação interoperável; **P1** indica lacuna relevante que deve ser resolvida antes de implementação confiável; **P2** indica melhoria importante cuja urgência depende do escopo. A prioridade é avaliação documental preliminar, não medição de impacto em sistema executado.

## 3. Achados adversariais A113

### A113-01 — Ausência de uma álgebra transversal para estados e valores ausentes

**Prioridade:** P0  
**Referências:** E112-01 §§2.2–2.3; E112-03 §§4 e 4.1; E112-06 §7.3; E112-09 §10.

**Constatação documental:** E112 distingue ausência de campo, não aplicabilidade, não avaliação, ausência de conclusão, desconhecimento e indeterminação. Porém, E112-03 introduz VÁLIDO, INVÁLIDO, CONDICIONAL e NÃO_APLICÁVEL em domínios distintos; E112-06 acrescenta estados de ciclo de vida; E112-09 prevê máquinas independentes. Não há um contrato transversal que determine quais dimensões são ortogonais, quais combinações são proibidas e como os estados são serializados em conjunto.

**Risco:** dois registros semanticamente incompatíveis podem parecer equivalentes; leitores podem converter ausência em falso, ou tratar NÃO_APLICÁVEL como estado operacional. Também permanece ambíguo se UNKNOWN, INDETERMINADO e NÃO_ESTABELECIDO são valores, estados epistêmicos ou resultados.

**Correção proposta:** definir um modelo de produto tipado, com namespaces de estado por dimensão, regras de compatibilidade e representação explícita de ausência. Especificar tabelas de combinações válidas, inválidas e ainda não decididas; proibir coerção implícita entre dimensões.

**Critério de saída:** esquema versionado e exemplos canônicos que demonstrem a preservação sem perda das distinções em ida e volta de serialização; matriz de combinações aprovada pelo autor.

### A113-02 — Identidade canônica e versionamento insuficientes para objetos relacionados

**Prioridade:** P0  
**Referências:** E112-01 §2.1; E112-02 §§3.1–3.3; E112-03 §4.2; E112-08 §9; E112-10 §11.1.

**Constatação documental:** o Caderno 112 propõe IDs para proposições, eventos, produtores, sujeitos, arestas e relações de rastreabilidade, mas não define um regime comum de namespace, escopo de unicidade, imutabilidade, reutilização, identidade lógica versus versão concreta ou canonicalização. O requisito de apontar para versões de nós não é conectado a uma política geral de identidade.

**Risco:** colisões entre namespaces, referências ambíguas e ligações que mudam de significado quando um objeto é revisado. Um ID estável pode ser confundido com conteúdo imutável; uma nova versão pode ser confundida com novo objeto sem relação histórica.

**Correção proposta:** criar um contrato de identidade que separe identidade lógica, identificador de versão, digest de conteúdo e identificador local de ocorrência. Definir namespace, escopo, autoridade de emissão, regra de não reutilização, referências entre versões e canonicalização.

**Critério de saída:** catálogo único de tipos de identidade e regras de referência; exemplos para revisão, fork, merge, cópia, migração e colisão; compatibilidade explícita com os IDs já propostos.

### A113-03 — Fronteiras de serialização, canonicalização e round-trip não especificadas

**Prioridade:** P0  
**Referências:** E112-01 §2.2; E112-02 §3.2–3.3; E112-03 §§4.1–4.2; E112-04 §5.1; E112-07 §8.1; E112-10 §11.2.

**Constatação documental:** o Caderno 112 alerta que null, omissão, string vazia, zero e FALSE não são intercambiáveis e distingue byte_range de logical_position. Contudo, não define codificação, normalização Unicode, representação de números, ordem de campos, duplicidade de chaves, escapes, precisão decimal, limites de inteiros, valores não finitos, normalização de datas ou comportamento de parsers diante de campos desconhecidos e duplicados.

**Risco:** documentos semanticamente iguais podem produzir hashes diferentes; documentos distintos podem ser interpretados como iguais; offsets podem divergir entre implementações; uma transformação de ida e volta pode apagar distinções necessárias à auditoria.

**Correção proposta:** especificar formato e versão de serialização, codificação de caracteres, canonicalização byte a byte, gramática numérica, tratamento de duplicatas, política de campos desconhecidos, limites e round-trip. Definir separadamente equivalência semântica e identidade de bytes.

**Critério de saída:** exemplos canônicos e não canônicos, vetores de serialização, regras de rejeição e testes de round-trip especificados para todos os tipos centrais; nenhum resultado de teste deve ser alegado antes da execução.

### A113-04 — Proveniência e evidência não possuem um modelo comum de linhagem e confiança

**Prioridade:** P1  
**Referências:** E112-04 §§5.2–5.4; E112-06 §7.3; E112-07 §8.2; E112-08 §9; E112-10 §§11.1–11.3.

**Constatação documental:** E112 identifica dependência entre fontes, evidência, autoridade, validade, retratação e rastreabilidade, mas não define como essas relações compõem uma linhagem única. Não há regra para propagar uma correção ou retratação a conclusões, requisitos, arestas, snapshots e relatórios derivados; tampouco há modelo para confiança, competência, conflito de interesse ou limites de autoridade da fonte.

**Risco:** evidência retirada pode continuar sustentando conclusões derivadas; a mesma fonte pode reaparecer sob cópias distintas e inflar independência; uma assinatura ou autoridade pode ser interpretada como garantia da verdade do conteúdo.

**Correção proposta:** estabelecer grafo de proveniência tipado, com derivação, citação, cópia, revisão, contestação, retratação e dependência metodológica; definir propagação de invalidação e reavaliação sem apagar o histórico. Separar autenticidade, autoridade, independência, qualidade e força probatória.

**Critério de saída:** regras de linhagem e propagação para cada tipo de relação; exemplos de evidência corrigida, retratada, duplicada e parcialmente dependente; distinção explícita entre integridade do registro e verdade da alegação.

### A113-05 — Temporalidade, causalidade e validade não se reconciliam em uma semântica única

**Prioridade:** P1  
**Referências:** E112-02 §3.3; E112-07 §§8.1–8.3; E112-08 §9; E112-09 §10.

**Constatação documental:** E112 separa timestamp, intervalo, causalidade e validade, mas não define como resolver eventos recebidos fora de ordem, relógios divergentes, correções retroativas, validade sobreposta e transições concorrentes. Também não fixa escala temporal, precisão, codificação, fuso, leap seconds ou convenção de limites.

**Risco:** uma conclusão pode ser considerada vigente em um snapshot e inválida em outro sem explicação reproduzível; a ordem de chegada pode ser confundida com ordem causal; correções retroativas podem alterar silenciosamente resultados históricos.

**Correção proposta:** distinguir tempo de ocorrência, tempo de observação, tempo de registro e tempo de validade; declarar escala e precisão; definir intervalos semiabertos ou outra convenção aprovada; especificar causalidade parcial, eventos tardios e política de reprocessamento histórico.

**Critério de saída:** modelo temporal versionado, regras de precedência e não ordenabilidade, exemplos de concorrência e atraso, e política explícita de reavaliação de snapshots históricos.

### A113-06 — O catálogo de relações do grafo não tem contrato executável de composição e ciclo

**Prioridade:** P1  
**Referências:** E112-02 §3.3; E112-08 §§9.1–9.2; E112-10 §11.1.

**Constatação documental:** E112 exige matriz de composição de arestas e política de ciclos, mas não estabelece a semântica formal de cada relação, a diferença entre aresta direta e inferida, o tratamento de arestas paralelas, pesos, evidência conflitante, validade temporal e limites de recursos. A proposta também não define como incerteza de uma aresta afeta caminhos compostos.

**Risco:** inferências transitivas inconsistentes, caminhos com significado inválido e resultados diferentes entre implementações. Um snapshot pode ocultar arestas revogadas ou incluir ligações que não eram válidas no tempo consultado.

**Correção proposta:** especificar álgebra de composição por tipo, política de multiarestas e ciclos, propagação de incerteza, validade temporal, limites de profundidade/tamanho e explicação determinística de caminhos. Diferenciar inferência permitida, proibida e indeterminada.

**Critério de saída:** catálogo formal de arestas, matriz completa de composição, casos de ciclo e multiaresta, algoritmo de consulta e regras de limite de recursos aprovados.

### A113-07 — Máquinas de estado independentes podem produzir transições globalmente impossíveis

**Prioridade:** P0  
**Referências:** E112-01 §2.3; E112-06 §7.3; E112-09 §10.

**Constatação documental:** a separação de máquinas por dimensão evita um estado global sobrecarregado, mas E112 não define invariantes globais entre elas. Por exemplo, não especifica se uma conclusão pode permanecer aprovada quando sua evidência foi retratada, se um requisito pode ser verificado com baseline substituída ou se uma transição pode ocorrer enquanto a aplicabilidade está indeterminada.

**Risco:** cada máquina local pode aceitar uma transição válida isoladamente, enquanto o conjunto resultante viola o contrato do sistema. A concorrência e a atomicidade entre dimensões permanecem sem resolução.

**Correção proposta:** manter máquinas locais e acrescentar invariantes transversais, pré-condições interdimensões e transações compostas. Definir eventos de compensação, reabertura e suspensão, sem apagar estados anteriores.

**Critério de saída:** matriz de invariantes globais; catálogo de transições simples e compostas; cenários de concorrência, retratação e mudança de baseline; autoridade para resolver conflitos.

### A113-08 — Comparabilidade e suficiência de evidência não se conectam aos oráculos e à cobertura

**Prioridade:** P1  
**Referências:** E112-03 §4; E112-04 §§5.1–5.4; E112-05 §6; E112-06 §7.3.

**Constatação documental:** E112 trata comparabilidade de alegações, oráculos de comparação e cobertura de requisitos em seções separadas. Não define como uma alegação suficientemente sustentada alimenta um oráculo, como a incerteza é propagada para a avaliação ou como evidência parcialmente aplicável afeta cobertura. A suficiência pode variar por classe, mas faltam critérios de calibração e controle de circularidade.

**Risco:** um requisito pode ser contado como coberto por evidência que não sustenta o atributo específico; um oráculo pode cristalizar uma alegação ainda incerta; critérios diferentes podem produzir percentuais incomparáveis.

**Correção proposta:** estabelecer uma cadeia explícita requisito → alegação → evidência → oráculo → observação → avaliação, com escopo, força, incerteza, dependências e regra de suficiência em cada elo. Separar cobertura binária, parcial e bloqueada, sem agregá-las silenciosamente.

**Critério de saída:** modelo de ligação e propagação de incerteza; critérios por classe de requisito; exemplos de cobertura parcial, evidência insuficiente e alegação contestada; relatório reproduzível.

### A113-09 — Manifesto de reprodução não fixa o ambiente nem o objeto efetivamente avaliado

**Prioridade:** P1  
**Referências:** E112-03 §§4.1–4.2; E112-05 §6; E112-10 §§11.1–11.3.

**Constatação documental:** o manifesto proposto registra repositório, ref, commit, blob SHA, digest se calculado, faixas e limitações. Não exige de forma estruturada o conjunto exato de bytes de entrada, dependências, configuração, versão do interpretador, locale, sistema operacional, parâmetros, sementes aleatórias, relógio, recursos ou artefatos auxiliares que influenciam uma avaliação.

**Risco:** recuperar o mesmo arquivo não garante reproduzir a mesma avaliação. A comparação pode ser atribuída ao artefato errado, ou depender de ambiente não registrado.

**Correção proposta:** separar manifesto de conteúdo, manifesto de execução e manifesto de avaliação. Registrar ambiente e parâmetros relevantes, entradas efetivas e saídas brutas; distinguir reprodução bit a bit, reprodução semântica e repetição aproximada.

**Critério de saída:** esquema de manifesto por camada, classificação do nível de reprodução alegado e exemplo completo de cadeia de aquisição até conclusão, com lacunas explicitamente identificadas.

### A113-10 — Critérios de saída e governança não possuem dependências e bloqueios formalizados

**Prioridade:** P1  
**Referências:** critérios de saída das seções 2–11; E112-14; E112-15.

**Constatação documental:** cada E112 apresenta critério de saída, mas não existe matriz que determine quais critérios dependem de outros, quais podem ser aprovados independentemente e quais decisões do autor bloqueiam a sequência. A expressão “critério de saída” pode ser confundida com encerramento de achado, embora o próprio Caderno 112 declare que nenhum A111 é encerrado.

**Risco:** progresso documental pode ser reportado como conclusão técnica; uma seção pode ser considerada pronta enquanto suas dependências continuam indefinidas; mudanças tardias podem invalidar decisões downstream sem reabertura formal.

**Correção proposta:** criar grafo de dependências entre critérios, decisões, versões e achados; definir estados separados para proposto, analisado, decidido pelo autor, especificado, implementado, testado e validado. Exigir reabertura dos itens dependentes quando uma premissa for alterada.

**Critério de saída:** matriz de dependências e bloqueios; regra de promoção de estado com evidência exigida; política de reabertura e histórico de decisão; nenhuma promoção automática por mera publicação.

## 4. Matriz de conflitos e dependências cruzadas

| E112 | Dependências críticas identificadas nesta revisão | Risco transversal |
|---|---|---|
| E112-01 | E112-03, E112-06, E112-09, E112-10 | Estados e nulabilidade inconsistentes entre objetos |
| E112-02 | E112-07, E112-08, E112-10 | Identidade, causalidade e referências sem contrato comum |
| E112-03 | E112-01, E112-05, E112-09, E112-10 | Perfil, oráculo, observação e avaliação sem fixação integral |
| E112-04 | E112-05, E112-06, E112-07, E112-08 | Evidência sem propagação consistente de incerteza e revisão |
| E112-05 | E112-03, E112-04, E112-10 | Relações de comparação sem dados canônicos reproduzíveis |
| E112-06 | E112-01, E112-04, E112-09 | Cobertura e aprovação podem divergir da evidência vigente |
| E112-07 | E112-02, E112-08, E112-09, E112-10 | Tempo de evento, validade e snapshot podem divergir |
| E112-08 | E112-02, E112-04, E112-07, E112-10 | Grafo pode propagar relações inválidas ou obsoletas |
| E112-09 | E112-01, E112-06, E112-07 | Máquinas locais podem gerar estado global incoerente |
| E112-10 | Todos os blocos | Proveniência insuficiente para reproduzir a cadeia completa |

## 5. Cenários T113 — propostas documentais, não executadas

| ID | Cenário adversarial | Resultado esperado a especificar |
|---|---|---|
| T113-01 | Combinação de NÃO_APLICÁVEL, NÃO_AVALIADO, UNKNOWN e estado operacional em um único registro | Preservar dimensões sem coerção ou combinação inválida |
| T113-02 | Mesmo objeto lógico com versões, IDs locais e digests diferentes | Resolver identidade lógica, versão e conteúdo sem ambiguidade |
| T113-03 | Serialização com chaves duplicadas, Unicode equivalente, número extremo e timestamp de precisão distinta | Aplicar regra canônica ou rejeitar entrada ambígua |
| T113-04 | Evidência retratada que sustenta uma conclusão e várias arestas derivadas | Propagar necessidade de reavaliação sem apagar histórico |
| T113-05 | Eventos concorrentes com relógios incompatíveis e validade sobreposta | Preservar ordem parcial e declarar não ordenabilidade quando cabível |
| T113-06 | Caminho com multiarestas, ciclo e relação não composável | Não inferir conclusão transitiva sem regra explícita |
| T113-07 | Máquinas locais aceitam transições incompatíveis em conjunto | Aplicar invariantes globais e registrar conflito |
| T113-08 | Evidência parcialmente suficiente usada para marcar requisito integralmente coberto | Aplicar cobertura tipada e impedir promoção indevida |
| T113-09 | Mesmo conteúdo avaliado em ambientes e parâmetros distintos | Diferenciar identidade do artefato e reprodução da avaliação |
| T113-10 | Critério de saída de uma seção satisfeito enquanto dependência normativa está pendente | Manter bloqueio e impedir encerramento automático |

**Estado dos T113:** dez cenários propostos para futura especificação e eventual execução. Nenhum fixture foi criado; nenhum cenário foi executado; não há resultados experimentais.

## 6. Relação com os achados anteriores

Esta revisão não encerra, reclassifica como resolvido nem substitui qualquer achado anterior. Os A111-01 a A111-10 permanecem ABERTOS, pois o Caderno 112 é uma proposta documental e não satisfaz, por si só, os critérios de saída. Os achados A103, A105, A107 e A109 permanecem nos estados anteriormente registrados.

Os A113-01 a A113-10 são novos achados documentais sobre lacunas transversais observadas no Caderno 112. Eles não afirmam que a implementação contém defeitos, pois não há implementação examinada.

## 7. Decisões reservadas ao autor

Continuam reservadas ao autor todas as decisões normativas, matemáticas, arquiteturais e tecnológicas: modelo de estados e nulabilidade; identidade e namespaces; formato e canonicalização; proveniência e suficiência; semântica temporal; álgebra do grafo; invariantes entre máquinas; relações de comparação; cobertura; manifesto; governança, prioridades finais e critérios de aprovação. Esta revisão não escolhe unilateralmente nenhuma alternativa.

## 8. Estado real e conclusão

**Realizado documentalmente:** recuperação e leitura do Caderno 112; revisão adversarial de coerência entre os dez blocos; identificação de dez lacunas transversais; matriz de dependências; dez cenários T113 propostos.

**Não realizado:** implementação; parser; fixtures executáveis; testes automatizados; fuzzing; benchmark; comparação diferencial; prova formal; auditoria independente; validação computacional ou de segurança; aprovação do autor; encerramento de A111 ou A113.

**Conclusão:** o Caderno 112 oferece respostas documentais estruturadas aos A111, mas ainda não constitui uma especificação integrada. A revisão identifica dependências transversais importantes, sobretudo entre estados, identidade, serialização, proveniência, temporalidade, grafo, cobertura e reprodução. Os dez achados A113 permanecem ABERTOS.

**Preservação:** Fórmulas 001–122, Cadernos 001–112 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por este caderno.

**Próxima etapa recomendada:** Caderno Técnico Experimental 114 — errata controlada dos achados A113, com matriz de dependências, contratos transversais e decisões explicitamente reservadas ao autor.
