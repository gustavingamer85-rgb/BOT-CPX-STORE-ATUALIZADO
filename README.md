# 🛒 Bot de Vendas para Discord (Node.js)

Estoque + entrega automática, PIX via PurinCash, carrinho em canal privado, cupons de desconto, painéis (produto único e com variações), tickets, moderação, feedback, logs e cargo pós-compra.

## Requisitos
- Node.js **18+** (usa `fetch` nativo)
- Um domínio/URL público com HTTPS apontando para a porta do bot (VPS + Nginx/Caddy, Railway, Render, ngrok para testes...). Necessário para o **webhook** da gateway.

## 1) Criar a aplicação no Discord
1. https://discord.com/developers/applications → **New Application**.
2. **Bot** → copie o **TOKEN**. (Não precisa ativar Privileged Intents.)
3. Convide o bot com os escopos `bot applications.commands` e permissões: *Administrator* (mais simples) ou Gerenciar Canais, Gerenciar Cargos, Gerenciar Mensagens, Banir e Expulsar Membros, Enviar Mensagens, Ver Canais, Anexar Arquivos.
4. No servidor, deixe o **cargo do bot acima** do cargo de Cliente.

## 2) Instalar e rodar
```bash
npm install
cp .env.example .env     # preencha tudo
npm start
```
(Em produção use `pm2 start index.js --name loja`.)

