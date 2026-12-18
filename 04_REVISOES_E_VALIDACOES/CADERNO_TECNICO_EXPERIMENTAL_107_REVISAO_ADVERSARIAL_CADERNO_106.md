# Caderno Técnico Experimental 107 — Revisão adversarial do Caderno 106

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental interna; não é auditoria independente, implementação ou validação computacional  
**Documento examinado:** Caderno Técnico Experimental 106 — Errata controlada dos achados A105-01 a A105-10  
**Base documental cruzada:** Cadernos 072, 084, 085, 102, 103, 104, 105 e 106  
**Escopo:** procurar ambiguidades residuais, contradições, lacunas de cobertura, dependências não formalizadas e critérios que possam induzir implementação divergente.

## 1. Objetivo, método e limites

Esta revisão examina o Caderno 106 contra seu próprio texto e contra as fontes históricas identificadas. O exame é adversarial: não presume que uma seção esteja correta apenas porque responde a um achado anterior. Uma melhoria documental pode continuar insuficiente, conter tensão interna ou deslocar a ambiguidade para outra camada.

Foram consultados os arquivos disponíveis no repositório para os Cadernos 072, 084, 085, 102, 103, 104, 105 e 106. A conferência documental confirma a existência dos arquivos e permite comparar seus textos; não equivale a reconstrução integral de todo o histórico Git, nem comprova aprovação normativa.

**Limites:** não foram executados parser, adaptador, código, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise dinâmica, auditoria independente ou validação de segurança. Os achados abaixo são lacunas e riscos de interpretação documental, não defeitos observados em software. Nenhuma fórmula, registro histórico ou contrato LP/Farkas é alterado por esta revisão.

## 2. Resultado geral

O Caderno 106 melhora de forma relevante a rastreabilidade, separa dimensões de estado, distingue propriedades de integridade e autenticidade e explicita limites da evidência. Ainda assim, a leitura adversarial identifica dez achados adicionais. Os mais críticos concentram-se na semântica de P/C/L/B, na relação entre framing e EOF, na definição de equivalência sob concorrência e na ausência de regras completas para transformar vocabulário documental em estados tipados.

| ID | Prioridade | Tema | Risco documental |
|---|---|---|---|
| A107-01 | P0 | Semântica de P, C, L e B ainda não é operacionalmente unívoca | Implementações podem medir ou classificar eventos diferentes usando o mesmo símbolo |
| A107-02 | P0 | Framing, recebimento integral e EOF não estão suficientemente separados | Fim de transporte pode ser confundido com fim de unidade |
| A107-03 | P1 | Domínios de valor, aplicabilidade, evidência e estado operacional não têm tipos formais | Combinações inválidas continuam representáveis |
| A107-04 | P1 | Determinismo e equivalência observável não têm definição verificável | Resultados distintos podem ser considerados equivalentes sem critério |
| A107-05 | P1 | Matriz de EOF não cobre explicitamente todas as fronteiras críticas já levantadas | Cobertura futura pode ser declarada completa prematuramente |
| A107-06 | P1 | Registro de encerramento dito imutável não possui modelo de eventos e correções | Alterações posteriores podem apagar ou obscurecer a trilha histórica |
| A107-07 | P1 | Grafo de dependências não define identidade, versão, ciclos e semântica temporal das arestas | Impacto de revogação pode ser incompleto ou excessivo |
| A107-08 | P1 | Vocabulário de status não define precedência, coexistência ou transições | Estados de conhecimento e de trabalho podem ser confundidos |
| A107-09 | P1 | Cenários T106 ainda não têm oráculos suficientemente delimitados | Os casos podem ser interpretados como critérios de teste completos |
| A107-10 | P2 | Matriz de proveniência não inclui todos os documentos citados e não registra consulta verificável | A trilha histórica continua parcialmente difícil de reproduzir |

## 3. Achados detalhados

### A107-01 — P/C/L/B continuam sem fronteiras operacionais unívocas (P0)

**Referências:** Caderno 106, seção 4; Caderno 102, seção 3; Cadernos 103–105, achados sobre P/C/L e limites.

O Caderno 106 reproduz definições candidatas, mas expressões como “prefixo efetivamente aceito”, “recebida integralmente”, “comprimento total da unidade” e “orçamento máximo de octetos que o parser pode aceitar/processar” ainda admitem mais de uma interpretação operacional.

