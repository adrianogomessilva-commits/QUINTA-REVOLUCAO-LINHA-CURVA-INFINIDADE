# Caderno Técnico Experimental 036 — Invariância de unidade, orientação e precisão numérica

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação matemática e protocolo de testes; testes propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo e continuidade

Este caderno aprofunda os Cadernos 031–035 examinando se a classificação P+, P−, A ou U depende da unidade de medida, da orientação do contraste ou da precisão numérica usada na implementação.

A finalidade é separar três propriedades diferentes:

1. **Invariância matemática:** a mesma situação física/estatística recebe a mesma classificação após uma transformação coerente de unidade.
2. **Equivariança de orientação:** inverter o sinal do contraste troca P+ por P−, preservando A e U, desde que as margens também troquem de papel.
3. **Conservadorismo numérico:** incerteza introduzida por arredondamento ou quantização não deve produzir uma conclusão P ou A mais forte do que a sustentada pelos dados antes dessa incerteza.

O caderno não cria nem altera fórmulas numeradas da Linha/Curva da Infinitude. As Fórmulas 001–122 permanecem preservadas.

## 2. Regra de decisão de referência

Considere um intervalo inferencial fechado (I=[L,U]), com (L\leq U), e margens estritamente positivas (Delta_+,Delta_-).

Para faixas admissíveis independentes:
[
\mathcal D_+=[\Delta_{+,\min},\Delta_{+,\max}],\qquad
\mathcal D_-=[\Delta_{-,\min},\Delta_{-,\max}],
]
a decisão robusta do Caderno 035 é:
[
P_+^{rob}\iff L>\Delta_{+,\max},
]
[
P_-^{rob}\iff U<-\Delta_{-,\min},
]
[
A^{rob}\iff
L>-\Delta_{-,\min}\ \land\ U<\Delta_{+,\min},
]
[
U^{rob}\iff\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
]

As desigualdades são estritas. Igualdade na fronteira não satisfaz P+ nem P− nem A pela respectiva fronteira. A letra U na classificação significa indeterminação; não deve ser confundida com o limite superior (U) do intervalo.

## 3. Proposição 1 — Invariância sob mudança positiva de unidade

Seja (a>0) um fator de conversão. Transforme coerentemente:
[
L'=aL,\quad U'=aU,
]
[
\Delta'_{+,\min}=a\Delta_{+,\min},\quad
\Delta'_{+,\max}=a\Delta_{+,\max},
]
[
\Delta'_{-,\min}=a\Delta_{-,\min},\quad
\Delta'_{-,\max}=a\Delta_{-,\max}.
]

Então a classificação robusta permanece idêntica.

**Demonstração:** como (a>0), a ordem é preservada. Por exemplo,
(L>\Delta_{+,\max}\iff aL>a\Delta_{+,\max}\iff L'>\Delta'_{+,\max}).
Analogamente, (U<-\Delta_{-,\min}\) e as duas desigualdades que definem A são preservadas. Como P+, P− e A permanecem iguais, sua negação conjunta U também permanece igual. □

A propriedade depende de converter contraste, intervalo e margens pela mesma unidade. Converter apenas parte dos elementos invalida a comparação.

## 4. Proposição 2 — Inversão de orientação

Considere (a<0). A transformação do intervalo ordenado é:
[
L'=aU,\qquad U'=aL.
]
As margens positivas transformadas são magnitudes:
[
\mathcal D'_+=|a|\mathcal D_-,\qquad
\mathcal D'_- =|a|\mathcal D_+.
]

Isto é, os papéis das margens positiva e negativa são trocados, e ambas são multiplicadas por (|a|).

Sob essa transformação:
- P+ transforma-se em P−;
- P− transforma-se em P+;
- A permanece A;
- U permanece U.

