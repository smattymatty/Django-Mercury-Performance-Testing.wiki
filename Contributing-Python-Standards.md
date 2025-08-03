# Contributing Python Standards

Code style and standards for Python contributions to Django Mercury.

## Philosophy

Django Mercury Python code should be:
- **Clear**: Easy to understand for developers worldwide
- **Consistent**: Following established Python conventions
- **Tested**: Comprehensive test coverage with performance focus
- **Documented**: Self-explaining with helpful docstrings
- **Inclusive**: Accessible to developers of all experience levels

## Code Formatting

### **Black (Code Formatter)**
```bash
# Format all code
black django_mercury/

# Check formatting
black --check django_mercury/

# Format specific file  
black django_mercury/python_bindings/monitor.py
```

**Configuration** (pyproject.toml):
```toml
[tool.black]
line-length = 100
target-version = ['py38', 'py39', 'py310', 'py311', 'py312']
```

### **Import Organization (isort)**
```bash
# Sort imports
isort django_mercury/

# Check import order
isort --check-only django_mercury/
```

**Import Order**:
```python
# 1. Standard library
import os
import sys
from typing import Optional, Dict

# 2. Django/DRF
from django.test import TestCase
from rest_framework.test import APITestCase

# 3. Third-party
import psutil
from memory_profiler import profile

# 4. Local imports
from django_mercury.python_bindings.monitor import EnhancedPerformanceMonitor
from .colors import EduLiteColorScheme
```

## Code Structure

### **Class Design**
```python
class EnhancedPerformanceMonitor:
    """Monitor Django application performance with detailed metrics.
    
    Provides comprehensive performance tracking including:
    - Response time measurement
    - Database query analysis  
    - Memory usage profiling
    - N+1 query detection
    
    Example:
        with EnhancedPerformanceMonitor() as monitor:
            response = client.get('/api/users/')
            
        print(f"Response time: {monitor.response_time:.2f}ms")
    """
    
    def __init__(self, operation_name: str = "unknown") -> None:
        """Initialize performance monitor.
        
        Args:
            operation_name: Human-readable name for the operation being monitored
        """
        self.operation_name = operation_name
        self._start_time: Optional[float] = None
        self._metrics: Dict[str, Any] = {}
```

### **Function Design**
```python
def analyze_query_patterns(
    queries: List[Dict[str, Any]], 
    threshold: int = 5
) -> Dict[str, Any]:
    """Analyze database queries for N+1 patterns and performance issues.
    
    Args:
        queries: List of query dictionaries with 'sql' and 'time' keys
        threshold: Minimum number of similar queries to trigger N+1 detection
        
    Returns:
        Dictionary containing:
        - 'n_plus_one_detected': Boolean indicating if N+1 pattern found
        - 'severity': String severity level ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL')
        - 'recommendations': List of optimization suggestions
        - 'similar_queries': Groups of similar queries
        
    Raises:
        ValueError: If queries list is empty or malformed
        
    Example:
        >>> queries = [{'sql': 'SELECT * FROM users WHERE id = 1', 'time': 0.01}]
        >>> result = analyze_query_patterns(queries)
        >>> print(result['n_plus_one_detected'])
        False
    """
    if not queries:
        raise ValueError("Queries list cannot be empty")
        
    # Implementation here
    return {
        'n_plus_one_detected': False,
        'severity': 'LOW', 
        'recommendations': [],
        'similar_queries': []
    }
```

## Type Hints and mypy Compliance

### **Strict Type Hints Required**

All Django Mercury Python code MUST pass mypy with strict settings. Type hints are mandatory for all functions, methods, and class attributes.

**mypy Configuration** (pyproject.toml):
```toml
[tool.mypy]
strict = true
warn_unused_ignores = true
warn_redundant_casts = true
warn_unused_configs = true
disallow_any_generics = true
disallow_subclassing_any = true
disallow_untyped_calls = true
disallow_untyped_defs = true
disallow_incomplete_defs = true
check_untyped_defs = true
disallow_untyped_decorators = true
no_implicit_optional = true
warn_return_any = true
show_error_codes = true
```

