Libft - базовая библиотека для проектов в "[Школе 42](https://en.wikipedia.org/wiki/42_(school))". Она полностью написана на Cи, разрешены лишь базовые системные вызовы (open, read, malloc etc.). Данная реализация библиотеки сильно расширена, благодаря чему поддерживаются длинная арифметика, разнообразные действия со связными списками (перевороты, распечатка с сепарированием, дедубликация и т. д.), сортировка массивов с любыми типами данных, работа с отдельными битами (запись, чтение и т. д.), стэки и т. д.

Вот список дополнительных функций библиотеки:

### unsigned long long int ft_atoi_llu(char *str);

_То же, что обычная ft_atoi(), но возвращающая тип unsigned long long int. По понятным причинам, не предназначена для работы с отрицательными числами._

### size_t ft_bits_copy(void *src, void *dst, size_t amount, size_t begin);

_Копирует amount битов начиная с бита под номером begin из src в dst._

### void ft_bits_filler(void *mem, size_t begin, size_t amount, unsigned char value);

_Заполняет в области памяти mem amount бит значением value начиная с бита под номером begin. Value не может принимать иных значений, кроме 0 и 1._

### char *ft_bits_listing(void *mem, size_t num_bytes);

_Возвращает строку, в которой каждый символ будет соответствовать одному биту памяти из области mem. Распечатывает таким образом num_bytes байт. _

### void ft_bits_print(void *mem, size_t num_bytes);

_То же, что ft_bits_listing(), но строку в итоге не возвращает, а распечатывает._

### unsigned char ft_bits_read_bit(void *byte, size_t num_bit);

_Если бит под номером num_bit равен 0, возвращает 0, в противном случае возвращает иное число (скорее всего 1). Нумерация бит начинается с 0. Работает только с битами от 0 до 7._

### void ft_bits_reverse_bits_in_byte(void *byte);

Последний бит в байте, переданном по указателю, меняется местами с первым, предпоследний - со вторым, и т. д.

### void ft_bits_reverse_bits_in_bytes(void *byte, size_t num_bytes)

Применяет к num_bytes байтам из области byte функцию ft_bits_reverse_bits_in_byte(). Внутри каждого из байтов области порядок бит реверсируется, но в порядок самих байт остается прежним. 

### void ft_bits_reverse_memory(void *memory, size_t mem_size);

Полностью "переворачивает" num_bytes байт памяти в области byte. Последний бит становится первым, предпоследний - вторым, и т. д. 

### void ft_bits_shift_left(void *mem, size_t size_bytes, size_t shift_bits);

Функция не протестирована, использовать не рекомендую. Должна делать битовый сдвиг влево size_bytes байт памяти из области mem на shift_bits бит.

### void ft_bits_shift_right(void *mem, size_t size_bytes, size_t shift_bits);

То же, что ft_bits_shift_left(), но со сдвигом вправо. 

### void ft_bits_shift(void *mem, size_t size_bytes, size_t shift_bits, char *direction);

Вызывает ft_bits_shift_left() или ft_bits_shift_right() в зависимости от значения аргумента direction. если в качестве direction передана строка "<<" или "left", делается сдвиг влево, если ">>" или "right" - вправо. 

### void ft_bits_write_bit(void *byte, size_t num_bit, unsigned char value);

Записывает в бит под номером num_bit (нумерация начинается с 0) области byte значение value. Функция работает только со значениями 1 или 0 и номерами битов от 0 до 7.

### void *ft_free_and_return(void *to_free, void *to_return);

Выполняет free() для to_free и возвращает to_return. Удобно использовать для укорачивания некоторых функций, практического смысла не имеет.

### void *ft_free_both(void *p1, void *p2);

Выполняет free() для обоих указателей и возвращает NULL. Удобно использовать для укорачивания некоторых функций (три строки превращаются в одну), практического смысла не имеет.

### void ft_free_two_dimensional_array(void **arr);

Работает только с NULL-терминированными двумерными массивами. Проходит по массиву и прогоняет через free() каждый его подмассив, затем применяет free() для оригинального указателя на двумерный массив. 

### void *ft_free(void *p);

Выполняет free() для указателя и возвращает NULL. Удобно использовать для укорачивания некоторых функций, практического смысла не имеет.

### void *ft_get_file(char *path, size_t *size);