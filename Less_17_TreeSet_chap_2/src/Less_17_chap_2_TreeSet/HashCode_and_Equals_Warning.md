**!!! При создании собственных классов всегда переназначаем HashCode и Equals !!!**

При этом структура обоих должна быть условно эквивалентна, т.е. если мы задействовали
в методе compareTo все поля класса, то и в методе equals они все должны быть задействованы.

Фактически желательно при:
```
 A.equals(B) -> TRUE
 должно быть
 A.compareTo(B) -> 0
```

---
- [Исходная статья (ENG)](https://howtodoinjava.com/java/basics/java-hashcode-equals-methods/)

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

#### 4.1. `instanceof` или `getClass()` в `equals()`

Проверка `instanceof` также принимает подклассы, в то время как `getClass() != o.getClass()` принимает только точный класс. 
Если подкласс добавляет поле в `equals()`, проверка `instanceof` нарушает симметрию, поскольку родительский класс утверждает, 
что поле равно дочернему, а дочерний класс утверждает, что поле не равно.

Объявление класса как `final`, как это делает Song, решает проблему, поэтому `instanceof` — более простой выбор для классов-значений. 
Для класса, который должен оставаться открытым для расширения, мы используем `getClass()`, или же предпочитаем композицию 
подклассу, добавляющему состояние.

#### 4.2. Сравнение целочисленных и строковых полей с помощью оператора `==`

Распространенная ошибка — сравнение полей-оберток или строковых полей с помощью оператора `==` внутри метода `equals()`. 
Код проходит небольшие тесты, потому что `Integer.valueOf()` возвращает [кэшированные целочисленные объекты](https://howtodoinjava.com/java-examples/internal-cache-wrapper-classes/) 
для значений от -128 до 127.

```java
 Integer smallA = 100;
 Integer smallB = 100;
 boolean smallSame = smallA == smallB;                  // true, cached
 Integer bigA = 1000;
 Integer bigB = 1000;
 boolean bigSame = bigA == bigB;                        // false
 boolean bigEqual = Objects.equals(bigA, bigB);         // true
```

Метод equals(), использующий оператор `==` для целочисленного идентификатора, работает для идентификатора 100 и не работает 
для идентификатора 1000. Мы сравниваем поля объектов с помощью equals() или Objects.equals(), и используем `==` только для 
примитивных типов, таких как `int` и `long`. Для полей типа `double` и `float` методы `Double.compare()` и `Float.compare()`
обрабатывают `NaN` и `-0.0` так же, как и `Double.equals()`.

---
#### 5. Records  генерируют методы equals() и hashCode().

Java - [record](https://howtodoinjava.com/java/java-record-type/) получает от компилятора методы equals(), hashCode() и 
toString(), основываясь на всех своих компонентах. Когда класс содержит только данные, запись заменяет весь класс Song одной 
строкой кода.

```java
 record Track(String title, String artist) {}
```

```java
 Track t1 = new Track("Hello", "Adele");
 Track t2 = new Track("Hello", "Adele");
 boolean recordEqual = t1.equals(t2);                   // true
 boolean recordHash = t1.hashCode() == t2.hashCode();   // true
 String shown = t1.toString();                          // "Track[title=Hello, artist=Adele]"
```

Сгенерированный метод equals() сравнивает каждый компонент с помощью Objects.equals(), поэтому компонент массива сравнивается 
по ссылке, а не по содержимому. Запись, содержащая массив строк (String[]) , должна заменить методы equals() и hashCode() на 
Arrays.equals() и Arrays.hashCode() или содержать неизменяемый список (List).

```java
 record Album(String name, String[] tracks) {}
```

```java
 record AlbumList(String name, List<String> tracks) {}
```

```java
 Album album1 = new Album("25", new String[] {"Hello"});
 Album album2 = new Album("25", new String[] {"Hello"});
 boolean albumEqual = album1.equals(album2);            // false
 boolean listEqual = new AlbumList("25", List.of("Hello")).equals(new AlbumList("25", List.of("Hello")));   // true
```

---
#### 6. Изменение поля после добавления объекта в HashSet

Хэш-код должен оставаться неизменным, пока объект находится в хэш-коллекции. Если поле, используемое в функции hashCode(), изменяется, 
объект остается в своем старом сегменте, а при каждом поиске в этом сегменте будет искаться новый хэш.

Предположим, редактор плейлистов хранит песни в HashSet и позволяет пользователю исправить опечатку в названии. В следующем классе 
EditableSong есть сеттер для названия, и он использует название в обоих методах.

```java
 class EditableSong {
     private String title;
 
     EditableSong(String title) {
         this.title = title;
     }
 
     void setTitle(String title) {
         this.title = title;
     }
 
     @Override
     public boolean equals(Object o) {
         return o instanceof EditableSong other && title.equals(other.title);
     }
 
     @Override
     public int hashCode() {
         return title.hashCode();
     }
 }
```

```java
 EditableSong song = new EditableSong("Helo");
 Set<EditableSong> library = new HashSet<>();
 library.add(song);
 song.setTitle("Hello");
 boolean stillThere = library.contains(song);           // false
 boolean removed = library.remove(song);                // false
 int librarySize = library.size();                      // 1
```

В наборе по-прежнему хранится песня, но методы contains() и remove() не могут её найти. Чтобы изменить ключ, мы удаляем объект, 
изменяем его и добавляем снова, или делаем класс неизменяемым, чтобы эта проблема не возникла. Руководство 
[по неизменяемым классам](https://howtodoinjava.com/java/basics/how-to-make-a-java-class-immutable/) и статья о том, как 
[разработать хороший ключ для HashMap](https://howtodoinjava.com/java/collections/hashmap/design-good-key-for-hashmap/), 
рассматривают оба варианта.

---
#### 7. Генерация методов equals() и hashCode() с помощью инструментов.

Методы, написанные вручную, короткие и используют Objects.hash(), но большинство команд генерируют их автоматически. 
Каждый вариант создает один и тот же контракт, поэтому выбор зависит от проекта.

- IntelliJ IDEA генерирует оба метода с помощью команды Code | Generate | equals() и hashCode(), а Eclipse — с помощью команды Source | Generate hashCode() и equals() . В обоих случаях мы можем выбрать поля.
- Lombok генерирует их во время компиляции из аннотаций @EqualsAndHashCode или @Data, а @EqualsAndHashCode.Exclude исключает поле.
- Apache Commons Lang предлагает [классы EqualsBuilder](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/builder/EqualsBuilder.html) и HashCodeBuilder для кода, созданного до появления Objects.hash() .
- Библиотека [EqualsVerifier](https://jqno.nl/equalsverifier/) (версия 4.5.2) проверяет весь контракт в модульном тесте с помощью метода EqualsVerifier.forClass(Song.class).verify() .

В следующем примере показаны построители Commons Lang 3.21.0. В обоих методах мы вызываем метод append() один раз для каждого поля, 
а два числа, передаваемые в HashCodeBuilder, являются нечетным начальным значением и нечетным множителем, а не значениями полей.

```java
 final class CatalogSong {
     private final String title;
     private final String artist;
 
     CatalogSong(String title, String artist) {
         this.title = title;
         this.artist = artist;
     }
 
     @Override
     public boolean equals(Object o) {
         if (!(o instanceof CatalogSong other)) {
             return false;
         }
         return new EqualsBuilder()
             .append(title, other.title)
             .append(artist, other.artist)
             .isEquals();
     }
 
     @Override
     public int hashCode() {
         return new HashCodeBuilder(17, 37).append(title).append(artist).toHashCode();
     }
 }
```

```java
 boolean builderEqual = new CatalogSong("Hello", "Adele").equals(new CatalogSong("Hello", "Adele"));   // true
 boolean builderHash = new CatalogSong("Hello", "Adele").hashCode() == new CatalogSong("Hello", "Adele").hashCode();   // true
```

Когда мы вообще не можем изменить класс, например, сгенерированный класс [без геттеров](https://howtodoinjava.com/java/basics/compare-objects-without-getter/), 
метод EqualsBuilder.reflectionEquals() сравнивает приватные поля с помощью рефлексии.

---
#### 8. Методы equals() и hashCode() в сущностях JPA

Сущности JPA требуют особой осторожности, поскольку их идентификатор равен null до тех пор, пока сущность не будет сохранена, а 
Hibernate может возвращать прокси-подкласс вместо класса сущности. Метод equals(), основанный на сгенерированном идентификаторе, 
рассматривает две новые сущности как равные, а проверка getClass() для прокси-объекта завершается неудачей.

- Используйте естественный, неизменяемый бизнес-ключ, например, ISBN или адрес электронной почты, если таковой имеется у организации.
- Если существует только сгенерированный идентификатор, сравнивайте идентификаторы только в том случае, если оба не равны null, и возвращайте константу из метода hashCode(), например, фиксированное число, такое как 31 (а не getClass().hashCode() , которое отличается для прокси), чтобы хеш не изменялся после сохранения.
- Считывайте поля другого объекта через геттеры, поскольку прокси загружает свое состояние только при вызове метода.

В статье, посвященной [равенству сущностей и идентификации в Hibernate](https://howtodoinjava.com/hibernate/hibernate-entities-equality-and-identity/), 
эти случаи рассматриваются на наглядном примере.

---
#### 9. Часто задаваемые вопросы о функциях hashCode() и equals()

Коллизии хешей и хеш-код идентификатора сбивают с толку многих разработчиков, поэтому первые два ответа рассматривают эти вопросы.

#### 9.1. Могут ли два разных объекта иметь одинаковый хеш-код?

Да. Контракт это допускает, и «Aa» и «BB» оба возвращают 2112, как мы видели в разделе 2 (см. выше). HashMap по-прежнему работает, 
потому что он вызывает функцию equals() для различения элементов в одном сегменте. Множество коллизий только замедляют поиск.

#### 9.2. Является ли значение hashCode() по умолчанию адресом объекта в памяти?

Нет. В документации Javadoc хеш-код идентификатора не привязан к адресу, а HotSpot генерирует число и сохраняет его в заголовке объекта. 
Объекты перемещаются во время сборки мусора, но их хеш-код идентификатора остается неизменным. Метод System.identityHashCode(obj) возвращает 
то же значение, даже если класс переопределяет метод hashCode() .

#### 9.3. Почему в реализациях hashCode() используется умножение на 31?

Число 31 — нечётное простое число, поэтому умножение на него распределяет значения нескольких полей по диапазону целых чисел, сохраняя при 
этом порядок полей. Методы String.hashCode() и Objects.hash() используют число 31. JIT-компилятор также может преобразовать 31 * h в сдвиг и 
вычитание.

#### 9.4. Можно ли использовать изменяемый объект в качестве ключа HashMap?

Да, но мы не должны изменять объект после того, как поместили его в Map-у. HashMap помещает каждую запись в корзину, выбранную из хеш-кода ключа. 
Если поле, используемое в hashCode(), изменяется, get() ищет в другой корзине и возвращает null, даже если запись все еще находится в карте, 
как показано в разделе 6 (см. выше).

#### 9.5. Вызывает ли оператор == функцию equals()?

Нет. Оператор `==` сравнивает ссылки на объекты и значения примитивных типов, и Java не позволяет его переопределять. Для сравнения содержимого 
двух объектов мы вызываем метод equals() или Objects.equals(a, b), когда любая из сторон может быть равна null .

---
#### 10. Заключение

Метод equals() по умолчанию сравнивает ссылки, а метод hashCode() по умолчанию возвращает хеш-код идентичности, поэтому классы значений 
переопределяют оба метода. Контракт содержит одно правило, от которого зависят коллекции на основе хешей, а именно, что равные объекты 
возвращают равные хеш-коды.

Если переопределен только метод equals(), HashSet сохраняет дубликаты, а HashMap возвращает null для содержащихся в нем ключей. 
Мы используем одни и те же поля в обоих методах, сравниваем объекты с помощью Objects.equals() и сохраняем поля ключей хеша без изменений.

Для обычных носителей данных запись генерирует оба метода, с одним нюансом для компонентов массива. Lombok, IDE, Commons Lang и 
EqualsVerifier помогают в больших кодовых базах. Более подробные основные темы перечислены в руководстве по Java, а руководство по 
объектно-ориентированному программированию объясняет, где уместны объекты-значения.

#### 11. Список источников

- [Object.equals() and hashCode() Javadoc, Java 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object))
- [java.util.Objects Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html)
- [Record.equals() Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Record.html#equals(java.lang.Object))
- [HashMap Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)
- [EqualsVerifier](https://jqno.nl/equalsverifier/)

### [Source Code on Github](https://github.com/lokeshgupta1981/Core-Java/tree/master/src/main/java/com/howtodoinjava/core/basic)
