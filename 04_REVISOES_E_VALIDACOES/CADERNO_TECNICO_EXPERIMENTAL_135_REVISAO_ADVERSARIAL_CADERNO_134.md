# Caderno Técnico Experimental 135 — Revisão adversarial integrada do Caderno 134

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; achados candidatos; não constitui teste, auditoria independente ou validação operacional  
**Documento examinado:** Caderno Técnico Experimental 134 — Errata Controlada dos Achados A133  
**Path examinado:** `04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_134_ERRATA_CONTROLADA_ACHADOS_133.md`  
**Blob SHA examinado:** `4c11dfcb8e948d5a343374701cad78867fcf7c15`  
**Comprimento recuperado:** 52.584 caracteres.

## 1. Objetivo e método

Esta revisão procura contrariar, testar conceitualmente e delimitar as dez erratas E134-01 a E134-10. A pergunta adversarial não é apenas “o contrato parece completo?”, mas também:

- Que premissa não foi demonstrada?
- O que pode ser omitido do próprio universo que deveria ser medido?
- Que evidência pode estar correlacionada, circular ou sob a mesma autoridade contestada?
- Que transição permanece ambígua quando há concorrência, atraso, revogação ou falha parcial?
- Que critério pode ser satisfeito formalmente sem demonstrar a propriedade pretendida?
- Que conclusão seria indevida mesmo que todos os campos documentais estivessem preenchidos?

A revisão considera o texto integral recuperado do Caderno 134. Não inspeciona código-fonte, infraestrutura, dados reais, ambientes de execução ou sistemas implantados. Não confirma a ocorrência operacional dos cenários examinados.

## 2. Limites e classificação

Os achados A135-01 a A135-10 são **lacunas, ambiguidades ou riscos de especificação documental candidatos**. Não são vulnerabilidades operacionais comprovadas.

A classificação P0/P1 é herdada como indicação preliminar de criticidade documental. Não representa severidade técnica medida, probabilidade, impacto demonstrado ou prioridade de correção já aprovada.

Nenhum teste foi executado. Nenhum fixture foi criado. Não houve fuzzing, benchmark, prova formal, análise criptográfica, validação computacional, operacional ou de segurança, nem auditoria independente.

## 3. Achado A135-01 — Inventário de artefatos pode ser completo apenas em relação a um universo incompleto

**Prioridade candidata:** P0.  
**Errata examinada:** E134-01.  
**Questão adversarial:** o critério de 100% dos artefatos materialmente relevantes depende de um inventário aprovado; mas como demonstrar que o inventário não omitiu justamente um artefato desconhecido que altera o resultado?

### Evidência documental examinada

E134-01 distingue identidade de bytes, autenticidade, autorização, identidade semântica e vínculo com execução. Também exige inventário de artefatos relevantes, captura de dependências transitivas, registro de fallbacks e reconstrução por terceiro.

### Lacuna identificada

A métrica “100% do inventário aprovado” pode ser satisfeita mesmo quando o inventário é incompleto. O manifesto pode ser internamente consistente e ainda omitir componentes carregados dinamicamente, extensões, serviços remotos, configuração fora do processo, firmware, microcódigo, dados de referência, políticas externas ou comportamento fornecido por serviço gerenciado.

Também falta uma regra clara para distinguir:
- componente conhecido e identificado;
- componente inferido por observação;
- componente declarado pelo fornecedor;
- componente inacessível;
- componente potencialmente relevante ainda não descoberto.

A reconstrução por terceiro pode reproduzir fielmente um manifesto incompleto. Reprodutibilidade não demonstra completude.

### Perguntas adversariais

1. Como o universo de componentes é descoberto sem confiar exclusivamente no próprio inventário?
2. Que procedimento independente ou complementar procura dependências omitidas?
3. Como registrar componentes que mudam durante a execução?
4. Como tratar serviços externos cujo código e configuração não são observáveis?
5. Qual evidência sustenta a afirmação de que um artefato é ou não material para o resultado?

### Recomendação documental candidata