Questões não resolvidas:
- “Aceito” pode significar recebido pelo transporte, entregue ao parser, consumido pelo parser, validado lexicalmente ou incorporado ao estado interno. Essas fronteiras não são equivalentes.
- P é descrito como existência de evidência de violação, mas não identifica se a proposição é avaliada sobre bytes recebidos, bytes consumidos ou prefixo confirmado por uma camada específica.
- C combina integridade de recebimento com delimitação e término. O fim de uma conexão, o EOF de um fluxo, o delimitador de protocolo e a conclusão sintática de um documento são eventos distintos.
- L depende de comprimento total conhecido, mas não declara se o limite comparado é o orçamento B, um limite de framing, um limite de transporte ou outro limite configurado.
- B menciona aceitar/processar, duas operações que podem ter contadores e pontos de medição diferentes.

**Correção requerida:** propor um glossário de fronteiras com eventos distintos (recebido, entregue, consumido, aceito lexicalmente, delimitado, finalizado, validado), unidade e camada responsável. Para cada predicado, declarar domínio, fonte de evidência, instante de avaliação, limite comparado e comportamento quando a informação não existe. Manter todas as definições como candidatas até decisão explícita do autor.

**Critério de saída:** cada símbolo possui definição versionada e exemplos de fronteira que não dependem de interpretação implícita; B e L têm relação declarada sem serem tratados como sinônimos.

**Estado:** aberto; nenhuma semântica operacional é aprovada por esta revisão.

### A107-02 — Framing, recebimento integral e EOF continuam parcialmente sobrepostos (P0)

**Referências:** Caderno 106, seções 4 e 9; Caderno 105, A105-02 e A105-07; Caderno 104, seção 10.

O Caderno 106 afirma corretamente que prefixo incompleto não deve ser classificado como truncamento antes de um sinal confiável de fim de fluxo. Porém, o texto ainda não separa de modo suficiente três eventos: fim do fluxo de transporte, fim da unidade delimitada pelo protocolo e fim do documento sintático.

Um fluxo pode continuar aberto após uma unidade completa; uma unidade pode terminar antes de a conexão terminar; uma conexão pode terminar sem que a unidade tenha sido delimitada; e um protocolo pode permitir múltiplas unidades no mesmo fluxo. Portanto, EOF não é, por si só, prova de que a unidade atual foi recebida integralmente.

**Correção requerida:** exigir um modelo de framing que identifique quem emite o evento de término, seu escopo (conexão, fluxo, mensagem, unidade ou documento), se há múltiplas unidades por fluxo e como a conclusão é demonstrada. Definir separadamente `END_OF_TRANSPORT`, `END_OF_UNIT` e `END_OF_DOCUMENT` como rótulos conceituais provisórios, sem impor nomes finais. C=TRUE não deve decorrer apenas de EOF de transporte.

**Critério de saída:** cenários documentais distinguem unidade completa em fluxo ainda aberto, múltiplas unidades em um fluxo, unidade incompleta seguida de EOF e término de transporte após unidade já delimitada.

**Estado:** aberto; depende de decisão de framing e protocolo.

### A107-03 — Os quatro domínios não possuem tipos nem regras de combinação (P1)

**Referências:** Caderno 106, seção 4.3; Caderno 105, A105-02 e A105-10.

A separação conceitual entre valor da proposição, aplicabilidade, evidência e estado operacional é correta, mas uma lista em prosa não impede combinações contraditórias. Por exemplo: uma proposição pode estar marcada TRUE com evidência ausente; um item pode estar NÃO APLICÁVEL e simultaneamente em andamento; um estado operacional “concluído” pode coexistir com evidência contraditória sem indicar se o resultado foi suspenso.

Também não está declarado se “evidência presente/ausente/contraditória/insuficiente” descreve o conjunto de fontes, uma fonte individual ou a suficiência da evidência para a proposição.

**Correção requerida:** apresentar um modelo de dados candidato com campos independentes e enumerações próprias. Definir invariantes de consistência, combinações proibidas, combinações permitidas com ressalva e estados derivados que nunca podem ser calculados por simples conversão. Identificar o escopo da avaliação da evidência e permitir múltiplas fontes conflitantes.

**Critério de saída:** matriz de consistência aprovada pelo autor, com exemplos válidos e inválidos; nenhuma dimensão é inferida automaticamente de outra.

**Estado:** aberto; a seção 4.3 é separação conceitual, ainda não contrato tipado.

### A107-04 — “Resultado observável equivalente” não possui relação de equivalência definida (P1)

