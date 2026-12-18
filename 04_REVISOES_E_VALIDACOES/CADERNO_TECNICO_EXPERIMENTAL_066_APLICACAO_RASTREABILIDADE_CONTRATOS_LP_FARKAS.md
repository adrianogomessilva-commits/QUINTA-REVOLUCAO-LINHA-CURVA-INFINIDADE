# Caderno Técnico Experimental 066 — Aplicação piloto da rastreabilidade aos contratos LP primal-dual e Farkas

**Projeto:** GENIALIDADE — QUINTA REVOLUÇÃO | LINHA/CURVA DA INFINITUDE  
**Criador, autor e proponente:** Adriano Gomes da Silva  
**Apoio:** ChatGPT (GPT-6), em pesquisa, organização, formalização e revisão  
**Natureza:** aplicação documental e analítica piloto do protocolo do Caderno 065  
**Estado:** matriz piloto construída; exemplos conferidos por derivação algébrica; software, testes automatizados e comparação independente não executados.

## 1. Objetivo e escopo

Aplicar a taxonomia de afirmações, evidências e dependências do Caderno 065 aos contratos de programação linear (LP) e ao certificado de inviabilidade de Farkas dos Cadernos 057–063. O objetivo é identificar o que está especificado, o que decorre matematicamente das hipóteses e o que ainda depende de implementação e execução.

Este piloto não declara um verificador pronto ou validado. Cobre os Cadernos 057–063 e 065; não é auditoria retroativa integral das Fórmulas 001–122.

## 2. Convenções matemáticas

Considera-se o par:
\[
(P)\quad \min c^{\mathsf T}z\quad\text{sujeito a }Az=b,\ z\geq0,
\]
\[
(D)\quad \max b^{\mathsf T}y\quad\text{sujeito a }A^{\mathsf T}y\leq c.
\]
Aqui, \(A\in\mathbb Q^{m\times n}\), \(b\in\mathbb Q^m\), \(c\in\mathbb Q^n\), \(z\in\mathbb Q^n\) e \(y\in\mathbb Q^m\). Para qualquer par primal e dual viável, a dualidade fraca fornece:
\[
b^{\mathsf T}y\leq c^{\mathsf T}z.
\]
Definem-se \(L=b^{\mathsf T}y\), \(U=c^{\mathsf T}z\) e \(G=U-L\geq0\). Se \(G=0\), ambos os objetivos coincidem e os candidatos são ótimos para o par declarado. Se \(G>0\), há limites certificados, mas não se prova a otimalidade do candidato primal.

Para o sistema \(Az=b,\ z\geq0\), a convenção de Farkas adotada é:
\[
A^{\mathsf T}y\geq0,\qquad b^{\mathsf T}y<0.
\]
Um vetor que satisfaça ambas as condições certifica a inviabilidade do sistema. O verificador deve validar a convenção da instância, sem aceitar testemunhos de outra forma padrão sem transformação formal.

## 3. Matriz piloto de rastreabilidade

