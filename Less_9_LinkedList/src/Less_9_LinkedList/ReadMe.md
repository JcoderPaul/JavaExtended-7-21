[`Class LinkedList<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html)

---
### Класс LinkedList

```
  java.lang.Object
    java.util.AbstractCollection<E>
      java.util.AbstractList<E>
        java.util.AbstractSequentialList<E>
          java.util.LinkedList<E>
```
**Параметры типа:** E- тип элементов, хранящихся в этой коллекции

**Все реализованные интерфейсы:**
[`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html), 
[`Cloneable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html), 
[`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), 
[`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[`Deque<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Deque.html), 
[`List<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/List.html), 
[`Queue<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html)

```java
  public class LinkedList<E>
    extends AbstractSequentialList<E>
      implements List<E>, Deque<E>, Cloneable, Serializable
```
---
Реализация интерфейсов List и Deque сделана в виде двусвязного списка. Реализует все необязательные операции со списками и допускает все элементы (включая null).
Все операции выполняются так, как и следовало ожидать для двусвязного списка. Операции, обращающиеся к индексу списка, будут проходить по списку либо с начала, 
либо с конца, в зависимости от того, что ближе к указанному индексу.

**Обратите внимание, что данная реализация не синхронизирована.** Если несколько потоков одновременно обращаются к связанному списку, и хотя бы один из потоков 
вносит структурные изменения в список, необходимо выполнить внешнюю синхронизацию. (Структурное изменение — это любая операция, добавляющая или удаляющая один 
или несколько элементов; простое изменение значения элемента не является структурным изменением.) Обычно это достигается путем синхронизации с некоторым объектом, 
который естественным образом инкапсулирует список. Если такого объекта не существует, список следует «обернуть» с помощью соответствующего метода [Collections.synchronizedList](https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html#synchronizedList-java.util.List-). Лучше всего это делать во время создания списка, чтобы 
предотвратить случайный несинхронизированный доступ к нему:

```java
   List list = Collections.synchronizedList(new LinkedList(...));
```

Итераторы, возвращаемые методами этого класса `iterator` и `listIterator`, быстро завершают работу с ошибкой: если список структурно изменяется в любое время после 
создания итератора, любым способом, кроме как через собственные методы итератора remove и add, итератор выбросит исключение [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html). Таким образом, при одновременном изменении итератор быстро и корректно 
завершает работу с ошибкой, а не рискует столкнуться с произвольным, недетерминированным поведением в неопределенный момент в будущем.

Следует отметить, что быстрое реагирование итератора на ошибки не может быть гарантировано, поскольку, как правило, невозможно дать какие-либо строгие гарантии при 
наличии несинхронизированных одновременных изменений. Итераторы с быстрым реагированием на ошибки генерируют исключения [ConcurrentModificationException](https://docs.oracle.com/javase/8/docs/api/java/util/ConcurrentModificationException.html) мере возможности. Поэтому было бы неправильно писать программу, корректность 
которой зависит от этого исключения: быстрое реагирование итераторов на ошибки следует использовать только для обнаружения ошибок.

Этот класс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

---
**Повторим крако:** 

LinkedList (связанный список) - это один из самых специальных классов в Java Collection Framework.

Ниже приведены его характеристики:
- LinkedList можно использовать как List (список), Deque (Double ended Queue) (двусторонняя очередь) или stack (стек);
- LinkedList не синхронизирован (non synchronized);
- LinkedList допускает дублировать элементы;
- LinkedList не допускает нулевых элементов null (характеристики Queue);
- LinkedList поддерживает порядок вставки элементов;

Каждый LinkedList элемент обернут объектом Node. Каждый объект Node имеет ссылку на Node, предшествующий ему и следующий Node за ним. Таким образом, мы можем перейти от 
первого LinkedList элемента к последнему. Удаление элемента из LinkedList эквивалентно удалению соответствующего Node. Для этого предыдущий и следующий Node просто 
переназначат свои ссылки.

LinkedList можно использовать как List, он поддерживает все методы, указанные в интерфейсе List, включая опциональные методы. Таким образом, вы можете получить доступ к 
элементам LinkedList через Iterator, ListIterator или Stream.

Некоторые из них:
- addFirst() / offerFirst() - добавляет элемент в начало списка;
- addLast() / offerLast() - добавляет элемент в конец списка;
- removeFirst() / pollFirst() - удаляет первый элемент из начала списка;
- removeLast() / pollLast() - удаляет последний элемент из конца списка;
- getFirst() / peekFirst() - получает первый элемент;
- getLast() / peekLast() - получает последний элемент;

---
**Доп. материалы:**
- [Java LinkedList **(from w3schools.com)**](https://www.w3schools.com/java/java_linkedlist.asp)
- [A Guide to the Java LinkedList **(from baeldung.com)**](https://www.baeldung.com/java-linkedlist)
- [Java LinkedList](https://www.programiz.com/java-programming/linkedlist)
- [Java LinkedList – List and Deque: Methods, Example, ArrayDeque](https://www.happycoders.eu/algorithms/linkedlist-java/)
- [LinkedList in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/linked-list-in-java/)
- [Java LinkedList Class with Example](https://www.javastudypoint.com/2019/02/linkedlist-in-java.html)
- [Java LinkedList Class **(from tpointtech.com)**](https://www.tpointtech.com/java-linkedlist)
- [LinkedList in Java with Example **(from beginnersbook.com)**](https://beginnersbook.com/2013/12/linkedlist-in-java-with-example/)
- [LinkedList In Java **(from javacodegeeks.com)**](https://www.javacodegeeks.com/2019/03/linkedlist-java.html)
- [Java LinkedList Class **(from tutorialspoint.com)**](https://www.tutorialspoint.com/java/util/java_util_linkedlist.htm)
- [Java LinkedList Class: Methods, Deque Usage and Performance **(from howtodoinjava.com)**](https://howtodoinjava.com/java/collections/java-linkedlist-class/)
- [Linked List Implementation in Java](https://codingnomads.com/data-structure-java-linked-list-implementation)
- [Java LinkedList Tutorial with Examples **(from dev.to)**](https://dev.to/codegym_cc/java-linkedlist-tutorial-with-examples-3nmi)
- [Java LinkedList Example](https://javatutorial.net/java-linkedlist-example/)
- [A Comprehensive Guide to LinkedList in Java](https://medium.com/@YodgorbekKomilo/a-comprehensive-guide-to-linkedlist-in-java-a64a4584a3dd)
- [Linked List Data Structure in Java](https://codegym.cc/groups/posts/204-linkedlist-java-data-structure--)
- [Связанный список LinkedList](https://metanit.com/java/tutorial/5.3.php)
- [LinkedList в Java](https://javarush.com/groups/posts/1938-linkedlist)
- [Класс LinkedList в Java](https://www.examclouds.com/ru/java/java-core-russian/class-linkedlist)
- [LinkedList.java example code from GitHub](https://gist.github.com/zwilias/3932782)

---
**Авторы на Medium:**
- [Alexander Obregon](https://medium.com/@AlexanderObregon)
- [Aditya Harendra Mall](https://medium.com/@adityaharendramall)
- [Pratik T](https://medium.com/@pratik.941)
- [Alex Klimenko](https://medium.com/@alxkm)
- [Oleksandr Klymenko GitHub](https://github.com/alxkm)
- [Tsvetomir Denchev](https://medium.com/@tsden)
- [Yodgorbek Komilov](https://medium.com/@YodgorbekKomilo)

---
**Авторы на DEV.TO**
- [Mohammed mhanna](https://dev.to/mohamad_mhana)
- [CodeGym](https://dev.to/codegym_cc)
