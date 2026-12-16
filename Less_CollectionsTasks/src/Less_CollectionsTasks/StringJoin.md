- [Class String](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)
- [Class StringJoiner](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/StringJoiner.html)

---
### Метод `*.join()` класса String

```
  java.lang.Object
    java.lang.String
```

**Все реализующие интерфейсы:**
[`Serializable`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/Serializable.html), 
[`CharSequence`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/CharSequence.html), 
[`Comparable<String>`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Comparable.html)

```java
  public final class String
    extends Object
      implements Serializable, Comparable<String>, CharSequence
```

Класс String представляет собой строковые представления символов. Все строковые литералы в программах на Java, такие как "abc", реализованы как экземпляры этого класса.
Строки являются константами; их значения нельзя изменить после создания. Строчные буферы поддерживают изменяемые строки. Поскольку объекты типа String являются неизменяемыми, их 
можно совместно использовать. 

Например:

```java
 String str = "abc";
```

эквивалентно:

```java
  char data[] = {'a', 'b', 'c'};
  String str = new String(data);
```

Вот ещё несколько примеров использования строк:

```java
  System.out.println("abc");
  Строка cde = "cde";
  System.out.println("abc" + cde);
  String c = "abc".substring(2,3);
  String d = cde.substring(1, 2);
```

Класс String включает методы для анализа отдельных символов последовательности, для сравнения строк, для поиска строк, для извлечения подстрок и для создания копии строки, в которой 
все символы переведены в верхний или нижний регистр. Сопоставление регистра основано на версии стандарта Unicode, указанной в классе [Character](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Character.html).

Язык Java предоставляет специальную поддержку оператора конкатенации строк (+) и преобразования других объектов в строки. Дополнительную информацию о конкатенации и преобразовании строк 
см. в *Спецификации языка Java™*.

Если не указано иное, передача null аргумента конструктору или методу этого класса приведет к возникновению [NullPointerException](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/NullPointerException.html) исключения.

A String представляет собой строку в формате UTF-16, в которой дополнительные символы представлены суррогатными парами (подробнее см. раздел [«Представление символов Unicode»](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Character.html#unicode) в классе Character). Значения индексов относятся к кодовым единицам, поэтому дополнительный 
символ занимает две позиции в строке String. 

Класс String предоставляет методы для работы с кодовыми точками Unicode (т.е. символами), а также методы для работы с кодовыми единицами Unicode (т.е. значениями char).

Если не указано иное, методы сравнения строк не учитывают локаль. Класс [Collator](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/text/Collator.html) предоставляет методы 
для более точного сравнения строк с учетом локали.

**Примечание по реализации:**
Реализация оператора конкатенации строк остается на усмотрение компилятора Java, при условии, что компилятор в конечном итоге соответствует спецификации языка Java™ . Например, javac компилятор 
может реализовать оператор с помощью `StringBuffer`, `StringBuilder` или `java.lang.invoke.StringConcatFactory` в зависимости от версии JDK. Реализация преобразования строк обычно осуществляется 
с помощью метода toString, определенного Object и наследуемого всеми классами Java.

**См. также:**
[Object.toString()](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/Object.html#toString()), 
[StringBuffer](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/StringBuffer.html), 
[StringBuilder](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/StringBuilder.html), 
[Charset](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/nio/charset/Charset.html), 
[Serialized Form](https://docs.oracle.com/en/java/javase/11/docs/api/serialized-form.html#java.lang.String)

---
#### Реализация 1 - public static String join(CharSequence delimiter, CharSequence... elements)

Метод возвращает новую строку, состоящую из копий элементов CharSequence, объединенных с копией указанного разделителя delimiter.

Например:

```java
  String message = String.join("-", "Java", "is", "cool"); // На экране: "Java-is-cool"
```

**!!! Внимание !!! Если элемент имеет значение null, добавляется «null».**

**Параметры:**
- delimiter - разделитель, который разделяет каждый элемент;
- elements - элементы, которые нужно соединить вместе.

**Метод возвращает:** Новую строку, состоящую из элементов, разделенных разделителем.

**Возможные исключения:** NullPointerException - если разделитель или элементы имеют значение null.

#### Реализация 2 - public static String join(CharSequence delimiter, Iterable<? extends CharSequence> elements)

Метод возвращает новую строку, состоящую из копий элементов CharSequence, объединенных копией указанного разделителя - delimiter.

Например:

```java
     List<String> strings = new LinkedList<>();

     strings.add("Java");
     strings.add("is");
     strings.add("cool");

     String message = String.join(" ", strings); // На экране: "Java is cool"
```

или

```java
     Set<String> strings = new LinkedHashSet<>();

     strings.add("Java");
     strings.add("is");
     strings.add("very");
     strings.add("cool");

     String message = String.join("-", strings); // На экране: "Java-is-very-cool"
```

**Параметры:**
- delimiter - символ или последовательность символов, которая используется для разделения каждого из элементов в результирующей строке;
- elements - Iterable объект, элементы которого будут объединены.

**Возвращает:**  новую строку, состоящую из аргумента elements разделенных (объединенных) символом delimiter

**Исключения:** NullPointerException - если разделитель или элементы имеют значение null

---
**Более подробно см.:**
- [Class String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)
- [Class StringJoiner](https://docs.oracle.com/javase/8/docs/api/java/util/StringJoiner.html)

---
**Доп. материалы:**
- [Java String join() with examples](https://www.geeksforgeeks.org/java/java-string-join-examples/)
- [Java String join() Method](https://codegym.cc/groups/posts/java-string-join-method)
- [Java String join()](https://www.programiz.com/java-programming/library/string/join)
- [Master the Java String join() Method: A 2025 Guide with Examples & Best Practices](https://dev.to/satyam_gupta_0d1ff2152dcc/master-the-java-string-join-method-a-2025-guide-with-examples-best-practices-2oem)
- [Java’s String.join() Method Explained](https://medium.com/@AlexanderObregon/javas-string-join-method-explained-77e1503095ec)
- [Java - String join() method](https://www.tutorialspoint.com/java/lang/string_join.htm)
- [Java String join() method](https://beginnersbook.com/2017/10/java-string-join-method/)
- [Java String join() Method with Examples](https://data-flair.training/blogs/java-string-join-method/)
- [Java String join() Method with Examples](https://techvidvan.com/tutorials/java-string-join-method/)
- [Java String Methods with Examples (contains, equals, substring, join)](https://www.3university.io/learn/java-string-methods/)
- [Java 8 StringJoiner, String.join() And Collectors.joining()](https://javaconceptoftheday.com/java-8-stringjoiner-string-join-collectors-joining/)
- [Основные операции со строками](https://metanit.com/java/tutorial/7.2.php)
- [10 Examples of Joining String in Java - String.join vs StringJoiner](https://javarevisited.blogspot.com/2016/06/10-examples-of-joining-string-in-java-8.html)
- [Java StringJoiner](https://www.baeldung.com/java-string-joiner)
- [Java StringJoiner: Join Strings With a Delimiter and Prefix](https://howtodoinjava.com/java/string/java8-stringjoiner-example/)
- [Java String join() Method](https://www.w3schools.com/java/ref_string_join.asp)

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

---
**Авторы на JavaConceptOfTheDay.com**
- [pramodbablad](https://javaconceptoftheday.com/author/pramodbablad/)
