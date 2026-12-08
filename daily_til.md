# Daily TIL Log


---

### 2026-09-20

## 인덱스 vs 트랜잭션 헷갈리는 거 정리

인덱스는 조회 빠르게 해주는 대신 쓰기 느려짐. 무조건 많이 걸면 좋은 줄 알았는데 아니었음.

- 트랜잭션 ACID에서 I(격리성) 부분이 아직 잘 모르겠음. 격리 수준 4단계 다음에 다시 볼 것
- 정규화는 3NF까지는 이해했는데 BCNF부터 머리 아픔

실무에서 정규화 너무 깊이 하면 조인이 많아져서 오히려 성능 떨어질 수도 있다고 함. 이거 트레이드오프 감이 아직 없음.


---

### 2026-09-20

오늘 좀 피곤해서 짧게만.


---

### 2026-09-20

## 단위 테스트와 모킹, 이것만 지키자

- 테스트 하나에는 검증 하나만 둔다. 이름은 `결제_잔액부족시_예외발생`처럼 조건과 결과를 담는다.
- Given-When-Then 구조로 읽히게 작성한다.
- 모킹은 D


---

### 2026-09-23




---

### 2026-09-22

## CI/CD 파이프라인, 빠르고 믿을 수 있게

- 느린 파이프라인은 결국 우회된다. PR 기준 10분 이내를 목표로 삼고, 의존성 캐시와 잡 병렬화부터 챙기자.
- 단계는 lint → unit → integration 순서로 두어 빠르게 실패하게 만든다.
- 빌드는 한 번만 한다. 같은 아티팩트를 스테이징에서 프로덕션으로 승격하고, 환경별 재빌드는 금지한다.


---

### 2026-09-22

## 네트워크 장애는 구간별로 쪼개서 본다

"API가 느려요"의 원인은 대부분 DNS, TCP, TLS, HTTP 중 한 구간에 있다. 추측


---

### 2026-09-21

## 쉘 스크립트는 "실패 시 멈춤"을 기본값으로

운영 사고의 상당수는 에러를 무시하고 계속 돈 스크립트에서 나온다. 첫 줄 템플릿을 고정하자.

```bash
#!/usr/bin/env bash
set -euo pipefail
tmp=$(mktemp -d)
trap 'rm -rf "$


---

### 2026-09-22




---

### 2026-09-20

## 느린 API, 네트워크는 아래 계층부터 의심하라

원인은 코드보다 계층 어딘가에 있는 경우가 많다. 아래 순서로 좁힌다.

1. **DNS**: 해석 지연이나 오래


---

### 2026-09-19

나중에 다시 볼 예정.


---

### 2026-09-21

## 단위 테스트와 모킹, 이것만 지키자

- 테스트 하나에 검증 하나. 이름은 `결제_잔액부족시_예외발생`처럼 행동 중심으로 짓는다.
- Given-When-Then 구조로 쓰면 리뷰


---

### 2026-09-20




---

### 2026-09-21

오늘은 이 정도만.


---

### 2026-09-20

## DB 실무 메모: 인덱스·트랜잭션·정규화

- **인덱스**: 복합 인덱스는 "등치 조건 → 범위 조건 → 정렬" 순서로 설계한다. 추가 전후로 반드시 EXPLAIN을 확인한다.
- **트랜잭션**: 최대한 짧게 유지한다. 외부 API 호출을 트랜잭션 안에 넣으면 락 대기가 쌓여 장애로 번진다.
- **정규화**: 3NF로 시작하고, 병목이 측정됐을 때만 반정규화한다. 중복 데이터를 두면 동기화 책임도 함께 생긴다.

```sql
EXPLAIN SELECT * FROM orders
WHERE user_id = 1 AND created_at > '2024-01-01'
ORDER BY created_at;
```


---

### 2026-09-23

## 컨텍스트 매니저 직접 만들기: 환경 변수 임시 변경

```python
import os
from collections.abc import Iterator
from contextlib import contextmanager

@contextmanager
def temp_env(**overrides: str) -> Iterator[None]:
    """블록 안에서만 환경 변수를 덮어쓰고, 끝나면 원래 값으로 복원한다."""
    original = {key: os.environ.get(key) for key in overrides}
    os.environ.update(overrides)
    try:
        yield
    finally:
        for key, value in original.items():
            if value is None:
                os.environ.pop(key, None)  # 원래 없던 키는 삭제
            else:
                os.environ[key] = value

