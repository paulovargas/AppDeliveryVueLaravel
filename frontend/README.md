# Frontend — Raizê

Interface pública de cardápio em Vue 3 e Vite. O cliente permite consultar os pratos, buscar e filtrar por categoria, manter uma sacola no navegador e enviar uma solicitação de reserva à API Laravel.

## Executar localmente

```sh
npm install
npm run dev
```

O Vite mostra o endereço local ao iniciar. Para compilar os arquivos de produção:

```sh
npm run build
npm run preview
```

## Configuração da API

O cliente usa `http://localhost:8000/api` por padrão. Para apontar para outro servidor, defina as variáveis antes de iniciar o Vite:

```sh
VITE_API_URL=http://localhost:8000/api
VITE_BACKEND_URL=http://localhost:8000
```

`VITE_API_URL` define a base das chamadas REST. `VITE_BACKEND_URL` define a origem das imagens do cardápio. Com Docker Compose, essas variáveis são passadas pelo `.env` da raiz.

## Fluxos disponíveis

- Cardápio com estados de carregamento, erro e ausência de pratos.
- Busca por nome, descrição e categoria, com filtros combináveis.
- Sacola local, com quantidades e subtotal. Os dados ficam no `localStorage` do navegador.
- Solicitação de reserva com nome, telefone, data, horário e quantidade de pessoas.

### Limite atual de pedidos

A API disponível possui `GET /api/menus` e `POST /api/reservations`. A reserva registra os dados de atendimento, mas não recebe nem armazena os pratos, valores ou endereço do carrinho. Por isso, a interface informa essa limitação e não apresenta a solicitação de reserva como um pedido de delivery confirmado. Para concluir pedidos reais, o backend precisará disponibilizar um endpoint de pedidos.
