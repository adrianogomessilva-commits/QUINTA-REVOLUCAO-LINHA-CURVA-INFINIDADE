# Caderno Técnico Experimental 036 — Invariância de unidade, orientação e precisão numérica

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação matemática e protocolo de testes; testes propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo e continuidade

Este caderno aprofunda os Cadernos 031–035 examinando se a classificação P+, P−, A ou U depende da unidade de medida, da orientação do contraste ou da precisão numérica usada na implementação.

São separadas três propriedades: (1) invariância matemática sob conversão coerente de unidade; (2) troca de P+ por P− quando a orientação é invertida e as margens trocam de papel; (3) conservadorismo numérico, para que arredondamento ou quantização não gere conclusão mais forte que a sustentada pelos dados.

O caderno não cria nem altera fórmulas numeradas. As Fórmulas 001–122 permanecem preservadas.

## 2. Regra de decisão de referência

Considere um intervalo fechado \(I=[L,U]\), com \(L\leq U\), e margens estritamente positivas. Para faixas admissíveis:
\[
\mathcal D_+=[\Delta_{+,\min},\Delta_{+,\max}],\qquad
\mathcal D_-=[\Delta_{-,\min},\Delta_{-,\max}],
\]
a regra robusta do Caderno 035 é:
\[
P_+^{rob}\iff L>\Delta_{+,\max},\qquad
P_-^{rob}\iff U<-\Delta_{-,\max},
\]
\[
A^{rob}\iff L>-\Delta_{-,\min}\ \land\ U<\Delta_{+,\min},
\]
\[
U^{rob}\iff\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]
As desigualdades são estritas. A letra U como estado significa indeterminação; não deve ser confundida com o limite superior do intervalo.

## 3. Proposição 1 — Invariância sob mudança positiva de unidade

Seja \(a>0\) um fator de conversão. Transforme coerentemente:
\[
L'=aL,\quad U'=aU,\quad
\Delta'_{\pm,\min}=a\Delta_{\pm,\min},\quad
\Delta'_{\pm,\max}=a\Delta_{\pm,\max}.
\]
Então a classificação robusta permanece idêntica.

**Demonstração:** como \(a>0\), a ordem é preservada. Por exemplo,
\(L>\Delta_{+,\max}\iff aL>a\Delta_{+,\max}\iff L'>\Delta'_{+,\max}\).
As demais desigualdades de P− e A são preservadas pelo mesmo argumento. Como P+, P− e A permanecem, sua negação conjunta U também permanece. □

A propriedade exige converter contraste, intervalo e margens pela mesma unidade. Converter apenas parte dos elementos invalida a comparação.

## 4. Proposição 2 — Inversão de orientação

Considere \(a<0\). O intervalo transformado e novamente ordenado é:
\[
L'=aU,\qquad U'=aL.
\]
As margens, que são magnitudes positivas, transformam-se trocando os papéis:
\[
\mathcal D'_+=|a|\mathcal D_-,\qquad
\mathcal D'_- =|a|\mathcal D_+.
\]
Sob essa transformação, P+ troca para P−, P− troca para P+, A permanece A e U permanece U.

