# Caderno Técnico Experimental 171 — Matriz de resolução dos achados A170 e requisitos discriminantes para decisão arquitetural

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Autor, criador e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Documento de entrada:** Caderno Técnico Experimental 170  
**Blob SHA de entrada:** `f72880ff765de5ec48f69d68427b69471f9f5987`  
**Natureza:** matriz documental de resolução e critérios de comparação  
**Estado:** N2 — proposta documental em revisão; nenhuma arquitetura aprovada

---

## 1. Objetivo e limites

Este caderno organiza os 36 achados A170 em obrigações candidatas, identifica dependências e propõe requisitos discriminantes para comparar seis caminhos: registro mínimo local (A), contexto integrado (B/C169-MIC), núcleo com extensões tipadas (C), livro de eventos e projeções (D), arquitetura híbrida com revisão humana por risco (E) e não adoção/adiamento de integração.

A matriz não escolhe arquitetura, não declara achados fechados e não converte requisitos documentais em garantias implementadas. As propostas são hipóteses de trabalho que precisam ser contestadas, delimitadas por domínio e aprovadas pelo autor quando forem decisões normativas.

Não foram criados fixtures, dados sintéticos, código, testes, simulações, benchmarks ou experimentos. Não houve validação operacional nem auditoria independente.

## 2. Vocabulário de tratamento

- **R-DOC:** correção ou esclarecimento documental candidato.
- **R-ONTO:** depende de definição ontológica e semântica do domínio.
- **R-EVID:** depende de evidência, inventário ou conhecimento externo verificável.
- **R-AUTH:** depende de decisão do autor ou autoridade legitimamente competente.
- **R-PRIV:** depende de avaliação de privacidade, direitos e retenção.
- **R-IMPL:** depende de especificação técnica e implementação futura.
- **R-TEST:** depende de teste executado e evidência reproduzível.
- **R-EXT:** depende de contrato, capacidade ou confirmação de sistema externo.

**Tratamento parcial** significa que uma obrigação foi formulada, não que a fragilidade foi eliminada. **Pendente** significa que falta pelo menos uma dependência material. **Não aplicável** exige justificativa contextual; não é sinônimo de resolvido.

## 3. Matriz individual dos 36 achados A170

