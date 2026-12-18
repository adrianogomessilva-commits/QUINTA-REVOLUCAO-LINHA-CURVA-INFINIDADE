# Fórmulas 119–120 — Relação entre características ao longo das escalas
**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** ChatGPT (GPT-6)  
**Status:** formalização conceitual proposta; ainda não validada empiricamente.

## Continuidade com a Fórmula 118
A Fórmula 118 registra padrões de reaparecimento de duas características, r e s, separadamente, e permite investigar uma relação candidata entre elas. As Fórmulas 119 e 120 deslocam o foco: agora a unidade observada é a **relação entre r e s**, e não apenas a presença individual de cada característica.

Uma relação entre duas características não deve ser presumida só porque ambas aparecem. Ela precisa de definição operacional e evidência própria.

---

## Fórmula 119 — Perfil de presença, ausência e indeterminação de uma relação entre duas características nas escalas

\[
\boldsymbol{\chi}_{r,s}(W;\Sigma,\mathcal M,\mathcal C)=
\left(
\chi_{r,s}(\sigma_1;W,\mathcal M_1,\mathcal C_1),
\ldots,
\chi_{r,s}(\sigma_m;W,\mathcal M_m,\mathcal C_m)
\right)
\]

com a classificação:

\[
\chi_{r,s}(\sigma_i;W,\mathcal M_i,\mathcal C_i)
\in
\{\mathsf P,\mathsf A,\mathsf U,\mathsf{NA}\}.
\]

### Princípio
A fórmula constrói um perfil ordenado que registra como a relação entre as características r e s se apresenta em cada escala observada. A relação pode estar confirmada, ter sido testada e considerada ausente dentro do alcance do protocolo, permanecer desconhecida ou não ser aplicável.

A relação pode ser direcional ou não direcional. Se a direção importar, r→s e s→r devem ser avaliadas separadamente; não se presume simetria.

### Significado de todos os símbolos
- \(\boldsymbol{\chi}_{r,s}\): vetor/perfil de classificação da relação entre as características r e s.
- \(r\) e \(s\): identificadores das duas características investigadas; não são necessariamente números.
- \(W\): janela, domínio ou recorte de observação em que os dados são examinados.
- \(\Sigma\): conjunto de escalas selecionadas para a análise.
- \(\mathcal M\): conjunto/descrição dos métodos de medição ou detecção empregados.
- \(\mathcal C\): conjunto/descrição dos critérios usados para decidir se a relação está confirmada, ausente, desconhecida ou não aplicável.
- \(\chi_{r,s}\): função classificadora da relação entre r e s, usando método e critérios indicados.
- \(\sigma_i\): escala identificada pelo índice i.
- \(\mathcal M_i\): método ou protocolo de medição aplicado na escala i.
- \(\mathcal C_i\): critérios operacionais e limiares aplicados na escala i.
- \(m\): quantidade total de escalas incluídas no perfil.
- \(i\): índice que identifica uma posição/escala na sequência.
- \(\sigma_1,\ldots,\sigma_m\): escalas ordenadas que compõem o perfil.
- \(\ldots\): indica a continuação da sequência entre o primeiro e o último elemento.
- \(\mathsf P\): presença da relação confirmada conforme critérios e evidências do protocolo.
- \(\mathsf A\): ausência da relação confirmada **dentro do alcance e da sensibilidade do protocolo**; não significa ausência absoluta em qualquer contexto.
- \(\mathsf U\): estado desconhecido ou indeterminado, por falta, insuficiência, conflito ou baixa qualidade de dados.
- \(\mathsf{NA}\): não aplicável ao domínio, escala ou pergunta de investigação.
- \(\in\): símbolo de pertencimento; indica que a classificação pertence ao conjunto de estados listados.
- \(\{\ \}\): chaves que delimitam um conjunto.
- \((\ \ )): parênteses que agrupam os argumentos da função.
- \(,\): separa argumentos ou componentes.
- \(;\): separa a característica principal dos parâmetros/contexto da análise; é um separador de notação, não uma operação.
- \(=\): igualdade entre expressões.
- \([\text{índice}]:\) o subscrito identifica qual método, critério ou escala está sendo usado, não uma multiplicação.

### Regra de interpretação
A classificação \(\mathsf A\) só pode ser usada quando o estudo realmente testou a relação com sensibilidade e cobertura adequadas. Se a relação não foi procurada, se o método não consegue detectá-la ou se os dados são insuficientes, o estado adequado é \(\mathsf U\), não \(\mathsf A\). A classificação \(\mathsf{NA}\) exige justificativa explícita.

---

## Fórmula 120 — Identificação do reaparecimento de uma relação e comparação de sua intensidade e configuração

Primeiro, identifica-se o padrão relacional P→A→P:

