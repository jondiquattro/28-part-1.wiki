set state is the only way to update state after initial setup

setState() takes an object with the things we want to update.

after setState() is called, react does a process called reconciliation and react captures the changes and updates each component.

Avoid this.state ={key: value}

setState is asynchronous, so you have to manage how to manage it like a promise.



You can not call set stateState inside a function component, which is one of the main reasons to use a class component.

If you need state in your component you will have to utilize a class OR hoist (lift up) to the parent component and pass down the functional component via props.


Why should I use functional components?
-easier to read and test
-less code
-better OOP
-performance boost (no copying)