## 3) Gateway PurinCash
O bot usa a API oficial da PurinCash ([docs.purincash.com](https://docs.purincash.com)). No `.env` só precisa de **duas** variáveis:

| Variável | Onde pegar |
|---|---|
| `PURINCASH_API_KEY` | purincash.com/dashboard/api → chave `ps_live_...` (produção) ou `ps_test_...` (sandbox) |
| `PURINCASH_WEBHOOK_SECRET` | mesma tela (Equipe & API → Developer API) |

Como funciona:
- O bot cria a cobrança em `POST /v1/charges` e já manda o `callbackUrl` (`PUBLIC_URL/webhook/purincash`), então **não precisa cadastrar a URL no painel**.
- O webhook (`charge.paid`) é aceito só se a assinatura **HMAC-SHA256** (`X-Webhook-Signature`) bater com o seu secret.
- Mesmo assim, o bot **reconsulta a cobrança na API** e confere status `paid` + valor antes de entregar. Há *polling* a cada 15s como reserva e trava anti-duplicidade.
- Se o cliente pagar **depois** de o pedido expirar, o bot ainda entrega (a gateway pode aceitar PIX tardio).

**Teste primeiro com chave `ps_test_`:** o PIX é falso (`SANDBOX_PIX_...`), então para "pagar" use:
```bash
curl -X POST https://api.purincash.com/v1/sandbox/charges/ID_DA_COBRANCA/simulate-paid -H "Authorization: Bearer ps_test_sua_chave"
```
(o ID `psc_...` aparece no `data/db.json`, campo `gatewayId`). Depois troque para `ps_live_` e faça uma compra real de valor baixo.

## 3.0) Carteira (formas de pagamento)
`/config` → **💳 Carteira** liga/desliga cada forma de pagamento:
- **PurinCash** e **EclipsePay** (PIX automático; chaves no `.env`).
- **PIX manual**: cadastre sua chave em **🔑 Configurar PIX manual**. O carrinho mostra a chave + QR/copia-e-cola com o valor, o cliente clica **✅ Já paguei** (avisa a staff) e você clica **🛡️ Aprovar compra** no carrinho — só então o produto é entregue. Só admins (Gerenciar Servidor ou `ADMIN_IDS`) conseguem aprovar.
- Com mais de uma ativa, o cliente escolhe como pagar ao finalizar. Deixe só **PIX manual** ligado para operar 100% manual.
- EclipSePay: integrada pela API oficial (`POST /v1/charges`, `GET /v1/charges/{id}`). Só entrega com `status: completed` e valor igual. Limites da gateway: R$ 0,80 a R$ 1.000 por cobrança. Webhook opcional em `PUBLIC_URL/webhook/eclipsepay` (veja `.env.example`).

## 3.1) Configuração inicial no Discord
1. `/config` → **Canais** (entregas, logs, feedback, **restock**, categoria de tickets) e **Cargos** (cliente, staff).
2. `/config` → **Aparência**: nome da loja, cor, logo, **banner animado (URL de GIF)** do painel de tickets.
3. `/config` → **Produtos** → ➕ Produto único *ou* com variações → informe nome, descrição, preço, imagem e banner (URLs; GIF animado funciona).
4. `/config` → **🎟️ Cupons** → ➕ Novo cupom (código, desconto `10%` ou valor fixo `5,00`, máx. de usos, validade em dias, um uso por pessoa).
5. Dentro do produto: **📦 Estoque** (um item por linha) → **📤 Enviar painel** no canal desejado.
6. `/painel-ticket` no canal de atendimento.

## Restock
Defina o **Canal de restock** em `/config → Canais`. Ao adicionar estoque (Produto → 📦 Estoque) o bot posta o aviso "📦 RESTOCK!" com botão **Comprar Agora** que leva ao painel do produto (responda NÃO no campo "Avisar no canal de restock" para não anunciar).

## Visual (Components V2)
Painéis de produto, painel/ticket e restock usam o layout de "container" (precisa de discord.js ≥ 14.19 → rode `npm install`). Painéis antigos (embed) não viram o novo visual sozinhos: use **📤 Enviar painel** de novo e apague os antigos.

## Fluxo de compra (carrinho)
Cliente clica em **Comprar** (ou escolhe a variação) → o bot abre um **canal privado `carrinho-usuario`** (na mesma categoria dos tickets) com o resumo do pedido e os botões:
- **🎟️ Cupom** — aplica/remove um cupom e mostra o total.
- **✅ Finalizar compra** — gera o PIX (copia-e-cola + QR) no próprio canal.
- **❌ Cancelar** — apaga o carrinho (a staff também pode).

Ao pagar, o bot: tira 1 item do estoque, **envia na DM**, posta no **canal de entregas** (sem mostrar o item), registra nos **logs**, dá o **cargo de cliente**, atualiza o estoque nos painéis e oferece o botão **⭐ Avaliar**. O canal do carrinho é apagado sozinho. Se a DM do cliente estiver fechada, o produto aparece no próprio carrinho (que fica 30 min).
Um carrinho por pessoa; carrinho parado 30 min sem PIX gerado é apagado. Cupom de 100% entrega sem cobrar PIX.

## Cupons
Criados em `/config → 🎟️ Cupons`. O uso é reservado ao gerar o PIX e devolvido se o pedido expirar ou for cancelado. Cupons que deixariam o total entre R$ 0,01 e R$ 0,79 são recusados (mínimo da gateway é R$ 0,80).

## Comandos de moderação
| Comando | O que faz | Permissão |
|---|---|---|
| `/clear quantidade [usuario]` | Apaga até 100 msgs (só as de até 14 dias) | Gerenciar Mensagens |
| `/ban usuario [motivo] [apagar_dias]` | Bane (funciona por ID, mesmo fora do servidor) | Banir Membros |
| `/kick usuario [motivo]` | Expulsa | Expulsar Membros |
| `/lock [canal]` | Tranca o canal para @everyone; use de novo para destrancar | Gerenciar Canais |
| `/say mensagem [canal]` | Bot envia a mensagem (`\n` = quebra de linha; @everyone/@here não funcionam) | Gerenciar Servidor |
| `/embed [canal]` | Abre formulário (título, descrição, cor, imagem/GIF, rodapé) e envia o embed | Gerenciar Servidor |
| `/pegar-estoque produto usuario quantidade` | Tira itens do estoque e manda na DM do usuário (produto com autocomplete) | Gerenciar Servidor |

`/ban` e `/kick` respeitam hierarquia de cargos (você e o bot). Ban, kick, clear, lock, say, embed e pegar-estoque ficam registrados no canal de logs.

## Tickets
Painel com menu: **Suporte / Dúvidas / Resgatar produto**. Em *Resgatar produto* o bot mostra a **última compra entregue** do usuário; se ele confirmar ✅, abre o ticket já com os dados do pedido e botão da staff para **reenviar a entrega**. Ao fechar, a transcrição vai para o canal de logs.

## Estrutura
```
index.js           inicia bot, registra comandos
src/config.js      painel /config (canais, cargos, aparência, produtos, estoque)
src/products.js    monta/atualiza os painéis de venda
src/cart.js        carrinho em canal privado (comprar -> cupom -> PIX)
src/coupons.js     cupons de desconto
src/mod.js         /clear /ban /kick /lock /say /embed /pegar-estoque
src/orders.js      PIX, finalização, entrega, polling
src/gateway.js     despacha para a gateway do pedido
src/gateways/      purincash.js (API + webhook) e eclipsepay.js
src/wallet.js      formas de pagamento ativas + PIX estático (manual)
src/ticket.js      painel e fluxo de tickets
src/feedback.js    avaliações
src/web.js         /webhook/purincash e /health
data/db.json       banco (criado automaticamente — faça backup!)
```

## Limitações conhecidas
- Banco em JSON (ótimo para lojas pequenas/médias, 1 instância). Para escala, migre para SQLite/Postgres.
- Quantidade fixa de 1 por compra (para dar mais de 1 item manualmente, use `/pegar-estoque`).
- Se o último item for vendido para duas pessoas ao mesmo tempo, a 2ª recebe aviso e a staff é alertada nos logs (entrega manual).
- Limite da API PurinCash: 120 requisições/min (o polling usa 1 por pedido pendente a cada 15s).
- Faça um teste completo (sandbox e depois uma compra real de valor baixo) antes de lançar.


## Atendimento (tickets) e entrega
- Botão **🙋 Assumir** no ticket: avisa o cliente na DM ("Seu ticket foi assumido" + botão *Ir para o ticket*).
- Ao fechar (botão do cliente ou **Fechar** no Painel Staff, que pergunta o motivo), o cliente recebe na DM "Atendimento finalizado" (protocolo, quem encerrou, quando, motivo) e a avaliação de 1 a 5 estrelas, enviada ao canal de **feedback**.
- O botão **Ver transcript** abre `PUBLIC_URL/transcript/<token>` (link aleatório; as páginas ficam em `data/transcripts/`). Sem `PUBLIC_URL` no `.env`, o transcript vai como arquivo `.txt` na própria DM.
- A entrega de produtos usa o layout "Entrega concluída / Resumo do pedido / Seus produtos".
