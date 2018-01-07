# Stacks and Queues 

## Stacks 

### Describe Stacks 

Stacks are linear data structures. Linear data structures are made up of elements that are in a particular order, and are traversed in a specific way. The last item on the stack is the first item that is taken off the stack (LIFO). 

_Stacks are implemented with a set of functions._ 

- When an item is added to the stack, the operation is called `push`. 
- When an item is deleted and taken off the top of the stack, the operation is called `pop`. 
- If you want to look at the item on the top of the stack, the operation is called `top` or `peek`. 
- An `isEmpty` function checks whether or not a stack is empty. 
- The `size` function returns the number of items in the queue.

A stack is like a pile of airport security trays. The are stacked up from bottom to top. The person using the next tray takes the first one from the top.    

### 3 Common Uses for Stacks
- Undo/redo functionality 
- Saving and retrieving browser history 
- 


### Describe the general process of sorting a stack


Example Implementation (courtesy of [Roger Schmidt](https://github.com/rogerwschmidt))

```js
const LinkedList = require('../lib/linked-list.js')


class Stack {
  // constructor()
  //   create a new LinkedList to be the stack
  constructor(){
    this.stack = new LinkedList()
  }

  // length()
  //   returns the length of the stack
  length(){
    return this.stack.length;
  }

  // push(val)
  //   takes a value to store in the stack
  //   returns a reference to self for chaining
  push(val){
    this.stack.push(val);
    return this;
  }

  // pop()
  //   removes and return the value of the next item according to the rules
  //   of the stack
  pop(){
    return this.stack.pop();
  }

  // peek()
  //   return the value of the next item according to the rules
  //   of the stack
  //   does not change the stack
  peek(){
    return this.stack.get(this.stack.length - 1);
  }

  // isEmpty()
  //   return true if the queue is empty, false otherwise
  isEmpty(){
    return this.stack.length === 0;
  }
}

module.exports = Stack;
``` 



Resources 
- [CS50: Stacks](https://study.cs50.net/stacks)
- [BaseCS: Stacks and Overflows](https://medium.com/basecs/stacks-and-overflows-dbcf7854dc67)

## Queues 




Resources 