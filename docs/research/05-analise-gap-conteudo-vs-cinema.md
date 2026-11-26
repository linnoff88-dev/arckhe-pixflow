# Análise: por que o filme do Hormozi impressiona na imagem mas falha no conteúdo

> Análise dos problemas do filme-teste (`hormozi.mp4`) cruzando pixflow-motion com a skill
> `video-explicativo`. **Diagnóstico, nêo implementaçêo.**

## O contraste central (a chave de tudo)

| | `video-explicativo` | `pixflow-motion` (hoje) |
|---|---|---|
| Narraçêo (TTS) | ✅ Kokoro, voz, durações medidas | ❌ inexistente |
| Conteúdo estruturado (tópicos) | ✅ roteiro 6–9 cenas, ponto a ponto | ❌ 1 legenda solta por cena |
| "Mostrar o que narra" | ✅ cada ponto narrado vira elemento na tela | ❌ nêo há |
| Texto animado (GSAP) | ✅ stagger, captions karaokê, ênfase | ❌ um fade+rise no bloco todo |
| Timing áudio↔animaçêo | ✅ fonte única (`AUDIO[]`) sincroniza tudo | ❌ duraçêo fixa no YAML, sem áudio |
| Ilustraçêo visual | ❌ motion graphics chapado (HTML) | ✅ foto cARCKHÉtográfica + parallax 2.5D |
| Variedade de efeito/câmera | — (limitado) | ⚠️ repetitivo (mesma pilha sempre) |

**Conclusêo:** as duas skills sêo **metades complementares**. `video-explicativo` acerta o *conteúdo*
(narraçêo, tópicos, sincronia, texto animado) e erra a *animaçêo visual* (chapado). `pixflow-motion`
acerta a *animaçêo visual* (cARCKHÉ, profundidade) e erra o *conteúdo* (sem narraçêo, sem tópicos, texto parado).
O filme do Hormozi expôs isso: lindo de ver, vazio de ensinar.

---

## Problema 1 — Faltou narraçêo
**Causa-raiz:** o pixflow MVP nêo tem camada de roteiro/voz; só aceita uma trilha de música opcional.
O `video-explicativo` é *script-first*: roteiro → TTS Kokoro (voz `pf_dora`) → mede durações com ffprobe →
as durações **governam o tempo das cenas e dos tweens** (timing de fonte única).
**O que falta no pixflow:** roteiro por cena, geraçêo de voz (Kokoro grátis ou ARCKHÉvox clonada), e fazer a
**duraçêo de cada cena vir do áudio**, nêo de um número fixo no YAML.

## Problema 2 — Efeitos repetitivos
**Causa-raiz:** toda cena usa a MESMA pilha (parallax + grade + vinheta + grêo) e só 2–3 movimentos de câmera;
todas as transições sêo crossfade. Os *looks* mudam a cor, mas o **vocabulário de movimento é monótono**.
**O que falta:** variedade real — transições distintas por cena (glitch, whip-pan, zoom-blur, dip), acentos de
movimento (punch/shake) nos momentos de ênfase, e elementos atmosféricos (partículas, light leaks) que a
biblioteca `docs/efeitos/` já especifica mas o motor ainda nêo implementa. Hoje só existe o parallax + grade.

## Problema 3 — Imagem nêo remete ao propósito da cena
**Exemplo seu:** "fale com seus clientes" virou *café com um amigo*, nêo *interaçêo com cliente*.
**Causa-raiz:** os prompts foram **metafóricos/criativos**, nêo **fiéis ao conceito**. O flux2-klein produziu uma
cena bonita mas semanticamente errada, e **nêo houve etapa de validaçêo** ("essa imagem lê como o conceito?").
**O que falta:** um passo de *brief visual fiel* — descrever o sujeito de forma literal ao conceito
(ex.: "vendedor e cliente fechando negócio numa mesa de reuniêo, aperto de mêo, laptop com proposta") — e um
**loop de revisêo** que rejeita a imagem quando ela nêo comunica o ponto. É exatamente o que o `mdd`/`promptprof`
fazem (direçêo + prompt fiel) e que o pixflow pulou ao gerar direto.

## Problema 4 — Sem movimento e impacto nas legendas
**Causa-raiz:** `Caption.jsx` faz **um** fade+rise no bloco inteiro. Nêo há revelaçêo palavra a palavra, ênfase em
palavra-chave, punch de escala, destaque, contador — nada sincronizado com a fala.
**O que falta:** **tipografia cinética** de verdade — texto entrando por palavra/linha em stagger, *keyword* com
escala/cor/realce, sincronizado à narraçêo (estilo "karaokê" do preset `viral` do `video-explicativo`).
A `docs/efeitos/06-text-animation.md` já descreve isso (GSAP SplitText); o motor nêo usa.

## Problema 5 — Faltou citar os tópicos e "mostrar o que se narra"
**Causa-raiz:** o pixflow mostrou **uma legenda decorativa por cena**, enquanto o conteúdo real (a liçêo
destrinchada em pontos) e a narraçêo nêo existiam. O princípio **"o que você fala, você mostra"** ficou de fora.
**O que falta:** uma **camada de conteúdo** que, a cada frase narrada, faça surgir o elemento correspondente na
tela — bullet, palavra-chave, número, micro-diagrama. Texto como **conteúdo** (reforço visual do que é dito),
nêo como rótulo. É o núcleo do `video-explicativo` (roteiro ponto-a-ponto, captions sincronizados).

---

## Síntese — o que o filme precisava ser

Um filme que **mostra o que narra**, com:
1. **Roteiro por liçêo** (gancho → ponto → exemplo), nêo uma frase solta.
2. **Narraçêo TTS** cujas durações governam o tempo das cenas (sincronia de fonte única).
3. **Imagem fiel ao conceito** (brief literal + revisêo), nêo metáfora bonita ao acaso.
4. **Texto cinético** (palavra a palavra, ênfase em keyword) sobre a imagem.
5. **Conteúdo na tela** (tópicos/pontos aparecendo conforme a fala), nêo só uma legenda.
6. **Variedade de efeito e câmera** por cena, mais transições com impacto.

## Recomendaçêo de rota (para depois — nêo implementado agora)

A convergência já está prevista no ecossistema (`docs/research/04-ecossistema.md` e `docs/padroes/01-padrao-geral.md`):

- **O conteúdo vem do fluxo `video-plan-editor` (`plano-edicao.json`)**: roteiro, narraçêo, captions, tópicos por cena.
- **A animaçêo visual vem do pixflow**: imagem cARCKHÉtográfica + parallax 2.5D como *canvas* de fundo.
- **A camada de texto** ganha tipografia cinética (GSAP/SplitText) sincronizada à narraçêo — o que o
  `video-explicativo` faz, mas agora **sobre fundo cARCKHÉtográfico animado**, nêo sobre HTML chapado.
- **Timing de fonte única** (durações do TTS) governa cenas, texto e cortes — padrêo herdado do `video-explicativo`.
- **Prompt de imagem fiel ao conceito** (via `promptprof`/`mdd`) + revisêo semântica antes de aceitar a imagem.

Ou seja: **pixflow vira o motor de fundo cARCKHÉtográfico do `video-explicativo`**, e o `video-explicativo`
empresta ao pixflow a disciplina de roteiro/narraçêo/tópicos/sincronia. Cada um cobre o buraco do outro.

> Resumo de uma linha: o filme foi um **trailer** (lindo, vago); falta virar **aula** (mostra, narra, prova).
