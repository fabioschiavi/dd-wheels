VÍDEOS DA SEÇÃO "IM DETAIL" (vídeo que anda com o scroll)

Coloque os dois clipes NESTA pasta (clips/, ao lado do index.html), com estes nomes exatos:

  dd-wheels-a.mp4   -> o clipe da órbita (roda BBS, feito do bbs-detail.jpg)
  dd-wheels-b.mp4   -> o clipe do push-in (roda RH, feito do rh-detail.jpg)

Estrutura final do repositório:
  index.html
  img/...
  clips/dd-wheels-a.mp4
  clips/dd-wheels-b.mp4

Sem os vídeos a página funciona: cada cena mostra a foto, que dá zoom e gira com o scroll.
Se só um dos dois existir, só essa cena vira vídeo.

Dica pra o scrub ficar liso e leve no celular (720p, keyframe a cada 6 quadros, sem áudio):
  ffmpeg -i entrada.mp4 -an -vf scale=1280:-2 -c:v libx264 -crf 24 -preset slow -g 6 -keyint_min 6 -pix_fmt yuv420p -movflags +faststart dd-wheels-a.mp4
(repita trocando o nome pro dd-wheels-b.mp4)

Os nomes são minúsculos e com hífen. No GitHub Pages maiúscula/minúscula faz diferença.
