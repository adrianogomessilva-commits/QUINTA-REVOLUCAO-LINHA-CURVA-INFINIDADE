# Caderno Técnico Experimental 063 — Comparação entre implementações independentes

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** ChatGPT (GPT-6)  
**Natureza:** protocolo de comparação, teste diferencial e análise de divergências  
**Dependências:** Cadernos 057–062  
**Status:** protocolo metodológico proposto; nenhuma implementação foi comparada ou executada neste caderno.

## 1. Objetivo

Definir como comparar dois ou mais verificadores que afirmem conferir os mesmos certificados matemáticos. O propósito é identificar divergências, erros comuns e diferenças de interpretação sem presumir que a concordância entre programas prove correção absoluta.

A comparação só é válida quando as implementações recebem:
- a mesma instância matemática;
- o mesmo pacote de certificado;
- a mesma versão do formato;
- as mesmas convenções de sinal e orientação;
- o mesmo escopo de problema;
- limites de recursos suficientemente documentados.

Se algum desses elementos divergir, a diferença de saída pode decorrer de configurações distintas, e não de erro matemático.

## 2. Princípio de independência

Duas implementações não são independentes apenas porque usam linguagens, autores ou computadores diferentes. A independência precisa ser avaliada por dimensões:

1. **Independência de código:** bases de código distintas, sem cópia de módulos críticos.
2. **Independência de implementação:** decisões algorítmicas próprias para parsing, aritmética e verificação.
3. **Independência de revisão:** revisores que não dependam apenas da documentação ou conclusão do primeiro produtor.
4. **Independência de ambiente:** ferramentas, compiladores e dependências diferentes quando isso for viável e relevante.
5. **Independência de especificação:** avaliação crítica de ambiguidades na especificação, em vez de replicá-la mecanicamente.
6. **Independência de teste:** parte dos vetores de teste deve ser construída por pessoa ou processo diferente dos implementadores.

A independência completa pode não ser alcançável. Toda dependência compartilhada deve ser registrada.

## 3. Modelo de comparação

Para cada pacote (x), cada implementação (V_j) retorna um estado (s_j(x)), uma trilha de decisão (a_j(x)) e, quando permitido, valores intermediários (m_j(x)).

- (x): pacote de entrada comum.
- (V_j): implementação identificada pelo índice (j).
- (s_j(x)): estado final emitido.
- (a_j(x)): sequência de etapas, validações e motivos.
- (m_j(x)): valores intermediários verificáveis, como (L), (U) e (G).
- (j): índice da implementação comparada.

A comparação não deve limitar-se ao estado final. Dois verificadores podem emitir o mesmo estado por caminhos diferentes; um erro pode ficar oculto se apenas a etiqueta final for observada.

## 4. Classes de concordância e divergência

| Classe | Descrição | Tratamento |
|---|---|---|
| Concordância integral | Mesmo estado, mesmos valores racionais e mesmas razões matemáticas | Registrar; não tratar como prova absoluta |
| Concordância de estado | Mesmo estado, mas trilhas ou representações intermediárias diferem | Investigar equivalência das trilhas |
| Divergência de estado | Estados finais incompatíveis | Bloquear aprovação conjunta e abrir investigação |
| Divergência numérica exata | Valores racionais diferentes para a mesma expressão declarada | Bloquear; localizar parsing, dimensão ou aritmética |
| Divergência de escopo | Uma implementação suporta e outra não suporta a classe | Não classificar como desacordo matemático |
| Divergência por recurso | Uma conclui e outra atinge limite documentado | Registrar como inconclusivo para a implementação limitada |
| Divergência de especificação | Implementações interpretam diferentemente requisito ambíguo | Suspender o caso; revisar e versionar a especificação |

A concordância integral é evidência de consistência entre implementações, não certificado de que ambas estejam corretas.

## 5. Conjunto de testes comparativos

### 5.1 Vetores positivos

Devem incluir:
- ótimo LP exato com primal e dual viáveis e objetivos iguais;
- intervalo de otimalidade com gap positivo;
- testemunho de inviabilidade Farkas válido;
- frações negativas, positivas, inteiras e próprias;
- operações com cancelamento cruzado;
- matrizes com dimensões pequenas e médias;
- valores racionais grandes, dentro dos limites declarados.

