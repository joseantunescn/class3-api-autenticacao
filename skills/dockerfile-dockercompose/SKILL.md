---
name: dockerfile-dockercompose
description: Cria um Dockerfile para projetos Spring Boot e integra o serviço em um docker-compose já existente
---

# Configurar Dockerfile e docker-compose para Spring Boot

## Objetivo

Criar ou substituir o Dockerfile de uma aplicação Spring Boot e adicioná-la a um arquivo `docker-compose.yml` já existente, sem modificar outros arquivos do projeto.

## Quando aplicar

Use esta skill quando o usuário solicitar:

- Criar um Dockerfile para uma API Spring Boot.
- Executar a API no Docker Desktop.
- Adicionar ou ajustar o serviço da API em um `docker-compose.yml` existente.
- Configurar variáveis de ambiente relacionadas ao banco de dados, API externa ou porta da aplicação.

## Antes de alterar

1. Leia o `pom.xml` ou `build.gradle` para identificar:
   - Versão do Java.
   - Nome e artifactId do projeto.
   - Maven Wrapper ou Gradle Wrapper disponíveis.
   - Dependências que impactam o tempo de inicialização.
2. Leia `src/main/resources/application.yaml` e `src/main/resources/application.properties`.
3. Examine o `docker-compose.yml` existente e identifique:
   - Serviços já disponíveis.
   - Redes compartilhadas.
   - Volumes.
   - Healthchecks.
   - Credenciais e portas.
4. Preserve todos os serviços existentes e faça alterações mínimas no Compose.

## Criar o Dockerfile

Use uma construção multi-stage. A primeira etapa compila o projeto; a segunda contém apenas o JRE necessário.

### Modelo Maven

```dockerfile
FROM eclipse-temurin:<VERSAO_JAVA>-jdk AS build
WORKDIR /app

COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN ./mvnw dependency:go-offline -B

COPY src src
RUN ./mvnw clean package -DskipTests

FROM eclipse-temurin:<VERSAO_JAVA>-jre
WORKDIR /app

RUN addgroup --system spring && adduser --system --ingroup spring spring
COPY --from=build /app/target/*.jar app.jar

USER spring:spring
EXPOSE <PORTA_DA_API>

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Modelo Gradle

```dockerfile
FROM eclipse-temurin:<VERSAO_JAVA>-jdk AS build
WORKDIR /app

COPY gradlew settings.gradle build.gradle ./
COPY gradle gradle
RUN ./gradlew dependencies

COPY src src
RUN ./gradlew clean bootJar -x test

FROM eclipse-temurin:<VERSAO_JAVA>-jre
WORKDIR /app

