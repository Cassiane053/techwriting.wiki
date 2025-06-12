# Objetivo

A TaskFlow é uma API RESTful, com o objetivo de otimizar o gerenciamento de tarefas e organização pessoal.

**Base URL:** `https://api.taskflowapp.com/v1`

---

✅ Funções principais da TaskFlow API

1. Autenticação e controle de acesso
2. Gerenciamento de usuário
3. CRUD de tarefas (To-Do)
4. Gerenciamento de categorias
5. Notificações

---

## 🔐 Autenticação

### `POST /auth/login`

Autentica o usuário e retorna um token JWT.

#### Request Body

```json
{
  "email": "user@example.com",
  "password": "string"
}
```

#### Response

```json
{
  "token": "jwt-token"
}
```

---

### `POST /auth/register`

Registra um novo usuário.

#### Request Body

```json
{
  "name": "User Name",
  "email": "user@example.com",
  "password": "string"
}
```

#### Response

```json
{
  "id": 1,
  "name": "User Name",
  "email": "user@example.com"
}
```

---

## 👤 Usuário

### `GET /users/me`

Retorna as informações do usuário autenticado.

#### Headers

```
Authorization: Bearer {token}
```

---

### `PATCH /users/me`

Atualiza as informações do usuário.

#### Request Body

```json
{
  "name": "Novo Nome",
  "email": "novoemail@example.com"
}
```

---

## ✅ Tarefas

### `GET /tasks`

Lista todas as tarefas do usuário.

#### Query Parameters (opcional)

* `status`: filtra por status (`pendente`, `concluída`)
* `due_date`: filtra por data de vencimento
* `page`, `limit`: paginação

---

### `POST /tasks`

Cria uma nova tarefa.

#### Request Body

```json
{
  "title": "Fazer backup",
  "description": "Backup do banco de dados",
  "due_date": "2025-06-15",
  "priority": "alta"
}
```

---

### `GET /tasks/{id}`

Retorna os detalhes de uma tarefa específica.

---

### `PATCH /tasks/{id}`

Atualiza os dados de uma tarefa.

#### Exemplo de Request Body

```json
{
  "status": "concluída"
}
```

---

### `DELETE /tasks/{id}`

Remove uma tarefa.

---

## 📁 Categorias

### `GET /categories`

Retorna todas as categorias disponíveis.

---

### `POST /categories`

Cria uma nova categoria.

#### Request Body

```json
{
  "name": "Estudos"
}
```

---

## 🔔 Notificações

### `GET /notifications`

Lista as notificações do usuário.

---

### `PATCH /notifications/{id}`

Marca a notificação como lida.

---

## 💡 Observações

* Todos os endpoints (exceto `/auth`) requerem **token JWT** no cabeçalho `Authorization`.
* Datas devem seguir o formato **ISO 8601**: `YYYY-MM-DD`.
* Todas as respostas de erro seguem o padrão:

```json
{
  "error": "Descrição do erro"
}
```

---

Se quiser, posso gerar essa documentação também no formato OpenAPI/Swagger (`.yaml` ou `.json`) ou exportar em PDF. Deseja isso também?
