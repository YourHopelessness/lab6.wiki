## Данная функция принимает 2 числа типа int. Возвращает число типа long.
<p>Умножение происходит итеративным методом. То есть первое число складывается n раз, где n это второе число</p>
``` haxe
static long Multiple(int first, int second)
        {
            long mult = first;
            for (int i = 1; i < second; i++)
                mult += first;
            return mult;
        }