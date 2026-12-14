# Como rodar o FUT-SD no seu PC

## 1. Instalar o Node.js
Baixe e instale o **Node.js LTS** em https://nodejs.org (serve Windows, Mac ou Linux).

## 2. Rodar o site
Abra o **Terminal** (ou **Prompt de Comando** no Windows) **dentro desta pasta** e rode:

```
npm install
npx prisma generate
npm run dev
```

Depois abra no navegador: **http://localhost:3000**

Para parar o servidor: **Ctrl + C** no terminal.

## 3. Login de gestão (para editar)
Qualquer pessoa que abrir o link **vê** o site. Para **editar** (cadastrar jogador,
lançar partida, apurar votação) é preciso entrar com um login de gestão.

O seu login inicial (e-mail + senha de teste) foi enviado **em separado, no chat** —
não fica guardado aqui no código por segurança. Para criar ou trocar um login, use o
comando de criação de admin mais abaixo.

## Observações
- O banco **já vem pronto** no arquivo `prisma/dev.db`, com os **47 jogadores**
  no estado da **39ª partida** e o seu login.
- Para **recriar/zerar** os dados quando quiser:
  ```
  npx prisma db push
  npm run db:seed              (47 jogadores)
  node prisma/seed-admin.mjs   (seu login)
  ```
- Para criar outro login de admin:
  ```
  EMAIL="pessoa@email.com" SENHA="senha-forte" NOME="Nome" node prisma/seed-admin.mjs
  ```

Qualquer dúvida é só chamar. ⚽
