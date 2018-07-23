## Alice
```javascript
const Alice = require('yandex-dialogs-sdk')
const alice = new Alice()
```

- `welcome()` -> [Alice.welcome](#alicewelcome) fires on initialising chat session with user  
- `command()` - sets handler
- `any()` - 
- `goodbye()` - 

## Context

```javascript
alice.any(ctx => ctx.reply('i am context')
```

- `[ctx.req]` - [Request Body](https://github.com/fletcherist/yandex-dialogs-sdk/blob/master/src/types/webhook.d.ts#L3)
- `[ctx.originalUtterance]` shortcut for `[ctx.req.request.original_utterance]`
- `reply` -> Context.reply
- `replyWithImge` -> Context.replyWithImage

# alice.welcome
asdsdasd
