# Development Testing Python

Learn how to create, fix, and run tests with the Django Mercury testing system.

## Understanding the Test System

Django Mercury uses a custom test runner that makes testing easier and more educational. The system helps you learn while you test.

### **What Makes Our Testing Special**

**Educational Focus**: Tests teach you Django performance concepts
**Performance Monitoring**: Every test execution is timed and categorized
**Clear Feedback**: Color-coded results help you understand test performance
**Global Accessibility**: Tests work on slow computers and limited internet

## Quick Start

### **Run All Tests**
```bash
python test_runner.py
```

### **Run Tests with Coverage**
```bash
python test_runner.py --coverage
```

### **Run Specific Test Category**
```bash
python test_runner.py --module monitor
```

### **List All Available Tests**
```bash
python test_runner.py --list-modules
```

## Test Performance Categories

The test runner categorizes every test by execution speed:

- **🟢 Fast**: Less than 0.1 seconds (goal for all tests)
- **🟡 Medium**: 0.1 to 0.5 seconds (acceptable)
- **🔴 Slow**: 0.5 to 2 seconds (needs optimization)
- **💀 Critical**: Over 2 seconds (serious problem)

**Target**: Keep all tests in the green zone (under 0.1 seconds)

## Test Structure

Django Mercury organizes tests by functionality:

```
tests/
├── monitor/                    # Performance monitoring tests
├── django_integration/         # Django-specific tests
│   ├── mercury_api/           # DjangoMercuryAPITestCase tests
│   └── performance_api/       # DjangoPerformanceAPITestCase tests
├── hooks/                     # Hook system tests
├── bindings/                  # C extension and Python tests
├── core/                      # Core functionality tests
├── config/                    # Configuration tests
└── integration/               # Full integration tests
```

### **Monitor Tests** (`tests/monitor/`)
Tests for performance monitoring functionality:
- `test_monitor_core.py` - Core monitoring operations
- `test_basic_monitoring.py` - Basic monitoring features
- `test_performance_metrics.py` - Metrics calculations
- `test_scoring_boundaries.py` - Performance scoring

### **Django Integration Tests** (`tests/django_integration/`)
Tests for Django-specific features:
- `test_django_analyzer.py` - Django query analysis
- `test_django_hooks.py` - Django hooks implementation
- `test_django_integration_mercury.py` - Mercury integration
- `test_mercury_config.py` - Configuration management

### **Core Tests** (`tests/core/`)
Tests for basic functionality:
- `test_colors.py` - Color output system
- `test_metrics.py` - Metrics calculations
- `test_validation.py` - Input validation
- `test_thread_safety.py` - Thread safety

### **Bindings Tests** (`tests/bindings/`)
Tests for C extension integration:
- `test_c_extensions.py` - C extension loading
- `test_c_integration_simple.py` - C library integration
- `test_pure_python_fallback.py` - Pure Python fallback

## Writing Your First Test

### **Basic Test Structure**

```python
"""
Test file: tests/core/test_my_feature.py
"""
import unittest
from django_mercury.python_bindings.my_feature import MyFeature

class TestMyFeature(unittest.TestCase):
    """Test my new feature functionality."""
    
    def setUp(self) -> None:
        """Set up test fixtures before each test."""
        self.feature = MyFeature()
    
    def test_basic_functionality(self) -> None:
        """Test that basic functionality works correctly."""
        # Arrange: Set up test data
        input_data = "test_input"
        expected_result = "expected_output"
        
        # Act: Run the code being tested
        result = self.feature.process(input_data)
        
        # Assert: Check the results
        self.assertEqual(result, expected_result)
    
    def test_error_handling(self) -> None:
        """Test that errors are handled correctly."""
        with self.assertRaises(ValueError):
            self.feature.process(None)
```

### **Performance Monitoring Test**

