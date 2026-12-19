# Password Generator 🔐

API em Go que gera senhas configuráveis: tamanho e combinação de maiúsculas, minúsculas, dígitos e caracteres especiais. O front-end em React fica no repositório parceiro: [password-generator-react](https://github.com/christoffer1009/password-generator-react).

## Endpoint

```
GET /api/v2/generate
```

Aceita as opções de geração (tamanho e quais conjuntos de caracteres incluir: `length`, `upperCase`, `lowerCase`, `digits`, `specialChars`) e retorna a senha gerada. A API escuta na porta **3000** e tem CORS liberado para o front local.

## Stack

- **Go** com **Fiber** (há também uma v1 da API em `api/v1`)
- **Docker** para empacotar a aplicação

## Como rodar

```bash
git clone https://github.com/christoffer1009/password-generator.git
cd password-generator
go mod download
go run cmd/password_generator/main.go
```

Ou com Docker:

```bash
docker build -t password-generator .
docker run -p 3000:3000 password-generator
```

## Status

Projeto de 2024, mantido como registro de portfólio. Um remake com testes está planejado.
