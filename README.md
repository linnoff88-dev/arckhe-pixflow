# PixFlow â†’ Filmes a partir de imagens estÃ¡ticas (cÃ³digo aberto, sem IA de vÃ­deo)

Recria a qualidade de efeitos do [PixFlow](https://pixflow.net) em **cÃ³digo aberto**, transformando
**imagens estÃ¡ticas em vÃ­deos cinematogrÃ¡ficos** â€” parallax 2.5D real, grain, color grade, vinheta,
aberraÃ§Ã£o cromÃ¡tica, bloom, movimentos de cÃ¢mera e transiÃ§Ãµes â€” **sem usar geradores de vÃ­deo por IA**
(Runway/Kling/Sora). Todo o movimento Ã© construÃ­do programaticamente e o render Ã© determinÃ­stico.

> v1: imagem estÃ¡tica â†’ filme. v2: o mesmo motor aceita vÃ­deo no lugar da foto.

## Estrutura

```
docs/                      Base de conhecimento
  00-VISAO-GERAL.md        Doc-mestre (leia primeiro)
  research/                AnÃ¡lise do PixFlow, tÃ©cnicas, cadeia recomendada, ecossistema
  efeitos/                 Biblioteca de receitas (GLSL/Three.js/Remotion) por efeito
  prompts/                 PadrÃµes de prompt (imagem-base, movie spec, presets de look)
  padroes/                 PadrÃ£o geral do ecossistema (OTIO, .cube/ASC CDL, presets)
  screens/                 14 prints reais do pixflow.net
skill/                     Skill executÃ¡vel `pixflow-motion` (instalada via symlink)
examples/                  Movie specs de exemplo + assets
```

## A skill `pixflow-motion`

Pipeline: **movie spec YAML â†’ Depth-Anything-V2 (depth) â†’ WebGL/GLSL (parallax + efeitos) â†’ Remotion â†’ FFmpeg â†’ MP4.**

```bash
cd skill
npm install
node cli/pixflow-motion.mjs check-deps
node cli/pixflow-motion.mjs render ../examples/demo.movie.yaml ../examples/demo.mp4
```

- **Depth sem torch:** roda Depth-Anything-V2-small via transformers.js (onnxruntime).
- **Looks** (donos das intensidades): `cinema-dramatico`, `sci-fi-cyberpunk`, `noir-film`, `retro-vhs`, `sonho-etereo`, `acao-epico`.
- **CÃ¢mera:** `push_in`, `pull_out`, `ken_burns`, `pan`, `dolly`, `orbit`, `float`, `handheld`, `static`.
- **TransiÃ§Ãµes:** `cut`, `crossfade`, `dip_to_black`.
- **Legendas:** bloco `caption` por cena (kicker/tÃ­tulo/corpo), animadas.

Detalhes e o schema do movie spec: [`skill/SKILL.md`](skill/SKILL.md).

## O que o `pixflow-motion` faz sozinho (e o que nÃ£o faz)

Dado **imagens + um movie spec (YAML)**, ele monta o **filme cinematogrÃ¡fico**. Ele **nÃ£o** inventa o conteÃºdo â€”
Ã© o **estÃ¡gio final de render**, nÃ£o a fÃ¡brica inteira.

**Faz automaticamente** (vocÃª dÃ¡ imagens + spec):
- **Gera o depth map** de cada imagem (Depth-Anything, sem torch).
- **Parallax 2.5D** + **movimento de cÃ¢mera** (push-in, ken-burns, orbitâ€¦).
- **Look** por cena (grade de cor, grÃ£o, vinheta, aberraÃ§Ã£o, bloom).
- **TransiÃ§Ãµes** (cut/crossfade/dip-to-black).
- **Legendas** (nÃºmero/tÃ­tulo/corpo â€” animaÃ§Ã£o simples de fade).
- **Trilha de Ã¡udio** se vocÃª apontar um arquivo.
- Resolve o **Chromium** sozinho (aarch64) e exporta o **MP4** (Remotion + FFmpeg).

**NÃƒO faz sozinho** (vocÃª traz pronto):
- âŒ **NÃ£o gera as imagens** â€” vocÃª fornece os arquivos. (`cli/genimg.mjs` existe Ã  parte; o `render` nÃ£o o chama.)
- âŒ **NÃ£o escreve o roteiro/spec** â€” vocÃª escreve o YAML (cenas, textos, looks, cÃ¢meras, duraÃ§Ãµes).
- âŒ **NÃ£o tem narraÃ§Ã£o/TTS** â€” sÃ³ toca um Ã¡udio se vocÃª der; nÃ£o cria voz.
- âŒ **NÃ£o tem texto cinÃ©tico nem ilustraÃ§Ã£o de tÃ³pico** (camadas 2 e 3) â€” legenda Ã© um fade sÃ³.
- âŒ **NÃ£o planeja** (gancho, estrutura, tÃ³picos) nem confere se a imagem combina com o conceito.

> Resumo: vocÃª entrega **imagens + o "roteiro de movimento" (spec)** â†’ ele entrega um **vÃ­deo com cara de cinema**.
> Tudo que vem **antes** (ideia â†’ roteiro â†’ imagens â†’ narraÃ§Ã£o) Ã© o que o **`videoprodutor`** orquestra usando as outras peÃ§as.

## Ambiente

Testado em **Linux aarch64 (NVIDIA GB10 / DGX)**. Nessa arquitetura o Remotion nÃ£o baixa o Chrome
sozinho â€” a CLI reusa um Chromium do Playwright automaticamente (ou defina `PIXFLOW_CHROME`).

## Ecossistema

`pixflow` Ã© a peÃ§a de **render em cÃ³digo aberto**. Complementa `mdd` (direÃ§Ã£o â†’ IA), `video-plan-editor`
(estratÃ©gia/beat sheet) e `promptprof` (refino de prompt). O agente `diretor-ecossistema` decide qual usar.

Para as **camadas 2 e 3** (texto cinÃ©tico e ilustraÃ§Ã£o de tÃ³pico) que o PixFlow **nÃ£o** faz, o ecossistema
usa os [**remotion-templates**](https://github.com/inematds/remotion-templates) â€” par complementar perfeito
(mesmo motor Remotion no pipeline): o PixFlow entrega o fundo cinema; os templates desenham texto/dados por
cima. Quem costura os dois Ã© o [`videoprodutor`](https://github.com/inematds/skill-videoprodutor).
ComparaÃ§Ã£o em [`docs/research/04-ecossistema.md`](docs/research/04-ecossistema.md); padrÃ£o de interoperaÃ§Ã£o em
[`docs/padroes/01-padrao-geral.md`](docs/padroes/01-padrao-geral.md).

## Status

MVP funcional ponta a ponta. Backlog: transiÃ§Ãµes GLSL (glitch/whip/zoom-blur), partÃ­culas, light leaks
em overlay, LUT `.cube`, beat-sync, segmentaÃ§Ã£o SAM2, export OTIO.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe