# Задача
* Если во время загрузки произошла ошибка показать пользователю Toast

Порой может возникнуть задача, показать пользователю единичное сообщение, например Toast или AlertDialog. 

Это крайне трудно сделать через State, ведь тогда нужно будет как-то затирать флаги, после показа, может возникнуть гонка или флаг сохранится при перевороте и покажется когда уже не будет акктуален.
 
Для решения такой задачи нужно использовать **_EventProducer_**, который генерирует Event который пошлется на UI всего один раз и не будет сохранен в state.

Для того, чтобы добавить поддержку Event нужно сделать следующие шаги 
1. Добавить класс **Event**, а также **EventProducer**
2. Унаследовать во **view** интерфейс **StoreEventListener**
3. Добавить **bind правило** для **Event** в **BindingRulesFactory**

Ниже приведен код Store в котором добавлены **Event** и **EventProducer**
```kotlin 
class SearchStore (
    api: Api
) : BaseStore<Action, State, Event, Effect>(
    initialState = State(),
    eventProducer = EventProducerImpl(),
    reducer = ReducerImpl(),
    middleware = MiddlewareImpl(api)
) {

    sealed class Effect {
        data class Success(val goods: List<Good>) : Effect()
        data class Error(val throwable: Throwable) : Effect()
    }

    sealed class Action {
        object LoadRelevant : Action()
    }

    data class State(
        val isLoading: Boolean = true,
        val goods: List<Good> = emptyList(),
        val suggests: List<String> = emptyList(),
    )

    sealed class Event {

        data class Error(val throwable: Throwable) : Event()
    }

    class EventProducerImpl : EventProducer<State, Effect, Event> {

        override fun produce(state: State, effect: Effect): Event? {
            return if (effect is Effect.Error) Event.Error(effect.throwable) else null
        }
    }

    class ReducerImpl : Reducer<State, Effect> {

        override fun reduce(state: State, effect: Effect): State = when (effect) {
            is Effect.Success -> state.copy(isLoading = false, goods = effect.goods)
            is Effect.Error -> state.copy(isLoading = false)
        }
    }

    class MiddlewareImpl(
        private val api: Api
    ) : Middleware<Action, State, Effect> {
        override fun execute(action: Action, state: State): Flow<Effect> = when (action) {
            is Action.LoadRelevant -> flow { emit(api.fetchRelevantGoods()) }
                .map<List<Good>, Effect> { Effect.Success(it) }
        }
    }
}
```
В EventProducer нужно реализовать один метод, который может вернуть null или Event. Если возвращается не null, то Event уходит на view, если же null то это просто проигнорится.

Далее на уровне view нужно наследовать интерфейс **StoreEventListener**:
```kotlin 
class SearchFragment : Fragment(), StoreEventListener<Event> {

    override fun onEvent(event: Event) {
        if (event is Event.Error) {
            Toast.makeText(context, event.throwable.message, Toast.LENGTH_SHORT).show()
        }
    }
}
```

 После нужно добавить новое правильно в **BindingRulesFactory**:
```kotlin
class SearchFactory (
    private val store: SearchStore
) : DelegateBindingRulesFactory<SearchFragment>() {

    override val bindingRulesFactory: BindingRulesFactory<SearchFragment> = bindingRulesFactory { view ->
        baseRule { store to view }
        rule { store bindEventTo view } // тут добавляем правило для отправки Event на View
        autoCancel { store }
    }
}
```
На этом все, теперь можно отправлять на view single live event.