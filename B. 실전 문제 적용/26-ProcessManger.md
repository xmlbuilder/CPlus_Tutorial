## 📘 ProcessManager 사용 및 구현 가이드

- `ProcessManager`는 솔버나 형상 연산 도구 같은 외부 실행 파일을 관리하는 C++ 클래스입니다.
-  실행 파일에 인자와 작업 디렉터리를 지정하고, 실행 중 stdout과 stderr를 줄 단위로 받을 수 있습니다.
- 호출자는 프로세스 ID와 종료 코드를 조회하고, 완료를 기다리거나 강제 종료를 요청할 수 있습니다.
- 구현은 Boost.Process V1과 Boost.Asio를 사용함.

### 📌 1. 기본 사용 예제

- 다음 예제는 프로젝트의 FacetBoolean 테스트와 같은 방식으로 외부 프로그램을 호출합니다.
- 두 상대 경로는 런처를 실행한 디렉터리에서 해석되므로, 다른 위치에서 실행할 때는 그 위치에 맞는 경로나 절대 경로를 전달합니다.

```cpp
#include "process_manager.h"

#include <chrono>
#include <exception>
#include <iostream>

int RunFacetBoolean()
{
    using namespace std::chrono_literals;

    try
    {
        ProcessManager process;

        process.SetOutputCallback([](const std::string& line, bool isError)
        {
            auto& stream = isError ? std::cerr : std::cout;
            stream << line << '\n';
        });

        process.Start(
            "../data/FacetBoolean/FacetBoolean.exe",
            {"Union", "cube.off", "cube_1.off", "union.off"},
            "../data/off");

        if (!process.WaitFor(30min))
        {
            std::cerr << "FacetBoolean 실행 제한 시간이 지났습니다.\n";
            process.Terminate();
            return 1;
        }

        return process.GetExitCode().value();
    }
    catch (const std::exception& error)
    {
        std::cerr << error.what() << '\n';
        return 1;
    }
}
```

- `cube.off`, `cube_1.off`, `union.off`는 자식 프로그램에 그대로 전달됩니다.
- 자식이 일반 상대 파일 경로로 열면 작업 디렉터리인 `../data/off` 아래에서 찾습니다.
- `30min`은 `WaitFor()` 호출 시점부터 계산하는 대기 시간입니다. 시간이 지나면 `false`가 반환되고, 예제에서 이어서 호출하는 `Terminate()`가 강제 종료와 정리를 수행합니다.

### 📌 2. 공개 API

- 현재 헤더에서 조회, 콜백 설정, 시작, 대기, 종료 멤버 함수는 모두 `const`입니다. 객체의 복사와 이동 연산은 삭제되어 있습니다.

| API | 동작 |
|---|---|
| `SetOutputCallback(OutputCallback)` | 다음 `Start()`부터 사용할 출력 콜백을 등록합니다. 빈 함수 객체로 등록을 해제합니다. |
| `SetProgressCallback(ProgressCallback)` | 다음 `Start()`부터 사용할 주기적 실행 알림을 등록합니다. 빈 함수 객체로 등록을 해제합니다. |
| `Start(exe, args = {}, workingDir = {})` | 경로와 인자를 검사하고 프로세스를 생성한 뒤 백그라운드 작업을 시작합니다. 이전 실행이 정리 중이면 `std::logic_error`가 발생합니다. |
| `IsRunning()` | 관리 중인 실행에 종료 코드가 아직 기록되지 않았고 작업이 완료되지 않았으면 `true`입니다. 백그라운드에서 마지막으로 확인한 상태를 사용합니다. |
| `GetProcessId()` | 마지막으로 시작에 성공한 실행의 PID를 반환합니다. 실행 이력이 없으면 `std::nullopt`입니다. PID는 실행이 끝난 뒤에도 조회됩니다. |
| `GetExitCode()` | 종료 확인 후 저장된 `std::optional<int>`를 반환합니다. 종료 전 또는 종료 상태를 얻지 못한 경우에는 `std::nullopt`입니다. |
| `Wait()` | 현재 실행의 종료 확인과 출력 처리가 완료될 때까지 기다립니다. 실행 이력이 없으면 즉시 반환합니다. |
| `WaitFor(std::chrono::milliseconds)` | 완료 시 `true`, 제한 시간 만료 시 `false`를 반환합니다. 실행 이력이 없으면 `true`입니다. 완료된 실행에 저장된 예외가 있으면 반환 전에 다시 던집니다. |
| `Terminate()` | 직접 실행한 프로세스가 아직 종료되지 않았으면 강제 종료를 요청하고, 해당 실행의 정리가 완료될 때까지 기다립니다. 이미 종료를 확인했다면 남은 정리를 기다립니다. 실행 이력이 없으면 즉시 반환합니다. |