| Achado | Obrigação candidata de resolução | Dependências | Evidência/critério discriminante | Estado |
|---|---|---|---|---|
| A170-01 | Identificadores devem declarar emissor, namespace, escopo de unicidade, ciclo de vida, alias e colisões | R-ONTO, R-IMPL, R-TEST | Dois emissores, colisão, migração e fusão/divisão não podem produzir associação silenciosa | Pendente |
| A170-02 | Cardinalidade e relações entre caso, objeto, versão e representação devem ser explícitas | R-ONTO, R-EVID | Caso multiobjeto deve preservar vínculo de cada conclusão com sua unidade e versão | Pendente |
| A170-03 | Referência deve declarar tipo, resolução, versão e mutabilidade | R-DOC, R-PRIV, R-IMPL | Recuperação histórica não pode apresentar conteúdo diferente sem sinalizar mudança | Pendente |
| A170-04 | Distinguir versão observada, selecionada, autorizada e efetivamente usada | R-ONTO, R-AUTH, R-EVID | Versão mais recente, aplicável e autorizada podem divergir sem colapso | Pendente |
| A170-05 | Finalidade deve restringir uso concreto e reutilização material | R-AUTH, R-PRIV, R-IMPL | Uso secundário incompatível deve ser detectável ou explicitamente fora da garantia | Pendente |
| A170-06 | Escopo deve conter unidade, fronteira, critérios de inclusão/exclusão e indeterminação | R-ONTO, R-EVID | Revisores independentes conseguem identificar divergência de fronteira e suas razões | Pendente |
| A170-07 | Relações devem declarar tipo, direção, período e propriedades não presumidas | R-ONTO, R-EVID | Nenhuma inferência de causalidade, simetria ou transitividade sem fundamento | Pendente |
| A170-08 | Separar universo observado, elegível, esperado e potencialmente afetado | R-EVID, R-AUTH, R-PRIV | Descoberta de terceiro novo altera escopo/cobertura sem apagar estado anterior | Pendente |
| A170-09 | Versionar universo, denominador, instante de corte e alterações | R-EVID, R-IMPL | Comparação entre períodos preserva denominadores e justificativas de alteração | Pendente |
| A170-10 | Validade deve ser multidimensional e admitir revogação por evento | R-ONTO, R-AUTH, R-EVID | Expiração cronológica e revogação contextual são distinguidas | Pendente |
| A170-11 | Ausência deve distinguir desconhecido, não coletado, inacessível, recusado, perdido e não aplicável | R-ONTO, R-PRIV | Consumidor não converte ausência em zero, inexistência ou sucesso | Pendente |
| A170-12 | Resultado deve separar dimensões que coexistem: conhecimento, cobertura, contestação, aplicabilidade e efeito | R-ONTO, R-IMPL, R-TEST | Subunidades podem ter estados diferentes sem perda na agregação | Pendente |
| A170-13 | Transições devem possuir precondição, evento, autoridade, motivo e concorrência definida | R-AUTH, R-IMPL, R-TEST | Transição inválida é detectável; corrida não apaga histórico | Pendente |
| A170-14 | Competência deve ser específica para finalidade, escopo e tipo de ação | R-AUTH, R-EVID | Cargo, credencial ou acesso não bastam para inferir autorização | Pendente |
| A170-15 | Revogação deve ter semântica temporal e tratamento de execução em curso | R-AUTH, R-EXT, R-IMPL, R-TEST | Revogação entre autorização e efeito gera estado explícito e procedimento autorizado | Pendente |
| A170-16 | Conflitos, impedimentos, delegação concorrente e recurso precisam de tratamento legítimo | R-AUTH | Não há desempate presumido nem decisão pelo assistente | Pendente |
| A170-17 | Evidências devem preservar dependências e correlações conhecidas | R-EVID | Fontes derivadas da mesma origem não são contadas como independentes | Pendente |
| A170-18 | Proveniência deve distinguir origem, declaração, derivação e verificação, detectando ciclos | R-EVID, R-IMPL, R-TEST | Ciclo ou origem autodeclarada não aparece como corroboração independente | Pendente |
| A170-19 | Contradições devem ser preservadas por proposição, escopo, tempo e método | R-EVID, R-AUTH | Divergência legítima não é apagada por resumo ou estado único | Pendente |
| A170-20 | Contestação precisa de acesso, processo, prazo proporcional, recurso e proteção | R-AUTH, R-PRIV | Contestação pode alterar/reabrir avaliação sem retaliação nem exposição indevida | Pendente |
| A170-21 | Retenção, bloqueio, expurgo e reabertura devem ser compatibilizados | R-PRIV, R-AUTH, R-EVID | Expurgo legítimo e contestação posterior têm tratamento definido sem retenção excessiva | Pendente |
| A170-22 | Níveis de reprodutibilidade e limites de retenção devem ser declarados | R-PRIV, R-AUTH | Não se promete reprodução que dependa de dado que não pode ser retido | Pendente |
| A170-23 | Separar emissão, transporte, recebimento, aceitação, aplicação e verificação do efeito | R-EXT, R-EVID, R-IMPL, R-TEST | Envio sem confirmação nunca é descrito como efeito aplicado | Pendente |
| A170-24 | Operações externas devem explicitar idempotência, timeout, retry e estado desconhecido | R-EXT, R-IMPL, R-TEST | Timeout após execução não produz duplicação silenciosa nem sucesso presumido | Pendente |
| A170-25 | Compensação é novo efeito, não reversão presumida; registrar dano residual | R-AUTH, R-EVID, R-EXT | Efeito original e dano secundário continuam rastreáveis | Pendente |
| A170-26 | Extensão deve declarar perfil, pré-requisitos, obrigatoriedade e efeito da ausência | R-DOC, R-ONTO, R-IMPL | Opcionalidade não pode virar obrigação oculta de interoperabilidade | Pendente |
| A170-27 | Compatibilidade e conflito entre extensões devem ser explícitos e versionados | R-IMPL, R-TEST | Consumidores incompatíveis não geram interpretações silenciosamente divergentes | Pendente |
| A170-28 | Extensão desconhecida deve ter política contextual: ignorar, advertir, suspender ou bloquear | R-AUTH, R-IMPL, R-TEST | Restrição crítica não é ignorada; fail-closed não é aplicado universalmente | Pendente |
| A170-29 | Núcleo mínimo deve ser proporcional à finalidade e ao risco | R-AUTH, R-ONTO, R-EVID | Caso simples pode usar solução local sem perder salvaguardas essenciais | Pendente |
| A170-30 | Garantias e limites de cada componente devem ser explicitados | R-DOC, R-EVID, R-TEST | Integridade, trilha ou complexidade não são apresentadas como prova de verdade/segurança | Pendente |
| A170-31 | Revisão humana deve ser substantiva, competente, contestável e sustentável | R-AUTH, R-PRIV, R-EVID | Revisor acessa evidência, pode discordar e não atua apenas como carimbo | Pendente |
| A170-32 | Indisponibilidade de autoridade exige contingência legítima e limites | R-AUTH | Urgência não cria competência; bloqueio e continuidade têm critérios explícitos | Pendente |
| A170-33 | Indicadores de cobertura precisam de proteção contra manipulação do universo | R-EVID, R-AUTH, R-IMPL | Exclusões e mudanças de denominador ficam visíveis e justificadas | Pendente |
| A170-34 | Esquema e semântica precisam de versionamento e migração histórica | R-DOC, R-IMPL, R-TEST | Migração não altera silenciosamente significado de registro antigo | Pendente |
| A170-35 | Modelo de ameaça deve cobrir adulteração, supressão, reordenação, fabricação e abuso privilegiado | R-AUTH, R-EVID, R-IMPL, R-TEST | Controles e limites são demonstrados contra adversários definidos, não presumidos | Pendente |
| A170-36 | Categorias, exclusões e danos omitidos devem poder ser contestados e revistos | R-AUTH, R-EVID, R-PRIV | Perspectivas de afetados e categorias ausentes entram no processo de revisão | Pendente |

