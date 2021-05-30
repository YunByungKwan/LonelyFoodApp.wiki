# [Process] 검색 기능

- 흐름도

![고독한 미식가_프로세스_검색](https://user-images.githubusercontent.com/51109517/120101677-2f652880-c182-11eb-90f0-8317ddbe5198.jpg)

- AddDiaryActivity

    ```kotlin
    class AddDiaryActivity : BaseActivity() {
        ...
        fun onClickLocationButton() {
            val mapIntent = Intent(this,
                SearchActivity::class.java)
            mapResult.launch(mapIntent)
        }

        /**
         * Map result
         */
        private val mapResult = registerForActivityResult(
            ActivityResultContracts.StartActivityForResult()
        ) { result ->
            if(result.resultCode == Activity.RESULT_OK) {
                val getIntent = result.data!!
                val name = getIntent.getStringExtra(Constants.SEL_MARKER_TITLE).toString()
                val latitude = getIntent.getDoubleExtra(Constants.SEL_MARKER_LAT, 0.0)
                val longitude = getIntent.getDoubleExtra(Constants.SEL_MARKER_LNG, 0.0)
                addDiaryViewModel.name.value = name
                addDiaryViewModel.mapx.value = latitude
                addDiaryViewModel.mapy.value = longitude

                val address = getIntent.getStringExtra(Constants.SEL_MARKER_ADDRESS)
                location_text.text = address
            }
        }
    }
    ```

- SearchActivity

    ```kotlin
    class SearchActivity : BaseActivity(), OnMapReadyCallback {
        ...
        override fun onCreate(savedInstanceState: Bundle?) {
            ...
            searchViewModel.placeRes.observe(this, androidx.lifecycle.Observer { result ->
                ...
            })

            searchview.setOnQueryTextListener(object: SearchView.OnQueryTextListener {
                ...
                override fun onQueryTextChange(newText: String?): Boolean {
                    ...
                    searchViewModel.searchPlace(newText)
                    ...
                }
            })
        }
    }
    ```

- SearchViewModel

    ```kotlin
    class SearchViewModel(private val repository: DiaryRepository): BaseViewModel() {

        private val _searchPlaceResult = MutableLiveData<PlaceRes>()
        val placeRes: LiveData<PlaceRes> get() = _searchPlaceResult

        fun searchPlace(keyword: String) {
            addDisposable(
                repository.searchPlace(keyword)
                    .subscribeOn(Schedulers.io())
                    .observeOn(AndroidSchedulers.mainThread())
                    .subscribe ({ result ->
                        Timber.d( "=========> result: $result")
                        _searchPlaceResult.postValue(result)
                    }) {
                        Timber.e( "=========> Cause: ${it.cause}")
                        Timber.e( "=========> Msg: ${it.message}")
                        Timber.e( "=========> LocalMsg: ${it.localizedMessage}")
                        Timber.e( "=========> StackTrace: ${it.stackTrace}")
                        val emptyRes = PlaceRes("",0,0,0,"",listOf())
                        _searchPlaceResult.postValue(emptyRes)
                    })
        }
    }
    ```

- DiaryRepositoryImpl

    ```kotlin
    class DiaryRepositoryImpl(private val remoteDataSource: DataSource): DiaryRepository {
        ...
        override fun searchPlace(keyword: String): Single<PlaceRes> {
            return remoteDataSource.searchPlace(keyword)
        }
    }
    ```

- RemoteDataSource

    ```kotlin
    class RemoteDataSource: DataSource {
        ...
        override fun searchPlace(keyword: String): Single<PlaceRes> {
            return RetrofitClient.getNaverApiService().searchPlace(keyword, 5, 1, "random")
        }
    }
    ```
