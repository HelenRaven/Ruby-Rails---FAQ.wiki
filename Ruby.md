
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
* Миксины: разделение кода между классами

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

## Исключения
* Ошибка (и выброс исключения) прерывает выполнение кода
```ruby
begin
  puts 'before exception'
  1 / 0 
  puts 'inside exception'
# поймать все исключения
rescue Exception => e
  puts e.message
  puts e.backtrace
end
puts 'after exception'
```
Здесь будет выведено
```
before exception
Exception: text
backtrace
after exception
```
Если не задавать блок rescue, код программы после ошибки не будет выполняться
* Обработать разные ошибки по-разному
```ruby
begin
  puts 'before exception'
  1 / 0 
  puts 'inside exception'
rescue StandardError => e
  puts e.message
rescue NoMemoryError
  puts "No memory!!!"
end
puts 'after exception'
```
* **Raise** - выбрасываем исключение самостоятельно
```ruby
def method_with_error
  # ...
  raise "Some error" # тип ошибки - RuntimeError
  # ...
end

begin 
  method_with_error
rescue RuntimeError => e
  puts e.message
end
puts 'after exception'
```
```ruby
def method_with_error(*args)
  # ...
  raise ArgumentError, "Some error"
end

begin 
  method_with_error
rescue ArgumentError => e
  puts e.message
end
puts 'after exception'
```
* Поймать ошибку в методе
```ruby
def sqrt(value)
  sqrt = Math.sqrt(value)
  puts sqrt
rescue StandardError
  puts 'Wrong value'
end
```
* Повтор выполнения
```ruby
def connection_to_somewhere
  # ...
  raise "Connection error" unless connection.success?
end

attempt = 0
begin 
  connection_to_somewhere
rescue RuntimeError
  attempt += 1
  puts "Check your internet connection"
  retry if attempt < 3 # retry передаст управление обратно в begin
ensure # выполняется в любом случае - была ошибка или нет. Даже если произойдет ошибка, которую не отловили, этот блок выполнится и потом программа прервется
  puts "Attempts = #{attempt}"
end
```
* Пример использования в классе
```ruby
class Car
  attr_accessor :number

  def initialize(number)
    @number = number
    validate!
  end
  
  private 

  def validate!
    raise 'Number cant be nil' unless number'
  end
end

с = Car.new
```
В этом случае объект не создастся

## Блоки, Proc и lambda

* Блоки - анонимные методы 
* блоки не являются объектами сами по себе

здесь блок передается в метод
```ruby
5.times { |i| puts i }
# |i| - аргументы блока
```
### Proc
```ruby
a = Proc.new { |x| x = x*10; puts x }
```
```ruby
b = proc { |x| x = x*10; puts x }
```
```ruby
c = lambda { |x| x = x*10; puts x } # ->(x) { puts x } так тоже можно задать лямбду
```
Все три примера выше создадут объект типа Proc<br/>

### Выполнить блок:
```ruby
c.call(100)
```

### Отличие proc от lambda: 

в lambda проверяется количество переданных объектов и количество принимаемых объектов. В случае несовпадения будет ошибка. proc просто игнорирует лишние аргументы.
```ruby
a.call(1, 2, 3, 4) # => 10
b.call(1, 2, 3, 4) # => 10
c.call(1, 2, 3, 4) # => ArgumentError: wrong number of arguments
```

* **Замыкания**- функции, которые сохраняют состояния окружения, т.е. сохраняют состояния локальных переменных в той области видимости, где они были объявлены 
* Блоки (как объекты) являются замыканиями

```ruby
x = "Hello"
p = proc { puts x }
p.call # => "Hello"

def m(block)
  x = "Goodbye"
  puts "x from method = #{x}"
  block.call
end

m(p) # => "x from method = "Goodbye"; "Hello"
```

### Функции с блоком

```ruby
def foo
  puts "before block"
  yield # => вызов блока
  puts "after block"
end

foo # => LocalJumpError: no block given(yield)
foo { puts "inside block" } # => before block; inside block; after block
foo({ puts "inside block" }) # => SyntaxError, вызов в скобках невозможен, т.к. yield вызывает блок не как именованный объект, нельзя к этому объекту обратиться
```

```ruby
def caps(str)
  str.capitalize!
  yield(str) # => здесь необязательно задавать параметр при вызове блока
end

caps('abc') { |str| puts str[0] } # => "A"
```

### Передача блока как именованного аргумента

```ruby
def caps(str, block)
  str.capitalize!
  block.call(str)
end

b = lambda { |x| puts x[0] } # блок задается до вызова метода
caps('abc', b) # => "A"
```

```ruby
def caps(str, &block) # & указывает, что должен быть передан блок
  str.capitalize!
  block.call(str) # можно сделать yield(str)
end

caps('abc') { |x| puts x[0] } # => "A", блок задается прямо в методе
```
### Опциональная передача блока в функцию
```ruby
def foo(str, &block)
  if block_given?
    yield(str)
  else
    puts str
  end
end

foo('abc') { |x| puts x[0] } # => "a"
foo('abc') # => "abc"
```

