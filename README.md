# 📘 README — Plataforma MERN Segura com KYC, LGPD e Apps Mobile

## Visão Geral

Este repositório contém a base de uma plataforma em **MERN Stack**:

* **Backend**: Node.js + Express.js
* **Banco de Dados**: MongoDB Atlas (cluster replicado, alta disponibilidade)
* **Web Admin**: React (Painel Administrativo)
* **Mobile**: React Native (Android/iOS)
* **Infraestrutura**: AWS (ECS Fargate/EC2, S3, CloudFront, WAF, Route 53, ACM, Secrets Manager, CloudWatch)
* **Segurança**: TLS 1.3, criptografia de dados sensíveis com AES-256, 2FA (TOTP/SMS/Email), biometria (Face/TouchID)
* **Conformidade**: Módulos de KYC e LGPD integrados
* **Notificações**: Push via FCM (Android) e APNs (iOS)

> Objetivo: entregar uma plataforma escalável, segura e em conformidade, com pipeline de CI/CD e publicação nas lojas.

---

## Arquitetura (alto nível)

* **Cliente Web** (React) servido por **S3 + CloudFront** (TLS 1.3).
* **API** (Node/Express) em **AWS ECS Fargate** atrás de **ALB** + **AWS WAF**.
* **MongoDB Atlas** em VPC própria com **PrivateLink/VPC Peering** para a VPC da AWS (sem tráfego público).
* **Secrets** no **AWS Secrets Manager** (chaves AES, tokens KYC, credenciais).
* **Logs & Métricas**: CloudWatch (logs), X-Ray (tracing opcional); alarmes no SNS/Email.
* **Armazenamento de mídia**: S3 (server-side encryption), políticas de acesso mínimas (IAM) e pré-assinadas (presigned URLs) quando necessário.
* **Push**: microserviço de notificações assíncronas com fila (SQS) para FCM/APNs.

```
[React Web: S3/CloudFront]  -> HTTPS (TLS 1.3)
[React Native Apps]         -> HTTPS (TLS 1.3) -> [ALB + WAF] -> [API Node/Express on ECS]
                                                   |--> [SQS Notifications Worker]
                                                   |--> [Secrets Manager]
                                                   |--> [CloudWatch Logs]
[MongoDB Atlas - VPC Peering/PrivateLink] <--------|
```

---

## Mapas de Configuração

### Ambientes

| Ambiente | Domínio/API | Banco de Dados | Armazenamento Web | Observabilidade | Observações |
|---|---|---|---|---|---|
| Local | http://localhost:8080 | MongoDB local/Atlas dev | Web local (Vite) | Logs no console | Variáveis via `.env.local` |
| Staging | `https://api-stg.seudominio.com` | Atlas cluster (stg) | S3 `web-stg` + CloudFront | CloudWatch stg | Feature flags e testes internos |
| Produção | `https://api.seudominio.com` | Atlas cluster (prod) | S3 `web-prod` + CloudFront | CloudWatch prod | Blue/Green no ECS |

### Serviços e Endpoints (resumo)

| Serviço | Stack | Deploy | Entrada | Saídas/Dependências |
|---|---|---|---|---|
| API | Node/Express | ECS Fargate (ALB+WAF) | `443/TLS 1.3` | MongoDB Atlas, Secrets Manager, SQS, CloudWatch |
| Web Admin | React | S3 + CloudFront | `443/TLS 1.3` | API |
| Mobile | React Native (Expo) | Play/App Store | `443/TLS 1.3` | API, FCM/APNs |
| Worker Push | Node | ECS Fargate (Service) | SQS | FCM, APNs, CloudWatch |

### Segredos (fonte e escopo)

| Nome | Escopo | Origem | Rotação |
|---|---|---|---|
| `DATA_ENCRYPTION_KEY` | API | AWS Secrets Manager | 6–12 meses |
| `JWT_SECRET` | API | AWS Secrets Manager | 6–12 meses |
| `KYC_PROVIDER_API_KEY` | API | AWS Secrets Manager | conforme provedor |
| `SMTP_URL` | API | AWS Secrets Manager | trimestral |
| `FCM_SERVER_KEY` | Worker/API | Secrets Manager | anual |
| `APNS_KEY_P8` | Worker | Secrets Manager | conforme Apple |

