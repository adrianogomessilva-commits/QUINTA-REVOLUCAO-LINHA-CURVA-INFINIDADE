# Caderno Técnico Experimental 032 — Casos analíticos de referência para a regra de três zonas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação de casos determinísticos e oráculos esperados; não executado computacionalmente; sem simulação ou validação empírica.

## 1. Objetivo

Este caderno transforma a regra do Caderno 031 em um conjunto finito de casos de referência com resultados esperados conhecidos por inspeção matemática. O propósito é detectar erros de implementação antes de qualquer simulação ou aplicação a dados reais.

O escopo é deliberadamente restrito: intervalo fechado I=[L,U], margem simétrica Δ>0 e convenção estrita nas fronteiras. Não se escolhe margem substantiva para nenhum domínio real.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada, alterada ou renumerada. As Fórmulas 001–122 permanecem preservadas.

## 2. Regra de decisão sob teste

Dados L≤U e Δ>0:

1. **P-diferença positiva (P+):** L>Δ. Todo o intervalo está acima do limite superior de equivalência.
2. **P-diferença negativa (P−):** U<−Δ. Todo o intervalo está abaixo do limite inferior de equivalência.
3. **A-equivalência:** L>−Δ e U<Δ. Todo o intervalo está estritamente dentro da região de equivalência.
4. **U-indeterminado:** qualquer outro caso válido.

P+ e P− são metadados direcionais de P-diferença, não novos estados gerais. A, P e U continuam sendo rótulos locais desta comparação. NA não é produzido por esta função numérica: deve ser atribuído separadamente quando a comparação não for aplicável, com justificativa.

**Prioridade lógica:** P+ e P− são mutuamente exclusivos para Δ>0 e L≤U. A-equivalência também não se sobrepõe a P-diferença. Os demais casos válidos são U.

## 3. Oráculo analítico: conjunto mínimo de casos

Adote Δ=2 apenas como constante didática dos testes. Os intervalos são exemplos artificiais, não observações.

| ID | L | U | Resultado esperado | Justificativa |
|---|---:|---:|---|---|
| A01 | 2,4 | 3,1 | P+ | L>2 |
| A02 | -3,2 | -2,2 | P− | U<−2 |
| A03 | -1,1 | 1,3 | A | Ambos os limites estão estritamente entre -2 e +2 |
| A04 | 0,8 | 2,6 | U | Intervalo atravessa +2 |
| A05 | -2,7 | 0,4 | U | Intervalo atravessa -2 |
| A06 | -2,0 | 1,0 | U | Toca exatamente -Δ |
| A07 | -1,0 | 2,0 | U | Toca exatamente +Δ |
| A08 | 2,0 | 2,5 | U | Toca exatamente +Δ; não está inteiramente além |
| A09 | -2,5 | -2,0 | U | Toca exatamente -Δ |
| A10 | 0,2 | 0,4 | A | Diferença pode excluir zero e ainda ser praticamente equivalente |
| A11 | -0,4 | -0,2 | A | Mesmo princípio na direção negativa |
| A12 | -4,0 | 4,0 | U | Grande incerteza cobre diferença e equivalência |

A01 e A02 verificam a direção. A06–A09 verificam a convenção estrita de fronteira. A10–A11 protegem contra o erro conceitual de equiparar “diferença diferente de zero” a “diferença relevante”.

## 4. Propriedades que uma implementação correta deve satisfazer

Para Δ>0 e intervalo válido:

- **Validade:** L≤U; Δ deve ser finito e estritamente positivo.
- **Invariância por translação conjunta:** se L, U e os limites da comparação forem deslocados pela mesma constante c, a classificação relativa não muda. Na implementação simétrica centrada em zero, isso exige transformar também o contraste de referência; não basta deslocar apenas o intervalo.
- **Simetria de sinal:** classificar [L,U] deve produzir o mesmo estado geral que classificar [-U,-L], invertendo apenas P+↔P−. A permanece A e U permanece U.
- **Monotonicidade por estreitamento:** se um intervalo classificado P+ ou P− for estreitado sem sair da mesma região externa, continua P na mesma direção. Se um intervalo A for estreitado mantendo validade, continua A.
- **Não conclusão por não significância:** a função não recebe valor-p e não deve inferir equivalência a partir dele.
- **Sem preenchimento de lacunas:** intervalo ausente, não finito, malformado ou sem Δ justificável gera erro de validação ou estado técnico de insuficiência fora da função matemática; nunca deve ser convertido em zero ou em A.
- **Separação de NA:** a aplicabilidade da comparação deve ser verificada antes de chamar a regra numérica.

A propriedade de estreitamento não autoriza concluir que um intervalo mais estreito seja estatisticamente válido: sua validade depende do método inferencial e do desenho.

## 5. Especificação de referência em pseudocódigo

