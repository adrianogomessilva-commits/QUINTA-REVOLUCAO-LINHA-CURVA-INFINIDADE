# Caderno Técnico Experimental 060 — Aritmética racional exata e obrigações do núcleo numérico

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITIDADE  
**Autor, criador e proponente:** Adriano Gomes da Silva  
**Apoio de pesquisa e formalização:** ChatGPT (GPT-6)  
**Natureza:** especificação matemática e computacional; não é implementação.  
**Continuidade:** Cadernos 057, 058 e 059.

## 1. Objetivo e escopo

Especificar o núcleo aritmético necessário para que um futuro verificador de certificados LP trabalhe com racionais exatos, sem depender de arredondamento de ponto flutuante. O núcleo deve ser pequeno, determinístico, auditável e separado do parser, da canonicalização, da camada de certificados e de qualquer solver.

Este documento define:
- representação interna de um racional;
- invariantes que toda operação deve preservar;
- operações aritméticas e comparações exatas;
- limites de recursos e comportamento seguro;
- casos de teste algébricos com resultados esperados;
- obrigações de prova e revisão para uma implementação futura.

Não houve implementação, execução de código, teste automatizado, benchmark ou validação computacional neste caderno.

## 2. Representação interna e invariantes

Um racional será representado pelo par inteiro (n,d), com:

\[
n\in\mathbb Z,\qquad d\in\mathbb Z_{>0},\qquad \gcd(|n|,d)=1.
\]

Invariantes obrigatórios:
1. denominador estritamente positivo;
2. numerador e denominador inteiros exatos;
3. fração reduzida;
4. zero representado exclusivamente por (0,1);
5. sinal armazenado somente no numerador;
6. nenhum valor NaN, infinito ou ponto flutuante pertence ao domínio.

A igualdade entre racionais canônicos é igualdade componente a componente. A conversão de texto deve validar a gramática do Caderno 059 antes de criar o par interno.

O núcleo não deve aceitar diretamente valores de ponto flutuante binário, mesmo que pareçam representar frações simples. Se uma aplicação futura precisar importar decimais, deverá definir uma conversão textual ou intervalar separada, com proveniência e política explícitas.

## 3. Normalização

Para uma entrada inteira (a,b), com b diferente de zero:
1. se b<0, substituir (a,b) por (-a,-b);
2. calcular g=gcd(|a|,b);
3. dividir numerador e denominador por g;
4. se a=0, fixar o resultado como (0,1).

A normalização deve ocorrer antes de qualquer valor ser aceito como racional interno. Se a entrada já deveria estar canônica segundo o formato externo, uma forma não canônica deve ser rejeitada, não silenciosamente corrigida. Normalização é apropriada para resultados intermediários de operações aritméticas.

O máximo divisor comum pode ser calculado pelo algoritmo de Euclides sobre inteiros não negativos. O caso gcd(0,d)=d, para d>0, deve resultar em zero canônico após a redução.

## 4. Operações exatas

Sejam x=a/b e y=c/d, com b,d>0 e ambas as frações reduzidas.

### 4.1 Adição e subtração

\[
x+y=\frac{ad+bc}{bd},\qquad x-y=\frac{ad-bc}{bd}.
\]

A implementação pode reduzir previamente pelo máximo divisor comum entre denominadores para limitar crescimento intermediário, mas deve produzir exatamente o mesmo racional canônico que a fórmula direta.

### 4.2 Multiplicação

\[
xy=\frac{ac}{bd}.
\]

Reduções cruzadas antes da multiplicação são recomendadas: calcular gcd(|a|,d) e gcd(|c|,b), dividir os fatores correspondentes e então multiplicar. Isso reduz inteiros intermediários sem alterar o resultado.

### 4.3 Divisão

Para y diferente de zero:

\[
\frac{x}{y}=\frac{ad}{bc}.
\]

A divisão por zero deve produzir erro tipado e interromper a operação. Não deve gerar infinito, NaN, zero ou valor substituto.

### 4.4 Negação e valor absoluto

\[
-x=\frac{-a}{b},\qquad |x|=\frac{|a|}{b}.
\]

A negação de zero continua sendo (0,1). Não existe zero negativo no domínio racional canônico definido neste projeto.

### 4.5 Comparação

Para denominadores positivos:

\[
\frac ab<\frac cd\iff ad<bc.
\]

A comparação deve usar inteiros exatos. Igualdade, menor que e maior que devem formar uma ordem total para os racionais deste domínio. O produto cruzado também precisa respeitar os limites de recursos; se ultrapassá-los, o resultado é indeterminado por limite de recursos, não uma comparação aproximada.

## 5. Crescimento de inteiros e limites de recursos

A exatidão matemática não elimina riscos de consumo excessivo de memória e tempo. Antes da implementação, devem ser definidos limites configuráveis para:
- bytes de entrada;
- quantidade de dígitos por numerador e denominador;
- número de elementos da matriz;
- dimensões m e n da instância;
- tamanho máximo de inteiros intermediários;
- quantidade máxima de operações;
- tempo e memória máximos por pacote.

Os limites devem ser aplicados antes de alocar estruturas proporcionais a dimensões não confiáveis e novamente antes de operações que ampliem inteiros.

