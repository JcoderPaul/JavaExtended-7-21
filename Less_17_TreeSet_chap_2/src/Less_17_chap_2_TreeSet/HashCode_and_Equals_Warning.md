**!!! При создании собственных классов всегда переназначаем HashCode и Equals !!!**

---
### Java hashCode() и equals() контракт

В Java метод equals() определяет, представляют ли два объекта одно и то же значение, а метод hashCode() возвращает целое число,
которое коллекции на основе хешей используют для поиска объекта без сканирования каждого элемента. Оба метода относятся к [классу 
Object](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html), и класс, переопределяющий equals(), 
должен также переопределить hashCode(), чтобы равные объекты возвращали одинаковые хеш-коды.

Мы переопределяем два метода для классов значений, таких как песня, денежная сумма или координаты, где два отдельных объекта с 
одинаковыми данными должны считаться одним. Эти два метода определяют, как объекты ведут себя в качестве ключей HashMap, в 
[HashSet](https://howtodoinjava.com/java/collections/hashmap/java-hashmap/) и в таких вызовах, как List.contains() .

В следующем примере используется класс Song, который переопределяет оба метода, описанные в разделе 4 (см. ниже).

```java
 Song first = new Song("Hello", "Adele");
 Song second = new Song("Hello", "Adele");
 boolean sameObject = first == second;                        // false
 boolean equal = first.equals(second);                        // true
 boolean sameHash = first.hashCode() == second.hashCode();    // true
 Set<Song> playlist = new HashSet<>(List.of(first, second));
 int size = playlist.size();                                  // 1
```

Обратите внимание, что оператор `==` по-прежнему возвращает false, поскольку он сравнивает ссылки, в то время как HashSet хранит 
одну песню. Мы начинаем с поведения по умолчанию и контракта, рассматриваем поиск внутри HashSet и пишем корректные реализации 
вручную, с использованием записей и инструментов.

---
#### 1. Методы equals() и hashCode() по умолчанию из класса Object

Каждый класс наследует оба метода от класса Object. Метод equals() по умолчанию возвращает true только тогда, когда обе ссылки 
указывают на один и тот же объект, поэтому он ведет себя как оператор `==`. Метод hashCode() по умолчанию возвращает хеш-код 
идентификатора, который представляет собой число, присваиваемое JVM каждому объекту и хранящееся в течение всего времени 
существования объекта.

Хэш-код идентификатора не является адресом объекта в памяти. В документации Javadoc указано, что метод [Object.hashCode()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#hashCode()) гарантирует получение уникальных 
целых чисел для уникальных объектов «насколько это разумно практически осуществимо». HotSpot генерирует число при первом запросе 
и сохраняет его в заголовке объекта, поэтому значение остается неизменным после перемещения объекта сборщиком мусора.

```java
 class PlainSong {
     private final String title;
     private final String artist;
 
     PlainSong(String title, String artist) {
         this.title = title;
         this.artist = artist;
     }
 }
```

```
 PlainSong one = new PlainSong("Hello", "Adele");
 PlainSong two = new PlainSong("Hello", "Adele");
 boolean sameValue = one.equals(two);       // false
 boolean itself = one.equals(one);          // true
 boolean text = new String("Hello").equals("Hello");   // true
```

Мы видим, что два объекта PlainSong с одинаковыми данными не равны. Классы, такие как String, Integer, LocalDate и List, переопределяют 
оба метода для сравнения их содержимого, поэтому последняя строка возвращает true .

| Метод            |	По умолчанию в объекте                                          |	Типичное переопределение                |
|------------------|-----------------------------------------------------------------|-----------------------------------------|
| *equals(Object)* |	Та же ссылка (*this == obj*)                                    |	Сравнивает поля, определяющие значение. |
| *hashCode()*     |	Хэш-код идентификатора, отличающийся почти для каждого объекта. |	Объединяет хеш-коды одинаковых полей.   |
| оператор `==`    |	Та же ссылка                                                    |	Не подлежит изменению                   |

---
#### 2. Контракт функций equals() и hashCode()

Коллекции, такие как HashMap, HashSet и ArrayList, предполагают, что каждый класс следует правилам, описанным в документации Javadoc
для методов [equals()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)) 
и hashCode(). Класс, нарушающий одно из правил, не выдает исключение. Он возвращает неверные ответы из методов contains(), get() и 
remove() .

| Правило                     |	Значение для ненулевых x, y и z                                                                                    |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------|
| Рефлексивный                |	*x.equals(x)* возвращает *true*                                                                                    |
| Симметричный                |	Функция *x.equals(y)* возвращает тот же результат, что и *y.equals(x)*.                                            |
| Транзитивный                |	*x.equals(y)* и *y.equals(z)* вместе означают *x.equals(z)*                                                        |
| Последовательный            |	Повторные вызовы возвращают один и тот же результат, при этом сравниваемые поля не изменяются.                     |
| Нулевой                     |	Метод *x.equals(null)* возвращает *false* и никогда не генерирует исключение.                                      |
| Стабильный хеш              | Функция *hashCode()* возвращает одно и то же значение при одном запуске, при этом сравниваемые поля не изменяются. |
| Равные объекты, равные хеши |	Для вызова функции *x.equals(y)* требуется, чтобы *x.hashCode()* был равен *y.hashCode()*.                         |
| Столкновения разрешены      |	Неравные объекты могут возвращать один и тот же хеш-код.                                                           |

Одинаковые объекты должны возвращать одинаковые хеш-коды, но одинаковые хеш-коды не означают одинаковые объекты. Целое число содержит 
около 4 миллиардов значений, поэтому разные объекты могут иметь одинаковый хеш-код. Такое столкновение допустимо и лишь немного замедляет поиск.

```java
 int aa = "Aa".hashCode();                  // 2112
 int bb = "BB".hashCode();                  // 2112
 boolean sameText = "Aa".equals("BB");      // false
```

Хэш-код также может меняться между двумя запусками одного и того же приложения, поэтому мы никогда не храним его в базе данных или 
файле в качестве идентификатора.

---
#### 3. Почему переопределение только метода equals() приводит к поломке HashSet

Объект HashSet поддерживается объектом HashMap, который хранит свои элементы в массиве корзин. Чтобы найти объект, карта сначала 
вызывает метод hashCode() и распределяет результат, чтобы выбрать корзину. Внутри этой корзины она сравнивает сохраненные значения 
хешей и вызывает метод equals() только для элементов с одинаковым хешем, именно так работает [внутренняя структура HashMap](https://howtodoinjava.com/java/collections/hashmap/how-hashmap-works-in-java/).

Приложение для воспроизведения музыки предоставляет нам реальный пример. Когда пользователь объединяет два плейлиста, приложение 
помещает все песни в HashSet, чтобы удалить дубликаты. В следующем примере используется класс HalfSong, который переопределяет 
метод equals(), но сохраняет значение hashCode() по умолчанию .

```java
 class HalfSong {
     private final String title;
     private final String artist;
 
     HalfSong(String title, String artist) {
         this.title = title;
         this.artist = artist;
     }
 
     @Override
     public boolean equals(Object o) {
         return o instanceof HalfSong other
             && title.equals(other.title)
             && artist.equals(other.artist);
     }
 }
```

```
 Set<HalfSong> merged = new HashSet<>();
 merged.add(new HalfSong("Hello", "Adele"));
 merged.add(new HalfSong("Hello", "Adele"));
 int songCount = merged.size();                                        // 2
 boolean found = merged.contains(new HalfSong("Hello", "Adele"));      // false
 boolean equalSongs = new HalfSong("Hello", "Adele").equals(new HalfSong("Hello", "Adele"));   // true
```

Два объекта равны, но их хеш-коды идентификаторов различаются, поэтому множество никогда не вызывает метод equals() для них и 
сохраняет оба. Объединенный плейлист отображает песню дважды, а метод contains() возвращает false для песни, которая есть в 
множестве. Хэш-карта с ключами HalfSong имеет ту же проблему, и метод get() возвращает null .

---
#### 4. Правильный способ переопределения методов equals() и hashCode()

Правильная пара методов использует одни и те же поля в обоих случаях. В следующем примере песня идентифицируется по названию и 
исполнителю, поэтому метод equals() сравнивает эти два поля, а метод hashCode() объединяет их хеш-коды с помощью [Objects.hash()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#hash(java.lang.Object...)) .

```java
 final class Song {
     private final String title;
     private final String artist;
 
     Song(String title, String artist) {
         this.title = Objects.requireNonNull(title);
         this.artist = Objects.requireNonNull(artist);
     }
 
     @Override
     public boolean equals(Object o) {
         if (this == o) {
             return true;
         }
         return o instanceof Song other
             && title.equals(other.title)
             && artist.equals(other.artist);
     }
 
     @Override
     public int hashCode() {
         return Objects.hash(title, artist);
     }
 
     @Override
     public String toString() {
         return title + " by " + artist;
     }
 }
```

Данный метод включает четыре этапа, охватывающих весь контракт:
- Проверка `this == o` возвращает `true` для одного и того же объекта без сравнения полей.
- Проверка [`instanceof` по шаблону](https://howtodoinjava.com/java/basics/pattern-matching-instanceof/) возвращает `false` для `null` и для других типов, а также преобразует `o` в `Song` в том же выражении.
- Для сравнения полей используется метод `equals()` для объектов. Для полей, которые могут быть равны `null`, проверка на `null` выполняется методом `Objects.equals(a, b)`.
- Метод `hashCode()` использует одни и те же два поля, поэтому одинаковые песни всегда получают один и тот же хеш.

```java
 Song hello = new Song("Hello", "Adele");
 Song copy = new Song("Hello", "Adele");
 Song other = new Song("Hello", "Lionel Richie");
 boolean same = hello.equals(copy);                     // true
 boolean differ = hello.equals(other);                  // false
 boolean nullSafe = hello.equals(null);                 // false
 boolean hashMatch = hello.hashCode() == copy.hashCode();   // true
 Map<Song, Integer> plays = new HashMap<>();
 plays.put(hello, 12);
 Integer count = plays.get(copy);                       // 12
```




При этом структура обоих должна быть условно эквивалентна, т.е. если мы задействовали
в методе compareTo все поля класса, то и в методе equals они все должны быть задействованы.
Фактически желательно при:
 A.equals(B) -> TRUE
 должно быть
 A.compareTo(B) -> 0
