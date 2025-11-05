
## 🐳 PHP + MySQL com Docker Compose

### 📋 Descrição

Este projeto é uma aplicação simples desenvolvida em **PHP** com **MySQL**, executada dentro de containers Docker orquestrados pelo **Docker Compose**.
Ela permite **cadastrar usuários** (nome e e-mail) e **listar os registros salvos** em uma tabela do banco de dados.

O objetivo é demonstrar uma arquitetura básica de aplicações web com **PHP + MySQL** utilizando containers, ideal para estudos ou projetos introdutórios.

---

### 🚀 Tecnologias Utilizadas

* **PHP 7.4 + Apache**
* **MySQL 5.7**
* **Docker & Docker Compose**
* **HTML / CSS (Frontend básico)**
* **MySQLi (para conexão com o banco)**

---

### 🧱 Estrutura do Projeto

```
php-mysql-docker/
├── docker-compose.yml      # Define os serviços (PHP e MySQL)
├── Dockerfile              # Cria a imagem personalizada do PHP
├── index.php               # Página inicial com formulário de cadastro
├── listar.php              # Página que exibe os usuários cadastrados
└── db/
    └── init.sql            # Script para criar a tabela no banco
```

---

### ⚙️ Como Executar o Projeto

#### 1️⃣ Clonar o repositório

```bash
git clone https://github.com/seu-usuario/php-mysql-docker.git
cd php-mysql-docker
```

#### 2️⃣ Subir os containers

Certifique-se de que o **Docker** e o **Docker Compose** estão instalados, depois execute:

```bash
docker-compose up --build
```

Esse comando:

* Cria e inicia o container PHP/Apache.
* Cria e inicia o container MySQL.
* Executa automaticamente o script `db/init.sql` para criar a tabela `users`.

#### 3️⃣ Acessar a aplicação

Abra o navegador e acesse:

* 📝 **Cadastro de usuários:** [http://localhost:8080](http://localhost:8080)
* 📋 **Listagem de usuários:** [http://localhost:8080/listar.php](http://localhost:8080/listar.php)

---

### 🗃️ Banco de Dados

O container MySQL é configurado com as seguintes credenciais (definidas no `docker-compose.yml`):

| Variável              | Valor        |
| --------------------- | ------------ |
| `MYSQL_ROOT_PASSWORD` | rootpassword |
| `MYSQL_DATABASE`      | user_db      |
| `MYSQL_USER`          | user         |
| `MYSQL_PASSWORD`      | userpassword |

#### 📄 Estrutura da tabela `users`

```sql
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL
);
```

---

### 🧭 Rotas Principais

| Rota          | Descrição                                                    |
| ------------- | ------------------------------------------------------------ |
| `/index.php`  | Página inicial com formulário para cadastrar novos usuários. |
| `/listar.php` | Página que exibe a lista de usuários cadastrados.            |

---

### 🎨 Interface

A interface foi estilizada com **CSS puro**, com:

* Layout responsivo e centralizado;
* Cores em **degradê azul e lilás**;
* Botões modernos e mensagens de sucesso/erro elegantes.

---

### 🧹 Parar e remover os containers

Para parar os containers:

```bash
docker-compose down
```

Para remover também volumes e imagens:

```bash
docker-compose down --volumes --rmi all
```
Deseja que eu formate esse README em **Markdown pronto para GitHub** (com emojis, links e blocos coloridos)?
Posso gerar ele já com formatação `.md` completa.
