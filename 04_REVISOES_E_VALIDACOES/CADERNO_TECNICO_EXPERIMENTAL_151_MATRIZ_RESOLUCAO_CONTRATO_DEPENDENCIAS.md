# Caderno Técnico Experimental 151 — Matriz de resolução e contrato integrado de dependências

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** consolidação documental e proposta de contrato integrado; não aprovada  
**Base primária:** Caderno 150, recuperado do repositório  
**Blob SHA da base:** `a4e16e3dfd35dc9344ef735eb4647ea0d0609512`  
**Escopo:** A150-01 a A150-28; dependências entre identidade, relações, taxonomia, condições, tempo, execução e resultados derivados  
**Estado:** N2 — proposta documental em revisão; decisões normativas reservadas ao autor

## 1. Finalidade

Este caderno transforma os achados adversariais A150-01 a A150-28 em uma matriz de resolução e em um contrato integrado de dependências. O objetivo é impedir que correções isoladas sejam tratadas como suficientes quando seus pressupostos dependem de outros componentes.

A proposta organiza:
- dependências semânticas e de dados entre os achados;
- ordem recomendada de resolução;
- contrato mínimo de versões e proveniência;
- regras de invalidação e reavaliação de resultados derivados;
- estados de consistência, validade e suficiência;
- separação entre decisão do autor, especificação documental e evidência operacional.

Este documento não implementa o contrato. Não escolhe as alternativas normativas que pertencem ao autor.

## 2. Base, escopo e limites

O Caderno 150 foi recuperado de `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_150_REVISAO_ADVERSARIAL_CORRECOES_BLOCO_A.md`, com 29.897 caracteres e blob SHA `a4e16e3dfd35dc9344ef735eb4647ea0d0609512`.

A matriz considera os 28 achados do Caderno 150 e suas cinco interações críticas. Não afirma ter examinado todos os demais cadernos, fórmulas, arquivos ou o código do repositório.

**Limites factuais desta etapa:**
- nenhum código de implementação foi criado, alterado ou inspecionado;
- nenhum fixture foi criado;
- nenhum teste, simulação, benchmark ou experimento foi executado;
- não há resultados operacionais observados;
- não houve auditoria independente externa;
- as estruturas e regras são propostas documentais sujeitas à avaliação do autor.

## 3. Vocabulário de dependências

Para evitar que a palavra “dependência” tenha sentidos misturados, esta proposta distingue:

1. **Dependência semântica:** um componente precisa da definição de outro para que sua interpretação seja válida.
2. **Dependência de identidade:** um resultado depende de quais observações foram consideradas a mesma entidade.
3. **Dependência de versão:** um resultado depende de uma versão específica de taxonomia, predicado, regra, dado ou modelo temporal.
4. **Dependência de evidência:** uma conclusão depende de fontes e registros identificáveis.
5. **Dependência de execução:** um resultado depende do escopo, snapshot, parâmetros, orçamento e estado de processamento.
6. **Dependência derivada:** um artefato calculado utiliza outro artefato como entrada.
7. **Dependência normativa:** uma regra não pode ser finalizada sem decisão explícita do autor.

A relação “depende de” deve ser orientada: se B depende de A, uma alteração relevante em A pode afetar B. Isso não significa que toda alteração invalide automaticamente todos os descendentes; o impacto deve ser classificado e justificado.

## 4. Domínios e artefatos canônicos propostos

A arquitetura documental é organizada nos seguintes domínios. Os nomes são rótulos de trabalho, não identificadores técnicos já adotados pelo autor.