| ID | Afirmação delimitada | Base/derivação | Evidência disponível | Estado correto |
|---|---|---|---|---|
| A066-01 | Primal e dual viáveis implicam \(L\leq U\). | Dualidade fraca para o par LP especificado. | Derivação matemática padrão, Caderno 057. | **Demonstrada matematicamente sob as hipóteses.** |
| A066-02 | \(L=U\), com ambos viáveis, certifica otimalidade. | Limite dual inferior igual ao limite primal superior. | Consequência da dualidade fraca. | **Demonstrada matematicamente sob as hipóteses.** |
| A066-03 | \(L<U\) certifica intervalo, não a otimalidade do candidato. | Definições de \(L,U,G\). | Cadernos 057–061. | **Demonstrada matematicamente; implementação pendente.** |
| A066-04 | \(A^{\mathsf T}y\geq0\) e \(b^{\mathsf T}y<0\) certificam inviabilidade de \(Az=b,z\geq0\). | Lema de Farkas na convenção declarada. | Derivação algébrica e fixture FARKAS-INF-01. | **Demonstrada matematicamente sob a convenção; teste computacional pendente.** |
| A066-05 | A forma racional externa deve ser canônica. | Denominador positivo, fração irredutível e zero único. | Especificações 058–061. | **Requisito especificado; parser não implementado.** |
| A066-06 | Dimensões devem ser verificadas antes das operações matriciais. | Consistência dimensional e segurança. | Cadernos 059, 061 e 062. | **Requisito arquitetural; execução pendente.** |
| A066-07 | Limite de recurso excedido deve produzir indeterminação, não aprovação. | Política de falha segura. | Cadernos 058–062. | **Requisito especificado; não testado.** |
| A066-08 | Concordância entre verificadores não prova isoladamente correção. | Possibilidade de erros compartilhados. | Caderno 063. | **Limite metodológico documentado; comparação não executada.** |
| A066-09 | Digest depende de serialização e algoritmo definidos. | Canonicalização e digest reproduzível. | Cadernos 058 e 061 registram decisões abertas. | **Pendente de decisão e implementação.** |
| A066-10 | Aprovação vale somente para o escopo matemático suportado. | Separação entre formato, classe e certificado. | Cadernos 058, 061 e 062. | **Requisito especificado; cobertura não medida.** |

## 4. Conferência analítica dos fixtures

As contas a seguir foram conferidas por inspeção algébrica nesta documentação. Não foram produzidas por programa ou teste automatizado.

### 4.1 LP-OPT-01 — ótimo exato

\[
\min z_1+2z_2,\quad z_1+z_2=1,\quad z_1,z_2\geq0.
\]
O candidato primal \(z=(1,0)^{\mathsf T}\) é viável e tem \(U=1\). O dual é \(\max y\), com \(y\leq1\) e \(y\leq2\). O candidato \(y=1\) é viável e tem \(L=1\). Portanto \(L=U=1\), \(G=0\), certificando o ótimo 1.

### 4.2 LP-GAP-01 — intervalo, sem ótimo demonstrado pelo par

Na mesma instância, tome \(z=(0,1)^{\mathsf T}\) e \(y=1\). O primal é viável, \(U=2\); o dual é viável, \(L=1\). Assim:
\[
L=1,\quad U=2,\quad G=1.
\]
Isso certifica \(1\leq p^*\leq2\), mas não certifica que o candidato primal apresentado seja ótimo. O outro fixture fornece um candidato com valor 1. A fixture testa a distinção entre intervalo de dualidade e certificado de otimalidade.

### 4.3 FARKAS-INF-01 — inviabilidade

\[
-z=1,\quad z\geq0.
\]
Com \(A=[-1]\), \(b=[1]\), \(y=[-1]\):
\[
A^{\mathsf T}y=1\geq0,\qquad b^{\mathsf T}y=-1<0.
\]
O testemunho satisfaz as condições de Farkas e certifica a inviabilidade. A equação exigiria \(z=-1\), em contradição com \(z\geq0\).

### 4.4 Casos inválidos

- **PRIMAL-INVALID:** \(z=(0,0)\) viola \(z_1+z_2=1\); deve ser rejeitado como candidato primal inviável.
- **DUAL-INVALID:** \(y=2\) viola a restrição \(y\leq1\); deve ser rejeitado como candidato dual inviável.

Os resultados esperados são deduções manuais, não resultados de execução.

## 5. Cadeia de dependências

\[
\text{Instância declarada}\rightarrow\text{esquema e dimensões}\rightarrow
\text{racionais canônicos}\rightarrow\text{integridade}\rightarrow
\text{viabilidade}\rightarrow\text{limites/teorema}\rightarrow
\text{classificação}\rightarrow\text{trilha auditável}.
\]

É uma dependência de projeto, não uma afirmação de que os módulos já existem. Sem instância inequívoca não há certificado interpretável; dimensões precisam ser verificadas antes das operações; viabilidade primal e dual é pré-condição para aplicar a dualidade fraca ao par apresentado. Digest não substitui validação matemática. A classificação deve distinguir ótimo exato, intervalo válido, inviabilidade certificada, entrada rejeitada, escopo não suportado e limite de recursos.

