# Building a Production-Ready Todo API with GoFr, MySQL, and Clean Architecture in Go

Let’s build something simple with GoFr, but not *too* simple.

I am thinking of building a Todo API. Let’s build together and see how it turns out.

Instead of the usual “hello world CRUD mess,” we’re going to do it properly keeping the following things in mind:

- Clean structure  
- Real database  
- Separation of concerns  
- A bit of production mindset (without going full enterprise monster)

Let me bring out here that we are using GoFr to keep things lightweight and fast.

---

# What are we building?

A simple Todo API with:

- Create a todo  
- Get all todos  
- Get a single todo  
- Update todo  
- Delete todo  

But underneath, we’ll structure it like something you could actually scale without regretting later.

---

# Tech Stack

- Go (Golang)  
- GoFr framework  
- MySQL  
- Docker (optional but recommended)  
- Postman / curl  

---

# Architecture (keep it clean, not chaotic)

```
Client → GoFr Handlers → Service Layer → Repository Layer → MySQL
```

### Why this matters:

- Handlers stay clean  
- Business logic stays isolated  
- DB logic doesn’t leak everywhere  

---

# Project Structure

```
todo-api/
 ├── cmd/server/main.go
 ├── internal/
 │    ├── handler/
 │    ├── service/
 │    ├── repository/
 │    ├── model/
 ├── config/
 ├── db/
 ├── docker-compose.yml
 ├── Dockerfile
 ├── .env.example
 ├── README.md
```

Yes, it looks like a lot for a Todo app.

No, we don’t care. This is practice for real-world code.

Let’s begin!

---

# Step 1: Initialize project

```bash
go mod init todo-api
```

Install dependencies:

```bash
go get github.com/gofr-dev/gofr
go get github.com/go-sql-driver/mysql
```

---

# Step 2: MySQL Setup

```sql
CREATE DATABASE todo_db;
```

```sql
CREATE TABLE todos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    status BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Simple. Clean. Effective.

---

# Step 3: Model (Todo)

```go
package model

type Todo struct {
	ID     int    `json:"id"`
	Title  string `json:"title"`
	Status bool   `json:"status"`
}
```

---

# Step 4: Repository Layer

This is where SQL lives quietly.

```go
package repository

import (
	"database/sql"
	"todo-api/internal/model"
)

type TodoRepository struct {
	DB *sql.DB
}

func (r *TodoRepository) Create(todo model.Todo) (int64, error) {
	result, err := r.DB.Exec("INSERT INTO todos (title) VALUES (?)", todo.Title)
	if err != nil {
		return 0, err
	}
	return result.LastInsertId()
}

func (r *TodoRepository) GetAll() ([]model.Todo, error) {
	rows, err := r.DB.Query("SELECT id, title, status FROM todos")
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var todos []model.Todo

	for rows.Next() {
		var t model.Todo
		rows.Scan(&t.ID, &t.Title, &t.Status)
		todos = append(todos, t)
	}

	return todos, nil
}
```

---

# Step 5: Service Layer

```go
package service

import (
	"todo-api/internal/model"
	"todo-api/internal/repository"
)

type TodoService struct {
	Repo *repository.TodoRepository
}

func (s *TodoService) CreateTodo(title string) (int64, error) {
	todo := model.Todo{Title: title}
	return s.Repo.Create(todo)
}

func (s *TodoService) GetTodos() ([]model.Todo, error) {
	return s.Repo.GetAll()
}
```

---

# Step 6: Handlers (GoFr)

```go
package handler

import (
	"github.com/gofr-dev/gofr"
	"todo-api/internal/service"
)

type TodoHandler struct {
	Service *service.TodoService
}

func (h *TodoHandler) RegisterRoutes(app *gofr.Gofr) {

	app.POST("/todos", func(ctx *gofr.Context) (interface{}, error) {
		var req struct {
			Title string `json:"title"`
		}

		if err := ctx.Bind(&req); err != nil {
			return nil, err
		}

		id, err := h.Service.CreateTodo(req.Title)
		if err != nil {
			return nil, err
		}

		return map[string]interface{}{
			"id": id,
		}, nil
	})

	app.GET("/todos", func(ctx *gofr.Context) (interface{}, error) {
		return h.Service.GetTodos()
	})
}
```

---

# Step 7: Main function

```go
package main

import (
	"database/sql"
	"log"

	"github.com/gofr-dev/gofr"
	_ "github.com/go-sql-driver/mysql"

	"todo-api/internal/handler"
	"todo-api/internal/repository"
	"todo-api/internal/service"
)

func main() {

	db, err := sql.Open("mysql", "root:password@tcp(localhost:3306)/todo_db")
	if err != nil {
		log.Fatal(err)
	}

	app := gofr.New()

	repo := &repository.TodoRepository{DB: db}
	svc := &service.TodoService{Repo: repo}
	h := &handler.TodoHandler{Service: svc}

	h.RegisterRoutes(app)

	app.Start()
}
```

---

# Step 8: Testing

## Create Todo
```bash
curl -X POST http://localhost:8000/todos \
-H "Content-Type: application/json" \
-d '{"title":"Learn GoFr without crying"}'
```

## Get All Todos
```bash
curl http://localhost:8000/todos
```

---

# Step 9: Error Handling

- Empty input  
- DB failure  
- Invalid requests  

---

# Step 10: Docker

```dockerfile
FROM golang:1.22

WORKDIR /app

COPY . .

RUN go mod tidy
RUN go build -o main .

CMD ["./main"]
```

---

# Why this project is “production-ready-ish”

- Layered architecture  
- DB separation  
- Service abstraction  
- Clean handlers  
- Real MySQL integration  

Not Netflix-level.

But definitely better than most tutorial code.

---

# Conclusion

GoFr makes building APIs surprisingly smooth.

This project is not just a Todo app. It’s a clean backend structure practice that doesn’t fall apart when things get real.

If you built this, you now have:

- Clean Go backend  
- MySQL integration  
- Scalable structure  
- A solid portfolio project  