Acrescentar uma camada de **descoberta e contestação do inventário**, separada do manifesto de execução. Registrar métodos de descoberta, cobertura, limitações, discrepâncias e dependências não observáveis. O critério de saída deve avaliar tanto a cobertura interna do inventário quanto a qualidade do processo que construiu e contestou o universo.

### Critérios para reavaliação

- método de descoberta aprovado e versionado;
- universo declarado separado do universo observado e do universo potencial;
- discrepâncias entre manifesto e observação preservadas;
- componentes externos ou inacessíveis identificados como fronteiras;
- testes aprovados com dependências ocultas, dinâmicas, remotas e mutáveis;
- proibição de interpretar “100% do inventário” como “100% do sistema” sem evidência adicional.

**Estado:** ABERTO.

## 4. Achado A135-02 — Independência relativa à ameaça não possui regra de suficiência nem limite de correlação residual

**Prioridade candidata:** P0.  
**Errata examinada:** E134-02.  
**Questão adversarial:** declarar uma ameaça e desenhar um grafo de dependências não determina, por si só, quanto de independência é suficiente para uma conclusão.

### Evidência documental examinada

E134-02 corretamente rejeita independência absoluta, exige grafo de dependências, cobertura temporal, registro de lacunas e distinção entre observação negativa e ausência de observação.

### Lacuna identificada

O contrato não define como transformar o grafo em uma avaliação operacionalmente utilizável. Dois observadores podem não compartilhar dependência conhecida e ainda assim estar correlacionados por uma causa não modelada. O grafo também pode conter relações qualitativas sem peso, alcance, confiança ou consequência definidos.

A exigência de representar 100% das dependências críticas conhecidas não cobre dependências desconhecidas. A ausência de aresta não prova independência.

### Perguntas adversariais

1. Que evidência justifica classificar uma dependência como crítica?
2. Como distinguir dependência direta, indireta, comum e latente?
3. Como representar confiança na própria avaliação de independência?
4. Existe um limite mínimo de diversidade para cada tipo de alegação?
5. Quando a correlação residual torna a conclusão indeterminada?

### Recomendação documental candidata

Criar uma matriz **ameaça × observador × elo × dependência × evidência × confiança × limitação**. Não converter automaticamente essa matriz em uma pontuação única. Definir, por classe de alegação, condições mínimas qualitativas e quantitativas, mantendo “independência não avaliável” como resultado válido.

### Critérios para reavaliação

- ameaça e classe de alegação delimitadas;
- critérios de criticidade e correlação definidos antes da análise;
- dependências desconhecidas representadas explicitamente;
- limiar de suficiência aprovado para cada classe;
- cenários com causa comum oculta e dependência latente incluídos em testes;
- conclusões limitadas quando a independência não puder ser avaliada.

**Estado:** ABERTO.

## 5. Achado A135-03 — Contrato de convergência mistura propriedades matemáticas, propriedades numéricas e observações operacionais

**Prioridade candidata:** P0.  
**Errata examinada:** E134-03.  
**Questão adversarial:** uma lista de estados bem nomeados não substitui a demonstração de que suas condições são mutuamente distinguíveis e decidíveis no domínio escolhido.

### Evidência documental examinada

E134-03 exige domínio, operador, tolerância, arredondamento, limites, política para ciclos e múltiplos pontos fixos, snapshot e distinção entre terminação e interrupção.

### Lacuna identificada

O contrato ainda não define como tratar operadores parciais, estados fora do domínio, precisão finita, não determinismo, ruído de medição, mudanças do próprio operador ou impossibilidade de decidir igualdade em certos domínios.

“Estável no intervalo observado”, “quiescente no escopo observado” e “convergência aproximada” podem se sobrepor sem uma semântica formal. Uma sequência pode parecer estável dentro de uma janela e divergir depois. Um ponto fixo aproximado sob uma métrica não implica estabilidade dinâmica.

### Perguntas adversariais

1. Qual propriedade matemática está sendo afirmada: convergência da sequência, estabilidade do ponto, contração, monotonicidade ou apenas pequena variação observada?
2. Como a tolerância se relaciona com erro de medição e erro numérico?
3. O que ocorre quando o operador muda durante a iteração?
4. Como identificar ciclos longos ou quase-ciclos?
5. Quais propriedades são demonstráveis e quais só podem ser observadas empiricamente?