### Controles de Segurança

| Camada | Controle | Status |
|---|---|---|
| Transporte | TLS 1.3 (ALB/CloudFront) | Obrigatório |
| App | Rate limiting, Helmet, CORS estrito | Ativo |
| Dados | AES-256-GCM em PII crítica | Ativo |
| Autenticação | JWT curto + Refresh rotacionado | Ativo |
| 2FA | TOTP + SMS/Email fallback | Opcional por usuário |
| WAF | Regras gerenciadas + listas | Ativo |

### Mapa de Rede (alto nível)

```
[Internet]
   |
   v
[CloudFront] --(TLS 1.3)--> [S3 Web]
   |
   v
[WAF] -> [ALB] --(TLS 1.3)--> [ECS/API]
                                |---> [SQS]
                                |---> [Secrets Manager]
                                |---> [CloudWatch]
                                |---> [MongoDB Atlas (PrivateLink/Peering)]

[ECS/Worker Push] <-- SQS
   |----> FCM/APNs
```

### CI/CD (gatilhos principais)

| Pipeline | Trigger | Etapas | Artefatos/Release |
|---|---|---|---|
| CI | PR/commit | Lint, Testes, Build | Relatório e cobertura |
| API Deploy | Tag/merge main | Build Docker → ECR → ECS (blue/green) | Task Definition atualizada |
| Web Admin | Tag/merge main | Build → S3 → Invalida CloudFront | Versão web atualizada |
| Mobile | Tag | EAS Build (Android/iOS) | TestFlight/Closed Testing |

### Observabilidade

| Métrica/Log | Origem | Alarme |
|---|---|---|
| Erros 5xx | ALB/API | p95 latência/erro rate |
| Fila SQS (depth) | SQS | Tamanho/idade da mensagem |
| CPU/Memory | ECS | thresholds por serviço |
| Auditoria de PII | API | anomalias de acesso |

### Publicação Mobile (chaves)

| Plataforma | Chaves/Perfis | Entrega |
|---|---|---|
| Android | Keystore (App Signing by Google) | Internal → Closed → Prod |
| iOS | Certificados/Provisioning + APNs | TestFlight → App Review |

---

## Documento Técnico de Habilidades

### Resumo Executivo

- Objetivo: plataforma MERN segura e escalável com KYC, LGPD, push e apps mobile.
- Diferenciais: criptografia app-level (AES-256-GCM), 2FA, biometria, WAF, CI/CD com blue/green, PrivateLink/Peering para Atlas e observabilidade de ponta-a-ponta.

### Decisões de Arquitetura (ADRs resumidas)

| ID | Decisão | Alternativas | Racional | Impacto |
|---|---|---|---|---|
| ADR-001 | ECS Fargate para API | EC2, Lambda | Isolamento, autoscaling, custo previsível | Simplifica deploy e blue/green |
| ADR-002 | MongoDB Atlas | RDS, DocumentDB | Operação gerenciada, features nativas | Peering/PrivateLink necessário |
| ADR-003 | AES-256-GCM app-level | Encryption-at-rest somente | Proteção de PII em caso de vazamento | Gestão de chaves/rotação |
| ADR-004 | JWT curto + Refresh | Sessão stateful | Escalabilidade, revogação via rotação | Implementação de refresh/store seguro |
| ADR-005 | S3+CloudFront web | EC2/nginx | Performance global, cache, custo | Invalidações em deploy |

### Modelo de Ameaças (STRIDE — resumo)

| Ameaça | Vetor | Mitigação |
|---|---|---|
| Spoofing | Credenciais/2FA | 2FA TOTP, biometria no mobile, rate limit |
| Tampering | Tráfego/API | TLS 1.3, assinatura webhooks KYC, idempotência |
| Repudiation | Logs | Logs estruturados, trilha de auditoria e correlação |
| Information Disclosure | PII/BD | AES-256-GCM, princípios de minimização, ROPA |
| DoS | Pico de tráfego | WAF, autoscaling, limites por IP/chave |
| Elevation of Privilege | RBAC/Admin | RBAC, revisão de permissões, testes de autorização |

