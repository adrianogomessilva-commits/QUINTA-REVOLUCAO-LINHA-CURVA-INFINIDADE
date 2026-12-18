# Caderno Técnico Experimental 115 — Revisão adversarial do Caderno 114

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não aprovada, não implementada e não validada computacionalmente  
**Base imediata:** Caderno Técnico Experimental 114 — Errata controlada dos achados A113-01 a A113-10

## 1. Objetivo e limites

Esta revisão examina o Caderno 114 como conjunto integrado. O foco não é repetir os dez achados anteriores, mas testar documentalmente se os contratos candidatos E114-01 a E114-10 resolvem as lacunas que pretendem tratar, se introduzem ambiguidades novas e se as dependências entre eles estão suficientemente delimitadas.

O exame é exclusivamente documental. Não houve execução de código, implementação, teste de parser/serializador, prova formal, benchmark, fuzzing, comparação diferencial, auditoria independente ou validação de segurança. Os achados são lacunas e riscos da especificação textual, não defeitos observados em software.

Preservam-se as Fórmulas 001–122, os Cadernos 001–114 e o contrato matemático LP/Farkas, sem apagar, substituir ou renumerar registros. A autoria permanece com Adriano Gomes da Silva; GPT-6 é apoio à pesquisa, organização e formalização.

## 2. Método e classificação

Foram examinados: consistência dos contratos; definições e domínios; invariantes; transições; interações entre identidade, estados, tempo, proveniência e serialização; governança; cenários T114; critérios de saída; e rastreabilidade.

**P0:** bloqueio estrutural potencial para uma especificação integrada. **P1:** lacuna relevante que deve ser resolvida antes de implementação confiável. **P2:** melhoria importante dependente do escopo. A prioridade é documental e preliminar, não uma medição de impacto operacional.

## 3. Achados adversariais A115

### A115-01 — Os contratos tipados não definem a semântica de valor por objeto e por escopo

**Prioridade:** P0  
**Referências:** E114-01 §§3.1–3.3; E114-03 §§5.1–5.4; E114-08 §§10.1–10.4.

**Constatação documental:** E114-01 separa presença, aplicabilidade, avaliação, conclusão, validade e ciclo de vida, mas não determina quais dimensões são obrigatórias para cada classe de objeto, quais são opcionais, quais são mutuamente exclusivas e em que escopo a combinação é avaliada. E114-08 reutiliza estados de cobertura sem definir formalmente sua relação com a conclusão epistêmica e com o estado de avaliação.

**Risco:** a mesma entidade pode ser representada com dimensões ausentes em uma implementação e explícitas em outra; registros podem parecer comparáveis embora tenham escopos distintos. Um objeto pode ser marcado COBERTO em um escopo e INDETERMINADO em outro sem que o identificador de escopo torne a diferença inequívoca.

**Correção proposta:** definir perfis de objeto versionados que declarem dimensões exigidas, permitidas e proibidas; associar cada estado a sujeito, atributo, escopo e período; separar resultado local de agregação; e definir como a ausência de dimensão é interpretada.

**Critério de saída:** catálogo de classes/perfis; matriz dimensão × classe × obrigatoriedade; exemplos com escopos distintos; regra de comparação apenas entre objetos compatíveis; aprovação do autor.

### A115-02 — Identidade lógica e imutabilidade de versão não cobrem autoridade, colisão e migração de namespace

**Prioridade:** P0  
**Referências:** E114-02 §§4.1–4.3; E114-04 §6.1; E114-09 §11.1.

**Constatação documental:** E114-02 distingue ID lógico, ID de versão, digest e ID de ocorrência, mas deixa em aberto como uma autoridade é reconhecida, como se resolve uma colisão entre emissores, como um namespace é delegado e como uma migração preserva referências externas. A regra de não reutilização não resolve, sozinha, colisão preexistente ou autoridade comprometida.

**Risco:** dois objetos distintos podem reivindicar o mesmo identificador; uma autoridade pode emitir versões conflitantes; migração pode quebrar referências ou criar aliases com semântica divergente. O digest não resolve identidade lógica nem comprova legitimidade do emissor.

