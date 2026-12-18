# Caderno Técnico Experimental 022 — Identificabilidade e equivalência observacional entre escalas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** resultado matemático condicional e protocolo de teste; sem validação empírica.

## 1. Objetivo

Dar continuidade ao Caderno 021 investigando uma dificuldade fundamental: quando observamos uma diferença entre escalas, os dados permitem identificar se houve mudança na característica, mudança na manifestação ou apenas mudança no processo de medição?

A resposta pode ser negativa mesmo quando os dados são abundantes. Se modelos distintos produzem exatamente as mesmas observações, a identidade latente não pode ser recuperada apenas a partir dessas observações.

## 2. Definições

Considere um conjunto de escalas Σ e observações (Z_{r,σ}).

- **Modelo gerador:** conjunto de variáveis latentes, transformações, métodos e parâmetros que produz os dados.
- **Identificabilidade:** propriedade segundo a qual modelos ou parâmetros diferentes não podem produzir a mesma distribuição observável, salvo equivalências explicitamente aceitas.
- **Equivalência observacional:** dois modelos são equivalentes para um protocolo quando produzem a mesma distribuição dos dados que esse protocolo consegue observar.
- **Âncora:** informação externa ou restrição independente que fixa o significado de uma variável latente ou de uma transformação.
- **Identidade latente:** representação conceitual não observada diretamente da característica investigada.

## 3. Proposição de não identificabilidade por reparametrização

Considere o esquema do Caderno 021:

[
Z_{r,σ}=H_{r,σ}(M_{r,σ}(I_r,K_σ))+E_{r,σ}.
]

Seja (g) uma transformação bijetiva do espaço de identidades latentes. Defina uma nova representação:

[
I'_r=g(I_r)
]

e

[
M'_{r,σ}(I'_r,K_σ)
=M_{r,σ}(g^{-1}(I'_r),K_σ).
]

Então:

[
H_{r,σ}(M'_{r,σ}(I'_r,K_σ))+E_{r,σ}
=
H_{r,σ}(M_{r,σ}(I_r,K_σ))+E_{r,σ}.
]

Portanto, as observações permanecem iguais, embora a parametrização da identidade latente tenha mudado.

### Glossário

