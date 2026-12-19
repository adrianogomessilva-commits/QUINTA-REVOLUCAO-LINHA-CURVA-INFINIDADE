# Caderno Técnico Experimental 173 — Matriz de resolução dos achados A172, correções e dependências

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Autor, criador e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Documentos-base:** Caderno Técnico Experimental 172 e Caderno Técnico Experimental 171  
**Blob SHA do Caderno 172 conferido antes da elaboração:** `c514626c6ee004d1b6030aa38046a1e833e32728`  
**Blob SHA do Caderno 171 conferido antes da elaboração:** `9455093aa7f47445e7a01115eacbb4492dfd76f7`  
**Natureza:** matriz documental de rastreabilidade, encaminhamento e dependências  
**Estado:** proposta documental em revisão; nenhuma arquitetura, política ou regra normativa aprovada

---

## 1. Objetivo e limite

Este caderno organiza individualmente os 40 achados A172-01..A172-40. Para cada um, registra a relação com requisitos discriminantes, portões G171, cenários T172, contraprovas CP172 e correções C172; identifica tipo de tratamento, condição de suficiência, dependências e risco residual.

Uma correção textual pode melhorar a documentação sem demonstrar que uma definição é correta no domínio, que uma evidência é verdadeira, que uma decisão é legítima ou que uma implementação funciona. Por isso, a matriz separa: (a) correção documental; (b) definição semântica; (c) evidência; (d) decisão autoral; (e) autoridade externa; e (f) implementação/verificação, que somente poderia ser demonstrada por artefatos, testes ou observação operacional, mediante autorização específica.

Esta matriz é aditiva. Não altera retroativamente os Cadernos 171 e 172 e não fecha automaticamente nenhum achado.

## 2. Recuperação das fontes e correção da rastreabilidade dos portões

Os arquivos-base foram recuperados do repositório e os blobs conferidos antes da elaboração:

- Caderno 171: `9455093aa7f47445e7a01115eacbb4492dfd76f7`.
- Caderno 172: `c514626c6ee004d1b6030aa38046a1e833e32728`.

A inspeção textual do Caderno 172 encontrou referências individualizadas explícitas a sete IDs: G171-01, G171-03, G171-04, G171-06, G171-08, G171-09 e G171-10. **Não foram encontrados IDs individualizados explícitos para G171-02, G171-05 e G171-07**, embora o caderno declare ter examinado o conjunto dos dez portões e contenha menções agregadas como “G171-01..10”.

Isso é uma lacuna de rastreabilidade no texto do Caderno 172, não evidência de que os três portões tenham sido ignorados em toda a análise. O presente caderno corrige a rastreabilidade prospectivamente: recupera do Caderno 171 os dez significados e os relaciona aos achados. Não altera o arquivo 172 nem reescreve o histórico.

### 2.1 Os dez portões recuperados do Caderno 171

| ID | Portão documental candidato | Significado recuperado |
|---|---|---|
| G171-01 | Propósito | Finalidade e consequência pretendida delimitadas. |
| G171-02 | Semântica | Unidade, cardinalidade, relações e estados definidos no domínio. |
| G171-03 | Evidência | Proveniência, dependência, conflito e limites registrados. |
| G171-04 | Direitos | Autoridade, contestação, privacidade e retenção analisadas. |
| G171-05 | Efeitos | Fronteira externa, confirmação, timeout e compensação especificados. |
| G171-06 | Segurança | Modelo de ameaça e controles necessários identificados. |
| G171-07 | Evolução | Compatibilidade, migração e extensões desconhecidas tratadas. |
| G171-08 | Proporcionalidade | Alternativa local ou não integração comparada. |
| G171-09 | Verificação | Critérios de teste, evidência e condições de parada definidos antes de alegar prontidão. |
| G171-10 | Autoridade | Decisão de avançar permanece com o autor e, quando aplicável, autoridades legítimas do domínio. |

Os dez portões continuam sendo **candidatos documentais**, não gates operacionais. Associar um achado a um portão não significa que ele tenha sido satisfeito, aprovado ou convertido em obrigação.

## 3. Vocabulário de tratamento proposto

Para impedir que “documentado” seja confundido com “resolvido”, propõem-se rótulos de acompanhamento descritivos, sem aprovação como máquina de estados:

- **D0 — Não delimitado:** questão, finalidade ou universo ainda não delimitado.
- **D1 — Encaminhamento documental:** existe proposta de correção, ainda sem exame integral de dependências.
- **D2 — Definição semântica pendente:** faltam definição contextual, exemplos-limite ou validação por domínio.
- **D3 — Evidência pendente:** depende de fonte, observação, medição ou demonstração ausente.
- **D4 — Decisão autoral pendente:** há escolha normativa reservada ao criador/proponente.
- **D5 — Autoridade externa pendente:** requer competência, consulta ou parecer não disponível nesta revisão.
- **D6 — Implementação/verificação pendente:** só pode ser avaliado em artefato ou operação real, mediante autorização.
- **D7 — Tratamento parcial documentado:** parte da ambiguidade foi reduzida, mas dependências permanecem.
- **D8 — Incompatibilidade não resolvida:** requisitos, direitos, evidências ou autoridades entram em tensão sem solução legítima demonstrada.
- **D9 — Candidato a fechamento documental:** possível somente após critérios explícitos; não equivale a fechamento técnico, operacional ou jurídico.
- **D10 — Reaberto:** nova evidência, contestação ou mudança de contexto reabre o alcance afetado.

Nenhum achado recebe D9 neste caderno. A situação comum “PENDENTE” não significa igual gravidade nem igual tipo de trabalho para os 40 achados.

## 4. Matriz individual dos 40 achados A172

### A172-01

- **Requisitos/escopo:** RD-01, RD-15.
- **Portões:** G171-01, G171-08.
- **Cenários T172:** T172-01, T172-16, T172-28.
- **Contraprovas CP172:** CP172-28, CP172-29.
- **Correções C172:** C172-01, C172-04, C172-11, C172-16.
- **Problema:** Finalidade, beneficiário, consequência pretendida, fronteira, grupos afetados e contrafactual não têm procedimento comum de delimitação.
- **Encaminhamento candidato:** Enunciar finalidade, beneficiário, dano evitado, universo, horizonte e fronteira; comparar alternativa menor no mesmo cenário.
- **Condição verificável de suficiência:** Revisores conseguem identificar o que está dentro e fora do problema; divergências de enquadramento ficam explícitas.
- **Tipo de tratamento:** Decisão autoral + definição semântica + evidência.
- **Limite residual atual:** PENDENTE. Benefício e finalidade não podem ser presumidos.
- **Dependências e risco residual:** Requer decisão autoral sobre finalidade e beneficiários, mais evidência proporcional; o contrafactual pode continuar contestado.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-02

- **Requisitos/escopo:** RD-01, RD-12, RD-16.
- **Portões:** G171-01, G171-08, G171-09.
- **Cenários T172:** T172-01, T172-13, T172-14.
- **Contraprovas CP172:** CP172-10, CP172-24.
- **Correções C172:** C172-02, C172-07, C172-11.
- **Problema:** Benefício demonstrável pode ser confundido tanto com benefício já mensurado quanto com plausibilidade narrativa.
- **Encaminhamento candidato:** Separar hipótese, evidência preliminar, autorização exploratória, protótipo, teste, operação e auditoria; associar alegações ao estágio observado.
- **Condição verificável de suficiência:** Cada afirmação identifica estágio, artefato, método, limite e próximo passo; hipótese não é apresentada como resultado operacional.
- **Tipo de tratamento:** Evidência + decisão autoral + eventual implementação/teste.
- **Limite residual atual:** PENDENTE. Não há benefício operacional demonstrado.
- **Dependências e risco residual:** Depende de estágio de maturidade, autorização e evidência específica; permanece vedada a extrapolação de hipótese para operação.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-03

