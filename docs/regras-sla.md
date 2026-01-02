# Regras de SLA (Case Simulado)

Este documento descreve as regras consideradas para cálculo de SLA no dashboard.

> Dados e regras fictícias – projeto demonstrativo.

---

## Definição de SLA
O SLA é definido com base no tempo máximo permitido para resolução de uma demanda.

---

## Regra de cálculo
- Data inicial: data de abertura da demanda
- Data final: data de fechamento da demanda
- Tempo considerado: diferença entre abertura e fechamento

---

## Classificação
- **Dentro do SLA:** tempo de resolução ≤ limite definido
- **Fora do SLA:** tempo de resolução > limite definido

---

## Observações
- Demandas ainda abertas não entram no cálculo de SLA concluído
- As regras podem ser ajustadas conforme cenário real (ex.: pausas, status intermediários)