**Required Type Annotations:**
```python
from typing import (
    Optional, Dict, List, Union, Any, Callable, Protocol, 
    TypeVar, Generic, ClassVar, Final, Literal, overload
)
from typing_extensions import TypedDict, NotRequired  # For compatibility
from collections.abc import Iterator, Iterable
import typing

# All function parameters and return types must be annotated
def monitor_django_view(
    operation_name: str,
    timeout: Optional[float] = None,
    enable_memory_tracking: bool = True
) -> EnhancedPerformanceMonitor:
    """Monitor Django view performance."""
    
# All class attributes must be annotated
class PerformanceMetrics:
    response_time: float
    query_count: int
    memory_usage: float
    n_plus_one_detected: bool
    operation_type: Literal['view', 'model', 'serializer', 'query']
    
    # Class variables must use ClassVar
    default_thresholds: ClassVar[Dict[str, float]] = {
        'response_time': 100.0,
        'query_count': 10.0
    }
    
    def __init__(self, operation_name: str) -> None:
        self.operation_name: Final[str] = operation_name
        self._metrics: Dict[str, Union[int, float]] = {}

# Use TypedDict for structured dictionaries
class QueryDict(TypedDict):
    sql: str
    time: float
    params: List[Any]
    query_type: NotRequired[str]  # Optional field

# Protocol for duck typing
class PerformanceMonitorProtocol(Protocol):
    def start_monitoring(self) -> None: ...
    def stop_monitoring(self) -> Dict[str, Any]: ...
    def get_metrics(self) -> PerformanceMetrics: ...

# Generic types for reusable components
T = TypeVar('T')
class MercuryBuffer(Generic[T]):
    def __init__(self, capacity: int) -> None:
        self._items: List[T] = []
        self._capacity: Final[int] = capacity
    
    def add(self, item: T) -> None:
        """Add item to buffer."""
        if len(self._items) >= self._capacity:
            self._items.pop(0)
        self._items.append(item)
    
    def get_all(self) -> List[T]:
        """Get all items in buffer."""
        return self._items.copy()
```

### **Type Checking Requirements**

**All code must pass mypy strict mode before submission:**

```bash
# Run mypy on entire codebase (must pass with zero errors)
mypy django_mercury/

# Check specific module with verbose output
mypy --strict django_mercury/python_bindings/monitor.py

# Generate mypy report
mypy --html-report mypy_report django_mercury/

# Check for unused type ignores
mypy --warn-unused-ignores django_mercury/
```

**Common Type Patterns:**

```python
# Proper exception handling with types
from typing import Type, TypeGuard

def handle_performance_error(
    error: Exception, 
    error_type: Type[Exception]
) -> bool:
    """Handle performance monitoring errors."""
    return isinstance(error, error_type)

# Type guards for runtime type checking
def is_query_dict(obj: Any) -> TypeGuard[QueryDict]:
    """Check if object is a valid QueryDict."""
    return (
        isinstance(obj, dict) and
        'sql' in obj and
        'time' in obj and
        isinstance(obj['sql'], str) and
        isinstance(obj['time'], (int, float))
    )

# Overloaded functions for different return types
@overload
def get_metric(name: Literal['response_time']) -> float: ...

@overload
def get_metric(name: Literal['query_count']) -> int: ...

@overload
def get_metric(name: str) -> Union[int, float]: ...

def get_metric(name: str) -> Union[int, float]:
    """Get metric value by name."""
    # Implementation here
    pass

# Proper async typing
from typing import Awaitable, Coroutine

async def async_monitor_performance(
    operation_name: str
) -> PerformanceMetrics:
    """Monitor performance asynchronously."""
    # Implementation here
    pass

# Context manager typing
from typing import ContextManager
from contextlib import contextmanager

@contextmanager
def performance_context(name: str) -> Iterator[PerformanceMetrics]:
    """Context manager for performance monitoring."""
    metrics = PerformanceMetrics(name)
    try:
        yield metrics
    finally:
        metrics.finalize()
```

