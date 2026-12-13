- [`Interface Iterator<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### Интерфейс Iterator

**Параметры типа:** E- тип элементов, возвращаемых этим итератором

**Все известные подинтерфейсы:**
[`ListIterator<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html), 
[`PrimitiveIterator<T,T_CONS>`](https://docs.oracle.com/javase/8/docs/api/java/util/PrimitiveIterator.html), 
[`PrimitiveIterator.OfDouble`](https://docs.oracle.com/javase/8/docs/api/java/util/PrimitiveIterator.OfDouble.html), 
[`PrimitiveIterator.OfInt`](https://docs.oracle.com/javase/8/docs/api/java/util/PrimitiveIterator.OfInt.html), 
[`PrimitiveIterator.OfLong`](https://docs.oracle.com/javase/8/docs/api/java/util/PrimitiveIterator.OfLong.html), 
[`XMLEventReader`](https://docs.oracle.com/javase/8/docs/api/javax/xml/stream/XMLEventReader.html)

**Все известные реализующие классы:**
[`BeanContextSupport.BCSIterator`](https://docs.oracle.com/javase/8/docs/api/java/beans/beancontext/BeanContextSupport.BCSIterator.html), 
[`EventReaderDelegate`](https://docs.oracle.com/javase/8/docs/api/javax/xml/stream/util/EventReaderDelegate.html), 
[`Scanner`](https://docs.oracle.com/javase/8/docs/api/java/util/Scanner.html)

```java
    public interface Iterator<E>
```

Итератор по коллекции. Iterator заменяет собой перечисление [Enumeration](https://docs.oracle.com/javase/8/docs/api/java/util/Enumeration.html) в Java Collections Framework. 
Итераторы отличаются от перечислений двумя способами:
- Итераторы позволяют вызывающей стороне удалять элементы из базовой коллекции во время итерации с четко определенной семантикой.
- Названия методов были улучшены.

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

Одним из ключевых методов интерфейса Collection является метод Iterator<E> iterator().
Он возвращает итератор - то есть объект, реализующий интерфейс Iterator.

Интерфейс Iterator имеет следующее определение:

```java
    public interface Iterator <E>{
        forEachRemaining(Consumer<? super E> action)
        E next();
        boolean hasNext();
        void remove();
    }
```

Реализация интерфейса предполагает, что с помощью вызова метода next() можно получить следующий элемент. С помощью метода hasNext() можно узнать, есть ли следующий элемент, и не 
достигнут ли конец коллекции. И если элементы еще имеются, то hasNext() вернет значение true. Метод hasNext() следует вызывать перед методом next(), так как при достижении конца 
коллекции, а вернее при вызове метод next() на пустоту выбрасывает исключение NoSuchElementException. Метод remove() удаляет текущий элемент, который был получен последним вызовом 
next().

Интерфейс Iterator предоставляет ограниченный функционал. Гораздо больший набор методов предоставляет другой итератор - [интерфейс ListIterator](./ListIterator.md). Данный итератор 
используется классами, реализующими интерфейс List, то есть классами LinkedList, ArrayList и др.

---
**См. также:**
[Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[ListIterator](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html), 
[Iterable](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html)

---
**Доп. материалы:**
- [Java Iterator](https://www.w3schools.com/java/java_iterator.asp)
- [Java Iterator Interface](https://www.w3schools.com/java/java_ref_iterators.asp)
- [Iterator in Java](https://www.geeksforgeeks.org/java/iterators-in-java/)
- [Implementing Iterator and Iterable Interface](https://www.geeksforgeeks.org/java/java-implementing-iterator-and-iterable-interface/)
- [A Guide to Iterator in Java](https://www.baeldung.com/java-iterator)
- [Creating Custom Iterator in Java](https://www.baeldung.com/java-creating-custom-iterator)
- [Java Iterator: Methods, Fail-Fast Behavior and Examples](https://howtodoinjava.com/java/collections/java-iterator/)
- [Java - How to Use Iterator?](https://www.tutorialspoint.com/java/java_using_iterator.htm)
- [How to use Iterator and ListIterator in Java? Example Tutorial](https://javarevisited.blogspot.com/2011/10/java-iterator-tutorial-example-list.html)
- [Iterator Design Pattern in Java – Complete Guide](https://dev.to/zeeshanali0704/iterator-design-pattern-in-java-complete-guide-34fh)
- [Java Iterator with examples](https://beginnersbook.com/2014/06/java-iterator-with-examples/)
- [Beginner’s Quick Guide to Java Iterators](https://medium.com/@AlexanderObregon/beginners-guide-to-java-iterators-e8d4eb19bf5d)
- [Iterating over the Elements of a Collection](https://dev.java/learn/api/collections-and-streams/collections-framework/iterating/)
- [Java Iterator: Syntax, Methods, and Types](https://intellipaat.com/blog/java-iterator/)
- [Перебор элементов через Iterator](https://devmark.ru/article/java-iterator)
- [Паттерн Iterator](https://javarush.com/groups/posts/1884-pattern-iterator)
- [Интерфейсы Iterator и ListIterator в Java](https://www.examclouds.com/ru/java/java-core-russian/iterator)
- [Итераторы. Iterator и Iterable](https://metanit.com/java/tutorial/5.10.php)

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
