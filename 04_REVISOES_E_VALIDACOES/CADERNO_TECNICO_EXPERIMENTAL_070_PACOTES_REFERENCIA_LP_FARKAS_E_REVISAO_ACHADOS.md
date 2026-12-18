# Caderno Técnico Experimental 070 — Pacotes completos de referência LP/Farkas e revisão dos achados documentais

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** construção de fixtures integrais e revisão crítica de auditoria documental  
**Dependência:** Cadernos 057–069  
**Escopo:** quatro classes de afirmação previstas no Caderno 068, com pacotes ilustrativos completos.

## 1. Objetivo e limites

Este caderno transforma os exemplos algébricos dos Cadernos 068–069 em quatro objetos de pacote completos, cada um contendo as seis seções do envelope: `format`, `instance`, `claim`, `certificate`, `integrity` e `producer`.

Os pacotes são exemplos textuais para revisão do contrato. Não foram submetidos a parser, não possuem digest e não constituem testes executados. Os resultados esperados foram conferidos por dedução algébrica manual.

**Convenção matemática:** primal \(\min c^Tz\), \(Az=b\), \(z\geq0\); dual \(\max b^Ty\), \(A^Ty\leq c\); Farkas para inviabilidade de \(Az=b,z\geq0\): \(A^Ty\geq0\), \(b^Ty<0\).

## 2. Revisão crítica do achado A069-01

O Caderno 069 classificou como achado de alta gravidade a falta de um certificado primal-only dedicado para `PRIMAL_FEASIBILITY`.

A releitura do contrato 068 permite uma conclusão mais precisa: **isso não é, por si só, uma contradição lógica obrigatória**. O Caderno 068 define `LP_PRIMAL_DUAL` com `primal_z` e `dual_y`, e a afirmação `PRIMAL_FEASIBILITY` exige que o candidato primal satisfaça \(Az=b,z\geq0\). Um pacote pode fornecer ambos os vetores, enquanto o verificador limita a conclusão ao claim de viabilidade primal. O vetor dual adicional não autoriza inferir uma conclusão mais forte que a afirmação solicitada.

Assim:
- A069-01 deve ser reclassificado de “lacuna impeditiva/alta” para **decisão de minimalidade do certificado**;
- não é necessário adicionar `LP_PRIMAL_ONLY` para tornar os quatro pacotes abaixo interpretáveis;
- a versão inicial pode exigir `LP_PRIMAL_DUAL` também para `PRIMAL_FEASIBILITY`, verificando apenas o lado primal para esse claim, ou uma revisão futura pode introduzir certificado mais enxuto;
- qualquer conclusão dual/otimalidade adicional só pode ser emitida se estiver explicitamente reivindicada e todas as condições correspondentes forem verificadas.

Esta revisão reduz a força do achado anterior; não deve ser ocultada. O histórico do Caderno 069 permanece preservado.

## 3. Pacote REF-070-01 — PRIMAL_FEASIBILITY

Instância: \(z_1+z_2=1\), \(z\geq0\), com \(A=[1\;1]\), \(b=[1]\), \(c=[1,2]\). Candidato primal \(z=[1,0]\). O dual \(y=[1]\) também é fornecido porque o contrato atual associa esses dois campos ao tipo `LP_PRIMAL_DUAL`; a afirmação, contudo, solicita apenas viabilidade primal.

```json
{
  "format": {
    "schema_id": "genialidade.lp-farkas-input",
    "schema_version": "0.1.0",
    "problem_class": "LP_RATIONAL_STANDARD_MIN",
    "convention_id": "LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1"
  },
  "instance": {
    "m": 1,
    "n": 2,
    "A": [["1/1", "1/1"]],
    "b": ["1/1"],
    "c": ["1/1", "2/1"]
  },
  "claim": {
    "type": "PRIMAL_FEASIBILITY",
    "target": "instance",
    "statement_version": "LP_PRIMAL_FEASIBILITY_V1"
  },
  "certificate": {
    "certificate_type": "LP_PRIMAL_DUAL",
    "data": {
      "primal_z": ["1/1", "0/1"],
      "dual_y": ["1/1"]
    }
  },
  "integrity": {
    "status": "NOT_PROVIDED",
    "algorithm_id": "UNSPECIFIED",
    "digest": null
  },
  "producer": {
    "name": "GENIALIDADE-reference-fixtures",
    "version": "0.1"
  }
}
```

