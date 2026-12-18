# Fórmulas 113–118 — Registro de continuidade recuperado
**Nota editorial:** este documento organiza o resumo recuperável das fórmulas 113–118. Deve ser conferido com os registros originais antes de ser considerado transcrição integral. Todas as fórmulas são exploratórias e não demonstram invariância ou causalidade.

## 113 — Padrões comuns entre escalas
\[
\mathcal J_{AB}^{*}(W;\Sigma)=
\bigcap_{\sigma\in\Sigma}
\operatorname{Feat}\left(\mathfrak S_{AB}(\sigma,W,\varepsilon_\sigma)\right)
\]
Identifica características compartilhadas entre as assinaturas observadas em todas as escalas selecionadas. Compartilhamento observado não prova invariância universal.

## 114 — Equivalência estrutural condicionada entre escalas
\[
\mathfrak S_{AB}(\sigma_a,W,\varepsilon_a)
\cong_{\phi,\mathcal C}
\mathfrak S_{AB}(\sigma_b,W,\varepsilon_b)
\]
A notação \(\cong_{\phi,\mathcal C}\) é proposta para equivalência estrutural condicionada a um mapeamento \(\phi\) e critérios \(\mathcal C\). Requer definição operacional e pode ser classificada como equivalente, parcialmente equivalente, não equivalente ou indeterminada.

## 115 — Perfil de presença, ausência e indeterminação entre escalas
\[
\boldsymbol{\chi}_r(W;\Sigma)=
\left(
\chi_r(\sigma_1;W,\varepsilon_{\sigma_1}),\ldots,
\chi_r(\sigma_m;W,\varepsilon_{\sigma_m})
\right)
\]
Estados: \(\mathsf P\)=presença confirmada; \(\mathsf A\)=ausência confirmada dentro do alcance do protocolo; \(\mathsf U\)=desconhecido/dados insuficientes; \(\mathsf{NA}\)=não aplicável. Não detecção não equivale automaticamente a ausência.

## 116 — Identificação de reaparecimento entre escalas
\[
\begin{aligned}
\mathcal R_r(W;\Sigma)=\{(i,j,k)\mid&
1\le i<j<k\le m,\\
&\chi_r(\sigma_i;W,\varepsilon_{\sigma_i})=\mathsf P,\\
&\chi_r(\sigma_j;W,\varepsilon_{\sigma_j})=\mathsf A,\\
&\chi_r(\sigma_k;W,\varepsilon_{\sigma_k})=\mathsf P\}
\end{aligned}
\]
Registra o padrão P→A→P em posições ordenadas de escala. Não afirma desaparecimento e reaparecimento temporal real; resolução, agregação, amostragem e sensibilidade podem explicar o padrão.

## 117 — Reaparecimento conjunto de duas características entre escalas
\[
\begin{aligned}
\mathcal J_{rs}(W;\Sigma)=\{(i,j,k)\mid&
1\le i<j<k\le m,\\
&\chi_r(\sigma_i)=\mathsf P,\ \chi_r(\sigma_j)=\mathsf A,\ \chi_r(\sigma_k)=\mathsf P,\\
&\chi_s(\sigma_i)=\mathsf P,\ \chi_s(\sigma_j)=\mathsf A,\ \chi_s(\sigma_k)=\mathsf P\}
\end{aligned}
\]
Procura duas características com o mesmo padrão nas mesmas posições de escala. Não implica causalidade nem identidade de mecanismo.

## 118 — Reaparecimento independente e relação entre duas características
\[
\begin{aligned}
\mathcal I_{rs}(W;\Sigma)=\{(i_r,j_r,k_r,i_s,j_s,k_s)\mid&
i_r<j_r<k_r,\ i_s<j_s<k_s,\\
&\chi_r(\sigma_{i_r})=\mathsf P,\chi_r(\sigma_{j_r})=\mathsf A,\chi_r(\sigma_{k_r})=\mathsf P,\\
&\chi_s(\sigma_{i_s})=\mathsf P,\chi_s(\sigma_{j_s})=\mathsf A,\chi_s(\sigma_{k_s})=\mathsf P\}
\end{aligned}
\]
\[
\Delta k_{rs}=k_s-k_r,\qquad
\mathcal R_{rs}^{*}=\operatorname{Relacionar}(\chi_r,\chi_s\mid W,\Sigma,\mathcal E_{rs})
\]
Permite registrar os padrões individuais, comparar posições e formular uma relação candidata. Mesmo índice de escala não implica simultaneidade temporal; índices diferentes não provam independência causal.

## Glossário mínimo compartilhado (a completar em cada registro)
- \(A,B\): trajetórias ou objetos comparados.
- \(r,s\): características investigadas.
- \(W\): janela/domínio de análise.
- \(\Sigma\): conjunto de escalas examinadas.
- \(\sigma\), \(\sigma_i\), \(\sigma_a\), \(\sigma_b\): escala ou escala identificada por índice/letra.
- \(\varepsilon_\sigma\): tolerância ou parâmetro de detecção associado à escala.
- \(\chi_r\): função/registro de classificação da característica r sob condições especificadas.
- \(\mathsf P,\mathsf A,\mathsf U,\mathsf{NA}\): presença, ausência confirmada no protocolo, desconhecido, não aplicável.
- \(m\): quantidade de escalas ordenadas.
- \(i,j,k\): índices de posições de escala; desigualdades indicam ordenação.
- \(\mathcal J^*,\mathcal R_r,\mathcal J_{rs},\mathcal I_{rs}\): conjuntos de padrões/casos registrados.
- \(\bigcap\): interseção de conjuntos.
- \(\in\): pertence a; \(\mid\): “tal que” dentro de definição de conjunto, ou separador visual quando explicitamente indicado.
- \(\ldots\): continuação de sequência.
- \(\cong_{\phi,\mathcal C}\): equivalência estrutural proposta sob mapeamento e critérios.
- \(\phi\): mapeamento a definir; \(\mathcal C\): critérios de comparação.
- \(\operatorname{Feat}\): operador de extração de características, a definir.
- \(\operatorname{Relacionar}\): procedimento de análise relacional, a definir.
- \(\mathcal E_{rs}\): evidências/condições relevantes para avaliar relação entre r e s.
- \(\Delta k_{rs}\): diferença entre índices de reaparecimento; não é por si uma diferença temporal física.
- Parênteses, chaves, colchetes e vírgulas: agrupamento e organização de expressões; seu significado específico depende da fórmula.
- \(=\): igualdade; \(<,\le,>\): comparação numérica; \(\to\): sequência/padrão indicado; \(*\): marca de candidato/proposta neste contexto, não operador universal.

**Importante:** glossário mínimo recuperado; cada fórmula ainda requer revisão símbolo por símbolo para confirmar todos os usos locais.