**Resultado da matriz:** 36/36 achados mapeados. Nenhum fechado. A classificação “Pendente” não significa que todos tenham a mesma gravidade operacional; indica que as obrigações ainda carecem de decisão, evidência ou verificação.

## 4. Requisitos discriminantes para comparar alternativas

Os requisitos abaixo não são uma lista de conformidade já aprovada. São perguntas que permitem distinguir alternativas sem atribuir pontuação automática.

### RD-01 — Adequação ao propósito
A alternativa resolve a finalidade real sem criar capacidades ou coleta desnecessárias?

### RD-02 — Unidade e cardinalidade
Representa corretamente uma entidade, vários objetos, versões e relações sem perder associações?

### RD-03 — Limites epistêmicos
Distingue fato observado, declaração, inferência, hipótese, ausência e desconhecimento?

### RD-04 — Escopo e universo
Torna explícitos os limites e admite universo aberto, destinos novos e terceiros indiretos?

### RD-05 — Temporalidade
Preserva validade contextual, revogação, conhecimento tardio e reconstrução histórica sem “último registro vence” universal?

### RD-06 — Autoridade e direitos
Impede inferência de competência por mera identidade, cargo, acesso ou credencial técnica?

### RD-07 — Evidência e independência
Permite identificar fonte comum, correlação, contradição e proveniência circular sem prometer independência absoluta?

### RD-08 — Efeitos externos
Distingue tentativa, recebimento, aplicação, confirmação e dano residual, inclusive sob timeout?

### RD-09 — Privacidade e retenção
Minimiza dados e define acesso, contestação, retenção e expurgo compatíveis com direitos aplicáveis?

### RD-10 — Segurança e ameaça
Define ativos, adversários, fronteiras de confiança, abuso privilegiado, recuperação e limites de garantia?

### RD-11 — Interoperabilidade e evolução
Versiona vocabulário, extensões, migrações e comportamento de consumidores incompatíveis?

### RD-12 — Complexidade e custo
O benefício demonstrável supera custos de operação, manutenção, formação, observabilidade e superfície de ataque?

### RD-13 — Reversibilidade e dano
Permite suspender, corrigir ou compensar sem chamar compensação de reversão perfeita?

### RD-14 — Contestabilidade e legitimidade
Pessoas afetadas conseguem contestar categorias, evidências, autoridade e resultado?

### RD-15 — Simplicidade suficiente
Existe alternativa menor, local ou não integrada que atenda ao mesmo propósito com menos risco?

### RD-16 — Evidência de prontidão
Há evidência concreta suficiente para avançar de proposta documental para especificação, protótipo ou operação?

## 5. Comparação qualitativa por alternativa

