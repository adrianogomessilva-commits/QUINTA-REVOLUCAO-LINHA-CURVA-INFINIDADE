# Caderno Técnico Experimental 091 — Revisão adversarial do Caderno 090

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** revisão adversarial documental; não é auditoria independente, implementação ou validação computacional  
**Base examinada:** Cadernos 072, 074, 080, 082, 084 e 086–090  
**Escopo:** pré-condições ambientais, parsing JSON, catálogo de estados, perfis de recursos e reprodução histórica do verificador LP/Farkas candidato 0.1.x.

## 1. Objetivo, método e preservação

Esta revisão procura ambiguidades, contradições, lacunas de operacionalização e riscos de extrapolação no Caderno 090. Não altera retroativamente os Cadernos 072–090. Fórmulas 001–122 permanecem intactas.

A análise foi documental, comparando especialmente a ordem de fases P0–P12 e os estados já registrados no Caderno 072, a arquitetura P1/P2/P3 e as unidades do Caderno 084, e as erratas intermediárias. Não foram executados parser, fixtures, testes automatizados, fuzzing, benchmark ou implementação. As conclusões abaixo não são validação computacional.

## 2. Achados prioritários

### A091-01 — Ordem E0a/P0/P1/P2/E0b não está inteiramente fechada

O Caderno 090 afirma que E0a ocorre antes de ler o pacote, mas sua seção 2.2 mistura a descrição de P1/P2 e diz que “P0/P1 executam os limites de recepção, UTF-8 e sintaxe JSON integral”. O Caderno 084 separa P0 (limite bruto), P1 (UTF-8 e JSON integral), P2 (raiz/bootstrap) e P3 (gramática/suporte do par).

**Risco:** implementações podem posicionar E0a depois da leitura, ou verificar compatibilidade do perfil antes de identificar o schema, recriando a circularidade que o Caderno 090 tentou eliminar.

**Correção requerida:** definir a sequência sem sobreposição:
1. E0a verifica apenas prontidão local, sem consumir bytes do pacote.
2. P0 limita a recepção bruta.
3. P1 valida UTF-8 e sintaxe JSON integral, incluindo escapes necessários ao parsing e detecção de chaves duplicadas.
4. P2 identifica raiz e campos bootstrap.
5. P3 classifica a gramática lexical e o suporte do schema.
6. E0b compara perfil/verificador locais com o schema já identificado e suportado, antes da semântica específica do schema.
7. P4–P12 prosseguem conforme contrato.

Se E0a falhar, nenhuma fase P0–P12 começa. Se P0/P1/P2/P3 falhar, E0b não é executada. E0b não pode transformar schema não suportado em falha ambiental nem alterar a classificação estrutural já determinada.

**Prioridade:** P0.

### A091-02 — Estados de relatório de execução ainda não têm namespace nem contrato

O Caderno 090 propõe `execution_status` com NOT_STARTED, BLOCKED_ENVIRONMENT, COMPLETED e INDETERMINATE_RESOURCE_LIMIT; `package_verdict` com catálogo 072; e `mathematical_result`. A separação conceitual é útil, mas não define schema de relatório, namespace, versionamento, valores obrigatórios, precedência nem relação com os resultados de P0–P12.

**Risco:** colisão semântica entre INDETERMINATE_RESOURCE_LIMIT como estado terminal já presente no catálogo 072 e como estado de execução; ou criação acidental de novos estados de pacote.

**Correção requerida:** até existir versão formal de relatório, manter os campos de execução como metadados externos não normativos, com nomes qualificados e explicitamente fora do catálogo de vereditos. Não criar novos estados matemáticos nem alterar os estados do Caderno 072. Quando o relatório for especificado, cada campo deve ter enumeração, condição de preenchimento e regra de compatibilidade documentadas; o veredito do pacote só pode receber um valor 072 quando a fase correspondente tiver efetivamente produzido esse resultado. NOT_EVALUATED deve permanecer marcador externo de ausência de avaliação, não ser inserido no catálogo 072.