- **Requisitos/escopo:** RD-02, RD-04.
- **Portões:** G171-02.
- **Cenários T172:** T172-07, T172-21.
- **Contraprovas CP172:** CP172-01.
- **Correções C172:** C172-01.
- **Problema:** Unidade, cardinalidade, universo e escopo se sobrepõem sem regra de precedência.
- **Encaminhamento candidato:** Criar glossário com exemplos-limite para unidade, objeto, população, universo, cardinalidade, escopo e fronteira.
- **Condição verificável de suficiência:** Dois revisores classificam exemplos e contraexemplos sem colapsar os conceitos; divergências são preservadas.
- **Tipo de tratamento:** Definição semântica + decisão do autor sobre vocabulário.
- **Limite residual atual:** PENDENTE. Sem glossário contextual validado.
- **Dependências e risco residual:** Depende de vocabulário adequado ao domínio; unidade, universo e fronteira ainda podem ser contestados.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-04

- **Requisitos/escopo:** RD-03, RD-07.
- **Portões:** G171-03, G171-09.
- **Cenários T172:** T172-11.
- **Contraprovas CP172:** CP172-06.
- **Correções C172:** C172-01, C172-09, C172-15.
- **Problema:** Fato, declaração, inferência e evidência independente podem ser confundidos; independência absoluta nem sempre pode ser demonstrada.
- **Encaminhamento candidato:** Separar observação, declaração, inferência, hipótese e interpretação; descrever dependências conhecidas entre fontes sem prometer independência total.
- **Condição verificável de suficiência:** O leitor identifica o tipo de afirmação e suas fontes; origens comuns não são contadas como corroboração independente.
- **Tipo de tratamento:** Definição semântica + evidência.
- **Limite residual atual:** PENDENTE. Confiabilidade permanece contextual.
- **Dependências e risco residual:** Depende de acesso às fontes e de avaliação contextual de confiabilidade; origem primária pode ser inacessível ou expurgada.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-05

- **Requisitos/escopo:** RD-04, RD-14.
- **Portões:** G171-02, G171-04, G171-10.
- **Cenários T172:** T172-03, T172-08, T172-19, T172-23.
- **Contraprovas CP172:** CP172-14, CP172-28, CP172-29.
- **Correções C172:** C172-01, C172-08, C172-13, C172-16.
- **Problema:** Universo aberto e terceiros podem conflitar com minimização de dados e limites legítimos de coleta.
- **Encaminhamento candidato:** Distinguir categoria afetada, pessoa identificada, necessidade de dado pessoal, participação e representação; justificar cada coleta.
- **Condição verificável de suficiência:** É possível registrar grupo potencialmente afetado sem coletar identificadores desnecessários; inclusão e exclusão são justificadas.
- **Tipo de tratamento:** Definição semântica + evidência + autoridade/direitos externos.
- **Limite residual atual:** PENDENTE. Grupos invisíveis e danos indiretos podem exigir consulta.
- **Dependências e risco residual:** Depende de delimitação de grupos, minimização, consulta e eventual autoridade externa; grupo não identificado não equivale a grupo inexistente.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-06

- **Requisitos/escopo:** RD-05.
- **Portões:** G171-02, G171-07.
- **Cenários T172:** T172-20, T172-24.
- **Contraprovas CP172:** CP172-17.
- **Correções C172:** C172-01, C172-16.
- **Problema:** Validade contextual pode crescer em dimensões indefinidas, tornando registros impossíveis de interpretar ou encerrar.
- **Encaminhamento candidato:** Definir conjunto temporal mínimo por domínio e extensões justificadas; não incluir campos temporais sem semântica e uso demonstrado.
- **Condição verificável de suficiência:** Cada campo temporal tem significado, fonte e uso; mudanças invalidam somente o alcance atingido e preservam versões anteriores.
- **Tipo de tratamento:** Definição semântica + evidência + revisão periódica.
- **Limite residual atual:** PENDENTE. Não existe conjunto temporal universal.
- **Dependências e risco residual:** Depende de domínio, relógios, eventos e mudanças contextuais; temporalidade universal não é presumida.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-07

- **Requisitos/escopo:** RD-06, RD-14.
- **Portões:** G171-04, G171-10.
- **Cenários T172:** T172-04, T172-15.
- **Contraprovas CP172:** CP172-02, CP172-23, CP172-30.
- **Correções C172:** C172-05.
- **Problema:** Autoridade criadora, operador, pessoa afetada e autoridade legal podem entrar em conflito.
- **Encaminhamento candidato:** Separar autoria do projeto, governança, competência operacional, direitos dos afetados e autoridade legal; especificar escopo e limites de competência.
- **Condição verificável de suficiência:** Para cada ação consequencial há papel, competência, finalidade e limite identificados; cargo ou acesso não prova autorização.
- **Tipo de tratamento:** Decisão autoral + autoridade externa + evidência documental.
- **Limite residual atual:** PENDENTE. Competência externa não foi verificada.
- **Dependências e risco residual:** Depende da competência efetiva no domínio e na jurisdição; conflito entre papéis não pode ser resolvido por presunção do assistente.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-08

- **Requisitos/escopo:** RD-07.
- **Portões:** G171-03, G171-09.
- **Cenários T172:** T172-11.
- **Contraprovas CP172:** CP172-06.
- **Correções C172:** C172-09, C172-15.
- **Problema:** Cadeia extensa de proveniência pode aparentar robustez sem validar qualidade ou veracidade da fonte original.
- **Encaminhamento candidato:** Separar integridade da cadeia, autenticidade da fonte, confiabilidade do conteúdo e corroboração; registrar ciclos de proveniência.
- **Condição verificável de suficiência:** Cadeia íntegra não é descrita como prova de verdade; dependências são rastreáveis até onde a evidência permite.
- **Tipo de tratamento:** Evidência externa + verificação adequada.
- **Limite residual atual:** PENDENTE. Fontes e conteúdo não foram validados.
- **Dependências e risco residual:** Depende de autenticidade e qualidade das fontes; integridade de proveniência não certifica verdade.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-09

- **Requisitos/escopo:** RD-08.
- **Portões:** G171-05, G171-09.
- **Cenários T172:** T172-06, T172-24.
- **Contraprovas CP172:** CP172-16, CP172-24.
- **Correções C172:** C172-02, C172-10.
- **Problema:** Confirmação de recebimento ou aplicação não demonstra necessariamente efeito real ou consequência pretendida.
- **Encaminhamento candidato:** Separar emissão, transporte, recebimento, aceitação, aplicação, efeito observado e avaliação de consequência.
- **Condição verificável de suficiência:** Documento indica exatamente qual etapa foi confirmada e não infere consequência a partir de recibo técnico.
- **Tipo de tratamento:** Definição semântica + evidência externa + possível teste.
- **Limite residual atual:** PENDENTE. Nenhum efeito real foi comprovado.
- **Dependências e risco residual:** Depende de observabilidade e evidência do efeito; o receptor ou sistema externo pode não expor consequência material.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-10

