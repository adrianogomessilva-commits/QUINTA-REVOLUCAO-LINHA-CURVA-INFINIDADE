# Caderno Técnico Experimental 086 — Errata controlada para correção dos achados 085

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta de errata documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 080, 082, 084 e 085  
**Escopo:** contrato candidato LP racional contínuo e certificado de Farkas, versão documental candidata 0.1.0.

## 1. Objetivo, preservação e limites

Este caderno responde documentalmente aos sete achados A085-01 a A085-07. Não substitui nem altera retroativamente os Cadernos 072, 080, 082, 084 ou 085. Eles permanecem como histórico rastreável.

A proposta mantém a decisão do Caderno 084: P1 valida a sintaxe JSON integral, UTF-8 estrito e a política global de chaves duplicadas; P3 interrompe somente a validação semântica específica de um schema lexicalmente válido, porém não suportado. O parser genérico pode percorrer o documento inteiro sem interpretar semanticamente o payload conforme schema desconhecido.

Não foram executados parsers, fixtures, testes automatizados, fuzzing, benchmarks ou implementações. As decisões abaixo são propostas de especificação e precisam de revisão adversarial posterior.

## 2. Gramática fechada de schema_id — A085-01

Para a versão candidata 0.1.0, propõe-se a seguinte gramática ASCII:

`schema-id = segment *( "." segment )`  
`segment = lower-alnum-start *( lower-alnum / "-" )`  
`lower-alnum-start = %x61-7A`  
`lower-alnum = %x61-7A / DIGIT`

A produção acima, isoladamente, ainda precisa impor a condição final. Regra normativa adicional: cada segmento deve terminar em letra minúscula ASCII ou dígito; hífen só pode aparecer entre dois caracteres alfanuméricos; hífens consecutivos são proibidos. Segmento de um único caractere é válido se esse caractere for letra minúscula. Segmento iniciado por dígito é inválido.

Expressão regular equivalente, para strings já decodificadas e limitadas a ASCII:

`^[a-z](?:[a-z0-9]|-(?=[a-z0-9]))*(?:\.[a-z](?:[a-z0-9]|-(?=[a-z0-9]))*)*$`

A expressão é uma representação auxiliar; a regra normativa é a descrição lexical acima. Exemplos:
- Válidos lexicalmente: `a`, `genialidade`, `genialidade.lp-farkas-input`, `x.0a`.
- Inválidos: `Genialidade`, `9schema`, `schema-`, `schema--id`, `schema..id`, `schema.-id`, `schema_id`.

A validade lexical não significa suporte. O par exato schema_id/schema_version ainda precisa constar do registro de schemas suportados; caso contrário, aplica-se REJECTED_UNSUPPORTED_SCOPE em P3.

## 3. Gramática lexical de target — A085-02

Para target, propõe-se:

`target = lower-start *( lower-alnum / "-" lower-alnum )`  
`lower-start = %x61-7A`  
`lower-alnum = %x61-7A / DIGIT`

Regra normativa: target começa com letra minúscula ASCII, termina com letra minúscula ou dígito, não admite hífen inicial, terminal ou consecutivo. Hífen deve separar dois caracteres alfanuméricos. Um caractere é permitido. Não se fixa neste caderno um comprimento máximo; o limite deve vir do perfil de recursos versionado, e ausência desse limite bloqueia a implementação interoperável.

Exemplos:
- Válidos lexicalmente: `a`, `instance`, `lp-instance2`.
- Inválidos: `Instance`, `2instance`, `instance-`, `instance--x`, `instance_1`.

A gramática lexical não substitui a lista de targets semanticamente admitidos. Na versão candidata 0.1.0, a matriz do Caderno 072 continua admitindo somente `instance` para os quatro claims; outro target lexicalmente válido, mas não suportado, é REJECTED_UNSUPPORTED_SCOPE. Não alterar os quatro pares claim/certificate/statement_version.

## 4. Strings JSON e valores escalares Unicode — A085-03

P1 deve rejeitar qualquer string JSON cujo resultado de decodificação não seja uma sequência válida de valores escalares Unicode.

