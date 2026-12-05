- [`Class LinkedHashSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashSet.html)

---
### Класс LinkedHashSet

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

```
  java.lang.Object
    java.util.AbstractCollection<E>
      java.util.AbstractSet<E>
        java.util.HashSet<E>
          java.util.LinkedHashSet<E>
```
**Параметры типа:** E- тип элементов, поддерживаемых этим набором

**Все реализованные интерфейсы:** [`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), [`Cloneable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html), [`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), [`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [`Set<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)

```java
  public class LinkedHashSet<E>
    extends HashSet<E>
      implements Set<E>, Cloneable, Serializable
```

Реализация интерфейса Set с использованием хеш-таблицы и связанного списка, обеспечивающая предсказуемый порядок итерации. Эта реализация отличается от HashSet тем, что поддерживает 
двусвязный список, проходящий через все её элементы. Этот связанный список определяет порядок итерации, то есть порядок вставки элементов в множество (порядок вставки). Обратите внимание, 
что порядок вставки не изменяется, если элемент повторно вставляется в множество. 

(Элемент `e` повторно вставляется в множество `s`, если вызывается `s.add(e)`, тогда как `s.contains(e)` вернул бы `true` непосредственно перед вызовом.)

Данная реализация избавляет своих клиентов от неопределенного, как правило, хаотичного порядка, обеспечиваемого [HashSet](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html), 
без дополнительных затрат, связанных с [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html). Ее можно использовать для создания копии множества, имеющей тот же порядок, 
что и исходное, независимо от реализации исходного множества:

```java
     void foo(Set s) {
         Set copy = new LinkedHashSet(s);
         ...
     }
```
 
Этот метод особенно полезен, если модуль принимает на вход набор данных, копирует его, а затем возвращает результаты, порядок которых определяется порядком в копии. 

(Клиенты, как правило, ценят, когда результаты возвращаются в том же порядке, в котором они были представлены.)

Этот класс предоставляет все необязательные операции над множествами и допускает нулевые элементы. Как и HashSet, он обеспечивает производительность за постоянное время для основных операций
(добавление, включение и удаление), при условии, что хеш-функция правильно распределяет элементы по корзинам. Производительность, вероятно, будет лишь немного ниже, чем у HashSet, из-за 
дополнительных затрат на поддержание связанного списка, за одним исключением: итерация по LinkedHashSet требует времени, пропорционального размеру множества , независимо от его емкости. 
Итерация по HashSet, вероятно, будет более затратной, требуя времени, пропорционального его емкости.

Связанный хеш-множество имеет два параметра, влияющих на его производительность: начальную емкость и коэффициент загрузки. Они определяются точно так же, как и для HashSet. Однако следует 
отметить, что штраф за выбор чрезмерно высокого значения начальной емкости для этого класса менее существенен, чем для HashSet, поскольку время итерации для этого класса не зависит от емкости.

