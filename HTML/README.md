# Modelo de E-mail — Alerta de Erro no n8n

Este diretório contém um template de e-mail em HTML para notificação de erros gerados pelo **Error Trigger** do n8n.

- Arquivo: `HTML/n8n-error-email.html`
- Idioma: Português (Brasil)
- Compatível com clientes de e-mail comuns (CSS inline)

## O que o e-mail exibe
- **Fluxo de trabalho** (nome do workflow)
- **Nó com erro** (nome do node que falhou)
- **Mensagem do erro** (bloco com estilo monoespaçado)
- **Execução** (botão e link para a URL da execução)

## Como usar no n8n (Gmail)
1. No node `Gmail` (Send), cole o conteúdo de `HTML/n8n-error-email.html` no campo `Message`.
2. Em `Options`, habilite `Send as HTML` (Enviar como HTML).
3. Ajuste, se necessário, o nome do node no template (por padrão, `$('Error Trigger')`). Caso o seu disparador tenha outro nome, substitua por ele.

As expressões `{{ ... }}` dentro do HTML são avaliadas pelo n8n no momento da execução. Não é necessário transformar o campo inteiro em "Use Expression"; basta manter o HTML com as expressões `{{ ... }}` embutidas.

## Campos usados
- `{{ $('Error Trigger').item.json.workflow?.name }}`
- `{{ $('Error Trigger').item.json.execution?.error?.node?.name }}`
- `{{ $('Error Trigger').item.json.execution?.error?.message }}`
- `{{ $('Error Trigger').item.json.execution?.url }}`

> Observação: caso o node `Gmail` não esteja ligado diretamente ao `Error Trigger`, manter a referência explícita `$('Error Trigger')` garante que os dados venham do disparador de erro.

## Assunto sugerido
Use um assunto que facilite identificar o fluxo de trabalho:

```
🐞 Erro no n8n: {{ $('Error Trigger').item.json.workflow?.name || 'Sem nome' }}
```

Se preferir usar o modo de expressão completo do n8n para o assunto, você pode montar via concatenação:

```
= '🐞 Erro no n8n: ' + ($('Error Trigger').item.json.workflow?.name ?? 'Sem nome')
```

## Personalização
- **Cores/brand**: ajuste cores do botão e da barra superior (ver `background` e `color`).
- **Seções**: adicione mais campos (ex.: timestamp, ID da execução, ambiente) criando novas linhas na tabela.
- **Fallbacks**: o template inclui `??` para valores ausentes; personalize os textos de fallback se desejar.

## Changelog
- `feat(email):` adiciona `n8n-error-email.html` com layout responsivo simples, botão de acesso à execução e tratamento básico de caracteres especiais.

---
Dúvidas ou melhorias? Abrir PRs/discussões no repositório.
