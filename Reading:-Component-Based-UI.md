# JSX
Is a syntax extension to JavaScript that produces React elements.

* You can use ReactDOM.render() to render elements to the DOM
* React elements are immutable and its children or attributes can't be changed once you create it

Ticking clock example:
```function tick() {
  const element = (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
  ReactDOM.render(element, document.getElementById('root'));
}

setInterval(tick, 1000);