**Обратите внимание, что данная реализация не синхронизирована.** Если несколько потоков одновременно обращаются к связанному хеш-множеству, и хотя бы один из потоков изменяет это множество, 
необходимо выполнить внешнюю синхронизацию. Обычно это достигается путем синхронизации с каким-либо объектом, который естественным образом инкапсулирует множество. Если такого объекта не 
существует, множество следует «обернуть» с помощью соответствующего [Collections.synchronizedSet](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#synchronizedSet-java.util.Set-) 
метода. Лучше всего это делать во время создания, чтобы предотвратить случайный несинхронизированный доступ к множеству:

```java
   Set s = Collections.synchronizedSet(new LinkedHashSet(...));
```

Итераторы, возвращаемые методом `iterator` этого класса, являются быстродействующими (fail-fast): если множество изменяется в любое время после создания итератора любым способом, кроме как 
через собственный метод `remove` итератора, итератор выбросит исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). 
Таким образом, при одновременном изменении итератор быстро и корректно завершает работу, а не рискует столкнуться с произвольным, недетерминированным поведением в неопределенный момент в будущем.

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии при наличии несинхронизированных 
одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключение ConcurrentModificationException в меру своих возможностей. Поэтому было бы неправильно писать программу, 
корректность которой зависит от этого исключения: *быстрое реагирование итераторов на ошибки следует использовать только для обнаружения ошибок.*

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**См. также:** [Object.hashCode()](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode--), [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html), [HashSet](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html), [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html), [Hashtable](https://docs.oracle.com/javase/8/docs/api/java/util/Hashtable.html), [Serialized Form](https://docs.oracle.com/javase/8/docs/api/serialized-form.html#java.util.LinkedHashSet)

**Повторим:** LinkedHashSet в Java расширяет класс HashSet, но не добавляет собственных методов. LinkedHashSet поддерживает связанный список записей в наборе, в том порядке, в котором они были
вставлены. Это позволяет выполнять итерацию порядка вставки по набору. Т.е. при проходе по LinkedHashSet циклом с использованием итератора элементы будут возвращены в том порядке, в котором они 
были добавлены.

Хэш-код используется как индекс, в котором хранятся данные, связанные с ключом. Преобразование ключа в его хэш-код выполняется автоматически.

**Конструкторы:**
- `HashSet( )` - Этот конструктор создает стандартный HashSet;
- `HashSet(Collection c)` - Этот конструктор инициализирует хэш-набор, используя элементы коллекции c;
- `LinkedHashSet(int capacity)` - Этот конструктор инициализирует емкость LinkedHashSet для заданной целочисленной емкости. Емкость растет автоматически по мере добавления элементов в HashSet;
- `LinkedHashSet(int capacity, float fillRatio)` - Этот конструктор инициализирует как емкость, так и коэффициент заполнения (также называемый нагрузочной способностью) хэш-набора из его аргументов;

**Методы:**
- `boolean add(Object o)` - Добавляет указанный элемент к этому набору, если он еще не присутствует;
- `void clear()` - Удаляет все элементы из этого набора;
- `Object clone()` - Возвращает мелкую копию этого экземпляра HashSet: сами элементы не клонируются;
- `boolean contains(Object o)` - Возвращает true, если этот набор содержит указанный элемент;
- `boolean isEmpty()` - Возвращает true, если этот набор не содержит элементов;
- `Iterator iterator()` - Возвращает итератор по элементам этого набора;
- `boolean remove(Object o)` - Удаляет указанный элемент из этого набора, если он присутствует;
- `int size()` - Возвращает количество элементов в этом наборе (его количество элементов);

---
**См. доп. материалы:**
- [LinkedHashSet in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/linkedhashset-in-java-with-examples/)
- [LinkedHashMap and LinkedHashSet in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/linkedhashmap-and-linkedhashset-in-java/)
- [Java LinkedHashSet **(from w3schools.com)**](https://www.w3schools.com/java/java_linkedhashset.asp)
- [Java LinkedHashSet Methods **(from w3schools.com)**](https://www.w3schools.com/java/java_ref_linkedhashset.asp)
- [A Guide to LinkedHashSet in Java **(from baeldung.com)**](https://www.baeldung.com/java-linkedhashset)
- [java.util.LinkedHashSet Example **(from javacodegeeks.com)**](https://examples.javacodegeeks.com/java-development/core-java/util/linkedhashset/java-util-linkedhashset-example/)
- [LinkedHashSet in Java](https://codegym.cc/groups/posts/linkedhashset-in-java)
- [Java LinkedHashSet Example](https://javaconceptoftheday.com/java-linkedhashset-example/)
- [LinkedHashSet Class in Java with Example](https://beginnersbook.com/2013/12/linkedhashset-class-in-java-with-example/)
- [Java LinkedHashSet](https://www.programiz.com/java-programming/linkedhashset)
- [Java LinkedHashSet Class **(from tutorialspoint.com)**](https://www.tutorialspoint.com/java/util/java_util_linkedhashset.htm)
- [Java LinkedHashSet Example](https://javatutorial.net/java-linkedhashset-example/)
- [LinkedHashSet: примеры (JAVA)](https://xtool.ru/java/linkedhashset/)