with temp_env(APP_ENV="test", DB_URL="sqlite:///:memory:"):
    print(os.environ["APP_ENV"])  # test

print(os.environ.get("APP_ENV"))  # 원래 값 또는 None
```

`__enter__`/`__exit__` 클래스 대신 `@contextmanager`로 설정 → `yield` → 정리 흐름을 한눈에 보이게 했습니다. `try/finally`를 써서 블록 안에서 예외가 나도 환경이 반드시 복원되므로, 테스트끼리 상태가 새는 문제를 막을 수 있습니다.


---

### 2026-09-23

```python
import os
from collections.abc import Iterator
from contextlib import contextmanager


@contextmanager
def temp_env(**overrides: str | None) -> Iterator[None]:
    """블록 안에서만 환경 변수를 덮어쓰고, 끝나면 원래 값으로 복원한다.

    - 값으로 None을 주면 블록 안에서 해당 키를 제거한다.
    - os.environ은 프로세스 전역 상태이므로 스레드 안전하지 않다.
      병렬 테스트 환경에서는 주의해서 사용한다.
    """
    original = {key: os.environ.get(key) for key in overrides}
    try:
        for key, value in overrides.items():
            if value is None:
                os.environ.pop(key, None)
            else:
                os.environ[key] = value
        yield
    finally:
        for key, value in original.items():
            if value is None:
                os.environ.pop(key, None)  # 원래 없던 키는 삭제
            else:
                os.environ[key] = value


if __name__ == "__main__":
    with temp_env(APP_ENV="test", DB_URL="sqlite:///:memory:"):
        print(os.environ["APP_ENV"])  # test

    print(os.environ.get("APP_ENV"))  # 원래 값 또는 None
