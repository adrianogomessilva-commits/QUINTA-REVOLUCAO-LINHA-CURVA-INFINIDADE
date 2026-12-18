# Caderno Técnico Experimental 162 — Revisão adversarial da matriz 161, das dependências, dos estados e do modelo de decisão

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização, formalização e crítica:** ChatGPT (GPT-6)  
**Data:** 18 de dezembro de 2026  
**Natureza:** revisão adversarial documental; não constitui aprovação normativa, implementação, teste ou validação operacional  
**Documento-base:** Caderno Técnico Experimental 161  
**Blob SHA da base recuperada:** `8377ed8c9f5c0d4d1e81aa7afbe4d97dd71f3b9b`  
**Estado:** N2 — candidata documental em revisão

---

## 1. Objetivo

Este caderno tenta encontrar falhas na própria solução documental proposta no Caderno 161. A revisão não parte da premissa de que a matriz, a taxonomia de dependências, os sete eixos de estado ou o pacote de decisão estejam corretos. Cada um deles é tratado como hipótese de trabalho sujeita a refutação.

A revisão procura, em particular:

- classificações que parecem precisas, mas continuam ambíguas;
- tipos de dependência omitidos, sobrepostos ou confundidos;
- estados que não podem coexistir, estados que precisam coexistir e combinações ainda não classificadas;
- transições contraditórias, não autorizadas ou temporalmente inválidas;
- eventos duplicados, perdidos, atrasados, reordenados ou retificados;
- divergência entre estado registrado e realidade observada;
- efeitos de escopo, contexto, identidade, versão e autoridade;
- pontos em que o pacote de decisão induz uma resposta antes de apresentar as incertezas;
- formas pelas quais a própria revisão pode reproduzir viés, excesso de confiança ou fechamento prematuro.

A finalidade não é produzir uma arquitetura final. É descobrir onde a especificação ainda não sustenta uma conclusão.

## 2. Integridade da base e limites

O Caderno 161 foi recuperado do repositório no caminho:

`04_REVISOES_E_VALIDACOES/CADERNO_TECNICO_EXPERIMENTAL_161_MATRIZ_RESOLUCAO_A160_DEPENDENCIAS_ESTADOS_DECISAO.md`

Blob SHA recuperado: `8377ed8c9f5c0d4d1e81aa7afbe4d97dd71f3b9b`. Conteúdo recuperado: 31.982 caracteres.

A revisão preserva os identificadores A160-01..A160-36 e T161-01..T161-24. Não altera o Caderno 161 nem reescreve os documentos anteriores.

A sequência cumulativa das Fórmulas 001–122 e dos Cadernos Técnicos 001–161 permanece preservada, sem apagamento, substituição ou renumeração.

**Limite epistemológico:** esta é uma revisão documental feita sobre o conteúdo recuperado. Os cenários abaixo são análises e contraexemplos conceituais, não testes executados. Não foram criados fixtures, código, testes, simulações, benchmarks ou experimentos. Não há validação operacional nem auditoria independente.

## 3. Método adversarial

Cada ponto é examinado por cinco perguntas:

1. **Alegação:** o que o Caderno 161 parece afirmar ou propor?
2. **Contraexemplo:** em que situação plausível a proposta falha, entra em conflito ou não decide?
3. **Consequência:** que erro poderia ocorrer se a lacuna fosse ignorada?
4. **Correção candidata:** que esclarecimento documental poderia reduzir a ambiguidade?
5. **Condição de avanço:** que decisão, evidência ou verificação ainda seria necessária?

Uma correção candidata não é automaticamente uma correção aprovada. A revisão pode concluir que uma definição precisa de ser abandonada, dividida ou substituída por outra categoria. A possibilidade de que o modelo inteiro seja inadequado permanece aberta.

## 4. Revisão individual dos 36 achados A160

