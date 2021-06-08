# ProfileViewModelTest.kt

```kotlin
@RunWith(MockitoJUnitRunner::class)
class SearchViewModelTest {
    @get:Rule
    var instantExecutorRule: TestRule = InstantTaskExecutorRule()

    @Mock
    private lateinit var repository: DiaryRepositoryImpl

    private lateinit var viewModel: SearchViewModel

    private lateinit var keyword: String
    private lateinit var placeRes: PlaceRes

    @Before
    fun set_up() {
        viewModel = SearchViewModel(repository)
        keyword = "홍콩반점"
        placeRes = PlaceRes("",0,0,0,"",listOf())
    }

    @Test
    fun should_be_called_repo_searchPlace_when_vm_searchPlace_call() {
        Mockito.`when`(repository.searchPlace(keyword))
            .thenReturn(Single.just(placeRes))

        viewModel.searchPlace(keyword)

        verify(repository).searchPlace(keyword)
    }

    @Test
    fun assert_repo_searchPlace_rx_chaining_when_vm_searchPlace_call() {
        Mockito.`when`(repository.searchPlace(keyword))
            .thenReturn(Single.just(placeRes))

        viewModel.searchPlace(keyword)

        repository.searchPlace(keyword)
            .test()
            .assertSubscribed()
            .assertComplete()
            .assertNoErrors()
    }

    @Test
    fun assert_repo_searchPlace_rx_chaining_when_vm_searchPlace_throw_exception() {
        Mockito.`when`(repository.searchPlace(keyword))
            .thenReturn(Single.error { Throwable() })

        viewModel.searchPlace(keyword)

        repository.searchPlace(keyword)
            .test()
            .assertSubscribed()
            .assertNotComplete()
    }
}
```