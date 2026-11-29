# orbitapay-gateway

Microserviço **gateway** do [OrbitaPay](https://github.com/OrbitaPay-FATEC/orbitapay-workspace), porta `9000`.

Porta de entrada do app: roteia as chamadas, confere a sessão e a assinatura no `auth` e injeta a identidade (`X-Cliente-Id`, `X-Perfil`).

- Java 21 + Spring Boot 4, Clean Architecture (módulos `domain` e `spring`)
- Imagem Docker com **GraalVM Native Image** (padrão) ou JVM (`--target jvm`)
- Deploy: Render (Web Service free, build do `Dockerfile` a cada push na `main`)

## Rodando

```bash
mvn -B install -pl domain -am && mvn -f spring/pom.xml spring-boot:run   # JVM local
docker build -t orbitapay-gateway .                                           # imagem nativa
docker build --target jvm -t orbitapay-gateway:jvm .                          # imagem JVM (rápida)
```

Para subir o sistema inteiro (todos os serviços, MongoDB, RabbitMQ e o app), use o
[orbitapay-workspace](https://github.com/OrbitaPay-FATEC/orbitapay-workspace).
