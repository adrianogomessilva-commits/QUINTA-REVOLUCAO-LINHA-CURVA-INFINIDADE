# Caderno Técnico Experimental 058
## Formato canônico de certificados racionais e especificação de um verificador de referência

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitidade  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 055–057  
**Natureza:** especificação de dados, regras de validação e protocolo de verificação independente  
**Status:** contrato conceitual e exemplos racionais especificados; implementação e testes automatizados não executados.

---

## 1. Objetivo

Converter as ideias dos Cadernos 056–057 em um pacote de dados legível por pessoas e programas diferentes, sem depender do estado interno do solver produtor.

O pacote declara o problema, a representação exata dos números, os candidatos, os certificados, as verificações necessárias e os limites da conclusão. Ele verifica afirmações matemáticas relativas à instância declarada; não prova, sozinho, que o modelo represente corretamente a realidade.

## 2. Princípios

1. Coeficientes exatos usam frações canônicas, não decimais de precisão implícita.
2. Texto, inteiro, fração e dado ausente são tipos distintos.
3. Dimensões são explícitas e conferidas antes da álgebra.
4. A verificação racional é exata; modo aproximado exige contrato separado.
5. Falha fechada: campo ausente ou contraditório nunca produz aprovação.
6. Produtor gera; verificador confere.
7. Viabilidade não é otimalidade; aproximação não é igualdade exata.

## 3. Representação racional canônica

Cada racional é representado por numerador e denominador inteiros:

\[
r=\frac{n}{d},\qquad n\in\mathbb Z,\quad d\in\mathbb Z_{>0}.
\]

Regras:
- numerador e denominador são cadeias de dígitos ASCII;
- numerador pode começar por sinal negativo, mas nunca por sinal positivo;
- não há zeros à esquerda, exceto o próprio zero;
- denominador é estritamente positivo;
- fração reduzida: \(\gcd(|n|,d)=1\);
- zero é sempre 0/1;
- inteiro n é representado como n/1;
- formas não canônicas como menos-zero, 2/4, 01/2, 1/0 e 1/-2 são rejeitadas.

Exemplos válidos: 0/1, 1/1, -3/5, 17/4.

Cadeias evitam que um parser converta valores para ponto flutuante e perca precisão. O verificador deve impor limites documentados ao tamanho dos inteiros para evitar consumo descontrolado de recursos.

## 4. Estrutura lógica do pacote

O pacote mínimo contém:
- format: identificador e versão do formato;
- instance: identificador, versão e definição matemática;
- claim: conclusão reivindicada;
- certificate: candidatos e testemunhos;
- integrity: algoritmo e hash do conteúdo canônico;
- producer: identificação informativa do programa produtor.

A identificação do produtor não é evidência de correção. Campos críticos desconhecidos devem ser rejeitados; extensões precisam de versão ou namespace explicitamente previsto.

### 4.1 Exemplo de instância LP

O exemplo representa:

\[
\min z_1+2z_2,\quad z_1+z_2=1,\quad z_1,z_2\ge0.
\]

~~~json
{
  "format": "genialidade-rational-certificate",
  "format_version": "0.1",
  "instance": {
    "instance_id": "lp-example-001",
    "problem_type": "linear_program",
    "sense": "min",
    "matrix": [["1/1", "1/1"]],
    "rhs": ["1/1"],
    "objective": ["1/1", "2/1"],
    "variable_count": 2,
    "constraint_count": 1,
    "domain": "rational",
    "constraints": "A*z=b; z>=0"
  },
  "claim": "optimality",
  "certificate": {
    "primal": ["1/1", "0/1"],
    "dual": ["1/1"]
  },
  "integrity": {
    "algorithm": "SHA-256",
    "canonicalization": "canonical-json-with-rational-strings",
    "digest": "REPLACE_WITH_COMPUTED_DIGEST"
  },
  "producer": {
    "name": "illustrative-example",
    "version": "0"
  }
}
~~~

O digest é um marcador ilustrativo, não um hash válido. Em produção, o digest deve ser calculado sobre serialização canônica determinística, excluindo o próprio campo digest. A regra exata de canonicalização precisa ser implementada e testada antes de aceitar pacotes distribuídos.

## 5. Verificação independente primal-dual

Para:

\[
\min c^\mathsf Tz,\quad Az=b,\quad z\ge0,
\]

com dual:

\[
\max b^\mathsf Ty,\quad A^\mathsf Ty\le c,
\]

o verificador deve:

1. validar versão, campos e tipos;
2. validar a forma canônica de cada racional;
3. conferir dimensões de A, b, c, z e y;
4. calcular Az exatamente e exigir Az=b;
5. exigir z_j≥0 para todo j;
6. calcular Aᵀy exatamente e exigir Aᵀy≤c;
7. calcular U=cᵀz e L=bᵀy exatamente;
8. exigir L≤U;
9. se L=U, emitir certificado exato de ótimo para a instância declarada;
10. se L<U, emitir intervalo certificado e gap G=U−L;
11. registrar cada teste e a versão do verificador.

Não inferir viabilidade por arredondamento nem aceitar igualdade aproximada no modo racional exato.

## 6. Certificado de inviabilidade por Farkas

