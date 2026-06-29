# ⚡ FastAPI Notes — Beginner to Advanced

> A comprehensive, hands-on reference for building modern, high-performance REST APIs with FastAPI — from your first route to production-ready deployment.

These notes cover every major FastAPI concept with clear explanations and real, runnable code snippets. Whether you're building your first API or moving an existing project to production, this repo has you covered.

---

## 🌟 What is FastAPI?

**FastAPI** is a modern, high-performance Python web framework for building APIs. It was created by **Sebastián Ramírez** (known as `tiangolo` on GitHub) and first released in **2018**.

FastAPI is built on top of two powerful libraries:
- **Starlette** — for the web/async layer (routing, middleware, WebSockets)
- **Pydantic** — for data validation and serialisation

### 🏆 Why FastAPI?

| Feature | Description |
|---------|-------------|
| **Speed** | One of the fastest Python frameworks — on par with Node.js and Go |
| **Auto docs** | Swagger UI (`/docs`) and ReDoc (`/redoc`) generated automatically |
| **Type safety** | Built on Python type hints — catch bugs before they hit production |
| **Async support** | Native `async/await` for handling concurrent requests efficiently |
| **Validation** | Pydantic validates all inputs automatically — no manual checking |
| **Standards** | Built on OpenAPI and JSON Schema standards |
| **Easy to learn** | Minimal boilerplate — get an API running in minutes |

### 📊 FastAPI vs Other Frameworks

| Feature | FastAPI | Flask | Django REST |
|---------|---------|-------|-------------|
| Performance | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Auto docs | ✅ | ❌ | ❌ |
| Type hints | ✅ Native | ❌ | ❌ |
| Async | ✅ Native | ⚠️ Extension | ⚠️ Extension |
| Learning curve | Low | Very Low | High |
| Built-in validation | ✅ Pydantic | ❌ | ✅ Serializers |

---

## 📋 Table of Contents

