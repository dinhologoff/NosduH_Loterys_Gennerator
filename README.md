# 🎱 NLG v1.0 Beta - Nosduh Loteria's Generator PWA

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PWA](https://img.shields.io/badge/PWA-Ready-brightgreen.svg)](#-pwa-features)
[![Offline](https://img.shields.io/badge/Offline-Supported-blue.svg)](#-offline-support)

Um **Progressive Web App (PWA)** moderno para análise e geração de números para Mega-Sena com estatísticas avançadas, instalável como app nativo no seu celular ou computador.

## ✨ Principais Características

### 📊 Análise Estatística
- Análise de frequência de números (unidades, duplas, trios, quadras, quinas, senas)
- Filtros por período (últimos 10 anos, 5 anos, 3 anos, 1 ano, 6 meses, 3 meses, últimos 100/50/30/10 jogos)
- Visualização dos 30 números mais frequentes

### 🎲 Gerador de Números
- **Modo Aleatório**: Números completamente aleatórios
- **Modo Estatístico**: Baseado em frequência histórica
- **Modo Hot**: Números mais quentes (frequentes)
- **Modo Misto**: Combinação de estratégias
- **Modo Meus Números**: Baseado em seus números da sorte (até 15 números)

### 📈 Cálculo de Probabilidade
- Analise a probabilidade de seus números
- Veja quantas senas, quinas e quadras já foram sorteadas
- Baseado em períodos específicos

### 💾 Gerenciamento de Dados
- Importação de arquivos Excel (.xlsx, .xls) e texto (.csv, .txt)
- Exportação de dados em JSON para backup
- Armazenamento local seguro (localStorage)
- Limpeza de dados com um clique

### 📱 PWA Features
- ✅ **Instalável** - Instale como app nativo
- ✅ **Offline** - Funciona sem internet após instalação
- ✅ **Rápido** - Carregamento instantâneo
- ✅ **Responsivo** - Funciona em qualquer dispositivo
- ✅ **Splash Screen** - Animação de inicialização profissional
- ✅ **Ícones Personalizados** - Ícones para todos os tamanhos

## 🚀 Quick Start

### Instalação Local

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/nlg-pwa.git
cd nlg-pwa

# Inicie um servidor local (Python)
python -m http.server 8000

# Ou com Node.js
npm run serve

# Abra no navegador
# http://localhost:8000
```

### Instalação no Celular

#### 🤖 Android (Chrome)
1. Abra o app no Chrome
2. Clique no botão **"📥 Instalar App"** (canto superior direito)
3. Confirme a instalação
4. O app aparecerá na sua tela inicial

#### 🍎 iOS (Safari)
1. Abra o app no Safari
2. Toque em **Compartilhar**
3. Selecione **"Adicionar à Tela Inicial"**
4. Nomeie o app e toque em **"Adicionar"**

## 📖 Como Usar

### 1️⃣ Importar Dados
```
Importar → Selecione arquivo Excel/CSV → Confirme
```
O app suporta arquivos do site [asloterias.com.br](https://www.asloterias.com.br)

### 2️⃣ Análise Estatística
```
Análise → Escolha período → Selecione tipo (unidades, duplas, etc.) → Veja resultados
```

### 3️⃣ Gerar Números
```
Gerar → Escolha modo → Defina quantidade → Clique em GERAR
```

### 4️⃣ Calcular Probabilidade
```
Chance → Digite 6 números → Escolha período → CALCULAR
```

## 🏗️ Estrutura do Projeto

```
nlg-pwa/
├── index.html              # App principal (HTML5 + CSS + JavaScript)
├── manifest.json           # Configuração PWA
├── sw.js                   # Service Worker (offline)
├── icons/                  # Ícones do app
│   ├── icon-192.png       # Ícone 192x192
│   ├── icon-512.png       # Ícone 512x512
│   ├── icon-192-maskable.png
│   ├── icon-512-maskable.png
│   └── splash-screen.png  # Tela de inicialização
├── package.json           # Metadados do projeto
├── README.md              # Este arquivo
└── INSTALL.md             # Guia de instalação e deployment
```

## 🛠️ Tecnologia

| Tecnologia | Descrição |
|-----------|-----------|
| **HTML5** | Estrutura semântica |
| **CSS3** | Estilização com gradientes e animações |
| **JavaScript Vanilla** | Lógica pura, sem dependências |
| **PWA** | Progressive Web App com Service Worker |
| **XLSX.js** | Leitura de arquivos Excel |
| **localStorage** | Armazenamento local de dados |

## 📦 Deploy

### Opções Recomendadas

#### 1. **Vercel** (Recomendado)
```bash
npm install -g vercel
vercel
```

#### 2. **Netlify**
- Conecte seu repositório GitHub
- Deploy automático

#### 3. **GitHub Pages**
- Ative em Settings → Pages
- Deploy automático

#### 4. **Servidor Próprio**
Veja o guia completo em [INSTALL.md](./INSTALL.md)

## ⚙️ Configuração PWA

O arquivo `manifest.json` define:
- Nome e descrição do app
- Ícones para diferentes tamanhos
- Cores de tema
- Modo de display (standalone)
- Atalhos do app

O arquivo `sw.js` implementa:
- Cache de recursos
- Suporte offline
- Atualização automática

## 🔒 Segurança

- ✅ Todos os dados salvos localmente (sem servidor)
- ✅ Sem rastreamento ou coleta de dados
- ✅ Sem conexões externas obrigatórias
- ✅ HTTPS recomendado (obrigatório para PWA em produção)

## 📊 Dados Suportados

### Formatos de Importação
- `.xlsx` - Excel moderno
- `.xls` - Excel legado
- `.csv` - Valores separados por vírgula
- `.txt` - Texto simples

### Formato de Dados
```
Coluna com 6 números (1-60) por linha
Exemplo: 5, 12, 23, 34, 45, 60
```

## 🎨 Customização

### Alterar Cores
Edite o `index.html` e procure por:
```css
background:linear-gradient(135deg,#1a237e 0%,#0d47a1 50%,#01579b 100%);
```

### Alterar Ícones
Substitua os arquivos em `/icons/` com seus próprios ícones (PNG 192x192 e 512x512)

### Alterar Nome
Edite `manifest.json`:
```json
{
  "name": "Seu Nome Aqui",
  "short_name": "Seu Nome"
}
```

## 🐛 Troubleshooting

| Problema | Solução |
|----------|---------|
| Botão de instalação não aparece | Verifique HTTPS e manifest.json |
| Service Worker não registra | Limpe cache, verifique console (F12) |
| Ícones não aparecem | Confirme caminhos em manifest.json |
| Dados não salvam | Verifique localStorage no console |

## 📱 Compatibilidade

| Navegador | Android | iOS | Desktop |
|-----------|---------|-----|---------|
| Chrome | ✅ | ❌ | ✅ |
| Safari | ❌ | ✅ | ✅ |
| Firefox | ✅ | ✅ | ✅ |
| Edge | ✅ | ❌ | ✅ |

## 📝 Licença

MIT License - Veja [LICENSE](LICENSE) para detalhes

## ⚠️ Aviso Legal

Este é um aplicativo de **análise estatística** para fins **educacionais**. 

- ❌ Não garantimos ganhos em loterias
- ❌ Não somos afiliados à Caixa Econômica Federal
- ✅ Jogue com responsabilidade
- ✅ Consulte [Jogo Responsável](https://www.caixa.gov.br)

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📧 Suporte

- 📖 Consulte o menu "Ajuda" dentro do app
- 🐛 Reporte bugs via [Issues](https://github.com/seu-usuario/nlg-pwa/issues)
- 💬 Discussões em [Discussions](https://github.com/seu-usuario/nlg-pwa/discussions)

## 🔗 Links Úteis

- [MDN - Progressive Web Apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- [Web.dev - PWA Checklist](https://web.dev/pwa-checklist/)
- [Caixa - Mega-Sena](https://www.caixa.gov.br/loterias)
- [AS Loterias - Dados](https://www.asloterias.com.br)

## 📊 Estatísticas

- 📦 Tamanho: ~3.5 MB (com ícones)
- ⚡ Tempo de carregamento: < 1s
- 🔋 Uso de memória: ~15 MB
- 📱 Compatibilidade: 95%+ dos dispositivos

## 🎯 Roadmap

- [ ] Análise de padrões avançada
- [ ] Gráficos interativos
- [ ] Histórico de gerações
- [ ] Sincronização com nuvem
- [ ] Modo escuro
- [ ] Suporte a múltiplas loterias

## 👨‍💻 Desenvolvido por

**Nosduh** - Análise de Loterias

---

<div align="center">

**⭐ Se este projeto foi útil, considere dar uma estrela!**

[GitHub](https://github.com/seu-usuario/nlg-pwa) • [Issues](https://github.com/seu-usuario/nlg-pwa/issues) • [Discussions](https://github.com/seu-usuario/nlg-pwa/discussions)

Desenvolvido com ❤️ para análise de loterias

</div>
