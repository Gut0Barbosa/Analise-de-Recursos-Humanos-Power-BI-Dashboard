# Análise de Recursos Humanos | Power BI Dashboard

# Visão Geral do Projeto

Este projeto apresenta um dashboard interativo de Recursos Humanos, desenvolvido no Power BI, com foco na análise de funcionários, salários e custos organizacionais.
O painel permite explorar dados de forma dinâmica, auxiliando gestores na tomada de decisão estratégica, controle de custos e planejamento de pessoas.

# Objetivo do Projeto

- Criar um painel visual e interativo que permita:
- Acompanhar a quantidade total de funcionários
- Monitorar o custo salarial total
- Analisar a distribuição de colaboradores por cargo, departamento e cidade
- Identificar departamentos com maior impacto financeiro
- Avaliar a evolução do custo salarial ao longo do tempo
- Apoiar decisões de RH e Financeiro

# Perguntas de Negócio

- O dashboard responde a perguntas como:
- Quantos funcionários a empresa possui?
- Quais departamentos concentram mais colaboradores?
- Como os funcionários estão distribuídos por cargo?
- Qual é a média salarial por cargo?
- Quais departamentos possuem maior custo salarial?
- Qual o custo salarial por funcionário em cada departamento?
- Como o custo salarial evoluiu ao longo dos anos?
- Onde estão localizados os funcionários?
- Quais departamentos possuem mais funcionários com dependentes?

## Relacionameto entre tabelas
<img width="1200" height="778" alt="image" src="https://github.com/user-attachments/assets/d9b3e8bb-f748-495d-b95f-1af54d716068" />

## Dashboard final
<img width="1957" height="1102" alt="image" src="https://github.com/user-attachments/assets/330eb0c2-26ca-4da0-9c13-f477413066eb" />

<img width="1791" height="1008" alt="image" src="https://github.com/user-attachments/assets/8021afa9-848a-4903-87a0-a8ee7a36ab2b" />

# Medidas DAX Utilizadas

Salário Total
 = SUM(Funcionario[SALÁRIO])
 <-Representa o custo salarial total da organização.

Custo médio por colaborador
 = DIVIDE([Salário total],[Qtd funcionarios])
 <-Custo médio de salário por colaborador.

Qtd Func com dependentes
 = COUNT(Dependente[ID_MATRICULA])
 <-Usada para identificar departamentos com maior número de funcionários. com dependentes.

Total Funcionários
= COUNT(Funcionario[ID_Funcionario])
 <-Utilizada para acompanhar o headcount total da empresa.

Salário Médio
= AVERAGE(Funcionarios[Salario])
 <-Permite comparar a média salarial entre cargos e departamentos.

# Principais Insights
O departamento Administrativo concentra o maior número de funcionários e o maior custo salarial.
Cargos de liderança apresentam as maiores médias salariais.
Alguns departamentos possuem alto custo médio por funcionário, mesmo com equipes menores.
O custo salarial apresenta crescimento ao longo do tempo, reforçando a importância do planejamento financeiro.
A distribuição geográfica mostra concentração de colaboradores em regiões específicas.

# Links

Linkedin: www.linkedin.com/in/gustavo-barbosa-10a4a8205
