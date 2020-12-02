# React

O [React é uma framework de desenvolvimento de interfaces gráficas](https://reactjs.org/) utilizada na construção de aplicativos desktop, web e mobile.

Por ser uma **framework JavaScript**, normalmente é bastante aplicada em ambientes de desenvolvimento **Web**,
mas é possível utilizar em **Desktop** utilizando **Flutter/Electron** e em **Mobile** através do **React Native**.

## Introdução

Crie um projeto pelo **NPX**.

```bash
npx create-react-app <project-name>
```

O projeto irá dispor do clássico `Hello, World!`, localizado no App.js.

O processo de criação de componentes é bem parecido com o do React Native, utilizando componentes funcionais e de classe para a criação de novos elementos.

Adicione as permissões de localização para o respectivo tipo de dispositivo (iOS ou Android), modificando o manifest da plataforma específica.

A seguir, no React Native, basta importar a biblioteca que provê a chamada das funcionalidades de GPS e pronto! Utilize-a do jeito que preferir.

```js
import Geolocation from '@react-native-community/geolocation';

Geolocation.getCurrentPosition(info => console.log(info));
```

## Referências e leituras recomendadas

[React: A JavaScript library for building user interfaces](https://reactjs.org/)