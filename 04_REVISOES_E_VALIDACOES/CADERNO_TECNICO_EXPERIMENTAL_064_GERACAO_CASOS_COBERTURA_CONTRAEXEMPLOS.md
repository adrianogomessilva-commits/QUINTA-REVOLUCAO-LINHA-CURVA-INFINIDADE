# Caderno Técnico Experimental 064 — Geração sistemática de casos, cobertura de testes e detecção de contraexemplos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio técnico:** GPT-6 — pesquisa, organização, formalização e análise  
**Natureza:** protocolo metodológico e especificação de testes  
**Relação:** continuidade dos Cadernos 057–063  
**Estado:** proposta documental; nenhum programa, teste automatizado, benchmark ou execução computacional é declarado neste caderno.

## 1. Objetivo

Estabelecer um procedimento reproduzível para procurar falhas nas definições, demonstrações condicionais, oráculos, classificadores e futuros verificadores do projeto. O protocolo deve procurar deliberadamente casos que contradigam propriedades esperadas, em vez de selecionar apenas exemplos favoráveis.

O objetivo não é confirmar previamente uma teoria. É delimitar onde uma afirmação vale, onde falha, quais hipóteses são indispensáveis e quando os dados não permitem decisão.

## 2. Princípios de teste

1. **Contraexemplo antes de confirmação:** para cada afirmação universal, tentar construir uma instância admissível que a viole.
2. **Domínio explícito:** registrar hipóteses, restrições, unidades, precisão, dimensão e condições de fronteira.
3. **Oráculo independente:** quando possível, comparar a saída do método sob teste com solução analítica, enumeração exata ou implementação independente.
4. **Separação de níveis:** erro de especificação, erro matemático, erro de implementação e limitação de recurso são classes distintas.
5. **Reprodutibilidade:** guardar semente, gerador, parâmetros, versão do código, ambiente e entrada minimizada.
6. **Resultado inconclusivo não é aprovação:** timeout, limite de memória ou oráculo indisponível geram estado indeterminado.
7. **Sem preenchimento artificial:** dado ausente, caso não testado ou propriedade não observada não recebe valor zero nem status de aprovado.
8. **Preservação histórica:** correções devem ser registradas com motivação, versão anterior, versão corrigida e impacto; não apagar silenciosamente o histórico.

## 3. Unidade de teste e contrato

Cada caso deve conter, no mínimo:

- identificador estável e versão;
- afirmação ou requisito sob teste;
- classe do caso: válido, inválido, fronteira, degenerado, adversarial ou recurso;
- domínio e pré-condições;
- entrada completa e representação canônica;
- resultado esperado ou propriedade a verificar;
- método/oráculo de referência e sua justificativa;
- tolerância, quando houver, previamente definida;
- semente e parâmetros do gerador, quando aplicáveis;
- resultado observado, estado e evidência;
- versão do programa, dependências e ambiente;
- redução/minimização, se houve;
- responsável pela revisão e decisão de encerramento.

Não usar uma única etiqueta “passou” para misturar validade matemática, conformidade do formato, desempenho e segurança.

## 4. Classes mínimas de geração

### 4.1 Casos estruturais
Gerar dimensões mínimas e pequenas, matrizes retangulares, sistemas com posto completo e deficiente, conjuntos vazios, unitários e com múltiplos elementos, respeitando o domínio de cada problema.

### 4.2 Fronteiras e degenerescências
Incluir zero, sinais positivos e negativos, igualdade exata em limites, intervalos de largura zero, parâmetros coincidentes, denominadores unitários, frações irredutíveis, soluções não únicas e casos próximos de singularidade. Um caso só é admissível se respeitar as hipóteses declaradas.

### 4.3 Casos adversariais
Incluir entradas malformadas, dimensões incompatíveis, vetores truncados, chaves duplicadas, frações não canônicas, números inteiros grandes, sinais trocados, certificados de outra instância e declarações de escopo incompatíveis.

### 4.4 Casos aleatórios e baseados em propriedades
Gerar entradas com sementes registradas. A geração aleatória complementa, mas não substitui, os casos analíticos e de fronteira. Distribuições e parâmetros devem ser publicados; não selecionar apenas sementes que produzam resultados convenientes.

