# Caderno Técnico Experimental 108 — Errata controlada dos achados A107-01 a A107-10

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada, não implementada e não validada computacionalmente  
**Base:** Cadernos 072, 084, 085, 102, 103, 104, 105, 106 e 107  
**Escopo:** responder documentalmente aos dez achados A107-01 a A107-10, explicitar fronteiras e dependências e organizar decisões reservadas ao autor sem escolher alternativas normativas.

## 1. Objetivo, preservação e limites

Este caderno propõe correções documentais controladas para os dez achados do Caderno 107. Não declara que os achados foram resolvidos, não escolhe protocolo, gramática, algoritmo, tecnologia ou política normativa e não converte proposta em decisão aprovada.

Ficam preservados:
- Fórmulas 001–122, sem alteração, substituição ou renumeração;
- Cadernos 001–107 e seus históricos;
- contrato matemático LP/Farkas e a natureza documental proposta do Caderno 072;
- distinção entre proposta documental, decisão explícita do autor, implementação, teste executado, validação e auditoria independente.

A publicação deste arquivo, seu commit, sua leitura ou a ausência de objeção não constituem aprovação. Não se presume reconstrução integral do histórico Git. Nenhum achado A103, A105 ou A107 é encerrado por esta errata.

Não foram executados parser, código, fixtures, testes automatizados, fuzzing, benchmark, comparação diferencial, análise dinâmica, auditoria independente ou validação de segurança. Os requisitos abaixo são propostas documentais.

## 2. E108-01 — Glossário de fronteiras e predicados P/C/L/B (responde A107-01)

### 2.1 Eventos de fronteira candidatos

Para evitar que a palavra “aceito” misture operações distintas, propõe-se que documentos futuros identifiquem separadamente os seguintes eventos conceituais:

| Evento candidato | Significado documental | O que não prova isoladamente |
|---|---|---|
| RECEBIDO | Octetos observados pela camada de entrada identificada | Que foram entregues ao parser ou consumidos |
| ENTREGUE | Octetos disponibilizados à camada seguinte | Que todos foram consumidos ou validados |
| CONSUMIDO | Octetos efetivamente avançados/consumidos pela camada identificada | Que a unidade completa chegou ou foi aceita |
| ACEITO LEXICALMENTE | Prefixo reconhecido segundo regra lexical declarada | Que a sintaxe completa ou semântica foi validada |
| DELIMITADO | Fronteira de unidade reconhecida segundo framing identificado | Que o documento sintático está válido |
| FINALIZADO | Evento de término recebido para o escopo explicitamente declarado | Que outros escopos também terminaram |
| VALIDADO | Verificação concluída para uma camada e perfil identificados | Validação de camadas não examinadas |

Os rótulos são candidatos de vocabulário, não nomes normativos ou estados de implementação. Um perfil futuro deverá declarar camada, unidade de medida, instante, origem do evento e evidência de cada fronteira.

### 2.2 Ficha mínima para cada predicado

Para cada definição futura de P, C, L e B, a documentação deverá registrar:
1. proposição exata avaliada;
2. camada e escopo (transporte, fluxo, unidade, parser, documento ou outra camada declarada);
3. conjunto de octetos/eventos sobre o qual a proposição incide;
4. fonte e qualidade da evidência;
5. instante ou condição de avaliação;
6. unidade de medida e ponto de contagem;
7. limite comparado e sua origem de configuração;
8. resultados possíveis quando a informação é desconhecida, incompleta ou contraditória;
9. relação com os demais predicados;
10. versão do perfil que atribui a semântica.

### 2.3 Limites explícitos

- P permanece predicado candidato de evidência de violação lexical/sintática; não se decide aqui se sua entrada é o prefixo recebido, entregue ou consumido.
- C permanece predicado candidato sobre recebimento integral de unidade delimitada; não se equipara automaticamente a EOF de transporte, fechamento de conexão ou conclusão sintática.
- L permanece predicado candidato de comparação de comprimento total conhecido com um limite aplicável; o limite concreto e sua relação com B dependem de perfil.
- B permanece orçamento candidato do parser; “aceitar” e “processar” não são tratados como sinônimos e o ponto de medição precisa ser declarado.

