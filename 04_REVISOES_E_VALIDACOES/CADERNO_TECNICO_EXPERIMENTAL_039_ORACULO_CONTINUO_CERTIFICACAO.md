# Caderno Técnico Experimental 039 — Oráculo contínuo e certificação de conjuntos admissíveis

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** GPT-6  
**Data:** 18 de dezembro de 2026  
**Status:** formalização matemática condicional e protocolo de certificação; testes computacionais propostos, não executados; sem simulação ou validação empírica.

## 1. Objetivo e continuidade

O Caderno 037 estabeleceu a avaliação universal sobre conjuntos conjuntos dependentes. O Caderno 038 forneceu um oráculo exato por enumeração quando o conjunto admissível é finito.

Este caderno estuda o caso em que o conjunto admissível é contínuo, potencialmente infinito. A meta é estabelecer:
1. condições matemáticas sob as quais a decisão robusta pode ser reduzida a extremos globais;
2. uma distinção entre existência matemática de um extremo e sua certificação numérica;
3. um procedimento conservador por subdivisão e limites certificados;
4. uma política explícita para casos não certificados.

O caderno não supõe que uma grade finita represente exatamente um domínio contínuo. Amostrar pontos pode encontrar contraexemplos, mas não prova por si só que todos os pontos restantes satisfazem uma desigualdade.

Nenhuma fórmula numerada da Linha/Curva da Infinitude é criada, alterada ou renumerada. Fórmulas 001–122 permanecem preservadas.

## 2. Domínio contínuo e funções de decisão

Seja \(\Omega\) um conjunto não vazio de configurações admissíveis:
\[
\omega=(L,H,\Delta_+,\Delta_-)\in\Omega,
\]
com:
\[
L\leq H,\qquad \Delta_+>0,\qquad \Delta_->0.
\]

Definam-se quatro funções:
\[
g_+(\omega)=L-\Delta_+,
\]
\[
g_-(\omega)=H+\Delta_-,
\]
\[
a_1(\omega)=L+\Delta_-,
\]
\[
a_2(\omega)=H-\Delta_+.
\]

A classificação local equivale a:
\[
P_+ \iff g_+(\omega)>0,
\]
\[
P_- \iff g_-(\omega)<0,
\]
\[
A \iff a_1(\omega)>0\ \land\ a_2(\omega)<0,
\]
\[
U \iff \text{nenhuma das três condições anteriores}.
\]

Essa reescrita organiza as desigualdades sem alterar a regra local dos Cadernos 031–038.

## 3. Teorema de certificação por extremos em domínio compacto

**Hipóteses:**
- \(\Omega\) é não vazio e compacto;
- as funções \(g_+,g_-,a_1,a_2\) são contínuas em \(\Omega\);
- todas as configurações de \(\Omega\) satisfazem as condições de domínio.

Pelo teorema de Weierstrass, cada função contínua atinge seus extremos globais em \(\Omega\).

Assim, a classificação robusta é:

\[
P_+^{rob}\iff \min_{\omega\in\Omega}g_+(\omega)>0,
\]

\[
P_-^{rob}\iff \max_{\omega\in\Omega}g_-(\omega)<0,
\]

\[
A^{rob}\iff
\min_{\omega\in\Omega}a_1(\omega)>0
\ \land\
\max_{\omega\in\Omega}a_2(\omega)<0,
\]

\[
U^{rob}\iff
\neg P_+^{rob}\land\neg P_-^{rob}\land\neg A^{rob}.
\]

### Demonstração

Como \(\Omega\) é compacto e as funções são contínuas, cada mínimo e máximo acima existe e é atingido.

Para P+, a condição local deve valer para todo \(\omega\), isto é, \(g_+(\omega)>0\) para todo \(\omega\in\Omega\). Como o mínimo é atingido, isso equivale a \(\min_\Omega g_+>0\).

Para P−, a condição local é \(g_-(\omega)<0\) para todo \(\omega\). Como o máximo é atingido, isso equivale a \(\max_\Omega g_-<0\).

Para A, ambas as desigualdades devem valer para todo ponto. Pela mesma propriedade de atingimento dos extremos, isso equivale às duas condições de mínimo e máximo indicadas.

Se nenhuma dessas três condições universais vale, a saída robusta residual é U. \(\square\)

