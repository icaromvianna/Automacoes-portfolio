# \# 🤖 AI Email Sales Assistant — n8n + Gemini + Gmail

# 

# \## 🎯 Objetivo

# Automação de atendimento por e-mail utilizando \*\*n8n\*\*, \*\*Google Gemini\*\* e \*\*Gmail\*\*. 

# O fluxo recebe uma mensagem por e-mail, aplica uma validação, envia o conteúdo para um agente de IA com contexto de atendimento, mantém memória da conversa e responde automaticamente ao e-mail.

# 

# \---

# 

# \## 🔄 Fluxo de Funcionamento

# 

# ```text

# E-mail recebido

# &#x20;     ↓

# Gmail Trigger

# &#x20;     ↓

# Filtro / validação

# &#x20;     ↓

# AI Agent (Google Gemini + Memória da conversa)

# &#x20;     ↓

# Resposta automática pelo Gmail



🛠️ Tecnologias

n8n (Orquestração de workflows)



Gmail (Trigger de entrada e envio de resposta)



Google Gemini (LLM para processamento do e-mail)



AI Agent \& Memory Buffer (Manutenção de contexto)



Expressões n8n (Tratamento e validação de dados)



💡 O que o projeto demonstra

Automação end-to-end de processos com n8n



Integração nativa com serviços de e-mail (Gmail)



Uso de Inteligência Artificial aplicada a atendimento



Manutenção de histórico/contexto entre mensagens



Tratamento e validação de dados recebidos



Geração de respostas automáticas personalizadas



🔒 Segurança

Este repositório contém uma versão preparada para portfólio:



As credenciais do Gmail e do Google Gemini foram removidas do arquivo exportado.



Dados de teste e pin data foram limpos antes da exportação.



Aviso: Nunca suba credenciais, tokens ou dados sensíveis em repositórios públicos.



🚀 Como Importar e Usar

Abra seu painel do n8n.



Vá em Workflows → Import from File.



Selecione o arquivo workflow/workflow.json.



Configure suas credenciais do Gmail e do Google Gemini.



Ajuste os filtros/prompts conforme necessário e ative o workflow.