### 5.2 Vetores negativos

Devem incluir:
- igualdade primal violada;
- variável primal negativa;
- desigualdade dual violada;
- testemunho Farkas que falha em uma condição;
- gap negativo;
- dimensão incompatível;
- denominador zero ou negativo;
- fração não reduzida;
- zero em forma não canônica;
- chave duplicada;
- vetor truncado;
- digest divergente;
- classe de problema não suportada.

### 5.3 Vetores de limite

Devem incluir entradas próximas aos limites configurados:
- pacote imediatamente abaixo e acima do limite de bytes;
- numerador e denominador próximos do máximo de dígitos;
- dimensões no limite e uma unidade acima;
- operação que provoca crescimento elevado de inteiros;
- caso que atinge tempo, memória ou contagem máxima de operações.

Resultado esperado em limite excedido: indeterminação de recurso, nunca aprovação parcial.

## 6. Testes diferenciais e propriedades metamórficas

Além de executar o mesmo vetor em todos os verificadores, aplicar transformações cujo efeito matemático seja conhecido.

### 6.1 Permutação de variáveis

Uma permutação consistente das colunas de (A), dos coeficientes de (c) e das coordenadas de (z) preserva o problema representado. A saída matemática deve permanecer equivalente.

### 6.2 Escalonamento por fator positivo

Multiplicar uma igualdade por racional não nulo e ajustar o lado direito de forma consistente preserva a igualdade. Para desigualdades, a multiplicação deve respeitar o sinal: fator positivo preserva a orientação; fator negativo inverte-a.

### 6.3 Reordenação de restrições

Reordenar linhas de uma representação equivalente, mantendo (b) e demais dados alinhados, não deve alterar a conclusão matemática.

### 6.4 Transformação bijetiva de representação racional

Representações matematicamente iguais devem ter o mesmo valor interno após a fronteira canônica. Na entrada externa estrita, formas não canônicas devem ser rejeitadas conforme o contrato; não se deve confundir equivalência matemática com aceitação sintática.

### 6.5 Mudança de escala de unidade

Quando a transformação de unidade for matematicamente válida e aplicada de modo consistente a toda a instância, a classificação deve ser preservada ou transformada conforme a regra formal. Cada transformação deve ser especificada por caso, não presumida universalmente.

Testes metamórficos podem revelar inconsistências, mas não substituem provas ou vetores de referência independentes.

## 7. Oráculo de referência e prevenção de erros compartilhados

Um oráculo de referência deve ser o mais simples possível e independente do código sob teste. Para instâncias pequenas, usar:
- cálculos racionais manuais revisados;
- enumeração exata quando matematicamente suficiente;
- demonstrações algébricas curtas;
- soluções construídas com resultado conhecido;
- verificação por terceira implementação ou revisor.

Não usar uma implementação como oráculo para validar outra sem justificar por que ela própria é confiável.

**Risco de erro comum:** duas implementações podem concordar porque copiaram a mesma especificação ambígua, o mesmo algoritmo defeituoso, a mesma biblioteca, o mesmo vetor errado ou a mesma convenção de sinal equivocada. O protocolo deve registrar dependências compartilhadas e criar testes que ataquem essas hipóteses.

## 8. Métricas de comparação

Para (N) pacotes comuns, pode-se descrever a taxa de concordância de estado:

[
C_s=rac{1}{N}sum_{i=1}^{N}mathbf 1[s_1(x_i)=s_2(x_i)].
]

- (N): número de pacotes efetivamente executados por ambas as implementações.
- (x_i): pacote de índice (i).
- (s_1,s_2): estados finais dos verificadores 1 e 2.
- (mathbf 1[cdot]): indicador igual a 1 quando a condição é verdadeira e 0 caso contrário.
- (C_s): proporção descritiva de concordância de estados.