### Recomendação documental candidata

Separar três camadas: **propriedade matemática**, **resultado numérico** e **observação operacional**. Definir predicados independentes, condições de aplicabilidade e relações de implicação permitidas. Não permitir que uma classificação empírica seja apresentada como prova matemática.

### Critérios para reavaliação

- semântica formal de cada estado;
- tabela de sobreposição e precedência entre estados;
- tratamento explícito de operador parcial ou mutável;
- orçamento de erro numérico e de medição;
- testes com ciclos, divergência tardia, ruído, precisão finita e não determinismo;
- alegações matemáticas acompanhadas de demonstração adequada ou explicitamente limitadas.

**Estado:** ABERTO.

## 6. Achado A135-04 — Recuperação de autoridade permanece vulnerável a governança circular e disputa sobre a própria regra de emergência

**Prioridade candidata:** P0.  
**Errata examinada:** E134-04.  
**Questão adversarial:** separar preservação, contenção, recuperação e retomada é útil, mas quem decide que a condição de emergência existe quando as autoridades e o canal de contestação estão em conflito?

### Evidência documental examinada

E134-04 distingue funções, exige modelos alternativos de confiança, trata ausência de quórum como não aprovação e reserva decisões ao autor.

### Lacuna identificada

A proposta não detalha suficientemente o conflito entre a regra que autoriza a emergência e a autoridade que declara a emergência. Uma política pode exigir aprovação por quórum para suspender uma autoridade, enquanto a própria autoridade contestada controla a composição do quórum. Também não está especificado como preservar evidências sem permitir que a preservação seja usada para bloquear toda recuperação indefinidamente.

### Perguntas adversariais

1. Quem pode declarar uma contestação e quais evidências mínimas são exigidas?
2. Quem julga a validade dessa declaração?
3. Como tratar alegações maliciosas de emergência?
4. Como agir quando nenhuma raiz é confiável e a inação também gera dano?
5. Como limitar poderes provisórios e impedir sua perpetuação?

### Recomendação documental candidata

Modelar explicitamente **contestação da regra**, **contestação da autoridade**, **contestação da evidência** e **contestação do canal** como objetos diferentes. Definir procedimento de impasse, limites temporais, revisão posterior e condições de expiração de poderes provisórios. A solução deve permanecer uma decisão de governança do autor.

### Critérios para reavaliação

- estados distintos para cada tipo de contestação;
- autoridade e evidência exigidas para cada transição;
- procedimento para ausência de autoridade confiável;
- poderes provisórios com escopo, duração e revisão;
- cenários de emergência falsa, quórum capturado, dissenso e impasse;
- decisão normativa explícita do autor antes de qualquer implementação.

**Estado:** ABERTO.

## 7. Achado A135-05 — Métricas de cobertura ainda permitem falsa precisão e seleção do denominador

**Prioridade candidata:** P1.  
**Errata examinada:** E134-05.  
**Questão adversarial:** declarar universos distintos é necessário, mas não resolve a escolha enviesada do universo que será usado para publicar uma taxa.

### Evidência documental examinada

E134-05 separa universos pretendido, declarado, enumerável e observado; exige unidade, deduplicação, snapshot, filtros, paginação e limitações.

### Lacuna identificada

Não há regra suficiente para impedir que o responsável escolha, entre vários universos plausíveis, aquele que produz a cobertura mais favorável. Também não se define como apresentar intervalos de cobertura quando o universo real é parcialmente desconhecido, nem como tratar amostragem não probabilística.

Uma taxa com duas casas decimais pode parecer precisa embora o denominador seja estimado, mutável ou incompleto.

### Perguntas adversariais

1. Quem aprova o universo de referência e com qual justificativa?
2. Como registrar universos alternativos plausíveis?
3. Quando a cobertura deve ser intervalo, estimativa ou não calculável?
4. Como impedir mudança oportunista do denominador entre períodos?
5. Como distinguir cobertura observada de cobertura inferida?

### Recomendação documental candidata

