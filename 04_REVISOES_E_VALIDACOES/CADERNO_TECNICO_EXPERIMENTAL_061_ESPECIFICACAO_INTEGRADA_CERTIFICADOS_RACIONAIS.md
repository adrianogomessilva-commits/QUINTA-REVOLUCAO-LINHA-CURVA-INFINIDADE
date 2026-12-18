# Caderno Técnico Experimental 061 — Especificação integrada dos certificados racionais

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** ChatGPT (GPT-6)  
**Natureza:** especificação técnica e auditoria de coerência documental  
**Relação:** consolida os contratos descritos nos Cadernos 058, 059 e 060.  
**Status:** especificação documental; não é implementação nem validação computacional.

## 1. Objetivo e limite

Este caderno integra, em uma única arquitetura lógica, quatro partes que precisam concordar:

1. a representação externa canônica de números racionais e do pacote de certificado;
2. a validação estrutural e matemática do certificado;
3. o núcleo interno de aritmética racional exata;
4. os estados de resultado, os limites de recursos e a trilha de auditoria.

O objetivo é reduzir ambiguidades entre documentos antes de qualquer implementação. Não cria fórmula principal nova, não altera as Fórmulas 001–122 e não declara que um verificador já exista.

## 2. Vocabulário normativo

Os termos **DEVE**, **NÃO DEVE**, **PODE** e **RECOMENDA-SE** são usados como requisitos desta especificação:

- **DEVE:** requisito necessário para conformidade.
- **NÃO DEVE:** comportamento proibido.
- **PODE:** comportamento opcional, desde que documentado.
- **RECOMENDA-SE:** prática preferencial, cuja ausência deve ser justificada.

Separar sempre:
- **instância:** problema matemático que será verificado;
- **candidato:** solução proposta pelo produtor;
- **certificado:** dados suficientes para conferir uma afirmação;
- **verificador:** programa independente que confere o certificado;
- **resultado:** estado emitido após a verificação.

O produtor pode usar solver ou heurística. O verificador não deve confiar na declaração do produtor sobre a correção do candidato.

## 3. Contrato de representação racional

### 3.1 Forma externa

A forma externa canônica é uma cadeia `n/d`, em que numerador e denominador são inteiros decimais:

- denominador estritamente positivo;
- máximo divisor comum entre `|n|` e `d` igual a 1;
- zero representado exclusivamente por `0/1`;
- sinal negativo, quando houver, apenas no numerador;
- sem sinal positivo explícito;
- sem zeros à esquerda, salvo o próprio zero;
- inteiro representado como `n/1`, nunca como cadeia inteira isolada.

Entradas não canônicas DEVEM ser rejeitadas na fronteira externa. O sistema NÃO DEVE normalizá-las silenciosamente, pois isso ocultaria divergências entre produtores.

### 3.2 Forma interna

O núcleo interno representa um racional por um par de inteiros `(n,d)`, mantendo permanentemente:

[
d>0,qquad gcd(|n|,d)=1.
]

O zero interno é unicamente `(0,1)`. A forma interna pode ser alcançada por operações aritméticas controladas; a validação da entrada externa permanece estrita.

### 3.3 Operações

O núcleo DEVE oferecer operações exatas de:
- adição e subtração;
- multiplicação e divisão;
- negação e valor absoluto;
- comparação e teste de igualdade;
- validação de denominador e canonicalidade.

Divisão por zero DEVE produzir erro tipado. Não se admite NaN, infinito ou conversão silenciosa para ponto flutuante no núcleo certificado. Redução cruzada antes da multiplicação é recomendada para limitar o crescimento dos inteiros.

## 4. Contrato do pacote de certificado

O pacote lógico deve conter, no mínimo:

- `format`: identificador e versão do formato;
- `instance`: classe do problema, dimensões, coeficientes e convenção matemática;
- `claim`: afirmação que se pretende verificar;
- `certificate`: vetores e testemunhos matemáticos necessários;
- `integrity`: algoritmo e digest do conteúdo canônico;
- `producer`: identificação e versão do produtor, sem atribuir confiança automática.

A serialização canônica precisa definir codificação, ordenação de chaves, tratamento de strings, números, espaços e rejeição de chaves duplicadas. O digest deve ser calculado sobre a representação canônica definida, excluindo o próprio campo de digest. Um marcador ilustrativo, valor vazio ou digest não recalculado NUNCA pode ser tratado como integridade confirmada.

A definição exata da canonicalização binária/JSON e do algoritmo criptográfico deve ser fixada antes da implementação. Até lá, o pacote é um contrato lógico, não um formato interoperável concluído.

## 5. Contrato matemático mínimo para programação linear

Para a instância primal:

[
min c^{mathsf T}z,qquad Az=b,qquad zgeq 0,
]

o certificado de limite inferior usa um vetor dual (y) que satisfaça:

[
A^{mathsf T}yleq c.
]

