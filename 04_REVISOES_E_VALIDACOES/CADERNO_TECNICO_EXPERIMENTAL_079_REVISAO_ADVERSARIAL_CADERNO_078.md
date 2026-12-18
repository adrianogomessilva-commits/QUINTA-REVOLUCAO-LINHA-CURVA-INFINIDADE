# Caderno Técnico Experimental 079 — Revisão adversarial do Caderno 078

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não aprovada, não congelada e não implementada  
**Documentos examinados:** Cadernos 072, 075, 076, 077 e 078  
**Escopo:** contrato documental LP racional contínuo e certificado Farkas, versão candidata 0.1.0.

## 1. Objetivo e regra de preservação

Esta revisão procura contradições internas, regressões em relação aos documentos anteriores, classificações ambíguas e erros de transcrição no Caderno 078. Não substitui nem reescreve os documentos examinados. As correções devem ser feitas por errata controlada posterior, preservando os textos e hashes históricos.

## 2. Achados

### A079-01 — Catálogo statement_version já existe no Caderno 072

**Evidência:** a seção 4 do Caderno 072 lista explicitamente:
- PRIMAL_FEASIBILITY → LP_PRIMAL_FEASIBILITY_V1;
- PRIMAL_DUAL_BOUND → LP_PRIMAL_DUAL_BOUND_V1;
- OPTIMALITY → LP_OPTIMALITY_V1;
- INFEASIBILITY_FARKAS → LP_FARKAS_INFEASIBILITY_V1;
todos com target = instance.

**Contradição:** o Caderno 078 afirma que o catálogo não foi integralmente recuperado/consolidado e o mantém como bloqueio.

**Correção proposta:** retirar a alegação de ausência do catálogo. Acrescentar statement_version à matriz positiva do Caderno 078 e exigir correspondência exata entre claim.type, statement_version e target. O catálogo já documentado deve ser conferido contra os pacotes REF-070 antes de ser considerado fechado para implementação.

**Classificação:** achado documental confirmado por comparação direta.

### A079-02 — Ordem de validação do bootstrap contraditória

**Evidência:** a seção 2 do Caderno 078 diz que P3 lê format.schema_id e format.schema_version após validar JSON e objeto superior. Porém, a seção 5 coloca em P2 a verificação de “seções obrigatórias” antes da seleção de schema em P3.

**Problema:** a obrigatoriedade e a forma de campos específicos dependem do schema selecionado. Validá-los antes da seleção pode aplicar regras da versão errada.

**Correção proposta:**
1. P0: limite bruto de bytes.
2. P1: UTF-8 e sintaxe JSON estrita, incluindo detecção de chaves duplicadas, com limites.
3. P2: validar somente que a raiz é objeto e que o envelope-bootstrap mínimo é legível; não validar ainda campos específicos de versão.
4. P3: selecionar schema_id/schema_version exatos.
5. P4: validar o objeto completo contra o schema selecionado, incluindo seções obrigatórias, campos, tipos e campos extras.
6. P5: validar identificadores, statement_version e matriz de compatibilidade.
7. Etapas posteriores: racionais, recursos, dimensões, integrity e matemática, com precedência explicitamente versionada.

**Classificação:** contradição lógica confirmada.

### A079-03 — Equações matemáticas corrompidas na representação textual do Caderno 078

**Evidência:** a seção 10 recuperada contém sequências como `Az=b,qquad zge0`, `A^{mathsf T}yle c` e `Lle U`, em vez de expressões matemáticas válidas. A mesma seção contém delimitadores matemáticos sem os comandos LaTeX necessários.

**Risco:** leitores e ferramentas podem interpretar incorretamente as condições primal, dual, limite e Farkas.

**Correção proposta:** substituir por texto matemático simples e inequívoco na errata:
- Primal: A z = b e z ≥ 0.
- Dual: Aᵀ y ≤ c, com y livre em sinal.
- Limites: L = bᵀ y; U = cᵀ z; exigir L ≤ U.
- Otimalidade exata: L = U.
- Farkas: Aᵀ y ≥ 0 e bᵀ y < 0.

Não alterar as condições matemáticas dos Cadernos 070–072. Conferir o arquivo bruto após publicação para garantir que a notação não foi danificada por escape de barras invertidas.

**Classificação:** defeito de transcrição/documentação confirmado.

### A079-04 — Erro de fechamento de código em primal_z

**Evidência:** a seção 9 do Caderno 078 contém `primal_z)` em uma frase, com parêntese excedente.

**Correção proposta:** corrigir para `primal_z`. É editorial, mas deve ser incluído na errata para manter o texto normativo inequívoco.

**Classificação:** erro editorial confirmado.

### A079-05 — Classificação incompleta dos valores integrity não admitidos

**Evidência:** o Caderno 072 determina que DECLARED e VERIFIED sejam classificados como REJECTED_UNSUPPORTED_SCOPE, pois o mecanismo de integridade não existe na versão candidata. A seção 6 do Caderno 078 apenas diz que esses valores “não correspondem à representação admitida”; a matriz D078-10 os agrupa com campos ausentes, extras ou tipos errados, que são malformed.

