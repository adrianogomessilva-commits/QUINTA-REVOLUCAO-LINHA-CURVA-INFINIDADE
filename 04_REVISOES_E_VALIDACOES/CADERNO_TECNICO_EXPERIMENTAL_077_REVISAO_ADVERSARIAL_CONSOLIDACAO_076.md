# Caderno Técnico Experimental 077 — Revisão adversarial da consolidação 076

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria independente nem execução de software  
**Objeto:** Caderno 076 — Errata controlada proposta para consolidação dos Cadernos 074 e 075  
**Escopo matemático:** LP racional contínua em forma padrão de minimização, primal/dual e certificado de Farkas para Az=b, z≥0.

## 1. Objetivo, fontes e limite

Esta revisão procura contraexemplos documentais à determinância e à implementabilidade da proposta 076. Foram examinados os portões P0–P12, taxonomia, matriz de claims, política de integrity, camada REPORT_* e fixtures D076-01 a D076-24, em confronto com os Cadernos 074 e 075 e com as decisões registradas para 068–072.

A revisão é documental. Não houve execução de parser, código, fixture, teste automatizado, fuzzing, benchmark ou revisão independente. As condições matemáticas primal, dual e Farkas foram reexaminadas conceitualmente; isso não equivale a uma nova prova formal independente.

## 2. Resultado executivo

A consolidação 076 resolve parte importante dos problemas anteriores, mas ainda não fecha um contrato implementável. Foram identificados **oito achados documentais**. Nenhum exige alterar as condições matemáticas fundamentais de LP/Farkas. Os bloqueios concentram-se em fronteiras entre fases, gramática, relatório e requisitos de implementação.

| ID | Achado | Gravidade documental | Situação |
|---|---|---|---|
| A077-01 | P3/P4: seleção da versão e validação do schema precisam de regra de fronteira completa | Alta | Aberto |
| A077-02 | P5: catálogo fechado de combinações proibidas não está materializado | Alta | Aberto |
| A077-03 | P6: gramática lexical e canonicalidade ainda se sobrepõem | Alta | Aberto |
| A077-04 | P7/P8/P9: leitura segura das dimensões e limites sem alocação não está operacionalizada | Alta | Aberto |
| A077-05 | P10: representação única de integrity carece de schema verificável explícito | Alta | Aberto |
| A077-06 | D076-13: o resultado depende de catálogo ainda não publicado | Alta | Aberto |
| A077-07 | REPORT_* não possui contrato de entrada, escopo e decisão suficientemente definido | Alta | Aberto |
| A077-08 | dual_y estrutural em PRIMAL_FEASIBILITY mantém dependência semântica residual e exige escopo de validação explícito | Média | Decisão versionada pendente |

## 3. Achados detalhados

### A077-01 — P3/P4: seleção do schema precisa preceder a validação de campos específicos

P3 propõe ler schema_id e schema_version sem interpretar campos específicos; P4 valida os campos conforme a versão selecionada. A separação é correta, mas faltam regras completas para:
- distinguir identificador ausente, vazio, de tipo errado ou sintaticamente malformado;
- tratar versão bem formada, mas desconhecida;
- selecionar um schema exato sem fallback, coerção ou tentativa de versões alternativas;
- definir quais campos mínimos podem ser lidos antes da seleção sem antecipar validação dependente do schema.

**Risco:** implementações podem validar campos segundo schemas diferentes ou classificar de modo divergente uma versão não reconhecida.

**Correção proposta:** definir um envelope-bootstrap mínimo, independente das versões, contendo apenas os campos de identificação necessários. P3 valida tipo e forma desses identificadores; se válidos, seleciona exatamente um schema. Identificador ausente/malformado resulta em REJECTED_MALFORMED; identificador bem formado sem schema suportado resulta em REJECTED_UNSUPPORTED_SCOPE. Só então P4 valida o restante segundo o schema selecionado. Proibir fallback e validação especulativa de campos de versões não selecionadas.

### A077-02 — P5: combinação conhecida proibida exige catálogo fechado e exaustivo

