- [`Interface ListIterator<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html)
- [ListIterator.java (by OpenJDK)](https://github.com/openjdk-mirror/jdk7u-jdk/blob/master/src/share/classes/java/util/ListIterator.java)

---
### Интерфейс ListIterator

**Все суперинтерфейсы:** [`Iterator<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

```java
 public interface ListIterator<E>
  extends Iterator<E>
```
Итератор для списков, позволяющий программисту обходить список в любом направлении, изменять список во время итерации и получать текущую позицию итератора в списке. 
Итератор ListIterator не имеет текущего элемента; его позиция курсора всегда находится между элементом, который был бы возвращен вызовом функции, previous() и элементом, 
который был бы возвращен вызовом функции next(). Итератор для списка длиной `n` имеет `n+1` возможные позиции курсора, как показано символами "^" ( ^) ниже:

```
                      Element(0)   Element(1)   Element(2)   ... Element(n-1)
 cursor positions:  ^            ^            ^            ^                  ^
```

**Обратите внимание**, что методы [`remove()`](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html#remove--) и [`set(Object)`](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html#set-E-) не определены относительно позиции курсора; они определены для работы с последним элементом, 
возвращаемым вызовом метода [`next()`](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html#next--) или [`previous()`](https://docs.oracle.com/javase/8/docs/api/java/util/ListIterator.html#previous--).

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**См. также:**
[Collection](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), 
[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html), 
[Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html), 
[Enumeration](https://docs.oracle.com/javase/8/docs/api/java/util/Enumeration.html), 
[List.listIterator()](https://docs.oracle.com/javase/8/docs/api/java/util/List.html#listIterator--)

Интерфейс ListIterator расширяет интерфейс Iterator и определяет ряд дополнительных методов:

- `void add(E obj)` - вставляет объект obj перед элементом, который должен быть возвращен следующим вызовом next();
- `boolean hasNext()` - возвращает true, если в коллекции имеется следующий элемент, иначе возвращает false;
- `boolean hasPrevious()` - возвращает true, если в коллекции имеется предыдущий элемент, иначе возвращает false;
- `E next()` - возвращает текущий элемент и переходит к следующему, если такого нет, то генерируется исключение NoSuchElementException;
- `E previous()` - возвращает текущий элемент и переходит к предыдущему, если такого нет, то генерируется исключение NoSuchElementException;
- `int nextIndex()` - возвращает индекс следующего элемента. Если такого нет, то возвращается размер списка;
- `int previousIndex()` - возвращает индекс предыдущего элемента. Если такого нет, то возвращается число -1;
- `void remove()` - удаляет текущий элемент из списка. Таким образом, этот метод должен быть вызван после методов  next() или previous(), иначе будет сгенерировано исключение IlligalStateException;
- `void set(E obj)` - присваивает текущему элементу, выбранному вызовом методов next() или previous(), ссылку на объект obj;

**Cм.пример:** [Less_8_ListIterator_Example](./Less_8_ListIterator_Example.java)

---
**Доп. материал:**
- [ListIterator in Java **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/listiterator-in-java/)
- [Java Iterator and ListIterator Example **(from javacodegeeks.com)**](https://examples.javacodegeeks.com/java-iterator-and-listiterator-example/)
- [Java Iterator vs. ListIterator **(from javacodegeeks.com)**](https://examples.javacodegeeks.com/java-iterator-vs-listiterator/)
- [Java ListIterator: Traverse and Modify Lists (with Examples) **(from howtodoinjava.com)**](https://howtodoinjava.com/java/collections/java-listiterator/)
- [Iterator vs ListIterator vs Spliterator in Java (+ Enumeration) **(from howtodoinjava.com)**](https://howtodoinjava.com/java/collections/iterator-listiterator-vs-spliterator/)
- [Java ListIterator](https://www.javaguides.net/2024/06/java-listiterator.html)
- [Java ListIterator Tutorial with Examples **(from o7planning.org)**](https://o7planning.org/13443/java-listiterator)
- [Java ListIterator Interface](https://www.programiz.com/java-programming/listiterator)
- [ListIterator in Java with examples](https://javadevcentral.com/listiterator-in-java-with-examples/)
- [ListIterator in Java](https://www.netjstech.com/2015/08/list-iterator-in-java.html)
- [ListIterator in Java with examples](https://beginnersbook.com/2014/06/listiterator-in-java-with-examples/)
- [Difference between Iterator and ListIterator in java](https://beginnersbook.com/2014/06/difference-between-iterator-and-listiterator-in-java/)
- [5 Difference between Iterator and ListIterator in Java with Example](https://javahungry.blogspot.com/2015/08/difference-between-iterator-and-listiterator-with-example.html)
- [Java ArrayList listIterator() Method](https://www.w3schools.com/java/ref_arraylist_listiterator.asp)
- [Java LinkedList listIterator() Method](https://www.tutorialspoint.com/java/util/linkedlist_listiterator.htm)
- [Итераторы. Iterator и Iterable](https://metanit.com/java/tutorial/5.10.php)
