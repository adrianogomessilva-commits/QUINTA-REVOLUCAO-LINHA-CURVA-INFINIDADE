# Caderno Técnico Experimental 044
## Branch-and-bound: limites globais, certificado de encerramento e trilha de auditoria

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 039–043  
**Natureza:** formalização matemática e protocolo de certificação  
**Status:** desenvolvimento analítico; testes propostos, ainda não executados.

---

## 1. Objetivo

O Caderno 043 apresentou relaxações de McCormick e subdivisão para objetivos bilineares em domínios correlacionados. Este caderno define como combinar os resultados locais em uma decisão global auditável.

O ponto essencial é manter dois valores diferentes:
- um **limite inferior global**, obtido por relaxações válidas em todas as regiões ainda possíveis;
- um **limite superior global**, obtido pela avaliação da função original em pontos comprovadamente admissíveis.

A diferença entre esses limites mede a incerteza restante da otimização. Ela não deve ser confundida com erro estatístico, probabilidade ou incerteza dos dados.

## 2. Partição e cobertura do domínio

Seja Ω compacto e não vazio. Em cada etapa, mantenha uma coleção finita de caixas ou regiões B_t cuja união cubra Ω. As regiões podem se sobrepor nas fronteiras; isso não prejudica a cobertura, desde que nenhuma parte admissível seja omitida.

Para cada região, defina Ω_t = Ω ∩ B_t. Uma região só pode ser removida se:
1. sua inviabilidade for provada por um certificado válido; ou
2. seu limite inferior provar que ela não pode melhorar a incumbente, segundo uma regra de poda explicitamente demonstrada.

Uma região não resolvida nunca pode ser descartada apenas porque o solver falhou, excedeu tempo ou retornou um estado numérico ambíguo.

## 3. Limites locais e globais

Para cada região ativa Ω_t, resolva uma relaxação externa válida e obtenha L_t tal que

L_t ≤ inf_{u∈Ω_t} q(u),

onde u reúne todas as variáveis originais. Para uma região vazia, registre certificado de inviabilidade em vez de atribuir-lhe um valor artificial.

Ao final de uma partição, considere todas as folhas factíveis que, em conjunto, cobrem Ω: tanto as folhas ainda ativas quanto as folhas podadas. Mantenha o limite inferior certificado de cada folha podada no registro. Um limite inferior global válido é

L_global = min_{t∈T} L_t,

em que T é o conjunto de todas as folhas factíveis da partição final, ativas ou podadas. Folhas provadas inviáveis são excluídas por certificado, não por atribuição de um valor numérico. Essa definição evita perder o limite de regiões removidas da fila de processamento e permite auditar a cobertura completa do domínio.

Para o limite superior, escolha qualquer ponto u_f que satisfaça todas as restrições originais e avalie a função original:

U_inc = q(u_f).

Como u_f é admissível, o mínimo global q* satisfaz

q* ≤ U_inc.

Se houver vários pontos admissíveis, use o menor valor original conhecido. Nunca use o valor da função relaxada com variáveis auxiliares como se fosse avaliação do produto bilinear verdadeiro.

Assim, quando os dois limites forem finitos e válidos,

L_global ≤ q* ≤ U_inc.

## 4. Diferença de certificação

Defina a diferença global

G = U_inc − L_global.

Sob limites válidos, G ≥ 0. Ela quantifica a largura do intervalo de certificação para o ótimo, não uma incerteza probabilística.

Para uma tolerância absoluta ε ≥ 0:
- se G ≤ ε, o valor ótimo está localizado em um intervalo de largura no máximo ε;
- se L_global > 0, a positividade estrita em todo Ω está certificada;
- se U_inc ≤ 0, existe um ponto admissível que refuta a afirmação de positividade estrita;
- se L_global ≤ 0 < U_inc, a decisão sobre positividade permanece inconclusiva, mesmo que G seja pequeno.

A condição G ≤ ε não implica, sozinha, que q* seja positivo, negativo ou exatamente conhecido. Ela certifica apenas uma aproximação global com tolerância declarada.

Para uma margem substantiva δ, a afirmação q* > δ pode ser certificada quando L_global > δ. O limiar deve ser definido antes de observar os resultados, com unidade e justificativa documentadas.

## 5. Regras de poda

Se U_inc é o melhor valor admissível conhecido e L_t é limite inferior válido de uma região, então:

L_t ≥ U_inc

prova que a região não pode conter valor estritamente melhor que a incumbente. Ela pode ser podada quando o objetivo é encontrar um minimizador ou provar o valor ótimo até a tolerância especificada. Se for necessário enumerar todos os minimizadores ou caracterizar todo o conjunto de soluções ótimas, essa poda pode eliminar informação relevante e não deve ser aplicada sem ajuste do objetivo.

