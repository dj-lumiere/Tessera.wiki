# 알고리즘과 Concept

---

## Concept 이란?

Concept 은 **컴파일 타임 계약** — 타입이 갖춰야 할 routine 집합을 정의합니다.

- Runtime interface 아님 — vtable, boxing 없음
- Structural (구조적) — 필요한 routine 이 있으면 자동 만족
- `impl` 블록 없음 — opt-in 불필요
- 컴파일 타임에 검사, runtime overhead 없음

```disl
concept 이름<T, Ops>
    routine Ops.required_method(...) -> ...
```

---

## 정의된 Concept 목록

### `Equal<T, Ops>`

동등 비교.

```disl
concept Equal<T, Ops>
    routine Ops.equal(%a: T, %b: T) -> bool
```

### `Compare<T, Ops>`

세-방향 비교 — BTreeMap, BTreeSet, BTreeList 에 사용.

```disl
concept Compare<T, Ops>
    routine Ops.compare(%a: T, %b: T) -> i32
    ; 반환값: 음수 = a < b, 0 = a == b, 양수 = a > b
```

### `Hash<T, Ops>`

해시값 계산.

```disl
concept Hash<T, Ops>
    routine Ops.hash(%val: T) -> i64
```

### `HashEqual<T, Ops>`

해시 + 동등 비교 — HashMap, HashSet 에 사용.

```disl
concept HashEqual<T, Ops>
    routine Ops.hash(%val: T) -> i64
    routine Ops.equal(%a: T, %b: T) -> bool
```

### `Priority<T, Ops>`

우선순위 비교 — PriorityQueue 에 사용.

```disl
concept Priority<T, Ops>
    routine Ops.higher_priority(%a: T, %b: T) -> bool
    ; true = a 가 b 보다 우선순위 높음
```

### `Iterator<T, Iter>`

순회 — 모든 컬렉션의 iterator 가 만족.

```disl
concept Iterator<T, Iter>
    routine Iter.next(#iter: ptr<Iter>) -> Option<T>
```

### `Monoid<T, Ops>`

결합 법칙 + 항등원 (세그먼트 트리 등에 사용).

```disl
concept Monoid<T, Ops>
    routine Ops.combine(%a: T, %b: T) -> T
    routine Ops.identity() -> T
```

### `Group<T, Ops>`

Monoid + 역원.

```disl
concept Group<T, Ops>
    routine Ops.combine(%a: T, %b: T) -> T
    routine Ops.identity() -> T
    routine Ops.inverse(%a: T) -> T
```

### `LazySegmentOps<T, L, Ops>`

Lazy propagation 세그먼트 트리용 — 가장 복잡한 concept.

```disl
concept LazySegmentOps<T, L, Ops>
    routine Ops.combine(%left: T, %right: T) -> T
    routine Ops.apply(%value: T, %lazy: L, %length: i64) -> T
    routine Ops.compose(%newer: L, %older: L) -> L
    routine Ops.identity_value() -> T
    routine Ops.identity_lazy() -> L
    routine Ops.is_identity_lazy(%lazy: L) -> bool
```

---

## Ops 타입 구현 예제

### 정수 비교 (I32Cmp)

```disl
struct I32Cmp

routine I32Cmp.compare(%a: i32, %b: i32) -> i32
    block entry:
        %lt: bool = slt(%a, %b)
        %gt: bool = sgt(%a, %b)
        %result: i32 = %lt ? -1 : (%gt ? 1 : 0)
        return %result

; Compare<i32, I32Cmp> 자동 만족
```

### 정수 해시 (I32Hash)

```disl
struct I32Hash

routine I32Hash.hash(%val: i32) -> i64
    block entry:
        %wide: i64 = sext<i32, i64>(%val)
        %mixed: i64 = %wide ^ lshr(%wide, 33)
        return %mixed

routine I32Hash.equal(%a: i32, %b: i32) -> bool
    block entry:
        return %a == %b

; HashEqual<i32, I32Hash> 자동 만족
```

### Sum Monoid

```disl
struct SumOps

routine SumOps.combine(%a: i64, %b: i64) -> i64
    block entry:
        return %a + %b

routine SumOps.identity() -> i64
    block entry:
        return 0

; Monoid<i64, SumOps> 자동 만족
```

---

## Concept 사용

```disl
; generic 알고리즘에 concept 제약
routine binary_search<T, Ops>(
    #arr: ptr<T>,
    %len: i64,
    %target: T
) -> i64
    require Compare<T, Ops>
    block entry:
        jump loop(0, %len)

    block loop(%lo: i64, %hi: i64):
        %done: bool = sge(%lo, %hi)
        branch %done ? not_found() : check(%lo, %hi)

    block check(%lo: i64, %hi: i64):
        %mid: i64 = %lo + sdiv(%hi - %lo, 2)
        %v: T := #arr[%mid]
        %cmp: i32 = Ops.compare(%v, %target)
        select:
            %cmp == 0 -> found(%mid)
            slt(%cmp, 0) -> go_right(%mid, %hi)
            _ -> loop(%lo, %mid)

    ; ...
```

---

## 컬렉션별 필요 Concept

| 컬렉션 | 필요 Concept |
|---|---|
| `HashMap<K, V, Ops>` | `HashEqual<K, Ops>` |
| `HashSet<K, Ops>` | `HashEqual<K, Ops>` |
| `BTreeMap<K, V, Ops>` | `Compare<K, Ops>` |
| `BTreeSet<K, Ops>` | `Compare<K, Ops>` |
| `BTreeList<T>` | 없음 (인덱스 기반) |
| `PriorityQueue<T, Ops>` | `Priority<T, Ops>` |
