# Caderno Técnico Experimental 021 — Identidade da característica e manifestação multiescalar

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** estrutura conceitual e protocolo de investigação; sem validação empírica nova.

## 1. Pergunta central

Uma mesma característica pode apresentar manifestações diferentes conforme a escala de observação sem que sua identidade fundamental necessariamente mude?

A pergunta exige separar três objetos que frequentemente são confundidos:

1. **Característica-alvo:** aquilo que a investigação pretende acompanhar.
2. **Manifestação observável:** a forma pela qual a característica aparece em determinada escala e contexto.
3. **Indicador:** a medida concreta usada para observar essa manifestação.

A mudança de indicador, valor ou aparência não prova, por si só, mudança de identidade. Da mesma forma, conservar o nome de uma característica não prova que o mesmo fenômeno esteja sendo medido em todas as escalas.

## 2. Camadas de representação

Para cada característica r e escala σ, registrar:

- identidade conceitual I(r): definição do que se pretende acompanhar;
- manifestação M(r,σ): comportamento ou forma observável na escala;
- indicador Z(r,σ): variável efetivamente medida;
- método H(r,σ): procedimento de observação;
- contexto K(σ): domínio, população, janela e condições;
- incerteza E(r,σ): erro e limites da observação.

A relação entre essas camadas precisa ser justificada. Não se deve presumir que Z seja uma representação completa de M, nem que M esgote I.

## 3. Esquema formal exploratório

Pode-se representar a observação por:

[
Z_{r,sigma}=H_{r,sigma}ig(M_{r,sigma}(I_r,K_sigma)ig)+E_{r,sigma}
]

### Glossário completo

- (Z_{r,sigma}): resultado observado para a característica r na escala σ.
- (r): identificador da característica investigada.
- (sigma): escala de observação, definida no Caderno 020.
- (H_{r,sigma}): método ou operador de medição aplicado à manifestação.
- (M_{r,sigma}): operador que descreve como a característica conceitual se manifesta na escala e no contexto.
- (I_r): definição conceitual da identidade da característica r.
- (K_sigma): contexto relevante para a observação na escala σ.
- (E_{r,sigma}): termo de erro, ruído e incerteza da observação; pode exigir modelo probabilístico ou intervalo, não necessariamente um escalar aditivo.
- (=): igualdade dentro da representação adotada.
- Parênteses: indicam a aplicação de um operador ao objeto ou argumento indicado.
- Vírgula em subscritos: separa os identificadores da característica e da escala.

**Limite:** esta expressão é um esquema de organização, não uma lei universal nem uma fórmula empiricamente validada. Em certos domínios, a composição pode não ser aditiva; o termo E pode ser vetorial, distributivo ou descrito por um modelo de erro diferente.

## 4. Quatro hipóteses que precisam ser distinguidas

### H1 — Mesma identidade, manifestações diferentes
A definição conceitual permanece estável, mas a manifestação observável muda com escala ou contexto. Exige critérios independentes para sustentar a continuidade da identidade.

### H2 — Mudança de identidade
A característica sofre transformação conceitual ou estrutural suficiente para que a definição inicial deixe de se aplicar. Exige critério explícito de transição; não basta observar valores diferentes.

### H3 — Artefato de medição
A diferença observada decorre do método, resolução, agregação, viés ou erro de medição, e não de mudança real da manifestação.

### H4 — Indeterminação
Os dados e métodos disponíveis não permitem distinguir H1, H2 e H3. O estado correto é U, não uma escolha forçada.

As hipóteses podem coexistir em partes diferentes do sistema ou em períodos distintos; não são necessariamente categorias globais mutuamente exclusivas.

## 5. Critérios para investigar continuidade de identidade

Antes de afirmar que a identidade permanece a mesma entre escalas, verificar:

1. **Definição estável:** a característica mantém critérios conceituais explícitos?
2. **Correspondência:** existe mapeamento justificável entre indicadores?
3. **Invariância de medida:** o indicador preserva significado e propriedades relevantes entre grupos/escalas?
4. **Transformação conhecida:** diferenças podem ser explicadas por agregação, resolução, unidade ou contexto?
5. **Evidência independente:** a continuidade é apoiada por observações que não dependem exclusivamente do mesmo indicador?
6. **Refutabilidade:** foi definido o que contaria como evidência de mudança de identidade?
7. **Incerteza:** os intervalos e limites de detecção permitem distinguir mudança de ruído?

