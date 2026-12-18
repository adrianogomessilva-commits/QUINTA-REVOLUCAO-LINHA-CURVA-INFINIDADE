# Caderno Técnico Experimental 068 — Contrato mínimo de entrada do verificador LP/Farkas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** especificação documental normativa proposta para congelamento antes da implementação  
**Dependência:** Cadernos 057–067, especialmente 058–062 e 066–067  
**Escopo desta versão:** programação linear contínua na forma padrão de minimização e certificado de inviabilidade de Farkas para o sistema declarado.

## 1. Objetivo e regra de congelamento

Este caderno define o contrato lógico mínimo que uma entrada deve satisfazer antes de um futuro verificador LP/Farkas realizar operações matemáticas. A regra é: **nenhuma interpretação implícita de campos, dimensões, convenções ou tipo de certificado**.

O contrato lógico é independente de uma codificação física específica. JSON é usado apenas em exemplos ilustrativos; ainda não se decidiu a serialização byte a byte, a canonicalização de bytes nem o algoritmo de digest.

A especificação documental não equivale a parser implementado, verificador executável ou validação computacional.

## 2. Escopo matemático suportado

### 2.1 Primal

A instância suportada nesta versão é:

\[
\min_{z\in\mathbb Q^n} c^{\mathsf T}z
\quad\text{sujeito a}\quad
Az=b,\qquad z\geq 0,
\]

com \(A\in\mathbb Q^{m\times n}\), \(b\in\mathbb Q^m\), \(c\in\mathbb Q^n\) e \(z\in\mathbb Q^n\).

### 2.2 Dual associado

\[
\max_{y\in\mathbb Q^m} b^{\mathsf T}y
\quad\text{sujeito a}\quad
A^{\mathsf T}y\leq c.
\]

O vetor dual \(y\) é livre em sinal. Não se deve impor \(y\geq0\), pois as restrições primais são igualdades.

Para candidatos primal e dual viáveis, definir:
\[
L=b^{\mathsf T}y,\qquad U=c^{\mathsf T}z.
\]
A verificação deve confirmar \(L\leq U\). Se \(L=U\), os candidatos certificam otimalidade exata para a instância declarada. Se \(L<U\), há um intervalo certificado, não prova de que o candidato primal seja ótimo.

### 2.3 Certificado de inviabilidade — Farkas

Para o sistema \(Az=b,\ z\geq0\), o certificado aceito nesta convenção é um vetor \(y\in\mathbb Q^m\) que satisfaça:
\[
A^{\mathsf T}y\geq0,\qquad b^{\mathsf T}y<0.
\]
Essas condições contradizem a existência de \(z\geq0\) com \(Az=b\). O sinal da desigualdade é parte do contrato e não pode ser invertido sem uma nova versão explícita da convenção.

### 2.4 Fora do escopo nesta versão

Não aceitar silenciosamente: maximização original, restrições \(Az\leq b\) ou \(Az\geq b\), variáveis livres ou com limites gerais, programação inteira/mista, problemas quadráticos, objetivos não lineares, tolerâncias em ponto flutuante, certificados aproximados ou variantes de Farkas com outra convenção. Uma extensão futura exige novo identificador de escopo e testes próprios.

## 3. Tipos e dimensões normativas

| Campo matemático | Tipo lógico | Dimensão obrigatória | Regra |
|---|---|---:|---|
| \(m\) | inteiro positivo | escalar | número de equações/linhas de A |
| \(n\) | inteiro positivo | escalar | número de variáveis/colunas de A |
| \(A\) | matriz de racionais | exatamente m linhas e n colunas | retangular; nenhuma linha irregular |
| \(b\) | vetor de racionais | exatamente m | lado direito das igualdades |
| \(c\) | vetor de racionais | exatamente n | coeficientes do objetivo |
| \(z\) | vetor de racionais | exatamente n | candidato primal; cada coordenada não negativa |
| \(y\) | vetor de racionais | exatamente m | candidato dual ou testemunho Farkas; livre em sinal |

