# React 17 -> 18

Main considerations:
- new root API
- automatic batching
- StrictMode behavior
- concurrent rendering foundations

Before:

```javascript
ReactDOM.render(<App />, document.getElementById("root"));
```

After:

```javascript
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));
root.render(<App />);
```

Re-test effects and side effects carefully in development StrictMode.
