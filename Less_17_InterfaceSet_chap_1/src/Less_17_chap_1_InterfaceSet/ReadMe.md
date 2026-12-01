- [`Interface Set<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Set.html)

---
### Интерфейс Set

**Пакет:** [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html)

**Типовые параметры:** E- тип элементов, поддерживаемых этим набором;

**Все суперинтерфейсы:** 
- [`Collection<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html),
- [`Iterable<E>`](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html)

**Все известные субинтерфейсы:** 
- [`NavigableSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/NavigableSet.html),
- [`SortedSet<E>`](https://docs.oracle.com/javase/8/docs/api/java/util/SortedSet.html)

**Все известные реализующие классы:** 
- [AbstractSet](https://docs.oracle.com/javase/8/docs/api/java/util/AbstractSet.html),
- [ConcurrentHashMap.KeySetView](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.KeySetView.html),
- [ConcurrentSkipListSet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentSkipListSet.html),
- [CopyOnWriteArraySet](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CopyOnWriteArraySet.html),
- [EnumSet](https://docs.oracle.com/javase/8/docs/api/java/util/EnumSet.html),
- [HashSet](https://docs.oracle.com/javase/8/docs/api/java/util/HashSet.html),
- [JobStateReasons](https://docs.oracle.com/javase/8/docs/api/javax/print/attribute/standard/JobStateReasons.html),
- [LinkedHashSet](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashSet.html),
- [TreeSet](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)

```java
public interface Set<E>
  extends Collection<E>
```

Коллекция (множество уникальных элементов), не содержащая повторяющихся элементов. Более формально, множества не содержат пар элементов `e1` и `e2` таких, 
что `e1.equals(e2)`, и не более одного пустого элемента. Как следует из названия, этот интерфейс моделирует математическую абстракцию множеств. Интерфейс 
Set накладывает дополнительные условия, помимо тех, которые унаследованы от интерфейса Collection, на контракты всех конструкторов, а также на контракты 
методов add, equals и hashCode. Для удобства здесь также приведены объявления других унаследованных методов. (Спецификации, сопровождающие эти объявления, 
были адаптированы к интерфейсу Set, но они не содержат никаких дополнительных условий.)

Дополнительное условие для конструкторов, как и следовало ожидать, заключается в том, что все конструкторы должны создавать множество, не содержащее 
повторяющихся элементов (как определено выше).

**Примечание:** Следует проявлять особую осторожность при использовании изменяемых объектов в качестве элементов множества. Поведение множества не определяется,
если значение объекта изменяется таким образом, что это влияет на сравнения на равенство, пока объект является элементом множества. Частным случаем этого 
запрета является то, что множество не может содержать само себя в качестве элемента.

Некоторые реализации множеств имеют ограничения на элементы, которые они могут содержать. Например, некоторые реализации запрещают нулевые элементы, а другие 
имеют ограничения на типы своих элементов. Попытка добавить неподходящий элемент вызывает неконтролируемое исключение, обычно NullPointerException или 
ClassCastException. Попытка проверить наличие неподходящего элемента может вызвать исключение или просто вернуть false; некоторые реализации будут 
демонстрировать первое поведение, а некоторые — второе. В более общем случае, попытка операции над неподходящим элементом, завершение которой не приведет 
к вставке неподходящего элемента в множество, может вызвать исключение или же завершиться успешно, по выбору реализации. Такие исключения помечены как 
«необязательные» в спецификации этого интерфейса.

Этот интерфейс является частью [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/index.html).

**Резюме:** Интерфейс Set – это наследник Collection, который расширяет интерфейс, который **!!! НЕ СОДЕРЖИТ !!!** повторяющиеся элементы. Интерфейс Set 
содержит только методы, унаследованные из Collection, и добавляет ограничение, которое запрещает повторяющиеся элементы.

Set не добавляет новых методов, только вносит изменения в унаследованные. В частности, метод add() добавляет элемент в коллекцию и возвращает 'true', если 
в коллекции еще нет такого элемента.

Set также усиливает до предела имплементацию, т.е. перезаписывает поведение методов equals и hashCode, позволяя сравнивать экземпляры Set, даже если их типы 
реализации различаются. Методы, объявленные в Set, приведены ниже:
- `add()` - Добавляет объект к коллекции.
- `clear()` - Удаляет все объекты из коллекции.
- `contains()` - Возвращает true, если указанный объект является элементом в коллекции.
- `isEmpty()` - Возвращает true, если в коллекции нет элементов.
- `iterator()` - Возвращает объект Iterator для коллекции, который может быть использован для извлечения объекта
- `remove()` - Удаляет указанный объект из коллекции.
- `size()` - Возвращает число элементов в коллекции.

---
**Доп. материалы:**
- [`Interface Set<E>` **(by ORACLE)**](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html)
- [Set in Java **(by geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/set-in-java/)
- [Exploring the Set Interface in Java **(by medium.com)**](https://medium.com/@pratik.941/exploring-the-set-interface-in-java-5dcefd83771f)
- [Java Set **(by w3schools.com)**](https://www.w3schools.com/java/java_set.asp)
- [Java Set Interface](https://www.programiz.com/java-programming/set)
- [Set in Java](https://dev.to/neelakandan_ravi/set-in-java-fb7)
- [Java - Set Interface **(by tutorialspoint.com)**](https://www.tutorialspoint.com/java/java_set_interface.htm)
- [Java Set **(by jenkov.com)**](https://jenkov.com/tutorials/java-collections/set.html)
- [Java Set Tutorial with Examples **(by o7planning.org)**](https://o7planning.org/13453/java-set)
- [Java Set Example (with video) **(by javacodegeeks.com)**](https://examples.javacodegeeks.com/java-set-example/)
- [Generic Set In Java **(by geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/generic-set-in-java/)
- [Интерфейс Set и хеш-таблицы HashSet](https://metanit.com/java/tutorial/5.4.php)
- [HashSet и интерфейс Set в Java](https://javarush.com/groups/posts/2147-hashset-v-java)
- [Java Set Collection Tutorial and Examples **(by codejava.net)**](https://www.codejava.net/java-core/collections/java-set-collection-tutorial-and-examples)

---
**Авторы на Medium:**
- [Alexander Obregon](https://medium.com/@AlexanderObregon)
- [Aditya Harendra Mall](https://medium.com/@adityaharendramall)
- [Pratik T](https://medium.com/@pratik.941)
- [Alex Klimenko](https://medium.com/@alxkm)
- [Oleksandr Klymenko GitHub](https://github.com/alxkm)

---
**Авторы на DEV.TO**
- [Mohammed mhanna](https://dev.to/mohamad_mhana)
