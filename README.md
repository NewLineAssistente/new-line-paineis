# New Line Painéis

Painéis internos da New Line Segurança, publicados como páginas estáticas (GitHub Pages).

- [Painel de Negócios](./painel-negocios/) — funil de vendas, RRM, metas, evolução mensal/semanal e ranking de negócios abertos. Dados em tempo real via Firebase (Firestore), cadastro direto no painel.
- [Painel de Obras DASA](./painel-obras-dasa/) — obras da DASA por estado (mapa do Brasil em grade), com endereço, CEP, técnico e cronograma de cada obra. Dados em tempo real via Firebase (Firestore), cadastro direto no painel.
- [Painel de Obras](./painel-obras/) — cronograma de instalação dos clientes New Line em andamento (cards, Gantt, Kanban, Termo de Aceite), com cadastro de novos clientes direto no painel. Dados em tempo real via Firebase (Firestore).

## Como atualizar

Cada painel é um `index.html` autocontido (HTML + CSS + JS, sem build). Os três painéis guardam os dados no Firebase (Firestore), em tempo real: a atualização é feita pelo próprio painel (botões "+ Novo Negócio" / "+ Nova obra" / "+ Novo cliente", editar/excluir linha), não editando o arquivo. O `index.html` só guarda o código (layout e lógica) — nenhum dado de negócio fica mais hardcoded nele.

Fluxo de branches: cada atualização maior começa em uma branch `feat/<nome>`, é revisada e depois mesclada em `main`. O GitHub Pages serve o conteúdo de `main`.

## Painéis com Firebase

Os três painéis usam o mesmo projeto Firebase (`painel-dasa`), cada um em suas próprias coleções do Firestore:
- Painel de Negócios: `negocios_deals` (negócios), `negocios_mensal` (evolução mês a mês) e `negocios_config` (meta RRM, carteira atual, prazo).
- Painel de Obras DASA: `obras_dasa`.
- Painel de Obras: `obras_rj_clients` e `obras_rj_kanban_overrides`.

A configuração do Firebase está embutida no `index.html` de cada painel (é a configuração pública do app web, não uma chave secreta — o controle de acesso real é feito pelo login e pelas regras do Firestore). O acesso é restrito por login com Google ao domínio `@newlineseguranca.com.br` (Firebase Authentication) nos três painéis.

Na primeira execução depois do deploy, cada painel popula sozinho sua(s) coleção(ões) no Firestore a partir dos dados que já existiam, caso ainda estejam vazias — não é preciso cadastrar tudo de novo na mão.