### 🟢 Beginner
1. [Installation & Setup](#1-installation--setup)
2. [Your First API](#2-your-first-api)
3. [Path Parameters](#3-path-parameters)
4. [Query Parameters](#4-query-parameters)
5. [Request Body & Pydantic Models](#5-request-body--pydantic-models)
6. [Response Models](#6-response-models)
7. [HTTP Methods](#7-http-methods)
8. [Status Codes](#8-status-codes)
9. [Headers & Cookies](#9-headers--cookies)

### 🟡 Intermediate
10. [Pydantic Deep Dive](#10-pydantic-deep-dive)
11. [Dependency Injection](#11-dependency-injection)
12. [Routers & App Structure](#12-routers--app-structure)
13. [Database Integration (SQLAlchemy)](#13-database-integration-sqlalchemy)
14. [Authentication & JWT](#14-authentication--jwt)
15. [Middleware](#15-middleware)
16. [Error Handling](#16-error-handling)
17. [File Upload & Download](#17-file-upload--download)
18. [Background Tasks](#18-background-tasks)

### 🔴 Advanced
19. [Async & Concurrency](#19-async--concurrency)
20. [WebSockets](#20-websockets)
21. [Testing FastAPI Apps](#21-testing-fastapi-apps)
22. [Deployment](#22-deployment)
23. [Performance & Caching](#23-performance--caching)
24. [Security Best Practices](#24-security-best-practices)

25. [Next Steps](#-next-steps)

---

## 🟢 BEGINNER

---

## 1. Installation & Setup

FastAPI requires Python 3.8+. The recommended way to work with any Python project is to use a **virtual environment** — an isolated Python environment that keeps dependencies separate per project.

```bash
# Check Python version (must be 3.8+)
python --version

# Create virtual environment
python -m venv venv

# Activate it
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# Install FastAPI and Uvicorn (the ASGI server that runs it)
pip install fastapi uvicorn

# For database, auth, and extra features install all optional deps
pip install "fastapi[all]"
# This includes: uvicorn, pydantic, python-multipart, email-validator,
#                jinja2, httpx, and more

# Create requirements.txt
pip freeze > requirements.txt
```

**Recommended project structure:**

```
my-api/
├── app/
│   ├── __init__.py
│   ├── main.py           # FastAPI app instance + startup
│   ├── routers/          # one file per resource (users.py, items.py)
│   ├── models/           # SQLAlchemy database models
│   ├── schemas/          # Pydantic request/response schemas
│   ├── dependencies/     # reusable dependency functions
│   ├── services/         # business logic
│   └── database.py       # DB connection and session
├── tests/
│   └── test_main.py
├── .env
├── .gitignore
└── requirements.txt
```

---

## 2. Your First API

A FastAPI app is created by instantiating the `FastAPI` class. Routes are defined using **decorators** — `@app.get()`, `@app.post()`, etc. FastAPI automatically generates interactive documentation at `/docs` (Swagger UI) and `/redoc` (ReDoc).

```python
# app/main.py
from fastapi import FastAPI

# Create the app instance
app = FastAPI(
    title="My First API",
    description="A sample FastAPI application",
    version="1.0.0"
)

# Root route — GET /
@app.get("/")
def root():
    """Returns a welcome message."""
    return {"message": "Welcome to FastAPI!"}

# Health check route — common in production
@app.get("/health")
def health_check():
    return {"status": "healthy", "version": "1.0.0"}
```

```bash
# Run the development server
uvicorn app.main:app --reload
# app.main = the module path (app/main.py)
# app      = the FastAPI instance variable name
# --reload = auto-restart when code changes (dev only)

# Visit:
# http://localhost:8000        → your API
# http://localhost:8000/docs   → Swagger UI
# http://localhost:8000/redoc  → ReDoc
```

**Startup and shutdown events** — run code when the app starts or stops:

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: runs before the app starts accepting requests
    print("Starting up — connecting to database...")
    yield
    # Shutdown: runs when the app is stopping
    print("Shutting down — closing connections...")

app = FastAPI(lifespan=lifespan)
```

---

## 3. Path Parameters

**Path parameters** are variable parts of the URL path, defined using `{param_name}` syntax in the route decorator. FastAPI automatically extracts them and passes them as function arguments — with automatic type conversion and validation.

```python
from fastapi import FastAPI, Path

app = FastAPI()

# Basic path parameter — type is inferred from the function signature
@app.get("/users/{user_id}")
def get_user(user_id: int):
    # FastAPI validates that user_id is an integer
    # If you pass /users/abc → 422 Unprocessable Entity automatically
    return {"user_id": user_id, "name": f"User {user_id}"}

# String path parameter
@app.get("/items/{item_name}")
def get_item(item_name: str):
    return {"item": item_name}

# Multiple path parameters
@app.get("/users/{user_id}/orders/{order_id}")
def get_user_order(user_id: int, order_id: int):
    return {"user_id": user_id, "order_id": order_id}

# Path parameter with validation using Path()
@app.get("/products/{product_id}")
def get_product(
    product_id: int = Path(
        ...,               # ... means required (no default)
        title="Product ID",
        description="The ID of the product to retrieve",
        ge=1,              # greater than or equal to 1
        le=9999            # less than or equal to 9999
    )
):
    return {"product_id": product_id}

# Enum path parameter — restrict to specific values
from enum import Enum

class ModelName(str, Enum):
    alexnet  = "alexnet"
    resnet   = "resnet"
    lenet    = "lenet"

@app.get("/models/{model_name}")
def get_model(model_name: ModelName):
    if model_name == ModelName.alexnet:
        return {"model": model_name, "message": "Deep Learning FTW!"}
    return {"model": model_name}
```

> ⚠️ **Order matters!** Fixed routes must be defined BEFORE parameterised ones, otherwise `/users/me` would be captured by `/users/{user_id}`.
>
> ```python
> @app.get("/users/me")        # define this FIRST
> def get_current_user(): ...
>
> @app.get("/users/{user_id}") # then this
> def get_user(user_id: int): ...
> ```

---

## 4. Query Parameters

**Query parameters** appear after the `?` in a URL: `/items?skip=0&limit=10`. Any function parameter that is NOT a path parameter is automatically treated as a query parameter by FastAPI.

```python
from fastapi import FastAPI, Query
from typing import Optional

app = FastAPI()

# Basic query parameters with defaults
@app.get("/items")
def list_items(skip: int = 0, limit: int = 10):
    # GET /items           → skip=0, limit=10
    # GET /items?skip=5    → skip=5, limit=10
    # GET /items?skip=5&limit=20 → skip=5, limit=20
    fake_items = [f"item_{i}" for i in range(100)]
    return fake_items[skip : skip + limit]

# Optional query parameter — None if not provided
@app.get("/search")
def search(q: Optional[str] = None, active: bool = True):
    if q:
        return {"query": q, "active": active, "results": [f"result for {q}"]}
    return {"message": "No query provided", "active": active}

# Required query parameter — no default value
@app.get("/filter")
def filter_items(category: str):
    # GET /filter → 422 error (category is required)
    # GET /filter?category=electronics → works
    return {"filtering_by": category}

# Query parameter validation using Query()
@app.get("/products")
def get_products(
    q: Optional[str] = Query(
        default=None,
        min_length=3,
        max_length=50,
        pattern="^[a-zA-Z ]+$",    # only letters and spaces
        description="Search query string"
    ),
    limit: int = Query(default=10, ge=1, le=100)
):
    return {"query": q, "limit": limit}

# List query parameter — ?tags=python&tags=fastapi
from typing import List
@app.get("/tags")
def get_by_tags(tags: List[str] = Query(default=[])):
    return {"tags": tags}
```

---

## 5. Request Body & Pydantic Models

A **request body** is data sent by the client in the body of a `POST`, `PUT`, or `PATCH` request — typically as JSON. FastAPI uses **Pydantic models** to define the expected shape of request bodies, automatically validating and parsing the incoming JSON.

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field, EmailStr
from typing import Optional

app = FastAPI()

# Define a Pydantic model — the schema for the request body
class Item(BaseModel):
    name: str
    description: Optional[str] = None  # optional field with default None
    price: float
    tax: Optional[float] = None
    in_stock: bool = True

class CreateUserRequest(BaseModel):
    username: str = Field(..., min_length=3, max_length=50)
    email: EmailStr                     # validates email format automatically
    full_name: Optional[str] = None
    age: int = Field(..., ge=0, le=120)

# Use the model as a parameter — FastAPI knows it's the request body
@app.post("/items")
def create_item(item: Item):
    # item is already validated and parsed — access like a regular object
    result = {"name": item.name, "price": item.price}
    if item.tax:
        result["price_with_tax"] = item.price + item.tax
    return result

@app.post("/users")
def create_user(user: CreateUserRequest):
    return {
        "message": "User created successfully",
        "username": user.username,
        "email": user.email
    }

# Combining path + query + body in one endpoint
@app.put("/items/{item_id}")
def update_item(
    item_id: int,         # path parameter
    q: Optional[str] = None,  # query parameter
    item: Item = None     # request body
):
    result = {"item_id": item_id}
    if q:
        result["q"] = q
    if item:
        result.update(item.model_dump(exclude_none=True))
    return result
```

**Nested models — for complex data structures:**

```python
class Address(BaseModel):
    street: str
    city: str
    country: str
    zip_code: Optional[str] = None

class UserProfile(BaseModel):
    name: str
    email: EmailStr
    address: Address          # nested model
    tags: List[str] = []      # list field

# FastAPI handles nested JSON automatically:
# {
#   "name": "Karthik",
#   "email": "k@example.com",
#   "address": {"street": "Main St", "city": "Hyderabad", "country": "India"},
#   "tags": ["python", "ml"]
# }
```

---

## 6. Response Models

By default, FastAPI returns whatever your function returns. **Response models** let you control exactly what data is included in the response — filtering out sensitive fields, ensuring consistent output shape, and generating accurate API documentation.

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import List, Optional

app = FastAPI()

# Internal model (full data — includes password hash)
class UserInDB(BaseModel):
    id: int
    username: str
    email: str
    hashed_password: str    # sensitive — should NEVER be in response
    is_active: bool

# Public response model (only safe fields)
class UserResponse(BaseModel):
    id: int
    username: str
    email: str
    is_active: bool
    # hashed_password NOT included here

# Specify response_model to filter and validate output
@app.get("/users/{user_id}", response_model=UserResponse)
def get_user(user_id: int):
    # Return full DB object — FastAPI filters it through UserResponse
    user = UserInDB(
        id=user_id,
        username="karthik",
        email="k@example.com",
        hashed_password="$2b$12$secret_hash",
        is_active=True
    )
    return user   # hashed_password is automatically excluded

# List response
@app.get("/users", response_model=List[UserResponse])
def list_users():
    return []

# Exclude None values from response
class ItemResponse(BaseModel):
    name: str
    description: Optional[str] = None
    price: float

@app.get("/items/{item_id}", response_model=ItemResponse,
         response_model_exclude_none=True)  # removes None fields from output
def get_item(item_id: int):
    return {"name": "Widget", "price": 9.99}  # description excluded (None)

# Custom response — return dict directly with specific status code
from fastapi.responses import JSONResponse

@app.delete("/items/{item_id}")
def delete_item(item_id: int):
    return JSONResponse(
        status_code=200,
        content={"message": f"Item {item_id} deleted successfully"}
    )
```

---

## 7. HTTP Methods

HTTP methods define the **intention** of a request. FastAPI supports all standard HTTP methods. Following RESTful conventions makes your API intuitive and predictable.

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Optional

app = FastAPI()

# In-memory "database" for demo
db: dict = {}

class Item(BaseModel):
    name: str
    price: float
    description: Optional[str] = None

# GET — retrieve data (safe, idempotent)
@app.get("/items")
def get_all_items():
    return list(db.values())

@app.get("/items/{item_id}")
def get_item(item_id: int):
    return db.get(item_id, {"error": "Item not found"})

# POST — create new resource (not idempotent)
@app.post("/items", status_code=201)
def create_item(item: Item):
    item_id = len(db) + 1
    db[item_id] = {"id": item_id, **item.model_dump()}
    return db[item_id]

# PUT — full replacement of existing resource (idempotent)
@app.put("/items/{item_id}")
def replace_item(item_id: int, item: Item):
    db[item_id] = {"id": item_id, **item.model_dump()}
    return db[item_id]

# PATCH — partial update (only change provided fields)
class ItemUpdate(BaseModel):
    name: Optional[str] = None
    price: Optional[float] = None
    description: Optional[str] = None

@app.patch("/items/{item_id}")
def update_item(item_id: int, item: ItemUpdate):
    existing = db.get(item_id, {})
    updates = item.model_dump(exclude_none=True)  # only non-None fields
    existing.update(updates)
    db[item_id] = existing
    return existing

# DELETE — remove a resource
@app.delete("/items/{item_id}", status_code=204)
def delete_item(item_id: int):
    db.pop(item_id, None)
    # 204 No Content — return nothing
```

**RESTful conventions:**

| Method | URL | Action |
|--------|-----|--------|
| `GET` | `/items` | List all items |
| `GET` | `/items/{id}` | Get specific item |
| `POST` | `/items` | Create new item |
| `PUT` | `/items/{id}` | Replace item |
| `PATCH` | `/items/{id}` | Partially update item |
| `DELETE` | `/items/{id}` | Delete item |

---

## 8. Status Codes

HTTP status codes communicate the **outcome** of a request. FastAPI defaults to `200 OK` for GET/PUT/PATCH and lets you customise with `status_code`.

```python
from fastapi import FastAPI, status
from fastapi.responses import Response

app = FastAPI()

# Common status codes using the status module (better than magic numbers)
@app.post("/items", status_code=status.HTTP_201_CREATED)
def create_item():
    return {"message": "Created"}

@app.delete("/items/{id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_item(id: int):
    return None   # 204 must return no body

# Raising HTTP exceptions with proper status codes
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id not in db:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Item with id={item_id} not found"
        )
    return db[item_id]
```

**Status code reference:**

| Range | Category | Common Codes |
|-------|----------|-------------|
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Redirection | `301 Moved`, `304 Not Modified` |
| `4xx` | Client Error | `400 Bad Request`, `401 Unauthorised`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable Entity` |
| `5xx` | Server Error | `500 Internal Server Error`, `503 Service Unavailable` |

---

## 9. Headers & Cookies

**Headers** carry metadata with HTTP requests and responses (e.g., content type, auth tokens, cache instructions). **Cookies** are small pieces of data stored in the browser and sent with every request to the same domain.

```python
from fastapi import FastAPI, Header, Cookie, Response
from typing import Optional

app = FastAPI()

# Reading request headers
@app.get("/headers")
def read_headers(
    user_agent: Optional[str] = Header(default=None),
    x_request_id: Optional[str] = Header(default=None)
    # FastAPI converts x_request_id → X-Request-Id header automatically
):
    return {"User-Agent": user_agent, "X-Request-Id": x_request_id}

# Custom response headers
@app.get("/with-headers")
def with_custom_headers(response: Response):
    response.headers["X-Custom-Header"] = "my-value"
    response.headers["Cache-Control"]   = "no-cache"
    return {"message": "Check the response headers!"}

# Reading cookies
@app.get("/items")
def get_items(session_token: Optional[str] = Cookie(default=None)):
    if not session_token:
        return {"message": "No session cookie found"}
    return {"session": session_token, "items": []}

# Setting cookies in response
@app.post("/login")
def login(response: Response):
    # Simulate setting a session cookie after login
    response.set_cookie(
        key="session_token",
        value="abc123xyz",
        httponly=True,          # not accessible via JavaScript
        secure=True,            # HTTPS only
        samesite="lax",         # CSRF protection
        max_age=3600            # expires in 1 hour
    )
    return {"message": "Logged in successfully"}

# Deleting cookies
@app.post("/logout")
def logout(response: Response):
    response.delete_cookie("session_token")
    return {"message": "Logged out"}
```

---

## 🟡 INTERMEDIATE

---

## 10. Pydantic Deep Dive

**Pydantic** is the validation engine powering FastAPI. Understanding it deeply lets you build bulletproof data models with minimal code.

```python
from pydantic import (BaseModel, Field, field_validator,
                       model_validator, computed_field, EmailStr)
from typing import Optional, List, Annotated
from datetime import datetime
from enum import Enum

# Field constraints
class Product(BaseModel):
    name:        str   = Field(..., min_length=2, max_length=100)
    price:       float = Field(..., gt=0, description="Price must be positive")
    quantity:    int   = Field(default=0, ge=0)
    discount_pct: float = Field(default=0.0, ge=0.0, le=100.0)
    tags:        List[str] = Field(default_factory=list)
    created_at:  datetime = Field(default_factory=datetime.now)

    # Pydantic config
    model_config = {
        "str_strip_whitespace": True,   # auto-strip whitespace from strings
        "str_to_lower": False,
        "json_schema_extra": {          # example shown in /docs
            "example": {
                "name": "Widget Pro",
                "price": 29.99,
                "quantity": 100
            }
        }
    }

# Field-level validator
class UserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str
    confirm_password: str

    @field_validator("username")
    @classmethod
    def username_must_be_alphanumeric(cls, v: str) -> str:
        if not v.replace("_", "").isalnum():
            raise ValueError("Username must be alphanumeric (underscores allowed)")
        return v.lower()   # normalize to lowercase

    @field_validator("password")
    @classmethod
    def password_strength(cls, v: str) -> str:
        if len(v) < 8:
            raise ValueError("Password must be at least 8 characters")
        if not any(c.isupper() for c in v):
            raise ValueError("Password must contain at least one uppercase letter")
        return v

    @model_validator(mode="after")
    def passwords_match(self) -> "UserCreate":
        if self.password != self.confirm_password:
            raise ValueError("Passwords do not match")
        return self

# Computed fields — derived properties included in serialisation
class Order(BaseModel):
    unit_price: float
    quantity: int
    discount_pct: float = 0.0

    @computed_field
    @property
    def subtotal(self) -> float:
        return self.unit_price * self.quantity

    @computed_field
    @property
    def total(self) -> float:
        return self.subtotal * (1 - self.discount_pct / 100)

# Model methods
class Rectangle(BaseModel):
    width: float
    height: float

    @computed_field
    @property
    def area(self) -> float:
        return self.width * self.height

    def scale(self, factor: float) -> "Rectangle":
        return Rectangle(width=self.width * factor, height=self.height * factor)

# Serialisation
product = Product(name="Widget", price=9.99, quantity=50)
print(product.model_dump())            # dict
print(product.model_dump_json())       # JSON string
print(product.model_dump(exclude={"created_at"}))
print(product.model_dump(include={"name", "price"}))
```

---

## 11. Dependency Injection

**Dependency Injection (DI)** is a design pattern where components receive their dependencies from the outside rather than creating them. FastAPI's DI system is one of its most powerful features — it lets you share logic, database sessions, auth checks, and configuration across multiple endpoints without repeating code.

```python
from fastapi import FastAPI, Depends, HTTPException, Header
from typing import Optional, Annotated

app = FastAPI()

# Simple dependency — runs before the endpoint function
def get_query_params(q: Optional[str] = None, limit: int = 10):
    """Reusable common query parameters."""
    return {"q": q, "limit": limit}

@app.get("/items")
def list_items(params: Annotated[dict, Depends(get_query_params)]):
    return {"params": params, "items": []}

@app.get("/products")
def list_products(params: Annotated[dict, Depends(get_query_params)]):
    return {"params": params, "products": []}

# Class-based dependency — useful for dependencies with configuration
class Pagination:
    def __init__(self, page: int = 1, size: int = 10):
        if page < 1:
            raise HTTPException(status_code=400, detail="Page must be >= 1")
        if size > 100:
            raise HTTPException(status_code=400, detail="Size must be <= 100")
        self.page   = page
        self.size   = size
        self.offset = (page - 1) * size

@app.get("/posts")
def list_posts(pagination: Annotated[Pagination, Depends()]):
    return {
        "page":   pagination.page,
        "size":   pagination.size,
        "offset": pagination.offset
    }

# Auth dependency — check API key on protected routes
API_KEYS = {"secret-key-123", "another-key-456"}

def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key not in API_KEYS:
        raise HTTPException(status_code=403, detail="Invalid API key")
    return x_api_key

@app.get("/protected", dependencies=[Depends(verify_api_key)])
def protected_route():
    return {"message": "You have access!"}

# Chained dependencies — dependency depends on another dependency
def get_db():
    """Yields a database session, closes it after request."""
    db = "fake_db_session"   # in real code: SessionLocal()
    try:
        yield db
    finally:
        pass  # db.close()

def get_current_user(
    db = Depends(get_db),
    api_key: str = Depends(verify_api_key)
):
    # use db and api_key to look up user
    return {"username": "karthik", "role": "admin"}

@app.get("/me")
def get_me(user: dict = Depends(get_current_user)):
    return user
```

---

## 12. Routers & App Structure

As your API grows, keeping everything in `main.py` becomes unmanageable. **APIRouter** lets you split routes into separate files by resource — just like Django's `urls.py` or Express's routers.

```python
# app/routers/users.py
from fastapi import APIRouter, Depends, HTTPException
from typing import List

router = APIRouter(
    prefix="/users",          # all routes here start with /users
    tags=["Users"],           # groups these routes in /docs
    responses={404: {"description": "User not found"}}
)

@router.get("/", response_model=List[dict])
def list_users():
    return []

@router.get("/{user_id}")
def get_user(user_id: int):
    return {"id": user_id, "name": "Karthik"}

@router.post("/", status_code=201)
def create_user(user: dict):
    return user

@router.delete("/{user_id}", status_code=204)
def delete_user(user_id: int):
    return None
```

```python
# app/routers/items.py
from fastapi import APIRouter

router = APIRouter(prefix="/items", tags=["Items"])

@router.get("/")
def list_items():
    return []
```

```python
# app/main.py
from fastapi import FastAPI
from app.routers import users, items

app = FastAPI(title="My API", version="2.0.0")

# Include routers
app.include_router(users.router)
app.include_router(items.router)

# Routes with a shared dependency (e.g., auth) on an entire router
from app.dependencies.auth import verify_api_key
app.include_router(
    users.router,
    prefix="/api/v1",
    dependencies=[Depends(verify_api_key)]
)

@app.get("/")
def root():
    return {"message": "API is running"}
```

**Result:**
- `GET /users` → list users
- `GET /users/{id}` → get user
- `GET /items` → list items
- `GET /api/v1/users` → authenticated version

---

## 13. Database Integration (SQLAlchemy)

FastAPI doesn't include a built-in ORM, but integrates seamlessly with **SQLAlchemy** — Python's most popular database toolkit. The key pattern is using FastAPI's dependency injection to manage database sessions — one session per request, closed automatically after.

```bash
pip install sqlalchemy psycopg2-binary  # PostgreSQL
# or
pip install sqlalchemy aiosqlite        # SQLite (async)
```

```python
# app/database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./app.db"   # or postgresql://user:pass@host/db

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False}  # SQLite only
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    """Dependency that provides a DB session per request."""
    db = SessionLocal()
    try:
        yield db       # the endpoint gets this session
    finally:
        db.close()     # always closes after request, even on error
```

```python
# app/models/user.py
from sqlalchemy import Column, Integer, String, Boolean, DateTime
from sqlalchemy.sql import func
from app.database import Base

class User(Base):
    __tablename__ = "users"

    id         = Column(Integer, primary_key=True, index=True)
    username   = Column(String(50), unique=True, index=True, nullable=False)
    email      = Column(String(100), unique=True, index=True, nullable=False)
    hashed_pw  = Column(String(255), nullable=False)
    is_active  = Column(Boolean, default=True)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
```

```python
# app/schemas/user.py
from pydantic import BaseModel, EmailStr
from datetime import datetime
from typing import Optional

class UserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str

class UserResponse(BaseModel):
    id: int
    username: str
    email: str
    is_active: bool
    created_at: datetime

    model_config = {"from_attributes": True}  # allows creating from ORM objects
```

```python
# app/routers/users.py
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from app.database import get_db
from app.models.user import User
from app.schemas.user import UserCreate, UserResponse

router = APIRouter(prefix="/users", tags=["Users"])

@router.post("/", response_model=UserResponse, status_code=201)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # Check for duplicates
    existing = db.query(User).filter(User.email == user.email).first()
    if existing:
        raise HTTPException(status_code=400, detail="Email already registered")

    db_user = User(
        username=user.username,
        email=user.email,
        hashed_pw=f"hashed_{user.password}"   # use bcrypt in production!
    )
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user

@router.get("/{user_id}", response_model=UserResponse)
def get_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@router.get("/", response_model=list[UserResponse])
def list_users(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    return db.query(User).offset(skip).limit(limit).all()

@router.delete("/{user_id}", status_code=204)
def delete_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    db.delete(user)
    db.commit()
```

```python
# app/main.py — create tables on startup
from app.database import Base, engine
from app.models import user  # import all models so Base knows about them

Base.metadata.create_all(bind=engine)
```

---

## 14. Authentication & JWT

**JWT (JSON Web Token)** is the standard for stateless API authentication. A user logs in, receives a signed token, and includes it in subsequent requests via the `Authorization: Bearer <token>` header. The server verifies the signature — no session storage needed.

```bash
pip install python-jose[cryptography] passlib[bcrypt]
```

```python
# app/auth.py
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel

# Configuration
SECRET_KEY    = "your-super-secret-key-change-in-production"
ALGORITHM     = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

# Password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# OAuth2 scheme — looks for Bearer token in Authorization header
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="auth/token")

# Schemas
class Token(BaseModel):
    access_token: str
    token_type: str

class TokenData(BaseModel):
    username: Optional[str] = None

class UserPublic(BaseModel):
    username: str
    email: str
    is_active: bool

# Password utilities
def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

# Token utilities
def create_access_token(data: dict, expires_delta: Optional[timedelta] = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

# Current user dependency
async def get_current_user(token: str = Depends(oauth2_scheme)):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Invalid or expired token",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload  = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        if username is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception

    # In real code: look up user from database
    user = {"username": username, "email": f"{username}@example.com", "is_active": True}
    if not user:
        raise credentials_exception
    return user

async def get_current_active_user(
    current_user: dict = Depends(get_current_user)
):
    if not current_user["is_active"]:
        raise HTTPException(status_code=400, detail="Inactive user")
    return current_user
```

```python
# app/routers/auth.py
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from app.auth import (Token, create_access_token, verify_password,
                      get_current_active_user, ACCESS_TOKEN_EXPIRE_MINUTES)
from datetime import timedelta

router = APIRouter(prefix="/auth", tags=["Authentication"])

# Fake DB for demo
fake_users_db = {
    "karthik": {
        "username": "karthik",
        "hashed_password": "$2b$12$...",   # bcrypt hash of "password123"
        "is_active": True
    }
}

@router.post("/token", response_model=Token)
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = fake_users_db.get(form_data.username)
    if not user or not verify_password(form_data.password, user["hashed_password"]):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token = create_access_token(
        data={"sub": user["username"]},
        expires_delta=timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    )
    return {"access_token": access_token, "token_type": "bearer"}

@router.get("/me")
async def read_current_user(current_user = Depends(get_current_active_user)):
    return current_user
```

---

## 15. Middleware

**Middleware** is code that runs on **every request and response** — before your route handlers receive the request, and before the response is sent to the client. Use it for logging, timing, CORS, rate limiting, and adding standard response headers.

```python
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
import time
import uuid
import logging

app = FastAPI()

# CORS — allow browser-based frontend apps to call your API
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://myapp.com"],
    allow_credentials=True,
    allow_methods=["*"],       # GET, POST, PUT, DELETE, etc.
    allow_headers=["*"],       # Authorization, Content-Type, etc.
)

# Trusted Host — reject requests from unexpected hosts
app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["localhost", "127.0.0.1", "myapi.com"]
)

# Custom middleware — request timing + request ID injection
@app.middleware("http")
async def timing_and_request_id_middleware(request: Request, call_next):
    # BEFORE the request hits your route handler:
    request_id = str(uuid.uuid4())
    start_time = time.time()
    logging.info(f"[{request_id}] {request.method} {request.url.path}")

    # Call the actual route handler
    response = await call_next(request)

    # AFTER the route handler returns:
    process_time = (time.time() - start_time) * 1000
    response.headers["X-Request-ID"]    = request_id
    response.headers["X-Process-Time"]  = f"{process_time:.2f}ms"
    logging.info(f"[{request_id}] completed in {process_time:.2f}ms "
                 f"→ status {response.status_code}")

    return response
```

---

## 16. Error Handling

FastAPI automatically handles validation errors (422) and HTTP exceptions (via `HTTPException`). You can also define **custom exception handlers** for application-specific error types.

```python
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from pydantic import BaseModel
from typing import Any

app = FastAPI()

# Custom exception classes
class AppError(Exception):
    def __init__(self, message: str, error_code: str, status_code: int = 400):
        self.message     = message
        self.error_code  = error_code
        self.status_code = status_code

class NotFoundError(AppError):
    def __init__(self, resource: str, id: Any):
        super().__init__(
            message=f"{resource} with id={id} not found",
            error_code="RESOURCE_NOT_FOUND",
            status_code=404
        )

class UnauthorisedError(AppError):
    def __init__(self):
        super().__init__(
            message="Authentication required",
            error_code="UNAUTHORISED",
            status_code=401
        )

# Register custom exception handlers
@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": exc.error_code,
            "message": exc.message,
            "path": str(request.url)
        }
    )

# Override default 422 validation error format
@app.exception_handler(RequestValidationError)
async def validation_error_handler(request: Request, exc: RequestValidationError):
    errors = []
    for error in exc.errors():
        errors.append({
            "field":   " → ".join(str(loc) for loc in error["loc"]),
            "message": error["msg"],
            "type":    error["type"]
        })
    return JSONResponse(
        status_code=422,
        content={"error": "VALIDATION_ERROR", "details": errors}
    )

# Override default 500 handler
@app.exception_handler(Exception)
async def generic_error_handler(request: Request, exc: Exception):
    logging.error(f"Unhandled error: {exc}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={"error": "INTERNAL_ERROR", "message": "An unexpected error occurred"}
    )

# Using custom exceptions in routes
@app.get("/users/{user_id}")
def get_user(user_id: int):
    if user_id not in users_db:
        raise NotFoundError("User", user_id)
    return users_db[user_id]
```

---

## 17. File Upload & Download

FastAPI supports file uploads using `File` and `UploadFile`. For downloads, you return a `FileResponse` or `StreamingResponse`.

```bash
pip install python-multipart   # required for file uploads
```

```python
from fastapi import FastAPI, File, UploadFile, HTTPException
from fastapi.responses import FileResponse, StreamingResponse
from typing import List
import shutil
import os
import io

app = FastAPI()

UPLOAD_DIR = "uploads"
os.makedirs(UPLOAD_DIR, exist_ok=True)

# Single file upload
@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    # Validate file type
    allowed_types = {"image/jpeg", "image/png", "application/pdf"}
    if file.content_type not in allowed_types:
        raise HTTPException(
            status_code=400,
            detail=f"File type {file.content_type} not allowed"
        )

    # Save file to disk
    file_path = os.path.join(UPLOAD_DIR, file.filename)
    with open(file_path, "wb") as buffer:
        shutil.copyfileobj(file.file, buffer)

    return {
        "filename":     file.filename,
        "content_type": file.content_type,
        "size_bytes":   os.path.getsize(file_path)
    }

# Multiple file upload
@app.post("/upload-multiple")
async def upload_multiple(files: List[UploadFile] = File(...)):
    results = []
    for file in files:
        file_path = os.path.join(UPLOAD_DIR, file.filename)
        with open(file_path, "wb") as buffer:
            shutil.copyfileobj(file.file, buffer)
        results.append({"filename": file.filename})
    return {"uploaded": results}

# File download — serve a file from disk
@app.get("/download/{filename}")
def download_file(filename: str):
    file_path = os.path.join(UPLOAD_DIR, filename)
    if not os.path.exists(file_path):
        raise HTTPException(status_code=404, detail="File not found")
    return FileResponse(
        path=file_path,
        filename=filename,
        media_type="application/octet-stream"
    )

# Streaming response — for large files or generated content
@app.get("/stream")
def stream_data():
    def generate():
        for i in range(100):
            yield f"data chunk {i}\n"
    return StreamingResponse(generate(), media_type="text/plain")

# In-memory file — return CSV without saving to disk
import csv
@app.get("/export/csv")
def export_csv():
    output = io.StringIO()
    writer = csv.writer(output)
    writer.writerow(["Name", "Score"])
    writer.writerow(["Alice", 90])
    writer.writerow(["Bob", 85])
    output.seek(0)
    return StreamingResponse(
        iter([output.getvalue()]),
        media_type="text/csv",
        headers={"Content-Disposition": "attachment; filename=report.csv"}
    )
```

---

## 18. Background Tasks

**Background tasks** run after the response has been sent to the client — perfect for sending emails, processing uploads, updating caches, or any work that doesn't need to block the response.

```python
from fastapi import FastAPI, BackgroundTasks, Depends
from typing import Optional
import time
import logging

app = FastAPI()

# Background task functions — plain Python functions
def send_welcome_email(email: str, username: str):
    """Runs after the response is returned — client doesn't wait."""
    time.sleep(2)  # simulate email sending delay
    logging.info(f"Welcome email sent to {email} for user {username}")

def process_uploaded_file(filename: str):
    """Heavy processing — runs in background."""
    logging.info(f"Starting to process {filename}...")
    time.sleep(5)
    logging.info(f"Finished processing {filename}")

def update_statistics(user_id: int, action: str):
    """Update analytics in background."""
    logging.info(f"Recording action '{action}' for user {user_id}")

# Using BackgroundTasks
@app.post("/users/register")
def register_user(
    username: str,
    email: str,
    background_tasks: BackgroundTasks
):
    # Do the main work (create user in DB)
    new_user = {"id": 1, "username": username, "email": email}

    # Schedule background task — runs AFTER response is sent
    background_tasks.add_task(send_welcome_email, email, username)
    background_tasks.add_task(update_statistics, new_user["id"], "register")

    # Response is returned immediately — client doesn't wait for email
    return {"message": "Registration successful! Check your email.", "user": new_user}

@app.post("/upload")
async def upload_and_process(
    filename: str,
    background_tasks: BackgroundTasks
):
    background_tasks.add_task(process_uploaded_file, filename)
    return {"message": "Upload received. Processing in background."}
```

> 💡 For heavy, long-running background jobs (ML training, report generation), use a proper task queue like **Celery + Redis** or **Dramatiq** instead of BackgroundTasks.

---

## 🔴 ADVANCED

---

## 19. Async & Concurrency

FastAPI is built on **ASGI** (Asynchronous Server Gateway Interface) and natively supports Python's `async/await` syntax. Understanding when and how to use async is crucial for building high-performance APIs.

**Key rule:**
- Use `async def` for I/O-bound operations (DB queries, HTTP calls, file reads) — these release the event loop while waiting
- Use regular `def` for CPU-bound operations — FastAPI runs these in a thread pool automatically

```python
from fastapi import FastAPI
import asyncio
import httpx   # async HTTP client

app = FastAPI()

# async route — doesn't block while waiting for I/O
@app.get("/async-example")
async def async_example():
    await asyncio.sleep(1)   # non-blocking wait
    return {"message": "Completed without blocking!"}

# Concurrent external API calls — much faster than sequential
@app.get("/dashboard")
async def get_dashboard():
    async with httpx.AsyncClient() as client:
        # Fire all requests simultaneously
        user_task   = client.get("https://api.example.com/user/1")
        orders_task = client.get("https://api.example.com/orders?user=1")
        stats_task  = client.get("https://api.example.com/stats/1")

        # Wait for all to complete
        user, orders, stats = await asyncio.gather(
            user_task, orders_task, stats_task
        )

    return {
        "user":   user.json(),
        "orders": orders.json(),
        "stats":  stats.json()
    }

# Running sync code in a thread pool (for blocking operations)
from fastapi.concurrency import run_in_threadpool
import time

def sync_heavy_computation(n: int) -> int:
    """CPU-bound — would block the event loop if called directly."""
    time.sleep(2)
    return n ** 2

@app.get("/compute/{n}")
async def compute(n: int):
    # run_in_threadpool prevents blocking the event loop
    result = await run_in_threadpool(sync_heavy_computation, n)
    return {"result": result}

# Async database with SQLAlchemy (async engine)
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

ASYNC_DB_URL = "postgresql+asyncpg://user:pass@localhost/db"
async_engine = create_async_engine(ASYNC_DB_URL, echo=True)
AsyncSessionLocal = sessionmaker(async_engine, class_=AsyncSession)

async def get_async_db():
    async with AsyncSessionLocal() as session:
        yield session

@app.get("/users/{user_id}")
async def get_user_async(user_id: int, db: AsyncSession = Depends(get_async_db)):
    from sqlalchemy import select
    result = await db.execute(select(User).filter(User.id == user_id))
    user   = result.scalar_one_or_none()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

---

## 20. WebSockets

**WebSockets** provide a persistent, bidirectional communication channel between client and server — unlike HTTP which is request-response only. Use them for real-time features: chat, live notifications, dashboards, multiplayer games.

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import List
import json

app = FastAPI()

# Connection manager — tracks all active WebSocket connections
class ConnectionManager:
    def __init__(self):
        self.active_connections: List[WebSocket] = []

    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)
        print(f"New connection. Total: {len(self.active_connections)}")

    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)
        print(f"Disconnected. Total: {len(self.active_connections)}")

    async def send_personal(self, message: str, websocket: WebSocket):
        await websocket.send_text(message)

    async def broadcast(self, message: str):
        """Send message to all connected clients."""
        for connection in self.active_connections:
            await connection.send_text(message)

    async def broadcast_json(self, data: dict):
        for connection in self.active_connections:
            await connection.send_json(data)

manager = ConnectionManager()

# Basic WebSocket endpoint
@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await manager.connect(websocket)
    try:
        while True:
            # Wait for a message from the client
            data = await websocket.receive_text()
            # Echo it back
            await manager.send_personal(f"You said: {data}", websocket)
    except WebSocketDisconnect:
        manager.disconnect(websocket)

# Chat room — broadcast to all clients
@app.websocket("/ws/chat/{room_id}/{username}")
async def chat_room(websocket: WebSocket, room_id: str, username: str):
    await manager.connect(websocket)
    await manager.broadcast_json({
        "type": "join",
        "room": room_id,
        "user": username,
        "message": f"{username} joined the room"
    })
    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast_json({
                "type":    "message",
                "room":    room_id,
                "user":    username,
                "message": data
            })
    except WebSocketDisconnect:
        manager.disconnect(websocket)
        await manager.broadcast_json({
            "type":    "leave",
            "user":    username,
            "message": f"{username} left the room"
        })

# Live data streaming (e.g., stock prices, sensor data)
import asyncio
import random

@app.websocket("/ws/live-data")
async def live_data_stream(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = {
                "price":     round(random.uniform(100, 200), 2),
                "volume":    random.randint(1000, 10000),
                "timestamp": asyncio.get_event_loop().time()
            }
            await websocket.send_json(data)
            await asyncio.sleep(1)   # send update every second
    except WebSocketDisconnect:
        print("Client disconnected from live stream")
```

**JavaScript client to connect:**

```javascript
const ws = new WebSocket("ws://localhost:8000/ws/chat/room1/Karthik");

ws.onopen    = ()    => console.log("Connected!");
ws.onmessage = (e)   => console.log("Received:", JSON.parse(e.data));
ws.onclose   = ()    => console.log("Disconnected.");

ws.send("Hello from the browser!");
```

---

## 21. Testing FastAPI Apps

FastAPI's `TestClient` (powered by **httpx**) lets you write tests that make real HTTP requests to your app — no server needed.

```bash
pip install pytest httpx pytest-asyncio
```

```python
# tests/test_main.py
import pytest
from fastapi.testclient import TestClient
from app.main import app
from app.database import Base, engine

# Synchronous test client
client = TestClient(app)

# ── Basic route tests ────────────────────────────────────────────
def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Welcome to FastAPI!"}

def test_health_check():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "healthy"

# ── CRUD endpoint tests ──────────────────────────────────────────
def test_create_item():
    payload  = {"name": "Widget", "price": 9.99}
    response = client.post("/items", json=payload)
    assert response.status_code == 201
    data = response.json()
    assert data["name"]  == "Widget"
    assert data["price"] == 9.99
    assert "id" in data

def test_get_item():
    response = client.get("/items/1")
    assert response.status_code == 200

def test_get_item_not_found():
    response = client.get("/items/99999")
    assert response.status_code == 404
    assert "not found" in response.json()["detail"].lower()

def test_create_item_validation_error():
    payload  = {"price": 9.99}   # missing required 'name'
    response = client.post("/items", json=payload)
    assert response.status_code == 422

# ── Auth tests ───────────────────────────────────────────────────
def test_protected_route_without_token():
    response = client.get("/protected")
    assert response.status_code == 403

def test_login_and_access_protected():
    # Login and get token
    login_response = client.post(
        "/auth/token",
        data={"username": "testuser", "password": "testpassword"},
        headers={"Content-Type": "application/x-www-form-urlencoded"}
    )
    assert login_response.status_code == 200
    token = login_response.json()["access_token"]

    # Use token to access protected route
    response = client.get(
        "/protected",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200

# ── Database tests — use a separate test DB ──────────────────────
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.database import get_db

TEST_DB_URL = "sqlite:///./test.db"
test_engine = create_engine(TEST_DB_URL, connect_args={"check_same_thread": False})
TestSessionLocal = sessionmaker(bind=test_engine)

@pytest.fixture
def test_db():
    Base.metadata.create_all(bind=test_engine)
    db = TestSessionLocal()
    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(bind=test_engine)

@pytest.fixture
def test_client(test_db):
    def override_get_db():
        try:
            yield test_db
        finally:
            pass
    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
    app.dependency_overrides.clear()

def test_create_user_in_db(test_client):
    response = test_client.post("/users", json={
        "username": "karthik",
        "email": "k@test.com",
        "password": "SecurePass123"
    })
    assert response.status_code == 201
    assert response.json()["username"] == "karthik"

# ── Async tests ──────────────────────────────────────────────────
import pytest
from httpx import AsyncClient

@pytest.mark.asyncio
async def test_async_endpoint():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        response = await ac.get("/")
    assert response.status_code == 200
```

```bash
pytest                    # run all tests
pytest -v                 # verbose
pytest --cov=app          # with coverage report
pytest tests/test_main.py::test_create_item  # specific test
```

---

## 22. Deployment

**Production deployment** requires several changes from the development setup — a production ASGI server, environment-based configuration, containerisation, and a reverse proxy.

### Environment Configuration

```python
# app/config.py
from pydantic_settings import BaseSettings
from typing import Optional

class Settings(BaseSettings):
    app_name:    str  = "My FastAPI App"
    debug:       bool = False
    database_url: str
    secret_key:  str
    allowed_hosts: list[str] = ["*"]
    cors_origins:  list[str] = []

    class Config:
        env_file = ".env"   # loads from .env automatically

settings = Settings()
```

```env
# .env (never commit to git)
DATABASE_URL=postgresql://user:pass@localhost/mydb
SECRET_KEY=your-very-secret-key-at-least-32-chars
DEBUG=false
CORS_ORIGINS=["https://myapp.com"]
```

### Docker

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies first (caching layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY ./app ./app

EXPOSE 8000

# Production: use multiple workers, no --reload
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

```yaml
# docker-compose.yml
version: "3.9"
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db/mydb
      - SECRET_KEY=your-secret-key
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_USER:     user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB:       mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

```bash
# Build and run
docker build -t my-api .
docker run -p 8000:8000 my-api

# With compose
docker-compose up --build
docker-compose up -d   # detached mode
```

### Gunicorn + Uvicorn Workers

```bash
# Install
pip install gunicorn

# Run with multiple Uvicorn workers (recommended for production)
gunicorn app.main:app \
    --workers 4 \
    --worker-class uvicorn.workers.UvicornWorker \
    --bind 0.0.0.0:8000 \
    --timeout 120 \
    --keepalive 5 \
    --log-level info
```

### Nginx Reverse Proxy

```nginx
# /etc/nginx/sites-available/myapi
server {
    listen 80;
    server_name myapi.com;

    location / {
        proxy_pass         http://127.0.0.1:8000;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

---

## 23. Performance & Caching

High-performance APIs avoid redundant computation and reduce database load by caching results.

```bash
pip install redis fastapi-cache2
```

```python
from fastapi import FastAPI
from fastapi_cache import FastAPICache
from fastapi_cache.backends.redis import RedisBackend
from fastapi_cache.decorator import cache
from redis import asyncio as aioredis

app = FastAPI()

@app.on_event("startup")
async def startup():
    redis = aioredis.from_url("redis://localhost")
    FastAPICache.init(RedisBackend(redis), prefix="fastapi-cache")

# Cache a slow endpoint for 60 seconds
@app.get("/expensive-data")
@cache(expire=60)
async def get_expensive_data():
    import asyncio
    await asyncio.sleep(2)   # simulate slow DB query
    return {"data": "expensive result", "cached": True}

# Manual cache with Redis
import json
import redis

r = redis.Redis(host="localhost", port=6379, db=0)

@app.get("/products/{product_id}")
async def get_product(product_id: int):
    cache_key = f"product:{product_id}"

    # Try cache first
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)

    # Cache miss — fetch from DB
    product = {"id": product_id, "name": "Widget", "price": 9.99}

    # Store in cache for 5 minutes
    r.setex(cache_key, 300, json.dumps(product))

    return product

# Response compression
from fastapi.middleware.gzip import GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)

# Database connection pooling
from sqlalchemy import create_engine
engine = create_engine(
    DATABASE_URL,
    pool_size=10,          # keep 10 connections open
    max_overflow=20,       # allow 20 extra when busy
    pool_pre_ping=True,    # verify connections are alive before using
    pool_recycle=3600      # recycle connections every hour
)
```

---

## 24. Security Best Practices

Security is not optional — follow these practices in every production FastAPI application.

```python
from fastapi import FastAPI, Request
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded
import secrets

app = FastAPI()

# 1. HTTPS redirect — force all traffic to HTTPS
app.add_middleware(HTTPSRedirectMiddleware)

# 2. Trusted hosts — reject requests with unexpected Host headers
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["myapi.com", "*.myapi.com"])

# 3. Rate limiting — prevent abuse and DDoS
limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/api/data")
@limiter.limit("100/minute")   # max 100 requests per minute per IP
async def get_data(request: Request):
    return {"data": "ok"}

# 4. Security headers middleware
@app.middleware("http")
async def security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"]    = "nosniff"
    response.headers["X-Frame-Options"]           = "DENY"
    response.headers["X-XSS-Protection"]          = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["Referrer-Policy"]           = "strict-origin-when-cross-origin"
    return response

# 5. Secrets — use cryptographically secure random values
secret_key = secrets.token_hex(32)   # 64-char hex string

# 6. Input sanitisation — always use Pydantic models, never raw input in SQL
# BAD:
# db.execute(f"SELECT * FROM users WHERE id = {user_id}")
# GOOD:
# db.execute(select(User).filter(User.id == user_id))  ← parameterised

# 7. Sensitive data — never log passwords, tokens, or PII
import logging
class SensitiveDataFilter(logging.Filter):
    def filter(self, record):
        msg = str(record.getMessage())
        for field in ["password", "token", "secret", "key"]:
            if field in msg.lower():
                record.msg = "[REDACTED SENSITIVE DATA]"
        return True
```

---

## 🚀 Next Steps

You've covered FastAPI from first route to production-ready deployment — now build something real!

- 🔧 **Build a full project** — combine routing, DB, auth, background tasks, and testing into a complete API (e.g., a blog API, task manager, or e-commerce backend)
- 📖 **Official documentation** — [fastapi.tiangolo.com](https://fastapi.tiangolo.com) is world-class — bookmark it
- 🧪 **Write tests first** — practice TDD: write the test, watch it fail, write the code, watch it pass
- 🐳 **Deploy something** — take your project through Docker → Compose → cloud (Railway, Render, or AWS)
- 🔌 **Explore integrations** — Alembic (DB migrations), Celery (task queues), SQLModel (Pydantic + SQLAlchemy unified)
- 💬 **Open a GitHub Discussion** — found an error, have a better pattern, or want to add a topic? All contributions welcome!
- ⭐ **Star the repo** — if these notes helped you, a star helps others find this resource

---

<div align="center">

Made with ⚡ by [Karthik Boodidha](https://www.linkedin.com/in/karthik-boodidha)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthik-boodidha)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Karthik-1221)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B35?style=flat-square&logo=codeforces&logoColor=white)](https://codebasics.io/portfolio/Karthik-Boodidha)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/boodidhakarthik)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@learndatasciencewithkarthik)

</div>
