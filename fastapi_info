# FastAPI, SQLAlchemy 2.0 & Pydantic v2 — Study & Interview Guide

> Combined from your SQLAlchemy + Pydantic notes and an audit of `D:\fastapi_project`.

---

## Part 1: SQLAlchemy 2.0 (Database & ORM)

### 1. Engine & Session Setup

- **`create_engine` / `create_async_engine`**: Sets up the connection pool between your Python code and the database.
- **`DATABASE_URL`**: Connection string telling SQLAlchemy which driver & database to use (e.g., `postgresql+asyncpg://...` or `sqlite+aiosqlite:///./project.db`).
- **`sessionmaker` / `async_sessionmaker`**: A factory for creating `Session` objects.
- **`Session`**: A temporary workspace for talking to the database (`add()`, `execute()`, `delete()`, `commit()` to save, `rollback()` if something fails).

```python
# Sync example
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

engine = create_engine("sqlite:///./app.db")
SessionLocal = sessionmaker(bind=engine, autocommit=False, autoflush=False)

class Base(DeclarativeBase):
    pass
```

```python
# Async example (used in FastAPI)
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy.orm import DeclarativeBase

engine = create_async_engine("sqlite+aiosqlite:///./project.db")
AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,  # Important in async so accessing fields after commit doesn't trigger lazy I/O
)
```

---

### 2. Column Types & Constraints

```python
from datetime import datetime, date
from decimal import Decimal
from sqlalchemy import (
    String, Integer, Float, Boolean, DateTime, Date,
    Text, Numeric, JSON, ForeignKey
)
from sqlalchemy.orm import Mapped, mapped_column

class ExampleModel(Base):
    __tablename__ = "examples"

    id: Mapped[int] = mapped_column(primary_key=True)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    created_at: Mapped[datetime] = mapped_column(DateTime)
    birthday: Mapped[date] = mapped_column(Date)
    content: Mapped[str] = mapped_column(Text)
    price: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    meta: Mapped[dict] = mapped_column(JSON)
```

**Common column constraints:**
- `primary_key=True`
- `index=True` *(creates DB index to speed up `WHERE` / `ORDER BY` lookups)*
- `unique=True`
- `nullable=False`
- `default=value` *(Python-side default)*
- `server_default="..."` *(DB-side `DEFAULT` in SQL)*

---

### 3. Relationships

#### One-to-Many
```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column, relationship

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))

    products: Mapped[list["Product"]] = relationship(
        back_populates="owner",
        cascade="all, delete-orphan",
    )

class Product(Base):
    __tablename__ = "products"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(255), index=True)

    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    owner: Mapped["User"] = relationship(back_populates="products")
```

#### One-to-One
```python
class Profile(Base):
    __tablename__ = "profiles"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), unique=True)

    user: Mapped["User"] = relationship(back_populates="profile")
```

#### Many-to-Many
```python
from sqlalchemy import Table, Column

product_tags = Table(
    "product_tags",
    Base.metadata,
    Column("product_id", ForeignKey("products.id"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id"), primary_key=True),
)

class Product(Base):
    __tablename__ = "products"
    id: Mapped[int] = mapped_column(primary_key=True)
    tags: Mapped[list["Tag"]] = relationship(secondary=product_tags, back_populates="products")

class Tag(Base):
    __tablename__ = "tags"
    id: Mapped[int] = mapped_column(primary_key=True)
    products: Mapped[list["Product"]] = relationship(secondary=product_tags, back_populates="tags")
```

---

### 4. Loading Strategies, Hybrid Properties, Indexes & Composite Keys

#### `lazy="selectin"` (and `selectinload`) — Preventing the N+1 Query Problem
- By default, `relationship()` uses lazy loading (`lazy="select"`), which fires an extra SQL query when you access `user.products` (and **breaks in `AsyncSession`** with `MissingGreenlet`!).
- Use `lazy="selectin"` on the relationship **or** `.options(selectinload(User.products))` in your query so SQLAlchemy fetches related rows in 1 clean `WHERE id IN (...)` query.