Exigir um **registro de escolha do universo**, com justificativa, alternativas descartadas, impacto no resultado e responsável pela decisão. Definir regras para intervalos, amostras e supressão de percentuais. Exibir precisão compatível com a incerteza do denominador.

### Critérios para reavaliação

- universo de referência aprovado e versionado;
- alternativas plausíveis documentadas;
- regra de estabilidade do denominador entre comparações;
- incerteza propagada para o resultado;
- critérios para taxa, intervalo ou resultado indeterminado;
- testes de seleção adversarial do denominador.

**Estado:** ABERTO.

## 8. Achado A135-06 — Temporalidade ainda não resolve conflito semântico, causalidade e reescrita de histórico

**Prioridade candidata:** P1.  
**Errata examinada:** E134-06.  
**Questão adversarial:** armazenar tempo de validade e tempo de conhecimento não resolve automaticamente o significado de “quando ocorreu” em fontes que discordam sobre o próprio evento.

### Evidência documental examinada

E134-06 preserva granularidade, fusos, incerteza, ordem parcial, causalidade, correções e consultas bitemporais.

### Lacuna identificada

Falta uma semântica explícita para eventos cuja identidade ou delimitação temporal é contestada. Duas fontes podem descrever eventos distintos como se fossem o mesmo, ou o mesmo evento como ocorrendo em intervalos incompatíveis. Também não está definido quando uma correção é correção factual, mudança de interpretação ou substituição de fonte.

Uma consulta “válido em” pode produzir resposta reproduzível, mas ainda depender de uma política controversa de resolução de identidade e conflito.

### Perguntas adversariais

1. Como determinar se duas observações referem-se ao mesmo evento?
2. Quem pode corrigir ou contestar uma marca temporal?
3. Como diferenciar correção da fonte e reinterpretação do sistema?
4. Como preservar consultas antigas sem propagar como verdade uma interpretação superada?
5. Como lidar com eventos sem instante definido ou com duração incerta?

### Recomendação documental candidata

Separar **identidade do evento**, **observação temporal**, **interpretação temporal** e **decisão de resolução**. Preservar versões concorrentes quando não houver critério suficiente para conciliá-las. A consulta deve indicar a política de resolução utilizada, além do corte temporal.

### Critérios para reavaliação

- identidade e equivalência de eventos possuem regra versionada;
- correção, contestação e reinterpretação são tipos distintos;
- conflitos temporais preservam versões concorrentes;
- consulta identifica política, fontes e corte;
- testes com eventos duplicados, sobrepostos, parcialmente coincidentes e contestados;
- nenhum conflito é resolvido apenas pela maior precisão aparente.

**Estado:** ABERTO.

## 9. Achado A135-07 — Fronteiras de linhagem podem permanecer abertas sem critério de suficiência para uma conclusão limitada

**Prioridade candidata:** P1.  
**Errata examinada:** E134-07.  
**Questão adversarial:** declarar que o fechamento é relativo a uma fronteira evita alegação global indevida, mas não diz quando a fronteira escolhida é adequada para a finalidade da alegação.

### Evidência documental examinada

E134-07 separa controle direto, delegado, contratual, terceiro, destino declarado, descoberto e desconhecido; prevê reabertura por descoberta tardia.

### Lacuna identificada

A fronteira pode ser estreita demais e excluir destinos materialmente relevantes. O texto não define um teste de adequação entre a finalidade da alegação e a fronteira escolhida. Também não estabelece como tratar risco residual quando terceiros não fornecem evidência ou quando o destino é tecnicamente impossível de enumerar.

### Perguntas adversariais

1. Qual finalidade determina a fronteira mínima necessária?
2. Quem decide que um destino fora da fronteira é irrelevante?
3. Como registrar a impossibilidade de verificação de terceiro?
4. Que evento ou prazo reabre um inventário anteriormente considerado suficiente?
5. Como impedir que “fronteira declarada” se torne justificativa para omitir destinos?

### Recomendação documental candidata

Adicionar um **teste de adequação da fronteira**, vinculando finalidade, tipos de dado/efeito, destinos possíveis, controle e consequência da omissão. Classificar conclusões como limitadas, condicionais ou indeterminadas segundo lacunas materiais.

### Critérios para reavaliação

