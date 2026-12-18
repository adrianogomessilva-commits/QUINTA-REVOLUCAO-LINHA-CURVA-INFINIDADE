# Caderno Técnico Experimental 038 — Oráculo finito e perfil das configurações admissíveis

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** especificação matemática e exemplos analíticos finitos; testes computacionais propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo e continuidade

O Caderno 037 estabeleceu que, quando limites e margens possuem dependências, a avaliação universal sobre o conjunto conjunto admissível é a referência exata. O uso isolado dos extremos das projeções pode ser conservador, pois combina extremos que talvez nunca ocorram juntos.

Este caderno transforma essa observação em um oráculo finito de referência. Para um conjunto finito explicitamente enumerado, a decisão é obtida avaliando cada configuração admissível, sem introduzir combinações que não pertencem ao conjunto.

Também separa duas perguntas:
1. **Conclusão robusta:** uma mesma classe vale em todas as configurações admissíveis?
2. **Perfil de configurações:** como as configurações individuais se distribuem entre P+, P−, A e U?

Essa distinção evita que a saída global U esconda se todas as configurações individuais são U ou se há uma mistura de resultados diferentes.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada, alterada ou renumerada. Fórmulas 001–122 permanecem preservadas.

## 2. Domínio de cada configuração

Seja uma configuração admissível:
\[
\omega_j=(L_j,H_j,\Delta_{+,j},\Delta_{-,j}),
\]
em que:
- \(L_j\) é o limite inferior;
- \(H_j\) é o limite superior;
- \(\Delta_{+,j}>0\) é a margem positiva;
- \(\Delta_{-,j}>0\) é a magnitude da margem negativa.

O domínio exige:
\[
L_j\leq H_j,\qquad \Delta_{+,j}>0,\qquad \Delta_{-,j}>0.
\]

Seja o conjunto finito não vazio:
\[
\Omega_N=\{\omega_1,\ldots,\omega_N\},\qquad N\geq1.
\]

Cada elemento deve representar uma configuração admissível segundo critérios documentados. Não se devem acrescentar combinações cartesianas artificiais quando houver dependências entre limites e margens.

## 3. Classificador local de referência

Para cada \(\omega_j\), aplicar exatamente as condições locais:

\[
c(\omega_j)=
\begin{cases}
P_+, & L_j>\Delta_{+,j},\\
P_-, & H_j<-\Delta_{-,j},\\
A, & L_j>-\Delta_{-,j}\ \land\ H_j<\Delta_{+,j},\\
U, & \text{caso contrário}.
\end{cases}
\]

A ordem escrita não altera a regra, pois, sob as condições de domínio, P+, P− e A são mutuamente exclusivas. U é o caso residual.

As desigualdades são estritas. Igualdade com uma margem não satisfaz a respectiva condição de P ou A.

## 4. Oráculo finito — decisão universal exata

Definam-se os conjuntos de índices:

\[
J_+=\{j:c(\omega_j)=P_+\},\quad
J_-=\{j:c(\omega_j)=P_-\},
\]
\[
J_A=\{j:c(\omega_j)=A\},\quad
J_U=\{j:c(\omega_j)=U\}.
\]

A saída robusta é:

\[
C_{rob}(\Omega_N)=
\begin{cases}
P_+, & |J_+|=N,\\
P_-, & |J_-|=N,\\
A, & |J_A|=N,\\
U, & \text{caso contrário}.
\end{cases}
\]

Como cada configuração válida recebe exatamente uma classe local, os quatro conjuntos de índices formam uma partição de \(\{1,\ldots,N\}\). Portanto:

\[
|J_+|+|J_-|+|J_A|+|J_U|=N.
\]

**Interpretação essencial:** U robusto significa que nenhuma conclusão P+, P− ou A vale em todas as configurações. Não significa necessariamente que todas as configurações individuais foram classificadas como U. Essa informação adicional é preservada pelo perfil da seção seguinte.

## 5. Perfil finito das configurações

Defina-se o vetor de contagens:

\[
\mathbf n(\Omega_N)=(n_+,n_-,n_A,n_U),
\]
com
\[
n_+=|J_+|,\quad n_-=|J_-|,\quad
n_A=|J_A|,\quad n_U=|J_U|.
\]

