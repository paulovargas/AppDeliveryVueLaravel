# Executar a aplicação com Docker

O Compose inicia apenas a aplicação: Laravel em `http://localhost:8000` e Vue/Vite em `http://localhost:8080`. O MySQL existente não é criado, alterado nem gerenciado por este Compose.

## Iniciar

1. Copie `backend/.env.example` para `backend/.env` e configure as credenciais do banco existente. Copie `.env.docker.example` para `.env` na raiz e ajuste `DB_HOST`, `DB_PORT` e as credenciais para corresponder ao banco.
2. Inicie os serviços com `docker compose up --build`.
3. Abra `http://localhost:8080`.

O primeiro início gera `APP_KEY` no `backend/.env` caso esteja vazio e persiste a chave nesse arquivo. O volume `backend_vendor` mantém as dependências PHP; `frontend_node_modules` mantém as dependências Node. O código é montado para permitir hot reload.

## Conectar ao MySQL existente

- Se a porta do MySQL estiver publicada no host, use `DB_HOST=host.docker.internal` e a porta publicada em `DB_PORT` (3306 por padrão).
- Se o banco estiver apenas em outra rede Docker, crie uma rede compartilhada e conecte o container do banco e o serviço da aplicação a ela. Defina `DB_HOST` com o nome ou alias do container/serviço do banco e `DB_PORT` com a porta interna (geralmente 3306). Para anexar o backend à rede externa, declare-a no Compose como rede `external` e atribua-a ao serviço `backend`.

As credenciais `DB_DATABASE`, `DB_USERNAME` e `DB_PASSWORD` são lidas de `backend/.env`. Não execute migrações automaticamente: o banco existente permanece sob gestão própria.

## URLs para acesso remoto

O navegador usa `VITE_API_URL` e `VITE_BACKEND_URL` para alcançar a API e os arquivos de imagem. Se abrir o frontend de outra máquina, copie `.env.docker.example` para `.env` e substitua `localhost` pelo hostname/IP do servidor. Essas variáveis Vite são incorporadas ao iniciar o servidor de desenvolvimento.