RUN addgroup --system spring && adduser --system --ingroup spring spring
COPY --from=build /app/build/libs/*.jar app.jar

USER spring:spring
EXPOSE <PORTA_DA_API>

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Regras do Dockerfile

- A versão da imagem Java deve corresponder à propriedade `java.version` do projeto.
- Para Maven, use `.mvn/wrapper/maven-wrapper.properties` e o script `mvnw`.
- Para Gradle, use os scripts e diretórios de Wrapper existentes.
- Não copie automaticamente `target` ou `build` para a imagem final.
- Use uma etapa final baseada em JRE ou JDK mínimo disponível.
- Execute a aplicação com um usuário não privilegiado quando a imagem oferecer os comandos necessários.
- Exponha somente a porta configurada pelo Spring Boot.
- Não adicione credenciais reais ao Dockerfile.
- Não execute testes de integração dentro da imagem, salvo solicitação explícita.

## Adicionar a aplicação ao docker-compose

Adicione um serviço com o nome da API. O nome deve ser estável e compatível com a URL usada pelos outros containers.

```yaml
services:
  <nome-da-api>:
    build:
      context: .
      dockerfile: Dockerfile
    image: <nome-da-api>:latest
    depends_on:
      <servico-de-dados>:
        condition: service_healthy
    environment:
      SERVER_PORT: "<PORTA_DA_API>"
      SPRING_DATASOURCE_URL: "jdbc:<banco>://<nome-do-servico>:<porta>/<banco>"
      SPRING_DATASOURCE_USERNAME: "${DB_USERNAME:-<usuario-padrao>}"
      SPRING_DATASOURCE_PASSWORD: "${DB_PASSWORD:-<senha-padrao>}"
    ports:
      - "127.0.0.1:<porta-host>:<PORTA_DA_API>"
    networks:
      - <rede-existente>
    restart: unless-stopped
```

## Converter application.yaml para variáveis

Mapeie os valores do arquivo Spring para variáveis de ambiente equivalentes:

- `server.port` → `SERVER_PORT`
- `spring.application.name` → `SPRING_APPLICATION_NAME`
- `spring.datasource.url` → `SPRING_DATASOURCE_URL`
- `spring.datasource.username` → `SPRING_DATASOURCE_USERNAME`
- `spring.datasource.password` → `SPRING_DATASOURCE_PASSWORD`
- `spring.ai.openai.api-key` → `SPRING_AI_OPENAI_API_KEY`
- `spring.ai.openai.chat.model` → `SPRING_AI_OPENAI_CHAT_MODEL`
- Qualquer propriedade personalizada deve seguir o padrão de nomes Spring: prefixos separados por sublinhados, com hierarquia de pontos transformada em `_`.

### Exemplo Oracle

```yaml
environment:
  SERVER_PORT: "8083"
  SPRING_DATASOURCE_URL: "jdbc:oracle:thin:@//oracle:1521/FREEPDB1"
  SPRING_DATASOURCE_USERNAME: "${ORACLE_APP_USER:-coti}"
  SPRING_DATASOURCE_PASSWORD: "${ORACLE_APP_PASSWORD:-coti}"
```

No serviço Oracle correspondente, reutilize as mesmas variáveis:

```yaml
environment:
  APP_USER: "${ORACLE_APP_USER:-coti}"
  APP_USER_PASSWORD: "${ORACLE_APP_PASSWORD:-coti}"
```

Use o nome do serviço Docker, como `oracle`, no endereço interno. Não use `localhost` entre containers.

## Credenciais e configuração externa

- Prefira interpolação do Compose: `${VAR:-valor-padrao}`.
- Para valores sensíveis, prefira `${VAR:-}` sem segredo fixo no Compose.
- Não registre valores de API expostos no repositório ou use novos arquivos fora dos solicitados.
- Nunca duplique uma chave já carregada pelo Spring no YAML se o valor pode ser sobrescrito por ambiente.
- Documente no resultado quais variáveis devem ser informadas pelo usuário ou arquivo `.env`, sem criar esse arquivo salvo solicitação.

## Dependências e healthcheck

- Use `depends_on` com `condition: service_healthy` somente quando o serviço dependente tiver healthcheck definido.
- Ajuste a URL da API para usar o nome DNS do banco no Compose.
- Não use porta publicada no host como endereço interno entre containers.
- Preserve healthchecks, volumes e redes existentes.

## Segurança e portabilidade

- Não execute como `root`.
- Não use `latest` para imagens críticas se o projeto exigir uma versão específica.
- Não adicione `privileged`, montagem do Docker socket ou comandos de shell desnecessários.
- Use a porta loopback no host, como `127.0.0.1:<porta>:<porta>`, quando compatível com Docker Desktop.

## Arquivos permitidos

Altere apenas:

- `Dockerfile`
- `docker-compose.yml`
- Arquivos equivalentes solicitados explicitamente pelo usuário

Não altere `application.yaml` ou código-fonte nesta skill, exceto quando o usuário também solicitar explicitamente modificar um arquivo específico.

## Validação

Após a configuração:

1. Execute `docker compose config --quiet`.
2. Execute `docker compose build <nome-da-api>`.
3. Execute `docker compose up -d` quando for necessário iniciar todos os serviços.
4. Verifique o estado com `docker compose ps`.
5. Teste a API na porta publicada, por exemplo com `curl http://127.0.0.1:<porta>/` ou o endpoint real da aplicação.

Corrija qualquer falha de construção ou inicialização antes de concluir.