```

**변경 사항**

1. **덮어쓰기를 `try` 블록 안으로 이동**
   기존 코드는 `os.environ.update()`가 `try` 밖에 있었습니다. 문자열이 아닌 값이 섞여 들어오면 `TypeError`가 납니다. 이때 앞 키들은 이미 바뀐 상태인데 `finally`가 실행되지 않아 환경이 오염된 채로 남습니다. 이제는 적용 도중 실패해도 항상 원복됩니다.

2. **`None` 값으로 키 제거 지원**
   설정 관련 테스트에서는 "이 환경 변수가 없을 때" 동작을 검증하는 경우가 많습니다. `temp_env(DB_URL=None)`처럼 쓸 수 있게 타입 힌트를 `str | None`으로 넓혔습니다. 기존 호출 방식은 그대로 동작합니다.

3. **스레드 안전성 주의사항을 docstring에 명시**
   `os.environ`은 프로세스 전역 상태입니다. 멀티스레드나 병렬 테스트에서 예기치 않게 간섭할 수 있으므로 사용자가 알 수 있게 적었습니다.

4. **예제 코드를 `if __name__ == "__main__":`으로 감쌈**
   모듈을 import할 때 예제가 실행되어 출력이나 부작용이 생기지 않도록 했습니다.


---

### 2026-09-24

오늘 좀 피곤해서 짧게만.


---

### 2026-09-25

오늘 좀 피곤해서 짧게만.


---

### 2026-09-26

## 장애 시 네트워크는 아래층부터 의심하라

"API가 느려요"의 원인은 앱 코드가 아닐 때가 많다. 아래 순서로 좁혀라.

1. **DNS**: TTL이 길면 IP 변경 후에도 옛 서버로 간다. JVM 등 런타임 DNS 캐시도 확인한다.
2. **TCP**: TIME_WAIT가 폭증하면 커넥션 풀을 안 쓰고 있다는 신호다.
3. **TLS**: 인증서 만료와 핸드셰이크 비용을 점검한다.
4. **HTTP**: Keep-Alive, 타임아웃, 상태코드를 확인한다.

```bash
curl -o /dev/null -s -w "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} total:%{time_total}\n" https://api.example.com
```

구간별 시간부터 찍으면 추측으로 버리는 시간이 사라진다.


---

### 2026-09-27

## 쉘 스크립트는 첫 줄부터 방어적으로

운영 스크립트에서 가장 위험한 건 실패를 조용히 넘기는 것이다. 상단에 아래 설정을 기본으로 넣자.

```bash
#!/usr/bin/env bash
set -euo pipefail
TMP=$(mktemp -d)
trap 'rm -rf "$TMP"' EXIT
```

- `-e`: 명령이 실패하면 즉시 중단
- `-u`: 정의되지 않은 변수 사용 시 에러
- `pipefail`: 파이프 중간 단계의 실패도 감지

`-u`는 특히 중요하다. `rm -rf "$DIR"/*`에서 `$DIR`이 비어 있으면 루트 삭제로 이어질 수 있다.

변수는 항상 큰따옴표로 감싸고, 배포 전에는 `shellcheck`로 점검한다. 스크립트가 50줄을 넘기면 Python으로 옮길지 검토할 시점이다.


---

### 2026-09-28

```python
import os
from collections.abc import Iterator, Mapping
from contextlib import contextmanager


def _apply(key: str, value: str | None) -> None:
    """value가 None이면 키를 제거하고, 아니면 설정한다."""
    if value is None:
        os.environ.pop(key, None)
    else:
        os.environ[key] = value


@contextmanager
def temp_env(
    overrides: Mapping[str, str | None] | None = None,
    /,
    **kwargs: str | None,
) -> Iterator[None]:
    """블록 안에서만 환경 변수를 덮어쓰고, 끝나면 원래 값으로 복원한다.

    - 값으로 None을 주면 블록 안에서 해당 키를 제거한다.
    - 식별자로 쓸 수 없는 키(예: "MY-VAR")는 첫 번째 인자에 dict로 전달한다.
    - os.environ은 프로세스 전역 상태이므로 스레드 안전하지 않다.
      병렬 테스트 환경에서는 주의해서 사용한다.
    """
    changes: dict[str, str | None] = {**(overrides or {}), **kwargs}

    # 환경을 건드리기 전에 타입을 검증해서 빠르게 실패시킨다.
    for key, value in changes.items():
        if value is not None and not isinstance(value, str):
            raise TypeError(
                f"환경 변수 {key!r}의 값은 str 또는 None이어야 합니다 "
                f"(받은 타입: {type(value).__name__})"
            )

    original = {key: os.environ.get(key) for key in changes}
    try:
        for key, value in changes.items():
            _apply(key, value)
        yield
    finally:
        for key, value in original.items():
            _apply(key, value)  # 원래 없던 키(None)는 삭제된다


if __name__ == "__main__":
    before = os.environ.get("LOG_LEVEL")

    with temp_env(LOG_LEVEL="DEBUG", APP_ENV="test"):
        assert os.environ["LOG_LEVEL"] == "DEBUG"

    with temp_env({"LOG-FORMAT": "json"}, LOG_LEVEL=None):
        assert "LOG_LEVEL" not in os.environ
        assert os.environ["LOG-FORMAT"] == "json"

    assert os.environ.get("LOG_LEVEL") == before
    assert "LOG-FORMAT" not in os.environ
    print("OK: 환경 변수가 원래 상태로 복원되었습니다.")
```

**변경 사항**

1. **설정/삭제 로직을 `_apply`로 추출**
   적용 단계와 복원 단계에 같은 `if None → pop / else → set` 분기가 중복되어 있었습니다. 헬퍼 함수로 묶어서 두 단계의 동작이 서로 어긋날 여지를 없앴습니다.

2. **값 타입을 사전 검증**
   `LOG_LEVEL=10`처럼 `int`를 넘기면 원래 코드에서는 일부 키만 바뀐 상태에서 `TypeError`가 발생합니다. `finally`에서 복원은 되지만, 환경을 건드리기 전에 명확한 메시지로 실패하는 편이 디버깅하기 쉽습니다.

3. **Mapping 인자 추가 (positional-only, 하위 호환)**
   `**kwargs` 방식으로는 `"MY-VAR"`처럼 파이썬 식별자가 될 수 없는 키를 넘길 수 없습니다. 선택 인자로 dict를 받도록 하되 `/`로 위치 전용으로 지정해서 기존 호출 방식은 그대로 동작합니다.

4. **데모를 `print`에서 `assert`로 변경**
   복원 여부를 눈으로 확인하는 대신 코드로 검증합니다. `None`으로 키를 제거하는 경우와 dict로 키를 넘기는 경우도 함께 보여줍니다. 주제에 맞춰 `LOG_LEVEL` 같은 로깅 관련 변수를 예시로 사용했습니다.

참고로 이 코드는 로깅 기능 자체보다는 **환경 변수 유틸리티**에 가깝습니다. 로깅 설정(`LOG_LEVEL` 등)을 테스트할 때 유용한 보조 도구라서 그 용도에 맞게 다듬었습니다.


---

### 2026-09-29

## 심화 문법 실무 체크포인트

- 데코레이터: `functools.wraps`는 필수다. 없으면 함수 메타데이터가 사라져 디버깅이 꼬인다.
- 제너레이터: 대용량 데이터는 `yield`로 흘려 메모리를 아낀다. 한 번 소비하면 끝이니 재사용할 때 주의.
- 컨텍스트 매니저: 자원 정리는 `with`로 한다. 간단한 건 `@contextmanager`면 충분하다.

```python
@contextmanager
def timer(name):
    t = time.perf_counter()
    try:
        yield
    finally:
        log.info(f"{name}: {time.perf_counter()-t:.3f}s")
```


---

### 2026-09-30

## 파이썬 심화 문법 실무 메모

- **데코레이터**: `functools.wraps`는 필수다. 빠지면 로그와 트레이스에서 원래 함수명이 사라진다. 재시도나 캐싱 같은 횡단 관심사만 담는다.
- **제너레이터**: 대용량 데이터는 리스트 대신 `yield`로 처리한다. 한 번 소비하면 끝나므로 재순회 버그를 주의한다.
- **컨텍스트 매니저**: 자원 정리는 `with`로 처리한다. 간단한 경우 `@contextmanager`로 충분하며, `yield`는 반드시 `try/finally`로 감싼다.

```python
@contextmanager
def timer(name):
    t = time.perf_counter()
    try: yield
    finally: print(name, time.perf_counter() - t)
```


---

### 2026-10-01

## 쉘 스크립트는 첫 줄부터 방어적으로

운영 스크립트 사고는 대부분 "실패했는데 계속 진행"에서 나온다. 템플릿처럼 아래 세 줄로 시작하자.

```bash
#!/usr/bin/env bash
set -euo pipefail
trap 'echo "ERR line $LINENO" >&2' ERR
```

`-e`는 실패 시 중단, `-u`는 미정의 변수 사용 차단, `pipefail`은 파이프 중간의 실패를 잡는다. 단, `grep`처럼 결과 없음이 정상인 명령은 `|| true`로 의도를 명시하자. 변수는 항상 `"$var"`로 감싸고, CI에 shellcheck를 걸어두면 리뷰 시간이 확 준다.


---

### 2026-10-02

오늘은 이 정도만.


---

### 2026-10-03

## DB 실무 메모: 인덱스·트랜잭션·정규화

**인덱스**
- 복합 인덱스는 등치 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에 둔다.
- 추가 전후로 `EXPLAIN`을 실행해 실제로 타는지 확인한다.
- 인덱스는 쓰기 비용을 늘리니 무작정 추가하지 않는다.

```sql
CREATE INDEX idx_orders ON orders(user_id, created_at);
```

**트랜잭션**
- 범위는 최소로 유지한다.
- 트랜잭션 안에서 외부 API를 호출하지 않는다. 락이 길게 잡혀 장애로 번진다.

**정규화**
- 3NF로 시작하고, 병목이 측정됐을 때만 반정규화한다.
- 반정규화하면 중복 데이터를 동기화하는 주체를 반드시 정해둔다.


---

### 2026-10-04

## 디자인 패턴은 문제가 먼저다

패턴 이름부터 정하고 코드를 짜면 대부분 과설계로 끝난다. 실무 원칙은 단순하다.

- 같은 분기가 세 번 반복되면 그때 Strategy를 검토한다.
- Factory는 생성 로직이 복잡하거나 테스트 대역이 필요할 때만 쓴다.
- Singleton은 전역 상태다. DI 컨테이너 스코프로 대체한다.
- 상속보다 조합을 쓴다. 확장 지점은 인터페이스 하나면 충분하다.

리뷰에서 "왜 이 패턴인가?"에 한 문장으로 답하지 못하면 걷어낸다. 패턴은 팀의 공용 어휘일 때 가치가 있다. 추상화 계층을 늘리는 도구가 아니다.


---

### 2026-10-05

복습만 대충 함.


---

### 2026-10-06

## 사용자 입력 데이터 검증 함수

```python
import re
from typing import Any

EMAIL_RE = re.compile(r"[\w.+-]+@[\w-]+\.[\w.-]+")

def validate_user(data: dict[str, Any]) -> list[str]:
    errors: list[str] = []

    name = data.get("name")
    if not isinstance(name, str) or not name.strip():
        errors.append("name: 비어 있지 않은 문자열이어야 합니다")

    age = data.get("age")
    if not isinstance(age, int) or isinstance(age, bool) or not 0 <= age <= 150:
        errors.append("age: 0~150 사이의 정수여야 합니다")

    email = data.get("email")
    if not isinstance(email, str) or not EMAIL_RE.fullmatch(email):
        errors.append("email: 올바른 이메일 형식이 아닙니다")

    return errors


if errors := validate_user({"name": "Kim", "age": 200, "email": "kim@"}):
    print("\n".join(errors))
```

예외를 바로 던지지 않고 에러를 리스트로 모아 반환하므로, 사용자에게 모든 문제를 한 번에 보여줄 수 있습니다. `bool`은 `int`의 하위 타입이기 때문에 `True`가 나이로 통과하지 않도록 따로 막았습니다.


---

### 2026-10-07

## 프로세스·스레드·메모리, 장애 시 체크 포인트

- 프로세스는 격리, 스레드는 공유. 스레드를 늘리면 처리량보다 컨텍스트 스위칭과 락 경합이 먼저 늘어난다. CPU 바운드는 코어 수, I/O 바운드는 그 이상으로 시작해 측정 후 조정.
- RSS가 계속 오르면 누수만 의심하지 말고 힙 단편화와 캐시 정책도 확인.
- VSZ는 예약 크기, RSS가 실사용. 컨테이너에선 cgroup limit 기준으로 판단.

```bash
dmesg -T | grep -i oom
ps -o pid,nlwp,rss,vsz -p <PID>
```


---

### 2026-10-08

## 자료구조 선택 실무 기준

- **해시맵**: 조회가 많으면 기본으로 쓴다. 순서가 필요하면 LinkedHashMap, 범위 검색이 필요하면 TreeMap을 쓴다. 커스텀 키는 equals와 hashCode를 반드시 함께 구현한다.
- **트리**: 직접 구현하기 전에 DB 인덱스나 표준 라이브러리부터 검토한다. 재귀가 깊으면 스택 오버플로가 나므로 명시적 스택으로 바꾼다.
- **그래프**: 의존성, 조직도, 권한 상속은 대부분 그래프 문제다. 순환 감지를 빠뜨려 무한루프가 나는 경우가 흔하다.

```python
if node in visiting: raise CycleError(node)
```


---

### 2026-10-09

## Git 실무 메모: rebase · cherry-pick · hooks

- **rebase**: 개인 브랜치에서만 쓴다. 공유 브랜치에서 하면 동료의 히스토리가 꼬인다. 푸시는 `--force-with-lease`를 써서 남의 커밋을 덮어쓰지 않게 한다.
- **cherry-pick**: 핫픽스를 릴리스 브랜치로 옮길 때 쓴다. `-x`로 원본 해시를 남겨야 나중에 추적할 수 있다.
- **hooks**: 로컬 훅은 우회할 수 있으니 최종 검증은 CI에 맡긴다. 훅에는 빠른 lint/format 정도만 둔다.

```bash
git rebase -i origin/main
git push --force-with-lease
git cherry-pick -x <sha>
```


---

### 2026-10-10

## DB 실무 메모: 인덱스·트랜잭션·정규화

- **인덱스**: 복합 인덱스는 선행 컬럼부터 탄다. 등치 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에 두고 EXPLAIN으로 꼭 확인하자.
```sql
CREATE INDEX idx_order ON orders(user_id, created_at);
```
- **트랜잭션**: 범위는 최대한 짧게 잡는다. 트랜잭션 안에서 외부 API를 호출하면 락을 오래 잡으니 금지. 기본 격리수준이 MySQL은 REPEATABLE READ, PostgreSQL은 READ COMMITTED로 다르다는 점도 알고 쓰자.
- **정규화**: 3NF를 기본으로 한다. 비정규화는 조회 병목이 측정으로 확인됐을 때만 하고, 중복 데이터의 동기화 책임 주체를 명시해 두자.


---

### 2026-10-11

## 환경변수 기반 불변 설정 클래스

```python
import os
from dataclasses import dataclass, fields

@dataclass(frozen=True)
class Settings:
    db_url: str = "sqlite:///local.db"
    debug: bool = False
    max_workers: int = 4
    timeout: float = 5.0

    @classmethod
    def from_env(cls, prefix: str = "APP_") -> "Settings":
        def cast(raw: str, typ: type):
            if typ is bool:
                return raw.strip().lower() in {"1", "true", "yes", "on"}
            return typ(raw)

        overrides = {
            f.name: cast(os.environ[key], f.type)
            for f in fields(cls)
            if (key := f"{prefix}{f.name.upper()}") in os.environ
        }
        return cls(**overrides)

settings = Settings.from_env()  # 예: APP_DEBUG=true APP_MAX_WORKERS=8
```

`frozen=True`로 런타임 중 설정이 바뀌는 사고를 막았습니다. 필드의 타입 힌트를 그대로 형변환에 써서, 기본값과 환경변수 오버라이드를 한곳에서 선언적으로 관리합니다.


---

### 2026-10-12

## CI/CD 파이프라인: 빠르게 실패하고, 쉽게 되돌리기

- **실패는 빨리:** lint → unit test → build → integration 순으로 실행 비용이 낮은 단계부터 배치한다.
- **캐시 키는 lockfile 해시 기준:** 잘못된 캐시는 빌드 시간보다 디버깅 시간을 더 잡아먹는다.
- **빌드는 한 번만:** 같은 이미지를 dev → stg → prod로 승격한다. 환경별 재빌드는 금지한다.
- **롤백 먼저 설계:** 이전 태그로 1분 안에 복귀할 수 있어야 한다.
- **시크릿 관리:** CI 변수나 Vault로 주입하고, 로그 마스킹이 실제로 되는지 확인한다.

```yaml
key: deps-${{ hashFiles('**/package-lock.json') }}
```


---

### 2026-10-13

다음에 더 파봐야지.


---

### 2026-10-14

## 환경변수 기반 불변 설정 클래스

```python
import os
from dataclasses import dataclass, fields