### 4.5 Casos de recurso
Variar tamanho de entrada, dimensão, comprimento de numeradores/denominadores e profundidade de subdivisão. O resultado correto ao exceder limites é o estado de recurso definido pelo contrato, nunca uma resposta aproximada rotulada como exata.

## 5. Cobertura: o que medir

A cobertura deve ser multidimensional e apresentar denominadores explícitos:

- **requisitos:** requisitos testados / requisitos aplicáveis;
- **classes:** classes de entrada exercitadas / classes previstas;
- **fronteiras:** fronteiras testadas / fronteiras identificadas;
- **ramos:** ramos executados / ramos instrumentados, quando houver código;
- **propriedades:** propriedades verificadas / propriedades formalizadas;
- **falhas:** classes de falha provocadas / classes de falha previstas;
- **oráculos:** casos com referência independente / casos que exigem oráculo.

Cobertura de linhas ou ramos de código não demonstra correção matemática. Cobertura total de uma lista finita de testes não prova comportamento correto em todo o domínio.

## 6. Oráculos e hierarquia de confiança

Priorizar, conforme o problema:

1. solução analítica demonstrada sob hipóteses explícitas;
2. enumeração exaustiva exata em domínio finito pequeno;
3. aritmética racional exata ou intervalar certificada;
4. implementação independente, com independência documentada;
5. propriedades metamórficas válidas para transformações especificadas;
6. comparação numérica aproximada, com tolerância justificada.

Um segundo programa não é independente apenas por ter outro nome ou linguagem. Verificar independência de código, algoritmo, implementação, revisão, especificação e conjunto de testes, em linha com o Caderno 063. Oráculos que compartilham a mesma hipótese incorreta podem concordar e ainda assim falhar.

## 7. Testes metamórficos

Aplicar apenas transformações cuja consequência esperada esteja matematicamente justificada. Exemplos para problemas compatíveis:

- permutar a ordem de variáveis e permutar coerentemente as colunas;
- reordenar restrições sem alterar seu conteúdo;
- multiplicar uma igualdade por escalar não nulo, observando as condições do contrato;
- converter uma fração para forma equivalente e verificar a canonicalização;
- aplicar mudança de unidade coerente e verificar invariância da decisão;
- inverter orientação quando a especificação prevê troca controlada de rótulos;
- duplicar uma restrição e verificar se a semântica declarada permanece inalterada.

Não presumir que toda transformação preserva o resultado. Registrar a prova ou a condição que autoriza cada relação metamórfica.

## 8. Minimização de contraexemplos

Quando um caso falhar:

1. preservar a falha e a versão exata que a produziu;
2. reduzir dimensões, restrições, variáveis e tamanho dos números sem perder a falha;
3. simplificar frações e parâmetros mantendo a admissibilidade;
4. registrar cada redução e o critério de preservação;
5. produzir um caso mínimo ou declarar que a minimização não foi concluída;
6. transformar o contraexemplo em teste de regressão.

A minimização não pode alterar a classe do problema nem remover uma hipótese necessária sem registrar essa mudança.

## 9. Máquina de estados do resultado

- **PASS:** requisito observado e satisfeito no caso, com evidência.
- **FAIL:** violação reproduzida e vinculada ao requisito.
- **BLOCKED:** teste não executado por dependência ou pré-condição ausente.
- **INDETERMINATE:** evidência insuficiente, oráculo inconclusivo ou limite de recurso.
- **NOT_APPLICABLE:** caso fora do domínio, com justificativa.
- **INVALID_TEST:** o próprio caso ou expectativa de teste está mal especificado.

PASS vale somente para o caso e a versão testados; não equivale a prova universal.

## 10. Aplicação prioritária ao verificador racional (Cadernos 057–063)

Organizar a futura suíte em camadas:

- parser e esquema: formatos válidos, inválidos, chaves duplicadas e campos ausentes;
- canonicalidade: sinais, denominadores, gcd, zero único e representações rejeitadas;
- aritmética: operações, comparação, divisão por zero e crescimento de inteiros;
- dimensões: matrizes, vetores e certificados incompatíveis;
- LP primal-dual: viabilidade, desigualdade dual, limites e gap;
- Farkas: testemunhos válidos e inválidos sob a convenção documentada;
- integridade: digest correto, divergente ou ausente, após algoritmo de canonicalização ser efetivamente definido;
- recursos: limites de tamanho e encerramento seguro;
- diferencial: comparação com implementação realmente independente;
- segurança: entradas hostis, consumo excessivo e ausência de execução de conteúdo recebido.

