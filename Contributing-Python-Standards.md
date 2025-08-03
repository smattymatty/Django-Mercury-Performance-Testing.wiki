# 🐍 Contributing Python Standards

Code style and standards for Python contributions to Django Mercury.

## 🎯 Philosophy

Django Mercury Python code should be:
- **Clear**: Easy to understand for developers worldwide
- **Consistent**: Following established Python conventions
- **Tested**: Comprehensive test coverage with performance focus
- **Documented**: Self-explaining with helpful docstrings
- **Inclusive**: Accessible to developers of all experience levels

## 📏 Code Formatting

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

## 🏗️ Code Structure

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

## 🔍 Type Hints

### **Required Type Hints**
```python
from typing import Optional, Dict, List, Union, Any, Callable, Protocol
from typing_extensions import TypedDict  # For Python < 3.8 compatibility

# Function signatures
def monitor_django_view(
    operation_name: str,
    timeout: Optional[float] = None
) -> EnhancedPerformanceMonitor:
    """Monitor Django view performance."""
    
# Class attributes
class PerformanceMetrics:
    response_time: float
    query_count: int
    memory_usage: float
    n_plus_one_detected: bool
    
# Complex types
QueryDict = TypedDict('QueryDict', {
    'sql': str,
    'time': float,
    'params': List[Any]
})

# Protocol for duck typing
class PerformanceMonitorProtocol(Protocol):
    def start_monitoring(self) -> None: ...
    def stop_monitoring(self) -> Dict[str, Any]: ...
```

### **Type Checking**
```bash
# Run mypy type checking
mypy django_mercury/

# Check specific module
mypy django_mercury/python_bindings/monitor.py
```

## 🧪 Testing Standards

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

## 📚 Documentation Standards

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

## 🚫 Error Handling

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

## ⚡ Performance Guidelines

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

## 🎯 Code Quality Tools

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

## 🌍 Inclusive Coding

### **Clear Variable Names**
```python
# ✅ Good: Clear, descriptive names
user_query_count = 5
database_connection_timeout = 30.0
n_plus_one_threshold = 10

# ❌ Avoid: Unclear abbreviations
uqc = 5  # What does this mean?
dct = 30.0  # Database connection timeout? Dictionary?
npo_thresh = 10  # Not obvious
```

### **Helpful Comments**
```python
def optimize_query_patterns(queries: List[Dict]) -> List[str]:
    """Generate optimization suggestions for database queries.
    
    This function analyzes query patterns to provide actionable advice
    for developers learning about Django ORM optimization.
    """
    suggestions = []
    
    # Group similar queries to detect N+1 patterns
    # N+1 occurs when you run 1 query + N additional queries for related data
    query_groups = _group_similar_queries(queries)
    
    for group in query_groups:
        if len(group) > 5:  # Threshold for N+1 detection
            # Suggest using select_related() or prefetch_related()
            # These Django ORM methods can eliminate N+1 queries
            suggestions.append(
                f"Consider using select_related() to optimize {len(group)} similar queries"
            )
    
    return suggestions
```

---

**Following these standards helps ensure Django Mercury remains accessible, maintainable, and educational for developers worldwide! 🌍**

*Next: [Contributing C Standards](Contributing-C-Standards)*