# Bienvenue dans la page Documentation Technique!

![Image bienvenue dans la page code](https://raw.githubusercontent.com/MathieuBurnat/HungerGrimoire/main/media/logo/logo-wiki-code.png)

# Router

## Avant de commencer très important !!! 
Faire ```npm install react-router-dom``` pour installer la dépendance qui permet d'utiliser le route.

## Code pour l'index.js
```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import { BrowserRouter } from 'react-router-dom'; 
import App from './App';
import reportWebVitals from './reportWebVitals';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```

Pour ce code il sert en gros a permettre au ficher App.js de changer de chemin. Par exemple de page1 à la page2.

## Code pour App.js
```js
import { Routes, Route } from 'react-router-dom';
import Page1 from './pages/page1';
import Page2 from './pages/page2';
import Page3 from './pages/page3';

const App = () => {
  return (
    <>
      <Routes>
          <Route path='/' element={<Page1 />}/>
          <Route path='/page1' element={<Page1 />}/>
          <Route path='/page2' element={<Page2 />}/>
          <Route path='/page3' element={<Page3 />}/>
      </Routes>
    </>
  );
}

export default App;
```
Pour ce code il permet donc de change de chemin entre les page et pour cela on utilise ```react-router-dom```

## Balise pour les liens
Pour faire une balise lien en React on peut l'importer depuis le ```react-router-dom``` donc pour l'importer on fait cette commande : 
```js
import { Link } from 'react-router-dom';
```
Puis la syntaxe pour que le lien renvoie vers quelque chose on fait : 
```jsx
<Link to="/page2">Page 2</Link>
```
Donc le "to" sert a renvoyer vers un chemin qui part donc par rapport au lien web.

## Passer une variable parent -> child component
 parent component
```jsx
function HelloCard() {
   const myvar = 'Hello World'
   return (
      <>
         <HelloInput myvar={myvar}/>
      </>
   );
}

export default HelloCard;
```
 child component
```jsx
function HelloOutput({ myvar }) {
   return (
      <>
         <p>{myvar}</p>
      </>
   );
}

export default HelloOutput;
```
## Exemple - hello interactif
 hello card
```jsx
import { useState } from 'react';
import HelloInput from './HelloInput';
import HelloOutput from './HelloOutput';

function HelloCard() {
  const [name, setName] = useState('John');

  return (
    <>
        <div class="h-80 mx-auto w-2/5 text-center
                  bg-light-green outline outline-dark-green rounded-lg">
          <HelloInput name={name} setName={setName}/>
          <HelloOutput name={name} setName={setName}/>
      </div>
    </>
  );
}

export default HelloCard;
```
hello input
```jsx
function HelloInput({ name, setName }) {
  return (
    <>
      <label>
        Enter your name here :
        <input
          value={name}
          onChange={e => setName(e.target.value)}
        />
      </label>
    </>
  );
}

export default HelloInput;
```
hello output
```jsx
function HelloOutput({ name }) {
  return (
    <>
      <p>Hello {name}</p>
    </>
  );
}

export default HelloOutput;
```
## Fonctionnement useState & useEffect via code exemple

### App.js

```js
import React, { useState, useEffect } from 'react';
import './App.css';

function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Le compteur a changé :", count);
  }, [count]);

  return (
    <div className="h-screen flex flex-col items-center justify-center">
      <h1 className="text-3xl mb-4">Compteur : {count}</h1>
      <button
        onClick={() => setCount(count + 1)}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
       Clique-moi
      </button>
    </div>
  );
}

export default App;
```