**Type Checking in CI/CD:**

All pull requests must pass:
```bash
# These commands must return exit code 0
mypy django_mercury/ --strict
pyright django_mercury/  # Optional: additional type checker
```

## Testing Standards

### **Test Structure**
```python
import unittest
from unittest.mock import patch, MagicMock
from django.test import TestCase
from django_mercury import DjangoMercuryAPITestCase

class TestPerformanceMonitoring(TestCase):
    """Test performance monitoring functionality."""
    
    def setUp(self) -> None:
        """Set up test fixtures."""
        self.monitor = EnhancedPerformanceMonitor("test_operation")
        
    def test_response_time_measurement(self) -> None:
        """Test that response time is measured accurately."""
        # Arrange
        expected_min_time = 0.001  # 1ms minimum
        
        # Act
        with self.monitor:
            time.sleep(0.01)  # 10ms operation
            
        # Assert
        self.assertGreaterEqual(self.monitor.response_time, expected_min_time)
        self.assertLess(self.monitor.response_time, 0.1)  # Should be under 100ms
        
    @patch('django_mercury.python_bindings.monitor.psutil')
    def test_memory_monitoring_with_mock(self, mock_psutil: MagicMock) -> None:
        """Test memory monitoring with mocked psutil."""
        # Arrange
        mock_psutil.Process.return_value.memory_info.return_value.rss = 1024 * 1024  # 1MB
        
        # Act
        memory_usage = self.monitor._get_memory_usage()
        
        # Assert
        self.assertEqual(memory_usage, 1.0)  # 1MB in MB units
        mock_psutil.Process.assert_called_once()

class TestNPlusOneDetection(DjangoMercuryAPITestCase):
    """Integration tests for N+1 query detection."""
    
    @classmethod
    def setUpClass(cls) -> None:
        """Set up test class with Mercury configuration."""
        super().setUpClass()
        cls.configure_mercury(
            enabled=True,
            auto_scoring=False,  # Manual scoring for testing
            educational_guidance=False  # Cleaner test output
        )
    
    def test_detects_n_plus_one_pattern(self) -> None:
        """Test that N+1 queries are properly detected."""
        # This test would create actual N+1 scenario
        # and verify Mercury detects it
        pass
```

### **Performance Testing**
```python
class TestPerformanceOfPerformanceTesting(unittest.TestCase):
    """Meta-tests: test that our performance testing is performant."""
    
    def test_monitoring_overhead_is_minimal(self) -> None:
        """Test that performance monitoring adds <2% overhead."""
        # Baseline measurement
        start_time = time.perf_counter()
        self._dummy_operation()
        baseline_time = time.perf_counter() - start_time
        
        # Monitored measurement
        with EnhancedPerformanceMonitor() as monitor:
            start_time = time.perf_counter()
            self._dummy_operation()
            monitored_time = time.perf_counter() - start_time
            
        # Assert overhead is minimal
        overhead_ratio = (monitored_time - baseline_time) / baseline_time
        self.assertLess(overhead_ratio, 0.02, "Monitoring overhead should be <2%")
        
    def _dummy_operation(self) -> None:
        """Simulate typical Django operation."""
        for _ in range(1000):
            _ = {"key": "value", "number": 42}
```

## Documentation Standards

