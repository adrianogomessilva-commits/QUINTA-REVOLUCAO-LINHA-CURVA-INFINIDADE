# Caderno Técnico Experimental 081 — Revisão adversarial do Caderno 080

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão documental adversarial; não é auditoria externa, implementação ou validação computacional.  
**Documento examinado:** Caderno Técnico Experimental 080.  
**Escopo:** proposta de contrato LP racional e certificado de Farkas, versão candidata 0.1.0.

## 1. Objetivo e método

Esta revisão tenta refutar a consistência interna do Caderno 080, procurando falhas de precedência, limites de recursos, classificação, completude dos fixtures e precisão dos resultados. O texto 080 não é alterado retroativamente. Os achados exigem errata controlada posterior.

A revisão é documental. As verificações algébricas descritas são raciocínios sobre exemplos pequenos; não houve parser, programa verificador, execução de fixture, teste automatizado, fuzzing ou revisão independente externa.

## 2. Achados adversariais

### A081-01 — Limites de recursos aplicados tarde demais à gramática e à canonicalidade racional

**Evidência:** P6 reconhece a gramática lexical dos racionais e P7 aplica canonicalidade; somente P8 aplica limites versionados de dígitos, elementos e operações.

**Problema:** um racional textual com milhões de dígitos pode exigir varredura, armazenamento, conversão ou cálculo de máximo divisor comum antes de P8. A regra genérica de limite de parsing em P1 não define limites específicos de comprimento de token, dígitos por numerador/denominador ou custo de canonicalização.

**Correção proposta:** aplicar limites brutos em P0; limites de profundidade, tokens e strings durante P1; limite de caracteres/dígitos por racional antes de conversão numérica; validação lexical em fluxo limitado; e canonicalidade somente após orçamento de operações definido. Se o limite for excedido, retornar INDETERMINATE_RESOURCE_LIMIT. Distinguir cadeia inválida (REJECTED_MALFORMED), válida mas não canônica (REJECTED_NONCANONICAL_RATIONAL) e impossibilidade de concluir por orçamento excedido (INDETERMINATE_RESOURCE_LIMIT).

**Classificação:** falha de ordenação e especificação de recursos confirmada no texto.

### A081-02 — Sobreposição e fronteira indefinida entre P8, P9 e P10

**Evidência:** P8 aplica limites de dimensões/elementos; P9 confere coerência dimensional com contadores e dados observados; P10 materializa estruturas e “confirma dimensões observadas”.

**Problema:** não está definido o que P9 consegue confirmar antes da materialização nem o que P10 confirma novamente. Também não está especificado se dimensões declaradas são comparadas com contagens observadas durante parsing, comprimentos de vetores materializados ou ambos.

**Correção proposta:** separar dimensões declaradas, contagens observadas em fluxo e dimensões materializadas. P8 valida limites superiores e orçamento incremental; P9 compara dimensões declaradas com contagens observadas sem alocação densa; P10 só materializa após P8/P9 e confirma invariantes internos da representação, sem repetir a mesma comparação. Definir deterministicamente o resultado quando dimensão declarada excede o limite antes da leitura completa.

**Classificação:** ambiguidade operacional confirmada.

### A081-03 — Envelope-bootstrap mínimo ainda não possui contrato fechado

**Evidência:** P2 exige que o envelope-bootstrap mínimo seja legível; P3 seleciona schema_id e schema_version exatos. O Caderno 080 não fixa nessa seção a localização exata dos campos, seus tipos JSON, se são obrigatórios na raiz ou dentro de objeto format, nem a classificação de ausência versus valor desconhecido.

**Problema:** sem contrato bootstrap exato, implementações podem procurar identificadores em locais diferentes ou validar campos específicos antes da seleção de schema.

**Correção proposta:** especificar estrutura bootstrap mínima com caminho de cada campo, tipo, obrigatoriedade e política de campos extras. Campo ausente/tipo incorreto: REJECTED_MALFORMED. Identificador textual bem formado, mas schema/version não suportado: REJECTED_UNSUPPORTED_SCOPE. JSON inválido/chave duplicada: REJECTED_MALFORMED em P1. A seleção usa somente esses campos.

