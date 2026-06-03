# lab_nomer_3
markdown
# Lab3_Algos - Система обработки задач

## remove_by_id(self, task_id) - удаление задачи по идентификатору

Удаляет задачу с указанным ID из очереди. Если задача найдена, она удаляется и метод возвращает `True`. Если задача не найдена, возвращается `False`.

**Параметры:** `task_id` (int) - идентификатор задачи

**Возвращаемое значение:** `bool` - `True` если задача удалена, `False` если не найдена

**Временная сложность:** O(n) - линейный поиск по очереди

### Реализация

```python
def remove_by_id(self, task_id):
    task = self.find_by_id(task_id)
    if task:
        self.queue.remove(task)
        print(f"Задача {task_id} удалена")
        return True
    print(f"Задача {task_id} не найдена")
    return False
Пример
python
queue = TaskQueue()
queue.enqueue("Сдать лабу", "Высокий")    # ID: 1
queue.enqueue("Купить хлеб", "Средний")   # ID: 2
queue.enqueue("Позвонить маме", "Низкий") # ID: 3

queue.remove_by_id(2)
Вывод: Задача 2 удалена


```
Все методы класса TaskQueue
Метод	Описание	Сложность
enqueue(description, priority)	Добавить задачу	O(1)
dequeue()	Удалить первую задачу	O(n)
front()	Посмотреть первую задачу	O(1)
is_empty()	Проверить пустоту	O(1)
size()	Количество задач	O(1)
clear()	Очистить очередь	O(1)
show_all()	Вывести все задачи	O(n)
find_by_id(task_id)	Найти по ID	O(n)
remove_by_id(task_id)	Удалить по ID	O(n)
get_completed()	Число выполненных	O(1)
has_id(task_id)	Проверить наличие ID	O(n)
to_string()	Преобразовать в строку	O(n)
