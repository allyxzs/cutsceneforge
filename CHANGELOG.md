# Changelog — CutsceneForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento semântico.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible`), para deixar claro qual controle está focado.

## [1.0.0]

Versão atual publicada. Recursos conforme descrito no `README.md`:

- Editor de cutscenes e cinemáticas para jogos, em arquivo único, zero dependências e pt-BR.
- Palco 16:9 com fundos e atores pixel-art desenhados por código.
- Linha do tempo com diálogos, movimentos, câmera, fades, efeitos, sons e legendas.
- Player com caixa de diálogo estilo RPG e estado determinístico: o quadro em qualquer instante é calculado por uma função pura, com seek exato e reproduzível.
- Edição de atores e eventos e opção de guardar e compartilhar a cena.
- Exemplo inicial “Abertura de Aurel”, com 20 segundos e 17 eventos (genérico, não é cânone de nenhum jogo).
