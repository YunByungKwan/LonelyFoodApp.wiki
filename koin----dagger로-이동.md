koin -> dagger로 이동

변경 이유: Koin은 Runtime에 의존성을 주입하기 때문에 에러 발생의 위험이 있기 때문. 따라서, Compile-time에 의존성을 주입하는 Dagger로 변경했다.

https://github.com/android/architecture-samples 를 참고했다.