- **Requisitos/escopo:** RD-09, RD-14.
- **Portões:** G171-04.
- **Cenários T172:** T172-02, T172-12.
- **Contraprovas CP172:** CP172-07, CP172-12.
- **Correções C172:** C172-09.
- **Problema:** Privacidade e reprodutibilidade aparecem em paralelo sem regra para retenção, expurgo, contestação e reconstrução.
- **Encaminhamento candidato:** Definir níveis de reprodução, prova residual, minimização, acesso, retenção e limites após expurgo; reconhecer impossibilidade legítima de reprodução integral.
- **Condição verificável de suficiência:** Cada nível declara dados retidos, finalidade, prazo, acesso e o que não pode ser reconstruído.
- **Tipo de tratamento:** Definição semântica + direitos/autoridade externa.
- **Limite residual atual:** PENDENTE. Nenhuma política de retenção foi aprovada.
- **Dependências e risco residual:** Depende de base legítima para retenção, expurgo, acesso e contestação; reprodutibilidade integral pode ser impossível.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-11

- **Requisitos/escopo:** RD-10.
- **Portões:** G171-06, G171-09.
- **Cenários T172:** T172-09, T172-10, T172-18.
- **Contraprovas CP172:** CP172-03, CP172-12.
- **Correções C172:** C172-03, C172-06.
- **Problema:** Modelo de ameaça pode virar checklist genérico sem adversário, ativo, capacidade, incentivo ou fronteira delimitados.
- **Encaminhamento candidato:** Identificar ativos, adversários, capacidades, incentivos, fronteiras de confiança, cenários e exclusões; ligar controles aos riscos.
- **Condição verificável de suficiência:** Modelo indica o que protege, contra quem, em qual cenário e quais ameaças ficam fora do escopo.
- **Tipo de tratamento:** Definição semântica + evidência de segurança + testes futuros.
- **Limite residual atual:** PENDENTE. Sem arquitetura implementada para avaliar controles.
- **Dependências e risco residual:** Depende de arquitetura, ativos, ameaças e controles concretos; sem implementação não se mede eficácia.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-12

- **Requisitos/escopo:** RD-11, RD-16.
- **Portões:** G171-01, G171-07, G171-08.
- **Cenários T172:** T172-16, T172-17.
- **Contraprovas CP172:** CP172-05, CP172-11.
- **Correções C172:** C172-04, C172-11, C172-16.
- **Problema:** Interoperabilidade pode ser tratada como benefício intrínseco mesmo sem consumidor ou necessidade demonstrada.
- **Encaminhamento candidato:** Exigir caso de uso, consumidor e falha concreta de coordenação; admitir não interoperar.
- **Condição verificável de suficiência:** Necessidade existe independentemente da arquitetura proposta e pode ser demonstrada por cenário identificado.
- **Tipo de tratamento:** Evidência + decisão autoral sobre escopo.
- **Limite residual atual:** PENDENTE. Consumidores e casos de uso não foram demonstrados.
- **Dependências e risco residual:** Depende de consumidor e necessidade que existam fora da arquitetura proposta; interoperabilidade pode não ser necessária.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-13

- **Requisitos/escopo:** RD-12, RD-15.
- **Portões:** G171-08.
- **Cenários T172:** T172-14, T172-22.
- **Contraprovas CP172:** CP172-22.
- **Correções C172:** C172-08.
- **Problema:** Custos enumerados sem horizonte temporal, custo de oportunidade, distribuição por ator ou responsável.
- **Encaminhamento candidato:** Registrar custo por ator, ciclo de vida, transição, manutenção, formação, observabilidade e externalidades.
- **Condição verificável de suficiência:** Comparação explicita quem paga, quem recebe benefício e quem suporta custos deslocados.
- **Tipo de tratamento:** Evidência externa + decisão de proporcionalidade.
- **Limite residual atual:** PENDENTE. Custos reais não foram mensurados.
- **Dependências e risco residual:** Depende de dados de custo e capacidade por ator e horizonte; custos desconhecidos não podem ser inventados.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-14

- **Requisitos/escopo:** RD-13.
- **Portões:** G171-05, G171-08.
- **Cenários T172:** T172-22.
- **Contraprovas CP172:** CP172-13.
- **Correções C172:** C172-08.
- **Problema:** Reversibilidade pode ser confundida com restauração técnica, embora danos humanos, reputacionais ou materiais possam permanecer.
- **Encaminhamento candidato:** Separar reversão técnica, reparação, compensação e dano residual; descrever o que não pode ser desfeito.
- **Condição verificável de suficiência:** Restauração de estado não é apresentada como reparação humana; danos irreversíveis são identificados.
- **Tipo de tratamento:** Definição semântica + direitos/decisão competente.
- **Limite residual atual:** PENDENTE. Danos e remédios não foram avaliados em caso real.
- **Dependências e risco residual:** Depende de natureza do dano e dos direitos envolvidos; compensação não desfaz dano irreversível.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-15

- **Requisitos/escopo:** RD-14.
- **Portões:** G171-04, G171-10.
- **Cenários T172:** T172-04, T172-08, T172-19.
- **Contraprovas CP172:** CP172-14, CP172-23.
- **Correções C172:** C172-05, C172-13.
- **Problema:** Contestabilidade formal pode existir sem acesso inteligível, proteção, prazo viável ou poder de alterar resultado.
- **Encaminhamento candidato:** Especificar inteligibilidade, acessibilidade, legitimidade, prazo, assistência, proteção contra retaliação, recurso e remédio.
- **Condição verificável de suficiência:** Contestação acessa informação suficiente e pode alterar ou reabrir avaliação quando justificado.
- **Tipo de tratamento:** Direitos/autoridade externa + desenho documental.
- **Limite residual atual:** PENDENTE. Processo de contestação não foi validado.
- **Dependências e risco residual:** Depende de canal acessível, proteção contra retaliação e poder de revisão; processo formal pode ser insuficiente.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-16

- **Requisitos/escopo:** RD-15.
- **Portões:** G171-08, G171-04.
- **Cenários T172:** T172-03, T172-22.
- **Contraprovas CP172:** CP172-22.
- **Correções C172:** C172-04, C172-08, C172-11, C172-16.
- **Problema:** Simplicidade pode favorecer solução barata internamente mesmo quando externaliza risco a terceiros.
- **Encaminhamento candidato:** Comparar simplicidade por custo e risco total, trabalho transferido e grupos não representados; usar mesma finalidade e cenário.
- **Condição verificável de suficiência:** Externalidades são visíveis e não são compensadas apenas por conveniência interna.
- **Tipo de tratamento:** Evidência + decisão autoral/autoridade competente.
- **Limite residual atual:** PENDENTE. Critérios de aceitabilidade não foram aprovados.
- **Dependências e risco residual:** Depende de avaliação de externalidades e de critério legítimo para dano residual; menor custo interno não prova proporcionalidade.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-17

