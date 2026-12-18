# Caderno Técnico Experimental 149 — Correção documental controlada do Bloco A (A148-01 a A148-07)

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** proposta de correção documental controlada; versão candidata, não aprovada  
**Base:** Cadernos 143–148, com foco nos achados A148-01 a A148-07  
**Identificador proposto:** P143-01-SPEC-CANDIDATE-149.1  
**Decisões reservadas:** escolhas normativas expressamente destacadas para decisão do autor

## 1. Finalidade

Este caderno inicia a correção do Bloco A da revisão adversarial 148: semântica do grafo, identidade, cardinalidade de participantes, tipos de relação, composição condicional, ciclos e limites de execução.

O trabalho é aditivo. Não altera nem substitui os Cadernos 143–148, nem as Fórmulas 001–122 ou os Cadernos anteriores. A versão 149.1 é uma proposta documental para avaliação humana, não uma especificação aprovada.

A análise de base foi o Caderno 148 recuperado do repositório, blob SHA `c557a3145586d7738ba7756fe1ede43f0bdf984f`, com 31.619 caracteres. Os sete achados do Bloco A foram tratados individualmente.

## 2. Limites factuais

- Não houve criação de fixture.
- Não houve escrita, alteração ou inspeção de código de implementação.
- Não houve teste, simulação, benchmark ou experimento.
- Não há resultado operacional observado.
- Não foi realizada auditoria independente externa.
- As regras abaixo são propostas textuais e precisam de revisão e decisão do autor.

## 3. Princípios de correção

1. **Não perder semântica ao converter representações.** Uma relação complexa não pode ser simplificada para arestas binárias sem demonstrar que a projeção preserva seu significado.
2. **Não inventar identidade.** Quando continuidade ou correspondência não puder ser sustentada, manter estado indeterminado.
3. **Não comparar versões semanticamente incompatíveis.** Identificadores estáveis não substituem definições versionadas.
4. **Não inferir composição por mera conectividade.** Condições, tempos, tipos e contextos precisam ser simultaneamente compatíveis.
5. **Não transformar ciclo estrutural em causalidade, simultaneidade ou falha.**
6. **Não transformar resultado parcial em resultado completo.** Limites operacionais e interrupções devem ser visíveis.
7. **Não resolver decisões normativas por conveniência técnica.** Alternativas, consequências e recomendação podem ser apresentadas; a decisão pertence ao autor.

## 4. Correção proposta para A148-01 — Cardinalidade e papéis dos participantes

### 4.1 Lacuna identificada

A definição anterior de aresta pressupõe um par dependente/provedor. Isso pode ser insuficiente para relações em que a dependência exige dois ou mais participantes em conjunto, ou em que os participantes ocupam papéis diferentes.

### 4.2 Texto aditivo proposto

**Relação tipada:** unidade semântica identificável que conecta um ou mais participantes em papéis definidos, sob escopo, condição e validade determinados.

Uma relação deve conter, no mínimo:
- `relation_id` e versão;
- `relation_type_id` e versão da taxonomia;
- universo e versão;
- lista de participantes com `node_id` e papel;
- cardinalidade mínima/máxima ou regra de cardinalidade;
- direção semântica, quando aplicável;
- escopo, condição e intervalo de validade;
- evidências e proveniência associadas;
- estado de validade e estado de classificação.

A representação como arestas binárias é uma **projeção**, não a relação original. Toda projeção deve possuir identificador, regra de transformação e declaração do que preserva e do que perde. É proibido inferir que cada participante, isoladamente, satisfaz uma relação que exige atuação conjunta.

### 4.3 Alternativas reservadas ao autor

- **Alternativa A — Modelo exclusivamente binário:** toda relação elegível terá exatamente dois participantes. Relações conjuntas serão excluídas do escopo ou representadas por construção auxiliar explicitamente definida.
- **Alternativa B — Modelo n-ário nativo:** uma relação pode conter mais de dois participantes e papéis.
- **Alternativa C — Modelo híbrido:** relação n-ária como registro canônico, com projeções binárias permitidas somente para análises que comprovem preservação semântica.

**Recomendação técnica não vinculante:** manter o registro canônico capaz de preservar participantes e papéis, evitando perda de informação; a autorização para usar projeções ou limitar o protocolo permanece decisão do autor.

**Estado:** decisão normativa pendente. Até sua resolução, não tratar uma relação n-ária como equivalente a um conjunto de arestas independentes.

### 4.4 Critério de fechamento documental

A decisão deve especificar cardinalidade admitida, papéis, semântica de conjunção/disjunção e limites de projeção. Deve incluir contraexemplos em que a projeção binária seria enganosa.

## 5. Correção proposta para A148-02 — Identidade e continuidade incertas

