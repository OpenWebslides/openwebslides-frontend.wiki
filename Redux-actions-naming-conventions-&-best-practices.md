# Redux actions naming conventions & best practices

The purpose of this naming convention for actions is that it should be obvious based on the name of the action where it can be used and how it will be processed.

In general, redux actions in this app can be divided in two types:


## Actions processed by a reducer 

These directly change the state object and should not have side effects. Generally, an action of a certain type should only be processed by a single reducer. (Note that even though it is entirely possible to have a single action processed by multiple reducers in order to affect multiple parts of the state, this makes the code less easy to read / debug and it should be avoided in favor of using task sagas, described below.)

For example, `todoList.actions.addItemToState(text, checked);`, which would add a todo list item with the given text and checked status to the state. It should not affect other parts of the state or cause side effects that are not immediately clear from the action name, in order to maximize reusability of the action.

### Naming convention for reducer actions

Reducer action should be named after the effect they have on the state. For example, a reducer action that adds a todo item to the state should be named `todoList.actions.addItemToState()`, with action constant `ADD_ITEM_TO_STATE`. Because the purpose of a reducer action is to change the state in some way, their names should always end in -`State` (as seen in the examples below). The effect of a reducer action should be immediately obvious from its name, so that developers can easily reuse it without having to read the reducer code.

In most modules, reducer actions will be named pretty similar to each other. Some guidelines for frequently used action names:

- `addToState(prop1, prop2, ...)`:  
  Add something to the state. It should take the props of whatever object needs to be added as separate parameters (as opposed to taking the entire object). That way, it is clear to developers which props are required and which are optional, and it enables the IDE's code completion feature to be used.
- `editInState(id, prop1, prop2, ...)`:  
  Edit an object that is already present in the state. Its first parameter should be the id of whatever objects needs to be edited. Similar to the `addToState()` action, it should take the edited props as separate parameters.
- `removeFromState(id)`  
  Remove a part of the state. Its only parameter should be the id of whatever object needs to be removed.
- `setInState(object)`  
  Takes an entire object and sets it in the state. Should mainly be used for restoring state from localStorage / an API, not for adding entirely new objects, since that way we would lose out on parameter validation / default prop values set by an `addToState()` action.

Depending on how the module is structured, its state might consist entirely out of an `id -> object` mapping, or it could have sub items. Reducer actions should be named accordingly. For example, a todo list could be structured in the following ways:

- Module `todoItems`:  
  State consists of a `byId` object. Actions should be named as described above.
- Module `todoList`:  
  State constists of an `itemsById` object and potentially other things as well. Reducer action names should make it clear what part of the state they are affecting. I.e. `addItemToState()`, `editItemInState()`, `removeItemFromState()`, `setItemInState()`. This leaves room for adding / editing / removing different types of things in the future.

Similar naming should be used when an action affects more than one object. For example:

- `removeMultipleFromState(ids[])` / `removeMultipleItemsFromState(ids[])`
- `removeAllFromState()` / `removeAllItemsFromState()`
- `setAllInState()` / `setAllItemsInState()`


## Actions processed by a saga

These either have side effects or involve asynchronous code. They should never change the state directly; instead, they should `put()` reducer actions which then change the state. As with reducer actions, a saga action of a certain type should only be processed by a single saga.

Because sagas can be used for two purposes (slide effects / asynchronous code), saga actions can again be divided into two types:

### API saga actions

As the name implies, API saga actions trigger some form of communication with the backend API. An API saga should only be concerned with making API calls and processing the response. It should not cause further side effects, in order to maximize reusability. If side effects are necessary, we should first dispatch a task saga action, which would `put()` an API saga action and then handles further side effects. 

For example, the saga that processes a `todoList.actions.apiGetItems()` action should also process the response to its API call by doing `put(setItemsInState())` in order to persist the result of the API call in the state. It should *not* do things such as removing existing todo list items. In case such a side effect is necessary, a task saga action should be used instead (see below). For example, `todoList.actions.replaceCurrentItemsWithApiItems()`, which would first `put(removeAllItemsFromState())` in order to clear the todo list, then `put(apiGetItems())` in order to fetch the new ones and set them in the state. This way we can maximize the reusability of API sagas. (Say we did not do this and instead let the API saga take care of clearing the existing items, then if at a later stage we need to fetch items without clearing the list, then we would need to refactor (potentially large) parts of the code.)

#### Naming convention for API saga actions

API saga actions should always start with `api`, followed by the HTTP method (`GET`/`POST`/`PUT`/`PATCH`/`DELETE`) they will be calling. Variations for `items` / `all` should be similar to those of reducer actions. For example:

- `apiGet(id)` / `apiGetItem(id)` / `apiGetMultiple(ids[]) / `apiGetAll()` / `apiGetAllItems()`
- `apiPost(object)` / `apiPostItem(object)` / `apiPostMultiple(objects[])` / `apiPostMultipleItems(objects[])`
- etc.

### Task saga actions

Task saga actions trigger sagas that cause side effects (or can be changed to cause side effects in the future, even if they don't right now). Task sagas are the 'upper layer' of action processing logic; most of the actions that are called directly from the user interface will be task saga actions. For example, the saga that processes a `todoList.actions.remove(id)` action would probably first `put(apiRemoveItem(id))` and then `put(removeItemFromState(id))`. (Note that apiRemoveItem() should not `put(removeItemFromState(id))` itself, since the removal is the reason for the API call, not a response to it.) 

Actions called from the UI should be limited to task saga actions as much as possible, even if there aren't currently any side effects. Reducer and API saga actions should mainly be called from inside task saga actions. This will make it easier to add side effects later on, because if everything already flows through the task saga, the task saga will be the only place that needs to be updated.  
For example, say that the app is under development and there is no API connection yet. If the actions that are dispatched from the UI are reducer actions (e.g. `todoList.actions.addItemToState()`), and then a backend is added and we want to communicate all todo list changes to it, we would either have to process the ADD_ITEM_TO_STATE action with an API saga (bad for readability / debugging, see above) or change all `todoList.actions.addItemToState()` actions dispatched from the UI to `todoList.actions.addItem()` (a task saga action which updates the state as well as the API, through putting API saga actions). It would have been much more future-proof to use `todoList.actions.addItem()` everywhere from the start, even if all it does in the beginning is pass its parameters to `todoList.actions.addItemToState()` without causing further side effects. That way, we can easily add the API call (and other side effects) when it becomes necessary.

#### Naming convention for task saga actions

TODO


# Some notes on responsibilities

- action type: describe minimum required props to execute action in reducer
- action creator: describe minimum required parameters in order to create action; this can be less than the action type as long as the action creator sets defaults.
- reducer: validate props, update state.