Regras propostas:
1. Bytes de entrada devem passar por UTF-8 estrito; sequências UTF-8 malformadas são REJECTED_MALFORMED.
2. Escapes JSON `\uXXXX` que representem U+D800–U+DBFF exigem imediatamente um escape `\uXXXX` seguinte no intervalo U+DC00–U+DFFF. O par é combinado em um único valor escalar suplementar.
3. Escape isolado U+DC00–U+DFFF, high surrogate sem low surrogate, low surrogate sem high surrogate, par fora de ordem ou sequência incompleta são REJECTED_MALFORMED em P1.
4. Valores escalares Unicode válidos fora de pares surrogate são preservados exatamente.
5. Para contagem de caracteres e limites de string, contar valores escalares Unicode após decodificação, não unidades UTF-16, bytes da grafia escapada ou unidades de grafema.
6. Para identificadores desta versão, após decodificação, aceitar somente ASCII explicitamente permitido pela gramática correspondente. Qualquer outro escalar é lexicalmente inválido.

A política não aplica normalização Unicode NFC/NFD, case folding ou equivalência visual. A validação de scalar values precede gramática de identificadores e comparação de chaves.

## 5. Arquitetura mínima do parser genérico P1 — A085-04

Propõe-se parser genérico sequencial, com memória limitada e sem obrigação de materializar uma árvore JSON completa.

### 5.1 Requisitos

- Consumir bytes sequencialmente, respeitando o limite bruto P0.
- Validar UTF-8 estrito e gramática JSON completa até EOF, salvo se um limite impeditivo produzir resultado terminal.
- Manter stack explícita de arrays/objetos, sujeita ao limite de profundidade do perfil.
- Para cada objeto aberto, manter conjunto de chaves já decodificadas daquele objeto para detectar duplicatas antes de aceitar novo membro.
- Comparar nomes de chaves conforme a seção 6.
- Reconhecer os membros bootstrap `schema_id` e `schema_version` somente no objeto raiz; registrar presença, tipo e valor decodificado.
- Contabilizar tokens, elementos, strings, profundidade e bytes conforme unidades do Caderno 084 e perfil selecionado.
- Descartar valores genéricos depois de validados, quando não forem necessários para bootstrap ou telemetria mínima.
- Não executar validação semântica LP/Farkas durante P1.
- Não manter payload integral nem árvore JSON completa por padrão.

### 5.2 Comportamento de parsing

O parser precisa validar a sintaxe integral e duplicatas globais antes de P2/P3. Portanto, um bootstrap não suportado não autoriza interromper a leitura genérica em P3 antes do fim do documento: P3 ocorre depois da conclusão de P1.

A stack, os conjuntos de chaves e os buffers temporários devem ser limitados pelo perfil de recursos. Se não for possível manter o estado necessário sem exceder limite, retornar INDETERMINATE_RESOURCE_LIMIT; não descartar silenciosamente informação de duplicatas nem declarar JSON válido.

A estratégia de armazenamento de chaves pode usar representação exata em memória ou estrutura equivalente, mas precisa preservar igualdade exata e oferecer comportamento determinístico. Hashes internos não podem ser tratados como prova de igualdade sem resolução de colisões.

### 5.3 Consequência para schema desconhecido

P1 valida sintaxe JSON completa, Unicode escalar e chaves duplicadas. P2 confirma raiz e caminhos bootstrap. P3 verifica gramática e suporte do par. Se o par não for suportado, termina em REJECTED_UNSUPPORTED_SCOPE e não executa P4–P12. O payload foi lido genericamente, mas não interpretado conforme schema desconhecido.

## 6. Igualdade de chaves JSON — A085-07

Duas chaves do mesmo objeto são duplicadas se, após decodificação completa de escapes e validação Unicode escalar, resultarem na mesma sequência ordenada e exata de valores escalares Unicode.

- Não aplicar NFC, NFD, NFKC, NFKD, case folding, conversão de caixa ou equivalência visual.
- Grafias de escape diferentes que decodifiquem para a mesma sequência são duplicatas. Exemplo: `"a"` e `"\u0061"`.
- Hexadecimal maiúsculo/minúsculo dentro do escape não cria distinção se o valor decodificado for igual.
- Uma chave com surrogate isolado é rejeitada como REJECTED_MALFORMED antes da comparação.
- Comparação é local a cada objeto JSON; nomes iguais em objetos diferentes não são duplicatas entre si.
- Qualquer duplicata em qualquer profundidade é REJECTED_MALFORMED em P1.

