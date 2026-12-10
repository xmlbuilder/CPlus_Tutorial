## C++ `inline static` 변수 (C++17)

### 1. 개요

- C++17부터 inline variable이 도입되면서 일반 static 데이터 멤버를 클래스 내부에서 직접 정의하고 초기화할 수 있다.
- 기존처럼 헤더에 선언하고 `.cpp` 파일에 별도로 정의할 필요가 없다.

```cpp
class GeometryConfig
{
public:
    inline static int count = 0;
    inline static double tolerance = 1.0e-6;
    inline static bool enabled = true;
};
```

```cpp
GeometryConfig::count++;
GeometryConfig::tolerance = 1.0e-8;
GeometryConfig::enabled = false;
```

- **`inline static`은 일반 변수에 사용할 수 있으며, `const`나 `constexpr`는 필수 조건이 아니다.**

---

### 2. 기존 static 변수와 비교

#### C++11/14 방식

```cpp
// GeometryConfig.h
#pragma once

class GeometryConfig
{
public:
    static int count;
    static double tolerance;
};
```

```cpp
// GeometryConfig.cpp
#include "GeometryConfig.h"

int GeometryConfig::count = 0;
double GeometryConfig::tolerance = 1.0e-6;
```

- 클래스 내부의 일반 static 멤버 선언은 정의가 아니다.
    - ODR-use되는 변수는 클래스 외부에 정의해야 한다.
    - 정의를 누락하면 MSVC의 LNK2001, LNK2019 등 링크 오류가 발생할 수 있다.
    - 반대로 헤더에 일반적인 비-inline 외부 정의를 작성하면 여러 번역 단위에서 중복 정의 문제가 생길 수 있다.

#### C++17 이후 방식

```cpp
// GeometryConfig.h
#pragma once

class GeometryConfig
{
public:
    inline static int count = 0;
    inline static double tolerance = 1.0e-6;
};
```

- 클래스 내부 선언 자체가 정의이다.
    - 별도의 `.cpp` 정의를 제거한다.
    - 기존 static 멤버와 동일하게 값을 읽고 변경할 수 있다.

```cpp
struct Example
{
    // static int a = 0;       // 컴파일 오류
    inline static int b = 0;  // 정상: 일반 변수
    inline static int c;      // 정상: 0으로 초기화
};
```

- CMake 설정 예시:

```cmake
target_compile_features(MyLibrary PUBLIC cxx_std_17)
```
- MSVC: `/std:c++17` 이상, GCC/Clang: `-std=c++17` 이상.

### 3. static과 inline의 역할

#### static: 객체가 아닌 클래스에 소속

```cpp
struct Mesh
{
    int vertexCount = 0;
    inline static int sharedCount = 0;
};

Mesh a, b;
a.vertexCount = 10;
b.vertexCount = 20;
a.sharedCount = 100;
// b.sharedCount == 100
// Mesh::sharedCount == 100
```

- `vertexCount`: 객체마다 독립적인 값.
- `sharedCount`: 같은 클래스의 객체들이 공유하는 값. 객체 없이도 접근 가능.
- static 데이터 멤버는 각 객체의 저장 공간에 포함되지 않는다. 객체의 생성/소멸과 별도로 수명을 가진다.

- 공유 변수에는 `Mesh::sharedCount`처럼 클래스 이름으로 접근하는 것이 의도를 명확하게 전달한다.

#### inline: 여러 번역 단위에서의 정의 허용

- 번역 단위(translation unit)는 일반적으로 하나의 `.cpp` 파일과 전처리 과정에서 포함된 헤더로 구성된다.

```text
                  Mesh.h
        inline static int count = 0;
                /       \
             a.cpp     b.cpp
                \       /
                 하나의 count
```

- 외부 연결을 갖는 inline 변수는 ODR(One Definition Rule) 조건을 만족하는 여러 번역 단위에서 정의될 수 있고, 프로그램 내에서 동일한 객체 및 주소를 가진다.
    - 헤더를 여러 번 include한다고 매번 새로운 공유 변수가 생기는 것이 아니다.

- `inline`은 접근 속도를 높이는 명령이 아니다.
    - 정의가 번역 단위마다 서로 달라도 된다는 의미도 아니다.

### 4. 초기화 및 사용 예제

#### 4.1 기본 자료형과 STL 객체

```cpp
#include <vector>
#include <string>
#include <map>
#include <mutex>

struct SharedData
{
    inline static int count = 0;
    inline static double scale = 1.0;
    inline static std::vector<int> indices{1, 2, 3};
    inline static std::string name = "Default";
    inline static std::map<int, double> values;
    inline static std::mutex mutex;
};

// 함수 내부에서 사용
// SharedData::indices.push_back(4);
// SharedData::name = "Updated";
// SharedData::values[10] = 3.5;
```

- 사용자 정의 객체도 가능하다. 단, inline static 멤버의 타입은 선언 위치에서 완전한 타입이어야 한다.

```cpp
struct Point3D
{
    double x, y, z;
};

struct Geometry
{
    inline static Point3D origin{0.0, 0.0, 0.0};
};
```

