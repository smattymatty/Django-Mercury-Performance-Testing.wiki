# API Reference

Django Mercury provides a comprehensive suite of classes for performance testing Django applications. This reference documents the main public APIs.

## Core Test Classes

Django Mercury provides two main test case classes that implement the two-phase performance testing workflow:

### 1. [DjangoMercuryAPITestCase](DjangoMercuryAPITestCase)
**Investigation Phase (Temporary)**
- Automatically discovers performance issues
- Provides educational guidance
- Shows optimization suggestions
- No manual assertions needed

### 2. [DjangoPerformanceAPITestCase](DjangoPerformanceAPITestCase)  
**Documentation Phase (Permanent)**
- Explicit performance assertions
- Production-ready tests
- CI/CD integration
- Manual control over monitoring

### Supporting Classes and Modules

The framework includes many supporting classes and utilities:
- `EnhancedPerformanceMonitor` - Core monitoring functionality
- `PerformanceMetrics` - Performance metrics data structures
- `monitor_django_view()` - Context manager for monitoring
- Configuration classes for thresholds and profiles
- CLI tools and plugin system
- Educational components for learning

## Module Structure

```
django_mercury/
├── __init__.py                    # Package initialization and exports
├── python_bindings/               # Core Python bindings
│   ├── django_integration_mercury.py  # DjangoMercuryAPITestCase
│   ├── django_integration.py          # DjangoPerformanceAPITestCase
│   ├── monitor.py                     # Performance monitoring
│   ├── metrics.py                     # Metrics data structures
│   ├── investigative_monitor.py       # Investigation workflow
│   ├── django_hooks.py                # Django signal integration
│   └── constants.py                   # Configuration constants
├── cli/                           # Command-line interface
│   ├── mercury_test.py           # Main CLI entry point
│   ├── plugins/                  # Plugin system
│   │   ├── plugin_manager.py     # Plugin loading and management
│   │   ├── base.py              # Base plugin classes
│   │   └── learn/                # Educational plugin
│   └── config/                   # Configuration management
│       └── config_manager.py     # Config file handling
└── educational/                   # Educational components
    ├── quiz_system.py            # Quiz functionality
    ├── progress_tracker.py       # Progress tracking
    └── interactive_ui.py         # Interactive interface
```

## Import Examples

### Basic Usage
```python
from django_mercury import DjangoMercuryAPITestCase

class MyTests(DjangoMercuryAPITestCase):
    def test_performance(self):
        response = self.client.get('/api/users/')
        # Performance automatically monitored
```

### Production Testing
```python
from django_mercury import DjangoPerformanceAPITestCase
from django_mercury import monitor_django_view

class MyTests(DjangoPerformanceAPITestCase):
    def test_with_assertions(self):
        with monitor_django_view("UserList") as monitor:
            response = self.client.get('/api/users/')
        
        self.assertResponseTimeLess(monitor, 100)
        self.assertQueriesLess(monitor, 10)
```

### Direct Monitoring
```python
from django_mercury.python_bindings.monitor import EnhancedPerformanceMonitor

monitor = EnhancedPerformanceMonitor("operation_name")
with monitor:
    # Your code here
    pass

print(monitor.metrics)
```

## Two-Phase Workflow

Django Mercury follows a two-phase workflow for performance optimization:

### Phase 1: Investigation (Temporary)
Use `DjangoMercuryAPITestCase` to:
- Automatically discover performance issues
- Get educational guidance
- Understand problem severity
- Receive optimization suggestions

### Phase 2: Documentation (Permanent)
Use `DjangoPerformanceAPITestCase` to:
- Add specific performance assertions
- Document performance requirements
- Create production-ready tests
- Enforce performance standards

## Performance Grades

Mercury uses a letter-grade system to score performance:

| Grade | Score Range | Description |
|-------|------------|-------------|
| **S** | 95-100 | Perfect performance |
| **A+** | 90-94 | Excellent |
| **A** | 80-89 | Very good |
| **B** | 70-79 | Good |
| **C** | 60-69 | Acceptable |
| **D** | 50-59 | Poor |
| **F** | 0-49 | Failing |

## Configuration

### Global Configuration
```python
class MyTests(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.configure_mercury(
            enabled=True,
            auto_scoring=True,
            educational_guidance=True
        )
        cls.set_performance_thresholds({
            'response_time_ms': 100,
            'query_count_max': 10,
            'memory_overhead_mb': 20
        })
```

### Per-Test Configuration
```python
def test_expensive_operation(self):
    self.set_test_performance_thresholds({
        'response_time_ms': 500,  # Allow more time
        'query_count_max': 30      # Allow more queries
    })
    
    response = self.client.get('/api/expensive/')
```

### Context Manager Configuration
```python
def test_with_override(self):
    with self.mercury_override_thresholds({'query_count_max': 50}):
        response = self.client.get('/api/complex/')
```

## Common Patterns

### N+1 Query Detection
Mercury automatically detects N+1 query patterns:
```python
class MyTests(DjangoMercuryAPITestCase):
    def test_user_list(self):
        response = self.client.get('/api/users/')
        # Mercury will detect if you're making N+1 queries
        # and suggest using select_related() or prefetch_related()
```

### Operation Type Detection
Mercury intelligently detects operation types:
- `list_view` - Multiple items
- `detail_view` - Single item
- `create_view` - Creating items
- `update_view` - Updating items
- `delete_view` - Deleting items
- `search_view` - Searching/filtering

### Educational Mode
Mercury provides educational guidance:
```python
# When tests fail, Mercury explains:
# - What went wrong
# - Why it matters
# - How to fix it
# - Links to documentation
```

## Plugin System

Mercury supports plugins for extensibility:

```python
# List available plugins
mercury-test --list-plugins

# Run with specific plugin
mercury-test --wizard  # Interactive test selection
mercury-test --learn   # Educational mode
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DJANGO_MERCURY_ENABLED` | Enable/disable Mercury | `true` |
| `DJANGO_MERCURY_CONFIG` | Config file path | `mercury.yaml` |
| `MERCURY_EDU_LEVEL` | Education level | `intermediate` |
| `FORCE_COLOR` | Force colored output | `auto` |

## Error Handling

Mercury provides detailed error messages:
```python
# Performance threshold exceeded
PerformanceThresholdExceeded: Response time 250ms > 100ms
    Fix: Add database indexes or implement caching
    
# N+1 queries detected
N1QueryDetected: 50 similar queries detected
    Fix: Use select_related('profile') or prefetch_related('tags')
```

## Best Practices

1. **Start with Investigation**: Use `DjangoMercuryAPITestCase` first
2. **Fix Issues**: Address discovered performance problems
3. **Switch to Documentation**: Use `DjangoPerformanceAPITestCase` for production
4. **Set Realistic Thresholds**: Base on actual requirements
5. **Monitor Trends**: Track performance over time
6. **Use Educational Features**: Learn from Mercury's guidance

## See Also

- [Quick Start Guide](Quick-Start)
- [Understanding Reports](Understanding-Reports)
- [Workflow Best Practices](Workflow-Best-Practices)
- [Plugin Development](Plugin-Development)