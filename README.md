# ClinSi — versão local 1.2

## Publicação sem criar pastas no GitHub

1. Crie um repositório novo chamado `ClinSi` (ou use o repositório atual).
2. Envie os arquivos `index.html` e `README.md` diretamente para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`. Salve.
6. Aguarde a publicação. O endereço normalmente será `https://SEU-USUARIO.github.io/ClinSi/`.

## Alterações desta versão

- CPF aceita apenas números e exige exatamente 11 dígitos para salvar o cadastro.
- Fotos: removido o atributo que forçava a câmera. Em dispositivos compatíveis, o seletor do sistema oferece galeria/arquivos e câmera.
- Nova aba **Medicações e materiais**, com categoria, nome, quantidade, unidade, data de utilização e observações/lote.
- Mantido o armazenamento local no navegador (IndexedDB), além de exportar e importar backup.

## Atenção

Os dados ficam no navegador e dispositivo usados; não há sincronização automática. Faça backups frequentes. Limpar os dados do navegador pode apagar os registros. Use dados fictícios durante os testes. Antes de inserir dados reais de clientes, é necessária avaliação de segurança, privacidade e conformidade com a LGPD.
