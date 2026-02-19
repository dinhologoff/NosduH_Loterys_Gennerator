# Guia de Instalação e Deployment

## 🚀 Instalação Local

### Opção 1: Com Python (Recomendado)

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/nlg-pwa.git
cd nlg-pwa

# Inicie o servidor
python -m http.server 8000

# Abra no navegador
# http://localhost:8000
```

### Opção 2: Com Node.js

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/nlg-pwa.git
cd nlg-pwa

# Instale dependências (opcional)
npm install

# Inicie o servidor
npm run serve

# Abra no navegador
# http://localhost:8000
```

### Opção 3: Com Live Server (VS Code)

1. Instale a extensão "Live Server" no VS Code
2. Clique com botão direito em `index.html`
3. Selecione "Open with Live Server"

## 📦 Deploy em Plataformas

### Vercel (Recomendado para PWA)

1. Faça push do código para GitHub
2. Acesse [vercel.com](https://vercel.com)
3. Clique em "New Project"
4. Selecione seu repositório
5. Clique em "Deploy"

**Configuração automática**: Vercel detecta automaticamente que é um site estático.

### Netlify

1. Faça push do código para GitHub
2. Acesse [netlify.com](https://netlify.com)
3. Clique em "New site from Git"
4. Selecione seu repositório
5. Clique em "Deploy site"

### GitHub Pages

1. Vá para Settings do seu repositório
2. Selecione "Pages" no menu lateral
3. Em "Source", escolha "Deploy from a branch"
4. Selecione "main" branch e "/ (root)" folder
5. Clique em "Save"

Seu site estará disponível em: `https://seu-usuario.github.io/nlg-pwa`

### Servidor Próprio (Linux/Ubuntu)

```bash
# Instale Nginx
sudo apt-get update
sudo apt-get install nginx

# Clone o repositório
cd /var/www
sudo git clone https://github.com/seu-usuario/nlg-pwa.git

# Configure Nginx
sudo nano /etc/nginx/sites-available/default
```

Adicione no arquivo de configuração:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    root /var/www/nlg-pwa;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
        add_header Cache-Control "public, max-age=3600";
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Suporte a PWA
    location ~* \.json$ {
        add_header Cache-Control "public, max-age=3600";
    }

    # Service Worker
    location = /sw.js {
        add_header Cache-Control "public, max-age=0, must-revalidate";
        add_header Service-Worker-Allowed "/";
    }
}
```

Reinicie o Nginx:

```bash
sudo systemctl restart nginx
```

## 🔒 HTTPS (Obrigatório para PWA)

Para que o PWA funcione completamente, **HTTPS é obrigatório**.

### Com Let's Encrypt (Grátis)

```bash
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d seu-dominio.com
```

### Com Cloudflare

1. Registre seu domínio no Cloudflare
2. Aponte os nameservers para Cloudflare
3. Ative SSL/TLS automático

## ✅ Verificação de PWA

Após deploy, verifique se o PWA está funcionando:

1. Abra o app no Chrome
2. Pressione F12 para abrir Developer Tools
3. Vá para "Application" → "Manifest"
4. Verifique se o manifest.json está carregado
5. Vá para "Service Workers"
6. Verifique se o sw.js está registrado

## 🐛 Troubleshooting

### Botão de instalação não aparece

- Certifique-se de que está usando HTTPS
- Verifique se o manifest.json está válido
- Abra o console (F12) e procure por erros

### Service Worker não registra

- Verifique se o arquivo `sw.js` existe
- Abra o console e procure por erros de CORS
- Certifique-se de que está usando HTTPS

### Ícones não aparecem

- Verifique se os arquivos estão em `/icons/`
- Confirme os caminhos no `manifest.json`
- Limpe o cache do navegador

## 📱 Testar em Dispositivos Reais

### Android

1. Abra o app no Chrome
2. Clique no menu (⋮)
3. Selecione "Instalar app"
4. Confirme

### iOS

1. Abra o app no Safari
2. Clique em Compartilhar
3. Selecione "Adicionar à Tela Inicial"
4. Nomeie e adicione

## 🔄 Atualizações

Quando você atualizar o código:

1. Faça commit e push para GitHub
2. A plataforma de deploy (Vercel, Netlify, etc.) atualizará automaticamente
3. O Service Worker atualizará na próxima visita do usuário

Para forçar atualização imediata, os usuários podem:
- Limpar cache do navegador
- Desinstalar e reinstalar o app

---

**Dúvidas?** Consulte a documentação do [MDN Web Docs - PWA](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
