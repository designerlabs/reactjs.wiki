Welcome to the reactjs wiki!

React - A Javascript "Library" for building UI, so its not a "framework"

**Let me create a basic React Components**
`const Button = () => {`
  `return ({`
     `<button>Go</button>`
  `})`
`};`
 `ReactDOM.render(<button />, mountNode)`

**Let me create a dynamic label from React Components**
`const Button = (props) => {`
  `return ({`
     `<button>{props.label}</button>`
  `})`
`};`
 `ReactDOM.render(<button label="Do"/>, mountNode)`