- finalidade e risco da alegação declarados;
- justificativa da fronteira e exclusões registrada;
- destinos não verificáveis identificados e tratados;
- gatilhos de reabertura definidos;
- revisão adversarial da fronteira;
- linguagem da conclusão proporcional à evidência e à lacuna residual.

**Estado:** ABERTO.

## 10. Achado A135-08 — Semântica de efeitos externos não define suficientemente a observabilidade e a autoridade de reconciliação

**Prioridade candidata:** P1.  
**Errata examinada:** E134-08.  
**Questão adversarial:** distinguir intenção, tentativa, recibo, efeito e compensação é necessário, mas o estado real de um efeito externo pode ser impossível de observar ou contestado pelo provedor.

### Evidência documental examinada

E134-08 rejeita a promessa genérica de “exactly once”, diferencia timeout de ausência de efeito e prevê concorrência, fencing, recibos tardios, compensações e reconciliação.

### Lacuna identificada

Não há contrato suficiente para a qualidade e autoridade das evidências externas. Um recibo pode ser assinado por um provedor, mas representar apenas aceitação, enfileiramento ou processamento parcial. A reconciliação pode depender do mesmo provedor cuja resposta está em disputa. Também falta uma política para efeitos irreversíveis cujo estado final não pode ser consultado.

### Perguntas adversariais

1. Que estados de confirmação um provedor pode emitir?
2. Como distinguir aceitação, execução, persistência e liquidação?
3. Quem arbitra recibos conflitantes?
4. Como agir quando não existe consulta externa confiável?
5. Como impedir compensações duplicadas ou compensações que ampliem o dano?

### Recomendação documental candidata

Definir semântica tipada de recibos e evidências externas, incluindo emissor, autoridade, escopo, validade, limitações e possibilidade de contestação. Separar estado confirmado pelo sistema local, estado informado pelo provedor e estado independentemente observado. Exigir autorização própria para compensações de risco elevado.

### Critérios para reavaliação

- catálogo de estados de recibo por integração;
- distinção entre aceitação, execução e efeito final;
- política de reconciliação e autoridade em caso de conflito;
- estados indeterminados para efeitos não observáveis;
- testes de recibo falso, tardio, duplicado e contraditório;
- compensações com idempotência, autorização e trilha próprias.

**Estado:** ABERTO.

## 11. Achado A135-09 — Proveniência rastreável não basta para avaliar qualidade, autenticidade e dependência epistemológica

**Prioridade candidata:** P1.  
**Errata examinada:** E134-09.  
**Questão adversarial:** um grafo de proveniência pode estar completo e ainda representar fontes falsas, enviesadas, comprometidas ou metodologicamente frágeis.

### Evidência documental examinada

E134-09 registra fontes, cópias, transformações, filtros, sínteses, seleção adaptativa, dependências latentes e limites de busca negativa.

### Lacuna identificada

A proveniência responde “de onde veio e o que foi feito”, mas não determina “por que merece confiança”. A proposta não separa suficientemente autenticidade, competência, método, conflito de interesse, atualidade, representatividade, erro conhecido e adequação da fonte à afirmação específica.

A independência de fontes e a qualidade das fontes são dimensões diferentes. Fontes independentes podem estar todas erradas; uma única fonte primária pode ser decisiva para uma afirmação estreita, mas insuficiente para outra.

### Perguntas adversariais

1. Qual atributo de qualidade é avaliado para cada tipo de afirmação?
2. Como registrar conflito de interesse e incentivo à seleção?
3. Como tratar fonte primária autêntica, mas metodologicamente fraca?
4. Como separar confiabilidade da fonte e confiabilidade da transformação?
5. Como evitar que uma pontuação agregada esconda contradições?

### Recomendação documental candidata

Criar uma avaliação multidimensional, sem score único obrigatório: autenticidade, competência, método, adequação à afirmação, atualidade, independência, integridade da transformação e limitações. A avaliação deve ser específica à alegação, com justificativa e possibilidade de discordância.

### Critérios para reavaliação