Não inventar hashes válidos antes de congelar e implementar a serialização canônica. Não declarar testes do verificador executados enquanto não houver implementação e registro de execução.

## 11. Aplicação às propostas multiescalares

Para classificações P/A/U/NA e episódios P–A–P:

- testar escalas ordenadas, parcialmente ordenadas e incomparáveis;
- testar ausência confirmada apenas quando o protocolo de observação for suficiente;
- manter U quando a evidência não distinguir ausência de não detecção;
- variar resolução, limiar, janela e método de observação;
- testar se episódios mudam ao inserir ou retirar escalas;
- procurar contraexemplos para alegações de invariância, recorrência e equivalência;
- separar variação entre escalas de mudança temporal;
- não inferir causalidade a partir de padrão ou associação.

Para a Fórmula 122, incluir amostras com n=1, n pequeno, média próxima de zero e escalas sem interpretação de razão; nesses casos, bloquear CV quando suas condições não forem satisfeitas. A variância descritiva não deve ser confundida com estimador amostral.

## 12. Plano de execução por etapas

**Etapa A — congelar especificações:** selecionar requisitos e registrar pré-condições, invariantes e resultados esperados.

**Etapa B — construir catálogo:** preparar casos analíticos positivos, negativos, fronteiriços, degenerados e adversariais.

**Etapa C — definir oráculos:** documentar soluções exatas ou independentes e suas limitações.

**Etapa D — implementar geradores:** somente após especificação e ambiente disponíveis; guardar sementes e versões.

**Etapa E — executar e registrar:** armazenar logs integrais, estados, tempos, recursos e falhas.

**Etapa F — minimizar e corrigir:** reduzir contraexemplos, corrigir especificação ou implementação e criar regressões.

**Etapa G — revisão independente:** repetir casos críticos com implementação/oráculo independente e registrar divergências.

Nenhuma etapa posterior deve ser descrita como concluída antes de sua execução verificável.

## 13. Critérios de aceitação e refutação

Uma propriedade é aceita apenas dentro do domínio e das hipóteses para os quais há demonstração ou evidência suficiente. Um contraexemplo válido refuta a formulação universal correspondente, mas pode não refutar uma versão restrita com hipóteses adicionais justificadas. Ajustar hipóteses depois de observar a falha exige transparência e novo teste; não é permitido redefinir retroativamente o caso para fazê-lo desaparecer.

Critérios mínimos para encerrar um ciclo:
- especificação versionada;
- casos e oráculos identificados;
- resultados reproduzíveis;
- falhas abertas explicitadas;
- contraexemplos minimizados ou estado de minimização declarado;
- regressões incluídas;
- limitações e escopo documentados;
- revisão independente quando exigida pelo risco.

## 14. Limitações

Este caderno é um protocolo, não uma implementação. Não apresenta cobertura medida, taxa de falhas, benchmark, prova nova ou validação computacional. A geração de casos pode deixar regiões do domínio sem cobertura; testes aleatórios podem não atingir eventos raros; oráculos podem compartilhar erros; e a minimização pode ser custosa ou não terminar.

## 15. Relação com os cadernos anteriores

- Cadernos 057–062: certificados, formato, conformidade, aritmética racional e arquitetura do verificador.
- Caderno 063: comparação entre implementações independentes.
- Caderno 064: geração sistemática, cobertura, contraexemplos, minimização e regressão.

O Caderno 064 complementa o 063: primeiro se define como produzir casos capazes de expor falhas; depois se compara a resposta de implementações independentes nesses mesmos casos.

## 16. Estado final e integridade histórica

**Estado:** protocolo metodológico documental. Os geradores, testes automatizados, métricas de cobertura, minimizador, verificadores e comparações descritos ainda não foram implementados ou executados neste caderno.

Nenhuma fórmula principal nova foi criada. As Fórmulas 001–122 permanecem preservadas. Os Cadernos 001–063 permanecem preservados. Este documento não altera seus resultados nem converte planos anteriores em testes executados.

**Próxima etapa técnica recomendada:** converter primeiro os contratos dos Cadernos 058–063 em uma matriz de requisitos e casos de referência; em seguida, quando o ambiente de execução estiver disponível, implementar o menor núcleo testável sem contornar limites de execução ou declarar resultados não observados.
