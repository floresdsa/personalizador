# Personalizador 3D - DSA Engenharia

Ferramenta web (um único `index.html`, Three.js r160 + Fabric 5.3) para personalizar produtos em 3D (camiseta, moletom, boné, caneca, ecobag, mochila, porta-copos, .glb importado).

## Como falar com o usuário
- Português, curto e direto. Odeia texto longo.
- Pronome neutro (eles/elus) ao se referir à pessoa.
- Não colocar ID de modelo de IA em commits ou arquivos.

## Arquivos
- `index.html`: o app inteiro (HTML+CSS+JS). Versão no `<span class="ver">vNN</span>`; subir 1 a cada entrega.
- `models/*.js`: modelos 3D embutidos.
- `config.json`: login Microsoft (clientId/tenantId do app no Entra, site SharePoint `Personalizador3D`, pasta `Personalizador 3D`).
- `manifest.webmanifest`, `icon-*.png`: PWA.

## Publicar (sempre nos 3 lugares)
1. GitHub: commit + push direto na branch principal deste repo (GitHub Pages: https://floresdsa.github.io/personalizador/).
2. OneDrive: substituir `personalizador.html` (mesmo conteúdo do index.html) na pasta "Personalizador 3D" do OneDrive do usuário (ferramenta Microsoft 365 sharepoint_upload_file, conflictBehavior replace; achar a pasta com sharepoint_folder_search).
3. Artifact do Claude: https://claude.ai/artifact/AGKgedL6m824DieUWpWdwn (publicar com esse `url`).

## Funcionalidades principais (até v44)
- Login Microsoft 365 (MSAL 3.30 + Graph). Salvar Público = SharePoint `Personalizador 3D/Equipe`; Privado = OneDrive `Personalizador 3D/Privados`; sem login = localStorage `dsa-projetos`. GLB importado vai junto (`{id}.glb`), miniatura `{id}.png`.
- Menu lateral com seções recolhíveis (estado em localStorage `dsa-grp`): Vestuário, Brindes, Outros modelos (importar .glb), Projetos.
- Projetos: Biblioteca (modal com abas), Rascunhos (autosave local `dsa-rascunhos`, tudo que não foi salvo), Salvos (privados + navegador), Públicos (equipe), Excluídos 24 h (só projetos/rascunhos, IndexedDB `dsa-lixeira`; artes apagadas NÃO vão para a lixeira, usa desfazer).
- Exportar abre modal próprio (botão do topo). Botão de abrir painel é o mais à direita.
- Vídeo cinematográfico: escolhe tema claro/escuro antes, preview antes de baixar, trava a interface inteira durante a gravação, giro lento nas costas.
- Tema claro: logo positivo, Ocre Bronze + azul escuro + azul. Tema escuro: logo negativo, amarelo energia + branco.
- Camiseta/moletom: `remapWrap` refaz o UV para a estampa contornar a peça; no moletom os cordões do capuz são detectados e ficam sem estampa.

## Testes
Playwright com Chromium pré-instalado (`require('playwright')`, args `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`). Servir o html por rota fake e expor funções internas trocando `window.__ready=true` por `window.__ready=true;window.__T={...}` antes de carregar.
