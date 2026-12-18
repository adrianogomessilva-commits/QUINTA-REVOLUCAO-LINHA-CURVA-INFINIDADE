# Caderno Técnico Experimental 069 — Auditoria de consistência do contrato LP/Farkas e pacotes de referência

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** auditoria documental crítica e proposta de errata controlada  
**Dependência:** Cadernos 057–068, com foco nos Cadernos 067 e 068  
**Escopo:** consistência interna do contrato lógico, compatibilidade entre afirmação e certificado, completude de exemplos e rastreabilidade documental.

## 1. Objetivo e limites

Este caderno examina se o contrato documental do Caderno 068 é suficientemente inequívoco para servir de base a pacotes de referência e futura implementação. A auditoria é textual e algébrica: compara definições, campos, regras e exemplos escritos.

Não é execução de parser, teste automatizado, fuzzing, validação de software, auditoria externa ou prova de segurança. As ocorrências abaixo foram identificadas por leitura comparativa dos documentos recuperados no repositório.

**Regra de preservação:** o Caderno 068 não é sobrescrito nesta etapa. As divergências são registradas como achados e propostas de correção para revisão explícita.

## 2. Resumo dos achados

| ID | Gravidade documental | Achado | Consequência potencial |
|---|---|---|---|
| A069-01 | Alta | PRIMAL_FEASIBILITY não tem forma própria de certificado inequívoca | implementação pode exigir dual indevidamente ou aceitar campos inconsistentes |
| A069-02 | Alta | conflito entre obrigatoriedade de integrity no Caderno 068 e registro anterior que a chama de opcional | pacotes diferentes podem ser considerados válidos por documentos distintos |
| A069-03 | Alta | política DECLARED/VERIFIED de integridade não define transições e autoridade de verificação | produtor pode declarar estado que consumidor interpreta como fato |
| A069-04 | Média | statement_version e target não têm gramática/semântica operacional suficiente | claims podem referir convenções ou objetos ambíguos |
| A069-05 | Média | gramática decimal racional não especifica integralmente a sintaxe de numerador e denominador | parsers podem divergir em sinais, zeros à esquerda e limites lexicais |
| A069-06 | Média | exemplos são fixtures algébricas, não pacotes completos do envelope | não se consegue verificar manualmente a conformidade integral do pacote |
| A069-07 | Média | versão 0.1.0, convenção e classe aparecem sem política de compatibilidade | versões diferentes podem ser confundidas |
| A069-08 | Média | extensions é descrito como opcional, mas deve ser vazio ou ausente e extensões desconhecidas não ampliam escopo | semântica do campo fica redundante e potencialmente ambígua |
| A069-09 | Média | precedência de erros não define casos simultâneos nem o comportamento para digest não suportado | estado final pode depender da ordem acidental do parser |
| A069-10 | Média | Índice e documentos de visão geral contêm referências históricas duplicadas/inconsistentes para o Caderno 068 | navegação e identificação da versão correta ficam prejudicadas |

Gravidade é classificação de risco documental, não medição empírica.

## 3. A069-01 — certificado de viabilidade primal isolada

O Caderno 068 permite claim.type = PRIMAL_FEASIBILITY. Entretanto, a seção de certificado define LP_PRIMAL_DUAL com ambos os campos primal_z e dual_y, sem definir um tipo de certificado primal-only. A regra de compatibilidade diz que PRIMAL_FEASIBILITY requer apenas candidato primal.

Isso produz uma lacuna de esquema: a afirmação permite uma verificação unilateral, mas o objeto de certificado descrito exige dois vetores.

### Resolução proposta

Introduzir, mediante errata versionada, certificate_type = LP_PRIMAL_ONLY, com data.primal_z e sem dual_y. A verificação deve conferir exatamente:
\[
Az=b,\qquad z\geq0.
\]
O estado final permanece VERIFIED_PRIMAL_FEASIBLE. Não calcular ou inferir dual, limite inferior ou otimalidade.

A alternativa seria remover PRIMAL_FEASIBILITY da versão inicial. A proposta deste caderno é manter a afirmação e definir o certificado primal-only, pois a checagem unilateral é matematicamente clara e útil.

## 4. A069-02 — conflito sobre a seção integrity

