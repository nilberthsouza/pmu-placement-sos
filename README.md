# Alocação Ótima de PMUs com Symbiotic Organisms Search (SOS)

Onde instalar medidores fasoriais (PMUs) para observar a rede elétrica com o menor número de equipamentos, incluindo a análise de perda de uma PMU (*single PMU outage*).

*Optimal PMU placement in power systems using the Symbiotic Organisms Search metaheuristic (MATLAB).*

## Requisitos
MATLAB 2023b (versão usada no desenvolvimento).

## Como executar
```matlab
principal_sos_only
```
O script pergunta qual sistema simular: IEEE 14, 30, 33, 57, 69, 118 ou 300 barras, além dos sistemas peruano e colombiano.

## Arquivos
| Arquivos | Conteúdo |
|---|---|
| `principal_sos_only.m` | Algoritmo principal |
| `caso*.m` (sem `P`) | Dados dos sistemas de teste |
| `caso*P.m` | Matrizes de observabilidade |
| `converte_banco_de_dados.m` | Gera a matriz de observabilidade de um caso. Ajuste a variável `caso` |

## Formato das matrizes de observabilidade
A primeira coluna é de zeros, para controle interno. Para obter a matriz quadrada:
```matlab
M = load('casoieee14P.m');
M = M(:, 2:end);
```