**Limite do teorema:** compactação e continuidade são hipóteses relevantes, não detalhes dispensáveis. Sem elas, substituir uma condição universal estrita por um extremo estrito pode falhar.

## 4. Contraexemplo: por que domínio não compacto exige cuidado

Considere \(\Omega=(0,1]\) e \(g(x)=x\). Para todo \(x\in\Omega\), \(g(x)>0\). Entretanto:
\[
\inf_{x\in\Omega}g(x)=0,
\]
e o ínfimo não é atingido.

Portanto, a condição \(\inf g>0\) não é necessária para a positividade estrita universal em domínios não compactos.

Em domínios gerais, a formulação exata continua sendo:
\[
\forall\omega\in\Omega,\quad g_+(\omega)>0,
\]
e analogamente para as demais desigualdades. Um ínfimo positivo é um certificado suficiente, mas pode ser conservador se o ínfimo não for atingido.

Não se deve declarar P/A falso apenas porque um ínfimo é zero, sem verificar se existe ponto admissível que atinge zero ou viola a condição.

## 5. Conjuntos compactos dependentes e preservação das correlações

O domínio pode ser definido por restrições conjuntas:
\[
\Omega=\{\omega\in B:\ h_k(\omega)\leq0,\ k=1,\ldots,r;\ q_l(\omega)=0,\ l=1,\ldots,s\},
\]
onde \(B\) é um domínio de busca e \(h_k,q_l\) descrevem as restrições.

A avaliação dos extremos deve ocorrer sobre \(\Omega\), não sobre um retângulo obtido combinando independentemente as projeções de L, H, \(\Delta_+\) e \(\Delta_-\).

Se a otimização descartar as dependências, poderá produzir limites excessivamente conservadores. Se ignorar restrições sem registrar isso, poderá também avaliar pontos impossíveis como se fossem admissíveis.

A descrição de \(\Omega\), suas restrições e a prova de não vacuidade são parte do resultado, não metadados opcionais.

## 6. Certificação numérica por limites externos

Em aplicações, o extremo global exato pode não estar disponível. Uma alternativa é obter limites certificados.

Para uma função contínua \(f\), suponha que um procedimento forneça:
\[
\underline m_f\leq \min_{\omega\in\Omega}f(\omega)
\]
e
\[
\max_{\omega\in\Omega}f(\omega)\leq\overline M_f.
\]

Esses limites são externos: devem conter o extremo verdadeiro, inclusive os erros de arredondamento e de avaliação.

Então:
- se \(\underline m_{g_+}>0\), P+ está certificado;
- se \(\overline M_{g_-}<0\), P− está certificado;
- se \(\underline m_{a_1}>0\) e \(\overline M_{a_2}<0\), A está certificada.

Se um certificado não satisfizer a desigualdade estrita, a conclusão correta é **não certificado por esse procedimento**. Isso não prova automaticamente que a classe seja falsa. Pode ser necessário refinar o domínio, melhorar os limites ou obter um contraexemplo admissível.

Um ponto admissível com \(g_+\leq0\), por exemplo, refuta P+ robusto. Já um limite externo que cruza zero apenas deixa a prova inconclusiva.

## 7. Subdivisão do domínio e branch-and-bound

Quando \(\Omega\) admite uma representação computável, pode-se subdividir uma região que o contenha em caixas ou subconjuntos \(B_i\). Cada região deve ser tratada de uma destas maneiras:

1. **Excluída:** prova certificada de que \(B_i\cap\Omega=\varnothing\).
2. **Coberta e limitada:** contém configurações admissíveis e recebe limites externos válidos para as funções.
3. **Refinada:** subdividida em regiões menores para estreitar os limites.
4. **Não resolvida:** permanece sem certificado após o orçamento de cálculo definido.

A união das regiões cobertas, excluídas e não resolvidas deve preservar uma cobertura verificável de \(\Omega\). Não se pode descartar uma região apenas porque ela parece improvável.

Um algoritmo de branch-and-bound pode manter limites globais agregando os limites de todas as regiões não excluídas. A certificação só é válida se os limites locais forem matematicamente garantidos e se a cobertura do domínio estiver comprovada.

### Regra conservadora de parada