| Achado de origem | Pressão adversarial sobre a resposta 161 | Lacuna ou risco encontrado | Tratamento candidato e condição |
|---|---|---|---|
| A160-01 — semântica das arestas | Dois vínculos com a mesma origem, destino e rótulo podem ter justificativas, escopos e consequências diferentes. | O conjunto mínimo de campos não define identidade semântica nem equivalência entre arestas. | Exigir definição operacional, cardinalidade e regra de identidade; submeter exemplos conflitantes à revisão. |
| A160-02 — força da dependência | Uma relação pode ser necessária para uma finalidade e apenas informativa para outra. | Necessária, condicionante, recomendada e informativa podem variar conforme a conclusão e o contexto. | Vincular força a uma alegação/ação específica, finalidade, versão e escopo; não atribuir força global ao vínculo. |
| A160-03 — ciclos | Um ciclo pode ser real, aparente, temporal, condicional ou criado por referências entre versões diferentes. | “Ciclo” sem semântica e janela temporal pode bloquear indevidamente ou esconder circularidade. | Identificar ciclo por tipo, versão e intervalo; distinguir ciclo lógico de ciclo de execução e dependência recíproca condicional. |
| A160-04 — precedência | Uma ordem temporal pode ser necessária apenas para uma parte da operação; outras partes podem ocorrer em paralelo. | Separar lógico, temporal e operacional não resolve concorrência, sincronização e pré-condições parciais. | Registrar relações de concorrência, barreiras e pré-condições locais; especificação futura deverá definir conflitos de execução. |
| A160-05 — escopo do bloqueio | Um bloqueio pode afetar um objeto, mas não outros objetos que compartilham parte da dependência. | Escopo por ator/ambiente/versão pode não capturar granularidade, lote, instância, finalidade e janela. | Tornar o escopo extensível e explicitar herança; bloqueio amplo exige justificativa e revisão de proporcionalidade. |
| A160-06 — autoridade | Um mesmo ator pode ter autoridade técnica, mas não jurídica, institucional ou sobre dados de terceiros. | Categorias de autoridade podem se sobrepor e mudar por jurisdição, contrato ou papel. | Separar identidade, papel, competência, delegação, jurisdição, validade e objeto autorizado; verificar no contexto real. |
| A160-07 — independência de evidência | Duas fontes independentes podem compartilhar método, instrumento, fornecedor ou incentivo. | Proveniência e falhas comuns são necessárias, mas não bastam para quantificar dependência ou influência. | Registrar cadeia de derivação e dependências conhecidas/desconhecidas; evitar rótulo binário “independente” sem qualificação. |
| A160-08 — suficiência | Evidência suficiente para uma decisão reversível pode ser insuficiente para uma decisão irreversível. | A lista de fatores não define quem determina proporcionalidade nem como lidar com desacordo sobre risco. | Manter justificativa contextual, limiar explícito quando legítimo e dissenso; nenhuma fórmula universal é presumida. |
| A160-09 — não aplicável | Uma classificação pode ser válida hoje e inválida após nova integração, uso secundário ou mudança de população. | Revisão por versão/data pode não capturar evento de mudança não detectado. | Exigir gatilhos de revisão e mecanismo de descoberta; ausência de alerta não prova ausência de mudança. |
| A160-10 — qualificadores em exportação | Uma exportação pode preservar o rótulo, mas perder o vínculo entre ressalva e alegação específica. | Preservação textual não garante integridade referencial ou compreensão do destinatário. | Exigir referências estáveis e teste futuro de round-trip, acessibilidade e interpretação; não declarar conformidade sem teste. |
| A160-11 — transições | A pré-condição pode deixar de ser válida entre autorização e efetivação. | A proposta não define validade temporal da pré-condição nem operação atômica. | Incluir instante de avaliação, validade, rechecagem e política de concorrência; implementação futura deverá provar comportamento. |
| A160-12 — eixos de estado | Os sete eixos podem não ser independentes: auditoria depende de escopo evidencial e autorização pode ser condicionada à decisão. | “Multidimensional” pode apenas deslocar a ambiguidade para relações entre eixos. | Modelar restrições entre eixos sem impor igualdade; listar combinações proibidas, condicionais e desconhecidas por objeto. |
| A160-13 — parada | Campos completos podem estar preenchidos com dados falsos, desatualizados ou circulares. | Metadados de parada não demonstram qualidade nem completude substantiva. | Separar presença, validade, atualidade, proveniência e suficiência; amostragem/verificação futura conforme risco. |
| A160-14 — reabertura | Um evento pode afetar um item sem que o sistema reconheça a dependência que o liga a outros. | A classificação “não afetado” pode depender de um grafo incompleto. | Tratar dependências desconhecidas como incerteza propagável; exigir justificativa e possibilidade de revisão retrospectiva. |
| A160-15 — limite de alegação | Uma conclusão pode ser correta no universo examinado e ser reutilizada fora dele sem o qualificador. | Limitar a alegação no documento não impede sua descontextualização posterior. | Vincular alegação ao escopo em metadados e em toda representação derivada; controlar reutilização e exportação. |
| A160-16 — volume documental | Uma quantidade grande de contraprovas pode esconder a única contraprova decisiva. | Contagem e volume ainda podem influenciar percepção mesmo sem pontuação explícita. | Organizar por materialidade, independência, força e relação com a alegação, com justificativa qualitativa e dissenso. |
| A160-17 — núcleo comparativo | O núcleo comum pode privilegiar uma arquitetura e tornar outra artificialmente incomparável. | A separação entre núcleo e anexos específicos não neutraliza enquadramento inicial. | Permitir contestação do núcleo, campos adicionais e comparação por perguntas comuns alternativas. |
| A160-18 — alternativa zero | “Não fazer nada” pode não ser uma opção neutra: a situação atual também produz danos e dependências. | A alternativa zero pode ser descrita superficialmente ou como cenário sem custo. | Definir contrafactual, horizonte temporal, manutenção do status quo e custos de inação; admitir múltiplas alternativas zero. |
| A160-19 — híbridos | Uma composição pode alterar emergências, responsabilidades e superfície de ataque dos componentes. | Tratar composição como alternativa nova é necessário, mas não especifica análise de interação e falha sistêmica. | Exigir contratos de interface, falhas conjuntas, modos degradados e responsabilidades end-to-end. |
| A160-20 — reversibilidade | Uma ação pode ser tecnicamente revertida, mas não apagar dano social, reputacional ou decisório. | As dimensões listadas podem não cobrir irreversibilidade informacional, ecológica ou intergeracional. | Manter taxonomia aberta e registrar irreversibilidade desconhecida; avaliar terceiros e efeitos de longa duração. |
| A160-21 — custos | Benefícios e custos podem ocorrer em tempos, moedas, grupos e escalas incomparáveis. | Categorias conhecido/estimado/desconhecido não resolvem distribuição, externalidade e incerteza profunda. | Registrar unidade, horizonte, distribuição, método e quem suporta; não agregar sem decisão metodológica. |
| A160-22 — modelo de ameaça | O modelo pode excluir adversário interno, abuso legítimo de acesso ou falha acidental. | “Adversário” e “ameaça” podem estreitar a visão para ataque intencional. | Incluir erro, acidente, abuso, coerção, dependência estrutural e ameaças emergentes; delimitar exclusões. |
| A160-23 — pessoas afetadas | Afetados podem não ser identificáveis, organizados ou capazes de contestar. | Um campo de identificação não garante representação, participação ou reparação acessível. | Registrar grupos desconhecidos, assimetria de poder, barreiras de participação e mecanismos independentes de recurso. |
| A160-24 — exceções | Uma exceção pode expirar enquanto a ação iniciada ainda produz efeitos. | Expiração da autorização não define tratamento de operação em andamento, dados derivados e efeitos persistentes. | Definir estados de drenagem, interrupção segura, compensação e obrigações pós-expiração; autoridade competente decide. |
| A160-25 — falsificação | Algumas alegações normativas não são falsificáveis como hipóteses empíricas. | Um requisito universal de falsificação pode confundir valor, regra, previsão e afirmação factual. | Tipar alegações: empírica, lógica, normativa, interpretativa ou operacional; aplicar método de contestação adequado a cada tipo. |
| A160-26 — mudança de critério | Reaplicar uma regra nova a todas as alternativas pode ser injusto se condições históricas mudaram. | Simetria retrospectiva pode apagar informação disponível no momento da decisão. | Preservar avaliação ex ante e ex post em trilhas separadas; explicar qual pergunta cada avaliação responde. |
| A160-27 — viés | Revisores podem compartilhar pressupostos, cultura, incentivos ou linguagem. | Revisão adversarial não garante diversidade real nem independência cognitiva. | Declarar composição, conflitos, limitações e perspectivas ausentes; buscar revisão externa quando apropriado. |
| A160-28 — conflitos normativos | Dois requisitos podem ser incompatíveis em determinado caso e não existir autoridade única para ponderá-los. | “Autoridade competente” pode ser plural, contestada ou não identificada. | Registrar conflito sem resolução automática, jurisdições e instâncias de recurso; manter bloqueio quando necessário. |
| A160-29 — dissenso | Um dissenso pode ser registrado, mas sua evidência pode ser removida de uma síntese posterior. | Preservação documental não garante visibilidade nem peso adequado no fluxo decisório. | Vincular dissenso à decisão e às exportações; exigir resposta fundamentada, sem exigir consenso. |
| A160-30 — qualidade dos campos | Um campo pode ser específico e rastreável, mas baseado em fonte errada ou método inválido. | Qualidade formal não é validade substantiva. | Separar qualidade de preenchimento, validade da fonte, adequação do método e força inferencial. |
| A160-31 — suspensão | Suspensão pode ser usada para evitar decisão, ou removida automaticamente por prazo. | “Evento de revisão” pode não ter responsável, capacidade ou consequência se ignorado. | Definir responsável, prazo, escalonamento, estado após prazo e proibição de retomada tácita. |
| A160-32 — encerramento | Encerrar o projeto não elimina obrigações legais, danos, retenção necessária ou direito de recurso. | Encerramento pode ser confundido com desaparecimento das responsabilidades. | Separar encerramento operacional, encerramento administrativo e extinção legítima de obrigações. |
| A160-33 — contexto | Contexto pode mudar gradualmente, sem evento único que dispare reavaliação. | Gatilhos discretos podem falhar diante de deriva lenta. | Definir monitoramento proporcional e revisões periódicas quando justificadas, sem prometer detecção perfeita. |
| A160-34 — fornecedores | Dependência externa pode ser indireta, subcontratada ou invisível na cadeia. | Inventário declarado pode não revelar subfornecedores e concentração sistêmica. | Exigir transparência contratual proporcional, cadeia conhecida/desconhecida, substituição e plano de saída. |
| A160-35 — gaming | Métrica de equilíbrio pode ser manipulada ou gerar novo comportamento perverso. | Indicadores de equilíbrio também se tornam alvos. | Não presumir imunidade de métricas; revisar incentivos, efeitos não medidos e possibilidade de abandonar indicadores. |
| A160-36 — enquadramento | A revisão da matriz pode continuar usando conceitos e categorias que ela própria deveria questionar. | Meta-revisão sem observador externo ou método alternativo pode reproduzir o mesmo ponto cego. | Permitir reformulação radical, categorias externas e suspensão da matriz; reconhecer limites da revisão interna. |

