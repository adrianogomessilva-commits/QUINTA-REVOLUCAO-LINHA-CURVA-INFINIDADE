# Caderno Técnico Experimental 073 — Revisão adversarial da errata LP/Farkas 072

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é aprovação, congelamento, implementação ou auditoria independente  
**Base examinada:** Cadernos 057–072, com foco nos contratos 068, 071 e na errata 072  
**Escopo:** LP racional contínua em forma padrão de minimização e certificado de inviabilidade de Farkas.

## 1. Objetivo e limites

Tentar refutar ou enfraquecer o contrato proposto no Caderno 072 antes de qualquer congelamento. A revisão procura ambiguidades, dependências desnecessárias, estados mal definidos, vetores ausentes e condições que poderiam permitir uma conclusão incorreta ou impedir uma conclusão válida.

A revisão é documental e lógico-matemática. Não executa parser, serializador, verificador, testes automatizados, fuzzing ou benchmark. Não equivale a revisão independente externa. Os achados abaixo são hipóteses de falha ou decisões pendentes, não defeitos observados em software.

## 2. Base matemática reexaminada

Para
\[
\min c^{\mathsf T}z\quad\text{sujeito a}\quad Az=b,\quad z\geq0,
\]
o dual adotado é
\[
\max b^{\mathsf T}y\quad\text{sujeito a}\quad A^{\mathsf T}y\leq c,
\]
com y livre em sinal. Se primal e dual forem viáveis, a dualidade fraca exige
\[
b^{\mathsf T}y\leq c^{\mathsf T}z.
\]
A igualdade dos objetivos certifica otimalidade para a instância declarada, sob as condições indicadas.

Para inviabilidade de \(Az=b,z\geq0\), a convenção de Farkas examinada é
\[
A^{\mathsf T}y\geq0,\qquad b^{\mathsf T}y<0.
\]
As orientações dos sinais são consistentes com a convenção declarada. Os exemplos REF-070 continuam conferíveis algebricamente à mão, mas não foram executados em software.

## 3. Achados adversariais

### A073-01 — Dependência estrutural de dual_y em PRIMAL_FEASIBILITY
**Severidade:** média | **Classe:** economia de dados e disponibilidade.

O claim PRIMAL_FEASIBILITY só exige verificar \(Az=b\) e \(z\geq0\), mas o tipo LP_PRIMAL_DUAL obriga a presença de dual_y, sua representação racional canônica e sua dimensão. Assim, um vetor dual ausente, malformado ou de dimensão incorreta bloqueia uma conclusão primal que, matematicamente, não depende dele.

A regra é internamente consistente com o contrato 0.1.x e foi assumida deliberadamente por compatibilidade; não é contradição matemática. É, porém, uma dependência de disponibilidade evitável. **Recomendação:** manter a decisão atual explicitamente como dívida de desenho e considerar LP_PRIMAL_ONLY em versão futura, com novo tipo, versão e fixtures. Não aceitar os dois tipos como equivalentes na mesma versão.

### A073-02 — Limites operacionais ainda não definidos
**Severidade:** alta | **Classe:** segurança e disponibilidade.

O Caderno 072 exige limites para bytes, dimensões, dígitos, inteiros intermediários, operações, tempo e memória, mas não fixa valores nem política de configuração. O contrato não é implementável com segurança enquanto esses limites não forem concretos. Um limite bruto de bytes, sozinho, não define custo máximo de parsing, multiplicação racional, produtos cruzados ou crescimento intermediário.

**Recomendação:** especificar limites normativos por perfil de execução, comportamento no limite exato, unidade, momento de checagem e estado de saída. Limites configuráveis devem ser registrados no resultado e não podem ser relaxados silenciosamente. Excesso deve resultar em INDETERMINATE_RESOURCE_LIMIT.

### A073-03 — Tipagem lexical de m, n e demais inteiros JSON
**Severidade:** alta | **Classe:** ambiguidade de entrada.

O texto diz que m e n são inteiros positivos, mas não define se a entrada JSON aceita apenas tokens inteiros lexicais ou também formas numericamente equivalentes como 2.0, 2e0, -0 e booleanos interpretados indevidamente como inteiros por algumas linguagens. Também não define limites e conversão segura antes de alocação.

**Recomendação:** fixar tipo e gramática lexical: inteiro JSON sem fração nem expoente, estritamente positivo para m e n, rejeitando booleanos, strings numéricas, -0, overflow e valores acima dos limites. Definir tratamento de números inteiros em todos os campos de contagem/índice, se existirem.

### A073-04 — Envelope JSON e canonicalização ainda não fechados
**Severidade:** alta | **Classe:** interoperabilidade e integridade.

A errata reconhece que serialização física, canonicalização byte a byte e digest estão em aberto. Sem isso, duas implementações podem interpretar o mesmo objeto de maneiras distintas, especialmente quanto a ordem de chaves, escapes Unicode, normalização textual, codificação, BOM, finais de linha e números JSON. A detecção de chaves duplicadas também precisa ocorrer antes de uma estrutura de mapa que as descarte.