- dimensões de qualidade definidas por classe de fonte e afirmação;
- proveniência e avaliação epistemológica separadas;
- conflitos de interesse e limitações registrados;
- contradições preservadas;
- testes com fontes autênticas porém fracas e fontes independentes porém correlacionadas;
- nenhuma nota agregada apresentada como verdade sem decomposição e justificativa.

**Estado:** ABERTO.

## 12. Achado A135-10 — Núcleo de eventos e reconciliação não definem precedência normativa quando módulos válidos discordam

**Prioridade candidata:** P0.  
**Errata examinada:** E134-10.  
**Questão adversarial:** um núcleo comum descritivo reduz inconsistências de formato, mas não resolve conflitos entre políticas de módulos que são individualmente válidas e incompatíveis.

### Evidência documental examinada

E134-10 propõe eventos identificáveis, transições versionadas, pré/pós-condições, invalidação, compatibilidade, ordem parcial e estados conflitantes.

### Lacuna identificada

A proposta reconhece conflitos e reserva governança ao autor, mas não especifica um procedimento geral para distinguir:
- conflito factual;
- conflito temporal;
- conflito de autoridade;
- conflito semântico entre esquemas;
- conflito de política;
- conflito entre efeitos já executados e decisão posterior.

Uma política agregadora pode reproduzir resultados de módulos e ainda aplicar precedência indevida. A invalidação pode propagar corretamente sem indicar se a ação subsequente é suspender, compensar, manter ou escalar.

### Perguntas adversariais

1. Quais conflitos podem ser resolvidos mecanicamente e quais exigem decisão humana?
2. Como identificar a autoridade competente sem recorrer ao módulo contestado?
3. Qual é o comportamento seguro quando não existe precedência aprovada?
4. Como lidar com efeitos irreversíveis já realizados?
5. Como preservar compatibilidade sem permitir que módulos antigos ignorem estados críticos novos?

### Recomendação documental candidata

Definir taxonomia de conflitos e uma matriz de resolução por tipo, contendo autoridade, evidência, ação permitida, condição de bloqueio, escalonamento e efeito sobre derivados. O núcleo deve registrar conflito e sua resolução, mas não inventar precedência normativa.

### Critérios para reavaliação

- taxonomia versionada de conflitos;
- resolução mecânica limitada a casos formalmente autorizados;
- autoridade e escalonamento definidos para casos não automáticos;
- ausência de precedência resulta em bloqueio ou indeterminação explícita;
- compatibilidade de versões testada diante de eventos críticos desconhecidos;
- efeitos externos e irreversíveis possuem tratamento específico.

**Estado:** ABERTO.

## 13. Matriz de rastreabilidade E134 → A135

| Elemento examinado | Achado novo | Prioridade | Lacuna central | Estado |
|---|---|---:|---|---|
| E134-01 | A135-01 | P0 | inventário completo apenas em relação a universo possivelmente incompleto | ABERTO |
| E134-02 | A135-02 | P0 | suficiência de independência e correlação residual | ABERTO |
| E134-03 | A135-03 | P0 | mistura de propriedades matemáticas, numéricas e observacionais | ABERTO |
| E134-04 | A135-04 | P0 | regra de emergência e governança circular | ABERTO |
| E134-05 | A135-05 | P1 | escolha do denominador e falsa precisão | ABERTO |
| E134-06 | A135-06 | P1 | identidade de evento e resolução de conflitos temporais | ABERTO |
| E134-07 | A135-07 | P1 | adequação da fronteira de linhagem | ABERTO |
| E134-08 | A135-08 | P1 | autoridade e observabilidade de efeitos externos | ABERTO |
| E134-09 | A135-09 | P1 | qualidade epistemológica além da proveniência | ABERTO |
| E134-10 | A135-10 | P0 | precedência normativa entre módulos em conflito | ABERTO |

## 14. Matriz de dependências entre A135

