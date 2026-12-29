# Loja de Pontos (`discourse-points-segredin`)

## 1. Visão Geral e Propósito

Plugin completo de gamificação, check-in diário, inventário de cosméticos e loja de resgates para o fórum **Segredin.com** no Discourse (`v0.5.0` em `plugin.rb` / `v0.5.1` no histórico de correções). Permite acumular pontos por presença diária, recuperar dias perdidos com Cartão de Reposição e trocar saldo por produtos físicos, virtuais, cosméticos equipáveis (molduras de avatar e brilhos de nick) ou itens com checkout externo em Reais (R$).

- **Repositórios:** `git@gitlab.com:segreverso/discourse-points-segredin.git` (`origin`) e `git@github.com:Segreverso/discourse-points-segredin.git` (`github`)
- **Ecossistema:** Segredin (`segredin.com`)
- **Relacionados:** [discourse-leaderboard-segredin](../discourse-leaderboard-segredin/README.md) | [discourse-vip-nicks](../discourse-vip-nicks/README.md) | [discourse-daily-challenge](../discourse-daily-challenge/README.md)

---

## 2. Arquitetura e Fluxo Técnico

```text
discourse-points-segredin/
├── plugin.rb                                           # Entrypoint, rotas (/loja, /points-mall, /admin), serializers e jobs
├── admin/assets/javascripts/discourse/                 # Painel Admin aninhado (discourse-points-mall-manage)
├── app/
│   ├── controllers/discourse_points_mall/              # checkins, inventory, orders, products, addresses, shouts, admin_*
│   ├── jobs/regular/points_mall_fulfill_external_order.rb
│   └── models/                                         # PointsMallProduct, Order, Checkin, Address, MakeupCard, Shout
├── assets/
│   ├── javascripts/discourse/                          # Initializer (points-mall.js), controllers e templates .gjs
│   └── stylesheets/                                    # common/points-mall.scss e mobile/points-mall.scss
├── config/locales/                                     # pt_BR, en, zh_CN
├── db/migrate/                                         # Migrations (inclui 20260930000024 de reparo de sequências)
├── lib/discourse_points_mall/                          # Engine, PointsManager, MakeupPricing, Cosmetics
└── spec/requests/discourse_points_mall/                # Specs RSpec (orders e inventory)
```

### Fluxo de Dados, Jobs e Serializers
- **Rotas Públicas e Autenticadas:** Disponíveis em `/loja/*` e `/points-mall/*`, incluindo `/loja/cosmeticos` (`inventory#public_cosmetics`) para exibição consistente de molduras e brilhos a todos os visitantes.
- **Serializers:** Injeta `points_balance` em `current_user` e `jn_cosmetic_avatar_frame` em `basic_user`, `user_card` e `post` (validando expiração).
- **Jobs Sidekiq:**
  - `PointsMallFulfillExternalOrder`: entrega externa assíncrona com verificação SSL (`VERIFY_PEER`), idempotência por `order.id` e estorno automático em caso de falha.
  - `PointsMallExpireCosmetics` (a cada 10 min) e limpeza Just-in-Time para remover cosméticos vencidos.
  - `PointsMallCleanupShouts` (a cada 1 hora) para expiração de mensagens conforme `points_mall_shout_ttl_hours`.

---

## 3. Configuração e Settings

As configurações ficam em `config/settings.yml` (**Admin → Configurações → Plugins**):
- Habilitação global (`points_mall_enabled`), regras de check-in diário, custo/limites do Cartão de Reposição, integração com `discourse-gamification`, TTL de shouts (`points_mall_shout_ttl_hours`) e concessão automática de grupo VIP (`grant_group_id` / `apoiador`).

---

## 4. Segurança, Performance e UI/UX

- **Cache Rails em Cosméticos Públicos:** `inventory_controller.rb#public_cosmetics` utiliza `Rails.cache.fetch("discourse_points_mall/public_cosmetics/v1", expires_in: 5.minutes)` combinado com cache em memória no frontend (`points-mall.js`), evitando consultas repetidas ao PostgreSQL a cada troca de rota SPA.
- **`MutationObserver` com Teardown (`cleanupApp`):** Em `assets/javascripts/discourse/initializers/points-mall.js`, o observador DOM é desconectado via `api.cleanupApp(...)`, evitando acúmulo de listeners em sessões longas.
- **Segurança & `Guardian`:** `orders#show` valida propriedade do pedido via `Guardian`; erros internos em `inventory_controller.rb` retornam resposta genérica sem vazar stack/detalhes; chamadas HTTP externas usam `VERIFY_PEER`.
- **Acessibilidade (`prefers-reduced-motion`):** `assets/stylesheets/common/points-mall.scss` possui blocos `@media (prefers-reduced-motion: reduce)` para desativar animações de cosméticos quando solicitado pelo sistema.
- **Integridade de Sequências:** `PointsMallCheckin.recalculate_streaks_for_user` corrige sequências em cascata após uso do Cartão de Reposição, com endpoint admin `POST /admin/plugins/discourse-points-mall/manage/checkins/recalculate`.

---

## 5. Deploy e Verificação

1. Adicione o plugin aos `hooks.after_code` no `app.yml` e execute `./launcher rebuild app`.
2. Antes de qualquer commit em `points-mall.scss`, valide a compilação com `npx sass` para prevenir `Discourse::ScssError`.
3. **Checklist de Verificação:**
   - **Admin:** Testar **Admin → Plugins → Loja de Pontos** (produtos, pedidos, estorno e botão de recálculo de check-ins).
   - **Membro (Desktop e Mobile):** Realizar check-in diário, equipar/desequipar cosmético em `/loja` e validar exibição em tópicos e `#user-card`.
   - **Anônimo (`anon`):** Confirmar que `/loja/cosmeticos` carrega estilos públicos e rotas privadas (`/loja/pedidos`, `/loja/inventario`) retornam bloqueio de autenticação.
