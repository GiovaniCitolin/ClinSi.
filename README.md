# ClinSi — versão local 1.5

## Publicar sem criar pastas no GitHub
1. Descompacte o ZIP.
2. Envie `index.html` e `README.md` diretamente para a raiz do repositório.
3. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`.
4. Salve e aguarde o GitHub Pages publicar.

## Assinatura diretamente no PDF
- Ao selecionar um PDF, o ClinSi mostra a página dentro do aplicativo.
- O cliente desenha a assinatura com o dedo diretamente no ponto desejado da página; não precisa assinar em um quadro separado.
- É possível escolher a página antes de assinar.
- O botão de limpar remove a assinatura desenhada sobre a página.
- O ClinSi salva o PDF assinado e mantém o arquivo original separadamente.
- A edição usa PDF-Lib; PDFs com estruturas incompatíveis podem usar a conversão visual de compatibilidade (quando suportada). Nessa conversão, o texto pode deixar de ser selecionável e elementos interativos podem não ser preservados.

## Correção
- Corrigido erro JavaScript de variável `titulo` não definida ao salvar documento.

## Dados locais
Cadastros e arquivos ficam no IndexedDB do navegador/dispositivo. Não sincronizam automaticamente. Faça backup frequente. Não limpe os dados do Safari. Use dados fictícios durante testes; antes de guardar dados reais de clientes, avalie segurança, privacidade e LGPD.
