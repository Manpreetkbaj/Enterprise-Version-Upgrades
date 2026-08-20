# Class Components -> Hooks

Before:

```javascript
class Counter extends React.Component {
  state = { count: 0 };

  render() {
    return <button onClick={() =>
      this.setState({ count: this.state.count + 1 })
    }>{this.state.count}</button>;
  }
}
```

After:

```javascript
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count}
    </button>
  );
}
```

Do not convert every class component unless there is value in doing so.