Não usar comparação por bytes brutos da grafia JSON, pois isso deixaria de reconhecer escapes equivalentes. Não usar normalização Unicode, pois ela ampliaria a equivalência além da sequência exata decodificada.

## 7. Perfil de recursos identificável e seleção — A085-05

O perfil de recursos precisa ser identificável e versionado, mas seus limites numéricos não serão inventados neste caderno.

Proposta:
- O perfil é configuração normativa do verificador, não campo escolhido pelo produtor do pacote.
- Cada implementação deve possuir um perfil local explícito com identificador imutável e versão, por exemplo, no formato abstrato `resource_profile_id + resource_profile_version`. Nenhum identificador concreto é declarado aqui.
- A seleção é determinística: o verificador usa o perfil explicitamente configurado para aquela execução e registra seu identificador/versão no relatório. Não há negociação silenciosa nem fallback automático.
- O schema pode declarar requisitos mínimos de compatibilidade com um perfil; se o perfil configurado não os satisfizer, o verificador deve recusar a execução como escopo/configuração não suportada, sem alegar validade ou invalidade matemática do pacote.
- O produtor não pode solicitar limites mais permissivos dentro do próprio pacote.
- O perfil publicado deve definir valores máximos para bytes, profundidade, tokens, elementos, comprimento de string, dígitos racionais, operações, memória e tempo, além de unidades, pontos de medição e comportamento de fronteira.
- Perfil ausente, não identificável, sem versão, sem valores máximos ou sem método de medição necessário bloqueia a implementação interoperável e o congelamento do contrato.

Até que os valores e o método de medição estejam aprovados, a especificação permanece documental. Não se deve preencher limites por conveniência nem afirmar que o perfil é reproduzível apenas por ter um nome.

## 8. Diagnóstico determinístico de limite versus erro — A085-06

Cada parada por limite deve registrar, no mínimo:
- fase (P0/P1 e subetapa);
- offset em bytes do primeiro byte não aceito ou da fronteira definida;
- estado lexical/parser (por exemplo: fora de token, dentro de string, escape iniciado, sequência UTF-8 incompleta, número, chave, valor, container);
- recurso e unidade cujo limite foi atingido;
- contador observado e máximo configurado;
- se o token/estrutura atual estava completo;
- condição terminal e primeira evidência que a determinou;
- identificador e versão do perfil de recursos.

Regra de classificação:
1. Se uma falha UTF-8, JSON ou duplicata já foi demonstrada antes de atingir o limite, resultado REJECTED_MALFORMED.
2. Se o limite impede concluir se existe falha, resultado INDETERMINATE_RESOURCE_LIMIT.
3. Se o documento foi integralmente analisado e uma falha foi demonstrada, resultado REJECTED_MALFORMED.
4. Se o documento foi integralmente analisado sem falhas P1, prosseguir para P2.
5. Nunca ler além do limite para procurar um erro posterior; nunca inferir validade do sufixo não lido.
6. O estado principal segue a primeira condição terminal demonstrável segundo a ordem efetiva de consumo; eventos posteriores não observados não podem substituir o resultado.

Exemplo conceitual: se uma string excede o máximo antes de sua terminação e o parser não consegue concluir a sintaxe, retorna INDETERMINATE_RESOURCE_LIMIT. Se, antes da fronteira, já encontrou escape inválido completo ou UTF-8 inválido, retorna REJECTED_MALFORMED. Os exemplos são regras esperadas, não testes executados.

## 9. Preservação da matriz matemática LP/Farkas

Esta errata não altera as condições matemáticas, os claims, os tipos de certificado, os statement_version, os estados positivos ou a política de integrity definidos no Caderno 072 e reconciliados nos Cadernos 080/082/084.