Para certificação de positividade, a regra mais direta é manter limites inferiores globais. Não se deve podar uma região que ainda possa conter valores abaixo do limiar de decisão, a menos que seu próprio limite inferior já prove que ela está acima desse limiar.

Empates e igualdade nos limites devem seguir uma política declarada. Em aritmética exata, a comparação pode ser exata. Em aritmética intervalar, use extremos externos conservadores.

## 6. Seleção de subdivisão

Uma regra de seleção pode priorizar regiões com maior contribuição potencial para a folga da relaxação. Para cada produto x_i θ_j em uma caixa, sejam w_i^x e w_j^θ as larguras dos intervalos locais. Uma pontuação indicativa é

S_t = Σ_i Σ_j |M_ij| w_i^x w_j^θ / 2.

Essa pontuação estima uma escala superior simples para a folga vertical das envoltórias bilineares na caixa, agregada pelos módulos dos coeficientes. É uma heurística de seleção, não um certificado de erro global nem uma prova de que a caixa escolhida é sempre a melhor.

Alternativas incluem:
- subdividir a variável com maior largura normalizada;
- priorizar a região com menor limite inferior;
- priorizar o maior intervalo local entre limite inferior e melhor valor admissível;
- usar uma combinação documentada dessas regras.

A normalização de larguras só é legítima com escalas de referência positivas e justificadas. Se não houver escala apropriada, preserve as unidades e não compare diretamente larguras de grandezas diferentes.

## 7. Certificado de encerramento

Um relatório de encerramento deve declarar exatamente qual dos seguintes estados foi alcançado:

**C1 — Certificado de desigualdade:** o limite global rigoroso satisfaz L_global > δ. Isso prova q(u) > δ para todo u admissível.

**C2 — Certificado de aproximação ótima:** limites rigorosos satisfazem 0 ≤ U_inc − L_global ≤ ε. O ótimo foi localizado dentro da tolerância ε.

**C3 — Testemunha de refutação:** existe ponto admissível u_f cuja avaliação rigorosa satisfaz q(u_f) ≤ δ. Isso refuta a afirmação universal q(u) > δ.

**C4 — Inconclusivo:** limites não separam os casos, a tolerância não foi alcançada, há regiões não resolvidas ou a precisão é insuficiente.

**C5 — Inviabilidade global certificada:** todas as regiões foram provadas inviáveis, logo Ω é vazio. Nesse caso não se deve emitir uma conclusão substantiva sobre o comportamento de q em cenários admissíveis; a especificação do domínio precisa ser revista.

Os estados são mutuamente distinguíveis pelo tipo de evidência. C2 não implica C1 ou C3. C4 não significa falsidade. C5 não equivale a uma decisão A ou U sobre características observadas.

## 8. Trilha mínima de auditoria

Para cada nó/região, registrar:
- identificador estável e região geométrica;
- região ancestral e regra de subdivisão;
- limites locais de cada variável;
- restrições originais preservadas;
- certificado de inviabilidade, se houver;
- formulação da relaxação e versão do método;
- limite inferior e prova/certificado associado;
- ponto incumbente, se houver, e avaliação na função original;
- precisão, arredondamento e tolerâncias;
- estado final e justificativa de poda;
- versão do código e ambiente, quando houver implementação.

O relatório global deve registrar cobertura inicial, número de regiões geradas, ativas, resolvidas e podadas, além de L_global, U_inc, G e o critério de encerramento.

## 9. Propriedades demonstráveis

**Enquadramento do ótimo.** Se cada L_t é limite inferior válido e as folhas factíveis, ativas ou podadas, cobrem Ω, então L_global ≤ q*. Para qualquer ponto admissível u, existe uma folha factível t que o contém; logo L_t ≤ q(u). Tomando o mínimo sobre todas as folhas e depois o mínimo sobre u, obtém-se L_global ≤ q*.

**Incumbente válida.** Se u_f pertence a Ω, então q* ≤ q(u_f)=U_inc, pela definição de mínimo global.

**Enquadramento.** Com ambas as condições, L_global ≤ q* ≤ U_inc.

**Certificação de desigualdade.** Se L_global > δ, então q* > δ e, portanto, q(u)>δ para todo u∈Ω.

**Refutação.** Se u_f∈Ω e q(u_f)≤δ, a proposição universal q(u)>δ é falsa.

Essas propriedades dependem da validade dos limites, da cobertura e da admissibilidade dos pontos. Uma implementação que não comprove essas condições não herda automaticamente as garantias matemáticas.

## 10. Testes propostos

