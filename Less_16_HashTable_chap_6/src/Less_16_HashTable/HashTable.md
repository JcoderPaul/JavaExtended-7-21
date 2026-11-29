- [Class `Hashtable<K,V>`](https://docs.oracle.com/javase/8/docs/api/java/util/Hashtable.html)

---
### Класс Hashtable

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

```
java.lang.Object
  java.util.Dictionary<K,V>
    java.util.Hashtable<K,V>
```

**Все реализованные интерфейсы:** [Serializable](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), [Cloneable](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html), [`Map<K,V>`](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html)
**Известные подклассы:** [Properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html), [UIDefaults](https://docs.oracle.com/javase/8/docs/api/javax/swing/UIDefaults.html)

```java
public class Hashtable<K,V>
  extends Dictionary<K,V>
    implements Map<K,V>, Cloneable, Serializable
```

Этот класс реализует хеш-таблицу, которая сопоставляет ключи со значениями. В качестве ключа или значения может использоваться любой не NULL объект, 
не являющийся хеш-таблицей. Для успешного хранения и извлечения объектов из хеш-таблицы объекты, используемые в качестве ключей, должны реализовывать 
методы hashCode и equals.

Экземпляр Hashtable имеет два параметра, влияющих на его производительность: начальную емкость и коэффициент загрузки. Емкость — это количество корзин 
в хеш-таблице, а начальная емкость — это просто емкость на момент создания хеш-таблицы. Обратите внимание, что хеш-таблица открыта: в случае «коллизии 
хешей» одна корзина хранит несколько записей, которые должны быть найдены последовательно. Коэффициент загрузки — это показатель того, насколько 
заполненной может стать хеш-таблица, прежде чем ее емкость будет автоматически увеличена. Параметры начальной емкости и коэффициента загрузки являются 
лишь подсказками для реализации. Точные детали того, когда и вызывается ли метод перехеширования, зависят от реализации.

Как правило, коэффициент загрузки по умолчанию (0,75) обеспечивает хороший компромисс между затратами времени и пространства. Более высокие значения 
уменьшают накладные расходы на пространство, но увеличивают время, необходимое для поиска записи (что отражается в большинстве операций хэш-таблиц , 
включая get и put ).

Начальная емкость определяет компромисс между нерациональным использованием памяти и необходимостью выполнения операций перехеширования, которые требуют 
значительных затрат времени. Операции перехеширования не потребуются, если начальная емкость превышает максимальное количество элементов, которое будет 
содержать хеш-таблица, деленное на коэффициент загрузки. Однако слишком большое значение начальной емкости может привести к неоправданному расходу памяти.

Если необходимо внести много записей в таблицу Hashtable, создание таблицы с достаточно большой емкостью может позволить вставлять записи более эффективно, 
чем автоматическое перехеширование по мере необходимости для расширения таблицы.

В этом примере создается хеш-таблица чисел. В качестве ключей используются названия чисел:

```java   
   Hashtable<String, Integer> numbers
     = new Hashtable<String, Integer>();
   numbers.put("one", 1);
   numbers.put("two", 2);
   numbers.put("three", 3);
```

Для получения числа используйте следующий код:

```java
   Integer n = numbers.get("two");
   if (n != null) {
     System.out.println("two = " + n);
   }
```

Итераторы, возвращаемые методом `iterator` коллекций, возвращаемых всеми методами `collection view` этого класса, являются быстродействующими (fail-fast): 
если структура Hashtable изменяется в любое время после создания итератора, любым способом, кроме как через собственный метод `remove` итератора, итератор 
выбросит исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). Таким образом, 
при одновременном изменении итератор быстро и корректно завершает работу, а не рискует столкнуться с произвольным, недетерминированным поведением в 
неопределенное время в будущем. Перечисления, возвращаемые методами `keys` и `elements` класса Hashtable, не являются быстродействующими (fail-fast).

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии 
при наличии несинхронизированных одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html) в меру своих возможностей. Поэтому было бы неправильно писать программу, 
корректность которой зависит от этого исключения: быстрое реагирование итераторов на ошибки следует использовать только для обнаружения ошибок.

Начиная с платформы Java 2 версии 1.2, этот класс был модернизирован для реализации интерфейса Map, став членом [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html). В отличие от новых реализаций коллекций, Hashtable является синхронизированным. 
Если потокобезопасная реализация не требуется, рекомендуется использовать HashMap вместо Hashtable. Если требуется потокобезопасная реализация с высокой степенью 
параллелизма, рекомендуется использовать [ConcurrentHashMap](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html) вместо Hashtable.

