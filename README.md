# Merge Two Sorted Lists

This project contains a Python implementation of the classic algorithm to merge two sorted linked lists into a single sorted linked list.

## Описание

Данный алгоритм объединяет два отсортированных связанных списка в один отсортированный список. Это часто используется в задачах по обработке данных, алгоритмах сортировки и при решении задач на LeetCode.

## Использование

1. Определите два отсортированных связанных списка.
2. Вызовите функцию `merge_two_sorted_lists(list1, list2)`.
3. Получите новый отсортированный связанный список на выходе.

## Пример

```python
# Пример использования:
list1 = ListNode(1, ListNode(3, ListNode(5)))
list2 = ListNode(2, ListNode(4, ListNode(6)))
merged = merge_two_sorted_lists(list1, list2)
# merged: 1 -> 2 -> 3 -> 4 -> 5 -> 6
```

## Функции
- `merge_two_sorted_lists(list1, list2)`: объединяет два отсортированных списка.
- `ListNode`: класс для представления узла связанного списка.

## Запуск

1. Убедитесь, что установлен Python 3.x.
2. Запустите файл `merge_two_sorted_lists.py`.

```bash
python merge_two_sorted_lists.py
```

## Лицензия

MIT License
