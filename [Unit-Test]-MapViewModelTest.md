# MapViewModelTest.kt

```kotlin
@RunWith(MockitoJUnitRunner::class)
class MapViewModelTest {
    @get:Rule
    var instantExecutorRule: TestRule = InstantTaskExecutorRule()

    @Mock
    private lateinit var repository: DiaryRepositoryImpl

    private lateinit var viewModel: MapViewModel

    private lateinit var email: String
    private lateinit var localResponse: Single<List<Diary>>
    private lateinit var diary: Diary

    @Before
    fun set_up() {
        viewModel = MapViewModel(repository)
        email = "ybg1485@gmail.com"
        localResponse = Single.just(listOf<Diary>())
        diary = Diary()
    }

    @Test
    fun should_be_called_repo_getDiaryAll_2_times_when_vm_getDiaryAll_call() {
        Mockito.`when`(repository.getDiaryAll(email))
            .thenReturn(DataResponse(localResponse, null))

        viewModel.getDiaryAll(email)
        Mockito.verify(repository, Mockito.times(2)).getDiaryAll(email)
    }

    @Test
    fun assert_repo_getDiaryAll_rx_chaining_when_vm_getDiaryAll_call() {
        Mockito.`when`(repository.getDiaryAll(email))
            .thenReturn(DataResponse(localResponse, null))

        viewModel.getDiaryAll(email)

        repository.getDiaryAll(email).getLocalResponse()!!
            .test()
            .assertSubscribed()
            .assertComplete()
            .assertNoErrors()
    }
}
```