Todos os elementos numéricos são racionais exatos na representação contratada. Booleanos, strings, números binários de ponto flutuante, NaN e infinitos não são racionais válidos. Dimensões devem ser inteiros positivos; zero dimensões não são aceitas nesta versão mínima.

As dimensões devem ser verificadas antes de qualquer produto matricial ou alocação proporcional a dimensões não validadas. Uma matriz com linhas de comprimentos diferentes é inválida.

## 4. Representação racional externa

A representação textual normativa proposta é a cadeia `n/d`, em que:

1. n é um inteiro decimal com sinal opcional negativo;
2. d é um inteiro decimal estritamente positivo;
3. \(\gcd(|n|,d)=1\);
4. zero é representado exclusivamente por `0/1`;
5. não há sinal positivo explícito, zeros à esquerda ou espaços;
6. não se aceita denominador zero ou negativo;
7. não se normaliza silenciosamente uma entrada não canônica.

Exemplos aceitos: `0/1`, `3/1`, `-2/5`, `17/9`.  
Exemplos rejeitados: `0/5`, `2/4`, `+1/2`, `01/2`, `1/0`, `1/-2`, ` 1/2`, `1/2 `.

A forma externa canônica é uma proposta de contrato textual, não uma decisão sobre bytes UTF-8, normalização Unicode ou serialização completa do pacote. A implementação deverá rejeitar formas não canônicas, nunca corrigi-las em silêncio.

## 5. Envelope lógico do pacote

O pacote contém seis seções obrigatórias:

| Seção | Obrigatória | Finalidade |
|---|---|---|
| `format` | sim | identificação do formato, versão e escopo |
| `instance` | sim | definição matemática inequívoca da instância |
| `claim` | sim | afirmação que o certificado pretende sustentar |
| `certificate` | sim | dados matemáticos a verificar |
| `integrity` | sim | declaração explícita do estado de integridade |
| `producer` | sim | identificação e versão do produtor |

A presença obrigatória de `integrity` não significa que exista algoritmo de digest aprovado. Antes de tal decisão, seu estado deve ser declarado como não fornecido/não verificado, e nenhuma aprovação de integridade pode ser emitida.

### 5.1 format

Campos obrigatórios:
- `schema_id`: identificador textual fixo `genialidade.lp-farkas-input`;
- `schema_version`: versão textual explícita, nesta proposta `0.1.0`;
- `problem_class`: nesta versão, `LP_RATIONAL_STANDARD_MIN`;
- `convention_id`: nesta versão, `LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1`.

Campo opcional:
- `extensions`: lista de identificadores de extensões; deve estar vazia ou ausente nesta versão. Extensão desconhecida não autoriza ampliar o escopo.

### 5.2 instance

Campos obrigatórios:
- `m`: número de restrições de igualdade;
- `n`: número de variáveis;
- `A`: matriz m×n de racionais canônicos;
- `b`: vetor de tamanho m;
- `c`: vetor de tamanho n.

A semântica é exclusivamente \(\min c^{\mathsf T}z\), sujeito a \(Az=b, z\geq0\). Não há campo para reinterpretar silenciosamente o sentido das desigualdades.

### 5.3 claim

Campos obrigatórios:
- `type`: exatamente um entre `OPTIMALITY`, `PRIMAL_DUAL_BOUND`, `PRIMAL_FEASIBILITY`, `INFEASIBILITY_FARKAS`;
- `target`: identificador do objeto declarado, por exemplo `instance`;
- `statement_version`: identificador textual da convenção de afirmação.

A combinação claim/certificate deve ser compatível:
- `OPTIMALITY`: requer candidato primal e dual viáveis e igualdade dos objetivos;
- `PRIMAL_DUAL_BOUND`: requer candidatos primal e dual viáveis; admite gap não negativo;
- `PRIMAL_FEASIBILITY`: requer candidato primal que satisfaça \(Az=b,z\geq0\);
- `INFEASIBILITY_FARKAS`: requer testemunho Farkas para a instância.

