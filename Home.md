# Disl

**Disl** *(발음: "디젤")* — Dalmurii's IR Style Language.

LLVM IR 의 사람-친화 버전. 명시적 제어 흐름, 수동 메모리 관리, 작은 사양.
컴파일러 백엔드, IR 학습/연구, 작은 시스템 도구를 위해 설계되었습니다.

---

## 핵심 특징

| 특징           | 설명                               |
|--------------|----------------------------------|
| **키워드 17개**  | 한 번 학습으로 사양 전체 파악                |
| **SSA 기반**   | block parameter 로 phi 대체         |
| **명시적 메모리**  | load (`:=`), store (`=`), alloca |
| **제네릭**      | monomorphization, 런타임 비용 0       |
| **C FFI**    | `@external("c")` 로 직접 연결         |
| **LLVM 백엔드** | IR 과 구조 1:1 매핑                   |

---

## 간단한 예제

```disl
routine sum(%n: I64) -> I64
    block entry:
        jump loop(0, 0)

    block loop(%i: I64, %acc: I64):
        %done: Bool = sge(%i, %n)
        branch %done ? finish(%acc) : body(%i, %acc)

    block body(%i: I64, %acc: I64):
        %next_acc: I64 = %acc + %i
        %next_i: I64 = %i + 1
        jump loop(%next_i, %next_acc)

    block finish(%result: I64):
        return %result
```

---

## 시작하기

- [소개](소개) — Disl 의 철학과 위치
- [빠른 시작](빠른-시작) — 핵심 문법 한눈에 보기
- [로드맵](로드맵) — v0.1 목표 및 개발 계획