\[
\begin{aligned}
\mathcal Q_{r,s}(W;\Sigma)=
\{(i,j,k)\mid\;&1\leq i<j<k\leq m,\\
&\chi_{r,s}(\sigma_i;W,\mathcal M_i,\mathcal C_i)=\mathsf P,\\
&\chi_{r,s}(\sigma_j;W,\mathcal M_j,\mathcal C_j)=\mathsf A,\\
&\chi_{r,s}(\sigma_k;W,\mathcal M_k,\mathcal C_k)=\mathsf P
\}.
\end{aligned}
\]

Em cada escala em que a relação foi confirmada, registra-se sua assinatura:

\[
\mathfrak R_{r,s}(\sigma_i)=
\left(q_{r,s}(\sigma_i),\eta_{r,s}(\sigma_i),\theta_{r,s}(\sigma_i)\right).
\]

A comparação entre a primeira e a última presença confirmada é:

\[
\mathbf V_{r,s}^{i,k}=
\left(
\Delta q_{r,s}^{i,k},
\Delta\eta_{r,s}^{i,k},
\Delta\theta_{r,s}^{i,k}
\right),
\]

em que:

\[
\Delta q_{r,s}^{i,k}
=
q_{r,s}(\sigma_k)-q_{r,s}(\sigma_i),
\quad \text{somente quando }\operatorname{Comp}_{q}
(q_{r,s}(\sigma_i),q_{r,s}(\sigma_k);\mathcal C_q)=\mathsf P.
\]
\[
\Delta\eta_{r,s}^{i,k}=
\operatorname{Comp}_{\eta}
(\eta_{r,s}(\sigma_i),\eta_{r,s}(\sigma_k);\mathcal C_{\eta}),
\qquad
\Delta\theta_{r,s}^{i,k}=
\operatorname{Comp}_{\theta}
(\theta_{r,s}(\sigma_i),\theta_{r,s}(\sigma_k);\mathcal C_{\theta}).
\]
Se a comparabilidade de q não for confirmada, a diferença de intensidade fica **indeterminada**; não se atribui zero. As comparações de direção e configuração também devem retornar indeterminado quando seus critérios não permitirem comparação.

O conjunto de episódios e seus perfis comparativos é:

\[
\mathcal T_{r,s}(W;\Sigma)=
\left\{
\left((i,j,k),\mathbf V_{r,s}^{i,k}\right)
\;\middle|\;
(i,j,k)\in\mathcal Q_{r,s}(W;\Sigma)
\right\}.
\]

### Princípio
A fórmula não pergunta apenas se a relação voltou a ser identificada. Ela permite investigar se, após o padrão P→A→P, a relação reapareceu com intensidade semelhante, maior, menor, direção diferente ou configuração estrutural diferente.

