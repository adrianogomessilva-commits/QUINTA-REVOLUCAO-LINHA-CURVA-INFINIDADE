# Caderno Técnico Experimental 043
## Relaxações de McCormick e certificação por subdivisão em domínios correlacionados

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Natureza:** desenvolvimento matemático e protocolo de certificação  
**Continuidade:** Cadernos 037–042  
**Status:** formalização analítica; testes propostos, ainda não executados.

---

## 1. Problema investigado

O Caderno 042 demonstrou que a enumeração de pares de vértices resolve o mínimo de uma função bilinear-afim quando o domínio é exatamente um produto cartesiano de dois poliedros compactos. Essa hipótese não pode ser transferida automaticamente a um domínio conjunto com dependências entre as variáveis.

Este caderno constrói uma alternativa conservadora para domínios correlacionados: substituir os produtos bilineares por variáveis auxiliares e impor as desigualdades de McCormick. O resultado é uma relaxação linear externa. Ela pode fornecer um limite inferior rigoroso para um problema de minimização, mas não é, em geral, uma representação exata da superfície bilinear.

A ideia central é separar três resultados:
1. **limite certificado:** a relaxação prova uma desigualdade para todo o domínio;
2. **resultado inconclusivo:** a relaxação é larga demais para decidir;
3. **refutação por testemunha:** um ponto admissível, avaliado na função original, viola a propriedade proposta.

## 2. Domínio correlacionado e função

Considere o conjunto conjunto admissível

\[
\Omega=\{(x,\theta):Ax+B\theta\le d,\ Ex+F\theta=e\},
\]

com limites finitos conhecidos

\[
\ell_i^x\le x_i\le u_i^x,\qquad
\ell_j^\theta\le\theta_j\le u_j^\theta.
\]

A função objetivo é

\[
q(x,\theta)=\beta_0+a^\mathsf Tx+b^\mathsf T\theta+
\sum_{i=1}^{d}\sum_{j=1}^{k}M_{ij}x_i\theta_j.
\]

Hipóteses para as garantias deste caderno:
- \(\Omega\) é não vazio e compacto;
- os limites de caixa contêm todo ponto de \(\Omega\);
- os coeficientes e restrições estão especificados de forma consistente;
- a aritmética usada para certificar os limites é exata ou possui controle rigoroso de arredondamento.

Se \(\Omega\) for vazio, não existe cenário admissível e nenhuma conclusão robusta deve ser emitida sem resolver primeiro o erro de modelagem ou a vacuidade.

## 3. Variáveis auxiliares e relaxação de McCormick

Para cada produto, introduza

\[
z_{ij}=x_i\theta_j.
\]

Defina, para um par genérico \(x_i,\theta_j\), os limites
\(L_x,U_x,L_\theta,U_\theta\). A envoltória de McCormick sobre a caixa é dada por:

\[
z_{ij}\ge L_x\theta_j+L_\theta x_i-L_xL_\theta,
\]

\[
z_{ij}\ge U_x\theta_j+U_\theta x_i-U_xU_\theta,
\]

\[
z_{ij}\le U_x\theta_j+L_\theta x_i-U_xL_\theta,
\]

\[
z_{ij}\le L_x\theta_j+U_\theta x_i-L_xU_\theta.
\]

Na relaxação, substitui-se \(x_i\theta_j\) por \(z_{ij}\) na função:

\[
\widetilde q(x,\theta,z)=
\beta_0+a^\mathsf Tx+b^\mathsf T\theta+
\sum_{i=1}^{d}\sum_{j=1}^{k}M_{ij}z_{ij}.
\]

O programa linear relaxado minimiza \(\widetilde q\), sujeito às restrições de \(\Omega\), aos limites das variáveis e às quatro desigualdades de McCormick para cada produto.

**Por que o limite é seguro:** todo ponto original, com \(z_{ij}=x_i\theta_j\), satisfaz as quatro desigualdades. Logo, o conjunto de pontos originais está contido no conjunto relaxado. Minimizar sobre um conjunto maior não pode produzir valor maior que o mínimo original. Se \(L_{LP}\) é o ótimo da relaxação e \(q^*\) o mínimo verdadeiro,

