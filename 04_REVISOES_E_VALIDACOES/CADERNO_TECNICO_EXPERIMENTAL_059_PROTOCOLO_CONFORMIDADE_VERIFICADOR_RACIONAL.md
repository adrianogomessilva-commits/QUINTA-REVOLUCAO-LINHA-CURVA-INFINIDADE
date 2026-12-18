# Caderno Técnico Experimental 059 — Protocolo de conformidade para o verificador racional independente

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Autor, criador e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa e formalização:** ChatGPT (GPT-6)  
**Natureza:** especificação técnica, matemática e de testes; não é implementação.  
**Relação:** continuidade dos Cadernos 057 e 058.

## 1. Objetivo

Converter a especificação de formato do Caderno 058 em um protocolo de conformidade verificável por etapas. O objetivo é reduzir ambiguidades antes da implementação e impedir que um parser, produtor de certificados ou verificador transforme entradas inválidas, inconclusivas ou não suportadas em aprovações.

O escopo imediato permanece restrito a: representação racional canônica; validação estrutural e dimensional de instâncias de programação linear (LP); verificação exata de viabilidade primal; verificação exata de viabilidade dual e limites primal-duais; verificação de testemunhos de inviabilidade pelo lema de Farkas; e rejeição segura de entradas malformadas, matematicamente inválidas ou fora dos limites.

Este caderno não implementa solver, parser, serializador, hash ou verificador. Não relata testes executados.

## 2. Contrato matemático de referência

A forma primal adotada é:

\[
\min c^\mathsf Tz,\qquad Az=b,\qquad z\geq0,
\]

e a forma dual correspondente:

\[
\max b^\mathsf Ty,\qquad A^\mathsf Ty\leq c.
\]

A, b, c, z e y têm entradas racionais. Se z é primal viável e y é dual viável, então:

\[
b^\mathsf Ty\leq p^*\leq c^\mathsf Tz.
\]

Definem-se L=bᵀy, U=cᵀz e G=U−L. L é o limite inferior dual; U é o limite superior primal; G é o gap. G=0 prova otimalidade exata para a instância declarada. G>0 prova um intervalo para o ótimo, não a otimalidade do candidato primal. G<0 indica inconsistência e bloqueia a aprovação.

Para a convenção de Farkas escolhida no Caderno 058, um vetor y prova inviabilidade de Az=b, z≥0 quando:

\[
A^\mathsf Ty\geq0,\qquad b^\mathsf Ty<0.
\]

A convenção deve permanecer explícita em todo pacote; não se deve misturar versões de Farkas com sinais diferentes sem transformar e documentar a instância.

## 3. Gramática canônica de racionais

A representação textual é uma fração n/d, em que n é inteiro com sinal opcional e d é inteiro estritamente positivo.

Regras:
- d>0;
- gcd(|n|,d)=1;
- zero é exclusivamente 0/1;
- o sinal negativo aparece somente no numerador;
- não há espaços internos;
- não há zeros à esquerda, exceto no algarismo zero;
- numerador e denominador usam algarismos decimais ASCII;
- inteiros também são representados como frações com denominador 1;
- limites de comprimento e magnitude devem ser configurados antes de processar entradas não confiáveis.

Exemplos aceitos: 0/1, 1/1, -3/5, 17/4.

Exemplos rejeitados: -0/1, 2/4, 01/2, 1/0, 1/-2, +1/2, espaço seguido de 1/2, 1/02 e 3.

A rejeição de 3 é deliberada nesta versão: a forma inteira canônica é 3/1. Uma versão futura poderá permitir inteiros como sintaxe abreviada, mas isso exigirá incremento explícito da versão do formato.

## 4. Fixtures matemáticas congeladas

Os vetores abaixo são casos de referência para implementação futura. Os resultados são deduzidos algebricamente neste documento; não são saídas de programa.

### 4.1 LP-OPT-01 — ótimo exato

Instância:

\[
\min z_1+2z_2,\quad z_1+z_2=1,\quad z_1,z_2\geq0.
\]

Dados: A=[1,1], b=[1], c=[1,2], z=[1,0], y=[1].