### **Docstring Format (Google Style)**
```python
def calculate_performance_score(
    response_time: float,
    query_count: int, 
    memory_usage: float,
    weights: Optional[Dict[str, float]] = None
) -> Dict[str, Any]:
    """Calculate overall performance score based on multiple metrics.
    
    Uses a weighted scoring algorithm to combine response time, query count,
    and memory usage into a single performance score with letter grade.
    
    Args:
        response_time: Response time in milliseconds
        query_count: Number of database queries executed
        memory_usage: Memory usage in megabytes
        weights: Optional custom weights for each metric. Defaults to
            {'response_time': 0.4, 'query_count': 0.4, 'memory': 0.2}
    
    Returns:
        Dictionary containing:
            score: Numerical score (0-100)
            grade: Letter grade (S, A+, A, B, C, D, F)
            breakdown: Per-metric scores
            recommendations: List of improvement suggestions
    
    Raises:
        ValueError: If any metric is negative or weights don't sum to 1.0
        
    Example:
        >>> score = calculate_performance_score(50.0, 5, 20.0)
        >>> print(f"Grade: {score['grade']}")
        Grade: A
        
    Note:
        Scoring algorithm is designed for educational purposes, providing
        clear feedback on what constitutes good performance.
    """
```

### **Module Documentation**
```python
"""Performance monitoring module for Django applications.

This module provides comprehensive performance testing capabilities including:
- Response time measurement with statistical analysis
- Database query monitoring and N+1 detection  
- Memory usage profiling and leak detection
- Performance scoring with educational feedback

The module follows the 80/20 Human-in-the-Loop principle:
- 80% automated monitoring and analysis
- 20% human understanding and optimization decisions

Classes:
    EnhancedPerformanceMonitor: Main monitoring class
    PerformanceMetrics: Data class for performance data
    QueryAnalyzer: Database query analysis engine
    
Functions:
    monitor_django_view: Context manager for view monitoring
    analyze_query_patterns: N+1 query detection
    calculate_performance_score: Educational scoring system

Example:
    Basic usage for Django testing:
    
    >>> from django_mercury import DjangoMercuryAPITestCase
    >>> 
    >>> class MyAPITestCase(DjangoMercuryAPITestCase):
    ...     def test_performance(self):
    ...         response = self.client.get('/api/users/')
    ...         # Performance automatically monitored and reported
"""
```

## Error Handling

### **Exception Design**
```python
class MercuryPerformanceError(Exception):
    """Base exception for Django Mercury performance testing."""
    pass

class MonitoringError(MercuryPerformanceError):
    """Raised when performance monitoring fails."""
    
    def __init__(self, message: str, operation_name: str, details: Optional[Dict] = None):
        self.operation_name = operation_name
        self.details = details or {}
        super().__init__(f"Monitoring failed for '{operation_name}': {message}")

class ThresholdExceededError(MercuryPerformanceError):
    """Raised when performance thresholds are exceeded."""
    
    def __init__(self, metric_name: str, actual: float, threshold: float):
        self.metric_name = metric_name
        self.actual = actual
        self.threshold = threshold
        super().__init__(
            f"{metric_name} threshold exceeded: {actual} > {threshold}"
        )
```

### **Error Handling Patterns**
```python
def monitor_performance(operation_name: str) -> EnhancedPerformanceMonitor:
    """Create performance monitor with proper error handling."""
    try:
        monitor = EnhancedPerformanceMonitor(operation_name)
        return monitor
    except ImportError as e:
        # Graceful fallback for missing dependencies
        logger.warning(f"Performance monitoring disabled: {e}")
        return MockPerformanceMonitor(operation_name)
    except Exception as e:
        # Log unexpected errors but don't break user's tests
        logger.error(f"Performance monitoring failed: {e}")
        return MockPerformanceMonitor(operation_name)

# Usage with context manager
def analyze_with_error_handling(queries: List[Dict]) -> Dict[str, Any]:
    """Analyze queries with comprehensive error handling."""
    if not queries:
        return {'error': 'No queries provided', 'n_plus_one_detected': False}
        
    try:
        return _perform_analysis(queries)
    except ValueError as e:
        logger.warning(f"Query analysis failed: {e}")
        return {'error': str(e), 'n_plus_one_detected': False}
    except Exception as e:
        logger.error(f"Unexpected error in query analysis: {e}")
        return {'error': 'Analysis failed', 'n_plus_one_detected': False}
```

