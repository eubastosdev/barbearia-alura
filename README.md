**Português** · [English](README.en.md)

# Barbearia Alura

Site de uma barbearia fictícia, com três páginas, feito em HTML e CSS puros. Foi um dos meus projetos de estudo dos fundamentos de front-end, com a marca fictícia usada pela **Alura**.

## Páginas

| Arquivo | Conteúdo |
| --- | --- |
| `index.html` | Apresentação, mapa, benefícios e vídeo |
| `produtos.html` | Serviços e preços: cabelo, barba e pacote completo |
| `contato.html` | Formulário de contato e tabela de horários |

O formulário usa a validação nativa do navegador, mas não envia os dados a lugar nenhum.

## Tecnologias

HTML5 · CSS3 · Google Fonts · Google Maps e YouTube incorporados

## Como executar

```bash
git clone https://github.com/eubastosdev/barbearia-alura.git
cd barbearia-alura
python -m http.server 8000
```

Acesse `http://localhost:8000`. Abrir o `index.html` direto também funciona, mas o fundo do rodapé só aparece com um servidor local, porque o CSS usa o caminho absoluto `/img/bg.jpg`.

## Estrutura

```text
index.html, produtos.html, contato.html
css/
├── reset.css         Remove os estilos padrão do navegador
├── style.css         Estilos do site
└── style-home.css    Estilos da página inicial (não está em uso)
img/                  Fotos, ícones e logotipos
```

## O que pratiquei

- Estrutura semântica: cabeçalho, navegação, seções e rodapé
- Formulários com `label`, tipos de campo e campos obrigatórios
- Posicionamento, transições e pseudoclasses em CSS
- Uma primeira adaptação para celulares com media query

## Próximos passos

- [ ] Trocar `/img/bg.jpg` por um caminho relativo, para o fundo funcionar também no GitHub Pages
- [ ] Completar a adaptação a celulares nas páginas inicial e de produtos
- [ ] Adicionar textos alternativos às imagens e o atributo `lang` nas páginas de produtos e contato
- [ ] Corrigir a marcação da tabela de horários

## Autor

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
