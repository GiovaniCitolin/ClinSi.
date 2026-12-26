# ClinSi — versão 1.10

## Download e impressão de PDF

- Botão **Baixar / salvar PDF** usa o compartilhamento nativo do iOS quando disponível, permitindo escolher **Salvar em Arquivos** ou **Imprimir**.
- Botão **Compartilhar** abre as opções nativas de compartilhamento.
- Botão **Imprimir** abre o compartilhamento nativo do iPhone/iPad, onde se escolhe **Imprimir**; em navegadores compatíveis, tenta impressão direta.
- Em navegadores sem compartilhamento de arquivos, usa o download tradicional.
- O nome original do PDF é mantido (com sufixo -assinado quando definido pelo app).

## Publicação
Substitua o `index.html` na raiz do repositório GitHub e faça commit. Não crie pastas. Preserve os dados do Safari e faça backup antes de atualizar.

A sintaxe JavaScript foi verificada. O comportamento de download/compartilhamento/impressão depende dos recursos do navegador e deve ser testado no iPhone. No iOS, o fluxo de salvar usa a folha de compartilhamento; selecione **Salvar em Arquivos** para gravar no dispositivo, ou **Imprimir** para AirPrint.
