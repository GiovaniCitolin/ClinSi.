# ClinSi — Gestão de Biomedicina Estética

Versão local em arquivo único, com identidade visual atualizada pelo logotipo enviado.

## Publicar no GitHub sem criar pastas

1. Crie um repositório novo chamado `ClinSi` (ou atualize o repositório atual).
2. Descompacte este ZIP.
3. Envie `index.html` e `README.md` diretamente para a raiz do repositório.
4. Abra **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**.
6. Escolha `main` e `/ (root)`, depois salve.
7. Aguarde a publicação. O endereço será parecido com `https://SEU-USUARIO.github.io/ClinSi/`.

Não precisa criar pastas, instalar Node.js/React ou configurar banco de dados.

## Alterações desta versão

- Logotipo ClinSi atualizado.
- Edição e exclusão de fotos, documentos, evoluções, medicações e materiais.
- CPF aceita somente números e exige 11 dígitos para salvar o cadastro.
- Ajuste de espaçamento entre campos de dados pessoais.
- Botão **Meus documentos** na página inicial para guardar documentos próprios da clínica, com opção de abrir/baixar, renomear e excluir.
- PDF de cliente: visualização dentro da aba Documentos; desenhe a assinatura no quadro e toque em **Assinar PDF e salvar**. A assinatura é incorporada na parte inferior da última página e o PDF assinado fica salvo no cadastro.
- Backup agora inclui cadastros e documentos da clínica; a importação também aceita backups antigos que continham apenas clientes.

## Assinatura em PDF

A assinatura em PDF utiliza a biblioteca PDF-Lib carregada de uma CDN, portanto o dispositivo precisa estar conectado à internet quando for assinar. O posicionamento automático é na parte inferior da última página. Confira o PDF resultante antes de utilizá-lo formalmente. A assinatura desenhada é uma assinatura eletrônica simples, não uma assinatura digital ICP-Brasil.

## Armazenamento e privacidade

Os dados ficam no IndexedDB do navegador/dispositivo utilizado. Não há sincronização automática entre iPhone, iPad ou computador. Faça backups regulares; limpar os dados do navegador pode apagar os registros. Esta versão é para testes com dados fictícios. Antes de inserir dados reais de clientes, faça avaliação de segurança, privacidade e conformidade com a LGPD.
