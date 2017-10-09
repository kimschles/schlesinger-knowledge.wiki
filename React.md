# React

## Components
- A react component is a function that returns _one_ React element
- React component names should be capitalized (i.e. Greeting)

An example of a React Component:
```js
import React from 'react';

const SayHello = () => {
  return (
    <h1>Hello!</h1>
  )
};

export default SayHello
```

## React Elements
- Make a component a self-closing HTML tag

```js
import React from 'react';
import SayHello from './SayHello';

const wrapper = () => {
  return(
    <div>
    <SayHello />
    </div>
  )
}

export default Wrapper
```
