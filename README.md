# 🎸 Guitar Tuner Pro

Afinador de guitarra PWA com metrônomo e transcrição de tablatura.

## Funcionalidades

- **Afinador** — Detecção de pitch em tempo real via microfone
- **7 afinações** — Padrão, Drop D, DADGAD, Open G, Open D, ½ tom, 1 tom abaixo
- **Modo cromático** — Detecta qualquer nota
- **Gerador de tom** — Toca a frequência de referência de cada corda
- **Braço de guitarra** — Visualização com 15 trastes
- **Piano** — Visualização em teclado (3 oitavas)
- **Metrônomo** — 30-260 BPM, compassos, subdivisões, tap tempo
- **Transcrição** — Grava melodia e gera tablatura em tempo real
- **Calibração A4** — 415-466 Hz
- **PWA** — Instalável como app no celular

## Como instalar via GitHub Pages

### 1. Crie o repositório
- Acesse [github.com/new](https://github.com/new)
- Nome: `tuner-pro` (ou o que preferir)
- Marque **Public**
- Clique **Create repository**

### 2. Faça upload dos arquivos
- Na página do repositório, clique **uploading an existing file**
- Arraste TODOS os 5 arquivos desta pasta:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `icon-192.png`
  - `icon-512.png`
- Clique **Commit changes**

### 3. Ative o GitHub Pages
- Vá em **Settings** → **Pages** (menu lateral)
- Em **Source**, selecione **Deploy from a branch**
- Em **Branch**, selecione **main** e pasta **/ (root)**
- Clique **Save**

### 4. Acesse o app
- Após ~1 minuto, acesse: `https://SEU-USUARIO.github.io/tuner-pro/`
- O HTTPS do GitHub Pages permite acesso ao microfone
- No Chrome Android, o banner "Instalar app" aparecerá automaticamente

### Instalação manual no Android
1. Abra o link no Chrome
2. Toque no menu (⋮) → **Instalar aplicativo** ou **Adicionar à tela inicial**
3. O app aparecerá como ícone na sua tela

## Requisitos
- Navegador com suporte a Web Audio API (Chrome, Firefox, Safari, Edge)
- HTTPS obrigatório para acesso ao microfone (GitHub Pages fornece)
