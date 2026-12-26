# ClinSi — versão local 1.4

## Publicar no GitHub sem criar pastas

1. Descompacte este ZIP.
2. Envie `index.html` e `README.md` diretamente para a raiz do repositório GitHub.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione `main` e `/ (root)` e salve.
6. Aguarde a publicação do GitHub Pages.

## Melhorias no PDF

- Tenta primeiro processar o PDF mantendo o conteúdo original.
- Se a biblioteca de edição não conseguir ler a estrutura do arquivo, usa PDF.js para renderizar as páginas e recriar um PDF visualmente equivalente antes de inserir a assinatura.
- Permite selecionar a página e a posição da assinatura (superior, central ou inferior; esquerda, centro ou direita).
- Guarda o PDF original e disponibiliza seu download separadamente do PDF assinado.
- Mostra mensagens de erro mais específicas.

**Atenção sobre a alternativa de compatibilidade:** quando for necessário recriar o PDF a partir das páginas renderizadas, o PDF assinado passa a ser uma versão visual (rasterizada). O texto pode deixar de ser selecionável/pesquisável e formulários/camadas podem não ser preservados. O PDF original continua guardado separadamente. PDFs com senha ainda precisam ser abertos/desprotegidos de forma autorizada antes da assinatura.

## Armazenamento local e privacidade

Os dados são guardados no IndexedDB do navegador/dispositivo. Não há sincronização automática. Faça backups frequentes na página inicial. Limpar dados do site pode apagar cadastros e anexos. Use dados fictícios durante testes; antes de usar dados reais, faça avaliação de segurança, privacidade e conformidade com a LGPD.
