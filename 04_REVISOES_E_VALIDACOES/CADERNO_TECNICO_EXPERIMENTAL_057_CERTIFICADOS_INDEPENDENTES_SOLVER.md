# Caderno Técnico Experimental 057
## Certificados matemáticos verificáveis independentemente do solver

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitidade  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 054–056  
**Natureza:** formalização matemática, exemplo racional e especificação de verificador independente  
**Status:** demonstrações algébricas e exemplo racional documentados; implementação e testes automatizados não executados.

---

## 1. Pergunta central

Como permitir que um segundo programa, pesquisador ou auditor confira a validade de um resultado de otimização sem confiar no algoritmo, no código interno ou na declaração de sucesso do solver que o produziu?

A proposta é separar duas funções:

- **Solver/proponente:** procura uma solução e produz um certificado compacto.
- **Verificador independente:** recebe o modelo, os dados e o certificado; confere apenas as condições matemáticas necessárias.

O verificador não precisa repetir a busca pelo ótimo. Precisa verificar as relações que implicam a validade do limite ou da solução.

Um certificado só é tão confiável quanto a correspondência entre o modelo formalizado e o problema pretendido. Verificação matemática não prova que os dados de entrada representem corretamente o mundo.

## 2. Classe de referência: programação linear

Considere o problema primal:

\[
(P)\qquad \min c^{\mathsf T}x
\quad\text{sujeito a}\quad
Ax=b,\quad x\ge0,
\]

e seu dual:

\[
(D)\qquad \max b^{\mathsf T}y
\quad\text{sujeito a}\quad
A^{\mathsf T}y\le c,
\]

em que A, b e c têm dimensões compatíveis; x é o vetor primal; y é o vetor dual; y não tem restrição de sinal porque a restrição primal correspondente é igualdade.

### Teorema — certificado primal-dual

Se forem fornecidos x e y tais que:

\[
Ax=b,\qquad x\ge0,
\]
\[
A^{\mathsf T}y\le c,
\]

então, pela dualidade fraca:

\[
b^{\mathsf T}y\le c^{\mathsf T}x.
\]

Se, além disso,

\[
\boxed{b^{\mathsf T}y=c^{\mathsf T}x,}
\]

os dois valores são iguais ao ótimo primal e dual, desde que o problema esteja formulado na classe indicada. A prova não depende de confiar no solver: basta conferir as igualdades e desigualdades.

Se os objetivos não forem iguais, mas x e y forem viáveis, ainda há um intervalo certificado:

\[
\boxed{b^{\mathsf T}y\le p^*\le c^{\mathsf T}x.}
\]

O gap primal-dual é:

\[
G_{PD}=c^{\mathsf T}x-b^{\mathsf T}y\ge0.
\]

Gap zero certifica otimalidade; gap positivo fornece um intervalo de qualidade, não uma prova de ótimo exato.

## 3. Exemplo racional verificável à mão

Considere:

\[
\min x_1+2x_2
\]
\[
x_1+x_2=1,\qquad x_1,x_2\ge0.
\]

Um certificado primal é:

\[
x=(1,0)^{\mathsf T},\qquad c^{\mathsf T}x=1.
\]

O dual é:

\[
\max y\quad\text{sujeito a}\quad y\le1,\quad y\le2.
\]

Um certificado dual é y=1, com valor bᵀy=1.

O verificador confere:

- Primal: 1+0=1; ambos os componentes são não negativos.
- Dual: 1≤1 e 1≤2.
- Objetivos: 1=1.

Logo, o ótimo é exatamente 1. Todos os dados e operações são racionais e podem ser verificados por aritmética inteira após eliminar denominadores, sem executar novamente o algoritmo de otimização.

Este é um exemplo didático pequeno, não um benchmark nem uma execução de solver.

## 4. Aritmética racional e controle de arredondamento

Para certificados racionais, cada número deve ser representado como fração de inteiros:

\[
r=\frac{n}{d},\qquad n\in\mathbb Z,\ d\in\mathbb Z_{>0}.
\]

A verificação de uma igualdade pode ser reduzida à igualdade inteira após multiplicação cruzada. Uma desigualdade racional pode ser verificada do mesmo modo, cuidando do sinal positivo do denominador.

O verificador deve rejeitar:
- denominador zero;
- denominador negativo não normalizado, se o formato exigir d>0;
- overflow ou truncamento silencioso na implementação;
- números decimais tratados como exatos sem regra de conversão documentada;
- certificado cujo modelo, dimensões ou hash dos dados não correspondam ao problema submetido.

