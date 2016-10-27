## Android
* [Content providers](https://developer.android.com/guide/topics/providers/content-providers.html) - api reference
* [Saving Data](https://developer.android.com/training/basics/data-storage/index.html) - training
* [Android SQLite database and content provider](http://www.vogella.com/tutorials/AndroidSQLite/article.html) - досить толковий туторіал, хоч і на англійській, але зрозумілий.
* [Особливості роботи із SQLite](http://www.enterra.ru/blog/android_issues_with_sqlite/) - дуже рекомендую для прочитання, багато корисної інформації.
* [Local Databases with SQLiteOpenHelper](https://guides.codepath.com/android/Local-Databases-with-SQLiteOpenHelper) - і ще один хороший приклад, тут доречі є приклад використання Singleton Pattern. 

## Лабораторна робота

Прогарма повинна складатися із двох Activity. 

### Перше Activity:
* Містить зверху поле для пошуку, під ним список. У правому нижньому кутку має бути кнопка плюсик для переходу на наступне Activity.
* Список буде скаладтися із довільних текстових полів.
* Список повинен бути динамічний.
* При введені пошукового запиту - список повинен відображати результатити пошуку. 
* При тривалому натисканні на один елемент списку, цей елемент повинен бути видалений. 

### Друге Activity
* Містить поле для вводу тексту і кнопку для збереження.
* При збереженні повинне видавати Toast із повідомлення - "Успішно збережено"
* У верхньому лівому кутку має бути кнопка для повернення назад.

### ContentProvider
* Дані повинні зберігатися і витягуватися із ContentProvider.
* Для збереження використовувати базу даних SQLite.
* Реалізація вашого SQLiteOpenHelper повинна бути оформлена у вигляді патерна singleton. 

**Програма повинна бути виставлена на github**

**Чекаю на ваші запитання**

**Лабораторна робота оцінюється 20 балами.**

**Через тиждень, тобто від 7 листопала чекаю на ваші роботи**

 