**Critério de saída:** glossário e ficha por predicado aprovados e versionados, com exemplos de fronteira e relação explícita entre limites.  
**Estado:** glossário proposto; semântica final e aprovação pendentes. A107-01 e A105-02 permanecem abertos.

## 3. E108-02 — Separação entre fim de transporte, fim de unidade e fim de documento (responde A107-02)

Propõem-se três eventos conceituais distintos, sem fixar nomes finais:
- **fim de transporte:** a camada de transporte declara que não haverá mais dados naquele escopo;
- **fim de unidade:** o mecanismo de framing demonstra que uma unidade específica terminou;
- **fim de documento:** a camada sintática declara que o documento definido pelo perfil chegou ao seu término.

Esses eventos podem ocorrer em ordens diferentes ou não corresponder um a um. Um fluxo pode conter várias unidades; uma unidade pode estar completa enquanto o transporte permanece aberto; o transporte pode terminar antes de uma unidade estar completa; e o documento pode ser sintaticamente completo sem que a conexão tenha terminado.

### 3.1 Matriz de cenários documentais necessários

| Cenário | Fim de transporte | Fim de unidade | Fim de documento | Questão que o perfil deve resolver |
|---|---|---|---|---|
| Unidade completa em conexão aberta | Não | Sim | Conforme gramática | Unidade pode ser concluída sem EOF do transporte? |
| Múltiplas unidades no mesmo fluxo | Não necessariamente | Repetido por unidade | Por documento/unidade conforme perfil | Como identificar cada fronteira? |
| Unidade incompleta e transporte encerrado | Sim | Não demonstrado | Não demonstrado | Como classificar truncamento sem confundir escopos? |
| Unidade delimitada e conexão encerrada depois | Sim | Sim | Conforme gramática | EOF posterior altera o resultado da unidade já concluída? |
| Documento sintático completo dentro de unidade ainda aberta | Não necessariamente | Ainda não | Sim, se o perfil permitir | O documento pode ser final antes do envelope? |

### 3.2 Requisitos propostos

- Cada evento de término deve identificar emissor, camada, escopo, posição em octetos, sequência e evidência.
- O evento de uma camada não pode ser promovido automaticamente a evento de outra.
- C=TRUE não pode decorrer apenas de fim de transporte; exige a regra de framing aplicável e evidência de conclusão da unidade.
- O tratamento de múltiplas unidades, bytes residuais, unidades concatenadas e delimitadores ausentes deve ser definido pelo perfil.
- Quando não for possível demonstrar a fronteira exigida, o resultado deve permanecer desconhecido/inconclusivo segundo vocabulário futuro, e não ser presumido.

**Critério de saída:** perfil de framing aprovado, com escopos, eventos, múltiplas unidades, EOF e oráculos identificados.  
**Estado:** separação conceitual proposta; protocolo e framing não escolhidos. A107-02, A105-07 e A103-08 permanecem abertos.

## 4. E108-03 — Modelo de dados candidato para os quatro domínios (responde A107-03)

Propõe-se que os quatro domínios sejam armazenados como campos conceitualmente independentes. O exemplo abaixo é estrutura explicativa, não esquema JSON final nem contrato de implementação:

```text
AVALIACAO
  proposicao:
    valor: TRUE | FALSE | UNKNOWN | INDETERMINADO
    enunciado:
    escopo:
    perfil_versao:
  aplicabilidade:
    valor: APLICAVEL | NAO_APLICAVEL | INDETERMINADA
    justificativa:
  evidencia:
    conjunto_consultado:
    estado: PRESENTE | AUSENTE_NO_ESCOPO | CONTRADITORIA | INSUFICIENTE
    referencias:
    limitacoes:
  operacao:
    estado: NAO_INICIADO | EM_ANDAMENTO | AGUARDANDO | CONCLUIDO | INTERROMPIDO
    instante_ou_versao:
```

Os nomes e valores acima são rótulos candidatos. A estrutura não estabelece que todo registro deva conter todos os campos nem que o estado operacional determine o valor da proposição.

### 4.1 Regras de consistência propostas para avaliação

