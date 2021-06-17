```kotlin
@RunWith(MockitoJUnitRunner::class)
class SearchViewModelTest {
    @get:Rule
    var instantExecutorRule: TestRule = InstantTaskExecutorRule()

    @Mock
    private lateinit var repo: DiaryRepositoryImpl

    private lateinit var vm: SearchViewModel

    private lateinit var keyword: String
    private lateinit var placeRes: PlaceRes

    @Before
    fun set_up() {
        RxAndroidPlugins.setInitMainThreadSchedulerHandler{
            Schedulers.trampoline() }
        vm = SearchViewModel(repo)
        keyword = "홍콩반점"
        placeRes = PlaceRes("",0,0,0,"",listOf())
        mocking()
    }

    private fun mocking() {
        Mockito.`when`(repo.searchPlace(keyword))
            .thenReturn(Single.just(placeRes))
    }

    @Test
    fun testIfLiveDataHasValue() {
        vm.searchPlace(keyword)
        vm.placeRes.getOrAwaitValue()
        assertThat(vm.placeRes.value, `is`(placeRes))
    }

    @Test
    fun testIfRepoSearchPlaceIsCalled() {
        Mockito.`when`(repo.searchPlace(keyword))
            .thenReturn(Single.just(placeRes))
        vm.searchPlace(keyword)
        verify(repo).searchPlace(keyword)
    }

    @Test
    fun testSearchPlace() {
        Mockito.`when`(repo.searchPlace(keyword))
            .thenReturn(Single.just(placeRes))
        vm.searchPlace(keyword)
        repo.searchPlace(keyword)
            .test()
            .assertSubscribed()
            .assertComplete()
            .assertNoErrors()
    }

    @Test
    fun testSearchPlace_throwException() {
        Mockito.`when`(repo.searchPlace(keyword))
            .thenReturn(Single.error { Throwable() })
        vm.searchPlace(keyword)
        repo.searchPlace(keyword)
            .test()
            .assertSubscribed()
            .assertNotComplete()
    }
}
```