O Caderno 076 distingue identificador/escopo desconhecido (REJECTED_UNSUPPORTED_SCOPE) de combinação conhecida, mas estruturalmente proibida (REJECTED_MALFORMED). A regra depende, porém, de um “catálogo fechado” que não está publicado como tabela exaustiva.

**Risco:** um verificador pode classificar claim conhecido com certificate incompatível como MALFORMED, enquanto outro pode classificar a mesma combinação como UNSUPPORTED_SCOPE.

**Correção proposta:** publicar uma matriz enumerando todas as combinações admitidas e proibidas para cada schema_version: problem_class, convention_id, claim, certificate_type, target e statement_version. Para qualquer combinação de identificadores conhecidos mas não permitida, fixar um único resultado; para identificador desconhecido, UNSUPPORTED_SCOPE. Não deixar a classificação à interpretação livre do implementador.

### A077-03 — P6: lexicalidade e canonicalidade continuam sobrepostas

A seção 5.1 de 076 inclui cadeia racional que não corresponde à gramática lexical em REJECTED_MALFORMED. A seção 5.2 inclui como não canônicos exemplos como sinal positivo explícito, zeros à esquerda e -0/d. Sem uma gramática lexical ampla e formal, não fica determinado se esses exemplos são primeiro reconhecidos como racionais ou já rejeitados como sintaxe inválida.

**Risco:** a mesma cadeia pode resultar em REJECTED_MALFORMED ou REJECTED_NONCANONICAL_RATIONAL.

**Correção proposta:** especificar duas etapas formais:
1. **Reconhecimento lexical:** gramática permissiva, mas limitada, que identifica uma cadeia como tentativa de racional e define exatamente os tokens aceitos para numerador, barra e denominador.
2. **Canonicalidade:** para toda cadeia reconhecida, verificar sinal, zeros à esquerda, redução por MDC, denominador positivo e representação única de zero 0/1.

Uma cadeia fora da gramática de reconhecimento é MALFORMED. Uma cadeia reconhecida como fração, mas que viola uma regra canônica, é NONCANONICAL_RATIONAL. Casos como +1/2, 02/3, 2/4, 1/0, 1/-2 e -0/3 devem constar de uma tabela com classificação única; se algum deles for lexicalmente inválido por decisão do contrato, não pode simultaneamente aparecer como exemplo de não canonicalidade. Preservar coerência com o Caderno 072 por errata explícita.

### A077-04 — P7/P8/P9: validação dimensional segura precisa descrever o que é lido antes da alocação

P7 verifica admissibilidade de recursos; P8 verifica coerência dimensional sem alocação desnecessária; P9 confere formas materializadas. A intenção é adequada, mas não define como obter dimensões declaradas e contagens de elementos de estruturas aninhadas sem construir objetos potencialmente grandes.

**Risco:** um parser pode alocar matriz ou vetores antes de verificar limites, contrariando P7; outro pode declarar mismatch sem ter lido a estrutura inteira.

**Correção proposta:** exigir parsing incremental/streaming ou mecanismo equivalente com contadores limitados. Definir:
- limites de bytes e profundidade aplicados antes e durante parsing;
- leitura limitada de m, n e comprimentos de vetores;
- contagem de linhas/elementos da matriz sem alocação integral;
- interrupção imediata ao exceder limite;
- momento exato em que uma dimensão incompatível já está demonstrada;
- distinção entre estrutura incompleta/malformada e dimensão incompatível.

P8 só pode emitir DIMENSION_MISMATCH quando a incompatibilidade estiver demonstrada com os dados já lidos e dentro dos limites. P9 confirma a estrutura materializada após parsing seguro. Nenhuma fase pode exigir alocação integral antes do portão de recursos.

### A077-05 — P10: representação de integrity precisa de schema fechado, não apenas uma tripla de valores

A proposta indica a única representação permitida: status=NOT_PROVIDED, algorithm_id=UNSPECIFIED, digest=null. Ainda não explicita, em uma definição de schema verificável, os tipos JSON exatos, obrigatoriedade, proibição de campos extras, distinção entre null e ausência e localização precisa desses membros.

