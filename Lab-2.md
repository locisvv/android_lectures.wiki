# Робота із Firebase

Для початку рекомендую ознайомитися із наступними ресурсами:
* [Firebase in a Weekend: Android](https://firebase.google.com/docs/android/setup)
* [Add Firebase to Your Android Project](https://www.udacity.com/course/firebase-in-a-weekend-by-google-android--ud0352)
* [Firebase youtube chanel](https://www.youtube.com/channel/UCP4bf6IHJJQehibu6ai__cg)
* [Google Firebase codelap](https://codelabs.developers.google.com/?cat=Firebase)

## Запуск проекту
Для того щоб почати працювати із Firebase, потрібно створити і налаштувати проект. Коротку інструкцію можна знайти тут: [Як підключити проект до Firebase](https://drive.google.com/open?id=1Y_nPJph06W3dbIz_wNOGiRJ4j5PGzHKbx4OSkxXV_rQ). 

## Authentication
Заходимо у консоль Firebase і даємо дозвіл на роботу із Authentication. Далі нам потрібно підключити модуль авторизацію у build.gradle. 
```gradel
dependencies {

    //.............

    // Firebase Authentication
    compile 'com.google.firebase:firebase-auth:10.0.1'
    // FirebaseUI
    compile 'com.firebaseui:firebase-ui-auth:1.0.1'
}
```

Перша бібліотека призначина для роботи із Firebase Authentication, друга - дозволяє використовувати готові елементи інтерфейсу для роботи із Firebase (більше про неї тут: [FirebaseUI](https://github.com/firebase/FirebaseUI-Android)). 
Тепер зайдемо у наше MainActivity і створимо інстанс `FirebaseAuth firebaseAuth`. За допомогою цього ми можемо звертится до Firebase і робити перевірку, чи користувач увійшов чи ні, провести логінізацію, отримати поточного користувача, і таке інше.

Наступним нам треба визначити `FirebaseAuth.AuthStateListener authStateListener;` Це лістенер який слідкує за статусом користувача.

```java
    // MainActivity.java

    private FirebaseAuth firebaseAuth;
    private FirebaseAuth.AuthStateListener authStateListener;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        firebaseAuth = FirebaseAuth.getInstance();
        authStateListener = new FirebaseAuth.AuthStateListener() {
            @Override
            public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
                FirebaseUser user = firebaseAuth.getCurrentUser();
                if (user != null) {
                    // User is signed in
                } else {
                    // User is signed out
                }
            }
        };
    }
```
Закріпимо наш лістенер у onResume() i onPause()

```java
    @Override
    protected void onPause() {
        super.onPause();
        if (authStateListener != null) {
            firebaseAuth.removeAuthStateListener(authStateListener);
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        firebaseAuth.addAuthStateListener(authStateListener);
    }
```
Чому саме у ці методи? Тому що, нам потрібно перевірити чи користувач увійшов ще перед тим, як показати наше Activity. 

Тепер вернемося до onCreate() методу, і знайдемо там `public void onAuthStateChanged`. Після реєстрації лістенера, викликається цей метод. Тут нам треба прописати поведінку програми у двох випадках:
* Користувач заходить в першею
* Користувач вже увійшов.
Використаємо Firebase бібліотеку користувацьких компонентів, а саме для авторизаціх ((Firebase UI Android)[https://github.com/firebase/FirebaseUI-Android/blob/master/auth/README.md]).