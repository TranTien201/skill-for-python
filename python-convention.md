---
name: python-conventions
description: Pythonic idioms, PEP 8 standards, type hints (Python 3.10+), and best practices for building robust, efficient, and maintainable Python applications. Use this skill when writing new Python code, reviewing or refactoring existing code, designing packages/modules, or when the user asks about Python coding standards, style, conventions, type hints, error handling, concurrency, or project structure.
origin: ECC
---

# Python Coding Conventions

Idiomatic Python conventions and best practices for building robust, efficient, and maintainable applications.

## When to Activate

- Writing new Python code
- Reviewing Python code
- Refactoring existing Python code
- Designing Python packages/modules

## Core Principles

### 1. Readability Counts

Python prioritizes readability. Code should be obvious and easy to understand.

```python
# Good: Clear and readable
def get_active_users(users: list[User]) -> list[User]:
    """Return only active users from the provided list."""
    return [user for user in users if user.is_active]


# Bad: Clever but confusing
def get_active_users(u):
    return [x for x in u if x.a]
```

### 2. Explicit is Better Than Implicit

Avoid magic; be clear about what your code does.

```python
# Good: Explicit configuration
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Bad: Hidden side effects
import some_module
some_module.setup()  # What does this do?
```

### 3. EAFP - Easier to Ask Forgiveness Than Permission

Python prefers exception handling over checking conditions.

```python
# Good: EAFP style
def get_value(dictionary: dict, key: str, default_value: Any = None) -> Any:
    try:
        return dictionary[key]
    except KeyError:
        return default_value

# Bad: LBYL (Look Before You Leap) style
def get_value(dictionary: dict, key: str, default_value: Any = None) -> Any:
    if key in dictionary:
        return dictionary[key]
    else:
        return default_value
```

## Type Hints (Python 3.10+)

> **Quy tắc bắt buộc**: Không dùng `Optional`, `Union`, `List`, `Dict` từ module `typing`.
> Thay thế hoàn toàn bằng cú pháp built-in của Python 3.10+.

### Mapping thay thế

| ❌ Không dùng (typing)       | ✅ Dùng (3.10+)         |
|-----------------------------|------------------------|
| `Optional[str]`             | `str \| None`           |
| `Union[str, int]`           | `str \| int`            |
| `List[str]`                 | `list[str]`             |
| `Dict[str, int]`            | `dict[str, int]`        |
| `Tuple[str, int]`           | `tuple[str, int]`       |
| `Set[str]`                  | `set[str]`              |

### Basic Type Annotations

```python
from typing import Any

def process_user(
    user_id: str,
    data: dict[str, Any],
    active: bool = True
) -> "User | None":
    """Process a user and return the updated User or None."""
    if not active:
        return None
    return User(user_id, data)
```

### Union Types

```python
# Python 3.10+ — dùng | trực tiếp
def parse_id(value: str | int) -> str:
    return str(value)

def find_user(user_id: str) -> "User | None":
    return db.get(user_id)
```

### Type Aliases và TypeVar

```python
from typing import TypeVar, Any

# Type alias cho kiểu phức tạp (Python 3.10+)
type JSON = dict[str, Any] | list[Any] | str | int | float | bool | None

def parse_json(data: str) -> JSON:
    return json.loads(data)

# Generic types
T = TypeVar('T')

def first(items: list[T]) -> T | None:
    """Return the first item or None if list is empty."""
    return items[0] if items else None
```

### Protocol-Based Duck Typing

```python
from typing import Protocol

class Renderable(Protocol):
    def render(self) -> str:
        """Render the object to a string."""

def render_all(items: list[Renderable]) -> str:
    return "\n".join(item.render() for item in items)
```

## Error Handling Patterns

### Specific Exception Handling

```python
# Good: Catch specific exceptions
def load_config(path: str) -> "Config":
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except FileNotFoundError as e:
        raise ConfigError(f"Config file not found: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in config: {path}") from e

# Bad: Bare except
def load_config(path: str) -> "Config":
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except:
        return None  # Silent failure!
```

### Exception Chaining

```python
def process_data(data: str) -> "Result":
    try:
        parsed = json.loads(data)
    except json.JSONDecodeError as e:
        raise ValueError(f"Failed to parse data: {data}") from e
```

### Custom Exception Hierarchy

```python
class AppError(Exception):
    """Base exception for all application errors."""
    pass

class ValidationError(AppError):
    """Raised when input validation fails."""
    pass

class NotFoundError(AppError):
    """Raised when a requested resource is not found."""
    pass

def get_user(user_id: str) -> "User":
    user = db.find_user(user_id)
    if not user:
        raise NotFoundError(f"User not found: {user_id}")
    return user
```

## Context Managers

### Resource Management

```python
# Good: Using context managers
def process_file(path: str) -> str:
    with open(path, 'r') as f:
        return f.read()
```

### Custom Context Managers

```python
from contextlib import contextmanager
from collections.abc import Generator
import time

@contextmanager
def timer(name: str) -> Generator[None, None, None]:
    """Context manager to time a block of code."""
    start = time.perf_counter()
    yield
    elapsed = time.perf_counter() - start
    print(f"{name} took {elapsed:.4f} seconds")

with timer("data processing"):
    process_large_dataset()
```