### SLOs/SLIs & Confiabilidade

| Serviço | SLI | SLO |
|---|---|---|
| API | Disponibilidade mensal | ≥ 99.9% |
| API | Latência p95 (rota pública) | ≤ 250 ms |
| Worker Push | Entrega em 1 min p95 | ≥ 99% |
| KYC Webhook | Processamento < 5s p95 | ≥ 99% |

Erros orçamentários (error budget) e alertas no CloudWatch vinculados a SLIs.

### Trade-offs e Racional

- Fargate vs EC2: menos flexibilidade de host, mas reduz custo operacional e simplifica segurança.
- AES app-level: aumenta complexidade de chaves e busca, mas adiciona defesa em profundidade.
- JWT curto + refresh: reduz janela de comprometimento, exige lógica de rotação e revogação.
- Atlas gerenciado: custo maior vs self-managed, mas SLAs e features avançadas.

### Estratégia de Testes e Qualidade

- Unitários e integração (Jest/supertest) com cobertura alvo ≥ 80% para auth, KYC e LGPD.
- Testes end-to-end em rotas críticas (login/2FA/KYC/Webhooks/LGPD portal).
- Segurança: lint de deps (Dependabot/Snyk), ZAP/Burp em staging, verificação de headers.
- Qualidade Web: Lighthouse em pipelines, limites mínimos definidos.

### Governança e Mapeamento LGPD → Componentes

| Controle LGPD | Componente | Implementação |
|---|---|---|
| Consentimento | API/Web/Mobile | Registros de consentimento por propósito |
| Minimização | API/DB | Schemas e DTOs com apenas dados necessários |
| Direitos do Titular | API (`/lgpd/*`) | Listar dados, retificação, exclusão, portabilidade |
| ROPA | Docs | `/docs/lgpd.md` atualizado por mudanças |
| Segurança | API/Infra | AES-256-GCM, TLS 1.3, WAF, Secrets Manager |
| Retenção | DB | TTL/índices por tipo de dado |

### Portfólio de Competências Demonstradas

- Arquitetura AWS segura (ECS/ALB/WAF/Secrets/CloudFront/S3/Peering).
- Segurança aplicada (AES-256-GCM, 2FA, biometria, hardening HTTP).
- Integrações externas robustas (KYC com webhooks assinados e auditoria).
- LGPD operacionalizada (consentimento, direitos, ROPA, retenção/pseudonimização).
- CI/CD com gates e blue/green, observabilidade e métricas orientadas a SLO.

---

## Pastas do Monorepo (sugestão)

```
/apps
  /api            # Node.js + Express
  /web-admin      # React (Vite/CRA/Next, à sua escolha; sugiro Vite)
  /mobile         # React Native (Expo ou CLI; sugiro Expo bare / EAS)

/infra
  /terraform      # IaC para VPC, ECS, ALB, WAF, S3/CF, etc. (opcional)
  /github-actions # pipelines CI/CD

/packages
  /eslint-config
  /tsconfig
  /ui             # componentes compartilhados (se aplicável)
  /auth           # SDK de autenticação compartilhado (web/mobile)
  /crypto         # wrappers AES/TOTP, etc.

/docs
  architecture.md
  security.md
  lgpd.md
  kyb-kyc.md
  runbooks/
```

---

## .env (variáveis essenciais — **não** commitar)

