# ClinSi — versão 1.13 (compatibilidade iPad Air)

## Visualização de PDF
- Removida a dependência do visualizador PDF embutido em iframe do Safari.
- PDFs agora são renderizados dentro do ClinSi com PDF.js em um canvas, página por página.
- Adicionados controles Anterior/Próxima e indicador de páginas.
- A visualização adapta a largura à tela e redesenha ao mudar a orientação do iPad.
- Abertura de PDFs de clientes e de Meus documentos usa o mesmo visualizador.
- Imagens continuam abrindo no visualizador interno.
- Compartilhar/Salvar e Imprimir permanecem disponíveis.

## Atualização
Substitua apenas `index.html` na raiz do repositório GitHub e faça commit. Não apague os dados do Safari nem os dados locais do iPad. PDF.js e pdf-lib são carregados por CDN, portanto a conexão com a internet é necessária para abrir e assinar PDFs.

A sintaxe JavaScript foi verificada. A validação final deve ser feita no iPad Air.


Versão 1.14 — ícone da tela inicial: adicionados apple-touch-icon, ícones PWA 192/512 e manifest.webmanifest usando a logomarca ClinSi enviada. Para o ícone aparecer no iPad, publique os arquivos mantendo a pasta icons ao lado de index.html e remova/readicione o atalho à Tela de Início se o ícone antigo estiver em cache.


Versao 1.15: nomes novos dos arquivos de icone e do manifesto para evitar cache antigo do Safari/iOS. Substitua index.html, manifest-v115.webmanifest e a pasta icons no GitHub.