A matriz de referência permanece:
- PRIMAL_FEASIBILITY + LP_PRIMAL_DUAL: verificar Az=b e z≥0; dual_y permanece estruturalmente obrigatório e dimensionalmente válido, mas não é testado matematicamente para esse claim; resultado positivo VERIFIED_PRIMAL_FEASIBLE.
- PRIMAL_DUAL_BOUND + LP_PRIMAL_DUAL: primal e dual viáveis, com Aᵀy≤c; calcular L e U conforme convenção documentada e exigir L≤U; resultado VERIFIED_PRIMAL_DUAL_BOUND.
- OPTIMALITY + LP_PRIMAL_DUAL: primal e dual viáveis; exigir L=U; gap positivo é REJECTED_MATHEMATICAL, sem downgrade automático; resultado VERIFIED_OPTIMAL_EXACT.
- INFEASIBILITY_FARKAS + FARKAS: verificar Aᵀy≥0 e bᵀy<0; resultado VERIFIED_INFEASIBLE.

A seção integrity permanece obrigatória, mas somente NOT_PROVIDED / UNSPECIFIED / null é aceito na versão documental candidata enquanto digest e serialização não estiverem definidos e implementados. Nenhuma integridade, autoria ou autenticidade é inferida.

Esta seção é uma reconferência de coerência documental com o Caderno 072; não é nova demonstração, implementação ou execução de certificado.

## 10. Matriz de resolução dos achados

| Achado | Resposta documental proposta | Situação |
|---|---|---|
| A085-01 | Segmentos schema_id começam em letra minúscula, terminam alfanuméricos; hífens internos simples; segmento unitário permitido. | Tratado documentalmente; requer revisão adversarial. |
| A085-02 | target começa em letra minúscula, termina alfanumérico; hífens simples internos; comprimento máximo delegado ao perfil. | Tratado parcialmente; valor máximo continua pendente. |
| A085-03 | Strings devem decodificar em valores escalares Unicode; surrogate isolado/inválido rejeitado em P1. | Tratado documentalmente; requer fixtures e parser. |
| A085-04 | Parser genérico streaming com stack limitada, duplicatas por objeto e sem árvore completa obrigatória. | Arquitetura proposta; não implementada. |
| A085-05 | Perfil local identificável/versionado, selecionado deterministicamente pelo verificador; limites não inventados. | Estrutura de seleção proposta; perfil concreto continua bloqueador. |
| A085-06 | Diagnóstico por offset, estado lexical, contador/limite e primeira evidência; classificação determinística. | Tratado documentalmente; não testado. |
| A085-07 | Igualdade exata de sequências escalares após decodificação; sem normalização. | Tratado documentalmente; requer testes Unicode. |

## 11. Pendências que impedem congelamento

1. Aprovar gramáticas lexicais e decisões de hífens.
2. Fixar comprimento máximo de target e limites de todos os recursos.
3. Publicar identificador/versionamento concreto do perfil, valores, unidades e método de medição.
4. Especificar o algoritmo de armazenamento/comparação de chaves e orçamento de memória.
5. Definir formato normativo dos diagnósticos e offsets para todos os limites.
6. Criar fixtures integrais para pares surrogate válidos/inválidos, escapes equivalentes, duplicatas em profundidade, fronteiras de recursos e erro antes/depois do limite.
7. Implementar parser independente e executar testes, fuzzing e comparação diferencial.
8. Revisar interoperabilidade e segurança do contrato antes de qualquer congelamento.

## 12. Estado real e próxima etapa

**Realizado:** análise documental dos sete achados do Caderno 085; proposta de gramáticas mais precisas; política de Unicode escalar; arquitetura de parser genérico streaming; regra de igualdade de chaves; proposta de seleção de perfil; protocolo de diagnóstico; reconferência documental da matriz matemática LP/Farkas.

**Não realizado:** aprovação do autor, congelamento, perfil numérico concreto, parser, serializador, digest, implementação, fixtures executados, testes automatizados, fuzzing, benchmark, auditoria independente ou validação computacional.

**Conclusão:** o Caderno 086 é uma errata documental proposta. Ele reduz ambiguidades, mas não torna o contrato pronto para implementação interoperável enquanto os limites e o perfil concreto permanecerem pendentes. Fórmulas 001–122 e Cadernos 001–085 permanecem preservados; nenhuma fórmula principal foi criada, alterada ou renumerada.

**Próxima etapa:** Caderno Técnico Experimental 087 — revisão adversarial do Caderno 086.
