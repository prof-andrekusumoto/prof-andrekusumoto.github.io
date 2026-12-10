# Site pessoal — Prof. André Yoshimi Kusumoto

Site pessoal e portfólio bilíngue, feito com HTML, CSS e JavaScript puros. Não requer instalação de pacotes, servidor de aplicação, banco de dados ou etapa de compilação. Os caminhos relativos permitem publicar na raiz de um domínio GitHub Pages ou em um repositório de projeto.

## Conteúdo para personalizar

- `index.html`: estrutura, textos visíveis, endereços de contato e conteúdo das áreas de projetos/publicações.
- `styles.css`: paleta, tipografia, espaçamento e layout responsivo.
- `script.js`: textos em português e inglês e comportamento de alternância de idioma.
- `mark.svg`: marca usada no favicon e no cabeçalho.

Substitua os textos entre colchetes e os exemplos indicados como “Título do projeto”, “20XX” e “Adicione um link” pelos dados reais. Para inserir o retrato profissional, substitua a `<div class="portrait-placeholder">` em `index.html` por uma imagem, por exemplo `<img class="portrait-image" src="./assets/andre-kusumoto.jpg" alt="Prof. André Yoshimi Kusumoto" />`; inclua as regras de ajuste da imagem em `styles.css` e adicione o arquivo em `assets/`.

Atualize os canais de contato na seção `#contato`. O perfil do GitHub já aponta para `https://github.com/prof-andrekusumoto`; o e-mail, LinkedIn e Instagram estão como placeholders. Para projetos, atualize os três artigos `.project-card` com título, descrição, imagem e link. Para publicações, atualize cada linha `.publication-row` com a referência bibliográfica completa, ano e URL/DOI.

## Publicar no GitHub Pages

O endereço informado para o GitHub foi `https://github.com/prof-andrekusumoto`, que é o perfil/organização e não identifica um repositório específico. Crie ou escolha um repositório para este site e envie os arquivos do projeto para a raiz da branch `main`. No repositório, abra **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e `/ (root)` e salve. O GitHub Pages disponibilizará o site após concluir a implantação.

Se optar por um site de usuário/organização, o repositório deve ter o nome `<usuario-ou-organizacao>.github.io`. Se optar por um site de projeto, o endereço terá o formato `https://<usuario-ou-organizacao>.github.io/<repositorio>/`. Os links de CSS, JavaScript, favicon e imagens já usam caminhos relativos para funcionar nos dois casos.

Antes de publicar, atualize também o título, a descrição e as referências de compartilhamento no `<head>` de `index.html` para incluir o endereço final quando ele estiver definido. O domínio e o nome do repositório ainda não foram especificados.

## Executar localmente

Abra `index.html` no navegador ou inicie um servidor estático na pasta do projeto, por exemplo:

```bash
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`.