O procedimento termina quando:
- uma desigualdade robusta é certificada;
- um contraexemplo admissível refuta a conclusão candidata;
- ou o orçamento é esgotado.

No terceiro caso, registrar **U — não certificado**, com motivo técnico: limite amplo, região não resolvida, restrição não decidida, precisão insuficiente ou orçamento esgotado.

“Não certificado” é um estado do processo de prova; não deve ser confundido com demonstração de que a propriedade matemática é falsa.

## 8. Perfil contínuo das classes

No domínio contínuo, definam-se regiões:
\[
\Omega_{P_+}=\{\omega\in\Omega:g_+(\omega)>0\},
\]
\[
\Omega_{P_-}=\{\omega\in\Omega:g_-(\omega)<0\},
\]
\[
\Omega_A=\{\omega\in\Omega:a_1(\omega)>0,\ a_2(\omega)<0\},
\]
\[
\Omega_U=\Omega\setminus
(\Omega_{P_+}\cup\Omega_{P_-}\cup\Omega_A).
\]

Sob as condições válidas, essas regiões formam uma partição de \(\Omega\).

A descrição do perfil pode informar:
- quais regiões são comprovadamente não vazias;
- quais regiões são comprovadamente vazias;
- quais permanecem sem decisão;
- fronteiras e superfícies de transição;
- componentes conexas, quando forem demonstráveis;
- medidas ou volumes, apenas quando houver medida definida e cálculo justificado.

Não existe uma “percentagem de configurações” canônica para um contínuo sem medida especificada. Uma medida de Lebesgue, distribuição probabilística ou medida de engenharia representa uma escolha adicional que deve ser justificada.

Mesmo quando uma região tem medida zero, ela pode conter pontos admissíveis relevantes para uma afirmação universal. Portanto, medida quase total não substitui robustez universal.

## 9. Exemplos analíticos

### 9.1 P+ robusto em domínio compacto

Considere \(t\in[0,1]\) e:
\[
L(t)=2+t,\quad H(t)=3+t,\quad
\Delta_+(t)=1,\quad\Delta_-(t)=1.
\]

Então:
\[
g_+(t)=1+t,\quad \min g_+=1>0.
\]
Logo P+ é robusto em todo o domínio.

### 9.2 P+ verdadeiro em domínio não compacto, sem ínfimo positivo

Considere \(t\in(0,1]\), \(L(t)=1+t\) e \(\Delta_+(t)=1\). Então:
\[
g_+(t)=t>0\quad\forall t\in(0,1],
\]
mas \(\inf g_+=0\). O critério de ínfimo estritamente positivo não é necessário sem compactação.

### 9.3 U robusto por mistura de classes

Considere \(\Omega=[0,1]\), com:
\[
L(t)=1+2t,\quad H(t)=2+2t,\quad
\Delta_+(t)=1,\quad\Delta_-(t)=1.
\]

Para todo t, \(g_+(t)=2t\). Em t=0, a desigualdade estrita de P+ falha; para t>0, P+ vale. O ponto t=0 é admissível e não satisfaz P+, P− ou A, portanto é U local. A conclusão robusta é U, embora P+ valha em quase todo o intervalo em relação à medida usual de comprimento.

Esse exemplo mostra que uma conclusão quase em toda parte não é uma conclusão universal.

## 10. Testes propostos

- **CONT1 — Compactação:** verificar se as hipóteses de domínio compacto estão documentadas e justificadas.
- **CONT2 — Continuidade:** verificar continuidade das quatro funções de decisão no domínio.
- **CONT3 — Extremos atingidos:** em exemplos compactos, comparar a regra universal com os extremos globais.
- **CONT4 — Não compacto:** reproduzir o exemplo \(g(x)=x\) em \((0,1]\), confirmando positividade universal com ínfimo zero.
- **CONT5 — Dependência:** comparar otimização sobre o conjunto conjunto e sobre o retângulo das projeções, identificando conservadorismo.
- **CONT6 — Limites externos:** verificar que os limites certificados realmente contêm os extremos conhecidos em casos analíticos.
- **CONT7 — Fronteira estrita:** testar casos em que o extremo é exatamente zero; não certificar P/A.
- **CONT8 — Contraexemplo:** confirmar que um ponto admissível que viola uma desigualdade refuta a classe robusta correspondente.
- **CONT9 — Cobertura:** verificar que a subdivisão cobre todo o domínio admissível e que regiões excluídas têm prova de exclusão.
- **CONT10 — Orçamento:** garantir que o esgotamento do orçamento gera “não certificado”, nunca prova automática de falsidade.
- **CONT11 — Medida:** impedir interpretação probabilística de volumes/frações sem medida definida.
- **CONT12 — Convergência:** avaliar se refinamentos sucessivos estreitam os limites em exemplos onde a regularidade matemática garante essa propriedade.