**Referências:** Caderno 106, seção 7; Caderno 105, A105-05; Caderno 103, A103-03.

O critério do Caderno 106 afirma que execuções com o mesmo traço lógico devem produzir “resultado observável equivalente”, independentemente do escalonamento, ou um resultado inconclusivo previsto. A expressão “equivalente” não informa quais campos devem coincidir e quais podem variar.

Podem existir diferenças em diagnóstico, offset, contadores, sequência de eventos registrados, estado terminal, razão de rejeição ou evidência anexada. Sem uma relação formal, dois revisores podem aceitar resultados incompatíveis como equivalentes.

**Correção requerida:** exigir que o perfil defina uma projeção observável e uma relação de equivalência: campos obrigatoriamente idênticos, campos normalizados, campos não determinísticos permitidos e metadados excluídos da comparação. O perfil também deve declarar se a equivalência é por unidade, sessão, fluxo ou execução completa. Não assumir que igualdade do conjunto de eventos implica igualdade do traço lógico.

**Critério de saída:** cada alegação de determinismo referencia uma relação de equivalência versionada e oráculos capazes de comparar todos os campos relevantes.

**Estado:** aberto; não há determinismo demonstrado.

### A107-05 — A matriz mínima de EOF não fecha as fronteiras de codificação e gramática (P1)

**Referências:** Caderno 106, seção 9.2; Cadernos 103, A103-08; 104, seção 10; 105, A105-07; 085.

A matriz do Caderno 106 cobre situações importantes, mas a própria documentação anterior identificou decisões adicionais que não aparecem como casos explícitos na lista mínima, incluindo BOM, UTF-8 inválido completo versus sequência incompleta, surrogate isolado e par, chaves duplicadas após decodificação, dados residuais após o valor raiz, profundidade e limites de recursos.

Nem todos esses casos são propriamente posições de EOF; por isso, agrupá-los apenas em uma matriz de EOF pode ocultar a necessidade de uma matriz de gramática, codificação, framing e recursos. O risco é declarar a cobertura suficiente após testar apenas as posições enumeradas.

**Correção requerida:** dividir a futura cobertura em matrizes relacionadas: (a) EOF e truncamento; (b) validade UTF-8/BOM/Unicode; (c) gramática lexical e sintática; (d) envelope e dados residuais; (e) limites de recursos e precedência. Cada matriz deve rastrear requisitos anteriores e declarar explicitamente o que está fora do escopo.

**Critério de saída:** matriz de cobertura rastreável para todos os requisitos aplicáveis dos Cadernos 084, 085, 102–106; lacunas remanescentes identificadas e justificadas, sem alegação de exaustividade indevida.

**Estado:** aberto; a lista atual é mínima e expressamente não exaustiva.

### A107-06 — “Registro imutável” de encerramento carece de modelo de eventos e correções (P1)

**Referências:** Caderno 106, seção 5.1, item 9; seção 6; Caderno 105, A105-03 e A105-04.

O Caderno 106 exige “registro imutável do ato de encerramento e de sua autoridade”, mas a seção 6 alerta corretamente que digest, identificador ou caminho não garantem imutabilidade, autenticidade, disponibilidade ou resistência à alteração. A expressão pode ser interpretada como uma propriedade já alcançável sem que o mecanismo tenha sido escolhido.

Além disso, não há regra documental para corrigir erro de registro, revogar autoridade, acrescentar evidência posterior ou reabrir achado sem sobrescrever o evento anterior.

**Correção requerida:** substituir a promessa implícita de imutabilidade por requisito de trilha de eventos append-only, sujeita a mecanismo futuro. Definir eventos de criação, decisão, encerramento, contestação, correção, revogação e reabertura; cada evento referencia o anterior quando aplicável, identifica autor/autoridade, escopo, evidência e motivo. Correções devem acrescentar evento compensatório e preservar o registro anterior. A tecnologia e as garantias permanecem pendentes.

**Critério de saída:** política aprovada define como detectar alteração, atribuir autoria, corrigir sem apagar e preservar disponibilidade; as alegações ficam limitadas às propriedades efetivamente demonstradas.

**Estado:** aberto; a expressão “imutável” não deve ser tratada como garantia implementada.

### A107-07 — Grafo de dependências não define versionamento, ciclos ou semântica das arestas (P1)

**Referências:** Caderno 106, seção 11; Caderno 105, A105-09.