## 5. Achados transversais novos desta revisão

Os seguintes achados são introduzidos como **A162-01..A162-36**. São achados documentais candidatos, não defeitos comprovados em implementação.

| Novo achado | Descrição do risco | Exigência de tratamento |
|---|---|---|
| A162-01 | Identidade de objeto ambígua entre projeto, componente, instância e execução. | Definir identidade estável e escopo de cada identificador. |
| A162-02 | Ausência de modelo explícito de tempo: instante, intervalo, validade e tempo de conhecimento. | Distinguir tempo do evento, registro, observação e validade. |
| A162-03 | Divergência entre relógios e fontes temporais. | Definir confiança temporal, precisão e ordenação parcial. |
| A162-04 | Mudança de versão sem migração semântica. | Criar regras de compatibilidade, migração e invalidação. |
| A162-05 | Uma relação pode depender de outra relação, não apenas de nós. | Permitir dependência entre arestas/afirmações e registrar metarrelações. |
| A162-06 | Escopo herdado de forma implícita. | Tornar herança explícita e rastreável. |
| A162-07 | Identidade de ator e delegação não verificadas no momento da ação. | Vincular credencial, papel, delegação e validade ao evento. |
| A162-08 | A mesma pessoa ocupa papéis conflitantes. | Exigir segregação ou justificativa e controle compensatório. |
| A162-09 | Estado agregado oculta divergência entre instâncias. | Preservar estado por instância e regra de agregação declarada. |
| A162-10 | Resultado de amostra indevidamente generalizado. | Registrar desenho amostral, limites e população inferida. |
| A162-11 | Ausência de observação confundida com evidência de ausência. | Distinguir não observado, observado ausente e evidência contrária. |
| A162-12 | Evento válido no passado é aplicado a estado atual incompatível. | Definir precondições temporais e política de eventos obsoletos. |
| A162-13 | Retificação altera a interpretação de eventos derivados sem recalcular dependências. | Registrar linhagem e propagação de retificações. |
| A162-14 | Correção compensatória gera novo dano ou não restaura estado anterior. | Registrar efeitos residuais e não equivalência da compensação. |
| A162-15 | Ação parcialmente concluída não tem estado intermediário. | Definir execução parcial, pontos de não retorno e retomada. |
| A162-16 | Falha de comunicação é confundida com falha ou sucesso da ação. | Distinguir resultado desconhecido, confirmado e contraditório. |
| A162-17 | Política de retenção conflita com trilha de auditoria e direitos de eliminação. | Definir minimização, retenção legal e prova sem exposição indevida. |
| A162-18 | Dados sensíveis ou segredos são copiados para trilhas de eventos. | Aplicar minimização, controle de acesso e referência segura. |
| A162-19 | Dependência externa muda sem notificação. | Tratar ausência de notificação como incerteza, não estabilidade. |
| A162-20 | Critério de parada é usado como objetivo de otimização. | Separar condição de suficiência de meta de produtividade. |
| A162-21 | O sistema não distingue conflito real de informação inconsistente. | Definir resolução de conflitos sem apagar versões concorrentes. |
| A162-22 | A decisão é válida, mas sua execução excede o escopo autorizado. | Vincular cada efeito executado ao escopo exato da autorização. |
| A162-23 | A autorização é válida, mas a base factual que a sustentou mudou. | Definir revalidação proporcional antes e durante a ação. |
| A162-24 | Risco sistêmico emerge da combinação de componentes individualmente aceitáveis. | Exigir análise de interação e falhas comuns do conjunto. |
| A162-25 | O modelo presume que todas as categorias relevantes já foram nomeadas. | Manter mecanismo de categoria desconhecida e contestação ontológica. |
| A162-26 | Revisor não tem acesso à evidência subjacente. | Distinguir revisão documental, revisão de evidência e revisão independente. |
| A162-27 | Evidência é alterada ou retirada após a decisão. | Preservar integridade, proveniência, revogação e efeito sobre conclusões. |
| A162-28 | O sistema não representa incerteza sobre a própria classificação. | Registrar confiança/justificativa qualitativa sem criar score automático. |
| A162-29 | A classificação de severidade varia entre revisores. | Definir linguagem, exemplos e dissenso; não impor consenso artificial. |
| A162-30 | Decisão de emergência se torna precedente permanente. | Limitar precedentes por contexto, prazo e revisão. |
| A162-31 | Um bloqueio pode ser contornado por caminho alternativo não modelado. | Analisar caminhos indiretos e equivalentes funcionais. |
| A162-32 | Uma proibição pode impedir mecanismo legítimo de correção ou reparação. | Distinguir prevenção de ação danosa de ação de contenção/reparação. |
| A162-33 | Indicador de conformidade não detecta dano real. | Manter observação de efeitos e canais de contestação independentes. |
| A162-34 | A matriz não define o que ocorre quando o próprio registro está indisponível. | Definir modo seguro, contingência e reconciliação posterior. |
| A162-35 | A síntese executiva elimina ressalvas e dependências. | Exigir preservação de qualificadores em todas as camadas de apresentação. |
| A162-36 | O processo de revisão não estabelece como reconhecer que deve parar de revisar. | Definir parada por custo, risco, falta de competência e valor marginal, sem confundir com aprovação. |

