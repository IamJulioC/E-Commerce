# 🛒 E-Commerce

Projeto de estudo demonstrando o uso do **RabbitMQ** com **.NET** para comunicação assíncrona via mensageria, implementando o padrão **Producer/Consumer** com Exchange do tipo Direct.

🔗 [Repositório no GitHub](https://github.com/IamJulioC/E-Commerce)

---

## 🏗️ Arquitetura

```
Producer ──Produce──▶ Exchange ──Routes──▶ Queue ──Consume──▶ Consumer
                    └─────────── RabbitMQ ──────────────┘
```

O fluxo segue o modelo clássico de mensageria:

1. O **Producer** cria pedidos e os publica no Exchange
2. O **Exchange** (tipo Direct) roteia as mensagens para a Queue com base na Routing Key
3. O **Consumer** consome as mensagens da Queue e processa cada pedido

---

## 🛠️ Tecnologias

- [.NET](https://dotnet.microsoft.com/) (C#)
- [RabbitMQ.Client](https://www.nuget.org/packages/RabbitMQ.Client/) — biblioteca oficial para .NET
- [RabbitMQ](https://www.rabbitmq.com/) — broker de mensagens

---

## ⚙️ Configuração do RabbitMQ

| Parâmetro       | Valor              |
|-----------------|--------------------|
| Host            | `localhost`        |
| Porta           | `5672`             |
| Usuário         | `guest`            |
| Senha           | `guest`            |
| Virtual Host    | `/`                |
| Exchange        | `pedido.exchange`  |
| Queue           | `pedido.criados`   |
| Routing Key     | `pedido.criado`    |
| Tipo de Exchange| `Direct`           |

---

## 🚀 Como Executar

### Pré-requisitos

- [.NET SDK](https://dotnet.microsoft.com/download) instalado
- RabbitMQ rodando localmente (ou via Docker):

```bash
docker run -d --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3-management
```

> Acesse o painel de gerenciamento em: http://localhost:15672 (usuário: `guest`, senha: `guest`)

### Rodando o Consumer

```bash
cd Consumer
dotnet run
```

O consumer ficará aguardando mensagens na fila `pedido.criados`.

### Rodando o Producer

```bash
cd Producer
dotnet run
```

Informe a quantidade de pedidos a enviar. O Producer publicará cada pedido no Exchange e aguardará um `Enter` entre cada envio.

> **Nota:** Por padrão, o número de pedidos é limitado a **3** para facilitar os testes.

---

## 📄 Modelos

### `Pedido`

| Campo          | Tipo           | Descrição                        |
|----------------|----------------|----------------------------------|
| `Id`           | `Guid`         | Identificador único do pedido    |
| `ClienteEmail` | `string`       | E-mail do cliente                |
| `ValorTotal`   | `decimal`      | Valor total do pedido            |
| `DataCriacao`  | `DateTime`     | Data e hora de criação (UTC)     |
| `Itens`        | `List<Item>`   | Lista de itens do pedido         |

### `Item`

| Campo           | Tipo      | Descrição               |
|-----------------|-----------|-------------------------|
| `NomeProduto`   | `string`  | Nome do produto         |
| `Quantidade`    | `int`     | Quantidade              |
| `PrecoUnitario` | `decimal` | Preço unitário          |

---

## 🔁 Comportamento das Mensagens

### Producer
- Publica mensagens com `Persistent = true` (sobrevive a reinicializações do broker)
- Serializa os pedidos em JSON com `ContentType: application/json`
- Declara o Exchange e a Queue antes de publicar (operação idempotente)

### Consumer
- Usa `BasicQos` com `prefetchCount: 1` para processar **uma mensagem por vez**
- Desabilita `autoAck` — confirma o processamento manualmente via `BasicAck`
- Simula processamento com `Task.Delay(2000)`
- Em caso de erro de desserialização (`JsonException`): envia **Nack sem requeue** (descarta a mensagem)
- Em caso de outros erros: envia **Nack com requeue** (recoloca na fila para nova tentativa)

---

## 🔄 Recuperação Automática

Ambos Producer e Consumer possuem:

```csharp
AutomaticRecoveryEnabled = true,
NetworkRecoveryInterval = TimeSpan.FromSeconds(10)
```

Isso garante que a conexão seja reestabelecida automaticamente em caso de falha de rede.

---

## 📚 Conceitos Abordados

- **Exchange Direct** — roteamento baseado em Routing Key exata
- **Durabilidade** — Exchange, Queue e mensagens persistentes
- **Acknowledgment Manual** — controle fino sobre confirmação de processamento
- **Dead Letter / Nack** — tratamento de mensagens com erro
- **QoS / Prefetch** — controle de carga no consumer
- **Recuperação automática de conexão**