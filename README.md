# Academia: o jogo do dicionário

Versão web do jogo do dicionário para 2 a 8 pessoas em volta de um único celular. Tudo está em `index.html`: não há servidor, instalação nem dependências externas.

## Publicar no GitHub Pages

1. Deixe o `index.html` na raiz da branch `main`.
2. No plano gratuito do GitHub, o Pages só funciona em repositório público: **Settings > General > Danger Zone > Change visibility**.
3. Abra **Settings > Pages**. Em **Source**, escolha **Deploy from a branch**; em **Branch**, escolha `main` e `/ (root)`; clique em **Save**.
4. Em um ou dois minutos o jogo estará em `https://muraups19.github.io/Academia_Grow/`.
5. No celular, abra o endereço e use **Adicionar à tela inicial** no menu do navegador.

## Personalizar

No `<script>` do `index.html`:

- `CARTAS`: palavras do baralho (`palavra`, `categoria`, `definicao`, `exemplo`).
- `PEOES`: cores e símbolos.
- `ESPECIAIS`: casas especiais de cada tabuleiro.
- `VALORES`: pontuação padrão, que também pode ser mudada na tela inicial.

A partida, o baralho e as preferências ficam no `localStorage` do navegador.

## Créditos

Fontes Alegreya e Alegreya Sans, da Huerta Tipográfica, sob a [SIL Open Font License 1.1](https://openfontlicense.org).