- **BB1 — Enquadramento:** comparar L_global e U_inc com ótimo analítico conhecido.
- **BB2 — Cobertura:** verificar que toda região original está coberta pelos descendentes.
- **BB3 — Poda segura:** testar a regra L_t ≥ U_inc para busca do valor mínimo.
- **BB4 — Região não resolvida:** impedir descarte por timeout ou falha do solver.
- **BB5 — Positividade:** confirmar certificado apenas quando L_global > δ.
- **BB6 — Refutação:** confirmar testemunha admissível avaliada na função original.
- **BB7 — Gap:** verificar G ≥ 0 e o critério G ≤ ε.
- **BB8 — Empates:** testar igualdade de limites e política de poda.
- **BB9 — Unidades:** impedir comparação de larguras incompatíveis na heurística S_t.
- **BB10 — Arredondamento:** validar limites externos sob precisão controlada.
- **BB11 — Domínio vazio:** distinguir inviabilidade global de decisão sobre q.
- **BB12 — Reprodutibilidade:** reconstruir a árvore a partir do registro de auditoria.

**Estado:** BB1–BB12 propostos, não executados.

## 11. Limitações

1. A validade global depende de limites locais matematicamente seguros.
2. Um limite inferior fraco pode exigir muitas subdivisões.
3. A árvore pode crescer rapidamente e não terminar dentro do orçamento.
4. A heurística de seleção não garante eficiência ótima.
5. Uma incumbente só é válida se o ponto satisfizer as restrições originais.
6. A tolerância ε é uma escolha de precisão; não deve ser confundida com margem substantiva δ.
7. Certificação numérica requer controle rigoroso de arredondamento.
8. O certificado matemático não valida os dados, o modelo ou a pertinência dos limites do domínio.

## 12. Relação com os Cadernos 039–043

- **039:** limites externos e subdivisão em domínios contínuos.
- **040:** certificados duais para objetivos afins em poliedros.
- **041:** enumeração exata de vértices para oráculos afins.
- **042:** enumeração de pares de vértices em produtos cartesianos bilineares.
- **043:** relaxações de McCormick para domínios correlacionados.
- **044:** consolidação dos limites locais em limites globais, gap, poda segura e estados formais de encerramento.

O Caderno 044 é um protocolo de certificação e auditoria. Não afirma que um algoritmo foi implementado nem que uma instância real foi resolvida.

## 13. Glossário completo

- Ω: conjunto admissível original.
- u: vetor agregado de todas as variáveis originais.
- q(u): função objetivo original.
- q*: mínimo global de q em Ω.
- B_t: caixa ou região identificada pelo índice t.
- Ω_t: interseção de Ω com B_t.
- t: índice de região/nó.
- A: conjunto de regiões ativas; não confundir com a classe A da taxonomia P/A/U.
- L_t: limite inferior certificado para o mínimo local na região t.
- L_global: limite inferior global obtido das regiões ativas e das podas válidas.
- u_f: ponto admissível usado como incumbente.
- U_inc: melhor valor original admissível conhecido, limite superior para q*.
- G: diferença entre U_inc e L_global.
- ε: tolerância absoluta de localização do ótimo.
- δ: limiar substantivo da desigualdade a certificar.
- S_t: pontuação heurística de subdivisão da região t.
- M_ij: coeficiente do produto bilinear x_i θ_j.
- w_i^x: largura local do intervalo da variável x_i.
- w_j^θ: largura local do intervalo da variável θ_j.
- i,j: índices das coordenadas dos dois vetores de fatores.
- min: operador de mínimo.
- inf: ínfimo, usado quando a formulação não exige que o mínimo seja atingido.
- ≤, ≥, >: relações de ordem; desigualdades estritas exigem precisão suficiente para sua certificação.
- C1–C5: estados de encerramento definidos neste caderno.
- BB1–BB12: identificadores dos testes propostos, ainda não executados.

## 14. Estado de validação e integridade histórica

**Formalizado:** enquadramento do ótimo por limites inferiores e incumbentes admissíveis; diferença global; poda segura; estados de encerramento; trilha de auditoria; heurística indicativa de subdivisão.

**Não realizado:** implementação, execução de BB1–BB12, solver, benchmark, simulação, aritmética intervalar executada, aplicação a dados reais ou validação empírica.

Nenhuma fórmula numerada foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–043 permanecem preservados. Este caderno amplia o protocolo metodológico, sem alegar validação científica geral.

## 15. Próxima etapa

A etapa seguinte deverá construir instâncias racionais pequenas com solução analítica conhecida e uma tabela de nós/limites que permita conferir manualmente cada decisão de subdivisão, poda e encerramento. A implementação só deve começar depois que esses oráculos analíticos e as regras de cobertura estiverem especificados sem ambiguidades.