@dataclass(frozen=True, slots=True)
class Settings:
    db_url: str = "sqlite:///local.db"
    debug: bool = False
    max_workers: int = 4
    timeout: float = 5.0

    @classmethod
    def from_env(cls, prefix: str = "APP_") -> "Settings":
        def cast(raw: str, typ: type):
            if typ is bool:
                return raw.lower() in {"1", "true", "yes", "on"}
            return typ(raw)

        overrides = {
            f.name: cast(raw, f.type)
            for f in fields(cls)
            if (raw := os.getenv(f"{prefix}{f.name.upper()}")) is not None
        }
        return cls(**overrides)


settings = Settings.from_env()  # 예: APP_DEBUG=true, APP_MAX_WORKERS=8
```

`frozen=True`를 지정해 런타임 중 설정이 바뀌는 사고를 막았습니다. 필드 타입 힌트를 그대로 형변환에 활용하므로, 설정 항목을 추가할 때 필드 한 줄만 쓰면 됩니다.


---

### 2026-10-15

참고로 주제는 "간단한 캐시 데코레이터"인데, 제공된 코드는 환경 변수 기반 설정 로더입니다. 아래는 주어진 코드를 기준으로 개선한 것입니다.

```python
import os
from dataclasses import dataclass, fields
from typing import Any, get_type_hints

