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

Интерфейс Iterator предоставляет ограниченный функционал. Гораздо больший набор методов предоставляет другой итератор - интерфейс ListIterator. Данный итератор используется классами,
реализующими интерфейс List, то есть классами LinkedList, ArrayList и др.
