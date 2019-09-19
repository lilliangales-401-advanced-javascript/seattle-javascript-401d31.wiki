# setState() 
The only legitimate way to update a state after the initial state setup

```changeCount = () => {`
  `this.setState((prevState) => {`
    `return { count: prevState.count - 1}`
  `})`
`}`
```
Functional versus class-components in React
* Class component is easier to use setState() and lifecycle hooks
* Functional components are easier to read

functional:
`function Welcome(props) {`
  `return <h1>Hello, {props.name}</h1>;`
`}`

class: 
`class Welcome extends React.Component {`
  `render() {`
    `return <h1>Hello, {this.props.name}</h1>;`
  `}`
`}`

# Handling Events
In react you pass a function as the event handler 
`<button onClick={activateLasers}>`
  `Activate Lasers`
`</button>`