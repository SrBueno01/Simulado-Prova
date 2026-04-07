# 📌 Projeto Docker - Ambiente de Staging

## 🧠 Descrição

Este projeto simula um ambiente de staging para um microserviço de autenticação utilizando Docker.

A aplicação é composta por:

* 🌐 Um servidor web (Nginx)
* 🐘 Um banco de dados PostgreSQL
* 🔗 Rede interna para comunicação entre serviços
* 💾 Volume para persistência de dados

---

## 🔧 Pré-requisitos

Antes de começar, você precisa ter instalado:

* Docker
* Docker Compose
* (Opcional) WSL2 ou GitHub Codespaces

---

## 📁 Estrutura do Projeto

```
simulado_projeto/
│
├── app/
│   └── index.html
│
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🚀 PASSO A PASSO PARA EXECUTAR

### ✅ 1. Clonar o repositório

```bash
git clone https://github.com/SrBueno01/Simulado-Prova.git
```

---

### ✅ 2. Entrar na pasta do projeto

```bash
cd Simulado-Prova/simulado_projeto
```

---

### ✅ 3. Subir os containers

```bash
docker compose up -d --build
```

📌 Esse comando:

* Cria a imagem do projeto
* Sobe os containers
* Executa tudo em segundo plano

---

### ✅ 4. Verificar se está rodando

```bash
docker compose ps
```

✔️ Deve aparecer:

* web-auth → rodando
* db-auth → rodando

---

### ✅ 5. Ver logs do banco de dados

```bash
docker compose logs -f db-auth
```

✔️ Procure por:

```
database system is ready to accept connections
```

---

### ✅ 6. Testar comunicação entre containers

#### 🔹 Entrar no container web:

```bash
docker exec -it web-auth sh
```

#### 🔹 Instalar o ping (caso necessário):

```bash
apk add iputils
```

#### 🔹 Testar conexão:

```bash
ping db-auth
```

✔️ Se responder → comunicação funcionando

---

### ✅ 7. Acessar no navegador

Abra:

```
http://localhost:8080
```

💡 No GitHub Codespaces:

* Vá na aba **Ports**
* Abra a porta 8080

---

### 🛑 Parar o projeto

```bash
docker compose down
```

---

## 🌐 Arquitetura

* Rede customizada: `rede_segura`
* Comunicação interna via nome do serviço:

  * web-auth → db-auth

---

## 💾 Persistência de Dados

* Volume: `pg_data_auth`
* Caminho:

```
/var/lib/postgresql/data
```

✔️ Os dados do banco não são perdidos ao reiniciar os containers

---

## 📸 Evidências

Para validação do projeto, foram utilizados:

* ✔️ `docker compose ps` (containers ativos)
* ✔️ Logs do banco (`db-auth`)
* ✔️ Teste de conectividade (`ping db-auth`)

---

## 🎯 Objetivo

Demonstrar na prática:

* Uso de Dockerfile otimizado (Alpine)
* Orquestração com Docker Compose
* Criação de rede customizada
* Persistência com volumes
* Comunicação entre containers

---

## ✅ Status do Projeto

✔️ Funcionando corretamente
✔️ Containers integrados
✔️ Rede ativa
✔️ Persistência configurada
✔️ Pronto para avaliação