- **Requisitos/escopo:** RD-16.
- **Portões:** G171-09.
- **Cenários T172:** T172-24, T172-13.
- **Contraprovas CP172:** CP172-16, CP172-24.
- **Correções C172:** C172-02, C172-07.
- **Problema:** Prontidão documental, protótipo, teste, operação e auditoria podem ser confundidos.
- **Encaminhamento candidato:** Definir artefatos e limites distintos para cada nível de prontidão; vedar extrapolação entre níveis.
- **Condição verificável de suficiência:** Toda alegação aponta evidência correspondente; divergência entre documento e implementação impede extrapolação.
- **Tipo de tratamento:** Evidência + implementação/teste futuros, se autorizados.
- **Limite residual atual:** PENDENTE. Prontidão operacional não foi alegada nem demonstrada.
- **Dependências e risco residual:** Depende de artefatos e verificações próprios de cada estágio; prontidão documental não atesta operação.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-18

- **Requisitos/escopo:** RD-01..RD-16.
- **Portões:** G171-08, G171-09, G171-10.
- **Cenários T172:** T172-21, T172-27.
- **Contraprovas CP172:** CP172-03, CP172-26, CP172-27.
- **Correções C172:** C172-03, C172-15.
- **Problema:** Requisitos sem prioridade explícita podem carregar pesos ocultos pela ordem, extensão ou preferência do avaliador.
- **Encaminhamento candidato:** Declarar ordem não ponderada; registrar critérios impeditivos, preferências, trade-offs, dissensos e responsável pela interpretação.
- **Condição verificável de suficiência:** É possível distinguir veto, preferência, incerteza e escolha normativa sem inferir pesos pelo texto ou por score disfarçado.
- **Tipo de tratamento:** Decisão autoral + documentação de dissenso.
- **Limite residual atual:** PENDENTE. Nenhuma hierarquia normativa foi definida.
- **Dependências e risco residual:** Depende de decisão normativa explícita e registro de dissenso; a ordem dos requisitos não define pesos.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-19

- **Requisitos/escopo:** G171-01..G171-10.
- **Portões:** G171-01 a G171-10.
- **Cenários T172:** T172-13, T172-15.
- **Contraprovas CP172:** CP172-15, CP172-23, CP172-24.
- **Correções C172:** C172-06, C172-07, C172-14.
- **Problema:** Dez portões sequenciais podem gerar dependência circular entre evidência, protótipo e autorização.
- **Encaminhamento candidato:** Tipar dependências, permitir evidência progressiva e etapas exploratórias limitadas sem efeitos externos, quando legitimamente autorizadas.
- **Condição verificável de suficiência:** Cada portão explicita pré-condições, evidência mínima, decisão que pode alterar, parada e possibilidade de avanço limitado.
- **Tipo de tratamento:** Definição processual + decisão autoral/autoridade.
- **Limite residual atual:** PENDENTE. Fluxo e portões não foram aprovados.
- **Dependências e risco residual:** Depende de autoridade para cada etapa e da tipagem das dependências; evidência progressiva não cria autorização.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-20

- **Requisitos/escopo:** RD-16.
- **Portões:** G171-07, G171-09.
- **Cenários T172:** T172-20, T172-24.
- **Contraprovas CP172:** CP172-15, CP172-16, CP172-17.
- **Correções C172:** C172-02, C172-14.
- **Problema:** Critérios de teste definidos antes da prontidão podem não cobrir riscos emergentes durante implementação.
- **Encaminhamento candidato:** Versionar critérios e permitir revisão quando surgirem riscos ou mudanças materiais; preservar critério anterior.
- **Condição verificável de suficiência:** Mudança material reabre o alcance afetado sem apagar histórico nem transferir prontidão entre versões.
- **Tipo de tratamento:** Definição documental + verificação futura.
- **Limite residual atual:** PENDENTE. Não há critérios de teste concretos.
- **Dependências e risco residual:** Depende de mudança material e de critério versionado; a revisão não pode revalidar automaticamente versões novas.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-21

- **Requisitos/escopo:** Seção 5; alternativas A–N.
- **Portões:** G171-08, G171-01.
- **Cenários T172:** T172-27, T172-28, T172-17.
- **Contraprovas CP172:** CP172-04, CP172-18.
- **Correções C172:** C172-04, C172-11, C172-15.
- **Problema:** Alternativas podem se sobrepor; tratá-las como opções mutuamente exclusivas cria falso dilema.
- **Encaminhamento candidato:** Comparar componentes e configurações concretas no mesmo nível de detalhe; reconhecer combinações sem presumir superioridade híbrida.
- **Condição verificável de suficiência:** Finalidade, horizonte, riscos, custos e evidências são comparáveis sem exigir exclusividade artificial.
- **Tipo de tratamento:** Definição metodológica + evidência comparativa.
- **Limite residual atual:** PENDENTE. Comparabilidade não foi demonstrada.
- **Dependências e risco residual:** Depende de especificidade comparável das alternativas e de possibilidade de combinação; nenhuma opção é presumida vencedora.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-22

- **Requisitos/escopo:** Seção 5, alternativa E.
- **Portões:** G171-04, G171-10, G171-09.
- **Cenários T172:** T172-05, T172-14.
- **Contraprovas CP172:** CP172-08, CP172-22.
- **Correções C172:** C172-05, C172-08.
- **Problema:** Revisão humana pode ser anunciada como salvaguarda sem capacidade, independência, tempo, competência ou autoridade.
- **Encaminhamento candidato:** Demonstrar formação, carga, independência, acesso a evidência, poder de discordar e responsabilidade do revisor.
- **Condição verificável de suficiência:** Revisor pode efetivamente alterar ou suspender decisão e possui recursos para não atuar como carimbo.
- **Tipo de tratamento:** Evidência operacional futura + autoridade.
- **Limite residual atual:** PENDENTE. Revisão humana substantiva não foi demonstrada.
- **Dependências e risco residual:** Depende de capacidade, independência e autoridade dos revisores; presença humana não é salvaguarda suficiente por si só.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-23

- **Requisitos/escopo:** Seção 5, alternativa D.
- **Portões:** G171-05, G171-07, G171-04.
- **Cenários T172:** T172-06, T172-12.
- **Contraprovas CP172:** CP172-07, CP172-21.
- **Correções C172:** C172-09, C172-10.
- **Problema:** Eventos e projeções podem ampliar retenção, exposição e divergência de projeções.
- **Encaminhamento candidato:** Justificar necessidade histórica, minimizar dados, definir expiração, reconciliação e projeções obsoletas; separar confirmação de efeito.
- **Condição verificável de suficiência:** Trilha registra o necessário sem retenção extensiva presumida; projeções não são tratadas como efeito observado.
- **Tipo de tratamento:** Definição semântica + evidência + testes futuros.
- **Limite residual atual:** PENDENTE. Alternativa não selecionada ou validada.
- **Dependências e risco residual:** Depende de necessidade histórica, regras de retenção e observação externa; eventos não provam consequência e aumentam superfície de exposição.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-24

- **Requisitos/escopo:** Seção 5, alternativa B.
- **Portões:** G171-02, G171-07.
- **Cenários T172:** T172-16, T172-17, T172-27.
- **Contraprovas CP172:** CP172-04, CP172-05, CP172-11.
- **Correções C172:** C172-01, C172-16.
- **Problema:** Contexto integrado pode impor esquema universal rígido e categorias inadequadas a domínios locais.
- **Encaminhamento candidato:** Separar semântica nuclear comum, vocabulário de tradução e extensões locais; permitir recusa justificada de campo inadequado.
- **Condição verificável de suficiência:** Domínio local representa o caso sem adotar categorias universais sem sentido; núcleo comum tem semântica compartilhada demonstrável.
- **Tipo de tratamento:** Definição semântica + validação por domínio futuro.
- **Limite residual atual:** PENDENTE. Núcleo integrado não aprovado.
- **Dependências e risco residual:** Depende de semântica comum demonstrada entre domínios; campos universais podem ser inadequados ou perder significado.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-25

