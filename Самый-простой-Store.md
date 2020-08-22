# Задача
* Сохрание State
* Изменение State без асинхронной работы

## ReducerStore

```kotlin
@PerFragment
class CounterStore @Inject constructor() : ReducerStore<Action, State, Nothing>(
    initialState = State(),
    reducer = ReducerImpl(),
    coroutineDispatcher = Dispatchers.Main
) {

    sealed class Action {
        object Increment : Action()
        object Decrement : Action()
    }

    data class State(
        val count: Int = 0
    )

    class ReducerImpl : Reducer<State, Action> {

        override fun reduce(state: State, effect: Action) = when (effect) {
            is Action.Increment -> state.copy(count = state.count + 1)
            is Action.Decrement -> state.copy(count = state.count - 1)
        }
    }
}
```

> Самый простой кейс, который не предусматривет сложную логику.