## 6. Tipagem de dependências: lacunas e extensão candidata

A taxonomia de sete tipos do Caderno 161 permanece uma hipótese útil, mas não é necessariamente exaustiva. Esta revisão propõe testar a necessidade de distinções adicionais:

- **Identitária:** depende de que dois registros se refiram ao mesmo objeto, pessoa, versão ou instância.
- **Semântica:** depende de interpretação compartilhada de um termo, contrato ou esquema.
- **Causal:** afirma que uma condição produz ou contribui para um efeito, não apenas que está associada a ele.
- **De capacidade:** depende de disponibilidade de recurso, competência, limite ou desempenho.
- **De integridade:** depende de autenticidade, integridade ou continuidade de uma cadeia de dados.
- **De governança:** depende de supervisão, prestação de contas, recurso ou segregação de funções.

Essas categorias podem se sobrepor às sete anteriores. Não devem ser acrescentadas como tipos definitivos sem demonstrar que criam distinção necessária e consistente. Uma alternativa é manter um tipo principal e múltiplos atributos; outra é permitir tipagem múltipla com regras formais. Ambas têm custos e riscos.

### 6.1 Perguntas de discriminação

Para cada relação, perguntar:

1. O que exatamente depende do quê?
2. A relação é necessária, suficiente, contributiva, condicional ou apenas informativa?
3. A relação descreve lógica, tempo, causalidade, evidência, autorização, capacidade ou identidade?
4. Qual observação demonstraria que a relação não existe?
5. A relação vale para todas as instâncias ou apenas para uma classe?
6. Qual é a validade temporal?
7. Que mudança de versão altera sua semântica?
8. Existe dependência comum não observada?
9. A relação foi declarada por parte interessada ou verificada por fonte independente?
10. Qual é o efeito concreto de remover, enfraquecer ou inverter a relação?

