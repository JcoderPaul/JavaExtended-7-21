### Очереди.

Очереди представляют структуру данных, работающую по принципу FIFO (first in - first out). То есть чем раньше был добавлен элемент в коллекцию, тем раньше он из нее удаляется.
Это стандартная модель однонаправленной очереди. Однако бывают и двунаправленные - то есть такие, в которых мы можем добавить элемент не только в начала, но и в конец. 
И соответственно удалить элемент не только из конца, но и из начала.

Особенностью классов очередей является то, что они реализуют специальные интерфейсы Queue или Deque.

---
### Интерфейс Queue - [`Interface Queue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html)

**Параметры типа:** E- тип элементов, хранящихся в этой коллекции

**Все суперинтерфейсы:** [`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html)

**Все известные подинтерфейсы:** 
[`BlockingDeque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingDeque.html), 
[`BlockingQueue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingQueue.html), 
[`Deque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html), 
[`TransferQueue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/TransferQueue.html)

**Все известные реализующие классы:** 
[AbstractQueue](https://docs.oracle.com/javase/8/docs/api/java/util/AbstractQueue.html), 
[ArrayBlockingQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ArrayBlockingQueue.html), 
[ArrayDeque](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html), 
[ConcurrentLinkedDeque](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentLinkedDeque.html), 
[ConcurrentLinkedQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentLinkedQueue.html), 
[DelayQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/DelayQueue.html), 
[LinkedBlockingDeque](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/LinkedBlockingDeque.html), 
[LinkedBlockingQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/LinkedBlockingQueue.html), 
[LinkedList](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html), 
[LinkedTransferQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/LinkedTransferQueue.html), 
[PriorityBlockingQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/PriorityBlockingQueue.html), 
[PriorityQueue](https://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html), 
[SynchronousQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/SynchronousQueue.html),

```java
  public interface Queue<E>
    extends Collection<E>
```

Очереди — это коллекции, предназначенные для хранения элементов перед обработкой. Помимо основных операций [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
очереди предоставляют дополнительные операции вставки, извлечения и проверки. Каждый из этих методов существует в двух формах: одна генерирует исключение в случае сбоя операции, другая возвращает 
специальное значение (либо null, либо false, в зависимости от операции). Последняя форма операции вставки разработана специально для использования в Queue реализациях с ограниченной емкостью; 
в большинстве реализаций операции вставки не могут завершиться с ошибкой.

**Краткое описание методов организации очередей:**

|          | Вызывает исключение |	Возвращает специальное значение |
|----------|---------------------|----------------------------------|
| Вставить | [add(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#add-E-) | [offer(e)](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#offer-E-) |
| Удалить  | [remove()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#remove--) | [poll()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#poll--) |
| Изучите  | [element()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#element--) | [peek()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#peek--) |

Обычно, но не обязательно, элементы в очередях упорядочиваются по принципу FIFO (первым вошел — первым вышел). Исключениями являются приоритетные очереди, которые упорядочивают элементы в соответствии 
с заданным компаратором или естественным порядком элементов, и очереди LIFO (или стеки), которые упорядочивают элементы по принципу LIFO (последним вошел — первым вышел). Независимо от используемого 
порядка, головной элемент очереди — это тот элемент, который был бы удален при вызове [remove()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#remove--) или [poll()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#poll--). В очереди FIFO все новые элементы вставляются в конец очереди. Другие типы очередей могут использовать другие правила размещения. 
Каждая реализация Queue должна указывать свои свойства упорядочивания.

Метод [offer](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#offer-E-) вставляет элемент, если это возможно, в противном случае возвращает значение false. Это отличается от [Collection.add](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html#add-E-) метода, который может не добавить элемент, только если будет сгенерировано неконтролируемое исключение. Метод offer предназначен 
для использования в случаях, когда сбой является нормальным, а не исключительным явлением, например, в очередях с фиксированной вместимостью (или «ограниченными») очередями.

Методы [remove()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#remove--) и [poll()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#poll--) удаляют и возвращают начало 
очереди или ее "голову". То, какой именно элемент удаляется из очереди, зависит от политики упорядочивания очереди, которая различается в зависимости от реализации. Методы remove() и poll() различаются 
только своим поведением, когда очередь пуста: метод remove() генерирует исключение, а метод poll() возвращает null.

Методы [element()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#element--)and [peek()](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html#peek--) возвращают, но не удаляют 
начало очереди.

В интерфейсе Queue не определены методы блокирующей очереди, которые распространены в многопоточном программировании. Эти методы, ожидающие появления элементов или освобождения места, определены в 
[BlockingQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/BlockingQueue.html) интерфейсе, который расширяет данный интерфейс.

В реализациях Queue обычно не допускается вставка null элементов, хотя некоторые реализации, такие как [LinkedList](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html), не запрещают 
вставку null. Даже в тех реализациях, которые это разрешают, null не следует вставлять в Queue, поскольку null также используется в качестве специального возвращаемого значения методом poll для 
указания того, что очередь не содержит элементов.

В реализациях Queue обычно не определяются версии методов, основанные на элементах equals, а hashCode вместо этого наследуются версии, основанные на идентичности, от класса Object, поскольку равенство 
на основе элементов не всегда корректно определено для очередей с одинаковыми элементами, но разными свойствами порядка.

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

Обобщенный интерфейс Queue<E> расширяет базовый интерфейс Collection и определяет поведение класса в качестве однонаправленной очереди.

**Свою функциональность он раскрывает через следующие методы:**
- `E element()` - возвращает, но не удаляет, элемент из начала очереди. Если очередь пуста, генерирует исключение NoSuchElementException;
- `boolean offer(E obj)` - добавляет элемент obj в конец очереди. Если элемент удачно добавлен, возвращает true, иначе - false;
- `E peek()` - возвращает без удаления элемент из начала очереди. Если очередь пуста, возвращает значение null;
- `E poll()` - возвращает с удалением элемент из начала очереди. Если очередь пуста, возвращает значение null;
- `E remove()` - возвращает с удалением элемент из начала очереди. Если очередь пуста, генерирует исключение NoSuchElementException;

Таким образом, у всех классов, которые реализуют данный интерфейс, будет метод offer для добавления в очередь, метод poll для извлечения элемента из головы очереди, и методы peek и element, позволяющие 
просто получить элемент из головы очереди.

**См. также:**
- [Queue Interface In Java](https://www.geeksforgeeks.org/java/queue-interface-java/)
- [Queues in Java](https://codingnomads.com/java-301-queues-in-java)
- [Java Queue Interface: Methods, Implementations and Examples](https://howtodoinjava.com/java/collections/java-queue-interface/)
- [Java Queue: Methods, Implementations, and Examples](https://www.happycoders.eu/algorithms/java-queue/)
- [Queue Interface in Java Collections](https://beginnersbook.com/2017/08/queue-interface-in-java-collections/)
- [Java Queue](https://www.w3schools.com/java/java_queue.asp)
- [Java Queue Interface](https://www.programiz.com/java-programming/queue)
- [Java Collections Framework – The Queue Interface](https://www.javaguides.net/2018/08/collections-framework-queue-interface.html)
- [Java Queue Interface](https://www.javacodegeeks.com/2019/05/java-queue-interface.html)
- [Java - Queue Interface](https://www.tutorialspoint.com/java/java_util_queue.htm)
- [Java Priority Queue: not a classical queue](https://codegym.cc/groups/posts/java-priority-queue)
- [Java Queue Interface and implementations](https://codegym.cc/groups/posts/java-queue-interface-and-implementations)

---
### Интерфейс Deque - [`Interface Deque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html)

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
### Класс ArrayDeque - [`Class ArrayDeque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayDeque.html)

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
- [Java ArrayDeque](https://www.programiz.com/java-programming/arraydeque)
- [Java ArrayDeque: How It Works, Example, vs. LinkedList and Stack](https://www.happycoders.eu/algorithms/arraydeque-java/)
- [Introduction to the Java ArrayDeque](https://www.baeldung.com/java-array-deque)
- [Java ArrayDeque](https://www.w3schools.com/java/java_arraydeque.asp)
- [Java ArrayDeque](https://www.javacodegeeks.com/2019/05/java-arraydeque.html)
- [Java ArrayDeque Tutorial: Stack, Queue and Deque Examples](https://howtodoinjava.com/java/collections/java-arraydeque/)
- [ArrayDeque in Java](https://www.geeksforgeeks.org/java/arraydeque-in-java/)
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