1. Um valor TRUE ou FALSE deve apontar para uma proposição e um escopo delimitados.
2. A evidência deve identificar se descreve fonte individual ou conjunto de fontes; contradições entre fontes não podem ser apagadas por agregação silenciosa.
3. Ausência de evidência no conjunto consultado não autoriza concluir que o fenômeno não existe.
4. NÃO APLICÁVEL exige justificativa e escopo; não equivale a TRUE, FALSE ou requisito satisfeito.
5. CONCLUÍDO descreve o estado de uma atividade, não o sucesso da proposição avaliada.
6. EM ANDAMENTO pode coexistir com evidência ainda não apresentada; essa coexistência deve permanecer explícita.
7. Estados derivados devem possuir regra declarada e rastreável; não podem ser obtidos por conversão automática entre domínios.
8. Múltiplas fontes podem ter avaliações individuais diferentes; o estado agregado deve preservar a divergência e seu método de composição.

### 4.2 Matriz de exemplos para futura decisão

| Caso | Proposição | Aplicabilidade | Evidência | Operação | Tratamento documental candidato |
|---|---|---|---|---|---|
| A | TRUE | Aplicável | Suficiente no escopo | Concluído | Compatível, sujeito à regra de evidência aprovada |
| B | UNKNOWN | Aplicável | Não apresentada | Em andamento | Não inferir FALSE |
| C | Não avaliada | Não aplicável | Não exigida no escopo | Concluído | Exigir justificativa de não aplicabilidade |
| D | UNKNOWN | Aplicável | Contraditória | Interrompido | Preservar fontes conflitantes e motivo da interrupção |
| E | TRUE | Aplicável | Ausente | Concluído | Combinação inconsistente a bloquear ou reclassificar segundo regra futura |

Esta matriz é material para discussão; não aprova uma álgebra, enumeração ou política de validação.

**Critério de saída:** modelo tipado, matriz exaustiva de combinações relevantes e regras de validação aprovadas pelo autor.  
**Estado:** estrutura candidata; tipos finais e regras de combinação pendentes. A107-03 permanece aberto.

## 5. E108-04 — Definição da equivalência observável para determinismo (responde A107-04)

Qualquer futura alegação de determinismo deverá declarar o que é comparado. Propõe-se uma ficha de equivalência com:
- escopo da comparação: unidade, sessão, fluxo ou execução;
- identidade do traço lógico e versão do perfil;
- campos que devem ser exatamente iguais;
- campos que podem ser normalizados, com regra explícita;
- campos não determinísticos permitidos e justificativa;
- metadados excluídos da comparação e razão da exclusão;
- tratamento de ordem, duplicatas, atrasos, reinício e falhas;
- resultado quando o traço lógico não puder ser reconstruído.

Campos candidatos a comparação incluem decisão de aceitação/rejeição, estado terminal, classe de diagnóstico, offset em octetos, contadores, efeitos laterais e sequência lógica de eventos. A lista não declara que todos devam ser iguais: isso depende da semântica e do perfil escolhidos.

**Regra de cautela:** igualdade do conjunto de eventos não prova igualdade de traço lógico; igualdade de um subconjunto de saídas não prova equivalência global. A expressão “resultado observável equivalente” não deverá ser usada sem relação de equivalência versionada.

**Critério de saída:** relação de equivalência aprovada e fixtures comparativos capazes de testar os campos obrigatórios, normalizados e permitidos.  
**Estado:** ficha proposta; nenhuma alegação de determinismo demonstrada. A107-04 e A105-05 permanecem abertos.

## 6. E108-05 — Matrizes separadas de cobertura para EOF, Unicode, gramática e recursos (responde A107-05)

A matriz de EOF do Caderno 106 permanece útil, mas não deve ser tratada como matriz completa do parser. Propõe-se separar a cobertura em famílias relacionadas:

