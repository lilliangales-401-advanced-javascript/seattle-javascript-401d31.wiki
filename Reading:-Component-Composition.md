# props.children
this.props.children: used to display whatever you include between the opening and closing tags when invoking a component.

In a stateless function you just use props.children 

` const Picture = (props) => {`
   `return (`
     `<div>`
       `<img src={props.src}/>`
       `{props.children}`
     `</div>`
   `)`
 `}`

# React Router
Definition: the standard routing library for React. 
Packages: react-router, react-router-dom, react-router-native

import { BrowserRouter } from 'react-router-dom';

`ReactDOM.render((`
  `<BrowserRouter>`
    `<App />`
  `</BrowserRouter>`
`), document.getElementById('root'));`