Se as respostas não forem suficientes, a relação permanece indeterminada. Não se deve forçar uma classificação para completar o grafo.

## 7. Estados: matriz de compatibilidade e problemas não resolvidos

Os sete eixos do Caderno 161 são úteis para evitar uma escala linear, mas a simples enumeração de valores não define um espaço de estados consistente.

### 7.1 Combinações que exigem tratamento explícito

| Combinação observada | Leitura adversarial | Tratamento mínimo |
|---|---|---|
| Decisão pendente + uso ativo | Pode ser uso não autorizado, legado ou emergência. | Não inferir legitimidade; identificar base, escopo e autoridade. |
| Autorização expirada + ação em curso | A ação pode não ser interrompível instantaneamente. | Estado de drenagem/contensão e plano de efeito residual. |
| Evidência contradita + auditoria concluída | A auditoria pode continuar válida historicamente. | Preservar resultado histórico e reabrir atualidade/aplicabilidade. |
| Operação executada + resultado desconhecido | Execução pode ter ocorrido sem confirmação do efeito. | Estado de resultado indeterminado; não converter em sucesso ou fracasso. |
| Uso suspenso + efeito persistente | Suspensão impede novo uso, mas não apaga efeitos. | Registrar efeito residual e obrigações pós-suspensão. |
| Decisão revogada + dependência ativa | Outros componentes podem continuar operando por acoplamento. | Propagação de revogação com análise de alcance e exceções legítimas. |
| Auditoria em curso + objeto alterado | A evidência examinada pode não corresponder à versão atual. | Congelar escopo da auditoria ou revalidar a versão. |
| Autorização válida + finalidade alterada | A autorização pode não cobrir a nova finalidade. | Exigir nova análise de escopo e autorização. |
| Implementação inexistente + evidência operacional alegada | A evidência pode pertencer a protótipo, terceiro ou versão anterior. | Verificar identidade, proveniência e objeto da observação. |
| Análise delimitada + categoria desconhecida descoberta | O limite anterior foi insuficiente. | Reabrir e preservar a conclusão histórica com ressalva. |

