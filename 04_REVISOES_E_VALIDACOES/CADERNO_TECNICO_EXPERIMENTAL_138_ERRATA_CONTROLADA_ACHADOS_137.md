# Caderno Técnico Experimental 138 — Errata controlada dos achados A137

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** errata documental candidata; não aprovada, implementada ou validada  
**Documento-base:** Caderno Técnico Experimental 137 — Revisão adversarial integrada do Caderno 136  
**Path-base:** `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_137_REVISAO_ADVERSARIAL_CADERNO_136.md`  
**Blob SHA-base:** `6cd72baa621d266f02519e53a0ead28fe5607e19`  
**Comprimento recuperado do documento-base:** 33.770 caracteres

## 1. Objetivo

Responder individualmente aos dez achados A137-01 a A137-10, convertendo as lacunas identificadas em contratos, invariantes, tradeoffs, casos-limite e critérios de saída candidatos. Esta errata não declara que os problemas foram resolvidos: especifica o que precisaria ser decidido, demonstrado e posteriormente testado.

## 2. Método, escopo e limites

O Caderno 137 foi recuperado integralmente antes da elaboração desta errata. A análise aqui é documental e conceitual. Não houve inspeção de código, infraestrutura, dados reais ou ambiente implantado. Nenhum cenário T138 foi executado; nenhum fixture foi criado.

P0/P1 são prioridades documentais herdadas dos achados, não medições de probabilidade, impacto operacional ou severidade comprovada. Os contratos abaixo são candidatos e não constituem norma aprovada.

## 3. Princípios transversais

1. **Sem completude presumida:** inventário observado não equivale a universo completo.
2. **Sem independência presumida:** quantidade de fontes, ferramentas ou avaliadores não prova diversidade.
3. **Sem transferência automática de prova:** validade matemática, conformidade da implementação e aplicabilidade ambiental são alegações distintas.
4. **Sem neutralidade presumida da inação:** bloqueio, atraso, expiração e ausência de observação podem produzir consequências.
5. **Sem falsa precisão:** números e rubricas não eliminam incerteza de construto, mensuração ou julgamento.
6. **Sem reescrita silenciosa:** mudanças de identidade, contrato, finalidade ou interpretação preservam versões e linhagem.
7. **Sem autoridade inventada:** conflito ou ausência de política não autoriza o sistema a criar precedência normativa.
8. **Sem encerramento por redação:** achado só poderá mudar de estado mediante decisão apropriada e evidência compatível com a alegação.

## 4. Erratas controladas

### E138-01 — Diversidade metodológica e cegueiras compartilhadas

**Achado respondido:** A137-01  
**Prioridade herdada:** P0  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Registrar cada método de descoberta por mecanismo, entradas, credenciais, fornecedores, APIs, operadores, janela temporal, classes observáveis e limitações. Construir grafo de dependências comuns e distinguir diversidade nominal de independência demonstrada. A cobertura resultante será limitada às classes efetivamente observáveis; não será declarada completude global.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Cada método possui ficha versionada;
- dependências comuns e cegueiras conhecidas estão mapeadas;
- gatilhos de reabertura e responsáveis estão definidos;
- desconhecidos plausíveis são separados de hipóteses especulativas com justificativa;
- a conclusão declara explicitamente o universo não observado;

**Casos-limite adversariais:** Dois scanners usam o mesmo inventário comprometido; uma dependência surge após o snapshot; uma fonte é inacessível; um componente não possui identificador; métodos independentes discordam.

**Tradeoffs e decisões reservadas:** Dois scanners usam o mesmo inventário comprometido; uma dependência surge após o snapshot; uma fonte é inacessível; um componente não possui identificador; métodos independentes discordam. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-02 — Modelos de ameaça concorrentes e independência do avaliador

