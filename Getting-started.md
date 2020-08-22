Для начала работы необходимо подключить основные пакеты библиотеки.


Далее рассмотрим простой кейс с изменением состояния без асинхронной работы.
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

После создания Store нам нужно подключить Store ко View. Для этого нужно определить один интерфейс.

```kotlin
class CounterConnectionFactory @Inject constructor(
    private val store: CounterStore
) : DelegateConnectionRulesFactory<CounterFragment>() {

    override val connectionRulesFactory: ConnectionRulesFactory<CounterFragment> = connectionRulesFactory { view ->
        rule { view.actionFlow connectTo store transform identityTransformer() }
        rule { store stateTo view }

        autoCancel { store }
    }
}
```

> В библиотеке есть удобный DSL для создания Connection. 

Что тут происходит. Мы создаем правила соединения Store и View. В данном кейсе нет сложных правил, здесь только подключение, однако DSl позволяет создавать сложные правила, например соединение двух Store или мапинг сущностей вроде Action.  
> _**Важная строчка**_ тут это _**autoCancel**_. Которая отвечает на то, чтобы Store _**корректно отписался от view**_ когда view будет уничтожена. 

После создания Store и ConnectionRulesFactory нужно унаследовать у Fragment/Activity определенный интерфейс, а также реализовать его методы как представлено ниже:

```kotlin 
class CounterFragment : Fragment(R.layout.fragment_counter), StoreView<Action, State> {

    protected val broadcastChannel = BroadcastChannel<Action>(Channel.BUFFERED)

    @Inject
    lateinit var counterFactory: CounterConnectionFactory

    private var _binding: FragmentCounterBinding? = null
    private val binding get() = _binding!!

    override val actionFlow: Flow<Action> = broadcastChannel.asFlow()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        StoreViewConnector.withFactory(counterFactory)
            .connect(this)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        _binding = FragmentCounterBinding.bind(view)
        binding.increaseButton.setOnClickListener { postAction(Action.Increment) }
        binding.decreaseButton.setOnClickListener { postAction(Action.Increment) }
    }

    override fun onDestroyView() {
        _binding = null
        super.onDestroyView()
    }

    override fun accept(value: State) {
        binding.counterTextView.text = getString(R.string.fragment_counter_amount_format, value.count.toString())
    }

    private fun postAction(action: Action) = broadcastChannel.offer(action)

    companion object {
        fun newInstance() = CounterFragment()
    }
}
```
Класс StoreViewConnector осуществляет связку между View и Store посредством ConnectionRulesFactor. 
StoreViewConnector также позволяет настраивать различные стратегии отписки во время переворота экрана или уходом пользователя с экрана.

Это все что нужно для данного просто кейса. 

Важный момент, на данный момент на клиенте лежит ответсвенность в сохранени Store между уничтожениями view. Это можно сделать при помощи DI фреймворка или при помози сохранения в static.