**Problema:** valores conhecidos, mas sem suporte operacional, não devem ser confundidos com defeitos estruturais.

**Correção proposta:**
- integrity ausente, não objeto, membro obrigatório ausente, tipo errado ou membro extra: REJECTED_MALFORMED;
- status/algorithm_id bem formados, mas com valor ou mecanismo fora do escopo suportado (incluindo DECLARED/VERIFIED): REJECTED_UNSUPPORTED_SCOPE, respeitada a matriz de valores permitidos;
- digest não null sob a representação única atual: classificar conforme o contrato de tipo/escopo explicitamente versionado; não deixar resultado implícito.

Criar fixtures distintos para malformed e unsupported. Não usar um único oráculo para ambos.

**Classificação:** inconsistência de classificação confirmada.

### A079-06 — Matriz claim/certificate incompleta por omitir statement_version

**Evidência:** a matriz da seção 3 do Caderno 078 contém schema_version, problem_class, convention_id, claim.type, certificate.type e target, mas omite statement_version, embora o Caderno 072 o torne obrigatório e vinculado ao claim.

**Correção proposta:** acrescentar statement_version como coluna obrigatória e reproduzir os quatro pares exatos catalogados em 072. Um claim conhecido com statement_version de outro claim deve resultar em REJECTED_UNSUPPORTED_SCOPE quando todos os campos forem bem formados, não em sucesso nem em inferência automática.

**Classificação:** lacuna de matriz confirmada.

### A079-07 — D078-14 não separa validação estrutural de irrelevância matemática de dual_y

**Evidência:** o teste proposto descreve dual_y “matematicamente inviável” e claim primal válido, enquanto a seção 9 exige validação estrutural, lexical e dimensional de dual_y, mas proíbe testar viabilidade dual.

**Risco:** o fixture pode ser interpretado erroneamente como permitindo dual_y malformado ou dimensionalmente incorreto.

**Correção proposta:** o pacote deve conter dual_y canônico e dimensionalmente correto, porém que viole deliberadamente pelo menos uma restrição dual Aᵀy ≤ c. O primal_z deve satisfazer A z = b e z ≥ 0. Resultado esperado: VERIFIED_PRIMAL_FEASIBLE. A violação dual não é avaliada nesse claim. Criar fixture negativo separado para dual_y estruturalmente inválido, cujo resultado é REJECTED_MALFORMED ou REJECTED_NONCANONICAL_RATIONAL conforme a falha.

**Classificação:** oráculo insuficientemente especificado; não é bug observado em software.

### A079-08 — Precedência e taxonomia ainda não estão consolidadas em uma única tabela normativa

**Evidência:** o Caderno 078 descreve fases em seção 5, classificação de campos em seções 2–7 e bloqueios em seção 11, mas não oferece uma tabela única de primeira falha que resolva, por exemplo, schema não suportado junto a campo obrigatório ausente de schema específico, ou valor integrity unsupported junto a outro defeito posterior.

**Correção proposta:** publicar tabela normativa com fase, condição de parada, estado principal e condições em que diagnósticos secundários podem ser registrados. A seleção de schema deve preceder a validação de campos específicos desse schema. A primeira falha terminal aplicável prevalece; não executar etapas posteriores após estado terminal.

**Classificação:** lacuna de especificação confirmada.

## 3. Reexame das condições matemáticas

A revisão documental não identificou razão para modificar as condições matemáticas:
- primal: A z = b e z ≥ 0;
- dual: Aᵀ y ≤ c, y livre em sinal;
- limite primal-dual: L = bᵀy, U = cᵀz, L ≤ U;
- otimalidade exata: L = U;
- Farkas: Aᵀy ≥ 0 e bᵀy < 0.

Isso é conferência documental das convenções registradas, não prova independente completa nem execução de verificador.

## 4. Plano de correção

A próxima errata controlada deverá:
1. corrigir a alegação sobre statement_version e inserir os quatro valores exatos;
2. reordenar P2–P4 para selecionar schema antes de validar campos específicos;
3. reparar as equações e o erro editorial de primal_z;
4. separar malformed de unsupported em integrity;
5. completar a matriz claim/certificate/statement_version/target;
6. transformar D078-14 em pacote integral com dual estruturalmente válido, mas matematicamente inviável;
7. publicar tabela única de precedência e resultados;
8. gerar pacotes JSON integrais para os fixtures, ainda sem afirmar execução.

## 5. Estado real e preservação

**Realizado:** comparação documental dos Cadernos 072, 075–078; oito achados registrados; reexame das condições matemáticas; plano de correção.

**Não realizado:** implementação, execução de fixtures, testes automatizados, parser, serializador, digest, fuzzing, benchmark, revisão independente ou validação computacional.

**Conclusão:** o Caderno 078 ainda não deve ser tratado como contrato fechado. Os achados A079-01 a A079-08 são problemas de documentação, classificação e ordem de validação. A correção deve ocorrer por errata controlada, não por edição silenciosa.

**Preservação:** Fórmulas 001–122 e Cadernos 001–078 permanecem intactos. Nenhuma fórmula principal foi criada, alterada ou renumerada. Este Caderno 079 é cumulativo.