- **Requisitos/escopo:** Seção 5, alternativa C.
- **Portões:** G171-07, G171-06, G171-09.
- **Cenários T172:** T172-09, T172-10, T172-14, T172-27.
- **Contraprovas CP172:** CP172-09, CP172-21.
- **Correções C172:** C172-02, C172-16.
- **Problema:** Extensões tipadas podem explodir em combinações incompatíveis e transferir complexidade aos consumidores.
- **Encaminhamento candidato:** Limitar perfis suportados, declarar pré-requisitos, compatibilidade, negociação, fallback e comportamento diante de extensão desconhecida.
- **Condição verificável de suficiência:** Consumidores não ignoram restrição crítica nem bloqueiam indiscriminadamente; complexidade adicional tem necessidade demonstrada.
- **Tipo de tratamento:** Definição + implementação/testes futuros.
- **Limite residual atual:** PENDENTE. Extensões não foram implementadas ou testadas.
- **Dependências e risco residual:** Depende de negociação de perfis, compatibilidade e testes de consumidores; combinações não previstas permanecem risco.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-26

- **Requisitos/escopo:** Alternativa N, RD-15.
- **Portões:** G171-01, G171-08.
- **Cenários T172:** T172-26.
- **Contraprovas CP172:** CP172-10.
- **Correções C172:** C172-11, C172-12.
- **Problema:** Não integrar pode tornar-se inércia ou justificativa permanente para não corrigir falhas de coordenação.
- **Encaminhamento candidato:** Definir gatilhos observáveis, responsável, horizonte e condição de reavaliação, sem impor integração automática.
- **Condição verificável de suficiência:** Adiamento tem razão, escopo e gatilho de revisão explícitos; não é inércia silenciosa.
- **Tipo de tratamento:** Decisão autoral + evidência de acompanhamento.
- **Limite residual atual:** PENDENTE. Gatilhos não aprovados.
- **Dependências e risco residual:** Depende de gatilhos verificáveis e decisão autoral; adiamento não significa aprovação nem obrigação futura de integrar.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-27

- **Requisitos/escopo:** Seção 6, regras 1–8.
- **Portões:** G171-08, G171-10, G171-09.
- **Cenários T172:** T172-21, T172-27.
- **Contraprovas CP172:** CP172-03, CP172-04, CP172-26, CP172-27.
- **Correções C172:** C172-03, C172-04, C172-15.
- **Problema:** Rejeitar score automático não elimina decisão multicritério e pesos subjetivos ocultos.
- **Encaminhamento candidato:** Registrar critérios não compensáveis, preferências, trade-offs, dissenso e identidade do decisor; evitar score ou pesos implícitos.
- **Condição verificável de suficiência:** Decisão reconstruível em razões e desacordos, sem inferir peso da ordem ou extensão textual.
- **Tipo de tratamento:** Decisão autoral + registro de razões.
- **Limite residual atual:** PENDENTE. Sem decisão multicritério aprovada.
- **Dependências e risco residual:** Depende de razões, responsável e autoridade para escolhas multicritério; documentação não remove trade-offs normativos.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-28

- **Requisitos/escopo:** Seção 6, regra 3.
- **Portões:** G171-04, G171-06, G171-09, G171-10.
- **Cenários T172:** T172-15, T172-18, T172-21.
- **Contraprovas CP172:** CP172-02, CP172-12, CP172-23, CP172-27.
- **Correções C172:** C172-03, C172-05, C172-11.
- **Problema:** Falha crítica não tem método de classificação e pode permitir veto arbitrário ou minimizar risco inconveniente.
- **Encaminhamento candidato:** Definir processo contextual, evidência mínima, contestação, dissenso e revisão proporcional; não converter adjetivo em veto automático.
- **Condição verificável de suficiência:** Classificação identifica dano, contexto, evidência, incerteza, responsável e forma de revisão.
- **Tipo de tratamento:** Decisão autoral/autoridade externa + evidência.
- **Limite residual atual:** PENDENTE. Sem escala aprovada ou risco medido.
- **Dependências e risco residual:** Depende de critério legítimo para classificar gravidade e evidência; discordância pode permanecer sem desempate legítimo.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-29

- **Requisitos/escopo:** Seção 6, regra 4.
- **Portões:** G171-02, G171-03, G171-04, G171-08.
- **Cenários T172:** T172-07, T172-23.
- **Contraprovas CP172:** CP172-09, CP172-25, CP172-27.
- **Correções C172:** C172-03, C172-04, C172-08.
- **Problema:** Agregações por subgrupo também podem escolher categorias convenientes ou ocultar resultados.
- **Encaminhamento candidato:** Preservar desagregação necessária, justificar agrupamentos e denominadores, indicar categorias ausentes e incerteza com respeito à minimização.
- **Condição verificável de suficiência:** Mudanças no universo e exclusões ficam visíveis; resultados agregados não ocultam dano concentrado.
- **Tipo de tratamento:** Definição semântica + evidência + direitos.
- **Limite residual atual:** PENDENTE. Nenhum conjunto de dados foi avaliado.
- **Dependências e risco residual:** Depende de denominadores, categorias, privacidade e dados desagregados; agregação pode esconder concentração de dano.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-30

- **Requisitos/escopo:** G171-08, RD-12, RD-15.
- **Portões:** G171-08, G171-01.
- **Cenários T172:** T172-03, T172-14, T172-22.
- **Contraprovas CP172:** CP172-04, CP172-22.
- **Correções C172:** C172-04, C172-08, C172-11.
- **Problema:** Alternativa local pode ser comparada com requisitos mais brandos que os aplicados à integração.
- **Encaminhamento candidato:** Aplicar mesma finalidade, cenário, horizonte, direitos, custos e padrão de evidência a todas as alternativas.
- **Condição verificável de suficiência:** A comparação é simétrica; lacunas de evidência são declaradas e não preenchidas por presunção.
- **Tipo de tratamento:** Definição metodológica + evidência comparativa.
- **Limite residual atual:** PENDENTE. Comparação continua exploratória.
- **Dependências e risco residual:** Depende de cenário, horizonte e critérios comuns para alternativas; comparabilidade metodológica não elimina diferenças substantivas.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-31

- **Requisitos/escopo:** G171-04, RD-09, RD-14.
- **Portões:** G171-04, G171-10.
- **Cenários T172:** T172-04, T172-08, T172-19, T172-20.
- **Contraprovas CP172:** CP172-07, CP172-14, CP172-23, CP172-30.
- **Correções C172:** C172-05, C172-09, C172-13.
- **Problema:** Direitos podem ser declarados satisfeitos por análise interna sem consulta ou autoridade competente quando necessárias.
- **Encaminhamento candidato:** Distinguir triagem interna, consulta aos afetados, parecer especializado e decisão legal competente.
- **Condição verificável de suficiência:** A matriz não declara direitos satisfeitos apenas por análise interna quando consulta ou competência externa forem exigidas.
- **Tipo de tratamento:** Autoridade externa + direitos + evidência.
- **Limite residual atual:** PENDENTE. Avaliação externa não realizada.
- **Dependências e risco residual:** Depende de jurisdição, domínio e participação necessária; nenhuma conformidade legal foi avaliada nesta revisão.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-32