**Recomendação:** não ativar DECLARED ou VERIFIED enquanto um perfil byte a byte não for definido, implementado e testado. Especificar UTF-8, BOM, escapes, chaves duplicadas, ordem/canonicalização, números permitidos e bytes cobertos pelo digest. O estado NOT_PROVIDED atual é coerente e deve permanecer explícito.

### A073-05 — Precedência entre falha estrutural, limite e dimensão
**Severidade:** média | **Classe:** determinismo.

A precedência da seção 7 do Caderno 072 é útil, mas ainda deixa margem sobre quando uma dimensão é verificada sem alocar a matriz, como tratar dimensões declaradas absurdas, e se a checagem de limite de recursos pode interromper uma validação anterior. A autorização para antecipar verificações de segurança precisa ser delimitada para não criar resultados diferentes entre implementações.

**Recomendação:** separar validações de envelope de pré-alocação e validações pós-parsing. Definir ordem determinística para: tamanho bruto; tokenização segura; contagens declaradas e limites; forma estrutural; racionais; dimensões efetivamente materializadas; compatibilidade; matemática. Registrar achados secundários sem alterar o estado primário.

### A073-06 — Distinção operacional entre REJECTED_UNSUPPORTED_SCOPE e NOT_VERIFIED_UNSUPPORTED
**Severidade:** média | **Classe:** taxonomia de estados.

A seção 8 reconhece que a distinção ainda precisa ser implementada consistentemente. Sem uma tabela de decisão, uma entrada com schema desconhecido, mecanismo não implementado ou claim válido mas não suportado pode receber estados diferentes entre versões.

**Recomendação:** criar tabela exaustiva de condições e precedência. Reservar REJECTED_UNSUPPORTED_SCOPE para identificadores/versões/claims fora do contrato aceito; reservar NOT_VERIFIED_UNSUPPORTED para uma capacidade operacional não disponível quando a entrada, por si, não é malformada nem incompatível. Não usar nenhum deles como aprovação.

### A073-07 — Política de campos desconhecidos versus evolução
**Severidade:** média | **Classe:** versionamento.

A rejeição estrita de campos extras e de extensions reduz ambiguidade na versão atual. Contudo, o contrato precisa definir se campos desconhecidos em cada uma das seis seções são sempre rejeitados, inclusive metadados futuros, e como uma versão nova convive com produtores antigos.

**Recomendação:** manter rejeição estrita em 0.1.x; definir migração somente por nova versão/schema explícito. Nunca ignorar silenciosamente campos desconhecidos nem reinterpretar pacote antigo sob regras novas.

### A073-08 — Vetores de certificado com dimensão e valores extremos
**Severidade:** alta | **Classe:** robustez matemática e recursos.

Os documentos especificam dimensões corretas e aritmética racional exata, mas a matriz de testes precisa cobrir vetores vazios, comprimentos um abaixo/acima, matrizes com linhas irregulares, valores racionais de grande magnitude, cancelamento intermediário e produtos cruzados com crescimento extremo. A exatidão matemática não elimina risco de exaustão de recursos.

**Recomendação:** acrescentar casos positivos/negativos e de limite para cada dimensão e operação, com resultados esperados ou INDETERMINATE_RESOURCE_LIMIT. Não usar aproximação ou truncamento para concluir sucesso.

### A073-09 — Farkas: escopo exato e ausência de confusão com outros sistemas
**Severidade:** média | **Classe:** escopo matemático.

O certificado apresentado prova inviabilidade do sistema específico \(Az=b,z\geq0\). Não prova inviabilidade de uma formulação com desigualdades, variáveis livres, limites superiores, variáveis inteiras ou restrições adicionais, salvo transformação formal da instância para a forma coberta.

**Recomendação:** repetir essa limitação no contrato de entrada e nas mensagens de resultado. Qualquer extensão requer transformação documentada e preservação de equivalência, ou certificado próprio. Não rotular o resultado genericamente como inviabilidade de um problema diferente.

### A073-10 — Significado de VERIFIED_OPTIMAL_EXACT
**Severidade:** alta | **Classe:** limite da conclusão.

A igualdade \(L=U\), com primal e dual viáveis, certifica que o valor objetivo é ótimo para a instância racional declarada. Ela não certifica unicidade da solução, estabilidade, robustez, correção dos dados de origem, fidelidade da modelagem, adequação do problema ao mundo real ou autenticidade do produtor.

**Recomendação:** exigir que o estado e os relatórios digam “ótimo exato para a instância declarada”; proibir inferências automáticas sobre unicidade, qualidade dos dados ou adequação do modelo.

### A073-11 — PRIMAL_DUAL_BOUND não é certificado de ótimo
**Severidade:** média | **Classe:** semântica do resultado.

O estado VERIFIED_PRIMAL_DUAL_BOUND deve significar apenas que foram verificados candidatos primal e dual viáveis e a desigualdade \(L\leq U\), produzindo limite inferior/superior para o ótimo quando o problema satisfaz as hipóteses usuais de LP. Gap positivo não demonstra que o candidato primal seja ótimo nem que o gap seja pequeno em termos úteis.