Para qualquer primal viável (z) e dual viável (y):

[
b^{mathsf T}yleq c^{mathsf T}z.
]

Definem-se (L=b^{mathsf T}y), (U=c^{mathsf T}z) e (G=U-L). O verificador DEVE recalcular todas as expressões com aritmética racional exata.

- Se (L=U), a instância declarada tem ótimo certificado, desde que ambas as viabilidades tenham sido verificadas.
- Se (L<U), há intervalo certificado para o ótimo; isso não prova que o candidato primal seja ótimo.
- Se (L>U), o pacote é matematicamente inconsistente e deve ser rejeitado.
- Viabilidade primal isolada não prova otimalidade.
- Um certificado de inviabilidade por Farkas só é aceito sob a convenção explicitamente declarada no pacote e verificada integralmente. Para (Az=b, zgeq0), a convenção registrada nos Cadernos 057–059 é (A^{mathsf T}ygeq0) e (b^{mathsf T}y<0).

O escopo acima é LP na forma declarada. Não se deve estender automaticamente a problemas inteiros, não lineares, semidefinidos ou cônicos.

## 6. Ordem normativa de verificação

Uma implementação de referência deve executar as etapas na ordem abaixo e registrar o resultado de cada uma:

1. **Leitura segura:** limitar tamanho bruto antes de analisar o pacote.
2. **Sintaxe:** rejeitar JSON inválido, chaves duplicadas, tipos inesperados e campos obrigatórios ausentes.
3. **Versão e escopo:** reconhecer a versão do formato e a classe matemática suportada.
4. **Canonicalidade externa:** validar cada racional conforme a gramática estrita.
5. **Integridade:** reconstruir a serialização canônica e conferir o digest, quando o perfil de integridade estiver implementado.
6. **Dimensões:** verificar compatibilidade de matrizes, vetores e índices antes de qualquer produto.
7. **Aritmética:** converter para o núcleo racional exato e aplicar limites de crescimento.
8. **Viabilidade:** recalcular as igualdades e desigualdades primal/dual ou o testemunho de Farkas.
9. **Limites:** calcular (L), (U) e (G) somente após validar as condições anteriores.
10. **Classificação:** emitir exatamente um estado final compatível com as evidências verificadas.
11. **Auditoria:** registrar versão do verificador, perfil de recursos, resultado e motivo de rejeição, sem expor segredos ou dados desnecessários.

A ordem evita, por exemplo, alocar matrizes enormes antes de aplicar limites, calcular produtos com dimensões incompatíveis ou classificar como ótimo um pacote que só demonstrou viabilidade.

## 7. Estados de saída e precedência

Os estados registrados no Caderno 058 são mantidos:

- `VERIFIED_OPTIMAL_EXACT`
- `VERIFIED_OPTIMALITY_GAP`
- `VERIFIED_PRIMAL_FEASIBLE`
- `VERIFIED_INFEASIBLE`
- `REJECTED_MALFORMED`
- `REJECTED_MATHEMATICAL`
- `INDETERMINATE_RESOURCE_LIMIT`
- `NOT_VERIFIED_UNSUPPORTED`

Regras de precedência:

- Falha de sintaxe, tipo ou canonicalidade: `REJECTED_MALFORMED`.
- Estrutura bem formada, mas equação, desigualdade, digest exigido ou testemunho matemático inválido: `REJECTED_MATHEMATICAL`.
- Limite de tempo, memória, tamanho ou operações atingido antes de concluir: `INDETERMINATE_RESOURCE_LIMIT`.
- Classe ou versão não suportada: `NOT_VERIFIED_UNSUPPORTED`.
- Certificado primal viável sem prova dual: no máximo `VERIFIED_PRIMAL_FEASIBLE`.
- Primal e dual viáveis com gap positivo: `VERIFIED_OPTIMALITY_GAP`.
- Primal e dual viáveis com igualdade exata: `VERIFIED_OPTIMAL_EXACT`.
- Inviabilidade: `VERIFIED_INFEASIBLE` somente após conferência integral do testemunho adotado.

Nenhum estado de indeterminação pode ser convertido em aprovação. Falha de recurso não equivale a falsidade matemática; significa que a verificação não foi concluída.

## 8. Recursos e resistência a entradas adversariais

Os limites devem ser explícitos, configuráveis e registrados, incluindo:

- bytes máximos do pacote;
- quantidade máxima de coeficientes e dimensões;
- dígitos máximos por numerador/denominador;
- tamanho máximo de inteiros intermediários;
- quantidade máxima de operações;
- tempo e memória máximos.

Ao atingir qualquer limite, o verificador interrompe a operação de forma controlada e retorna `INDETERMINATE_RESOURCE_LIMIT`. É proibido aproximar, truncar, arredondar ou emitir aprovação parcial para contornar o limite.

A implementação deve ainda tratar estouro de recursos, recursão excessiva, entradas malformadas, duplicidade de campos, vetores truncados, índices inválidos e divergência de digest.

