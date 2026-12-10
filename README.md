# Site pessoal — Prof. André Yoshimi Kusumoto

Site pessoal e portfólio bilíngue, feito com HTML, CSS e JavaScript puros. Não requer instalação de pacotes, servidor de aplicação, banco de dados ou etapa de compilação. Os caminhos relativos permitem publicar na raiz de um domínio GitHub Pages ou em um repositório de projeto.

O site está publicado em [prof-andrekusumoto.github.io](https://prof-andrekusumoto.github.io/) a partir do repositório [prof-andrekusumoto/prof-andrekusumoto.github.io](https://github.com/prof-andrekusumoto/prof-andrekusumoto.github.io). O GitHub Pages usa a branch `main`, diretório `/ (root)`, e a execução mais recente de `pages build and deployment` foi concluída com sucesso.

## Conteúdo para personalizar

- `index.html`: estrutura, textos visíveis, endereços de contato e conteúdo das áreas de projetos/publicações.
- `styles.css`: paleta, tipografia, espaçamento e layout responsivo.
- `script.js`: textos em português e inglês e comportamento de alternância de idioma.
- `mark.svg`: marca usada no favicon e no cabeçalho.

Substitua os textos entre colchetes e os exemplos indicados como “Título do projeto”, “20XX” e “Adicione um link” pelos dados reais. Para inserir o retrato profissional, substitua a `<div class="portrait-placeholder">` em `index.html` por uma imagem, por exemplo `<img class="portrait-image" src="./assets/andre-kusumoto.jpg" alt="Prof. André Yoshimi Kusumoto" />`; inclua as regras de ajuste da imagem em `styles.css` e adicione o arquivo em `assets/`.

Atualize os canais de contato na seção `#contato`. O perfil do GitHub já aponta para `https://github.com/prof-andrekusumoto`; o e-mail, LinkedIn e Instagram estão como placeholders. Para projetos, atualize os três artigos `.project-card` com título, descrição, imagem e link. Para publicações, atualize cada linha `.publication-row` com a referência bibliográfica completa, ano e URL/DOI.

## Publicação

O site é publicado pelo GitHub Pages a partir da raiz da branch `main` deste repositório. Para enviar alterações, atualize os arquivos do projeto em `main`; o GitHub Pages iniciará uma nova implantação automaticamente. As execuções podem ser acompanhadas na aba **Actions** do repositório.

## Executar localmente

Abra `index.html` no navegador ou inicie um servidor estático na pasta do projeto, por exemplo:

```bash
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`.