- 자기 자신과 같은 타입의 static 객체는 클래스 내부에서 완전한 타입이 아니므로 다음처럼 클래스 외부에 정의한다.

```cpp
struct Point
{
    double x, y;
    static const Point Origin;
};

inline const Point Point::Origin{0.0, 0.0}; // 헤더에 작성 가능
```

#### 4.2 런타임 초기화

```cpp
inline int ReadDefaultCount()
{
    return 100;
}

struct Config
{
    inline static int count = ReadDefaultCount();
};
```

`constexpr`와 달리 일반 함수 호출 결과로 초기화할 수 있다. 동적 초기화가 필요한 경우 다른 전역 객체와의 초기화 순서를 고려해야 한다.

#### 4.3 클래스 템플릿

```cpp
template <typename T>
struct ObjectCounter
{
    inline static int count = 0;
};
```

- `ObjectCounter<int>::count`와 `ObjectCounter<double>::count`는 별개의 변수이다.
    - 동일한 특수화는 같은 변수를 공유한다(일반적인 외부 연결 클래스 기준).

### 5. 선언 위치에 따른 차이

| 위치 | 선언 | 의미 |
|---|---|---|
| 클래스 내부 | `inline static int count = 0;` | 클래스 공유 변수 |
| 네임스페이스 | `inline int count = 0;` | 일반적인 외부 연결 공유 변수 |
| 네임스페이스 | `static int count = 0;` | 번역 단위별 독립 변수 |
| 네임스페이스 | `inline static int count = 0;` | 내부 연결, 번역 단위별 독립 변수 |
| 함수 내부 | `static int count = 0;` | 호출 간 유지되는 지역 변수 |

```cpp
namespace geometry
{
    inline double tolerance = 1.0e-6; // 여러 cpp에서 공유
    static int localCount = 0;        // cpp마다 별개
}
```

- 함수 내부 지역 변수에는 `inline`을 직접 붙일 수 없다.
    - 함수 지역 static은 최초로 선언문에 도달할 때 필요한 동적 초기화를 수행하며, C++11부터 이 초기화 자체는 스레드 안전하다.
    - 이후 값 변경의 안전성은 별도 문제이다.

### 6. 여러 cpp에서 공유되는지 검증

**Shared.h**

```cpp
#pragma once
struct Shared
{
    inline static int count = 0;
};
```

**a.cpp**

```cpp
#include "Shared.h"

int* GetAddressA() { return &Shared::count; }
void IncreaseA() { ++Shared::count; }
```

**main.cpp**

```cpp
#include "Shared.h"
#include <iostream>

int* GetAddressA();
void IncreaseA();

int main()
{
    Shared::count = 10;
    IncreaseA();
    if (Shared::count != 11 || GetAddressA() != &Shared::count)
        return 1;
    std::cout << "PASS\n";
    return 0;
}
```

- 값 변경 공유 및 주소 동일성을 검증한다. `assert` 대신 조건문을 사용하므로 Release에서도 검증된다.

### 7. 주의사항

#### 7.1 멀티스레드 안전성

- `inline static`은 공유 변수의 정의 방식이지 동기화 기능이 아니다.
    - 여러 스레드가 일반 `int`를 동시 변경하면 데이터 레이스가 발생할 수 있다.

```cpp
#include <atomic>
struct Statistics
{
    inline static std::atomic<int> count{0};
};
// Statistics::count.fetch_add(1);
```

- 복합 객체나 여러 값의 일관성을 유지하려면 `std::mutex` 등의 적절한 동기화가 필요하다.

#### 7.2 동적 초기화 순서

- 다른 전역 객체에 의존하는 초기화는 번역 단위 간 순서를 무조건 가정하지 않는다.
    - 필요 시 함수 지역 static으로 지연 초기화할 수 있다.

```cpp
#include <vector>
struct Cache
{
    static std::vector<int>& Get()
    {
        static std::vector<int> data{1, 2, 3};
        return data;
    }
};
```

#### 7.3 ODR 및 DLL

- 매크로 등으로 동일한 외부 연결 inline 변수의 정의가 번역 단위마다 달라지면 ODR 위반이 발생할 수 있다. 진단이 보장되지 않는다.
- DLL/공유 라이브러리 경계를 넘어 동일한 변수 객체를 공유해야 하는 경우 export/import 및 심볼 가시성 정책을 확인한다.
- 기존 exported static 변수를 무조건 inline으로 바꾸면 ABI 호환성 문제가 발생할 수 있다.
- 헤더 정의가 변경되면 관련 번역 단위를 다시 빌드한다.
- 대형 모델 데이터에 static을 적용할 때는 객체별/모델별 데이터가 의도치 않게 공유되지 않도록 한다.

---

### 8. 부가 설명: const 및 constexpr

#### 8.1 inline static const

- 초기화 후 값을 변경할 수 없는 공유 객체이다. 컴파일 타임 상수일 필요는 없다.

```cpp
#include <string>
struct Info
{
    inline static const std::string Name = "Geometry";
    inline static const double Tolerance = 1.0e-9;
};
```

