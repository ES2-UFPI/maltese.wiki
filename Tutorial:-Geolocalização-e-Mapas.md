# Geolocalização e Mapas

## Geolocalização

O sistema é utilizado para detectar a posição do usuário no planeta (latitude e longitude) via GPS.

A tecnologia utilizada é possível apenas em dispositivos mobile, pois eles dispõem de tecnologia de rastreamento.

Como desenvolvemos em React Native, utilizamos uma [API para React Native de geoposicionamento](https://github.com/react-native-geolocation/react-native-geolocation), que pode ser adicionada ao projeto utilizando o **Yarn** ou **NPM**.

```bash
yarn add @react-native-community/geolocation
```

Automaticamente, o ecossistema do `React Native >0.60` faz o processo de autolinking, evitando que o desenvolvedor tenha que adicionar as dependências da biblioteca no Gradle (Android) ou no projeto do XCode (iOS).


## Mapas

O sistema de mapas é utilizado para mostrar rotas, locais e destaques via projeção plana.

