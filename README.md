# orbitapay-gateway

Microserviço **gateway** do [OrbitaPay](https://github.com/OrbitaPay-FATEC/orbitapay-workspace), porta `9000`.

Porta de entrada do app: roteia as chamadas, confere a sessão e a assinatura no `auth` e injeta a identidade (`X-Cliente-Id`, `X-Perfil`).

- Java 21 + Spring Boot 4, Clean Architecture (módulos `domain` e `spring`)
- Imagem Docker com **GraalVM Native Image** (padrão) ou JVM (`--target jvm`)
- Deploy próprio: GitHub Actions -> imagem no GHCR -> Render (veja [Deploy](#deploy))

## Rodando

```bash
mvn -B install -pl domain -am && mvn -f spring/pom.xml spring-boot:run   # JVM local
docker build -t orbitapay-gateway .                                           # imagem nativa
docker build --target jvm -t orbitapay-gateway:jvm .                          # imagem JVM (rápida)
```

Para subir o sistema inteiro (todos os serviços, MongoDB, RabbitMQ e o app), use o
[orbitapay-workspace](https://github.com/OrbitaPay-FATEC/orbitapay-workspace).

## Deploy

Tudo está em [`.github/workflows/pipeline.yml`](.github/workflows/pipeline.yml):

```
push / pull request ─► testes (mvn verify)
push na main        ─► testes ─► build da imagem GraalVM ─► push no GHCR ─► Render atualiza o serviço
```

- Imagem: `ghcr.io/orbitapay-fatec/orbitapay-gateway:latest`
- Produção: https://orbitapay-gateway.onrender.com
- Secret `RENDER_DEPLOY_HOOK` no environment `producao` (Render → serviço → *Settings* → *Deploy Hook*)
- `deploy/render.yaml`: como o serviço está configurado na Render (para recriá-lo do zero)
- Voltar versão: Render → serviço → *Deploys* → *Rollback* no deploy anterior