Ao atingir um limite:
- interromper a verificação afetada;
- registrar qual limite foi atingido;
- emitir INDETERMINATE_RESOURCE_LIMIT;
- não emitir certificado positivo parcial;
- não substituir o valor por zero, truncamento ou aproximação.

A política de limites deve ser versionada e constar do relatório, pois duas execuções com limites distintos podem ter estados de conclusão diferentes.

## 6. Casos de teste algébricos de referência

Os resultados a seguir são cálculos manuais derivados das regras; não são resultados de execução.

| ID | Operação | Resultado canônico esperado |
|---|---|---|
| RAT1 | 1/2 + 1/3 | 5/6 |
| RAT2 | -3/4 + 1/2 | -1/4 |
| RAT3 | 2/3 × 9/4 | 3/2 |
| RAT4 | (5/6) ÷ (10/9) | 3/4 |
| RAT5 | -7/5 + 7/5 | 0/1 |
| RAT6 | -(0/1) | 0/1 |
| RAT7 | |−8/12| após redução | 2/3 |
| RAT8 | -2/3 < -3/5 | verdadeiro |
| RAT9 | 7/9 = 14/18 como valores matemáticos | verdadeiro; a segunda forma é rejeitada como entrada canônica |
| RAT10 | 1/0 | rejeitar como divisão/representação inválida |
| RAT11 | (3/7) ÷ (0/1) | erro tipado de divisão por zero |
| RAT12 | comparar inteiros além do limite configurado | INDETERMINATE_RESOURCE_LIMIT |

## 7. Propriedades que a implementação deverá testar

Para racionais x,y,z e y diferente de zero, os testes futuros devem cobrir:

- Fechamento: soma, subtração e multiplicação de racionais válidos produzem racionais válidos.
- Comutatividade: x+y=y+x e xy=yx.
- Associatividade: (x+y)+z=x+(y+z) e (xy)z=x(yz).
- Distributividade: x(y+z)=xy+xz.
- Identidade aditiva: x+0=x.
- Identidade multiplicativa: x·1=x.
- Inverso aditivo: x+(−x)=0.
- Inverso multiplicativo: x·(1/x)=1 para x diferente de zero.
- Compatibilidade da comparação: x<y implica x+z<y+z.
- Positividade do produto: se x>0 e y>0, então xy>0.
- Canonicalidade: normalizar duas representações equivalentes gera o mesmo par; a interface externa, entretanto, rejeita formas não canônicas quando assim especificado.

As propriedades algébricas são obrigações de teste, não substitutos de provas sobre a implementação concreta. Testes baseados em propriedades devem usar sementes registradas e incluir casos extremos, zero, sinais mistos e números grandes dentro dos limites.

## 8. Integração com o verificador LP

O núcleo racional fornece operações para:
- calcular cada componente de Az;
- verificar Az=b;
- verificar z≥0;
- calcular Aᵀy;
- verificar Aᵀy≤c;
- calcular L=bᵀy e U=cᵀz;
- calcular G=U−L;
- verificar as duas condições do certificado de Farkas.

A camada LP não deve implementar aritmética própria paralela. Deve chamar uma única interface racional testada, para evitar divergências de sinal, normalização e comparação.

O resultado de uma operação numérica deve ser distinguido de seu estado de verificação. Um cálculo exato concluído não significa, por si só, que o certificado completo seja válido.

## 9. Obrigações de revisão e segurança

Antes de aceitar o núcleo como referência:
1. revisar a normalização e os sinais;
2. revisar cada operação contra as identidades algébricas;
3. comparar a implementação com uma segunda implementação independente;
4. testar inteiros grandes e entradas maliciosas;
5. testar divisão por zero e limites de recursos;
6. inspecionar se alguma conversão implícita para ponto flutuante ocorre;
7. confirmar determinismo e canonicalidade dos resultados;
8. preservar casos mínimos reproduzíveis para cada defeito encontrado.

A segunda implementação deve ser independente no código, embora ambas sigam a mesma especificação matemática. Uma divergência bloqueia a aprovação. Concordância não prova segurança universal nem elimina a necessidade de revisão.

## 10. Glossário

- **Racional:** número representável como quociente de dois inteiros, com denominador não nulo.
- **Numerador (n):** inteiro superior da fração.
- **Denominador (d):** inteiro inferior, positivo na representação canônica.
- **gcd:** máximo divisor comum.
- **Normalização:** redução de uma fração a sua representação canônica.
- **Inteiro intermediário:** valor temporário produzido durante uma operação.
- **Ponto flutuante:** representação numérica aproximada, não usada no núcleo exato.
- **Fechamento:** propriedade de uma operação produzir elemento do mesmo domínio.
- **Indeterminado por limite:** estado em que a operação não foi concluída devido a limite operacional, sem inferência matemática sobre o resultado.

## 11. Estado e continuidade

**Realizado:** especificação dos invariantes, normalização, operações racionais exatas, comparação, gestão de crescimento, doze casos algébricos de referência, propriedades a testar e contrato de integração com LP.

**Não realizado:** código, execução de RAT1–RAT12, testes baseados em propriedades, comparação independente, benchmark, auditoria de segurança ou validação computacional.

**Próxima etapa:** transformar os Cadernos 058–060 em uma especificação técnica versionada e sem contradições; em seguida, implementar o núcleo racional isoladamente, executar os casos de referência e registrar integralmente as saídas antes de integrar o verificador LP/Farkas.

Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–059 permanecem preservados.
