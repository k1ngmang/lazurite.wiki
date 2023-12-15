Конструкция match-case позволяет сравнить некоторое выражение с набором значений.

```java
x = "str"
match(x) {

    case "": {
        println("Empty")
    }
    case "str": {
        println("Fill")
    }
}
```

Что происходит?

В match как аргумент входит некоторое значение, в данном случае x. Затем это значение сравнивается со всеми case.
В данном случае будет выполнен блок кода case "str", так как x равен "str", поэтому в консоль выводиться Fill.

match-case, как и функции, умеет возвращать значения:

x = "str"

```java
y = match(x) {
    case "": { return "Empty" }
    case "str": { return "Fill" }
}


// Вывод: Fill
print(y)
```

И также, как и у функций, здесь доступна краткая запись:

```java
x = "two"

// Вывод: Two

print(match(x) {

    case "one": "One"
    case "two": "Two"
    case 1: "One (number)"
    case false: "False"

})
```