```text
function classificar(L, U, Delta):
    exigir que L, U e Delta sejam números finitos
    exigir Delta > 0
    exigir L <= U

    se L > Delta:
        retornar (P, direção = positiva)
    se U < -Delta:
        retornar (P, direção = negativa)
    se L > -Delta e U < Delta:
        retornar (A, direção = não aplicável)
    retornar (U, direção = indeterminada)
```

A função acima é um oráculo lógico, não uma implementação executada. Uma implementação real deve definir como representa erro de entrada, ausência de intervalo, precisão numérica e valores próximos da fronteira. Não usar tolerância numérica silenciosa: qualquer tolerância deve ser declarada, testada e justificada.

## 6. Extensão futura: margens assimétricas

Quando consequências positivas e negativas forem diferentes, a região de equivalência pode ser definida por limites pré-especificados −Δ− e +Δ+, ambos positivos, sem impor Δ−=Δ+.

A regra correspondente seria:

- P+ se L>+Δ+;
- P− se U<−Δ−;
- A se L>−Δ− e U<+Δ+;
- U nos demais casos.

Essa extensão não deve ser implementada como padrão antes de especificar a justificativa substantiva dos dois limites e acrescentar seus próprios casos de referência. Não se presume que uma margem assimétrica seja melhor em todos os domínios.

## 7. Plano de testes subsequente

- **REF1:** executar A01–A12 e comparar exatamente com o oráculo.
- **REF2:** verificar simetria de sinal em todos os casos.
- **REF3:** gerar intervalos aleatórios válidos e testar exclusividade e exaustividade das quatro saídas (P+, P−, A, U).
- **REF4:** testar rejeição de Δ≤0, L>U, NaN e infinitos.
- **REF5:** testar valores imediatamente abaixo, exatamente na fronteira e imediatamente acima de ±Δ, com política explícita de precisão.
- **REF6:** testar a extensão assimétrica separadamente, sem misturar resultados com a versão simétrica.
- **REF7:** revisar se a implementação preserva distinção entre erro de entrada, NA e U estatístico.

Nenhum desses testes foi executado neste caderno. A lista constitui plano de verificação.

## 8. Riscos e limitações

1. Os casos sintéticos verificam a lógica da classificação, não a cobertura ou validade do intervalo de confiança.
2. Um intervalo matematicamente bem classificado pode ter sido produzido por modelo inadequado, amostra enviesada, dependência ignorada ou seleção pós-hoc.
3. A margem Δ é uma decisão substantiva externa à função; não pode ser otimizada apenas para obter uma classificação desejada.
4. A regra não substitui TOST, testes de diferença, modelos hierárquicos ou procedimentos de séries temporais. Ela organiza decisões quando o intervalo apropriado já foi escolhido.
5. Um intervalo que toca a fronteira é U nesta convenção estrita. Outra convenção é possível, mas deve ser pré-especificada e documentada antes dos dados.
6. P+/P− registram direção apenas quando diferença relevante é demonstrada. Não inferir direção conclusiva a partir de intervalo que ainda cruza a margem.

## 9. Glossário

- **L:** limite inferior do intervalo fechado.
- **U (limite):** limite superior do intervalo; neste uso matemático, não confundir com o estado U.
- **U (estado):** indeterminação; não há evidência suficiente para afirmar diferença relevante nem equivalência prática.
- **I=[L,U]:** intervalo inferencial fechado usado como entrada.
- **Δ:** margem positiva, simétrica e pré-especificada de equivalência prática.
- **−Δ e +Δ:** limites inferior e superior da região de equivalência.
- **P:** diferença relevante demonstrada para a comparação definida.
- **P+:** P com direção positiva.
- **P−:** P com direção negativa.
- **A:** equivalência prática demonstrada dentro da margem.
- **NA:** comparação não aplicável, com justificativa externa à regra numérica.
- **REF1–REF7:** identificadores dos testes de referência propostos.
- **Oráculo analítico:** resultado esperado deduzido por definição ou demonstração, usado para conferir uma implementação.

## 10. Estado e próxima etapa

**Formalizado neste caderno:** regra lógica explícita, direção como metadado de P, conjunto de doze casos de referência, propriedades de consistência, pseudocódigo, tratamento de fronteiras e plano de teste.

**Não realizado:** implementação, execução de testes, simulação, revisão bibliográfica sistemática, análise de dados reais ou validação empírica.

**Próxima etapa técnica:** quando o ambiente de execução estiver disponível sem contornar restrições operacionais, implementar REF1–REF5 como testes determinísticos automatizados; registrar código, versão, ambiente, saída integral e eventuais falhas. Só então avançar para simulações de cobertura, potência e frequência de U.

As Fórmulas 001–122 permanecem preservadas. Este caderno aperfeiçoa a especificação metodológica do Caderno 031; não declara validação científica geral da Linha/Curva da Infinitude.
