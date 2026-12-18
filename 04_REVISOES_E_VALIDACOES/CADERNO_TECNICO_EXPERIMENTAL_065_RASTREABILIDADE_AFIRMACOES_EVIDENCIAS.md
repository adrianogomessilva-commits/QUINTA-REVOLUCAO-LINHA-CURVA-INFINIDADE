# Caderno Técnico Experimental 065 — Rastreabilidade entre afirmações, hipóteses, demonstrações, testes e evidências

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio técnico:** GPT-6 — pesquisa, organização, formalização e análise  
**Natureza:** protocolo documental de governança científica e rastreabilidade  
**Continuidade:** Cadernos 063–064  
**Estado:** especificação metodológica; não representa auditoria integral nem validação científica do projeto.

## 1. Objetivo

Definir uma trilha verificável entre cada afirmação relevante do projeto e os elementos que a sustentam: definição, hipótese, demonstração, dado, cálculo, código, teste, revisão e conclusão. O propósito é impedir que uma hipótese seja apresentada como resultado, que um teste local seja generalizado ou que uma conclusão sobreviva depois que sua evidência de suporte deixa de existir.

O caderno organiza o conhecimento sem substituir a investigação matemática, experimental ou científica. Ele também permite identificar lacunas e priorizar o próximo trabalho.

## 2. Princípios obrigatórios

1. Toda afirmação técnica relevante deve ter identificador estável, escopo e estado.
2. Toda afirmação deve apontar para suas premissas e evidências, ou declarar explicitamente que ainda não possui suporte.
3. Uma evidência só sustenta a conclusão dentro de seu domínio, condições e versão.
4. Demonstração matemática, simulação, observação empírica, revisão bibliográfica e opinião não são categorias intercambiáveis.
5. Evidência contraditória deve permanecer visível e ligada à afirmação correspondente.
6. Uma mudança em premissa, definição, dado, código ou método exige análise de impacto sobre as conclusões dependentes.
7. Ausência de evidência não é evidência de ausência; ausência de teste não é aprovação.
8. A confiança não deve ser somada ou convertida em percentual sem modelo de incerteza e justificativa explícitos.
9. O registro deve permitir que outra pessoa reconstrua o caminho da afirmação até a fonte ou execução.
10. O histórico deve ser cumulativo: correções criam nova versão e preservam a anterior.

## 3. Unidade de rastreabilidade

Cada afirmação recebe um identificador persistente e uma ficha com:

- ID e versão da afirmação;
- enunciado literal, sem ambiguidade;
- tipo: definição, hipótese, lema, teorema, conjectura, resultado computacional, resultado empírico, interpretação ou recomendação;
- domínio e escopo de validade;
- premissas e condições necessárias;
- variáveis, unidades, população, escala e janela temporal, quando aplicável;
- método de obtenção;
- evidências vinculadas, com referências estáveis;
- evidências contrárias ou limitações conhecidas;
- testes e resultados associados;
- dependências de outras afirmações;
- responsável pela formulação e revisão;
- estado atual, data e histórico de alterações.

Uma afirmação composta deve ser dividida em afirmações menores quando seus componentes tiverem tipos, evidências ou condições de validade diferentes.

## 4. Tipos de afirmação e evidência

### 4.1 Tipos de afirmação

- **DEF — Definição:** fixa o significado operacional de um termo ou objeto.
- **HYP — Hipótese:** premissa assumida para investigação ou demonstração.
- **CONJ — Conjectura:** proposição ainda sem demonstração suficiente.
- **LEM — Lema:** resultado auxiliar demonstrado sob hipóteses indicadas.
- **THM — Teorema/proposição:** resultado matemático demonstrado no escopo declarado.
- **COMP — Resultado computacional:** saída de execução identificada por código, entrada e ambiente.
- **EMP — Resultado empírico:** conclusão derivada de observações/dados com método documentado.
- **INT — Interpretação:** leitura conceitual de resultados, sem ser automaticamente consequência lógica.
- **REC — Recomendação:** decisão prática apoiada por critérios e evidências identificados.

### 4.2 Tipos de evidência

- **E-ANA:** derivação ou demonstração analítica verificável.
- **E-EXA:** enumeração exata de domínio finito, com prova de completude da enumeração.
- **E-COM:** execução computacional reproduzível, com código, entrada, versão, ambiente e saída.
- **E-EMP:** dados observacionais ou experimentais, com origem, método, qualidade e limitações.
- **E-REV:** revisão bibliográfica/documental, com estratégia de busca e fontes.
- **E-IND:** reprodução ou revisão independente, cuja independência é descrita.
- **E-ARG:** argumento conceitual ou justificativa ainda não formalizada.
- **E-NUL:** evidência nula/inconclusiva ou resultado que não sustenta a hipótese; deve ser preservada como tal.

