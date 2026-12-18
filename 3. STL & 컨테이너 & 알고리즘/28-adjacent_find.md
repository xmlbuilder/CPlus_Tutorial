## std::adjacent_find

- `std::adjacent_find()`는 인접한 두 요소가 조건을 만족하는 첫 번째 위치를 찾는 STL 알고리즘이다.

```cpp
#include <algorithm>
#include <vector>
#include <iterator>
#include <iostream>
```

### 1. 기본 사용법

- 기본적으로 인접한 두 요소를 `operator==`로 비교한다.

```cpp
std::vector<int> values = {1, 2, 3, 3, 4, 5};

auto it = std::adjacent_find(values.begin(), values.end());

if (it != values.end())
{
    std::cout << *it << std::endl;
    std::cout << std::distance(values.begin(), it) << std::endl;
}
```

- 결과:

```text
3
2
```

```text
Index:  0   1   2   3   4   5
Value:  1   2   3   3   4   5
                ^   ^
                |___|
                match
```

- 비교 조건을 만족하는 두 요소 중 **첫 번째 요소의 iterator**를 반환한다.
- 조건을 만족하는 인접 요소가 없으면 `end()`를 반환한다.

### 2. 사용자 정의 비교 조건 (Lambda)

```cpp
std::vector<int> values = {1, 3, 5, 4, 7};

auto it = std::adjacent_find(
    values.begin(),
    values.end(),
    [](int a, int b)
    {
        return a > b;
    });

if (it != values.end())
{
    std::cout << *it << std::endl;            // 5
    std::cout << *std::next(it) << std::endl; // 4
}
```

- 인접한 두 값 중 앞의 값이 뒤의 값보다 큰 최초 위치를 찾는다.
- 즉, 비감소 정렬 조건이 깨지는 위치를 찾을 수 있다.

### 3. CAD 활용 예제

#### 3.1 인접한 Point3D 중복 검사

Polyline 및 Curve Tessellation 결과에서 연속 중복점이나 길이가 거의 0인 Segment를 검사한다.

```cpp
const double tolerance = 1e-8;

auto it = std::adjacent_find(
    points.begin(),
    points.end(),
    [tolerance](const Point3D& a, const Point3D& b)
    {
        return a.DistanceTo(b) < tolerance;
    });

if (it != points.end())
{
    const auto index = std::distance(points.begin(), it);

    std::cout << "Duplicate point index: "
              << index << std::endl;
}
```

- `points`는 기존 Point3D 컨테이너를 가정한다.
- 인접한 점만 검사하며 전체 점의 중복을 찾는 함수는 아니다.
- 닫힌 Polyline에서 마지막 점과 첫 번째 점이 별도로 저장되어 있지 않다면, 해당 쌍은 별도로 비교해야 한다.

#### 3.2 NURBS Knot Vector 정렬 검사

```cpp
std::vector<double> knots = {0, 0, 0, 2, 1, 3, 3, 3};

auto it = std::adjacent_find(
    knots.begin(),
    knots.end(),
    [](double a, double b)
    {
        return a > b;
    });

if (it != knots.end())
{
    std::cout << "Invalid knot sequence." << std::endl;
}
```

- Knot Vector의 비감소 조건을 위반하는 첫 번째 위치를 찾는다.
- 단, Knot Vector의 유효성 전체를 검증하는 것은 아니다.

### 4. 내부 동작 원리

- 다음은 사용자 정의 비교 조건을 사용하는 버전의 개념적 구현이다.

```cpp
template<typename ForwardIt, typename BinaryPredicate>
ForwardIt adjacent_find(
    ForwardIt first,
    ForwardIt last,
    BinaryPredicate pred)
{
    if (first == last)
        return last;

    ForwardIt next = first;
    ++next;

    while (next != last)
    {
        if (pred(*first, *next))
            return first;

        ++first;
        ++next;
    }

    return last;
}
```

- 시간 복잡도: **O(N)** (최대 N-1회 비교, N >= 1)
- 추가 공간 복잡도: **O(1)** (순차 구현 기준)
- 조건을 만족하면 즉시 종료한다.
- 요소가 0개 또는 1개이면 `end()`를 반환한다.
- 원본 데이터를 변경하지 않는다.
- Forward Iterator 이상을 지원한다.

### 5. 관련 STL 알고리즘

| 함수 | 목적 |
|---|---|
| `std::find` | 특정 값을 찾음 |
| `std::find_if` | 조건을 만족하는 요소를 찾음 |
| `std::adjacent_find` | 조건을 만족하는 인접한 두 요소를 찾음 |
| `std::unique` | 연속 중복 요소를 논리적으로 제거 |
| `std::is_sorted` | 정렬 상태를 검사 |
| `std::is_sorted_until` | 정렬 조건이 깨지는 첫 번째 요소를 찾음 |

> 핵심: 인접한 두 요소를 한 쌍으로 비교하며, 조건이 성립하는 쌍의 첫 번째 iterator를 반환한다.

---

