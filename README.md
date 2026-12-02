# Gerador de assinaturas de e-mail | A Floresta

Site público onde qualquer pessoa do coletivo gera a própria assinatura de e-mail animada,
mais uma área de administração (com senha) para atualizar as marcas da animação.

| O quê | Endereço |
|---|---|
| Gerador público | `https://SEU-SITE.vercel.app/` |
| Administração | `https://SEU-SITE.vercel.app/admin` |
| GIF oficial (fixo, usado em todas as assinaturas) | `https://SEU-SITE.vercel.app/assinatura.gif` |

> Troque `SEU-SITE` pelo nome que a Vercel der ao projeto.

---

## Como funciona o GIF oficial

Todas as assinaturas apontam para o mesmo endereço: **`/assinatura.gif`**. Ele nunca muda.

- Quando alguém publica um GIF novo na área de administração, o arquivo vai para o
  **Vercel Blob** e o endereço `/assinatura.gif` passa a entregar o GIF novo.
  As assinaturas que já estão instaladas mudam sozinhas, em até uns 5 minutos.
  O Gmail guarda cópias das imagens e pode demorar um pouco mais.
- Se nada foi publicado ainda, ou se o Blob não estiver conectado, o endereço entrega o arquivo
  `public/gif/assinatura-padrao.gif` (a Versão 1 aprovada).

---

## Trocar a senha do admin

A senha fica numa **variável de ambiente** da Vercel chamada `ADMIN_SENHA`. Ela não fica no código.

1. Entre em <https://vercel.com> e abra o projeto.
2. Clique em **Settings** (menu do topo) › **Environment Variables** (menu da esquerda).
3. Encontre `ADMIN_SENHA`, clique nos três pontinhos **⋯** à direita e depois em **Edit**.
4. Digite a nova senha e clique em **Save**.
5. Para valer, publique de novo: menu **Deployments**, clique nos **⋯** do primeiro da lista,
   depois em **Redeploy** e confirme com **Redeploy**.

---

## Trocar a URL do GIF

Normalmente **não é preciso**: o endereço `/assinatura.gif` é fixo e sempre entrega o último GIF
publicado. Se mesmo assim quiser usar outro endereço (por exemplo, um GIF hospedado em outro lugar):

1. No GitHub, abra o arquivo `public/js/config.js`.
2. Clique no lápis ✏️ (**Edit this file**) no canto superior direito do arquivo.
3. Troque a linha `GIF_URL: ""` por `GIF_URL: "https://endereco-completo/do-arquivo.gif"`.
   A URL precisa ser pública e começar com `https://`.
4. Clique em **Commit changes...** e confirme em **Commit changes**. A Vercel publica sozinha em cerca de 1 minuto.

Só as assinaturas geradas **depois** da troca usam o novo endereço. Quem já instalou continua
com `/assinatura.gif`. Para voltar ao normal, deixe `GIF_URL: ""`.

---

## Atualizar a animação (marcas)

1. Abra `https://SEU-SITE.vercel.app/admin` e entre com a senha.
2. Adicione logos (PNG ou SVG, de preferência a versão branca e com fundo transparente), arraste para
   reordenar, ajuste o tamanho ou remova.
3. Confira a prévia animada e clique em **Gerar GIF**.
4. Clique em **Publicar como GIF oficial**. Também dá para clicar em **Baixar GIF** e guardar uma cópia.

### Se a publicação automática falhar: subir o GIF manualmente

1. No admin, clique em **Baixar GIF**.
2. No GitHub, abra a pasta `public/gif`, clique em **Add file** › **Upload files**.
3. Renomeie antes o arquivo baixado para `assinatura-padrao.gif` e arraste para a página.
4. Clique em **Commit changes**.
5. Atenção: se já existir um GIF publicado no Blob, ele tem prioridade. Nesse caso, apague-o no
   painel da Vercel: **Storage** › seu Blob › **Browser**, marque `assinatura/floresta.gif` e clique em **Delete**.

---

## Publicar atualizações do site (código)

O site é publicado automaticamente pela Vercel a cada mudança no GitHub.

- **Editar um arquivo**: abra o arquivo no GitHub › lápis ✏️ › edite › **Commit changes**.
- **Substituir ou adicionar arquivos**: abra a pasta no GitHub › **Add file** › **Upload files** ›
  arraste os arquivos › **Commit changes**.
- Acompanhe em <https://vercel.com> › projeto › **Deployments**. Quando aparecer **Ready**, está no ar.

---

## Regras da animação (Versão 1 aprovada)

- Canvas 278 × 110 px, fundo `#14261F`. A Floresta fixa, com até 116 px de largura e topo em y=12.
- Faixa das marcas com centro em y=71. Tamanhos de referência: Museu Vassouras 80×54,
  Matizar Filmes 124×44, República.org 130×24, MaisProgresso.org 100×46.
- Uma marca por vez: entra pela esquerda, para no centro por 3000 ms e sai pela direita. A faixa fica
  vazia por 400 ms. Velocidade constante de 300 px/s, com quadros de 40 ms. Loop infinito.
- Cada marca a mais acrescenta cerca de 4,6 s ao ciclo. A velocidade nunca aumenta.
- O primeiro quadro é a primeira marca parada no centro (é o que o Outlook 2007–2016 mostra).

## Limites de texto da assinatura

A coluna de texto tem 270 px, sendo 230 px úteis depois do espaçamento.

- **Nome** (21 px, negrito): cabe em uma linha até cerca de **17 caracteres** (ex.: "Victor Ribeiro").
  Com até uns 34 caracteres ele quebra em duas linhas e ainda cabe na altura de 110 px.
- **Cargo** (13 px): cabe em uma linha até cerca de **30 caracteres**.
- A página avisa quando o texto pode quebrar linha e quando passa da altura de 110 px.

## Estrutura

```
public/
  index.html            gerador público
  admin.html            área de administração
  js/config.js          configuração central (URL do GIF)
  js/assinatura.js      monta o HTML da assinatura
  js/animacao.js        motor da animação (prévia e GIF)
  js/gif-encoder.js     codificador de GIF
  logos/                logos originais + marcas.json (lista padrão)
  gif/assinatura-padrao.gif   GIF usado enquanto nada for publicado pelo admin
api/
  login.js  publicar.js  marcas.js  gif.js  _comum.js
vercel.json             rotas (/assinatura.gif -> /api/gif) e pasta pública
package.json            dependência @vercel/blob
```
