# Лабораторная работа №8
## Программирование цикла. Обработка аргументов командной строки.

Студент: Dina Amiri 
Группа: НКАбд-06-25  
Дата: 2025 г.

---

## Цель работы

Приобретение навыков написания программ с использованием циклов и обработкой аргументов командной строки.

## Теоретическое введение

### Организация стека

Стек — это структура данных, организованная по принципу LIFO («Last In — First Out»). В архитектуре x86 стек реализован на аппаратном уровне.

Основные операции:
- push - добавление элемента в стек
- pop - извлечение элемента из стека

### Инструкция LOOP

Инструкция loop организует циклы с использованием регистра ECX как счетчика:

```asm
mov ecx, N      ; Инициализация счетчика
label:
    ; Тело цикла
    loop label  ; ECX = ECX - 1; if ECX ≠ 0 goto label
Аргументы командной строки
Аргументы передаются через стек в порядке:
 1 Количество аргументов
 2 Имя программы
 3 Аргумент 1
 4 Аргумент 2
 5 ...
Выполнение лабораторной работы
Программа lab8-1.asm - Изучение циклов
Код:
%include 'in_out.asm'

SECTION .data
msg1 db 'Введите N: ',0h

SECTION .bss
N: resb 10

SECTION .text
global _start
_start:
    mov eax,msg1
    call sprint
    mov ecx, N
    mov edx, 10
    call sread
    mov eax,N
    call atoi
    mov [N],eax
    mov ecx,[N]
label:
    mov [N],ecx
    mov eax,[N]
    call iprintLF
    loop label
    call quit
Результат:
Введите N: 5
5
4
3
2
1
Программа lab8-2.asm - Обработка аргументов
Код:
%include 'in_out.asm'

SECTION .text
global _start

_start:
    pop ecx
    pop edx
    sub ecx, 1
next:
    cmp ecx, 0
    jz _end
    pop eax
    call sprintLF
    loop next
_end:
    call quit
Результат:
./lab8-2 аргумент1 аргумент 2 'аргумент 3'
аргумент1
аргумент
2
аргумент 3
Программа lab8-3.asm - Умножение аргументов
Код (модифицированный для умножения)
%include 'in_out.asm'

SECTION .data
msg db "Результат: ",0

SECTION .text
global _start

_start:
    pop ecx
    pop edx
    sub ecx,1
    mov esi, 1    ; Для умножения начинаем с 1
next:
    cmp ecx,0
    jz _end
    pop eax
    call atoi
    imul esi,eax  ; Умножение вместо сложения
    loop next
_end:
    mov eax, msg
    call sprint
    mov eax, esi
    call iprintLF
    call quit
Результат:
./lab8-3 12 13 7 10 5
Результат: 54600
*Проверка: 12 × 13 × 7 × 10 × 5 = 54600*
Самостоятельная работа
Программа main.asm - Сумма функции f(x)=2x+15
Код:
%include 'in_out.asm'

SECTION .data
msg_func db "Функция: f(x)=2x+15",0
msg_res db "Результат: ",0

SECTION .text
global _start

_start:
    pop ecx
    pop edx
    sub ecx, 1
    mov esi, 0
    mov eax, msg_func
    call sprintLF
next:
    cmp ecx, 0
    jz _end
    pop eax
    call atoi
    mov ebx, 2
    imul ebx
    add eax, 15
    add esi, eax
    loop next
_end:
    mov eax, msg_res
    call sprint
    mov eax, esi
    call iprintLF
    call quit
Результат:
./main 1 2 3 4
Функция: f(x)=2x+15
Результат: 80
Проверка вычислений:
 • f(1) = 2×1 + 15 = 17
 • f(2) = 2×2 + 15 = 19
 • f(3) = 2×3 + 15 = 21
 • f(4) = 2×4 + 15 = 23
 • Сумма = 17 + 19 + 21 + 23 = 80
Выводы
В ходе лабораторной работы:
 1 Освоено программирование циклов с инструкцией loop
 2 Изучены операции работы со стеком (push/pop)
 3 Реализована обработка аргументов командной строки
 4 Созданы программы для математических операций над аргументами
 5 Выполнена самостоятельная работа по вычислению суммы значений функции
Цели работы достигнуты в полном объеме.
Исходные коды
lab8-1.asm
%include 'in_out.asm'

SECTION .data
msg1 db 'Введите N: ',0h

SECTION .bss
N: resb 10

SECTION .text
global _start
_start:
    mov eax,msg1
    call sprint
    mov ecx, N
    mov edx, 10
    call sread
    mov eax,N
    call atoi
    mov [N],eax
    mov ecx,[N]
label:
    mov [N],ecx
    mov eax,[N]
    call iprintLF
    loop label
    call quit
lab8-2.asm
%include 'in_out.asm'

SECTION .text
global _start

_start:
    pop ecx
    pop edx
    sub ecx, 1
next:
    cmp ecx, 0
    jz _end
    pop eax
    call sprintLF
    loop next
_end:
    call quit
lab8-3.asm
%include 'in_out.asm'

SECTION .data
msg db "Результат: ",0

SECTION .text
global _start

_start:
    pop ecx
    pop edx
    sub ecx,1
    mov esi, 1
next:
    cmp ecx,0
    jz _end
    pop eax
    call atoi
    imul esi,eax
    loop next
_end:
    mov eax, msg
    call sprint
    mov eax, esi
    call iprintLF
    call quit
main.asm
%include 'in_out.asm'

SECTION .data
msg_func db "Функция: f(x)=2x+15",0
msg_res db "Результат: ",0

SECTION .text
global _start

_start:
    pop ecx
    pop edx
    sub ecx, 1
    mov esi, 0
    mov eax, msg_func
    call sprintLF
next:
    cmp ecx, 0
    jz _end
    pop eax
    call atoi
    mov ebx, 2
    imul ebx
    add eax, 15
    add esi, eax
    loop next
_end:
    mov eax, msg_res
    call sprint
    mov eax, esi
    call iprintLF
    call quit
