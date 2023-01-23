
![ruby-learning](https://user-images.githubusercontent.com/73233148/213961083-0f2cbb1c-584e-402a-ba9b-18d4ce4b9dfd.png)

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
```ruby
def variable
  @variable
end
```
- **attr_writer**<br/>
создает переменную и метод-сеттер<br/>
```ruby
def variable=(value)
  @variable = value
end
```
- **attr_accessor**<br/>
создает переменную + геттер + сеттер <br/>
* Во время initialize геттеры и сеттеры еще не определены, поэтому инстанс переменные инициализируются напрямую.
```ruby
def initialize(value)
  @variable = value
end
```
* В методах инстанса нужно пользоваться геттерами и сеттерами, не использовать прямое присвоение переменной<br/>
self нужен, чтобы было понятно что вызывается метод, а не происходит присваивание в локальную переменную
```ruby
def method
  self.variable = 100
end
```

## Private и Protected
Обычно:
* **public**
  * доступны извне
  * интерфейс класса
* **private**
  * не доступны извне
  * доступны только внутри класса
  * не доступны в подклассах (по соглашению)
* **protected**
  * не доступны извне
  * доступны только внутри класса
  * доступны в подклассах<br/><br/>

Но в Ruby и private и protected методы наследуются и могут быть переопределены в подклассах<br/>
Единственный нюанс - если метод в базовом классе объявлен как private, то его нельзя вызывать через self<br/>
Поэтому общее соглашение такое: private методы для наследования, protected методы не рекомендуется использовать в подклассах

## Модули
* пространство имен (неймспейсы)
* логика без классов (Math, Kernel ...)
* Vbrcbys: разделение кода между классами

## Include, Extend, Prepend
* include - подключает модуль в класс, методы модуля становятся методами инстанса
* extend - подключает модуль в класс, методы модуля становятся методами класса

```ruby
module Debugger
  def self.included(base)
    base.extend ClassMethods
    # include вызывается через send, т.к. является приватным методом
    base.send :include, InstanceMethods
  end
  module ClassMethods
    def debug(log)
      puts "!!!DEBUG #{log} !!!"
    end
  end
  module InstanceMethods
    def debug(log)
      self.class.debug(log)
    end
    def print_class
      puts self.class
    end
  end
end

class MyClass
  include Debugger
end
```

## Объектная модель Ruby
* Всё является объектом
* Object - базовый класс для все остальных классов
* Class - тоже класс
* Объявление класса - создание объекта типа Class
* Некоторый класс - инстанс Class, не наследник
* Объект - это класс, Класс - это объект

```ruby
class MyClass
end
# равнозначно
MyClass = Class.new do
end
```
![1taqB](https://user-images.githubusercontent.com/73233148/213961061-497dfc03-b097-4b85-8259-3fe9ae24aa43.png)