#### 📌 경로와 인자

- `exe`와 `workingDir`의 상대 경로는 각각 부모 프로세스의 현재 작업 디렉터리에서 절대 경로로 변환됩니다.
- 실행 파일은 경로로 지정하며 `PATH` 검색은 수행하지 않습니다.
- `workingDir`를 생략하면 `Start()` 시점의 부모 작업 디렉터리가 사용됩니다.
- 지정한 작업 디렉터리는 시작 전에 존재 여부와 디렉터리 여부가 검사됩니다.
- `args`는 UTF-8 문자열 벡터입니다. 인자 하나를 원소 하나로 전달합니다.
- Windows에서는 인자를 UTF-16으로 변환하고, 공백·빈 인자·따옴표·역슬래시를 MSVC CRT의 인자 파싱 규칙에 맞춰 인코딩합니다. 
- 자체 명령줄 파서를 쓰는 실행 파일은 그 파서의 규칙을 따릅니다. POSIX에서는 벡터를 Boost.Process의 `bp::args`에 전달합니다.
- 표준 입력은 null 장치에 연결됩니다. stdin으로 데이터를 입력받는 대화형 프로그램에는 이 API만으로 입력을 전달할 수 없습니다.

### 📌 3. 시작부터 완료까지

- 1. **생성** — `Start()`는 인자를 검증하고, 등록된 콜백을 이번 실행에 복사합니다. 
    - Boost.Process가 자식 프로세스와 두 출력 파이프를 연결한 뒤 백그라운드 스레드가 시작됩니다.
    - 실행 파일 생성에 실패하면 호출한 스레드에서 즉시 예외를 받습니다.
- 2. **실행 중** — 백그라운드 스레드의 Asio 이벤트 루프가 stdout과 stderr의 비동기 읽기 및 종료 확인 타이머를 처리합니다.
    - 종료 확인 타이머는 약 25ms 간격으로 다시 예약됩니다.
- 3. **프로세스 종료 확인** — 자식 종료가 확인되면 `child.wait()`를 호출하고 종료 코드를 저장합니다. 
    - 이 시점부터 `IsRunning()`은 `false`가 될 수 있으며, 남은 출력 콜백은 계속 실행될 수 있습니다.
- 4. **출력 정리** — 두 파이프가 EOF에 도달하면 완료 상태를 게시합니다. 
    - 종료 확인 후 약 1초가 지나도 파이프가 열려 있으면 파이프를 닫고 시간 초과 오류를 기록합니다. 
    - 자식이 실행한 다른 프로그램이 쓰기 핸들을 계속 보유할 때 이런 상황이 생길 수 있습니다.
- 5. **다음 실행** — 출력 처리를 포함해 이전 실행이 완료된 뒤 같은 객체로 다시 `Start()`할 수 있습니다. 
    - 성공한 새 실행이 조회 대상이 됩니다. 새 실행의 시작이 실패하면 이전 실행 정보가 유지될 수 있으므로, 시작 실패는 `Start()`의 예외로 판단합니다.

- `Wait()`와 `WaitFor()`는 완료 조건을 기다립니다.
- 작업 스레드의 `join()`은 다음 `Start()` 또는 소멸자에서 수행합니다.
- 소멸자는 활성 프로세스의 종료를 요청한 뒤 작업 스레드를 합류시키므로 시간이 걸릴 수 있습니다.

### 📌 4. 출력과 진행 콜백

#### 🔹 출력 콜백

- `OutputCallback`의 서명은 `void(const std::string& line, bool isError)`입니다. \
- `isError == true`이면 stderr입니다. stderr는 도구가 경고나 진단에도 사용할 수 있으므로, 실행 성공 여부는 도구의 종료 코드 규약에 따라 판단합니다.