**Estado:** CONT1–CONT12 propostos, não executados.

## 11. Relação com os Cadernos 037–038

- **037:** define a avaliação universal em conjuntos conjuntos dependentes, sem presumir independência.
- **038:** oferece enumeração exata para conjuntos finitos e perfil de contagens.
- **039:** estende a análise a domínios contínuos; prova equivalência com extremos globais sob compactação e continuidade; apresenta certificação por limites externos e subdivisão.

O Caderno 039 não substitui o oráculo finito. Em conjuntos finitos, a enumeração pode ser mais simples e exata. Em domínios contínuos, a certificação depende de hipóteses e algoritmos adequados.

## 12. Limitações e estado de validação

**Formalizado:** funções de decisão; teorema condicional para domínios compactos; contraexemplo não compacto; distinção entre extremos exatos e limites certificados; protocolo de subdivisão; perfil contínuo; exemplos analíticos.

**Não realizado:** implementação, execução de CONT1–CONT12, otimização numérica, aritmética intervalar, branch-and-bound real, benchmark, simulação, aplicação a dados reais ou revisão bibliográfica sistemática.

Os exemplos são construções analíticas. O documento não reivindica desempenho computacional, certificação numérica já obtida ou validação empírica da Linha/Curva da Infinitude.

Fórmulas 001–122 permanecem intactas. Nenhuma fórmula numerada foi criada.

## 13. Glossário

- \(\Omega\): conjunto não vazio de configurações admissíveis.
- \(\omega\): configuração individual.
- \(L,H\): limites inferior e superior do intervalo.
- \(\Delta_+,\Delta_-\): margens positiva e negativa, ambas positivas; \(\Delta_-\) representa a magnitude da margem negativa.
- \(g_+\): função \(L-\Delta_+\), usada na condição P+.
- \(g_-\): função \(H+\Delta_-\), usada na condição P−.
- \(a_1\): função \(L+\Delta_-\), primeira condição de A.
- \(a_2\): função \(H-\Delta_+\), segunda condição de A.
- \(\min_\Omega f\): mínimo global de f em Ω, quando existe.
- \(\max_\Omega f\): máximo global de f em Ω, quando existe.
- \(\inf_\Omega f\): ínfimo de f, que pode não ser atingido.
- \(\sup_\Omega f\): supremo de f, que pode não ser atingido.
- \(\forall\): quantificador “para todo”.
- \(\varnothing\): conjunto vazio.
- \(B\): domínio de busca que contém o conjunto admissível.
- \(h_k,q_l\): funções que expressam restrições de desigualdade e igualdade.
- \(\underline m_f,\overline M_f\): limites externos certificados para mínimo e máximo.
- \(B_i\): região ou caixa na subdivisão do domínio.
- \(O(N)\): complexidade linear, usada no Caderno 038 para enumeração finita; não é automaticamente o custo do método contínuo.
- P+, P−, A, U: classes locais e, com o sobrescrito rob, conclusões robustas.
- CONT1–CONT12: testes propostos para a extensão contínua.

## 14. Próxima etapa

A etapa seguinte deverá especificar métodos concretos de limites certificados para famílias de funções e domínios restritos, começando por casos unidimensionais e poliedrais de baixa dimensão. A comparação deverá incluir solução analítica, limites intervalares e subdivisão, com exemplos em que cada método consegue ou não certificar a mesma conclusão.

Até que os procedimentos sejam implementados e testados, os métodos permanecem especificações matemáticas, não ferramentas computacionais validadas.

**Integridade histórica:** Cadernos 001–038 e Fórmulas 001–122 preservados. Nenhum registro anterior foi substituído ou renumerado.
