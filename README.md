# Royal Barbearia — Página de Agendamento

Página estática de agendamento da Royal Barbearia. Ao tocar no card do
barbeiro, o cliente é encaminhado direto para o WhatsApp, já com a
mensagem de agendamento preenchida. O número não aparece na página.

## Estrutura

```text
index.html
assets/
  logo-royal.png
  jonas.jpg
README.md
```

## Como publicar

### 1. GitHub
1. Crie um repositório novo (pode ser público ou privado).
2. Envie o **conteúdo** desta pasta para a raiz do repositório
   (`index.html` precisa ficar na raiz, não dentro de outra pasta).
   Pelo site: **Add file → Upload files**, arraste os arquivos e a
   pasta `assets`, depois clique em **Commit changes**.

### 2. Vercel
1. Em vercel.com, clique em **Add New → Project** e importe o
   repositório do GitHub.
2. Não precisa configurar nada: é um site estático, sem comando de
   build. Se a Vercel perguntar o framework, deixe **Other**.
3. Clique em **Deploy**. A cada alteração enviada ao GitHub, a Vercel
   republica o site automaticamente.

## Como editar

- **Tamanho da logo:** no `index.html`, procure por `.logo` no CSS.
  O tamanho é controlado por `width: min(84vw, 400px)` — aumente ou
  diminua o `400px` para deixar a logo maior ou menor no computador.
  A altura acompanha sozinha, sem distorcer.
- **Trocar a logo ou a foto:** substitua os arquivos em `assets/`
  mantendo os mesmos nomes (`logo-royal.png` e `jonas.jpg`).
- **Mensagem do WhatsApp:** no `index.html`, procure por `wa.me`.
  O texto depois de `?text=` é a mensagem que já vem preenchida.
