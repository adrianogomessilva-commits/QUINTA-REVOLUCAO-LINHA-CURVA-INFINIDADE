# Caderno Técnico Experimental 098 — Errata controlada para os achados do Caderno 097

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, organização e formalização:** ChatGPT (GPT-6)  
**Natureza:** proposta documental controlada; não aprovada, não congelada e não implementada  
**Base:** Cadernos 072, 084, 090–097

## 1. Objetivo e limites

Esta errata responde documentalmente aos dez achados A097-01 a A097-10. Não escolhe silenciosamente decisões que dependem do autor, arquitetura ou governança. Em particular, a política de duplicatas globais ou por objeto permanece como decisão aberta.

Não foram executados parser, fixtures, testes automatizados, fuzzing, benchmarks, comparação diferencial ou auditoria independente. Fixtures dos Cadernos 095–097 continuam não executados. Nenhum estado novo de pacote é criado; o catálogo permanece o do Caderno 072. Fórmulas 001–122, Cadernos 001–097 e condições matemáticas LP/Farkas permanecem preservados.

## 2. E098-01 — Contrato abstrato de framing (responde A097-01)

Separar três fontes:
1. **Comprimento declarado pelo conteúdo:** valor presente no pacote; não confiável até validação e nunca prova o tamanho real.
2. **Comprimento da unidade enquadrada:** tamanho informado pela camada de framing; só pode ser evidência se o adaptador explicar como o vinculou à unidade efetivamente entregue.
3. **Octetos efetivamente entregues:** sequência recebida pelo parser, contada pelo adaptador com offsets relativos ao início da unidade.

O adaptador deve registrar identidade/versão, unidade, origem do comprimento, comprimento declarado, octetos entregues, evento terminal e divergências. Desconhecido permanece desconhecido.

Interface abstrata proposta:
- MESSAGE_DATA(bytes): entrega octetos da unidade atual.
- END_OF_MESSAGE: confirma o fim da unidade lógica.
- END_OF_FRAME: encerra um fragmento, não necessariamente a mensagem.
- END_OF_STREAM: encerra o fluxo subjacente.
- FRAMING_ERROR(reason): informa inconsistência do enquadramento.
- TRANSPORT_ERROR(reason), TIMEOUT e CANCELLED: eventos distintos, nenhum equivale a término normal.

Esses nomes são eventos de interface, não estados novos do catálogo 072.

O comprimento declarado pelo pacote nunca autentica o framing. B continua sendo o máximo de octetos aceitos pelo parser por unidade. Se o adaptador confiável informa previamente comprimento maior que B, não entregar octetos além do orçamento nem alegar validação integral. Se B octetos são entregues e END_OF_MESSAGE é emitido, a unidade pode ser avaliada integralmente dentro do orçamento. Se B octetos são entregues sem término demonstrado, não presumir completude.

Divergência entre comprimento de framing e octetos entregues exige FRAMING_ERROR. Não converter automaticamente falha de transporte em REJECTED_MALFORMED. Transporte, autenticação do framing, fragmentação e concatenação concretos permanecem pendentes; portanto A097-01 fica apenas parcialmente especificado.

## 3. E098-02 — Término de mensagem, frame, stream e interrupção (responde A097-02)

- END_OF_MESSAGE: fim da unidade lógica validada.
- END_OF_FRAME: fim de fragmento.
- END_OF_STREAM: fim do fluxo; só encerra mensagem se o adaptador o mapear justificadamente.
- TIMEOUT: prazo expirado, não é EOF.
- CANCELLED: interrupção solicitada, não é EOF.
- TRANSPORT_ERROR: falha, não é término normal.

Uma mensagem pode ocupar vários frames. Os octetos devem ser concatenados na ordem protocolar, e B é contado por mensagem, não reiniciado por frame. Em streams com várias mensagens, cada unidade deve possuir delimitação independente.

