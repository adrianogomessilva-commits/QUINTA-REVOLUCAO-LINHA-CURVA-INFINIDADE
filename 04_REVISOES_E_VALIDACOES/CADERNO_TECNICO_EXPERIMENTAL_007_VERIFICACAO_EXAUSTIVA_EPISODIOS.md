# Caderno Técnico Experimental 007 — Verificação exaustiva da seleção de episódios não sobrepostos

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, cálculo, comparação e formalização:** ChatGPT (GPT-6)  
**Natureza:** verificação combinatória exaustiva em sequências finitas  
**Status:** propriedade algorítmica confirmada para a regra operacional testada; validade empírica pendente.

## 1. Pergunta

A rotina candidata do Caderno 006 — identificar blocos contínuos de A limitados imediatamente por P e depois escolher o máximo conjunto de intervalos não sobrepostos — realmente seleciona o maior número possível de episódios sem compartilhar escalas?

A comparação foi realizada com uma busca exaustiva por todos os subconjuntos possíveis de episódios candidatos para cada sequência.

## 2. Definição operacional testada

Considere uma sequência finita de estados pertencentes ao alfabeto:

[
mathcal S={mathsf P,mathsf A,mathsf U,mathsf{NA}}.
]

### 2.1 Extração dos candidatos contínuos

1. Encontrar cada bloco maximal e não vazio de estados (mathsf A).
2. Aceitar o bloco somente se a posição imediatamente anterior for (mathsf P) e a posição imediatamente posterior também for (mathsf P).
3. Qualquer estado (mathsf U) ou (mathsf{NA}) interrompe o bloco e não pode ser atravessado.
4. Representar o candidato por ((i,j,k)), onde:
   - i é a posição P imediatamente antes do bloco;
   - j é a primeira posição A do bloco;
   - k é a posição P imediatamente depois do bloco.
5. Preservar adicionalmente o intervalo completo de ausências, de j até o último A do bloco.

A extração gera no máximo um candidato para cada bloco maximal de A. Isso impede que um bloco A-A-A seja contado três vezes por escolher três valores distintos de j.

### 2.2 Seleção de candidatos não sobrepostos

Cada candidato é representado pelo intervalo inclusivo ([i,k]). Dois episódios consecutivos são compatíveis apenas se:

[
k_ell < i_{ell+1}.
]

O algoritmo guloso testado:

1. ordenar os intervalos por k crescente;
2. em empate, ordenar por i crescente e depois j crescente;
3. aceitar o primeiro intervalo;
4. aceitar o próximo somente quando seu início for maior que o fim do último intervalo aceito;
5. continuar até o fim da lista.

A busca de comparação examina todas as combinações de candidatos e retém a combinação compatível de maior cardinalidade.

## 3. Comparação com o algoritmo clássico de seleção de intervalos

O problema é uma versão do *interval scheduling*: escolher o maior número de intervalos mutuamente compatíveis quando cada intervalo tem o mesmo peso.

A estratégia de escolher primeiro o intervalo que termina mais cedo é ótima para esse objetivo. A intuição da prova é que, entre soluções ótimas, pode-se substituir o primeiro intervalo escolhido por aquele que termina antes ou no mesmo ponto; isso não reduz o espaço disponível para os intervalos seguintes.

A prova não se estende automaticamente a:
- maximizar a soma das intensidades;
- preferir episódios com menor incerteza;
- maximizar duração ou relevância;
- atribuir pesos diferentes aos episódios;
- selecionar episódios parcialmente sobrepostos;
- declarar independência estatística entre episódios.

Referência didática de seleção de intervalos:
https://cusack.hope.edu/DAIADS/Content/Algorithms/Greedy/Interval%20Scheduling.html

## 4. Desenho do teste exaustivo

Foram geradas todas as sequências possíveis de comprimento 1 a 10 com quatro estados:

[
mathcal S={mathsf P,mathsf A,mathsf U,mathsf{NA}}.
]

A quantidade total examinada foi:

[
N=sum_{m=1}^{10}4^m
=rac{4^{11}-4}{3}
=1.398.100.
]

Para cada sequência:

- extrair os candidatos contínuos;
- executar o algoritmo guloso;
- executar a busca exaustiva sobre todos os subconjuntos de candidatos;
- verificar se ambos selecionaram a mesma cardinalidade;
- registrar qualquer divergência.

## 5. Resultado

<box>
  <title size="2xl" color="success" tabularNums>1.398.100</title>
  <text color="secondary" weight="medium">sequências testadas</text>
  <grid columns={2} gap={3}>
    <grid-item>
      <title size="xl" tabularNums>0</title>
      <caption>Divergências entre guloso e busca exaustiva</caption>
    </grid-item>
    <grid-item>
      <title size="xl" tabularNums>213.600</title>
      <caption>Candidatos contínuos gerados ao longo dos testes</caption>
    </grid-item>
    <grid-item>
      <title size="xl" tabularNums>201.994</title>
      <caption>Intervalos selecionados, somados entre as sequências</caption>
    </grid-item>
    <grid-item>
      <title size="xl" tabularNums>6.126</title>
      <caption>Sequências em que foram selecionados pelo menos dois episódios</caption>
    </grid-item>
  </grid>
</box>