## Performance Guidelines

### **Efficiency Patterns**
```python
# ✅ Good: Use generators for large datasets
def process_large_query_log(queries: Iterable[Dict]) -> Iterator[Dict]:
    """Process queries efficiently using generators."""
    for query in queries:
        if query['time'] > 0.1:  # Only process slow queries
            yield analyze_single_query(query)

# ✅ Good: Cache expensive computations
from functools import lru_cache

@lru_cache(maxsize=128)
def calculate_query_hash(sql: str) -> str:
    """Cache query hash calculations."""
    return hashlib.md5(sql.encode()).hexdigest()

# ❌ Avoid: Loading everything into memory
def bad_process_queries(queries: List[Dict]) -> List[Dict]:
    """Don't do this - loads everything at once."""
    return [expensive_analysis(q) for q in queries]  # Memory explosion!
```

### **Threading Considerations**
```python
import threading
from typing import ClassVar

class ThreadSafePerformanceMonitor:
    """Thread-safe performance monitoring."""
    
    _lock: ClassVar[threading.Lock] = threading.Lock()
    _instances: ClassVar[Dict[int, 'ThreadSafePerformanceMonitor']] = {}
    
    def __init__(self, operation_name: str):
        self.operation_name = operation_name
        self.thread_id = threading.get_ident()
        
        with self._lock:
            self._instances[self.thread_id] = self
            
    def cleanup(self) -> None:
        """Clean up thread-local state."""
        with self._lock:
            self._instances.pop(self.thread_id, None)
```

## Code Quality Tools

### **Linting Configuration**
```bash
# Run all quality checks
ruff check django_mercury/
black --check django_mercury/
mypy django_mercury/
isort --check-only django_mercury/
```

**ruff configuration** (pyproject.toml):
```toml
[tool.ruff]
target-version = "py38"
line-length = 100
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings  
    "F",   # pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]
ignore = [
    "E501",  # line too long (handled by black)
    "B008",  # do not perform function calls in argument defaults
]
```

## Inclusive Coding

### **Clear Variable Names**

**Write code that developers worldwide can understand:**

```python
# Good: Clear names that translate well
user_query_count = 5
database_connection_timeout = 30.0
n_plus_one_threshold = 10
performance_score_calculation_weights = {'time': 0.4, 'queries': 0.4, 'memory': 0.2}

# Avoid: Unclear abbreviations that confuse developers
uqc = 5  # What does this mean?
dct = 30.0  # Database connection timeout? Dictionary?
npo_thresh = 10  # Not obvious to non-native English speakers
wts = {'t': 0.4, 'q': 0.4, 'm': 0.2}  # Impossible to understand
```

**Inclusive Naming Guidelines:**

```python
# Use descriptive names that help all developers
def calculate_database_query_performance(
    queries: List[QueryDict],
    response_time_milliseconds: float,
    memory_usage_megabytes: float
) -> Dict[str, Any]:
    """Calculate performance score from database and response metrics."""
    
# Avoid technical jargon without explanation
def calc_perf_score(q: List[Any], rt: float, mem: float) -> Dict[str, Any]:
    """Bad: abbreviated names are hard to understand."""

# Use consistent terminology throughout codebase
CLASS_PERFORMANCE_THRESHOLDS = {
    'response_time_ms': 100.0,
    'query_count_max': 10,
    'memory_usage_mb': 50.0
}

# Avoid mixing naming styles in same codebase
class_perf_thresholds = {  # Inconsistent with above
    'respTime': 100.0,       # Mixed camelCase
    'maxQueries': 10,        # Different abbreviation style
    'memMB': 50.0           # Inconsistent units
}
```

### **Educational Comments**

**Write comments that teach Django performance concepts:**

