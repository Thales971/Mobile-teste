# Olá Mundo (Expo + React Native)

Aplicativo simples feito com **Expo** e **React Native** para exibir a mensagem **“Olá, Mundo!”** na tela.

## Pré-requisitos

- **Node.js** (recomendado: versão LTS)
- **npm** (ou **yarn/pnpm**, se preferir)
- **Expo Go** instalado no celular (Android/iOS) **ou** um emulador/simulador configurado

## Como executar

1) Instale as dependências:

```bash
npm install
```

2) Inicie o projeto:

```bash
npm run start
```

3) Rode no dispositivo/emulador:

- Android:
  ```bash
  npm run android
  ```
- iOS (macOS necessário):
  ```bash
  npm run ios
  ```
- Web:
  ```bash
  npm run web
  ```

Ao executar `npm run start`, o Expo abrirá uma interface com um **QR Code**. Basta escanear com o **Expo Go** (Android) ou pela câmera (iOS, dependendo da configuração) para abrir o app.

## O que este app faz

- Renderiza um layout centralizado
- Exibe o texto **“Olá, Mundo! 🚀”**
- Usa o componente `StatusBar` do Expo

## Estrutura do projeto

- `App.js`: componente principal do app
- `index.js`: ponto de entrada
- `app.json`: configuração do Expo
- `assets/`: recursos (imagens, ícones)

## Tecnologias

- Expo
- React Native
- React

## Próximos passos (ideias)

- Alterar estilo (cores, fontes)
- Criar um botão para mudar a mensagem
- Adicionar navegação (ex.: React Navigation)

---

Se quiser, eu também posso deixar o README com prints (placeholder) e uma seção de “Entregáveis/Atividade” conforme o enunciado da disciplina.