**Correção proposta:** estabelecer registro de namespaces/autoridades, prova e escopo de delegação, política de colisão, revogação e comprometimento, aliases históricos e mapeamento de migração com trilha verificável. Distinguir identidade declarada de identidade autenticada.

**Critério de saída:** procedimento para emissão, delegação, colisão, revogação e migração; exemplos de namespace comprometido e identificador duplicado; preservação de referências históricas; decisão do autor.

### A115-03 — Canonicalização não define fronteiras entre dados válidos, inválidos e preservados sem interpretação

**Prioridade:** P0  
**Referências:** E114-03 §§5.1–5.4; E114-02 §4.2; E114-09 §§11.1–11.3.

**Constatação documental:** E114-03 lista pontos essenciais de serialização, mas não define gramática normativa, ordem de validação, tratamento de entradas malformadas, extensões, campos duplicados em estruturas aninhadas, limites de profundidade/tamanho, nem como preservar bytes originais quando a leitura semântica falha. Também não especifica se canonicalização é parcial ou total para cada tipo.

**Risco:** implementações podem aceitar documentos diferentes como válidos; parsers podem discordar sobre a estrutura; a canonicalização pode ocultar conteúdo malformado ou descartado. Uma entrada rejeitada pode perder evidência necessária à análise forense se apenas a representação interpretada for preservada.

**Correção proposta:** separar aquisição imutável de bytes, análise sintática, validação de esquema, interpretação semântica e canonicalização; definir classes de erro, limites de recursos e política de quarentena; manter o original junto ao relatório de interpretação, sem converter falha de leitura em ausência de evidência.

**Critério de saída:** gramática e perfis versionados; sequência de validação; catálogo de erros; limites e política de preservação do original; vetores de entradas válidas, inválidas e ambíguas; aprovação do autor.

### A115-04 — A linhagem não define granularidade, autoridade de correção nem propagação de efeitos parciais

**Prioridade:** P1  
**Referências:** E114-04 §§6.1–6.4; E114-07 §§9.2–9.4; E114-08 §§10.3–10.4.

**Constatação documental:** E114-04 propõe relações de proveniência e reavaliação de descendentes, mas não determina a granularidade de uma derivação (documento inteiro, trecho, dado, método ou conclusão), quem pode declarar correção/retratação, nem como uma alteração parcial afeta múltiplas conclusões. Também não distingue contestação, retratação formal e simples indisponibilidade da fonte.

**Risco:** uma correção localizada pode invalidar indevidamente todo o documento ou, inversamente, deixar conclusões dependentes sem reavaliação. Uma contestação não autorizada pode ser tratada como retratação efetiva; uma fonte indisponível pode ser confundida com fonte falsa.

**Correção proposta:** tipar a granularidade das relações; vincular correções a segmentos/atributos específicos; exigir autoridade e justificativa para mudanças de estado da fonte; distinguir evento de contestação, retirada, correção, expiração e indisponibilidade; propagar efeitos por dependência e escopo.

**Critério de saída:** matriz evento × autoridade × granularidade × efeito; exemplos de correção parcial e contestação não confirmada; regra de revisão seletiva e histórico preservado.

### A115-05 — O modelo temporal não define política de conflito entre relógios e proveniência do tempo

**Prioridade:** P1  
**Referências:** E114-05 §§7.1–7.3; E114-03 §5.2; E114-09 §11.1.

**Constatação documental:** E114-05 exige fonte do relógio, precisão, escala e incerteza, mas não define como comparar timestamps de fontes com escalas, calibrações e incertezas diferentes. Também não estabelece como representar tempo estimado, intervalo de confiança ou timestamp sem origem confiável.

**Risco:** uma ordenação pode ser apresentada como certa quando os intervalos temporais se sobrepõem; precisão numérica pode ser confundida com exatidão; a escolha silenciosa de um relógio pode alterar validade e causalidade.

