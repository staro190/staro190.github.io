# 퀵 정렬

`[6, 3, 5, 2, 4, 1]`에서 마지막 숫자 1을 골랐습니다. 다른 숫자는 모두 1보다 큽니다. 덕분에 1을 어디에 둘지 금방 정할 수 있습니다. 맨 앞입니다.

그런데 남은 일은 얼마나 줄었을까요? 여섯 개 중 다섯 개가 여전히 한쪽에 몰려 있습니다. 퀵 정렬에서는 기준이 되는 숫자, 즉 **피벗** 하나가 다음에 처리할 두 구간의 크기를 결정합니다.

## 두 번째 피벗은 6입니다

1을 맨 앞으로 보낼 때 원래 그 자리에 있던 6이 맨 뒤로 갑니다. 같은 규칙을 다시 적용하면 이번 피벗은 6입니다. 또 한 번 한쪽 구간이 비게 됩니다.

[단계별 실습](https://staro190.github.io/algorithms/sorting/quick/)

세 번째 피벗 4에서는 비로소 양쪽에 숫자가 남습니다. 왼쪽에는 3과 2, 오른쪽에는 5가 놓입니다. 3과 2의 순서는 아직 뒤집혀 있어도 4의 자리는 확정됐습니다.

## 한 번 훑으며 경계 옮기기

아래 코드는 로무토 분할 방식을 씁니다. `boundary` 왼쪽에는 피벗 이하의 수만 모입니다. 숫자를 하나 읽을 때마다 이 구간을 늘릴지 결정하고, 마지막에 피벗을 경계에 놓습니다.

```python
def partition(arr, low, high):
    pivot = arr[high]
    boundary = low
    for i in range(low, high):
        if arr[i] <= pivot:
            arr[boundary], arr[i] = arr[i], arr[boundary]
            boundary += 1
    arr[boundary], arr[high] = arr[high], arr[boundary]
    return boundary


def quick_sort(arr, low, high):
    if low >= high:
        return
    pivot = partition(arr, low, high)
    quick_sort(arr, low, pivot - 1)
    quick_sort(arr, pivot + 1, high)


numbers = [6, 3, 5, 2, 4, 1]
quick_sort(numbers, 0, len(numbers) - 1)
print(numbers)
```

## 이미 정렬된 배열에서 느려지는 이유

길이 $n$인 구간을 한 번 분할하는 데는 $\Theta(n)$ 시간이 듭니다. 매번 절반에 가깝게 나뉘면 재귀 깊이가 $\Theta(\log n)$이므로 전체 시간은 $\Theta(n\log n)$입니다. 서로 다른 값의 모든 입력 순서가 똑같이 나올 때의 평균 시간도 이와 같습니다.

오름차순 배열에서 마지막 값을 고르면 매번 가장 큰 숫자가 피벗이 됩니다. 비교 횟수는 $(n-1)+(n-2)+\cdots+1$이 되어 최악의 경우 $\Theta(n^2)$ 시간이 듭니다.

그래서 저는 피벗을 고르는 규칙과 **같은 값이 많은지**를 함께 확인합니다. 무작위로 피벗을 고르면 정렬된 입력에 대한 쏠림을 줄일 수 있습니다. 하지만 위 코드에 같은 숫자만 넣으면 어느 숫자를 고르든 왼쪽으로 몰립니다. 이때는 피벗과 같은 값을 별도 구간으로 묶는 세 방향 분할을 고려할 수 있습니다.

분할에 쓰는 보조 공간은 $O(1)$입니다. 재귀 호출까지 포함하면 평균 $O(\log n)$, 최악에는 $O(n)$ 공간이 듭니다. 떨어진 두 값을 교환하므로 동점자의 순서도 보장되지 않습니다.