A representação racional evita arredondamento binário nas verificações, mas pode aumentar o tamanho dos inteiros. Desempenho e limites de memória precisam ser medidos em implementação futura.

## 5. Como isso se conecta aos Cadernos 055 e 056

No modelo anterior:

\[
q_p(x)=Ax^2+Dx+C,\qquad p=(A,D,C)^{\mathsf T}\in\mathcal K,
\]

cada consulta local, para x fixo, é uma minimização linear em p. Se o conjunto admissível tiver uma representação de programação linear, cada consulta poderá ser acompanhada por:

1. uma solução primal admissível, que fornece limite superior para aquela minimização;
2. uma solução dual admissível, que fornece limite inferior;
3. os valores dos objetivos primal e dual;
4. o gap primal-dual;
5. os dados e a matriz exatos usados na consulta.

Para a minimização linear de cada termo do oráculo local, o limite inferior certificado deve vir do objetivo dual viável. O limite superior vem de um ponto primal viável avaliado de forma controlada. Não basta anexar o log do solver ou o vetor aproximado sem verificar viabilidade.

Os três termos locais continuam sendo:

\[
v_{i,1}=\min_{p\in\mathcal K}q_p(a_i),\qquad
v_{i,2}=\min_{p\in\mathcal K}q_p(b_i),
\]
\[
v_{i,3}=\min_{p\in\mathcal K}
\left(q_p(m_i)-\frac{Ah_i^2}{4}\right).
\]

Cada consulta precisa de seu próprio certificado ou de um certificado conjunto cuja validade cubra todas as consultas. Os extremos inferiores alimentam o limite local inferior; os extremos superiores não devem ser confundidos com limites inferiores.

## 6. Conjuntos convexos não poliedrais: alcance e limite

O Caderno 055 considera conjuntos convexos compactos que podem ter fronteira curva. A dualidade de programação linear não se aplica automaticamente a qualquer descrição convexa.

Quando o conjunto admite uma representação cônica adequada, pode-se estudar certificados primal-duais cônicos. Para uma forma padrão de minimização cônica, a verificação depende de:
- viabilidade primal;
- viabilidade dual no cone dual correto;
- compatibilidade das dimensões e dos operadores;
- igualdade ou intervalo certificado dos objetivos;
- validade da representação do cone e da aritmética usada.

Em cones não poliedrais, como o cone de segunda ordem, um certificado numérico aproximado não se torna prova exata apenas por satisfazer tolerâncias de solver. Podem ser necessários números algébricos, intervalos rigorosos, decomposições verificáveis ou limites explícitos de erro.

Portanto, este caderno demonstra o mecanismo para programação linear racional e estabelece uma ponte de pesquisa para certificados cônicos. Não afirma que todos os conjuntos convexos do Caderno 055 já possuam um verificador independente implementado.

## 7. Viabilidade e certificados de inviabilidade

Uma solução candidata só fornece limite superior para um problema de minimização se sua viabilidade estiver demonstrada. Resíduos pequenos são indicadores numéricos, não prova automática de satisfação exata das restrições.

A inviabilidade também exige certificado próprio. Para sistemas lineares, o lema de Farkas fornece condições algébricas que podem provar que não existe solução; a convenção de sinais depende da forma escolhida para as restrições e deve ser explicitada no certificado. Não se deve copiar um vetor de Farkas de uma convenção para outra sem transformar e conferir as desigualdades.

Neste caderno, a especificação detalhada do verificador de inviabilidade fica como etapa posterior. Não é apresentada uma implementação nem um teorema para todas as formas possíveis de sistema.

## 8. Formato mínimo de um certificado auditável

Cada pacote de certificação deverá conter:

1. Identificador e versão do modelo.
2. Dados de entrada completos ou referência imutável e hash.
3. Convenção matemática exata das restrições e dos sinais.
4. Dimensões de matrizes e vetores.
5. Candidato primal e candidato dual.
6. Representação numérica declarada: racional, algébrica ou intervalar.
7. Verificações de viabilidade e resíduos, com tolerâncias apenas quando aplicáveis.
8. Valores dos objetivos e gap.
9. Resultado de cada teste independente.
10. Identificação da versão do verificador e trilha de auditoria.

