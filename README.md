# Sistema_fiado_releases

# Sistema Fiado - Electron + React

Sistema desktop moderno para gerenciamento de vendas a fiado, desenvolvido com Electron, React e TypeScript.

## 🚀 Instalação

### No Linux (Pop!_OS/Ubuntu):

```bash
# Instalar Node.js (se não tiver)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Instalar dependências
npm install
```

## 🛠️ Desenvolvimento

```bash
# Rodar em modo desenvolvimento
npm run dev
```

Isso irá:
- Iniciar o servidor Vite (React) na porta 5173
- Abrir o Electron automaticamente
- Habilitar hot-reload

## 📦 Build para Windows

```bash
# Gerar executável .exe
npm run dist:win
```

O executável estará em `release/SistemaFiado Setup X.X.X.exe`

## 🏗️ Estrutura do Projeto

```
sistema-fiado/
├── electron/          # Código Electron (main process)
    main.ts       # Processo principal
    preload.ts    # Bridge entre Electron e React
│   └── database.ts   # Gerenciamento do banco SQLite
├── src/              # Código React
│   ├── pages/        # Páginas da aplicação
    layouts/      # Layouts
│   ├── components/   # Componentes reutilizáveis
    hooks/        # React hooks
│   ├── services/     # Serviços (API, database)
│   └── themes/       # Temas Material-UI
└── dist/             # Build de produção
```

## 🎨 Tecnologias

- **Electron** - Framework desktop
- **React 18** - Biblioteca UI
- **TypeScript** - Tipagem estática
- **Material-UI (MUI)** - Componentes UI
- **better-sqlite3** - Banco de dados SQLite
- **Vite** - Build tool rápida
- **React Router** - Navegação
- **Recharts** - Gráficos interativos
- **jsPDF** - Geração de PDFs
- **xlsx** - Exportação Excel

## 🔐 Credenciais Padrão

- **Usuário:** admin
- **Senha:** admin123

⚠️ **IMPORTANTE:** Altere a senha após o primeiro acesso!

## 📝 Funcionalidades

- ✅ Sistema de login
- ✅ Cadastro de usuários
- ✅ Registro de vendas
- ✅ Gestão de pagamentos e saldo
- ✅ Notas e observações
- ✅ Gráficos e estatísticas
- ✅ Notificações de dívidas
- ✅ Tema claro/escuro
- ✅ Exportação de dados (Excel, PDF)

## 🐛 Solução de Problemas

### Erro ao instalar better-sqlite3

```bash
sudo apt-get install build-essential python3
npm install
```

### Build falha no Windows

Certifique-se de ter todas as dependências instaladas:
```bash
npm install --save-dev electron-builder
```

## 📄 Licença

Este projeto é de uso livre para fins comerciais e pessoais.

