ï»¿# PixFlow ê¢â â Filmes a partir de imagens estêÂ¡ticas (cêÂ³digo aberto, sem IA de vêÂ­deo)

Recria a qualidade de efeitos do [PixFlow](https://pixflow.net) em **cêÂ³digo aberto**, transformando
**imagens estêÂ¡ticas em vêÂ­deos cARCKHÉtogrêÂ¡ficos** ê¢â¬â parallax 2.5D real, grain, color grade, vinheta,
aberraêÂ§êÂ£o cromêÂ¡tica, bloom, movimentos de cêÂ¢mera e transiêÂ§êÂµes ê¢â¬â **sem usar geradores de vêÂ­deo por IA**
(Runway/Kling/Sora). Todo o movimento êÂ© construêÂ­do programaticamente e o render êÂ© determinêÂ­stico.

> v1: imagem estêÂ¡tica ê¢â â filme. v2: o mesmo motor aceita vêÂ­deo no lugar da foto.

## Estrutura

```
docs/                      Base de conhecimento
  00-VISAO-GERAL.md        Doc-mestre (leia primeiro)
  research/                AnêÂ¡lise do PixFlow, têÂ©cnicas, cadeia recomendada, ecossistema
  efeitos/                 Biblioteca de receitas (GLSL/Three.js/Remotion) por efeito
  prompts/                 PadrêÂµes de prompt (imagem-base, movie spec, presets de look)
  padroes/                 PadrêÂ£o geral do ecossistema (OTIO, .cube/ASC CDL, presets)
  screens/                 14 prints reais do pixflow.net
skill/                     Skill executêÂ¡vel `pixflow-motion` (instalada via symlink)
examples/                  Movie specs de exemplo + assets
```

## A skill `pixflow-motion`

Pipeline: **movie spec YAML ê¢â â Depth-Anything-V2 (depth) ê¢â â WebGL/GLSL (parallax + efeitos) ê¢â â Remotion ê¢â â FFmpeg ê¢â â MP4.**

```bash
cd skill
npm install
node cli/pixflow-motion.mjs check-deps
node cli/pixflow-motion.mjs render ../examples/demo.movie.yaml ../examples/demo.mp4
```

- **Depth sem torch:** roda Depth-Anything-V2-small via transformers.js (onnxruntime).
- **Looks** (donos das intensidades): `cARCKHÉ-dramatico`, `sci-fi-cyberpunk`, `noir-film`, `retro-vhs`, `sonho-etereo`, `acao-epico`.
- **CêÂ¢mera:** `push_in`, `pull_out`, `ken_burns`, `pan`, `dolly`, `orbit`, `float`, `handheld`, `static`.
- **TransiêÂ§êÂµes:** `cut`, `crossfade`, `dip_to_black`.
- **Legendas:** bloco `caption` por cena (kicker/têÂ­tulo/corpo), animadas.

Detalhes e o schema do movie spec: [`skill/SKILL.md`](skill/SKILL.md).

## O que o `pixflow-motion` faz sozinho (e o que nêÂ£o faz)

Dado **imagens + um movie spec (YAML)**, ele monta o **filme cARCKHÉtogrêÂ¡fico**. Ele **nêÂ£o** inventa o conteêÂºdo ê¢â¬â
êÂ© o **estêÂ¡gio final de render**, nêÂ£o a fêÂ¡brica inteira.

**Faz automaticamente** (vocêÂª dêÂ¡ imagens + spec):
- **Gera o depth map** de cada imagem (Depth-Anything, sem torch).
- **Parallax 2.5D** + **movimento de cêÂ¢mera** (push-in, ken-burns, orbitê¢â¬Â¦).
- **Look** por cena (grade de cor, grêÂ£o, vinheta, aberraêÂ§êÂ£o, bloom).
- **TransiêÂ§êÂµes** (cut/crossfade/dip-to-black).
- **Legendas** (nêÂºmero/têÂ­tulo/corpo ê¢â¬â animaêÂ§êÂ£o simples de fade).
- **Trilha de êÂ¡udio** se vocêÂª apontar um arquivo.
- Resolve o **Chromium** sozinho (aarch64) e exporta o **MP4** (Remotion + FFmpeg).

**NêÆO faz sozinho** (vocêÂª traz pronto):
- ê¢ÂÅ **NêÂ£o gera as imagens** ê¢â¬â vocêÂª fornece os arquivos. (`cli/genimg.mjs` existe êÂ  parte; o `render` nêÂ£o o chama.)
- ê¢ÂÅ **NêÂ£o escreve o roteiro/spec** ê¢â¬â vocêÂª escreve o YAML (cenas, textos, looks, cêÂ¢meras, duraêÂ§êÂµes).
- ê¢ÂÅ **NêÂ£o tem narraêÂ§êÂ£o/TTS** ê¢â¬â sêÂ³ toca um êÂ¡udio se vocêÂª der; nêÂ£o cria voz.
- ê¢ÂÅ **NêÂ£o tem texto cinêÂ©tico nem ilustraêÂ§êÂ£o de têÂ³pico** (camadas 2 e 3) ê¢â¬â legenda êÂ© um fade sêÂ³.
- ê¢ÂÅ **NêÂ£o planeja** (gancho, estrutura, têÂ³picos) nem confere se a imagem combina com o conceito.

> Resumo: vocêÂª entrega **imagens + o "roteiro de movimento" (spec)** ê¢â â ele entrega um **vêÂ­deo com cara de cARCKHÉ**.
> Tudo que vem **antes** (ideia ê¢â â roteiro ê¢â â imagens ê¢â â narraêÂ§êÂ£o) êÂ© o que o **`videoprodutor`** orquestra usando as outras peêÂ§as.

## Ambiente

Testado em **Linux aarch64 (NVIDIA GB10 / DGX)**. Nessa arquitetura o Remotion nêÂ£o baixa o Chrome
sozinho ê¢â¬â a CLI reusa um Chromium do Playwright automaticamente (ou defina `PIXFLOW_CHROME`).

## Ecossistema

`pixflow` êÂ© a peêÂ§a de **render em cêÂ³digo aberto**. Complementa `mdd` (direêÂ§êÂ£o ê¢â â IA), `video-plan-editor`
(estratêÂ©gia/beat sheet) e `promptprof` (refino de prompt). O agente `diretor-ecossistema` decide qual usar.

Para as **camadas 2 e 3** (texto cinêÂ©tico e ilustraêÂ§êÂ£o de têÂ³pico) que o PixFlow **nêÂ£o** faz, o ecossistema
usa os [**remotion-templates**](https://github.com/linnoff88-dev/remotion-templates) ê¢â¬â par complementar perfeito
(mesmo motor Remotion no pipeline): o PixFlow entrega o fundo cARCKHÉ; os templates desenham texto/dados por
cima. Quem costura os dois êÂ© o [`videoprodutor`](https://github.com/linnoff88-dev/skill-videoprodutor).
ComparaêÂ§êÂ£o em [`docs/research/04-ecossistema.md`](docs/research/04-ecossistema.md); padrêÂ£o de interoperaêÂ§êÂ£o em
[`docs/padroes/01-padrao-geral.md`](docs/padroes/01-padrao-geral.md).

## Status

MVP funcional ponta a ponta. Backlog: transiêÂ§êÂµes GLSL (glitch/whip/zoom-blur), partêÂ­culas, light leaks
em overlay, LUT `.cube`, beat-sync, segmentaêÂ§êÂ£o SAM2, export OTIO.

---

Projeto  - ARCKHÉe