```
# API
NODE_ENV=production
PORT=8080
API_BASE_URL=https://api.seudominio.com

# MongoDB Atlas
MONGODB_URI=mongodb+srv://...

# Criptografia
DATA_ENCRYPTION_KEY=base64:...            # AES-256 (32 bytes)
JWT_SECRET=base64:...

# 2FA / Email / SMS
TOTP_WINDOW=1
SMTP_URL=smtp://user:pass@host:587
SMS_PROVIDER_API_KEY=...

# Push
FCM_SERVER_KEY=...
APNS_TEAM_ID=...
APNS_KEY_ID=...
APNS_KEY_P8=-----BEGIN PRIVATE KEY-----...

# KYC
KYC_PROVIDER_API_KEY=...
KYC_WEBHOOK_SECRET=...

# LGPD
DPO_EMAIL=dpo@seudominio.com

# S3 / CloudFront
S3_BUCKET_UPLOADS=...
CLOUDFRONT_DISTRIBUTION_ID=...

# GitHub Actions (via Secrets)
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=...
```

---

## Segurança

* **Transporte**: forçar **TLS 1.3** (ALB + ACM).
* **Dados sensíveis**: criptografar no app com **AES-256-GCM** antes de persistir (campos como documentos, PII crítica); campos pesquisáveis usar tokenização/detokenização se necessário.
* **Autenticação**: JWT curta duração + Refresh Tokens protegidos (rotacionar).
* **2FA**: TOTP (Google Authenticator/Authenticator Apps) + fallback SMS/Email.
* **Biometria** (Mobile): Face/TouchID via Keychain/Secure Enclave (armazenar refresh token/credentials).
* **Proteções**: rate limiting, helmet, CORS rígido, validação JOI/Zod, OWASP ASVS.
* **Secret Management**: **AWS Secrets Manager** (nunca em env local de produção).
* **WAF**: regras gerenciadas + bloqueio de IP/Geo se necessário.
* **Backups**: política de backup/restore no Atlas + testes de restauração.
* **Logs de Segurança**: trilhas de auditoria (acesso a dados sensíveis), imutabilidade (S3 Glacier opcional).

---

## API (Node + Express)

### Endpoints (exemplos)

* `POST /auth/register` — cadastro (senha e política forte, captcha opcional)
* `POST /auth/login` — login + emissão de 2FA desafio se habilitado
* `POST /auth/2fa/enable` | `POST /auth/2fa/verify`
* `POST /auth/refresh` | `POST /auth/logout`
* `POST /kyc/start` — iniciar KYC com provedor (upload de documento/selfie)
* `POST /kyc/webhook` — receber status do provedor (aprovado/pendente/recusado)
* `GET  /lgpd/me` — portal do titular (dados, consentimentos)
* `POST /lgpd/request` — solicitações (acesso, retificação, exclusão, portabilidade)
* `POST /notifications/push` — enfileira push para FCM/APNs
* `GET  /health` — healthcheck (sem infos sensíveis)

### Padrões

* OpenAPI/Swagger em `/docs`.
* Validação com **Zod/Joi**.
* Controllers finos + Services + Repositórios (separação de responsabilidade).
* Testes: **Jest** + **supertest** (integração).
* Coverage ≥ 80% nos módulos críticos (auth, KYC, LGPD).

---

## MongoDB Atlas

* **Cluster** M10+ (conforme carga), **3 zonas** (HA).
* **Network**: PrivateLink/Peering (sem IP público), **IP Access List** estrita.
* **Schemas** com validação (JSON Schema) para PII.
* **Índices**: TTL para tokens/temporários; índices compostos para consultas críticas.
* **Criptografia**: Atlas Encryption at Rest + **app-level AES-256** para PII.

---

## Notificações Push

* **SQS**: fila de jobs de notificação.
* **Worker**: Node separado processa e envia para **FCM** e **APNs**.
* **Opt-in** e **topics** (marketing transacional vs. operacional).
* **Retentativa** exponencial + DLQ (fila morta) para falhas persistentes.

---

## KYC Integrado

* Abstração de provedor (ex.: Onfido/Veriff/GBG/etc.).
* Fluxo: criar verificação → enviar links/upload → **webhook** de retorno → persistir status + trilha de auditoria.
* **Retentativa** controlada em falhas de rede; armazenar somente o estritamente necessário (LGPD).

---

## LGPD (pontos práticos)