**Conferência manual:** \(Az=1=b\); ambas as coordenadas de z são não negativas. Resultado esperado para o claim: `VERIFIED_PRIMAL_FEASIBLE`. Não concluir otimalidade, mesmo que os dados fornecidos também permitam verificar um dual coincidente; o alcance da saída deve respeitar o claim ou uma política explícita de verificação de múltiplas afirmações.

## 4. Pacote REF-070-02 — PRIMAL_DUAL_BOUND

Mesma instância. Candidato primal \(z=[0,1]\), dual \(y=[1]\). O primal é viável; o dual também, pois \(A^Ty=[1,1]\leq[1,2]\). Os objetivos são \(L=1\) e \(U=2\), logo \(L\leq U\) e o gap é 1.

```json
{
  "format": {
    "schema_id": "genialidade.lp-farkas-input",
    "schema_version": "0.1.0",
    "problem_class": "LP_RATIONAL_STANDARD_MIN",
    "convention_id": "LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1"
  },
  "instance": {
    "m": 1,
    "n": 2,
    "A": [["1/1", "1/1"]],
    "b": ["1/1"],
    "c": ["1/1", "2/1"]
  },
  "claim": {
    "type": "PRIMAL_DUAL_BOUND",
    "target": "instance",
    "statement_version": "LP_PRIMAL_DUAL_BOUND_V1"
  },
  "certificate": {
    "certificate_type": "LP_PRIMAL_DUAL",
    "data": {
      "primal_z": ["0/1", "1/1"],
      "dual_y": ["1/1"]
    }
  },
  "integrity": {
    "status": "NOT_PROVIDED",
    "algorithm_id": "UNSPECIFIED",
    "digest": null
  },
  "producer": {
    "name": "GENIALIDADE-reference-fixtures",
    "version": "0.1"
  }
}
```

**Conferência manual:** \(Az=1=b\), \(z\geq0\), \(A^Ty=(1,1)\leq(1,2)=c\), \(L=b^Ty=1\), \(U=c^Tz=2\), \(G=U-L=1\). Resultado esperado: `VERIFIED_PRIMAL_DUAL_BOUND`. O pacote não prova que o candidato primal seja ótimo.

## 5. Pacote REF-070-03 — OPTIMALITY

Mesma instância, com \(z=[1,0]\) e \(y=[1]\). Ambos os candidatos são viáveis e os objetivos coincidem.

```json
{
  "format": {
    "schema_id": "genialidade.lp-farkas-input",
    "schema_version": "0.1.0",
    "problem_class": "LP_RATIONAL_STANDARD_MIN",
    "convention_id": "LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1"
  },
  "instance": {
    "m": 1,
    "n": 2,
    "A": [["1/1", "1/1"]],
    "b": ["1/1"],
    "c": ["1/1", "2/1"]
  },
  "claim": {
    "type": "OPTIMALITY",
    "target": "instance",
    "statement_version": "LP_OPTIMALITY_V1"
  },
  "certificate": {
    "certificate_type": "LP_PRIMAL_DUAL",
    "data": {
      "primal_z": ["1/1", "0/1"],
      "dual_y": ["1/1"]
    }
  },
  "integrity": {
    "status": "NOT_PROVIDED",
    "algorithm_id": "UNSPECIFIED",
    "digest": null
  },
  "producer": {
    "name": "GENIALIDADE-reference-fixtures",
    "version": "0.1"
  }
}
```

