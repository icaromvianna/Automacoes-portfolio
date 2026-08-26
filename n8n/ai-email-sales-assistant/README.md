# AI Email Sales Assistant — n8n + Gemini + Gmail

## Objetivo

Automação de atendimento por e-mail utilizando **n8n**, **Google Gemini** e **Gmail**.

O fluxo recebe uma mensagem por e-mail, aplica uma validação, envia o conteúdo para um agente de IA com contexto de atendimento, mantém memória da conversa e responde automaticamente ao e-mail.

## Fluxo

```text
E-mail recebido
      ↓
Gmail Trigger
      ↓
Filtro / validação
      ↓
AI Agent
      ↓
Google Gemini
      ↓
Memória da conversa
      ↓
Resposta automática pelo Gmail
```

## Tecnologias

- n8n
- Gmail
- Google Gemini
- AI Agent
- Memory Buffer
- Expressões do n8n

## O que o projeto demonstra

- Automação de processos com n8n
- Integração com serviços de e-mail
- Uso de inteligência artificial em um fluxo automatizado
- Manutenção de contexto entre mensagens
- Processamento de conteúdo recebido por e-mail
- Resposta automática baseada em IA

## Segurança

Este repositório contém uma versão preparada para portfólio.

As credenciais do Gmail e do Google Gemini foram removidas do arquivo exportado. Ao importar o workflow no seu próprio ambiente n8n, as credenciais devem ser configuradas novamente.

Também foram removidos os dados de teste/pin data que estavam presentes na exportação original.

> Não utilize credenciais, tokens, senhas, dados de clientes ou informações internas de empresas em repositórios públicos.

## Como importar

1. Abra o n8n.
2. Escolha a opção de importar workflow.
3. Selecione `workflow/workflow.json`.
4. Configure suas próprias credenciais do Gmail.
5. Configure sua própria credencial do Google Gemini.
6. Revise as configurações antes de ativar o workflow.

## Observação

Este projeto foi organizado como demonstração técnica para portfólio. Dados de teste e credenciais não fazem parte desta versão pública.
