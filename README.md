# Dashboard de Indicadores Operacionais (Case Simulado)

Este repositório apresenta um **case demonstrativo de BI operacional**, desenvolvido em **Power BI**, com foco no acompanhamento de **volume de demandas**, **SLA**, **tempo médio de resolução** e **backlog**.

Este projeto foca exclusivamente na construção do dashboard, modelagem e indicadores.
A etapa de extração/automação de dados é abordada em um projeto separado.


> ⚠️ Projeto **simulado para portfólio**, utilizando **dados fictícios**, sem vínculo com empresa, cliente ou operação real.

O objetivo é demonstrar minha abordagem na construção de indicadores claros, consistentes e orientados à **tomada de decisão operacional**.

---

## 🎯 Contexto do Problema
Em operações com alto volume de demandas, é comum a dificuldade para responder rapidamente perguntas como:
- Estamos cumprindo o SLA?
- Onde estão os principais gargalos?
- O backlog está crescendo ou reduzindo?
- Qual o comportamento das demandas ao longo do tempo?

Sem um painel centralizado, a análise tende a ser manual, reativa e pouco confiável.

---

## ✅ Objetivo da Solução
- Centralizar indicadores operacionais em um único painel
- Facilitar a leitura executiva e operacional
- Apoiar priorização e acompanhamento de performance
- Reduzir esforço manual de análise

---

## 🧩 O que foi entregue
- Dashboard em Power BI com:
  - Volume de demandas
  - SLA (dentro / fora)
  - Tempo médio de resolução
  - Backlog por status
  - Tendência temporal
- Tratamento e padronização de dados (Power Query)
- Modelagem para análise temporal
- Medidas em DAX
- Documentação de KPIs, regras de SLA e medidas

---

## 🛠️ Stack utilizada
- Power BI
- DAX
- Power Query (ETL)
- Modelagem de dados
- Conceitos de BI operacional

---

## 📂 Estrutura do repositório
```text
data/      -> Dados fictícios utilizados no projeto
powerbi/   -> Arquivos PBIX e PBIT
docs/      -> Documentação de KPIs, SLA e medidas DAX
images/    -> Prints do dashboard

```

▶️ Como utilizar

- Baixe o arquivo powerbi/demandas_operacionais.pbit
- Abra no Power BI Desktop
- Conecte ao arquivo data/demandas_operacionais.csv
- Atualize o modelo

🧠 Observações finais

Este case demonstra minha forma de pensar BI como ferramenta de decisão, e não apenas como visualização de dados, priorizando:

- Clareza
- Consistência
- Leitura rápida
- Apoio à gestão operacional

--

# ✅ `docs/kpis.md`

```md
# KPIs do Dashboard de Indicadores Operacionais

Este documento descreve os principais indicadores utilizados no dashboard.

> Dados fictícios – case demonstrativo para portfólio.
```
---

## 1. Volume de Demandas
Quantidade total de demandas registradas no período selecionado.

**Objetivo:**  
Avaliar carga operacional e comportamento ao longo do tempo.

---

## 2. SLA
Indicador que demonstra se a demanda foi resolvida dentro ou fora do prazo definido.

**Classificação:**
- Dentro do SLA
- Fora do SLA

**Objetivo:**  
Monitorar cumprimento de prazos e identificar riscos operacionais.

---

## 3. Tempo Médio de Resolução
Tempo médio entre abertura e fechamento da demanda.

**Objetivo:**  
Avaliar eficiência operacional e identificar possíveis gargalos.

---

## 4. Backlog
Quantidade de demandas abertas (não finalizadas).

**Objetivo:**  
Acompanhar acúmulo de trabalho e apoiar priorização.

---

## 5. Tendência Temporal
Evolução dos indicadores ao longo do tempo (ex.: mensal).

**Objetivo:**  
Identificar crescimento, redução ou estabilidade da operação.