A invariância não deve ser presumida. Se não for demonstrada ou sustentada para a finalidade específica, registrar comparabilidade parcial ou indeterminação.

## 6. Mapeamento entre indicadores

Quando escalas usam indicadores diferentes, definir um mapeamento explícito:

[
T_{sigma_aightarrowsigma_b}:Z_{r,sigma_a}mapstowidehat{Z}_{r,sigma_b}
]

Glossário:
- (T_{sigma_aightarrowsigma_b}): transformação ou função de correspondência proposta da escala σa para σb.
- (sigma_a): escala de origem.
- (sigma_b): escala de destino.
- (Z_{r,sigma_a}): observação original na escala de origem.
- (widehat{Z}_{r,sigma_b}): valor ou representação estimada na escala de destino.
- (mapsto): indica o mapeamento de um objeto para sua representação transformada.
- Acento circunflexo: indica estimativa, não observação direta.

O mapeamento deve informar domínio válido, hipóteses, parâmetros, incerteza e situações em que não pode ser aplicado. Não usar T para fabricar comparabilidade quando os indicadores representam conceitos diferentes. Se não houver transformação defensável, manter as medidas separadas.

## 7. Consequências para as Fórmulas 119–122

- **119:** o estado P/A/U/NA deve referir-se à relação e à definição operacional em cada escala, não apenas ao nome comum das variáveis.
- **120:** diferenças de intensidade, direção e configuração só podem ser comparadas após examinar se os indicadores representam dimensões compatíveis.
- **121:** um padrão P–A–P pode refletir diferença de manifestação, sensibilidade ou método; não deve ser interpretado automaticamente como desaparecimento e reaparecimento da identidade.
- **122:** dispersão entre valores só é interpretável depois de verificar invariância, mapeamento e comparabilidade. Se não houver equivalência, calcular variabilidade dentro de cada escala separadamente.

## 8. Protocolo experimental proposto

Construir conjuntos sintéticos em que a verdade geradora seja conhecida:

- Cenário A: identidade latente constante, manifestação transformada entre escalas.
- Cenário B: identidade latente muda em uma escala predefinida.
- Cenário C: identidade e manifestação constantes, mas o método introduz viés dependente da escala.
- Cenário D: dados insuficientes para distinguir os cenários.
- Cenário E: indicadores distintos sem mapeamento identificável.

Para cada cenário, avaliar se o protocolo classifica corretamente continuidade, mudança, artefato ou indeterminação. Incluir variação de ruído, resolução, agregação, tamanho amostral e dados ausentes. Comparar com métodos convencionais adequados ao domínio, sem tratar qualquer método como padrão universal.

**Ainda não foram gerados dados, executados testes ou calculadas taxas de acerto neste caderno.**

## 9. Condições de falha e salvaguardas

- Mesmo nome não garante mesma identidade.
- Indicadores correlacionados não garantem equivalência de construto.
- Transformação matemática não garante preservação de significado.
- Invariância estatística parcial não demonstra identidade metafísica ou universal.
- Mudança de valor não implica mudança de identidade.
- Ausência de evidência de mudança não prova continuidade.
- Se o mapeamento não for identificável, declarar a limitação e não preencher lacunas por suposição.

## 10. Próximas tarefas

1. Especificar cenários sintéticos com identidade latente conhecida e observações em escalas distintas.
2. Definir métricas de erro de classificação e cobertura de incerteza.
3. Testar invariância e mapeamentos entre indicadores com critérios pré-especificados.
4. Comparar os resultados com métodos de medição multigrupo, modelos hierárquicos e análise de sensibilidade, respeitando seus pressupostos.
5. Registrar quando a estrutura da Linha/Curva da Infinitude acrescenta informação útil em relação aos baselines.

## 11. Conclusão

O avanço deste caderno é a separação explícita entre identidade conceitual, manifestação observável e indicador de medição. Essa distinção permite investigar diferenças entre escalas sem presumir que toda mudança observada seja mudança de identidade, nem que toda semelhança aparente prove continuidade.

Este documento não cria uma nova fórmula numerada, não valida empiricamente a hipótese e não altera os registros anteriores. A próxima contribuição deverá vir de experimentos sintéticos reproduzíveis e de critérios de refutação claros.