- **Requisitos/escopo:** Seções 8–9, dependências.
- **Portões:** G171-02, G171-03, G171-04, G171-09, G171-10.
- **Cenários T172:** T172-13, T172-15, T172-21.
- **Contraprovas CP172:** CP172-15, CP172-18.
- **Correções C172:** C172-06, C172-07.
- **Problema:** Dependências transversais não têm regra para ciclos, dependências negativas e conflitos entre obrigações.
- **Encaminhamento candidato:** Criar mapa tipado de dependências positivas, negativas, condicionais e circulares; admitir incompatibilidade não resolvida.
- **Condição verificável de suficiência:** Cada dependência declara direção, condição, efeito e evidência; ciclos são identificados sem resolução presumida.
- **Tipo de tratamento:** Definição semântica + revisão de evidência.
- **Limite residual atual:** PENDENTE. Mapa não validado em domínio real.
- **Dependências e risco residual:** Depende de dependências tipadas e contexto mutável; podem existir ciclos ou relações ainda não imaginadas.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-33

- **Requisitos/escopo:** Seção 9, critérios de fechamento.
- **Portões:** G171-03, G171-09.
- **Cenários T172:** T172-21, T172-25.
- **Contraprovas CP172:** CP172-06, CP172-20, CP172-26.
- **Correções C172:** C172-14, C172-15.
- **Problema:** Critérios de fechamento documental podem premiar redação completa baseada em contraprovas escolhidas pelo próprio proponente.
- **Encaminhamento candidato:** Separar contraprova do proponente, revisão adversarial independente e evidência empírica; identificar seleção e autoria dos casos.
- **Condição verificável de suficiência:** Não se afirma suficiência apenas com cenários próprios; dissenso e revisão independente são atribuídos corretamente.
- **Tipo de tratamento:** Evidência externa/revisão independente proporcional.
- **Limite residual atual:** PENDENTE. Contraprovas continuam conceituais e internas.
- **Dependências e risco residual:** Depende de revisão adversarial com independência proporcional; contraprovas conceituais não substituem evidência empírica.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-34

- **Requisitos/escopo:** Seção 10, perguntas ao autor.
- **Portões:** G171-01, G171-10.
- **Cenários T172:** T172-13, T172-15.
- **Contraprovas CP172:** CP172-10, CP172-24.
- **Correções C172:** C172-02, C172-07.
- **Problema:** Perguntas ao autor podem ser interpretadas como obrigação de decidir tudo antes de pesquisa limitada.
- **Encaminhamento candidato:** Separar decisões normativas indispensáveis de perguntas exploratórias; permitir pesquisa não normativa sob limites expressos.
- **Condição verificável de suficiência:** Investigação pode gerar conhecimento sem escolher arquitetura, desde que finalidade, autoridade, escopo e proibições estejam delimitados.
- **Tipo de tratamento:** Decisão autoral + autorização pertinente.
- **Limite residual atual:** PENDENTE. Nenhuma exploração operacional autorizada.
- **Dependências e risco residual:** Depende da fronteira entre exploração e ação material, além de autorização; pesquisa limitada não é permissão operacional automática.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-35

- **Requisitos/escopo:** Seções 11–12, checks autorreferentes.
- **Portões:** G171-03, G171-09.
- **Cenários T172:** T172-24, T172-25.
- **Contraprovas CP172:** CP172-06, CP172-20.
- **Correções C172:** C172-02, C172-14, C172-15.
- **Problema:** Checks documentais são autorreferentes e podem afirmar completude sem protocolo independente.
- **Encaminhamento candidato:** Classificar checks mecânicos, revisão lógica interna, reprodução por terceiro e auditoria independente; declarar objeto, método e limite.
- **Condição verificável de suficiência:** Contagem, presença textual e recuperação de arquivo não são apresentadas como prova de eficácia, segurança ou suficiência.
- **Tipo de tratamento:** Correção documental + evidência/revisão externa.
- **Limite residual atual:** PENDENTE. Apenas verificações documentais internas podem ser declaradas.
- **Dependências e risco residual:** Depende de reprodução por terceiros e escopo dos checks; inspeção documental interna não equivale a auditoria independente.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-36

- **Requisitos/escopo:** Método inteiro; atores e danos ausentes.
- **Portões:** G171-02, G171-04, G171-10.
- **Cenários T172:** T172-19, T172-25, T172-28.
- **Contraprovas CP172:** CP172-14, CP172-19, CP172-28, CP172-29.
- **Correções C172:** C172-01, C172-13, C172-16.
- **Problema:** Enquadramento pode omitir alternativas, atores ou danos que não cabem nas categorias atuais.
- **Encaminhamento candidato:** Permitir categorias novas, registrar desconhecidos e contestar universo, finalidade e taxonomia; preservar histórico das mudanças.
- **Condição verificável de suficiência:** Categoria emergente pode ser registrada sem encaixe forçado; revisão do enquadramento explica a alteração.
- **Tipo de tratamento:** Definição semântica + direitos + revisão contínua.
- **Limite residual atual:** PENDENTE. Abertura de categoria ainda não foi exercitada em domínio real.
- **Dependências e risco residual:** Depende de canal para atores afetados e categorias emergentes; qualquer taxonomia continua incompleta e contestável.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-37

- **Requisitos/escopo:** Método inteiro; viés de confirmação.
- **Portões:** G171-03, G171-09.
- **Cenários T172:** T172-11, T172-19, T172-25.
- **Contraprovas CP172:** CP172-06, CP172-20.
- **Correções C172:** C172-13, C172-14, C172-15.
- **Problema:** Cenários gerados a partir do vocabulário existente podem não revelar falhas fora desse vocabulário.
- **Encaminhamento candidato:** Incluir perguntas abertas, fontes externas pertinentes e registro de quem selecionou casos; permitir invalidar a taxonomia.
- **Condição verificável de suficiência:** Revisão registra limites da amostragem e não declara completude por cobrir somente itens conhecidos.
- **Tipo de tratamento:** Evidência externa + revisão independente proporcional.
- **Limite residual atual:** PENDENTE. Revisão permanece interna e documental.
- **Dependências e risco residual:** Depende de fontes e revisores não subordinados ao mesmo enquadramento; a revisão interna não elimina viés de confirmação.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-38

- **Requisitos/escopo:** RD-05, RD-11, RD-16.
- **Portões:** G171-07, G171-09, G171-10.
- **Cenários T172:** T172-20.
- **Contraprovas CP172:** CP172-17.
- **Correções C172:** C172-02, C172-12.
- **Problema:** Critérios podem envelhecer com mudanças tecnológicas, jurídicas, sociais e operacionais.
- **Encaminhamento candidato:** Definir validade temporal, eventos de reexame e versionamento; não reaproveitar conformidade passada após mudança material.
- **Condição verificável de suficiência:** Decisão indica data, versão, escopo e gatilhos; mudança relevante aciona exame delimitado.
- **Tipo de tratamento:** Definição + evidência atualizada + autoridade.
- **Limite residual atual:** PENDENTE. Nenhum ciclo de revisão foi aprovado.
- **Dependências e risco residual:** Depende de atualização contextual e autoridade competente; validade passada não prova adequação presente.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-39

