# Caderno Técnico Experimental 082 — Errata controlada para correção dos achados 081

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base examinada:** Cadernos 072, 080 e 081  
**Escopo:** contrato documental LP racional contínuo e certificado de Farkas, versão candidata 0.1.0.

## 1. Objetivo, preservação e estado

Este caderno responde aos oito achados A081-01 a A081-08. É uma errata proposta: não reescreve os documentos históricos, não altera retroativamente seus conteúdos e não declara aprovação normativa. Os Cadernos 072, 080 e 081 permanecem preservados.

A revisão resolve ambiguidades documentais por meio de uma proposta de fluxo P0–P12, separação de responsabilidades, contrato bootstrap explícito, matriz de resultados positivos e regra determinística para limites de recursos. Antes de implementação, a proposta ainda requer revisão adversarial e aprovação/versionamento explícitos.

Não houve execução de parser, verificador, fixture, teste automatizado, fuzzing, benchmark ou auditoria externa neste caderno. As equações são verificações conceituais e algébricas documentais.

## 2. Ordem de validação proposta — P0 a P12

Cada fase é sequencial. A primeira falha terminal observada determina o resultado principal. Nenhuma fase posterior pode ser executada após resultado terminal.

| Fase | Responsabilidade exclusiva | Resultado terminal |
|---|---|---|
| P0 | Limitar bytes brutos recebidos, antes de decodificação ou parsing. | Excesso: INDETERMINATE_RESOURCE_LIMIT. |
| P1 | Decodificar UTF-8 estrito e fazer parsing JSON incremental/estrito, detectando sintaxe inválida e chaves duplicadas; aplicar limites de profundidade, tokens e tamanho de string durante a leitura. | Erro demonstrado: REJECTED_MALFORMED. Limite impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| P2 | Confirmar raiz como objeto JSON e presença/legibilidade do envelope-bootstrap mínimo, sem interpretar campos específicos do payload de problema/certificado. | Bootstrap ausente ou estruturalmente inválido: REJECTED_MALFORMED. |
| P3 | Ler exclusivamente schema_id e schema_version nos caminhos bootstrap definidos na seção 4 e selecionar uma combinação suportada. Não validar nem percorrer payload específico do schema nesta fase. | Identificadores válidos, porém não suportados: REJECTED_UNSUPPORTED_SCOPE. |
| P4 | Validar estrutura, tipos, obrigatoriedades e campos permitidos conforme o schema selecionado. | Violação estrutural: REJECTED_MALFORMED. |
| P5 | Validar gramática e escopo dos identificadores semânticos (problem_class, convention_id, claim.type, certificate.type, statement_version e target), usando a matriz admitida. | Forma lexical/tipo inválido: REJECTED_MALFORMED. Identificador válido, mas não suportado ou combinação incompatível: REJECTED_UNSUPPORTED_SCOPE. |
| P6 | Validar a gramática lexical de cada racional com limites de comprimento/dígitos aplicados antes de conversão numérica. | Cadeia fora da gramática: REJECTED_MALFORMED. Limite impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| P7 | Validar canonicalidade racional sem normalização silenciosa, com orçamento de operações limitado. | Racional reconhecível, mas não canônico: REJECTED_NONCANONICAL_RATIONAL. Orçamento impeditivo: INDETERMINATE_RESOURCE_LIMIT. |
| P8 | Aplicar limites versionados a dimensões declaradas, quantidade de elementos, dígitos, operações, memória e demais recursos antes de alocação/materialização integral. | Limite excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P9 | Comparar dimensões declaradas com contagens efetivamente observadas durante o fluxo, usando contadores limitados e sem construir estruturas densas. | Incompatibilidade demonstrada: REJECTED_DIMENSION_MISMATCH. |
| P10 | Materializar apenas dados que passaram por P0–P9 e verificar invariantes internos da representação materializada. Não repetir a comparação de dimensões declaradas versus contagens feita em P9. | Invariante dimensional/estrutural interno violado: REJECTED_DIMENSION_MISMATCH ou REJECTED_MALFORMED, conforme a natureza; limite excedido: INDETERMINATE_RESOURCE_LIMIT. |
| P11 | Validar integrity conforme o contrato já proposto no Caderno 080, distinguindo forma malformada de mecanismo bem formado fora do escopo. | Estrutura/tipo inválido: REJECTED_MALFORMED. Mecanismo válido, mas não suportado: REJECTED_UNSUPPORTED_SCOPE. |
| P12 | Executar somente as verificações matemáticas do claim selecionado. | Violação matemática: REJECTED_MATHEMATICAL. Recurso insuficiente: INDETERMINATE_RESOURCE_LIMIT. Certificado válido: estado positivo específico do claim. |

