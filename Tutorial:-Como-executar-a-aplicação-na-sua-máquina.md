# Como executar a aplicação na sua máquina

Para executar o Maltese App, é necessário realizar algumas etapas.

## 1. Instalar as dependências
- Node.js (>= v10.14.1)
- NPM (versão com NPX)
- [Ambiente de Desenvolvimento do React Native](https://reactnative.dev/docs/environment-setup)

## 2. Clonar os projetos

```bash
# Clonar e executar backend
git clone https://github.com/ES2-UFPI/maltese.git
cd maltese
npm install ; npm start &
cd ..

# Clonar frontend (mobile app)
git clone https://github.com/ES2-UFPI/malteseApp.git
cd malteseApp

# Executar o servidor do React Native CLI
npm install ; npx react-native start
# Enviar a aplicação React Native para o Android
npx react-native run-android
```