**Prioridade:** P0.

### A091-03 — Política permissiva de pesquisa sem limites de uso e trilha de risco

O Caderno 090 admite como possibilidade executar com perfil recuperado administrativamente, sem integridade criptográfica, sob `NOT_CRYPTOGRAPHICALLY_VERIFIED`, e proíbe alegar produção ou reprodutibilidade criptográfica. Porém, não especifica limites de uso nem os dados mínimos que devem acompanhar o resultado.

**Risco:** uma execução exploratória ser reutilizada como evidência de produção, autenticidade do perfil, integridade ou reprodução independente.

**Correção requerida:** se a política permissiva vier a ser aprovada, restringi-la a pesquisa controlada e não operacional; registrar no relatório externo a identidade declarada e versão do perfil, origem e método da recuperação administrativa, versão/build do verificador, configuração efetiva, data/hora, ambiente e limitações de integridade. O resultado deve portar aviso explícito de perfil não verificado criptograficamente. Proibir uso para decisões de produção, certificação de terceiros ou alegações de reprodutibilidade forte. Isso é uma proposta de contenção de risco, não prova de segurança. A política estrita continua sendo alternativa pendente de decisão do autor.

**Prioridade:** P0.

### A091-04 — HISTORICAL_REPLAY não distingue reprodução de cálculo e reprodução de execução

O Caderno 090 exige relatório histórico, perfil integral e comparação de identidade, mas não exige a preservação completa dos demais componentes que determinam o resultado.

**Risco:** chamar de reprodução fiel uma simples reavaliação do mesmo pacote sob outro verificador, ambiente ou dependências.

**Correção requerida:** separar três níveis:
- **Inspeção documental histórica:** examina registros e artefatos sem afirmar que a execução foi reproduzida.
- **Reprodução matemática:** recalcula as condições matemáticas sobre os mesmos dados/instância e certificado, identificando explicitamente versão do algoritmo aritmético e entradas; não implica repetição byte a byte.
- **Reprodução de execução:** exige pacote original byte a byte, perfil completo e identidade confirmada, versão/build exatos do verificador, configuração, dependências, dados externos, sistema/runtime e ambiente relevantes, além de instruções determinísticas de execução. Se qualquer artefato relevante faltar ou divergir, classificar como reprodução parcial/não confirmada, não como replay fiel.

A reprodução byte a byte de saídas requer ainda definir quais campos são determinísticos e como tratar timestamps, caminhos e metadados locais. Não alegar equivalência apenas porque o veredito matemático coincide.

**Prioridade:** P1.

### A091-05 — Limites normativos permanecem sem valores e sem unidade algorítmica fechada

O Caderno 090 lista bytes, profundidade, tokens, strings, chaves, dígitos, dimensões e operações abstratas, mas mantém valores numéricos e fronteiras pendentes. “Bytes totais de entrada” também precisa especificar se inclui todos os octetos recebidos, BOM, whitespace final e bytes rejeitados na fronteira.

**Risco:** dois verificadores adotarem limites diferentes e ambos alegarem conformidade com um perfil que não contém números; ou divergirem no byte exato em que a recepção é interrompida.

**Correção requerida:** reconhecer que a ausência de valores máximos impede perfil normativo completo e implementação interoperável. Definir o contador de entrada como octetos efetivamente oferecidos ao parser, incluindo whitespace e qualquer BOM recebido; registrar separadamente bytes aceitos e o primeiro octeto não aceito. Especificar se o limite se aplica ao tamanho total da mensagem ou ao fluxo recebido, sem contar transporte externo que não integra o documento. Para operações matemáticas, ou definir algoritmo abstrato e contagem determinística por operação, ou retirar a pretensão de limite interoperável para esse recurso e tratá-lo como proteção local. Valores concretos continuam bloqueadores; não devem ser inventados nesta revisão.

**Prioridade:** P0.

### A091-06 — Parsing lexical, escapes Unicode e duplicatas precisam de uma única máquina de estados

O Caderno 090 lista validade UTF-8, sintaxe JSON, decodificação de strings e duplicatas em passos separados. Mas o parser JSON necessariamente reconhece escapes durante a análise lexical. O Caderno 084 determina análise JSON integral em P1 e duplicatas globais após decodificação da chave.

**Risco:** um parser considerar JSON sintaticamente completo antes de validar escapes, aceitar surrogate isolado, ou comparar chaves ainda não decodificadas; outro pode reter chaves sem orçamento definido.

**Correção requerida:** P1 deve ser descrita como uma única análise lexical/sintática incremental:
1. aplicar limite de bytes antes de aceitar cada octeto;
2. validar UTF-8 estrito nos bytes consumidos;
3. reconhecer gramática JSON e escapes durante o parsing;
4. decodificar cada string para sequência de valores escalares Unicode, rejeitando escapes inválidos e surrogate isolado;
5. quando uma chave estiver integralmente decodificada, comparar sua sequência exata com chaves anteriores do mesmo objeto, sem normalização Unicode;
6. só então concluir o evento chave/membro e atualizar os contadores pertinentes.

A ordem é uma dependência de eventos, não uma sequência de passes independentes sobre um documento já aceito. A comparação de duplicatas exige orçamento explícito para quantidade, comprimento e retenção agregada de chaves. Se o orçamento impedir completar a decodificação ou comparação, resultado de recurso indeterminado; não afirmar ausência de duplicata. O byte exato e o evento lógico da primeira evidência devem ser registrados.

**Prioridade:** P0.

### A091-07 — Catálogo de estados não foi harmonizado em uma matriz única

O Caderno 090 remete ao catálogo 072, mas não fornece tabela cruzada de E0a/E0b, P0–P12, estados ambientais e estados matemáticos. Os Cadernos 074, 076, 080, 082 e 084 acrescentam decisões de precedência e classificação que precisam permanecer consistentes.

**Risco:** introduzir silenciosamente códigos, reclassificar um pacote como malformado quando a execução nem começou, ou converter falha ambiental em rejeição de escopo.

**Correção requerida:** antes de congelar, construir uma matriz única com: fase, condição observada, se o pacote foi lido, se o resultado pertence ao catálogo 072, código exato permitido, se há resultado matemático e se a execução foi bloqueada. Não inferir nomes de estados ausentes dos documentos-base. Manter a regra: falha E0a = nenhum veredito do pacote; falha estrutural P0–P3 = classificação estrutural/escopo conforme contrato; bloqueio E0b = ausência de resultado matemático, sem inventar estado de pacote; P12 = somente estado matemático correspondente ao claim. Resolver explicitamente a precedência de limite de recurso versus falha malformada já demonstrada no mesmo evento.

**Prioridade:** P0.

### A091-08 — Verificação matemática e estados positivos devem permanecer estritamente vinculados ao claim

A matriz do Caderno 072 define quatro pares claim/certificate e estados positivos específicos. O Caderno 090 não altera as equações, mas uma futura integração de status pode confundir conclusão matemática com execução completa.

**Conferência documental preservada:**
- Primal: (Az=b) e (zgeq0).
- Dual: (A^{mathsf T}yleq c), com (y) livre em sinal.
- Bound: primal e dual viáveis, (L=b^{mathsf T}y), (U=c^{mathsf T}z), (Lleq U).
- Optimalidade exata: primal e dual viáveis e (L=U).
- Farkas, na convenção do projeto: (A^{mathsf T}ygeq0) e (b^{mathsf T}y<0).

**Correção requerida:** não alterar as condições matemáticas nem os quatro nomes statement_version do Caderno 072. PRIMAL_FEASIBILITY não pode ser tratado como verificação de viabilidade dual; dual_y é apenas lexical, estrutural e dimensional nesse claim. Um resultado matemático positivo só existe quando a fase matemática correspondente foi concluída. Execução COMPLETED, por si só, não é prova de sucesso matemático.