| Comprimento m | Sequências examinadas | Candidatos gerados | Episódios selecionados | Sequências com 2+ candidatos | Sequências com 2+ selecionados |
|---:|---:|---:|---:|---:|---:|
| 1 | 4 | 0 | 0 | 0 | 0 |
| 2 | 16 | 0 | 0 | 0 | 0 |
| 3 | 64 | 1 | 1 | 0 | 0 |
| 4 | 256 | 9 | 9 | 0 | 0 |
| 5 | 1.024 | 57 | 56 | 1 | 0 |
| 6 | 4.096 | 313 | 303 | 11 | 1 |
| 7 | 16.384 | 1.593 | 1.527 | 79 | 14 |
| 8 | 65.536 | 7.737 | 7.368 | 477 | 121 |
| 9 | 262.144 | 36.409 | 34.513 | 2.630 | 840 |
| 10 | 1.048.576 | 167.481 | 158.217 | 13.710 | 5.150 |

**Resultado central:** em todas as 1.398.100 sequências, o algoritmo guloso selecionou a mesma quantidade máxima de episódios não sobrepostos que a busca exaustiva. Nenhum caso de divergência foi encontrado.

## 6. Exemplos que confirmam as distinções

| Sequência | Candidatos contínuos | Seleção máxima não sobreposta |
|---|---:|---:|
| P-A-P | 1 | 1 |
| P-A-P-A-P | 2 | 1 |
| P-A-P-P-A-P | 2 | 2 |
| P-A-A-A-P | 1 | 1 |
| P-A-U-P-A-P | 1 | 1 |
| P-A-P-U-P-A-P | 2 | 2 |
| P-A-A-P-P-A-P-A-A-P | 3 | 2 |

O caso P-A-P-A-P é especialmente relevante: existem dois candidatos, mas ambos compartilham a posição P central. Sob a condição estrita (k_ell<i_{ell+1}), somente um pode integrar o conjunto selecionado.

O caso P-A-A-A-P mostra por que a regra de bloco maximal é importante: três estados A consecutivos formam um único intervalo de ausência, não três episódios.

## 7. O que foi efetivamente verificado

**Verificado dentro do espaço testado:**
- a extração produz um candidato por bloco maximal de A limitado por P;
- U e NA interrompem a continuidade;
- o algoritmo de menor fim maximiza a quantidade de intervalos candidatos não sobrepostos;
- a busca exaustiva confirmou a cardinalidade máxima em todas as sequências testadas de comprimento até 10;
- a seleção é determinística quando a ordenação e o desempate são explicitados.

**Não verificado:**
- que a regra de episódio contínuo seja a única definição adequada à intenção conceitual do autor;
- que a ausência P/A/U/NA seja classificada corretamente em qualquer dado real;
- que episódios selecionados sejam independentes estatisticamente;
- que maximizar a quantidade de episódios seja sempre o objetivo científico correto;
- que o método supere as técnicas de um domínio científico;
- que a Fórmula 121 tenha validade empírica universal.

## 8. Consequência para a Fórmula 121

A condição (k_ell<i_{ell+1}) é coerente com uma seleção de episódios não sobrepostos. O teste oferece suporte matemático ao algoritmo de seleção de intervalos para candidatos já definidos.

A parte ainda aberta é a **construção dos candidatos**. A Fórmula 121 deve manter sua expressão original, enquanto o procedimento de formação de episódios permanece uma regra operacional candidata vinculada ao protocolo de aplicação.

Não se deve inserir silenciosamente a regra de blocos maximais na fórmula. Ela precisa ser identificada como critério operacional externo ou, futuramente, como revisão explicitamente aprovada.

## 9. Complexidade computacional

Para (C) candidatos contínuos:
- ordenar por fim: (O(C\log C));
- percorrer os candidatos: (O(C));
- total do método guloso: (O(C\log C)).

A busca exaustiva pode exigir até (O(2^C)) subconjuntos no pior caso. Ela foi usada apenas como oráculo de comparação para sequências curtas, não como algoritmo para grandes dados.

A melhoria prática candidata é, portanto, manter:
- extração de candidatos em uma passagem linear pela sequência, (O(m));
- ordenação e seleção de intervalos, (O(C\log C));
- trilha de auditoria dos candidatos selecionados e rejeitados.

## 10. Próximas verificações

1. Ampliar os testes com estados probabilísticos e erros de classificação.
2. Testar episódios em escalas não uniformemente espaçadas e unidades com distâncias físicas distintas.
3. Comparar seleção pelo maior número de episódios com seleção ponderada por intensidade, incerteza e qualidade.
4. Aplicar a rotina a séries reais apenas depois de definir critérios de presença e ausência independentes do resultado observado.
5. Fazer validação independente da classificação de cada episódio por avaliadores ou métodos de referência.

## 11. Estado deste caderno

**Resultado:** propriedade combinatória da regra de seleção de intervalos confirmada exaustivamente para todas as sequências de 1 a 10 posições com quatro estados.

**Status da contribuição GENIALIDADE:** a formalização operacional ficou mais precisa, mas sua utilidade científica, vantagem metodológica e validade empírica continuam em aberto.

O caderno complementa o Caderno 006 e preserva integralmente a sequência numérica das fórmulas.
