# Dashboard Financeiro - Análise de Churn Rate por Faixa Etária

## 🎯 Objetivo do Negócio
O objetivo deste projeto foi analisar a taxa de evasão de clientes (Churn Rate) sob a perspectiva financeira e demográfica, identificando quais faixas etárias apresentam maior índice de cancelamento e o impacto direto dessa perda na receita mensal recorrente da empresa.

## 🛠️ Processos Técnicos Aplicados
* **Origem dos Dados:** Arquivos de movimentação financeira e cadastro de clientes (formato CSV/Excel).
* **Modelagem e ETL:** Limpeza de dados nulos no Power Query, tratamento de datas e criação de relacionamentos entre a tabela de clientes (Dimensão) e a tabela de cancelamentos/faturamento (Fato).
* **Segmentação por Idade:** Criação de colunas condicionais no Power Query ou via DAX para agrupar os clientes em faixas etárias (Ex: 18-25, 26-35, etc.).
* **Métricas Principais (DAX):** 
  * Cálculo da Taxa de Churn (%) utilizando divisões seguras com a função `DIVIDE`.
  * Receita Perdida (MRR Churn) utilizando filtros de contexto com a fórmula `CALCULATE`.

## 📊 Principais Descobertas Operacionais
* Identificação da faixa etária com maior sensibilidade a cancelamentos, permitindo que a equipe de marketing crie campanhas de retenção direcionadas.
* Visão clara do impacto financeiro acumulado ao longo dos meses por conta da evasão.

## 📷 Visualização do Dashboard
<img width="1600" height="896" alt="imagem Dashboard financeiro" src="https://github.com/user-attachments/assets/2ee47c29-caf7-4668-b42f-bc89951dde3a" />