### Context Manager Classes

```python
class DatabaseTransaction:
    def __init__(self, connection: "Connection") -> None:
        self.connection = connection

    def __enter__(self) -> "DatabaseTransaction":
        self.connection.begin_transaction()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb) -> bool:
        if exc_type is None:
            self.connection.commit()
        else:
            self.connection.rollback()
        return False
```

## Comprehensions and Generators

```python
# List comprehension for simple transformations
names = [user.name for user in users if user.is_active]

# Generator for lazy evaluation (large data)
total = sum(x * x for x in range(1_000_000))

# Generator function
from collections.abc import Iterator

def read_large_file(path: str) -> Iterator[str]:
    with open(path) as f:
        for line in f:
            yield line.strip()
```

## Data Classes and Named Tuples

### Data Classes

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class User:
    id: str
    name: str
    email: str
    created_at: datetime = field(default_factory=datetime.now)
    is_active: bool = True
```

### Data Classes with Validation

```python
@dataclass
class User:
    email: str
    age: int

    def __post_init__(self) -> None:
        if "@" not in self.email:
            raise ValueError(f"Invalid email: {self.email}")
        if not (0 <= self.age <= 150):
            raise ValueError(f"Invalid age: {self.age}")
```

### Named Tuples

```python
from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float

    def distance(self, other: "Point") -> float:
        return ((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5
```

## Decorators

```python
import functools
import time
from collections.abc import Callable
from typing import TypeVar, ParamSpec

P = ParamSpec('P')
R = TypeVar('R')

def timer(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_function() -> None:
    time.sleep(1)
```

## Concurrency Patterns

### Threading for I/O-Bound Tasks

```python
import concurrent.futures

def fetch_url(url: str) -> str:
    import urllib.request
    with urllib.request.urlopen(url) as response:
        return response.read().decode()

def fetch_all_urls(urls: list[str]) -> dict[str, str]:
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
        future_to_url = {executor.submit(fetch_url, url): url for url in urls}
        results: dict[str, str] = {}
        for future in concurrent.futures.as_completed(future_to_url):
            url = future_to_url[future]
            try:
                results[url] = future.result()
            except Exception as e:
                results[url] = f"Error: {e}"
    return results
```

### Async/Await for Concurrent I/O

```python
import asyncio

async def fetch_async(url: str) -> str:
    import aiohttp
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()

async def fetch_all(urls: list[str]) -> dict[str, str]:
    tasks = [fetch_async(url) for url in urls]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return dict(zip(urls, results))
```

## Package Organization

```
myproject/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       │   ├── __init__.py
│       │   └── routes.py
│       ├── models/
│       │   ├── __init__.py
│       │   └── user.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_models.py
├── pyproject.toml
└── README.md
```

### Import Conventions

```python
# Import order: stdlib → third-party → local
import os
import sys
from pathlib import Path

import requests
from fastapi import FastAPI

from mypackage.models import User
from mypackage.utils import format_name
```

## Memory and Performance

```python
# __slots__ for memory efficiency
class Point:
    __slots__ = ('x', 'y')

    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y

# String building: dùng join thay vì +=
result = "".join(str(item) for item in items)
```

## Tooling

Dự án dùng **poetry** làm package manager, với **ruff**, **pylint**, và **mypy** quản lý qua Makefile.

### Commands

```bash
make lint   # Chạy toàn bộ checks: poetry.lock, ruff, pylint, mypy
make fix    # Tự động fix các lỗi ruff có thể fix
```

### Vai trò từng tool

| Tool | Vai trò |
|------|---------|
| `ruff` | Lint nhanh, kiểm tra style, import order, pyupgrade (rule `UP`) |
| `pylint` | Lint sâu hơn, phát hiện logic issues, unused variables |
| `mypy` | Static type checking theo type hints |
| `poetry check --lock` | Đảm bảo `poetry.lock` đồng bộ với `pyproject.toml` |

> **Lưu ý**: Rule `UP` của ruff sẽ tự động cảnh báo khi dùng `Optional`, `List`, `Dict`... từ `typing` — enforce convention Python 3.10+ của project.

## Anti-Patterns to Avoid

```python
# Bad: Mutable default argument
def append_to(item, items=[]):
    items.append(item)
    return items

# Good:
def append_to(item: str, items: list[str] | None = None) -> list[str]:
    if items is None:
        items = []
    items.append(item)
    return items

# Bad: type() comparison
if type(obj) == list: ...

# Good:
if isinstance(obj, list): ...

# Bad: so sánh None bằng ==
if value == None: ...

# Good:
if value is None: ...

# Bad: wildcard import
from os.path import *

# Good:
from os.path import join, exists

# Bad: bare except
try:
    risky_operation()
except:
    pass

# Good:
try:
    risky_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}")

# Bad: dùng typing cũ (sẽ bị ruff UP báo lỗi)
from typing import Optional, List, Dict
def foo(x: Optional[str]) -> List[int]: ...

# Good:
def foo(x: str | None) -> list[int]: ...
```

**Remember**: Python code should be readable, explicit, and follow the principle of least surprise.