**Classificação:** lacuna de especificação confirmada.

### A081-04 — D080-01 não é pacote integral reproduzível

**Evidência:** a seção 6 apresenta A, b, c, primal_z e dual_y e um “envelope lógico esperado”, mas não fornece objeto de entrada completo segundo o schema: faltam estrutura serializada exata, dimensões declaradas, todos os campos obrigatórios e representação canônica textual dos racionais.

**Problema:** a conta manual confirma viabilidade primal e falha dual, mas não permite concluir que o pacote passe P0–P11 ou que um parser futuro o aceite.

**Correção proposta:** reclassificar D080-01 como “núcleo algébrico ilustrativo” até existir contrato de serialização aprovado. Manter o resultado matemático condicionado à aceitação estrutural. Depois, produzir pacote integral com bytes/JSON exatos, racionais canônicos, dimensões e todos os campos. Separar oráculo estrutural do matemático.

**Classificação:** insuficiência de fixture confirmada. A conta algébrica em si está correta para A=[1], b=[1], c=[0], z=[1], y=[1].

### A081-05 — Resultados positivos de P12 não estão enumerados normativamente

**Evidência:** P12 menciona “estado positivo específico do claim”, mas não fornece uma tabela única de estados de sucesso, predicados verificados, afirmações autorizadas e afirmações proibidas.

**Problema:** implementações podem usar nomes divergentes ou emitir conclusão mais ampla que o certificado. O risco é relevante para PRIMAL_FEASIBILITY, cujo dual_y é estruturalmente exigido, mas não tem viabilidade matemática avaliada.

**Correção proposta:** anexar matriz claim → estado positivo exato → predicados verificados → afirmação autorizada → afirmações proibidas. Preservar, no mínimo: VERIFIED_PRIMAL_FEASIBLE não declara viabilidade dual, limite, ótimo ou unicidade; VERIFIED_PRIMAL_DUAL_BOUND não declara ótimo quando L<U; VERIFIED_OPTIMAL_EXACT exige primal e dual viáveis e L=U; VERIFIED_INFEASIBLE exige certificado Farkas. Os nomes finais devem ser conferidos com o catálogo de estados aprovado.

**Classificação:** lacuna normativa confirmada.

### A081-06 — P5 não distingue suficientemente identificador desconhecido de combinação incompatível

**Evidência:** P5 classifica identificadores conhecidos em combinação não admitida como REJECTED_UNSUPPORTED_SCOPE; também menciona identificador bem formado, mas não catalogado. Não define explicitamente tipo errado, cadeia vazia ou formato lexical inválido.

**Problema:** a distinção entre erro estrutural e escopo não suportado depende de gramática/enumeração ainda não fechada.

**Correção proposta:** P4 valida tipos e gramática lexical dos identificadores. Ausência, tipo incorreto ou formato inválido: REJECTED_MALFORMED. Em P5, identificador textual válido mas desconhecido/não suportado, ou combinação de valores conhecidos incompatível: REJECTED_UNSUPPORTED_SCOPE.

**Classificação:** ambiguidade de classificação confirmada.

### A081-07 — D080-03 não deixa claro o alcance da seleção de schema desconhecido

**Evidência:** D080-03 prevê REJECTED_UNSUPPORTED_SCOPE em P3 para schema_id/schema_version bem formados, mas não especifica como provar que o parser não tentou validar campos próprios de versão não suportada.

**Problema:** o estado principal pode ser correto enquanto a implementação ainda inspeciona campos internos com regras de schema não selecionado.

**Correção proposta:** tornar o teste observável: com bootstrap válido e schema não suportado, a execução termina em P3; campos específicos não são semanticamente interpretados e não geram diagnósticos secundários. Registrar somente o mínimo necessário para ler bootstrap.

**Classificação:** lacuna no oráculo do fixture confirmada.

### A081-08 — A precedência não resolve colisões entre limite e malformação durante parsing incremental

**Evidência:** P1 permite REJECTED_MALFORMED para UTF-8/JSON inválido e INDETERMINATE_RESOURCE_LIMIT para limite excedido, mas não define o caso em que o parser encontra prefixo malformado e atinge um limite antes de decidir o restante.