```python
def optimize_query_patterns(queries: List[QueryDict]) -> List[str]:
    """Generate optimization suggestions for database queries.
    
    Analyzes query patterns to provide actionable advice for developers
    learning Django ORM optimization techniques.
    """
    suggestions: List[str] = []
    
    # Group similar queries to detect N+1 patterns
    # N+1 problem: Run 1 query + N additional queries for related data
    # Example: Get users, then get profile for each user separately
    query_groups = _group_similar_queries(queries)
    
    for group in query_groups:
        if len(group) > N_PLUS_ONE_THRESHOLD:  # Default: 12 similar queries
            # Django solutions for N+1 problems:
            # - select_related(): Join related objects in single query
            # - prefetch_related(): Fetch related objects in separate optimized queries
            suggestions.append(
                f"Found {len(group)} similar queries. "
                f"Consider using select_related() or prefetch_related() "
                f"to reduce database queries."
            )
    
    return suggestions

def calculate_memory_efficiency_score(
    current_memory_mb: float, 
    baseline_memory_mb: float
) -> float:
    """Calculate memory efficiency score for educational feedback.
    
    Helps students understand memory usage in their Django applications.
    Lower memory usage gets higher scores.
    """
    # Memory efficiency calculation:
    # - Baseline memory: Django app with no extra memory usage
    # - Current memory: App memory during operation
    # - Score: Higher score means more efficient memory usage
    
    if baseline_memory_mb <= 0:
        # Defensive programming: prevent division by zero
        return 0.0
    
    memory_overhead_ratio = current_memory_mb / baseline_memory_mb
    
    # Score calculation:
    # - 1.0 ratio (no overhead) = 100 points
    # - 2.0 ratio (double memory) = 50 points
    # - Higher ratios get lower scores
    efficiency_score = max(0.0, 100.0 * (2.0 - memory_overhead_ratio))
    
    return min(100.0, efficiency_score)  # Cap at 100 points
```

**Comment Guidelines:**

```python
# Good: Explain the "why" and educational context
def detect_n_plus_one_queries(queries: List[QueryDict]) -> bool:
    """Detect N+1 query patterns in Django applications.
    
    N+1 queries happen when you fetch a list of objects,
    then fetch related data for each object separately.
    This creates 1 + N database queries instead of 1 or 2.
    """
    # Implementation details...

# Avoid: Comments that just repeat the code
def detect_n_plus_one_queries(queries: List[QueryDict]) -> bool:
    """Detect N+1 queries."""
    # Loop through queries
    # Check if N+1 pattern
    # Return true if found
```

## Language and Translation Considerations

**Write Python code that works for developers worldwide:**

### **Simple English in Code**
```python
# Good: Simple words that translate well
def start_performance_monitoring() -> None:
    """Start monitoring Django application performance."""
    
def stop_performance_monitoring() -> PerformanceReport:
    """Stop monitoring and create performance report."""

# Avoid: Idioms and complex phrases in code
def kick_off_perf_tracking() -> None:  # "kick off" doesn't translate well
    """Fire up the performance monitoring engine."""

def wrap_up_monitoring() -> PerformanceReport:  # "wrap up" is unclear
    """Wind down the perf tracker and generate report."""
```

### **Consistent Terminology**
```python
# Use the same terms throughout the codebase
QUERY_ANALYSIS_THRESHOLD = 12
QUERY_SIMILARITY_MINIMUM = 0.8
QUERY_OPTIMIZATION_SUGGESTIONS = [
    "Use select_related() for foreign key relationships",
    "Use prefetch_related() for many-to-many relationships"
]

# Avoid mixing terms for the same concept
SQL_ANALYSIS_LIMIT = 12      # Different word: "analysis" vs "query"
DB_QUERY_SIMILARITY_MIN = 0.8  # Different abbreviation: "DB" vs "QUERY"
SQL_OPTIMIZATION_TIPS = []   # Different word: "tips" vs "suggestions"
```

---

**Following these standards helps ensure Django Mercury remains accessible, maintainable, and educational for developers worldwide.**

*Next: [Contributing C Standards](Contributing-C-Standards)*