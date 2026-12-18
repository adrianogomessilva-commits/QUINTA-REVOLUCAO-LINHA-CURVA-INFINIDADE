# Caderno Técnico Experimental 105 — Revisão adversarial do Caderno 104

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não é auditoria independente, implementação ou validação computacional  
**Base examinada:** Cadernos 072, 084, 085, 102, 103 e 104, conforme arquivos disponíveis no repositório  
**Escopo:** examinar se o Caderno 104 resolveu documentalmente suas próprias dependências, se introduziu ambiguidades e se os dez cenários T104 podem ser confundidos com testes executáveis.

## 1. Objetivo, método e limites

Esta revisão procura falhas de rastreabilidade, consistência interna, precisão normativa e suficiência dos critérios de aceitação do Caderno 104. Não reabre automaticamente os dez achados A103 nem presume que uma lacuna documental seja defeito observado em software.

Foram examinados o texto integral do Caderno 104 e documentos anteriores relevantes. O Caderno 072 confirma que o contrato LP/Farkas permanece proposta documental não aprovada e não congelada. O Caderno 084 é uma errata proposta, não aprovada, não congelada e não implementada; o Caderno 085 é a revisão adversarial dessa errata. Esses registros não autorizam inferir aprovação normativa a partir de publicação ou commit.

**Limites:** não foram executados parser, adaptador, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise de código, auditoria independente ou validação de segurança. Esta revisão é documental e interna. Não altera fórmulas, não renumera registros e não modifica o contrato matemático LP/Farkas.

## 2. Resultado geral

O Caderno 104 melhora a separação entre proposta, decisão, evidência e encerramento. Também preserva explicitamente o estado aberto dos dez achados A103-01 a A103-10. Entretanto, a revisão identifica dez pontos adicionais que precisam ser corrigidos ou explicitamente limitados antes de transformar o documento em base de implementação.

| ID | Prioridade | Tema | Efeito |
|---|---|---|---|
| A105-01 | P1 | Rastreabilidade insuficiente das fontes históricas | A alegação sobre o estado de 072/084 não tem referência documental granular dentro do caderno |
| A105-02 | P0 | P/C/L não estão definidos de forma autocontida | A implementação ainda depende de interpretação cruzada e pode divergir |
| A105-03 | P0 | Modelo multidimensional não define regra de encerramento | CLOSED continua sem pré-condições formais verificáveis |
| A105-04 | P1 | Referência imutável de execução não tem contrato | Ficha de framing pode apontar para artefato mutável ou inexistente |
| A105-05 | P0 | Determinismo sob concorrência não define ordenação observável | Resultados podem variar com escalonamento mesmo sob o mesmo conjunto de eventos |
| A105-06 | P1 | T104 são cenários, não oráculos completos | Não podem ser contabilizados como testes ou fixtures executáveis |
| A105-07 | P0 | Diagnóstico JSON não fecha a semântica de EOF e erro reportado | Invariância à fragmentação ainda pode falhar em fluxos truncados |
| A105-08 | P1 | Cadeia de custódia não prevê lacuna anterior à aquisição conhecida | Pode haver falsa impressão de continuidade histórica |
| A105-09 | P1 | Dependências entre achados e revogações não possuem grafo definido | Impactos cruzados e reaberturas podem ficar incompletos |
| A105-10 | P1 | Estados de evidência, decisão e execução não têm vocabulário de ausência uniforme | “Não demonstrado”, “pendente” e “indeterminado” podem ser usados de modo inconsistente |

## 3. Achados detalhados

### A105-01 — Rastreabilidade histórica sem referências granulares (P1)

**Referências:** Caderno 104, seções 1, 7 e 10; Cadernos 072, 084 e 085.

O Caderno 104 afirma que o Caderno 072 mantém o contrato LP/Farkas como proposta não congelada e que o Caderno 084 contém proposta de proibição global de chaves duplicadas. A leitura dos documentos sustenta a natureza de proposta, mas o Caderno 104 não fornece caminho exato, seção, versão/commit ou identificador de evidência para cada afirmação histórica.

A falta não invalida automaticamente as afirmações, mas reduz a reprodutibilidade da reconstrução e torna mais difícil distinguir texto original, errata, revisão adversarial e eventual decisão posterior.