_TRUE_VALUES = frozenset({"1", "true", "yes", "on"})
_FALSE_VALUES = frozenset({"0", "false", "no", "off", ""})


def _cast(raw: str, typ: type, env_key: str) -> Any:
    """환경 변수 문자열을 필드 타입으로 변환한다. 실패 시 어떤 변수인지 명시해 예외를 던진다."""
    value = raw.strip()

    if typ is bool:
        lowered = value.lower()
        if lowered in _TRUE_VALUES:
            return True
        if lowered in _FALSE_VALUES:
            return False
        raise ValueError(f"{env_key}: bool로 해석할 수 없는 값입니다: {raw!r}")

    try:
        return typ(value)
    except (TypeError, ValueError) as e:
        raise ValueError(
            f"{env_key}: {typ.__name__}(으)로 변환할 수 없는 값입니다: {raw!r}"
        ) from e


@dataclass(frozen=True, slots=True)
class Settings:
    db_url: str = "sqlite:///local.db"
    debug: bool = False
    max_workers: int = 4
    timeout: float = 5.0

    @classmethod
    def from_env(cls, prefix: str = "APP_") -> "Settings":
        hints = get_type_hints(cls)
        overrides: dict[str, Any] = {}

        for f in fields(cls):
            env_key = f"{prefix}{f.name.upper()}"
            raw = os.getenv(env_key)
            if raw is not None:
                overrides[f.name] = _cast(raw, hints[f.name], env_key)

        return cls(**overrides)