| Alternativa | Pontos fortes potenciais | Riscos e custos dominantes | Condição que favorece | Condição que desfavorece |
|---|---|---|---|---|
| A — Registro mínimo local | Simplicidade, menor superfície, baixo custo e autonomia | Contexto insuficiente em casos compostos ou distribuídos | Caso delimitado, reversível, baixo impacto e finalidade única | Efeitos externos, muitos destinos, contestação ou histórico complexo |
| B — C169-MIC integrado | Contexto comum e vínculo entre objeto, finalidade, versão e evidência | Rigidez semântica, campos vagos, falsa universalidade e esquema excessivo | Domínios com semântica comum demonstrável | Domínios heterogêneos sem vocabulário compartilhado |
| C — Núcleo + extensões tipadas | Modularidade e especialização proporcional | Explosão de combinações, compatibilidade e dependências ocultas | Variação real entre domínios com contratos maduros | Consumidores incapazes de negociar ou interpretar extensões |
| D — Eventos + projeções | Histórico, causalidade registrada e reconstrução de sequência | Custo, privacidade, eventos falsos, projeções divergentes | Distribuição e concorrência justificam trilha detalhada | Caso simples, retenção curta ou ausência de necessidade histórica |
| E — Híbrido com revisão humana | Pode limitar automatização em efeitos consequenciais | Fadiga, carimbo, gargalo, conflito e falsa legitimidade | Revisores competentes, independentes e com poder real | Autoridade indisponível, volume excessivo ou revisão ritual |
| N — Não integrar/adiar | Evita custo e acoplamento sem benefício demonstrado | Fragmentação e perda de contexto compartilhado | Benefício da integração ainda não demonstrado | Falhas concretas de coordenação que exigem contexto comum |

Não há vencedor. A comparação é condicional e pode produzir combinações ou rejeição de todas as alternativas.

## 6. Regras para impedir pontuação enganosa

1. Não somar critérios heterogêneos em um único score sem fundamento e aprovação explícitos.
2. Não tratar ausência de evidência como nota zero, aprovação ou reprovação automática.
3. Não compensar falha crítica de autoridade, direitos ou segurança com desempenho alto em custo ou ergonomia.
4. Não usar média para ocultar subgrupos, destinos ou casos com dano elevado.
5. Não confundir quantidade de campos, eventos ou controles com qualidade.
6. Registrar incerteza, conflito de evidência e limites de comparação.
7. Se uma alternativa não for avaliável, registrar “não determinado” e a evidência que falta.
8. Manter a opção de não decidir, reduzir escopo ou suspender integração.

## 7. Portões documentais candidatos

Os portões não são gates operacionais aprovados. Servem para organizar o que ainda precisaria ser demonstrado.

- **G171-01 — Propósito:** finalidade e consequência pretendida delimitadas.
- **G171-02 — Semântica:** unidade, cardinalidade, relações e estados definidos no domínio.
- **G171-03 — Evidência:** proveniência, dependência, conflito e limites registrados.
- **G171-04 — Direitos:** autoridade, contestação, privacidade e retenção analisadas.
- **G171-05 — Efeitos:** fronteira externa, confirmação, timeout e compensação especificados.
- **G171-06 — Segurança:** modelo de ameaça e controles necessários identificados.
- **G171-07 — Evolução:** compatibilidade, migração e extensões desconhecidas tratadas.
- **G171-08 — Proporcionalidade:** alternativa local ou não integração comparada.
- **G171-09 — Verificação:** critérios de teste, evidência e condições de parada definidos antes de alegar prontidão.
- **G171-10 — Autoridade:** decisão de avançar permanece com o autor e, quando aplicável, autoridades legítimas do domínio.

Nenhum portão é declarado aprovado neste caderno.

## 8. Dependências transversais e riscos de composição

A matriz A170 evidencia que alguns achados não podem ser resolvidos isoladamente:

1. **Identidade + temporalidade + proveniência:** uma referência correta pode apontar para versão errada ou fonte circular.
2. **Finalidade + autoridade + privacidade:** autorização válida para um uso não legitima uso secundário.
3. **Universo + cobertura + contestação:** inclusão de terceiro novo pode alterar denominador, resultado e direito de recurso.
4. **Estado + evento + efeito externo:** projeção de estado pode divergir do que o receptor efetivamente fez.
5. **Extensão + compatibilidade + segurança:** ignorar módulo desconhecido pode ignorar restrição crítica; bloquear todo módulo desconhecido pode paralisar indevidamente.
6. **Retenção + reprodutibilidade + direitos:** maior capacidade de reconstrução pode aumentar exposição e violar limites de retenção.
7. **Revisão humana + volume + autoridade:** revisão obrigatória sem capacidade pode se tornar carimbo ou gargalo.
8. **Complexidade + observabilidade + segurança:** controles adicionais podem gerar superfície e custos que superam o benefício.

