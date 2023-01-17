## Интерпретаторы
- MRI (Matz`s Ruby intetrpreter)
<br/>написан на С
<br/>стандарт де-факто
<br/>другие версии появились, т.к. случаются утечки памяти
<br/>многопоточность не средствами ОС, а не внутренняя, из-за этого достаточно медленно работает
- jRuby (на основе Java virtual machine)
- Rubinius (написан на Ruby)
- Topaz
- GoRuby (написан на Go)
- Opal

## Вызовы методов
В Ruby все является классами<br/><br/>
  1 == 1 => true<br/>
  1.object_id == 1.object_id => false<br/>
  2.+(3) => 5<br/>
  puts('Hello!') то же что и Kernel.puts('Hello!)<br/>
Kernel - глобальный объект<br/>
  Символ - строка  неизменяемым object_id<br/>
  Методы с '?' - методы-предикаты, возвращают true/false<br/>

## Геттеры/сеттеры
- **attr_reader**<br/>
создает переменную и метод-геттер<br/>
```
def variable
  @variable
end
```
- **attr_writer**<br/>
создает переменную и метод-сеттер<br/>
```
def variable=(value)
  @variable = value
end
```
- **attr_accessor**<br/>
создает переменную + геттер + сеттер <br/>
* Во время initialize геттеры и сеттеры еще не определены, поэтому инстанс переменные инициализируются напрямую.
```
def initialize(value)
  @variable = value
end
```
* В методах инстанса нужно пользоваться геттерами и сеттерами, не использовать прямое присвоение переменной
```
def method
  variable = 100
end
```