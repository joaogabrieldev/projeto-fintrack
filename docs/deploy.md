# Deploy contínuo (CI/CD) — FinTrack

## 1. Visão geral

A aplicação está hospedada na Vercel em <https://fintrack-omega-snowy.vercel.app>.

O deploy de produção é o último job do workflow `.github/workflows/ci.yml`. Só chega em produção um commit da `main` que passou por todas as validações:

```text
push na main (merge de um Pull Request)
   ↓
Validate application ─────────┐  typecheck, lint, testes e build
Validate observability stack ─┘  configuração do Prometheus, alertas e OTel Collector
   ↓ os dois passaram
Deploy to production             vercel pull → vercel build → vercel deploy --prod
   ↓
Smoke test                       GET /api/health no deploy recém-criado precisa responder "status":"ok"
```

Se qualquer validação falhar, o job de deploy aparece como **skipped** e a produção continua na versão anterior. Se o teste de fumaça falhar, a esteira fica vermelha e avisa a equipe de que a versão publicada está com problema.

O teste de fumaça usa a URL própria do deploy recém-criado, e não o domínio de produção. Logo depois da publicação, o domínio ainda pode responder pela versão anterior por alguns instantes, e o teste acabaria validando a versão errada. A URL de cada deploy fica atrás do login da Vercel; o `vercel curl` passa por essa proteção com o segredo de **Protection Bypass for Automation** do projeto (seção 4, passo 4).

## 2. O que acontece em cada evento

| Evento                                              | GitHub Actions                                | Vercel                                    |
| --------------------------------------------------- | --------------------------------------------- | ----------------------------------------- |
| Pull Request para `main`, `develop` ou `release/**` | Valida (deploy: skipped)                      | Gera um preview da branch (homologação)   |
| Push em `develop` ou `release/**`                   | Valida (deploy: skipped)                      | Gera um preview                           |
| Push em `feature/*`                                 | Não roda                                      | Gera um preview                           |
| Push na `main`                                      | Valida → deploy em produção → teste de fumaça | Não faz nada (desligado no `vercel.json`) |

Os previews ficam atrás do login da Vercel (Deployment Protection): só quem é do time consegue abrir. O domínio de produção é público.

## 3. Por que o deploy saiu da integração Git da Vercel

Antes, a Vercel publicava a `main` sozinha, em paralelo ao CI. Um commit com teste quebrado ia para produção do mesmo jeito, porque a Vercel não esperava o resultado do GitHub Actions.

O `vercel.json` desliga só o deploy automático da `main`:

```json
{ "git": { "deploymentEnabled": { "main": false } } }
```

Com isso, o job `deploy` do CI passa a ser o único caminho até produção. As outras branches continuam com preview automático, que serve de homologação.

## 4. Configuração única

Faça esta configuração **antes** do merge desta mudança na `main`. Sem ela, o primeiro deploy falha no passo `Pull production settings`.

1. Na Vercel, em **Account Settings → Tokens**, crie um token com escopo no time em que está o projeto `fintrack` e com data de expiração (por exemplo, o fim do semestre).
2. No GitHub, em **Settings → Secrets and variables → Actions** do repositório:

   | Aba       | Nome                | Valor                              |
   | --------- | ------------------- | ---------------------------------- |
   | Variables | `VERCEL_ORG_ID`     | `team_FPq6ckaCroyMsLrwHE3qnSBc`    |
   | Variables | `VERCEL_PROJECT_ID` | `prj_coU8g4u0PFTZAhMHgoCUnbRZJdqI` |
   | Secrets   | `VERCEL_TOKEN`      | o token criado no passo 1          |

   Os dois IDs não são segredos e por isso ficam em **Variables**, como o `DOCKERHUB_USERNAME` do workflow de Docker. Só o token fica em **Secrets**.