Essas composições indicam que “resolver” uma linha da matriz pode deslocar risco para outra. A revisão futura deve examinar efeitos de segunda ordem.

## 9. Critérios para tratamento futuro dos achados

Um achado só poderá ser considerado documentalmente resolvido quando houver:
- formulação precisa da condição de falha;
- correção candidata vinculada ao campo, regra ou contrato correspondente;
- contraexemplo conhecido analisado;
- limites e dependências explícitos;
- ausência de contradição material com outros contratos;
- decisão autoral quando houver escolha normativa;
- evidência apropriada quando a alegação for factual;
- indicação clara do que ainda depende de implementação ou teste.

“Documentalmente resolvido” não significa implementado, testado, seguro, legalmente conforme ou operacionalmente validado. Achados podem permanecer parcialmente resolvidos ou reabrir diante de nova evidência.

## 10. Questões que permanecem abertas ao autor

1. O C169-MIC deve ser mantido como esquema integrado ou reduzido a vocabulário de referência?
2. Quais classes de finalidade realmente exigem contexto compartilhado?
3. Quais requisitos são invariantes mínimos e quais são extensões de domínio?
4. Em que situações o registro local é suficiente?
5. Qual evidência justificaria a adoção de eventos/projeções?
6. Como assegurar revisão humana substantiva sem criar gargalo ou autoridade fictícia?
7. Quais direitos e categorias de terceiros ainda precisam ser representados?
8. Quais custos de integração seriam inaceitáveis?
9. Quais critérios autorizariam adiar ou abandonar a integração?
10. Quais garantias precisam existir antes de qualquer ação externa?

Nenhuma resposta é presumida. A ausência de decisão não autoriza GPT-6 a escolher.

## 11. Estado e verificações documentais

- [x] Caderno 170 recuperado e blob SHA conferido: `f72880ff765de5ec48f69d68427b69471f9f5987`.
- [x] 36 achados A170 mapeados individualmente.
- [x] 16 requisitos discriminantes RD-01..RD-16 definidos.
- [x] Seis caminhos comparados qualitativamente, incluindo não adoção/adiamento.
- [x] Dez portões documentais candidatos descritos, sem aprovação.
- [x] Dependências transversais e efeitos de segunda ordem identificados.
- [x] Nenhum achado declarado fechado.
- [x] Nenhuma arquitetura selecionada ou aprovada.
- [x] Nenhuma decisão normativa tomada em nome do autor.
- [x] Nenhum fixture, código, teste, simulação, benchmark ou experimento criado/executado.
- [x] Nenhuma validação operacional ou auditoria independente alegada.

As verificações acima dizem respeito à completude documental do caderno; não provam a eficácia das propostas.

## 12. Conclusão

A matriz transforma os 36 achados A170 em obrigações rastreáveis e estabelece 16 requisitos para comparar alternativas sem score automático. O principal resultado é metodológico: a decisão arquitetural deve ser precedida por propósito delimitado, semântica do domínio, evidência, autoridade, direitos, efeitos externos, segurança, evolução e comparação com a alternativa mais simples.

O registro mínimo local e a não integração continuam opções legítimas. A integração não é um objetivo em si; só se justifica quando resolve um problema demonstrável melhor do que alternativas menos complexas. Um núcleo comum pode ser útil, mas não deve impor semântica universal a domínios diferentes.

**Resultado:** 36/36 achados A170 mapeados; 16 requisitos discriminantes; seis caminhos comparados; dez portões documentais candidatos. Zero achados formalmente fechados. Zero arquiteturas aprovadas.

**Próxima etapa sugerida:** Caderno Técnico Experimental 172 — revisão adversarial da própria matriz 171, procurando requisitos redundantes, incompatíveis, impossíveis de verificar, enviesados ou insuficientes, e testando documentalmente se a matriz permite reconhecer quando nenhuma alternativa deve avançar.

**Estado do P143-01:** N2 — candidata documental em revisão; este caderno não altera sua classificação.

**Preservação histórica:** Fórmulas 001–122 e Cadernos Técnicos Experimentais 001–170 permanecem intactos. Este documento é aditivo e não substitui, apaga ou renumera registros anteriores.

**Princípio de continuidade:** não confundir avanço documental com maturidade técnica. A arquitetura deve merecer sua complexidade por evidência, proporcionalidade e finalidade — e deve poder ser recusada quando não demonstrar benefício suficiente.
