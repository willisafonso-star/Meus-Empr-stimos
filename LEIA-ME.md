# Meus empréstimos (GitHub Pages)

App de controle de empréstimos: uma aba por empréstimo, com saldo devedor, parcelas restantes e vencimentos, mais uma aba "Geral" que soma tudo. Funciona no celular e no computador e pode ser instalado como app.

## Como usar no dia a dia

- **Pagar parcela:** abre uma janela já com o valor combinado e a data de hoje. Se você pagou outro valor (juros de atraso, desconto, antecipação), troque o valor antes de confirmar. O histórico guarda o valor pago e o combinado.
- **Alterar valor da parcela:** use o botão "Alterar" na linha da parcela, ou "Alterar valor da parcela" no fim da página. Você escolhe se vale só para aquela parcela ou para ela e todas as seguintes.
- **Saldo devedor:** é a soma das parcelas que faltam. Se o seu banco informar outro saldo (por exemplo, de quitação), preencha em Editar dados > Mais detalhes.
- **Backup:** o botão **Backup**, no topo, baixa um arquivo com todos os empréstimos, pagamentos e alterações de valor (ou copia o texto, se o download não funcionar). Para restaurar, abra o mesmo botão, escolha o arquivo ou cole o texto, confira o resumo e toque em **Importar agora**. Faça um backup de vez em quando e antes de trocar de celular ou limpar os dados do navegador.

## Arquivos

- `index.html`: o app inteiro
- `manifest.webmanifest`: nome e ícone do app instalado
- `sw.js`: deixa o app abrir mesmo sem internet
- `icons/`: ícones do Níquel (192, 512 e maskable)

## Publicar no GitHub Pages

1. Entre em github.com e crie um repositório novo (por exemplo `meus-emprestimos`). Pode ser público ou privado, mas o Pages gratuito exige público.
2. Na página do repositório, clique em **Add file > Upload files**.
3. Arraste para lá o **conteúdo** desta pasta (`index.html`, `manifest.webmanifest`, `sw.js` e a pasta `icons`), de modo que o `index.html` fique na raiz do repositório. Clique em **Commit changes**.
4. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Clique em **Save**.
5. Espere cerca de 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/meus-emprestimos/`.

## Instalar no celular

- **Android (Chrome):** abra o endereço, toque nos três pontos e em **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o endereço, toque em Compartilhar e em **Adicionar à Tela de Início**.

## Onde ficam os dados

Os dados ficam salvos **no navegador do aparelho** onde você usa o app. Isso significa:

- Celular e computador **não sincronizam** entre si.
- Limpar os dados do navegador ou desinstalar o app **apaga** os empréstimos.
- Use sempre o mesmo navegador no mesmo aparelho.

## Atualizar depois

Para mudar o app, substitua o `index.html` no repositório (Add file > Upload files, com o mesmo nome). Se o celular continuar mostrando a versão antiga, feche o app e abra de novo. Se ainda insistir, mude o número no texto `meus-emprestimos-v3` do `sw.js` (por exemplo para `v4`).