- **Requisitos/escopo:** G171-01..10; risco de burocracia.
- **Portões:** G171-01 a G171-10.
- **Cenários T172:** T172-14, T172-26.
- **Contraprovas CP172:** CP172-15.
- **Correções C172:** C172-12, C172-14.
- **Problema:** Portões podem virar burocracia com documentos produzidos para satisfazer forma sem alterar risco real.
- **Encaminhamento candidato:** Vincular cada portão à decisão que pode mudar; retirar exigências sem consequência decisória demonstrável.
- **Condição verificável de suficiência:** Cada evidência tem pergunta, responsável, custo, condição de suficiência e condição de parada.
- **Tipo de tratamento:** Correção processual + decisão autoral.
- **Limite residual atual:** PENDENTE. Nenhum portão é gate operacional aprovado.
- **Dependências e risco residual:** Depende de mostrar consequência decisória para cada portão; simplificação não pode eliminar salvaguardas necessárias.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

### A172-40

- **Requisitos/escopo:** Decisão final; nenhuma alternativa avança.
- **Portões:** G171-01 a G171-10.
- **Cenários T172:** T172-01, T172-13, T172-15, T172-28.
- **Contraprovas CP172:** CP172-12, CP172-18, CP172-24.
- **Correções C172:** C172-02, C172-03, C172-06, C172-07, C172-11.
- **Problema:** Falta regra explícita para concluir que nenhuma alternativa avança quando todas falham, são incomparáveis ou carecem de evidência.
- **Encaminhamento candidato:** Reconhecer saídas contextuais: avanço limitado, exploração autorizada, evidência insuficiente, incompatibilidade, suspensão, rejeição/adiamento e indeterminação.
- **Condição verificável de suficiência:** Resultado registra finalidade, escopo, autoridade, razões, evidência, dissenso, risco residual e gatilho de revisão; não cria algoritmo universal.
- **Tipo de tratamento:** Decisão autoral + autoridade competente + evidência proporcional.
- **Limite residual atual:** PENDENTE. Estados são candidatos, não política aprovada.
- **Dependências e risco residual:** Depende de finalidade, autoridade, evidência, capacidade e aceitabilidade do risco; nenhuma regra automática decide avanço ou rejeição.
- **Situação:** PENDENTE — encaminhamento candidato documentado; nenhum fechamento formal.

## 5. Rastreabilidade das 16 correções candidatas C172

A relação é muitos-para-muitos: uma correção pode ajudar vários achados e um achado pode depender de várias correções. Associação não significa aprovação ou suficiência.

| Correção | Conteúdo recuperado do Caderno 172 | Achados relacionados | Limite |
|---|---|---|---|
| C172-01 | Glossário de finalidade, unidade, universo, fronteira, efeito e consequência. | A172-01, 03, 04, 05, 06, 24, 36. | Exige exemplos e validação contextual. |
| C172-02 | Separar prontidão documental, exploração, protótipo, teste, operação e auditoria. | A172-02, 09, 17, 20, 22, 35, 40. | Não substitui autorização, teste ou operação real. |
| C172-03 | Registrar critérios impeditivos e preferências, sem pesos ocultos. | A172-11, 18, 27, 28, 29. | Classificações e trade-offs continuam normativos. |
| C172-04 | Aplicar mesmos cenários, horizonte e direitos a todas as alternativas. | A172-01, 12, 16, 18, 21, 27, 29, 30. | Simetria não torna riscos qualitativamente iguais. |
| C172-05 | Distinguir autoridade autoral, governança, competência operacional, direitos e autoridade legal. | A172-05, 07, 15, 22, 28, 31. | Competência legal depende do domínio e da jurisdição. |
| C172-06 | Estabelecer processo para incompatibilidades e dependências circulares. | A172-11, 19, 28, 32, 40. | Um ciclo pode continuar sem solução legítima. |
| C172-07 | Permitir evidência progressiva por etapa limitada e reversível. | A172-02, 17, 19, 34, 40. | Exploração exige autorização e limites. |
| C172-08 | Explicitar custos e riscos externalizados por ator e grupo afetado. | A172-05, 13, 14, 16, 22, 29, 30. | Valores reais exigem dados; não inventar custos. |
| C172-09 | Definir níveis de reprodução compatíveis com minimização e expurgo. | A172-04, 08, 10, 23, 31. | Não promete reconstrução quando retenção é vedada. |
| C172-10 | Distinguir confirmação técnica de efeito e consequência observada. | A172-09, 23. | Consequência exige evidência própria. |
| C172-11 | Permitir incomparabilidade, indeterminação, suspensão e não avanço. | A172-01, 12, 16, 21, 26, 28, 30, 40. | Estados não são ordem linear ou decisão automática. |
| C172-12 | Definir gatilhos de reavaliação para não adoção/adiamento. | A172-26, 38, 39. | Não pode impor integração automática. |
| C172-13 | Permitir categorias ausentes e contestação do enquadramento. | A172-05, 15, 31, 36, 37. | Participação pode exigir consulta e proteção. |
| C172-14 | Exigir que cada portão tenha consequência decisória identificável. | A172-19, 20, 33, 35, 39. | Não converter portão em burocracia ou aprovação automática. |
| C172-15 | Registrar dissenso e incerteza sem simular consenso. | A172-04, 18, 21, 27, 28, 33, 35, 37. | Registrar dissenso não resolve o conflito. |
| C172-16 | Limitar requisitos e extensões ao propósito demonstrado. | A172-01, 05, 06, 12, 16, 24, 25, 36. | Proporcionalidade depende de finalidade e evidência. |

## 6. Cobertura dos 28 cenários T172

“Cobertura” significa referência documental, não execução.

| Cenário | Achados relacionados |
|---|---|
| T172-01 | A172-01, 02, 40 |
| T172-02 | A172-10, 23, 31 |
| T172-03 | A172-05, 16, 30 |
| T172-04 | A172-07, 15, 31 |
| T172-05 | A172-22, 28 |
| T172-06 | A172-09, 23, 24 |
| T172-07 | A172-03, 29, 30 |
| T172-08 | A172-05, 15, 36 |
| T172-09 | A172-11, 25 |
| T172-10 | A172-11, 25 |
| T172-11 | A172-04, 08, 33, 37 |
| T172-12 | A172-10, 31, 33 |
| T172-13 | A172-02, 19, 34, 40 |
| T172-14 | A172-13, 16, 22, 25 |
| T172-15 | A172-07, 15, 28, 40 |
| T172-16 | A172-01, 12, 16, 24 |
| T172-17 | A172-12, 18, 21 |
| T172-18 | A172-11, 28, 40 |
| T172-19 | A172-05, 15, 36, 37 |
| T172-20 | A172-31, 38 |
| T172-21 | A172-18, 28, 33 |
| T172-22 | A172-13, 14, 16 |
| T172-23 | A172-05, 15, 29 |
| T172-24 | A172-02, 17, 20, 35 |
| T172-25 | A172-25, 36, 37 |
| T172-26 | A172-26, 34, 39 |
| T172-27 | A172-18, 21, 24, 25 |
| T172-28 | A172-01, 21, 40 |

## 7. Cobertura das 30 contraprovas CP172

