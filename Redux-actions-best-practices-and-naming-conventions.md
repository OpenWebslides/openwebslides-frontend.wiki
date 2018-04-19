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

As the name implies, API saga actions trigger some form of communication with the backend API. An API saga should only be concerned with making API calls and processing the response. It should not cause further side effects. If side effects are necessary, we should first dispatch a task saga action, which would `put()` an api saga action and then handles further side effects. 

For example, the saga that processes a `todoList.actions.apiFetchItems()` action should also process the response to its API call by doing `put(setItemsInState())` in order to persist the result of the API call in the state. It should *not* do things such as removing existing todo list items. In case such a side effect is necessary, a task saga action should be used instead. For example, `todoList.actions.replaceItemsWithLatest()`, which would first `put(removeAllItemsFromState())` in order to clear the todo list, then `put(apiFetchItems())` in order to fetch the new ones and set them in the state.

#### Task saga actions

Taks saga actions trigger sagas that cause side effects (or can be changed to cause side effects in the future, even if they don't right now). Most of the actions that are called directly from the user interface will be task saga actions. For example, the saga that processes a `todoList.actions.remove(id)` action would probably first `put(apiRemoveItem(id))` and then `put(removeItemFromState(id))`. (Note that apiRemoveSaga should not `put(removeItemFromState(id))` itself, since the removal is the reason for the API call, not a response to it.)


## Naming conventions

The purpose of this naming convention is that it should be obvious based on the name of the action where it can be used and how it will be processed.

### Reducer actions naming convention

Reducer action should be named after the effect they have on the state. For example, a reducer action that adds a todo item to the state should be named `todoList.actions.addItemToState()`, with action constant `ADD_ITEM_TO_STATE`.

In most modules, reducer actions will be named pretty similar to each other. Some guidelines for frequently used action names:
- `addToState`
- `editInState`
- `removeFromState`
- `setInState`

#TODO explain examples, guidelines for adding/editing/removing items

### Saga actions naming convention

#TODO


## Best practices

- Note that even though it's possible to have a single action processed by a saga as well as a reducer, or by multiple sagas / reducers, this is not a good idea since it makes the app more difficult to read / debug.
- For the same reason, the different saga action types should stay strictly separate, i.e. an api saga should not cause side effects and a task saga should not directly make API calls.
- Actions called from the UI should be limited to task saga actions as much as possible, even if there aren't currently any side effects. Reducer and api saga actions should mainly be called from inside task saga actions. This will make it easier to add side effects later on, because if everything already flows through the task saga, the task saga will be the only place that needs to be updated.  
For example, say that the app is under development and there is no API connection yet. If the actions that are dispatched from the UI are reducer actions (e.g. `todoList.actions.addItemToState()`), and then a backend is added and we want to communicate all todo list changes to it, we would either have to process the ADD_ITEM_TO_STATE action with an API saga (bad for readability / debugging, see above) or change all `todoList.actions.addItemToState()` actions dispatched from the UI to `todoList.actions.addItem()` (a task saga action which updates the state as well as the API, through putting API saga actions). It would have been much more future-proof to use `todoList.actions.addItem()` everywhere from the start, even if all it does in the beginning is pass its parameters to `todoList.actions.addItemToState()` without causing further side effects. That way, we can easily add the API call (and other side effects) when it becomes necessary.