Verificações: Az=1=b; z≥0; Aᵀy=(1,1)≤(1,2)=c; U=1; L=1; G=0.

Resultado esperado: VERIFIED_OPTIMAL_EXACT, desde que a estrutura e todos os tipos também sejam válidos.

### 4.2 LP-GAP-01 — limites válidos com gap positivo

Usar a mesma instância, com z=[0,1] e y=[1].

Verificações: Az=1=b; z≥0; Aᵀy=(1,1)≤(1,2)=c; U=2; L=1; G=1.

Resultado esperado: VERIFIED_OPTIMALITY_GAP. O resultado não autoriza afirmar que z é ótimo.

### 4.3 FARKAS-INF-01 — inviabilidade exata

Instância: -z=1, z≥0. Dados: A=[-1], b=[1], testemunho y=[-1].

Verificações: Aᵀy=1≥0; bᵀy=-1<0.

Resultado esperado: VERIFIED_INFEASIBLE.

A contradição é direta: se existisse z≥0 com -z=1, então z=-1, violando z≥0.

### 4.4 PRIMAL-INVALID-01 — igualdade violada

Usar LP-OPT-01, mas z=[0,0]. Como Az=0≠1=b, o candidato não é primal viável. Resultado esperado: REJECTED_MATHEMATICAL para uma reivindicação que dependa da viabilidade desse candidato.

### 4.5 DUAL-INVALID-01 — desigualdade dual violada

Usar LP-OPT-01, mas y=[2]. Aᵀy=(2,2), cuja primeira coordenada viola 2≤1. Resultado esperado: REJECTED_MATHEMATICAL para a reivindicação de certificado dual.

## 5. Matriz de conformidade por camada

| Camada | Verificações mínimas | Falha esperada |
|---|---|---|
| Sintaxe | JSON válido, UTF-8 válido, sem chaves duplicadas | REJECTED_MALFORMED |
| Versão | formato e versão reconhecidos | NOT_VERIFIED_UNSUPPORTED ou REJECTED_MALFORMED |
| Racionais | gramática canônica, d>0, gcd=1 | REJECTED_MALFORMED |
| Dimensões | linhas, colunas e vetores compatíveis | REJECTED_MALFORMED |
| Primal | Az=b e z≥0 exatos | REJECTED_MATHEMATICAL |
| Dual | Aᵀy≤c exato | REJECTED_MATHEMATICAL |
| Gap | L≤U e cálculo exato de G | REJECTED_MATHEMATICAL se contraditório |
| Farkas | Aᵀy≥0 e bᵀy<0 | REJECTED_MATHEMATICAL |
| Recursos | limites de bytes, inteiros, dimensões e operações | INDETERMINATE_RESOURCE_LIMIT |
| Escopo | certificado compatível com classe declarada | NOT_VERIFIED_UNSUPPORTED |

A implementação deve preservar a causa primária da falha e registrar verificações subsequentes que não puderam ser realizadas como “não avaliadas”, não como aprovadas.

## 6. Testes adversariais adicionais

Além de FMT1–FMT12 do Caderno 058, especificam-se:
- PROT1: aceitar 0/1 e rejeitar qualquer forma alternativa de zero.
- PROT2: aceitar fração reduzida negativa com denominador positivo.
- PROT3: rejeitar fração equivalente não reduzida.
- PROT4: rejeitar inteiro sem /1 nesta versão do formato.
- PROT5: rejeitar denominador zero, negativo ou com zeros à esquerda.
- PROT6: rejeitar chave JSON duplicada antes de construir o objeto interno.
- PROT7: rejeitar dimensão incompatível mesmo quando os vetores são preenchidos com zeros.
- PROT8: distinguir primal viável de ótimo certificado.
- PROT9: distinguir gap positivo válido de igualdade exata.
- PROT10: rejeitar testemunho de Farkas com qualquer uma das duas condições violada.
- PROT11: ao exceder limite de recurso, interromper sem emitir certificado positivo.
- PROT12: verificar que mudar um único racional da instância invalida ou altera a conclusão, conforme a matemática, sem reutilizar silenciosamente o certificado anterior.
- PROT13: verificar que o mesmo pacote canônico gera os mesmos bytes serializados em implementações conformes.
- PROT14: rejeitar digest calculado sobre conteúdo diferente do conteúdo canônico declarado.
- PROT15: verificar que o campo digest é excluído do próprio cálculo, conforme regra versionada.
- PROT16: rejeitar algoritmos de hash desconhecidos ou versões de canonicalização não suportadas.