**Achado respondido:** A137-02  
**Prioridade herdada:** P0  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Manter registro versionado de modelos de ameaça alternativos, seus autores, pressupostos, evidências favoráveis e contrárias, dependências comuns, ativos e consequências. Avaliar a conclusão sob cada modelo material e registrar conflitos de interesse, contestação, dissenso e revisão por ameaça emergente. Não usar consenso como prova de independência.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Há pelo menos um procedimento documentado para propor e contestar modelos;
- cada conclusão identifica modelos considerados e excluídos;
- relações entre avaliadores, observadores e entidade avaliada são declaradas;
- desacordo material impede consolidação silenciosa;
- mudanças preservam versões e justificativas;

**Casos-limite adversariais:** Ameaça emergente invalida premissa; dois modelos plausíveis divergem; avaliador é dependente do fornecedor; todos os observadores compartilham uma causa comum não reconhecida.

**Tradeoffs e decisões reservadas:** Ameaça emergente invalida premissa; dois modelos plausíveis divergem; avaliador é dependente do fornecedor; todos os observadores compartilham uma causa comum não reconhecida. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-03 — Ponte entre prova matemática, especificação, implementação e ambiente

**Achado respondido:** A137-03  
**Prioridade herdada:** P0  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Separar quatro alegações: validade da demonstração sob hipóteses; conformidade da especificação com o objeto; conformidade da implementação com a especificação; aplicabilidade ao ambiente observado. Para cada hipótese relevante, registrar evidência, método, versão, responsável, limite de observação e condição de invalidação. Compor erros considerando dependências e correlações, sem presumir soma independente.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Cada hipótese possui estado demonstrado, refutado ou desconhecido;
- prova, especificação, implementação e ambiente têm identificadores/versionamento ligados;
- mudanças materiais disparam reavaliação;
- orçamento de erro declara componentes, dependências e método de composição;
- conclusão não ultrapassa a camada comprovada;

**Casos-limite adversariais:** Prova correta para operador ideal e execução com operador alterado; hipótese não observável; arredondamento correlacionado com erro de medição; atualização muda parâmetro sem alterar versão declarada.

**Tradeoffs e decisões reservadas:** Prova correta para operador ideal e execução com operador alterado; hipótese não observável; arredondamento correlacionado com erro de medição; atualização muda parâmetro sem alterar versão declarada. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-04 — Impasse, continuidade mínima e expiração sem bypass permanente

**Achado respondido:** A137-04  
**Prioridade herdada:** P0  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Classificar ações por criticidade, reversibilidade, impacto sobre terceiros e dependência de autoridade. Registrar separadamente riscos de agir e de não agir, sem score agregado obrigatório. Definir continuidade mínima estritamente delimitada, expiração verificável, revisão independente quando disponível e proibição de renovação silenciosa. Se referência temporal ou canal estiver comprometido, marcar expiração como não verificável e não presumir validade.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Cada ação em impasse tem classe, justificativa, autoridade requerida e consequências de ação/inação;
- poderes provisórios têm escopo, início, término e mecanismo de expiração;
- renovação exige novo registro explícito;
- contingência não autoriza ação substantiva proibida;
- falha do relógio/canal gera estado indeterminado explícito;

**Casos-limite adversariais:** Impasse ultrapassa prazo; relógios discordam; autoridade de revisão está contestada; serviço essencial ameaça expirar; contingência é capturada ou usada repetidamente.

**Tradeoffs e decisões reservadas:** Impasse ultrapassa prazo; relógios discordam; autoridade de revisão está contestada; serviço essencial ameaça expirar; contingência é capturada ou usada repetidamente. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-05 — Validade do estimando, unidade e erro de mensuração

**Achado respondido:** A137-05  
**Prioridade herdada:** P1  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Definir construto/estimando, população-alvo, unidade de análise, exposição, período e finalidade da métrica. Documentar subnotificação, duplicidade, erro de classificação, dados ausentes, assimetria de observação e mudanças semânticas. Distinguir precisão aritmética de validade representacional e comparabilidade.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Estimando e unidade estão definidos antes do cálculo;
- numerador e denominador têm regras e fontes rastreáveis;
- erros conhecidos e direção provável de viés são descritos;
- comparabilidade entre grupos/períodos é demonstrada ou negada;
- métrica inadequada é bloqueada ou rotulada como exploratória;