| Contraprova | Achados relacionados |
|---|---|
| CP172-01 | A172-03, 18 |
| CP172-02 | A172-07, 28, 31 |
| CP172-03 | A172-11, 18, 27 |
| CP172-04 | A172-21, 22, 24 |
| CP172-05 | A172-12, 18, 21, 24 |
| CP172-06 | A172-04, 08, 33, 35, 37 |
| CP172-07 | A172-10, 23, 31 |
| CP172-08 | A172-22 |
| CP172-09 | A172-25, 29, 30 |
| CP172-10 | A172-02, 26, 34 |
| CP172-11 | A172-12, 21, 24, 30 |
| CP172-12 | A172-11, 28, 40 |
| CP172-13 | A172-14, 16 |
| CP172-14 | A172-05, 15, 36 |
| CP172-15 | A172-19, 20, 39 |
| CP172-16 | A172-02, 17, 20, 35 |
| CP172-17 | A172-06, 38 |
| CP172-18 | A172-21, 28, 40 |
| CP172-19 | A172-25, 36 |
| CP172-20 | A172-33, 35, 37 |
| CP172-21 | A172-23, 25 |
| CP172-22 | A172-13, 16 |
| CP172-23 | A172-07, 15, 28, 31 |
| CP172-24 | A172-02, 17, 40 |
| CP172-25 | A172-29 |
| CP172-26 | A172-18, 28, 33 |
| CP172-27 | A172-18, 29 |
| CP172-28 | A172-01, 05, 36 |
| CP172-29 | A172-01, 05, 14, 36 |
| CP172-30 | A172-07, 22, 31 |

## 8. Dependências e conflitos entre correções

1. **C172-01 + C172-16:** glossário e limitação por finalidade podem reduzir universalização, mas um vocabulário comum rígido pode contrariar extensões locais.
2. **C172-02 + C172-07 + C172-14:** níveis de prontidão, evidência progressiva e consequência dos portões podem reduzir ciclos; uma etapa exploratória mal delimitada pode virar autorização informal para efeitos externos.
3. **C172-03 + C172-04 + C172-15:** critérios, comparação simétrica e dissenso combatem pesos ocultos, mas podem ampliar documentação sem tornar uma decisão legítima.
4. **C172-05 + C172-13:** autoridade e contestação exigem representar pessoas afetadas; participação deve respeitar minimização e proteção.
5. **C172-06 + C172-07:** evidência progressiva pode ajudar em ciclos, mas pesquisa ou urgência não criam autorização automaticamente.
6. **C172-08 + C172-09:** custos externalizados e reprodutibilidade entram em tensão com privacidade e expurgo.
7. **C172-10 + C172-02:** confirmação técnica e prontidão devem permanecer separadas; logs não provam consequência.
8. **C172-11 + C172-12:** não avanço e reavaliação equilibram inércia e integração prematura; gatilhos não podem impor integração automática.
9. **C172-13 + C172-15:** categorias ausentes e dissenso evitam falso consenso; excesso de categorias pode tornar a taxonomia impraticável.
10. **C172-14 + C172-06:** portões com consequência e dependências tipadas podem reduzir burocracia, mas também produzir protocolo rígido sem validação.
11. **C172-16 + C172-08:** limitar a arquitetura ao propósito pode reduzir custos, mas simplicidade não pode externalizar risco.
12. **C172-02 + C172-03 + C172-11:** níveis de prontidão e indeterminação devem impedir tanto avanço por narrativa quanto bloqueio eterno por evidência impossível.

Essas composições são hipóteses para revisão posterior; não demonstram que as correções funcionem em conjunto ou sejam exaustivas.

## 9. Condições para eventual tratamento suficiente

Um achado só poderá ser candidato a fechamento documental quando: (a) a falha estiver precisamente formulada; (b) a correção estiver ligada ao trecho ou contrato correspondente; (c) as contraprovas forem examinadas com limites; (d) dependências e conflitos estiverem registrados; (e) termos semânticos tiverem definição contextual; (f) evidências tiverem fonte, método, escopo e limite; (g) escolhas normativas forem separadas de fatos; (h) autoridade do autor e competências externas não forem presumidas; (i) necessidades de implementação/teste permanecerem explícitas; e (j) riscos residuais e reabertura estiverem descritos.

Mesmo esses critérios permitiriam apenas propor um estado documental. Não significam implementação, segurança, conformidade legal, validação operacional ou aprovação arquitetural.

## 10. Critérios de parada, reabertura e não encerramento

A matriz deve parar quando houver evidência indispensável ausente, semântica não delimitada, conflito de autoridade ou direitos, categoria afetada ausente, incompatibilidade entre correções, ciclo sem investigação legitimamente autorizada, falta de capacidade, alternativas incomparáveis, benefício não demonstrado, divergência entre documento e implementação, mudança de contexto ou contraprova relevante sem resposta.

A reabertura deve ser proporcional ao alcance afetado. Nova evidência não apaga versões anteriores: registra qual afirmação, objeto, período, grupo ou decisão foi atingido. Ausência de resposta não se converte em zero, aprovação ou encerramento.

## 11. Correção processual da lacuna G171

A inspeção do arquivo 172 encontrou sete IDs individualizados; G171-02, G171-05 e G171-07 estavam ausentes como referências individuais. A matriz 173 corrige isso prospectivamente, sem alterar o arquivo histórico.

Procedimento candidato para revisões futuras:
1. recuperar a versão exata do documento que define os portões;
2. extrair IDs e significados da fonte;
3. distinguir referência a intervalo de referências individuais;
4. criar tabela com uma linha por portão;
5. relacionar cada portão a achados ou declarar não aplicabilidade;
6. não declarar cobertura integral com base apenas em referência agregada;
7. registrar divergências entre cobertura textual e análise realizada.

Isso corrige rastreabilidade, mas não certifica adequação, completude ou aprovação dos portões.

## 12. Estado consolidado desta etapa

- 40/40 achados A172 individualizados.
- 16/16 correções C172 relacionadas a achados.
- 28/28 cenários T172 mapeados.
- 30/30 contraprovas CP172 mapeadas.
- 10/10 portões G171 recuperados e descritos individualmente.
- Lacuna textual de G171-02, G171-05 e G171-07 identificada e corrigida prospectivamente.
- Nenhum achado A172 formalmente fechado.
- Nenhuma correção C172 aprovada.
- Nenhum requisito RD certificado como suficiente.
- Nenhum portão aprovado ou convertido em gate operacional.
- Nenhuma arquitetura escolhida ou aprovada.
- Nenhuma decisão normativa tomada em nome do autor.
- Nenhum fixture, código, teste, simulação, benchmark ou experimento criado ou executado.
- Nenhuma validação operacional, jurídica, de segurança ou auditoria independente alegada.

As contagens são verificações de estrutura documental, não prova de qualidade operacional.

## 13. Preservação histórica e continuidade

Fórmulas 001–122 e Cadernos Técnicos Experimentais 001–172 permanecem preservados como registros anteriores. Este Caderno 173 é aditivo: não substitui, apaga, renumera ou reescreve registros precedentes.

**P143-01:** permanece N2 — candidata documental em revisão; este caderno não altera sua classificação.

**Próxima etapa sugerida:** Caderno Técnico Experimental 174 — revisão adversarial da matriz 173, procurando mapeamentos indevidos, correções que tratem sintomas sem causas, conflitos entre estados, critérios de suficiência impossíveis e dependências ocultas. A revisão deverá verificar se algum achado A172 foi associado a portão, cenário ou correção sem sustentação textual.

**Princípio de continuidade:** corrigir a rastreabilidade sem converter documentação em prova de funcionamento. O sistema deve registrar limites, discordâncias e pendências sem inventar consenso, autoridade, evidência ou fechamento.
