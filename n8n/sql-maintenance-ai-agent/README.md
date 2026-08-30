# 🚌 Agente de IA para Análise de Manutenção & Ordens de Serviço (SQL Server + n8n)

## 🎯 Objetivo
Automatizar a verificação de **recorrências de veículos**, identificando **falhas repetitivas**, pontos críticos e veículos que necessitam de **inspeção mais detalhada**.

A solução tem como objetivo **auxiliar o Gerente de Manutenção** na tomada de decisões, permitindo identificar com mais **agilidade e precisão** os principais pontos a serem trabalhados pela equipe e na frota.

#

### 🛠️ Funcionalidade

Esta automação no **n8n** realiza a leitura agendada de Ordens de Serviço (OS) em um banco de dados SQL Server, consolida relatos de motoristas e utiliza um **Agente de IA (Google Gemini via LangChain)** para categorizar problemas, identificar veículos recorrentes e enviar um relatório gerencial formatado em HTML por e-mail via Gmail.

#

### 🔄 Fluxo de Funcionamento

```mermaid
graph TD
    A[Horário agendado] --> B[Consulta SQL Server]
    B --> C[Set / Formatação de Campos]
    C --> D[Summarize - Agrupamento dos Relatos]
    D --> E[AI Agent - Gemini LangChain]
    E --> F[Envio de E-mail HTML - Gmail]
```

#

### 🛠️ Tecnologias Utilizadas

#### ***n8n***: Orquestração do fluxo e integração.
#### ***SQL Server***: Extração de dados operacionais da frota.
#### ***Google Gemini*** (PaLM API): Modelo de linguagem via LangChain para análise técnica e classificação.
#### ***Gmail OAuth2***: Entrega automatizada do relatório corporativo.

#

## 📋 Regras de Negócio do Agente de IA

O agente atua com guardrails rígidos para análise gerencial de manutenção:

Classificação Hierárquica: Setor Principal → Subsetor → Tipo de Reclamação (Motor, Freios, Transmissão, Elétrica, etc.).
Tratamento de Dados: Diferenciação estrita entre Fato Observado, Padrão Identificado, Hipótese e Recomendação.
Saída HTML Corporativa: Formatação limpa e legível compatível com Outlook e Gmail.



## 🚀 Como Importar e Usar

1\. Abra seu painel do **n8n**.

2\. Vá em **Workflows** → **Import from File**.

3\. Selecione o arquivo `workflow/workflow.json`.

4\. Configure suas credenciais do **SQL Server**, **Gmail** e do **Google Gemini**.

5\. Ajuste os filtros/prompts conforme necessário e ative o workflow.

