[Method Map `default V	merge(K key, V value, BiFunction<? super V,? super V,? extends V> remappingFunction)`](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html#merge-K-V-java.util.function.BiFunction-)

---
### Метод интерфейса Map *.merge()

```
default V merge(K key, 
                V value, 
                BiFunction<? super V,? super V,? extends V> remappingFunction)
```

Если указанный ключ еще не связан со значением или связан с нулевым значением, метод связывает его с данным ненулевым значением. В противном случае заменяет
связанное значение результатами данной функции переназначения или удаляет, если результат равен нулю. Этот метод может быть полезен при объединении (коллекций)
нескольких сопоставленных значений для ключа.

Например, чтобы создать или добавить к String msg сопоставленное значение:

```java
  map.merge(key, msg, String::concat)
```

Если необходимо объединить значение в Map с другим под таким же ключом:

```java
  Map<String, String> map = new HashMap<>();

  map.put("fio", "Vasya");
  map.merge("fio", " Bukin", (oldVal, newVal) -> oldVal + newVal);
  
  System.out.println(map.get("fio"));
  // На экране: Vasya Bukin
```

При этом, если такой пары в Map нет, она будет создана

```java
  Map<String, String> map = new HashMap<>();
  
  map.merge("question", "Right answer!", (oldVal, newVal) -> oldVal + newVal);
  
  System.out.println(map.get("question"));
  // На экране: Right answer!
```

Если функция возвращает null, сопоставление удаляется. Если сама функция выдает (unchecked) исключение, исключение выбрасывается повторно, а текущее сопоставление
остается неизменным.

**Требования к реализации:** Реализация по умолчанию эквивалентна выполнению следующих шагов для текущей Map с последующим возвратом текущего значения или нулевого 
значения, если оно отсутствует:

```java
  V oldValue = map.get(key);
   
  V newValue = (oldValue == null) ? value : remappingFunction.apply(oldValue, value);
  
  if (newValue == null)
       map.remove(key);
  else
      map.put(key, newValue);
```

Реализация метода по умолчанию не дает никаких гарантий в отношении свойств синхронизации или атомарности этого метода. Любая реализация, предоставляющая гарантии 
атомарности, должна переопределить этот метод и задокументировать его свойства параллелизма.

В частности, все реализации подинтерфейса ConcurrentMap должны документировать, применяется ли функция один раз атомарно только в том случае, если значение отсутствует.

**Параметры:**
- `key` - ключ, с которым результирующее значение должно быть связано;
- `value` - ненулевое значение, которое будет объединено с существующим значением, связанным с ключом, или, если с ключом не связано существующее значение или нулевое значение, будет связано с ключом;
- `remappingFunction` - функция для пересчета значения, если оно присутствует.

**Возвращает:** новое значение, связанное с указанным ключом, или null, если с ключом не связано никакого значения

**Исключения:**
- [`UnsupportedOperationException`](https://docs.oracle.com/javase/8/docs/api/java/lang/UnsupportedOperationException.html) - если операция размещения не поддерживается текущим Map (необязательно);
- [`ClassCastException`](https://docs.oracle.com/javase/8/docs/api/java/lang/ClassCastException.html) - если класс указанного ключа или значения препятствует его сохранению в этом Map (необязательно);
- [`NullPointerException`](https://docs.oracle.com/javase/8/docs/api/java/lang/NullPointerException.html) - если указанный ключ имеет значение null и текущий Map не поддерживает нулевые ключи или значение или remappingFunction равно null.

---
**Более подробно см. - [`Interface Map<K,V>`](https://docs.oracle.com/javase/8/docs/api/java/util/Map.html)**

---
**Доп. материалы:**
- [Merging Two Maps with Java **(from baeldung.com)**](https://www.baeldung.com/java-merge-maps)
- [Java’s Map.merge() Method Explained](https://medium.com/@AlexanderObregon/javas-map-merge-method-explained-a2f0b5de9c8a)
- [Java HashMap merge() Method **(from w3schools.com/)**](https://www.w3schools.com/java/ref_hashmap_merge.asp)
- [Map.merge() - One method to rule them all](https://nurkiewicz.com/2019/03/mapmerge-one-method-to-rule-them-all.html)
- [Java HashMap merge() Method **(from geeksforgeeks.org)**](https://www.geeksforgeeks.org/java/hashmap-mergekey-value-bifunction-method-in-java-with-examples/)
- [Java HashMap merge() Method **(from javaguides.net)**](https://www.javaguides.net/2024/06/java-hashmap-merge-method.html)
- [Java HashMap merge() Method **(from tutorialspoint.com)**](https://www.tutorialspoint.com/java/util/hashmap_merge.htm)
- [Merge Two Maps in Java: putAll(), merge() and Streams **(from howtodoinjava.com)**](https://howtodoinjava.com/java/collections/hashmap/merge-two-hashmaps/)
- [Mastering Java Collections: Exploring merge Method in Maps](https://levelup.gitconnected.com/mastering-java-collections-exploring-merge-method-in-maps-28e9556950ee)
- [Java Map merge() With Examples](https://www.netjstech.com/2022/10/java-map-merge-with-examples.html)
- [Java 8 Merge Two Maps With Same Keys](https://javaconceptoftheday.com/java-8-merge-two-maps-with-same-keys/)
- [Java Utililty Methods Map Merge](https://java2s.com/example/java-utility-method/map-merge-index-0.html)
- [Java Map merge() Method **(from youtube.com)**](https://www.youtube.com/watch?v=1S02tI4nkgY)
