# Geolocalização e Mapas

## Geolocalização

O sistema é utilizado para detectar a posição do usuário no planeta (latitude e longitude) via GPS.

A tecnologia utilizada é possível apenas em dispositivos mobile, pois eles dispõem de tecnologia de rastreamento.

Como desenvolvemos em React Native, utilizamos uma [API para React Native de geoposicionamento](https://github.com/react-native-geolocation/react-native-geolocation), que pode ser adicionada ao projeto utilizando o **Yarn** ou **NPM**.

```bash
yarn add @react-native-community/geolocation
```

Automaticamente, o ecossistema do `React Native >0.60` faz o processo de autolinking, evitando que o desenvolvedor tenha que adicionar as dependências da biblioteca no Gradle (Android) ou no projeto do XCode (iOS).

O processo de criação de componentes é bem parecido com o do React Native, utilizando componentes funcionais e de classe para a criação de novos elementos.

Adicione as permissões de localização para o respectivo tipo de dispositivo (iOS ou Android), modificando o manifest da plataforma específica.

A seguir, no React Native, basta importar a biblioteca que provê a chamada das funcionalidades de GPS e pronto! Utilize-a do jeito que preferir.

```js
import Geolocation from '@react-native-community/geolocation';

Geolocation.getCurrentPosition(info => console.log(info));
```


## Mapas

O sistema de mapas é utilizado para mostrar rotas, locais e destaques via projeção plana.

O componente utilizado em React Native é o `react-native-maps`, que [pode ser encontrado aqui](https://www.npmjs.com/package/react-native-maps).

Você pode instalar a biblioteca pelo NPM ou pelo Yarn:

```sh
npm install react-native-maps --save-exact
```

ou

```sh
yarn add react-native-maps -E
```

A biblioteca vem com código nativo da plataforma que precisa ser compilado junto com React Native.

A implementação real do mapa depende da plataforma. No Android, deve-se usar o [Google Maps](https://developers.google.com/maps/documentation/), que por sua vez, requer que você obtenha uma [chave de API para o Android SDK](https://developers.google.com/maps/documentation/android-sdk/signup).

No iOS, pode-se escolher entre o Google Maps ou o [Apple Maps (nativo)](https://developer.apple.com/documentation/mapkit/). 

Ao usar o Google Maps no iOS, você também precisa obter uma [chave de API para o iOS SDK](https://developers.google.com/maps/documentation/ios-sdk/get-api-key) e inclua a biblioteca do Google Maps em sua construção. O Apple Maps já está pronto para uso e, portanto, é mais simples de se usar, mesmo que se perca alguns recursos suportados pelo backend do Google Maps.

Para começar a utilizar a biblioteca, basta importar a classe do `react-native-maps`.

```js
import MapView from 'react-native-maps';
```
or

```js
var MapView = require('react-native-maps');
```

### Renderizando um mapa em uma região inicial específica
```jsx
  <MapView
    initialRegion={{
      latitude: 37.78825,
      longitude: -122.4324,
      latitudeDelta: 0.0922,
      longitudeDelta: 0.0421,
    }}
  />
```

### Utilizando o MapView, enquanto se controla o componente com um estado

```jsx
getInitialState() {
  return {
    region: {
      latitude: 37.78825,
      longitude: -122.4324,
      latitudeDelta: 0.0922,
      longitudeDelta: 0.0421,
    },
  };
}

onRegionChange(region) {
  this.setState({ region });
}

render() {
  return (
    <MapView
      region={this.state.region}
      onRegionChange={this.onRegionChange}
    />
  );
}
```

### Renderizando uma lista de marcadores dentro do mapa

```jsx
import { Marker } from 'react-native-maps';

<MapView
  region={this.state.region}
  onRegionChange={this.onRegionChange}
>
  {this.state.markers.map((marker, index) => (
    <Marker
      key={index}
      coordinate={marker.latlng}
      title={marker.title}
      description={marker.description}
    />
  ))}
</MapView>
```

### Renderizando um marcador customizado

```jsx
<Marker coordinate={marker.latlng}>
  <MyCustomMarkerView {...marker} />
</Marker>
```

### Rendering a Marker with a custom image

```jsx
<Marker
  coordinate={marker.latlng}
  image={require('../assets/pin.png')}
/>
```

### Renderizando um marcador com callouts (chamadas) específicas

```jsx
import { Callout } from 'react-native-maps';

<Marker coordinate={marker.latlng}>
  <MyCustomMarkerView {...marker} />
  <Callout>
    <MyCustomCalloutView {...marker} />
  </Callout>
</Marker>
```

### Criando ou definindo marcadores arrastáveis

```jsx
<MapView initialRegion={...}>
  <Marker draggable
    coordinate={this.state.x}
    onDragEnd={(e) => this.setState({ x: e.nativeEvent.coordinate })}
  />
</MapView>
```

### Utilizando Tile Overlay

#### Tile Overlay com um servidor de Tiles

```jsx
import { UrlTile } from 'react-native-maps';

<MapView
  region={this.state.region}
  onRegionChange={this.onRegionChange}
>
  <UrlTile
    /**
     * The url template of the tile server. The patterns {x} {y} {z} will be replaced at runtime
     * For example, http://c.tile.openstreetmap.org/{z}/{x}/{y}.png
     */
    urlTemplate={this.state.urlTemplate}
    /**
     * The maximum zoom level for this tile overlay. Corresponds to the maximum Z setting in
     * MKTileOverlay. iOS only.
     */
    maximumZ={19}
    /**
     * flipY allows tiles with inverted y coordinates (origin at bottom left of map)
     * to be used. Its default value is false.
     */
    flipY={false}
  />
</MapView>
```