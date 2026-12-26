# ClinSi — versão 1.7

## Correção de salvamento do PDF assinado

Corrigidos os nomes de duas propriedades no objeto de documento:
- `titulo` recebe o valor digitado em `title`.
- `conteudo` recebe o valor digitado em `content`.

O erro `Can't find variable: conteudo` impedia concluir o salvamento depois de desenhar a assinatura. A assinatura direta no PDF foi mantida.

## Publicação no GitHub Pages

1. Descompacte o ZIP.
2. Envie `index.html` e `README.md` para a raiz do repositório.
3. Em Settings → Pages, selecione Deploy from a branch, branch `main`, pasta `/ (root)`.
4. Faça commit e aguarde a publicação.

Não apague os dados do Safari. O armazenamento é local ao navegador. Teste primeiro com documentos fictícios e faça backup frequente.