A lista de nós e relações é útil, mas não define identidade estável de cada nó, versão temporal, granularidade ou semântica formal das arestas. Relações como “depende de”, “revoga” e “é afetado por” podem ser registradas em sentidos diferentes. A inclusão simultânea de arestas inversas pode gerar duplicidade ou ciclos artificiais.

Também não há regra para dependências circulares, relações temporárias, múltiplas versões do mesmo artefato, dependência parcial de uma seção, ou remoção de uma relação registrada incorretamente.

**Correção requerida:** definir identificador e versão de nó, escopo da relação, direção canônica, validade temporal, origem da afirmação, evidência e estado de confirmação. Declarar se o grafo admite ciclos e como eles são tratados; definir se “é afetado por” é relação derivada ou aresta armazenada. A busca transitiva deve preservar caminhos e versões, não apenas uma lista final de itens.

**Critério de saída:** modelo versionado com regras de identidade, direção, ciclos, correção e propagação; resultados de impacto reproduzíveis para um snapshot identificado.

**Estado:** aberto; estrutura atual é conceitual, não um modelo formal de grafo.

### A107-08 — Vocabulário de status não define coexistência, precedência e transição (P1)

**Referências:** Caderno 106, seções 2 e 12; Caderno 105, A105-10; Caderno 104, seções 2 e 12.

O Caderno 106 reconhece que as classes não formam uma escala única, mas não especifica como registrar múltiplos estados simultâneos ou mudanças no tempo. “Evidência contraditória” pode coexistir com “demonstrado no escopo” se diferentes fontes sustentam subproposições distintas; “em andamento” pode coexistir com “evidência não localizada”; “não aplicável” pode ser revisto após mudança de escopo.

Sem dimensão, sujeito, escopo, instante e versão, o mesmo rótulo pode descrever tarefa, conhecimento, decisão ou conclusão. A tabela de termos não basta para decidir transições.

**Correção requerida:** cada status deve ser uma afirmação contextualizada: entidade/achado, dimensão, escopo, valor, instante/versão, fonte e responsável. Definir histórico de transições e regras para coexistência. “Demonstrado” e “refutado” devem sempre apontar a proposição exata e o universo examinado; não são estados globais do projeto.

**Critério de saída:** esquema de status permite reconstruir quem atribuiu cada estado, a que proposição e escopo, com qual evidência e em que versão; mudanças não apagam estados anteriores.

**Estado:** aberto; vocabulário candidato, não governança de estados aprovada.

### A107-09 — Cenários T106 não especificam pré-condições e oráculos por camada (P1)

**Referências:** Caderno 106, seção 14; seção 8; Caderno 105, A105-06.

Os T106 são corretamente rotulados como cenários documentais não executados. Contudo, vários resultados esperados ainda dependem de termos vagos, como “bloquear consolidação”, “aplicar estado definido pelo perfil futuro” e “registrar dependências”. O cenário T106-07, por exemplo, não apresenta o par comparativo necessário para demonstrar a distinção entre prefixo aberto e fluxo finalizado com EOF.

**Correção requerida:** ao detalhar cada cenário, declarar pré-condições, entrada/traço exato, camada sob teste, estado inicial, resultado esperado por dimensão, efeitos laterais, diagnóstico, offsets, limites e critério de aprovação. Casos que comparam fragmentação ou EOF devem conter pares ou conjuntos de execuções que diferem somente na variável examinada. Os cenários devem permanecer não executados até haver implementação e artefatos reais.

**Critério de saída:** cada T106 convertido em fixture possui entrada e oráculo completos, com isolamento da variável testada e rastreabilidade ao achado correspondente.

**Estado:** aberto; nenhum T106 é fixture ou teste executado.

### A107-10 — Proveniência do Caderno 106 omite o Caderno 085 na matriz mínima e não fixa snapshot de consulta (P2)

**Referências:** Caderno 106, seções 1 e 3; arquivos dos Cadernos 072, 084, 085, 102–106.

O Caderno 106 declara o Caderno 085 em sua base, descreve sua função no texto, mas a tabela de referências mínimas da seção 3.2 não contém uma linha própria para ele. Isso enfraquece justamente a distinção entre errata 084 e revisão adversarial 085 que o caderno pretende preservar.

A matriz também permite registrar commit ou hash “quando disponível”, mas não exige que uma consulta histórica indique qual branch/ref foi examinada e em que snapshot. O caminho do arquivo no branch padrão pode mudar; uma referência sem ref ou commit pode não reproduzir a mesma versão no futuro.