Uma mesma afirmação pode exigir mais de um tipo de evidência. Nenhum tipo recebe superioridade automática fora da pergunta que está sendo respondida.

## 5. Estados de maturidade

Usar estados descritivos, sem convertê-los em nota ou percentual:

- **DRAFT:** enunciado em elaboração.
- **SPECIFIED:** definição, domínio e condições explicitados.
- **SUPPORTED-CONDITIONALLY:** suporte existente apenas sob hipóteses declaradas.
- **PROVED-IN-SCOPE:** demonstração válida dentro do escopo formal.
- **TESTED-IN-SCOPE:** testes executados e registrados dentro do escopo.
- **EMPIRICALLY-SUPPORTED:** evidência empírica sustenta a afirmação na população/contexto observado.
- **INDEPENDENTLY-REPRODUCED:** reprodução independente documentada.
- **CONTRADICTED:** existe contraexemplo ou evidência incompatível com a versão atual.
- **REVISED:** versão anterior substituída por revisão explícita.
- **INDETERMINATE:** evidência insuficiente ou conflitante.
- **RETIRED:** afirmação retirada, preservada no histórico com motivo.

Estados podem coexistir em dimensões diferentes: por exemplo, uma proposição pode estar PROVED-IN-SCOPE matematicamente e ainda não ter sido TESTED-IN-SCOPE em software. O estado deve sempre identificar a dimensão.

## 6. Relações de rastreabilidade

Registrar relações tipadas:

- **SUPPORTS:** evidência apoia afirmação;
- **CONTRADICTS:** evidência contradiz afirmação;
- **DERIVES-FROM:** afirmação deriva de premissas/afirmações;
- **REQUIRES:** afirmação depende de condição ou hipótese;
- **TESTS:** caso de teste examina requisito/afirmação;
- **IMPLEMENTS:** código implementa especificação;
- **REPRODUCES:** execução reproduz resultado anterior;
- **SUPERSEDES:** nova versão substitui formalmente uma anterior;
- **BOUNDS:** evidência limita o escopo de uma afirmação;
- **INTERPRETS:** interpretação descreve, mas não prova, um resultado.

Não usar uma relação genérica “validado por” quando o tipo exato da relação é conhecido.

## 7. Matriz mínima de rastreabilidade

| Afirmação | Premissas | Método | Evidência | Testes | Estado | Limitação |
|---|---|---|---|---|---|---|
| ID-A | IDs-H | analítico/empírico/computacional | IDs-E | IDs-T | estado dimensional | escopo |
| ID-B | IDs-H | método identificado | pendente | pendente | DRAFT/SPECIFIED | não avaliado |

A matriz deve permitir percorrer os dois sentidos: da afirmação até sua evidência e de cada evidência até todas as afirmações que ela suporta ou contradiz.

## 8. Grafo de dependências e impacto

Representar afirmações, hipóteses, definições, dados, códigos e testes como nós; relações tipadas como arestas. Antes de alterar um nó, identificar todos os descendentes dependentes.

Procedimento de impacto:
1. identificar o item alterado e sua versão anterior;
2. listar relações REQUIRES, DERIVES-FROM, IMPLEMENTS e TESTS afetadas;
3. marcar conclusões dependentes como “revisão necessária”;
4. reexecutar testes aplicáveis ou justificar por que não se aplicam;
5. registrar conclusões que perderam suporte;
6. publicar a nova versão sem apagar a trilha anterior.

Uma correção local não deve atualizar automaticamente todas as conclusões dependentes como aprovadas.

## 9. Protocolo de conflito entre evidências

Quando evidências discordarem:
1. confirmar que se referem ao mesmo objeto, população, escala, janela, unidade e definição;
2. verificar versões, qualidade, precisão e dependências;
3. distinguir contradição lógica de diferença de domínio;
4. verificar independência real entre fontes e implementações;
5. tentar reproduzir ambas as rotas;
6. preservar resultados divergentes e suas condições;
7. reduzir o escopo da afirmação ou classificá-la como INDETERMINATE até resolução.

Não escolher a evidência mais conveniente, mais recente ou numericamente maior sem critério justificado.

## 10. Exemplo aplicado aos Cadernos 057–064

