# DataDefender — Chrome Extension

DataDefender é uma extensão para o Google Chrome (Manifest V3) que permite **analisar e remover metadados** de imagens (JPEG/PNG) e documentos PDF **diretamente no navegador**, sem nenhum upload para servidores externos.

Baseado no projeto web [oliver-zyn/datadefender](https://github.com/oliver-zyn/datadefender), agora empacotado como extensão para uso rápido a partir da barra de ferramentas do Chrome.

## ✨ Features

- Análise completa de metadados em imagens (JPEG/PNG) e PDFs
- Detecção automática de metadados sensíveis (GPS, autor, dispositivo, datas)
- Sanitização local sem afetar a qualidade visual
- Hash SHA-256 antes/depois para auditoria de integridade
- Certificado digital (JSON) comprovando a sanitização
- 100% local — nenhum dado sai do seu navegador

## 🧱 Stack

- React 19 + TypeScript
- Vite 6 (build em modo extensão, sem hash nos nomes de arquivo)
- Tailwind CSS 4
- ExifReader (metadados de imagem)
- pdf-lib (metadados de PDF)
- Manifest V3 + service worker

## 📂 Estrutura

```
datadefender-extension/
├── src/
│   ├── components/
│   │   ├── tabs/        AboutTab, AnalyzeTab, SanitizeTab, UploadTab
│   │   └── ui/          ErrorAlert, Footer, Header, LoadingSpinner, MetadataViewer, TabNavigation
│   ├── lib/             fileHelpers, fileSanitizer, metadataExtractor
│   ├── types/
│   ├── App.tsx
│   ├── popup.tsx        entry point do popup
│   ├── background.ts    service worker (estrutura inicial)
│   └── index.css
├── public/icons/        icon16.png, icon48.png, icon128.png
├── popup.html
├── manifest.json
├── vite.config.ts
└── package.json
```

## 🚀 Build

Pré-requisitos: Node.js 20+ e npm.

```bash
npm install
npm run build:ext
```

O bundle final fica em `dist/` com a seguinte estrutura:

```
dist/
├── manifest.json
├── popup.html
├── popup.js
├── background.js
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── assets/   (chunks e CSS)
```

Os nomes dos arquivos são gerados sem hash (`[name].js`) para que o `manifest.json` consiga referenciar `popup.html` e `background.js` de forma estável.

## 🧩 Carregar a extensão localmente no Chrome

1. Abra o Chrome em `chrome://extensions`
2. Ative o **Modo de desenvolvedor** (canto superior direito)
3. Clique em **Carregar sem compactação**
4. Selecione a pasta `dist/` gerada pelo `npm run build:ext`
5. O ícone do DataDefender aparece na barra de extensões — clique para abrir o popup

> Sempre que mudar o código, rode `npm run build:ext` novamente e clique no botão de **recarregar** no card da extensão em `chrome://extensions`.

## 📦 Publicar na Chrome Web Store (resumo)

1. Crie uma conta de desenvolvedor em <https://chrome.google.com/webstore/devconsole> (taxa única de US$ 5).
2. Rode `npm run build:ext` e gere um ZIP da pasta `dist/`:
   - No Windows: clicar com o botão direito em `dist/` → *Send to* → *Compressed (zipped) folder*
   - Ou via CLI: `cd dist && zip -r ../datadefender.zip .`
3. No Developer Dashboard, clique em **New item** e faça upload do ZIP.
4. Preencha a listagem da loja:
   - Nome, descrição curta e detalhada
   - Categoria (Productivity ou Privacy & Security)
   - Capturas de tela (1280×800 ou 640×400)
   - Ícone 128×128 (já incluído como `icons/icon128.png`)
   - Política de privacidade (link público)
5. Em **Privacy practices**, declare que o processamento é 100% local (não há coleta de dados do usuário).
6. Submeta para revisão. A aprovação geralmente leva de algumas horas a alguns dias.
7. Após aprovação, a extensão fica disponível publicamente. Versões futuras: incremente `"version"` em `manifest.json`, regenere o ZIP e faça upload no mesmo item.

## 🔒 Privacidade

Não coletamos, transmitimos ou armazenamos nenhum dado do usuário. Todo o processamento (extração de metadados, sanitização, hashing) acontece no service worker / popup do navegador.

## 📜 Licença

Baseado no projeto original [oliver-zyn/datadefender](https://github.com/oliver-zyn/datadefender).