**Risco:** pacotes com campo omitido, string "null", algorithm_id=null ou campos adicionais podem ser aceitos de modo divergente.

**Correção proposta:** publicar a definição exata dos campos e tipos, incluindo obrigatoriedade, enumerações, nulabilidade, política de chaves extras e localização. Fixar uma única representação válida e fixtures para cada mutação. A regra deve esclarecer se digest precisa estar presente com valor null — como a proposta sugere — e rejeitar a omissão. Até isso existir, D076-14 é especificação incompleta, não teste executável.

### A077-06 — D076-13 não tem oráculo determinístico sem a matriz de P5

D076-13 espera REJECTED_MALFORMED para claim conhecido com combinação explicitamente proibida, “segundo catálogo fechado”. Esse catálogo não foi anexado ao Caderno 076 nem está completo nos documentos anteriores recuperados.

**Risco:** o fixture não tem entrada/oráculo suficiente para ser implementado e pode ser reclassificado após a escrita do código.

**Correção proposta:** transformar D076-13 em caso parametrizado por uma linha identificada da matriz de compatibilidade versionada. Incluir pacote de entrada integral, combinação proibida específica e justificativa. Até a matriz existir, marcar o fixture como BLOCKED_SPECIFICATION, não como fixture pronto para execução.

### A077-07 — REPORT_* não possui contrato de entrada, critérios nem proteção contra falso positivo

A camada separada de relatório é conceitualmente valiosa, mas 076 lista estados sem definir:
- quem fornece o texto e em que formato;
- quais afirmações do relatório são extraídas ou declaradas pelo produtor;
- como cada afirmação é vinculada ao claim, instância, convenção e versão;
- quais regras determinam extrapolação;
- como tratar linguagem ambígua, omissões, citações, condicionais e afirmações fora do escopo;
- se a classificação é determinística ou depende de análise linguística;
- como versionar regras e preservar evidências da decisão.

**Risco:** falso positivo de extrapolação ou falsa conformidade, além de misturar avaliação textual heurística com certificação matemática.

**Correção proposta:** não incluir REPORT_* no núcleo matemático 0.1.x. Se mantida, especificar módulo separado com entrada estruturada de afirmações, vínculo explícito ao certificado, taxonomia de escopo, regras determinísticas, evidência por afirmação, versão própria e estado INDETERMINATE quando não houver classificação segura. Texto livre não deve ser declarado conforme apenas por ausência de detecção automática de extrapolação. Uma camada futura pode sinalizar revisão humana sem alterar o estado matemático.

### A077-08 — dual_y estrutural em PRIMAL_FEASIBILITY continua sendo dependência desnecessária

076 esclarece que dual_y é exigido estruturalmente pelo contrato herdado, mas não participa do claim primal além de forma lexical e dimensão. Isso resolve a ambiguidade sobre a viabilidade dual, mas não elimina a dependência estrutural: um certificado primal suficiente pode ser recusado porque um campo irrelevante ao claim está ausente ou malformado.

**Risco:** a interface do claim não corresponde à sua suficiência matemática e amplia a superfície de rejeição sem ampliar a conclusão.

**Correção proposta:** manter a compatibilidade da versão 0.1.x se essa for a decisão histórica, mas declarar explicitamente que a exigência é uma restrição de formato herdada, não uma necessidade matemática. Criar requisito de migração para uma versão futura com LP_PRIMAL_ONLY, contendo fixtures de compatibilidade e política de transição. Não aceitar dual_y ausente na versão atual sem nova versão/errata aprovada.

## 4. Reexame das condições matemáticas

A revisão não identificou motivo documental para alterar as condições matemáticas fundamentais do escopo:

- Primal: Az=b e z≥0.
- Dual: Aᵀy≤c, com y livre em sinal.
- Para primal e dual viáveis: L=bᵀy, U=cᵀz, e L≤U.
- L=U certifica valor ótimo exato para a instância racional declarada.
- Farkas: Aᵀy≥0 e bᵀy<0 certificam inviabilidade de Az=b, z≥0, na convenção declarada.

