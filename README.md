# Z1
Задание 1
def bubble_sort(arr: list) -> list:
    """Сортировка пузырьком (возвращает новый отсортированный список)."""
    a = arr.copy()
    n = len(a)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True
        if not swapped:
            break
    return a


def merge_sort(arr: list) -> list:
    """Сортировка слиянием (возвращает новый отсортированный список)."""
    if len(arr) <= 1:
        return arr.copy()

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return _merge(left, right)


def _merge(left: list, right: list) -> list:
    merged = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1

    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged


def quick_sort(arr: list) -> list:
    """Быстрая сортировка (возвращает новый отсортированный список)."""
    if len(arr) <= 1:
        return arr.copy()

    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]

    return quick_sort(left) + middle + quick_sort(right)


if __name__ == "__main__":
    sample = [64, 34, 25, 12, 22, 11, 90, 25]

    print("Исходный массив:", sample)
    print("Bubble sort:   ", bubble_sort(sample))
    print("Merge sort:    ", merge_sort(sample))
    print("Quick sort:    ", quick_sort(sample))
