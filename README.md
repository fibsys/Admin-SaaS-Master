# ERP SAAS – FINALIZAÇÃO DO PROJETO (PRODUÇÃO)

## Status Executivo

Projeto em fase de **fechamento técnico para produção comercial**.

Base já operacional:

- Nginx (gateway SSL e roteamento)
- Auth API (`8001`)
- SaaS API (`8002`)
- Tenant API (`8003`)
- PostgreSQL (`erp_saas`)
- Frontend Admin SaaS e Frontend ERP-ISP

## Arquitetura Consolidada

Fluxo principal:

```text
Cliente → Nginx → Auth API (JWT) → SaaS API → Tenant API → PostgreSQL
```

Diretórios de produção:

```text
/opt/erp-saas/services/auth-api
/opt/erp-saas/services/saas-api
/opt/erp-saas/services/tenant-api
/opt/erp-saas/services/admin-saas-master
/opt/erp-saas/app
/etc/nginx/sites-enabled/fibsys.net.br.conf
```

## Endpoints Críticos de Operação

### Auth
- `POST /auth/login`
- `GET /auth/me`

### SaaS Core
- `GET /api/saas/health`
- `GET /api/saas/admin/isps`

### Billing / Gateway
- `POST /api/saas/payment-gateways`
- `GET /api/saas/payment-gateways`
- `POST /api/saas/webhooks/asaas`

## Confirmação de Endpoints Faltantes

Abaixo está a confirmação objetiva de endpoints ainda ausentes para considerar o produto **comercialmente finalizado**.

| Domínio | Endpoint esperado | Status atual |
|---|---|---|
| Billing | `POST /api/saas/billing/subscriptions` | ❌ Ausente |
| Billing | `GET /api/saas/billing/subscriptions/{tenantId}` | ❌ Ausente |
| Billing | `POST /api/saas/billing/invoices/generate` | ❌ Ausente |
| Billing | `POST /api/saas/billing/invoices/{id}/pay` | ❌ Ausente |
| Assinatura | `POST /api/saas/billing/plans` | ❌ Ausente |
| Assinatura | `GET /api/saas/billing/plans` | ❌ Ausente |
| Provisionamento | `POST /api/tenant/provision` | ❌ Ausente/Não consolidado |
| Provisionamento | `POST /api/tenant/provision/rollback` | ❌ Ausente |
| RBAC | `GET /api/saas/admin/roles` | ❌ Ausente |
| RBAC | `POST /api/saas/admin/roles` | ❌ Ausente |
| RBAC | `POST /api/saas/admin/roles/{id}/permissions` | ❌ Ausente |

> Observação: endpoints de pagamento/gateway e webhook já existem, porém **não substituem** o módulo completo de billing (assinatura, ciclo de cobrança, baixa, inadimplência e provisão automatizada).

## Banco de Dados

- Database: `erp_saas`
- Tabela-chave: `public.payment_gateway_configs`
- Regra de integridade: `UNIQUE (tenant_id, provider, environment)`

## Checklist de Finalização (Go-Live)

### Bloco 1 — Obrigatório antes de produção comercial

- [ ] Billing completo implementado (ciclo de assinatura/cobrança)
- [ ] Processamento real de webhook Asaas (eventos + reconciliação)
- [ ] Provisionamento automático de tenants (pós-criação/pós-pagamento)
- [ ] RBAC avançado com matriz de permissões por perfil
- [ ] Separação física ou estratégia formal de isolamento por tenant

### Bloco 2 — Confiabilidade e operação

- [ ] Logs estruturados centralizados
- [ ] Métricas e alertas (latência, erro, disponibilidade)
- [ ] Health checks reais em todos os serviços
- [ ] Backup/restore validado para PostgreSQL
- [ ] Runbook de incidentes e rollback

### Bloco 3 — Segurança e compliance

- [ ] JWT + refresh com política de expiração definida
- [ ] Revisão de headers obrigatórios por rota (`Authorization`, `X-Tenant-ID`)
- [ ] Hardening de Nginx + TLS
- [ ] Auditoria de permissões administrativas

## Critérios de Aceite para “Projeto Finalizado”

O projeto só é considerado finalizado para produção comercial quando:

1. 100% dos endpoints críticos responderem conforme contrato.
2. Fluxo completo: login → autorização → operação SaaS → cobrança → webhook → provisão.
3. Observabilidade ativa com alertas funcionais.
4. Segurança validada sem falhas críticas abertas.
5. Procedimentos de backup/recuperação testados com evidência.

## Verificação de Finalização (Status Atual)

### Resultado objetivo

- **Finalização comercial:** `NÃO CONCLUÍDA`
- **Finalização técnica estrutural:** `CONCLUÍDA`

### Matriz de verificação

| Item | Status | Evidência esperada |
|---|---|---|
| Endpoints críticos respondendo | Em validação | coleção de testes + status codes |
| Endpoints de billing e assinatura | Faltantes | contratos REST implementados e testados |
| Billing ponta a ponta | Pendente | assinatura/cobrança/webhook/provisão funcionando |
| Observabilidade ativa | Pendente | dashboards + alertas ativos |
| Segurança/RBAC completo | Pendente | matriz de permissões aplicada e testada |
| Backup e recuperação | Pendente | teste de restore com evidência |

## Plano Objetivo de Execução (Fechar Hoje)

1. **Validar endpoints** Auth/SaaS/Billing/Webhook.
2. **Implementar endpoints faltantes** de Billing/RBAC/Provisionamento.
3. **Fechar Billing** com processamento de eventos Asaas.
4. **Automatizar provisionamento** de tenant pós-evento válido.
5. **Aplicar RBAC completo** em rotas administrativas.
6. **Ativar observabilidade** (logs, métricas, alertas).
7. **Executar teste final ponta a ponta** e registrar evidências.

## Entregável Final Esperado

- Sistema apto para produção comercial.
- Fluxo financeiro operacional e auditável.
- Operação monitorável com resposta a incidentes.
- Governança de acesso consistente (RBAC).