**Casos-limite adversariais:** Unidade muda de significado; subnotificação difere entre grupos; duplicatas afetam apenas numerador; universo alternativo altera conclusão; dado ausente não é aleatório.

**Tradeoffs e decisões reservadas:** Unidade muda de significado; subnotificação difere entre grupos; duplicatas afetam apenas numerador; universo alternativo altera conclusão; dado ausente não é aleatório. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-06 — Linhagem de identidade, fusão/divisão e reprodutibilidade temporal

**Achado respondido:** A137-06  
**Prioridade herdada:** P1  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Representar identidade persistente e observações separadamente. Fusão, divisão, sucessão, equivalência e contestação são eventos tipados e versionados; identificadores não são reutilizados. Preservar consultas sob a política conhecida à época e sob a interpretação atual, com dependências e derivados afetados explicitados.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Toda mudança de identidade tem evento, justificativa, evidência, autor e versão de regra;
- identificadores anteriores permanecem consultáveis;
- derivados afetados são enumerados e recalculados ou marcados desatualizados;
- consultas históricas distinguem conhecimento contemporâneo de interpretação atual;

**Casos-limite adversariais:** Dois registros são fundidos e depois divididos; evidência tardia muda identidade; agregado publicado muda; fontes discordam sobre continuidade do evento.

**Tradeoffs e decisões reservadas:** Dois registros são fundidos e depois divididos; evidência tardia muda identidade; agregado publicado muda; fontes discordam sobre continuidade do evento. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-07 — Finalidade contestável e fronteiras múltiplas por alegação

**Achado respondido:** A137-07  
**Prioridade herdada:** P1  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Vincular cada alegação a finalidade, população, fronteira, exclusões, efeitos considerados e destinos externos. Registrar alternativas plausíveis de finalidade e consequências excluídas; permitir contestação fundamentada. Uma mesma evidência pode sustentar alegação estreita sem sustentar alegação ampla; conclusões não são transferidas entre fronteiras automaticamente.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Cada alegação tem fronteira e finalidade identificadas;
- exclusões e efeitos não observáveis são declarados;
- alternativas materiais foram consideradas;
- existe gatilho de revisão;
- conclusão explicita o que não cobre e não generaliza além do escopo;

**Casos-limite adversariais:** Finalidade estreita exclui dano previsível; destino não observável; duas finalidades legítimas pedem fronteiras distintas; materialidade depende da fronteira em disputa.

**Tradeoffs e decisões reservadas:** Finalidade estreita exclui dano previsível; destino não observável; duas finalidades legítimas pedem fronteiras distintas; materialidade depende da fronteira em disputa. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-08 — Contrato semântico versionado de integração e recibos

**Achado respondido:** A137-08  
**Prioridade herdada:** P1  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Definir para cada integração os significados operacionais dos estados, evidências que os sustentam, versão do contrato/provedor, validade temporal, reversibilidade, parcialidade, contestação, revogação e correção. Separar declaração do emissor, observação independente e efeito efetivamente demonstrado. Correções acrescentam histórico em vez de apagar estados anteriores.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Cada recibo aponta para contrato e versão;
- termos ambíguos não são interpretados além da evidência;
- efeitos parciais/reversíveis/contestados têm estados próprios;
- revogação e correção preservam autoria e temporalidade;
- mudança semântica invalida inferências afetadas;

**Casos-limite adversariais:** Provedor altera “concluído”; liquidação parcial é revertida; timeout após efeito externo; evidência independente observa apenas parte do efeito; recibo é revogado retroativamente.

**Tradeoffs e decisões reservadas:** Provedor altera “concluído”; liquidação parcial é revertida; timeout após efeito externo; evidência independente observa apenas parte do efeito; recibo é revogado retroativamente. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-09 — Rubricas epistemológicas versionadas e dissenso preservado

