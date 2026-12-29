# Roadmap — Loja de Pontos (`discourse-points-segredin`)

## 1. Status Atual (Baseline pós-auditoria)

- **Versão:** `v0.5.1` documentada (`v0.5.0` no header de `plugin.rb`), em produção no `segredin.com`.
- **Saúde Técnica:** Auditoria das 30 regras Discourse concluída (`VERIFY_PEER`, `Guardian`, Sidekiq assíncrono, specs RSpec), cache `Rails.cache.fetch` ativo em `public_cosmetics`, `MutationObserver` com `api.cleanupApp` e suporte a `prefers-reduced-motion`.

---

## 2. Concluído (Histórico + correções aplicadas)

- **Correções de Performance e Ciclo de Vida (Auditoria Técnica):**
  - Adicionado `Rails.cache.fetch(..., expires_in: 5.minutes)` em `inventory_controller.rb#public_cosmetics` para eliminar sobrecarga por navegação SPA.
  - Adicionado teardown via `api.cleanupApp` para o `MutationObserver` em `assets/javascripts/discourse/initializers/points-mall.js`.
  - Ajustados blocos `@media (prefers-reduced-motion: reduce)` em `assets/stylesheets/common/points-mall.scss`.
- **`v0.5.1` (30/09/2026) — Sequências de Check-in:** Corrigido Cartão de Reposição (`perform_makeup` + recálculo em cascata via `recalculate_streaks_for_user`), migration `20260930000024` e endpoint admin `/manage/checkins/recalculate`.
- **`v0.5.0` (22/09/2026) — Auditoria Discourse:** Remoção de bypass SSL (`VERIFY_NONE` → `VERIFY_PEER`), job Sidekiq `PointsMallFulfillExternalOrder` com estorno automático, autorização em `orders#show`, expiração automática de cosméticos (10 min + JIT) e specs RSpec (`orders_controller_spec.rb`, `inventory_controller_spec.rb`).
- **`v0.3.0–v0.4.33`:** Produtos híbridos (pontos/R$), ranking em 2 camadas, i18n trilingue (`pt_BR`, `en`, `zh_CN`), atalho `/loja` e `addTrackedPostProperties`.

---

## 3. Em Andamento / Próximo Ciclo

- [ ] **Sincronizar versão em `plugin.rb`:** Atualizar `# version: 0.5.0` para `0.5.1` (ou próxima release) mantendo alinhamento com o histórico.
- [ ] **Integração Pix Automática (PagHiper):** Implementar webhook assíncrono para baixa imediata de pedidos em R$ e liberação automática de pontos ou grupo `apoiador`.
- [ ] **Notificações nativas no Discourse:** Avisar o membro na entrega de pedidos, 3 dias antes do vencimento de cosméticos e quando a sequência diária estiver em risco.

---

## 4. Backlog / Futuro

- [ ] **Analytics administrativo e exportação:** Gráficos de emissão/resgate de pontos e exportação CSV de pedidos no painel Admin.
- [ ] **Job assíncrono para recálculo global:** Migrar `PointsMallCheckin.recalculate_all_streaks!` para Sidekiq caso o volume de usuários cresça significativamente.
- [ ] **Badges de sequência e metas:** Concessão automática de badges por marcos de check-in (7, 30, 100 dias) e resgates na loja.
- [ ] **Precedência visual unificada:** Documentar e refinar prioridade entre cosméticos da loja, `discourse-user-styles-segredin` e `discourse-vip-nicks`.