| Domínio | Artefato conceitual | Conteúdo mínimo | Achados relacionados |
|---|---|---|---|
| Identidade | Asserção de identidade | origem/destino, tipo de correspondência, evidências, contexto, estado, versão | A150-05 a A150-07 |
| Participação | Ocorrência de papel | entidade, relação, papel, ocorrência, cardinalidade e condição | A150-01 a A150-03 |
| Relação | Relação canônica | participantes, operador semântico, direção, tipo, escopo e validade | A150-01 a A150-04 |
| Projeção | Derivação de representação | origem, transformação, preservação, perda e uso permitido | A150-04, A150-24 |
| Linhagem | Vínculo entre versões/universos | origem, destino, sucessão, divisão, fusão, cobertura e evento | A150-07 a A150-09 |
| Taxonomia | Definição semântica versionada | tipo, versão, definição, papéis, compatibilidade e histórico | A150-10 a A150-12 |
| Predicado | Condição versionada | variáveis, domínio, escopo, fonte, dependências e avaliação | A150-13 a A150-16 |
| Tempo | Referência temporal | intervalo, precisão, relógio, incerteza e ordenação | A150-17 e A150-18 |
| Grafo derivado | Ciclo/caminho/estrutura | relações de origem, modalidade, condições e completude da busca | A150-18, A150-19, A150-26 |
| Execução | Registro de execução | snapshot, escopo, orçamento, checkpoint, interrupção e retomada | A150-20 a A150-23, A150-27 |
| Resultado | Conclusão derivada | entradas, versões, evidências, estado, limites e dependências | A150-24 a A150-28 |

A separação entre entidade, ocorrência de papel e relação canônica é essencial: uma entidade pode participar de várias relações e ocupar vários papéis sem que isso implique múltiplas identidades.

## 5. Matriz de dependências entre os 28 achados

A tabela indica dependências relevantes para resolução documental. “Pré-requisito” significa que a definição do item anterior deve estar suficientemente estabilizada para que o item dependente seja resolvido sem pressuposto oculto. Não significa aprovação operacional.

| Achado | Tema | Depende principalmente de | Bloqueia ou condiciona |
|---|---|---|---|
| A150-01 | Conjunção/disjunção | definição da relação canônica | A150-04, A150-13, A150-16 |
| A150-02 | Papéis repetidos | identidade de entidade e ocorrência | A150-01, A150-03 |
| A150-03 | Participante condicional | papéis, predicados e tempo | A150-01, A150-13, A150-17 |
| A150-04 | Projeção com perda | relação canônica e operador semântico | A150-16, A150-24 |
| A150-05 | Perfil de identidade | classe de entidade e finalidade | A150-06, A150-07, A150-24 |
| A150-06 | Probabilidade de identidade | perfil, dados e calibração | A150-05, A150-24 |
| A150-07 | Divisão/fusão | identidade, linhagem e atributos | A150-08, A150-09, A150-27 |
| A150-08 | Cobertura N:M | modelo de linhagem e unidades | A150-07, A150-27 |
| A150-09 | Ciclos de linhagem | direção temporal e eventos de migração | A150-08, separação do grafo operacional |
| A150-10 | Mudança semântica | governança de versão | A150-11, A150-12, A150-25 |
| A150-11 | Não transitividade | semântica de compatibilidade | A150-10, A150-12, A150-25 |
| A150-12 | Migração parcial | taxonomia versionada e mapeamentos | A150-08, A150-10, A150-27 |
| A150-13 | Predicados correlacionados | identidade, proveniência e variáveis | A150-14, A150-15, A150-16 |
| A150-14 | Variáveis e escopo | linguagem de predicados | A150-13, A150-15 |
| A150-15 | Limites de decisão | formalismo, orçamento e estados | A150-20, A150-23, A150-26 |
| A150-16 | Modalidade/c causalidade | relação canônica e condições | A150-01, A150-04, A150-13 |
| A150-17 | Incerteza temporal | modelo temporal e proveniência do relógio | A150-03, A150-18 |
| A150-18 | Ciclo sequencial/ativo | tempo, condição e semântica de estado/evento | A150-17, A150-19, A150-26 |
| A150-19 | Arestas paralelas | relação canônica e preservação de IDs | A150-04, A150-18 |
| A150-20 | Cobertura enviesada | escopo, unidades e política de percurso | A150-23, A150-27 |
| A150-21 | Checkpoint/retomada | identidade do snapshot e versões | A150-10, A150-12, A150-25 |
| A150-22 | Efeitos parciais | modelo de efeitos e execução | A150-21, A150-23 |
| A150-23 | Escopo incompleto | definição de universo e evidência de cobertura | A150-20, A150-26, A150-27 |
| A150-24 | Identidade + projeção | identidade, relação e versão da projeção | A150-04, A150-05 |
| A150-25 | Taxonomia + condições | versões compatíveis de tipo e predicado | A150-10, A150-11, A150-13 |
| A150-26 | Truncamento + ciclos | busca, orçamento e semântica de ciclo | A150-15, A150-18, A150-20 |
| A150-27 | N:M + denominadores | linhagem, unidades e execução | A150-08, A150-12, A150-20 |
| A150-28 | Consistência global | todos os domínios anteriores | todos os resultados derivados |

