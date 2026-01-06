# TP-31 : Microservices Spring Boot avec RabbitMQ

## 📋 Description

Ce projet démontre l'intégration de **RabbitMQ** dans une architecture **microservices** Spring Boot pour la communication asynchrone entre services.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       RabbitMQ                               │
│                     (Message Broker)                         │
│  ┌─────────────────────────────────────────────────────────┐│
│  │    Exchange    ─────►    Queue    ─────►   Consumer    ││
│  └─────────────────────────────────────────────────────────┘│
│           ▲                                      │          │
│           │                                      │          │
├───────────┼──────────────────────────────────────┼──────────┤
│           │                                      │          │
│  ┌────────┴────────┐                  ┌─────────┴────────┐ │
│  │   Producer      │                  │     Consumer     │ │
│  │   Service       │                  │     Service      │ │
│  │  (Order Service)│                  │(Notification Svc)│ │
│  └─────────────────┘                  └──────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🛠️ Technologies Utilisées

| Technologie | Description |
|-------------|-------------|
| Java 17+ | Langage de programmation |
| Spring Boot 3.x | Framework applicatif |
| Spring AMQP | Intégration RabbitMQ |
| RabbitMQ | Message broker |
| Docker | Conteneurisation |

## 📁 Structure du Projet

```
TP-31-Ilyas/
├── docker-compose.yml      # RabbitMQ + Services
├── producer-service/       # Service producteur
│   ├── src/
│   └── pom.xml
└── consumer-service/       # Service consommateur
    ├── src/
    └── pom.xml
```

## 🚀 Démarrage

### 1. Lancer RabbitMQ

```bash
docker run -d --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:3-management
```

### 2. Lancer les Services

```bash
# Producer Service
cd producer-service && mvn spring-boot:run

# Consumer Service
cd consumer-service && mvn spring-boot:run
```

## 🔧 Configuration Spring AMQP

### Dépendance Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

### application.yml

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
```

### Configuration des Queues

```java
@Configuration
public class RabbitMQConfig {
    
    public static final String QUEUE_NAME = "order-queue";
    public static final String EXCHANGE_NAME = "order-exchange";
    public static final String ROUTING_KEY = "order.create";
    
    @Bean
    public Queue queue() {
        return new Queue(QUEUE_NAME, true);
    }
    
    @Bean
    public DirectExchange exchange() {
        return new DirectExchange(EXCHANGE_NAME);
    }
    
    @Bean
    public Binding binding(Queue queue, DirectExchange exchange) {
        return BindingBuilder.bind(queue).to(exchange).with(ROUTING_KEY);
    }
}
```

## 📤 Producer (Envoi de Messages)

```java
@Service
public class OrderProducer {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public void sendOrder(Order order) {
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.EXCHANGE_NAME,
            RabbitMQConfig.ROUTING_KEY,
            order
        );
        log.info("Order sent: {}", order.getId());
    }
}
```

## 📥 Consumer (Réception de Messages)

```java
@Service
public class OrderConsumer {
    
    @RabbitListener(queues = RabbitMQConfig.QUEUE_NAME)
    public void receiveOrder(Order order) {
        log.info("Order received: {}", order.getId());
        // Traitement de la commande
        processOrder(order);
    }
}
```

## 🌐 Points d'Accès

| Service | URL |
|---------|-----|
| RabbitMQ Management | http://localhost:15672 |
| Producer API | http://localhost:8081 |
| Consumer API | http://localhost:8082 |

## 📡 Endpoints API

```bash
# Envoyer une commande
POST http://localhost:8081/api/orders
Content-Type: application/json
{
    "product": "Laptop",
    "quantity": 2
}

# Voir les commandes traitées
GET http://localhost:8082/api/orders/processed
```

## ✨ Fonctionnalités

- ✅ Communication asynchrone
- ✅ Découplage des services
- ✅ Fiabilité des messages (persistance)
- ✅ Scalabilité horizontale
- ✅ Retry automatique en cas d'échec

## 🔄 Patterns de Messaging

### Point-to-Point
Un message est consommé par un seul consumer.

### Publish/Subscribe
Un message est distribué à tous les consumers abonnés.

### Request/Reply
Communication bidirectionnelle avec réponse.

## 👨‍💻 Auteur

**Ilyas MICHICH**

---
*Travail Pratique - Microservices avec RabbitMQ*