#### Hybrid Properties (Python + SQL Usage)
Allows using the property both on a Python instance AND inside `WHERE` / `ORDER BY` SQL queries:

```python
from sqlalchemy.ext.hybrid import hybrid_property

class Product(Base):
    __tablename__ = "products"
    id: Mapped[int] = mapped_column(primary_key=True)
    price: Mapped[float] = mapped_column()

    @hybrid_property
    def price_with_tax(self):
        return self.price * 1.18
```

#### Composite Primary Keys
When two columns together form the primary key:

```python
class OrderItem(Base):
    __tablename__ = "order_items"

    order_id: Mapped[int] = mapped_column(ForeignKey("orders.id"), primary_key=True)
    product_id: Mapped[int] = mapped_column(ForeignKey("products.id"), primary_key=True)
    quantity: Mapped[int]
```

#### `cascade="all, delete-orphan"`
Deletes child objects automatically when removed from the parent's collection or when the parent is deleted.

---

## Part 2: Pydantic v2 (Validation & Schemas)

### 1. Field Customization (`Field()`)

```python
from decimal import Decimal
from pydantic import BaseModel, Field

class Product(BaseModel):
    name: str = Field(
        min_length=2,
        max_length=100,
        title="Product Name",
        description="Name of the product",
    )
    price: Decimal = Field(
        gt=0,
        max_digits=10,
        decimal_places=2,
    )
```

| Type | Available Constraints |
|---|---|
| `str` | `min_length`, `max_length`, `pattern` |
| `int` | `gt`, `ge`, `lt`, `le` |
| `float` | `gt`, `ge`, `lt`, `le` |
| `Decimal` | `gt`, `ge`, `lt`, `le`, `max_digits`, `decimal_places` |

---

### 2. Field Validators & Model Validators (Pydantic v2)

```python
from pydantic import BaseModel, field_validator, model_validator

class Product(BaseModel):
    name: str
    price: float
    discount_price: float

    @field_validator("name")
    @classmethod
    def name_must_not_be_admin(cls, value: str) -> str:
        if value.lower() == "admin":
            raise ValueError("Invalid product name")
        return value

    @model_validator(mode="after")
    def check_prices(self):
        if self.discount_price > self.price:
            raise ValueError("Discount cannot exceed price")
        return self
```

---

### 3. Computed Fields (Derived Data in Responses)

```python
from pydantic import BaseModel, computed_field

class UserOut(BaseModel):
    first_name: str
    last_name: str

    @computed_field
    @property
    def full_name(self) -> str:
        return f"{self.first_name} {self.last_name}"
```

Output JSON includes `"full_name": "Rahul Sharma"`.

---

### 4. Optional vs Required Fields

```python
from typing import Optional

name: str                   # Required, cannot be None
name: Optional[str]         # Required key in JSON, value can be None
name: Optional[str] = None  # Optional key, defaults to None
```

---

### 5. Aliases & `model_config` (`ConfigDict`)

```python
from pydantic import BaseModel, ConfigDict, Field

class Product(BaseModel):
    product_name: str = Field(alias="name")

    model_config = ConfigDict(
        from_attributes=True,       # Read directly from SQLAlchemy ORM objects
        populate_by_name=True,      # Accept either "product_name" or alias "name"
        str_strip_whitespace=True,  # Auto-trim leading/trailing whitespace
        extra="forbid",             # Reject unknown fields in request payload
        # validate_assignment=True, # Re-validate when mutating fields
        # frozen=True,              # Make schema immutable
    )
```

---

## Part 3: FastAPI Repo Audit (`D:\fastapi_project`) & Interview Gaps