**Nota de cautela:** a matriz é uma hipótese de ordenação. A existência de dependência não prova que o componente esteja definido corretamente. A ordem pode precisar ser revista pelo autor.

## 6. Ordem recomendada de resolução documental

A ordem abaixo reduz retrabalho por dependências. Não determina a ordem de implementação nem autoriza execução.

### Bloco I — Fundamentos de identidade e relação
1. Definir distinção entre entidade, ocorrência de participação, papel e relação.
2. Resolver A150-02 e A150-05: papéis repetidos e perfis de identidade.
3. Resolver A150-01 e A150-03: operadores semânticos, cardinalidade por papel e participação condicional.
4. Resolver A150-06 e A150-07: limites de pontuação de identidade, sucessão, divisão e fusão.
5. Resolver A150-04 e A150-24: projeções e dependências de identidade.

**Portão documental I:** nenhuma projeção ou composição pode assumir que participante, ocorrência e entidade são intercambiáveis.

### Bloco II — Linhagem e taxonomia
6. Definir vínculo de linhagem e unidades de cobertura.
7. Resolver A150-08 e A150-09: N:M, cobertura, migrações e ciclos de linhagem.
8. Definir governança de versões semânticas.
9. Resolver A150-10, A150-11 e A150-12: mudança semântica, compatibilidade não transitiva e migração parcial.

**Portão documental II:** todo registro histórico deve poder indicar a definição taxonômica e o vínculo de linhagem efetivamente utilizados.

### Bloco III — Condições, modalidades e tempo
10. Definir o contrato de predicados, namespaces, variáveis, domínios e proveniência.
11. Resolver A150-13 e A150-14: dependência entre condições e vinculação.
12. Resolver A150-15: limites de decisão, indecidibilidade e estados de avaliação.
13. Resolver A150-16: separação entre correlação, conjunção, dependência funcional e causalidade.
14. Definir modelo temporal e incerteza dos relógios.
15. Resolver A150-17 a A150-19: ciclos sequenciais, simultaneidade e multigrafo.
16. Resolver A150-25: coerência de versões entre taxonomia e predicados.

**Portão documental III:** nenhuma composição ou classificação de ciclo pode ignorar versão, condição, modalidade ou incerteza temporal.

### Bloco IV — Execução e cobertura
17. Definir unidades de escopo, processamento e cobertura.
18. Resolver A150-20 e A150-23: viés de percurso e limites do universo.
19. Resolver A150-21 e A150-22: snapshot, checkpoint, retomada e efeitos parciais.
20. Resolver A150-26 e A150-27: completude de busca de ciclos e denominadores compatíveis.

**Portão documental IV:** nenhuma declaração de ausência, completude ou cobertura pode omitir escopo, unidade e estado de execução.

### Bloco V — Integração e resultados derivados
21. Definir manifesto de dependências por resultado.
22. Resolver A150-28: invalidação, obsolescência e reavaliação.
23. Revisar todos os portões anteriores em conjunto.
24. Só depois de decisão do autor e revisão documental suficiente, avaliar se existe base para propor uma etapa de fixture. Essa avaliação não cria nem executa fixture.

## 7. Contrato integrado proposto de dependências

### 7.1 Princípio

Todo resultado derivado deve declarar quais artefatos e versões foram utilizados, quais evidências sustentam suas entradas e quais limitações de escopo e execução afetam a conclusão.

A ausência de um campo obrigatório não deve ser preenchida por inferência silenciosa. O estado do resultado deve refletir a falta.

### 7.2 Manifesto mínimo conceitual

Cada resultado derivado deverá possuir, conforme aplicabilidade:

