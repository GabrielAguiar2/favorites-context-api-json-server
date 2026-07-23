# Favorites Context API — JSON Server

API fake de favoritos (json-server) usada na aula de Context API, pronta para deploy na Vercel.

## Deploy na Vercel

A instância dorme após um tempo sem uso.

1. Clone este repositório.
2. Crie uma conta ou faça login na [Vercel](https://vercel.com).
3. No dashboard da Vercel, clique em "**+ New Project**" e depois "**Import**" apontando para o seu repositório.
4. Na tela "**Configure Project**", deixe tudo no padrão e clique em "**Deploy**".
5. Ao final do deploy, sua API estará no ar. Os favoritos ficam em `https://<seu-projeto>.vercel.app/favoritos` (ou `/api/favoritos`).

> **Atenção:** na Vercel o banco roda em memória — POSTs e DELETEs funcionam, mas os dados voltam ao estado original do `db.json` quando a função reinicia (cold start).

## Rodando localmente

```bash
npm install
npm start
```

A API sobe em `http://localhost:3500/favoritos` (a porta pode ser alterada via variável de ambiente `PORT`).

## Endpoints

| Método | Rota              | Descrição                    |
| ------ | ----------------- | ---------------------------- |
| GET    | `/favoritos`      | Lista todos os favoritos     |
| GET    | `/favoritos/:id`  | Busca um favorito pelo id    |
| POST   | `/favoritos`      | Adiciona um favorito         |
| DELETE | `/favoritos/:id`  | Remove um favorito           |

Todas as rotas também respondem com o prefixo `/api` (ex.: `/api/favoritos`).
