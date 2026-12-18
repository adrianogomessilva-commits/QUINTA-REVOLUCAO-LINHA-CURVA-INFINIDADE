# Caderno Técnico Experimental 047
## Domínio correlacionado afim não diagonal: oráculo racional e certificação por subdivisão

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | Linha/Curva da Infinitude  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio à pesquisa, análise e formalização:** ChatGPT (GPT-6)  
**Continuidade:** Cadernos 042–046  
**Natureza:** demonstração algébrica exata em domínio correlacionado afim  
**Status:** deduções analíticas; testes computacionais não executados.

---

## 1. Pergunta

Os Cadernos 045–046 estudaram principalmente a correlação diagonal \(\theta=x\). Este caderno muda a relação entre as variáveis para

\[
\theta=\alpha x+\beta,
\]

com coeficientes racionais e \(\alpha\ne1\), e verifica se a relaxação de McCormick seguida de subdivisão continua produzindo limites seguros.

O objetivo é separar três questões: mínimo da função original, limite inferior da relaxação e certificado global. Uma coincidência em um exemplo não será tratada como regra universal.

## 2. Instância racional não diagonal

Defina

\[
\Omega=\{(x,\theta): -1\le x\le1,\quad
\theta=\tfrac12x+\tfrac14\}
\]

e

\[
q(x,\theta)=x\theta-\tfrac14x.
\]

Como \(\theta=\tfrac12x+\tfrac14\), a função original reduz-se a

\[
q(x,\theta)=\tfrac12x^2.
\]

Logo, pelo quadrado não negativo,

\[
\boxed{q^*=0}
\]

atingido em \(x=0,\theta=1/4\). Esse é o oráculo analítico independente usado para conferir as relaxações.

O domínio é um segmento de reta no plano, não o retângulo formado pelas projeções. As projeções são \(x\in[-1,1]\) e \(\theta\in[-1/4,3/4]\), mas os valores de x e θ permanecem ligados pela igualdade afim.

## 3. Relaxação de McCormick na caixa inicial

Introduza \(z=x\theta\). Para os limites

\[
x_L=-1,\quad x_U=1,\quad
\theta_L=-\tfrac14,\quad\theta_U=\tfrac34,
\]

as duas desigualdades inferiores de McCormick são

\[
z\ge -\theta-\tfrac14x-\tfrac14,
\qquad
z\ge \theta+\tfrac34x-\tfrac34.
\]

Substituindo a igualdade afim \(\theta=\tfrac12x+\tfrac14\):

\[
z\ge -\tfrac34x-\tfrac12,
\qquad
z\ge \tfrac54x-\tfrac12.
\]

Como o coeficiente de z em q=z−x/4 é positivo, o menor valor relaxado usa o maior dos dois limites inferiores:

\[
q_{rel}(x)\ge
\max\left(-x-\tfrac12,\ x-\tfrac12\right).
\]

O mínimo dessa envoltória em \([-1,1]\) ocorre em \(x=0\), dando

\[
\boxed{L_{raiz}=-\tfrac12}.
\]

Portanto:

\[
-\tfrac12\le q^*=0.
\]

O limite é válido, mas não certifica a não negatividade. A diferença não é erro do oráculo original: é a folga da relaxação externa na caixa inicial.

## 4. Subdivisão em duas regiões

Divida o intervalo de x em

\[
I_1=[-1,0],\qquad I_2=[0,1].
\]

A igualdade afim induz, respectivamente,

\[
\theta(I_1)=[-\tfrac14,\tfrac14],
\qquad
\theta(I_2)=[\tfrac14,\tfrac34].
\]

### 4.1 Região esquerda

Para \(x\in[-1,0]\) e \(\theta\in[-1/4,1/4]\), os limites inferiores locais de McCormick, após substituir a igualdade afim, são

\[
z\ge-\tfrac34x-\tfrac12,
\qquad z\ge\tfrac14x.
\]

Subtraindo \(x/4\), a função relaxada fica limitada inferiormente por

\[
q_{rel}(x)\ge
\max\left(-x-\tfrac12,0\right).
\]

Seu mínimo em \([-1,0]\) é 0. Assim,

\[
L_1=0.
\]

### 4.2 Região direita

Para \(x\in[0,1]\) e \(\theta\in[1/4,3/4]\), os limites inferiores locais são

\[
z\ge\tfrac14x,
\qquad z\ge\tfrac54x-\tfrac12.
\]

Logo,

\[
q_{rel}(x)\ge
\max\left(0,x-\tfrac12\right),
\]

cujo mínimo em \([0,1]\) também é 0. Portanto,

\[
L_2=0.
\]

### 4.3 Limite global e incumbente

As duas regiões cobrem todo o intervalo original, sem lacunas. O limite global é

\[
L_{global}=\min(L_1,L_2)=0.
\]

O ponto original admissível \((x,\theta)=(0,1/4)\) fornece

\[
U_{inc}=q(0,1/4)=0.
\]

Consequentemente,

\[
\boxed{L_{global}=q^*=U_{inc}=0}
\]

e o gap é

\[
G=U_{inc}-L_{global}=0.
\]

A instância fica certificada exatamente por esta demonstração algébrica: as relaxações filhas dão limite inferior 0 e existe ponto admissível com valor 0.

## 5. Comparação das etapas

