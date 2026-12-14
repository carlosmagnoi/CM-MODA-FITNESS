# CM Moda Fitness — loja virtual

Next.js 16 (App Router, Cache Components) · React 19 · TypeScript · Tailwind CSS 4 · Supabase · Zustand · Zod

## Executar

```bash
npm install
cp .env.example .env.local   # opcional: sem Supabase roda em modo demonstração
npm run dev                  # http://localhost:3000
```

Produção: `npm run build && npm start`. Painel: `/admin`.

## Modo demonstração × Supabase

Sem `NEXT_PUBLIC_SUPABASE_URL`/`NEXT_PUBLIC_SUPABASE_ANON_KEY`, a loja usa dados fictícios
(`src/data/demo`), sinalizados com uma faixa no topo. O painel fica somente leitura.

Para ativar o banco:
1. Crie o projeto no Supabase e rode, em ordem, os arquivos de `supabase/migrations/` e depois `supabase/seed.sql`
   (SQL Editor ou `supabase db push`).
2. Preencha `.env.local` (URL, anon key e `SUPABASE_SERVICE_ROLE_KEY`, que fica só no servidor).
3. Crie a usuária em Authentication → Users e cadastre-a em `admin_users` (comando no fim do `seed.sql`).

## Estrutura

```
src/
  app/(store)/        loja: início, produtos, categoria, coleção, produto, sacola, checkout, conta, institucional
  app/admin/          painel: dashboard, produtos, categorias, estoque, pedidos, clientes, relatórios, login
  components/         UI reutilizável (botões, sheet, modal, imagem com fallback), layout, marca
  features/           módulos por funcionalidade (home, catalog, product, cart, checkout, admin)
  services/           regras e integrações: catálogo, frete, pedidos, autenticação, admin
  lib/supabase/       clientes Supabase (público, sessão, service role)
  stores/             sacola (Zustand + localStorage)
  data/demo/          dados demonstrativos
supabase/             migrations (esquema, RLS, funções) e seed
src/proxy.ts          proteção de /admin
```

## Pendências de integração
- Fotos e logotipo oficiais (hoje: banco de imagens demonstrativo + logotipo tipográfico provisório).
- Gateway de pagamento (Pix/cartão). Hoje o pedido é finalizado pelo WhatsApp; nada é cobrado no site.
- Frete real (Correios/Melhor Envio). Hoje: estimativa por região em `services/shipping.service.ts`.
- Feed automático do Instagram (Graph API).
- Upload de imagens pelo painel e edição de produtos existentes.
