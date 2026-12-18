# Caderno Técnico Experimental 017 — Protocolo integrado de reprodução, validação e continuidade por fases

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, formalização e auditoria:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** protocolo metodológico prospectivo; não contém novos resultados numéricos, não reproduz os Cadernos 012–015 e não declara validação empírica.

## 1. Finalidade

Organizar a continuidade integrada do projeto sem reduzir a investigação a uma única família de testes. O protocolo articula: (A) preservação e recuperação conceitual; (B) consistência matemática; (C) reprodução computacional; (D) validação estatística; (E) comparação interdisciplinar; (F) arquitetura e aplicações tecnológicas; (G) documentação, governança e revisão.

O objetivo imediato é transformar as pendências dos Cadernos 012–016 em um plano auditável. O protocolo não altera fórmulas anteriores, não atribui resultados ainda não calculados e não presume que uma mesma técnica seja adequada a todos os domínios.

## 2. Regra de separação entre reprodução e aperfeiçoamento

Toda continuidade experimental deve manter duas trilhas distintas:

1. **Reprodução histórica fiel:** tentar reconstruir exatamente o procedimento descrito nos Cadernos 012–015, usando código, parâmetros, sementes e decisões originais quando recuperados. Se um elemento não puder ser recuperado, registrar a lacuna; não preencher por suposição.
2. **Experimento aperfeiçoado:** propor mudanças metodológicas em protocolo separado, com versão, justificativa e comparação explícita. Não substituir retroativamente o resultado histórico pelo resultado aperfeiçoado.

Uma reprodução que não coincide com os resultados anteriores deve gerar investigação de divergência, não ajuste silencioso até obter concordância.

## 3. Perguntas centrais e hipóteses testáveis

- **Q1 — Calibração:** sob cada processo nulo especificado, a taxa de falso positivo do método permanece compatível com o nível nominal α?
- **Q2 — Potência:** sob alternativas geradas e conhecidas, qual é a probabilidade de detecção, e como varia com tamanho amostral, persistência, intensidade e defasagem?
- **Q3 — Fidelidade dos controles:** cada surrogate preserva as propriedades exigidas pela hipótese nula declarada?
- **Q4 — Robustez:** tendências, sazonalidade, quebras, heterocedasticidade, caudas pesadas, assimetria e não estacionariedade alteram a calibração?
- **Q5 — Utilidade para as Fórmulas 119–122:** a classificação P/A/U/NA, a identificação de episódios e as medidas de intensidade acrescentam informação estável além de baselines definidos previamente?

Não existe hipótese universal de que deslocamento circular, phase randomization, IAAFT ou bootstrap em blocos seja sempre o melhor método. Cada procedimento deve ser avaliado apenas sob a hipótese nula que efetivamente representa.

## 4. Matriz experimental mínima

### 4.1 Processos geradores

Incluir, em blocos separados:
- AR(1) estacionário com persistência baixa, moderada, alta e próxima do limite estacionário;
- inovações gaussianas e t de Student, com graus de liberdade informados;
- inovações assimétricas;
- variância condicional variável;
- tendência determinística e estocástica;
- sazonalidade conhecida;
- uma ou mais quebras estruturais;
- relações cruzadas contemporâneas e defasadas;
- alternativas não lineares, somente com estatística e hipótese definidas antes da simulação.

As equações, distribuições, parâmetros, inicialização, burn-in e normalização devem constar no manifesto de cada cenário. Não misturar cenários distintos numa única taxa agregada.

### 4.2 Métodos comparados

- Pearson convencional como referência descritiva, sem pressupor independência temporal;
- deslocamento circular, com hipótese de invariância e conjunto elegível explicitados;
- phase randomization, com condições de preservação espectral declaradas;
- IAAFT, com critério de convergência e erros de fidelidade registrados;
- bootstrap em blocos, com regra de escolha do comprimento do bloco;
- testes baseados em modelos nulos adequados ao processo gerador, quando aplicável.

Comparações devem ser pareadas quando os métodos puderem usar as mesmas séries geradas. Quando isso não for possível, declarar a diferença de desenho e não interpretar pequenas diferenças como superioridade.

### 4.3 Parâmetros e dimensões

Variar separadamente tamanho amostral, persistência, intensidade do efeito, defasagem, quantidade de surrogates, número de repetições e configuração de pré-processamento. Uma análise fatorial completa pode ficar excessivamente grande; usar desenho em etapas, registrando a razão de cada redução.

## 5. Regras inferenciais e de qualidade

1. Fixar a hipótese nula, estatística de teste, nível α e regra de decisão antes de examinar os resultados.
2. Informar semente mestre, gerador pseudoaleatório, versão das bibliotecas e derivação determinística das sementes por cenário/repetição.
3. Registrar se os surrogates são amostrados com ou sem reposição, quantas configurações distintas existem e como empates são tratados.
4. Informar a fórmula do valor-p e justificar a distribuição de referência. A correção de Monte Carlo não torna válida uma hipótese nula inadequada.
5. Reportar contagens brutas, taxas, intervalos de incerteza e número de repetições; não apresentar apenas percentuais.
6. Distinguir erro Monte Carlo da incerteza do fenômeno e da incerteza do modelo.
7. Verificar multiplicidade quando houver busca simultânea de escalas, pares, limiares, defasagens ou episódios.
8. Definir critérios de falha e diagnósticos antes da execução; não escolher parâmetros retrospectivamente para melhorar resultados.
9. Conservar resultados desfavoráveis, falhas de convergência e cenários sem poder de detecção.
10. Código, dados derivados, manifesto e instruções devem permitir execução independente; nunca registrar como reproduzido o que não foi efetivamente executado.

