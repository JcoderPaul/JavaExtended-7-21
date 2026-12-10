### Класс ArrayList - [`Class ArrayList<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html)

```
  java.lang.Object
    java.util.AbstractCollection<E>
      java.util.AbstractList<E>
        java.util.ArrayList<E>
```
**Все реализованные интерфейсы:**
[`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), 
[`Cloneable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html), 
[`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), 
[`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[`List<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/List.html), 
[`RandomAccess`](https://docs.oracle.com/javase/8/docs/api/java/util/RandomAccess.html)

**Известные подклассы:**
[`AttributeList`](https://docs.oracle.com/javase/8/docs/api/javax/management/AttributeList.html), 
[`RoleList`](https://docs.oracle.com/javase/8/docs/api/javax/management/relation/RoleList.html), 
[`RoleUnresolvedList`](https://docs.oracle.com/javase/8/docs/api/javax/management/relation/RoleUnresolvedList.html)

```java
  public class ArrayList<E>
    extends AbstractList<E>
      implements List<E>, RandomAccess, Cloneable, Serializable
```

Реализация интерфейса List в виде массива с изменяемым размером. Реализует все необязательные операции со списками и допускает все элементы, включая null. 
В дополнение к реализации интерфейса List, этот класс предоставляет методы для управления размером массива, используемого внутри для хранения списка. 
(Этот класс примерно эквивалентен классу Vector, за исключением того, что он не синхронизирован.)

Операции size, isEmpty, get, set, iterator и listIterator выполняются за постоянное время. Операция add выполняется за амортизированное постоянное время, 
то есть добавление n элементов занимает время O(n). Все остальные операции выполняются за линейное время (грубо говоря). Коэффициент константы низок по 
сравнению с реализацией для связанного списка .

Каждый экземпляр ArrayList имеет параметр capacity. Capacity — это размер массива, используемого для хранения элементов списка. Он всегда как минимум равен 
размеру списка. По мере добавления элементов в ArrayList его емкость автоматически увеличивается. Подробности политики увеличения емкости не указаны, за 
исключением того, что добавление элемента имеет постоянную амортизированную временную стоимость.

Приложение может увеличить емкость экземпляра ArrayList перед добавлением большого количества элементов, используя операцию ensureCapacity. Это может уменьшить 
объем инкрементального перераспределения памяти.

**Обратите внимание, что данная реализация не синхронизирована.** Если несколько потоков одновременно обращаются к экземпляру ArrayList, и хотя бы один из потоков 
вносит структурные изменения в список, необходимо выполнить внешнюю синхронизацию. (Структурное изменение — это любая операция, которая добавляет или удаляет один 
или несколько элементов, или явно изменяет размер базового массива; простое изменение значения элемента не является структурным изменением.) Обычно это достигается 
путем синхронизации с некоторым объектом, который естественным образом инкапсулирует список. Если такого объекта не существует, список следует «обернуть» с помощью 
соответствующего [Collections.synchronizedList](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#synchronizedList-java.util.List-) метода. Лучше 
всего это делать во время создания, чтобы предотвратить случайный несинхронизированный доступ к списку:

```java
   List list = Collections.synchronizedList(new ArrayList(...));
```

Итераторы, возвращаемые методами этого класса [iterator](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html#iterator--) и [listIterator](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html#listIterator-int-), быстро завершают работу с ошибкой: если список структурно изменяется в любое 
время после создания итератора, любым способом, кроме как через собственные [remove](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html#remove--) 
и [add](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html#add-E-) методы итератора, итератор выбросит исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). Таким образом, при одновременном изменении итератор быстро и корректно 
завершает работу с ошибкой, а не рискует столкнуться с произвольным, недетерминированным поведением в неопределенный момент в будущем. 

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии при 
наличии несинхронизированных одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключения ConcurrentModificationException по мере 
возможности. Поэтому было бы неправильно писать программу, корректность которой зависит от этого исключения: быстрое реагирование итераторов на ошибки следует 
использовать только для обнаружения ошибок.

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**Повторим:** Класс ArrayList представляет обобщенную коллекцию, которая наследует свою функциональность от класса AbstractList и применяет интерфейс List. Проще 
говоря, ArrayList представляет простой список, аналогичный массиву, за тем исключением, что количество элементов в нем не фиксировано.

ArrayList имеет следующие конструкторы:

- `ArrayList()` - создает пустой список;
- `ArrayList(Collection <? extends E> external_col)` - создает список, в который добавляются все элементы коллекции external_col;
- `ArrayList (int capacity)` - создает список, который имеет начальную емкость capacity.

Емкость в ArrayList представляет размер массива, который будет использоваться для хранения объектов. При добавлении элементов фактически происходит перераспределение 
памяти - создание нового массива и копирование в него элементов из старого массива. Изначальное задание емкости ArrayList позволяет снизить подобные перераспределения 
памяти, тем самым повышая производительность.

**См. также:**
[Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html), 
[LinkedList](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html), 
[Vector](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html), 
[Serialized Form](https://docs.oracle.com/javase/8/docs/api/serialized-form.html#java.util.ArrayList)

**Доп. материал:**
- [`Class ArrayList<E>`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)
- [Java ArrayList](https://www.w3schools.com/java/java_arraylist.asp)
- [Java ArrayList Methods](https://www.w3schools.com/java/java_ref_arraylist.asp)
- [Java ArrayList: Methods, Examples, and How It Works](https://www.happycoders.eu/java/java-arraylist/)
- [Java ArrayList Methods](https://www.programiz.com/java-programming/library/arraylist)
- [ArrayList in Java](https://www.geeksforgeeks.org/java/arraylist-in-java/)
- [Java ArrayList Class](https://www.tutorialspoint.com/java/util/java_util_arraylist.htm)
- [Array vs ArrayList in Java](https://www.geeksforgeeks.org/java/array-vs-arraylist-in-java/)
- [Java ArrayList в картинках](https://javarush.com/groups/posts/1936-rabota-arraylist-v-kartinkakh--)
- [List Interface and ArrayList in Java](https://www.examclouds.com/java/java-core/java-list-arraylist)
- [Коллекции в Java: ArrayList](https://javarush.com/quests/lectures/questsyntaxpro.level12.lecture02)
- [Класс ArrayList и интерфейс List](https://metanit.com/java/tutorial/5.2.php)
- [ArrayList в Java](https://javarush.com/groups/posts/klass-arraylist)

---
### Интерфейс List - [`Interface List<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)

**Параметры типа:** E - the type of elements in this list

**Все суперинтерфейсы:** 
[`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html)

**Все известные реализующие классы:**
[`AbstractList`](), 
[`AbstractSequentialList`](), 
[`ArrayList`](), 
[`AttributeList`](), 
[`CopyOnWriteArrayList`](), 
[`LinkedList`](), 
[`RoleList`](), 
[`RoleUnresolvedList`](), 
[`Stack`](), 
[`Vector`]()

```java
  public interface List<E>
  extends Collection<E>
```


****************************************************************************************************************
По умолчанию в Java есть встроенная реализация этого интерфейса - класс ArrayList. 
****************************************************************************************************************
Для создания простых списков применяется интерфейс List, который расширяет функцональность интерфейса Collection.
Некоторые наиболее часто используемые методы интерфейса List:

- void add(int index, E obj): добавляет в список по индексу index объект obj;
- boolean addAll(int index, Collection<? extends E> col): добавляет в список по индексу index
все элементы коллекции col. Если в результате добавления список был изменен, то возвращается true,
иначе возвращается false;
- E get(int index): возвращает объект из списка по индексу index;
- int indexOf(Object obj): возвращает индекс первого вхождения объекта obj в список.
Если объект не найден, то возвращается -1;
- int lastIndexOf(Object obj): возвращает индекс последнего вхождения объекта obj в список.
Если объект не найден, то возвращается -1;
- ListIterator<E> listIterator (): возвращает объект ListIterator для обхода элементов списка;
- static <E> List<E> of(элементы): создает из набора элементов объект List;
- E remove(int index): удаляет объект из списка по индексу index, возвращая при этом удаленный объект;
- E set(int index, E obj): присваивает значение объекта obj элементу, который находится по индексу index;
- void sort(Comparator<? super E> comp): сортирует список с помощью компаратора comp;
- List<E> subList(int start, int end): получает набор элементов, которые находятся в списке между
индексами start и end;

Большая часть этих методов рассмотрены в уроках Less_7_ListMethods_Chap_2 и Less_7_ListMethods_Chap_1
