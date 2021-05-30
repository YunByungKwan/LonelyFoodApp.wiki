# [Process] 일기 작성

- 흐름도

![고독한 미식가_프로세스_일기작성](https://user-images.githubusercontent.com/51109517/120101112-6a199180-c17f-11eb-9377-f776caefe892.png)

- AddDiaryActivity
    
    ```kotlin
    class AddDiaryActivity : BaseActivity() {

        ...

        override fun onCreate(savedInstanceState: Bundle?) {
            ...
            addDiaryViewModel.imageList.observe(this, androidx.lifecycle.Observer { list ->
                addDiaryViewModel.addDiaryToDB(list)
            })

            addDiaryViewModel.status.observe(this, androidx.lifecycle.Observer { status ->
                if(dialog.isShowing) {
                    dialog.dismiss()
                }
                if(status == Status.SUCCESS) {
                    AlertDialog.Builder(this)
                        .setTitle(getString(R.string.write_end))
                        .setMessage(getString(R.string.write_end_text)).setCancelable(false)
                        .setPositiveButton(getString(R.string.ok)) { _, _ ->
                            finish()
                        }.show()
                } else if(status == Status.FAILED) {
                    AlertDialog.Builder(this)
                        .setTitle(getString(R.string.add_fail))
                        .setMessage(getString(R.string.add_fail_for_network)).setCancelable(false)
                        .setPositiveButton(getString(R.string.ok)) { _, _ ->
                            finish()
                        }.show()
                }
            })
            ...
        }

        fun onClickWriteCompleteButton() {
            ...
            addDiaryViewModel.uploadDiaryImagesToStorage()
        }
    }
    ```

- AddDiaryViewModel
    
    ```kotlin
    class AddDiaryViewModel(private val repository: DiaryRepository,private val email: String) : BaseViewModel() {
        ...
        val viewImageList = MutableLiveData<ArrayList<FoodImage>>()
        val imageList = MutableLiveData<List<FoodImage>>()
        var status = MutableLiveData<Status>()
        ...

        fun addDiaryToDB(list: List<FoodImage>) {
            val currentTime = Utils.getCurrentTimeMillis().toString()
            val diary = Diary(email, contents.get().toString(), name.value.toString(),
                address.get().toString(), mapx.value.toString(), mapy.value.toString(),
                currentTime, currentTime, "N", list)

            addDisposable(
                repository.addDiary(diary)
                    .subscribeOn(Schedulers.io())
                    .observeOn(AndroidSchedulers.mainThread())
                    .subscribe({ task ->
                        task.addOnCompleteListener {
                            status.postValue(Status.SUCCESS)
                        }.addOnFailureListener {
                            status.postValue(Status.FAILED)
                        }
                    }) {
                        status.postValue(Status.FAILED)
                    }
            )
        }

        fun uploadDiaryImagesToStorage() {
            repository.uploadDiaryImages(viewImageList.value!!, imageList)
        }
    }
    ```

- DiaryRepositoryImpl
    
    ```kotlin
    class DiaryRepositoryImpl(private val remoteDataSource: DataSource): DiaryRepository {
        ...
        override fun addDiary(diary: Diary): Single<Task<Void>> {
            return remoteDataSource.addDiary(diary)
        }

        override fun uploadDiaryImages(viewImageList: List<FoodImage>, imageList: MutableLiveData<List<FoodImage>>) {
            remoteDataSource.uploadDiaryImagesToFirebaseStorage(viewImageList, imageList)
        }
        ...
    }
    ```

- RemoteDataSource
    
    ```kotlin
    class RemoteDataSource: DataSource {
        ...
        override fun addDiary(diary: Diary): Single<Task<Void>> {
            val map = HashMap<String, Any>()
            val key = "${Utils.convertDotToDash(diary.email)}-${diary.registerTime}"
            map["/${Constants.DIARY_LIST}/$key"] = Utils.convertDiaryToHashMap(diary)
            val ref = databaseRef.updateChildren(map)
            return Single.just(ref)
        }

        override fun uploadDiaryImagesToFirebaseStorage(viewImageList: List<FoodImage>,imageList: MutableLiveData<List<FoodImage>>) {
            Timber.d("uploadDiaryImagesToFirebaseStorage() 호출")
            val imageSize = viewImageList.size

            Timber.d("업로드할 이미지 수: $imageSize")
            for(index in 0 until imageSize) {
                val foodImage = viewImageList[index]
                val imageName = Utils.getImageFileName(foodImage.email, foodImage.registerTime)
                Timber.d("==> [업로드 시작][$index]: $imageName")

                val uploadOnCompListener = OnCompleteListener<UploadTask.TaskSnapshot> { snapshot ->
                    if(snapshot.isSuccessful) {
                        Timber.d("==> [업로드 성공][$index]: $imageName")

                        val urlOnCompListener = OnCompleteListener<Uri> { task ->
                            Timber.d("====> [URL 가져오기 성공][$index]: $imageName")
                            val url = task.result!!.toString()
                            foodImage.serverPath = url

                            if(index == imageSize - 1) {
                                Timber.d("======> [업로드 종료]")
                                imageList.postValue(viewImageList)
                            }
                        }
                        val urlOnFailListener = OnFailureListener {e ->
                            Timber.e("====> [URL 가져오기 실패][$index]: $imageName")
                            Timber.e("====> ${e.toString()}")

                            if(index == imageSize - 1) {
                                Timber.d("======> [업로드 종료]")
                                imageList.postValue(viewImageList)
                            }
                        }
                        val downloadUrl = snapshot.result?.storage?.downloadUrl
                        downloadUrl?.addOnCompleteListener(urlOnCompListener)
                        downloadUrl?.addOnFailureListener(urlOnFailListener)
                    } else {
                        Timber.e("==> [업로드 실패][$index]: $imageName")

                        if(index == imageSize - 1) {
                            Timber.d("======> [업로드 종료]")
                            imageList.postValue(viewImageList)
                        }
                    }
                }

                val uploadOnFailListener = OnFailureListener { e->
                    Timber.e("==> [업로드 실패][$index]: $imageName")
                    Timber.e("==> ${e.toString()}")

                    if(index == imageSize - 1) {
                        Timber.d("======> [업로드 종료]")
                        imageList.postValue(viewImageList)
                    }
                }

                val ref = storageRef.child(Constants.IMAGE_FOLDER).child(imageName)
                ref.putFile(Uri.parse(foodImage.localPath))
                    .addOnCompleteListener(uploadOnCompListener)
                    .addOnFailureListener(uploadOnFailListener)
            }
        }
        ...
    }
    ```
