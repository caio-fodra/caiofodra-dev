# caiofodra-dev

Portfólio pessoal de Caio Fodra — desenvolvedor Backend e de IA em Curitiba.

Site estático de uma página (`index.html` + `styles.css`), sem frameworks e sem dependências externas, com as seções numeradas 01 Trabalhos selecionados, 02 Formação, 03 Experiência, 04 Skills e 05 Contato. Os projetos em destaque — DocuMind, computer-vision-project, Osiris e OpenMeteoAgent — linkam para os repositórios no GitHub. As skills são agrupadas por área (IA & ML, Linguagens, Web & APIs, Dados & Cloud, Automação e Idiomas).

## Ver localmente

```bash
git clone https://github.com/caio-fodra/caiofodra-dev.git
cd caiofodra-dev
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador. Também dá para abrir o `index.html` direto no navegador, mas o servidor local é o caminho recomendado.

## Deploy

O deploy é via GitHub Pages: em Settings → Pages, escolha a branch `main` e a pasta `/ (root)`. O site passa a ser servido a partir do `index.html` na raiz do repositório.