| Etapa | Limite inferior | Incumbente | Situação |
|---|---:|---:|---|
| Caixa inicial | −1/2 | 0 | Não certifica |
| Região esquerda | 0 | 0 | Certifica localmente |
| Região direita | 0 | 0 | Certifica localmente |
| União das folhas | 0 | 0 | Gap global zero |

A subdivisão melhora o limite global de \(-1/2\) para 0. O resultado é específico desta instância e desta partição.

## 6. O que mudou em relação à diagonal

1. A correlação não é mais \(\theta=x\), mas \(\theta=x/2+1/4\).
2. As projeções de x e θ têm larguras diferentes e deslocamentos distintos.
3. A substituição da igualdade afim transforma o produto em uma quadrática com coeficiente positivo.
4. A relaxação inicial é inconclusiva, enquanto a subdivisão em duas regiões produz certificado exato.
5. O exemplo mostra que a estratégia pode funcionar fora da diagonal, mas não prova que qualquer relação afim ou qualquer partição produzirá fechamento finito.

## 7. Limites e cuidados

- A relaxação de McCormick é externa: seu ótimo é limite inferior para minimização, não necessariamente um ponto realizável do domínio original.
- A igualdade afim deve ser mantida em cada subproblema. Substituir o segmento pelo retângulo das projeções muda o conjunto admissível.
- Cada caixa filha precisa ter limites locais coerentes para x e θ.
- A união das regiões filhas deve cobrir o domínio original; regiões descartadas exigem certificado de inviabilidade ou poda válida.
- O ponto incumbente deve ser admissível na igualdade original e avaliado na função original.
- Limite inferior não positivo não refuta positividade; apenas pode deixar a questão sem certificado.
- O exemplo não demonstra superioridade geral de McCormick, branch-and-bound ou da Linha/Curva da Infinitude.

## 8. Testes de referência futuros

- AFF1: confirmar a redução exata \(q=\tfrac12x^2\).
- AFF2: confirmar o mínimo original 0.
- AFF3: conferir as quatro desigualdades de McCormick na caixa inicial.
- AFF4: reproduzir o limite inicial \(-1/2\).
- AFF5: conferir os limites locais na região esquerda.
- AFF6: conferir os limites locais na região direita.
- AFF7: verificar a cobertura \([-1,0]\cup[0,1]=[-1,1]\).
- AFF8: verificar a admissibilidade do ponto \((0,1/4)\).
- AFF9: conferir \(L_{global}\le q^*\le U_{inc}\).
- AFF10: variar racionalmente \(\alpha,\beta\), o termo linear e a partição, registrando casos em que o gap não fecha.

**Estado:** AFF1–AFF10 são testes especificados, não executados automaticamente. As igualdades e limites deste caso foram deduzidos algebricamente neste caderno.

## 9. Glossário

- \(\Omega\): conjunto de pares admissíveis que satisfazem limites e igualdade afim.
- \(x\): variável independente real, restrita a \([-1,1]\).
- \(\theta\): variável dependente real, definida por \(\theta=\alpha x+\beta\).
- \(\alpha=1/2\): inclinação racional da relação afim neste exemplo.
- \(\beta=1/4\): deslocamento racional da relação afim neste exemplo.
- \(q\): função objetivo original.
- \(z\): variável auxiliar que representa o produto \(x\theta\) no problema original e é relaxada pelas desigualdades de McCormick.
- \(I_1,I_2\): intervalos filhos da subdivisão.
- \(L_1,L_2\): limites inferiores certificados das relaxações nas regiões esquerda e direita.
- \(L_{raiz}\): limite inferior da relaxação na caixa inicial.
- \(L_{global}\): menor limite inferior entre todas as folhas factíveis da partição final.
- \(U_{inc}\): valor da função original em ponto admissível, usado como incumbente.
- \(q^*\): mínimo global da função original em \(\Omega\).
- \(G\): gap global, definido por \(U_{inc}-L_{global}\).
- \(\alpha,\beta\): parâmetros da relação afim; aqui têm valores racionais fixados.
- \(\min\), \(\max\): operadores de mínimo e máximo.
- \(\mathbb R\): conjunto dos números reais.
- \(\mathbb Q\): conjunto dos números racionais.
- \(\le,\ge,=\): relações de ordem e igualdade.
- AFF1–AFF10: identificadores dos testes de referência propostos.

## 10. Integridade e estado

Este caderno amplia os Cadernos 042–046 para uma correlação afim não diagonal. Nenhuma fórmula numerada da sequência principal foi criada, alterada ou renumerada. Fórmulas 001–122 e Cadernos 001–046 permanecem preservados.

**Realizado:** redução quadrática exata, mínimo analítico, limites de McCormick na raiz e nas duas regiões, verificação algébrica da cobertura, incumbente e gap global zero.

**Não realizado:** implementação, execução automatizada dos testes AFF1–AFF10, solver, benchmark, simulação, dados reais ou validação empírica.

## 11. Próxima etapa

Estudar a família geral \(\theta=\alpha x+\beta\), com \(\alpha,\beta\in\mathbb Q\), incluindo inclinações negativas, deslocamentos fora de zero, diferentes termos lineares e partições não simétricas. O próximo objetivo é derivar condições para a exatidão da relaxação e identificar contraexemplos em que uma subdivisão finita escolhida não fecha o gap.