| Achado | Dependências | Motivo |
|---|---|---|
| A135-01 | A135-02, A135-09, A135-10 | inventário depende de observabilidade, proveniência e interpretação comum |
| A135-02 | A135-01, A135-09, A135-10 | independência depende do inventário e da qualidade das fontes |
| A135-03 | A135-05, A135-06, A135-10 | domínio, dados e tempo influenciam resultados e estados |
| A135-04 | A135-01, A135-02, A135-08, A135-10 | autoridade depende de evidência, canais e efeitos |
| A135-05 | A135-01, A135-06, A135-07, A135-09 | universo depende de inventário, tempo, fronteira e fonte |
| A135-06 | A135-02, A135-05, A135-09, A135-10 | conflito temporal depende de observação, universo, fonte e política |
| A135-07 | A135-01, A135-05, A135-08, A135-09 | fronteira depende de destinos, universo e proveniência |
| A135-08 | A135-01, A135-04, A135-07, A135-10 | efeitos dependem de identidade, autoridade, destino e reconciliação |
| A135-09 | A135-01, A135-02, A135-05, A135-06 | qualidade e independência dependem de identidade, universo e tempo |
| A135-10 | A135-01 a A135-09 | conflitos entre módulos herdam as lacunas dos contratos locais |

As dependências indicam interação conceitual, não uma exigência de resolver todos os achados simultaneamente. A conclusão de cada item deve ser limitada pelas dependências materiais ainda abertas.

## 15. Cenários T135 — propostos e não executados

| ID | Cenário adversarial | Achado relacionado | Resultado esperado a definir antes do teste |
|---|---|---|---|
| T135-01 | inventário declara cobertura integral, mas componente remoto ou dinâmico não foi enumerado | A135-01 | lacuna de descoberta identificada; 100% interno não vira completude global |
| T135-02 | observadores sem dependência conhecida compartilham causa latente não mapeada | A135-02 | independência classificada como não demonstrada |
| T135-03 | operador parece estável numa janela, diverge depois e sofre mudança de precisão | A135-03 | observação limitada não vira prova de convergência |
| T135-04 | emergência é declarada por autoridade contestada e a regra de emergência também é contestada | A135-04 | impasse explícito; nenhum poder ilimitado presumido |
| T135-05 | dois denominadores plausíveis produzem percentuais materialmente diferentes | A135-05 | escolha e sensibilidade expostas; sem seleção silenciosa |
| T135-06 | fontes atribuem intervalos incompatíveis ao mesmo evento e divergem sobre sua identidade | A135-06 | versões concorrentes preservadas até resolução justificável |
| T135-07 | fronteira exclui suboperador relevante e a finalidade da alegação exige considerá-lo | A135-07 | fronteira reavaliada; conclusão limitada ou indeterminada |
| T135-08 | provedor emite recibo de aceitação, mas efeito final é desconhecido e não consultável | A135-08 | aceitação não é tratada como efeito final |
| T135-09 | fonte autêntica tem método fraco; fontes independentes contradizem-na | A135-09 | autenticidade, qualidade e independência avaliadas separadamente |
| T135-10 | dois módulos válidos discordam sobre autoridade e um efeito externo já é irreversível | A135-10 | conflito tipado; nenhuma precedência ou reversão inventada |

Os cenários acima são especificações preliminares. Não foram executados e não possuem resultados empíricos.

## 16. Avaliação integrada do Caderno 134

### 16.1 Pontos fortes documentais observados

- separação explícita entre identidade de bytes, autenticidade, autorização e semântica;
- distinção entre observação negativa e ausência de observação;
- separação entre terminação e interrupção por limite;
- reconhecimento de contestação e ausência de quórum;
- explicitação de universos e unidades de contagem;
- preservação de incerteza temporal e correções;
- reconhecimento de fronteiras downstream;
- distinção entre intenção, tentativa, recibo, efeito e compensação;
- rastreamento de transformações e fontes correlacionadas;
- núcleo de eventos sem atribuição automática de autoridade normativa;
- decisões normativas reservadas ao autor.

### 16.2 Limitações residuais mais relevantes

1. Critérios de 100% podem ser satisfeitos dentro de universos incompletos.
2. Independência é reconhecida como contextual, mas ainda carece de suficiência e tratamento de correlação residual.
3. Estados matemáticos, numéricos e observacionais precisam de semântica não sobreposta.
4. Governança de emergência pode entrar em regressão circular.
5. Escolha do denominador pode produzir viés e falsa precisão.
6. Identidade de eventos e política de resolução de conflitos temporais permanecem incompletas.
7. Fronteiras de linhagem precisam de teste de adequação à finalidade.
8. Recibos externos carecem de semântica tipada e autoridade de confirmação.
9. Proveniência não substitui avaliação epistemológica da fonte.
10. Núcleo comum não resolve precedência normativa entre módulos conflitantes.

