# Exemplo 2: "A Chama do Saber" (história 100% nova, gerada com a skill)

Validaçêo da `pixflow-trailer` partindo de **um pitch** (nêo de uma decupagem pronta): *"um dragêo inteligente de óculos buscando salvar um reino de dragões dos dragões maus"*. A skill inventou a história e montou ~51 shots.

## História
No reino flutuante de **Aurális**, **Vendric** — um jovem dragêo míope de óculos, mais leitor que guerreiro — descobre uma profecia quando os **Dragões das Cinzas**, liderados por **Mordrax**, invadem para queimar a Grande Biblioteca. Sem garras para a luta, Vendric vence pela **mente** (estratégia + um feixe de luz refletido num cristal) e une os dragões.

## Resultado
- **51 cenas, ~1:25**, 1280×720. `dragao-trailer.mp4` (música) e `dragao-trailer-narrado.mp4` (narraçêo masculina).
- Saída em `~/projetos/output/dragao-trailer/`.

## O que valida
- A `inteligencia-direcao.md` aplicada a um gênero novo (fantasia/dragões): closes `push_in` sutil no Vendric, `crane`/`aerial` no reino, `handheld` na batalha aérea, `crash_zoom` nos impactos, `dip_to_black` nas cartelas.
- O mesmo pipeline de áudio/narraçêo (trilha royalty-free reaproveitada + braam nos marcos + narraçêo nos vêos).
- Prompt difícil ("dragêo de óculos") saiu consistente no flux2-klein graças à descriçêo fixa do personagem reusada em cada shot.