**Prioridade:** P1.

## 3. Matriz de prioridade e efeito

| Achado | Prioridade | Efeito sobre o Caderno 090 |
|---|---|---|
| A091-01 | P0 | Sequência E0a/P0–P3/E0b precisa ser corrigida. |
| A091-02 | P0 | Status de relatório não podem entrar no catálogo matemático. |
| A091-03 | P0 | Política permissiva precisa de contenção e proveniência. |
| A091-04 | P1 | Replay histórico não pode ser chamado fiel sem artefatos completos. |
| A091-05 | P0 | Perfil normativo incompleto bloqueia interoperabilidade. |
| A091-06 | P0 | Máquina de parsing e duplicatas precisa de especificação unificada. |
| A091-07 | P0 | Falta matriz única de estados/fases. |
| A091-08 | P1 | Preservar matriz matemática e vinculação estrita ao claim. |

## 4. Verificações de consistência realizadas

1. A sequência do Caderno 084 confirma P0 recepção, P1 UTF-8/JSON integral, P2 bootstrap e P3 gramática/suporte; o posicionamento de E0a/E0b no Caderno 090 precisa ser explicitado sem sobreposição.
2. O catálogo de estados e a matriz claim/certificate do Caderno 072 continuam sendo a referência documental; esta revisão não cria códigos de resultado.
3. As condições primal, dual, bound, optimalidade e Farkas acima foram comparadas textualmente com o Caderno 072; nenhuma alteração matemática foi proposta.
4. A proibição de chaves duplicadas globalmente e a comparação após decodificação são coerentes com o Caderno 084, mas a máquina de estados e orçamento de memória ainda não estão fechados.
5. Nenhuma hipótese sobre integridade criptográfica, autenticidade ou segurança foi convertida em fato.

Estas verificações são leituras e comparações documentais, não execução de software ou auditoria independente.

## 5. Pendências bloqueadoras antes de congelamento

1. Corrigir a ordem E0a/P0/P1/P2/P3/E0b e suas condições de parada.
2. Criar uma matriz única de estados/fases que preserve o catálogo 072 e as decisões intermediárias.
3. Definir relatório externo versionado, sem inserir estados de execução no catálogo matemático.
4. Decidir formalmente política permissiva de pesquisa e/ou estrita de produção.
5. Definir requisitos de proveniência para inspeção, reprodução matemática e reprodução de execução.
6. Fixar valores numéricos, fronteiras e pontos de medição do perfil de recursos.
7. Especificar parser incremental, escapes, Unicode, chaves duplicadas, offsets e orçamento de retenção.
8. Revalidar todos os fixtures documentais e criar casos de fronteira para eventos simultâneos.
9. Implementar verificadores independentes e executar testes, fuzzing e comparação diferencial.
10. Obter aprovação explícita antes de congelamento.

## 6. Estado real e próxima etapa

**Realizado:** revisão adversarial documental; oito achados registrados; prioridades P0/P1 definidas; condições matemáticas LP/Farkas comparadas com o Caderno 072; Fórmulas 001–122 preservadas.

**Não realizado:** implementação, parser, fixtures executados, testes automatizados, fuzzing, benchmark, reprodução histórica, validação computacional, auditoria externa, aprovação do autor ou congelamento.

**Conclusão:** o Caderno 090 melhora a separação conceitual, mas ainda não fecha a ordem das fases, o contrato de relatório, a política de pesquisa, a reprodução histórica, os limites normativos nem a máquina de estados do parser. O contrato permanece documental e não implementável de forma interoperável. Nenhuma fórmula principal foi criada, alterada ou renumerada.

**Próxima etapa:** Caderno Técnico Experimental 092 — errata controlada para resolução dos achados A091-01 a A091-08.