## 9. Matriz de rastreabilidade entre cadernos

| Elemento integrado | Origem documental | Condição para considerar concluído |
|---|---|---|
| Gramática racional externa | Cadernos 058–059 | Parser rejeita todas as formas não canônicas previstas |
| Pacote e serialização | Caderno 058 | Esquema versionado, canonicalização inequívoca e digest reproduzível |
| Fixtures LP/Farkas | Caderno 059 | Execução automatizada com resultados esperados |
| Aritmética racional interna | Caderno 060 | Operações e invariantes testados independentemente |
| Ordem do verificador | Este Caderno 061 | Implementação segue etapas e registra trilha |
| Estados e precedência | Cadernos 058–061 | Testes de transição e de bloqueio sem falso positivo |
| Limites de recursos | Cadernos 058–061 | Testes adversariais confirmam interrupção segura |
| Independência do produtor | Cadernos 057–061 | Verificador aceita/rejeita certificados sem confiar na saída do solver |

## 10. Plano de conformidade por etapas

**Etapa A — congelar contratos.** Resolver a canonicalização exata do pacote, algoritmo de digest, campos obrigatórios e versionamento.

**Etapa B — testar o núcleo racional isoladamente.** Executar RAT1–RAT12 e testes de propriedades do Caderno 060; registrar sementes quando houver aleatoriedade, ambiente e saída integral.

**Etapa C — testar o parser e o pacote.** Executar FMT1–FMT12 e os testes de canonicalidade, chaves duplicadas e digest do Caderno 058.

**Etapa D — testar as fixtures matemáticas.** Executar PROT1–PROT16 do Caderno 059, incluindo casos positivos, negativos e de gap.

**Etapa E — integração independente.** Conectar o verificador LP ao núcleo racional único e repetir toda a suíte sem duplicar lógica aritmética.

**Etapa F — adversarial e recursos.** Testar limites, pacotes hostis, dimensões extremas e interrupções; confirmar que nenhuma falha parcial produz estado de aprovação.

**Etapa G — reprodução independente.** Uma segunda implementação ou revisor independente deve verificar os mesmos pacotes e comparar resultados, com divergências documentadas.

Nenhuma etapa posterior deve ser declarada concluída apenas porque a especificação foi escrita.

## 11. Critérios de aceitação e refutação

A especificação integrada será considerada implementada somente quando:
- todos os contratos tiverem versões explícitas e sem ambiguidades conhecidas;
- o núcleo racional passar os testes de referência e propriedades;
- parser e canonicalização passarem testes positivos e adversariais;
- as fixtures LP e Farkas produzirem os estados esperados;
- casos inválidos forem rejeitados e casos de limite forem indeterminados, nunca aprovados;
- os resultados puderem ser reproduzidos a partir dos artefatos publicados;
- uma revisão independente não encontrar divergência matemática ou de interpretação não resolvida.

A implementação será reprovada se aceitar certificado matematicamente inválido, confundir gap com ótimo exato, transformar falha de recurso em sucesso, normalizar entrada externa proibida sem registrar rejeição, ou usar ponto flutuante em etapa que deveria ser exata.

## 12. Glossário

- (A): matriz de restrições da instância LP.
- (A^{mathsf T}): transposta de (A).
- (b): vetor do lado direito das igualdades.
- (c): vetor de coeficientes da função objetivo.
- (z): vetor primal de variáveis.
- (y): vetor dual ou testemunho, conforme a convenção explicitada.
- (n,d): numerador e denominador inteiros de um racional.
- (gcd): máximo divisor comum.
- (L): limite inferior certificado (b^{mathsf T}y).
- (U): limite superior obtido do candidato primal (c^{mathsf T}z).
- (G): gap certificado (U-L).
- LP: programação linear.
- Farkas: lema de alternativa usado para certificar inviabilidade sob uma convenção matemática declarada.
- Digest: resumo criptográfico do conteúdo serializado de forma canônica; não é, sozinho, prova de correção matemática.
- Fixture: caso de teste fixado com entrada e resultado esperado.
- Canonicalização: transformação normativa de uma estrutura em representação única e determinística.

## 13. Estado final deste caderno

**Concluído neste registro:** integração documental dos contratos 058–060, sequência normativa de verificação, precedência dos estados, matriz de rastreabilidade e plano de conformidade.

**Ainda não realizado:** parser, serializador canônico executável, geração/verificação de digest real, núcleo racional implementado, verificador LP/Farkas, execução de RAT1–RAT12, FMT1–FMT12 e PROT1–PROT16, testes de propriedades, testes adversariais, benchmark, comparação independente e auditoria computacional.

**Preservação:** Fórmulas 001–122 mantidas sem alteração ou renumeração. Cadernos 001–060 preservados. Este Caderno 061 é um desenvolvimento metodológico, não uma nova fórmula principal nem uma declaração de validação científica.