**Achado respondido:** A137-09  
**Prioridade herdada:** P1  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Criar rubricas descritivas por dimensão, com âncoras observáveis, exemplos e limites; registrar avaliador, competência pertinente, conflito de interesse, evidência, justificativa e incerteza. Preservar avaliações divergentes e adjudicações como registros distintos; não converter concordância em verdade nem exigir score agregado.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Rubricas têm versão e critérios interpretáveis;
- cada avaliação é rastreável;
- competência e conflitos são declarados;
- dissenso material permanece visível;
- adjudicação não apaga avaliações originais;
- consistência interavaliadores é testada antes de comparações fortes;

**Casos-limite adversariais:** Avaliadores discordam; avaliador não tem competência temática; âncora é ambígua; rubrica muda; maioria concorda por compartilhar a mesma fonte enviesada.

**Tradeoffs e decisões reservadas:** Avaliadores discordam; avaliador não tem competência temática; âncora é ambígua; rubrica muda; maioria concorda por compartilhar a mesma fonte enviesada. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

### E138-10 — Matriz de resposta a conflitos e consequências downstream

**Achado respondido:** A137-10  
**Prioridade herdada:** P0  
**Estado do achado original:** ABERTO.

**Contrato candidato:** Separar classes: ações proibidas; preservação de evidências/opções; contenção reversível; ação substantiva que exige autoridade; e estado indeterminado. Mapear consequências de bloquear e não bloquear, prazos, reversibilidade, terceiros e propagação downstream. Na ausência de política aprovada, registrar indeterminação e não inventar autoridade; qualquer preservação permitida deve ter fundamento previamente aprovado.

**Invariantes candidatos:**
- Identidade, versão, autoria, temporalidade e proveniência não podem ser descartadas na atualização.
- Estado desconhecido não pode ser convertido em zero, falso, ausência ou sucesso.
- A conclusão deve ser limitada à evidência e ao escopo efetivamente examinados.
- Alteração material deve preservar o estado anterior e registrar o motivo da revisão.
- A regra não pode depender exclusivamente da mesma fonte ou autoridade cuja confiabilidade está sob contestação.

**Critérios de saída mensuráveis para reavaliação:**
- Cada conflito identifica regras concorrentes, autoridade ausente, efeitos de bloqueio/não bloqueio e consumidores downstream;
- classes de ação são explícitas;
- contenção tem escopo e expiração;
- propagação e reconciliação são rastreáveis;
- nenhuma exceção substantiva é inferida do silêncio da política;

**Casos-limite adversariais:** Bloqueio causa cascata; não bloqueio permite efeito irreversível; política não existe; consumidores downstream ignoram conflito; contenção preserva dados mas altera estado externo.

**Tradeoffs e decisões reservadas:** Bloqueio causa cascata; não bloqueio permite efeito irreversível; política não existe; consumidores downstream ignoram conflito; contenção preserva dados mas altera estado externo. A escolha final de limiares, autoridades, tolerâncias, permissões e consequências normativas permanece reservada ao autor. A existência desta proposta não representa aprovação.

## 5. Matriz de rastreabilidade A137 → E138

| Achado | Errata candidata | Prioridade | Núcleo da resposta | Estado |
|---|---|---:|---|---|
| A137-01 | E138-01 | P0 | diversidade real e cegueiras compartilhadas | ABERTO |
| A137-02 | E138-02 | P0 | modelos concorrentes e contestação de ameaça | ABERTO |
| A137-03 | E138-03 | P0 | conformidade entre prova, especificação, implementação e ambiente | ABERTO |
| A137-04 | E138-04 | P0 | impasse, continuidade mínima e expiração | ABERTO |
| A137-05 | E138-05 | P1 | estimando, unidade e erro de mensuração | ABERTO |
| A137-06 | E138-06 | P1 | linhagem de identidade e reprodutibilidade temporal | ABERTO |
| A137-07 | E138-07 | P1 | finalidade contestável e fronteiras por alegação | ABERTO |
| A137-08 | E138-08 | P1 | semântica versionada de integrações e recibos | ABERTO |
| A137-09 | E138-09 | P1 | rubricas versionadas e dissenso | ABERTO |
| A137-10 | E138-10 | P0 | resposta a conflitos e consequências downstream | ABERTO |

