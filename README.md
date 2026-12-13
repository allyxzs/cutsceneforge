# 🎬 CutsceneForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/cutsceneforge/actions/workflows/ci.yml/badge.svg)

**Editor de cutscenes e cinemáticas para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. Monte a cena num **palco 16:9** com **fundos e atores pixel-art desenhados por código**, organize **diálogos, movimentos, câmera, fades, efeitos, sons e legendas** numa **linha do tempo** e assista no **player com caixa de diálogo estilo RPG** — com **estado determinístico**: o quadro em qualquer instante é calculado por uma função pura, então o seek é exato e reproduzível.

👉 **Use agora:** https://allyxzs.github.io/cutsceneforge/

![Demonstração: a cena de exemplo Abertura de Aurel em quatro instantes — legenda de abertura, diálogo da Lia, troca de fundo para a floresta e zoom de câmera](assets/demo.gif)

## Capturas

![Player do CutsceneForge com o palco, a caixa de diálogo da Lia, os controles de reprodução e a linha do tempo com uma pista por tipo de evento](assets/print-player.png)

![Editor com a linha do tempo de eventos, a régua de segundos e o playhead, acima dos cartões de atores e eventos](assets/print-editor.png)

![Galerias de fundos e sprites pixel-art, formulário de ator e lista de eventos da cena](assets/print-atores.png)

## Como usar

1. **Comece pelo exemplo** — a página abre com **“Abertura de Aurel”**, uma cena genérica de **20 segundos e 17 eventos** (exemplo para brincar sem medo, **não é cânone** de nenhum jogo): fade in, legenda, zoom de câmera, diálogo com typewriter, partículas, troca de fundo para a floresta e fade out no fim.
2. **Aperte o play ▶** — pause, arraste a **régua** para pular para qualquer instante, mude a **velocidade** (0,5×/1×/2×), ligue o **letterbox** cinematográfico e o **loop**. Clique na **caixa de diálogo** para completar/avançar a fala, como num RPG.
3. **Edite os atores** 🧑‍🎨 — nome, sprite (9 opções: Lia, companheiro, ancião, guarda, slime, coruja, árvore, cristal e porta), posição inicial em % do palco, escala e espelhamento. Clique nas miniaturas para escolher sprite e **fundo inicial** (7 fundos: céu da manhã, pôr do sol, floresta, templo, vila, noite estrelada e caverna).
4. **Edite os eventos** ⏱️ — crie, edite, duplique, reordene (↑↓) e exclua eventos na lista; clique num evento ou numa **barra da linha do tempo** para pular para aquele instante. A duração total é calculada automaticamente.
5. **Guarde e compartilhe** 💾 — a cena fica salva automaticamente no navegador; salve versões na **biblioteca**, **exporte/importe em JSON** validado ou copie o **snippet JS** com os dados da cena para colar no seu jogo.

## Tipos de evento

Cada evento tem **início (s)** e **duração (s)** na linha do tempo:

| Tipo | O que faz | Campos |
|---|---|---|
| 💬 Diálogo | Caixa estilo RPG com retrato, expressão e efeito typewriter proporcional ao tempo | ator, texto, expressão (neutra/feliz/surpresa/triste) |
| 🚶 Mover ator | Move o ator até um destino, interpolado com suavização | ator, para X/Y (%), suavização |
| 🎥 Câmera | Zoom e pan animados do palco | zoom (0,5–3×), pan X/Y (%), suavização |
| 🌑 Fade | Escurece/clareia a tela | direção (in = do preto, out = para o preto) |
| ✨ Efeito | Tremida, clarão ou partículas douradas | efeito, intensidade (0–2) |
| 🔔 Som (bip) | Bip WebAudio ao cruzar o início **durante o play** (nunca no seek) | frequência (50–2000 Hz) |
| ⏳ Espera | Pausa na ação (ocupa tempo na linha do tempo) | — |
| 📝 Legenda | Texto narrativo sobre o palco | texto |
| 🖼️ Trocar fundo | Troca o fundo do palco a partir do início do evento | novo fundo |

Suavizações de movimento e câmera: **linear**, **suave** (ease in-out), **entrada** (acelera) e **saída** (desacelera).

## Estado determinístico

O quadro em qualquer instante `t` é calculado por uma função pura (`stateAt(t)`): posição de cada ator (interpolada pelos eventos de mover — antes do primeiro mover vale a posição inicial, entre movers fica na última), câmera, alpha do fade, fundo atual, diálogo/legenda ativos com o texto visível do typewriter e efeitos ativos. Por isso **arrastar a régua mostra sempre o mesmo quadro** para o mesmo `t`, sem depender de animação acumulada.

API pública para usar/depurar no console: `window.CutsceneForge = { stateAt(t), getScene(), setScene(scene), loadPreset(), duration(), version: "1.0.0" }` (mais `exportJSON()`, `importJSON(texto)`, `seek(t)`, `play()`, `pause()`).

## Formato JSON

```json
{ "app": "cutsceneforge", "version": 1, "name": "Minha cena",
  "stage": { "background": "ceu" },
  "actors": [ { "id": "lia", "name": "Lia", "sprite": "lia", "x": 20, "y": 74, "scale": 1, "flip": false } ],
  "events": [ { "id": "e1", "type": "dialogo", "start": 2.5, "duration": 4,
                "actorId": "lia", "text": "Olá!", "expression": "feliz" } ] }
```

O import é **validado**: JSON de outro app, arquivo que não é JSON, evento com ator inexistente, tipo desconhecido ou tempos inválidos (início < 0, duração ≤ 0) são recusados **sem trocar a cena atual** — a mesma validação vale ao salvar pelo editor.

## Limites honestos

- **Palco 2D desenhado por código**: fundos e sprites pixel-art gerados na página, sem vídeo, sem imagens externas e sem editor de sprites — para arte própria, use o JSON como roteiro e desenhe no seu motor.
- **Som só como bips WebAudio** (uma nota por evento de som); sem trilha, voz ou arquivos de áudio.
- **Formato JSON próprio** do CutsceneForge (não é formato de Godot/Unity/RPG Maker); o snippet JS entrega os dados crus da cena.
- **Biblioteca e autosave só neste navegador** (localStorage) — exporte o JSON para guardar/compartilhar de verdade.
- A cena **“Abertura de Aurel” é um exemplo genérico, não-cânone**, feita só para demonstrar os recursos.

---

Feito com 💜 pela família Forge — arquivo único `index.html`, zero dependências.