- 두 스트림은 각각 8 KiB 버퍼로 읽고, 버퍼 경계를 넘어 이어지는 줄도 조립합니다.
- LF로 줄을 분리하고 끝에 붙은 CR은 제거합니다.
- 일반 EOF에서는 개행으로 끝나지 않은 마지막 줄도 전달합니다.
- 스트림별 줄 순서는 유지되며, stdout과 stderr 사이의 전체 출력 순서는 보장되지 않습니다.
- 출력은 자식이 파이프로 실제로 내보낸 바이트입니다.
- 예를 들어 솔버가 stdout을 내부 버퍼에 보관하거나 개행 없이 상태를 갱신하면 콜백이 늦게 올 수 있습니다.
- 출력 콜백을 등록한 상태에서 한 줄이 1 MiB를 넘으면 `std::length_error`로 처리하며, 작업 예외 경로에서 자식의 강제 종료와 정리를 시도합니다.
-  출력 콜백을 등록하지 않으면 양쪽 파이프를 계속 읽되 줄을 조립하지 않습니다.

#### 🔹 진행 콜백

- `ProgressCallback`의 서명은 `void()`입니다. 자식의 실행이 확인되는 동안 약 100ms 간격으로 호출됩니다.
- 이 알림은 계산 진행률을 나타내는 값이 없으므로, 퍼센트나 단계 표시가 필요하면 솔버가 출력하는 진행 메시지를 해석합니다.

#### 🔹 스레드와 객체 수명

- 한 실행의 출력 콜백과 진행 콜백은 같은 백그라운드 스레드에서 순차 호출됩니다.
    - 오래 걸리는 콜백은 양쪽 파이프 읽기와 종료 확인도 함께 지연시킵니다.
- GUI를 갱신할 때는 줄을 복사한 뒤 GUI 스레드에 전달합니다.
    - Qt에서는 queued signal을 사용할 수 있습니다. `line`의 참조는 콜백이 반환할 때까지만 유효합니다.
- 같은 객체의 콜백 안에서 `Start()`, `Wait()`, `WaitFor()`, `Terminate()`를 호출하면 `std::logic_error`가 발생합니다.
    - 콜백에서 객체 자체를 파괴하면 `std::terminate()`가 호출됩니다.
- 메서드에서 조회한 PID와 종료 코드의 대상은 마지막으로 시작에 성공한 실행입니다.
    - 별도 스레드가 새 실행을 시작할 수 있다면, 여러 조회를 한 실행에 묶어 해석할 수 있도록 호출 측에서 재시작 시점을 조율합니다.
    -  객체 파괴도 다른 스레드의 호출이 끝난 후 수행합니다.

### 📌 5. 종료와 실패 처리

| 상황 | 호출자에게 보이는 결과 |
|---|---|
| 빈 실행 파일 경로, 경로 또는 인자에 NUL 포함 | `Start()`에서 `std::invalid_argument` |
| 잘못된 작업 디렉터리 | `Start()`에서 `std::filesystem::filesystem_error` |
| 실행 파일 생성 실패 | `Start()`에서 Boost.Process 또는 시스템 예외 |
| 자식이 0 이외의 코드로 종료 | 정상적으로 완료를 기다린 뒤 `GetExitCode()`로 코드 확인 |
| 호출자의 대기 시간 만료 | `WaitFor()`가 `false` 반환 |
| 종료 후 출력 파이프 대기 시간 만료 | 완료를 기다린 호출에서 `std::errc::timed_out`에 해당하는 예외 재전달 |
| 출력 읽기 오류 | 해당 스트림을 닫고 오류를 기록하며, 완료를 기다린 호출에서 예외 재전달 |
| 출력 또는 진행 콜백에서 예외 발생 | 해당 콜백 종류를 현재 실행에서 비활성화합니다. 작업은 계속 처리하고, 완료를 기다린 호출에서 예외를 다시 던집니다. |

- 여러 오류가 생기면 실행 중 처음 기록한 예외가 전달됩니다.
- 자식의 종료 코드가 확보되었다면 대기 함수에서 예외를 받은 뒤에도 `GetExitCode()`로 확인할 수 있습니다.
- 강제 종료 요청 자체가 실패하면 `Terminate()`는 해당 시스템 오류를 바로 던질 수 있습니다.
- 강제 종료는 Windows에서 `TerminateProcess`, POSIX에서 `SIGKILL`을 사용합니다.
    - 적용 범위는 직접 실행한 프로세스 한 개입니다.
    - 자식이 시작한 하위 프로세스는 계속 실행될 수 있고, 강제 종료된 도구의 출력 파일에는 부분 결과가 남을 수 있습니다.
    - 종료 코드도 플랫폼별 의미가 다릅니다. 사용자가 취소한 경우를 별도로 표시하려면 호출 측에서 취소 요청 여부를 기록합니다.

