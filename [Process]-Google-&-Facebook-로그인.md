# [Process] Google & Facebook 로그인

- 흐름도

<img src="https://user-images.githubusercontent.com/51109517/120100010-6daa1a00-c179-11eb-81d8-040acd43e105.png" width=700 height=400/>

- LoginActivity

    ```kotlin
    class LoginActivity : BaseActivity() {
        ...
        ...
        /**
         * 구글 아이디로 로그인 버튼 클릭시 이벤트
         */
        fun onClickGoogleLogin() {
            Timber.d(">>>>>>>>>>>>>>>>>>>>> onClickGoogleLogin()")
            val gso = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
                .requestIdToken(BuildConfig.GOOGLE_WEB_CLIENT_ID)
                .requestEmail()
                .build()

            val mGoogleSignClient = GoogleSignIn.getClient(this, gso)
            val intent = mGoogleSignClient.signInIntent
            startActivityForResult(intent, Constants.GOOGLE_LOGIN)
        }

        /**
         * 페이스북 아이디로 로그인 버튼 클릭시 이벤트
         */
        fun onClickFacebookLogin() {
            Timber.d( ">>>>>>>>>>>>>> onClickFacebookLogin()")
            facebook_login_btn.performClick()
        }

        override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
            Timber.d(">>>>>>>>>>>>>> onActivityResult()")

            if(resultCode == Activity.RESULT_OK) {
                if(requestCode == Constants.GOOGLE_LOGIN) {
                    Timber.d(">>>>>>>>>>>>>> Google Login")
                    dialog!!.show() // Start loading...
                    val task = GoogleSignIn.getSignedInAccountFromIntent(data)
                    try {
                        val account = task.getResult(ApiException::class.java)
                        val credential = GoogleAuthProvider.getCredential(account!!.idToken, null)
                        Timber.d("==> idToken: ${account!!.idToken}")
                        loginViewModel.signInFirebaseWithCredential(credential)
                    } catch (e: ApiException) {
                        Timber.e(">>>>>>>>>>>>>> Error Code: ${e.statusCode}")
                        Timber.e(">>>>>>>>>>>>>> Error Msg: ${e.message}")
                    }
                } else {
                    super.onActivityResult(requestCode, resultCode, data)
                    Timber.d(">>>>>>>>>>>>>> Facebook Login")
                    dialog!!.show() // Start loading...
                    callbackManager.onActivityResult(requestCode, resultCode, data)
                }
            } else {
                Timber.e(">>>>>>>>>>>>>> Result Fail.")
            }
        }

        /**
         * Facebook Login Callback
         */
        private val facebookCallback = object: FacebookCallback<LoginResult> {
            override fun onSuccess(result: LoginResult?) {
                Timber.d(">>>>>>>>>>>>>> facebookCallback > onSuccess()")
                val token = result!!.accessToken.token
                Timber.d(">>>>>>>>>>>>>> Facebook Token: $token")
                val credential = FacebookAuthProvider.getCredential(token)
                loginViewModel.signInFirebaseWithCredential(credential)
            }

            override fun onCancel() {
                Timber.e(">>>>>>>>>>>>>> facebookCallback > onCancel()")
                if(dialog != null && dialog!!.isShowing) {
                    dialog!!.dismiss()
                }
            }

            override fun onError(error: FacebookException?) {
                Timber.e(">>>>>>>>>>>>>> facebookCallback > onError()")
                Timber.e(">>>>>>>>>>>>>> Error Message: ${error?.message}")
                if(dialog != null && dialog!!.isShowing) {
                    dialog!!.dismiss()
                }
                showNetworkErrorDialog()
            }
        }   
    }
    ```

- LoginViewModel

    ```kotlin
    class LoginViewModel(private val repository: DiaryRepository): BaseViewModel() {

        private val _signResponse = MutableLiveData<Status>()
        val signResponse: LiveData<Status> get() = _signResponse

        fun signInFirebaseWithCredential(credential: AuthCredential) {
            Timber.d(">>>>>>>>>>>>>> Call signInFirebaseWithCredential()")
            addDisposable(
                repository.signInFirebaseWith(credential)
                    .subscribeOn(Schedulers.io())
                    .observeOn(AndroidSchedulers.mainThread())
                    .subscribe({task ->
                        task.addOnCompleteListener { result ->
                            if(result.isSuccessful) {
                                Timber.d(">>>>>>>>>>>>>> Success!")
                                _signResponse.postValue(Status.SUCCESS)
                            } else {
                                Timber.e(">>>>>>>>>>>>>> Error Message: ${result.exception?.message}")
                                _signResponse.postValue(Status.FAILED)
                            }
                        }.addOnFailureListener {
                            Timber.e(">>>>>>>>>>>>>> Error Message: ${it.message}")
                            _signResponse.postValue(Status.FAILED)
                        }
                }) {
                    Timber.e(">>>>>>>>>>>>>> Error Message: ${it.message}")
                    _signResponse.postValue(Status.FAILED)
                }
            )
        }
    }
    ```

- DiaryRepositoryImpl

    ```kotlin
    class DiaryRepositoryImpl(private val remoteDataSource: DataSource): DiaryRepository {
        ...
        override fun signInFirebaseWith(credential: AuthCredential): Single<Task<AuthResult>> {
            return remoteDataSource.signInFirebaseWith(credential)
        }
        ...
    }
    ```

- RemoteDataSource

    ```kotlin
    class RemoteDataSource: DataSource {
        override fun signInFirebaseWith(credential: AuthCredential): Single<Task<AuthResult>> {
            return Single.just(mAuth.signInWithCredential(credential))
        }
    }
    ```