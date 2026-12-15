# Avatar Alice

Ateliê web para visualizar e personalizar um avatar 3D.

## Usar

Não abra `index.html` com duplo clique: navegadores bloqueiam o carregamento do `model.glb` pelo protocolo `file://`.

No VS Code, execute **Terminal > Run Task... > Servir Avatar Alice** e abra `http://127.0.0.1:8000/`. Também é possível usar a extensão Live Server. No desenvolvimento local, mantenha `model.glb` na mesma pasta do HTML.

Na versão publicada no GitHub Pages, o modelo é carregado do ativo `model.glb` da release `v1.0.0`, pois o arquivo excede o limite de envio pelo editor web do GitHub. Ao publicar uma nova versão do modelo, atualize também a URL da release em `index.html`.

Arraste sobre a prévia para girar a câmera, use a roda do mouse ou os botões para controlar o zoom e selecione **Centralizar** para voltar à posição inicial. A rotação também pode ser ajustada pelo controle deslizante. **Baixar avatar** exporta a visualização atual como PNG.

O servidor da tarefa fica restrito ao próprio computador (`127.0.0.1`). O modelo não é enviado a um serviço remoto. É necessária conexão à internet para carregar a biblioteca Three.js por CDN.

## Regenerar o avatar

