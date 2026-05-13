# Market Management — Back-end

API REST desenvolvida em Python com Flask para gerenciamento de mercados, controle de estoque, vendas e dashboard administrativo.

O sistema permite que sellers gerenciem seus produtos, registrem vendas, acompanhem relatórios em tempo real e realizem autenticação segura utilizando JWT.

O projeto foi desenvolvido como aplicação fullstack acadêmica para gerenciamento de supermercados, contendo integração entre frontend em React/Vite e backend em Flask. 

---

## Tecnologias utilizadas

| Tecnologia         | Uso                     |
| ------------------ | ----------------------- |
| Python             | Linguagem principal     |
| Flask              | Framework web           |
| Flask-SQLAlchemy   | ORM                     |
| Flask-JWT-Extended | Autenticação JWT        |
| Flask-CORS         | Integração com frontend |
| SQLite             | Banco de dados          |
| Twilio             | Integração WhatsApp     |
| python-dotenv      | Variáveis de ambiente   |
| Werkzeug           | Hash de senhas          |

---

## Funcionalidades

### Autenticação

* Login com JWT
* Ativação de conta
* Cadastro de sellers
* Controle de permissões administrativas

### Produtos

* Cadastro de produtos
* Edição de produtos
* Controle de estoque
* Ativação/Inativação
* Upload de imagem
* Listagem por seller

### Vendas

* Registro de vendas
* Controle automático de estoque
* Histórico de vendas
* Validação de estoque disponível

### Dashboard

* Quantidade de produtos
* Total vendido
* Produtos mais vendidos
* Relatórios por categoria
* Vendas por dia
* Monitoramento de estoque

### Administração

* Cadastro de administradores
* Gerenciamento de sellers
* Ativação e inativação de contas

---

## Arquitetura do projeto

O projeto segue arquitetura em camadas inspirada em DDD (Domain-Driven Design). 

```bash
backend/
├── run.py
├── requirements.txt
├── market_management.db
├── src/
│   ├── routes.py
│   ├── config/
│   ├── Domain/
│   ├── Infrastructure/
│   └── Application/
└── README.md
```

### Fluxo da aplicação

```bash
HTTP Request
   ↓
Routes
   ↓
Controllers
   ↓
Services
   ↓
Models / SQLite
   ↓
JSON Response
```

---

## Regras de negócio

O sistema garante:

* sellers acessam apenas seus próprios produtos
* produtos inativos não podem ser vendidos
* sellers inativos não podem realizar vendas
* não é permitido vender quantidade acima do estoque disponível
* autenticação protegida via JWT



---

## Estrutura de dados

### Users

* Nome
* E-mail
* Senha
* CNPJ
* WhatsApp
* Status
* Role
* Código de ativação

### Products

* Nome
* Preço
* Quantidade
* Categoria
* Imagem
* Status

### Sales

* Produto
* Quantidade vendida
* Valor da venda
* Data da venda

---

## Endpoints principais

### Auth

```http
POST /api/auth/login
```

### Sellers

```http
POST /api/sellers
POST /api/sellers/activate
GET /api/sellers/:id
```

### Products

```http
GET /api/products
POST /api/products
PUT /api/products/:id
DELETE /api/products/:id
```

### Sales

```http
POST /api/sales
GET /api/sales
```

### Dashboard

```http
GET /api/dashboard
```

### Admin

```http
POST /api/admin/register
GET /api/admin/sellers
```

---

## Pré-requisitos

Antes de iniciar o projeto é necessário ter instalado:

* Python 3.10+
* Git
* pip
* Ambiente virtual Python

Download do Python:

https://www.python.org/downloads/

---

## Como rodar o projeto

Clone o repositório:

```bash
git clone https://github.com/EveMerces/Market-BackEnd.git
```

Entre na pasta:

```bash
cd Market-BackEnd
```

Crie o ambiente virtual:

```bash
python3 -m venv .venv
```

Ative o ambiente virtual:

### Windows

```bash
.venv\Scripts\activate
```

### Linux / MacOS

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

Execute a aplicação:

```bash
python run.py
```

A API será iniciada em:

```bash
http://127.0.0.1:5000
```



---

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
TWILIO_ACCOUNT_SID=SEU_SID
TWILIO_AUTH_TOKEN=SEU_TOKEN
TWILIO_WHATSAPP_NUMBER=SEU_NUMERO
ADMIN_SECRET=SUA_CHAVE_ADMIN
JWT_SECRET_KEY=SUA_CHAVE_JWT
```

---

## Integração com Frontend

O backend se comunica com a aplicação frontend desenvolvida em React + Vite.

Repositório do frontend:

https://github.com/EveMerces/Market-FrontEnd.git

O frontend deve estar rodando simultaneamente para utilização completa do sistema.

---

## Executando frontend + backend

Abra dois terminais.

### Terminal 1 — Backend

```bash
git clone https://github.com/EveMerces/Market-BackEnd.git
cd Market-BackEnd

python3 -m venv .venv
.venv\Scripts\activate

.venv/bin/python -m pip install -r requirements.txt

python run.py
```

### Terminal 2 — Frontend

```bash
git clone https://github.com/EveMerces/Market-FrontEnd.git
cd Market-FrontEnd

npm install
npm run dev
```

---

## Objetivo do projeto

Projeto desenvolvido para fins acadêmicos e apresentação de um sistema fullstack de gerenciamento de supermercado.

---

