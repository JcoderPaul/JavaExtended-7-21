### Класс TreeSet - [`Class TreeSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

```
java.lang.Object
  java.util.AbstractCollection<E>
    java.util.AbstractSet<E>
      java.util.TreeSet<E>
```

**Параметры типа:** E- тип элементов, поддерживаемых этим набором

**Все реализованные интерфейсы:** [Serializable](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), [Cloneable](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html), [`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), [`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [`NavigableSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html), [`Set<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html), [`SortedSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/SortedSet.html)

```java
public class TreeSet<E> 
  extends AbstractSet <E>
    implements NavigableSet <E>, Cloneable , Serializable
```

Реализация [NavigableSet](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html) основана на [TreeMap](https://docs.oracle.com/javase/8/docs/api/java/util/TreeMap.html). 
Элементы упорядочиваются либо в соответствии с их [естественным порядком](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html), либо с помощью параметра, [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html) предоставленного при создании объекта, в зависимости от используемого конструктора. 

Данная реализация гарантирует логарифмическую временную стоимость (log(n)) для основных операций ( add, removeи contains).

**Обратите внимание**, что порядок, поддерживаемый множеством (независимо от того, предоставлен ли явный компаратор), должен соответствовать принципу равенства , чтобы корректно реализовать
Set интерфейс. (*См. Comparable или Comparatorдля точного определения принципа соответствия принципу равенства.*) Это объясняется тем, что Set интерфейс определяется через операцию equals, но
TreeSet экземпляр выполняет все сравнения элементов, используя свой метод compareTo (или compare), поэтому два элемента, которые считаются равными этим методом, с точки зрения множества, 
равны. Поведение множества является корректно определенным, даже если его порядок не соответствует принципу равенства; оно просто не подчиняется общему контракту интерфейса Set.

**Обратите внимание, что данная реализация не синхронизирована.** Если несколько потоков одновременно обращаются к набору данных в виде дерева, и хотя бы один из потоков изменяет этот набор, 
необходимо выполнить внешнюю синхронизацию. Обычно это достигается путем синхронизации с некоторым объектом, который естественным образом инкапсулирует набор данных. Если такого объекта не 
существует, набор данных следует «обернуть» с помощью соответствующего [Collections.synchronizedSortedSet](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#synchronizedSortedSet-java.util.SortedSet-) метода. Лучше всего это делать во время создания набора данных, чтобы предотвратить случайный несинхронизированный доступ к нему:

```java
   SortedSet s = Collections.synchronizedSortedSet(new TreeSet(...));
```
   
Итераторы, возвращаемые iterator методом этого класса, *являются быстродействующими (fail-fast)*: если множество изменяется в любое время после создания итератора, любым способом, кроме как 
через собственный remove метод итератора, итератор выбросит исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). 
Таким образом, при одновременном изменении итератор быстро и корректно завершает работу, а не рискует столкнуться с произвольным, недетерминированным поведением в неопределенный момент в будущем.

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии при наличии несинхронизированных 
одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключения ConcurrentModificationException по мере возможности. Поэтому было бы неправильно писать программу, 
корректность которой зависит от этого исключения: *быстрое реагирование итераторов на ошибки следует использовать только для обнаружения ошибок.*

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**См. также:** [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html), [HashSet](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html), [Comparable](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html), [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html), [TreeMap](https://docs.oracle.com/javase/8/docs/api/java/util/TreeMap.html), [Serialized Form](https://docs.oracle.com/javase/8/docs/api/serialized-form.html#java.util.TreeSet)

**Резюме:** Обобщенный класс `TreeSet<E>` представляет структуру данных в виде дерева, в котором все объекты хранятся
в отсортированном виде по возрастанию. TreeSet является наследником класса AbstractSet и реализует интерфейс NavigableSet, 
а следовательно, и интерфейс SortedSet. **!!! НЕ ХРАНИТ NULL !!!**

**В классе TreeSet определены следующие конструкторы:**
- `TreeSet()` - создает пустое дерево;
- `TreeSet(Collection<? extends E> col)` - создает дерево, в которое добавляет все элементы коллекции col;
- `TreeSet(SortedSet <E> set)` - создает дерево, в которое добавляет все элементы сортированного набора set;
- `TreeSet(Comparator<? super E> comparator)` - создает пустое дерево, где все добавляемые элементы впоследствии будут отсортированы компаратором;

TreeSet поддерживает все стандартные методы для вставки и удаления элементов.

**Доп. материал:**
- [Java TreeSet](https://www.w3schools.com/java/java_treeset.asp)
- [A Guide to TreeSet in Java](https://www.baeldung.com/java-tree-set)
- [Java TreeSet Methods](https://www.w3schools.com/java/java_ref_treeset.asp)
- [TreeSet in Java](https://www.geeksforgeeks.org/java/treeset-in-java-with-examples/)
- [Java TreeSet: Sorted Set, Comparators and Navigation](https://howtodoinjava.com/java/collections/java-treeset-class/)
- [Java TreeSet](https://www.programiz.com/java-programming/treeset)
- [Sorting Smarts in Java: TreeSet and TreeMap](https://dev.to/arshisaxena26/sorting-smarts-in-java-treeset-and-treemap-241g)
- [Деревья TreeSet и интерфейсы SortedSet и NavigableSet](https://metanit.com/java/tutorial/5.5.php)
- [TreeSet в Java](https://javarush.com/groups/posts/treeset-v-java)

---
### Интерфейс NavigableSet - [`Interface NavigableSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html)

**Параметры типа:** E- тип элементов, поддерживаемых этим набором

**Все суперинтерфейсы:** [`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), [`Set<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html), [`SortedSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/SortedSet.html)

**Все известные реализующие классы:** [ConcurrentSkipListSet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListSet.html), [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)

```java
  public interface NavigableSet<E>
    extends SortedSet<E>
```

Расширенный [SortedSet](https://docs.oracle.com/javase/8/docs/api/java/util/SortedSet.html) интерфейс содержит методы навигации, сообщающие о ближайших совпадениях для заданных целей поиска. 
Методы lower, floor, ceiling, и higher возвращают элементы соответственно меньше, меньше или равно, больше или равно и больше заданного элемента, возвращая , null если такого элемента нет. 
Доступ к множеству NavigableSet и обход его могут осуществляться как в восходящем, так и в нисходящем порядке. Метод descendingSet возвращает представление множества с инвертированными 
значениями всех реляционных и направленных методов. Производительность операций и представлений в восходящем порядке, вероятно, будет выше, чем в нисходящем. Этот интерфейс дополнительно 
определяет методы pollFirst и, pollLast которые возвращают и удаляют самый низкий и самый высокий элемент, если он существует, в противном случае возвращая null. Методы subSet, headSet, и 
tailSet отличаются от одноименных SortedSet методов тем, что принимают дополнительные аргументы, описывающие, являются ли нижние и верхние границы включающими или исключающими. Подмножества 
любого множества NavigableSet должны реализовывать этот NavigableSet интерфейс.

Возвращаемые значения методов навигации могут быть неоднозначными в реализациях, допускающих вставку null элементов. Однако даже в этом случае результат можно уточнить, проверив contains(null). 
Чтобы избежать подобных проблем, рекомендуется в реализациях этого интерфейса не допускать вставку null элементов. (**Обратите внимание, что отсортированные множества [Comparable](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) элементов по своей природе не допускают null.**)

Методы [subSet(E, E)](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html#subSet-E-E-), [headSet(E)](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html#headSet-E-), и [tailSet(E)](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html#tailSet-E-) заданы таким образом, чтобы возвращать значение SortedSet, позволяющее совместимым реализациям SortedSet адаптироваться для реализации NavigableSet, однако расширениям и реализациям этого интерфейса рекомендуется переопределять эти методы, чтобы они возвращали значение NavigableSet.

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

Интерфейс NavigableSet расширяет интерфейс SortedSet и позволяет извлекать элементы на основании их значений.

**NavigableSet определяет следующие методы:**
- `E ceiling(E obj)` - ищет в наборе наименьший элемент e, который больше obj (e >=obj). Если такой элемент найден, то он возвращается в качестве результата. Иначе возвращается null.
- `E floor(E obj)` - ищет в наборе наибольший элемент e, который меньше элемента obj (e <=obj). Если такой элемент найден, то он возвращается в качестве результата. Иначе возвращается null.
- `E higher(E obj)` - ищет в наборе наименьший элемент e, который больше элемента obj (e >obj). Если такой элемент найден, то он возвращается в качестве результата. Иначе возвращается null.
- `E lower(E obj)` - ищет в наборе наибольший элемент e, который меньше элемента obj (e <obj). Если такой элемент найден, то он возвращается в качестве результата. Иначе возвращается null.
- `E pollFirst()` - возвращает первый элемент и удаляет его из набора
- `E pollLast()` - возвращает последний элемент и удаляет его из набора
- `NavigableSet<E> descendingSet()` - возвращает объект NavigableSet, который содержит все элементы первичного набора NavigableSet в обратном порядке
- `NavigableSet<E> headSet(E upperBound, boolean incl)` - возвращает объект NavigableSet, который содержит все элементы первичного набора NavigableSet до upperBound. Параметр incl при значении true, позволяет
включить в выходной набор элемент upperBound
- `NavigableSet<E> tailSet(E lowerBound, boolean incl)` - возвращает объект NavigableSet, который содержит все элементы первичного набора NavigableSet, начиная с lowerBound. Параметр incl при значении true, позволяет включить в выходной набор элемент lowerBound
- `NavigableSet<E> subSet(E lowerBound, boolean lowerIncl, E upperBound, boolean highIncl)` - возвращает объект NavigableSet, который содержит все элементы первичного набора NavigableSet от lowerBound до upperBound.

**Доп. материал:**
- [NavigableSet in Java](https://www.geeksforgeeks.org/java/navigableset-java-examples/)
- [SortedSet, NavigableSet and TreeSet in Java](https://www.examclouds.com/java/java-core/java-sortedset-navigableset-treeset)
- [Java NavigableSet Interface](https://www.programiz.com/java-programming/navigableset)
- [Java NavigableSet Tutorial with Examples](https://o7planning.org/13449/java-navigableset)
- [Java NavigableSet](https://jenkov.com/tutorials/java-collections/navigableset.html)
- [Extending Collection with Set, SortedSet and NavigableSet](https://dev.java/learn/api/collections-and-streams/collections-framework/sets/)
- [Интерфейсы SortedMap и NavigableMap. Класс TreeMap](https://metanit.com/java/tutorial/5.9.php)
- [Mastering Java NavigableSet with TreeSet](https://medium.com/@pkgmalinda/mastering-java-navigableset-with-treeset-b84a21b8aa4b)
- [NavigableSet in Java with Example](https://www.javastudypoint.com/2019/03/navigableset-in-java-with-example.html)
- [Интерфейс NavigableSet Java описание](https://java-blog.ru/collections/interfeys-navigableset-java)

---
### Интерфейс SortedSet - [`Interface SortedSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/SortedSet.html)

**Параметры типа:** E- тип элементов, поддерживаемых этим набором

**Все суперинтерфейсы:** [Collection<E>](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [Iterable<E>](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), [Set<E>](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)

**Все известные подинтерфейсы:** [`NavigableSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html)

**Все известные реализующие классы:** [ConcurrentSkipListSet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListSet.html), [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)

```java
  public interface SortedSet<E> 
    extends Set <E>
```

Интерфейс [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html), который дополнительно обеспечивает полный порядок элементов. Элементы упорядочиваются с использованием их 
[естественного порядка](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) или, как [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html) 
правило, заданного при создании отсортированного множества. Итератор множества будет обходить множество в порядке возрастания элементов. Предоставляется несколько дополнительных операций 
для использования преимуществ упорядочивания. (Этот интерфейс является аналогом интерфейса для работы с множествами [SortedMap](https://docs.oracle.com/javase/8/docs/api/java/util/SortedMap.html).)

Все элементы, вставляемые в отсортированное множество, должны реализовывать интерфейс Comparable (или приниматься указанным компаратором). Кроме того, все такие элементы должны быть взаимно 
сравнимы: метод `e1.compareTo(e2)` или `comparator.compare(e1, e2)` не должен генерировать исключение ClassCastException для каких-либо элементов `e1` и `e2` в отсортированном множестве. 
Попытки нарушить это ограничение приведут к тому, что соответствующий метод или вызов конструктора вызовет исключение ClassCastException.

Следует отметить, что порядок, поддерживаемый отсортированным множеством (независимо от того, предоставлен ли явный компаратор), должен соответствовать операции равенства, если отсортированное 
множество должно корректно реализовывать интерфейс Set. (См. интерфейс Comparable или интерфейс Comparator для точного определения понятия « соответствие операции равенства».) Это объясняется 
тем, что интерфейс Set определен через операцию равенства, но отсортированное множество выполняет все сравнения элементов с помощью своего метода compareTo (или compare), поэтому два элемента, 
которые считаются равными этим методом, с точки зрения отсортированного множества, равны. Поведение отсортированного множества является корректно определенным, даже если его порядок не соответствует 
операции равенства; он просто не подчиняется общему контракту интерфейса Set.

Все классы, реализующие отсортированные множества общего назначения, должны предоставлять четыре «стандартных» конструктора: 
- 1 - Конструктор типа void (без аргументов), создающий пустое отсортированное множество, отсортированное в соответствии с естественным порядком его элементов.
- 2 - Конструктор с одним аргументом типа Comparator, создающий пустое отсортированное множество, отсортированное в соответствии с указанным компаратором.
- 3 - Конструктор с одним аргументом типа Collection, создающий новое отсортированное множество с теми же элементами, что и его аргумент, отсортированное в соответствии с естественным порядком элементов.
- 4 - Конструктор с одним аргументом типа SortedSet, создающий новое отсортированное множество с теми же элементами и тем же порядком, что и входное отсортированное множество. Невозможно принудительно выполнить эту рекомендацию, поскольку интерфейсы не могут содержать конструкторы.

**Примечание:** некоторые методы возвращают подмножества с ограниченными диапазонами. Такие диапазоны являются полуоткрытыми, то есть они включают свою нижнюю конечную точку, но не верхнюю 
(где это применимо). Если вам нужен закрытый диапазон (который включает обе конечные точки), и тип элемента позволяет вычислить преемника заданного значения, просто запросите поддиапазон от 
lowEndpoint до successor(highEndpoint). Например, предположим, что s — это отсортированный набор строк. Следующий способ позволяет получить представление, содержащее все строки из s от low до 
high включительно:

```java
   SortedSet<String> sub = s.subSet(low, high+"\0");
```

Аналогичный метод можно использовать для создания открытого диапазона (который не содержит ни одной из конечных точек). Следующий способ позволяет получить представление, содержащее все строки 
в диапазоне от нижнего до верхнего предела, исключая:

```java
   SortedSet<String> sub = s.subSet(low+"\0", high);
```

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**Резюме:** Интерфейс SortedSet предназначен для создания коллекций, который хранят элементы в отсортированном виде (сортировка по возрастанию). SortedSet расширяет интерфейс Set, поэтому такая 
коллекция опять же хранит только уникальные значения.

**SortedSet предоставляет следующие методы:**
- `E first()` - возвращает первый элемент набора;
- `E last()` - возвращает последний элемент набора;
- `SortedSet<E> headSet(E end)` - возвращает объект SortedSet, который содержит все элементы первичного набора до элемента end;
- `SortedSet<E> subSet(E start, E end)` - возвращает объект SortedSet, который содержит все элементы первичного набора между элементами start и end;
- `SortedSet<E> tailSet(E start)` - возвращает объект SortedSet, который содержит все элементы первичного набора, начиная с элемента start;

**См. также:** [Set](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html), [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html), [SortedMap](https://docs.oracle.com/javase/8/docs/api/java/util/SortedMap.html), [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [Comparable](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html), [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html), [ClassCastException](https://docs.oracle.com/javase/8/docs/api/java/lang/ClassCastException.html)

**Доп. материал:**
- [SortedSet Interface in Java](https://www.geeksforgeeks.org/java/sortedset-java-examples/)
- [Java SortedSet Tutorial with Examples](https://o7planning.org/13457/java-sortedset)
- [Java SortedSet](https://jenkov.com/tutorials/java-collections/sortedset.html)
- [The SortedSet Interface](https://www.cs.auckland.ac.nz/references/java/java1.5/tutorial/collections/interfaces/sorted-set.html)
- [Java SortedSet Interface](https://www.programiz.com/java-programming/sortedset)
- [Java - SortedSet Interface](https://www.tutorialspoint.com/java/java_sortedset_interface.htm)
