# Dicionário de Medidas DAX

Este documento descreve as principais medidas criadas em DAX no projeto.

---

## Total de Demandas
Conta o número total de registros.

```DAX
Total Demandas = COUNT(demandas_operacionais[id_demanda])
```

## Demandas Dentro do SLA

- Quantidade de demandas resolvidas dentro do prazo.

Demandas Dentro SLA =
CALCULATE(
    [Total Demandas],
    demandas_operacionais[sla_status] = "Dentro"
)

## Demandas Fora do SLA

- Quantidade de demandas resolvidas fora do prazo.

Demandas Fora SLA =
CALCULATE(
    [Total Demandas],
    demandas_operacionais[sla_status] = "Fora"
)

## Tempo Médio de Resolução

- Média do tempo de resolução das demandas finalizadas.

Tempo Médio Resolução =
AVERAGE(demandas_operacionais[tempo_resolucao_horas])

## Backlog

- Quantidade de demandas ainda abertas.

Backlog =
CALCULATE(
    [Total Demandas],
    demandas_operacionais[status] <> "Fechado"
)