**Problema:** ordem observacional de leitura e política de parada podem mudar o estado retornado.

**Correção proposta:** se violação sintática/UTF-8 já foi demonstrada antes do limite, retornar REJECTED_MALFORMED. Se o limite é atingido antes de demonstrar violação, retornar INDETERMINATE_RESOURCE_LIMIT. Não continuar leitura além do limite para procurar erro “mais forte”; registrar offset examinado. Testar pares de entradas quase idênticas.

**Classificação:** ambiguidade de precedência confirmada.

## 3. Conferência matemática do núcleo D080-01

Para A=[1], b=[1], c=[0], z=[1], y=[1]:

- Primal: A z = 1 = b e z ≥ 0; portanto, primal viável.
- Dual: Aᵀ y = 1 e c = 0; Aᵀ y ≤ c falha porque 1 ≤ 0 é falsa.

A conclusão algébrica limitada está correta: o vetor primal é viável e o vetor dual não satisfaz a desigualdade dual. Isso sustenta o teste conceitual de que PRIMAL_FEASIBILITY não deve testar viabilidade dual. Não valida envelope, estrutura do certificado, parser ou implementação.

## 4. Quadro de resolução e prioridade

| Achado | Prioridade | Resolução necessária |
|---|---|---|
| A081-01 | P0 — bloqueador de segurança | Antecipar limites lexicais e de dígitos antes de conversão/canonicalização. |
| A081-02 | P0 — bloqueador de determinismo | Separar limite, contagem em fluxo, conferência dimensional e materialização. |
| A081-03 | P0 — bloqueador de interoperabilidade | Fechar contrato bootstrap com caminhos e tipos exatos. |
| A081-04 | P1 — bloqueador de fixture executável | Reclassificar D080-01 como núcleo algébrico até pacote integral. |
| A081-05 | P1 — bloqueador de resultado | Fixar tabela normativa de estados positivos e afirmações autorizadas. |
| A081-06 | P1 — bloqueador de classificação | Separar gramática inválida de identificador válido não suportado. |
| A081-07 | P1 — bloqueador de oráculo | Tornar observável a parada em P3 sem validar payload de schema desconhecido. |
| A081-08 | P0 — bloqueador de determinismo | Definir precedência entre erro já provado e limite que interrompe leitura. |

P0 significa que o ponto precisa ser resolvido antes de qualquer implementação segura ou interoperável. P1 significa que deve ser resolvido antes de congelar o contrato e declarar fixtures normativos.

## 5. O que permanece correto e preservado

1. O catálogo de quatro statement_version reproduzido no Caderno 080 corresponde ao catálogo descrito no Caderno 072.
2. As condições matemáticas primal, dual e Farkas reproduzidas no Caderno 080 são coerentes com a convenção LP examinada.
3. A conta algébrica escalar de D080-01 está correta, com a limitação da seção 3.
4. A exigência estrutural de dual_y no claim PRIMAL_FEASIBILITY permanece decisão documental herdada; sua necessidade e custo devem continuar rastreados.
5. A distinção geral entre defeito estrutural e funcionalidade fora de escopo é válida como princípio, mas precisa das regras detalhadas acima.

## 6. Estado real e conclusão

**Realizado:** revisão adversarial documental do Caderno 080; identificação de oito achados; conferência algébrica manual do núcleo D080-01; classificação de prioridades.

**Não realizado:** alteração do Caderno 080, implementação, parser, serialização, digest, execução de fixtures, testes automatizados, fuzzing, benchmark, auditoria externa ou validação computacional.

**Conclusão:** o Caderno 080 melhora a rastreabilidade dos achados 079, mas ainda não está pronto para congelamento ou implementação. Os bloqueadores principais são a aplicação tardia de limites antes de processar racionais, a fronteira ambígua entre P8–P10, o bootstrap incompleto e a precedência entre erro sintático e limite de parsing. Próximo passo: Caderno 082 — Errata controlada para resolução dos achados A081-01 a A081-08.

**Preservação:** Fórmulas 001–122 e Cadernos 001–080 permanecem intactos. Nenhuma fórmula principal foi criada, apagada, substituída ou renumerada.