### 5.1 Lacuna identificada

A regra de identidade estável exige continuidade demonstrada, mas não define um método universal para decidir se uma entidade mudou de identidade.

### 5.2 Texto aditivo proposto

A identidade lógica do nó permanece vinculada ao universo e à versão. A correspondência entre duas observações ou versões será registrada como uma **asserção de identidade**, separada do próprio identificador.

Cada asserção de identidade deve registrar:
- identificadores de origem e destino;
- relação proposta: mesma entidade, sucessora, predecessora, divisão, fusão, substituição, sem correspondência ou desconhecida;
- atributos e evidências considerados;
- atributos contraditórios;
- período e contexto da correspondência;
- método, responsável, versão e justificativa;
- grau/estado de sustentação, sem converter automaticamente confiança subjetiva em probabilidade objetiva.

Nome, marca, endereço, operador ou continuidade contratual são evidências possíveis, mas nenhum desses elementos, isoladamente, determina identidade.

Quando evidências forem insuficientes ou conflitantes, a correspondência será **DESCONHECIDA**. Não se deve forçar fusão de nós para completar uma série histórica.

### 5.3 Critério de fechamento documental

Definir classes de entidades e critérios específicos de continuidade; apresentar casos de mudança de operador, infraestrutura, função, controle e nome. Se não houver regra suficientemente determinística para uma classe, essa classe permanece fora da comparação longitudinal conclusiva.

### 5.4 Limite

Este caderno não fixa limiar numérico universal de confiança, pois tal escolha depende do risco e da finalidade de cada classe. A decisão não pode ser preenchida por uma pontuação arbitrária.

## 6. Correção proposta para A148-03 — Mapeamento entre universos e cardinalidade

### 6.1 Lacuna identificada

Os rótulos equivalente, sucessor, predecessor, dividido e fundido não especificam como preservar correspondências muitos-para-muitos nem como reportar cobertura incompleta.

### 6.2 Texto aditivo proposto

O mapeamento entre versões será representado como um conjunto de **vínculos de correspondência**, cada qual com origem, destino, tipo, escopo, período, justificativa, evidência e versão.

O mapeamento deve:
- admitir cardinalidade 1:1, 1:N, N:1 e N:M quando sustentada;
- preservar todos os nós de origem e destino;
- registrar explicitamente nós sem correspondência;
- distinguir equivalência de sucessão, divisão, fusão e substituição;
- não selecionar um único sucessor por conveniência;
- registrar cobertura do mapeamento sem chamar cobertura parcial de equivalência integral;
- preservar versões anteriores e a justificativa de cada alteração.

Uma correspondência 1:N ou N:1 não autoriza tratar todos os elementos como equivalentes entre si. A semântica de agregação ou desagregação deve ser explicitada.

### 6.3 Critério de fechamento documental

Uma tabela de correspondência deve permitir reconstruir todos os nós de origem, destinos, relações de linhagem, lacunas e evidências. Nenhum nó pode desaparecer silenciosamente em uma migração.

## 7. Correção proposta para A148-04 — Identificadores e compatibilidade da taxonomia

### 7.1 Lacuna identificada

A exigência de taxonomia versionada não especifica identificadores, evolução semântica, depreciação ou compatibilidade.

### 7.2 Texto aditivo proposto

Cada tipo de relação deve possuir:
- `relation_type_id` estável;
- `type_version`;
- nome legível;
- definição normativa;
- participantes e papéis permitidos;
- cardinalidade;
- direção e semântica;
- condições de validade;
- regras de composição e inversão;
- evidência mínima e estados possíveis;
- compatibilidades e incompatibilidades conhecidas;
- estado: ativo, experimental, depreciado ou retirado;
- histórico de alterações e regra de migração.

Uma mudança que altere o significado exige nova versão semântica. Reutilizar o mesmo identificador sem registrar a mudança é proibido.

Comparações entre versões da taxonomia exigem uma relação de compatibilidade explícita: equivalente, compatível com ressalvas, incompatível ou desconhecida. Ausência de mapeamento não significa equivalência.

### 7.3 Critério de fechamento documental

Fornecer exemplos de evolução compatível, incompatível e desconhecida; demonstrar como uma análise histórica identifica a versão exata do significado utilizado.

## 8. Correção proposta para A148-05 — Composição transitiva e condições

### 8.1 Lacuna identificada

Compatibilidade de escopo e sobreposição temporal não bastam para garantir que condições de arestas sucessivas possam ocorrer juntas.

### 8.2 Texto aditivo proposto