## 7. Ordem recomendada do verificador

1. Limitar o tamanho bruto da entrada antes do parsing.
2. Validar UTF-8 e JSON, detectando chaves duplicadas.
3. Validar versão, campos obrigatórios, tipos e campos desconhecidos conforme política versionada.
4. Validar a gramática e os limites dos racionais.
5. Validar dimensões e consistência da instância.
6. Validar a classe de reivindicação e o tipo de certificado.
7. Executar somente as verificações matemáticas correspondentes.
8. Calcular limites e gap com aritmética exata.
9. Verificar integridade do pacote segundo canonicalização versionada.
10. Emitir resultado, trilha de decisão, versão do verificador e lista de verificações não realizadas.

A ordem exata entre verificação matemática e digest pode variar por arquitetura, mas nenhuma conclusão deve ser emitida antes de todas as verificações obrigatórias para aquela reivindicação.

## 8. Canonicalização e integridade

O Caderno 058 exige serialização determinística, mas não define ainda uma implementação completa. A futura versão de referência deverá fixar: codificação UTF-8; ordenação determinística das chaves; representação única de strings e caracteres escapados; ausência de espaços não significativos; representação exclusiva dos racionais pela gramática deste caderno; rejeição de números JSON de ponto flutuante em campos matemáticos; conjunto exato de campos incluídos no digest; exclusão explícita do próprio campo digest; e identificação da versão da canonicalização e do algoritmo de hash.

SHA-256 pode detectar divergência em relação ao conteúdo submetido ao cálculo, mas não autentica a identidade do produtor, não prova a origem dos dados e não substitui assinatura digital, cadeia de confiança ou auditoria de procedência.

## 9. Independência e revisão

A revisão futura deve separar: conformidade com a gramática; correção da aritmética racional; correção das operações matriciais; correção dos certificados primal-duais; correção do testemunho de Farkas; correção da canonicalização; segurança sob entradas adversariais; e reprodutibilidade do relatório.

Uma segunda implementação independente deve ser desenvolvida sem copiar o código interno da primeira. Ambas devem receber os mesmos pacotes congelados e produzir resultados compatíveis. Divergência deve bloquear a aprovação e gerar investigação; concordância não equivale, isoladamente, a prova de correção.

## 10. Glossário complementar

- **Fixture:** instância de teste congelada com entrada e resultado esperado.
- **LP-OPT:** fixture de programação linear com ótimo exato certificado.
- **LP-GAP:** fixture com limites válidos e gap positivo.
- **FARKAS-INF:** fixture de inviabilidade com testemunho de Farkas.
- **Canonicalização:** transformação determinística para uma representação única.
- **Digest:** resumo criptográfico calculado sobre conteúdo definido por regra explícita.
- **Chave duplicada:** repetição de uma chave no mesmo objeto JSON; deve ser detectada antes de qualquer interpretação ambígua.
- **Conformidade:** atendimento verificável a uma especificação; não significa segurança universal nem correção do modelo de origem.

## 11. Estado, limites e continuidade

**Realizado neste caderno:** protocolo por camadas, gramática racional mais estrita, fixtures matemáticas positivas e negativas, fixture de gap, matriz de falhas, testes adversariais adicionais e ordem recomendada de verificação.

**Não realizado:** implementação, execução de testes, geração de digest real, benchmark, comparação de implementações, revisão externa ou validação computacional.

**Próxima etapa:** consolidar uma especificação versionada única dos Cadernos 058–059; depois implementar o parser e a aritmética racional em ambiente autorizado, executar primeiro as fixtures congeladas e só então ampliar para testes aleatórios e adversariais.

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–058 permanecem preservados.