**Correção proposta:** representar timestamp como valor acompanhado de escala, origem, método, precisão e incerteza; comparar intervalos de incerteza, não apenas valores pontuais; permitir relação temporal ANTES, DEPOIS, SOBREPOSTO ou INDETERMINADO conforme regra aprovada; registrar a política usada em cada consulta.

**Critério de saída:** contrato de tempo e incerteza; regras para relógios incompatíveis e tempo estimado; exemplos de sobreposição e ordenação não conclusiva; decisão do autor.

### A115-06 — A álgebra do grafo não define semântica de ausência, negação e contradição nas consultas

**Prioridade:** P1  
**Referências:** E114-06 §§8.1–8.4; E114-04 §6.1; E114-01 §3.2.

**Constatação documental:** E114-06 propõe resultados de composição permitida/proibida/condicional/indeterminada, mas não define como uma consulta distingue ausência de caminho, caminho não pesquisado por limite de recursos, relação explicitamente negada, relação contradita e relação desconhecida. Também não define se relações negativas são arestas próprias ou metadados de uma alegação.

**Risco:** ausência de resultado pode ser interpretada como inexistência; limite computacional pode parecer negação; contradições podem ser descartadas por uma consulta que retorna apenas um caminho.

**Correção proposta:** tipar resultado de consulta com estado de completude, escopo pesquisado, limites atingidos, caminhos encontrados, contradições e negações explícitas; separar NÃO_ENCONTRADO, NÃO_PESQUISADO, NEGADO, CONTRADITO e INDETERMINADO; declarar a semântica das relações negativas.

**Critério de saída:** contrato de resultado de consulta; semântica de negação e contradição; exemplos de busca completa/incompleta e caminhos conflitantes; regra de não inferir inexistência por ausência de retorno.

### A115-07 — Invariantes globais não têm modelo de isolamento, concorrência e resolução de corrida

**Prioridade:** P0  
**Referências:** E114-07 §§9.1–9.4; E114-05 §7.2; E114-10 §§12.2–12.3.

**Constatação documental:** E114-07 reconhece operações compostas, atomicidade e compensação, mas não define isolamento entre operações concorrentes, resolução de corrida, ordenação de eventos concorrentes, controle de versão otimista/pessimista ou tratamento de repetição após falha. A proposta também não define se uma avaliação pode observar um estado intermediário.

**Risco:** duas operações individualmente válidas podem sobrescrever decisões, reintroduzir evidência revogada ou aprovar uma baseline obsoleta. Uma repetição de evento pode duplicar efeitos; uma compensação pode não restaurar o estado anterior.

**Correção proposta:** definir modelo de concorrência e isolamento por tipo de operação; exigir precondições versionadas e detecção de conflito; estabelecer idempotência de comandos/eventos; declarar snapshots consistentes e política de compensação; registrar estados intermediários permitidos.

**Critério de saída:** matriz operação × isolamento × conflito × recuperação; exemplos de corrida, repetição e falha parcial; regra de idempotência; aprovação do autor.

### A115-08 — Cobertura e suficiência não definem unidade de decomposição nem agregação sob sobreposição

**Prioridade:** P1  
**Referências:** E114-08 §§10.1–10.4; E114-01 §3.1; E114-04 §§6.2–6.3.

**Constatação documental:** E114-08 distingue cobertura parcial, integral, bloqueada e indeterminada, mas não define como decompor requisitos em unidades avaliáveis, como tratar atributos sobrepostos, requisitos contraditórios, evidência compartilhada nem como impedir dupla contagem quando uma mesma evidência sustenta múltiplas unidades.

**Risco:** percentuais agregados podem ser inflados ou variar conforme a decomposição; evidência compartilhada pode ser contada várias vezes; requisitos incompatíveis podem aparentar cobertura conjunta.

**Correção proposta:** estabelecer identidade e versão para unidades de requisito; declarar relações de inclusão/sobreposição; definir regras de atribuição de evidência e prevenção de dupla contagem; separar cobertura por unidade, por requisito e por conjunto; bloquear agregação quando a decomposição não estiver aprovada.

