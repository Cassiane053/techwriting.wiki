# Objetivo

A SMSFlix é uma API RESTful, com o objetivo de realizar integração com um serviço externo de envio de SMS.

**Base URL:**

```
https://api.smsflix.com/v1
```

---

✅ Funções principais da SMSFlix API

1. Envio de SMS — Enviar uma mensagem de texto para um número de telefone.
2. Listar mensagens — Recuperar uma lista de mensagens já enviadas.
3. Consultar mensagem — Obter os detalhes de uma mensagem pelo seu identificador.

----

### 🔹POST - Enviar SMS

Envia um SMS para um número de telefone.

**Endpoint:**

```
POST /mensagens
```

**Body (JSON):**

```json
{
  "numero": "+555199888888",
  "mensagem": "Olá!Seu pedido chegou!"
}
```

**Resposta (JSON):**

```json
{
  "id": "msg_abc123",
  "status": "enviado",
  "numero": "+555199888888",
  "mensagem": "Olá!Seu pedido chegou!"
}
```

---

### 🔹GET - Listar mensagens

Obtém a lista de mensagens já enviadas.

**Endpoint:**

```
GET /mensagens
```

**Resposta (JSON):**

```json
[
  {
    "id": "msg_abc123",
    "status": "enviado",
    "numero": "+555199888888",
    "mensagem": "Olá!Seu pedido chegou!"
  },
  {
    "id": "msg_def456",
    "status": "enviado",
    "numero": "+555191234567",
    "mensagem": "Seu agendamento foi realizado!"
  }
]
```

---

### 🔹GET - Detalhar mensagem

Obtém os detalhes de uma mensagem através de seu ID.

**Endpoint:**

```
GET /mensagens/{id}
```

**Resposta (JSON):**

```json
{
  "id": "msg_abc123",
  "status": "enviado",
  "numero": "+555199888888",
  "mensagem": "Olá!Seu pedido chegou!"
}
```