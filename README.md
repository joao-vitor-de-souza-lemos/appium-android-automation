# 📱 Mobile Testing — MyDemoApp RN

> Automação de testes mobile para Android utilizando Appium + WebdriverIO, com cobertura de fluxos de autenticação do aplicativo [MyDemoApp RN](https://github.com/saucelabs/my-demo-app-rn).

---

## 📌 Sobre o Projeto

Este repositório contém uma suíte de testes automatizados para o aplicativo Android **MyDemoApp RN**, desenvolvido e disponibilizado publicamente pela SauceLabs para fins educacionais em Quality Assurance.

O projeto é estruturado seguindo o padrão **Page Object Model (POM)**, separando a lógica de navegação e interação com a UI dos casos de teste, o que garante maior manutenibilidade e reusabilidade do código.

> ⚠️ O aplicativo `.apk` utilizado neste projeto não foi desenvolvido por mim. Ele é de autoria da SauceLabs e está disponível publicamente em: https://github.com/saucelabs/my-demo-app-rn/releases

---

## 🛠️ Tecnologias Utilizadas

- [Appium](https://appium.io/) — automação de aplicativos mobile
- [WebdriverIO](https://webdriver.io/) — framework de automação de testes
- [Mocha](https://mochajs.org/) — framework de estruturação dos testes
- [UIAutomator2](https://github.com/appium/appium-uiautomator2-driver) — driver de automação Android
- JavaScript (ESModules) — linguagem dos testes e configurações
- Git & GitHub — versionamento e hospedagem do projeto

---

## 📁 Estrutura do Projeto

```
appium-android-automation/
├── app/
│   └── Android-MyDemoAppRN.1.3.0.build-244.apk   # Aplicativo Android para teste
├── test/
│   ├── data/
│   │   └── userData.json        # Massa de dados dos testes
│   ├── screen/
│   │   ├── login.screen.js      # Page Object da tela de Login
│   │   └── menu.screen.js       # Page Object da tela de Menu
│   └── specs/
│       └── login.e2e.js         # Casos de teste E2E de Login
├── .gitignore
├── package.json                 # Dependências e scripts do projeto
├── wdio.conf.js                 # Configuração do WebdriverIO + Appium
└── README.md
```

---

## ✅ Casos de Teste Implementados

| Módulo | Caso de Teste | Tipo | Status |
|--------|---------------|------|--------|
| Login  | Login com credenciais inválidas | Negativo | ✅ Implementado |

---

## ⚙️ Pré-requisitos

- [Node.js](https://nodejs.org/) v18+
- [Android Studio](https://developer.android.com/studio) com AVD configurado
  - Device: **Pixel 7 API 34** (Android 14)
- [Appium](https://appium.io/docs/en/latest/quickstart/install/) instalado globalmente
- Java JDK configurado com `JAVA_HOME`
- Variável de ambiente `ANDROID_HOME` configurada

---

## 🚀 Como Executar

**1. Clone o repositório:**
```bash
git clone https://github.com/joao-vitor-de-souza-lemos/appium-android-automation.git
cd appium-android-automation
```

**2. Instale as dependências:**
```bash
npm install
```

**3. Inicie o emulador Android** (Pixel 7 API 34) pelo Android Studio ou via terminal:
```bash
emulator -avd Pixel_7_API_34
```

**4. Execute os testes:**
```bash
npm run wdio
```

---

## 🗂️ Massa de Dados

Os dados utilizados nos testes estão centralizados em `test/data/userData.json`, permitindo fácil manutenção sem alterar os arquivos de teste.

```json
{
  "userFail": {
    "username": "username",
    "password": "password123"
  }
}
```

---

## 👤 Autor

**João Vitor de Souza Lemos**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-joaolemos2004-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/joaolemos2004)
[![GitHub](https://img.shields.io/badge/GitHub-joao--vitor--de--souza--lemos-black?style=flat&logo=github)](https://github.com/joao-vitor-de-souza-lemos)
