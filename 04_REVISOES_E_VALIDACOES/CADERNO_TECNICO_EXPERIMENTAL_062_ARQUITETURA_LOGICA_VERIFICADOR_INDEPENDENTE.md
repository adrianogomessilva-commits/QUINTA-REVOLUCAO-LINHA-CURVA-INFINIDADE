# Caderno Técnico Experimental 062 — Arquitetura lógica do verificador independente

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa e formalização:** ChatGPT (GPT-6)  
**Natureza:** arquitetura conceitual de software verificável  
**Dependências documentais:** Cadernos 057–061  
**Status:** arquitetura especificada; não implementada nem testada.

## 1. Objetivo

Definir uma arquitetura de referência para um verificador de certificados matemáticos que não dependa da confiança no programa que produziu a solução. O produtor pode usar um solver complexo; o verificador deve ser menor, mais simples, auditável e limitado a conferir afirmações matemáticas expressamente suportadas.

A independência aqui é arquitetural e de processo. Não significa que o verificador já esteja livre de erros, nem que duas implementações sejam independentes apenas por terem nomes ou linguagens diferentes.

## 2. Princípio de separação de responsabilidades

O sistema é dividido em dois lados:

**Lado produtor**
- recebe ou constrói a instância;
- pode executar solver, heurística ou busca;
- produz candidato, certificado e pacote;
- não tem autoridade para declarar o próprio resultado como verificado.

**Lado verificador**
- recebe o pacote como entrada não confiável;
- valida formato, versão, integridade e escopo;
- confere as condições matemáticas com aritmética exata;
- emite estado próprio e trilha de auditoria;
- não reutiliza como prova a mensagem de sucesso do produtor.

O verificador não precisa reproduzir a busca do solver. Precisa conferir um testemunho matemático suficiente para a afirmação declarada.

## 3. Diagrama lógico

```text
[Instância declarada]
        |
        v
[Produtor / Solver] ----> [Candidato]
        |                       |
        +----> [Certificado] <--+
                    |
                    v
             [Pacote serializado]
                    |
          fronteira não confiável
                    |
                    v
          [Leitor com limite de tamanho]
                    |
                    v
             [Validador de formato]
                    |
                    v
          [Validador de versão/escopo]
                    |
                    v
          [Validador de canonicalidade]
                    |
                    v
          [Validador de integridade]
                    |
                    v
          [Validador de dimensões]
                    |
                    v
          [Núcleo racional exato]
                    |
                    v
          [Verificador matemático]
                    |
                    v
             [Classificador]
                    |
                    v
        [Estado + trilha de auditoria]
```

O diagrama representa fluxo lógico, não uma implementação já existente. Cada módulo deve ter entradas, saídas e falhas tipadas.

## 4. Módulos e contratos

### M0 — Recepção segura

Responsabilidade: receber bytes e impor limite antes de parsing.

Entrada: fluxo de bytes do pacote.  
Saída: buffer aceito ou falha de tamanho/leitura.

Requisitos:
- limitar bytes antes de alocar estruturas grandes;
- rejeitar truncamento e leitura incompleta;
- não interpretar conteúdo como instrução executável;
- não carregar código, plugins ou extensões a partir do certificado.

### M1 — Parser estrito

Responsabilidade: converter a serialização em estrutura tipada.

Requisitos:
- rejeitar sintaxe inválida;
- rejeitar chaves duplicadas;
- rejeitar tipos incompatíveis;
- rejeitar campos obrigatórios ausentes;
- rejeitar campos desconhecidos quando a versão declarar esquema fechado, ou tratá-los conforme regra de extensão explícita;
- não converter strings numéricas para floats.

### M2 — Validador de versão e escopo

Responsabilidade: confirmar que a versão do formato e a classe do problema são suportadas.

Saídas possíveis:
- continuar;
- `NOT_VERIFIED_UNSUPPORTED`;
- `REJECTED_MALFORMED`, se a declaração de versão estiver malformada.

Uma versão desconhecida não pode ser interpretada por aproximação.

### M3 — Validador de canonicalidade

Responsabilidade: conferir a gramática racional externa e a unicidade da representação.

Requisitos:
- validar numerador e denominador;
- denominador positivo;
- fração irredutível;
- zero somente como 0/1;
- forma decimal sem sinais e zeros proibidos;
- rejeitar, sem correção silenciosa, qualquer forma não canônica.

