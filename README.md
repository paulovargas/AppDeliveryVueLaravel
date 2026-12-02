# AppDeliveryVueLaravel

Aplicação web para cardápio e delivery. O projeto combina uma API REST em Laravel com uma interface em Vue 3. O frontend consulta a API para exibir os dados do cardápio.

## Tecnologias

- **Backend:** PHP, Laravel 8, Sanctum e MySQL/MariaDB.
- **Frontend:** Vue 3, Vue Router, Axios e Vite.
- **Containers:** Docker Compose para executar o backend e o frontend. O banco de dados é externo ao Compose.

## Estrutura

```text
backend/    API Laravel, rotas, modelos e acesso ao banco
frontend/   aplicação Vue 3 e cliente HTTP para a API
docker-compose.yml
```

## Executar com Docker

O Compose inicia somente a aplicação: Laravel na porta `8000` e Vue/Vite na porta `8080`. Ele não cria nem administra o banco de dados.

1. Crie `backend/.env` copiando `backend/.env.example` e configure `DB_DATABASE`, `DB_USERNAME` e `DB_PASSWORD` para o banco existente.
2. Copie `.env.docker.example` para `.env` na raiz do projeto.
3. Configure `DB_HOST` e `DB_PORT` no `.env` da raiz:
   - Use `host.docker.internal` quando o banco publicar sua porta no host.
   - Se o banco estiver em uma rede Docker, conecte o serviço `backend` à mesma rede externa e use o nome/alias do serviço ou container como `DB_HOST`.
4. Inicie os serviços:

   ```bash
   docker compose up --build
   ```

5. Acesse o frontend em <http://localhost:8080>. A API fica em <http://localhost:8000/api>.

O primeiro início gera uma `APP_KEY` no `backend/.env` quando ela está vazia. As dependências PHP e Node ficam em volumes Docker, enquanto o código-fonte é montado para permitir hot reload.

Para detalhes de rede, acesso remoto e configuração, consulte [README.docker.md](README.docker.md).

## Executar localmente

É necessário ter PHP e Composer, Node.js e npm, além de um MySQL/MariaDB acessível.

### Backend

```bash
cd backend
composer install
```

Crie `backend/.env` a partir de `.env.example`, configure a conexão do banco e gere a chave da aplicação:

```bash
php artisan key:generate
php artisan serve
```

O servidor Laravel usa `http://localhost:8000` por padrão. As migrações existentes podem ser executadas manualmente com `php artisan migrate`, após confirmar que o banco está corretamente configurado.

### Frontend

Em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

O Vite informa o endereço local ao iniciar (normalmente <http://localhost:5173>). Por padrão, o cliente HTTP consulta `http://localhost:8000/api`. Se a API estiver em outro endereço, defina `VITE_API_URL` e `VITE_BACKEND_URL` antes de iniciar o Vite.

## Rotas da API

As rotas abaixo usam o prefixo `/api`:

| Método | Caminho | Descrição |
| --- | --- | --- |
| `POST` | `/api/login` | Autentica usuário e retorna token Sanctum |
| `GET`, `POST` | `/api/menus` | Lista e cadastra itens do cardápio |
| `GET`, `POST`, `PUT`, `DELETE` | `/api/category` e `/api/category/{id}` | Lista, cadastra, atualiza e remove categorias |
| `GET`, `POST` | `/api/reservations` | Lista e cria reservas |
| `GET`, `POST`, `DELETE` | `/api/users` e `/api/users/{id}` | Lista, cadastra e remove usuários |

## Build do frontend

```bash
cd frontend
npm run build
```

Os arquivos de produção são gerados em `frontend/dist`.