\[
L_{LP}\le q^*.
\]

Portanto, \(L_{LP}>0\) certifica \(q(x,\theta)>0\) em todo \(\Omega\). Já \(L_{LP}\le0\) **não** prova que exista ponto original com valor não positivo: pode ser apenas folga da relaxação.

Para maximização, a mesma inclusão fornece um limite superior relaxado; a direção da desigualdade deve ser invertida de forma consistente.

## 4. Exemplo correlacionado: a relaxação pode ser inconclusiva

Considere

\[
\Omega=\{(x,\theta):x=\theta,\ -1\le x\le1\},
\qquad q(x,\theta)=x\theta.
\]

No domínio verdadeiro, \(\theta=x\), então \(q=x^2\) e

\[
q^*=0.
\]

Na caixa inicial \([-1,1]\times[-1,1]\), as desigualdades de McCormick permitem \(z=-1\) em \(x=\theta=0\). A relaxação pode, portanto, devolver limite inferior \(-1\), embora o mínimo verdadeiro seja zero. Esse limite é válido, porém inconclusivo para provar não negatividade estrita ou não negatividade exata.

O exemplo mostra por que não se pode confundir a variável auxiliar \(z\) com o produto verdadeiro em todos os pontos da relaxação.

## 5. Subdivisão: refinamento sem perder a cobertura

Divida os intervalos de x e/ou θ em caixas menores. Para cada caixa \(B_t\), forme

\[
\Omega_t=\Omega\cap B_t.
\]

Descarte uma caixa somente quando sua inviabilidade estiver certificada. Em cada caixa não vazia, atualize os limites locais de McCormick e resolva a relaxação linear correspondente, obtendo um limite inferior \(L_t\).

A coleção de caixas ativas deve cobrir todo \(\Omega\). O limite global inferior é

\[
L_{\mathrm{global}}=\min_{t\in\mathcal A}L_t,
\]

onde \(\mathcal A\) contém todas as caixas ainda não descartadas por prova de inviabilidade ou por regra de poda válida.

Uma solução \((x_t,\theta_t)\) da relaxação pode ser usada como ponto candidato porque suas coordenadas x e θ satisfazem as restrições lineares do domínio da caixa. Porém, o valor de referência superior deve ser calculado pela **função original**, isto é, substituindo \(z_{ij}\) por \(x_i\theta_j\), e não usando os valores auxiliares relaxados. O melhor valor admissível assim obtido é um limite superior \(U_{\mathrm{inc}}\) para o mínimo global.

A poda por incumbente é segura quando o limite inferior certificado da caixa não pode melhorar a incumbente. A trilha de auditoria deve registrar a caixa, o certificado de inviabilidade ou o limite inferior, e qualquer ponto original usado como incumbente.

## 6. Garantias e condições de convergência

Em caixas limitadas, a folga das envoltórias bilineares de McCormick diminui à medida que as larguras dos intervalos dos fatores diminuem. Com uma subdivisão cuja maior largura tende a zero, domínio compacto, coeficientes finitos e limites locais válidos, os limites inferiores podem convergir ao mínimo global.

Isso sustenta um método de refinamento progressivo, mas não autoriza prometer término finito em todo caso:
- se o mínimo verdadeiro é estritamente positivo e os limites convergem rigorosamente, refinamentos suficientes podem produzir um limite inferior positivo;
- se o mínimo é exatamente zero, um teste estrito \(q^*>0\) não pode ser certificado;
- se o orçamento de subdivisão termina antes do certificado, o resultado é **não certificado**, não falso;
- tolerâncias numéricas sem controle de erro não constituem prova matemática.

Uma implementação futura deve distinguir “limite numérico aproximado” de “limite rigorosamente certificado”, por exemplo usando aritmética racional ou intervalar com arredondamento externo comprovado.

## 7. Uso na regra P+/P−/A/U

Para cada função de decisão \(q_i\) dos Cadernos 037–040, pode-se construir uma relaxação e buscar um limite global certificado.