**См. также:** [Object.hashCode()](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode--), [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [Map](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html), [HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html), [TreeMap](https://docs.oracle.com/javase/8/docs/api/java/util/TreeMap.html), [Hashtable](https://docs.oracle.com/javase/8/docs/api/java/util/Hashtable.html), [Serialized Form](https://docs.oracle.com/javase/8/docs/api/serialized-form.html#java.util.LinkedHashMap)

**Конструкторы:**
- `Hashtable()` - Этот стандартный конструктор хэщ-таблицы, который создаёт экземпляр класса Hashtable.
- `Hashtable(int size)` - Этот конструктор принимает целочисленный параметр и создаёт хэш-таблицу, имеющая начальный размер, заданный размером целочисленного значения.
- `Hashtable(int size, float fillRatio)` - Это создаёт хэш-таблицу, в которой есть начальный размер, указанный в size, и коэффициент заполнения, заданный fillRatio. Этот коэффициент должен принимать значение между 0.0 и 1.0, и он определяет, насколько полной может быть хэш-таблица прежде чем она будет изменена в размерах.
- `Hashtable(Map < ? extends K, ? extends V > t)` - Это построит Hashtable с указанными отображениями.

Помимо стандартных методов, определённых интерфейсом Map, Hashtable определяет следующие методы:
- `void clear()` - Сбрасывает и очищает хэш-таблицу.
- `Object clone()` - Возвращает дубликат вызываемого объекта.
- `boolean contains(Object value)` - Возвращает true, если некое значение равняется значению, существующему в хэш-таблице. Возвращает false, если значение не было найдено.
- `boolean containsKey(Object key)` - Возвращает true, если некий ключ равняется ключу, существующему в хэш-таблице. Возвращает false, если ключ не был найден.
- `boolean containsValue(Object value)` - Возвращает true, если некое значение равняется значению, существующему в хэш-таблице. Возвращает false если значение не было найдено.
- `Enumeration elements()` - Возвращает перечисление значений, содержащихся в хэш-таблице.
- `Object get(Object key)` - Возвращает объект, содержащий значение, связанное с ключом. Если ключ не находится в хэш-таблицы, возвращается нулевой объект.
- `boolean isEmpty()` - Возвращает true, если хэш-таблица пустая; возвращает false, если она содержит хотя бы один ключ.
- `Enumeration keys()` - Возвращает перечисление ключей, содержащихся в хэш-таблице.
- `Object put(Object key, Object value)` - Вставляет ключ и значение в хэш-таблицу. Возвращает ноль, если ключ ещё не в хэш-таблице, возвращает предыдущее значение, связанное с ключом, если ключ уже в хэш-таблице.
- `void rehash()` - Увеличивает размер хэш-таблицы и переопределяет все её ключи.
- `Object remove(Object key)` - Удаляет ключ и его значение. Возвращает значение, связанное с ключом. Если ключ отсутствует в хэш-таблице, возвращается нулевой объект.
- `int size()` - Возвращает количество записей в хэш-таблице.
- `String toString()` - Возвращает строковый эквивалент хэш-таблицы.

---
**Доп. материалы:**
- [Hashtable in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/hashtable-in-java/)
- [An Introduction to Java.util.Hashtable Class **(from baeldung.com)**](https://www.baeldung.com/java-hash-table)
- [Java Hashtable: Why It Is Legacy and What to Use Instead **(from howtodoinjava.com)**](https://howtodoinjava.com/java/collections/hashtable-class/)
- [Java Hashtable](https://codegym.cc/groups/posts/218-what-is-hashtable-java-hashtable-with-examples)
- [Hashtable in Java](https://javatrainingschool.com/hashtable-in-java/)
- [Java Hash Tables — Best Practices and Common Problems **(from medium.com)**](https://medium.com/@AlexanderObregon/mastering-java-hash-tables-best-practices-and-common-pitfalls-c0ea0b99a1c0)
- [Hash Table - Data Structure **(from interviewcake.com)**](https://www.interviewcake.com/concept/java/hash-map)
- [Hashtable in java with example](https://beginnersbook.com/2014/07/hashtable-in-java-with-example/)
- [Hashtable in Java: Working, Methods and Example Programs](https://codingnotes.it.com/hashtable-in-java/)
- [Java - The Hashtable Class](https://www.tutorialspoint.com/java/java_hashtable_class.htm)
- [Hashing and Hash Tables (PDF) **(from joannakl.github.io)**](https://joannakl.github.io/cs102_f17/notes/lecture9_HashTables.pdf)

---
**Авторы на Medium:**
- [Alexander Obregon](https://medium.com/@AlexanderObregon)
- [Aditya Harendra Mall](https://medium.com/@adityaharendramall)
- [Pratik T](https://medium.com/@pratik.941)
- [Alex Klimenko](https://medium.com/@alxkm)
- [Oleksandr Klymenko GitHub](https://github.com/alxkm)