**Demonstração:** (L>\Delta_{+,\max}) equivale, após multiplicação por (a<0), a (aL<a\Delta_{+,\max}). Como (U'=aL) e a margem negativa transformada tem mínimo (|a|\Delta_{+,\min}), a condição correspondente é (U'<-\Delta'_{-,\min}). O argumento inverso é análogo. As duas desigualdades de A trocam de lado e continuam simultaneamente necessárias. A saída U, definida como negação das outras três, também é preservada. □

A transformação negativa não é uma simples troca de unidade sem mudança de orientação: exige trocar os papéis de (Delta_+) e (Delta_-).

## 5. Proposição 3 — Deslocamento da origem e contraste

Se o objeto analisado é uma diferença entre duas grandezas (x_1-x_0), uma transformação comum (x'=ax+b) produz:
[
d'=x'_1-x'_0=a(x_1-x_0)=ad.
]

O deslocamento comum (b) cancela no contraste. Assim, a mudança de origem não altera a diferença; o fator (a) altera sua escala e, portanto, deve também converter intervalo e margens. Esta conclusão não vale se os dois valores receberem deslocamentos diferentes, ou se a grandeza analisada não for um contraste.

## 6. Arredondamento, quantização e intervalos conservadores

Arredondar apenas os limites exibidos e depois classificá-los pode alterar uma decisão, especialmente perto de uma fronteira estrita. Por isso, a precisão de apresentação não deve ser confundida com a precisão interna do cálculo.

Se o erro absoluto máximo de representação de cada limite for conhecido e limitado por (arepsilon_L) e (arepsilon_U), use um intervalo ampliado:
[
I_{safe}=[L-arepsilon_L, U+arepsilon_U].
]

Se ambos os limites tiverem erro máximo comum (arepsilongeq0):
[
I_{safe}=[L-arepsilon, U+arepsilon].
]

A classificação conservadora deve ser calculada sobre (I_{safe}), não sobre limites arredondados ao ponto mais próximo sem controle do erro.

**Proposição 4 — Não fortalecimento por expansão do intervalo:** mantendo fixas as margens positivas, se (I\subseteq I_{safe}), qualquer P+ robusto, P− robusto ou A robusto que sobreviva à classificação de (I_{safe}) também vale para o intervalo original (I). O inverso não é garantido: a expansão pode transformar uma classificação P ou A em U.

**Demonstração:** para P+, o limite inferior do intervalo ampliado não é maior que o original; para P−, o limite superior ampliado não é menor que o original. Para A, o intervalo ampliado contém o original, logo sua inclusão estrita na região de equivalência é condição mais exigente. Portanto, a expansão pode remover uma conclusão, mas não criar uma conclusão P/A que não estivesse sustentada pelo intervalo menor. □

Esta proposição pressupõe margens fixas e expansão correta do intervalo. Se a própria margem também tiver erro numérico, ela precisa de tratamento conservador separado, ampliando a faixa admissível de margens.

## 7. Exemplo ilustrativo de fronteira

Considere (I=[1.004,1.006]) e (Delta_{+,\max}=1.005). Sem considerar erro numérico, P+ robusto não é satisfeito porque (1.004\not>1.005).

Se, em outro exemplo, (I=[1.006,1.008]), P+ seria satisfeito para essa margem fixa. Porém, se o limite inferior tiver erro máximo de representação (arepsilon_L=0.002), o limite seguro passa a (1.004), e P+ deixa de ser garantido.

Os valores são inteiramente ilustrativos; não são medições, margens recomendadas nem resultados empíricos.

## 8. Protocolo de implementação

Uma implementação futura deve:

1. armazenar valores internos com precisão suficiente e preservar a unidade;
2. registrar a transformação de unidade e seu fator;
3. converter contraste, intervalo e ambas as margens de forma coerente;
4. ordenar novamente os limites quando o fator for negativo;
5. trocar os papéis das margens em inversões de orientação;
6. registrar a precisão, o modo de arredondamento e o limite de erro;
7. ampliar o intervalo de forma conservadora quando houver erro limitado conhecido;
8. manter os valores não arredondados para a decisão sempre que disponíveis;
9. tratar igualdade de fronteira com a regra estrita já estabelecida;
10. distinguir erro numérico limitado de incerteza estatística ou substantiva.

Não se deve usar uma tolerância numérica arbitrária para alterar silenciosamente as desigualdades matemáticas. Qualquer tolerância de software precisa ser especificada, justificada e testada.

## 9. Testes propostos

- **INV1 — Unidade positiva:** gerar casos P+, P−, A e U; converter contraste, intervalo e margens por fatores positivos e confirmar a mesma saída.
- **INV2 — Conversão decimal:** repetir INV1 com fatores como 0,01, 100 e conversões fracionárias representáveis.
- **INV3 — Inversão de sinal:** aplicar fator negativo, ordenar o intervalo e trocar as margens; confirmar P+↔P− e preservação de A/U.
- **INV4 — Deslocamento comum:** transformar os dois níveis por (ax+b) e confirmar que o contraste não depende de (b).
- **INV5 — Deslocamentos distintos:** confirmar que deslocamentos diferentes não são tratados como cancelamento comum.
- **INV6 — Fronteiras estritas:** testar igualdade exata em cada limite e confirmar que não há classificação indevida por arredondamento de exibição.
- **INV7 — Expansão conservadora:** comparar (I) e (I_{safe}); confirmar que a expansão não cria P ou A.
- **INV8 — Precisão de representação:** comparar cálculo de precisão plena com valores quantizados e erro máximo documentado.
- **INV9 — Margens incertas:** ampliar as faixas admissíveis das margens conforme um limite de erro conhecido e verificar que a decisão não se torna artificialmente mais forte.
- **INV10 — Propriedade de ida e volta:** converter para outra unidade e retornar à unidade original; quantificar qualquer discrepância de representação e garantir que ela seja tratada pelo intervalo seguro.

**Estado:** INV1–INV10 são testes propostos. Nenhum teste de software foi executado neste caderno.

## 10. Limitações e condições de validade

- As demonstrações são algébricas e condicionais às definições e transformações descritas.
- Invariância de unidade não prova validade estatística do intervalo nem adequação substantiva das margens.
- Arredondamento conservador exige um limite de erro conhecido; não se deve inventar (arepsilon).
- A expansão do intervalo pode aumentar indeterminação. Isso é uma proteção contra conclusões não sustentadas, não um defeito lógico.
- A aritmética de ponto flutuante pode exigir técnicas específicas de arredondamento dirigido; o caderno ainda não escolhe linguagem, biblioteca ou padrão numérico.
- Não foram executados testes, benchmarks, simulações ou aplicações a dados reais.
- Não houve revisão bibliográfica sistemática.
- O caderno não valida empiricamente a Linha/Curva da Infinitude nem reivindica ineditismo das propriedades matemáticas convencionais aqui usadas.

## 11. Glossário

- (I): intervalo inferencial fechado.
- (L): limite inferior de (I).
- (U): limite superior de (I), não confundir com o estado U.
- (I_{safe}): intervalo ampliado para cobrir erro limitado de representação.
- (L',U'): limites após transformação.
- (a): fator de escala ou conversão de unidade, diferente de zero.
- (b): deslocamento comum da origem.
- (|a|): valor absoluto do fator de conversão.
- (d): contraste original.
- (d'): contraste transformado.
- (Delta_+), (Delta_-): margens de relevância positiva e negativa.
- (mathcal D_+), (mathcal D_-): faixas admissíveis das margens.
- (arepsilon_L,arepsilon_U): limites conhecidos do erro de representação dos limites inferior e superior.
- (arepsilon): limite comum de erro, quando aplicável.
- P+, P−: diferença relevante positiva e negativa.
- A: equivalência prática.
- U: indeterminação.
- INV1–INV10: identificadores dos testes propostos.
- (subseteq): inclusão de conjuntos, permitindo igualdade.
- (iff): equivalência lógica “se e somente se”.
- (land): operador lógico “e”.
- (
eg): negação lógica.

## 12. Estado e continuidade

**Formalizado:** invariância da classificação sob conversão positiva coerente; troca P+/P− sob inversão de orientação e troca das margens; cancelamento de deslocamento comum em contrastes; regra conservadora para erro limitado de representação; demonstração condicional de que ampliar o intervalo não cria classificação P/A mais forte.

**Não realizado:** testes INV1–INV10, testes de software, simulações, benchmark de ponto flutuante, aplicação a dados reais ou revisão bibliográfica sistemática.

**Próxima etapa:** quando o ambiente de execução estiver disponível, implementar testes determinísticos com casos de fronteira, conversões de unidade, inversão de sinal, arredondamento dirigido e verificação de ida e volta. Em seguida, comparar a implementação com uma referência de aritmética exata/racional nos casos em que isso for viável.

As Fórmulas 001–122 permanecem preservadas. Este caderno não cria fórmula numerada nova e não apresenta suas propriedades como validação empírica.