O Caderno 068 declara as seis seções obrigatórias, incluindo integrity. Já um registro histórico incorporado ao Índice/Registro Mestre descreve integrity como opcional. O texto do próprio Caderno 068, por sua vez, determina que a seção esteja presente, ainda que represente NOT_PROVIDED.

### Resolução proposta

Adotar uma única regra para a versão lógica proposta:
- a seção integrity é obrigatória no envelope;
- status = NOT_PROVIDED significa que não há digest verificado;
- algorithm_id = UNSPECIFIED;
- digest = null;
- a presença da seção não confere integridade criptográfica;
- ausência da seção é erro estrutural.

O trecho histórico que chama integrity de opcional deve ser marcado como supersedido por errata, não apagado sem registro. A política final exige revisão e confirmação antes de congelar o esquema.

## 5. A069-03 — estados de integridade e autoridade

O contrato lista NOT_PROVIDED, DECLARED e VERIFIED, mas não estabelece de forma suficiente:
- quem pode declarar cada estado;
- se VERIFIED pode ser fornecido no pacote de entrada;
- quem realiza a verificação;
- qual algoritmo e versão são aceitos;
- quais bytes ou representação são cobertos;
- como divergências são classificadas.

### Resolução proposta

Tratar o campo recebido do produtor como **declaração não confiável**. O verificador deve produzir seu próprio resultado de integridade, separado do dado recebido. Até existir especificação de serialização e digest:
- aceitar apenas NOT_PROVIDED, UNSPECIFIED e null como estado de integridade da entrada;
- rejeitar DECLARED ou VERIFIED como estados de entrada nesta versão, ou classificá-los em um campo de declaração não autoritativa explicitamente separado;
- nunca converter a palavra VERIFIED enviada pelo produtor em verificação efetiva.

Essa é uma proposta de endurecimento, ainda dependente de aprovação documental.

## 6. A069-04 — target e statement_version

target é descrito como identificador do objeto declarado, “por exemplo instance”, mas não há catálogo de identificadores nem regra de referência. statement_version é textual, mas não há formato, valor permitido ou ligação normativa com convention_id.

### Resolução proposta

Para a primeira versão:
- fixar target = instance;
- fixar statement_version por combinação claim/convenção, em catálogo fechado;
- rejeitar identificadores diferentes ou desconhecidos;
- não aceitar referências arbitrárias, caminhos, URLs ou nomes resolvidos dinamicamente.

Catálogo proposto:
- OPTIMALITY → LP_OPTIMALITY_V1;
- PRIMAL_DUAL_BOUND → LP_PRIMAL_DUAL_BOUND_V1;
- PRIMAL_FEASIBILITY → LP_PRIMAL_FEASIBILITY_V1;
- INFEASIBILITY_FARKAS → LP_FARKAS_INFEASIBILITY_V1.

## 7. A069-05 — gramática racional precisa

A regra n/d já exige denominador positivo, coprimalidade e zero como 0/1, mas a gramática lexical deve ser fechada para evitar interpretações diferentes.

### Gramática textual proposta

- numerador: 0 ou -?[1-9][0-9]*;
- denominador: [1-9][0-9]*;
- cadeia completa: numerador, barra literal /, denominador;
- depois da leitura, exigir gcd(abs(n), d) = 1;
- rejeitar -0/d, pois zero só pode ser 0/1;
- rejeitar espaços, sinais +, zeros à esquerda, separadores de milhar, notação exponencial, dígitos Unicode visualmente semelhantes e qualquer caractere extra.

A gramática é conceitual até que uma codificação física e um parser sejam escolhidos. Limites de comprimento/dígitos permanecem decisão de recursos; não se deve alocar memória ilimitada para validar um token.

## 8. A069-06 — pacote completo de referência

Os exemplos do Caderno 068 demonstram as condições algébricas, mas não exibem objetos completos com todas as seis seções do envelope. Portanto, não provam que o esquema de pacote é internamente preenchível.

### Pacote lógico ilustrativo — LP-OPT-01

O fragmento abaixo é uma representação ilustrativa em JSON, não um vetor de bytes canônico, não um digest válido e não um teste executado:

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
        "name": "reference-fixture",
        "version": "0.1"
      }
    }