settings = Settings.from_env()  # 예: APP_DEBUG=true, APP_MAX_WORKERS=8
```

**변경 사항**

1. **`f.type` 대신 `get_type_hints(cls)` 사용**
   `from __future__ import annotations`를 쓰면 `f.type`이 `"bool"` 같은 문자열이 됩니다. 이 경우 `typ is bool` 비교가 실패하고 `typ(raw)` 호출도 깨집니다. `get_type_hints`는 항상 실제 타입을 돌려줍니다.

2. **bool 파싱을 엄격하게 변경**
   기존 코드에서는 `APP_DEBUG=ture` 같은 오타가 조용히 `False`로 처리됐습니다. 이제 허용된 true/false 값만 받고, 그 외에는 예외를 던집니다.

3. **변환 실패 시 에러 메시지 개선**
   기존에는 `invalid literal for int() with base 10: 'abc'`만 나와서 어떤 환경 변수가 문제인지 알기 어려웠습니다. 이제 변수 이름과 원본 값을 포함하고, `from e`로 원래 예외도 보존합니다.

4. **입력값 `strip()` 처리**
   `.env` 파일이나 셸에서 공백이 섞여 들어오는 경우를 흡수합니다.

5. **컴프리헨션을 일반 루프로, `cast`를 모듈 함수로 분리**
   walrus 연산자가 들어간 딕셔너리 컴프리헨션보다 읽기 쉽고, 에러 메시지에 쓸 `env_key`를 자연스럽게 재사용할 수 있습니다. `_cast`는 따로 테스트하기도 쉬워집니다.

**참고 (적용하지 않음)**
모듈 최상단의 `settings = Settings.from_env()`는 import 시점에 실행됩니다. 그래서 테스트에서 환경 변수를 바꿔도 반영되지 않습니다. 필요하다면 `@functools.lru_cache`를 붙인 `get_settings()` 함수로 지연 로딩하고, 테스트에서는 `get_settings.cache_clear()`로 초기화하는 방식을 고려할 수 있습니다. 다만 기존 호출부의 API가 바뀌므로 이번 수정에서는 제외했습니다.


---

### 2026-10-16

## 클린 코드, 실무에서 지키는 3가지

1. **이름이 주석을 대신하게 하라.** `d` 대신 `elapsedDays`처럼 쓴다. 주석에는 '무엇'이 아니라 '왜'만 남긴다.
2. **함수는 한 가지 일만 한다.** 분기가 깊어지면 early return으로 평탄화한다.

```js
if (!user) return;
if (!user.active) return;
process(user);
```

3. **추상화는 세 번째 중복에서 한다.** 섣부른 공통화는 중복보다 비싼 기술 부채가 된다.

원칙보다 중요한 건 팀 합의다. 스타일은 린터와 포매터로 자동화하고, 리뷰에서는 취향이 아니라 가독성과 변경 용이성만 논하자.


---

### 2026-10-17

## Git 실무 메모: rebase · cherry-pick · hooks

- **rebase**는 개인 브랜치에서만 쓴다. 공유 브랜치에서 하면 동료의 히스토리가 깨진다. 강제 푸시가 필요하면 `--force-with-lease`로 덮어쓰기 사고를 막자.
- **cherry-pick**은 핫픽스 이식용이다. `-x`를 붙이면 원본 커밋이 메시지에 남아 추적이 쉽다.
- **hooks**의 pre-commit에는 lint와 포맷만 둔다. 무거운 테스트는 CI로 넘겨 커밋 속도를 지키자.

```bash
git rebase -i origin/main
git cherry-pick -x <sha>
```


---

### 2026-10-18

## 해시맵·트리·그래프 선택 메모

- **해시맵**: O(1)은 평균일 뿐이다. 가변 객체를 키로 쓰면 equals/hashCode가 어긋나 조회가 조용히 실패한다.
- **트리**: 정렬이나 범위 조회가 필요하면 TreeMap을 쓴다. DB 인덱스가 B+트리인 이유도 범위 스캔이다.
- **그래프**: 의존성, 권한 상속, 추천은 결국 그래프다. 운영 코드에서는 재귀 DFS 대신 큐와 visited로 순환과 스택 오버플로를 막는다.

```python
q, seen = deque([s]), {s}
while q:
    for n in g[q.popleft()]:
        if n not in seen:
            seen.add(n); q.append(n)