O vetor satisfaz:
\[
n_++n_-+n_A+n_U=N.
\]

Quando for útil descrever apenas a composição do conjunto enumerado, pode-se usar:

\[
\mathbf f(\Omega_N)=
\frac{1}{N}(n_+,n_-,n_A,n_U).
\]

As componentes de \(\mathbf f\) somam 1. Elas são **frações de configurações enumeradas**, não probabilidades de ocorrência, frequências populacionais ou graus de confiança, salvo se um desenho amostral/probabilístico justificável estabelecer essa interpretação.

Se cada configuração receber um peso não negativo \(w_j\), com \(\sum_{j=1}^Nw_j>0\), podem ser calculadas frações ponderadas por classe. Os pesos precisam ter interpretação e origem documentadas; não devem ser inventados para produzir uma conclusão desejada.

## 6. Propriedades demonstráveis

### 6.1 Exatidão do oráculo finito

Para um conjunto finito explicitamente enumerado, a regra universal é equivalente a verificar se todos os elementos pertencem à mesma classe local.

**Demonstração:** por definição, \(J_+\) contém exatamente os índices classificados localmente como P+. Logo, \(|J_+|=N\) se e somente se todos os elementos de \(\Omega_N\) são P+. O mesmo argumento vale para P− e A. Se nenhuma dessas igualdades vale, nenhuma conclusão P/A é universal e a saída robusta é U. \(\square\)

### 6.2 Exclusividade e exaustividade

A partição local implica que não há sobreposição entre \(J_+,J_-,J_A,J_U\) e que sua união contém todos os índices. Como \(N\geq1\), no máximo uma classe pode conter todos os índices. A definição atribui uma saída em todos os casos. Portanto, a saída robusta é única e exaustiva.

### 6.3 Monotonicidade por inclusão

Se \(\Omega_1\subseteq\Omega_2\) e uma classe P+, P− ou A vale em todas as configurações de \(\Omega_2\), ela também vale em todas as configurações de \(\Omega_1\), desde que \(\Omega_1\) seja não vazio.

Isso decorre diretamente da quantificação universal. Remover configurações não pode invalidar uma afirmação que valia em todas; adicionar configurações pode invalidá-la.

### 6.4 Complexidade de enumeração

Se cada configuração for avaliada uma vez e cada avaliação usar número fixo de comparações, o custo do oráculo é linear no número de configurações: \(O(N)\). O armazenamento pode ser reduzido a quatro contadores, além dos dados de entrada, se não for necessário guardar o resultado individual de cada configuração.

Essa análise é de complexidade do procedimento especificado, não uma medição de desempenho de implementação.

## 7. Contraexemplo analítico 1 — projeções conservadoras para P+

Considere o conjunto finito:

\[
\omega_1=(2,3,1,1),\qquad
\omega_2=(100,101,99,1).
\]

Em \(\omega_1\), \(2>1\), logo a classe local é P+. Em \(\omega_2\), \(100>99\), também P+. Portanto:

\[
\mathbf n=(2,0,0,0),\qquad C_{rob}=P_+.
\]

Mas os extremos das projeções são \(L_{min}=2\) e \(\Delta_{+,max}=99\). O teste retangular exigiria \(2>99\), que é falso.

O par extremo \((L=2,\Delta_+=99)\) não pertence a \(\Omega_N\). A regra por projeções perde a dependência entre os valores e é conservadora neste exemplo; o oráculo finito preserva a conclusão universal exata.

## 8. Contraexemplo analítico 2 — projeções conservadoras para A

Considere:

\[
\omega_1=(-2,0,1,3),\qquad
\omega_2=(0,2,3,1).
\]

Na primeira configuração:
\[
-2>-3\quad\land\quad0<1,
\]
logo a classe é A.

Na segunda:
\[
0>-1\quad\land\quad2<3,
\]
logo também é A.

Assim:
\[
\mathbf n=(0,0,2,0),\qquad C_{rob}=A.
\]