Para Az=b, z≥0, esta especificação adota:

\[
A^\mathsf Ty\ge0,\qquad b^\mathsf Ty<0.
\]

Se um vetor racional y satisfaz ambas, o sistema é inviável. Se existisse z≥0 com Az=b, teríamos:

\[
b^\mathsf Ty=y^\mathsf TAz=(A^\mathsf Ty)^\mathsf Tz\ge0,
\]

uma contradição.

O pacote deve reivindicar inviabilidade e incluir y. Um vetor que apenas falha em ser viável não é certificado de inviabilidade.

## 7. Estados de resposta

- VERIFIED_OPTIMAL_EXACT: primal e dual viáveis e objetivos exatamente iguais.
- VERIFIED_OPTIMALITY_GAP: limites válidos e gap positivo.
- VERIFIED_PRIMAL_FEASIBLE: apenas viabilidade primal provada.
- VERIFIED_INFEASIBLE: testemunho de Farkas válido.
- REJECTED_MALFORMED: estrutura ou representação inválida.
- REJECTED_MATHEMATICAL: condição matemática falhou.
- INDETERMINATE_RESOURCE_LIMIT: limite de recursos impediu conclusão.
- NOT_VERIFIED_UNSUPPORTED: problema ou certificado não suportado.

Nenhuma falha pode ser convertida em zero, ótimo ou sucesso.

## 8. Modelo de ameaça e limites

Considerar frações gigantescas, dimensões falsas, vetores truncados, denominadores nulos/negativos, números não canônicos, digest divergente, tipo incompatível, confusão entre viabilidade e otimalidade e uso de certificado LP em problema cônico ou não linear.

O verificador deve rejeitar chaves JSON duplicadas, limitar tamanho total e tamanho de inteiros, evitar ponto flutuante e produzir relatório determinístico.

Hash detecta alteração em relação ao conteúdo cujo digest foi calculado; não autentica o autor sem cadeia de confiança, não prova origem dos dados e não demonstra correção do modelo.

## 9. Testes de conformidade propostos

**Positivos**
- FMT1: aceitar -3/5 e calcular operações exatas.
- FMT2: aceitar o pacote LP ilustrativo com digest corretamente calculado.
- FMT3: verificar primal e dual e obter ótimo 1.
- FMT4: verificar certificado racional de Farkas em instância inviável construída para esse fim.

**Negativos**
- FMT5: rejeitar menos-zero, 2/4, 01/2, 1/0 e 1/-2.
- FMT6: rejeitar dimensões incompatíveis.
- FMT7: rejeitar primal que viole igualdade ou não negatividade.
- FMT8: rejeitar dual que viole Aᵀy≤c.
- FMT9: rejeitar gap negativo.
- FMT10: rejeitar digest divergente e chave JSON duplicada.
- FMT11: rejeitar certificado LP para tipo não suportado.
- FMT12: ao atingir limite de recursos, emitir indeterminado, nunca aprovação parcial.

**Estado:** FMT1–FMT12 especificados, não executados. Não houve implementação de parser/verificador, testes automatizados, benchmark ou medição de desempenho.

## 10. Critérios para uma implementação futura

Uma implementação só poderá ser considerada conforme após:
- parser estrito com rejeição de chaves duplicadas;
- aritmética racional exata;
- limites documentados de tamanho e recursos;
- verificação primal-dual e Farkas;
- vetores de teste positivos e negativos publicados;
- duas implementações independentes comparadas em casos comuns;
- relatório reproduzível com versão, ambiente, hashes e saída integral;
- revisão matemática independente da canonicalização e do verificador.

Concordância entre duas implementações é evidência útil, mas não prova suficiente por si só. Testes devem separar sintaxe, racionais, álgebra linear, certificados, integridade e relatórios.

## 11. Glossário

- format: nome do formato do pacote.
- format_version: versão do contrato.
- instance: definição do problema.
- claim: conclusão reivindicada.
- certificate: candidatos e testemunhos.
- integrity: metadados de integridade.
- producer: identificação informativa do produtor.
- n: numerador inteiro.
- d: denominador inteiro positivo.
- gcd: máximo divisor comum.
- A: matriz de restrições.
- b: vetor do lado direito.
- c: vetor objetivo.
- z: vetor primal.
- y: vetor dual ou testemunho de Farkas.
- L: limite inferior dual.
- U: limite superior primal.
- G=U−L: gap primal-dual.
- SHA-256: função hash criptográfica.
- Canonicalização: transformação determinística para representação única.
- Parser: componente que interpreta e valida a entrada.
- Verificador: programa que confere as condições matemáticas.

## 12. Preservação e próxima etapa

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–057 permanecem preservados.

**Realizado:** contrato conceitual; representação racional canônica; exemplo JSON; algoritmo primal-dual; convenção explícita de Farkas; estados de saída; modelo de ameaça e matriz de testes.

**Não realizado:** parser, verificador executável, FMT1–FMT12, comparação entre implementações, benchmark ou validação computacional.

**Próxima etapa:** implementar protótipo mínimo independente de aritmética racional e verificação LP/Farkas, congelar vetores de teste e submeter a implementação a entradas adversariais. Não declarar validação antes da execução e revisão dos testes.