**Correção requerida:** acrescentar Caderno 085 à matriz com caminho, natureza e relação com o 084; para afirmações históricas materiais, registrar commit/ref e hash de conteúdo quando disponíveis, além da data da consulta. Distinguir hash do blob, SHA do commit e digest calculado sobre conteúdo, sem tratá-los como equivalentes.

**Critério de saída:** toda fonte material possui referência versionada suficiente para recuperar o mesmo conteúdo; a ausência de snapshot é explicitamente marcada como limitação.

**Estado:** aberto; omissão documental identificada, sem inferir erro no conteúdo histórico.

## 4. Matriz de impacto e rastreabilidade

| Achado | Seção do Caderno 106 | Relação com achados anteriores | Situação |
|---|---|---|---|
| A107-01 | 4 | A105-02; A103-02; limites e contadores anteriores | P/C/L/B ainda candidatos |
| A107-02 | 4 e 9 | A105-07; A103-08 | Framing e EOF não separados por completo |
| A107-03 | 4.3 e 12 | A105-02; A105-10 | Tipagem e invariantes pendentes |
| A107-04 | 7 | A105-05; A103-03 | Equivalência não definida |
| A107-05 | 9 | A105-07; A103-08; Cadernos 084–085 | Cobertura incompleta por matrizes |
| A107-06 | 5 e 6 | A105-03; A105-04; A103-10 | Trilha de encerramento sem modelo de eventos |
| A107-07 | 11 | A105-09 | Grafo sem semântica formal |
| A107-08 | 2 e 12 | A105-10; A103-10 | Estados sem coexistência/transição |
| A107-09 | 8 e 14 | A105-06 | Cenários sem oráculos completos |
| A107-10 | 3.2 | A105-01 | Caderno 085 ausente da tabela mínima |

Todos os achados A107 permanecem abertos. A presente revisão não encerra A105 nem A103 e não converte requisitos documentais em decisão normativa.

## 5. Decisões reservadas ao autor

Esta revisão não escolhe pelo autor:
1. semântica final e tipos de P/C/L/B;
2. protocolo de transporte, framing e delimitação de unidade;
3. gramática JSON, regras Unicode, limites e precedência;
4. relação de equivalência observável para determinismo;
5. política de eventos, encerramento, correção e reabertura;
6. modelo formal do grafo de dependências;
7. esquema de estados e regras de coexistência;
8. mecanismo de integridade, autenticidade, retenção e trilha de auditoria;
9. critérios de aprovação, congelamento e encerramento por classe de achado.

Essas decisões devem ser apresentadas em quadro próprio, com alternativas, consequências, evidências necessárias e itens dependentes, antes de qualquer implementação que delas dependa.

## 6. O que foi e o que não foi realizado

**Realizado nesta revisão documental:**
- leitura e comparação do Caderno 106 com os Cadernos 072, 084, 085, 102, 103, 104 e 105 disponíveis no repositório;
- identificação de dez lacunas adicionais, com prioridade, referências e critérios de saída;
- distinção entre falha documental e defeito observado em software;
- registro das decisões que permanecem reservadas ao autor;
- preservação expressa das Fórmulas 001–122 e dos registros anteriores.

**Não realizado:**
- aprovação do autor ou congelamento normativo;
- implementação de qualquer componente;
- criação ou execução de fixtures;
- testes automatizados, fuzzing, benchmark ou comparação diferencial;
- auditoria independente, validação computacional ou validação de segurança;
- encerramento dos achados A103, A105 ou A107;
- alteração das Fórmulas 001–122 ou do contrato matemático LP/Farkas.

## 7. Preservação e próxima etapa

As Fórmulas 001–122 permanecem preservadas, sem renumeração ou substituição. Os Cadernos 001–106 permanecem como histórico documental. O contrato matemático LP/Farkas do Caderno 072 não é modificado por esta revisão.

**Próxima etapa recomendada:** elaborar o Caderno 108 como errata controlada dos achados A107-01 a A107-10, mas somente depois de apresentar um quadro de decisões reservadas ao autor sem preenchê-las por inferência. As correções puramente documentais podem ser propostas; qualquer escolha normativa deve permanecer pendente até manifestação explícita do autor.

**Estado final:** revisão adversarial documental concluída como registro; dez achados identificados e abertos; nenhuma implementação, execução de teste, validação independente ou auditoria realizada.