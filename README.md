# New Line Painéis

Painéis internos da New Line Segurança, publicados como páginas estáticas (GitHub Pages).

- [Painel de Negócios](./painel-negocios/) — funil de vendas, RRM, metas, evolução mensal/semanal e ranking de negócios abertos.
- [Painel de Obras DASA](./painel-obras-dasa/) — obras da DASA por estado (mapa do Brasil em grade), com endereço, CEP, técnico e cronograma de cada obra. Dados em tempo real via Firebase (Firestore), cadastro direto no painel.
- [Painel de Obras](./painel-obras/) — cronograma de instalação dos clientes New Line em andamento (cards, Gantt, Kanban, Termo de Aceite), com cadastro de novos clientes direto no painel. Dados em tempo real via Firebase (Firestore).

## Como atualizar

Cada painel é um `index.html` autocontido (HTML + CSS + JS, sem build). O Painel de Negócios guarda os dados em um array no topo do `<script>` — basta editar, commitar e dar push na branch correspondente. O Painel de Obras DASA e o Painel de Obras guardam os dados no Firebase (Firestore), em tempo real: a atualização é feita pelo próprio painel (botões "+ Nova obra" / "+ Novo cliente"), não editando o arquivo.

Fluxo de branches: cada atualização maior começa em uma branch `feat/<nome>`, é revisada e depois mesclada em `main`. O GitHub Pages serve o conteúdo de `main`.

## Painéis com Firebase

O Painel de Obras DASA e o Painel de Obras usam o mesmo projeto Firebase (`painel-dasa`), cada um em suas próprias coleções do Firestore (`obras_dasa` para o painel DASA; `obras_rj_clients` e `obras_rj_kanban_overrides` para o Painel de Obras). A configuração do Firebase está embutida no `index.html` de cada painel (é a configuração pública do app web, não uma chave secreta — o controle de acesso real é feito pelas regras do Firestore). Por enquanto as regras estão abertas (leitura/escrita liberada para qualquer um com o link), para uso interno da equipe durante os testes — vale reforçar isso com um login (Firebase Authentication) antes do link circular além da equipe.
