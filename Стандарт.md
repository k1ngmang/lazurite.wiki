#Стандарт LZR
    Lexer
    Parser
    TokenType
    Statement и все расширяемые им
    Expression и все расширяемые им
    Value и все расширяемые им
    LZRException (собственный обработчик ошибок для ядра LZR)

#Lexer

Файл: parser/pars/Lexer.java. Список символов для операторов (математических, логических), расположенных в в одну строку без знаков разделения.
```java
 private static final String OPERATOR_CHARS = "+-*/%()[]{}=<>!&|.,^~?:";
```
Словарь операторов String - сам оператор представленный в виде строки (может занимать более 1 символа); TokenType - тип токена из перечисления "TokenType".
```java
private static final Map<String, TokenType> OPERATORS;
```

Словарь ключевых слов String - само ключевое слово представленное в виде строки; TokenType - тип токена из перечисления "TokenType".
```java
private static final Map<String, TokenType> KEYWORDS;
```

Все ключевые слова и операторы задаются внутри .
```java
static {...}
```
Строка поступающая на вход при анализе лексером (изначально не инициализирована).
```java
private final String input;
```
Длина входной строки (изначально не инициализирована).
```java
private final int length;
```

Буфер данных для фиксации прошлого токена в некоторых случаях (изначально не инициализирован).
```java
private final StringBuilder buffer;
```
Лист из найденных токенов (изначально не инициализирован).

```java
public List<Token> tokens;
```

Позиция анализируемого символа. (изначально не инициализирована)

```java
private int row, col;
```


Здесь начинается анализ лексером входной строки.

```java
public List<Token> tokenize() {...}
```
Анализ на число.

```java
private void tokenizeNumber() {...}
```

Анализ на шестнадцатеричное число.


```java
 private void tokenizeHexNumber(int skipped) {...}
```

Проверка на шестнадцатеричное число
```java
 private static boolean isHexNumber(char current) {...}
```

Анализ на оператор.

```java
private void tokenizeOperator() {...}
```


Анализ на ключевое слово.

```java
private void tokenizeWord() {...}
```
Анализ на расширенное слово

```java
private void tokenizeExtendedWord() {
```
Анализ на текст (тип данных в LZR: str; тип данных в ядре: LZRString).

```java
private void tokenizeText() {...}
```


Анализ на комментарий
```java
 private void tokenizeComment() {...}
```




Проверка на часть идентификатора.

```java
private boolean isLZRIdentifierPart(char current) {...}
```

Проверка на идентификатор.

```java
private boolean isLZRIdentifier(char current) {...}
```

Очистка буфера данных.

```java
private void clearBuffer() {
    buffer.setLength(0);
}
```
Перейти к следующему символу.

```java
private char next() {...}
```

Узнать абсолютную позицию сивола.

```java
private char peek(int relativePosition) {...}
```


Добавление токена в лист токенов.
```java
private void addToken(TokenType type) {...}
private void addToken(TokenType type, String text) {...}
```
#TokenType

Файл: parser/pars/TokenType.java Перечисление всех токенов в спк.

```java
public enum TokenType {...}
```

#Statement

Файл: parser/ast/Statement.java

```java
public interface Statement extends Node {...}
```
Запуск процесса выполнения Statement в ядре LZR.

```java
void execute();
```

#Expression

Файл: parser/ast/Expression.java

```java
public interface Expression extends Node {...}
```
Запуск выполнения выражения (Expression), результат возвращается в виде значения Value.

```java
Value eval();
```

#Value

Файл: runtime/Value.java

```java
public interface Value extends Comparable<Value>{...}
```

Возвращает "чистый объект" у каждой реализации он свой.
```java
Object raw();
```
Возвращает объект в виде целого числа.

```java
int asInt();
```

Возвращает объект в виде числа.

```java
double asNumber();
```

Возвращает объект в виде строки если это возможно.

```java
String asString();
```

Возвращает объект в виде масссива если это возможно.

```java
int[] asArray();
```
#LZRException

Файл: runtime/LZR/LZRException.java

```java
public class LZRException extends RuntimeException {...}
```

Конструктор класса LZRException, где type это тип ошибки, а text это подробное описание.

```java
public LZRException(String type, String text) {...}
```
Возвращает тип ошибки.

```java
public String getType() {...}
```
Возвращает подробное описание ошибки.

```java
public String getText() {...}
```