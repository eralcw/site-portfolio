# site-portfolio

Portfólio em página única: um trem 3D percorre sete estações, uma para cada projeto. Three.js via CDN, sem build e sem dependências.

## Rodar

Abra `index.html` no navegador. Ou, se preferir com servidor local:

```bash
npx serve .
```

Não há `npm install`. Se sobrou uma pasta `node_modules` de uma versão anterior do projeto, pode apagar: nada aqui usa ela.

## Deploy na Vercel

Importe o repositório. Como não há `package.json`, a Vercel publica como site estático e serve o `index.html` na raiz.

## Controles

- `W` e `S` (ou `↑` e `↓`, ou o scroll do mouse) aceleram e freiam o trem.
- As etiquetas das estações aparecem quando o trem se aproxima; clicar em uma delas leva até a estação.
- No celular, o botão "próxima estação" faz o trajeto com desaceleração.

Ao chegar perto de uma estação, o card abre com a tag, o título, o resumo e o link do repositório. O contador no canto superior direito guarda quantas estações foram visitadas.

O quadradinho com três linhas, na borda direita, abre o painel **Sobre**, com uma bio curta, os links e a lista de controles.

## Som

O som é gerado no navegador com Web Audio, sem arquivo de áudio: vento baixo constante, folhas de floresta, pássaros de vez em quando, ronco proporcional à velocidade, estalos nos trilhos e apito quando o trem chega numa estação. O botão do alto-falante liga e desliga, a tecla `L` faz o mesmo e a escolha fica salva no navegador.

Os navegadores só liberam áudio depois do primeiro clique ou tecla, então o som começa no primeiro gesto.

Para usar uma música de verdade, coloque o arquivo na pasta e preencha `music` no `CONFIG`, por exemplo `music: "audio/trem.mp3"`.

## Onde editar

Tudo o que é seu fica no objeto `CONFIG`, no começo do script, dentro do bloco marcado com `SEUS DADOS`:

- `name` — o nome no canto superior esquerdo.
- `projects` — os sete projetos. Cada item tem `label` (texto da etiqueta), `tag`, `title`, `summary` e `href`. A posição na linha é calculada pela ordem do array.
- `links` — e-mail, GitHub e LinkedIn. Esses valores são aplicados aos links do rodapé e do painel Sobre, que no HTML aparecem marcados com `data-link`.
- `music` — caminho de uma música opcional (veja a seção Som).

A bio do painel Sobre é texto fixo no HTML, logo depois do bloco `<div class="side">` — é ali que está "Graduado em Ciências Sociais pela Unifesp...".

As cores do cenário ficam em `COLORS`, logo abaixo do CONFIG. A tipografia e a interface ficam no bloco `<style>`, no começo do arquivo.

## Detalhes técnicos

- O circuito é um `CatmullRomCurve3` fechado; os trilhos são `TubeGeometry` sobre curvas deslocadas e os dormentes são `InstancedMesh`.
- O terreno é um plano com relevo, cores por vértice e um lago escavado.
- A cena usa `PCFSoftShadowMap`, `HemisphereLight` e uma `DirectionalLight` dourada.
- As etiquetas das estações são HTML projetado a partir da posição 3D, com tamanho fixo.
- As fontes são Space Grotesk, Inter e JetBrains Mono, carregadas do Google Fonts.

## Antes de publicar

- Conferir se os repositórios citados estão públicos. Os links apontam para `github.com/eralcw/...`; se algum estiver privado, o link responde 404.