## 6. Requisitos de verificação derivados

| Requisito | Entrada | Resultado esperado | Execução |
|---|---|---|---|
| T066-01 | LP-OPT-01 | \(L=U=1\), ótimo exato | Não executada |
| T066-02 | LP-GAP-01 | \(L=1,U=2,G=1\), intervalo; não ótimo certificado | Não executada |
| T066-03 | FARKAS-INF-01 | Testemunho aceito como certificado | Não executada |
| T066-04 | PRIMAL-INVALID | Rejeição por igualdade primal violada | Não executada |
| T066-05 | DUAL-INVALID | Rejeição por restrição dual violada | Não executada |
| T066-06 | Fração não canônica | Rejeição conforme contrato | Não executada |
| T066-07 | Dimensões incompatíveis | Rejeição antes da operação matricial | Não executada |
| T066-08 | Recurso acima do limite | INDETERMINATE_RESOURCE_LIMIT, sem aprovação parcial | Não executada |
| T066-09 | Digest divergente | Rejeição de integridade, sem inferir validade matemática | Não executada |
| T066-10 | Classe não suportada | NOT_VERIFIED_UNSUPPORTED | Não executada |

## 7. Lacunas e riscos

1. **Instância:** fixar orientação, dimensões, domínio dos coeficientes e forma padrão.
2. **Canonicalização:** definir serialização byte a byte, política para chaves duplicadas e algoritmo de digest. O marcador ilustrativo REPLACE_WITH_COMPUTED_DIGEST não é digest válido.
3. **Aritmética:** implementar racionais com inteiros arbitrários e limites explícitos; testar redução cruzada, comparação e crescimento intermediário.
4. **Parser:** rejeitar entradas malformadas sem corrigir silenciosamente representações externas.
5. **Verificador:** separar viabilidade, limites e conclusão de otimalidade.
6. **Segurança:** impor limites antes de alocações caras; não executar conteúdo recebido; distinguir falhas internas e esgotamento de recursos.
7. **Independência:** só afirmar comparação independente após duas implementações efetivamente distintas e com proveniência documentada.
8. **Cobertura:** executar fixtures, testes de propriedades, casos adversariais, fuzzing e testes diferenciais; preservar ambiente, versões, sementes e logs.
9. **Escopo:** não generalizar resultados de LP para problemas não lineares, inteiros, mistos ou outras classes sem contratos próprios.

## 8. Critérios de avanço e refutação

O avanço para implementação testada exige: especificação da instância e serialização congeladas e versionadas; núcleo racional e parser implementados; execução dos dez testes T066-01 a T066-10 com logs preservados; investigação de divergências; oráculo ou segunda implementação independente; rejeição de certificados inválidos e entradas fora do escopo; e ausência de falsa aprovação diante de limites de recursos.

Aceitar primal inviável, dual inviável ou testemunho Farkas que viole as condições refuta a conformidade daquela versão do verificador. Falha de parser, digest ou limite de recursos refuta o módulo correspondente, sem refutar por si só os teoremas matemáticos.

## 9. Estado final

- Matriz piloto: A066-01 a A066-10 elaboradas.
- Conferência algébrica manual: LP-OPT-01, LP-GAP-01, FARKAS-INF-01, PRIMAL-INVALID e DUAL-INVALID.
- Código e parser: não implementados neste caderno.
- Testes automatizados, fuzzing e benchmark: não executados.
- Comparação independente e validação computacional: não realizadas.
- Auditoria externa: não realizada.

Este caderno aplica documental e analiticamente o Caderno 065. Não transforma especificações em software validado e não altera as Fórmulas 001–122.

## 10. Próxima etapa

Depois que a implementação do núcleo racional e do verificador estiver disponível, executar T066-01 a T066-10, preservar os logs e atualizar a matriz com evidências reais. Em seguida, ampliar a rastreabilidade aos demais contratos dos Cadernos 057–063 e só então considerar auditoria histórica mais ampla.