**Correção requerida:** acrescentar uma matriz de proveniência com caminho exato do arquivo, título, seção, natureza documental, commit ou hash quando disponível e proposição sustentada. Distinguir explicitamente o Caderno 084 (errata) do Caderno 085 (revisão adversarial do 084). Não atribuir aprovação a nenhum deles sem registro explícito.

**Critério de saída:** cada afirmação histórica material possui referência suficiente para que outro revisor localize a mesma evidência sem inferência.

**Estado:** aberto; correção documental possível sem decisão normativa do autor.

### A105-02 — P/C/L não estão definidos de forma autocontida (P0)

**Referências:** Caderno 104, seção 4; Caderno 102, seção 3; Caderno 103, achado A103-02.

O Caderno 104 declara que P, C e L não podem mudar de significado, mas não reproduz as definições operacionais que constam no Caderno 102. Em seguida, exige que sejam formalmente fixados. Isso deixa ambíguo se as definições anteriores são uma base provisória que deve ser preservada, uma proposta ainda não aceita ou apenas material histórico.

Além disso, o Caderno 104 lista quatro dimensões — proposição, evidência, aplicabilidade e estado operacional — sem fornecer um mapeamento formal que impeça que um mesmo valor TRUE/FALSE/UNKNOWN/NOT_APPLICABLE seja usado para dimensões diferentes.

**Correção requerida:** apresentar uma tabela de definições candidatas de P, C e L, citando sua origem no Caderno 102, e marcar cada definição como histórica/proposta/não aprovada. Separar tipos de dados para valor da proposição, qualidade/estado da evidência, aplicabilidade e estado operacional. Não construir tabela combinatória nem escolher resultado final até decisão explícita do autor.

**Critério de saída:** cada símbolo possui uma única definição versionada por perfil; os quatro domínios não podem ser confundidos por representação ou nomenclatura.

**Estado:** aberto; nenhuma álgebra ou política normativa é aprovada por esta revisão.

### A105-03 — CLOSED não possui pré-condições formais no modelo multidimensional (P0)

**Referências:** Caderno 104, seções 2 e 12; Caderno 103, achado A103-10.

A seção 12 corretamente afirma que os rótulos não devem ser tratados automaticamente como sequência linear e propõe dimensões separadas. Porém, a seção 2 define “Encerrado” como cumprimento de critérios e registro de autoridade competente, sem definir como esses critérios se relacionam às seis dimensões da seção 12.

Não está definido, por exemplo, se um achado pode ser encerrado com implementação não aplicável, teste não aplicável, validação interna limitada ou decisão normativa ainda pendente. Tampouco está definido se CLOSED é uma dimensão autônoma ou uma conclusão derivada de condições necessárias.

**Correção requerida:** registrar que CLOSED permanece indisponível até existir uma regra de encerramento versionada, aprovada pelo autor e específica por classe de achado. Essa regra deve listar pré-condições, exceções justificadas, autoridade e evidências. Uma dimensão não aplicável deve ter justificativa e não pode ser convertida automaticamente em satisfeita.

**Critério de saída:** não há caminho para CLOSED por inferência, silêncio, publicação ou mera resposta documental; toda exceção é explícita e rastreável.

**Estado:** aberto. A105-03 não declara que os achados estejam encerrados ou que devam ser encerrados.

### A105-04 — Referência imutável de execução não tem contrato verificável (P1)

**Referências:** Caderno 104, seção 3; Caderno 103, achado A103-01.

A ficha de framing exige “referência imutável à execução correspondente”, mas não define o que torna essa referência imutável. Um caminho de arquivo, URL, nome de execução ou identificador interno pode apontar para conteúdo substituível ou desaparecer. Um digest isolado identifica conteúdo sob determinadas hipóteses, mas não prova origem, momento de criação, completude nem disponibilidade futura.

**Correção requerida:** transformar a expressão em requisito aberto e declarar os atributos que o mecanismo futuro deverá demonstrar: identidade do artefato, integridade desde um ponto de aquisição conhecido, controle de versões, proteção contra substituição, retenção, disponibilidade, vínculo com emissor e registro de lacunas. Não selecionar tecnologia nem afirmar imutabilidade antes de análise de ameaças.

**Critério de saída:** a especificação distingue identificador, integridade, autenticidade, retenção e resistência à alteração; o mecanismo escolhido tem ameaça e teste correspondentes.

**Estado:** aberto.