**Conferência manual:** \(Az=b\), \(z\geq0\), \(A^Ty=(1,1)\leq(1,2)=c\), \(L=1\), \(U=1\). Pela dualidade fraca, igualdade dos limites viáveis certifica ótimo exato para a instância declarada. Resultado esperado: `VERIFIED_OPTIMAL_EXACT`.

## 6. Pacote REF-070-04 — INFEASIBILITY_FARKAS

Instância: \(-z=1\), \(z\geq0\), com \(A=[-1]\), \(b=[1]\), \(c=[0]\), \(m=n=1\). O vetor \(y=[-1]\) é testemunho Farkas.

```json
{
  "format": {
    "schema_id": "genialidade.lp-farkas-input",
    "schema_version": "0.1.0",
    "problem_class": "LP_RATIONAL_STANDARD_MIN",
    "convention_id": "LP_EQ_NONNEG_MIN_DUAL_FREE_FARKAS_V1"
  },
  "instance": {
    "m": 1,
    "n": 1,
    "A": [["-1/1"]],
    "b": ["1/1"],
    "c": ["0/1"]
  },
  "claim": {
    "type": "INFEASIBILITY_FARKAS",
    "target": "instance",
    "statement_version": "LP_FARKAS_INFEASIBILITY_V1"
  },
  "certificate": {
    "certificate_type": "FARKAS",
    "data": {
      "farkas_y": ["-1/1"]
    }
  },
  "integrity": {
    "status": "NOT_PROVIDED",
    "algorithm_id": "UNSPECIFIED",
    "digest": null
  },
  "producer": {
    "name": "GENIALIDADE-reference-fixtures",
    "version": "0.1"
  }
}
```

**Conferência manual:** \(A^Ty=(-1)(-1)=1\geq0\) e \(b^Ty=(1)(-1)=-1<0\). Logo, o sistema \(Az=b,z\geq0\) é inviável. Resultado esperado: `VERIFIED_INFEASIBLE`.

## 7. Matriz comparativa dos quatro pacotes

| REF | Claim | Tipo de certificado | Condições centrais | Resultado esperado |
|---|---|---|---|---|
| 070-01 | PRIMAL_FEASIBILITY | LP_PRIMAL_DUAL | \(Az=b,z\geq0\) | VERIFIED_PRIMAL_FEASIBLE |
| 070-02 | PRIMAL_DUAL_BOUND | LP_PRIMAL_DUAL | primal e dual viáveis; \(L\leq U\) | VERIFIED_PRIMAL_DUAL_BOUND |
| 070-03 | OPTIMALITY | LP_PRIMAL_DUAL | primal e dual viáveis; \(L=U\) | VERIFIED_OPTIMAL_EXACT |
| 070-04 | INFEASIBILITY_FARKAS | FARKAS | \(A^Ty\geq0,b^Ty<0\) | VERIFIED_INFEASIBLE |

Todos os pacotes incluem as seis seções do envelope e racionais no formato textual canônico proposto pelo Caderno 068. Isso demonstra preenchibilidade manual dos quatro casos sob a interpretação apresentada, não conformidade executável.

## 8. Revisão das ambiguidades ainda abertas

1. **Escopo da saída para PRIMAL_FEASIBILITY:** o pacote pode conter dual_y, mas o verificador deve emitir apenas a conclusão pedida, salvo se o contrato definir explicitamente saídas adicionais.
2. **Campos statement_version:** os quatro identificadores usados são candidatos propostos no Caderno 069; ainda precisam ser incorporados ao catálogo normativo do Caderno 068.
3. **integrity:** os quatro pacotes usam NOT_PROVIDED / UNSPECIFIED / null. Isso é compatível com a regra provisória do Caderno 068, mas a semântica e a autoridade dos demais estados continuam a exigir decisão formal.
4. **producer:** os valores são ilustrativos; ainda falta gramática e limite de tamanho para strings de metadados.
5. **Números inteiros m e n:** o contrato precisa fixar limites máximos e representação lexical/JSON para evitar overflow e alocações excessivas.
6. **Chaves duplicadas:** JSON textual comum pode perder duplicatas dependendo do parser; a implementação deverá usar parser que detecte duplicidade antes de materializar objetos em mapa, ou outra codificação que preserve essa informação.
7. **Claim/certificate incompatíveis:** a tabela de combinações permitidas deve ser normativa e fechada; combinações não listadas devem ser rejeitadas antes da etapa matemática.
8. **Integridade versus validade matemática:** digest válido prova correspondência com bytes cobertos, não correção matemática; certificado matematicamente correto não autentica o produtor.

