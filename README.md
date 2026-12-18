# Du Garrido – cardápio digital (Vercel)

Pasta pronta para a Vercel: `index.html` (o site) e `api/chat.js` (a função da IA, que guarda a chave em segurança).

## Passo a passo

1. **Chave da IA (grátis):** entre em https://aistudio.google.com/apikey com sua conta Google e crie uma chave. Não compartilhe com ninguém.
2. **GitHub:** crie uma conta em github.com, clique em New repository, e depois em Add file > Upload files. Envie **index.html**, a pasta **api** (com chat.js) e este README mantendo a estrutura. Clique em Commit.
3. **Vercel:** em vercel.com, entre com o GitHub, clique em Add New > Project, escolha o repositório e clique em Deploy.
4. **Chave na Vercel:** no projeto, vá em Settings > Environment Variables e crie `GEMINI_API_KEY` com a sua chave. Depois vá em Deployments > ... > Redeploy.
5. **Teste:** abra o endereço do site, toque em "Pergunte ao Du" e converse.

## Ajustes
- **Modelo da IA:** por padrão usa `gemini-3.8-flash`. Se der erro de modelo, veja o nome atual no Google AI Studio e crie a variável `GEMINI_MODEL` na Vercel com ele.
- **WhatsApp, preços e sabores:** ficam no início do `<script>` do `index.html` (variáveis WHATSAPP e MENU).
- **Limites:** a função aceita até 15 mensagens por minuto por pessoa, e o plano grátis do Google tem limite diário. Se estourar, a atendente passa a dar só respostas básicas e o pedido continua funcionando.
- **Segurança:** a chave só existe na Vercel. Nunca cole a chave no `index.html`.
