# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projeto

API de pedidos de uma pizzaria com cardápio de sabores (Bun, Hono, TypeScript). Substitui um exercício em Java, disponível no histórico do git. Código de domínio e mensagens em português.

## Comandos

```bash
bun install
bun run dev                          # servidor com hot reload na porta 3000
bun test                             # todos os testes
bun test tests/health.test.ts        # um arquivo
bun test -t "status ok"              # testes pelo nome
bun run typecheck
```

`bun test` não checa tipos: rode também o `typecheck`.

## Arquitetura

`src/app.ts` cria o app Hono e define as rotas; `src/index.ts` só o exporta para o Bun subir o servidor. Os testes importam o app e usam `app.request()`, sem abrir porta.

Planejado para os próximos PRs:

- `domain/`: regras puras, sem Hono nem banco.
- `db/`: SQLite com Drizzle (schema, migrations, seed).
- `routes/`: HTTP e validação com Zod. O app passa a receber o banco como parâmetro, para os testes usarem um banco em memória.

## Regras de negócio (v1)

- Cardápio de sabores vindo do seed; não há cadastro pela API.
- Preço calculado no servidor pelo número de ingredientes da receita: até 2, R$15; de 3 a 5, R$20; acima de 5, R$23. O cliente nunca envia preço.
- Dinheiro em centavos inteiros.
- O pedido grava o preço do momento da compra.
- Pedido sem pizza ou com `saborId` inexistente retorna 400; repetir o sabor significa mais de uma pizza.