### What `D:\fastapi_project` Already Covers Well
1. **Async FastAPI + Async SQLAlchemy**: `create_async_engine`, `async_sessionmaker`, `AsyncSession`, `async def get_db()` with `yield` (`backend/app/db/session.py`).
2. **Modular `APIRouter` Architecture**: 10 feature routers mounted in `backend/app/main.py`.
3. **Dependency Injection & Sub-dependencies**: `Depends(get_db)` → `Depends(get_current_user)` → `has_permission("...")` (`backend/app/api/deps.py`, `backend/app/core/rbac.py`).
4. **OAuth2 + JWT + Eager Loading**: `OAuth2PasswordBearer`, `jose.jwt`, `selectinload(User.role).selectinload(Role.permissions)` (avoids N+1 queries).
5. **Generic CRUD & Generic Response Wrapper**: `CRUDBase[Model, Create, Update]` and `ResponseSchema[T]`.
6. **Lifespan, Middleware, Rate Limiting & Alembic**: `@asynccontextmanager async def lifespan`, `@app.middleware("http")`, `SlowAPI`, and `alembic/` migrations.

### Bugs to Fix in `D:\fastapi_project` Before Demoing/Running It
1. **`backend/app/main.py`**:
   - Missing imports for `limiter`, `SlowAPIMiddleware`, and `RateLimitExceeded`.
   - `JSONResponse` should be imported from `fastapi.responses`.
   - Missing `CORSMiddleware` (needed for frontend calls).
2. **`backend/app/api/user.py`**:
   - Route `@router.post("?accept-invite")` has `?` instead of `"/accept-invite"`.
   - `invite_user` sets `expired_at=...` while `accept_invite` reads `invitation.expires_at` (and doesn't mark `is_used = True`).
   - `login` calls `await db.execute(select(User)).where(...)` — `.where(...)` must be inside `select(User).where(...)`.
3. **`backend/app/api/deps.py`**:
   - `payload.get("sub")` is usually a string; convert `int(user_id)` before `User.id == ...` if `User.id` is an integer.

---

### Must-Know FastAPI Interview Topics Missing From the Repo

#### 1. `def` vs `async def` Routes (Top Interview Question!)
- **`async def` route**: Runs directly on the single **asyncio event loop**. Never call blocking sync code (`requests.get`, `time.sleep`, sync SQLAlchemy) inside `async def` or you freeze the entire server!
- **Regular `def` route**: FastAPI runs it automatically in an **external threadpool** (`anyio`), so blocking sync code won't block the event loop.

#### 2. `BackgroundTasks` (Non-blocking post-response work)
```python
from fastapi import BackgroundTasks, FastAPI

def send_welcome_email(email: str):
    ...

@app.post("/signup", status_code=201)
async def signup(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(send_welcome_email, email)
    return {"message": "Account created"}
```

#### 3. Proper HTTP Status Codes & `CORSMiddleware`
```python
from fastapi import status
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.post("/items", status_code=status.HTTP_201_CREATED)
async def create_item():
    ...
```

#### 4. File Uploads (`UploadFile`) & OAuth2 Form Login (`OAuth2PasswordRequestForm`)
```python
from fastapi import Depends, File, UploadFile
from fastapi.security import OAuth2PasswordRequestForm

@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    contents = await file.read()
    return {"filename": file.filename, "size": len(contents)}

@app.post("/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    return {"username": form_data.username}
```

#### 5. Testing (`pytest`, `httpx.AsyncClient`, `dependency_overrides`)
```python
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app
from app.db.session import get_db

async def override_get_db():
    ...  # yield test DB session

app.dependency_overrides[get_db] = override_get_db

@pytest.mark.asyncio
async def test_root():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as ac:
        resp = await ac.get("/")
    assert resp.status_code == 200
```

#### 6. Global Custom Exception Handler
```python
from fastapi import Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(status_code=422, content={"error": "Validation failed", "details": exc.errors()})
```

#### 7. WebSockets & Streaming / SSE (For real-time & AI apps)
- **WebSockets (`@app.websocket("/ws")`)**: Bi-directional real-time communication (chat, live notifications).
- **Streaming / SSE (`StreamingResponse`)**: One-way server-to-client streaming (LLM token streaming, large CSV exports).
