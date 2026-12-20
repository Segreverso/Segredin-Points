# Loja de Pontos (Discourse) (`discourse-points-segredin`)

> **Resumo:** Plugin completo de gamificação, loja de resgates e check-in diário desenvolvido para o fórum Segredin.com no Discourse. Permite que membros acumulem pontos por presença diária, conquistem sequências e troquem saldo por produtos físicos, virtuais, cosméticos equipáveis (molduras de avatar e brilhos de nick) ou itens híbridos com checkout externo em Reais (R$).

---

## 📋 Ficha Técnica
| Item | Detalhe |
| :--- | :--- |
| **Stack** | Ruby on Rails 7+, PostgreSQL / SQLite, Sidekiq, Ember.js (Glimmer `.gjs`), SCSS |
| **Status** | Ativo / Produção (`v0.5.1` no `ROADMAP.md`; `v0.5.0` no `plugin.rb`) |
| **Ecossistema** | Segredin (`segredin.com`) |
| **Repositório** | `git@gitlab.com:segreverso/discourse-points-segredin.git` (`origin`) e `git@github.com:Segreverso/discourse-points-segredin.git` (`github`) |
| **Relacionados** | [discourse-leaderboard-segredin](../discourse-leaderboard-segredin/README.md) \| [discourse-vip-nicks](../discourse-vip-nicks/README.md) \| [webmcp-sandbox](../webmcp-sandbox/README.md) |

---

## ✨ Funcionalidades Principais
- **Loja de Resgates Híbrida:** Suporte a produtos resgatáveis por pontos ou compra direta em Reais (R$) via link externo (`external_url`), além de concessão automática de grupo VIP (`grant_group_id`).
- **Check-in Diário e Cartão de Reposição:** Calendário visual de presença com pontuação progressiva, recálculo em cascata de sequências (`PointsMallCheckin.recalculate_streaks_for_user`) e endpoint admin de reparo.
- **Cosméticos Públicos e Inventário:** Molduras de avatar (`jn-avatar-frame-*`) e brilhos de nickname (`jn-user-flair-*`) com expiração automática, limpeza Just-in-Time e automação VIP para o grupo `apoiador`.
- **Ranking Resiliente em 2 Camadas:** Leitura do `GamificationLeaderboard` com fallback nativo em consulta SQL sobre `PointsMallCheckin`.
- **Histórico de Pedidos e Painel Admin:** Paginação client-side, linha do tempo de entrega, entrega externa assíncrona via Sidekiq (`PointsMallFulfillExternalOrder`) e i18n em `pt_BR`, `en` e `zh_CN`.

---

## 🗂️ Estrutura do Projeto
```text
discourse-points-segredin/
├── plugin.rb                                           # Entrypoint, versão e registro de assets/rotas
├── README.md
├── ROADMAP.md
├── admin/assets/javascripts/discourse/                 # Controlador e template Glimmer do painel admin
├── app/
│   ├── controllers/discourse_points_mall/              # Check-ins, inventário, pedidos e admin
│   └── models/                                         # PointsMallCheckin e modelos da loja
├── assets/
│   ├── javascripts/discourse/                          # Initializers (DOM Observer), controllers e templates .gjs
│   └── stylesheets/                                    # common/points-mall.scss e mobile/points-mall.scss
├── config/locales/                                     # client.pt_BR.yml, client.en.yml, client.zh_CN.yml, server.pt_BR.yml
├── db/migrate/                                         # Migrations (inclui reparo histórico 20260930000024)
├── lib/
└── spec/requests/discourse_points_mall/                # Testes RSpec (orders e inventory)
```

---

## 🚀 Como Usar / Deploy
1. Adicione o repositório do plugin aos `hooks.after_code` no `app.yml` do Discourse e execute `./launcher rebuild app` para rodar as migrations e pré-compilar os assets.
2. Ative `points_mall_enabled` em **Admin → Configurações → Plugins** e configure opcionalmente os serviços externos se utilizados.
3. Antes de enviar alterações de SCSS, valide a compilação localmente com `npx sass` para evitar falhas no `rake assets:precompile`.

---

## 🗺️ Planejamento
Acompanhe o andamento, prioridades e próximos passos no [ROADMAP.md](ROADMAP.md).
