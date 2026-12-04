# New Line Painéis

Painéis internos da New Line Segurança, publicados como páginas estáticas (GitHub Pages).

- [Painel de Negócios](./painel-negocios/) — funil de vendas, RRM, metas, evolução mensal/semanal e ranking de negócios abertos.
- Painel de Obras (em breve) — cronograma de instalação dos clientes em andamento.

## Como atualizar

Cada painel é um `index.html` autocontido (HTML + CSS + JS, sem build). Os dados ficam em um array no topo do `<script>` de cada painel — basta editar, commitar e dar push na branch correspondente.

Fluxo de branches: cada atualização maior começa em uma branch `feat/<nome>`, é revisada e depois mesclada em `main`. O GitHub Pages serve o conteúdo de `main`.