```python
"""
Test performance monitoring features
"""
import unittest
import time
from django_mercury.python_bindings.monitor import EnhancedPerformanceMonitor

class TestPerformanceMonitoring(unittest.TestCase):
    """Test performance monitoring functionality."""
    
    def test_response_time_measurement(self) -> None:
        """Test that response time is measured accurately."""
        monitor = EnhancedPerformanceMonitor("test_operation")
        
        # Start monitoring
        with monitor:
            # Simulate work that takes some time
            time.sleep(0.01)  # 10 milliseconds
        
        # Check that time was measured
        self.assertGreater(monitor.response_time, 0.005)  # At least 5ms
        self.assertLess(monitor.response_time, 0.1)       # Under 100ms
```

### **Django Integration Test**

```python
"""
Test Django Mercury integration
"""
from django_mercury import DjangoMercuryAPITestCase
from django.test import Client

class TestUserAPIPerformance(DjangoMercuryAPITestCase):
    """Test API performance with Mercury monitoring."""
    
    @classmethod
    def setUpClass(cls) -> None:
        """Set up test class with Mercury configuration."""
        super().setUpClass()
        cls.configure_mercury(
            enabled=True,
            auto_scoring=True,
            educational_guidance=True
        )
    
    def test_user_list_performance(self) -> None:
        """Test that user list API performs well."""
        # Mercury automatically monitors this test
        response = self.client.get('/api/users/')
        
        # Standard Django assertions
        self.assertEqual(response.status_code, 200)
        
        # Mercury automatically checks performance
        # and provides educational feedback if thresholds exceeded
```

## Running Tests

### **Basic Test Execution**

```bash
# Run all tests
python test_runner.py

# Run with detailed output
python test_runner.py --verbose

# Run specific test category
python test_runner.py --module core

# Run without timing analysis
python test_runner.py --no-timing
```

### **Coverage Analysis**

```bash
# Run tests with coverage
python test_runner.py --coverage

# This generates:
# - Console coverage report
# - HTML coverage report in htmlcov/
# - Coverage percentage analysis
```

### **C Extension Tests**

```bash
# Run C library integration tests
python test_runner.py --c-tests

# Run all tests (Python + C)
python test_runner.py --all
```

## Understanding Test Output

### **Performance Summary**

When you run tests, you get detailed performance analysis:

```
🚀 Starting Timed Test Run
==================================================
Legend: 🟢 <0.1s | 🟡 0.1-0.5s | 🔴 >0.5s | 💀 >2s
==================================================

🏃 Running: tests.core.test_colors ... 🟢 0.023s ✅
🏃 Running: tests.core.test_metrics ... 🟡 0.156s ✅
🏃 Running: tests.monitor.test_basic ... 🔴 0.678s ✅

📊 PERFORMANCE SUMMARY
Total time: 2.34s
Tests: 47 passed, 0 failed
Average time per test: 0.050s

📦 TIME BY MODULE:
tests.monitor: 1.234s (52.7%)
tests.core: 0.789s (33.7%)
tests.django_integration: 0.317s (13.6%)
```

### **Performance Analytics**

The test runner provides intelligent analysis:

```
🎯 PERFORMANCE ANALYTICS
Test Distribution:
  🟢 Fast (<0.1s): 42 tests (89.4%)
  🟡 Medium (0.1-0.5s): 4 tests (8.5%)
  🔴 Slow (0.5-2s): 1 test (2.1%)

📊 MODULE PERFORMANCE ANALYSIS
Modules with most slow tests:
  1. tests.monitor: 1 slow test (1🔴)

📈 PERFORMANCE INSIGHTS
⚠️  SLOW TESTS NEED OPTIMIZATION:
  1. tests.monitor.test_basic_monitoring: 0.678s

💡 RECOMMENDATION: Focus on optimizing 1 slow test for better performance.
```

## Fixing Slow Tests

### **Common Causes of Slow Tests**