#### 8.2 inline static constexpr

- 상수 표현식에 사용할 수 있는 정적 데이터 멤버이다. 초기화 값은 constexpr의 요건을 만족해야 하며, 변수는 암시적으로 const이다.

```cpp
struct Constants
{
    inline static constexpr double Pi = 3.14159265358979323846;
    inline static constexpr int Dimension = 3;
};

static_assert(Constants::Dimension == 3);
constexpr double TwoPi = 2.0 * Constants::Pi;
```

- C++17부터 **클래스의 static constexpr 데이터 멤버는 암시적으로 inline**이므로 다음도 동일하다.

```cpp
struct Constants2
{
    static constexpr int Dimension = 3;
};
```

- C++11/14에서는 ODR-use(예: 주소를 취함)가 발생하면 다음과 같은 클래스 외부 정의가 필요했다.

```cpp
// C++11/14: cpp 파일에 작성
constexpr int Constants2::Dimension;
```

- C++17에서는 이 별도 재선언이 불필요하며 deprecated이다. 네임스페이스 범위의 일반 constexpr 변수에는 암시적 inline 규칙이 적용되지 않는다. 공유 상수에는 `inline constexpr`를 사용한다.

```cpp
namespace math
{
    inline constexpr double Pi = 3.14159265358979323846;
}
```

- constexpr는 모든 사용이 컴파일 타임에 이루어진다는 뜻은 아니다.
    - 주소를 취할 수 있으며 실제 저장 공간이 필요할 수 있다.
    - C++17에서 `std::string`을 constexpr 객체로 일반적으로 사용할 수 없으므로 고정 문자열에는 `std::string_view`가 유용하다.

### 9. CAD/FEM 라이브러리 적용 예제

#### 9.1 변경 가능한 공유 설정과 객체별 설정

```cpp
struct MesherOptions
{
    inline static double DefaultTolerance = 1.0e-6;
    static constexpr int DefaultMaxDepth = 10;

    double tolerance = DefaultTolerance;
    int maxDepth = DefaultMaxDepth;
};
```

- `DefaultTolerance`는 런타임에 변경할 수 있는 공통 기본값이다.
    - 변경 후 생성되는 객체에 새 기본값이 적용되며 기존 객체의 `tolerance`는 자동 변경되지 않는다. 실제 허용 오차는 알고리즘의 단위와 스케일에 맞춰 결정한다.

#### 9.2 고정 Connectivity 테이블

```cpp
#include <array>
struct Quad4
{
    static constexpr int NodeCount = 4;
    static constexpr int EdgeCount = 4;
    static constexpr std::array<std::array<int, 2>, EdgeCount> Edges{{
        {{0, 1}}, {{1, 2}}, {{2, 3}}, {{3, 0}}
    }};
};
static_assert(Quad4::Edges[3][1] == 0);
```

- 고정 topology 테이블은 constexpr에 적합하다. 각 요소 객체에 테이블이 반복 저장되지 않는다. 인덱스 순서는 실제 요소 정의 규약에 맞춘다.

#### 9.3 고정 크기 자료 구조 및 클래스 템플릿

```cpp
#include <array>
#include <cstddef>

template <std::size_t N>
struct Vector
{
    static constexpr std::size_t Dimension = N;
    std::array<double, N> values{};
};
static_assert(Vector<3>::Dimension == 3);
```

### 10. 핵심 정리

- C++17 이상, 클래스 내부 선언 기준:

| 선언 | 선언부 초기화 | 변경 가능 | 별도 cpp 정의 |
|---|---|---|---|
| `static int x;` | 불가 | 가능 | ODR-use 시 필요 |
| `static const int x = 1;` | 가능 | 불가 | ODR-use 시 필요 |
| `static const double x;` | 불가 | 불가 | ODR-use 시 필요 |
| `inline static int x = 1;` | 가능 | 가능 | 불필요 |
| `inline static const double x = 1.0;` | 가능 | 불가 | 불필요 |
| `inline static constexpr double x = 1.0;` | 가능 | 불가 | 불필요 |
| `static constexpr double x = 1.0;` | 가능 | 불가 | 불필요 |

```cpp
struct Example
{
    inline static int Count = 0;              // 변경 가능한 공유 변수
    inline static const double Scale = 1.0;   // 읽기 전용 공유 변수
    static constexpr int Dimension = 3;       // 컴파일 타임 상수
};
```

- **기억할 내용:** 일반 static 멤버를 헤더에서 직접 정의하려면 `inline static`, 읽기 전용 공유 객체에는 `inline static const`, 상수 표현식이 필요하면 `static constexpr`를 사용한다.

### 참고 자료

- [C++ working draft: static data members](https://eel.is/c++draft/class.static.data)
- [C++ working draft: inline specifier](https://eel.is/c++draft/dcl.inline)
- [C++ working draft: constexpr specifier](https://eel.is/c++draft/dcl.constexpr)
- [C++ working draft: One-definition rule](https://eel.is/c++draft/basic.def.odr)
- [cppreference: static members](https://en.cppreference.com/w/cpp/language/static)