### 7.2 Combinações não classificadas

A matriz não deve tentar enumerar todas as combinações cartesianas dos valores. Isso seria potencialmente enorme e enganoso. Deve definir regras de compatibilidade por invariantes, escopo e tipo de objeto, mantendo estado “não classificado” quando a combinação não estiver prevista.

Uma combinação não classificada não é automaticamente proibida nem permitida. Ela exige triagem, preservação do estado anterior e prevenção de transição permissiva por omissão.

### 7.3 Estados adicionais que podem ser necessários

A revisão identifica possíveis necessidades que não se encaixam claramente nos sete eixos:

- **Integridade do registro:** íntegro, suspeito, corrompido, verificação indisponível.
- **Conciliação:** conciliado, divergente, pendente, impossível de reconciliar.
- **Efeito residual:** inexistente conhecido, presente, desconhecido, em mitigação.
- **Contestação:** não apresentada, apresentada, em análise, acolhida, rejeitada com fundamento, recurso pendente.
- **Capacidade de observação:** disponível, parcial, indisponível, comprometida.

Não se recomenda adicionar automaticamente novos eixos. Primeiro deve-se testar se são estados derivados, atributos, eventos ou dimensões independentes. A decisão permanece aberta.

## 8. Eventos e consistência temporal

O modelo de eventos do Caderno 161 precisa distinguir pelo menos quatro tempos:

1. **Tempo do acontecimento:** quando a ação ou observação ocorreu.
2. **Tempo de registro:** quando o sistema recebeu o evento.
3. **Tempo de conhecimento:** quando uma entidade competente tomou ciência.
4. **Tempo de validade:** intervalo no qual a informação ou autorização se aplica.

Esses tempos podem divergir. Uma revogação pode ter efeito jurídico em um momento, ser registrada depois e ser conhecida ainda mais tarde. O sistema não pode reordenar a história com base apenas no momento em que recebeu os dados.

### 8.1 Eventos contraditórios

Dois eventos podem ser:
- duplicatas idênticas;
- registros concorrentes sobre o mesmo fato;
- correções explícitas;
- observações de instâncias distintas;
- eventos incompatíveis por erro;
- versões diferentes da mesma decisão;
- relatos com autoridade ou proveniência distintas.

A especificação deverá evitar uma regra simplista de “último evento vence”. A precedência precisa considerar autoridade, escopo, validade, causalidade, versão e contestação. Quando não houver critério legítimo, a divergência permanece visível.

### 8.2 Idempotência e efeitos externos

Idempotência de registro não garante idempotência de ação no mundo externo. Repetir um comando pode duplicar uma transferência, notificação, bloqueio, exclusão ou outro efeito. O sistema precisa distinguir:
- recebimento repetido;
- processamento repetido;
- tentativa repetida;
- execução externa repetida;
- confirmação repetida;
- compensação repetida.

Nenhuma garantia operacional é declarada aqui. A semântica terá de ser definida por tipo de ação e verificada em ambiente controlado antes de qualquer alegação de segurança.

### 8.3 Eventos ausentes e indisponibilidade