| Matriz | Cobertura mínima a especificar | Exemplos de fronteira |
|---|---|---|
| A. EOF e truncamento | Prefixos incompletos, fim de transporte, fim de unidade e término sintático | EOF em string, escape, literal, número, objeto e array |
| B. UTF-8, BOM e Unicode | Codificação válida/inválida, sequência incompleta, BOM, escapes e pares substitutos | UTF-8 inválido completo versus prefixo multibyte incompleto; surrogate isolado/par |
| C. Gramática lexical e sintática | Tokens, separadores, raiz, objetos, arrays e regras de membros | Número malformado, literal parcial, vírgula final, chave duplicada conforme política |
| D. Envelope e dados residuais | Framing, múltiplas unidades e conteúdo após raiz/documento | Bytes residuais, documentos concatenados, delimitador ausente |
| E. Recursos e precedência | Limites de bytes, profundidade, tokens, memória, tempo e ordem de diagnóstico | Limite excedido antes/depois de erro sintático demonstrável |

Cada linha futura deverá apontar para requisito de origem, camada, perfil, entrada, resultado esperado e situação de execução. A cobertura deve declarar exclusões e lacunas; “matriz mínima” não significa exaustividade.

**Critério de saída:** matrizes rastreáveis que cubram os requisitos aplicáveis dos Cadernos 084, 085 e 102–107, com exclusões justificadas e sem alegação de completude não demonstrada.  
**Estado:** taxonomia de cobertura proposta; gramática, políticas e oráculos pendentes. A107-05 e A103-08 permanecem abertos.

## 7. E108-06 — Trilha de eventos para decisão, correção e reabertura (responde A107-06)

Para evitar que “imutável” seja interpretado como garantia já existente, propõe-se a expressão provisória **trilha histórica de eventos com preservação de versões**, sujeita a mecanismo e política futuros.

Eventos documentais candidatos:
1. criação de registro;
2. apresentação de evidência;
3. decisão ou alteração de decisão;
4. encerramento autorizado, caso venha a ser habilitado;
5. contestação;
6. correção de erro material;
7. revogação de evidência, decisão ou autoridade;
8. reabertura;
9. substituição de perfil ou versão;
10. arquivamento ou indisponibilidade, quando aplicável.

Cada evento deverá declarar identificador, tipo, entidade afetada, versão anterior e nova quando houver, autor/autoridade, instante e incerteza temporal, motivo, evidências, escopo e relação com eventos anteriores. Correção deverá acrescentar registro que explique a correção, sem apagar silenciosamente o evento original.

Essa proposta não garante que os eventos sejam append-only, autênticos ou resistentes à adulteração. Tais propriedades dependem de modelo de ameaças, tecnologia, controles e evidência. A revogação de autoridade deve ser tratada como evento próprio, sem invalidar automaticamente tudo que a autoridade fez no passado: o alcance temporal e normativo depende de decisão explícita.

**Critério de saída:** política aprovada de eventos, correção, atribuição, reabertura, retenção e detecção de alteração, com garantias limitadas ao que for demonstrado.  
**Estado:** modelo documental candidato; mecanismo e política não escolhidos. A107-06 e A105-03 permanecem abertos.

## 8. E108-07 — Identidade, versionamento e semântica do grafo de dependências (responde A107-07)

Cada nó candidato deverá possuir identificador estável, tipo, versão ou snapshot, escopo, origem e estado de confirmação. Exemplos de tipos: artefato, versão, perfil, execução, evidência, decisão, requisito, fixture, teste, achado e conclusão derivada.

Cada relação deverá declarar:
- tipo e direção canônica;
- nó de origem e nó de destino, com versões específicas;
- escopo (arquivo, seção, requisito, execução ou outro);
- período de validade ou instante de registro, quando relevante;
- fonte da afirmação e evidência;
- estado: proposta, confirmada, contestada, revogada ou indeterminada;
- justificativa e responsável pelo registro.

### 8.1 Regras candidatas

1. Relações inversas não devem ser armazenadas como duplicatas se puderem ser derivadas sem perda de informação.
2. “É afetado por” pode ser uma relação derivada de caminhos de dependência; se for armazenada, sua origem e regra de atualização devem ser declaradas.
3. Ciclos não devem ser automaticamente tratados como erro: a política deve definir quais tipos de ciclo são permitidos, inválidos ou inconclusivos.
4. Alterar uma aresta exige novo evento/versionamento, preservando a afirmação anterior e seu motivo de correção.
5. A análise transitiva deve preservar o caminho, as versões e as relações que justificam cada impacto.
6. Resultado de busca de impacto deve identificar o snapshot do grafo e limitações de completude.
7. A ausência de caminho conhecido não prova ausência de dependência no mundo; indica apenas que nenhuma relação foi localizada no snapshot e escopo pesquisados.

