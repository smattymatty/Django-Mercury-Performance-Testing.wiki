# Quick Start Guide

Get Django Mercury running in your Django project in under 5 minutes.

## Installation

```bash
pip install django-mercury-performance
```

## Basic Usage

### Option 1: Automatic Monitoring (Recommended for Beginners)

```python
from django_mercury import DjangoMercuryAPITestCase

class UserAPITestCase(DjangoMercuryAPITestCase):
    def test_user_list(self):
        # Mercury automatically monitors this test
        response = self.client.get('/api/users/')
        self.assertEqual(response.status_code, 200)
        # Performance analysis happens automatically!
```

### Option 2: Manual Control (For Experts)

```python
from django_mercury import DjangoPerformanceAPITestCase, monitor_django_view

class AdvancedUserAPITestCase(DjangoPerformanceAPITestCase):
    def test_user_search_performance(self):
        with monitor_django_view("user_search") as monitor:
            response = self.client.get('/api/users/search/?q=john')
        
        # Make specific assertions
        self.assertResponseTimeLess(monitor, 100)  # Under 100ms
        self.assertQueriesLess(monitor, 10)        # Under 10 queries
        self.assertNoNPlusOne(monitor)             # No N+1 problems
```

## What You'll See

When you run your tests, Mercury provides detailed performance feedback:

```
🎨 MERCURY PERFORMANCE DASHBOARD - UserAPITestCase
╭─────────────────────────────────────────────────────────────╮
│ 🚀 Overall Status: EXCELLENT                                │
│ 🎓 Overall Grade: A (87.3/100)                             │
│ 📊 Tests Executed: 3                                       │
│ ⏱️  Avg Response Time: 45.2ms                               │
│ 🧠 Avg Memory Usage: 12.1MB                                │
│ 🗃️  Total Queries: 8 (2.7 avg)                             │
│ ✅ N+1 Issues: None detected                               │
╰─────────────────────────────────────────────────────────────╯
```

## Custom Configuration

```python
class MyPerformanceTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Configure Mercury behavior
        cls.configure_mercury(
            enabled=True,
            auto_scoring=True,
            educational_guidance=True
        )
        
        # Set performance thresholds
        cls.set_performance_thresholds({
            'response_time_ms': 200,    # Max 200ms
            'query_count_max': 15,      # Max 15 queries
            'memory_overhead_mb': 30,   # Max 30MB overhead
        })
```

## Verification

Run your tests to verify Mercury is working:

```bash
python manage.py test
```

You should see Mercury's performance analysis in your test output!

## Next Steps

- **[API Reference](API-Reference)**: Complete API documentation
- **[DjangoMercuryAPITestCase Examples](DjangoMercuryAPITestCase-Examples)**: Beginner-friendly examples  
- **[DjangoPerformanceAPITestCase Examples](DjangoPerformanceAPITestCase-Examples)**: Expert examples
- **[Architecture Overview](Architecture-Overview)**: How Mercury works under the hood

## Need Help?

- **[Getting Help](Getting-Help)**: Where to ask questions
- **[Community Values](Community-Values)**: Our Fair, Free, Open principles
- **GitHub Issues**: [Report problems](https://github.com/Django-Mercury/Performance-Testing/issues)

---

*Welcome to the Django Mercury community! 🎉*