A métrica não mede verdade matemática, não avalia a gravidade dos erros e pode ocultar divergências nos valores intermediários. Deve ser acompanhada de:
- matriz de confusão dos estados;
- contagem por classe de teste;
- comparação exata de (L,U,G);
- taxa de divergência por módulo;
- taxa de rejeição correta de entradas inválidas;
- taxa de casos inconclusivos por recursos;
- tempo e memória, reportados separadamente.

Se os estados forem categóricos e houver múltiplos verificadores, medidas de concordância ajustada ao acaso podem ser exploradas, mas não substituem análise caso a caso nem resolvem erros compartilhados.

## 9. Protocolo de execução e registro

Para cada rodada:

1. congelar versões dos pacotes de teste e da especificação;
2. identificar cada implementação por versão e digest do código/build;
3. registrar linguagem, compilador, dependências e ambiente;
4. executar a mesma entrada em cada implementação;
5. preservar saídas brutas e logs relevantes;
6. comparar estado, valores intermediários e trilha;
7. classificar cada divergência;
8. reproduzir a divergência em ambiente controlado;
9. corrigir somente com mudança versionada;
10. repetir a suíte completa após cada correção.

A execução deve ser determinística quando o problema não exigir aleatoriedade. Se houver aleatoriedade, registrar semente, gerador e política de amostragem.

## 10. Procedimento para divergências

Ao detectar divergência:

- não escolher automaticamente a maioria;
- não considerar o programa mais rápido como correto;
- congelar o vetor e as versões;
- reduzir o caso até obter exemplo mínimo reproduzível;
- verificar parsing e canonicalidade;
- verificar dimensões e convenções;
- recalcular as expressões com racional exato;
- consultar o oráculo independente;
- determinar se a causa está na especificação, implementação, ambiente ou teste;
- publicar a correção e o caso de regressão.

Se a especificação for ambígua, suspender a classificação até uma revisão versionada. Não alterar retroativamente a regra sem registrar a mudança.

## 11. Critérios de aceitação

A comparação só pode ser considerada satisfatória para uma versão e um escopo definidos quando:
- todos os vetores comuns tiverem sido executados;
- os casos de referência independentes tiverem resultados concordantes;
- nenhuma divergência matemática permanecer sem explicação;
- todos os casos inválidos previstos forem rejeitados;
- limites de recursos produzirem indeterminação segura;
- testes metamórficos aplicáveis preservarem as propriedades previstas;
- dependências e riscos de erros compartilhados estiverem documentados;
- uma revisão externa ou independente tiver examinado os resultados.

Mesmo então, a conclusão deve ser restrita à versão, classe matemática, faixa de entradas e ambiente testados.

## 12. Glossário

- **Teste diferencial:** execução da mesma entrada em implementações distintas e comparação das saídas.
- **Teste metamórfico:** transformação controlada da entrada cuja relação esperada com a saída é conhecida.
- **Oráculo:** fonte independente de resultado esperado para um teste.
- **Erro compartilhado:** falha reproduzida por implementações diferentes devido a uma mesma premissa, dependência ou especificação defeituosa.
- **Concordância integral:** igualdade de estado, valores relevantes e justificativa matemática.
- **Matriz de confusão:** tabela que contabiliza concordâncias e divergências entre categorias.
- **Build:** artefato executável produzido a partir de código e dependências.
- (C_s): taxa descritiva de concordância de estados.
- (N): número de casos executados por todas as implementações comparadas.
- (x_i): pacote de teste de índice (i).
- (s_j(x_i)): estado emitido pela implementação (j) para o caso (i).
- (mathbf 1[cdot]): função indicadora.

## 13. Estado final

**Concluído neste caderno:** protocolo comparativo, taxonomia de divergências, classes de vetores, testes metamórficos, critérios de independência, métrica descritiva e processo de investigação.

**Não realizado:** nenhuma implementação comparada, nenhuma execução diferencial, nenhuma medição de concordância, nenhum benchmark, nenhuma auditoria externa e nenhuma validação computacional.

**Preservação:** Fórmulas 001–122 e Cadernos 001–062 preservados. Este caderno não cria fórmula principal; a expressão (C_s) é apenas uma métrica operacional de comparação documental e não altera a sequência principal.