**Demonstração:** a condição \(L>\Delta_{+,\max}\), multiplicada por \(a<0\), inverte o sentido da desigualdade: \(aL<a\Delta_{+,\max}\). Como \(U'=aL\) e a margem negativa transformada tem máximo \(|a|\Delta_{+,\max}\), obtém-se a condição correspondente de P−. O argumento inverso é análogo. As duas desigualdades de A trocam de lado e continuam simultaneamente necessárias. U, definida como negação das outras três saídas, também é preservada. □

Uma transformação negativa não é mera conversão positiva de unidade: exige inverter a orientação e trocar os papéis de \(\Delta_+\) e \(\Delta_-\).

## 5. Proposição 3 — Deslocamento comum da origem em um contraste

Se o objeto analisado é \(d=x_1-x_0\), uma transformação comum \(x'=ax+b\) produz:
\[
d'=x'_1-x'_0=a(x_1-x_0)=ad.
\]
O deslocamento comum \(b\) cancela no contraste. Assim, a mudança de origem não altera a diferença; o fator \(a\) altera sua escala e deve converter também intervalo e margens. Isso não vale se os dois valores receberem deslocamentos diferentes ou se o objeto analisado não for um contraste.

## 6. Arredondamento, quantização e intervalos conservadores

Arredondar limites para exibição e depois classificá-los pode alterar uma decisão, sobretudo perto de uma fronteira estrita. A precisão de apresentação não deve ser confundida com a precisão interna do cálculo.

Se o erro absoluto máximo de representação de cada limite for conhecido e limitado por \(\varepsilon_L\) e \(\varepsilon_U\), use:
\[
I_{safe}=[L-\varepsilon_L,\ U+\varepsilon_U].
\]
Para um limite comum \(\varepsilon\geq0\):
\[
I_{safe}=[L-\varepsilon,\ U+\varepsilon].
\]
A decisão conservadora deve ser calculada sobre \(I_{safe}\), não sobre limites arredondados ao ponto mais próximo sem controle do erro.

**Proposição 4 — Não fortalecimento por expansão:** mantendo fixas as margens, se \(I\subseteq I_{safe}\), qualquer P+ robusto, P− robusto ou A robusto que sobreviva à classificação de \(I_{safe}\) também vale para o intervalo original. O inverso não é garantido: a expansão pode converter P ou A em U.

**Demonstração:** para P+, o limite inferior do intervalo ampliado não é maior que o original; para P−, o limite superior ampliado não é menor que o original. Para A, o intervalo ampliado contém o original, logo sua inclusão estrita na região de equivalência é condição mais exigente. A expansão pode remover uma conclusão, mas não criar P/A mais forte. □

A proposição pressupõe margens fixas e expansão correta. Se as margens também tiverem erro numérico, esse erro precisa ampliar conservadoramente suas faixas admissíveis.

## 7. Exemplo ilustrativo

Considere \(I=[1.006,1.008]\) e \(\Delta_{+,\max}=1.005\). Para essa margem fixa, P+ seria satisfeito. Se, porém, o limite inferior tiver erro máximo de representação \(\varepsilon_L=0.002\), o limite seguro passa a 1.004 e P+ deixa de ser garantido.

Os valores são artificiais: não são medições, margens recomendadas nem resultados empíricos.

## 8. Protocolo de implementação

1. Armazenar valores internos com precisão suficiente e preservar a unidade.
2. Registrar a transformação de unidade e seu fator.
3. Converter contraste, intervalo e ambas as margens de forma coerente.
4. Ordenar novamente os limites quando o fator for negativo.
5. Trocar os papéis das margens em inversões de orientação.
6. Registrar precisão, modo de arredondamento e limite de erro.
7. Ampliar o intervalo de forma conservadora quando houver erro limitado conhecido.
8. Manter valores não arredondados para a decisão sempre que disponíveis.
9. Preservar a regra estrita de fronteira.
10. Distinguir erro numérico limitado de incerteza estatística ou substantiva.

Não usar tolerância numérica arbitrária para alterar silenciosamente as desigualdades matemáticas. Qualquer tolerância de software precisa ser especificada, justificada e testada.

## 9. Testes propostos

- **INV1 — Unidade positiva:** gerar casos P+, P−, A e U; converter contraste, intervalo e margens por fatores positivos e confirmar a mesma saída.
- **INV2 — Conversão decimal:** repetir INV1 com fatores como 0,01, 100 e conversões fracionárias representáveis.
- **INV3 — Inversão de sinal:** aplicar fator negativo, ordenar o intervalo e trocar as margens; confirmar P+↔P− e preservação de A/U.
- **INV4 — Deslocamento comum:** transformar os dois níveis por \(ax+b\) e confirmar que o contraste não depende de \(b\).
- **INV5 — Deslocamentos distintos:** confirmar que deslocamentos diferentes não são tratados como cancelamento comum.
- **INV6 — Fronteiras estritas:** testar igualdade exata em cada limite e confirmar que arredondamento de exibição não altera a regra.
- **INV7 — Expansão conservadora:** comparar \(I\) e \(I_{safe}\); confirmar que a expansão não cria P ou A.
- **INV8 — Precisão de representação:** comparar cálculo de precisão plena com valores quantizados e erro máximo documentado.
- **INV9 — Margens incertas:** ampliar faixas admissíveis conforme limite de erro conhecido e verificar que a decisão não se torna artificialmente mais forte.
- **INV10 — Ida e volta:** converter para outra unidade e retornar; quantificar discrepância de representação e tratá-la pelo intervalo seguro.

**Estado:** INV1–INV10 são testes propostos. Nenhum teste de software foi executado neste caderno.

## 10. Limitações

- As demonstrações são algébricas e condicionais às definições e transformações descritas.
- Invariância de unidade não prova validade estatística do intervalo nem adequação substantiva das margens.
- Arredondamento conservador exige limite de erro conhecido; não se deve inventar \(\varepsilon\).
- A expansão pode aumentar a indeterminação. Isso é proteção contra conclusões não sustentadas.
- A aritmética de ponto flutuante pode exigir arredondamento dirigido; este caderno ainda não escolhe linguagem, biblioteca ou padrão numérico.
- Não foram executados testes, benchmarks, simulações ou aplicações a dados reais.
- Não houve revisão bibliográfica sistemática.
- Não se reivindica ineditismo das propriedades matemáticas convencionais aqui usadas nem validação empírica da Linha/Curva da Infinitude.

## 11. Glossário

- \(I\): intervalo inferencial fechado.
- \(L\): limite inferior de \(I\).
- \(U\): limite superior de \(I\), não confundir com o estado U.
- \(I_{safe}\): intervalo ampliado para cobrir erro limitado de representação.
- \(L',U'\): limites após transformação.
- \(a\): fator de escala/conversão, diferente de zero.
- \(b\): deslocamento comum da origem.
- \(|a|\): valor absoluto do fator.
- \(d,d'\): contraste original e contraste transformado.
- \(\Delta_+,\Delta_-\): margens de relevância positiva e negativa.
- \(\mathcal D_+,\mathcal D_-\): faixas admissíveis das margens.
- \(\varepsilon_L,\varepsilon_U\): limites conhecidos do erro de representação dos limites.
- \(\varepsilon\): limite comum de erro, quando aplicável.
- P+, P−: diferença relevante positiva e negativa.
- A: equivalência prática.
- U: indeterminação.
- INV1–INV10: identificadores dos testes propostos.
- \(\subseteq\): inclusão de conjuntos, permitindo igualdade.
- \(\iff\): equivalência lógica “se e somente se”.
- \(\land\): operador lógico “e”.
- \(\neg\): negação lógica.

## 12. Estado e continuidade

**Formalizado:** invariância sob conversão positiva coerente; troca P+/P− sob inversão de orientação e troca das margens; cancelamento do deslocamento comum em contrastes; regra conservadora para erro limitado de representação; demonstração condicional de que ampliar o intervalo não cria classificação P/A mais forte.

**Não realizado:** testes INV1–INV10, testes de software, simulações, benchmark de ponto flutuante, aplicação a dados reais ou revisão bibliográfica sistemática.

**Próxima etapa:** quando o ambiente de execução estiver disponível, implementar testes determinísticos com fronteiras, conversões de unidade, inversão de sinal, arredondamento dirigido e verificação de ida e volta; depois comparar com referência de aritmética exata/racional nos casos viáveis.

As Fórmulas 001–122 permanecem preservadas. Este caderno não cria fórmula numerada nova e não apresenta suas propriedades como validação empírica.


## Nota de consistência com os Cadernos 034 e 035

Durante a revisão desta propriedade de inversão de orientação, foi identificada e corrigida nos Cadernos 034 e 035 a condição de P− robusto: para que (U<-Delta_-) valha em toda a faixa, usa-se (Delta_{-,max}), e não (Delta_{-,min}). A presente formulação de invariância utiliza a condição corrigida. A condição de A continua usando os mínimos das margens, pois sua região admissível mais estreita é a mais exigente.