### 2.1 Orçamento e precedência

Cada fase deve receber orçamento explícito e monotônico: bytes lidos, caracteres, tokens, profundidade, comprimento de strings, dígitos por racional, operações aritméticas, memória e elementos observados. Os limites concretos e seus valores devem ser definidos em perfil versionado antes de implementação; este caderno não inventa números de limite.

O parser deve operar incrementalmente, interrompendo a leitura assim que o limite aplicável for atingido. Não deve carregar o documento inteiro para só então descobrir que excedeu o orçamento. Conversão de numerador/denominador, cálculo de máximo divisor comum e operações de canonicalidade só ocorrem depois do limite lexical correspondente.

### 2.2 Regra determinística para erro sintático versus limite

- Se um erro sintático já foi efetivamente demonstrado antes de alcançar o limite, o resultado é REJECTED_MALFORMED.
- Se o limite é alcançado antes de haver evidência suficiente para demonstrar ou excluir o erro sintático, o resultado é INDETERMINATE_RESOURCE_LIMIT.
- O registro de diagnóstico deve indicar fase, offset/posição de byte ou token, limite atingido e se a condição sintática já estava demonstrada.
- Depois de atingido o limite, não se lê além dele para procurar erro posterior.
- Não se infere que o restante da entrada seria válido ou inválido.

Esta regra resolve A081-08 sem permitir que um erro hipotético, ainda não observado, suplante um limite real.

## 3. Fronteiras operacionais entre P8, P9 e P10

As três fases têm objetos distintos e não repetem a mesma verificação:

1. **P8 — limites declarados e orçamento:** examina dimensões declaradas e limites máximos permitidos; reserva apenas orçamento/contadores limitados. Não afirma que a quantidade real de elementos corresponde ao declarado.
2. **P9 — contagem observada e coerência:** durante leitura controlada, conta elementos efetivamente encontrados e compara essas contagens com as dimensões declaradas. Não materializa matriz densa apenas para contar.
3. **P10 — materialização e invariantes internos:** após aprovação de P8 e P9, constrói as estruturas necessárias e verifica invariantes da representação resultante (por exemplo, consistência de comprimentos internos e referências). Não refaz a comparação já concluída em P9.

Se P8 detectar dimensão declarada acima do limite, encerra antes da leitura completa. Se P9 demonstrar contagem incompatível, encerra com REJECTED_DIMENSION_MISMATCH. Se a leitura for interrompida por limite antes de uma contagem conclusiva, encerra com INDETERMINATE_RESOURCE_LIMIT, não com incompatibilidade presumida.

## 4. Contrato bootstrap proposto — resolução de A081-03 e A081-07

Para a versão candidata deste contrato, os dois campos de seleção ficam definidos no nível raiz do objeto JSON:

| Caminho JSON | Tipo obrigatório | Regra |
|---|---|---|
| `$.schema_id` | string JSON | Identificador textual não vazio; comparação exata, sensível a maiúsculas/minúsculas. |
| `$.schema_version` | string JSON | Identificador textual não vazio; comparação exata, sensível a maiúsculas/minúsculas. |

Não há coerção de número para string, aliases, fallback, busca recursiva, cópia de campos de outro objeto ou inferência de versão. Campos ausentes, tipos diferentes de string ou strings vazias são REJECTED_MALFORMED em P2/P3, conforme o momento em que a condição é observada. Um par de strings sintaticamente válido, mas não admitido pelo verificador, é REJECTED_UNSUPPORTED_SCOPE em P3.

P3 só lê os dois caminhos acima. Não percorre, interpreta, valida ou aloca o conteúdo de problem, certificate, data ou qualquer outro payload específico de schema desconhecido. Se schema_id/schema_version forem válidos, mas não suportados, a execução termina imediatamente em P3. A observabilidade mínima registra que P3 foi alcançada, os identificadores lidos e que nenhuma fase P4–P12 foi executada; não é necessário expor conteúdo sensível do payload.

