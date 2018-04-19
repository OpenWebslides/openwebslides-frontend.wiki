# Redux actions best practices naming conventions

## Types of actions

In general, redux actions in this app can be divided in two types:

### Actions processed by a reducer 

These directly change the state object and should not have side effects. Generally, an action of a certain type should only be processed by a single reducer. 

For example, `todoList.actions.addItemToState(text, checked);`, which would add a todo list item with the given text and checked status to the state. It should do nothing more than that.

### Actions processed by a saga

These either have side effects or involve asynchronous code. They should never change the state directly; instead, they should `put()` reducer actions which then change the state. As with reducer actions, a saga action of a certain type should only be processed by a single saga.

Because sagas can be used for two purposes (slide effects / asynchronous code), saga actions can again be divided into two types:

#### API saga actions

API saga actions 


#### Task saga actions

## Best practices

- Note that even though it's possible to have a single action processed by a saga as well as a reducer, or by multiple sagas / reducers, this is not a good idea since it makes the app more difficult to read / debug.
- For the same reason, the different saga action types should stay strictly separate. I.e. 

contentItems.actions.addToState();
contentItems.actions.editInState();
contentItems.actions.removeFromState();
contentItems.actions.setInState();

contentItems.actions.add();
contentItems.actions.edit();
contentItems.actions.remove();
contentItems.actions.move();

contentItems.actions.apiPost();
contentItems.actions.apiPut();


## Naming conventions

The purpose of this naming convention is that it should be obvious based on the name of the action where it can be used and how it will be processed.

### Reducer actions naming convention




### Saga actions naming convention