## 9. Casos negativos mínimos derivados

| ID | Mutação | Estado esperado ou questão |
|---|---|---|
| NEG-070-01 | REF-070-01 com \(z=[0,0]\) | REJECTED_MATHEMATICAL |
| NEG-070-02 | REF-070-02 com \(y=[2]\) | REJECTED_MATHEMATICAL |
| NEG-070-03 | REF-070-03 com \(z=[0,1]\), mantendo \(y=[1]\) | REJECTED_MATHEMATICAL para OPTIMALITY: gap positivo |
| NEG-070-04 | REF-070-04 com \(y=[1]\) | REJECTED_MATHEMATICAL: sinais não satisfazem Farkas |
| NEG-070-05 | REF-070-04 com claim OPTIMALITY | REJECTED_MALFORMED ou REJECTED_UNSUPPORTED_SCOPE conforme tabela de precedência a congelar |
| NEG-070-06 | remover integrity | REJECTED_MALFORMED |
| NEG-070-07 | rational 2/4 | REJECTED_NONCANONICAL_RATIONAL |
| NEG-070-08 | inserir chave duplicada | REJECTED_MALFORMED |
| NEG-070-09 | m=0 ou n=0 | REJECTED_MALFORMED |
| NEG-070-10 | dimensão A diferente de m×n | REJECTED_DIMENSION_MISMATCH |

Estes casos têm resultados esperados propostos, não executados.

## 10. Critérios para congelamento documental

Antes de declarar o contrato congelado, ainda é necessário:
- incorporar formalmente o catálogo de `statement_version`;
- decidir se `extensions` será removido ou permanecerá vazio;
- fechar gramática e limites de `producer.name`, `producer.version` e `build_id`;
- fechar representação e limites de m/n;
- definir matriz normativa claim × certificate_type × campos obrigatórios;
- fixar precedência determinística para erros simultâneos;
- reconciliar registros históricos que chamavam `integrity` de opcional;
- revisar a política de chaves duplicadas com a codificação física escolhida.

O contrato lógico pode ser aprovado antes da escolha de digest, mas o campo `integrity` deve continuar explicitamente não verificado. A serialização e o digest permanecem um contrato separado.

## 11. Estado real

**Realizado:** quatro pacotes completos escritos; conferência algébrica manual; matriz comparativa; dez mutações negativas propostas; revisão crítica do achado A069-01; identificação de ambiguidades residuais.

**Não realizado:** parser, validação automática dos pacotes, testes unitários, fuzzing, digest, verificador, benchmark, comparação independente ou auditoria externa.

**Conclusão:** os quatro claims podem ser ilustrados por pacotes completos sob o envelope do Caderno 068. A revisão reduz A069-01 de bloqueio estrutural para escolha de minimalidade do certificado. O contrato ainda não está congelado: os pontos da seção 10 precisam de decisão controlada. Fórmulas 001–122 permanecem intactas; nenhum novo número de fórmula principal foi criado ou renumerado.


## Matriz de compatibilidade posterior — Caderno 071

Os quatro pacotes REF-070-01 a REF-070-04 foram organizados em uma matriz normativa proposta no Caderno 071, que define compatibilidade claim/certificate, campos, verificações e limites de conclusão. A matriz não implica execução dos pacotes. Ver [Caderno 071](CADERNO_TECNICO_EXPERIMENTAL_071_MATRIZ_COMPATIBILIDADE_CLAIM_CERTIFICATE_RESULTADO.md).