### 📌 6. 구현 구조와 유지보수

| 구성 | 책임 |
|---|---|
| `ProcessManager` | Boost 타입을 숨긴 공개 인터페이스 |
| `Impl` | 다음 실행에 쓸 콜백, 현재 실행 객체, 백그라운드 스레드 소유 |
| `Impl::Run` | 자식 핸들, PID, 종료 코드, 완료 상태, 예외, 비동기 I/O 소유 |
| `Run::Stream` | stdout 또는 stderr 파이프와 읽기 버퍼, 조립 중인 줄 보관 |
| `Run::Poll()` | 자식의 종료 확인, 진행 알림, 종료 후 파이프 대기 시간 관리 |
| `Run::Await()` | 조건 변수로 완료 대기, 저장된 예외 재전달 |

- 공개 헤더는 표준 라이브러리 타입을 사용하며, Boost.Asio와 Boost.Process V1 의존성은 구현 파일에 있습니다.
- Windows에서는 프로세스 핸들의 신호 상태를 확인하고, POSIX에서는 Boost.Process의 `child.running()`으로 상태를 확인합니다.
- 두 경로 모두 종료 상태를 확인한 뒤 종료 코드를 저장합니다.


### 📌 소스
```cpp
#pragma once

#include <chrono>
#include <cstdint>
#include <filesystem>
#include <functional>
#include <memory>
#include <optional>
#include <string>
#include <vector>

class ProcessManager final
{
public:
    using ProcessId = std::uint64_t;

    // isError는 stderr에서 읽은 줄이면 true입니다.
    // line의 참조는 콜백 호출 중에만 유효합니다.
    using OutputCallback = std::function<void(const std::string& line, bool isError)>;
    using ProgressCallback = std::function<void()>;

    ProcessManager();
    ~ProcessManager() noexcept;

    ProcessManager(const ProcessManager&) = delete;
    ProcessManager& operator=(const ProcessManager&) = delete;
    ProcessManager(ProcessManager&&) = delete;
    ProcessManager& operator=(ProcessManager&&) = delete;

    // 콜백 변경은 다음 Start부터 적용됩니다.
    void SetOutputCallback(OutputCallback callback) const;
    void SetProgressCallback(ProgressCallback callback) const;

    // 실행 파일 생성까지 동기적으로 처리하고, 실행 중 출력은
    // 백그라운드에서 읽습니다. args의 문자열은 UTF-8입니다.
    // 상대 경로는 부모 프로세스의 현재 작업 디렉터리를 기준으로 합니다.
    void Start(const std::filesystem::path& exe,
               const std::vector<std::string>& args = {},
               const std::filesystem::path& workingDir = {}) const;

    bool IsRunning() const;
    std::optional<ProcessId> GetProcessId() const;
    std::optional<int> GetExitCode() const;

    // 프로세스 종료와 출력 콜백 처리가 끝날 때까지 대기합니다.
    // 실행 중 발생한 오류나 콜백 예외를 호출 스레드에 다시 전달합니다.
    void Wait() const;

    // 제한 시간 내 완료되면 true를 반환합니다.
    // 시간이 지나면 false를 반환하며 프로세스는 계속 실행됩니다.
    bool WaitFor(std::chrono::milliseconds timeout) const;

    // 직접 실행한 프로세스에 강제 종료를 요청하고 정리까지 대기합니다.
    void Terminate() const;

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};
```

