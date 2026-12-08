### Интерфейс Deque

- [The Deque Interface (from The Java™ Tutorials by ORACLE)](https://docs.oracle.com/javase/tutorial/collections/interfaces/deque.html)
- [`Interface Deque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html)

**Параметры типа:** E- тип элементов, хранящихся в этой коллекции

**Все суперинтерфейсы:** 
[Collection<E>](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[Iterable<E>](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), 
[Queue<E>](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html)

**Все известные подинтерфейсы:** [`BlockingDeque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingDeque.html)

**Все известные реализующие классы:** 
[ArrayDeque](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html), 
[ConcurrentLinkedDeque](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentLinkedDeque.html), 
[LinkedBlockingDeque](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/LinkedBlockingDeque.html), 
[LinkedList](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html)

```java
  public interface Deque<E>
    extends Queue<E>
```

Линейная коллекция, поддерживающая вставку и удаление элементов с обоих концов. Название deque — сокращение от «double end queue» (двусторонняя очередь) и обычно произносится как «дека». 
В большинстве Deque реализаций нет фиксированных ограничений на количество элементов, которые они могут содержать, но этот интерфейс поддерживает как deque с ограниченной емкостью, так и 
deque без фиксированного ограничения размера.

Этот интерфейс определяет методы доступа к элементам на обоих концах двусторонней очереди. Предоставляются методы для вставки, удаления и проверки элемента. Каждый из этих методов существует 
в двух формах: одна генерирует исключение в случае неудачи операции, другая возвращает специальное значение (либо null, либо false, в зависимости от операции). Последняя форма операции вставки 
разработана специально для использования в Deque реализациях с ограниченной емкостью; в большинстве реализаций операции вставки не могут завершиться неудачей.

Двенадцать описанных ниже методов суммированы в следующей таблице:

**Краткое описание методов Deque**

<table>
  <tr>
       <td></td>
       <td align="CENTER" colspan="2">Первый элемент (Head)</td>
       <td align="CENTER" colspan="2">Последний элемент (хвост)</td>
  </tr>
  <tr>
    <td></td>
    <td align="CENTER"><em>Вызывает исключение</em></td>
    <td align="CENTER"><em>Особое значение</em></td>
    <td align="CENTER"><em>Вызывает исключение</em></td>
    <td align="CENTER"><em>Особое значение</em></td>
  </tr>
  <tr>
    <td><b>Вставить</b></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#addFirst-E-"><code>addFirst(e)</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#offerFirst-E-"><code>offerFirst(e)</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#addLast-E-"><code>addLast(e)</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#offerLast-E-"><code>offerLast(e)</code></a></td>
  </tr>
  <tr>
    <td><b>Удалить</b></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#removeFirst--"><code>removeFirst()</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#pollFirst--"><code>pollFirst()</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#removeLast--"><code>removeLast()</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#pollLast--"><code>pollLast()</code></a></td>
  </tr>
  <tr>
    <td><b>Получить</b></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#getFirst--"><code>getFirst()</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#peekFirst--"><code>peekFirst()</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#getLast--"><code>getLast()</code></a></td>
    <td><a href="https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#peekLast--"><code>peekLast()</code></a></td>
  </tr>
</table>

Этот интерфейс расширяет существующий Queue интерфейс. При использовании двусторонней очереди (deque) в качестве очереди применяется принцип FIFO (первым вошел — первым вышел). Элементы 
добавляются в конец двусторонней очереди и удаляются из начала. Методы, унаследованные от интерфейса, Queueв точности эквивалентны Dequeметодам, указанным в следующей таблице:

**Сравнение методов очереди - Queue и Deque**

| Метод Queue                                                                            | Эквивалентный метод Deque                                                                     |
|----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [add(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#add-E-)        | [addLast(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#addLast-E-)       |
| [offer(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#offer-E-)    | [offerLast(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#offerLast-E-)   |
| [remove()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#remove--)    | [removeFirst()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#removeFirst--) |
| [poll()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#poll--)        | [pollFirst()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#pollFirst--)     |
| [element()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#element--)  | [getFirst()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#getFirst--)       |
| [peek()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#peek--)        | [peekFirst()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#peek--)          |

Deque также может использоваться в качестве стека LIFO (последний вошел — первый вышел). Этот интерфейс следует использовать предпочтительнее устаревшего Stack класса. При использовании Deque 
в качестве стека элементы добавляются и удаляются с начала Deque. Методы стека в точности эквивалентны методам Deque, указанным в таблице ниже:

**Сравнение методов Stack и Deque**

| Метод стека                                                                       | Эквивалентный Dequeметод                                                                      |
|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [push(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#push-E-)	| [addFirst(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#addFirst-E-)     |
| [pop()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#pop--)   	| [removeFirst()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#removeFirst--) |
| [peek()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#peek--) 	| [peekFirst()](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#peekFirst--)     |

Следует отметить, что этот peek метод одинаково хорошо работает как при использовании двусторонней очереди (deque), так и при использовании стека; в любом случае элементы извлекаются из начала 
двусторонней очереди.

Этот интерфейс предоставляет два метода удаления внутренних элементов: [removeFirstOccurrence](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#removeFirstOccurrence-java.lang.Object-) и [removeLastOccurrence](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html#removeLastOccurrence-java.lang.Object-).

В отличие от [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html) интерфейса, этот интерфейс не поддерживает индексированный доступ к элементам.

Хотя Deque реализация не обязана строго запрещать вставку нулевых элементов, настоятельно рекомендуется это делать. Пользователям любых Deque реализаций, допускающих нулевые элементы, настоятельно 
рекомендуется не использовать возможность вставки нулевых элементов. Это связано с тем, что null в различных методах это значение возвращается в качестве специального параметра, указывающего на то, 
что двусторонняя очередь пуста.

В Deque реализациях обычно не определяются версии методов, основанные на элементах equals, hashCode а вместо этого наследуются версии, основанные на идентичности, от класса Object.

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

Интерфейс Deque расширяет вышеописанный интерфейс Queue и определяет поведение двунаправленной очереди, которая работает как обычная однонаправленная очередь, либо как стек, действующий
по принципу LIFO (последний вошел - первый вышел).

**Интерфейс Deque определяет следующие методы:**
- `void addFirst(E obj)` - добавляет элемент в начало очереди;
- `void addLast(E obj)` - добавляет элемент obj в конец очереди;
- `E getFirst()` - возвращает без удаления элемент из головы очереди. Если очередь пуста, генерирует исключение NoSuchElementException;
- `E getLast()` - возвращает без удаления последний элемент очереди. Если очередь пуста, генерирует исключение NoSuchElementException;
- `boolean offerFirst(E obj)` - добавляет элемент obj в самое начало очереди. Если элемент удачно добавлен, возвращает true, иначе - false;
- `boolean offerLast(E obj)` - добавляет элемент obj в конец очереди. Если элемент удачно добавлен, возвращает true, иначе - false;
- `E peekFirst()` - возвращает без удаления элемент из начала очереди. Если очередь пуста, возвращает значение null;
- `E peekLast()` - возвращает без удаления последний элемент очереди. Если очередь пуста, возвращает значение null;
- `E pollFirst()` - возвращает с удалением элемент из начала очереди. Если очередь пуста, возвращает значение null;
- `E pollLast()` - возвращает с удалением последний элемент очереди. Если очередь пуста, возвращает значение null;
- `E pop()` - возвращает с удалением элемент из начала очереди. Если очередь пуста, генерирует исключение NoSuchElementException;
- `void push(E element)` - добавляет элемент в самое начало очереди;
- `E removeFirst()` - возвращает с удалением элемент из начала очереди. Если очередь пуста, генерирует исключение NoSuchElementException;
- `E removeLast()` - возвращает с удалением элемент из конца очереди. Если очередь пуста, генерирует исключение NoSuchElementException;
- `boolean removeFirstOccurrence(Object obj)` - удаляет первый встреченный элемент obj из очереди. Если удаление произшло, то возвращает true, иначе возвращает false;
- `boolean removeLastOccurrence(Object obj)` - удаляет последний встреченный элемент obj из очереди. Если удаление произшло, то возвращает true, иначе возвращает false;

Таким образом, наличие методов pop и push позволяет классам, реализующим этот интерфейс, действовать в качестве стека. В тоже время, имеющийся функционал также позволяет создавать двунаправленные 
очереди, что делает классы, применяющие данный интерфейс, довольно гибкими.

**См. также:**
- [Java Deque: Methods, Implementations, and Examples](https://www.happycoders.eu/algorithms/java-deque/)
- [Deque Interface in Java](https://www.geeksforgeeks.org/java/deque-interface-java-example/)
- [Java Deque Interface](https://www.programiz.com/java-programming/deque)
- [Java Collections Framework – The Deque Interface](https://www.javaguides.net/2018/08/collections-framework-the-deque-interface.html)
- [Java LinkedList – List and Deque: Methods, Example, ArrayDeque](https://www.happycoders.eu/algorithms/linkedlist-java/)
- [Java - Deque Interface](https://www.tutorialspoint.com/java/java_util_deque.htm)
- [Double-Ended Queue](https://codefinity.com/courses/v2/190d2568-3d25-44d0-832f-da03468004c9/07924ec1-d7a5-4da2-a2c2-1018e3ee6f42/bf622970-30cb-4d09-9a1f-a0e0bc5ac12e)
- [Java Deque Interface](https://www.tpointtech.com/java-deque)
- [Deque Interface in Java Collections](https://beginnersbook.com/2017/08/java-collections-deque-interface/)
- [Java Deque](https://jenkov.com/tutorials/java-collections/deque.html)
- [Интерфейсы Queue и Deque в Java](https://www.examclouds.com/ru/java/java-core-russian/interface-queue)
- [DeQue in Java with Example](https://www.javastudypoint.com/2019/03/deque-in-java-with-example.html)
- [Использование очередей (Queue/Deque) для решения алгоритмических задач на Java](https://habr.com/ru/articles/833444/)
- [Java Deque Interface](https://codegym.cc/groups/posts/java-deque)

---
### Класс ArrayDeque

- [`Class ArrayDeque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html)
- [Deque Implementations (from The Java™ Tutorials by ORACLE)](https://docs.oracle.com/javase/tutorial/collections/implementations/deque.html)

```
java.lang.Object
  java.util.AbstractCollection<E>
    java.util.ArrayDeque<E>
```

**Параметры типа:** E- тип элементов, хранящихся в этой коллекции

**Все реализованные интерфейсы:** 
[`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), 
[`Cloneable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html), 
[`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html),
[`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[`Deque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html), 
[`Queue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html)

```java
  public class ArrayDeque<E>
    extends AbstractCollection<E>
      implements Deque<E>, Cloneable, Serializable
```

Реализация интерфейса в виде массива с изменяемым размером [Deque](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html). Двусторонние массивы не имеют ограничений по емкости; 
они расширяются по мере необходимости для поддержки использования. Они не являются потокобезопасными; при отсутствии внешней синхронизации они не поддерживают одновременный доступ 
нескольких потоков. Элементы, равные нулю, запрещены. Этот класс, вероятно, будет работать быстрее, чем [Stack](https://docs.oracle.com/javase/8/docs/api/java/util/Stack.html) при 
использовании в качестве стека, и быстрее, чем [LinkedList](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html) при использовании в качестве очереди.

Большинство ArrayDeque операций выполняются за амортизированное постоянное время. Исключения составляют операции 
[remove](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html#remove-java.lang.Object-), 
[removeFirstOccurrence](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html#removeFirstOccurrence-java.lang.Object-), 
[removeLastOccurrence](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html#removeLastOccurrence-java.lang.Object-), 
[contains](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html#contains-java.lang.Object-), 
[iterator.remove()](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html#iterator--), 
и операции с большими объемами данных, которые выполняются за линейное время.

Итераторы, возвращаемые iterator методом этого класса, являются быстродействующими (fail-fast): если двусторонняя очередь изменяется в любое время после создания итератора, любым способом, 
кроме как через собственный remove метод итератора, итератор, как правило, выбросит исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). Таким образом, при одновременном изменении итератор быстро и корректно завершает работу, а не 
рискует столкнуться с произвольным, недетерминированным поведением в неопределенный момент в будущем.

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии при наличии несинхронизированных 
одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключения [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html) по мере возможности. Поэтому было бы неправильно писать программу, корректность которой зависит от 
этого исключения: быстрое реагирование итераторов на ошибки следует использовать только для обнаружения ошибок.

Этот класс и его итератор реализуют все необязательные методы интерфейсов [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) и [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html).

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

Очереди в Java представлены рядом классов. Одни из низ - класс `ArrayDeque<E>`. Этот класс представляют обобщенную двунаправленную очередь, наследуя функционал от класса AbstractCollection и 
применяя интерфейс Deque.

**В классе ArrayDeque определены следующие конструкторы:**
- 'ArrayDeque()` - создает пустую очередь;
- 'ArrayDeque(Collection<? extends E> col)` - создает очередь, наполненную элементами из коллекции col;
- 'ArrayDeque(int capacity)` - создает очередь с начальной емкостью capacity. Если мы явно не указываем начальную емкость, то емкость по умолчанию будет равна 16.

---
**См. также:**
- [ArrayDeque.java (from GitHub by OpenJDK)](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/ArrayDeque.java)
- [ArrayDeque in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/arraydeque-in-java/)
- [Java Program to Implement ArrayDeque API **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/java-program-to-implement-arraydeque-api/)
- [How to implement Stack and Queue using ArrayDeque in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/how-to-use-a-stack-and-queue-using-arraydeque-in-java/)
- [Java ArrayDeque **(from javaguides.net)**](https://www.javaguides.net/2024/06/java-arraydeque.html)
- [Introduction to the Java ArrayDeque **(from baeldung.com)**](https://www.baeldung.com/java-array-deque)
- [Java Deque vs. Stack **(from baeldung.com)**](https://www.baeldung.com/java-deque-vs-stack)
- [Java ArrayDeque **(from w3schools.com)**](https://www.w3schools.com/java/java_arraydeque.asp)
- [Java ArrayDeque](https://www.programiz.com/java-programming/arraydeque)
- [Java ArrayDeque: How It Works, Example, vs. LinkedList and Stack](https://www.happycoders.eu/algorithms/arraydeque-java/)
- [Java ArrayDeque](https://www.javacodegeeks.com/2019/05/java-arraydeque.html)
- [Java ArrayDeque Tutorial: Stack, Queue and Deque Examples](https://howtodoinjava.com/java/collections/java-arraydeque/)
- [How the ArrayDeque works in Java?](https://medium.com/@tsden/how-the-arraydeque-works-in-java-cccdcdcb072b)
- [Java ArrayDeque Class](https://www.tutorialspoint.com/java/util/java_util_arraydeque.htm)
- [ArrayDeque my own Implementation in Java](https://gist.github.com/samueltcsantos/3b96c30009d290d54d3a)
- [Java Collection Framework – The ArrayDeque Class](https://javaconceptoftheday.com/java-collection-framework-arraydeque-class/)
- [ArrayDeque in Java with Example](https://www.javastudypoint.com/2019/03/arraydeque-in-java.html)
- [ArrayDeque: примеры (JAVA)](https://xtool.ru/java/arraydeque/)
- [Класс ArrayDeque в Java](https://www.examclouds.com/ru/java/java-core-russian/class-arraydeque)
- [Очереди и стеки. Классы ArrayDeque и PriorityQueue](https://metanit.com/java/tutorial/5.7.php)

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