- **Afirmação:** um par primal-dual viável com objetivos iguais certifica ótimo para a instância LP na forma e hipóteses especificadas.
- **Tipo:** THM/resultado matemático.
- **Premissas:** primal e dual correspondentes, viabilidade, convenção de sinais e forma padrão corretamente declaradas.
- **Evidência:** demonstração de dualidade fraca e igualdade dos limites, registrada no Caderno 057.
- **Teste:** fixture racional correspondente, especificada nos Cadernos 058–059.
- **Implementação:** verificador racional futuro, ainda não implementado segundo o estado documental dos Cadernos 058–063.
- **Estado correto:** resultado matemático demonstrado no escopo; conformidade computacional ainda não testada.
- **Limitação:** a demonstração não prova que um futuro parser ou programa implementará corretamente o contrato.

Este exemplo mostra por que “teorema demonstrado” e “software validado” devem permanecer separados.

## 11. Relação com o Caderno 064

O Caderno 064 define como gerar casos, medir cobertura, procurar contraexemplos e registrar regressões. O Caderno 065 define como ligar cada caso e resultado à afirmação que ele testa, às premissas que utiliza e às conclusões que pode sustentar.

Um teste PASS só atualiza o estado da afirmação dentro do escopo do teste. Um FAIL deve gerar relação CONTRADICTS ou apontar defeito de implementação/especificação, após triagem. BLOCKED e INDETERMINATE não elevam maturidade.

## 12. Aplicação às Fórmulas 001–122

A rastreabilidade das fórmulas deve ocorrer sem reconstrução inventada:
- preservar a expressão original e sua versão;
- associar glossário, domínio, condições e exemplos recuperados;
- identificar se a expressão é definição, hipótese, conjectura ou resultado demonstrado;
- ligar comparações científicas e fontes sem tratá-las como prova de equivalência;
- registrar quais fórmulas possuem demonstração, teste sintético, dado empírico ou apenas descrição;
- deixar como pendente qualquer informação histórica não recuperada do original.

Não declarar a sequência inteira validada porque alguns resultados locais foram demonstrados ou testados.

## 13. Indicadores de qualidade documental

Podem ser apresentados como contagens auditáveis, desde que os denominadores sejam publicados:
- afirmações com ID e versão;
- afirmações com premissas explícitas;
- afirmações com evidência vinculada;
- afirmações com evidência contraditória registrada;
- testes ligados a requisitos;
- resultados com execução reproduzível;
- dependências impactadas por revisão;
- itens indeterminados ou sem evidência.

Não condensar esses indicadores em um “índice de confiança” sem definição matemática, validação e análise de sensibilidade. Contagem documental não equivale à qualidade científica.

## 14. Critérios de aceitação

Uma ficha de rastreabilidade é considerada completa quando:
- o enunciado é inequívoco e versionado;
- tipo e escopo estão definidos;
- premissas e dependências estão identificadas;
- evidências têm referência recuperável e relação tipada;
- resultados contrários e limitações estão registrados;
- testes apontam para requisitos e versões;
- mudanças têm histórico e análise de impacto;
- o estado não excede o que a evidência permite concluir.

A completude da ficha não garante que a afirmação seja verdadeira; garante apenas que sua situação esteja documentada de forma rastreável.

## 15. Limitações e riscos

O protocolo depende de disciplina de registro. Identificadores podem ser aplicados incorretamente; fontes podem ser inacessíveis; relações de dependência podem ser omitidas; e uma evidência formalmente bem documentada pode estar errada. Revisão independente, contraexemplos e atualização contínua continuam necessários.

Este documento não executa auditoria retroativa completa das Fórmulas 001–122 nem dos Cadernos 001–064. A construção dessa matriz deve ser gradual e baseada nos documentos originais disponíveis.

## 16. Estado final e integridade

**Estado:** protocolo metodológico documental. Nenhuma matriz integral de rastreabilidade foi preenchida, nenhum grafo completo foi construído e nenhuma auditoria geral foi concluída neste caderno.

Nenhuma fórmula principal nova foi criada. Fórmulas 001–122 e Cadernos 001–064 permanecem preservados. O Caderno 065 não converte especificações em resultados experimentais nem declara validação geral do projeto.

**Próxima etapa recomendada:** aplicar o protocolo a um conjunto pequeno e crítico — começando pelos contratos LP primal-dual/Farkas dos Cadernos 057–063 — e preencher fichas rastreáveis antes de ampliar para toda a sequência histórica.
