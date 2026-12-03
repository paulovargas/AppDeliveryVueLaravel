# Plano de evolução do frontend — AppDeliveryVueLaravel

## Objetivo
Transformar o frontend Vue 3 existente em uma experiência pública de delivery responsiva, conectada aos endpoints disponíveis no Laravel e organizada em entregas pequenas e revisáveis.

## Escopo e decisões
- Manter Vue 3, Vue Router, Vite e Axios; não introduzir bibliotecas sem necessidade.
- A interface será em português e terá como fluxo principal descobrir pratos, montar um pedido e enviar os dados ao endpoint de reservas existente.
- Endpoints confirmados: `GET /api/menus`, `GET /api/category`, `POST /api/reservations`, `POST /api/login`.
- O endpoint de reservas não recebe itens do pedido; o frontend enviará os dados de contato/reserva e deixará essa limitação explícita no fluxo. Integração de pedidos reais depende de evolução do backend.
- Não expor interfaces administrativas enquanto as rotas administrativas não tiverem autenticação e autorização consistentes.
- Preservar alterações pendentes pré-existentes, inclusive a exclusão de `backend/resources/css/app.css`.

## Etapas e commits
1. **Base visual e catálogo** — trocar o template de boas-vindas por identidade visual própria, layout responsivo, navegação, catálogo com imagem/preço/categoria e estados de carregamento, erro e lista vazia. Commit: `feat(frontend): cria catálogo responsivo de delivery`.
2. **Descoberta e carrinho** — busca, filtros por categoria, adicionar/remover/ajustar quantidades e resumo persistido durante a navegação. Commit: `feat(frontend): adiciona busca e carrinho de compras`.
3. **Reserva e contato** — formulário de reserva validado, submissão ao endpoint existente, estados de processamento/sucesso/erro e aviso de que a API atual não grava os itens do carrinho. O frontend não apresentará uma reserva como pedido de delivery concluído. Commit: `feat(frontend): implementa solicitação de reserva`.
4. **Acabamento e documentação** — acessibilidade, metadados, instruções de execução/variáveis e revisão final da experiência. Commit: `docs(frontend): documenta fluxo e configuração da interface`.

## Critérios de aceite
- Interface legível e utilizável em celular e desktop, sem componentes de demonstração do template.
- Catálogo obtido pelo cliente HTTP configurado por ambiente, com feedback explícito para falha e ausência de resultados.
- Busca e filtros combináveis; carrinho permite alterar quantidades e consultar subtotal/total.
- Fluxo de reserva valida os campos, bloqueia envio duplicado e comunica claramente o que o backend registrou; o carrinho não é alegado como pedido persistido.
- `npm run build` passa em cada etapa aplicável; commits isolam cada entrega e não incluem segredos nem arquivos gerados.

## Acompanhamento
- [x] Etapa 1 — base visual e catálogo (build de produção aprovado).
- [x] Etapa 2 — busca, filtros e carrinho (build de produção aprovado).
- [x] Etapa 3 — solicitação de reserva (build de produção aprovado).
- [x] Etapa 4 — acabamento e documentação (build de produção aprovado).
- Próxima ação: revisar o histórico e reportar as entregas.