| Campo | Finalidade |
|---|---|
| `result_id` | Identidade estável do resultado |
| `result_version` | Versão do resultado/contrato |
| `result_type` | Tipo de conclusão ou artefato |
| `scope_id` e versão | Universo declarado da análise |
| `input_snapshot_id` | Identidade do conjunto de entradas |
| `identity_assertion_versions` | Asserções de identidade utilizadas |
| `relation_schema_versions` | Definições de relação e papéis |
| `taxonomy_versions` | Versões semânticas dos tipos |
| `predicate_versions` | Definições de condições |
| `temporal_model_version` | Modelo temporal aplicado |
| `transformation_id/version` | Regra de projeção ou transformação |
| `evidence_refs` | Referências rastreáveis às evidências |
| `execution_id` | Registro da execução que produziu o resultado |
| `budget_and_coverage` | Orçamento, unidades, cobertura e exclusões |
| `dependency_refs` | Referências aos artefatos predecessores |
| `status` | Estado de validade, avaliação e completude |
| `limitations` | Limites, incertezas e ressalvas |
| `created_at` | Data/hora com fuso e origem temporal declarados |

Os nomes são campos conceituais ilustrativos. Não são um esquema técnico final nem impõem formato de serialização.

### 7.3 Imutabilidade e correção

Uma versão publicada de artefato semântico não deve ser silenciosamente sobrescrita. Uma correção deve gerar nova versão ou novo registro de revisão, preservando:
- conteúdo anterior;
- conteúdo corrigido;
- autoria e justificativa;
- instante e contexto da alteração;
- relações de compatibilidade;
- resultados potencialmente afetados.

Um hash pode ajudar a identificar se o conteúdo mudou, mas não demonstra que o conteúdo é correto, completo ou semanticamente equivalente.

### 7.4 Grafo de dependências

A proposta representa artefatos como nós e dependências como relações orientadas. Cada dependência deve indicar:
- artefato dependente;
- artefato de que depende;
- tipo de dependência;
- versão exata utilizada;
- regra de impacto em caso de alteração;
- evidência de que a dependência foi resolvida.

Não se deve reduzir dependências diferentes a uma aresta genérica quando a distinção for necessária para determinar o impacto.

## 8. Contrato de invalidação e obsolescência

### 8.1 Regra geral

Quando uma dependência muda, resultados derivados não devem permanecer silenciosamente apresentados como atuais. O sistema documental deve avaliar o impacto e atribuir estado explícito.

### 8.2 Estados propostos

| Estado | Significado | O que não significa |
|---|---|---|
| VÁLIDO NA VERSÃO REFERENCIADA | Resultado coerente com as versões que declara | Não prova validade no mundo real |
| POTENCIALMENTE OBSOLETO | Uma dependência mudou e o impacto ainda não foi resolvido | Não prova que o resultado está errado |
| INVALIDADO | Regra de impacto demonstrou que o resultado não pode mais ser usado para a finalidade declarada | Não apaga o histórico |
| PENDENTE DE REAVALIAÇÃO | É necessária nova análise para decidir a validade | Não equivale a resultado falso |
| REAVALIADO | Resultado foi recalculado/reanalisado com novas dependências | Não prova correção sem evidência adequada |
| NÃO DETERMINADO | Não há evidência ou regra suficiente para resolver o impacto | Não é zero, falso ou ausência |
| INCOMPATÍVEL | Combinação de versões ou pressupostos não pode ser utilizada segundo regras definidas | Não deve ser corrigido por conversão silenciosa |

### 8.3 Classes de impacto

- **Impacto direto:** o artefato alterado é entrada imediata do resultado.
- **Impacto transitivo:** o artefato alterado afeta uma dependência intermediária.
- **Impacto semântico:** o significado de uma relação, tipo ou predicado mudou.
- **Impacto de identidade:** entidades ou correspondências foram revistas.
- **Impacto de escopo:** universo, fontes ou critérios de inclusão mudaram.
- **Impacto temporal:** intervalo, relógio ou modelo de tempo foi corrigido.
- **Impacto de execução:** snapshot, checkpoint, orçamento ou processamento foi alterado.

A classificação deve explicar por que o resultado foi mantido, qualificado, reavaliado ou invalidado.

### 8.4 Proibição de cascata cega

Uma alteração não deve invalidar indiscriminadamente todo o repositório. O impacto deve seguir dependências documentadas e regras explícitas. Se a relação de dependência estiver incompleta, o resultado poderá ser marcado como potencialmente obsoleto ou não determinado, sem alegar precisão inexistente.