**Critério de saída:** método de decomposição; matriz de sobreposição; regras de atribuição e agregação; exemplos com evidência compartilhada e requisitos contraditórios; decisão do autor.

### A115-09 — Manifestos não distinguem aquisição, integridade, confidencialidade e cadeia de custódia

**Prioridade:** P1  
**Referências:** E114-09 §§11.1–11.3; E114-04 §§6.1–6.3; E114-03 §5.2.

**Constatação documental:** E114-09 separa conteúdo, ambiente e avaliação, mas não define o processo de aquisição do artefato, cadeia de custódia, controle de acesso, tratamento de dados sensíveis, segredos, redaction ou prova de integridade ao longo de transferências. Digest isolado não comprova quem coletou o artefato nem se a coleta foi autorizada.

**Risco:** material pode ser alterado antes do primeiro digest; segredos podem ser expostos no manifesto; uma cópia redigida pode ser confundida com o original; acesso indevido pode comprometer a legitimidade da evidência.

**Correção proposta:** acrescentar registro de aquisição e custódia ligado aos manifestos; separar original restrito, cópia de trabalho e cópia redigida; registrar responsável, autorização, método, data, transferências e verificações; proteger segredos e limitar dados pessoais; declarar lacunas de custódia.

**Critério de saída:** fluxo de aquisição/custódia; política de acesso e redação; campos mínimos de transferência; exemplos de cadeia íntegra e interrompida; análise de privacidade e segurança antes da implementação.

### A115-10 — Governança não especifica autoridade, contestação e independência da revisão

**Prioridade:** P1  
**Referências:** E114-10 §§12.1–12.4; E114-04 §6.2; E114-07 §9.3.

**Constatação documental:** E114-10 reserva decisões ao autor e prevê estados de maturidade, mas não define como registrar delegações, conflitos de interesse, contestação de decisão, revisão por pessoa distinta, divergência entre revisores ou retirada de aprovação. A expressão “revisão adversarial independente” aparece como próxima etapa sem definir independência organizacional ou metodológica.

**Risco:** uma mesma pessoa pode propor, aprovar e declarar validada uma decisão sem distinção de papéis; uma divergência pode ser apagada por consenso informal; aprovação pode permanecer ativa após mudança material de premissa.

**Correção proposta:** definir papéis e poderes separados (proponente, autor decisor, revisor, executor, validador e auditor); registrar delegações e conflitos; manter pareceres divergentes; prever contestação, recurso, retirada e reabertura. Até existir revisor externo efetivo, denominar a atividade “revisão adversarial documental”, não auditoria independente.

**Critério de saída:** matriz de papéis e autoridade; procedimento de contestação e divergência; critérios de independência; trilha de retirada/reabertura; aprovação do autor.

## 4. Matriz de dependências cruzadas

| Achado | Contratos mais afetados | Dependência que precisa ser explicitada |
|---|---|---|
| A115-01 | E114-01, E114-08 | classe de objeto, escopo e dimensão obrigatória |
| A115-02 | E114-02, E114-04, E114-09 | autoridade, namespace e migração |
| A115-03 | E114-03, E114-02, E114-09 | aquisição original, parsing, validação e canonicalização |
| A115-04 | E114-04, E114-07, E114-08 | granularidade, autoridade e propagação parcial |
| A115-05 | E114-05, E114-03, E114-09 | incerteza temporal e origem do relógio |
| A115-06 | E114-06, E114-01, E114-04 | ausência, negação, contradição e completude da consulta |
| A115-07 | E114-07, E114-05, E114-10 | isolamento, idempotência e recuperação |
| A115-08 | E114-08, E114-01, E114-04 | decomposição, sobreposição e dupla contagem |
| A115-09 | E114-09, E114-04, E114-03 | aquisição, custódia, privacidade e integridade |
| A115-10 | E114-10, E114-04, E114-07 | papéis, contestação e independência |

## 5. Cenários T115 — propostas documentais, não executadas