Conferência algébrica manual:
- A tem 1×2; b tem comprimento 1; c e z têm comprimento 2; y tem comprimento 1.
- Az = 1 = b e z ≥ 0.
- Aᵀy = (1,1) ≤ (1,2).
- L = bᵀy = 1; U = cᵀz = 1.
- A igualdade dos objetivos, junto à viabilidade primal e dual, certifica ótimo exato para a instância declarada.

O exemplo depende da proposta de statement_version do A069-04. Deve ser harmonizado no contrato após aprovação.

## 9. Pacotes inválidos e resultados esperados

Os casos abaixo são mutações conceituais do pacote ilustrativo. Não foram executados em parser.

| Caso | Mutação | Resultado esperado |
|---|---|---|
| NEG-01 | remover seção integrity | REJECTED_MALFORMED |
| NEG-02 | adicionar chave superior desconhecida | REJECTED_MALFORMED |
| NEG-03 | repetir a chave n no mesmo objeto | REJECTED_MALFORMED |
| NEG-04 | trocar 1/1 por 2/2 | REJECTED_NONCANONICAL_RATIONAL |
| NEG-05 | mudar m para 2 sem ampliar A e b | REJECTED_DIMENSION_MISMATCH |
| NEG-06 | usar PRIMAL_FEASIBILITY com certificado dual obrigatório mas sem dual_y, sob esquema atual | incompatibilidade documental; requer resolução A069-01 |
| NEG-07 | mudar claim para Farkas sem mudar tipo e dados do certificado | REJECTED_MALFORMED ou REJECTED_MATHEMATICAL, conforme ordem formal a congelar |
| NEG-08 | fornecer integrity.status = VERIFIED sem mecanismo de digest definido | rejeitar como estado de entrada não autorizado, conforme proposta A069-03 |
| NEG-09 | usar -0/1 ou 0/5 | REJECTED_NONCANONICAL_RATIONAL |
| NEG-10 | statement_version não catalogado | REJECTED_UNSUPPORTED_SCOPE |

A classificação final entre erro estrutural, escopo e erro matemático deve ser congelada em tabela de precedência. Não escolher o estado conforme conveniência da implementação.

## 10. A069-07 a A069-09 — versão, extensões e precedência

### Versão

A versão 0.1.0 deve ser identificada como rascunho documental. Uma mudança incompatível em campos, gramática ou semântica requer incremento de versão incompatível; correções editoriais sem mudança semântica podem receber revisão documental, desde que rastreadas. A política formal de versionamento ainda precisa ser aprovada.

### Extensões

Para a primeira versão estrita, recomenda-se remover o campo extensions em vez de mantê-lo sempre vazio. Se mantido, só aceitar lista vazia. Nenhuma extensão desconhecida deve alterar a semântica. Uma extensão futura precisa de registro, versão e testes próprios.

### Precedência proposta

1. Limite bruto de tamanho/recursos de recepção.
2. Sintaxe do documento e duplicidade de chaves.
3. Campos obrigatórios, tipos e chaves permitidas.
4. Identificador, versão e escopo.
5. Gramática/canonicalidade racional.
6. Dimensões e compatibilidade claim/certificate.
7. Integridade, apenas se mecanismo de verificação estiver implementado e habilitado.
8. Aritmética exata e condições matemáticas.
9. Classificação final.

Se o limite bruto impedir leitura segura, retornar indeterminação/rejeição de recurso conforme política operacional futura; nunca continuar com conteúdo parcial. Se houver múltiplos erros, a precedência deve produzir um estado determinístico e registrar os demais achados quando seguro.

## 11. A069-10 — reconciliação documental

A leitura do Índice de Fórmulas revelou dois registros para o Caderno 068, com nomes de arquivo distintos. Um dos links aponta para CADERNO_TECNICO_EXPERIMENTAL_068_CONTRATO_ENTRADA_VERIFICADOR_LP_FARKAS.md, enquanto o arquivo recuperado nesta auditoria é CADERNO_TECNICO_EXPERIMENTAL_068_CONTRATO_MINIMO_ENTRADA_VERIFICADOR_LP_FARKAS.md. O registro antigo também chama a versão de LPF-INPUT-1.0-draft e descreve integrity como opcional, divergindo do conteúdo atual.

