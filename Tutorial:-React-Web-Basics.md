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

## Componentes

Cada elemento no React é construído em forma de componentes, que podem ser reaproveitados ao decorrer do programa.

Os componentes tratam-se de um único elemento HTML (div, a, article) que possui uma função específica.

Esses componentes podem ser **componentes de classe** ou **componentes de função**.

## Componente de Classe

```js
class ShoppingList extends React.Component {
  render() {
    return (
      <div className="shopping-list">
        <h1>Shopping List for {this.props.name}</h1>
        <ul>
          <li>Instagram</li>
          <li>WhatsApp</li>
          <li>Oculus</li>
        </ul>
      </div>
    );
  }
}
```

### Componente de Função
```js
function Square(props) {
  return (
    <button className="square" onClick={props.onClick}>
      {props.value}
    </button>
  );
}
```


## Referências e leituras recomendadas

[React: A JavaScript library for building user interfaces](https://reactjs.org/)