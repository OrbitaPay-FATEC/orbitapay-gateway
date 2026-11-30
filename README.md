# orbitapay-gateway

Microserviço **gateway** do [OrbitaPay](https://github.com/OrbitaPay-FATEC/orbitapay-workspace), porta `9000`.

Porta de entrada do app: roteia as chamadas, confere a sessão e a assinatura no `auth` e injeta a identidade (`X-Cliente-Id`, `X-Perfil`).

- Java 21 + Spring Boot 4, Clean Architecture (módulos `domain` e `spring`)
- Imagem Docker com **GraalVM Native Image** (padrão) ou JVM (`--target jvm`)
- Deploy próprio: pipeline no GitHub Actions -> imagem no GHCR -> Render (veja [Deploy](#deploy))

## Rodando

```bash
mvn -B install -pl domain -am && mvn -f spring/pom.xml spring-boot:run   # JVM local
docker build -t orbitapay-gateway .                                           # imagem nativa
docker build --target jvm -t orbitapay-gateway:jvm .                          # imagem JVM (rápida)
```

Para subir o sistema inteiro (todos os serviços, MongoDB, RabbitMQ e o app), use o
[orbitapay-workspace](https://github.com/OrbitaPay-FATEC/orbitapay-workspace).

## Deploy

```
push na main ─► CI (mvn verify) ─► imagem GraalVM native ─► GHCR ─► Render ─► confere versão + smoke test
                                   ghcr.io/orbitapay-fatec/orbitapay-gateway:sha-<commit> e :latest
```

| Arquivo | Papel |
|---|---|
| `.github/workflows/ci.yml` | Testes em todo pull request e em pushes fora da `main` |
| `.github/workflows/deploy.yml` | Na `main`: testes → build da imagem nativa → push no GHCR → deploy hook da Render → espera o cabeçalho `X-Orbita-Versao` mostrar a versão nova → smoke test (`GET /api/ativos -> 200`) |
| `deploy/render.yaml` | Definição do Web Service `orbitapay-gateway` na Render (imagem pronta, plano free), para recriar o serviço do zero |
| `Dockerfile` | Build GraalVM Native Image (`--target nativo`, padrão) ou JVM (`--target jvm`); `--build-arg VERSAO=...` grava a versão |

- **Produção**: https://orbitapay-gateway.onrender.com · environment `producao` do GitHub (histórico de deploys em *Deployments*).
- **Secret necessário** (environment `producao`): `RENDER_DEPLOY_HOOK` (Render → serviço → *Settings* → *Deploy Hook*).
- **Rollback**: *Actions → Deploy → Run workflow* com `versao` = tag de uma imagem anterior (ex.: `sha-1a2b3c4`);
  as tags ficam em *Packages* deste repositório.
- **Versão no ar**: `curl -sI https://orbitapay-gateway.onrender.com | grep -i x-orbita-versao`.
- Plano free da Render: o serviço dorme após 15 min sem tráfego e acorda em ~1 min no primeiro acesso.