**Compatibilidade:** esta localização na raiz é uma decisão proposta para a próxima versão do contrato, não uma afirmação de que todos os envelopes históricos já a seguem. Pacotes antigos não devem ser reinterpretados silenciosamente. Uma mudança aprovada exigirá nova versão de schema e regra explícita de migração.

## 5. Identificadores: forma lexical versus suporte — resolução de A081-06

A classificação ocorre em duas perguntas independentes:

- **Forma/tipo:** o valor é do tipo exigido e respeita a gramática lexical do identificador? Se não, REJECTED_MALFORMED.
- **Reconhecimento/escopo:** o identificador lexicalmente válido e sua combinação pertencem ao conjunto admitido pela versão selecionada? Se não, REJECTED_UNSUPPORTED_SCOPE.

P4 trata tipos JSON, presença de campos, estrutura e tipos de valores. P5 trata a gramática dos identificadores semânticos e a compatibilidade entre seus valores. Não se deve classificar um identificador desconhecido, mas lexicalmente válido, como malformado apenas por não ser suportado.

## 6. D080-01 reclassificado — resolução de A081-04

O exemplo anteriormente chamado D080-01 passa a ser denominado **EXEMPLO ALGÉBRICO ILUSTRATIVO E080-01**. Ele não é fixture integral, pacote serializado completo nem teste executável. Sua finalidade é demonstrar a distinção matemática entre viabilidade primal e dual.

Dados:
[
A=[1],quad b=[1],quad c=[0],quad z=[1],quad y=[1].
]

Primal:
[
min c^{mathsf T}zquad	ext{sujeito a }Az=b, zgeq0.
]
Temos (Az=1=b) e (z=1geq0): o ponto primal é viável.

Dual:
[
max b^{mathsf T}yquad	ext{sujeito a }A^{mathsf T}yleq c.
]
Temos (A^{mathsf T}y=1), enquanto (c=0); portanto (1leq0) é falso e o ponto dual é inviável.

O exemplo ilustra por que um claim exclusivamente primal não deve testar a viabilidade matemática do vetor dual, embora o envelope ainda possa exigir sua presença, forma racional e dimensão conforme a versão documental proposta. Não demonstra parsing, serialização, seleção de schema, digest, conformidade de envelope ou comportamento de software.

## 7. Base matemática e matriz de resultados positivos — resolução de A081-05

A convenção matemática é mantida, sem alteração:

**Primal**
[
min_{zinmathbb Q^n}c^{mathsf T}z
quad	ext{sujeito a}quad Az=b,quad zgeq0.
]

**Dual**
[
max_{yinmathbb Q^m}b^{mathsf T}y
quad	ext{sujeito a}quad A^{mathsf T}yleq c,
]
com (y) livre em sinal.

Para primal e dual viáveis:
[
L=b^{mathsf T}y,qquad U=c^{mathsf T}z,qquad G=U-L.
]
Deve valer (Lleq U). Igualdade (L=U) certifica otimalidade exata da instância declarada. Gap positivo sustenta somente o limite primal-dual.

**Farkas**, na convenção fixada:
[
A^{mathsf T}ygeq0,qquad b^{mathsf T}y<0.
]

A matriz abaixo consolida os estados positivos e os limites das afirmações autorizadas, preservando os identificadores já registrados no Caderno 072:

| claim.type | Predicados matemáticos exigidos | Estado positivo | Afirmação autorizada | Afirmações não autorizadas |
|---|---|---|---|---|
| PRIMAL_FEASIBILITY | (Az=b) e (zgeq0); validar forma/dimensão de dual_y, sem testar sua viabilidade matemática | VERIFIED_PRIMAL_FEASIBLE | O vetor primal apresentado é viável para a instância declarada. | Não afirma viabilidade dual, limite, otimalidade ou unicidade. |
| PRIMAL_DUAL_BOUND | (Az=b), (zgeq0), (A^{mathsf T}yleq c), (Lleq U) | VERIFIED_PRIMAL_DUAL_BOUND | Os pontos primal/dual apresentados são viáveis e fornecem limite inferior/superior certificado para a instância. | Não afirma otimalidade se (L<U), nem unicidade. |
| OPTIMALITY | Primal viável, dual viável e (L=U) | VERIFIED_OPTIMAL_EXACT | O valor primal-dual comum é o ótimo exato da instância declarada. | Não afirma unicidade da solução, robustez a dados diferentes ou validade fora da instância. |
| INFEASIBILITY_FARKAS | (A^{mathsf T}ygeq0) e (b^{mathsf T}y<0) | VERIFIED_INFEASIBLE | A instância (Az=b, zgeq0) é inviável, sob as hipóteses e convenção declaradas. | Não afirma inviabilidade de outro modelo, versão ou conjunto de dados. |

