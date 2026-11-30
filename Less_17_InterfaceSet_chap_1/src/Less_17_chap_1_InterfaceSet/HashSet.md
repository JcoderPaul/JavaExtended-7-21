- [`Class HashSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html)

---
### Класс HashSet

```
  java.lang.Object
    java.util.AbstractCollection<E>
      java.util.AbstractSet<E>
        java.util.HashSet<E>
```

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

**Типовые параметры:** **E**- тип элементов, поддерживаемых этим набором

**Все реализованные интерфейсы:** [Serializable](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html) , [Cloneable](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html) , [`Iterable <E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), [`Collection <E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [`Set <E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)

**Известные подклассы:** [JobStateReasons](https://docs.oracle.com/javase/8/docs/api/javax/print/attribute/standard/JobStateReasons.html) , [LinkedHashSet](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashSet.html)

```java
  public class HashSet<E>
    extends AbstractSet<E>
      implements Set<E>, Cloneable, Serializable
```

Хеш-таблица представляет такую структуру данных, в которой все объекты имеют уникальный ключ или хеш-код. Данный ключ позволяет уникально идентифицировать объект в таблице.

Этот класс реализует интерфейс Set, основанный на хеш-таблице (фактически, экземпляре HashMap ). Он не дает никаких гарантий относительно порядка итерации множества; в 
частности, он не гарантирует, что порядок останется постоянным с течением времени. **Этот класс допускает нулевой элемент.** Этот класс обеспечивает производительность 
за постоянное время для основных операций (добавление, удаление, определение содержимого и размера), при условии, что хеш-функция правильно распределяет элементы по 
корзинам. Итерация по этому множеству требует времени, пропорционального сумме размера экземпляра HashSet (количество элементов) и «емкости» базового экземпляра HashMap 
(количество корзин). Таким образом, **очень важно не устанавливать слишком большую начальную емкость (или слишком низкий коэффициент загрузки)**, если важна производительность 
итерации.

**Обратите внимание, что данная реализация не синхронизирована.** Если несколько потоков одновременно обращаются к набору хешей, и хотя бы один из потоков изменяет этот 
набор, необходимо выполнить внешнюю синхронизацию. Обычно это достигается путем синхронизации с каким-либо объектом, который естественным образом инкапсулирует набор. Если 
такого объекта не существует, набор следует «обернуть» с помощью соответствующего [Collections.synchronizedSet](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#synchronizedSet-java.util.Set-) метода. Лучше всего это делать во время создания, чтобы предотвратить случайный несинхронизированный доступ к набору:

```java
   Set s = Collections.synchronizedSet(new HashSet(...));
```

Итераторы, возвращаемые методом `iterator` этого класса, являются быстродействующими (fail-fast): если множество изменяется в любое время после создания итератора любым 
способом, кроме как через собственный метод `remove` итератора, итератор генерирует исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). Таким образом, при одновременном изменении итератор быстро и корректно завершает 
работу, а не рискует столкнуться с произвольным, недетерминированным поведением в неопределенный момент в будущем.

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии при наличии 
несинхронизированных одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html) в меру своих возможностей. Поэтому было бы неправильно писать программу, корректность 
которой зависит от этого исключения: быстрое реагирование итераторов на ошибки следует использовать только для обнаружения ошибок.

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

---
**См. также:**
- [`Interface Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html)
- [`Interface Set<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)
- [`Class TreeSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)
- [`Class HashMap<K,V>`](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)
- [Serialized Form](https://docs.oracle.com/javase/8/docs/api/serialized-form.html#java.util.HashSet)

---
Для создания объекта HashSet можно воспользоваться одним из следующих конструкторов:
- `HashSet()` - создает пустой список;
- `HashSet(Collection<? extends E> col)` - создает хеш-таблицу, в которую добавляет все элементы коллекции col;
- `HashSet(int capacity)` - параметр, capacity указывает начальную емкость таблицы, которая по умолчанию равна 16;
- `HashSet(int capacity, float koef)` - параметр koef или коэффициент заполнения, значение которого должно быть в пределах от 0.0 до 1.0, указывает, насколько должна быть заполнена емкость объектами прежде чем произойдет ее расширение. Например, коэффициент 0.75 указывает, что при заполнении емкости на 3/4 произойдет ее расширение.

**!!! Класс HashSet не добавляет новых методов, реализуя лишь те, что объявлены в родительских классах и применяемых им интерфейсах !!!**

**Методы:**
- `public Iterator iterator()`
- `public int size()`
- `public boolean isEmpty()`
- `public boolean contains(Object o)`
- `public boolean add(Object o)`
- `public boolean addAll(Collection c)`
- `public Object[] toArray()`
- `public boolean remove(Object o)`
- `public boolean removeAll(Collection c)`
- `public boolean retainAll(Collection c)` - (retain — сохранить). Выполняет операцию "пересечение множеств".
- `public void clear()`
- `public Object clone()`

---
**Доп. материалы:**
- [Java HashSet **(from w3schools.com)**](https://www.w3schools.com/java/java_hashset.asp)
- [Java HashSet **(from tpointtech.com)**](https://www.tpointtech.com/java-hashset)
- [HashSet in Java With Examples **(from beginnersbook.com)**](https://beginnersbook.com/2013/12/hashset-class-in-java-with-example/)
- [HashSet in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/hashset-in-java/)
- [Java HashSet Example](https://www.javaguides.net/2018/11/java-hashset-class-methods-with-examples.html)
- [10 Examples of HashSet in Java - Tutorial](https://javarevisited.blogspot.com/2012/06/hashset-in-java-10-examples-programs.html)
- [Java HashSet](https://w3schoolsua.github.io/java/java_hashset_en.html#gsc.tab=0)
- [Java HashSet: How It Works, Examples and Performance](https://howtodoinjava.com/java/collections/java-hashset/)
- [Java HashSet](https://medium.com/@toimrank/java-hashset-6591dd3975f2)
- [Java HashSet Example](https://javaconceptoftheday.com/java-hashset-example/)
- [A Guide to HashSet in Java **(from baeldung.com)**](https://www.baeldung.com/java-hashset)
- [HashSet in java](https://javatrainingschool.com/hashset-in-java/)
- [HashSet и интерфейс Set в Java](https://javarush.com/groups/posts/2147-hashset-v-java)

---
**Article set about Collection (from dev.to):**
- [Mastering Data Structures in Java - Part 1: Arrays](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-1-arrays-2ia3)
- [Mastering Data Structures in Java - Part 2: ArrayList](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-2-arraylist-1co5)
- [Mastering Data Structures in Java - Part 3: LinkedList](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-linkedlist-part-3-3dmm)
- [Mastering Data Structures in Java - Part 4: Stack](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-3-stack-3p7g)
- [Mastering Data Structures in Java - Part 5: Queue](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-4-queue-2o5g)
- [Mastering Data Structures in Java - Part 6: HashSet](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-6-hashset-4c0c)
- [Mastering Data Structures in Java - Part 7: HashMap](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-7-hashmap-2pdm)
- [Mastering Data Structures in Java - Part 8: TreeMap](https://dev.to/mohamad_mhana/mastering-data-structures-in-java-part-8-treemap-1mb)

---
**Авторы на DEV.TO**
- [Mohammed mhanna](https://dev.to/mohamad_mhana)

---
**Авторы на Medium:**
- [Aditya Harendra Mall](https://medium.com/@adityaharendramall)
- [Pratik T](https://medium.com/@pratik.941)
- [Alex Klimenko](https://medium.com/@alxkm)
- [Oleksandr Klymenko GitHub](https://github.com/alxkm)
