# Roadmap — Loja de Pontos (Discourse) (`discourse-points-segredin`)

## 📊 Painel de Status
| Indicador | Valor |
| :--- | :--- |
| **Estado Atual** | Ativo / Produção (`v0.5.1` documentada; `v0.5.0` registrada em `plugin.rb`) |
| **Progresso Geral** | 1 de 5 fases concluídas (Fase 0 concluída; Fases 1 a 4 planejadas) |
| **Foco Imediato** | Automatizar checkout PIX via webhook (PagHiper) e notificações nativas de entrega e expiração |
| **Última Referência** | v0.5.1 (30/09/2026) — Correção crítica de sequências de check-in e migration `20260930000024` |

---

## 🚦 Progresso por Fase
| Fase | Objetivo | Status | Progresso |
| :--- | :--- | :---: | :---: |
| **Fase 0** | Estabilidade, auditoria Discourse (30 regras) e correções críticas | ✅ Concluída | `7/7 itens` |
| **Fase 1** | Automação de checkout (PagHiper) e ponte WebMCP | 🎯 Em andamento | `0/2 itens` |
| **Fase 2** | Notificações nativas de entrega, expiração e sequência em risco | ⏳ Pendente | `0/3 itens` |
| **Fase 3** | Analytics administrativo, exportação CSV e otimização Sidekiq | ⏳ Pendente | `0/3 itens` |
| **Fase 4** | Conquistas avançadas (badges) e reposição estendida | ⏳ Pendente | `0/3 itens` |

---

## 🎯 Próximos Passos (Por Prioridade)

### 🔴 Prioridade Alta
- [ ] **Integração Pix Automática (PagHiper):** Implementar webhook assíncrono para dar baixa imediata em pedidos da loja e liberar pontos ou o grupo VIP `apoiador` automaticamente.
- [ ] **WebMCP Bridge / Bot:** Suportar execução de comandos de compras via agentes interativos no fórum.

### 🟡 Prioridade Média
- [ ] **Notificações nativas no Discourse:** Avisar o usuário quando um pedido for entregue/concluído, 3 dias antes da expiração de cosméticos e às 20h quando a sequência diária estiver em risco.
- [ ] **Painel financeiro e exportação:** Adicionar gráfico de emissão/resgate de pontos no admin e exportação CSV/Excel do histórico de pedidos.
- [ ] **Escalabilidade do recálculo:** Migrar `PointsMallCheckin.recalculate_all_streaks!` para job Sidekiq assíncrono caso a base ultrapasse 100.000 usuários ativos.

### 🟢 Prioridade Baixa
- [ ] **Badges dinâmicas e de sequência:** Conceder conquistas automáticas por metas de resgates na loja e marcos consecutivos de check-in (7, 30, 100 dias).
- [ ] **Reposição estendida:** Ampliar a janela de reposição para meses anteriores com custo progressivo e suporte a lacunas por manutenção programada.

---

## ✅ Histórico e Entregas Concluídas
- **v0.5.1 (30/09/2026) — Correção de Sequências de Check-in:** Corrigidas 4 falhas encadeadas no uso do Cartão de Reposição (`perform_makeup` sem `streak_days: 1` fixo, propagação em cascata via `recalculate_streaks_for_user`, `current_streak` preservado antes do check-in do dia, migration `20260930000024` e endpoint `POST /admin/plugins/discourse-points-mall/manage/checkins/recalculate`).
- **v0.5.0 (22/09/2026) — Auditoria Discourse (30 Regras):** Remoção de domínios legados (`pan.justnainai.com`, `game.justnainai.com`), remoção de `VERIFY_NONE` para `VERIFY_PEER`, criação do job Sidekiq `PointsMallFulfillExternalOrder` com estorno automático, `orders#show` com `Guardian`, limpeza JIT e job de 10 min para expiração de cosméticos, além de testes RSpec (`orders_controller_spec.rb` e `inventory_controller_spec.rb`).

| Versão | Data | Módulo Afetado | Resumo da Alteração |
| :--- | :--- | :--- | :--- |
| **v0.5.1** | 30/09/2026 | Models / Controllers / Migration / Admin GJS | Correção de sequência no Cartão de Reposição, recálculo em cascata e botão admin |
| **v0.5.0** | 22/09/2026 | Backend / Segurança / Sidekiq / Specs | Auditoria completa (30 regras), remoção de bypass SSL, job assíncrono e expiração de cosméticos |
| **v0.4.30–0.4.33** | Ago–Set/2026 | Initializers / Routes / Admin | `addTrackedPostProperties` (Discourse v3.5+), isolamento de rotas admin e atalho `/loja` |
| **v0.4.21–0.4.29** | Ago/2026 | API / GJS / SCSS / i18n | Cosméticos públicos (`/loja/cosmeticos`), automação VIP `apoiador`, i18n trilingue e inventário paginado |
| **v0.3.0–0.4.2** | Ago/2026 | Backend / GJS / SCSS | Produtos híbridos (pontos ou R$), ranking em 2 camadas, data fixa `DD/MM/YYYY` e paginação de pedidos |

---

## 🧠 Decisões Técnicas e Riscos
- **Decisões:** Ranking em 2 camadas (Gamification + fallback SQL em `PointsMallCheckin`); endpoint público `/loja/cosmeticos` para exibição consistente a visitantes; seletores `jn-user-flair-*` restritos a cor/fonte/sombra para evitar layout shift; entrega externa desacoplada via Sidekiq com chave de idempotência por `order.id`; formatação `DD/MM/YYYY` fixa para histórico transacional.
- **Riscos / Débitos:** Sincronizar a versão exibida em `plugin.rb` (`0.5.0`) com a `v0.5.1` documentada; evitar edições parciais em `common/points-mall.scss` sem validar previamente com `npx sass` (incidente anterior de `Discourse::ScssError`); manter atenção à precedência visual entre cosméticos da loja e `discourse-vip-nicks`.
