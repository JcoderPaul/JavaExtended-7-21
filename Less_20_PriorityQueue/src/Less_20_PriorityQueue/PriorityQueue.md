- [`Class PriorityQueue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html)

---
### Класс PriorityQueue

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

```
  java.lang.Object
    java.util.AbstractCollection <E>
      java.util.AbstractQueue <E>
        java.util.PriorityQueue<E>
```
**Параметры типа:** E- тип элементов, хранящихся в этой коллекции

**Все реализованные интерфейсы:**
[`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), 
[`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), 
[`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[`Queue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html)

```java
  public class PriorityQueue<E>
    extends AbstractQueue<E>
      implements Serializable
```

Неограниченная [очередь](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html) с приоритетами, основанная на куче с приоритетами. Элементы очереди с приоритетами упорядочиваются 
в соответствии с их [естественным порядком](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) или с порядком, заданным [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html) при создании очереди, в зависимости от используемого конструктора. Очередь с приоритетами не допускает вставки null 
элементов. Очередь с приоритетами, основанная на естественном порядке, также не допускает вставки несравнимых объектов (это может привести к ошибке ClassCastException).

В начале этой очереди находится наименьший элемент относительно заданного порядка. Если несколько элементов имеют одинаковое наименьшее значение, в начале очереди находится один из этих 
элементов — в случае равенства значений порядок разрешается произвольно. Операции извлечения из очереди poll, remove, peek, и element обращаются к элементу в начале очереди.

Приоритетная очередь не имеет ограничений по размеру, но обладает внутренней емкостью, определяющей размер массива, используемого для хранения элементов в очереди. Ее емкость всегда как 
минимум равна размеру очереди. По мере добавления элементов в приоритетную очередь ее емкость автоматически увеличивается. Подробности политики увеличения емкости не указаны.

Этот класс и его итератор реализуют все необязательные методы интерфейсов [Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) и [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html). Итератор, предоставляемый в методе, [iterator()](https://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html#iterator--) 
не гарантирует обхода элементов очереди приоритетов в каком-либо определенном порядке. Если вам необходим упорядоченный обход, рассмотрите возможность использования Arrays.sort(pq.toArray()).

**Обратите внимание, что данная реализация не синхронизирована** Несколько потоков не должны PriorityQueue одновременно обращаться к одному экземпляру, если какой-либо из потоков изменяет 
очередь. Вместо этого используйте потокобезопасный [PriorityBlockingQueue](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/PriorityBlockingQueue.html) класс.

**Примечание к реализации:** данная реализация обеспечивает время O(log(n)) для методов добавления и извлечения элементов (offer, poll, remove()и add); линейное время для методов remove(Object) и 
contains(Object); и постоянное время для методов извлечения (peek, element, и size).

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**Резюме:** Это класс очереди с приоритетами. По умолчанию очередь с приоритетами размещает элементы согласно естественному порядку сортировки используя Comparable. 
Элементу с наименьшим значением присваивается наибольший приоритет. Если несколько элементов имеют одинаковый наивысший элемент – связь определяется произвольно.

Также можно указать специальный порядок размещения, используя Comparator.

**Конструкторы класса PriorityQueue:**
- `PriorityQueue()` - создает очередь с приоритетами начальной емкостью 11, размещающую элементы согласно естественному порядку сортировки (Comparable);
- `PriorityQueue(Collection<? extends E> c)`;
- `PriorityQueue(int initialCapacity)`;
- `PriorityQueue(int initialCapacity, Comparator<? super E> comparator)`;
- `PriorityQueue(PriorityQueue<? extends E> c)`;
- `PriorityQueue(SortedSet<? extends E> c)`.

---
**См. доп.:**
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
- []()