- (Z_{r,σ}): observação da característica r na escala σ.
- (r): identificador da característica.
- (σ): escala de observação.
- (H_{r,σ}): operador de medição.
- (M_{r,σ}): operador de manifestação.
- (I_r): representação latente original da identidade.
- (I'_r): representação latente reparametrizada.
- (g): transformação bijetiva escolhida no espaço latente.
- (g^{-1}): transformação inversa de g.
- (K_σ): contexto da escala.
- (E_{r,σ}): erro ou incerteza, mantido igual nesta demonstração.
- (=): igualdade matemática.
- (+): composição aditiva do esquema de observação, válida apenas quando o modelo de erro admite essa forma.
- ((cdot)): aplicação funcional.
- Subscritos: identificam característica e escala.
- Linha (I'_r=g(I_r)): mudança de coordenadas ou representação latente, não necessariamente mudança física da característica.

### Demonstração

Como g é bijetiva, existe (g^{-1}). Substituindo (I'_r=g(I_r)) na definição de (M'):

[
M'_{r,σ}(g(I_r),K_σ)
=M_{r,σ}(g^{-1}(g(I_r)),K_σ)
=M_{r,σ}(I_r,K_σ).
]

A entrada do operador H é idêntica. Logo, a observação Z também é idêntica. A proposição está demonstrada para as condições definidas.

**Interpretação:** sem âncoras ou restrições adicionais, a representação latente não é única. Isso não demonstra que identidades físicas sejam arbitrárias; demonstra que os dados do esquema, isoladamente, não determinam uma parametrização única.

## 4. Equivalência observacional entre hipóteses diferentes

Sejam ℳ₁ e ℳ₂ dois modelos explicativos. Para o protocolo de observação Π, se:

[
P_{ℳ_1}(ZmidΣ,Π)
=
P_{ℳ_2}(ZmidΣ,Π),
]

os modelos são observacionalmente equivalentes para esse protocolo.

### Glossário

- ℳ₁ e ℳ₂: modelos geradores distintos.
- (P_{ℳ_i}): distribuição de probabilidade induzida pelo modelo i.
- (Z): conjunto de observações.
- Σ: conjunto de escalas.
- Π: protocolo de observação, incluindo indicadores, métodos, resolução e regras de seleção.
- (mid): condição “dado”.
- (=): igualdade de distribuições, não apenas igualdade de médias ou de uma estatística isolada.

Se a igualdade vale para toda a distribuição observável, nenhum teste baseado exclusivamente nos dados de Π consegue distinguir os dois modelos com desempenho superior ao permitido por suas probabilidades de decisão sob essa mesma distribuição. Mais dados do mesmo tipo podem reduzir incerteza amostral, mas não quebram uma equivalência exata.

## 5. Exemplo didático

Modelo A: (Z=2I), com identidade latente I.

Modelo B: (Z=I'), com (I'=2I).

Os dois produzem o mesmo Z. Sem uma definição externa da unidade ou uma medição-âncora de I, não se determina qual escala latente é a representação correta.

O exemplo é algébrico e ilustrativo; não representa dado empírico nem afirma que qualquer característica real obedeça a esses modelos.

## 6. Como tentar romper a equivalência

Uma investigação precisa acrescentar informação que produza previsões diferentes entre os modelos:

1. **Âncora independente:** medir uma dimensão cujo significado e unidade sejam definidos fora do modelo em disputa.
2. **Múltiplos indicadores:** observar a mesma característica por métodos com erros e pressupostos distintos.
3. **Intervenção controlada:** quando ética e tecnicamente possível, aplicar uma intervenção que gere previsões diferentes entre hipóteses.
4. **Restrições justificadas:** limitar a classe de transformações admissíveis com base em conhecimento independente.
5. **Previsões fora da amostra:** comparar previsões previamente registradas em novas escalas, períodos ou populações.
6. **Análise de sensibilidade:** verificar se a conclusão persiste sob transformações plausíveis, mudanças de unidade e especificações alternativas.

Uma âncora não deve ser escolhida apenas porque confirma a hipótese preferida. Sua justificativa e limitações precisam ser documentadas antes da análise.

## 7. Consequências para a Linha/Curva da Infinitude e Fórmulas 119–122

- **F119:** estados P/A/U/NA descrevem evidência sobre uma relação operacionalizada; não identificam, por si sós, a identidade latente.
- **F120:** comparação de intensidade, direção e configuração requer mapeamento identificável ou comparabilidade demonstrada.
- **F121:** recorrência de padrões P–A–P pode ser compatível com vários modelos latentes; não selecionar uma explicação sem evidência discriminante.
- **F122:** variância e coeficiente de variação descrevem valores observados comparáveis; não resolvem a não identificabilidade do construto.
- **Caderno 021:** a distinção entre identidade, manifestação e indicador é necessária, mas não suficiente. É preciso estudar quais componentes podem ser identificados a partir do desenho de observação.

## 8. Testes sintéticos propostos

Construir dois ou mais modelos geradores para cada caso:

- **Teste A — reparametrização exata:** modelos diferentes com observações idênticas; o protocolo deve declarar não identificabilidade.
- **Teste B — âncora eficaz:** adicionar uma âncora independente que torne as previsões distinguíveis; avaliar se o procedimento detecta essa diferença.
- **Teste C — âncora fraca:** adicionar uma âncora ruidosa; medir como a incerteza cresce e quando o resultado deve permanecer U.
- **Teste D — indicadores redundantes:** usar vários indicadores com erros altamente correlacionados; verificar se a aparente multiplicidade não é falsa independência.
- **Teste E — intervenção discriminante:** gerar hipóteses com respostas diferentes a uma intervenção e testar a recuperação da hipótese correta.
- **Teste F — equivalência aproximada:** modelos com distribuições muito próximas, mas não idênticas; avaliar potência, tamanho amostral e calibração.

Métricas a registrar: taxa de identificação correta, falso reconhecimento de identidade, taxa de U, cobertura dos intervalos, calibração, potência e desempenho fora da amostra. Pré-especificar margens de equivalência e custo dos erros.

**Nenhum desses testes foi executado neste caderno. Não há resultados numéricos nem validação empírica a relatar.**

## 9. Critérios de decisão

- Declarar **identificável no protocolo** somente quando as restrições e observações distinguirem a classe de modelos relevante, dentro das condições especificadas.
- Declarar **parcialmente identificável** quando apenas algumas propriedades ou intervalos puderem ser recuperados.
- Declarar **não identificável** quando houver equivalência observacional não quebrada.
- Declarar **indeterminado (U)** quando a evidência for insuficiente para decidir, inclusive por baixa potência ou âncora fraca.
- Não confundir “não identificável pelo desenho atual” com “impossível de conhecer em qualquer desenho”.

## 10. Conclusão e próximo passo

O resultado matemático central é uma limitação: observações iguais podem ser produzidas por representações latentes diferentes. A arquitetura deve reconhecer essa limitação em vez de converter automaticamente diferenças ou semelhanças observadas em afirmações sobre identidade.

O próximo passo é implementar os casos sintéticos A–F, com geradores e sementes fixas, e medir se o protocolo distingue corretamente identificação, identificação parcial e não identificação. Só depois de execução reproduzível os resultados poderão ser considerados evidência experimental.

Este caderno não cria nova fórmula numerada, não altera fórmulas anteriores e não reivindica ineditismo. A proposição é uma demonstração condicional dentro do esquema definido, não uma validação geral da teoria.