**Critério de saída:** modelo de grafo versionado, com semântica de arestas, identidade, ciclos, correção e algoritmo de impacto aprovados e reproduzíveis.  
**Estado:** regras candidatas; esquema e algoritmo pendentes. A107-07 e A105-09 permanecem abertos.

## 9. E108-08 — Registro contextual e temporal dos estados (responde A107-08)

Propõe-se que cada atribuição de status seja tratada como afirmação contextualizada, contendo no mínimo:
- entidade ou achado ao qual se refere;
- dimensão (trabalho, decisão, evidência, implementação, teste, validação ou outra);
- proposição e escopo exatos, quando aplicável;
- rótulo atribuído e definição versionada;
- instante, fuso e incerteza, quando conhecidos;
- responsável pela atribuição e autoridade, se aplicável;
- fontes e evidências consultadas;
- justificativa, limitações e relação com status anteriores.

### 9.1 Coexistência e transição

Estados de dimensões diferentes podem coexistir sem contradição. Exemplo: uma atividade pode estar EM ANDAMENTO enquanto a evidência permanece NÃO APRESENTADA. Já estados contraditórios dentro da mesma dimensão e do mesmo escopo exigem resolução, preservação da divergência ou estado inconclusivo conforme política futura.

Uma mudança de escopo pode alterar a aplicabilidade sem tornar falso o registro anterior: o novo estado deve ser vinculado ao novo escopo e à versão correspondente. DEMONSTRADO NO ESCOPO e REFUTADO NO ESCOPO devem sempre identificar proposição, universo, período e evidência; não são estados globais do projeto.

Não se define aqui uma máquina de estados nem ordem de precedência. A coexistência, transições válidas, reabertura e autoridade devem ser aprovadas por classe.

**Critério de saída:** esquema contextual/temporal e regras de coexistência e transição aprovadas, com histórico recuperável e sem sobrescrita de atribuições anteriores.  
**Estado:** proposta de registro; governança de estados pendente. A107-08 e A105-10 permanecem abertos.

## 10. E108-09 — Especificação documental dos cenários T106 (responde A107-09)

Os cenários T106-01 a T106-10 permanecem “cenários de aceitação a detalhar — não executados”. O Caderno 108 não os converte em fixtures nem afirma que há oráculos completos.

Para detalhamento futuro, cada cenário deverá conter:
1. pré-condições e escopo;
2. requisito e achado cobertos;
3. perfil, versão e configuração;
4. entrada exata em octetos ou sequência exata de eventos;
5. estado inicial e ambiente;
6. camada sob teste e fronteiras observadas;
7. variável isolada e grupo de comparação, quando houver;
8. resultado esperado por domínio e camada;
9. diagnóstico, offset e unidade;
10. contadores e efeitos laterais;
11. limites e precedência relevantes;
12. critério binário de aprovação/reprovação;
13. resultado real, data, ambiente e artefato de execução após execução.

Para EOF e fragmentação, os casos comparativos deverão manter idênticos os octetos finais e variar apenas a segmentação ou o evento de término que se pretende examinar. Para framing, devem incluir fluxos com uma e múltiplas unidades. Para estados e dependências, devem preservar snapshots e versões identificáveis.

**Critério de saída:** cada cenário convertido possui entrada, pré-condições e oráculo completos; só será chamado fixture após preservação do artefato e teste executado após registro de execução real.  
**Estado:** detalhamento proposto; nenhum T106 executado ou aprovado. A107-09 e A105-06 permanecem abertos.

## 11. E108-10 — Proveniência versionada e distinção entre identificadores criptográficos (responde A107-10)

A matriz de proveniência deverá incluir linha própria para o Caderno 085, distinguindo-o do Caderno 084:

| Documento | Caminho identificado | Natureza documental | Relação |
|---|---|---|---|
| 072 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_072_ERRATA_CONTROLADA_CONTRATO_LP_FARKAS.md | Errata proposta do contrato LP/Farkas | Base matemática documental |
| 084 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_084_ERRATA_CONTROLADA_CORRECAO_ACHADOS_083.md | Errata proposta | Examinada pelo Caderno 085 |
| 085 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_085_REVISAO_ADVERSARIAL_CADERNO_084.md | Revisão adversarial documental | Examina o Caderno 084 |
| 102 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_102_ERRATA_CONTROLADA_ACHADOS_101.md | Errata proposta | Base para revisão 103 |
| 103 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_103_REVISAO_ADVERSARIAL_CADERNO_102.md | Revisão adversarial documental | Examina o Caderno 102 |
| 104 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_104_ERRATA_CONTROLADA_ACHADOS_103.md | Errata proposta | Responde A103 |
| 105 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_105_REVISAO_ADVERSARIAL_CADERNO_104.md | Revisão adversarial documental | Examina o Caderno 104 |
| 106 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_106_ERRATA_CONTROLADA_ACHADOS_105.md | Errata proposta | Responde A105 |
| 107 | 04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_107_REVISAO_ADVERSARIAL_CADERNO_106.md | Revisão adversarial documental | Examina o Caderno 106 |

Para cada afirmação histórica material, propõe-se registrar quando disponível: branch/ref consultado, commit completo, caminho, título, seção, SHA do blob/arquivo retornado pela plataforma, digest de conteúdo se calculado por método declarado e data da consulta. Esses identificadores não são intercambiáveis:

- SHA de commit identifica um objeto commit no sistema Git;
- SHA de blob identifica conteúdo armazenado no modelo de objetos Git;
- digest calculado sobre bytes identifica o conteúdo segundo algoritmo declarado;
- URL de branch pode apontar para conteúdo que muda com commits posteriores.

Um hash não prova autoria, data de criação, autenticidade do emissor, completude histórica ou disponibilidade futura. Se snapshot ou hash não estiver disponível, registrar a limitação em vez de inventar valor.

**Critério de saída:** cada fonte material é recuperável em versão identificada ou possui limitação explícita; natureza documental e relação entre 084/085 permanecem claras.  
**Estado:** matriz ampliada proposta; inventário integral e recuperação de todo o histórico Git continuam pendentes. A107-10 e A105-01 permanecem abertos.

## 12. Quadro de decisões reservadas ao autor

O quadro abaixo organiza as escolhas sem preenchê-las por inferência. A coluna de decisão permanece deliberadamente em aberto.

| ID | Tema | Alternativas/questões a decidir | Consequência da decisão | Estado da decisão |
|---|---|---|---|---|
| D108-01 | P/C/L/B | Camada, evento de referência, unidade, ponto de medição, semântica de UNKNOWN | Afeta parser, framing, limites e diagnósticos | RESERVADA AO AUTOR |
| D108-02 | Framing | Uma unidade por fluxo ou múltiplas; delimitadores; evento de fim de unidade | Afeta C, EOF, concatenação e replay | RESERVADA AO AUTOR |
| D108-03 | Tipos e combinações | Enumerações, invariantes, combinações proibidas e estados derivados | Afeta modelo de dados e validação | RESERVADA AO AUTOR |
| D108-04 | Equivalência | Campos iguais, normalizados, variáveis e escopo da comparação | Afeta alegações e testes de determinismo | RESERVADA AO AUTOR |
| D108-05 | Cobertura | Matrizes obrigatórias, exclusões e prioridade de casos | Afeta suficiência dos testes futuros | RESERVADA AO AUTOR |
| D108-06 | Trilha histórica | Eventos, correção, autoridade, reabertura e garantias | Afeta proveniência e encerramento | RESERVADA AO AUTOR |
| D108-07 | Dependências | Identidade, direção, ciclos, temporalidade e propagação | Afeta análise de impacto e revogação | RESERVADA AO AUTOR |
| D108-08 | Estados | Coexistência, transições, precedência e reabertura | Afeta governança de achados | RESERVADA AO AUTOR |
| D108-09 | Cenários | Oráculos, entradas, comparação e critério de aprovação | Afeta conversão em fixtures | RESERVADA AO AUTOR |
| D108-10 | Proveniência | Snapshot, identificadores, retenção e evidência de aquisição | Afeta reprodução histórica | RESERVADA AO AUTOR |