* **ROPA** (registro de operações de tratamento) em `/docs/lgpd.md`.
* **Consentimento granular** (propósitos separados).
* **Minimização**: coletar apenas o necessário ao propósito.
* **Direitos do titular**: portal para solicitar acesso/retificação/apagamento/portabilidade.
* **Prazos & SLA** documentados; **DPO** definido.
* **Logs de acesso a PII** e revisões periódicas.
* **Pseudonimização** e **retention policy** por tipo de dado.

---

## CI/CD (GitHub Actions)

* Pipelines:

  1. **CI**: lint + testes + build (todas as apps).
  2. **API Deploy**: build docker → push ECR → deploy ECS (blue/green).
  3. **Web Admin**: build → upload S3 → invalidar CloudFront.
  4. **Mobile**: EAS build (Android/iOS) + artefatos para TestFlight/Internal Testing.
* Branching: **trunk-based** com feature branches + PRs (required checks).
* Scan: Dependabot + Snyk (ou equivalente).

---

## Observabilidade

* **CloudWatch Logs** estruturados (JSON), correlação por requestId.
* **Alarms**: erros 5xx, latência p95, falhas em fila, uso de CPU/Memory ECS, disco/memória do trabalhador de notificações.
* **Dashboards** (CloudWatch ou Datadog/NewRelic).

---

## Publicação nas Lojas

* **Android (Play Console)**: criar app, assinar (App Signing), Políticas de Privacidade, testes internos/abertos, revisão.
* **iOS (App Store Connect)**: perfis/provisioning, App Privacy, TestFlight, revisão.
* **SDKs Push** configurados (APNs com chave P8; FCM com Server Key).
* **Deep Links/Universal Links** configurados.

---

## Como rodar localmente

```bash
# 1) Pré-requisitos: Node 20+, Yarn/PNPM, Docker, MongoDB local (ou Atlas dev), OpenSSL.
# 2) Instalar deps
pnpm install

# 3) Subir API (dev)
pnpm --filter api dev

# 4) Subir Web Admin (dev)
pnpm --filter web-admin dev

# 5) Mobile (Expo)
pnpm --filter mobile start
```

---

# 🛠️ Plano Técnico de Desenvolvimento (Fases, Entregáveis e Critérios)

## Fase 0 — Planejamento & Fundamentos (1–2 semanas)

**Entregáveis**

* Arquitetura detalhada (docs/architecture.md), ameaça/modelagem STRIDE resumida.
* Repositório monorepo configurado (pnpm workspaces), lint/prettier, commits semânticos.
* Pipelines CI base (lint + testes).
* Terraform esqueleto (opcional) e esqueleto de Actions.

**Critérios**

* Builds e testes passando em PR.
* Decisões de segurança registradas (docs/security.md).

---

## Fase 1 — Backend Básico + Auth/2FA (2–3 semanas)

**Entregáveis**

* API Node/Express com rotas de auth (registro/login/refresh/logout).
* 2FA TOTP + fallback (SMS/Email) e limitação de tentativas.
* Criptografia AES-256 para PII crítica (wrapper em `/packages/crypto`).
* Integração MongoDB Atlas (dev/staging), schemas e índices.

**Critérios**

* Testes (unit + integração) ≥ 80% nos módulos de auth/2FA.
* Rotas documentadas em OpenAPI.

---

## Fase 2 — KYC + LGPD (2–4 semanas)

**Entregáveis**

* Módulo **KYC** com provedor (SDK/REST), webhooks robustos e auditoria.
* **Portal do titular** (API): listar dados, consentimentos e abrir requisições LGPD.
* Políticas de retenção e minimização aplicadas (TTL/indexes).
* Páginas informativas (Política de Privacidade/Termos) para web/app.

**Critérios**

* Fluxo KYC “feliz” + manuseio de erros testados (mock de webhooks).
* Registro LGPD (docs/lgpd.md) revisado.

---

## Fase 3 — Notificações Push (1–2 semanas)

**Entregáveis**

* Fila SQS + worker de notificações (FCM/APNs).
* Registro de tokens por usuário/dispositivo.
* Painel mínimo no Admin para enviar push segmentado.