## 6. Diagnósticos de fidelidade dos surrogates

Para cada método e cenário, avaliar:
- distribuição marginal e quantis;
- média, variância e assimetria;
- autocorrelação por defasagem;
- espectro e potência por frequência;
- efeitos de borda e descontinuidades;
- convergência e número de configurações distintas;
- dependência residual entre estatística observada e distribuição surrogate.

A fidelidade é relativa à hipótese nula. Preservar o espectro não garante preservar distribuição marginal; preservar distribuição marginal não garante preservar dependência temporal. Nenhum diagnóstico isolado certifica a validade do teste.

## 7. Relação com as Fórmulas 119–122

- **119 — Perfil multiescalar da relação:** cada estado P/A/U/NA deve guardar método, resolução, sensibilidade, incerteza e domínio de validade. A ausência A só se aplica à relação-alvo e ao alcance operacional do protocolo.
- **120 — Comparação da relação reaparecida:** comparar intensidade, direção e configuração somente quando medidas e escalas forem compatíveis. Registrar separadamente a incerteza do detector.
- **121 — Recorrência de episódios:** comparar regras de enumeração e sobreposição; não equiparar triplos combinatórios a eventos independentes. A dependência entre episódios deve ser estimada ou tratada explicitamente.
- **122 — Variabilidade das intensidades:** separar variação do fenômeno, erro de medição e erro de classificação. Usar média, variância, desvio-padrão ou CV somente quando suas condições de interpretação forem satisfeitas.

Este protocolo não introduz uma nova fórmula numerada. A prioridade é verificar se as estruturas já propostas são coerentes, reproduzíveis e úteis.

## 8. Continuidade de todas as fases

### Fase I — Fundamentos e recuperação histórica
Recuperar registros originais, preservar as versões recuperadas como tais, construir glossário integral e resolver ambiguidades conceituais com o autor. Não reconstruir lacunas como se fossem transcrição literal.

### Fase II — Formalização matemática
Revisar domínios, conjuntos, índices, operadores, condições de existência, equivalência, unidades e casos-limite. Distinguir notação autoral de convenções matemáticas já estabelecidas. Procurar contraexemplos e inconsistências antes de ampliar a sequência.

### Fase III — Reprodução computacional
Priorizar reprodução fiel dos Cadernos 014 e 015; depois auditar 012 e 013. Código e sementes ausentes são pendências, não autorização para inventar uma reprodução.

### Fase IV — Validação estatística
Comparar métodos sob nulos e alternativas conhecidos; medir calibração, potência, fidelidade, sensibilidade, especificidade, incerteza e multiplicidade. Não inferir causalidade a partir de associação.

### Fase V — Aplicações interdisciplinares
Selecionar perguntas em clima/oceanografia, biologia/ecologia, economia, física/materiais e sistemas complexos. Para cada domínio, definir unidades, escalas, dados, método de referência e hipótese nula própria. A aplicação deve poder concluir que a proposta não acrescenta valor.

### Fase VI — Arquitetura tecnológica e segurança
Traduzir apenas componentes suficientemente definidos em especificações de software, dados, interfaces e testes. Segurança deve ser avaliada em ambientes de laboratório e aplicações não sensíveis, com revisão independente quando houver implementação real. Não declarar segurança criptográfica sem modelo de ameaça, análise formal e testes apropriados.

### Fase VII — Documentação, revisão e transferência
Manter cadernos incrementais, histórico de versões, fontes, dados, código, limitações e decisões. Separar documentação de pesquisa de relatório final; publicar conclusões proporcionais à evidência.

As fases são interdependentes e podem avançar em paralelo, mas nenhuma etapa posterior elimina as exigências de validação das anteriores.

## 9. Critérios para avançar, revisar ou interromper

- **Avançar:** especificação suficiente, dados adequados, protocolo prévio e resultados reproduzidos.
- **Revisar:** divergência entre reprodução e registro, baixa fidelidade do surrogate, sensibilidade excessiva ou ambiguidade matemática.
- **Suspender uma alegação:** evidência insuficiente, pressuposto violado ou desempenho incompatível com o critério previamente definido.
- **Não avançar para aplicação:** quando o método não superar ou complementar de modo justificável os baselines pertinentes.

Resultado negativo ou inconclusivo é resultado de pesquisa e deve permanecer no histórico.

## 10. Próxima ordem operacional

1. Inventariar e recuperar código, sementes e ambientes dos Cadernos 012–015.
2. Reproduzir 014 e 015 sem alterar seus procedimentos; documentar impossibilidades e divergências.
3. Criar uma segunda versão experimental com desenho melhor especificado, mantendo-a separada da reprodução histórica.
4. Auditar 012–013 e a comparabilidade entre os métodos.
5. Rever formalmente as Fórmulas 119–122 à luz dos resultados, sem renumerar nem alterar registros anteriores.
6. Retomar a recuperação dos registros 001–118 e o glossário completo.
7. Expandir as aplicações interdisciplinares somente com protocolos específicos por domínio.
8. Atualizar o Registro Mestre e os índices a cada avanço verificável.

## 11. Limites e declaração de integridade

Este caderno é um protocolo prospectivo. Não contém resultados de simulação, recálculos, novas validações ou demonstração de superioridade. A disponibilidade de ferramentas de cálculo é uma condição operacional: se a execução não puder ser realizada, a tarefa permanece pendente e não deve ser simulada por narrativa.

**Princípio final:** aperfeiçoar todas as fases significa fortalecer fundamentos, métodos, evidências e aplicações — inclusive corrigindo ou abandonando hipóteses que não resistam aos testes. A sequência histórica permanece preservada.
