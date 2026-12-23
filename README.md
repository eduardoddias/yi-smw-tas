# Yoshi's Island inside Super Mario World (TAS / ACE)

- **Video / Vídeo:** https://www.youtube.com/watch?v=4_2ALFI8Fi4
- **Technical write-up / Documentação técnica:** https://claude.ai/artifact/CBo7TeS7eUk4EyFFwqXjDu

---

## English

This project started as a challenge from Noise de Gole and Parts Gym: run Yoshi's Island inside Super Mario World without swapping the cartridge.

Super Mario World runs unmodified. A sequence of button presses, played back frame by frame in an emulator, exploits a bug in the game to run arbitrary code (ACE). From there, the controllers send in a new program, the graphics, stage 1-1 and even the soundtrack of Yoshi's Island.

**How it works**
- ACE entry in Super Mario World, based on Masterjun's setup.
- A custom loader reads the controllers 12 times per frame (subframes), receiving 192 bytes per frame.
- Graphics, level and sound are extracted from the Yoshi's Island ROM and converted to run on SMW.
- The original Yoshi's Island uses the Super FX chip, which SMW lacks, so the physics and logic were rewritten in 65816 using the public disassembly as reference.

**How to play the movie**
1. Get lsnes rr2-β23 (bsnes v085 compatibility core).
2. Load the Super Mario World (USA) ROM.
3. Load `yi_ace05.lsmv` in read-only mode and unpause.

**Notes**
- Tested only in the lsnes emulator, not on a real SNES (it would need multitap and a replay device that follows 12 latches per frame).
- For fun and study only. Super Mario World and Yoshi's Island belong to Nintendo. The movie contains Yoshi's Island data: do not redistribute it.

**Credits**: Masterjun (SMW ACE setup) · brunovalads and contributors ([Yoshi's Island disassembly](https://github.com/brunovalads/yoshisisland-disassembly)) · Noise de Gole and Parts Gym (the challenge).

---

## Português (BR)

Este projeto nasceu de um desafio do Noise de Gole e do Parts Gym: fazer o Yoshi's Island rodar dentro do Super Mario World, sem trocar o cartucho.

O Super Mario World roda sem nenhuma modificação. Uma sequência de botões, executada frame a frame num emulador, explora uma falha do próprio jogo para executar código arbitrário (ACE). A partir daí, os controles enviam um programa novo, os gráficos, a fase 1-1 e até a trilha sonora do Yoshi's Island.

**Como funciona**
- Entrada por ACE no Super Mario World, a partir do setup do Masterjun.
- Um carregador próprio lê os controles 12 vezes por frame (subframes) e recebe 192 bytes por frame.
- Gráficos, fase e som são extraídos da ROM do Yoshi's Island e convertidos para rodar no SMW.
- O Yoshi's Island original usa o chip Super FX, que o SMW não tem. Por isso a física e a lógica foram reescritas em 65816, usando como base a desmontagem pública do jogo.

**Como assistir o movie**
1. Baixe o lsnes rr2-β23 (core bsnes v085, compatibility).
2. Carregue a ROM do Super Mario World (EUA).
3. Carregue o `yi_ace05.lsmv` em modo somente leitura e despause.

**Observações**
- Testado só no emulador lsnes, não em um SNES real (exigiria multitap e um replay device que acompanhe 12 leituras por frame).
- Feito por diversão e estudo. Super Mario World e Yoshi's Island são da Nintendo. O movie contém dados do Yoshi's Island: não redistribua.

**Créditos**: Masterjun (setup de ACE no SMW) · brunovalads e colaboradores ([desmontagem do Yoshi's Island](https://github.com/brunovalads/yoshisisland-disassembly)) · Noise de Gole e Parts Gym (o desafio).