### Significado de todos os símbolos
- \(\mathcal Q_{r,s}(W;\Sigma)\): conjunto dos episódios em que a relação entre r e s apresenta o padrão presença–ausência confirmada–presença.
- \(i,j,k\): índices de três escalas ordenadas; i é a primeira presença, j é a ausência intermediária e k é a presença posterior.
- \(1\leq i<j<k\leq m\): condição que exige índices inteiros/posições válidas e ordenadas, com i anterior a j e j anterior a k.
- \(\chi_{r,s}\): classificação do estado da relação, definida na Fórmula 119.
- \(\sigma_i,\sigma_j,\sigma_k\): primeira, intermediária e última escala no episódio.
- \(\mathcal M_i,\mathcal M_j,\mathcal M_k\): métodos empregados nas três escalas.
- \(\mathcal C_i,\mathcal C_j,\mathcal C_k\): critérios aplicados nas três escalas.
- \(\mathsf P\): presença da relação confirmada.
- \(\mathsf A\): ausência confirmada dentro do alcance do protocolo.
- \(\mathfrak R_{r,s}(\sigma_i)\): assinatura descritiva da relação entre r e s na escala i.
- \(q_{r,s}(\sigma_i)\): medida de intensidade/força da relação na escala i. Seu significado depende do campo: por exemplo, tamanho de efeito, peso de ligação ou medida de dependência. A métrica deve ser declarada e não pode ser trocada silenciosamente.
- \(\eta_{r,s}(\sigma_i)\): indicador de direção ou orientação da relação, quando esse conceito fizer sentido no domínio. Pode distinguir direção positiva/negativa, orientação de fluxo ou outra tipologia explicitamente definida.
- \(\theta_{r,s}(\sigma_i)\): descritor de forma, configuração ou estrutura da relação na escala i; deve ter representação definida no protocolo.
- \(\mathbf V_{r,s}^{i,k}\): vetor de comparação entre as assinaturas observadas nas escalas i e k.
- \(\Delta q_{r,s}^{i,k}\): diferença da intensidade entre a última e a primeira presença confirmada.
- \(\operatorname{Comp}_{q}\): procedimento que verifica se duas medidas de intensidade podem ser comparadas.
- \(\operatorname{Comp}_{\eta}\): procedimento que compara a orientação/direção entre duas escalas.
- \(\operatorname{Comp}_{\theta}\): procedimento que compara as configurações/estruturas entre duas escalas.
- \(\mathcal C_q\), \(\mathcal C_{\eta}\), \(\mathcal C_{\theta}\): critérios específicos de comparabilidade para intensidade, orientação e configuração.
- O resultado \(\mathsf P\) na expressão de \(\operatorname{Comp}_{q}\) significa que a comparabilidade foi confirmada; não é a classificação de presença da relação em si.
- \(\Delta\eta_{r,s}^{i,k}\): resultado da comparação da direção/orientação entre as escalas i e k; é uma classificação ou medida definida pelo domínio, não necessariamente uma subtração numérica.
- \(\Delta\theta_{r,s}^{i,k}\): resultado da comparação da configuração estrutural entre as escalas i e k; pode ser distância, diferença categórica ou outra medida previamente especificada.
- \(\mathcal T_{r,s}(W;\Sigma)\): conjunto de episódios P→A→P acompanhado do respectivo perfil de transformação relacional.
- \(\{\ \}\): delimitam um conjunto.
- \((\ \ )): agrupam componentes ou argumentos.
- \(\mid\): significa “tal que” na definição de conjunto.
- \(\in\): significa “pertence a”.
- \(\to\): indica a sequência de estados P→A→P, não uma relação causal.
- \(\ldots\): continuação de uma sequência quando aparece em notação abreviada.
- \(\Delta\): indica diferença ou comparação entre estados; em \(\Delta\eta\) e \(\Delta\theta\), a operação específica deve ser definida pelo método.
- \(=\): igualdade.
- \(-\): subtração na definição de \(\Delta q\).
- \(\mathbf{}\): negrito indica que V é um vetor/conjunto ordenado de componentes, e não um único escalar.
- \(\mathcal{}\), \(\mathfrak{}\), \(\boldsymbol{}\): estilos tipográficos para distinguir estruturas, assinaturas e vetores; não são operadores matemáticos por si.
- Subscritos \(r,s,i,k\): identificam as características e escalas às quais cada quantidade se refere.
- Sobrescrito \(i,k\): identifica o par de escalas comparadas; não é potência neste uso.

### Condições obrigatórias para comparar intensidade e configuração
1. As medidas \(q\) nas escalas i e k precisam representar a mesma grandeza ou ter transformação de comparabilidade explicitada.
2. A unidade, a direção, o método, a janela e os critérios precisam ser compatíveis ou harmonizados.
3. Quando a comparabilidade não puder ser demonstrada, \(\Delta q\), \(\Delta\eta\) ou \(\Delta\theta\) deve ser registrado como indeterminado; não se deve preencher com zero.
4. A relação que reaparece pode ser semelhante, diferente ou apenas parcialmente comparável à relação anterior.
5. O padrão em escalas não demonstra que a relação desapareceu e retornou no tempo. Ele registra mudança de detecção/estado entre escalas segundo um protocolo.
6. P→A→P não prova causalidade entre r e s, nem prova que os mecanismos subjacentes sejam os mesmos.

## Exemplo puramente ilustrativo (não é dado empírico)
Imagine uma pesquisa em três escalas. Na primeira, a relação entre duas variáveis é detectada; na segunda, testes adequados não identificam essa relação; na terceira, a relação volta a ser detectada. A Fórmula 119 registra P–A–P. A Fórmula 120 pergunta se a força, a direção e a configuração são comparáveis entre a primeira e a terceira escalas. Sem dados e protocolo reais, nenhum valor pode ser calculado.

## Diferença entre as Fórmulas 116–120
- **116:** reaparecimento de uma característica individual.
- **117:** duas características individuais apresentam o mesmo padrão P–A–P nas mesmas posições.
- **118:** duas características têm padrões individuais P–A–P, possivelmente em posições diferentes, e abre-se a investigação de sua relação.
- **119:** classifica diretamente a relação entre duas características em cada escala.
- **120:** identifica o reaparecimento da própria relação e compara sua intensidade, orientação e configuração.

## Status científico
Estas fórmulas são uma proposta metodológica de organização e comparação. Partes de seus fundamentos são semelhantes a práticas já estabelecidas em análise multiescalar, redes multicamadas, invariância de medida e análise de sensibilidade à escala. A possível contribuição específica da sequência será avaliada por comparação formal, testes com dados reais, replicação e avaliação de resultados frente a métodos de referência. Não há, nesta etapa, prova de que as fórmulas sejam inéditas ou superiores.