| ID | Cenário adversarial | Propriedade a especificar |
|---|---|---|
| T115-01 | Mesma alegação em dois escopos, com dimensões de estado omitidas em apenas um registro | Perfil de objeto e compatibilidade de escopo |
| T115-02 | Colisão de ID entre duas autoridades e migração de namespace | Resolução sem perda de identidade histórica |
| T115-03 | Entrada malformada com conteúdo original relevante e parser parcial | Preservação do original e separação de erro sintático/semântico |
| T115-04 | Correção de um trecho que sustenta várias conclusões de escopos diferentes | Propagação granular e autoridade da correção |
| T115-05 | Timestamps de fontes com incerteza sobreposta e calibração desconhecida | Não ordenabilidade e proveniência temporal |
| T115-06 | Consulta sem caminho, consulta truncada por limite e relação explicitamente negada | Estados distintos de resultado |
| T115-07 | Aprovação concorrente com revogação de evidência, repetição de evento e falha parcial | Isolamento, idempotência e compensação |
| T115-08 | Requisito decomposto de duas formas com evidência compartilhada | Prevenção de dupla contagem e agregação estável |
| T115-09 | Artefato redigido, original restrito e transferência sem registro de custódia | Integridade, confidencialidade e proveniência da aquisição |
| T115-10 | Proponente aprova a própria decisão e há parecer divergente | Separação de papéis e preservação de dissenso |

**Estado dos T115:** dez cenários propostos. Nenhum fixture foi criado; nenhum cenário foi executado; não existem resultados experimentais.

## 6. Relação com achados anteriores

Os achados A113-01 a A113-10 permanecem ABERTOS: E114 é uma errata documental candidata, não aprovação nem demonstração de satisfação dos critérios de saída. Os achados A111-01 a A111-10 e os achados A103, A105, A107 e A109 permanecem nos estados anteriormente registrados. Os novos A115-01 a A115-10 identificam lacunas adicionais no conjunto documental do Caderno 114.

Esta revisão não declara falhas em software, pois nenhuma implementação foi examinada. Também não encerra, substitui ou reclassifica como resolvido qualquer achado anterior.

## 7. Decisões reservadas ao autor

Continuam reservadas ao autor: perfis e classes de objetos; escopo e obrigatoriedade de dimensões; autoridade e delegação de namespaces; política de colisão e migração; gramática, parser e canonicalização; granularidade e autoridade de correções; modelo de incerteza temporal; semântica de negação e contradição; isolamento e idempotência; decomposição e agregação de requisitos; custódia, privacidade e acesso; papéis, independência, contestação e retirada de aprovação.

## 8. Estado real e conclusão

**Realizado documentalmente:** recuperação e leitura do Caderno 114; revisão adversarial integrada dos dez contratos; identificação de dez novos achados; matriz de dependências; dez cenários T115 propostos.

**Não realizado:** aprovação do autor; implementação; execução de parser ou serializador; fixtures; testes automatizados; fuzzing; benchmark; comparação diferencial; prova formal; auditoria independente; validação computacional ou de segurança; encerramento de A113 ou A115.

**Conclusão:** o Caderno 114 avançou na organização dos contratos transversais, mas ainda não define suficientemente os perfis por classe e escopo, a autoridade de identidade, o tratamento de entradas malformadas, a granularidade de proveniência, a incerteza temporal, a semântica de consultas, o isolamento concorrente, a agregação de cobertura, a custódia e a governança de revisão. Os dez achados A115 permanecem ABERTOS.

**Preservação:** Fórmulas 001–122, Cadernos 001–114 e contrato matemático LP/Farkas mantidos sem renumeração, substituição ou alteração por este caderno.

**Próxima etapa recomendada:** Caderno Técnico Experimental 116 — errata controlada dos achados A115, com contratos de perfis/escopo, autoridade e namespace, parsing e preservação do original, linhagem granular, incerteza temporal, resultados de consulta, concorrência/idempotência, cobertura sem dupla contagem, cadeia de custódia e governança de revisão. Decisões normativas continuam reservadas ao autor.