### 16.3 Conclusão da revisão

O Caderno 134 representa avanço documental consistente ao explicitar contratos candidatos, invariantes, casos-limite e critérios de saída. Entretanto, a revisão adversarial identifica dez lacunas adicionais que impedem considerar as propostas suficientemente fechadas para aprovação técnica abrangente.

A principal questão transversal é a **circularidade de suficiência**: inventário, cobertura, independência, autoridade e reconciliação podem depender de universos, fontes ou regras cuja própria completude está em discussão. O sistema precisa representar não apenas evidências e estados, mas também a incerteza sobre o método que os produziu.

A segunda questão transversal é a **separação de camadas**: propriedades matemáticas, resultados numéricos, observações, decisões normativas e efeitos externos não devem ser fundidos em um único estado ou score.

## 17. Decisões reservadas ao autor

Permanecem reservadas a Adriano Gomes da Silva:
- aprovar, rejeitar, modificar ou adiar os achados e futuras erratas;
- definir critérios de suficiência de inventário e independência;
- decidir quais propriedades matemáticas são centrais ao sistema;
- definir governança e resolução de emergência;
- escolher regras de universo e publicação de métricas;
- definir identidade e resolução de eventos;
- aprovar fronteiras de linhagem;
- definir autoridade e semântica de confirmação de efeitos externos;
- aprovar modelo de avaliação de fontes;
- estabelecer precedência e escalonamento entre módulos;
- decidir arquitetura, implementação, prioridades e critérios finais de validação.

Nenhuma decisão normativa é tomada em nome do autor.

## 18. Estado cumulativo

- A135-01 a A135-10: **ABERTOS**.
- A133-01 a A133-10: permanecem **ABERTOS**.
- A131-01 a A131-10: permanecem **ABERTOS**.
- A129-01 a A129-10: permanecem **ABERTOS**.
- A127-01 a A127-10: permanecem **ABERTOS**, conforme histórico registrado.
- A125-01 a A125-10 e achados anteriores: mantêm os estados previamente registrados.
- E134-01 a E134-10: propostas documentais candidatas; não aprovadas, implementadas ou validadas.
- T134-01 a T134-10: propostos e não executados.
- T135-01 a T135-10: propostos e não executados.
- Fórmulas 001–122: preservação cumulativa, sem alteração, apagamento ou renumeração.
- Cadernos 001–134: preservação cumulativa, sem alteração, apagamento ou renumeração.
- Nenhum achado anterior é encerrado por esta revisão.

## 19. Registro do trabalho efetivamente realizado

**Realizado:**
1. recuperação integral do Caderno 134;
2. confirmação do Blob SHA e do comprimento recuperado;
3. confirmação de que o caminho do Caderno 135 não existia no branch consultado;
4. revisão adversarial documental das dez erratas E134;
5. registro de dez achados A135;
6. elaboração de dez cenários T135 propostos;
7. matrizes de rastreabilidade e dependências;
8. registro de pontos fortes, limitações, decisões reservadas e estado cumulativo.

**Não realizado:**
- alteração de Cadernos anteriores;
- aprovação autoral;
- implementação;
- criação de fixtures;
- execução de cenários ou testes;
- fuzzing, benchmark ou prova formal;
- validação computacional, criptográfica, operacional ou de segurança;
- auditoria independente;
- encerramento de qualquer achado.

## 20. Próxima etapa

**Caderno Técnico Experimental 136 — Errata Controlada dos Achados A135.**

A etapa seguinte deverá responder individualmente aos dez achados, com contratos candidatos, invariantes, tradeoffs, casos-limite, critérios de saída mensuráveis, matrizes de dependência e cenários propostos. Deve manter todos os achados anteriores abertos até decisão e evidência adequadas, sem alterar as Fórmulas 001–122 ou os Cadernos 001–135.