O certificado deve ser autocontido o suficiente para permitir reexecução da verificação sem consultar o solver original. O hash identifica o conteúdo; não prova, sozinho, a correção do conteúdo.

## 9. Regras de decisão

- **CERTIFICADO EXATO:** primal e dual viáveis, conferidos exatamente, com objetivos iguais.
- **CERTIFICADO COM GAP:** primal e dual viáveis, com intervalo válido e gap não negativo; declarar a tolerância efetivamente alcançada.
- **NÃO CERTIFICADO:** falta primal viável, dual viável, correspondência do modelo ou precisão suficiente.
- **REJEITADO:** contradição matemática, dimensões incompatíveis, desigualdade violada, hash divergente ou certificado malformado.

Nunca converter “não certificado” em zero, sucesso ou ótimo. Nunca declarar independência apenas porque o verificador foi escrito por outra pessoa: sua implementação, especificação e cadeia de compilação também precisam ser auditáveis.

## 10. Testes propostos

- VER1: conferir o exemplo racional primal-dual acima.
- VER2: alterar um componente primal e detectar violação de Ax=b.
- VER3: alterar y e detectar violação de Aᵀy≤c.
- VER4: produzir gap primal-dual positivo e verificar o intervalo do ótimo.
- VER5: rejeitar igualdade de objetivos falsa.
- VER6: testar frações negativas, denominadores e normalização.
- VER7: detectar incompatibilidade de dimensões.
- VER8: verificar que certificado ligado a dados diferentes seja rejeitado.
- VER9: comparar verificação racional com uma implementação intervalar independente em casos pequenos.
- VER10: testar limites numéricos extremos e crescimento de inteiros.
- VER11: construir certificado cônico de segunda ordem em uma instância simples, com representação e verificação apropriadas.
- VER12: testar certificados de inviabilidade sob uma convenção de Farkas explicitamente fixada.

**Estado:** VER1–VER12 propostos, não executados. Nenhum solver, programa verificador, teste automatizado, benchmark ou simulação foi executado para este caderno.

## 11. Limitações e riscos

- Um certificado correto para um modelo incorreto continua sendo uma resposta correta ao problema errado.
- Dualidade forte depende das hipóteses da classe de otimização e não deve ser presumida em qualquer formulação.
- Certificados numéricos com tolerâncias não são automaticamente exatos.
- Verificador independente pode conter bugs; deve ser pequeno, especificado, testado e, idealmente, implementado por caminhos independentes.
- Hash garante identificação de bytes, não autenticidade sem cadeia de confiança nem validade matemática.
- Certificados racionais podem crescer muito e tornar a verificação cara.
- Certificados cônicos e não poliedrais exigem tratamento específico do cone e da representação.
- O método não prova superioridade computacional sobre solvers existentes.

## 12. Próxima etapa

O próximo caderno deverá formalizar um **verificador mínimo de certificados racionais**, incluindo:
- esquema de dados canônico;
- aritmética de inteiros e frações;
- validação primal-dual;
- rejeição de entradas malformadas;
- testes positivos e negativos;
- comparação entre duas implementações independentes.

Somente após implementação e testes reproduzíveis será possível relatar desempenho ou confiabilidade operacional.

## 13. Glossário

- P: problema primal de minimização.
- D: problema dual de maximização.
- A: matriz de restrições.
- b: vetor do lado direito das igualdades.
- c: vetor de coeficientes da função objetivo.
- x: vetor de variáveis primais.
- y: vetor de variáveis duais.
- xᵀ, yᵀ: transpostas dos vetores.
- Aᵀ: matriz transposta de A.
- cᵀx: valor do objetivo primal.
- bᵀy: valor do objetivo dual.
- p*: valor ótimo do problema primal, quando existe.
- G_PD: gap primal-dual.
- K: conjunto admissível dos parâmetros nos Cadernos 055–056.
- q_p(x): função quadrática definida pelos parâmetros p e variável x.
- a_i, b_i: extremos da região i; b_i é distinto do vetor b do programa linear pelo contexto.
- m_i: ponto médio da região i.
- h_i: largura da região i.
- v_i,j: ótimo da consulta local j na região i.
- VER1–VER12: identificadores dos testes propostos.
- Farkas: lema de alternativa para sistemas lineares, com convenção de sinais dependente da forma das restrições.

---

**Preservação:** nenhuma fórmula principal numerada foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–056 permanecem preservados.
