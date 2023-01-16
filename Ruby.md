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

## Детали
- В Ruby все является классами<br/>
  1 == 1 => true<br/>
  1.object_id == 1.object_id => false<br/>
  2.+(3) => 5<br/>
  puts('Hello!') то же что и Kernel.puts('Hello!)<br/>