A conferência é de consistência documental/conceitual. Não constitui demonstração formal independente, execução computacional ou auditoria externa.

## 5. Revisão dos fixtures D076

| Grupo | Resultado da revisão |
|---|---|
| D076-01 a D076-04 | Conceitualmente adequados; dependem de limites e parser com comportamento especificado |
| D076-05 e D076-06 | Precisam do envelope-bootstrap e regras exatas de P3/P4 |
| D076-07 | Depende do schema selecionado e da política fechada de campos |
| D076-08 e D076-09 | Bloqueados pela sobreposição lexical/canonicalidade |
| D076-10 e D076-11 | Dependem do protocolo seguro P7/P8/P9 e de perfil concreto |
| D076-12 e D076-13 | D076-13 bloqueado pela ausência da matriz fechada de P5 |
| D076-14 | Bloqueado pela falta de schema integral de integrity |
| D076-15 a D076-20 | Condições matemáticas e limites de claim coerentes documentalmente; ainda sem execução |
| D076-21 | Conceito adequado; requer política operacional de crescimento intermediário |
| D076-22 e D076-23 | Bloqueados como testes determinísticos enquanto REPORT_* não tiver contrato separado |
| D076-24 | Adequado como princípio de precedência; precisa de pares de entradas concretas para cada conflito de fases |

Os fixtures não foram executados. “Adequado documentalmente” não significa aprovado ou validado em software.

## 6. Matriz de resolução proposta

| Achado | Ação necessária | Condição para encerramento |
|---|---|---|
| A077-01 | Definir bootstrap e seleção exata de schema | Casos ausente/malformado/desconhecido com resultado único |
| A077-02 | Publicar matriz exaustiva de compatibilidade | Toda combinação relevante classificada |
| A077-03 | Separar gramática de reconhecimento e canonicalidade | Tabela de cadeias com resultado único |
| A077-04 | Especificar parser limitado e streaming | Prova documental de ordem sem alocação prematura + fixtures |
| A077-05 | Fechar schema integrity | Tipos, presença, nulabilidade e campos extras definidos |
| A077-06 | Parametrizar D076-13 pela matriz | Entrada integral e oráculo único |
| A077-07 | Isolar e especificar módulo de relatório | Contrato/versionamento próprios; estado indeterminado seguro |
| A077-08 | Registrar dívida de compatibilidade | Versão atual preservada e migração futura especificada |

## 7. Próximos passos

1. Preparar uma errata 078 para fechar, sem reescrever os documentos históricos, os pontos A077-01 a A077-06.
2. Tratar REPORT_* em especificação separada; não bloquear o núcleo matemático com análise de texto livre.
3. Registrar formalmente a dívida de desenho de dual_y e a migração versionada.
4. Construir matriz requisito–fase–estado–fixture–oráculo–evidência antes de congelar o contrato.
5. Reexaminar REF-070-01 a REF-070-04 e T071-01 a T071-12 contra a matriz final.
6. Só iniciar implementação depois de aprovação do contrato, limites concretos, gramática, serialização e ambiente reproduzível.

## 8. Estado real e preservação

**Realizado:** revisão documental adversarial do Caderno 076; oito achados documentais; reexame das condições matemáticas declaradas; avaliação dos 24 fixtures por grupos; propostas de resolução.

**Não realizado:** aprovação do contrato, implementação, parser, serializador, canonicalização byte a byte, digest, verificador, execução dos fixtures, testes automatizados, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** o Caderno 076 melhora substancialmente a estrutura, mas ainda não está pronto para congelamento ou implementação. Os achados 077 são bloqueios de especificação, não bugs observados em software. As condições matemáticas primal/dual/Farkas permanecem sem alteração nesta revisão.

**Preservação:** Fórmulas 001–122 e Cadernos 001–076 permanecem intactos. Nenhuma fórmula principal foi criada, alterada ou renumerada. Este Caderno 077 é cumulativo e não substitui registros anteriores.
