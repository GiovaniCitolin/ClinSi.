# ClinSi — versão local 1.6

## Publicar sem criar pastas no GitHub

1. Descompacte este ZIP.
2. Envie `index.html` e `README.md` diretamente para a raiz do repositório.
3. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`.
4. Salve e aguarde o GitHub Pages publicar.

## Correções desta versão

- Corrigido o erro `Can't find variable: titulo` ao salvar documento.
- O PDF é exibido na própria tela e a assinatura é desenhada diretamente sobre a página com o dedo ou mouse.
- Permite selecionar a página do PDF; ao mudar de página, desenhe novamente a assinatura.
- A assinatura é incorporada na posição exata desenhada no documento.
- A biblioteca de PDF agora testa a gravação durante a leitura; se houver incompatibilidade, tenta uma rota de compatibilidade por renderização.
- Mantém uma cópia original separada do PDF assinado.
- Atualizado o cabeçalho com o logotipo horizontal ClinSi — Estética Avançada, em tamanho adequado para celular e tablet.

## Observações

O recurso de PDF utiliza bibliotecas carregadas por CDN, portanto precisa de conexão com a internet ao abrir/assinar PDFs. O método alternativo de compatibilidade pode rasterizar páginas: nesses casos, o PDF assinado pode perder texto selecionável, formulários e camadas. O PDF original permanece disponível separadamente.

A assinatura inserida é uma representação visual de assinatura eletrônica, não uma assinatura digital certificada ICP-Brasil. Os dados do ClinSi continuam armazenados localmente no navegador; faça backups regulares e teste com dados fictícios antes de usar informações reais de clientes.