Uma afirmação de inviabilidade não pode ser acompanhada apenas por candidato primal; uma afirmação de otimalidade não pode omitir um dos lados do par.

### 5.4 certificate

Campos obrigatórios:
- `certificate_type`: `LP_PRIMAL_DUAL` ou `FARKAS`, compatível com claim;
- `data`: objeto com os campos definidos abaixo.

Para `LP_PRIMAL_DUAL`:
- `primal_z`: vetor z de tamanho n;
- `dual_y`: vetor y de tamanho m.

Para `FARKAS`:
- `farkas_y`: vetor y de tamanho m.

Campos adicionais não são aceitos nesta versão, salvo se uma revisão do esquema os definir. Não aceitar valores auxiliares fornecidos pelo produtor como substitutos dos resultados recalculados pelo verificador.

### 5.5 integrity

Campos obrigatórios:
- `status`: um de `NOT_PROVIDED`, `DECLARED`, `VERIFIED`;
- `algorithm_id`: identificador do algoritmo, ou `UNSPECIFIED`;
- `digest`: cadeia de digest, ou valor nulo somente quando status for `NOT_PROVIDED`.

Regra provisória: nesta versão documental, o único estado operacional que pode ser assumido sem uma decisão de algoritmo e serialização é `NOT_PROVIDED` com `algorithm_id=UNSPECIFIED` e digest nulo. `DECLARED` ou `VERIFIED` não podem ser tratados como verdade sem mecanismo definido e executado. Um campo preenchido pelo produtor não se autovalida.

### 5.6 producer

Campos obrigatórios:
- `name`: nome textual do produtor;
- `version`: versão textual do produtor.

Campo opcional:
- `build_id`: identificador de compilação/revisão, se disponível.

Metadados do produtor são informativos e não conferem autoridade matemática ao pacote.

## 6. Política de parsing e chaves

1. Todas as seis seções do envelope são obrigatórias.
2. Chaves duplicadas em qualquer objeto são rejeitadas; não se aplica regra “primeira vence” ou “última vence”.
3. Chaves desconhecidas são rejeitadas nesta versão estrita, inclusive no nível superior e nas estruturas internas. A única exceção futura deverá ser explicitamente versionada.
4. Campos obrigatórios ausentes são rejeitados.
5. Campos proibidos, tipos errados, null fora dos pontos expressamente permitidos e estruturas adicionais não previstas são rejeitados.
6. Não inferir dimensão por truncamento, preenchimento com zero ou descarte de elementos.
7. Não converter strings numéricas arbitrárias, inteiros JSON ou floats em racionais automaticamente.
8. Não executar código, macros, referências externas ou conteúdo embutido recebido no pacote.
9. A validação estrutural e de limites precede a aritmética.

## 7. Estados de saída propostos

Os estados distinguem rejeição de entrada, resultado matemático e impossibilidade operacional:

| Estado | Significado |
|---|---|
| `REJECTED_MALFORMED` | envelope, sintaxe, chave, campo ou tipo inválido |
| `REJECTED_NONCANONICAL_RATIONAL` | racional externo fora da forma canônica |
| `REJECTED_UNSUPPORTED_SCOPE` | classe, convenção ou extensão não suportada |
| `REJECTED_DIMENSION_MISMATCH` | dimensões inconsistentes |
| `REJECTED_INTEGRITY` | integridade falhou sob mecanismo previamente definido |
| `REJECTED_MATHEMATICAL` | certificado contradiz a afirmação ou falha nas condições matemáticas |
| `VERIFIED_PRIMAL_FEASIBLE` | viabilidade primal verificada exatamente |
| `VERIFIED_PRIMAL_DUAL_BOUND` | ambos viáveis e L≤U; gap pode ser positivo |
| `VERIFIED_OPTIMAL_EXACT` | ambos viáveis e L=U exatamente |
| `VERIFIED_INFEASIBLE` | testemunho Farkas satisfaz as duas condições |
| `INDETERMINATE_RESOURCE_LIMIT` | limite operacional impediu concluir; não é aprovação nem refutação |
| `NOT_VERIFIED_UNSUPPORTED` | não foi possível verificar por limitação de escopo identificada |