### A105-05 — Determinismo concorrente sem ordem canônica de eventos (P0)

**Referências:** Caderno 104, seção 5; Caderno 103, achado A103-03.

O Caderno 104 exige comportamento determinístico diante de eventos concorrentes e afirma que a mesma sequência lógica deve produzir o mesmo resultado. Porém, eventos concorrentes podem não possuir uma ordem total observável. Se duas execuções recebem o mesmo conjunto de eventos em escalonamentos diferentes, a ordem de processamento pode alterar contadores, diagnóstico, aceitação de replay ou estado terminal.

A frase “mesma sequência lógica” não resolve se a sequência é a ordem de chegada, a ordem declarada pelo protocolo, uma ordem por sessão/unidade ou uma ordem canônica derivada de identificadores e dependências.

**Correção requerida:** manter a escolha de protocolo em aberto, mas exigir que cada perfil declare a fonte de ordenação, o tratamento de eventos simultâneos, empates, eventos tardios, lacunas e reordenação. Se não houver ordem suficiente para decidir, o resultado deverá ser explicitamente indeterminado ou suspenso, segundo regra futura, em vez de depender do escalonamento do runtime.

**Critério de saída:** dois ambientes que recebem o mesmo traço lógico definido pelo perfil chegam ao mesmo estado observável, ou emitem estado de indeterminação previsto, independentemente do escalonamento.

**Estado:** aberto; nenhuma política de sequência é escolhida aqui.

### A105-06 — T104 são cenários de aceitação, não testes executáveis (P1)

**Referências:** Caderno 104, seção 13; Caderno 103, seção 4.

O Caderno 104 informa corretamente que T104-01 a T104-10 não são fixtures executáveis completos. Entretanto, o título “casos de aceitação” pode levar leitores a supor que já existem oráculos suficientes para avaliar conformidade. Os cenários não especificam bytes, perfil, estado inicial, sequência completa de eventos, saída exata, diagnóstico, contadores ou critério binário de aprovação.

**Correção requerida:** padronizar a nomenclatura como “cenários de aceitação a detalhar” até que cada item tenha entrada reproduzível e oráculo completo. O futuro fixture deverá identificar versão do perfil, bytes exatos, fragmentação, estado inicial, eventos, resultado esperado por camada, offsets, contadores e critério de aprovação/reprovação.

**Critério de saída:** nenhum cenário é contado como fixture criado, teste executado ou teste aprovado sem artefato e resultado preservados.

**Estado:** esclarecimento editorial e requisito de rastreabilidade; T104-01 a T104-10 continuam não executados.

### A105-07 — EOF, fluxo truncado e primeiro erro reportado permanecem incompletos (P0)

**Referências:** Caderno 104, seção 10; Caderno 103, achado A103-08; Caderno 102, seção 9.

A seção 10 do Caderno 104 exige invariância do resultado e dos offsets diante da fragmentação. Contudo, ainda não define suficientemente o tratamento de EOF em cada camada: EOF antes de qualquer valor, dentro de UTF-8 multibyte, dentro de escape, dentro de número/literal, dentro de string, após valor raiz e antes de separador/fechamento obrigatório.

Também não fixa como o parser distingue “ainda pode ser completado por mais bytes” de “o fluxo foi encerrado e agora está truncado”, nem como o primeiro erro demonstrável se relaciona com o primeiro erro reportado quando há limite de recurso ou mais de uma falha potencial.

**Correção requerida:** acrescentar matriz de estados de EOF por camada e posição sintática, sem ainda escolher códigos finais. Definir que o resultado intermediário antes de EOF pode ser NEED_MORE_INPUT ou estado equivalente, e que a conclusão após EOF é avaliada sob perfil e regra de precedência fixados. Definir offsets em octetos e invariância entre fragmentações do mesmo fluxo finalizado.

**Critério de saída:** para cada prefixo e para o fluxo finalizado, o oráculo distingue corretamente incompletude provisória de truncamento definitivo; fragmentações diferentes do mesmo fluxo final produzem o mesmo resultado final e offsets.

**Estado:** aberto; nenhuma gramática final ou catálogo de erros é aprovado.

### A105-08 — Lacunas anteriores ao primeiro ato de aquisição conhecido (P1)

**Referências:** Caderno 104, seção 11; Caderno 103, achado A103-09.