**Database Operations**: Too many database queries
```python
# ❌ Slow: Creates separate query for each user
def test_user_profiles_slow(self):
    users = User.objects.all()
    for user in users:
        profile = user.profile  # Separate query each time

# ✅ Fast: Single query with join
def test_user_profiles_fast(self):
    users = User.objects.select_related('profile').all()
    for user in users:
        profile = user.profile  # No additional query
```

**Time.sleep() Calls**: Remove or reduce sleep times
```python
# ❌ Slow: Unnecessary waiting
def test_with_sleep(self):
    time.sleep(1.0)  # Makes test slow
    result = process_data()

# ✅ Fast: Mock time-dependent operations
@patch('time.sleep')
def test_without_sleep(self, mock_sleep):
    result = process_data()  # Mock removes the delay
```

**Large Data Sets**: Use smaller test data
```python
# ❌ Slow: Processing large amounts of data
def test_data_processing_slow(self):
    data = list(range(10000))  # Large data set
    result = process_data(data)

# ✅ Fast: Use representative small data
def test_data_processing_fast(self):
    data = list(range(10))  # Small but representative
    result = process_data(data)
```

### **Optimization Techniques**

**Use Mocks for External Services**:
```python
from unittest.mock import patch, MagicMock

@patch('requests.get')
def test_api_call(self, mock_get):
    """Test API call without making real HTTP request."""
    mock_get.return_value.json.return_value = {'status': 'success'}
    
    result = my_function_that_calls_api()
    self.assertEqual(result['status'], 'success')
```

**Use In-Memory Databases**:
```python
# In test settings
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': ':memory:',  # In-memory database is faster
    }
}
```

**Minimize Setup and Teardown**:
```python
class TestMyFeature(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        """Set up once for all tests in this class."""
        cls.expensive_setup_object = create_expensive_object()
    
    def setUp(self):
        """Only set up what changes between tests."""
        self.simple_test_data = {"key": "value"}
```

## Creating New Test Categories

### **Add New Test Directory**

1. Create directory under `tests/`:
```bash
mkdir tests/my_new_category/
touch tests/my_new_category/__init__.py
```

2. Add to test runner configuration in `test_runner.py`:
```python
# In get_test_modules() function, add your category:
test_subdirs = [
    'monitor',
    'django_integration/mercury_api',
    'my_new_category',  # Add your category here
    # ... other categories
]
```

3. Create your test files:
```bash
touch tests/my_new_category/test_my_feature.py
```

## Debugging Test Failures

### **Reading Error Messages**

The test runner provides helpful error analysis:

```
❌ ERRORS:
  - tests.core.test_validation: ImportError: No module named 'missing_module'

💡 Hint: Check for syntax errors or missing dependencies in the module
💡 Hint: Make sure the module path is correct and all required packages are installed
```

### **Common Error Patterns**

**Import Errors**:
```python
# Check that all imports are available
try:
    from django_mercury.python_bindings.my_module import MyClass
except ImportError as e:
    print(f"Missing dependency: {e}")
```

**Django Configuration Errors**:
```python
# Ensure Django is properly configured in tests
from django.conf import settings
if not settings.configured:
    settings.configure(
        # Your test settings here
    )
```

**Type Errors with mypy**:
```python
# Add proper type hints to fix mypy errors
def my_function(data: List[Dict[str, Any]]) -> bool:
    """Function with proper type hints."""
    return len(data) > 0
```

## Test Maintenance

### **Keep Tests Fast**

**Monitor test performance**:
```bash
# Regular performance check
python test_runner.py --verbose | grep "🔴\|💀"
```

**Optimize slow tests immediately**:
- Remove unnecessary sleep calls
- Mock external services
- Use smaller test data sets
- Optimize database queries

### **Maintain High Coverage**

**Check coverage regularly**:
```bash
python test_runner.py --coverage
```

**Target coverage levels**:
- **Excellent**: Over 95% coverage
- **Good**: Over 80% coverage  
- **Needs Work**: Under 80% coverage

### **Update Tests When Code Changes**