```


---

### 2026-10-19

## CI/CD 파이프라인, 빠르고 되돌릴 수 있게

- 10분 안에 끝내라. 느려지면 우회가 시작된다. 의존성 캐시와 테스트 병렬화부터 챙기자.
- lint → unit → build → integration 순으로, 비용이 낮은 단계를 앞에 둔다.
- 아티팩트는 한 번만 빌드하고, 같은 이미지를 환경별로 승격한다.
- 롤백을 먼저 설계하라. 이전 태그로 한 번에 복구되지 않으면 미완성이다.

```yaml
image: app:${GIT_SHA}  # latest 금지
```

- 시크릿은 Vault에 두고, 로그 마스킹이 되는지 꼭 확인하자.


---

### 2026-10-20

간단한 정리만.


---

### 2026-10-21

## 클린 코드, 실무에서 지킬 세 가지

1. **이름이 주석을 대신하게 하라.** `data`, `tmp` 대신 `unpaidInvoices`처럼 의도를 드러내면 리뷰 시간이 확 줄어든다.
2. **함수는 한 가지 일만 하게 하라.** 분기가 깊어지면 early return으로 펴라.

```js
if (!user) return;
if (!user.isActive) return;
process(user);
```

3. **원칙보다 팀 컨벤션이 우선이다.** 혼자만 깨끗한 코드는 팀에겐 낯선 코드다.

**팁:** 리팩터링과 기능 변경은 커밋을 분리하라. 리뷰어가 의도를 바로 읽을 수 있다.


---

### 2026-10-22

## 환경 변수 기반 불변 설정 클래스

```python
import os
from dataclasses import dataclass, fields