- **P+ robusto:** limite inferior certificado de \(q_1\) estritamente positivo.
- **P− robusto:** limite inferior certificado da função correspondente à condição negativa, conforme a convenção de sinais já definida nos cadernos anteriores, estritamente positivo.
- **A robusto:** limites inferiores certificados estritamente positivos para as duas desigualdades que definem A.
- **U:** qualquer caso sem certificado suficiente, incluindo relaxação inconclusiva, caixa não resolvida, precisão insuficiente ou orçamento esgotado.

Não se deve converter a falha do certificado em prova de falsidade. Para refutar uma condição universal, basta apresentar um ponto admissível cuja avaliação rigorosa na função original viole a condição.

## 8. Procedimento auditável

1. Verificar não vacuidade, compactação e consistência de \(\Omega\).
2. Confirmar que os limites iniciais contêm todo o domínio.
3. Criar uma variável auxiliar para cada produto bilinear.
4. Construir todas as desigualdades de McCormick com os limites corretos.
5. Resolver a relaxação e registrar o limite inferior com seu certificado.
6. Avaliar candidatos na função original, sem reutilizar z como se fosse produto exato.
7. Se inconclusivo, selecionar uma caixa e subdividi-la mantendo cobertura.
8. Atualizar os limites locais e resolver os subproblemas.
9. Registrar caixas inviáveis, caixas podadas, caixas ativas e motivo de cada decisão.
10. Encerrar apenas com certificado válido, testemunha de refutação ou estado explicitamente não certificado.

## 9. Testes propostos

- **MCB1 — Inclusão:** verificar que pontos originais satisfazem todas as desigualdades de McCormick.
- **MCB2 — Limite inferior:** comparar o limite LP com o mínimo analítico em instâncias pequenas.
- **MCB3 — Correlação:** reproduzir \(\theta=x\), \(q=x\theta\), e confirmar a folga da caixa inicial.
- **MCB4 — Subdivisão:** dividir em \([-1,0]\) e \([0,1]\) no exemplo e verificar que os limites inferiores locais chegam a zero.
- **MCB5 — Sinal positivo:** testar uma função com mínimo estritamente positivo e verificar certificação após refinamento.
- **MCB6 — Fronteira zero:** impedir certificado estrito positivo quando o mínimo verdadeiro é zero.
- **MCB7 — Ponto testemunha:** confirmar que a refutação usa \(q(x,\theta)\) original.
- **MCB8 — Caixa inviável:** descartar apenas com prova de inviabilidade.
- **MCB9 — Cobertura:** verificar que a união das caixas ativas e das caixas descartadas justificadamente cobre o domínio inicial.
- **MCB10 — Limites locais:** verificar atualização correta das quatro desigualdades após cada subdivisão.
- **MCB11 — Precisão:** comparar aritmética racional com aritmética intervalar certificada.
- **MCB12 — Encerramento:** distinguir certificado, refutação e orçamento esgotado.

**Estado:** MCB1–MCB12 propostos, não executados.

## 10. Comparação com os cadernos anteriores

| Caderno | Ferramenta | Domínio e garantia |
|---|---|---|
| 040 | Programação linear e certificado dual | Objetivo afim em poliedro |
| 041 | Enumeração exata de vértices | Objetivo afim em poliedro racional compacto |
| 042 | Enumeração de pares de vértices | Objetivo bilinear-afim em produto cartesiano poliedral |
| 043 | McCormick + subdivisão | Objetivo bilinear em domínio poliedral correlacionado; limites seguros, exatidão não automática |

O Caderno 043 não substitui o 042. Quando o domínio é produto cartesiano, o oráculo do 042 pode ser mais direto. Quando há dependências cruzadas, a relaxação do 043 é uma alternativa conservadora, cujo grau de precisão depende do refinamento.

## 11. Limitações e riscos