A composição de relações em caminho só pode ser afirmada quando:
1. os tipos permitem composição segundo a taxonomia versionada;
2. os papéis e a cardinalidade são compatíveis;
3. o escopo é compatível;
4. existe interseção temporal válida segundo o modelo temporal escolhido;
5. as condições conjuntas são satisfatíveis no mesmo contexto;
6. as evidências sustentam cada segmento;
7. a composição não altera a modalidade da relação nem transforma correlação em causalidade.

As condições devem ser registradas como predicados versionados, com variáveis, domínio, fonte, contexto e estado de avaliação. Se a satisfatibilidade não puder ser determinada, o caminho composto será **NÃO DETERMINADO** e não poderá ser promovido a dependência transitiva confirmada.

A ausência de contradição conhecida não é prova de satisfatibilidade. A composição não pode ser inferida apenas porque existe um caminho topológico.

### 8.3 Semântica conservadora proposta

Para avaliação documental:
- condições comprovadamente compatíveis: composição pode ser considerada, se os demais requisitos forem satisfeitos;
- condições incompatíveis: composição refutada para aquele contexto;
- condição desconhecida, não avaliada ou semântica não formalizada: composição desconhecida/não determinada.

### 8.4 Decisão reservada

A linguagem formal de predicados, o tratamento de variáveis e o nível de expressividade permitido precisam ser escolhidos conforme o escopo. Não se presume que toda condição natural possa ser convertida sem perda para lógica computável.

### 8.5 Critério de fechamento documental

Incluir casos de condição igual, condição complementar, condição mutuamente exclusiva, variável não observada, contexto divergente e janela temporal parcialmente sobreposta. Cada caso deve ter resultado esperado ou permanecer explicitamente indeterminado.

## 9. Correção proposta para A148-06 — Ciclo estrutural, ciclo ativo e interpretação

### 9.1 Lacuna identificada

Um ciclo no grafo não prova que todas as relações estejam simultaneamente ativas, nem que exista deadlock, feedback causal ou falha.

### 9.2 Texto aditivo proposto

Relatórios devem distinguir:
- **ciclo estrutural:** sequência fechada de arestas no grafo, independentemente de simultaneidade;
- **ciclo temporalmente compatível:** ciclo cujos intervalos de validade possuem interseção conforme a precisão e incerteza temporal declaradas;
- **ciclo condicionalmente ativo:** ciclo cujas condições conjuntas foram avaliadas e consideradas satisfatíveis no mesmo contexto;
- **ciclo indeterminado:** ciclo cuja simultaneidade ou satisfatibilidade não pode ser estabelecida.

A presença de ciclo não autoriza, por si só, classificar o sistema como falho, inseguro, causalmente circular ou bloqueado. Qualquer uma dessas conclusões exige definição própria, evidência adicional e critérios prévios.

A análise de componentes fortemente conexos é uma técnica estrutural. A condensação em componentes deve preservar os identificadores e as arestas originais para permitir rastreabilidade.

### 9.3 Critério de fechamento documental

Apresentar exemplos em que o ciclo é apenas estrutural, em que condições são mutuamente exclusivas, em que existe simultaneidade sustentada e em que dados temporais são insuficientes. Os rótulos não podem confundir esses casos.

## 10. Correção proposta para A148-07 — Orçamento, interrupção e truncamento

### 10.1 Lacuna identificada

Uma regra de visita determinística não impede que limites de tempo, memória, profundidade ou interrupção produzam uma saída parcial que pareça completa.

### 10.2 Texto aditivo proposto

Toda execução futura deverá declarar um orçamento operacional aplicável, incluindo, conforme o ambiente:
- limite de tempo;
- limite de memória;
- limite de nós, relações ou caminhos examinados;
- profundidade máxima;
- política para ciclos e caminhos repetidos;
- comportamento em cancelamento, falha e indisponibilidade;
- checkpoint e possibilidade de retomada, quando existentes.

O resultado deve registrar:
- orçamento previsto e efetivamente disponível;
- consumo observado, se instrumentado;
- unidades examinadas e não examinadas;
- motivo de interrupção;
- estado de truncamento;
- possibilidade ou impossibilidade de retomada;
- impacto sobre cobertura e conclusão.

Estados propostos:
- **COMPLETO NO ESCOPO DECLARADO:** todos os elementos elegíveis do escopo foram processados segundo o plano;
- **PARCIAL POR LIMITE:** orçamento impediu processamento completo;
- **INTERROMPIDO:** execução terminou antes da conclusão por evento identificado;
- **FALHA DE EXECUÇÃO:** não foi possível produzir resultado confiável;
- **COBERTURA DESCONHECIDA:** não há evidência suficiente para medir a fração examinada.

A saída parcial não pode ser apresentada como completa. A ausência de erro não demonstra ausência de truncamento. Um limite atingido deve ser registrado mesmo quando o mecanismo retorna dados utilizáveis.