O Caderno 104 determina que a proveniência comece no primeiro ato de aquisição conhecido. A expressão “conhecido” é importante, mas o documento não define como registrar o intervalo anterior quando a origem ou a data de aquisição não pode ser reconstruída.

Sem um marcador explícito de lacuna, um histórico iniciado tardiamente pode parecer uma cadeia contínua. O digest calculado no primeiro registro interno não preenche a lacuna nem prova a integridade anterior.

**Correção requerida:** exigir campo de início da cadeia com estado temporal/probatório: conhecido, estimado, desconhecido ou contraditório. Registrar a primeira verificação confiável, o que ela efetivamente cobre e a lacuna anterior. Não reconstruir datas ou autoria por inferência.

**Critério de saída:** toda cadeia declara seu ponto inicial verificável e suas lacunas; nenhum artefato recebe alegação de integridade retroativa sem evidência.

**Estado:** aberto.

### A105-09 — Dependências entre achados e propagação de revogação não têm modelo explícito (P1)

**Referências:** Caderno 104, seções 3, 12 e 14; Caderno 103, achados A103-01 e A103-10.

O Caderno 104 reconhece que uma revogação pode afetar unidades e conclusões dependentes, mas não exige um registro formal das relações entre evidências, versões, perfis, decisões, implementações, testes e achados. Uma matriz simples por achado não é suficiente se um artefato compartilhado sustenta vários achados.

Sem grafo ou estrutura equivalente de dependências, uma revogação pode ser aplicada de forma estreita demais ou ampla demais; uma reabertura pode não alcançar resultados derivados.

**Correção requerida:** propor um registro de dependências versionado, com nós tipados (artefato, versão, execução, evidência, decisão, requisito, teste, achado) e arestas tipadas (deriva de, valida, depende de, substitui, contradiz, revoga). A estrutura e o algoritmo de propagação permanecem decisões futuras. A reavaliação deve registrar o conjunto de itens afetados e justificativa.

**Critério de saída:** toda conclusão derivada possui dependências rastreáveis; uma revogação pode identificar o alcance demonstrável e registrar o que permanece indeterminado.

**Estado:** aberto.

### A105-10 — Vocabulário de ausência e incerteza não está normalizado entre dimensões (P1)

**Referências:** Caderno 104, seção 2 e matriz da seção 14.

O Caderno 104 usa “pendente”, “não demonstrado”, “INDETERMINADO”, “aberto” e “não realizado”. Esses termos são úteis, mas não há regra comum sobre se descrevem estado de conhecimento, tarefa, decisão, artefato ou conclusão. Por exemplo, “não demonstrado” pode significar que a evidência não foi apresentada, que foi procurada e não encontrada, ou que o teste falhou em demonstrar a propriedade. São situações diferentes.

**Correção requerida:** estabelecer vocabulário tipado e contextual: (a) não iniciado; (b) em andamento; (c) evidência não apresentada; (d) evidência procurada e não localizada; (e) evidência contraditória; (f) inconclusivo por limite; (g) não aplicável com justificativa; (h) demonstrado no escopo declarado; (i) refutado no escopo declarado. O vocabulário não deve ser aplicado como uma escala universal nem converter ausência de evidência em resultado negativo.

**Critério de saída:** cada status identifica dimensão, escopo, motivo e evidência; “não demonstrado” não é confundido com “refutado”, e “não iniciado” não é confundido com “indeterminado”.

**Estado:** aberto.

## 4. Matriz de rastreabilidade e impacto sobre A103

| Novo achado | Seção do Caderno 104 | Relação com A103 | Situação |
|---|---|---|---|
| A105-01 | 1, 7, 10 | A103-05, A103-08 | Complementa rastreabilidade histórica; não resolve status do 084 |
| A105-02 | 4 | A103-02 | Mantém A103-02 aberto |
| A105-03 | 2, 12 | A103-10 | Mantém A103-10 aberto |
| A105-04 | 3 | A103-01, A103-09 | Mantém A103-01 e A103-09 abertos |
| A105-05 | 5 | A103-03, A103-06 | Mantém A103-03 e A103-06 abertos |
| A105-06 | 13 | A103-01 a A103-10 | Confirma que T104 são cenários não executados |
| A105-07 | 10 | A103-08 | Mantém A103-08 aberto |
| A105-08 | 11 | A103-09 | Mantém A103-09 aberto |
| A105-09 | 3, 12, 14 | A103-01, A103-10 | Mantém ambos abertos |
| A105-10 | 2, 14 | Todos | Exige vocabulário tipado sem fechar achados |

