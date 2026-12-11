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

---
**См. также:**
[Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html), 
[LinkedList](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html), 
[Vector](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html), 
[Serialized Form](https://docs.oracle.com/javase/8/docs/api/serialized-form.html#java.util.ArrayList)

---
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
[`AbstractList`](https://docs.oracle.com/javase/8/docs/api/java/util/AbstractList.html), 
[`AbstractSequentialList`](https://docs.oracle.com/javase/8/docs/api/java/util/AbstractSequentialList.html), 
[`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html), 
[`AttributeList`](https://docs.oracle.com/javase/8/docs/api/javax/management/AttributeList.html), 
[`CopyOnWriteArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CopyOnWriteArrayList.html), 
[`LinkedList`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html), 
[`RoleList`](https://docs.oracle.com/javase/8/docs/api/javax/management/relation/RoleList.html), 
[`RoleUnresolvedList`](https://docs.oracle.com/javase/8/docs/api/javax/management/relation/RoleUnresolvedList.html), 
[`Stack`](https://docs.oracle.com/javase/8/docs/api/java/util/Stack.html), 
[`Vector`](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html)

```java
  public interface List<E>
    extends Collection<E>
```

Упорядоченная коллекция (также известная как последовательность). Пользователь этого интерфейса имеет точный контроль над тем, куда в список вставляется каждый элемент. 
Пользователь может получать доступ к элементам по их целочисленному индексу (позиции в списке) и искать элементы в списке. В отличие от множеств, списки обычно допускают 
повторяющиеся элементы. Более формально, списки обычно допускают пары элементов `e1` и `e2` такие, что `e1.equals(e2)`, и обычно допускают несколько нулевых элементов, 
если вообще допускают нулевые элементы. Не исключено, что кто-то захочет реализовать список, запрещающий дубликаты, путем генерации исключений во время выполнения, когда 
пользователь попытается их вставить, но мы ожидаем, что такое использование будет редким.

Интерфейс List накладывает дополнительные условия, помимо тех, что указаны в интерфейсе Collection, на контракты методов iterator, add, remove, equals и hashCode. Для 
удобства здесь также приведены объявления других наследуемых методов.

Интерфейс List предоставляет четыре метода для позиционного (индексированного) доступа к элементам списка. Списки (как и массивы Java) имеют нулевую отметку. Следует отметить, 
что время выполнения этих операций может быть пропорционально значению индекса для некоторых реализаций (например, для класса LinkedList). Таким образом, итерация по элементам 
списка обычно предпочтительнее индексации, если вызывающая сторона не знает реализации.

Интерфейс List предоставляет специальный итератор, называемый ListIterator, который позволяет вставлять и заменять элементы, а также осуществлять двунаправленный доступ в 
дополнение к обычным операциям, предоставляемым интерфейсом Iterator. Предоставляется метод для получения итератора списка, начинающегося с указанной позиции в списке.

Интерфейс List предоставляет два метода для поиска указанного объекта. С точки зрения производительности, эти методы следует использовать с осторожностью. Во многих реализациях 
они будут выполнять дорогостоящие линейные поиски.

Интерфейс List предоставляет два метода для эффективного добавления и удаления нескольких элементов в произвольной точке списка.

**Примечание:** Хотя списки могут содержать сами себя в качестве элементов, следует проявлять крайнюю осторожность: методы equals и hashCode для таких списков уже не являются 
корректно определенными.

Некоторые реализации списков имеют ограничения на элементы, которые они могут содержать. Например, некоторые реализации запрещают нулевые элементы, а другие имеют ограничения 
на типы своих элементов. Попытка добавить неподходящий элемент вызывает неконтролируемое исключение, обычно NullPointerException или ClassCastException . Попытка проверить наличие 
неподходящего элемента может вызвать исключение или просто вернуть false; некоторые реализации будут демонстрировать первое поведение, а некоторые — второе. В более общем случае, 
попытка операции над неподходящим элементом, завершение которой не приведет к вставке неподходящего элемента в список, может вызвать исключение или же завершиться успешно, по 
выбору реализации. Такие исключения помечены как «необязательные» в спецификации этого интерфейса.

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

По умолчанию в Java есть встроенная реализация этого интерфейса - класс ArrayList. 

Для создания простых списков применяется интерфейс List, который расширяет функцональность интерфейса Collection.

**Некоторые наиболее часто используемые методы интерфейса List:**
- `void add(int index, E obj)` - добавляет в список по индексу index объект obj;
- `boolean addAll(int index, Collection<? extends E> col)` - добавляет в список по индексу index все элементы коллекции col. Если в результате добавления список был изменен, то возвращается true, иначе возвращается false;
- `E get(int index)` - возвращает объект из списка по индексу index;
- `int indexOf(Object obj)` - возвращает индекс первого вхождения объекта obj в список. Если объект не найден, то возвращается -1;
- `int lastIndexOf(Object obj)` - возвращает индекс последнего вхождения объекта obj в список. Если объект не найден, то возвращается -1;
- `ListIterator<E> listIterator ()` - возвращает объект ListIterator для обхода элементов списка;
- `static <E> List<E> of(элементы)` - создает из набора элементов объект List;
- `E remove(int index)` - удаляет объект из списка по индексу index, возвращая при этом удаленный объект;
- `E set(int index, E obj)` - присваивает значение объекта obj элементу, который находится по индексу index;
- `void sort(Comparator<? super E> comp)` - сортирует список с помощью компаратора comp;
- `List<E> subList(int start, int end)` - получает набор элементов, которые находятся в списке между индексами start и end;

Большая часть этих методов рассмотрены в уроках: [Less_7_ListMethods_Chap_1](../../../src/Less_7_InterfaceList_chapter_1) и [Less_7_ListMethods_Chap_2](../../../src/Less_7_InterfaceList_chapter_2), также см. пояснения в [Chapter_2_List_Step1_asList](./Chapter_2_List_Step1_asList.md)

---
**Доп. материалы:**
- [List Interface in Java](https://www.geeksforgeeks.org/java/list-interface-java-examples/)
- [Java List](https://www.w3schools.com/java/java_list.asp)
- [Java - List Interface](https://www.tutorialspoint.com/java/java_list_interface.htm)
- [Java List Interface](https://medium.com/@nakulmitra2114/java-list-interface-ab2a9964a248)
- [Java List Interface](https://www.baeldung.com/java-list-interface)
- [Java List – Example Lists in Java](https://www.freecodecamp.org/news/how-lists-work-in-java/)
- [Типы коллекций. Интерфейс Collection](https://metanit.com/java/tutorial/5.1.php)
- [Интерфейс List и класс ArrayList в Java](https://www.examclouds.com/ru/java/java-core-russian/interface-list)
- [List in Java | Interface, Methods, Example](https://habr.com/ru/articles/770790/)
- [Реализации интерфейса List](https://javarush.com/quests/lectures/questcollections.level06.lecture05)
- [Интерфейс List в Java и ArrayList](https://javarush.com/groups/posts/2354-arraylist-v-java)

---
**Авторы на Medium:**
- [Alexander Obregon](https://medium.com/@AlexanderObregon)
- [Aditya Harendra Mall](https://medium.com/@adityaharendramall)
- [Pratik T](https://medium.com/@pratik.941)
- [Alex Klimenko](https://medium.com/@alxkm)
- [Oleksandr Klymenko GitHub](https://github.com/alxkm)
- [Tsvetomir Denchev](https://medium.com/@tsden)

---
**Авторы на DEV.TO**
- [Mohammed mhanna](https://dev.to/mohamad_mhana)