Estados negativos e indeterminados permanecem distintos: REJECTED_MALFORMED, REJECTED_UNSUPPORTED_SCOPE, REJECTED_NONCANONICAL_RATIONAL, REJECTED_DIMENSION_MISMATCH, REJECTED_MATHEMATICAL e INDETERMINATE_RESOURCE_LIMIT não podem ser convertidos em estados positivos nem confundidos entre si. O estado positivo depende exclusivamente do claim efetivamente selecionado; não há downgrade automático de OPTIMALITY para PRIMAL_DUAL_BOUND.

## 8. Rastreabilidade dos oito achados

| Achado | Resolução proposta neste caderno | Seção |
|---|---|---|
| A081-01 — limites tardios | Limites brutos, lexicais e de dígitos antes de conversão/canonicalidade; orçamento incremental | 2 e 2.1 |
| A081-02 — sobreposição P8/P9/P10 | Fronteiras entre limite, contagem em fluxo e materialização | 3 |
| A081-03 — bootstrap incompleto | Caminhos raiz e tipos exatos para schema_id/schema_version | 4 |
| A081-04 — exemplo não integral | Reclassificação como exemplo algébrico ilustrativo | 6 |
| A081-05 — resultados positivos incompletos | Matriz claim/predicados/estado/afirmações autorizadas e proibidas | 7 |
| A081-06 — malformed versus unsupported | Separação forma lexical/tipo e reconhecimento/escopo | 5 |
| A081-07 — payload de schema desconhecido | Encerramento em P3 sem percorrer payload e registro observável da parada | 4 |
| A081-08 — precedência erro/limite | Regra baseada na primeira evidência efetivamente observada, com offset e parada | 2.2 |

## 9. Pontos que permanecem abertos

1. Aprovação formal da localização raiz do bootstrap e da regra de versionamento/migração.
2. Definição dos valores concretos dos limites de recursos em perfil versionado, com justificativa e análise de ameaças.
3. Definição completa da gramática lexical dos identificadores e dos limites de seus comprimentos.
4. Fechamento do contrato de integrity, incluindo algoritmos admitidos e semântica de ausência, sem confundir integridade de conteúdo com validade matemática.
5. Pacotes de referência serializados integralmente para cada claim, incluindo schema, envelope, canonicalização e integridade.
6. Implementação independente e testes automatizados antes de qualquer declaração de conformidade.

## 10. Plano de validação posterior

Após revisão adversarial e aprovação explícita do contrato:

- criar fixtures positivos e negativos para cada fase P0–P12;
- testar schema desconhecido com payload deliberadamente inválido e comprovar encerramento em P3 sem inspeção posterior;
- testar erro sintático antes do limite e limite antes de evidência sintática conclusiva;
- testar strings/racionais próximos e acima dos limites sem conversão antecipada;
- comparar dimensões declaradas, contagens em fluxo e invariantes materializados;
- executar testes diferenciais em pelo menos duas implementações independentes;
- registrar versões, ambiente, comandos, saídas integrais e hashes dos artefatos.

Até que isso ocorra, os itens acima são protocolo proposto, não resultados de execução.

## 11. Conclusão e estado

O Caderno 082 oferece uma resolução documental rastreável para os oito achados do Caderno 081. A principal melhoria é separar explicitamente leitura limitada, seleção de schema, validação estrutural, reconhecimento semântico, contagem, materialização e verificação matemática.

**Estado final:** errata documental proposta; oito achados tratados no texto; ainda não aprovada nem congelada; sem implementação e sem testes computacionais executados. A conferência algébrica de E080-01 é ilustrativa e não constitui validação de software.

**Próxima etapa:** Caderno Técnico Experimental 083 — revisão adversarial independente do Caderno 082.
