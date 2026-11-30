- [`Class HashSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html)

---
### Класс HashSet

```
  java.lang.Object
    java.util.AbstractCollection<E>
      java.util.AbstractSet<E>
        java.util.HashSet<E>
```

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

**Типовые параметры:** **E**- тип элементов, поддерживаемых этим набором

**Все реализованные интерфейсы:** [Serializable](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html) , [Cloneable](https://docs.oracle.com/javase/8/docs/api/java/lang/Cloneable.html) , [`Iterable <E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html), [`Collection <E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html), [`Set <E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)

**Известные подклассы:** [JobStateReasons](https://docs.oracle.com/javase/8/docs/api/javax/print/attribute/standard/JobStateReasons.html) , [LinkedHashSet](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashSet.html)

```java
  public class HashSet<E>
    extends AbstractSet<E>
      implements Set<E>, Cloneable, Serializable
```

Обобщенный класс HashSet представляет хеш-таблицу. Он наследует свой функционал от класса AbstractSet,
а также реализует интерфейс Set.

Хеш-таблица представляет такую структуру данных, в которой все объекты имеют уникальный ключ или хеш-код.
Данный ключ позволяет уникально идентифицировать объект в таблице.

Для создания объекта HashSet можно воспользоваться одним из следующих конструкторов:
-> HashSet(): создает пустой список;
-> HashSet(Collection<? extends E> col): создает хеш-таблицу, в которую добавляет все элементы коллекции col;
-> HashSet(int capacity): параметр, capacity указывает начальную емкость таблицы, которая по умолчанию равна 16;
-> HashSet(int capacity, float koef): параметр koef или коэффициент заполнения, значение которого должно быть
в пределах от 0.0 до 1.0, указывает, насколько должна быть заполнена емкость объектами прежде чем произойдет
ее расширение. Например, коэффициент 0.75 указывает, что при заполнении емкости на 3/4 произойдет ее расширение.

!!! Класс HashSet не добавляет новых методов, реализуя лишь те, что объявлены в родительских классах и
применяемых им интерфейсах !!!

Методы:
public Iterator iterator()
public int size()
public boolean isEmpty()
public boolean contains(Object o)
public boolean add(Object o)
public boolean addAll(Collection c)
public Object[] toArray()
public boolean remove(Object o)
public boolean removeAll(Collection c)
public boolean retainAll(Collection c) - (retain — сохранить). Выполняет операцию "пересечение множеств".
public void clear()
public Object clone()