Precedência: erro de envelope/sintaxe → versão/escopo → canonicalidade → dimensões → integridade quando operacionalmente definida → aritmética e condições matemáticas → classificação. Um limite de recurso não pode ser convertido em sucesso parcial. Não emitir dois estados finais incompatíveis.

## 8. Fixtures de referência

Os resultados abaixo são deduções algébricas para orientar testes futuros; não são resultados de execução de software.

### 8.1 Válido — ótimo exato LP-OPT-01

\[
\min z_1+2z_2,\quad z_1+z_2=1,\quad z\geq0.
\]
Dados: \(A=[1\;1]\), \(b=[1]\), \(c=[1,2]\), \(z=[1,0]\), \(y=[1]\).
Primal: \(Az=1=b\), \(z\geq0\). Dual: \(A^{\mathsf T}y=[1,1]\leq[1,2]\). Objetivos: \(L=1\), \(U=1\). Claim `OPTIMALITY`; resultado matemático esperado `VERIFIED_OPTIMAL_EXACT`, condicionado à aceitação estrutural do pacote.

### 8.2 Válido — limite com gap LP-GAP-01

Mesma instância, com \(z=[0,1]\) e \(y=[1]\). Ambos são viáveis; \(L=1\), \(U=2\), \(G=U-L=1\). Claim `PRIMAL_DUAL_BOUND`; resultado esperado `VERIFIED_PRIMAL_DUAL_BOUND`. Não afirmar que z é ótimo.

### 8.3 Válido — Farkas FARKAS-INF-01

\[
-z=1,\quad z\geq0.
\]
Dados: \(A=[-1]\), \(b=[1]\), \(m=n=1\), \(y=[-1]\). Então \(A^{\mathsf T}y=1\geq0\) e \(b^{\mathsf T}y=-1<0\). Claim `INFEASIBILITY_FARKAS`; resultado esperado `VERIFIED_INFEASIBLE`.

### 8.4 Inválido — primal PRIMAL-INVALID

Na instância LP-OPT-01, \(z=[0,0]\) viola \(Az=b\), pois \(0\ne1\). Rejeitar matematicamente como certificado primal inválido.

### 8.5 Inválido — dual DUAL-INVALID

Na instância LP-OPT-01, \(y=[2]\) produz \(A^{\mathsf T}y=[2,2]\), que viola a primeira desigualdade \(2\leq1\). Rejeitar matematicamente.

### 8.6 Inválidos estruturais

- matriz A com duas linhas de comprimentos diferentes;
- tamanho de b diferente de m;
- tamanho de c ou z diferente de n;
- tamanho de y diferente de m;
- m ou n igual a zero, negativo, fracionário ou não inteiro;
- racional `2/4`, `0/5`, `1/0`, `1/-2`;
- seção obrigatória ausente;
- chave duplicada;
- chave desconhecida;
- claim `OPTIMALITY` sem dual_y;
- claim Farkas com certificate_type `LP_PRIMAL_DUAL`;
- `integrity.status=VERIFIED` sem mecanismo de verificação definido e executado.

## 9. Critérios de aceitação do contrato

O Caderno 068 só pode ser considerado documentalmente congelado quando uma revisão confirmar todos os pontos:
- [ ] convenção primal, dual e Farkas está escrita sem ambiguidade;
- [ ] cada campo obrigatório/opcional tem tipo e semântica;
- [ ] todas as dimensões têm regra explícita;
- [ ] representação racional canônica e exemplos de rejeição estão definidos;
- [ ] compatibilidade entre claim e certificate está definida;
- [ ] política de chaves ausentes, duplicadas e desconhecidas está definida;
- [ ] estados de rejeição, verificação e indeterminação estão separados;
- [ ] fixtures válidas e inválidas têm resultados esperados deduzidos;
- [ ] decisões ainda abertas estão identificadas e não foram simuladas como concluídas.