Nenhum achado A103 é encerrado por esta revisão. A105-01 não resolve a reconstrução histórica do Caderno 084; A105-02 não escolhe a álgebra P/C/L; A105-03 não define nem aprova regra de encerramento; A105-07 não escolhe gramática JSON; A105-09 não escolhe mecanismo de armazenamento ou propagação.

## 5. Prioridade recomendada

| Prioridade | Achados | Justificativa |
|---|---|---|
| P0 | A105-02, A105-03, A105-05, A105-07 | Afetam semântica, ciclo de vida, determinismo e interpretação de fluxos; bloqueiam especificação implementável |
| P1 | A105-01, A105-04, A105-06, A105-08, A105-09, A105-10 | Afetam proveniência, reprodutibilidade, rastreabilidade e qualidade da aceitação |

## 6. Casos de revisão propostos — não executados

| ID | Cenário adversarial | Resultado documental esperado |
|---|---|---|
| T105-01 | Uma afirmação histórica aponta para Caderno 084 sem distinguir a revisão 085 | Exigir referência ao arquivo correto e à natureza documental |
| T105-02 | P/C/L são consumidos por dois módulos com definições divergentes | Bloquear perfil até existir definição única versionada |
| T105-03 | Achado recebe CLOSED com decisão pendente e teste marcado como não aplicável sem justificativa | Rejeitar encerramento por ausência de pré-condição |
| T105-04 | Ficha aponta para URL mutável e não preserva artefato de execução | Não classificar referência como imutável |
| T105-05 | Mesmos eventos concorrentes são processados em ordens distintas | Exigir ordem canônica ou resultado indeterminado definido |
| T105-06 | T104 é descrito em relatório como teste aprovado sem execução | Corrigir classificação para cenário proposto, não executado |
| T105-07 | Fluxo termina dentro de UTF-8, escape, número ou estrutura incompleta | Diferenciar necessidade de mais entrada de truncamento após EOF |
| T105-08 | Primeiro registro íntegro surge após período de origem desconhecida | Registrar lacuna temporal/probatória |
| T105-09 | Evidência compartilhada por vários achados é revogada | Identificar dependências e escopo afetado, sem presumir alcance |
| T105-10 | Campo “não demonstrado” é usado para representar teste reprovado | Exigir estado tipado: ausência de evidência versus refutação |

**Estado:** dez cenários documentais propostos; nenhum executado.

## 7. Plano de correção recomendado

1. Criar errata controlada do Caderno 104, preservando este caderno e os anteriores.
2. Acrescentar referências históricas granulares sem alterar o status de aprovação.
3. Tornar P/C/L autocontidos como definições candidatas, sem fechar a álgebra.
4. Definir critérios de encerramento como proposta e submetê-los à decisão explícita do autor.
5. Formalizar requisitos de ordenação concorrente, EOF e diagnóstico, mantendo escolhas de protocolo abertas.
6. Reclassificar T104 como cenários de aceitação a detalhar até que existam fixtures completos.
7. Acrescentar estados explícitos para lacunas de proveniência e dependências entre evidências.
8. Aplicar o vocabulário de status por dimensão e escopo.

A próxima etapa documental recomendada é o Caderno Técnico Experimental 106 — errata controlada dos achados A105-01 a A105-10. A implementação continua bloqueada pelos pontos normativos e de evidência ainda abertos.

## 8. Estado real e conclusão

**Realizado:** leitura documental dos Cadernos 072, 084, 085, 102, 103 e 104; identificação de dez achados adicionais; análise de impacto sobre os achados A103; definição de dez cenários de revisão não executados.

**Não realizado:** decisão normativa do autor; congelamento de qualquer contrato; implementação; fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança.

**Conclusão:** o Caderno 104 é um avanço documental válido, mas ainda não é especificação implementável. Os dez achados A105 complementam — não substituem — os dez achados A103. Fórmulas 001–122, Cadernos 001–104 e a proposta matemática LP/Farkas permanecem preservados. Nenhum resultado técnico ou validação foi inventado.

**Próxima etapa:** corrigir documentalmente os achados A105 no Caderno 106, sem escolher pelo autor as decisões normativas que continuam reservadas a ele.
