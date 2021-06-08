# ProfileViewModelTest.kt

```kotlin
@RunWith(MockitoJUnitRunner::class)
class ProfileViewModelTest {
    @get:Rule
    var instantExecutorRule: TestRule = InstantTaskExecutorRule()

    @Mock
    private lateinit var repository: DiaryRepositoryImpl

    private lateinit var viewModel: ProfileViewModel

    private lateinit var email: String
    private lateinit var localResponse: Single<List<Diary>>

    @Before
    fun set_up() {
        viewModel = ProfileViewModel(repository)
        email = "ybg1485@gmail.com"
        localResponse = Single.just(listOf<Diary>())
    }

    @Test
    fun should_be_called_repo_getDiaryAll_2_times_when_vm_getDiaryAll_call() {
        Mockito.`when`(repository.getDiaryAll(email))
            .thenReturn(DataResponse(localResponse, null))

        viewModel.getDiaryAll(email)
        verify(repository, Mockito.times(2)).getDiaryAll(email)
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