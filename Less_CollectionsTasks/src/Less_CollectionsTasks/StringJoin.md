[Class String](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html)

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

Класс String представляет собой строковые представления символов. Все строковые литералы в программах на Java, такие как `<string>` "abc", реализованы как экземпляры этого класса.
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






*** Реализация 1 - public static String join(CharSequence delimiter,
                                           CharSequence... elements)

Метод возвращает новую строку, состоящую из копий
элементов CharSequence, объединенных с копией указанного
разделителя delimiter.

Например:
---------------------------------------------------------
String message = String.join("-", "Java", "is", "cool");
     // На экране: "Java-is-cool"
---------------------------------------------------------

!!! Внимание !!! Если элемент имеет значение null, добавляется «null».

Параметры:
delimiter - разделитель, который разделяет каждый элемент
elements - элементы, которые нужно соединить вместе.

Метод возвращает:
Новую строку, состоящую из элементов, разделенных разделителем.
Возможные исключения:
NullPointerException - если разделитель или элементы имеют значение null
Метод актуален в версии языка Java: 1.8

*** Реализация 2 - public static String join(CharSequence delimiter,
                          Iterable<? extends CharSequence> elements)

Метод возвращает новую строку, состоящую из копий элементов CharSequence,
объединенных копией указанного разделителя - delimiter.
Например:
---------------------------------------------------------
     List<String> strings = new LinkedList<>();

     strings.add("Java");
     strings.add("is");
     strings.add("cool");

     String message = String.join(" ", strings);
     // На экране: "Java is cool"
---------------------------------------------------------
или
---------------------------------------------------------
     Set<String> strings = new LinkedHashSet<>();

     strings.add("Java");
     strings.add("is");
     strings.add("very");
     strings.add("cool");

     String message = String.join("-", strings);
     // На экране: "Java-is-very-cool"
---------------------------------------------------------

Параметры:
delimiter - символ или последовательность символов, которая
            используется для разделения каждого из элементов
            в результирующей строке;
elements - Iterable объект, элементы которого будут объединены.

Возвращает: новую строку, состоящую из аргумента elements разделенных
            (объединенных) символом delimiter
Исключения: NullPointerException - если разделитель или элементы имеют
                                   значение null

-------------------------------------------------------------------------
Более подробно см.:
- https://docs.oracle.com/javase/8/docs/api/java/lang/String.html
- https://docs.oracle.com/javase/8/docs/api/java/util/StringJoiner.html
-------------------------------------------------------------------------
