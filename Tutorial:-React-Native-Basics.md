# React Native

O React Native é uma framework de Desenvolvimento Mobile. Ela combina partes do desenvolvimento nativo (iOS / Android / Windows) com o React, uma das frameworks de interface gráfica JavaScript mais relevantes do mercado.

Uma das premissas do React Native é: escreva o código uma vez, e rode em diversas plataformas. Ela se utiliza de uma base de código comum, como: *Views*, *Text* e *Images*, jargões comuns do desenvolvimento Web e Mobile.

## Introdução

O código do React Native é fundamentalmente composto em JavaScript.
O estilo de programação nessa framework é similar a programação na framework **React**, mas utilizando classes próprias, voltadas para a programação mobile.
Aqui, também estão presentes os componentes de classe e componentes funcionais, respectivamente mostrados nos códigos abaixo:

### Componente de Classe
Segue abaixo um exemplo de componente de classe.
```js
import React, { Component } from 'react';
import { Text, View } from 'react-native';

class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{
          flex: 1,
          justifyContent: "center",
          alignItems: "center"
        }}>
        <Text>Hello, world!</Text>
      </View>
    );
  }
}

export default HelloWorldApp;
```

### Componente Funcional
Segue abaixo um exemplo de componente funcional.
```js
import React from 'react';
import { Text, View } from 'react-native';

const HelloWorldApp = () => {
  return (
    <View style={{
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center'
      }}>
      <Text>Hello, world!</Text>
    </View>
  );
}

export default HelloWorldApp;
```

## Views e diferentes tipos de componentes

No desenvolvimento Android e iOS, chamamos de *View* o bloco mais básico de construção de interface.
Nela, é possível mostrar texto, imagens e diversos outros tipos de componentes de *UI (User Interface)*, incluindo outras *Views*.

![Diagram containing common components between iOS and Android development. A view represents some part of the UI, containing relevant information.](https://reactnative.dev/docs/assets/diagram_ios-android-views.svg)

Os **Componentes Nativos** são **componentes genéricos similares**, que são substituídos por componentes do sistema nativo (iOS ou Android) quando a aplicação é compilada ou executada.

A comunidade está sempre criando [novos componentes](https://reactnative.directory/), que poderão ser utilizados em suas aplicações ao baixá-los e importá-los.

Entretanto, os [**Core Components**, componentes padrões do React Native](https://reactnative.dev/docs/components-and-apis), provêm o básico para que seja possível trabalhar na construção de um aplicativo com a framework. São componentes como: *Views*, *Texts*, *Image*, *Scroll View*, *Text Input* e diversos outros.

## Começando

Para iniciar um projeto em React, recomenda-se inicialmente que se utilize o [**Expo**](https://expo.io/), um conjunto de ferramentas voltada para desenvolver em React Native.
Com essas ferramentas, é possível fazer o deploy de uma aplicação em menos de alguns minutos.

Existe também o [**Snack**, um editor online do Expo](https://snack.expo.io/) para testar suas aplicações direto no navegador de Internet.

### Instalação e inicialização do Expo CLI com NPM (no seu sistema de desenvolvimento)
```bash
# Instalar o Expo usando NPM
npm install -g expo-cli

# Inicializar projeto Expo via Expo CLI
expo init <SeuProjeto>
cd <SeuProjeto>
npm start
```

### Instalação e inicialização do Expo CLI com Yarn (no seu sistema de desenvolvimento)
```bash
# Instalar o Expo usando NPM
yarn globall add expo-cli

# Inicializar projeto Expo via Expo CLI
expo init <SeuProjeto>
cd <SeuProjeto>
yarn start
```

### Instalação do Cliente Expo no iOS / Android
Visite a loja de aplicações do seu sistema ([*App Store*](https://apps.apple.com/us/app/expo-client/id982107779) ou [*Google Play Store*](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=en&gl=US)) para instalar o **Expo Client**, um programa que executa os aplicativos criados usando o Expo no seu celular.

O **Expo Client** permite que seu celular puxe as alterações mais recentes da aplicação em tempo de execução, e recarregue a aplicação automaticamente, visualizando as alterações da aplicação em tempo real.

### Escrevendo o código

A partir disso, você já pode configurar o seu dispositivo mobile com o Expo para desenvolver aplicações usando React Native.

Recomendamos que você leia alguns padrões de desenvolvimento ao criar sua aplicação.
Diversas bibliotecas estão envolvidas ao criar uma aplicação JavaScript, entretanto, é importante conhecer cada uma delas.
Recomendo ler a documentação de cada uma delas: ao menos a página inicial e alguns exemplos de uso.

Um bom exemplo de artigo que explica sobre os padrões de estruturação de projeto é esse:
[**React Native — Application architecture with Design pattern — corporate standards**](https://saurabhshah23.medium.com/react-native-application-architecture-folder-structure-with-design-pattern-corporate-standards-efad5b230f07).
É importante ler ele ao menos uma vez, já que existem diferenças significantes entre o desenvolvimento web e mobile, mesmo que ambos estejam usando uma framework derivada do React.
Além disso, todas as tecnologias mencionadas no texto são as mais utilizadas no desenvolvimento em React Native.

## Referências e leituras recomendadas

[React Native: Getting Started](https://reactnative.dev/docs/getting-started)

[Mozilla's Introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[Mozilla's Re-introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)

[React Native: Native Directory](https://reactnative.directory/)

[React Native: React Fundamentals](https://reactnative.dev/docs/intro-react)

[React Native — Application architecture with Design pattern — corporate standards](https://saurabhshah23.medium.com/react-native-application-architecture-folder-structure-with-design-pattern-corporate-standards-efad5b230f07)