## Метапрограммирование
### eval - выполняет код из строки, приватный метод

простой вариант irb:
```ruby
line_num = 0
loop do
  print "#{line_num += 1}?: "
  line = gets.chomp
  break if line == 'exit'
  puts eval(line)
end
```
### instance_eval

```ruby
class Foo
  def initialize
    @bar = 'instance var'
  end
  
  private

  def private_method
    puts 'I`m private!'
  end
end

foo = Foo.new
foo.@bar                            # => SyntaxError
foo.private_method                  # => NoMethodError
foo.instance_eval('@bar')           # => instance var
foo.instance_eval('private_method') #=> I`m private!

foo.instance_eval do
  def m
    puts 'public method'
    puts "instance var: #{@bar}"
    private_method
  end
end

foo.m  # => public method
       #    instance var: instance var
       #    I`m private!
```

### module_eval, class_eval

Нужны для расширения модуля и класса (это один и тот же метод, элиасы)

```ruby
module X
end

class Y
  include X
  @@y = 12
end

Y.class_eval do
  def m
    puts 'hello'
  end
end

Y.m # => NoMethodError
y = Y.new
y.m # => hello

Y.class_eval do
  def self.n
    puts 'class method'
  end
end

Y.n # => class method

X.module_eval do 
  def module_method
    puts 'module method'
  end
end

y.module_method # => module method

class Y
  class_eval do
    def new_method
      puts 'I`m new!'
    end
  end
end
# как только в класс добавляется новый метод, он появляется у всех инстансов
y.new_method # => I`m new!
```
### работа с переменными

```ruby
Y.class_variables               # => [:@@y] выводит массив имен всех переменных класса
Y.class_variable_get(:@@y)      # => 12 получили значение переменной класса
Y.class_variable_set(:@@y, 77)  # => 77 изменили значение переменной класса
Y.class_variable_set(:@@z, 33)  # => 33 задали новую переменную класса
Y.class_variables               # => [:@@y, :@@z]

y = Y.new
y.instance_variable_get(:@x)    # => nil
y.instance_variable_set(:@x, 18)# => 18
y.instance_variables            # => [:@x]

y2 = Y.new
y.instance_variable_get(:@x)    # => nil 
```

### Динамическое добавление методов 

define_method - приватный метод класса

```ruby
class Y
  define_method(:my_method, a) do
    puts "a = #{a}"
  end
end
y = Y.new
y.my_method(3)  # => a = 3
```

```ruby
Y.cons_get :MY    # => NameError доступ к константам
Y.cons_set :MY, 5 # => 5

class String
  remove_method :reverse # удаление методов
end
```

Добавление аксессоров для одной переменной

```ruby
module MyAttrAccessor
  def my_attr_accessor(name)
    var_name = "@#{name}".to_sym
    define_method(name) do
      instance_variable_get(var_name) # метод-геттер
    end
    define_method("#{name}=".to_sym) do |value|
      instance_variable_set(var_name, value) # метод-cеттер
    end
  end
end

class Test
  extend MyAttrAccessor
  my_attr_accessor :my_attr
end

t = Test.new
t.my_attr            # => nil
t.my_attr = 5        # => 5
t.instance_variables # => [:@my_attr]
```

Для произвольного кол-ва переменных
```ruby
module MyAttrAccessor
  def my_attr_accessor(*names)
    names.each do |name|
      var_name = "@#{name}".to_sym
      define_method(name) do
        instance_variable_get(var_name)
      end
      define_method("#{name}=".to_sym) do |value|
        instance_variable_set(var_name, value)
      end
    end
  end
end

class Test
  extend MyAttrAccessor 
  my_attr_accessor :a, :b, :c
end

t = Test.new
t.a = 1
t.b = 2
t.c = 3
t.instance_variables # => [:@a, :@b, :@c]
```
### Send - вызов методов (передача сообщения). Работает даже с приватными методами
```ruby
puts 'Enter string'
str = gets.chomp
puts 'Enter method'
method = gets.chomp.to_sym
puts str.send(method)
```
### method_missing

Если метод не определен, ошибка выбрасывается не сразу. Сначала идет проверка, определен ли method_missing (т.е. задано ли поведение при отсутствии метода)

```ruby
class X
  def m
    puts 'hello'
  end

  def method_missing(name, *args)
    puts "Called method #{name} with args #{args}"
  end
end

x = X.new
x.m                 # => hello
x.abc               # => Called method abc with args []
x.new_method(1,2,3) # => Called method new_method with args [1, 2, 3]
```
* method_missing - выполняется медленно, поэтому часто внутри используется динамическое создание метода

```ruby
class X
  def method_missing(name, *args)
    self.class.send(:method_missing, name.to_sym, lambda { |*args| puts args.inspect }) 
    # method_missing вызывается через send, т.к. является приватным методом класса
    # lambda т.к. нужно пробросить аргументы в send
  end
end

x = X.new
x.m                 # => hello
x.abc               # => Called method abc with args []
x.new_method(1,2,3) # => Called method new_method with args [1, 2, 3]
```