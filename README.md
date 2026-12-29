# Rhino.class

**Stamp it. Dye it. Ship it.**

Num ateliê de batique, o mestre guardava todos os pedidos de cabeça e se aposentou. Com o rinoceronte Rhino, você escreve em Java o sistema que faz o ateliê funcionar sem depender da memória de ninguém.

Site da ementa: https://yucavalcante.com/rhino-class/

O jogo ainda está em desenho. Este repositório guarda, por enquanto, o site com a ementa do curso (14 mundos, em português e inglês). É uma proposta para a próxima leva da [Code Fauna](https://yucavalcante.com/code-fauna/).

## Como mexer no site

- Textos (PT e EN), mundos, atos e personagens: `conteudo/site.json`.
- Arte (mascote, fundo, personagens): `conteudo/arte/*.svg`; as imagens com textura ficam em `img/arte/`.
- Cores, fontes e animações do jogo: `css/tema.css`. Estrutura comum: `css/estilo.css`.
- Depois de mudar o conteúdo: `python3 scripts/gerar.py` (escreve o `index.html`; não edite o HTML à mão).
- Acessibilidade: `python3 -m http.server 8000` e `node testes/acessibilidade.mjs` (precisa de `playwright` e `axe-core`). O CI roda as duas conferências em todo PR.

## Licenças

Código sob AGPL-3.0 (`LICENSE`); conteúdo educacional e arte sob CC BY-NC-SA 4.0 (`LICENSE-CONTEUDO`). Nome e logo seguem a política de marca da Code Fauna.