## 9. Contrato de estados de avaliação e conclusão

A arquitetura precisa separar dimensões que não são mutuamente substituíveis:

1. **Estado epistêmico:** confirmado, refutado, desconhecido, não avaliado ou inválido.
2. **Estado de execução:** completo no escopo, parcial, interrompido ou falho.
3. **Estado de dependência:** atual, potencialmente obsoleto, invalidado ou incompatível.
4. **Estado de cobertura:** cobertura medida, parcial, desconhecida ou não aplicável.
5. **Estado normativo:** decidido pelo autor, pendente ou não aplicável.

Não se deve condensar essas dimensões em um único rótulo sem conservar os estados de origem. Por exemplo, uma conclusão pode estar “desconhecida”, ter execução “completa no escopo declarado” e dependência “atual”; ou estar “confirmada” para uma versão histórica e “potencialmente obsoleta” após mudança de taxonomia.

## 10. Matriz de resolução por achado

| Achado | Resolução documental necessária | Tipo de decisão | Evidência futura necessária |
|---|---|---|---|
| A150-01 | operador semântico explícito | normativa + semântica | exemplos pareados e regra inequívoca |
| A150-02 | entidade versus ocorrência de papel | semântica | casos de papéis repetidos |
| A150-03 | participação condicional/substituível | normativa + semântica | exemplos com condições e cardinalidade |
| A150-04 | contrato de preservação/perda da projeção | semântica | reconstrução e limites de uso |
| A150-05 | perfis de identidade por classe | normativa | casos-limite e evidências refutadoras |
| A150-06 | significado de pontuação/probabilidade | metodológica | calibração e validação, se houver probabilidade |
| A150-07 | sucessão, divisão, fusão e transferência | normativa | regras de conservação por atributo |
| A150-08 | cobertura e denominadores N:M | metodológica | exemplos com sobreposição e lacunas |
| A150-09 | linhagem temporal e ciclos de migração | semântica | sequências de eventos e reversões |
| A150-10 | controle de versão semântica | governança | histórico recuperável de definições |
| A150-11 | composição de compatibilidade | semântica | exemplos não transitivos |
| A150-12 | estado de migração por registro | semântica + relatório | inventário de migrados e não migrados |
| A150-13 | dependências entre predicados | semântica | casos com fonte/variável comum |
| A150-14 | namespaces, domínios e vínculo | normativa + formalismo | casos de colisão e variável livre |
| A150-15 | estados de limite/indecidibilidade | metodológica | critérios de parada e classificação |
| A150-16 | modalidade e causalidade | normativa + evidencial | critérios independentes por modalidade |
| A150-17 | precisão e incerteza temporal | normativa + técnica | fontes de relógio e casos intervalares |
| A150-18 | estado, evento e trajetória | normativa + semântica | casos sequenciais e simultâneos |
| A150-19 | preservação do multigrafo | semântica | reconstrução de arestas paralelas |
| A150-20 | cobertura estratificada e viés | metodológica | unidades, estratos e política de percurso |
| A150-21 | identidade do snapshot/checkpoint | técnica | especificação de estado retomável |
| A150-22 | efeitos parciais e reconciliação | normativa + técnica | inventário de efeitos e compensações |
| A150-23 | completude interna versus suficiência do universo | normativa + metodológica | limites de escopo e fontes excluídas |
| A150-24 | invalidação por mudança de identidade | semântica + dependências | rastreio de resultados derivados |
| A150-25 | coerência de versões taxonomia/predicados | semântica + dependências | matriz de compatibilidade |
| A150-26 | completude de busca para conclusão sobre ciclos | metodológica | prova de cobertura do percurso relevante |
| A150-27 | compatibilidade de unidades e denominadores | metodológica | cálculo reproduzível por unidade |
| A150-28 | contrato integrado e invalidação | arquitetura | rastreabilidade ponta a ponta |

“Evidência futura necessária” descreve o que poderia sustentar avaliação posterior; não afirma que tal evidência já exista.

## 11. Decisões reservadas ao autor

As seguintes escolhas não são resolvidas neste caderno:

1. Modelo binário, n-ário ou híbrido para relações.
2. Operadores relacionais aceitos e semântica de papéis.
3. Classes de entidade e perfis de identidade.
4. Uso ou não de pontuações probabilísticas e seus limiares.
5. Semântica de sucessão, divisão, fusão e transferência de atributos.
6. Formalismo lógico, expressividade e política de predicados.
7. Relações e modalidades autorizadas a compor.
8. Modelo temporal e precisão exigida.
9. Interpretação operacional de ciclos, eventos e trajetórias.
10. Política de orçamento, prioridade, retomada e efeitos parciais.
11. Critérios de suficiência de universo e cobertura.
12. Nível de evidência exigido para cada tipo de conclusão.

O GPT-6 não deve converter recomendação em decisão atribuída ao autor.

## 12. Portões documentais de passagem

Estes portões são critérios de revisão, não níveis já conquistados:

- **G1 — Vocabulário e identidade:** entidade, ocorrência, papel, relação e linhagem não se confundem.
- **G2 — Semântica relacional:** cardinalidade, operadores e projeções têm significado explícito.
- **G3 — Versionamento:** definições semânticas e compatibilidades são recuperáveis.
- **G4 — Condições e modalidades:** variáveis, dependências, satisfatibilidade e causalidade estão separadas.
- **G5 — Tempo e ciclos:** simultaneidade, sequência, incerteza e multiplicidade estão qualificadas.
- **G6 — Escopo e execução:** orçamento, snapshot, retomada, efeitos e cobertura são rastreáveis.
- **G7 — Integração:** todo resultado derivado identifica dependências e política de invalidação.
- **G8 — Decisão do autor:** escolhas normativas relevantes foram explicitamente decididas ou mantidas fora do escopo.
- **G9 — Prontidão documental:** contraexemplos foram respondidos com regras e critérios verificáveis.

A passagem por um portão documental não prova implementação, segurança, eficácia ou validação externa.

## 13. Riscos residuais do próprio contrato

A proposta integrada também pode falhar:
- o grafo de dependências pode omitir relações reais;
- regras de impacto podem ser excessivamente amplas ou estreitas;
- versões podem ser formalmente identificadas e semanticamente incorretas;
- um snapshot pode ser identificável sem ser completo;
- estados separados podem ser combinados incorretamente por consumidores;
- a invalidação pode não alcançar cópias exportadas ou sistemas externos;
- a governança de decisões pode se tornar um gargalo;
- o excesso de estados pode gerar confusão operacional se não houver definições e exemplos.

Esses riscos exigem revisão própria; o contrato não se autocertifica.

## 14. Próxima etapa proposta

**Caderno Técnico Experimental 152 — Revisão adversarial do contrato integrado de dependências e da política de invalidação.**

A revisão seguinte deverá atacar o próprio Caderno 151: ciclos no grafo de dependências, dependências ocultas, invalidação excessiva ou insuficiente, conflitos de versões, resultados históricos, exportações, efeitos externos e situações em que não seja possível determinar o impacto de uma mudança.

Não criar fixtures nem executar testes sem autorização expressa do autor. Primeiro, verificar se o contrato documental resiste a contraexemplos e se as decisões normativas estão corretamente separadas.

## 15. Estado ao término

- Caderno 150 recuperado e utilizado como base.
- A150-01 a A150-28 organizados em matriz de dependências e resolução.
- Proposta de domínios e artefatos canônicos documentada.
- Proposta de manifesto de dependências e estados de invalidação documentada.
- Ordem de resolução e nove portões documentais propostos.
- Decisões normativas preservadas para o autor.
- Nenhum fixture criado.
- Nenhum código implementado, alterado ou inspecionado.
- Nenhum teste, simulação, benchmark ou experimento executado.
- Nenhum resultado operacional observado, reproduzido ou validado.
- Nenhuma auditoria independente externa.
- P143-01 permanece **N2 — candidata documental em revisão**; este caderno não declara N3, aprovação ou prontidão para execução.
- Fórmulas 001–122 e Cadernos 001–150 não foram alterados por este documento.

**Princípio:** um resultado só pode ser considerado atual na medida em que suas dependências, versões, evidências, escopo e condições de produção permaneçam identificáveis e compatíveis.