### M4 — Validador de integridade

Responsabilidade: recalcular o digest conforme o perfil de serialização canônica e algoritmo declarado.

A integridade do pacote protege contra alteração não detectada do conteúdo coberto pelo digest. Ela não demonstra que os dados são verdadeiros, que o produtor é confiável ou que o certificado é matematicamente válido.

Até que canonicalização e algoritmo sejam normativamente congelados, o módulo deve permanecer desabilitado ou retornar estado não verificado; nunca aceitar um marcador ilustrativo como digest.

### M5 — Validador dimensional

Responsabilidade: confirmar dimensões, índices e compatibilidade de todos os objetos matemáticos antes dos cálculos.

Exemplos:
- número de colunas de (A) igual ao comprimento de (z);
- número de linhas de (A) igual ao comprimento de (b);
- dimensões de (A^{mathsf T}y) compatíveis com (c);
- ausência de vetores truncados ou índices fora do domínio.

Falha dimensional em pacote estruturalmente válido é rejeição matemática ou estrutural conforme a taxonomia de erros que vier a ser congelada; a implementação deve registrar a distinção de modo consistente.

### M6 — Núcleo racional exato

Responsabilidade: fornecer a única implementação de operações racionais usada pelo verificador.

Interface conceitual mínima:
- construir racional canônico;
- somar, subtrair, multiplicar e dividir;
- negar e obter valor absoluto;
- comparar e testar igualdade;
- verificar zero e sinal;
- retornar erro tipado para divisão por zero e limites excedidos.

Nenhum módulo matemático deve criar sua própria aritmética paralela. O núcleo não deve converter silenciosamente para ponto flutuante.

### M7 — Verificador matemático

Responsabilidade: verificar apenas classes formalmente suportadas.

Para LP:
- verificar (Az=b);
- verificar (zgeq0);
- verificar (A^{mathsf T}yleq c);
- recalcular (L=b^{mathsf T}y), (U=c^{mathsf T}z) e (G=U-L);
- distinguir viabilidade, gap positivo e igualdade exata.

Para Farkas:
- verificar a convenção declarada;
- na convenção documentada para (Az=b,zgeq0), conferir (A^{mathsf T}ygeq0) e (b^{mathsf T}y<0).

Não inferir suporte a outras classes de problemas por semelhança superficial.

### M8 — Classificador de estado

Responsabilidade: converter resultados verificados em um único estado final.

O classificador não deve:
- promover viabilidade a otimalidade;
- promover gap positivo a ótimo exato;
- promover interrupção por recursos a sucesso;
- classificar classe não suportada como inválida matematicamente;
- descartar a causa primária de uma rejeição.

### M9 — Trilha de auditoria

Responsabilidade: registrar informações suficientes para reproduzir e revisar a decisão.

Campos recomendados:
- versão do formato;
- versão e identificação do verificador;
- classe matemática;
- perfil de limites de recursos;
- estado final;
- etapas concluídas;
- motivo tipado de rejeição ou indeterminação;
- digest recalculado, quando aplicável;
- data/hora e ambiente de execução, quando disponíveis.

Não registrar segredos, tokens, dados pessoais ou conteúdo desnecessário. A trilha deve distinguir fatos medidos pelo verificador de declarações fornecidas pelo produtor.

## 5. Fronteiras de confiança

| Elemento | Tratamento |
|---|---|
| Pacote recebido | Não confiável até validação |
| Identificação do produtor | Metadado, não prova |
| Resultado declarado pelo solver | Alegação não verificada |
| Candidato primal | Não confiável até conferir viabilidade |
| Certificado dual/Farkas | Testemunho a verificar |
| Digest válido | Evidência de integridade do conteúdo coberto, não de verdade matemática |
| Núcleo racional | Componente crítico; precisa de testes e revisão |
| Verificador | Não infalível; deve ter escopo pequeno e testes independentes |
| Relatório final | Deve refletir exatamente o estado calculado |

## 6. Modelo de falhas

Separar pelo menos as seguintes classes:

1. **Falha de entrada:** bytes excessivos, leitura incompleta ou pacote malformado.
2. **Falha de esquema:** versão, tipo, campo ou estrutura incompatível.
3. **Falha de canonicalidade:** racional fora da forma externa exigida.
4. **Falha de integridade:** digest ausente quando obrigatório ou divergente.
5. **Falha dimensional:** objetos incompatíveis.
6. **Falha matemática:** equação, desigualdade, limite ou testemunho incorreto.
7. **Limite de recurso:** verificação interrompida sem conclusão.
8. **Escopo não suportado:** problema fora das classes implementadas.
9. **Falha interna:** erro inesperado do próprio verificador; nunca deve resultar em estado de aprovação.

