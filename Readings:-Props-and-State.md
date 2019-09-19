# setState() 
The only legitimate way to update a state after the initial state setup

`changeCount = () => {`
  `this.setState((prevState) => {`
    `return { count: prevState.count - 1}`
  `})`
`}`

Functional versus class-components in React