A reconciliação proposta:
1. manter o arquivo efetivamente existente como referência canônica do Caderno 068;
2. marcar o registro histórico anterior como supersedido, sem apagar sua proveniência;
3. remover o link duplicado/inexistente do Índice;
4. manter uma única entrada atual no README e no Registro Mestre;
5. registrar que integrity é obrigatória no contrato proposto, com estado NOT_PROVIDED até haver digest definido;
6. atualizar o Caderno 067 para apontar à revisão de consistência 069 antes do congelamento.

Nenhuma exclusão de arquivo deve ser feita sem confirmar que não há conteúdo exclusivo.

## 12. Decisões propostas para a revisão controlada do Caderno 068

| Tema | Proposta deste caderno | Estado |
|---|---|---|
| Certificado primal-only | adicionar LP_PRIMAL_ONLY | aguarda aprovação documental |
| Seção integrity | obrigatória; NOT_PROVIDED por padrão | aguarda reconciliação do histórico |
| Digest recebido | não confiável; verificação é resultado do verificador | aguarda definição de integridade |
| target | fixar instance | proposta |
| statement_version | catálogo fechado por tipo de claim | proposta |
| Racional | gramática lexical fechada e -0 rejeitado | proposta |
| Pacotes completos | adicionar fixtures integrais por claim | próximo trabalho |
| extensions | remover ou aceitar apenas lista vazia | proposta |
| Precedência | ordem explícita da seção 10 | proposta |
| Versão | manter 0.1.0 como rascunho até congelamento | proposta |

## 13. Próximos passos obrigatórios

1. Revisar cada achado e aceitar, rejeitar ou alterar sua resolução, com justificativa.
2. Emitir errata versionada do Caderno 068, preservando a versão anterior e o histórico.
3. Criar pacotes completos para PRIMAL_FEASIBILITY, PRIMAL_DUAL_BOUND, OPTIMALITY e INFEASIBILITY_FARKAS.
4. Criar mutações negativas para cada campo, tipo, dimensão, chave e estado.
5. Conferir manualmente cada pacote com aritmética racional exata.
6. Só depois congelar o contrato implementável e especificar serialização/digest.
7. Implementar e testar em etapa posterior, com logs e versões reproduzíveis.

## 14. Estado real

**Realizado:** leitura comparativa dos documentos; identificação de dez achados; proposta de resolução; um pacote LP-OPT-01 integral ilustrativo; catálogo inicial de mutações negativas; proposta de precedência e reconciliação documental.

**Não realizado:** execução de parser, testes automatizados, fuzzing, digest, verificador, benchmark, comparação independente ou auditoria externa. O pacote JSON é exemplo textual, não foi validado por software e não possui digest.

**Conclusão:** o Caderno 068 ainda não deve ser declarado congelado nem pronto para implementação. O Caderno 069 reduz ambiguidades ao torná-las explícitas, mas suas propostas precisam ser incorporadas por errata controlada. Fórmulas 001–122 permanecem intactas; nenhum novo número de fórmula principal foi criado ou renumerado.


## Nota de revisão posterior — Caderno 070

A classificação inicial de A069-01 foi refinada no Caderno 070. A ausência de um certificado primal-only dedicado não constitui, por si só, contradição lógica: o contrato 068 pode exigir o tipo LP_PRIMAL_DUAL, contendo primal_z e dual_y, enquanto o claim PRIMAL_FEASIBILITY autoriza concluir somente a viabilidade primal. O ponto passa a ser uma decisão de minimalidade/eficiência do certificado. Esta nota não apaga o registro original do achado; documenta sua reavaliação posterior. Ver [Caderno 070](CADERNO_TECNICO_EXPERIMENTAL_070_PACOTES_REFERENCIA_LP_FARKAS_E_REVISAO_ACHADOS.md).


## Reconciliação posterior — Caderno 072

O Caderno 072 consolida as propostas desta auditoria e registra a evolução do A069-01: LP_PRIMAL_ONLY permanece opção futura, não requisito atual, conforme reavaliação do Caderno 070 e matriz do 071. As propostas de target, statement_version, integrity, gramática racional, extensions e precedência foram reunidas em uma errata candidata. Ver [Caderno 072](CADERNO_TECNICO_EXPERIMENTAL_072_ERRATA_CONTROLADA_CONTRATO_LP_FARKAS.md). A errata não foi aprovada nem congelada; os pontos abertos permanecem explícitos.