Este quadro não solicita uma resposta imediata nem autoriza que o apoio técnico escolha qualquer alternativa. Decisões podem ser tomadas individualmente, em conjunto ou permanecer pendentes.

## 13. Matriz de correspondência

| Achado A107 | Resposta neste caderno | Resultado documental |
|---|---|---|
| A107-01 | Seção 2 | Fronteiras e ficha P/C/L/B propostas; semântica final pendente |
| A107-02 | Seção 3 | Eventos de término separados; framing pendente |
| A107-03 | Seção 4 | Modelo de dados candidato; tipos e combinações pendentes |
| A107-04 | Seção 5 | Ficha de equivalência proposta; relação formal pendente |
| A107-05 | Seção 6 | Matrizes de cobertura separadas; oráculos pendentes |
| A107-06 | Seção 7 | Trilha de eventos proposta; mecanismo e política pendentes |
| A107-07 | Seção 8 | Regras candidatas de grafo; modelo formal pendente |
| A107-08 | Seção 9 | Registro contextual/temporal proposto; transições pendentes |
| A107-09 | Seção 10 | Requisitos para T106 detalhados; não executados |
| A107-10 | Seção 11 | Caderno 085 incluído; inventário integral pendente |

Nenhum achado A107 é encerrado por esta errata. Os achados A105 e A103 permanecem abertos conforme os registros anteriores. A presente proposta não encerra retroativamente nenhum item.

## 14. Cenários de aceitação a detalhar — não executados

| ID | Cenário | Resultado documental esperado |
|---|---|---|
| T108-01 | Bytes recebidos, entregues e consumidos divergem | Fronteiras e contadores identificados separadamente |
| T108-02 | EOF de transporte sem delimitação de unidade | Não inferir unidade completa |
| T108-03 | Uma unidade completa em fluxo ainda aberto | Distinguir fim de unidade de fim de transporte |
| T108-04 | TRUE associado a evidência ausente ou contraditória | Detectar combinação não autorizada pela matriz futura |
| T108-05 | Execuções com campos observáveis diferentes | Aplicar somente relação de equivalência aprovada |
| T108-06 | Sequência UTF-8 incompleta versus inválida completa | Classificar conforme matriz de codificação aprovada |
| T108-07 | Correção de decisão anterior | Preservar evento original e acrescentar correção rastreável |
| T108-08 | Grafo com versões distintas e ciclo | Aplicar regra de identidade e ciclo do modelo aprovado |
| T108-09 | Status simultâneos em dimensões diferentes | Preservar coexistência sem colapsar dimensões |
| T108-10 | Fonte consultada em branch mutável sem snapshot | Registrar limitação de reprodução histórica |

Todos os T108 são cenários documentais propostos; não são fixtures, testes executados ou resultados aprovados.

## 15. Estado real e conclusão

**Realizado documentalmente:** resposta estruturada aos dez achados A107; glossário de fronteiras; separação entre três escopos de término; modelo candidato de quatro domínios; ficha de equivalência observável; matrizes de cobertura; proposta de trilha de eventos; regras candidatas para grafo e estados; ampliação da proveniência; quadro de decisões reservadas ao autor; dez novos cenários não executados.

**Não realizado:** aprovação do autor; congelamento normativo; escolha de protocolo, framing, gramática, algoritmo ou tecnologia; implementação; fixtures executáveis; testes; fuzzing; benchmark; comparação diferencial; auditoria independente; validação computacional ou de segurança; encerramento de achados anteriores.

**Conclusão:** o Caderno 108 organiza respostas e reduz ambiguidades documentais, mas não torna a arquitetura pronta para implementação. Os achados A107 permanecem abertos até critérios aprovados e evidências adequadas. A107 não encerra A105 ou A103. Fórmulas 001–122, Cadernos 001–107 e o contrato matemático LP/Farkas permanecem preservados.

**Próxima etapa recomendada:** revisão adversarial do próprio Caderno 108 (Caderno 109), seguida de atualização do quadro de decisões reservadas ao autor. Não iniciar implementação antes de resolver as dependências normativas que a condicionam.