3. As variáveis da aplicação continuam cadastradas só na Vercel (**Project Settings → Environment Variables**, ambiente Production): `AUTH_SECRET`, `DATABASE_URL` e `DATABASE_AUTH_TOKEN`. O `METRICS_TOKEN` é opcional. O `vercel pull` baixa essas variáveis dentro do job de deploy, e o GitHub não guarda nenhuma delas.
4. Na Vercel, em **Project Settings → Deployment Protection → Protection Bypass for Automation**, clique em **Add Secret** e use uma nota como "teste de fumaça do CI". O teste de fumaça precisa desse segredo para passar pelo login que protege a URL de cada deploy. O `vercel curl` busca o segredo no projeto usando o `VERCEL_TOKEN`, então ele não vai para o GitHub. Sem esse segredo, o deploy publica a versão nova, mas o passo `Smoke test` falha com `Protected by Vercel Authentication`.

   Quem tiver esse segredo consegue abrir os previews protegidos. Se ele vazar, revogue e gere outro na mesma tela.

Na primeira execução, o GitHub cria o environment `production`. A aba **Deployments** do repositório passa a mostrar o histórico de publicações com o link da aplicação. Para exigir aprovação manual antes de cada deploy, adicione **Required reviewers** em **Settings → Environments → production**.

## 5. Rollback

Para voltar à versão anterior, abra **Deployments** no painel da Vercel e use **Instant Rollback** no deploy anterior, ou rode `vercel rollback`. A troca acontece em segundos, sem novo build. No plano Hobby, só é possível voltar para o deploy de produção imediatamente anterior.

> **Atenção:** depois de um rollback, a Vercel deixa de apontar o domínio de produção para os deploys novos. O job de deploy continua verde, porque o teste de fumaça valida o deploy novo pela URL própria dele, mas o domínio continua na versão antiga. Para voltar ao normal, promova o deploy desejado no painel (**Promote**) ou rode `vercel promote <url-do-deploy>`.

## 6. Roteiro da demonstração

1. Mostrar o `vercel.json`, o job `deploy` no `ci.yml` e a tela **Secrets and variables**, sem revelar valores.
2. Abrir um Pull Request com uma mudança visível, por exemplo um texto do dashboard. O CI valida, o job de deploy aparece como skipped e a Vercel gera o preview.
3. Levar a mudança até a `main` pelo fluxo da equipe (`develop` → `release/*` → `main`).
4. No **Actions**, mostrar o gráfico da execução na `main`: as duas validações, depois o deploy e o teste de fumaça com a resposta do `/api/health`.
5. Abrir <https://fintrack-omega-snowy.vercel.app> e mostrar a mudança no ar.
6. Opcional: abrir um Pull Request com um teste quebrado. O CI fica vermelho, e na `main` esse commit nunca chegaria ao deploy.

O deploy leva de 2 a 4 minutos depois das validações. Grave um vídeo da esteira rodando como plano B para o dia da apresentação. Se fizer rollback ao vivo, promova a versão nova logo depois (seção 5).

## 7. Problemas comuns

| Sintoma                                                        | Causa provável                                                                                                  | Solução                                                                 |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `Pull production settings` falha com erro de token             | `VERCEL_TOKEN` ausente, expirado ou de outro time                                                               | Gerar um token novo no time do projeto e atualizar o secret             |
| `Pull production settings` não encontra o projeto              | `VERCEL_ORG_ID` ou `VERCEL_PROJECT_ID` errados, ou criados em Secrets em vez de Variables                       | Conferir os valores na aba **Variables**                                |
| `Build application` falha com `DATABASE_URL não está definida` | Variável ausente no ambiente Production da Vercel, ou marcada como Sensitive (o `vercel pull` não traz o valor) | Cadastrar a variável no ambiente Production sem a opção Sensitive       |
| `Smoke test` falha com `Protected by Vercel Authentication`    | O projeto não tem segredo de Protection Bypass for Automation                                                   | Criar o segredo (seção 4, passo 4) e rodar o job de novo                |
| `Smoke test` falha com 503                                     | A aplicação subiu, mas o banco não responde                                                                     | Conferir o Turso e o `DATABASE_AUTH_TOKEN`; se precisar, fazer rollback |
| Job verde, mas a versão antiga continua no ar                  | Um rollback anterior desligou a promoção automática                                                             | `vercel promote` no deploy novo (seção 5)                               |
