# DiaryViewModelTest.kt

```kotlin
@RunWith(MockitoJUnitRunner::class)
class DiaryViewModelTest {
    @get:Rule
    var instantExecutorRule: TestRule = InstantTaskExecutorRule()

    @Mock
    private lateinit var repository: DiaryRepositoryImpl

    private lateinit var viewModel: DiaryViewModel

    private lateinit var email: String
    private lateinit var localResponse: Single<List<Diary>>
    private lateinit var diary: Diary

    @Before
    fun set_up() {
        viewModel = DiaryViewModel(repository)
        email = "ybg1485@gmail.com"
        localResponse = Single.just(listOf<Diary>())
        diary = Diary()
    }

    @Test
    fun should_be_called_repo_getDiaryAll_2_times_when_vm_getDiaryAll_call() {
        Mockito.`when`(repository.getDiaryAll(email))
            .thenReturn(DataResponse(localResponse, null))

        viewModel.getDiaryAll(email)
        verify(repository, times(2)).getDiaryAll(email)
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

    @Test
    fun should_be_called_repo_insertDiaryToLocalDB_when_vm_insertDiaryToLocalDB_call() {
        Mockito.`when`(repository.insertDiaryToLocalDB(diary))
            .thenReturn(Completable.complete())

        viewModel.insertDiaryToLocalDB(diary)

        verify(repository).insertDiaryToLocalDB(diary)
    }

    @Test
    fun assert_repo_insertDiaryToLocalDB_rx_chaining_when_vm_insertDiaryToLocalDB_call() {
        Mockito.`when`(repository.insertDiaryToLocalDB(diary))
            .thenReturn(Completable.complete())

        viewModel.insertDiaryToLocalDB(diary)

        repository.insertDiaryToLocalDB(diary)
            .test()
            .assertSubscribed()
            .assertComplete()
            .assertNoErrors()
    }
}
```