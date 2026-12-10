# New Line Painéis

Painéis internos da New Line Segurança, publicados como páginas estáticas (GitHub Pages).

- [Painel de Negócios](./painel-negocios/) — funil de vendas, RRM, metas, evolução mensal/semanal e ranking de negócios abertos.
- [Painel de Obras DASA](./painel-obras-dasa/) — obras da DASA por estado (mapa do Brasil em grade), com endereço, CEP, técnico e cronograma de cada obra. Dados em tempo real via Firebase (Firestore), cadastro direto no painel.
- Painel de Obras (em breve) — cronograma de instalação dos clientes em andamento.

## Como atualizar

Cada painel é um `index.html` autocontido (HTML + CSS + JS, sem build). O Painel de Negócios guarda os dados em um array no topo do `<script>` — basta editar, commitar e dar push na branch correspondente. O Painel de Obras DASA guarda os dados no Firebase (Firestore), em tempo real: a atualização é feita pelo próprio painel (botão "+ Nova obra"), não editando o arquivo.

Fluxo de branches: cada atualização maior começa em uma branch `feat/<nome>`, é revisada e depois mesclada em `main`. O GitHub Pages serve o conteúdo de `main`.

## Painel de Obras DASA — Firebase

O painel usa um projeto Firebase próprio (`painel-dasa`), com o Firestore na coleção `obras_dasa`. A configuração do Firebase está embutida no `index.html` do painel (é a configuração pública do app web, não uma chave secreta — o controle de acesso real é feito pelas regras do Firestore, que devem permitir leitura/escrita para o uso interno da equipe).