A aprovação desta lista é revisão documental, não aprovação de software nem validação computacional.

## 10. Decisões deliberadamente abertas

Não congelar prematuramente:
1. serialização física byte a byte e canonicalização completa do envelope;
2. algoritmo de digest, domínio de hash, escopo exato dos bytes cobertos e gestão de versões;
3. limites concretos para bytes de entrada, dígitos, dimensões, tamanho de inteiros intermediários, operações, tempo e memória;
4. linguagem, runtime, bibliotecas e estratégia de build reproduzível;
5. formato definitivo de logs e trilha de auditoria;
6. política de compatibilidade futura e migração entre versões.

Essas decisões exigem análise de segurança, interoperabilidade, reprodutibilidade e testes próprios. Não inventar digest real nem declarar JSON canônico antes de uma especificação separada.

## 11. Próxima sequência obrigatória

1. Revisar e congelar este contrato documental, registrando toda divergência.
2. Produzir exemplos completos de pacotes conforme o contrato e validá-los manualmente.
3. Só então especificar serialização/canonicalização e digest, sem misturar integridade com prova matemática.
4. Implementar parser estrito e núcleo racional exato.
5. Implementar verificação LP/Farkas independente.
6. Executar fixtures positivas, negativas, adversariais e de limites; preservar logs e versões.
7. Buscar contraexemplos, comparar implementação independente e atualizar os portões G0–G8 do Caderno 067.

Não avançar à implementação enquanto houver ambiguidade material no contrato.

## 12. Estado real deste caderno

**Produzido:** proposta detalhada do contrato lógico mínimo, convenções matemáticas, tipos, dimensões, envelope, política de chaves, estados, fixtures e critérios de aceitação.

**Não realizado:** revisão independente do contrato, congelamento formal após aprovação, parser, serializador, canonicalização byte a byte, digest de produção, núcleo racional implementado, verificador, testes automatizados, fuzzing, benchmark ou validação computacional.

**Conclusão:** Caderno 068 é uma especificação documental proposta. A matemática dos exemplos foi deduzida algebricamente no texto; nenhum software foi executado. Fórmulas 001–122 permanecem intactas. Nenhuma fórmula principal foi criada, alterada ou renumerada.


## Complemento posterior — Caderno 071

O Caderno 071 apresenta uma matriz proposta de compatibilidade entre claim, certificate_type, campos, verificações e resultados. A matriz preserva os quatro claims e os dois tipos de certificado desta versão. Para PRIMAL_FEASIBILITY, mantém LP_PRIMAL_DUAL por compatibilidade com o esquema atual, mas limita a conclusão a Az=b e z≥0; dual_y é estruturalmente exigido, porém não é usado para inferir viabilidade dual ou otimalidade. Para OPTIMALITY, gap positivo resulta em rejeição matemática do claim, sem rebaixamento automático. Combinações não listadas são rejeitadas.

Este complemento não altera silenciosamente o contrato normativo original. Os critérios do Caderno 071 aguardam aprovação e incorporação por errata versionada. Até lá, o Caderno 068 permanece rascunho documental, não congelado para implementação. Ver [Caderno 071](CADERNO_TECNICO_EXPERIMENTAL_071_MATRIZ_COMPATIBILIDADE_CLAIM_CERTIFICATE_RESULTADO.md).


## Errata controlada proposta — Caderno 072

O [Caderno 072](CADERNO_TECNICO_EXPERIMENTAL_072_ERRATA_CONTROLADA_CONTRATO_LP_FARKAS.md) consolida uma proposta de revisão deste contrato. Ele harmoniza statement_version e target, mantém LP_PRIMAL_DUAL para PRIMAL_FEASIBILITY com avaliação matemática exclusivamente primal, fixa integrity em NOT_PROVIDED / UNSPECIFIED / null enquanto não houver mecanismo operacional, remove extensions da proposta estrita, incorpora gramática racional e define precedência determinística. Não sobrescreve retroativamente esta versão nem a declara congelada. A proposta depende de aprovação e dos itens ainda abertos no Caderno 072.