### 10.3 Critério de fechamento documental

Definir quais limites são configuráveis, quais são obrigatórios, como o estado é exposto e como qualquer consumidor do resultado preserva o qualificador de parcialidade. Os valores concretos dependerão do ambiente e não são inventados neste caderno.

## 11. Matriz de rastreabilidade A148-01 a A148-07

| Achado | Resposta documental proposta | Situação |
|---|---|---|
| A148-01 | Relação tipada com participantes, papéis, cardinalidade e projeção explícita; alternativas binária/n-ária/híbrida preservadas. | Parcial — decisão do autor pendente |
| A148-02 | Asserção de identidade separada do node_id; evidências, contradições e desconhecido explícitos. | Parcial — critérios por classe pendentes |
| A148-03 | Mapeamento muitos-para-muitos, lacunas e cobertura preservados. | Endereçado textualmente; exemplos de fechamento pendentes |
| A148-04 | Identificador e versão semântica da taxonomia, compatibilidade e migração. | Endereçado textualmente; validação posterior pendente |
| A148-05 | Composição exige satisfatibilidade conjunta e estado indeterminado conservador. | Parcial — formalismo e decisão de escopo pendentes |
| A148-06 | Ciclos estruturais, temporalmente compatíveis, ativos e indeterminados separados. | Endereçado textualmente; exemplos formais pendentes |
| A148-07 | Orçamento, interrupção, truncamento e estados de parcialidade explicitados. | Endereçado textualmente; parâmetros de ambiente pendentes |

“Endereçado textualmente” significa que a regra proposta está escrita neste caderno; não significa que o achado esteja operacionalmente fechado ou que uma implementação a cumpra.

## 12. Decisões que exigem manifestação do autor

Não foram tomadas por GPT-6:
1. Modelo binário, n-ário ou híbrido para relações.
2. Critérios de identidade e continuidade por classe de entidade.
3. Formalismo e expressividade admitidos para condições.
4. Classes de relação autorizadas a compor transitivamente.
5. Modelo de interpretação de ciclos além da distinção estrutural/temporal/condicional.
6. Política de orçamento e limites operacionais, que depende do ambiente e do propósito.

A proposta técnica é manter estados desconhecidos quando a evidência ou a regra não bastar. Isso é uma salvaguarda metodológica, não uma decisão sobre o escopo final do produto.

## 13. Riscos residuais

Mesmo após a incorporação das propostas:
- identidade pode permanecer incerta em fontes incompletas;
- taxonomias podem não capturar relações emergentes;
- predicados podem ser expressos em linguagem ambígua;
- consistência temporal pode ser impossível de demonstrar em sistemas distribuídos;
- ciclos podem ter semântica operacional não observável;
- limites de execução podem variar por ambiente;
- uma projeção pode perder informação não prevista.

Esses riscos devem ser documentados e não convertidos automaticamente em falha do mecanismo.

## 14. Critérios para a próxima revisão adversarial

Antes de considerar o Bloco A documentalmente estabilizado, uma revisão futura deverá:
- atacar a representação de relações conjuntas e projeções;
- testar conceitualmente colisões e mudanças de identidade;
- verificar migração de taxonomias incompatíveis;
- procurar contraexemplos de composição com condições correlacionadas;
- verificar ciclos com validade temporal parcial e relógios incertos;
- avaliar truncamento em grafos grandes, caminhos repetidos e interrupção;
- confirmar que os rótulos parciais não podem ser interpretados como completos.

Esses são cenários documentais propostos, não testes executados.

## 15. Estado e prontidão

- Caderno 148 recuperado e usado como base.
- A148-01 a A148-07 receberam propostas de correção documental.
- Decisões normativas foram destacadas, não presumidas.
- A148-01, A148-02 e A148-05 permanecem parcialmente abertos por decisões e critérios pendentes.
- Não houve fixture, implementação, teste, simulação, benchmark ou experimento.
- Não houve validação operacional nem auditoria independente.
- P143-01 permanece **N2 — candidato documental em revisão**.
- Não se declara N3, aprovação ou prontidão para fixture.
- Fórmulas 001–122 e Cadernos 001–148 permanecem preservados.

## 16. Próxima etapa

**Caderno Técnico Experimental 150 — Revisão adversarial das correções propostas no Caderno 149, com foco em contraexemplos de relações n-árias, identidade, migração de taxonomia, condições, ciclos e truncamento.**

A revisão 150 deverá verificar se as regras propostas realmente fecham as lacunas ou apenas deslocam ambiguidades. As decisões reservadas ao autor continuarão pendentes até manifestação expressa.

**Princípio:** corrigir a linguagem de uma especificação é um avanço documental; somente evidências posteriores podem demonstrar comportamento de implementação.