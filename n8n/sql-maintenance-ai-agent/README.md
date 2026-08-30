\# 🚌 Agente de IA para Análise de Manutenção \& Ordens de Serviço (SQL Server + n8n)



Esta automação no \*\*n8n\*\* realiza a leitura agendada de Ordens de Serviço (OS) em um banco de dados SQL Server, consolida relatos de motoristas e utiliza um \*\*Agente de IA (Google Gemini via LangChain)\*\* para categorizar problemas, identificar veículos recorrentes e enviar um relatório gerencial formatado em HTML por e-mail via Gmail.



\---



\## 🏗️ Arquitetura da Solução



```mermaid

graph TD

&#x20;   A\[Schedule Trigger] --> B\[Consulta SQL Server]

&#x20;   B --> C\[Set / Formatação de Campos]

&#x20;   C --> D\[Summarize - Agrupamento dos Relatos]

&#x20;   D --> E\[AI Agent - Gemini LangChain]

&#x20;   E --> F\[Envio de E-mail HTML - Gmail]



🛠️ Tecnologias Utilizadas

n8n: Orquestração do fluxo e integração.



SQL Server: Extração de dados operacionais da frota.



Google Gemini (PaLM API): Modelo de linguagem via LangChain para análise técnica e classificação.



Gmail OAuth2: Entrega automatizada do relatório corporativo.



📋 Regras de Negócio do Agente de IA

O agente atua com guardrails rígidos para análise gerencial de manutenção:



Classificação Hierárquica: Setor Principal → Subsetor → Tipo de Reclamação (Motor, Freios, Transmissão, Elétrica, etc.).



Tratamento de Dados: Diferenciação estrita entre Fato Observado, Padrão Identificado, Hipótese e Recomendação.



Saída HTML Corporativa: Formatação limpa e legível compatível com Outlook e Gmail.



🚀 Como Importar

Faça o download do arquivo workflow.json desta pasta.



No n8n, acesse Workflows > Import from File.



Configure suas credenciais locais para o SQL Server, Google Gemini e Gmail.

