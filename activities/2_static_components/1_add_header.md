- Replace the content of `frontend-dashboard/src/App.jsx`

```jsx
import React from 'react';

function App()  {
      return <div className="container">
             <Header />
             </div>
}
  
function Header() {
    return (
      <header className="section-01">
        <div className="logo">
          Sequel-<span>Mart 2</span>
        </div>
        <nav className="navbar">
        <ul>
          <li className="navbar-item selected">
            <a href="index.html">Stores</a>
          </li>
          <li className="navbar-item">Products</li>
          <li className="navbar-item"><a href="offers.html">Offers</a></li>
          <li className="navbar-item">
            <a href="submit-order.html">Place Order</a>
          </li>
        </ul>
      </nav>
      </header>
);
}

export default App;
```

- Reload `localhost:8000` if it doesn't auto reload for you

The images and css file are missing.

- Copy the `styles.css` from `frontend/src` to `frontend-dashboard/src`

- Update `main.jsx` to use `./styles.css`

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './styles.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

- Reload `localhost:8000` if necessary