Pelas projeções, porém, \(L_{min}=-2\), \(\Delta_{-,min}=1\), \(H_{max}=2\) e \(\Delta_{+,min}=1\). As condições retangulares exigiriam simultaneamente \(-2>-1\) e \(2<1\), ambas falsas.

As combinações cruzadas responsáveis por esses extremos não são configurações admissíveis. A avaliação universal direta mantém A corretamente.

## 9. Exemplo de U robusto com perfil informativo

Considere três configurações válidas:

\[
\omega_1=(3,4,2,1)\quad(P_+),
\]
\[
\omega_2=(-4,-3,1,2)\quad(P_-),
\]
\[
\omega_3=(-0.5,0.5,1,1)\quad(A).
\]

O perfil é:
\[
\mathbf n=(1,1,1,0),\qquad
\mathbf f=(1/3,1/3,1/3,0).
\]

Nenhuma classe P+, P− ou A vale em todas as configurações. Portanto, \(C_{rob}=U\), embora nenhuma configuração individual seja U.

Esse exemplo mostra por que a saída robusta deve ser acompanhada do perfil. A etiqueta global U não descreve, sozinha, a heterogeneidade do conjunto.

## 10. Algoritmo de referência em pseudocódigo

\`\`\`text
entrada: conjunto finito não vazio Ω

inicializar n_plus = 0
inicializar n_minus = 0
inicializar n_A = 0
inicializar n_U = 0

para cada configuração (L, H, delta_plus, delta_minus) em Ω:
    validar L <= H
    validar delta_plus > 0 e delta_minus > 0

    se L > delta_plus:
        classe = P+
        n_plus += 1
    senão se H < -delta_minus:
        classe = P-
        n_minus += 1
    senão se L > -delta_minus e H < delta_plus:
        classe = A
        n_A += 1
    senão:
        classe = U
        n_U += 1

N = tamanho(Ω)
verificar n_plus + n_minus + n_A + n_U == N

se n_plus == N: robusta = P+
senão se n_minus == N: robusta = P-
senão se n_A == N: robusta = A
senão: robusta = U

retornar robusta e (n_plus, n_minus, n_A, n_U)
\`\`\`

O pseudocódigo especifica o oráculo; não foi executado como programa.

## 11. Testes propostos

- **FIN1 — Domínio:** rejeitar conjunto vazio, intervalo inválido e margens não positivas.
- **FIN2 — Partição:** cada configuração válida recebe exatamente uma classe local.
- **FIN3 — Contagem:** a soma das quatro contagens deve ser N.
- **FIN4 — Robustez:** uma classe P+/P−/A é robusta se e somente se sua contagem é N.
- **FIN5 — Redução determinística:** para N=1, a classe robusta coincide com a classe local.
- **FIN6 — Contraexemplo P+:** reproduzir o exemplo da Seção 7 e obter P+ robusto apesar da falha do teste por projeções.
- **FIN7 — Contraexemplo A:** reproduzir o exemplo da Seção 8 e obter A robusto apesar da falha do teste por projeções.
- **FIN8 — Heterogeneidade:** reproduzir a Seção 9 e obter U robusto com contagens (1,1,1,0).
- **FIN9 — Permutação:** reordenar as configurações não altera a saída nem as contagens.
- **FIN10 — Inclusão:** adicionar configurações ao conjunto não pode criar uma conclusão robusta P/A que não era válida no conjunto maior.
- **FIN11 — Duplicação:** duplicar uma configuração não altera a classe robusta; altera contagens e frações se a multiplicidade for tratada como repetição. A política de duplicatas deve ser explícita.
- **FIN12 — Pesos:** quando pesos positivos forem fornecidos, as frações ponderadas somam 1 e não substituem o critério universal de robustez.

**Estado:** FIN1–FIN12 são testes propostos e não foram executados.

## 12. Protocolo de dados e prevenção de erros

1. Registrar a origem e a justificativa de cada configuração admissível.
2. Distinguir conjunto de cenários, amostra aleatória, grade de sensibilidade e conjunto de incerteza; não são intercambiáveis.
3. Definir se configurações repetidas são duplicatas acidentais, repetições intencionais ou observações com peso.
4. Não interpretar contagens como probabilidades sem desenho probabilístico.
5. Não preencher configurações ausentes com zeros ou valores médios.
6. Não excluir cenários desfavoráveis sem critério prévio e justificativa verificável.
7. Registrar tanto a classe robusta quanto o vetor de contagens.
8. Quando o conjunto for contínuo ou infinito, não alegar exatidão por enumeração finita; será necessário método de otimização, prova de limites ou cobertura certificada.
9. Distinguir falha do algoritmo, falha de entrada, ausência de cobertura e indeterminação matemática.
10. Preservar a trilha de auditoria entre a lista de configurações e o resultado.

## 13. Relação com os Cadernos 031–037

- **031–033:** fornecem a classificação local de três zonas e suas propriedades condicionais.
- **034–036:** desenvolvem margens incertas, assimetria, invariância de unidade/orientação e precisão numérica.
- **037:** estabelece a avaliação universal sobre conjuntos conjuntos dependentes.
- **038:** oferece um oráculo exato por enumeração quando o conjunto admissível é finito e explícito, além de um perfil que mostra a heterogeneidade escondida pela saída robusta U.

O Caderno 038 não substitui o 037. É uma especialização operacional finita e um instrumento de referência para testar aproximações baseadas em projeções.

## 14. Limitações e estado de validação

**Formalizado neste documento:** classificador local, enumeração universal finita, vetor de contagens, frações descritivas, propriedades de partição e monotonicidade, análise de complexidade e dois contraexemplos analíticos de conservadorismo das projeções.

**Não realizado:** execução de FIN1–FIN12, implementação de software, testes automatizados, benchmark, simulação, aplicação a dados reais, comparação de desempenho ou revisão bibliográfica sistemática.

Os exemplos são construções matemáticas artificiais. Não demonstram vantagem empírica geral nem validam a Linha/Curva da Infinitude como teoria científica.

As Fórmulas 001–122 permanecem intactas. Este caderno não cria fórmula numerada.

## 15. Glossário

- \(\omega_j\): j-ésima configuração admissível.
- \(j\): índice de uma configuração.
- \(N\): número de configurações no conjunto finito.
- \(\Omega_N\): conjunto finito não vazio de configurações admissíveis.
- \(L_j\): limite inferior na configuração j.
- \(H_j\): limite superior na configuração j.
- \(\Delta_{+,j}\): margem positiva na configuração j.
- \(\Delta_{-,j}\): magnitude da margem negativa na configuração j.
- \(c(\omega_j)\): classe local atribuída à configuração.
- P+: diferença relevante positiva.
- P−: diferença relevante negativa.
- A: equivalência prática segundo as margens.
- U: indeterminação local ou ausência de conclusão robusta, conforme o contexto; os dois usos devem ser distinguidos.
- \(J_+,J_-,J_A,J_U\): conjuntos de índices de cada classe local.
- \(|J|\): cardinalidade do conjunto J.
- \(\mathbf n\): vetor de contagens por classe.
- \(n_+,n_-,n_A,n_U\): contagens de configurações em cada classe.
- \(\mathbf f\): vetor de frações descritivas não ponderadas.
- \(w_j\): peso não negativo atribuído à configuração j, quando justificado.
- \(\sum\): operador de soma.
- \(\forall\): quantificador “para todo”.
- \(\subseteq\): inclusão de conjuntos.
- \(O(N)\): ordem de crescimento linear do custo de enumeração.
- FIN1–FIN12: identificadores dos testes propostos.

## 16. Próxima etapa

A próxima extensão deverá tratar conjuntos contínuos ou compactos de configurações. A prioridade é identificar condições em que otimização global, limites certificados ou subdivisão do domínio possam reproduzir a avaliação universal sem discretizar de modo enganoso o conjunto. Também será necessário estudar como quantificar a incerteza da própria cobertura do conjunto admissível.

Até essa etapa, o oráculo finito permanece uma especificação matemática e um conjunto de exemplos analíticos, não um programa testado.

**Integridade histórica:** Cadernos 001–037 e Fórmulas 001–122 preservados. Nenhum registro anterior foi substituído ou renumerado.