Se término e comprimento declarado entrarem em conflito, emitir falha de framing e não afirmar mensagem completa. Timeout, cancelamento ou erro antes de END_OF_MESSAGE interrompem a execução sem tratar o prefixo como documento completo. A precedência de erro de conteúdo já demonstrado no prefixo deve constar da futura tabela normativa.

## 4. E098-03 — Bootstrap fixo e não selecionável pelo pacote (responde A097-03)

Separar:
- **Bootstrap do verificador:** núcleo incorporado ao build, identificado por versão e não selecionável pelo pacote.
- **Perfil semântico:** configuração posterior, usada após fases genéricas.
- **Configuração operacional:** parâmetros locais, sem poder de redefinir regras normativas silenciosamente.

O núcleo incorporado deverá fixar identificador/versão, codificação, gramática mínima, limites de leitura/memória, seleção de perfil, tratamento de versão desconhecida e identidade do build. Não pode depender de perfil externo para interpretar a própria estrutura. O pacote não pode fornecer caminho, URL, chave, algoritmo ou substituto do bootstrap.

Se o núcleo não puder ser identificado ou estiver inconsistente, o verificador não inicia a validação. Trata-se de falha de prontidão/configuração, não de resultado matemático. Bytes, campos, gramática e valores concretos do bootstrap ainda precisam de especificação dedicada. E0a permanece bloqueado.

## 5. E098-04 — Snapshot e runtime efetivamente carregado (responde A097-04)

Distinguir quatro conjuntos:
1. **Declarado:** dependências previstas.
2. **Materializado:** conteúdo capturado antes da execução.
3. **Carregado:** código, bibliotecas, módulos e dados efetivamente carregados.
4. **Consultado em runtime:** configurações, variáveis, arquivos, serviços e recursos acessados durante a execução.

Identidade dos arquivos materializados não prova, por si só, identidade integral do processo. A alegação de identidade integral exige vínculo verificável entre build executado e componentes efetivamente carregados/consultados.

Política arquitetural preferencial: conjunto fechado de dependências previamente materializadas e ausência de carregamento dinâmico não declarado. Se módulos dinâmicos forem necessários, cada carregamento deve ser registrado e vinculado ao conteúdo efetivo. Se não houver prova do runtime completo, limitar o relatório à identidade dos artefatos materializados.

Loader, ambiente, sistema operacional, bibliotecas e atestação permanecem pendentes. Nenhuma garantia foi implementada.

## 6. E098-05 — Política de chaves duplicadas: decisão explícita pendente (responde A097-05)

O conflito entre Caderno 084 e 096 não pode ser resolvido pela interpretação da palavra “global”. Permanecem duas opções:

**Política A — unicidade por objeto**
- Proíbe nome repetido dentro do mesmo objeto.
- Permite o mesmo nome em objetos distintos.
- Compara nomes após decodificação completa para valores escalares Unicode.

**Política B — unicidade global no documento**
- Proíbe nome repetido em qualquer objeto do documento.
- É restrição adicional do perfil GENIALIDADE, não requisito geral da sintaxe JSON.
- Exige histórico global e orçamento proporcional ao conjunto de nomes retidos.

| Critério | Política A | Política B |
|---|---|---|
| Alinhamento com objetos JSON | Mais direto | Restrição adicional |
| Memória | Limitada aos objetos abertos | Pode crescer com o documento |
| Mesma chave em objetos irmãos | Permitida | Rejeitada |
| Compatibilidade com JSON usual | Maior | Menor |
| Custo de retenção | Menor | Maior |

**Decisão do autor necessária:** escolher A ou B antes do congelamento. Esta errata não escolhe. Até lá, a política não está normativamente fechada. Testes podem cobrir ambas como variantes experimentais, sem declarar uma oficial.

Em qualquer opção, não truncar chaves, comparar prefixos ou descartar silenciosamente dados necessários. Se o orçamento impedir a detecção integral, não declarar ausência de duplicatas.

## 7. E098-06 — Orçamento de retenção e objetos aninhados (responde A097-06)

