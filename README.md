# An Overview of React

This is a tour of React for people who already know JavaScript. If you don't, or you'd like a
refresher, start with [An Overview of JavaScript](https://github.com/glowkeeper/javascript-overview),
which this overview builds on. You don't need to know TypeScript, although near the end we look at
[adding it](#adding-typescript).

It won't teach you everything, but it should leave you knowing what there is to learn. It was written
with React 19.3 and React Router 8 in mind.

In the examples:

- a comment at the top of a block names the file that it belongs in
- `// renders: ...` shows the HTML that appears on the page
- `// = value` is the value of an expression

From [Loading Data](#loading-data) onwards, many of the examples belong to a small reading list app.

## Table of Contents

- [What is React?](#what-is-react)
- [Getting Started](#getting-started)
- [Components and JSX](#components-and-jsx)
- [Props and Composition](#props-and-composition)
- [State and Events](#state-and-events)
- [Rendering](#rendering)
- [Forms and Actions](#forms-and-actions)
- [Refs and Effects](#refs-and-effects)
- [Reducers and Context](#reducers-and-context)
- [Custom Hooks](#custom-hooks)
- [Loading Data](#loading-data)
- [Routing](#routing)
- [Testing](#testing)
- [Performance](#performance)
- [Beyond the Browser](#beyond-the-browser)
- [Adding TypeScript](#adding-typescript)
- [Where to Go Next](#where-to-go-next)
- [Licence](#licence)

## What is React?

[React](https://react.dev/) is a JavaScript library for building user interfaces. It came out of
Facebook (now Meta), and was released as open source in 2013.

Working with the
[DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) directly, you write
instructions: find this element, change its text, add a class, remove that child. As an app grows,
keeping the page in step with your data becomes hard.

React asks you to *describe* what the page should look like for the data you have now. When the data
changes, React asks for a new description, compares it with the last one, and makes whatever changes to
the DOM are needed. You'll see this summed up as *UI is a function of state*.

Descriptions are built from **components**: JavaScript functions that return a piece of user interface.
Small components are combined into bigger ones, and an app is a tree of them.

## Getting Started

You'll need [Node.js](https://nodejs.org/) 24.15 or later (or 22.22.2 or later in the version 22
series). [Vite](https://vite.dev/) is a build tool that will set up a React project for you:

```sh
npm create vite@latest reading-list -- --template react
cd reading-list
npm install
npm run dev
```

If it offers to install and start the project itself, you can let it. Open the address that it prints,
and edit `src/App.jsx`. The page updates as you save.

The files to know about are:

- `index.html`, the one HTML page, containing an empty `<div id="root">`
- `src/main.jsx`, which puts your app into that `div`
- `src/App.jsx`, your first component

A stripped-down `main.jsx` looks like this:

```jsx
// src/main.jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
    <StrictMode>
        <App />
    </StrictMode>,
);
```

React itself comes in two packages: `react`, for components, and `react-dom`, which connects them to a
web page. `StrictMode` adds some checks during development that help to find mistakes. To try the
examples, put them in files under `src`, and use them from `App`.

## Components and JSX

A component is a function whose name starts with a capital letter, and which returns something to show.

```jsx
// src/Welcome.jsx
export default function Welcome() {
    return <h1>Welcome</h1>;
}

// renders: <h1>Welcome</h1>
```

That HTML-like syntax is **JSX**. It isn't a string, and it isn't HTML. The build tool turns it into
JavaScript function calls that create plain objects describing what you want. Because it is an
expression, you can store it in a variable, pass it to a function or return it.

Curly braces let you drop back into JavaScript:

```jsx
// src/Cover.jsx
const book = { title: "Emma", author: "Jane Austen", year: 1815 };

export default function Cover() {
    const age = 2000 - book.year;

    return (
        <figure className="cover">
            <figcaption>
                {book.title} by {book.author.toUpperCase()}
            </figcaption>
            <p style={{ fontStyle: "italic" }}>{age} years old in 2000</p>
        </figure>
    );
}

// renders: <figure class="cover"><figcaption>Emma by JANE AUSTEN</figcaption><p style="font-style: italic;">185 years old in 2000</p></figure>
```

JSX differs from HTML in a few ways:

- Some attributes are named as they are in the DOM: `className` rather than `class`, and `htmlFor`
  rather than `for`. Most multi-word names use camel case, such as `tabIndex`.
- `style` takes an object. The double braces above are an object inside JavaScript braces.
- Every tag must be closed, including `<img />` and `<br />`.
- A component returns a single thing. To return several elements without adding a wrapper to the page,
  put them in a *fragment*, written `<>...</>`.
- Braces hold expressions, not statements, so there's no `if` or `for` inside them.

Anything you put in braces is treated as text, so a title containing `<script>` is displayed rather
than run.

## Props and Composition

Components become useful when you can give them information. What you write as attributes arrives in
the function as a single object, known as **props**. It's usual to destructure it.

```jsx
// src/Book.jsx
export default function Book({ title, author = "Unknown", year }) {
    return (
        <li>
            {title} ({year}), {author}
        </li>
    );
}
```

```jsx
// src/Shelf.jsx
import Book from "./Book.jsx";

export default function Shelf() {
    return (
        <ul>
            <Book title="Emma" author="Jane Austen" year={1815} />
            <Book title="Beowulf" year={1000} />
        </ul>
    );
}

// renders: <ul><li>Emma (1815), Jane Austen</li><li>Beowulf (1000), Unknown</li></ul>
```

Strings can be written in quotes. Anything else, such as a number, an array, an object or a function,
goes in braces.

Props are **read-only**. A component must never change them. Data flows one way, from parent to child,
which makes it much easier to work out where a value came from.

### Children

Whatever you put between a component's opening and closing tags arrives as a prop called `children`.
This lets you write components that wrap others without knowing what is inside.

```jsx
// src/Panel.jsx
export default function Panel({ heading, children }) {
    return (
        <section>
            <h2>{heading}</h2>
            {children}
        </section>
    );
}
```

```jsx
// src/About.jsx
import Panel from "./Panel.jsx";

export default function About() {
    return (
        <Panel heading="About">
            <p>A list of books.</p>
        </Panel>
    );
}

// renders: <section><h2>About</h2><p>A list of books.</p></section>
```

Building things out of other things like this is called **composition**, and it is how React code is
reused.

## State and Events

Props come from outside. **State** is a component's own memory: data that changes, and that should
change what's on screen when it does.

```jsx
// src/Counter.jsx
import { useState } from "react";

export default function Counter() {
    const [count, setCount] = useState(0);

    function handleClick() {
        setCount(count + 1);
    }

    return <button onClick={handleClick}>Read {count} times</button>;
}

// renders: <button>Read 0 times</button>
// after a click: <button>Read 1 times</button>
```

`useState` takes a starting value, and returns the current value and a function to change it. Calling
that function asks React to **render** again: to call your component once more, and update the page to
match.

Event handlers are props such as `onClick` and `onChange`. Pass the function itself. Writing
`onClick={handleClick()}` would call it while rendering.

Why not an ordinary variable? It would be set back to its starting value every time the function ran,
and changing it wouldn't tell React that anything had happened.

Functions starting with `use` are called **hooks**. They have [rules](#custom-hooks), the main one
being to call them at the top level of your component.

### State is a Snapshot

Within one render, a state variable never changes. Setting it affects the *next* render. If the new
value depends on the old one, pass a function instead. React queues the function and, when it processes
the queue, calls it with the latest value of that state, including the results of any updates queued
before it. What the function returns is the new value. So `setCount((c) => c + 1)` says: take whatever
the value is by then, and add one. The argument, `c`, comes from React, not from the `count` variable.

```jsx
// src/Snapshot.jsx
import { useState } from "react";

export default function Snapshot() {
    const [count, setCount] = useState(0);

    function addThreeBadly() {
        setCount(count + 1); // count is 0 here, so this asks for 1
        setCount(count + 1); // count is still 0
        setCount(count + 1); // and still 0
    }

    function addThree() {
        setCount((c) => c + 1);
        setCount((c) => c + 1);
        setCount((c) => c + 1);
    }

    return (
        <>
            <p>{count}</p>
            <button onClick={addThreeBadly}>Badly</button>
            <button onClick={addThree}>Properly</button>
        </>
    );
}

// renders: <p>0</p><button>Badly</button><button>Properly</button>
// after clicking Badly, the paragraph shows 1
// after then clicking Properly, it shows 4
```

### Objects and Arrays in State

React decides whether state has changed by checking whether you've given it a *different* value. If you
change an object or array in place, it's still the same one, so nothing happens. Make a new one instead.
[Spread](https://github.com/glowkeeper/javascript-overview#objects-and-this), and array methods that
return copies, are what you need.

```jsx
// src/Wishlist.jsx
import { useState } from "react";

export default function Wishlist() {
    const [wishes, setWishes] = useState(["Emma"]);

    function add() {
        // not wishes.push("Dune")
        setWishes([...wishes, "Dune"]);
    }

    function removeFirst() {
        setWishes(wishes.slice(1));
    }

    return (
        <>
            <p>{wishes.join(", ")}</p>
            <button onClick={add}>Add</button>
            <button onClick={removeFirst}>Remove first</button>
        </>
    );
}

// renders: <p>Emma</p><button>Add</button><button>Remove first</button>
// after clicking Add, the paragraph shows Emma, Dune
// after then clicking Remove first, it shows Dune
```

To change one item in an array, use `map`, returning a new object for that item and the existing ones
for the rest. Remember that spread makes a *shallow* copy, so copy each level that you change.

### Sharing State

Each use of a component has its own state. When two components need the same data, move the state up
into their closest shared parent, and pass it down as props, along with functions for changing it. This
is called *lifting state up*.

```jsx
// src/Search.jsx
import { useState } from "react";

function SearchBox({ query, onQueryChange }) {
    return (
        <input
            aria-label="Search"
            value={query}
            onChange={(event) => onQueryChange(event.target.value)}
        />
    );
}

function Results({ query }) {
    const titles = ["Emma", "Dune", "Kindred"];
    const matches = titles.filter((t) => t.toLowerCase().includes(query.toLowerCase()));

    return <p>{matches.join(", ")}</p>;
}

export default function Search() {
    const [query, setQuery] = useState("");

    return (
        <>
            <SearchBox query={query} onQueryChange={setQuery} />
            <Results query={query} />
        </>
    );
}

// after typing "du", the paragraph shows Dune
```

The `input` here is *controlled*: it shows whatever is in state, and each keystroke updates that state.

Notice that `matches` isn't state. It can be worked out from `query` while rendering. Keep as little in
state as you can, and calculate the rest.

## Rendering

### Conditions

Since JSX is made of expressions, ordinary JavaScript decides what appears.

```jsx
// src/Status.jsx
export default function Status({ unread }) {
    if (unread === undefined) {
        return null; // render nothing at all
    }

    return (
        <p>
            {unread === 0 ? "All read" : "Keep going"}
            {unread > 0 && <strong> {unread} left</strong>}
        </p>
    );
}

// <Status unread={0} /> renders: <p>All read</p>
// <Status unread={2} /> renders: <p>Keep going<strong> 2 left</strong></p>
```

`false`, `null` and `undefined` show nothing, but `0` is shown. So `{unread && <strong>...</strong>}`
would put a stray `0` on the page. Make the left-hand side a real boolean.

### Lists and Keys

To show a list, turn an array of data into an array of elements, usually with `map`.

```jsx
// src/Titles.jsx
const books = [
    { id: "a", title: "Emma" },
    { id: "b", title: "Dune" },
];

export default function Titles() {
    return (
        <ol>
            {books.map((book) => (
                <li key={book.id}>{book.title}</li>
            ))}
        </ol>
    );
}

// renders: <ol><li>Emma</li><li>Dune</li></ol>
```

Each item needs a `key` that identifies it among its neighbours, so that React can tell what has moved,
appeared or gone. Use an id from your data. An array index is a poor choice if the list can be
reordered or filtered, because state may then stick to the wrong item. A key made up during rendering,
such as `Math.random()`, is worse: every item looks new every time.

React remembers state according to a component's type and position in the tree. Changing its key tells
React that it is a different thing, which is a handy way to reset its state:
`<Editor key={book.id} book={book} />`.

### Keeping Components Pure

React expects rendering to be **pure**: given the same props and state, a component returns the same
result, and changes nothing that existed before it was called. React may call your component more often
than you expect. In development, `StrictMode` deliberately renders twice to expose components that
aren't pure.

Changes, such as saving something or talking to a server, belong in event handlers or, failing that, in
[effects](#refs-and-effects).

## Forms and Actions

You could control every input with state. Often it's simpler to let the form hold the values, and read
them when it's submitted. Give a form's `action` prop a function, and React calls it with a
[FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData) object.

```jsx
// src/AddTitle.jsx
import { useState } from "react";

export default function AddTitle() {
    const [titles, setTitles] = useState([]);

    function add(formData) {
        setTitles([...titles, formData.get("title")]);
    }

    return (
        <>
            <form action={add}>
                <label>
                    Title <input name="title" required />
                </label>
                <button>Add</button>
            </form>
            <p>{titles.join(", ")}</p>
        </>
    );
}

// after typing Emma and clicking Add, the paragraph shows Emma, and the input is empty
```

React clears the form once the action has succeeded. You'll also see the older approach,
`<form onSubmit={...}>`, where you call `event.preventDefault()` to stop the browser reloading the page.

Such functions are called **actions**, and they can be `async`. `useActionState` keeps track of what an
action returns, and whether it is still running.

```jsx
// src/Subscribe.jsx
import { useActionState } from "react";

async function subscribe(previousMessage, formData) {
    await new Promise((resolve) => setTimeout(resolve, 100)); // pretend to be a server
    const email = formData.get("email");

    return email.endsWith(".org") ? `Subscribed ${email}` : "Only .org addresses, sorry";
}

export default function Subscribe() {
    const [message, formAction, isPending] = useActionState(subscribe, "");

    return (
        <form action={formAction}>
            <input name="email" type="email" aria-label="Email" />
            <button disabled={isPending}>{isPending ? "Sending" : "Subscribe"}</button>
            <p role="status">{message}</p>
        </form>
    );
}

// submitting ada@example.org shows Sending, and then Subscribed ada@example.org
```

`useActionState` takes your function and a starting state, and returns three things:

- `message`, the current state: the starting value at first, then whatever your function last returned
- `formAction`, a wrapped version of your function, to give to the form
- `isPending`, which is `true` while the action is running

React supplies both of your function's arguments: the current state, and the form's data. So the first time
you submit the form, React calls `subscribe("", formData)` and sets `isPending`, and the button shows
*Sending*. When the function has finished, what it returned becomes `message`, and React renders again.
We don't use `previousMessage` here, but it must be there, so that `formData` comes second. You would
use it to build on the last result, such as to count attempts.

It's rather like a [reducer](#reducers-and-context): the old state and some input go in, and the new
state comes out. Unlike a reducer, an action can be `async`, and can do things such as talking to a
server.

Two related hooks are worth knowing about:
[useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus) lets a component inside a
form find out whether it's being submitted, and
[useOptimistic](https://react.dev/reference/react/useOptimistic) shows the expected result while you
wait for the real one.

## Refs and Effects

These two hooks are for stepping outside React's world.

### Refs

A **ref** is a box that survives from render to render. Changing what's in it, through its `current`
property, *doesn't* cause a render. The commonest use is to get hold of a DOM element.

```jsx
// src/FocusBox.jsx
import { useRef } from "react";

export default function FocusBox() {
    const inputRef = useRef(null);

    return (
        <>
            <input ref={inputRef} aria-label="Notes" />
            <button onClick={() => inputRef.current.focus()}>Start typing</button>
        </>
    );
}

// after clicking the button, the input has focus
```

A component of your own can accept `ref` as a prop and pass it on to an element. (Before React 19, this
needed a wrapper called `forwardRef`.) Don't read or write `current` while rendering.

### Effects

An **effect** keeps something outside React, such as a timer, a network connection or a third-party
widget, in step with your component. It runs after React has updated the page.

```jsx
// src/Clock.jsx
import { useEffect, useState } from "react";

export default function Clock() {
    const [seconds, setSeconds] = useState(0);

    useEffect(() => {
        const timer = setInterval(() => setSeconds((s) => s + 1), 1000);

        // the cleanup function undoes the effect
        return () => clearInterval(timer);
    }, []);

    return <p>{seconds} seconds</p>;
}

// renders: <p>0 seconds</p>
// after 2 seconds: <p>2 seconds</p>
```

The second argument lists the **dependencies**: the props, state and other values from the component
that the effect uses.

```jsx
// src/PageTitle.jsx
import { useEffect } from "react";

export default function PageTitle({ title }) {
    useEffect(() => {
        document.title = title;
    }, [title]); // run again only when title changes

    return null;
}
```

With `[]`, the effect runs when the component first appears. With no array at all, it runs after every
render. The cleanup runs before the effect runs again, and when the component is removed. In
development, `StrictMode` runs each new effect, cleans it up and runs it once more, so that a missing
cleanup shows itself.

Don't leave things out of the array to stop an effect running. The linter will warn you, and it's
usually right. Where part of an effect should read the latest values without causing it to run again,
see [useEffectEvent](https://react.dev/reference/react/useEffectEvent).

### You Might Not Need an Effect

Effects are overused. Before writing one, ask what it's for:

- To calculate something from props or state? Just calculate it while rendering.
- To respond to something the user did? Put the code in the event handler.
- To reset state when a prop changes? Give the component a `key`.

See [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect).

## Reducers and Context

### Reducers

When several event handlers change the same state in related ways, it can help to gather the changes
into one function, called a **reducer**. It takes the current state and an *action* describing what
happened, and returns the new state. (These are actions in a different sense from form actions.)

```js
// src/booksReducer.js
export function booksReducer(books, action) {
    switch (action.type) {
        case "added":
            return [...books, { id: action.id, title: action.title, read: false }];
        case "toggled":
            return books.map((b) => (b.id === action.id ? { ...b, read: !b.read } : b));
        case "removed":
            return books.filter((b) => b.id !== action.id);
        default:
            throw new Error(`Unknown action: ${action.type}`);
    }
}
```

```jsx
// src/Checklist.jsx
import { useReducer } from "react";
import { booksReducer } from "./booksReducer.js";

export default function Checklist() {
    const [books, dispatch] = useReducer(booksReducer, [
        { id: "a", title: "Emma", read: false },
    ]);

    return (
        <ul>
            {books.map((book) => (
                <li key={book.id}>
                    <label>
                        <input
                            type="checkbox"
                            checked={book.read}
                            onChange={() => dispatch({ type: "toggled", id: book.id })}
                        />
                        {book.title}
                    </label>
                </li>
            ))}
        </ul>
    );
}
```

`useReducer` takes your reducer and a starting state, and returns the current state and a `dispatch`
function. React creates `dispatch`, much as it creates the setting function that `useState` returns.
When you tick the box:

1. `onChange` calls `dispatch` with an action, `{ type: "toggled", id: "a" }`
2. React queues the action
3. React calls your reducer with the current state and that action
4. The reducer returns a new array, in which that book's `read` is flipped
5. React stores it and renders again, so the box is ticked

You never call the reducer yourself here, and `dispatch` returns nothing. With `useState`, you tell React
what the new state is. With a reducer, you tell it what happened, and the reducer works out the new
state.

A reducer is plain JavaScript, which makes it easy to read and to test. Like rendering, it must be pure.

### Context

Passing props down through many layers that don't use them is tedious. **Context** lets a component
make a value available to everything below it.

```jsx
// src/ThemeContext.js
import { createContext } from "react";

export const ThemeContext = createContext("light"); // used when nothing provides a value
```

```jsx
// src/Themed.jsx
import { useContext, useState } from "react";
import { ThemeContext } from "./ThemeContext.js";

function Badge() {
    const theme = useContext(ThemeContext);

    return <span className={theme}>New</span>;
}

function Toolbar() {
    return <Badge />; // nothing to pass on
}

export default function Themed() {
    const [theme, setTheme] = useState("light");

    return (
        <ThemeContext value={theme}>
            <Toolbar />
            <button onClick={() => setTheme("dark")}>Dark</button>
        </ThemeContext>
    );
}

// renders: <span class="light">New</span><button>Dark</button>
// after a click, the span's class is dark
```

In code written for versions before React 19, you'll see `<ThemeContext.Provider>`.

Context suits things that much of an app needs, such as a theme or the current user. Try passing props,
or using `children`, first. Reducers and context
[work well together](https://react.dev/learn/scaling-up-with-reducer-and-context): provide the state
and `dispatch` through context, and any component can use them.

## Custom Hooks

You can write your own hooks, to share *logic* between components. A custom hook is a function whose
name starts with `use`, and which calls other hooks.

```js
// src/useStoredState.js
import { useEffect, useState } from "react";

export function useStoredState(key, initialValue) {
    const [value, setValue] = useState(() => {
        // a function given to useState is only called for the first render
        const saved = localStorage.getItem(key);
        return saved === null ? initialValue : JSON.parse(saved);
    });

    useEffect(() => {
        localStorage.setItem(key, JSON.stringify(value));
    }, [key, value]);

    return [value, setValue];
}
```

```jsx
// src/Nickname.jsx
import { useStoredState } from "./useStoredState.js";

export default function Nickname() {
    const [name, setName] = useStoredState("name", "");

    return <input aria-label="Nickname" value={name} onChange={(e) => setName(e.target.value)} />;
}

// whatever you type is still there after reloading the page
```

Hooks share logic, not state: two components using `useStoredState` each have their own.

### The Rules of Hooks

- Call hooks only from components and other hooks.
- Call them at the top level: not inside conditions, loops or event handlers, and not after an early
  `return`.

React identifies each piece of state by the order of the calls, so the order must be the same on every
render. (The newer [use](https://react.dev/reference/react/use) function, which we meet below, is an
exception: it may be called conditionally.) `npm run lint` in a Vite project can check some of this, and
[eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks) checks much more.

## Loading Data

Now for the reading list. In the `public` directory of your project, put some data. Vite serves what's
there as it is.

```json
// public/books.json
[
    { "id": "emma", "title": "Emma", "author": "Jane Austen" },
    { "id": "dune", "title": "Dune", "author": "Frank Herbert" }
]
```

(JSON doesn't allow comments, so leave out that first line.) Then a function to fetch it:

```js
// src/api.js
export async function fetchBooks(signal) {
    const response = await fetch("/books.json", { signal });

    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    return response.json();
}
```

### With an Effect

A component can't be `async` in the browser, and rendering must be pure. One approach is to fetch in an
effect, and keep the result in state.

```jsx
// src/Library.jsx
import { useEffect, useState } from "react";
import { fetchBooks } from "./api.js";

export default function Library() {
    const [books, setBooks] = useState(null);
    const [error, setError] = useState(null);

    useEffect(() => {
        const controller = new AbortController();

        fetchBooks(controller.signal)
            .then(setBooks)
            .catch((e) => {
                if (!controller.signal.aborted) setError(e);
            });

        // abandon the request if we're no longer interested
        return () => controller.abort();
    }, []);

    if (error) return <p role="alert">Couldn't load books: {error.message}</p>;
    if (!books) return <p>Loading...</p>;

    return (
        <ul>
            {books.map((book) => (
                <li key={book.id}>{book.title}</li>
            ))}
        </ul>
    );
}

// renders: <p>Loading...</p>
// then: <ul><li>Emma</li><li>Dune</li></ul>
```

This is worth understanding, but it's a lot of work to get right, and it still doesn't cache anything
or avoid chains of requests, where a child can't start fetching until its parent has finished. In real
apps, data is usually loaded by a router (see [below](#routing)), a framework or a library such as
[TanStack Query](https://tanstack.com/query/latest).

### With Suspense

React can also wait for you. `use` reads the value of a promise. Until it arrives, React shows the
fallback of the nearest `Suspense` component above. If the promise is rejected, the error goes to the
nearest **error boundary**.

```jsx
// src/ErrorBoundary.jsx
import { Component } from "react";

export default class ErrorBoundary extends Component {
    state = { error: null };

    static getDerivedStateFromError(error) {
        return { error };
    }

    render() {
        if (this.state.error) {
            return <p role="alert">Something went wrong: {this.state.error.message}</p>;
        }

        return this.props.children;
    }
}
```

```jsx
// src/SuspenseLibrary.jsx
import { Suspense, use, useState } from "react";
import { fetchBooks } from "./api.js";
import ErrorBoundary from "./ErrorBoundary.jsx";

function BookTitles({ booksPromise }) {
    const books = use(booksPromise);

    return (
        <ul>
            {books.map((book) => (
                <li key={book.id}>{book.title}</li>
            ))}
        </ul>
    );
}

export default function SuspenseLibrary() {
    // the promise must be created once, and not afresh each time BookTitles renders
    const [booksPromise] = useState(() => fetchBooks());

    return (
        <ErrorBoundary>
            <Suspense fallback={<p>Loading...</p>}>
                <BookTitles booksPromise={booksPromise} />
            </Suspense>
        </ErrorBoundary>
    );
}
```

The loading and error states have moved out of the component that shows the data.

An error boundary catches errors thrown while rendering anything below it, but not those thrown in
event handlers. It is the one thing that still needs a **class component**. Before hooks arrived in
2019, classes were how components got state, so you'll meet them in older code. Many projects use
[react-error-boundary](https://github.com/bvaughn/react-error-boundary) rather than writing their own.

`Suspense` also works with `lazy`, which loads a component's code only when it's first needed:
`const Chart = lazy(() => import("./Chart.jsx"));`.

## Routing

A React app is one HTML page. A **router** makes it behave like many, showing different components for
different URLs, so that links, bookmarks and the back button work. React doesn't include one. The best
known is [React Router](https://reactrouter.com/):

```sh
npm install react-router
```

Older code imports from `react-router-dom`. That package is gone as of version 8.

React Router can be used in three [modes](https://reactrouter.com/start/modes), each doing more for you
than the last:

- **Declarative** matches URLs to components
- **Data** also loads and saves data for each route
- **Framework** takes over the whole project

We'll build the same small app in the first two.

### Pretend Back End

Our app needs somewhere to keep books. This module stands in for a server. It forgets any changes when
you reload the page.

```js
// src/store.js
let books = [
    { id: "emma", title: "Emma", author: "Jane Austen" },
    { id: "dune", title: "Dune", author: "Frank Herbert" },
];

const delay = () => new Promise((resolve) => setTimeout(resolve, 50));

export async function getBooks() {
    await delay();
    return books;
}

export async function getBook(id) {
    await delay();
    return books.find((book) => book.id === id);
}

export async function addBook(title) {
    await delay();
    const book = { id: crypto.randomUUID(), title, author: "Unknown" };
    books = [...books, book];
    return book;
}
```

### Declarative Mode

Routes are components. Wrap your app in a `BrowserRouter`, and say what to show for each path.

```jsx
// src/declarative/App.jsx
import { BrowserRouter, Route, Routes } from "react-router";
import Layout from "./Layout.jsx";
import BookList from "./BookList.jsx";
import BookPage from "./BookPage.jsx";

export function AppRoutes() {
    return (
        <Routes>
            <Route path="/" element={<Layout />}>
                <Route index element={<BookList />} />
                <Route path="books/:bookId" element={<BookPage />} />
                <Route path="*" element={<p>Page not found</p>} />
            </Route>
        </Routes>
    );
}

export default function App() {
    return (
        <BrowserRouter>
            <AppRoutes />
        </BrowserRouter>
    );
}
```

The routes are *nested*. `Layout` is always shown, and whichever child route matches appears where it
puts `Outlet`. An `index` route is what appears at the parent's own path, `:bookId` matches any value,
and `*` catches everything else.

```jsx
// src/declarative/Layout.jsx
import { NavLink, Outlet } from "react-router";

export default function Layout() {
    return (
        <>
            <nav>
                <NavLink to="/">Books</NavLink>
            </nav>
            <main>
                <Outlet />
            </main>
        </>
    );
}
```

Use `Link`, or `NavLink`, rather than `<a>`, so that the page isn't reloaded. `NavLink` also knows when
it points at the current page, and gives itself the class `active`.

```jsx
// src/declarative/BookList.jsx
import { useEffect, useState } from "react";
import { Link } from "react-router";
import { getBooks } from "../store.js";

export default function BookList() {
    const [books, setBooks] = useState(null);

    useEffect(() => {
        let ignore = false;

        getBooks().then((result) => {
            if (!ignore) setBooks(result);
        });

        return () => {
            ignore = true;
        };
    }, []);

    if (!books) return <p>Loading...</p>;

    return (
        <ul>
            {books.map((book) => (
                <li key={book.id}>
                    <Link to={`/books/${book.id}`}>{book.title}</Link>
                </li>
            ))}
        </ul>
    );
}
```

`useParams` gives you the parts of the URL that matched.

```jsx
// src/declarative/BookPage.jsx
import { useEffect, useState } from "react";
import { useNavigate, useParams } from "react-router";
import { getBook } from "../store.js";

export default function BookPage() {
    const { bookId } = useParams();
    const navigate = useNavigate();
    const [result, setResult] = useState(null);

    useEffect(() => {
        let ignore = false;

        getBook(bookId).then((book) => {
            if (!ignore) setResult({ bookId, book });
        });

        return () => {
            ignore = true;
        };
    }, [bookId]);

    // until the result matches the URL, we're still loading
    if (result?.bookId !== bookId) return <p>Loading...</p>;
    if (!result.book) return <p>No such book</p>;

    return (
        <article>
            <h1>{result.book.title}</h1>
            <p>{result.book.author}</p>
            <button onClick={() => navigate("/")}>Back</button>
        </article>
    );
}
```

`useNavigate` changes the URL from code. Prefer a link where a link will do.

This works, but look at how much of `BookList` and `BookPage` is about fetching. Each component must
manage waiting, stale results and missing data, and nothing starts loading until the component has
appeared.

### Data Mode

In data mode, routes are objects, created outside your components. Because the router knows about them
before rendering, it can fetch a route's data first.

```jsx
// src/data/routes.jsx
import { addBook, getBook, getBooks } from "../store.js";
import Layout from "./Layout.jsx";
import BookList from "./BookList.jsx";
import BookPage from "./BookPage.jsx";
import ErrorPage from "./ErrorPage.jsx";

export const routes = [
    {
        path: "/",
        Component: Layout,
        ErrorBoundary: ErrorPage,
        HydrateFallback: () => <p>Loading...</p>, // shown while the first page loads
        children: [
            {
                index: true,
                loader: async () => ({ books: await getBooks() }),
                action: async ({ request }) => {
                    const formData = await request.formData();
                    const title = formData.get("title").trim();

                    if (!title) return { error: "A title is needed" };

                    await addBook(title);
                    return null;
                },
                Component: BookList,
            },
            {
                path: "books/:bookId",
                loader: async ({ params }) => {
                    const book = await getBook(params.bookId);

                    if (!book) {
                        throw new Response("No such book", { status: 404 });
                    }

                    return { book };
                },
                Component: BookPage,
            },
        ],
    },
];
```

A **loader** runs before its route is shown. An **action** handles a form submitted to its route. When
an action finishes, React Router runs the loaders again, so the page shows the new data without any
state for you to manage.

```jsx
// src/data/App.jsx
import { createBrowserRouter } from "react-router";
import { RouterProvider } from "react-router/dom";
import { routes } from "./routes.jsx";

const router = createBrowserRouter(routes); // once, outside any component

export default function App() {
    return <RouterProvider router={router} />;
}
```

`Layout` is almost as before. `useNavigation` lets it show that something is on the way.

```jsx
// src/data/Layout.jsx
import { NavLink, Outlet, useNavigation } from "react-router";

export default function Layout() {
    const navigation = useNavigation();

    return (
        <>
            <nav>
                <NavLink to="/">Books</NavLink>
            </nav>
            <main aria-busy={navigation.state !== "idle"}>
                <Outlet />
            </main>
        </>
    );
}
```

The pages become much simpler. `useLoaderData` gives what the loader returned, and `useActionData` what
the action returned.

```jsx
// src/data/BookList.jsx
import { Form, Link, useActionData, useLoaderData } from "react-router";

export default function BookList() {
    const { books } = useLoaderData();
    const result = useActionData();

    return (
        <>
            <ul>
                {books.map((book) => (
                    <li key={book.id}>
                        <Link to={`/books/${book.id}`}>{book.title}</Link>
                    </li>
                ))}
            </ul>
            <Form method="post">
                <label>
                    Title <input name="title" />
                </label>
                <button>Add</button>
                {result?.error && <p role="alert">{result.error}</p>}
            </Form>
        </>
    );
}
```

React Router's `Form` is a different thing from the `<form action={...}>` that we saw
[earlier](#forms-and-actions). It sends the data to the route's action.

```jsx
// src/data/BookPage.jsx
import { Link, useLoaderData } from "react-router";

export default function BookPage() {
    const { book } = useLoaderData();

    return (
        <article>
            <h1>{book.title}</h1>
            <p>{book.author}</p>
            <Link to="/">Back</Link>
        </article>
    );
}
```

There's no loading state and no check for a missing book. Errors thrown by loaders, actions or
rendering go to the nearest route with an `ErrorBoundary`, as do URLs that match nothing.

```jsx
// src/data/ErrorPage.jsx
import { isRouteErrorResponse, Link, useRouteError } from "react-router";

export default function ErrorPage() {
    const error = useRouteError();
    const message = isRouteErrorResponse(error)
        ? `${error.status}: ${error.data}`
        : "Something went wrong";

    return (
        <>
            <p role="alert">{message}</p>
            <Link to="/">Home</Link>
        </>
    );
}
```

An error here replaces the whole of `Layout`, since that's the route with the boundary. Give a child
route its own `ErrorBoundary` to keep the surrounding page.

### Which Mode?

Declarative mode is fine when you only need URLs to choose components, or when something else looks
after your data. Data mode earns its extra setup once pages load and save things.

[Framework mode](https://reactrouter.com/start/framework/installation) builds on data mode, adding
conventions for your files, automatic splitting of your code and rendering on a server. It is set up
differently, so you'd normally choose it when starting a project.

## Testing

[Vitest](https://vitest.dev/) runs tests, and understands your Vite project.
[React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) renders
components so that you can examine them. Since there's no browser, [jsdom](https://github.com/jsdom/jsdom)
imitates one.

```sh
npm install --save-dev vitest jsdom @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom
```

Tell Vite how to run tests:

```js
// vite.config.js
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

export default defineConfig({
    plugins: [react()],
    test: {
        environment: "jsdom",
        setupFiles: "./src/setupTests.js",
    },
});
```

```js
// src/setupTests.js
import "@testing-library/jest-dom/vitest"; // adds checks such as toBeInTheDocument
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(cleanup); // remove what each test rendered
```

Then add `"test": "vitest"` to the `scripts` in `package.json`, and run `npm test`. It watches your
files, and runs the tests again when they change.

### A First Test

Test what someone using your app would see and do, rather than how a component works inside. Then you
can rewrite the inside without rewriting the test.

```jsx
// src/Counter.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, test } from "vitest";
import Counter from "./Counter.jsx";

test("counts each reading", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(screen.getByRole("button"));

    expect(screen.getByRole("button")).toHaveTextContent("Read 1 times");
});
```

The pattern is to render, act and then check.

### Finding Things

Prefer queries that match how people find things: `getByRole` (with a `name`, such as the text on a
button), `getByLabelText` and `getByText`. As a bonus, if you can't find something this way, someone
using a screen reader may not be able to either.

The start of a query's name says what happens if there's nothing there:

- `getBy...` fails at once
- `queryBy...` returns `null`, for checking that something is absent
- `findBy...` returns a promise, and waits for it to appear

### Faking the Server

Tests shouldn't depend on a real server. For `Library`, we can replace `fetch` with a function of our
own.

```jsx
// src/Library.test.jsx
import { render, screen } from "@testing-library/react";
import { afterEach, expect, test, vi } from "vitest";
import Library from "./Library.jsx";

afterEach(() => vi.unstubAllGlobals());

test("lists the books from the server", async () => {
    vi.stubGlobal("fetch", async () => Response.json([{ id: "1", title: "Kindred" }]));

    render(<Library />);

    expect(await screen.findByText("Kindred")).toBeInTheDocument();
    expect(screen.queryByText("Loading...")).not.toBeInTheDocument();
});

test("reports a failure", async () => {
    vi.stubGlobal("fetch", async () => new Response(null, { status: 500 }));

    render(<Library />);

    expect(await screen.findByRole("alert")).toHaveTextContent("HTTP 500");
});
```

For anything bigger, [Mock Service Worker](https://mswjs.io/) intercepts requests, so your code doesn't
need to know that it's being tested.

### Testing Routes

Components that use the router need one around them. A **memory router** keeps the URL in memory, and
lets you start wherever you like.

```jsx
// src/data/routes.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { createMemoryRouter } from "react-router";
import { RouterProvider } from "react-router/dom";
import { expect, test } from "vitest";
import { routes } from "./routes.jsx";

function renderAt(path) {
    const router = createMemoryRouter(routes, { initialEntries: [path] });
    render(<RouterProvider router={router} />);
    return userEvent.setup();
}

test("goes from the list to a book", async () => {
    const user = renderAt("/");

    await user.click(await screen.findByRole("link", { name: "Dune" }));

    expect(await screen.findByRole("heading", { name: "Dune" })).toBeInTheDocument();
});

test("adds a book", async () => {
    const user = renderAt("/");

    await user.type(await screen.findByLabelText("Title"), "Kindred");
    await user.click(screen.getByRole("button", { name: "Add" }));

    expect(await screen.findByRole("link", { name: "Kindred" })).toBeInTheDocument();
});

test("explains that a book is missing", async () => {
    renderAt("/books/nothing");

    expect(await screen.findByRole("alert")).toHaveTextContent("404: No such book");
});
```

Notice that these tests use the app's real routes, so they check the loaders, actions and pages
together. (The pretend store is shared by the tests in a file, so the book that one adds is still there
for the next.)

For the declarative version, wrap `AppRoutes` in a `MemoryRouter`:

```jsx
// src/declarative/App.test.jsx
import { render, screen } from "@testing-library/react";
import { MemoryRouter } from "react-router";
import { expect, test } from "vitest";
import { AppRoutes } from "./App.jsx";

test("shows a book", async () => {
    render(
        <MemoryRouter initialEntries={["/books/emma"]}>
            <AppRoutes />
        </MemoryRouter>,
    );

    expect(await screen.findByRole("heading", { name: "Emma" })).toBeInTheDocument();
});
```

Tests like these don't run in a real browser. For testing whole journeys that way, see
[Playwright](https://playwright.dev/).

## Performance

When a component's state changes, React renders it again, along with everything below it. That is
usually fast enough, because rendering only produces descriptions, and the DOM is changed only where
they differ. Measure before optimising: the
[React Developer Tools](https://react.dev/learn/react-developer-tools) include a profiler.

When something is slow, these let React skip work:

- `memo` wraps a component, so that it isn't rendered again if its props haven't changed
- `useMemo` remembers the result of a calculation
- `useCallback` remembers a function, so that it doesn't count as a changed prop

Writing these by hand is fiddly and easy to get wrong. The
[React Compiler](https://react.dev/learn/react-compiler) is a build step that does it for you, provided
that your components follow the rules, such as being pure. To add it to a Vite project, see its
[installation guide](https://react.dev/learn/react-compiler/installation).

Other tools keep the page responsive while work is going on. `useTransition` marks an update as one
that can be interrupted, and `useDeferredValue` lets part of the page lag a little behind.

## Beyond the Browser

Everything so far runs in the browser. It starts with an empty page, and shows nothing until your
JavaScript has arrived. React can also run elsewhere:

- **Server rendering** produces HTML on a server, so there is something to see sooner. React then
  *hydrates* it in the browser, attaching your event handlers.
- **Static generation** does the same when the site is built.
- **Server Components** run only on a server (or at build time). They can be `async` and read data
  directly, and their code is never sent to the browser. Components that need state or events are
  marked with `"use client"`.
- [React Native](https://reactnative.dev/) uses React to build apps for phones.

You'd rarely set the first three up yourself. A **framework** does it for you, along with routing and
data loading. The React team
[recommends starting new apps with one](https://react.dev/learn/creating-a-react-app), such as
[Next.js](https://nextjs.org/) or React Router in framework mode. We've used Vite on its own because it
leaves less between you and React.

## Adding TypeScript

Nothing so far has needed [TypeScript](https://www.typescriptlang.org/), which adds types to
JavaScript. Many React projects use it, and here's why. Remember `Book`?

```jsx
<Book titel="Emma" year="long ago" />
```

Plain React accepts this without complaint, and shows a book with no title. You find out when you, or
someone else, notices. With TypeScript, your editor points at the mistake as you type it.

This section shows how the things you've met look with types.
[An Overview of TypeScript](https://github.com/glowkeeper/typescript-overview) explains the language
itself. (React once checked props with something called `propTypes`. React 19 ignores it.)

### Setting Up

For a new project, use the TypeScript template:

```sh
npm create vite@latest reading-list-ts -- --template react-ts
```

Files containing JSX end in `.tsx`, and others in `.ts`. Note that `npm run dev` removes the types
**without checking them**. Your editor shows errors, and `npm run build` checks the whole project.

In the examples below, a commented-out line ending `// error: ...` is a deliberate mistake.

### Props and Children

Describe a component's props, and TypeScript checks every use of it.

```tsx
// src/Book.tsx
import type { ReactNode } from "react";

interface BookProps {
    title: string;
    year: number;
    author?: string; // optional
    children?: ReactNode; // anything that React can show
}

export default function Book({ title, author = "Unknown", year, children }: BookProps) {
    return (
        <li>
            {title} ({year}), {author} {children}
        </li>
    );
}
```

```tsx
// src/Shelf.tsx
import Book from "./Book.tsx";

// const typo = <Book titel="Emma" year={1815} />; // error: Type '{ titel: string; year: number; }' is not assignable
// const vague = <Book title="Emma" year="long ago" />; // error: Type 'string' is not assignable to type 'number'
// const undated = <Book title="Emma" />; // error: Property 'year' is missing

export default function Shelf() {
    return (
        <ul>
            <Book title="Emma" year={1815} />
        </ul>
    );
}
```

### State, Events and Refs

Often there's nothing to write, because TypeScript infers the type. You need to say more when the
starting value doesn't tell the whole story.

```tsx
// src/Notes.tsx
import { useRef, useState, type ChangeEvent } from "react";

export default function Notes() {
    const [count, setCount] = useState(0); // inferred: a number
    const [notes, setNotes] = useState<string[]>([]); // [] alone says too little
    const inputRef = useRef<HTMLInputElement>(null);

    // setCount("one"); // error: Argument of type 'string' is not assignable

    // a handler written on its own needs the event's type
    function handleChange(event: ChangeEvent<HTMLInputElement>) {
        setCount(event.target.value.length);
    }

    function save() {
        // current is null until the input is on the page, hence the ?
        setNotes([...notes, inputRef.current?.value ?? ""]);
    }

    return (
        <>
            <input ref={inputRef} aria-label="Note" onChange={handleChange} />
            {/* written in place, the type of event is inferred */}
            <button onClick={(event) => event.currentTarget.blur()}>Done</button>
            <button onClick={save}>Save</button>
            <p>
                {count} characters, {notes.length} notes
            </p>
        </>
    );
}
```

### Typed Reducers

Here TypeScript really helps. Describe the possible actions as a union, and it checks both the reducer
and every call to `dispatch`.

```ts
// src/booksReducer.ts
export interface Book {
    id: string;
    title: string;
    read: boolean;
}

export type Action =
    | { type: "added"; id: string; title: string }
    | { type: "toggled"; id: string }
    | { type: "removed"; id: string };

export function booksReducer(books: Book[], action: Action): Book[] {
    switch (action.type) {
        case "added":
            // here, and only here, TypeScript knows that there is a title
            return [...books, { id: action.id, title: action.title, read: false }];
        case "toggled":
            return books.map((b) => (b.id === action.id ? { ...b, read: !b.read } : b));
        case "removed":
            return books.filter((b) => b.id !== action.id);
    }
}

// booksReducer([], { type: "remove", id: "a" }); // error: Type '"remove"' is not assignable
```

There's no `default` case. If you add a kind of action and forget to handle it, TypeScript complains
that the function might not return a value.

### Typed Context

A context often has no sensible default. A small hook can deal with that in one place.

```tsx
// src/UserContext.ts
import { createContext, useContext } from "react";

export interface User {
    name: string;
}

export const UserContext = createContext<User | null>(null);

export function useUser(): User {
    const user = useContext(UserContext);

    if (!user) {
        throw new Error("No user has been provided");
    }

    return user; // a User, never null
}
```

### Data from Outside

Types vanish before your code runs, so they can't check what a server sends. Treat it as `unknown`, and
check it as it arrives, either by hand or with a library such as [Zod](https://zod.dev/)
(`npm install zod`).

```ts
// src/api.ts
import * as z from "zod";

const BookSchema = z.object({
    id: z.string(),
    title: z.string(),
    author: z.string(),
});

// one description gives both the runtime check and the type
export type Book = z.infer<typeof BookSchema>;

export async function fetchBooks(signal?: AbortSignal): Promise<Book[]> {
    const response = await fetch("/books.json", { signal });

    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    return z.array(BookSchema).parse(await response.json());
}
```

### Routes

URL parameters might be missing, as far as the types know, so `useParams` gives you
`string | undefined`. For loader data, tell `useLoaderData` which loader it came from.

```tsx
// src/BookPage.tsx
import { useLoaderData, useParams, type LoaderFunctionArgs } from "react-router";

export async function loader({ params }: LoaderFunctionArgs) {
    return { id: params.bookId ?? "", title: "Emma" };
}

export default function BookPage() {
    const { bookId } = useParams(); // type: string | undefined
    const book = useLoaderData<typeof loader>();
    // book.author; // error: Property 'author' does not exist

    return (
        <h1>
            {book.title} ({bookId})
        </h1>
    );
}
```

That's a promise on your part: nothing checks that the route really uses that loader. Framework mode
can generate these types for you.

For more, see [React: Using TypeScript](https://react.dev/learn/typescript).

## Where to Go Next

- [react.dev](https://react.dev/learn) is the official guide and reference, with interactive examples
- [Thinking in React](https://react.dev/learn/thinking-in-react) shows how to design an app from components
- [Tic-Tac-Toe](https://react.dev/learn/tutorial-tic-tac-toe) is a good first project
- [React Router](https://reactrouter.com/) documents all three modes
- [Testing Library](https://testing-library.com/docs/queries/about) explains how to choose queries
- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) is worth reading early
- [View Transitions](https://react.dev/reference/react/ViewTransition) and
  [Activity](https://react.dev/reference/react/Activity) are among React's newer features
- [An Overview of TypeScript](https://github.com/glowkeeper/typescript-overview) goes further into types

## Licence

© 2026 Steve Huckle. This overview is licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). You're welcome to share and adapt it, provided you give credit. The full text is in
[LICENSE](LICENSE).

[An Overview of JavaScript](https://github.com/glowkeeper/javascript-overview) and
[An Overview of TypeScript](https://github.com/glowkeeper/typescript-overview), linked above, are
separate works with their own licences.
