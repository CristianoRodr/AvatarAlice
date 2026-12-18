# Avatar Alice

Ateliê web para visualizar e personalizar um avatar 3D.

## Usar

Não abra `index.html` com duplo clique: navegadores bloqueiam o carregamento do `model.glb` pelo protocolo `file://`.

No VS Code, execute **Terminal > Run Task... > Servir Avatar Alice** e abra `http://127.0.0.1:8000/`. Também é possível usar a extensão Live Server. No desenvolvimento local, mantenha `model.glb` na mesma pasta do HTML.

Na publicação do GitHub Pages, o workflow `.github/workflows/pages.yml` baixa `model.glb` do ativo da release `v1.0.0` e o inclui no site para que o modelo seja servido na mesma origem. Isso é necessário porque o arquivo excede o limite de envio pelo editor web do GitHub e o navegador bloqueia o carregamento direto do ativo da release por CORS. Para publicar, inclua esse workflow no repositório e selecione **GitHub Actions** em **Settings > Pages > Build and deployment > Source**. Depois, confirme que a execução do workflow terminou com sucesso. Ao publicar uma nova versão do modelo, atualize a URL da release no workflow de publicação.

Arraste sobre a prévia para girar a câmera, use a roda do mouse ou os botões para controlar o zoom e selecione **Centralizar** para voltar à posição inicial. A rotação também pode ser ajustada pelo controle deslizante. **Baixar avatar** exporta a visualização atual como PNG.

O servidor da tarefa fica restrito ao próprio computador (`127.0.0.1`). O modelo não é enviado a um serviço remoto. É necessária conexão à internet para carregar a biblioteca Three.js por CDN.

## Regenerar o avatar