**Recomendação:** resultados devem exibir L, U e G com racionais exatos e sem converter o estado em sucesso de otimização. Definir explicitamente se o relatório também apresenta o candidato primal e o dual.

### A073-12 — Producer metadata não autentica autoria
**Severidade:** média | **Classe:** segurança e proveniência.

name, version e build_id são metadados declarados pelo próprio pacote. Não autenticam identidade, autoria, origem ou integridade. Um digest futuro também não autentica o produtor sem assinatura/verificação de chave e política de confiança.

**Recomendação:** preservar a separação entre integridade, autenticidade e validade matemática. Não exibir “produtor verificado” com base apenas nesses campos ou em digest sem assinatura.

### A073-13 — Condições matemáticas e casos degenerados
**Severidade:** média | **Classe:** cobertura de prova/testes.

Os contratos devem testar m,n positivos, mas não detalham casos degenerados como linhas linearmente dependentes, restrições redundantes, primal inviável, dual inviável, ausência de ótimo finito, múltiplas soluções ótimas e matrizes com zeros. Esses casos não invalidam por si a lógica dos certificados, mas podem revelar classificação incorreta ou conclusão excessiva.

**Recomendação:** criar fixtures específicas. O verificador não deve tentar inferir existência de ótimo finito apenas por um candidato; só afirmar o que o certificado efetivamente demonstra. Para LP_PRIMAL_DUAL_BOUND, candidatos viáveis fornecem bound válido mesmo que não se tenha demonstrado que o ótimo é atingido.

## 4. Resultado da revisão matemática

A revisão da convenção de primal, dual e Farkas não encontrou inversão de sinal nos contratos examinados. A dualidade fraca sustenta L≤U para candidatos viáveis; a igualdade sustenta otimalidade exata da instância; o testemunho Farkas usa a orientação adequada para o sistema Az=b, z≥0.

Isso não equivale a uma prova de correção de implementação, nem a uma revisão independente de todos os documentos históricos. Os pacotes REF-070 foram novamente tratados como exemplos conferidos manualmente, não como testes executados.

## 5. Matriz resumida de prioridade

| Achado | Prioridade | Bloqueia congelamento? | Ação necessária |
|---|---|---|---|
| A073-01 | Média | Não isoladamente | Registrar dívida; decidir versão futura |
| A073-02 | Alta | Sim | Fixar limites e política de recursos |
| A073-03 | Alta | Sim | Fechar gramática e tipos lexicais |
| A073-04 | Alta | Sim, para integridade/digest | Fechar serialização e canonicalização antes de ativar digest |
| A073-05 | Média | Sim, para determinismo implementável | Fechar ordem pré/pós-alocação |
| A073-06 | Média | Sim, para taxonomia final | Tabela exaustiva de estados |
| A073-07 | Média | Sim, para versionamento | Política estrita e migração |
| A073-08 | Alta | Sim, antes de implementação confiável | Fixtures de fronteira e limites |
| A073-09 | Média | Sim, para clareza do escopo | Repetir limitações de Farkas |
| A073-10 | Alta | Sim, para semântica de saída | Texto obrigatório de conclusão |
| A073-11 | Média | Sim, para semântica de saída | Exibir bounds/gap e proibir downgrade |
| A073-12 | Média | Sim, para alegações de proveniência | Separar autenticação e integridade |
| A073-13 | Média | Sim, para cobertura de aceitação | Fixtures degeneradas |

## 6. Plano de correção proposto

1. Elaborar uma matriz de decisão para todos os estados e precedências.
2. Definir gramática lexical completa do envelope, especialmente inteiros JSON, strings, arrays, matrizes, null e campos desconhecidos.
3. Fixar limites normativos por perfil e regras de checagem antes de alocação.
4. Definir serialização/canonicalização byte a byte antes de qualquer digest operacional.
5. Ampliar os vetores para limites dimensionais, racionais extremos, casos degenerados, entradas duplicadas e campos extras.
6. Fixar o texto de conclusão permitido para cada estado.
7. Manter PRIMAL_ONLY como decisão de arquitetura futura, sem alterar silenciosamente a versão atual.
8. Submeter a errata revisada a aprovação explícita e, idealmente, revisão independente.
9. Só depois congelar a especificação documental e iniciar implementação.

## 7. Estado e conclusão

**Realizado neste caderno:** revisão adversarial documental; identificação de 13 achados; reexame das convenções matemáticas; priorização de bloqueios e propostas de correção.

**Não realizado:** parser, serializador, digest, verificador, testes automatizados, fuzzing, benchmark, auditoria externa ou revisão independente. Nenhum dos achados foi confirmado por execução de software.

**Conclusão:** a errata 072 ficou mais clara, mas ainda não está pronta para congelamento nem implementação confiável. Os bloqueios mais fortes são limites operacionais, tipagem lexical, canonicalização/serialização, determinismo da precedência, semântica dos estados e cobertura de fronteiras. A convenção matemática primal-dual/Farkas examinada permanece coerente no escopo declarado.

**Preservação:** Fórmulas 001–122 permanecem intactas. Este caderno não cria, altera ou renumera fórmula principal; acrescenta somente análise metodológica e documental.