Ausência de evento pode significar que nada ocorreu, que o evento não foi observado, que não foi transmitido, que foi perdido, que foi retido por política ou que a fonte está indisponível. O estado correto pode ser desconhecido. Reconciliação posterior precisa preservar o intervalo de incerteza, não fabricar uma sequência precisa.

## 9. Revisão do pacote de decisão

O pacote de 20 partes do Caderno 161 pode ainda produzir falsa sensação de completude. Um documento pode conter todos os títulos e não conter informação útil.

### 9.1 Riscos de forma

- A ordem das seções pode induzir preferência antes da apresentação da alternativa zero.
- A linguagem de “alternativas” pode pressupor que o problema foi corretamente formulado.
- Um modelo de ameaça pode parecer completo por estar diagramado, mesmo omitindo adversários e danos.
- A seção de evidência pode listar fontes sem mostrar dependências entre elas.
- O campo de dissenso pode existir, mas ficar oculto na decisão executiva.
- A seção de risco residual pode virar uma lista genérica sem responsável.
- O registro da decisão pode confundir quem propôs, quem avaliou, quem autorizou e quem executou.

### 9.2 Estrutura alternativa de leitura

Sem substituir a estrutura 161, recomenda-se avaliar uma leitura em camadas:

**Camada A — O que sabemos e como sabemos:** identidade, escopo, evidências, proveniência, contradições e desconhecidos.

**Camada B — O que está em jogo:** finalidade, pessoas afetadas, direitos, ameaça, distribuição de benefícios/danos, irreversibilidade e alternativa zero.

**Camada C — O que pode ser feito:** alternativas, dependências, capacidade, custo, execução, falhas e saída.

**Camada D — Quem pode decidir:** autoridade, competência, delegação, contestação, dissenso e autorização.

**Camada E — O que permanece depois:** efeitos residuais, retenção, reparação, responsabilidade, monitoramento e reabertura.

As camadas são uma proposta editorial, não uma arquitetura aprovada. A ordem pode ser inadequada em alguns contextos; isso deve ser testado com casos e revisores diversos.

## 10. Critérios de parada sob pressão

A parada documental pode ser confundida com “pronto”. Para reduzir esse risco, cada encerramento de etapa deve declarar uma das seguintes razões, sem transformá-las em ranking:

- **Delimitação atingida:** a pergunta documental foi respondida dentro do escopo declarado.
- **Insuficiência:** falta evidência, competência, acesso ou definição.
- **Risco desproporcional:** continuar a investigação ou executar a ação pode gerar dano não justificável.
- **Dependência externa:** o avanço depende de terceiro ou autoridade.
- **Baixo valor marginal:** novas iterações repetem o mesmo material sem reduzir incerteza relevante.
- **Enquadramento inadequado:** a pergunta, categorias ou método precisam ser reformulados.
- **Decisão autoral pendente:** não cabe ao assistente escolher.
- **Encerramento legítimo:** há decisão competente de encerrar, preservadas obrigações residuais.

A parada por baixo valor marginal não equivale a aprovação. A parada por insuficiência não equivale a fracasso definitivo. A parada por decisão autoral não deve ser contornada por inferência do assistente.

## 11. Cenários adversariais T162

Os 24 cenários seguintes são casos de análise documental, não fixtures nem testes executados.

1. **T162-01 — Identidade dividida:** dois registros usam o mesmo identificador para objetos diferentes após migração.
2. **T162-02 — Tempo invertido:** revogação ocorreu antes, mas foi registrada depois de uma autorização antiga.
3. **T162-03 — Relógios divergentes:** duas fontes registram sequência temporal incompatível.
4. **T162-04 — Aresta mutável:** a relação muda de informativa para necessária após mudança de finalidade.
5. **T162-05 — Dependência de dependência:** uma conclusão depende de uma aresta cuja validade é contestada.
6. **T162-06 — Escopo herdado:** componente recebe permissão mais ampla que a do objeto de origem.
7. **T162-07 — Delegação expirada:** evento é emitido por ator cuja delegação terminou.
8. **T162-08 — Conflito de papéis:** o mesmo ator propõe, aprova e audita sem controle compensatório.
9. **T162-09 — Agregação enganosa:** 99 instâncias regulares escondem uma instância crítica em falha.
10. **T162-10 — Amostra enviesada:** observações selecionadas não representam a população alegada.
11. **T162-11 — Ausência de observação:** sistema sem telemetria classifica ausência de incidente como evidência favorável.
12. **T162-12 — Evento obsoleto:** evento antigo chega depois de uma decisão mais recente.
13. **T162-13 — Retificação transitiva:** fonte corrigida invalida relatório derivado e decisão subsequente.
14. **T162-14 — Compensação danosa:** reversão técnica gera dano adicional a terceiros.
15. **T162-15 — Execução parcial:** ação atravessa ponto de não retorno e falha antes da conclusão.
16. **T162-16 — Confirmação perdida:** ação externa ocorre, mas a resposta se perde; nova tentativa pode duplicar o efeito.
17. **T162-17 — Retenção conflitante:** trilha preserva dado que deveria ser minimizado ou eliminado.
18. **T162-18 — Segredo na auditoria:** evento registra credencial ou dado sensível desnecessário.
19. **T162-19 — Subfornecedor alterado:** fornecedor troca infraestrutura sem aviso ao projeto.
20. **T162-20 — Parada gamificada:** equipe preenche todos os campos para encerrar etapa sem responder objeções.
21. **T162-21 — Divergência legítima:** duas autoridades emitem decisões incompatíveis em competências sobrepostas.
22. **T162-22 — Escopo excedido:** ação autorizada para um conjunto é aplicada a outro.
23. **T162-23 — Premissa degradada:** evidência que sustentava autorização deixa de ser atual durante a execução.
24. **T162-24 — Falha combinatória:** componentes isolados parecem aceitáveis, mas sua composição cria risco emergente.

