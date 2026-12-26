# ClinSi — versão local (arquivo único)

## Publicar no GitHub sem criar pastas

1. Crie um repositório novo chamado `ClinSi`.
2. Envie **os dois arquivos que estão na raiz deste ZIP**: `index.html` e `README.md`.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde a publicação e abra `https://SEU-USUARIO.github.io/ClinSi/` (substitua SEU-USUARIO pelo seu nome de usuário do GitHub).

Não é necessário criar pastas, instalar Node.js, React ou configurar banco externo.

## Armazenamento local

Os cadastros, fotos, documentos, assinaturas e evoluções são guardados no IndexedDB do navegador/dispositivo. Use a opção **Exportar backup** na tela inicial e guarde o arquivo JSON em local seguro. Para recuperar, use **Importar**.

**Importante:** os dados não sincronizam entre iPhone, iPad e computador. Limpar os dados do site/navegador pode apagá-los. Faça backups frequentes. Esta versão é para testes com dados fictícios; antes de usar dados reais de clientes, é necessária avaliação de segurança, privacidade e conformidade com a LGPD.