**When adding new features**:
1. Write tests first (Test-Driven Development)
2. Ensure new code has test coverage
3. Update existing tests if interfaces change

**When fixing bugs**:
1. Write a test that reproduces the bug
2. Fix the bug so the test passes
3. Ensure the fix doesn't break other tests

## Advanced Testing Patterns

### **Testing Performance Metrics**

```python
def test_performance_scoring(self):
    """Test that performance scoring works correctly."""
    metrics = PerformanceMetrics(
        response_time=50.0,  # 50ms
        query_count=5,
        memory_usage=20.0    # 20MB
    )
    
    score = calculate_performance_score(metrics)
    
    # Check score is in expected range
    self.assertGreaterEqual(score, 0.0)
    self.assertLessEqual(score, 100.0)
    
    # Check that good performance gets high score
    self.assertGreater(score, 80.0)  # Should be A or better
```

### **Testing Error Conditions**

```python
def test_handles_invalid_input_gracefully(self):
    """Test that invalid input is handled without crashing."""
    monitor = EnhancedPerformanceMonitor("test")
    
    # Test with None input
    with self.assertRaises(ValueError):
        monitor.process_data(None)
    
    # Test with empty input
    result = monitor.process_data([])
    self.assertEqual(result, [])  # Should return empty, not crash
    
    # Test with malformed input
    with self.assertRaises(ValueError):
        monitor.process_data("not_a_list")
```

### **Testing Thread Safety**

```python
import threading
import time

def test_thread_safety(self):
    """Test that monitor works correctly with multiple threads."""
    monitor = EnhancedPerformanceMonitor("thread_test")
    results = []
    
    def worker_thread():
        with monitor:
            time.sleep(0.01)
        results.append(monitor.response_time)
    
    # Start multiple threads
    threads = []
    for i in range(5):
        thread = threading.Thread(target=worker_thread)
        threads.append(thread)
        thread.start()
    
    # Wait for all threads to complete
    for thread in threads:
        thread.join()
    
    # Check that all threads completed successfully
    self.assertEqual(len(results), 5)
    for result in results:
        self.assertGreater(result, 0.005)  # At least 5ms
```

## Contributing Tests

### **Before Submitting Tests**

1. **Run full test suite**:
```bash
python test_runner.py --all --coverage
```

2. **Check performance**:
- All tests should be 🟢 (under 0.1s)
- No 🔴 or 💀 tests allowed

3. **Check coverage**:
- New code should have test coverage
- Overall coverage should not decrease

4. **Follow naming conventions**:
- Test files: `test_*.py`
- Test classes: `Test*`
- Test methods: `test_*`

### **Test Quality Guidelines**

**Clear test names**:
```python
# ✅ Good: Describes what the test does
def test_calculates_performance_score_correctly_for_fast_response(self):

# ❌ Bad: Unclear what the test does
def test_performance(self):
```

**Independent tests**:
```python
# ✅ Good: Each test is independent
def test_feature_a(self):
    result = my_function("input_a")
    self.assertEqual(result, "expected_a")

def test_feature_b(self):
    result = my_function("input_b") 
    self.assertEqual(result, "expected_b")

# ❌ Bad: Tests depend on each other
def test_setup(self):
    global shared_data
    shared_data = setup_data()

def test_feature(self):
    global shared_data  # Depends on previous test
    result = my_function(shared_data)
```

**Comprehensive test coverage**:
```python
def test_edge_cases(self):
    """Test edge cases and error conditions."""
    # Test empty input
    self.assertEqual(my_function([]), [])
    
    # Test single item
    self.assertEqual(my_function([1]), [1])
    
    # Test large input
    large_input = list(range(1000))
    result = my_function(large_input)
    self.assertEqual(len(result), 1000)
    
    # Test invalid input
    with self.assertRaises(ValueError):
        my_function(None)
```

---

**Following this guide helps you write fast, reliable tests that help Django Mercury remain accessible and educational for developers worldwide.**