```cpp
#include "process_manager.h"

#include <boost/asio.hpp>
#include <boost/process/v1.hpp>
#include <boost/process/v1/async_pipe.hpp>
#include <boost/system/system_error.hpp>

#include <array>
#include <condition_variable>
#include <exception>
#include <mutex>
#include <stdexcept>
#include <system_error>
#include <thread>
#include <utility>

#ifdef _WIN32
#include <boost/winapi/wait.hpp>
#else
#include <cerrno>
#include <signal.h>
#endif

namespace asio = boost::asio;
namespace bp = boost::process::v1;
namespace fs = std::filesystem;

namespace
{
using Clock = std::chrono::steady_clock;
using namespace std::chrono_literals;

constexpr auto processPollInterval = 25ms;
constexpr auto progressInterval = 100ms;
constexpr auto outputDrainTimeout = 1s;
constexpr std::size_t maxLineBytes = 1024 * 1024;

thread_local const void* callbackOwner = nullptr;

void CheckControlCall(const void* owner)
{
    if (callbackOwner == owner)
        throw std::logic_error("ProcessManager: blocking control call from callback");
}

#ifdef _WIN32

// MSVC CRT의 argv 파싱 규칙에 맞춰 인자 하나를 인코딩합니다.
std::wstring QuoteWindowsArgument(const std::wstring& arg)
{
    std::wstring result(1, L'"');
    std::size_t backslashes = 0;

    for (const wchar_t ch : arg)
    {
        if (ch == L'\\')
        {
            ++backslashes;
            continue;
        }
        result.append(ch == L'"' ? backslashes * 2 + 1 : backslashes, L'\\');
        result.push_back(ch);
        backslashes = 0;
    }
    result.append(backslashes * 2, L'\\');
    result.push_back(L'"');
    return result;
}

bool HasExited(const bp::child& child)
{
    const auto result = WaitForSingleObject(
        child.native_handle(), 0);

    if (result == boost::winapi::WAIT_OBJECT_0_)
        return true;
    if (result == boost::winapi::WAIT_TIMEOUT_)
        return false;

    const auto error = GetLastError();
    throw std::system_error(static_cast<int>(error),
        std::system_category(), "WaitForSingleObject");
}

void RequestTermination(const bp::child& child)
{
    if (HasExited(child))
        return;
    if (TerminateProcess(child.native_handle(), 1))
        return;

    const auto error = GetLastError();
    if (HasExited(child))
        return;

    throw std::system_error(static_cast<int>(error),
        std::system_category(), "TerminateProcess");
}

#else

bool HasExited(bp::child& child)
{
    return !child.running();
}

void RequestTermination(bp::child& child)
{
    if (::kill(child.id(), SIGKILL) == 0)
        return;

    const int error = errno;
    if (error != ESRCH)
        throw std::system_error(error, std::generic_category(), "kill(SIGKILL)");
}

#endif
} // namespace

struct ProcessManager::Impl
{
    struct Run
    {
        struct Stream
        {
            Stream(asio::io_context& io, const bool errorStream)
                : pipe(io), isError(errorStream)
            {
            }

            bp::async_pipe pipe;
            std::array<char, 8192> buffer{};
            std::string line;
            bool isError;
            bool done = false;
        };

        Run(OutputCallback outputCallback, ProgressCallback progressCallback)
            : out(io, false),
              err(io, true),
              timer(io),
              output(std::move(outputCallback)),
              progress(std::move(progressCallback))
        {
        }

        void Launch(const fs::path& exe, const std::vector<std::string>& args,
                    const fs::path& directory)
        {
#ifdef _WIN32
            // bp::cmd는 CreateProcess에 전달할 명령줄입니다.
            // 첫 토큰은 따옴표로 감싼 실행 파일의 절대 경로입니다.
            auto command = QuoteWindowsArgument(exe.native());
            for (const auto& arg : args)
            {
                command.push_back(L' ');
                command += QuoteWindowsArgument(fs::u8path(arg).native());
            }

            child.emplace(bp::cmd = command,
                bp::start_dir = directory.native(),
                bp::std_in < bp::null,
                bp::std_out > out.pipe,
                bp::std_err > err.pipe);
#else
            child.emplace(bp::exe = exe.native(), bp::args = args,
                          bp::start_dir = directory.native(),
                          bp::std_in < bp::null,
                          bp::std_out > out.pipe,
                          bp::std_err > err.pipe);
#endif
            pid = static_cast<ProcessId>(child->id());
        }

        void RememberError(std::exception_ptr error) noexcept
        {
            if (!failure)
                failure = std::move(error);
        }

        void EmitLine(Stream& stream)
        {
            if (!stream.line.empty() && stream.line.back() == '\r')
                stream.line.pop_back();

            if (output)
            {
                try
                {
                    output(stream.line, stream.isError);
                }
                catch (...)
                {
                    RememberError(std::current_exception());
                    output = nullptr;
                }
            }
            stream.line.clear();
        }

        void Consume(Stream& stream, const std::size_t size)
        {
            if (!output)
                return;

            const std::string_view bytes(stream.buffer.data(), size);
            std::size_t begin = 0;
            while (begin < size && output)
            {
                const auto newline = bytes.find('\n', begin);
                const auto end = newline == std::string_view::npos ? size : newline;
                const auto length = end - begin;

                if (length > maxLineBytes - stream.line.size())
                    throw std::length_error("ProcessManager: output line exceeds 1 MiB");

                stream.line.append(bytes.data() + begin, length);
                if (newline == std::string_view::npos)
                    break;

                EmitLine(stream);
                begin = end + 1;
            }
        }

        static void Close(Stream& stream) noexcept
        {
            stream.done = true;
            boost::system::error_code ignored;
            stream.pipe.close(ignored);
        }

        void Read(Stream& stream)
        {
            stream.pipe.async_read_some(
                asio::buffer(stream.buffer),
                [this, &stream](const boost::system::error_code& ec,
                                const std::size_t size)
                {
                    if (stream.done)
                        return;

                    Consume(stream, size);

                    if (!ec)
                    {
                        Read(stream);
                        return;
                    }

                    if (ec == asio::error::eof || ec == asio::error::broken_pipe)
                    {
                        if (!stream.line.empty())
                            EmitLine(stream);
                        Close(stream);
                        return;
                    }

                    RememberError(std::make_exception_ptr(
                        boost::system::system_error(
                            ec, stream.isError ? "read stderr" : "read stdout")));
                    Close(stream);
                });
        }

        void Poll()
        {
            {
                std::lock_guard lock(stateMutex);
                if (!exitCode && HasExited(*child))
                {
                    child->wait();
                    exitCode = child->exit_code();
                    drainDeadline = Clock::now() + outputDrainTimeout;
                }
            }

            const auto now = Clock::now();
            if (drainDeadline)
            {
                if (out.done && err.done)
                    return;

                if (now >= *drainDeadline)
                {
                    Close(out);
                    Close(err);
                    RememberError(std::make_exception_ptr(std::system_error(
                        std::make_error_code(std::errc::timed_out),
                        "ProcessManager: waiting for stdout/stderr EOF")));
                    return;
                }
            }
            else if (progress && now >= nextProgress)
            {
                nextProgress = now + progressInterval;
                try
                {
                    progress();
                }
                catch (...)
                {
                    RememberError(std::current_exception());
                    progress = nullptr;
                }
            }

            timer.expires_after(processPollInterval);
            timer.async_wait([this](const boost::system::error_code& ec)
            {
                if (ec)
                    throw boost::system::system_error(ec, "process poll timer");
                Poll();
            });
        }

        void ForceStop()
        {
            std::lock_guard lock(stateMutex);
            if (!done && !exitCode && !terminationRequested)
            {
                RequestTermination(*child);
                terminationRequested = true;
            }
        }

        // 시작 도중 또는 작업 스레드의 예외 경로에서 호출합니다.
        void CleanupAfterFailure() noexcept
        {
            Close(out);
            Close(err);

            std::lock_guard lock(stateMutex);
            if (!child || exitCode)
                return;

            try
            {
                if (!terminationRequested)
                    RequestTermination(*child);

                child->wait();
                exitCode = child->exit_code();
            }
            catch (...)
            {
                RememberError(std::current_exception());
                child.reset(); // Boost의 자식 핸들 정리도 시도합니다.
            }
        }

        void Execute(const void* owner) noexcept
        {
            callbackOwner = owner;
            try
            {
                Read(out);
                Read(err);
                nextProgress = Clock::now() + progressInterval;
                Poll();
                io.run();
            }
            catch (...)
            {
                RememberError(std::current_exception());
                CleanupAfterFailure();
            }
            callbackOwner = nullptr;

            {
                std::lock_guard lock(stateMutex);
                done = true;
            }
            completed.notify_all();
        }

        bool Await(const std::optional<std::chrono::milliseconds> timeout)
        {
            std::unique_lock lock(stateMutex);
            const auto finished = [this] { return done; };

            if (timeout)
            {
                if (!completed.wait_for(lock, *timeout, finished))
                    return false;
            }
            else
            {
                completed.wait(lock, finished);
            }

            const auto error = failure;
            lock.unlock();

            if (error)
                std::rethrow_exception(error);
            return true;
        }

        asio::io_context io;
        Stream out;
        Stream err;
        asio::steady_timer timer;
        std::optional<bp::child> child;
        OutputCallback output;
        ProgressCallback progress;
        Clock::time_point nextProgress{};
        std::optional<Clock::time_point> drainDeadline;
        ProcessId pid = 0;

        std::mutex stateMutex;
        std::condition_variable completed;
        std::optional<int> exitCode;
        bool terminationRequested = false;
        bool done = false;
        std::exception_ptr failure;
    };

    std::shared_ptr<Run> Current() const
    {
        std::lock_guard lock(mutex);
        return current;
    }

    mutable std::mutex mutex;
    OutputCallback output;
    ProgressCallback progress;
    std::shared_ptr<Run> current;
    std::thread worker;
};

ProcessManager::ProcessManager()
    : impl_(std::make_unique<Impl>())
{
}

ProcessManager::~ProcessManager() noexcept
{
    if (!impl_->worker.joinable())
        return;

    // 콜백 안에서 자기 ProcessManager를 파괴하는 것은 계약 위반입니다.
    if (callbackOwner == impl_.get())
        std::terminate();

    try
    {
        impl_->current->ForceStop();
    }
    catch (...)
    {
        // 종료 요청이 실패하면 작업 스레드가 끝날 때까지 기다립니다.
    }
    impl_->worker.join();
}

void ProcessManager::SetOutputCallback(OutputCallback callback) const
{
    std::lock_guard lock(impl_->mutex);
    impl_->output.swap(callback);
}

void ProcessManager::SetProgressCallback(ProgressCallback callback) const
{
    std::lock_guard lock(impl_->mutex);
    impl_->progress.swap(callback);
}

void ProcessManager::Start(const fs::path& exe,
                           const std::vector<std::string>& args,
                           const fs::path& workingDir) const
{
    CheckControlCall(impl_.get());

    if (exe.empty())
        throw std::invalid_argument("ProcessManager: empty executable path");

    using PathChar = fs::path::value_type;
    if (exe.native().find(PathChar{}) != fs::path::string_type::npos ||
        workingDir.native().find(PathChar{}) != fs::path::string_type::npos)
    {
        throw std::invalid_argument("ProcessManager: path contains NUL");
    }

    for (const auto& arg : args)
    {
        if (arg.find('\0') != std::string::npos)
            throw std::invalid_argument("ProcessManager: argument contains NUL");
    }

    const auto absoluteExe = fs::absolute(exe);
    const auto directory = workingDir.empty()
        ? fs::current_path()
        : fs::absolute(workingDir);

    if (!fs::is_directory(directory))
    {
        throw fs::filesystem_error(
            "ProcessManager: invalid working directory", directory,
            std::make_error_code(std::errc::not_a_directory));
    }

    std::lock_guard lock(impl_->mutex);
    if (impl_->current)
    {
        std::lock_guard stateLock(impl_->current->stateMutex);
        if (!impl_->current->done)
            throw std::logic_error("ProcessManager: previous run is still active");
    }

    if (impl_->worker.joinable())
        impl_->worker.join();

    auto run = std::make_shared<Impl::Run>(impl_->output, impl_->progress);
    run->Launch(absoluteExe, args, directory);

    try
    {
        impl_->worker = std::thread([run, owner = impl_.get()]
        {
            run->Execute(owner);
        });
    }
    catch (...)
    {
        run->CleanupAfterFailure();
        throw;
    }

    impl_->current = std::move(run);
}

bool ProcessManager::IsRunning() const
{
    const auto run = impl_->Current();
    if (!run)
        return false;

    std::lock_guard lock(run->stateMutex);
    return !run->done && !run->exitCode.has_value();
}

std::optional<ProcessManager::ProcessId> ProcessManager::GetProcessId() const
{
    if (const auto run = impl_->Current())
        return run->pid;
    return std::nullopt;
}

std::optional<int> ProcessManager::GetExitCode() const
{
    const auto run = impl_->Current();
    if (!run)
        return std::nullopt;

    std::lock_guard lock(run->stateMutex);
    return run->exitCode;
}

void ProcessManager::Wait() const
{
    CheckControlCall(impl_.get());
    if (const auto run = impl_->Current())
        run->Await(std::nullopt);
}

bool ProcessManager::WaitFor(std::chrono::milliseconds timeout) const
{
    CheckControlCall(impl_.get());
    if (const auto run = impl_->Current())
        return run->Await(timeout);
    return true;
}

void ProcessManager::Terminate() const
{
    CheckControlCall(impl_.get());
    if (const auto run = impl_->Current())
    {
        run->ForceStop();
        run->Await(std::nullopt);
    }
}
```