Falha interna exige registro, encerramento seguro e investigação. Não deve ser convertida em `REJECTED_MATHEMATICAL` sem evidência de erro no certificado.

## 7. Segurança e redução da superfície de ataque

A arquitetura deve seguir o princípio de menor privilégio:
- verificador sem acesso de escrita ao pacote original;
- nenhuma execução de conteúdo recebido;
- nenhuma dependência de rede para a conferência matemática básica;
- dependências reduzidas e versões fixadas;
- limites antes de alocações e operações caras;
- erros tipados sem despejar dados sensíveis;
- build reproduzível quando a implementação existir;
- revisão de dependências e cadeia de fornecimento;
- testes de fuzzing e entradas adversariais antes de uso confiável.

A independência matemática do verificador não substitui segurança operacional do ambiente.

## 8. Estratégia de teste da arquitetura

Antes de declarar conformidade, testar:

- cada módulo isoladamente com entradas válidas e inválidas;
- transições de estado e precedência de erros;
- consistência entre parser e serializador canônico;
- invariantes do núcleo racional;
- fixtures LP/Farkas dos Cadernos 058–059;
- limites de bytes, dimensões, dígitos, memória, tempo e operações;
- entradas truncadas, duplicadas, excessivas e adversariais;
- falhas internas simuladas;
- reprodução dos mesmos certificados por uma segunda implementação independente.

A segunda implementação deve ser desenvolvida ou revisada sem copiar cegamente o código do primeiro verificador. Concordância entre duas implementações aumenta a confiança, mas não prova correção absoluta.

## 9. Decisões ainda abertas

As decisões abaixo continuam bloqueadas e devem ser resolvidas antes da implementação interoperável:

1. formato de serialização normativo e política de campos desconhecidos;
2. algoritmo de digest e canonicalização exata;
3. convenção de codificação de inteiros e limites máximos;
4. catálogo final de erros estruturais versus matemáticos;
5. formato estável da trilha de auditoria;
6. política de versão e compatibilidade;
7. linguagem e ambiente da implementação de referência;
8. estratégia de build reproduzível e revisão de dependências.

Não preencher essas lacunas por suposição. Cada decisão deve ter justificativa, versão e teste correspondente.

## 10. Critérios de conclusão

A arquitetura só poderá ser considerada implementada após:
- interfaces de módulos documentadas e executáveis;
- fronteiras de confiança testadas;
- todos os estados de saída cobertos;
- ausência de caminho conhecido que transforme falha em aprovação;
- núcleo racional único integrado;
- pacote e digest definidos sem ambiguidades;
- testes de conformidade, adversariais e de recursos executados;
- resultados reproduzíveis publicados;
- revisão independente documentada.

## 11. Glossário

- **Produtor:** sistema que gera candidato e certificado.
- **Verificador:** sistema que confere o certificado sem confiar na alegação do produtor.
- **Instância:** problema matemático completo que será avaliado.
- **Candidato:** possível solução proposta.
- **Testemunho:** objeto matemático cuja verificação prova uma propriedade delimitada.
- **Fronteira de confiança:** limite entre dados não confiáveis e componentes que já passaram por validação.
- **Parser:** componente que interpreta a serialização e produz estrutura tipada.
- **Digest:** resumo criptográfico usado para detectar alteração do conteúdo coberto.
- **Fuzzing:** geração sistemática de entradas variadas, inclusive malformadas, para procurar falhas.
- **Build reproduzível:** processo de compilação cuja saída pode ser reproduzida sob ambiente e dependências fixados.
- **LP:** programação linear.

## 12. Estado final

**Concluído neste caderno:** arquitetura lógica, módulos, contratos, fronteiras de confiança, modelo de falhas, estratégia de teste e decisões ainda abertas.

**Não realizado:** implementação, parser, serializador, digest, núcleo racional, verificador LP/Farkas, execução de testes, fuzzing, benchmark, build reproduzível ou revisão independente.

**Preservação histórica:** Fórmulas 001–122 e Cadernos 001–061 mantidos. Este caderno não cria fórmula principal nem declara validação científica ou computacional.