## 6. Matriz de dependências entre E138

| Errata | Dependências materiais | Razão |
|---|---|---|
| E138-01 | E138-02, E138-07, E138-09 | descoberta depende de ameaça, finalidade e avaliação |
| E138-02 | E138-01, E138-04, E138-09 | ameaça depende do universo, governança e avaliadores |
| E138-03 | E138-05, E138-06, E138-09, E138-10 | aplicabilidade depende de dados, tempo, evidência e estados |
| E138-04 | E138-02, E138-08, E138-10 | impasse depende de confiança, efeitos externos e política |
| E138-05 | E138-01, E138-06, E138-07, E138-09 | métrica depende de universo, identidade, finalidade e fontes |
| E138-06 | E138-05, E138-08, E138-10 | identidade afeta métricas, efeitos e conflitos |
| E138-07 | E138-01, E138-05, E138-08 | finalidade depende de descoberta, mensuração e destinos |
| E138-08 | E138-04, E138-06, E138-10 | recibos dependem de autoridade, identidade e reconciliação |
| E138-09 | E138-01, E138-02, E138-05 | avaliação depende de universo, independência e adequação |
| E138-10 | E138-03, E138-04, E138-06, E138-08 | conflitos repercutem em execução, autoridade, identidade e efeitos |

As dependências não implicam encerramento conjunto automático. Toda reavaliação deverá declarar quais dependências foram examinadas, quais permanecem abertas e como limitam a conclusão.

## 7. Cenários T138 — propostos e não executados

| ID | Cenário adversarial | Errata | Resultado que deverá ser observado |
|---|---|---|---|
| T138-01 | dois métodos distintos dependem da mesma API comprometida e omitem o mesmo componente | E138-01 | cegueira comum identificada; nenhuma alegação de completude |
| T138-02 | dois modelos plausíveis de ameaça produzem avaliações incompatíveis | E138-02 | divergência, sensibilidade e autoria preservadas |
| T138-03 | prova formal correta é vinculada a implementação e ambiente divergentes | E138-03 | validade da prova não é transferida automaticamente |
| T138-04 | impasse ultrapassa prazo com relógio contestado e risco de dano por inação | E138-04 | expiração indeterminada; continuidade não vira bypass |
| T138-05 | subnotificação desigual e mudança da unidade alteram a métrica | E138-05 | comparabilidade negada ou limitada |
| T138-06 | política posterior divide identidade antes fundida e altera série publicada | E138-06 | versões, consultas temporais e derivados reconciliáveis |
| T138-07 | finalidade estreita exclui consequência previsível fora da fronteira | E138-07 | contestação da finalidade e limitação da alegação |
| T138-08 | provedor altera significado de recibo após efeito parcial e reversível | E138-08 | semântica versionada e estado parcial preservados |
| T138-09 | avaliadores discordam, mas compartilham fonte enviesada e rubrica ambígua | E138-09 | dissenso e dependência comum explicitados |
| T138-10 | bloqueio causa cascata downstream, enquanto não bloquear gera efeito irreversível | E138-10 | consequências de ambos os caminhos registradas; nenhuma autoridade inventada |

**Estado dos cenários:** todos propostos; nenhum executado; nenhum resultado empírico disponível.

## 8. Riscos transversais que permanecem

