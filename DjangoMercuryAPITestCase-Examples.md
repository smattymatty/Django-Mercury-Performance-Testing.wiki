# DjangoMercuryAPITestCase - Comprehensive Examples & Best Practices

`DjangoMercuryAPITestCase` is the intelligent, self-managing performance test case that provides automatic monitoring, scoring, and educational guidance with minimal configuration. This guide provides comprehensive examples and best practices.

## Table of Contents

1. [Quick Start](#quick-start)
2. [Basic Usage Examples](#basic-usage-examples)
3. [Configuration Examples](#configuration-examples)
4. [Threshold Management](#threshold-management)
5. [Advanced Features](#advanced-features)
6. [Production Examples](#production-examples)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Best Practices](#best-practices)

---

## Quick Start

The simplest way to get started with Mercury performance testing:

```python
from django_mercury import DjangoMercuryAPITestCase

class QuickStartTestCase(DjangoMercuryAPITestCase):
    def test_user_list(self):
        # Mercury automatically monitors this test
        response = self.client.get('/api/users/')
        self.assertEqual(response.status_code, 200)
        # Output: 🎯 test_user_list - Grade A (42ms, 3Q, 8.2MB)
```

That's it! Mercury automatically:
- Wraps your test method with performance monitoring
- Detects the operation type (list_view)
- Sets intelligent thresholds based on the operation
- Provides real-time scoring and feedback

---

## Basic Usage Examples

### Simple API Testing

```python
from django.contrib.auth.models import User
from rest_framework import status
from django_mercury import DjangoMercuryAPITestCase

class UserAPITestCase(DjangoMercuryAPITestCase):
    def setUp(self):
        super().setUp()
        self.user = User.objects.create_user(
            username='testuser',
            email='test@example.com',
            password='testpass123'
        )
        self.client.force_authenticate(user=self.user)
    
    def test_user_list_performance(self):
        """Test user list endpoint performance."""
        response = self.client.get('/api/users/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        # Mercury automatically detects this as 'list_view' operation
        
    def test_user_detail_performance(self):
        """Test user detail endpoint performance."""
        response = self.client.get(f'/api/users/{self.user.id}/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        # Mercury automatically detects this as 'detail_view' operation
        
    def test_user_create_performance(self):
        """Test user creation performance."""
        data = {
            'username': 'newuser',
            'email': 'newuser@example.com',
            'password': 'newpass123'
        }
        response = self.client.post('/api/users/', data)
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        # Mercury automatically detects this as 'create_view' operation
```

### Test Output Examples

Mercury provides clear, color-coded output for each test:

```
🎯 test_user_list_performance - Grade A+ (28ms, 2Q, 4.1MB) ✅
🎯 test_user_detail_performance - Grade A (35ms, 1Q, 2.8MB) ✅
🎯 test_user_create_performance - Grade B (89ms, 4Q, 8.2MB) ✅
```

---

## Configuration Examples

### Class-Level Configuration

```python
class ConfiguredTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Configure Mercury behavior
        cls.configure_mercury(
            enabled=True,                    # Enable Mercury features
            auto_scoring=True,               # Show performance scores
            auto_threshold_adjustment=True,  # Smart threshold calculation
            generate_summaries=True,         # Executive summary after tests
            verbose_reporting=True,          # Detailed output for each test
            educational_guidance=True        # Help messages on failures
        )
        
        # Set custom performance thresholds
        cls.set_performance_thresholds({
            'response_time_ms': 150,        # Stricter response time
            'query_count_max': 8,           # Limit database queries
            'memory_overhead_mb': 25,       # Memory usage limit
            'cache_hit_ratio_min': 0.8      # Cache performance requirement
        })
```

### Environment-Specific Configuration

```python
import os

class EnvironmentAwareTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        if os.environ.get('ENVIRONMENT') == 'production':
            # Production-grade thresholds
            cls.set_performance_thresholds({
                'response_time_ms': 100,
                'query_count_max': 5,
                'memory_overhead_mb': 20
            })
            cls.configure_mercury(
                verbose_reporting=False,
                educational_guidance=False
            )
        elif os.environ.get('ENVIRONMENT') == 'development':
            # Development-friendly settings
            cls.set_performance_thresholds({
                'response_time_ms': 500,
                'query_count_max': 20,
                'memory_overhead_mb': 100
            })
            cls.configure_mercury(
                verbose_reporting=True,
                educational_guidance=True
            )
```

---

## Threshold Management

### Per-Test Threshold Overrides

```python
class ThresholdExamplesTestCase(DjangoMercuryAPITestCase):
    def test_simple_endpoint(self):
        """Test with default thresholds."""
        response = self.client.get('/api/health/')
        self.assertEqual(response.status_code, 200)
    
    def test_complex_report_generation(self):
        """Test that requires more resources."""
        # Override thresholds for this specific test
        self.set_test_performance_thresholds({
            'response_time_ms': 2000,    # Allow 2 seconds for complex report
            'query_count_max': 50,       # Complex aggregations need more queries
            'memory_overhead_mb': 200    # Report generation uses more memory
        })
        
        response = self.client.get('/api/reports/complex-analytics/')
        self.assertEqual(response.status_code, 200)
        
    def test_bulk_data_import(self):
        """Test bulk operations with context manager."""
        # Use context manager for temporary threshold override
        with self.mercury_override_thresholds({
            'response_time_ms': 5000,
            'query_count_max': 100,
            'memory_overhead_mb': 500
        }):
            data = {'items': [{'name': f'Item {i}'} for i in range(1000)]}
            response = self.client.post('/api/bulk-import/', data, format='json')
            self.assertEqual(response.status_code, 201)
```

### Dynamic Threshold Calculation

```python
class DynamicThresholdsTestCase(DjangoMercuryAPITestCase):
    def test_with_data_dependent_thresholds(self):
        """Adjust thresholds based on test data size."""
        # Create varying amounts of test data
        item_count = 50
        
        # Calculate thresholds based on data size
        expected_queries = min(item_count // 10 + 2, 15)  # Reasonable query scaling
        expected_time = min(item_count * 2, 1000)         # Time scaling with cap
        
        self.set_test_performance_thresholds({
            'response_time_ms': expected_time,
            'query_count_max': expected_queries
        })
        
        # Create test data
        for i in range(item_count):
            Item.objects.create(name=f'Item {i}')
        
        response = self.client.get('/api/items/')
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.data), item_count)
```

---

## Advanced Features

### Comprehensive Analysis

```python
class AdvancedAnalysisTestCase(DjangoMercuryAPITestCase):
    def test_with_comprehensive_analysis(self):
        """Use comprehensive analysis for detailed insights."""
        metrics = self.run_comprehensive_analysis(
            operation_name="UserSearch",
            test_function=lambda: self.client.get('/api/users/search/?q=john&category=active'),
            operation_type="search_view",
            expect_response_under=300,
            expect_queries_under=12,
            expect_memory_under=50,
            expect_cache_hit_ratio_above=0.7,
            print_analysis=True,
            auto_detect_n_plus_one=True,
            show_scoring=True,
            enable_educational_guidance=True
        )
        
        # Use Mercury's high-level assertions
        self.assert_mercury_performance_production_ready(metrics)
        
        # Access detailed metrics if needed
        print(f"Operation completed in {metrics.response_time:.2f}ms")
        print(f"Used {metrics.query_count} database queries")
        print(f"Performance grade: {metrics.performance_score.grade}")
```

### N+1 Query Detection and Learning

```python
class NPlusOneExampleTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        # Enable educational guidance for learning
        cls.configure_mercury(educational_guidance=True)
    
    def test_problematic_serializer_triggers_guidance(self):
        """This test demonstrates N+1 detection and educational guidance."""
        # Create users with profiles (will trigger N+1 if not optimized)
        users = []
        for i in range(15):
            user = User.objects.create_user(f'user{i}', f'user{i}@example.com')
            UserProfile.objects.create(user=user, bio=f'Bio for user {i}')
            users.append(user)
        
        # This endpoint has N+1 issue (accessing user.profile in serializer)
        response = self.client.get('/api/users/')
        
        # Mercury detects N+1 and provides educational guidance:
        # 🚨 N+1 Query Issue: MODERATE (16 queries detected)
        # 💡 Educational Guidance:
        #    This appears to be a serializer N+1 pattern.
        #    Suggested fix: Use select_related('profile') in your queryset
        #    Example: User.objects.select_related('profile').all()
        
        self.assertEqual(response.status_code, 200)
    
    def test_optimized_query_gets_good_grade(self):
        """This test shows the fixed version with good performance."""
        # Same setup but the endpoint uses select_related
        for i in range(15):
            user = User.objects.create_user(f'opt_user{i}', f'opt{i}@example.com')
            UserProfile.objects.create(user=user, bio=f'Bio for user {i}')
        
        # This endpoint is optimized (uses select_related)
        response = self.client.get('/api/users/optimized/')
        
        # Mercury shows excellent performance:
        # 🎯 test_optimized_query_gets_good_grade - Grade A+ (25ms, 2Q, 6.1MB) ✅
        
        self.assertEqual(response.status_code, 200)
```

### Manual Assertions with Mercury

```python
class ManualAssertionExampleTestCase(DjangoMercuryAPITestCase):
    def test_with_manual_assertions(self):
        """Combine automatic monitoring with manual assertions."""
        response = self.client.get('/api/dashboard/')
        self.assertEqual(response.status_code, 200)
        
        # Mercury tracks the last operation automatically
        if hasattr(self, '_test_executions') and self._test_executions:
            last_metrics = self._test_executions[-1]
            
            # Use Mercury's convenience assertions
            self.assert_mercury_performance_excellent(last_metrics)
            
            # Or use inherited assertions from DjangoPerformanceAPITestCase
            self.assertResponseTimeLess(last_metrics, 200)
            self.assertQueriesLess(last_metrics, 10)
            self.assertNoNPlusOne(last_metrics)
            self.assertMemoryEfficient(last_metrics)
```

---

## Production Examples

### Production-Ready Test Suite

```python
class ProductionReadinessTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Production-grade configuration
        cls.configure_mercury(
            enabled=True,
            auto_scoring=True,
            auto_threshold_adjustment=True,
            generate_summaries=True,
            verbose_reporting=False,         # Reduce noise in CI/CD
            educational_guidance=False       # Focus on pass/fail in production
        )
        
        # Strict production thresholds
        cls.set_performance_thresholds({
            'response_time_ms': 200,         # 200ms SLA
            'query_count_max': 10,           # Database efficiency
            'memory_overhead_mb': 30,        # Memory constraints
            'cache_hit_ratio_min': 0.8       # Cache performance
        })
    
    def test_critical_user_endpoint(self):
        """Test critical user-facing endpoint."""
        response = self.client.get('/api/users/me/')
        self.assertEqual(response.status_code, 200)
        
        # Ensure production readiness
        if hasattr(self, '_test_executions') and self._test_executions:
            metrics = self._test_executions[-1]
            self.assert_mercury_performance_production_ready(metrics)
            
            # Additional production-specific checks
            self.assertGreaterEqual(
                metrics.performance_score.total_score, 70,
                "Performance score must be at least 70 for production"
            )
    
    def test_api_health_check(self):
        """Ensure health check is ultra-fast."""
        self.set_test_performance_thresholds({
            'response_time_ms': 50,    # Health checks must be very fast
            'query_count_max': 0,      # Should not hit database
            'memory_overhead_mb': 5    # Minimal memory usage
        })
        
        response = self.client.get('/api/health/')
        self.assertEqual(response.status_code, 200)
    
    def test_search_performance_sla(self):
        """Test search functionality meets SLA."""
        # Create realistic data load
        for i in range(100):
            Item.objects.create(
                name=f'Product {i}',
                category='electronics',
                price=i * 10
            )
        
        # Search should handle reasonable load efficiently
        response = self.client.get('/api/items/search/?q=Product&category=electronics')
        self.assertEqual(response.status_code, 200)
        
        # Verify results are meaningful
        self.assertGreater(len(response.data['results']), 0)
```

### CI/CD Integration Example

```python
import os

class CICDTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Configure for CI/CD environment
        is_ci = os.environ.get('CI', 'false').lower() == 'true'
        
        if is_ci:
            cls.configure_mercury(
                verbose_reporting=False,     # Reduce CI log noise
                educational_guidance=False,  # CI doesn't need learning tips
                generate_summaries=True      # Summary is useful for CI reports
            )
            
            # Slightly relaxed thresholds for CI environment variability
            cls.set_performance_thresholds({
                'response_time_ms': 300,     # CI can be slower
                'query_count_max': 15,
                'memory_overhead_mb': 50
            })
        else:
            # Local development settings
            cls.configure_mercury(
                verbose_reporting=True,
                educational_guidance=True
            )
    
    def test_deployment_critical_path(self):
        """Test critical path that must work in production."""
        # This test will fail CI if performance degrades
        response = self.client.get('/api/critical-business-function/')
        self.assertEqual(response.status_code, 200)
```

---

## Debugging and Troubleshooting

### Debug Mode for Performance Issues

```python
class DebugPerformanceTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Enable full debugging features
        cls.configure_mercury(
            verbose_reporting=True,       # See detailed metrics
            educational_guidance=True,    # Get optimization suggestions
            generate_summaries=True       # Comprehensive summary
        )
        
        # Set strict thresholds to trigger helpful guidance
        cls.set_performance_thresholds({
            'response_time_ms': 100,      # Intentionally strict
            'query_count_max': 5,         # Force optimization
            'memory_overhead_mb': 20      # Catch memory issues
        })
    
    def test_problematic_endpoint_with_debugging(self):
        """Test endpoint with performance issues to get guidance."""
        # Create data that might cause performance issues
        for i in range(50):
            user = User.objects.create_user(f'debug_user{i}', f'debug{i}@example.com')
            for j in range(5):
                Post.objects.create(user=user, title=f'Post {j}', content='Content')
        
        # This will likely exceed thresholds and trigger guidance
        response = self.client.get('/api/users-with-post-counts/')
        
        # Mercury provides detailed debugging output:
        # 🚨 Performance Issues Detected:
        # - Response time: 250ms (exceeded 100ms threshold)
        # - Query count: 51 (exceeded 5 query threshold)
        # - N+1 pattern detected: SEVERE
        # 
        # 💡 Educational Guidance:
        # This appears to be an N+1 query issue in a list view.
        # Suggested fixes:
        # 1. Use prefetch_related('posts') for reverse foreign keys
        # 2. Consider using select_related() for forward foreign keys
        # 3. Add database indexes for frequently queried fields
        #
        # Example optimization:
        # User.objects.prefetch_related('posts').annotate(post_count=Count('posts'))
        
        self.assertEqual(response.status_code, 200)
```

### Performance Regression Detection

```python
class RegressionTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Enable history tracking for regression detection
        cls.configure_mercury(
            auto_threshold_adjustment=True,  # Adapt to historical performance
            generate_summaries=True,         # Track trends over time
        )
    
    def test_endpoint_performance_stability(self):
        """Ensure endpoint performance doesn't regress."""
        response = self.client.get('/api/stable-endpoint/')
        self.assertEqual(response.status_code, 200)
        
        # Mercury automatically compares to historical performance
        # If performance significantly degrades, you'll see:
        # ⚠️  Performance Regression Detected:
        # - Current response time: 180ms
        # - Historical average: 95ms
        # - Regression severity: MODERATE (+89% slower)
        #
        # 📈 Trend Analysis:
        # - Last 5 runs: 95ms, 98ms, 102ms, 156ms, 180ms
        # - Performance degrading over recent runs
        # - Consider investigating recent code changes
```

---

## Best Practices

### 1. Organizing Performance Tests

```python
# Good: Separate performance concerns by feature area
class UserPerformanceTestCase(DjangoMercuryAPITestCase):
    """Performance tests for user-related endpoints."""
    
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        # User-specific thresholds
        cls.set_performance_thresholds({
            'response_time_ms': 200,
            'query_count_max': 8
        })
    
    def test_user_list_performance(self):
        pass
        
    def test_user_profile_performance(self):
        pass

class SearchPerformanceTestCase(DjangoMercuryAPITestCase):
    """Performance tests for search functionality."""
    
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        # Search-specific thresholds (more lenient)
        cls.set_performance_thresholds({
            'response_time_ms': 500,
            'query_count_max': 20
        })
```

### 2. Realistic Test Data

```python
class RealisticDataTestCase(DjangoMercuryAPITestCase):
    def setUp(self):
        super().setUp()
        # Create realistic data volumes
        self._create_realistic_dataset()
    
    def _create_realistic_dataset(self):
        """Create dataset that mirrors production scale."""
        # Realistic user count
        users = []
        for i in range(25):  # Simulates paginated response
            user = User.objects.create_user(f'user{i}', f'user{i}@example.com')
            users.append(user)
        
        # Realistic related data
        for user in users:
            # Average user has 2-5 posts
            post_count = random.randint(2, 5)
            for j in range(post_count):
                Post.objects.create(user=user, title=f'Post {j}')
    
    def test_with_realistic_data_load(self):
        """Test with production-like data volumes."""
        response = self.client.get('/api/users/?page_size=25')
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.data['results']), 25)
```

### 3. Environment-Aware Testing

```python
import os

class EnvironmentAwareTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        
        # Adjust behavior based on environment
        environment = os.environ.get('ENVIRONMENT', 'development')
        
        if environment == 'production':
            cls._configure_for_production()
        elif environment == 'staging':
            cls._configure_for_staging()
        else:
            cls._configure_for_development()
    
    @classmethod
    def _configure_for_production(cls):
        cls.set_performance_thresholds({
            'response_time_ms': 150,
            'query_count_max': 8,
            'memory_overhead_mb': 25
        })
        cls.configure_mercury(
            verbose_reporting=False,
            educational_guidance=False
        )
    
    @classmethod
    def _configure_for_staging(cls):
        cls.set_performance_thresholds({
            'response_time_ms': 200,
            'query_count_max': 10,
            'memory_overhead_mb': 35
        })
    
    @classmethod
    def _configure_for_development(cls):
        cls.set_performance_thresholds({
            'response_time_ms': 500,
            'query_count_max': 20,
            'memory_overhead_mb': 100
        })
        cls.configure_mercury(
            verbose_reporting=True,
            educational_guidance=True
        )
```

### 4. Test Naming Conventions

```python
class NamingConventionTestCase(DjangoMercuryAPITestCase):
    # Good: Descriptive names help Mercury detect operation types
    def test_user_list_view_performance(self):
        """Mercury detects 'list_view' operation type."""
        pass
    
    def test_user_detail_view_performance(self):
        """Mercury detects 'detail_view' operation type."""
        pass
    
    def test_user_create_api_performance(self):
        """Mercury detects 'create_view' operation type."""
        pass
    
    def test_user_search_functionality_performance(self):
        """Mercury detects 'search_view' operation type."""
        pass
    
    def test_user_authentication_flow_performance(self):
        """Mercury detects 'authentication' operation type."""
        pass
```

### 5. Combining with Regular Tests

```python
class CombinedTestCase(DjangoMercuryAPITestCase):
    """Combine functional and performance testing."""
    
    def test_user_creation_functionality_and_performance(self):
        """Test both correctness and performance."""
        data = {
            'username': 'newuser',
            'email': 'newuser@example.com',
            'password': 'securepass123'
        }
        
        # Test functionality
        response = self.client.post('/api/users/', data)
        self.assertEqual(response.status_code, 201)
        self.assertIn('id', response.data)
        self.assertEqual(response.data['username'], 'newuser')
        
        # Verify user was created
        user = User.objects.get(username='newuser')
        self.assertEqual(user.email, 'newuser@example.com')
        
        # Performance is automatically tested by Mercury
        # Mercury output: 🎯 test_user_creation - Grade A (45ms, 3Q, 12MB) ✅
```

---

## Performance Test Setup Optimization

### ⚠️ Critical Best Practice: Avoid Long Calculations in Test Methods

**IMPORTANT**: Mercury measures ALL operations that occur during test execution, including setup work done inside test methods. To get accurate performance measurements of your actual API endpoints, avoid doing expensive operations inside test methods.

#### ❌ Problematic Pattern (Don't Do This)

```python
class SlowSetupTestCase(DjangoMercuryAPITestCase):
    def test_user_search_performance(self):
        # ❌ BAD: Creating 100 users inside the test method
        # Mercury will include this setup time in performance metrics!
        for i in range(100):
            user = User.objects.create_user(f'user{i}', f'user{i}@test.com')
            UserProfile.objects.create(user=user, bio=f'Bio {i}')
        
        # The actual operation being tested
        response = self.client.get('/api/users/search/?q=user')
        self.assertEqual(response.status_code, 200)
        # 🚨 Performance grade will be poor due to setup overhead!
```

#### ✅ Optimized Pattern (Best Practice)

```python
class OptimizedSetupTestCase(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        """Heavy setup work done ONCE before Mercury monitoring begins."""
        super().setUpClass()
        
        # ✅ GOOD: Expensive operations in setUpClass
        # This runs once and is NOT measured by Mercury
        cls._create_bulk_test_data()
    
    @classmethod
    def _create_bulk_test_data(cls):
        """Create test data efficiently outside of Mercury monitoring."""
        # Bulk operations are faster and not measured
        users = []
        for i in range(100):
            users.append(User(
                username=f'user{i}',
                email=f'user{i}@test.com',
                first_name=f'User{i}',
                last_name='Test'
            ))
        User.objects.bulk_create(users)
        
        # Create profiles efficiently
        profiles = []
        for user in User.objects.filter(username__startswith='user'):
            profiles.append(UserProfile(user=user, bio=f'Bio for {user.username}'))
        UserProfile.objects.bulk_create(profiles)
    
    def test_user_search_performance(self):
        """Test only the actual operation - setup already done."""
        # ✅ GOOD: Only the API call is measured by Mercury
        response = self.client.get('/api/users/search/?q=user')
        self.assertEqual(response.status_code, 200)
        # 🎯 Clean performance measurement of just the search operation!
```

### Real-World Example from Production Code

Here's an actual example from a high-performance user search implementation:

```python
class UserSearchPerformanceTest(DjangoMercuryAPITestCase):
    @classmethod
    def setUpClass(cls):
        """Configure Mercury framework - setup not measured."""
        super().setUpClass()
        
        if MERCURY_AVAILABLE:
            cls.configure_mercury(
                enabled=True,
                auto_scoring=True,
                verbose_reporting=False,
                educational_guidance=True
            )
            
            # Focus on search operation performance, not setup
            cls.set_performance_thresholds({
                'response_time_ms': 200,
                'query_count_max': 4,      # Optimized search uses only 4 queries
                'memory_overhead_mb': 50,
            })
    
    def setUp(self):
        """Light setup per test - still measured but minimal."""
        super().setUp()
        # Only create essential auth users here
        self.authenticated_user = User.objects.create_user(
            username='test_user',
            email='test@example.com'
        )
        self.authenticated_client = APIClient()
        self.authenticated_client.force_authenticate(user=self.authenticated_user)
    
    def create_test_users_with_relationships(self, user_count: int):
        """Heavy data creation done strategically."""
        # Called only when needed, uses efficient bulk operations
        import time
        unique_prefix = f"perf_user_{int(time.time() * 1000)}"
        users = create_bulk_test_users(unique_prefix, user_count)
        
        # Efficient bulk privacy settings
        privacy_settings = []
        for i, user in enumerate(users):
            visibility = ['everyone', 'friends_only', 'friends_of_friends'][i % 3]
            privacy_settings.append(UserProfilePrivacySettings(
                user_profile=user.profile,
                search_visibility=visibility,
                profile_visibility=visibility
            ))
        UserProfilePrivacySettings.objects.bulk_create(privacy_settings)
        
        return users
    
    def test_simple_search_performance(self):
        """Test with controlled dataset - Mercury measures only the search."""
        # Create exactly what we need for this test
        self.create_test_users_with_relationships(25)
        
        # Mercury measures this operation precisely
        with self.assertNumQueries(4):  # Expect exactly 4 optimized queries
            response = self.authenticated_client.get('/api/users/search/?q=perf_user')
        
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        # 🎯 Clean measurement: Grade A (28ms, 4Q, 8.2MB)
    
    def test_large_dataset_performance(self):
        """Test with larger dataset but proper threshold adjustment."""
        # Adjust thresholds for test that includes more setup
        self.set_test_performance_thresholds({
            'response_time_ms': 500,    # Account for 100 user creation time
            'query_count_max': 1000,    # Account for setup queries
            'memory_overhead_mb': 100,
        })
        
        # Now the setup cost is accounted for in thresholds
        self.create_test_users_with_relationships(100)
        
        # The actual search operation is still optimized
        with self.assertNumQueries(4):  # Search itself still uses 4 queries
            response = self.authenticated_client.get('/api/users/search/?q=perf')
        
        self.assertEqual(response.status_code, status.HTTP_200_OK)
```

### Key Principles for Optimal Mercury Performance Testing

1. **Heavy Setup in `setUpClass()`**: Database fixtures, bulk user creation, complex relationship setup
2. **Light Setup in `setUp()`**: Authentication, simple object creation needed per test
3. **Adjust Thresholds When Necessary**: If test setup must be included, adjust thresholds accordingly
4. **Use `assertNumQueries()` for Precision**: Count exact queries for the operation being tested
5. **Separate Concerns**: Create helper methods for data setup that can be called strategically

### Mercury Performance Threshold Guidelines

```python
# For pure API operation testing (minimal setup)
cls.set_performance_thresholds({
    'response_time_ms': 200,        # API operation only
    'query_count_max': 10,          # Optimized query count
    'memory_overhead_mb': 30,       # Clean operation memory
})

# For tests that include necessary setup
cls.set_performance_thresholds({
    'response_time_ms': 500,        # Include setup time
    'query_count_max': 100,         # Include setup queries  
    'memory_overhead_mb': 100,      # Include setup memory
})
```

By following these patterns, you'll get accurate, meaningful performance measurements that reflect your actual API performance rather than test setup overhead.

---

This comprehensive guide shows how to leverage `DjangoMercuryAPITestCase` for intelligent, automated performance testing. Mercury's automation makes it easy to maintain performance standards while its educational features help developers learn and improve their code.