@dataclass(frozen=True, slots=True)
class Settings:
    app_name: str = "my-service"
    debug: bool = False
    port: int = 8000
    db_url: str = "sqlite:///local.db"

    @classmethod
    def from_env(cls, prefix: str = "APP_") -> "Settings":
        def cast(raw: str, typ: type):
            if typ is bool:
                return raw.strip().lower() in {"1", "true", "yes", "on"}
            return typ(raw)

        overrides = {
            f.name: cast(raw, f.type)
            for f in fields(cls)
            if (raw := os.getenv(f"{prefix}{f.name.upper()}")) is not None
        }
        return cls(**overrides)

settings = Settings.from_env()  # 예: APP_PORT=9000, APP_DEBUG=true
```

기본값은 코드에 두고, 환경 변수가 있을 때만 그 값으로 덮어써서 배포 환경마다 설정을 바꿀 수 있게 했습니다. `frozen=True`로 실행 중 설정이 실수로 바뀌는 것을 막고, 타입 힌트를 기준으로 문자열을 `int`·`bool`로 변환합니다.


---

### 2026-10-27

복습만 대충 함.


---

### 2026-10-29

메모만 남김.


---

### 2026-10-30

오늘은 이 정도만.


---

### 2026-11-02

메모만 남김.


---

### 2026-11-04

메모만 남김.


---

### 2026-11-07

오늘은 이 정도만.


---

### 2026-11-12

오늘은 이 정도만.


---

### 2026-11-14

메모만 남김.


---

### 2026-11-21

간단한 정리만.


---

### 2026-11-22

오늘은 이 정도만.


---

### 2026-11-25

메모만 남김.


---

### 2026-11-26

복습만 대충 함.


---

### 2026-12-01

나중에 다시 볼 예정.


---

### 2026-12-05

간단한 정리만.


---

### 2026-12-08

간단한 정리만.
