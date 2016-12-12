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
Тепер зайдемо у наше MainActivity і створимо інстанс `FirebaseAuth firebaseAuth`. За допомогою `firebaseAuth` ми можемо звертится до Firebase і робити перевірку чи користувач увійшов чи ні, провести логінізацію, отримати поточного користувача, і таке інше.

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
* Користувача немає у програмі.
* Користувач вже увійшов.

Використаємо Firebase бібліотеку користувацьких компонентів, а саме для авторизаціх ([Firebase UI Android](https://github.com/firebase/FirebaseUI-Android/blob/master/auth/README.md)).

```java
authStateListener = new FirebaseAuth.AuthStateListener() {
    @Override
    public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
        FirebaseUser user = firebaseAuth.getCurrentUser();
        if (user != null) {
            onSignedInInitialize(user.getDisplayName());
        } else {
            startActivityForResult(
                    AuthUI.getInstance()
                            .createSignInIntentBuilder()
                            .setIsSmartLockEnabled(false)
                            .setProviders(Arrays.asList(new AuthUI.IdpConfig.Builder(AuthUI.EMAIL_PROVIDER).build()))
                            .build(),
                    RC_SIGN_IN);
        }
    }
};
```

Якщо користувач вже увійшов, то все гаразд, програма може працювати далі. Якщо користувач вперше зайшов, то він має побачити форму для вводу даних, замість MainActivity. Форма вводу пароля і електроної пошти в нас уже готова у Firebase UІ, тож давайте використаємо її.

```java
startActivityForResult(
     AuthUI.getInstance()
         .createSignInIntentBuilder()
         .setIsSmartLockEnabled(false)
         .setProviders(Arrays.asList(new AuthUI.IdpConfig.Builder(AuthUI.EMAIL_PROVIDER).build())).build(),
     RC_SIGN_IN);
```

Тут ми запускаэмо Activity із формами воду паролю і електронної пошти. Результат можна отримати із onActivityResult.
Цей метод отримує результат роботи попередньої Activity. У нас може бути декілька кейсів, які нам треба обробити:
* Користувач увійшов успішно;
* Користувач відмінив операцію авторизації (просто кажучи натиснув кнопку - Назад);
* Відсутній Інтернет зв'язок;
* Сталася якась непередбачена помилка;

```java
@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    if (requestCode == RC_SIGN_IN) {
        if (resultCode == RESULT_OK) {
            // Все пройшло успішно
            Toast.makeText(this, "Signed in!", Toast.LENGTH_SHORT).show();
        } else if (resultCode == RESULT_CANCELED) {
            // Користувач відміним операцію входу, вийти із програми, показати повідомлення користувачу.
            Toast.makeText(this, "Sign in canceled", Toast.LENGTH_SHORT).show();
            finish();
        } else if (resultCode == ResultCodes.RESULT_NO_NETWORK) {
            //Нема доступу до Інтернета 
            Toast.makeText(this, "No internet connection", Toast.LENGTH_SHORT).show();
            finish();
        } else {
            //Сталася непердбачена помилка, вийти із програми, показати повідомлення про невдачу.
            Toast.makeText(this, "Something is wrong", Toast.LENGTH_SHORT).show();
            finish();
        }
    }
}
```

І на кінець добавимо кнопку виходу. 
```java
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        MenuInflater inflater = getMenuInflater();
        inflater.inflate(R.menu.main_menu, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.sign_out_menu:
                AuthUI.getInstance().signOut(this);
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }
```
res/menu/main_menu.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <item
        android:id="@+id/sign_out_menu"
        android:title="@string/sign_out"
        app:showAsAction="never"/>
</menu>
```

У результату MainActivity має такий вигляд:

```java
public class MainActivity extends AppCompatActivity {

    private static final int RC_SIGN_IN = 1;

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
                    onSignedInInitialize(user.getDisplayName());
                } else {
                    startActivityForResult(
                            AuthUI.getInstance()
                                    .createSignInIntentBuilder()
                                    .setIsSmartLockEnabled(false)
                                    .setProviders(Arrays.asList(new AuthUI.IdpConfig.Builder(AuthUI.EMAIL_PROVIDER).build()))
                                    .build(),
                            RC_SIGN_IN);
                }
            }
        };
    }


    private void onSignedInInitialize(String username) {
        Toast.makeText(MainActivity.this, "You are now sing in", Toast.LENGTH_SHORT);
    }

    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == RC_SIGN_IN) {
            if (resultCode == RESULT_OK) {
                // Sign-in succeeded, set up the UI
                Toast.makeText(this, "Signed in!", Toast.LENGTH_SHORT).show();
            } else if (resultCode == RESULT_CANCELED) {
                // Sign in was canceled by the user, finish the activity
                Toast.makeText(this, "Sign in canceled", Toast.LENGTH_SHORT).show();
                finish();
            } else if (resultCode == ResultCodes.RESULT_NO_NETWORK) {
                Toast.makeText(this, "No internet connection", Toast.LENGTH_SHORT).show();
                finish();
            } else {
                Toast.makeText(this, "Something is wrong", Toast.LENGTH_SHORT).show();
                finish();
            }
        }
    }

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

    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        MenuInflater inflater = getMenuInflater();
        inflater.inflate(R.menu.main_menu, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.sign_out_menu:
                AuthUI.getInstance().signOut(this);
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
    }
}
```