Separar limites normativos portáveis, ainda sem valores:
- membros máximos por objeto;
- membros agregados máximos no documento;
- octetos máximos de nomes na origem;
- valores escalares máximos por nome decodificado;
- profundidade máxima de objetos/arrays;
- entradas simultaneamente retidas para a política A ou B.

Separar limites locais: memória disponível, CPU, custo de alocação/comparação e limites do runtime. A especificação deverá definir unidades, ponto de contagem, delimitadores incluídos e escopo por objeto/documento. Não converter bytes em unidades abstratas sem função normativa.

Na política A, tabelas de objetos abertos coexistem até fechamento. Na B, histórico global permanece até o fim. Limites locais não podem alterar semântica; se impedirem conclusão, a execução deve parar e relatar a limitação conforme a precedência normativa. Valores e unidades completos permanecem pendentes.

## 8. E098-07 — Gramática JSON e Unicode estrito (responde A097-07)

Separar:
1. decodificação dos octetos como UTF-8;
2. reconhecimento lexical de escapes JSON;
3. conversão do conteúdo escapado em valores escalares Unicode.

A política estrita proposta rejeita surrogate alto isolado, baixo isolado e pares inválidos em escapes Unicode. Um par válido representa um único escalar não-BMP; UTF-8 literal equivalente resulta na mesma sequência após decodificação. Esta é uma escolha do perfil estrito GENIALIDADE, não uma afirmação sobre toda implementação JSON.

Cada escape é interpretado exatamente uma vez. Barras invertidas consecutivas são processadas pela gramática lexical, sem substituições em cadeia ou decodificação dupla. U+0000 escapado deve ser preservado como conteúdo, não como terminador interno. Não aplicar normalização Unicode ou equivalência visual. A versão/referência normativa da gramática deve ser fixada antes do congelamento.

## 9. E098-08 — Princípios de primeira evidência e precedência (responde A097-08)

1. O parser usa somente octetos entregues para a unidade e dentro de B.
2. Erro sintático só é demonstrado quando o prefixo aceito basta para provar a violação.
3. Não inferir erro que exigiria octetos além do limite.
4. END_OF_MESSAGE é necessário para afirmar recepção integral, salvo framing formalmente especificado que prove comprimento e término.
5. Timeout, cancelamento e erro de transporte não equivalem a EOF.
6. Comprimento externo maior que B prova que a unidade completa não cabe no orçamento; sua precedência frente a erro sintático já observado no prefixo deve ser única e documentada.
7. Duplicata exige nome completo decodificado; chave que termina além de B não permite afirmar duplicata nem ausência de duplicata.

Antes de implementar, publicar tabela única com eventos, fase, offsets, bytes aceitos, evento terminal, primeira evidência, resultado permitido e precedência. Deve cobrir framing inconsistente, comprimento maior que B, UTF-8, BOM, JSON, EOF, limite de token, duplicata, timeout, cancelamento e falha de recurso. A precedência continua bloqueadora.

## 10. E098-09 — Maturidade como vetor multidimensional (responde A097-09)

Substituir escala linear por dimensões independentes:
- **Documento:** DRAFT / PROPOSED / DOCUMENTALLY_REVIEWED / DOCUMENT_VERSIONED.
- **Fixtures:** NOT_SPECIFIED / SPECIFIED / EXECUTED_WITH_EVIDENCE / REPRODUCED.
- **Implementação:** NOT_IMPLEMENTED / IMPLEMENTED / TESTED / RESOURCE_TESTED.
- **Comparação:** NOT_COMPARED / DIFFERENTIALLY_COMPARED / CROSS_IMPLEMENTATION_REPRODUCED.
- **Revisão:** NOT_REVIEWED / INTERNAL_REVIEWED / INDEPENDENTLY_REVIEWED.
- **Governança:** NOT_APPROVED / APPROVED / FROZEN / SUPERSEDED.

Cada dimensão exige evidência própria. Não inferir uma a partir de outra. FROZEN exige aprovação e governança formal, não apenas testes. Esses rótulos descrevem maturidade de artefatos, não estados do pacote.

