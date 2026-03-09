# kafkaProducer

Projeto de estudo para praticar Apache Kafka com Java puro, usando a biblioteca oficial `kafka-clients`.

O repositorio contem exemplos simples de:

- um producer enviando mensagem para um topico Kafka;
- um consumer lendo mensagens com um `group.id`;
- um segundo consumer para testar outro grupo de consumo.

## Tecnologias

- Java 21
- Maven
- Apache Kafka 4.2.0
- Docker Compose
- Kafka UI

## Estrutura do projeto

```text
src/main/java/org/example/
- SimpleProducer.java
- SimpleConsumer.java
- SimpleConsumer2.java
```

### Classes

- `SimpleProducer`: envia uma mensagem para o topico `my-topic` em `localhost:9092`.
- `SimpleConsumer`: consome mensagens do topico `my-topic` com o grupo `group-test`.
- `SimpleConsumer2`: consome mensagens do mesmo topico com o grupo `group-test-1`.

## Pre-requisitos

- Java 21 instalado
- Maven instalado e configurado no PATH
- Docker e Docker Compose disponiveis na maquina

## Subindo o ambiente

O projeto possui um `docker-compose.yml` com:

- Kafka exposto em `localhost:9092`
- Kafka UI disponivel em `http://localhost:8081`

Para subir os containers:

```bash
docker compose up -d
```

Para parar:

```bash
docker compose down
```

## Como executar

### 1. Compilar o projeto

```bash
mvn clean compile
```

### 2. Rodar o consumer

```bash
mvn exec:java -Dexec.mainClass=org.example.SimpleConsumer
```

Ou o segundo consumer:

```bash
mvn exec:java -Dexec.mainClass=org.example.SimpleConsumer2
```

### 3. Rodar o producer

Em outro terminal:

```bash
mvn exec:java -Dexec.mainClass=org.example.SimpleProducer
```

## O que este projeto demonstra

- configuracao manual de `Producer` e `Consumer` sem framework;
- uso de serializadores e desserializadores `String`;
- envio sincrono com retorno de `RecordMetadata`;
- leitura continua com `poll`;
- diferenca entre grupos de consumidores.

## Observacoes

- O topico usado nos exemplos e `my-topic`.
- O bootstrap server configurado no codigo e `localhost:9092`.
- Os exemplos foram criados para aprendizado, com foco em simplicidade e entendimento do fluxo basico do Kafka.

## Proximos estudos

- criar topicos com mais particoes;
- testar multiplos consumidores no mesmo grupo;
- produzir varias mensagens em sequencia;
- adicionar tratamento de erro e logs;
- externalizar configuracoes para arquivo `.properties`.
