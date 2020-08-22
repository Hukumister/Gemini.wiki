# Задача
* Асинхронная загрузка данных с сети
* Обработка результата

Рассмотрим кейс, в котором есть асинхронный запрос, а также обработка результата.  
Допустим у нас есть экран на котором есть строка поиска товаров по названию, помимо этого, мы хотим показывать пользователю предложения пока он вводит что-то в строку запроса.

## BaseStore 
```kotlin 
class SearchStore @Inject constructor(
    api: Api
) : BaseStore<Action, State, Nothing, Effect>(
    initialState = State(),
    reducer = ReducerImpl(),
    middleware = MiddlewareImpl(api)
) {

    sealed class Effect {
        data class Success(val goods: List<Good>) : Effect()
        data class Suggests(val suggests: List<String>) : Effect()
        data class Error(val throwable: Throwable) : Effect()
    }

    sealed class Action {
        data class Search(val query: String) : Action()
        data class Apply(val query: String) : Action()
    }

    data class State(
        val isLoading: Boolean = false,
        val error: Throwable? = null,
        val goods: List<Good> = emptyList(),
        val suggests: List<String> = emptyList(),
    )

    class ReducerImpl: Reducer<State, Effect> {

        override fun reduce(state: State, effect: Effect): State = when (effect) {
            is Effect.Suggests -> state.copy(suggests = effect.suggests)
            is Effect.Success -> state.copy(isLoading = false, error = null, goods = effect.goods)
            is Effect.Error -> state.copy(isLoading = false, error = effect.throwable)
        }
    }

    class MiddlewareImpl(
        private val api: Api
    ) : Middleware<Action, State, Effect> {
        override fun execute(action: Action, state: State): Flow<Effect> = when (action) {
            is Action.Search -> flow { emit(api.fetchGoods(action.query)) }
                .map<List<Good>, Effect> { Effect.Success(it) }
                .catch { error -> emit(Effect.Error(error)) }
            is Action.Apply -> flow { emit(api.suggests(action.query)) }
                .map { Effect.Suggests(it) }
                .catch { emit(Effect.Suggests(emptyList())) }
        }
    }
}
```

> Также можно использовать объект **_Result_** в качестве ответа от сервиса работы с сетью, и инкапсулировать логику обработки ошибок на уровне репозитория/интерактора и т.д