## 11. E098-10 — Classificação honesta do fechamento (responde A097-10)

Categorias descritivas:
- **Esclarecido documentalmente:** ambiguidade textual reduzida, sem implementação.
- **Parcialmente especificado:** regra proposta, mas faltam parâmetros ou casos.
- **Decisão do autor pendente:** alternativas aguardam escolha explícita.
- **Bloqueador arquitetural:** exige seleção de arquitetura/infraestrutura.
- **Aguardando teste:** requer execução, implementação ou comparação.

| Achado | Estado após esta errata |
|---|---|
| A097-01 framing | Parcialmente especificado; transporte pendente |
| A097-02 término | Esclarecido conceitualmente; adaptador pendente |
| A097-03 bootstrap | Bloqueador arquitetural |
| A097-04 runtime | Parcialmente especificado; atestação pendente |
| A097-05 duplicatas | Decisão do autor: A ou B |
| A097-06 orçamento | Parcialmente especificado; unidades/valores pendentes |
| A097-07 Unicode | Proposta estrita; gramática e testes pendentes |
| A097-08 precedência | Bloqueador documental |
| A097-09 maturidade | Esclarecido documentalmente; governança pendente |
| A097-10 fechamento | Esclarecido documentalmente |

Nenhum achado é considerado plenamente resolvido sem satisfazer seus critérios de encerramento.

## 12. Fixtures propostos — não executados

F098-01: divergência entre comprimento declarado, frame e octetos entregues.  
F098-02: múltiplas mensagens, frames fragmentados e B por mensagem.  
F098-03: eventos END_OF_MESSAGE, END_OF_FRAME, END_OF_STREAM, TIMEOUT, CANCELLED e TRANSPORT_ERROR.  
F098-04: bootstrap ausente/inconsistente e tentativa de seleção pelo pacote.  
F098-05: biblioteca dinâmica, plugin e variável consultados após snapshot.  
F098-06: políticas A/B em objetos irmãos, aninhados e arrays.  
F098-07: objetos profundamente aninhados no limite de retenção.  
F098-08: surrogate válido/inválido, UTF-8 literal equivalente, U+0000 e barras invertidas.  
F098-09: erro sintático no prefixo combinado com comprimento enquadrado maior que B.  
F098-10: timeout/cancelamento após prefixo aparentemente completo, sem END_OF_MESSAGE.  
F098-11: maturidade documental alta sem implementação e implementação testada sem revisão independente.  
F098-12: mesma unidade em tamanhos de bloco diferentes, sem alterar resultado.

Todos os fixtures F095–F098 permanecem propostos e não executados.

## 13. Estado real e conclusão

**Realizado:** resposta documental aos dez achados A097; distinção das fontes de comprimento e dos eventos de término; proposta de bootstrap fixo; níveis de identidade do runtime; comparação das políticas A/B; decomposição do orçamento; camadas Unicode; princípios de precedência; vetor de maturidade e classificação honesta dos achados.

**Não realizado:** implementação, execução de fixtures, parser, testes automatizados, fuzzing, benchmark, comparação diferencial, atestação do runtime, decisão do autor sobre A/B, aprovação, revisão independente ou congelamento.

**Bloqueadores:** transporte/framing concreto; núcleo bootstrap; valores e unidades de recursos; escolha A/B; tabela completa de precedência; identidade do runtime; gramática JSON versionada; governança e relatório reproduzível.

**Conclusão:** a errata reduz ambiguidades, mas não fecha o contrato implementável. A política de duplicatas permanece deliberadamente aberta para decisão do autor. Nenhum teste ou resultado de interoperabilidade é alegado. Caderno 098 é proposta documental, não aprovada, não congelada e não implementada.

Fórmulas 001–122, Cadernos 001–097 e condições matemáticas LP/Farkas preservados.

**Próxima etapa:** Caderno Técnico Experimental 099 — revisão adversarial do Caderno 098.