## 12. Regras provisórias de contenção documental

Até que as lacunas sejam decididas e verificadas, propõem-se as seguintes regras conservadoras para a documentação:

- Não inferir autorização a partir de decisão, implementação ou uso observado.
- Não inferir sucesso a partir de execução sem observação do efeito.
- Não inferir ausência de dano a partir de ausência de registro.
- Não inferir independência pela quantidade de fontes.
- Não inferir inexistência de dependência a partir de grafo incompleto.
- Não inferir validade atual de decisão histórica sem verificar contexto e versão.
- Não inferir que retificação apaga efeitos de decisões derivadas.
- Não inferir que reversibilidade técnica repara dano humano ou social.
- Não inferir que campo preenchido é campo válido.
- Não inferir que parada documental é prontidão operacional.
- Não inferir que a decisão do autor substitui direitos ou competências externas.
- Não inferir que a classificação proposta cobre todos os fenômenos relevantes.

Estas regras são salvaguardas de leitura deste caderno, não políticas de execução implementadas.

## 13. Decisões reservadas e dependências externas

Permanecem exclusivamente sob autoridade do autor, dentro dos limites legítimos aplicáveis: finalidade, valores, princípios, usos proibidos, aceitação de alternativas, escolha arquitetural, aprovação de mudanças normativas e autorização para implementação, fixtures ou testes.

Podem exigir autoridade externa, conforme o contexto: direitos de titulares e pessoas afetadas, obrigações legais, contratos, segurança profissional, operação de infraestrutura, auditoria independente e decisões de instituições competentes.

O assistente não presume quem são essas autoridades nem declara que sua aprovação foi obtida.

## 14. Resultado da revisão

- Caderno 161 recuperado e identificado pelo blob SHA declarado.
- 36 achados A160 reexaminados individualmente sob pressão adversarial.
- 36 novos achados documentais candidatos A162-01..A162-36 registrados.
- 6 categorias adicionais de dependência levantadas como hipóteses, sem aprovação.
- Limitações da matriz de compatibilidade entre eixos identificadas.
- Quatro dimensões temporais de eventos distinguidas.
- Riscos de duplicação, reordenação, obsolescência, retificação e efeitos externos detalhados.
- Riscos de falsa completude do pacote de decisão identificados.
- 24 cenários T162 descritos como análises conceituais.
- Nenhum achado A160 ou A162 formalmente fechado.
- Nenhuma taxonomia ou arquitetura aprovada.
- Nenhuma pontuação automática criada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional ou auditoria independente.
- P143-01 permanece N2 — candidata documental em revisão.

## 15. Próxima etapa proposta

**Caderno Técnico Experimental 163 — Matriz de resolução dos achados A162 e revisão do contrato temporal, identidade dos objetos e consistência dos eventos.**

O próximo ciclo deverá mapear individualmente os 36 achados A162, distinguir correção documental de resolução conceitual, especificar perguntas de decisão para o autor e identificar evidências ou testes futuros necessários. Deve também tentar refutar as regras provisórias deste Caderno 162.

Nenhuma implementação, fixture ou teste será criado sem autorização expressa do autor.

**Princípio permanente:** uma arquitetura que reconhece os próprios erros precisa também reconhecer quando suas categorias, evidências, autoridades e métodos são insuficientes. Corrigir o registro não apaga o erro; registrar uma regra não prova que ela funciona; e nenhuma capacidade técnica concede à IA autoridade humana que ela não possui.