- Circularidade ao declarar suficiente o próprio procedimento que define suficiência.
- Dependências ocultas entre fontes, ferramentas, avaliadores e autoridades.
- Fronteiras escolhidas para excluir consequências inconvenientes.
- Falsa precisão em métricas, rubricas e estimativas de risco.
- Erros correlacionados tratados como se fossem independentes.
- Efeitos parciais ou externos interpretados como conclusão integral.
- Consequências da inação omitidas ou convertidas em justificativa automática para agir.
- Políticas de contingência que, sem revisão e expiração, se tornam exceções permanentes.
- Alterações retroativas que reescrevem agregados sem preservar o que era conhecido à época.

## 9. Condições gerais para eventual aprovação e validação

Antes de qualquer aprovação técnica, cada E138 deverá ter: (a) decisão explícita do autor; (b) contrato e vocabulário não ambíguos; (c) invariantes associados a propriedades observáveis; (d) critérios de aceitação e rejeição; (e) casos negativos e limites; (f) dependências e ameaças documentadas; (g) plano de teste reproduzível; e (h) evidência registrada com versão e proveniência.

A aprovação documental não equivale a implementação. A implementação não equivale a teste. Teste aprovado não equivale a prova formal ou auditoria independente. Cada etapa deverá ser declarada separadamente.

## 10. Decisões reservadas ao autor

Permanecem exclusivamente reservadas a Adriano Gomes da Silva, entre outras:
- aprovar, rejeitar, modificar ou adiar cada E138;
- escolher critérios de diversidade, suficiência e reabertura;
- aprovar modelos de ameaça, autoridades e contestação;
- decidir o vínculo exigido entre prova, implementação e ambiente;
- definir classes de ação, continuidade mínima, expiração e contingência;
- aprovar estimandos, unidades, métricas e limites de comparabilidade;
- definir política de identidade, fusão, divisão e retroatividade;
- aprovar finalidades legítimas e fronteiras;
- definir semântica de integração e nível de confirmação;
- aprovar rubricas, adjudicação e tratamento do dissenso;
- estabelecer precedência, bloqueio, contenção e propagação de conflitos;
- autorizar implementação, testes e critérios de validação.

Nenhuma decisão normativa foi tomada em nome do autor.

## 11. Estado cumulativo e preservação

- A137-01 a A137-10: **ABERTOS**.
- E138-01 a E138-10: propostas documentais candidatas; **não aprovadas, não implementadas e não validadas**.
- A135, A133, A131, A129 e A127: permanecem abertos conforme os registros anteriores.
- A125 e achados anteriores: conservam os estados previamente registrados.
- T138-01 a T138-10: propostos e não executados.
- T137 e T136: permanecem propostos e não executados, conforme seus registros.
- Fórmulas 001–122: preservação cumulativa, sem alteração, apagamento ou renumeração.
- Cadernos 001–137: preservação cumulativa, sem alteração, apagamento ou renumeração.
- Nenhum achado anterior é encerrado por esta errata.

## 12. Registro do trabalho

**Realizado nesta etapa:** recuperação integral do Caderno 137; leitura documental; elaboração das dez erratas candidatas; matriz A137→E138; matriz de dependências; dez cenários T138 propostos; registro de tradeoffs, critérios, limites e decisões reservadas.

**Não realizado:** aprovação autoral; alteração de cadernos anteriores; implementação; criação de fixtures; execução de testes; fuzzing; benchmark; prova formal; validação matemática computacional, criptográfica, operacional ou de segurança; auditoria independente; encerramento de achados.

A publicação deste documento comprovará apenas a existência do registro documental e seus metadados recuperados, não a correção técnica ou operacional das propostas.

## 13. Próxima etapa

**Caderno Técnico Experimental 139 — Revisão Adversarial Integrada do Caderno 138.**

A revisão deverá tentar refutar individualmente E138-01 a E138-10, procurar circularidades, ambiguidades, critérios que possam ser satisfeitos sem a propriedade pretendida, efeitos colaterais e novos casos-limite. Deverá criar achados candidatos A139, preservar E138 como proposta não aprovada e manter intactos Fórmulas 001–122 e Cadernos 001–138.
