# FAQ

---

## 왜 unsigned 타입 (`u8`, `u32` 등) 이 없나요?

Disl 은 LLVM IR 모델을 따릅니다 — 정수는 **비트 패턴**이고, signedness 는 연산이 결정합니다.

```disl
; 같은 비트 패턴에 다른 의미 적용
%signed_cmp: Bool = slt(%a, %b)    ; signed 비교
%unsigned_cmp: Bool = ult(%a, %b)  ; unsigned 비교
```

C 의 unsigned 타입은 "부호 없는 정수" 가 아니라 "모듈로 산술 정수" 라는 의미를 가지며, 이는 많은 버그의 원인이 됩니다 (`size_t` 비교 함정 등). Disl 은 type-level
signedness 를 없애고 operation-level signedness 를 명시합니다.

---

## 왜 `for`, `while` 루프가 없나요?

SSA 와 IR 가치를 지키기 위해서입니다. Block parameter 루프가 phi 노드를 직접 표현하며, 상태 전달이 명시적입니다.

```disl
; for (i = 0; i < n; i++) 에 해당
jump loop(0)

block loop(%i: I64):
    %done: Bool = sge(%i, %n)
    branch %done ? exit() : body(%i)
```

`for`/`while` 는 제어 흐름을 숨기고 Disl 의 정체성(IR 감성)을 약화시킵니다. Block parameter 는 처음엔 낯설지만 며칠이면 익숙해지며, 상태 흐름이 항상 visible 합니다.

---

## 왜 `defer` 가 없나요?

`defer` 는 cleanup 을 숨깁니다 — 비용 visibility 위반입니다. Disl 에서는 명시적으로 `free` 를 호출합니다.

```disl
%alloc: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>(%alloc)
%data: Ptr<I32> = alloc<I32>(#alloc, 100)

; ... 사용

free<I32>(#alloc, %data)   ; 명시적 해제
```

리소스 해제가 명시적이라 코드 흐름에서 언제 해제되는지 항상 보입니다.

---

## 왜 block parameter 가 phi node 대신인가요?

LLVM IR 의 phi 노드는 문법이 불편합니다:

```llvm
; LLVM IR phi 문법
%x = phi I32 [ 0, %entry ], [ %x_next, %loop_body ]
```

Block parameter 는 함수 인자처럼 자연스럽습니다:

```disl
block loop(%i: I64, %sum: I64):
    ; %i 와 %sum 이 이 블록의 "입력"
```

의미는 동일하고, 코드 생성 시 phi 로 변환됩니다.

---

## Operator overloading 이 없는 이유는?

함수 호출 비용을 숨기기 때문입니다. `%a + %b` 는 언제나 primitive 덧셈 — 숨겨진 메서드 호출이 없습니다. 복잡한 타입의 덧셈은 `Vec3.add(%a, %b)` 처럼 명시합니다.

---

## 상속/가상 dispatch 가 없는 이유는?

비용이 hidden 되기 때문입니다. 가상 dispatch 가 필요한 경우 수동 vtable (struct + callable) 로 명시합니다:

```disl
struct Handler
    handle_fn: callable<@callconv("c"), (Ptr, I32), Void>
    state: Ptr
```

이렇게 하면 "이 호출은 함수 포인터를 통한다" 는 것이 코드에 visible 합니다.

---

## C++ mangling 대신 왜 quoted identifier 를 쓰나요?

C++ mangling 은 1980년대 linker 제약 때문에 생긴 역사적 산물입니다. 현대 linker (ELF, Mach-O, COFF) 는 임의 byte sequence symbol 을 지원합니다. LLVM
IR 의 `@"..."` quoted identifier 를 활용하면:

- Demangle 도구 불필요
- Profiler/debugger 출력이 즉시 읽힘
- 컴파일러 구현 단순

```
C++: _ZN4ListIiE4pushEi    (c++filt 없이는 읽기 불가)
Disl: _D.List<I32>.push  (즉시 인식)
```

---

## Concept 과 Rust trait 의 차이는?

|              | Rust trait               | Disl concept            |
|--------------|--------------------------|-------------------------|
| 구현 방법        | `impl Trait for Type` 명시 | 필요한 routine 이 있으면 자동 만족 |
| 동적 dispatch  | `dyn Trait` 로 가능         | 없음 (정적 전용)              |
| vtable       | `dyn` 사용 시 생성            | 없음                      |
| 런타임 overhead | `dyn` 사용 시 있음            | 없음                      |

Disl concept 은 순수 컴파일 타임 도구입니다.

---

## 왜 exception 이 없나요?

Exception 은 제어 흐름을 숨깁니다. Disl 에서는 에러를 반환값으로 처리합니다:

```disl
; Result 패턴 (수동)
struct ParseResult
    ok: Bool
    value: I64
    error: I32

routine parse_int(#s: Ptr<I8>, %len: I64) -> ParseResult
    block entry:
        ; 성공
        return ParseResult { ok = true, value = %n, error = 0 }
        ; 실패
        return ParseResult { ok = false, value = 0, error = -1 }
```

---

## 컴파일러가 아직 없는데 stdlib 는 왜 작성했나요?

언어 설계 검증을 위해서입니다. 실제 알고리즘과 자료구조를 직접 Disl 로 작성해보면서:

- 문법의 ergonomics 확인
- 필요한 기능 발견 (inline terminator 등)
- Block parameter 루프 패턴 정립
- Concept 시스템 설계 검증

컴파일러 구현 전에 언어를 충분히 검증하는 접근입니다.

---

## v0.1 의 가장 큰 제약은?

- **루프 verbosity** — block parameter 루프가 `for`/`while` 보다 3-5줄 더 필요
- **길이 자동 추론 없음** — 문자열 길이 항상 명시
- **단일 스레드** — 멀티스레딩은 v0.5+
- **에러 처리 수동** — exception 없이 반환값으로 처리

이 제약들은 의도적 trade-off — IR 가치를 지키면서 v0.1 범위를 현실적으로 유지하기 위한 선택입니다.
