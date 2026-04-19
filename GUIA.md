# 🛍️ FABENI KIDS — GUIA COMPLETO DO SITE

## 📁 Arquivos Entregues

| Arquivo | Função |
|---------|--------|
| `index.html` | Site completo (página principal) |
| `sw.js` | Service Worker (PWA/offline) |
| `manifest.json` | Configurações do App instalável |
| `GUIA.md` | Este manual |

---

## 🚀 Como Publicar o Site (Hospedagem)

### Opção 1 — Hostinger (Recomendado, ~R$ 10/mês)
1. Acesse hostinger.com.br
2. Compre um plano de hospedagem + domínio fabenikids.com.br
3. No painel, vá em "Gerenciador de Arquivos"
4. Faça upload dos 3 arquivos para a pasta `public_html`
5. Pronto! Site no ar!

### Opção 2 — Netlify (Grátis para começar)
1. Acesse netlify.com e crie uma conta grátis
2. Arraste os arquivos para a área de deploy
3. Você ganha um link gratuito (ex: fabenikids.netlify.app)
4. Depois pode conectar seu domínio próprio

### Opção 3 — Vercel (Grátis)
1. Acesse vercel.com
2. Faça deploy com os arquivos
3. Configure seu domínio personalizado

---

## ⚙️ Como Gerenciar Produtos (Painel Admin)

### Acesso ao Painel
1. No menu do site, clique em **"⚙️ Painel Admin"**
2. Digite a senha: **fabeni2025**
3. Gerencie seus produtos!

### Adicionar Novo Produto
1. Acesse o Painel Admin
2. Clique na aba **"➕ Novo Produto"**
3. Preencha os campos:
   - **Nome**: Ex: "Conjunto Floral Primavera"
   - **Emoji**: Escolha um emoji que represente o produto (👗 👖 🧥 🍼 etc.)
   - **Preço Atacado**: O preço de venda no atacado
   - **Preço Original** (opcional): Para mostrar desconto riscado
   - **Categoria**: Selecione a categoria correta
   - **Tamanhos**: Digite separado por vírgula (Ex: 1,2,4,6,8 ou RN,P,M,G)
   - **Pedido Mínimo**: Quantidade mínima por referência (padrão: 6)
   - **Descrição**: Descreva o produto com detalhes
4. Clique em **"💾 Salvar Produto"**

### Editar Produto Existente
1. Painel Admin → aba "📦 Produtos"
2. Clique em **"✏️ Editar"** no produto desejado
3. Faça as alterações
4. Salve

### Excluir Produto
1. Painel Admin → aba "📦 Produtos"
2. Clique em **"🗑️ Excluir"** e confirme

> ⚠️ **IMPORTANTE**: Os produtos ficam salvos no armazenamento do navegador (localStorage). 
> Para um site profissional com banco de dados real, entre em contato para uma versão com backend.

---

## 📱 Como Instalar como App (PWA)

### No Android (Chrome)
1. Abra o site no Chrome
2. Uma notificação aparecerá: "Instalar App Fabeni Kids"
3. Toque em "Instalar App"
4. O ícone aparecerá na tela inicial!

### No iPhone (Safari)
1. Abra o site no Safari
2. Toque em "Compartilhar" (ícone de seta)
3. Role e toque em "Adicionar à Tela de Início"
4. Confirme o nome e toque em "Adicionar"

### No PC (Chrome/Edge)
1. Abra o site no Chrome ou Edge
2. Clique no ícone de instalação na barra de endereço
3. Ou: Menu ⋮ → "Instalar Fabeni Kids"
4. O app abrirá como janela independente!

---

## 🔗 Redes Sociais — Configure os Links

No arquivo `index.html`, procure estas linhas e substitua os links:

```
Instagram:  href="https://instagram.com/fabenikids"
Facebook:   href="https://facebook.com/fabenikids"
TikTok:     href="https://tiktok.com/@fabenikids"
YouTube:    href="https://youtube.com/@fabenikids"
```

---

## 💬 WhatsApp — Personalize a Mensagem

Procure no arquivo por `wa.me/5583996641552` — há vários links.
Você pode personalizar a mensagem após `?text=`:

Exemplo:
```
https://wa.me/5583996641552?text=Olá! Vim pelo site e quero fazer um pedido.
```

---

## 🎨 Personalizar Cores

No início do `index.html`, na seção `:root { }`, você pode mudar as cores:

```css
--pink: #E91E8C;     /* Cor principal (rosa) */
--purple: #9B27AF;   /* Cor secundária (roxo) */
--yellow: #FFD600;   /* Destaque amarelo */
```

---

## 📊 SEO — Como aparecer no Google

O site já está otimizado com:
- ✅ Meta tags de título e descrição
- ✅ Open Graph (compartilhamento no Facebook/WhatsApp)
- ✅ Schema.org (dados estruturados para Google)
- ✅ URL canônica
- ✅ Meta robots index/follow
- ✅ Palavras-chave para atacado infantil

### Para turbinar o SEO:
1. Registre seu site no **Google Search Console** (search.google.com/search-console)
2. Crie uma conta no **Google Meu Negócio** (business.google.com)
3. Poste regularmente nas redes sociais com o link do site
4. Peça para clientes deixarem avaliações no Google

---

## 🔒 Segurança

- O site usa HTTPS quando hospedado em servidores modernos
- Formulários de cadastro/login são demonstrativos — integre a um backend real para produção
- Para checkout com pagamentos reais, integre Mercado Pago, PagSeguro ou Stripe

---

## 📞 Suporte Técnico

Para dúvidas sobre o site ou atualizações:
- Contrate um desenvolvedor local ou
- Acesse comunidades como Stack Overflow Brasil

---

## 🔄 Próximos Passos Recomendados

1. **Publicar o site** em um servidor (Hostinger recomendado)
2. **Registrar domínio** fabenikids.com.br
3. **Adicionar fotos reais** dos produtos (substituir os emojis)
4. **Integrar pagamento real** (Mercado Pago tem integração simples)
5. **Criar conta Google Meu Negócio**
6. **Ativar HTTPS** (gratuito com Let's Encrypt)

---

*Desenvolvido para Fabeni Kids | fabenikids@gmail.com | (83) 99664-1552*