**Critérios**

* Retries exponenciais + DLQ.
* Observabilidade (métricas de sucesso/falha por provedor).

---

## Fase 4 — Frontend Web Admin (2–3 semanas)

**Entregáveis**

* React Admin: login com 2FA, dashboard, auditoria (logs de ações sensíveis).
* Módulos: usuários, KYC (status), consentimentos, notificações.

**Critérios**

* RBAC básico: Admin/Superadmin.
* Lighthouse (acessibilidade/performance) com nota aceitável.

---

## Fase 5 — Mobile (2–4 semanas)

**Entregáveis**

* React Native (Expo bare): login/2FA, biometria (Keychain/SecureStore), push.
* Telas essenciais do app (de acordo com seu produto).

**Critérios**

* Funcionando em dispositivos reais (Android/iOS).
* Crash-free rate aceitável nos testes internos.

---

## Fase 6 — Infra AWS & Hardening (2–3 semanas)

**Entregáveis**

* ECS Fargate (API), ALB + WAF + ACM (TLS 1.3), S3+CloudFront (Web).
* VPC Peering/PrivateLink com Atlas, SGs mínimos, NACLs.
* Secrets Manager e rotação de chaves.
* CloudWatch dashboards & alarms.

**Critérios**

* Pentest interno de superfície (ZAP/Burp básico) sem achados críticos.
* Zero portas públicas desnecessárias.

---

## Fase 7 — Bug Bounty & Go-Live (1–2 semanas)

**Entregáveis**

* **Programa de Bug Bounty**: escopo, níveis de severidade (CVSS), política de divulgação, canal de reporte (HackerOne/YesWeHack/auto-hospedado).
* Checklist de lançamento (segurança/privacidade/app store).

**Critérios**

* Resposta a vulnerabilidades definida (SLA por severidade).
* Aprovado nas lojas (TestFlight/Closed Testing → produção).

---

## Critérios Gerais de Aceite (Definition of Done)

* Testes automatizados ≥ 80% nos domínios críticos.
* SAST/Dependabot sem vulnerabilidades **altas/críticas** em produção.
* Logs estruturados + correlação de requisições.
* Backups de Atlas testados (restore em staging).
* Documentação atualizada (arquitetura, segurança, LGPD, runbooks).

---

## Estratégia de Branches e Releases

* **main** (produção), **develop** (staging) e feature branches.
* Releases semânticas (tags) com changelog autogerado.
* **Blue/Green** no ECS para zero-downtime.

---

## Qualidade & Código

* Eslint/Prettier + Husky (pre-commit).
* DTOs com Zod/Joi; erros padronizados (RFC 7807).
* Idempotência para endpoints sensíveis (chaves de deduplicação).

---

## Checklists de Publicação nas Lojas (resumo)

**Play Store**

* App bundle assinado; política de privacidade; Data Safety preenchido; testes internos; screenshots.

**App Store**

* App Privacy; Provisioning profiles; TestFlight; revisão de “Sign in with Apple” (se aplicável); screenshots e metadata.

---

## Roadmap Futuro (opcional)

* KYB (empresas), antifraude transacional, feature flags, multi-tenant avançado, RBAC granular, relatórios de auditoria exportáveis, suportar PWA offline.

---

# ✅ O que você pode esperar de mim (conhecimento aplicado)

* **Arquitetar e subir** toda a pilha na AWS com segurança “by default”.
* **Definir e implementar** 2FA, biometria e criptografia **AES-256-GCM** lado-servidor/app.
* **Integrar KYC** com webhooks resilientes e trilha de auditoria.
* **Implementar LGPD** na prática (consentimentos, portal do titular, ROPA, retenção).
* **Montar CI/CD** para API, Web e Mobile, com gates de qualidade.
* **Observabilidade**: logs estruturados, métricas e alarmes úteis.
* **Publicar apps** nas lojas com todas as políticas atendidas.
* **Rodar Bug Bounty** com escopo e processo claro de resposta.
