# Blux Bot

App Android de respostas automáticas só para WhatsApp e WhatsApp Business.

- **Baixar:** https://ai-apps-spec.github.io/Blux-Bot/
- **Versão atual:** 1.0.0
- Pacote: `com.bluxbot.app`

## Como funciona

Você cadastra regras de palavra-chave → resposta (use `*` para responder
qualquer mensagem). Quando chega uma mensagem no WhatsApp ou no WhatsApp
Business, o Blux Bot lê a notificação e responde pela ação de responder
da própria notificação — uma resposta por mensagem, nunca a mesma 2x,
mesmo com o app fechado.

Na primeira entrada, o app pede as permissões necessárias (notificações,
acesso às notificações, bateria sem restrições e início automático,
conforme o aparelho). Sem conceder todas, as regras não funcionam.

O app também avisa quando sai uma atualização nova: ele consulta o
arquivo público `version.json` desta página e, se houver versão maior,
mostra a janela de atualização. Nenhum dado das suas regras ou mensagens
sai do aparelho.

## Limite

O bot só responde quando a notificação chega com a ação de responder.
Com a conversa aberta no WhatsApp, pode não notificar — e aí ele não
responde aquela mensagem.