1. A relaxação pode ser fraca em caixas grandes.
2. Muitos produtos bilineares podem gerar um programa linear extenso.
3. A subdivisão pode crescer exponencialmente.
4. Limites de caixa muito largos degradam a qualidade dos certificados.
5. Uma restrição omitida pode invalidar a descrição do domínio.
6. Aritmética de ponto flutuante comum, sem limites de erro, não prova desigualdades estritas.
7. O método não valida a escolha substantiva de parâmetros, margens ou dados.
8. A convergência assintótica não implica número finito uniforme de subdivisões.

## 12. Glossário completo

- \(x\in\mathbb R^d\): vetor de variáveis de estado.
- \(\theta\in\mathbb R^k\): vetor de parâmetros incertos.
- \(d\): dimensão do vetor x; no vetor de restrições, o símbolo d também designa o lado direito, distinguido pelo contexto.
- \(k\): dimensão do vetor θ.
- \(\Omega\): conjunto conjunto admissível de pares (x,θ).
- \(A,B,E,F\): matrizes das restrições lineares.
- \(d,e\): vetores do lado direito das desigualdades e igualdades, respectivamente.
- \(\ell_i^x,u_i^x\): limites inferior e superior da coordenada \(x_i\).
- \(\ell_j^\theta,u_j^\theta\): limites inferior e superior da coordenada \(\theta_j\).
- \(q\): função bilinear-afim original.
- \(\beta_0\): termo constante da função.
- \(a,b\): vetores dos coeficientes lineares de x e θ.
- \(M\): matriz de coeficientes dos termos bilineares.
- \(M_{ij}\): coeficiente do produto \(x_i\theta_j\).
- \(z_{ij}\): variável auxiliar que representa exatamente o produto no modelo original e relaxa esse vínculo na envoltória linear.
- \(L_x,U_x\): limites inferior e superior locais do fator x.
- \(L_\theta,U_\theta\): limites inferior e superior locais do fator θ.
- \(\widetilde q\): objetivo linearizado na variável auxiliar z.
- \(L_{LP}\): ótimo da relaxação linear, limite inferior para o mínimo original.
- \(q^*\): mínimo global verdadeiro da função original em Ω.
- \(B_t\): caixa t da subdivisão.
- \(\Omega_t\): interseção do domínio original com a caixa t.
- \(\mathcal A\): conjunto de caixas ainda ativas.
- \(L_t\): limite inferior certificado para a caixa t.
- \(L_{\mathrm{global}}\): menor limite inferior entre as caixas ativas.
- \(U_{\mathrm{inc}}\): melhor valor admissível conhecido, limite superior para o mínimo.
- \(t\): índice da caixa.
- \(i,j\): índices das coordenadas de x e θ.
- \(\mathsf T\): operador de transposição de matriz/vetor.
- \(\le\): desigualdade componente a componente quando aplicada a vetores.
- \(\min\): operador de minimização.
- \(\operatorname{conv}\): envoltória convexa, quando utilizada na interpretação geométrica.
- P+, P−, A, U: classes de decisão definidas nos cadernos anteriores.
- MCB1–MCB12: identificadores dos testes propostos, ainda não executados.

## 13. Estado de validação e integridade histórica

**Formalizado:** inclusão do conjunto original na relaxação de McCormick; direção segura do limite inferior; diferença entre variável auxiliar e produto verdadeiro; procedimento de subdivisão e critérios conservadores de encerramento.

**Exemplo analítico:** domínio correlacionado \(\theta=x\), \(q=x\theta\), no qual a caixa inicial permite limite relaxado inferior ao mínimo verdadeiro e a subdivisão em torno de zero remove essa folga para o exemplo.

**Não realizado:** implementação, resolução por solver, execução de MCB1–MCB12, benchmark, simulação, aritmética intervalar executada, aplicação a dados reais ou validação empírica.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–042 permanecem preservados. Este documento é um caderno técnico metodológico, não uma alegação de validação científica geral.

## 14. Próxima etapa

A próxima etapa recomendada é transformar o procedimento em uma especificação de oráculo verificável para instâncias pequenas: primeiro provar a cobertura das caixas e a validade dos limites, depois comparar os limites relaxados com mínimos analíticos conhecidos. Só após esses testes será adequado implementar ou ampliar a busca computacional.
