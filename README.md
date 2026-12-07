# Planilha Simulador de Investimentos em Fundos Imobiliários

Planilha em Excel para simular aportes mensais em fundos imobiliários (FIIs), estimar o patrimônio acumulado e visualizar uma possível divisão do aporte de acordo com o perfil de investidor.

> **Importante:** este simulador é um exercício educacional. As projeções são estimativas baseadas nas premissas informadas; não representam garantia de rendimento nem recomendação de investimento.

## Arquivo

- [Planilha Simulação de Investimento em FII.xlsx](./Planilha%20Simula%C3%A7%C3%A3o%20de%20Investimento%20em%20FII.xlsx)

## O que a ferramenta responde

A área principal da planilha reúne as entradas da simulação e seus resultados:

| Pergunta | Onde encontrar |
|---|---|
| Quanto investir por mês? | Campo de aporte mensal informado pelo usuário. |
| Por quantos anos investir? | Campo de prazo da simulação, em anos. |
| Qual rendimento mensal considerar? | Campo de taxa mensal da carteira. |
| Quanto patrimônio poderá acumular? | Resultado do cálculo de valor futuro para o prazo informado. |
| Quanto poderá receber de dividendos por mês? | Estimativa calculada a partir do patrimônio projetado e da taxa mensal considerada. |

A planilha também apresenta projeções para **2, 5, 10, 20 e 30 anos** e distribui o aporte mensal entre **seis tipos de FII**, conforme o perfil selecionado. Os resultados dependem das premissas escolhidas e não consideram necessariamente impostos, taxas, inflação, variações de preço ou mudanças nos rendimentos.

## Como os cálculos funcionam

### Patrimônio acumulado: função VF

A função `VF` calcula o valor futuro de uma série de pagamentos periódicos. Para aportes mensais, a estrutura conceitual é:

```excel
=VF(taxa_mensal; prazo_em_meses; -aporte_mensal; 0; 0)
```

- `taxa_mensal`: rendimento suposto para cada mês;
- `prazo_em_meses`: quantidade de períodos mensais — anos multiplicados por 12;
- `-aporte_mensal`: aporte feito ao fim de cada mês. O sinal negativo representa uma saída de dinheiro e permite que o patrimônio futuro apareça como valor positivo;
- `0` (valor atual): não há patrimônio inicial considerado nessa simulação;
- último `0` (tipo): o aporte ocorre no fim do período. Use `1` se a premissa for aportar no início do mês.

O resultado é uma projeção matemática: pressupõe taxa constante e aportes regulares. Para estimar os dividendos mensais, multiplica-se o patrimônio projetado pela taxa mensal de rendimento adotada. Isso é uma aproximação, não uma promessa de distribuição.

### Distribuição por perfil: PROCV e chave composta

Uma tabela de apoio relaciona cada combinação de **perfil + tipo de fundo** ao percentual de alocação correspondente. A chave composta junta os dois campos, por exemplo:

```excel
=perfil&"|"&tipo_de_fundo
```

A mesma chave é montada na tabela de apoio. Assim, o `PROCV` procura a combinação exata e retorna o percentual daquela categoria para o perfil selecionado. O valor destinado a cada tipo de FII é o aporte mensal multiplicado pelo percentual encontrado. O separador (`|`) evita ambiguidades entre os campos.

## Premissas e configurações

A atividade propõe configurar salário, taxa de rendimento da carteira e uma sugestão de aporte equivalente a 30% do salário, além de usar intervalos nomeados para tornar as fórmulas mais legíveis.

**Confira no Gerenciador de Nomes do Excel os nomes efetivamente cadastrados neste arquivo** (guia **Fórmulas → Gerenciador de Nomes**). Exemplos de nomes adequados para essa ferramenta são `aporte`, `taxa_mensal`, `prazo_anos` e `salario`. Esta documentação não lista nomes que não puderam ser confirmados no conteúdo da pasta de trabalho.

## Perfis e percentuais

Os percentuais devem ser conferidos na tabela de apoio da pasta de trabalho (Planilha2). Cada perfil precisa totalizar **100%** entre os seis tipos de FII. Os percentuais são parâmetros ilustrativos do exercício, não uma recomendação financeira.

|PERFIL	|TIPO DE FII	|%|
| :--- | :--- | :---: |
|Conservador	|PAPEL	|30%|
|Conservador	|TIJOLO	|50%|
|Conservador	|HÍBRIDOS	|10%|
|Conservador	|FOFs	|10%|
|Conservador	|DESENVOLVIMENTO	|0%|
|Conservador	|HOTELARIAS	|0%|
|Moderado	|PAPEL	|32%|
|Moderado	|TIJOLO	|40%|
|Moderado	|HÍBRIDOS	|8%|
|Moderado	|FOFs	|10%|
|Moderado	|DESENVOLVIMENTO|5%|
|Moderado	|HOTELARIAS|5%|
|Agressivo	|PAPEL	|50%|
|Agressivo	|TIJOLO	|10%|
|Agressivo	|HÍBRIDOS	|5%|
|Agressivo	|FOFs	|5%|
|Agressivo	|DESENVOLVIMENTO	|20%|
|Agressivo	|HOTELARIAS	|10%|

## Simulação de Investimento

Conforme a Simulação I, podemos conferir que, após fornecer os parâmetros do salário, a planilha sugeriu um aporte de 30%. Entretanto, esse campo é apenas uma sugestão e não vincula os demais campos, pois cada pessoa deve avaliar quanto está disposta a aportar mensalmente de acordo com sua renda. Já o campo "Quanto investir por mês" vincula todos os cálculos da planilha, assim como os campos "Por quantos anos" e "Taxa de rendimento mensal". 

Na Simulação II, informamos outros parâmetros, e comparando com a Simulação I, confirmamos que obtivemos resultados diferentes.

## SIMULAÇÃO I

![Simulação I](Simulação%20I.png)                                                                           

##  SIMULAÇÃO II

 ![Simulação II](Simulação%20II.png)


## Projeção Patrimonial do Investimento

## Evolução Patrimonial Simulação I

![Evolução Patrimonial Simulação I](Evolução%20Patrimonial%20Simulação%20I.png) 

## Evolução Patrimonial Simulação II

![Evolução Patrimonial Simulação II](Evolução%20Patrimonial%20Simulação%20II.png) 

## Aporte por Tipo de Perfil do Investidor e Tipo de FII

## Aporte por Tipo de Perfil Simulação I

![Aporte por Tipo de Perfil do Investidor Simulação I](Aporte%20por%20Tipo%20de%20Perfil%20do%20Investidor%20Simulação%20I.png) 

## Aporte por Tipo de Perfil Simulação II

![Aporte por Tipo de Perfil do Investidor Simulação II](Aporte%20por%20Tipo%20de%20Perfil%20do%20Investidor%20Simulação%20II.png) 
