# DjangoPerformanceAPITestCase - Expert-Level Examples & Advanced Patterns

`DjangoPerformanceAPITestCase` is the foundational performance testing class that provides comprehensive monitoring capabilities with explicit control over the monitoring process. This guide provides expert-level examples and advanced usage patterns for maximum flexibility and precision.

## Table of Contents

1. [Expert Overview](#expert-overview)
2. [Manual Monitoring Patterns](#manual-monitoring-patterns)
3. [Advanced Assertions](#advanced-assertions)
4. [Custom Analysis Workflows](#custom-analysis-workflows)
5. [Integration Patterns](#integration-patterns)
6. [Performance Benchmarking](#performance-benchmarking)
7. [Custom Extensions](#custom-extensions)
8. [Expert Best Practices](#expert-best-practices)

---

## Expert Overview

`DjangoPerformanceAPITestCase` is for developers who need:
- **Precise control** over monitoring lifecycle
- **Custom performance analysis** workflows
- **Integration** with existing test frameworks
- **Advanced debugging** capabilities
- **Granular assertions** on specific metrics

Unlike Mercury's automatic approach, this class requires explicit monitoring setup but provides maximum flexibility.

```python
from django_mercury import DjangoPerformanceAPITestCase, monitor_django_view

class ExpertTestCase(DjangoPerformanceAPITestCase):
    def test_with_explicit_control(self):
        # Explicit monitoring - you control everything
        with monitor_django_view("user_detail_analysis") as monitor:
            response = self.client.get('/api/users/1/')
        
        # Granular assertions
        self.assertPerformance(
            monitor,
            max_response_time=150.0,
            max_memory_mb=25.0,
            max_queries=5,
            min_cache_hit_ratio=0.8
        )
        
        # Access raw metrics for custom analysis
        metrics = monitor.metrics
        custom_score = self._calculate_custom_performance_score(metrics)
        self.assertGreater(custom_score, 85.0)
```

---

## Manual Monitoring Patterns

### Basic Monitor Usage

```python
class BasicMonitoringTestCase(DjangoPerformanceAPITestCase):
    def test_explicit_monitoring_lifecycle(self):
        """Demonstrate explicit monitoring control."""
        
        # Method 1: Context manager (recommended)
        with self.monitor_django_view("user_list") as monitor:
            response = self.client.get('/api/users/')
            self.assertEqual(response.status_code, 200)
        
        # Monitor automatically captures metrics on exit
        metrics = monitor.metrics
        self.assertIsNotNone(metrics)
        self.assertGreater(metrics.response_time, 0)
        
        # Method 2: Using factory functions
        with monitor_django_view("user_detail", operation_type="detail") as monitor:
            response = self.client.get('/api/users/1/')
        
        self.assertResponseTimeLess(monitor, 100)
    
    def test_monitor_specialization(self):
        """Use specialized monitors for different operations."""
        
        # Model operation monitoring
        with self.monitor_django_model("user_creation") as monitor:
            user = User.objects.create_user('testuser', 'test@example.com')
        
        self.assertQueriesLess(monitor, 3)
        
        # Serializer monitoring
        with self.monitor_serializer("user_serialization") as monitor:
            serializer = UserSerializer(user)
            data = serializer.data
        
        self.assertMemoryEfficient(monitor)
```

### Chained Monitor Expectations

```python
class ChainedExpectationsTestCase(DjangoPerformanceAPITestCase):
    def test_fluent_interface_monitoring(self):
        """Use fluent interface for setting expectations."""
        
        # Chain expectations before monitoring
        monitor = (self.monitor_django_view("complex_operation")
                  .expect_response_under(500)
                  .expect_queries_under(15)
                  .expect_memory_under(100)
                  .expect_cache_hit_ratio_above(0.7))
        
        with monitor as m:
            # Complex operation that we want to monitor closely
            response = self.client.get('/api/complex-analytics/')
            self.assertEqual(response.status_code, 200)
        
        # Expectations are automatically validated on context exit
        # Additional manual assertions if needed
        self.assertNoNPlusOne(m)
```

### Multi-Phase Monitoring

```python
class MultiPhaseTestCase(DjangoPerformanceAPITestCase):
    def test_multi_phase_operation_monitoring(self):
        """Monitor different phases of a complex operation."""
        
        # Phase 1: Data preparation
        with self.monitor_django_model("data_preparation") as prep_monitor:
            for i in range(100):
                Item.objects.create(name=f'Item {i}', category='test')
        
        self.assertQueriesLess(prep_monitor, 105)  # Bulk operations
        
        # Phase 2: API request
        with self.monitor_django_view("api_request") as api_monitor:
            response = self.client.get('/api/items/?category=test')
        
        self.assertResponseTimeLess(api_monitor, 300)
        
        # Phase 3: Data processing
        with self.monitor_serializer("data_serialization") as serial_monitor:
            items = response.data['results']
            processed = [self._process_item(item) for item in items]
        
        self.assertMemoryLess(serial_monitor, 50)
        
        # Comprehensive analysis across all phases
        total_time = (prep_monitor.metrics.response_time + 
                     api_monitor.metrics.response_time + 
                     serial_monitor.metrics.response_time)
        
        self.assertLess(total_time, 1000, "Total operation should complete under 1 second")
    
    def _process_item(self, item):
        """Simulate item processing."""
        return {'id': item['id'], 'processed_name': item['name'].upper()}
```

---

## Advanced Assertions

### Granular Performance Assertions

```python
class AdvancedAssertionsTestCase(DjangoPerformanceAPITestCase):
    def test_granular_performance_assertions(self):
        """Demonstrate fine-grained performance assertions."""
        
        with self.monitor_django_view("user_dashboard") as monitor:
            response = self.client.get('/api/dashboard/')
        
        metrics = monitor.metrics
        
        # Basic threshold assertions
        self.assertResponseTimeLess(metrics, 200)
        self.assertMemoryLess(metrics, 50)
        self.assertQueriesLess(metrics, 10)
        
        # Status-based assertions
        self.assertPerformanceFast(metrics)  # < 100ms
        self.assertPerformanceNotSlow(metrics)  # < 500ms
        self.assertMemoryEfficient(metrics)
        
        # Django-specific assertions
        self.assertNoNPlusOne(metrics)
        self.assertGoodCachePerformance(metrics, min_hit_ratio=0.8)
        
        # Comprehensive assertion with multiple criteria
        self.assertPerformance(
            monitor,
            max_response_time=200.0,
            max_memory_mb=50.0,
            max_queries=10,
            min_cache_hit_ratio=0.7,
            msg="Dashboard should meet all performance criteria"
        )
    
    def test_custom_assertion_logic(self):
        """Create custom assertion patterns."""
        
        with self.monitor_django_view("search_results") as monitor:
            response = self.client.get('/api/search/?q=django&page=1')
        
        metrics = monitor.metrics
        
        # Custom business logic assertions
        response_time = metrics.response_time
        query_count = metrics.query_count
        
        # Performance efficiency ratio
        efficiency_ratio = query_count / response_time * 1000  # queries per second
        self.assertLess(efficiency_ratio, 100, "Too many queries relative to response time")
        
        # Memory per query efficiency
        if query_count > 0:
            memory_per_query = metrics.memory_overhead / query_count
            self.assertLess(memory_per_query, 5.0, "Memory usage per query too high")
        
        # Custom performance score calculation
        custom_score = self._calculate_search_performance_score(metrics)
        self.assertGreaterEqual(custom_score, 75, "Search performance below acceptable threshold")
    
    def _calculate_search_performance_score(self, metrics):
        """Custom scoring algorithm for search operations."""
        score = 100
        
        # Penalize slow response times
        if metrics.response_time > 300:
            score -= (metrics.response_time - 300) / 10
        
        # Penalize excessive queries
        if metrics.query_count > 15:
            score -= (metrics.query_count - 15) * 2
        
        # Reward good cache performance
        if metrics.cache_hit_ratio > 0.8:
            score += 10
        
        return max(0, score)
```

### Conditional Assertions

```python
class ConditionalAssertionsTestCase(DjangoPerformanceAPITestCase):
    def test_environment_conditional_assertions(self):
        """Apply different assertions based on environment."""
        
        with self.monitor_django_view("adaptive_endpoint") as monitor:
            response = self.client.get('/api/adaptive/')
        
        metrics = monitor.metrics
        
        # Base assertions that always apply
        self.assertResponseTimeLess(metrics, 1000)
        self.assertNoNPlusOne(metrics)
        
        # Environment-specific assertions
        if settings.DEBUG:
            # Development environment - more lenient
            self.assertResponseTimeLess(metrics, 500)
            self.assertQueriesLess(metrics, 20)
        else:
            # Production environment - strict
            self.assertResponseTimeLess(metrics, 200)
            self.assertQueriesLess(metrics, 10)
            self.assertPerformanceFast(metrics)
    
    def test_data_volume_conditional_assertions(self):
        """Adjust assertions based on data volume."""
        
        # Create variable data volume
        item_count = 50
        for i in range(item_count):
            Item.objects.create(name=f'Item {i}')
        
        with self.monitor_django_view("variable_load") as monitor:
            response = self.client.get(f'/api/items/')
        
        metrics = monitor.metrics
        
        # Scale expectations with data volume
        expected_max_time = min(item_count * 5, 1000)  # 5ms per item, capped at 1s
        expected_max_queries = min(item_count // 25 + 2, 10)  # Pagination aware
        
        self.assertResponseTimeLess(metrics, expected_max_time)
        self.assertQueriesLess(metrics, expected_max_queries)
```

---

## Custom Analysis Workflows

### Manual Comprehensive Analysis

```python
class CustomAnalysisTestCase(DjangoPerformanceAPITestCase):
    def test_manual_comprehensive_analysis(self):
        """Perform detailed manual analysis with full control."""
        
        # Use comprehensive analysis with custom parameters
        metrics = self.run_comprehensive_analysis(
            operation_name="UserListWithFiltering",
            test_function=self._execute_filtered_user_list,
            operation_type="list_view",
            expect_response_under=250,
            expect_queries_under=12,
            expect_memory_under=75,
            expect_cache_hit_ratio_above=0.6,
            print_analysis=True,
            auto_detect_n_plus_one=True,
            show_scoring=True,
            enable_educational_guidance=False,  # Expert mode
            operation_context={
                'data_volume': 'medium',
                'complexity': 'high',
                'user_type': 'authenticated'
            }
        )
        
        # Custom post-analysis
        self._perform_custom_analysis(metrics)
        
        # Generate custom reports
        custom_report = self._generate_custom_performance_report(metrics)
        print(custom_report)
        
        # Assert based on custom criteria
        self.assertTrue(self._meets_custom_performance_criteria(metrics))
    
    def _execute_filtered_user_list(self):
        """Test function for comprehensive analysis."""
        return self.client.get('/api/users/?status=active&role=premium&order_by=created')
    
    def _perform_custom_analysis(self, metrics):
        """Custom analysis beyond standard metrics."""
        # Analyze query patterns
        if hasattr(metrics, 'query_log'):
            self._analyze_query_patterns(metrics.query_log)
        
        # Analyze memory allocation patterns
        self._analyze_memory_patterns(metrics)
        
        # Check for specific bottlenecks
        bottlenecks = self._identify_bottlenecks(metrics)
        if bottlenecks:
            self.fail(f"Performance bottlenecks detected: {bottlenecks}")
    
    def _analyze_query_patterns(self, query_log):
        """Analyze database query patterns."""
        # Implementation would analyze actual queries
        pass
    
    def _analyze_memory_patterns(self, metrics):
        """Analyze memory usage patterns."""
        # Check for memory leaks or excessive allocation
        memory_growth = metrics.memory_end_bytes - metrics.memory_start_bytes
        if memory_growth > 100 * 1024 * 1024:  # 100MB
            self.fail(f"Excessive memory growth: {memory_growth / 1024 / 1024:.2f}MB")
    
    def _identify_bottlenecks(self, metrics):
        """Identify specific performance bottlenecks."""
        bottlenecks = []
        
        if metrics.response_time > 200 and metrics.query_count > 10:
            bottlenecks.append("Database query optimization needed")
        
        if metrics.memory_overhead > 50:
            bottlenecks.append("Memory usage optimization needed")
        
        return bottlenecks
    
    def _generate_custom_performance_report(self, metrics):
        """Generate custom performance report."""
        return f"""
Custom Performance Report:
=========================
Operation: {metrics.operation_name}
Response Time: {metrics.response_time:.2f}ms
Database Queries: {metrics.query_count}
Memory Usage: {metrics.memory_overhead:.2f}MB
Cache Hit Ratio: {metrics.cache_hit_ratio:.2%}

Performance Grade: {self._calculate_custom_grade(metrics)}
Optimization Potential: {self._calculate_optimization_potential(metrics):.1f}%
        """
    
    def _calculate_custom_grade(self, metrics):
        """Calculate custom performance grade."""
        # Custom grading logic
        if metrics.response_time < 100 and metrics.query_count < 5:
            return 'A+'
        elif metrics.response_time < 200 and metrics.query_count < 10:
            return 'A'
        elif metrics.response_time < 300 and metrics.query_count < 15:
            return 'B'
        else:
            return 'C'
    
    def _calculate_optimization_potential(self, metrics):
        """Calculate how much the performance could potentially be improved."""
        potential = 0
        
        if metrics.query_count > 5:
            potential += min((metrics.query_count - 5) * 10, 40)
        
        if metrics.cache_hit_ratio < 0.8:
            potential += (0.8 - metrics.cache_hit_ratio) * 50
        
        return potential
    
    def _meets_custom_performance_criteria(self, metrics):
        """Check if metrics meet custom business criteria."""
        # Business-specific performance criteria
        user_experience_score = self._calculate_user_experience_score(metrics)
        cost_efficiency_score = self._calculate_cost_efficiency_score(metrics)
        
        return user_experience_score >= 80 and cost_efficiency_score >= 70
    
    def _calculate_user_experience_score(self, metrics):
        """Calculate user experience score."""
        score = 100
        
        # User experience is primarily driven by response time
        if metrics.response_time > 300:
            score -= (metrics.response_time - 300) / 5
        
        return max(0, score)
    
    def _calculate_cost_efficiency_score(self, metrics):
        """Calculate cost efficiency score based on resource usage."""
        score = 100
        
        # Cost is driven by database queries and memory usage
        score -= metrics.query_count * 2  # Each query has a cost
        score -= metrics.memory_overhead * 0.5  # Memory has a cost
        
        return max(0, score)
```

### Performance Measurement Utilities

```python
class MeasurementUtilitiesTestCase(DjangoPerformanceAPITestCase):
    def test_direct_view_measurement(self):
        """Use direct view measurement utility."""
        
        # Measure a specific view with custom parameters
        metrics = self.measure_django_view(
            url='/api/users/',
            method='GET',
            operation_name='UserListMeasurement',
            headers={'Accept': 'application/json'},
            query_params={'page_size': 50}
        )
        
        # Direct assertions on measured metrics
        self.assertLess(metrics.response_time, 300)
        self.assertLess(metrics.query_count, 15)
        
        # Store metrics for trend analysis
        self._store_performance_baseline(metrics)
    
    def test_comparative_measurements(self):
        """Compare performance between different approaches."""
        
        # Approach 1: Basic query
        basic_metrics = self.measure_django_view('/api/users/basic/')
        
        # Approach 2: Optimized query
        optimized_metrics = self.measure_django_view('/api/users/optimized/')
        
        # Compare approaches
        self.assertLess(
            optimized_metrics.response_time, 
            basic_metrics.response_time,
            "Optimized approach should be faster"
        )
        
        self.assertLess(
            optimized_metrics.query_count,
            basic_metrics.query_count,
            "Optimized approach should use fewer queries"
        )
        
        # Calculate improvement percentage
        time_improvement = (basic_metrics.response_time - optimized_metrics.response_time) / basic_metrics.response_time * 100
        query_improvement = (basic_metrics.query_count - optimized_metrics.query_count) / basic_metrics.query_count * 100
        
        print(f"Performance improvements: {time_improvement:.1f}% faster, {query_improvement:.1f}% fewer queries")
        
        # Assert minimum improvement
        self.assertGreater(time_improvement, 20, "Should be at least 20% faster")
    
    def _store_performance_baseline(self, metrics):
        """Store performance metrics for trend analysis."""
        # In real implementation, this might store to database or file
        baseline_data = {
            'timestamp': timezone.now().isoformat(),
            'operation': metrics.operation_name,
            'response_time': metrics.response_time,
            'query_count': metrics.query_count,
            'memory_overhead': metrics.memory_overhead
        }
        print(f"Baseline stored: {baseline_data}")
```

---

## Integration Patterns

### Integration with Existing Test Frameworks

```python
import pytest
from unittest.mock import patch, MagicMock

class IntegrationTestCase(DjangoPerformanceAPITestCase):
    """Integrate performance testing with existing patterns."""
    
    @patch('myapp.services.external_api_call')
    def test_with_mocking_integration(self, mock_api):
        """Combine performance testing with mocking."""
        
        # Configure mock for consistent performance testing
        mock_api.return_value = {'status': 'success', 'data': []}
        
        with self.monitor_django_view("mocked_operation") as monitor:
            response = self.client.get('/api/data-with-external-call/')
        
        # Verify mock was called
        mock_api.assert_called_once()
        
        # Performance assertions
        self.assertResponseTimeLess(monitor, 100)  # Should be fast with mocked external call
        self.assertQueriesLess(monitor, 5)
    
    @pytest.mark.slow
    def test_marked_as_slow_test(self):
        """Integration with pytest markers."""
        
        # Longer operation that's marked as slow
        with self.monitor_django_view("slow_operation") as monitor:
            response = self.client.get('/api/slow-computation/')
        
        # More lenient assertions for slow tests
        self.assertResponseTimeLess(monitor, 5000)  # 5 seconds allowed
    
    def test_with_database_fixtures(self):
        """Use with database fixtures."""
        
        # Load test fixtures
        self._load_test_fixtures()
        
        with self.monitor_django_view("fixture_dependent") as monitor:
            response = self.client.get('/api/reports/')
        
        # Assertions considering fixture data
        self.assertResponseTimeLess(monitor, 500)
        self.assertQueriesLess(monitor, 20)  # More queries expected with fixtures
    
    def _load_test_fixtures(self):
        """Load comprehensive test fixtures."""
        # Create realistic test data
        for i in range(200):
            user = User.objects.create_user(f'fixture_user_{i}', f'user{i}@example.com')
            for j in range(5):
                Report.objects.create(user=user, title=f'Report {j}', data={'key': f'value_{i}_{j}'})
```

### Custom Test Runners

```python
class PerformanceTestRunner:
    """Custom test runner that aggregates performance metrics."""
    
    def __init__(self):
        self.performance_results = []
    
    def run_performance_suite(self, test_classes):
        """Run a suite of performance tests with aggregated reporting."""
        
        for test_class in test_classes:
            suite = unittest.TestLoader().loadTestsFromTestCase(test_class)
            
            for test in suite:
                if hasattr(test, 'monitor_django_view'):
                    # This is a performance test
                    result = self._run_single_performance_test(test)
                    self.performance_results.append(result)
        
        self._generate_aggregated_report()
    
    def _run_single_performance_test(self, test):
        """Run a single performance test and capture metrics."""
        # Implementation would run the test and capture performance data
        pass
    
    def _generate_aggregated_report(self):
        """Generate comprehensive performance report across all tests."""
        # Implementation would generate summary report
        pass

# Usage example
class PerformanceIntegrationTestCase(DjangoPerformanceAPITestCase):
    def test_for_runner_integration(self):
        """Test designed for custom runner integration."""
        
        with self.monitor_django_view("runner_test") as monitor:
            response = self.client.get('/api/runner-test/')
        
        self.assertPerformanceFast(monitor)
```

---

## Performance Benchmarking

### Comparative Benchmarking

```python
class BenchmarkingTestCase(DjangoPerformanceAPITestCase):
    def test_algorithm_comparison_benchmark(self):
        """Benchmark different algorithmic approaches."""
        
        test_data = self._create_benchmark_data()
        
        # Benchmark approach 1: Naive implementation
        with self.monitor_django_view("naive_approach") as naive_monitor:
            response1 = self.client.get('/api/algorithm/naive/')
        
        # Benchmark approach 2: Optimized implementation
        with self.monitor_django_view("optimized_approach") as opt_monitor:
            response2 = self.client.get('/api/algorithm/optimized/')
        
        # Benchmark approach 3: Cached implementation
        with self.monitor_django_view("cached_approach") as cached_monitor:
            response3 = self.client.get('/api/algorithm/cached/')
        
        # Collect benchmark results
        results = {
            'naive': {
                'time': naive_monitor.metrics.response_time,
                'queries': naive_monitor.metrics.query_count,
                'memory': naive_monitor.metrics.memory_overhead
            },
            'optimized': {
                'time': opt_monitor.metrics.response_time,
                'queries': opt_monitor.metrics.query_count,
                'memory': opt_monitor.metrics.memory_overhead
            },
            'cached': {
                'time': cached_monitor.metrics.response_time,
                'queries': cached_monitor.metrics.query_count,
                'memory': cached_monitor.metrics.memory_overhead
            }
        }
        
        self._analyze_benchmark_results(results)
        self._assert_performance_improvements(results)
    
    def _create_benchmark_data(self):
        """Create consistent data for benchmarking."""
        # Create data that will stress different algorithms differently
        for i in range(1000):
            Item.objects.create(
                name=f'Benchmark Item {i}',
                value=i,
                category=f'Category {i % 10}'
            )
    
    def _analyze_benchmark_results(self, results):
        """Analyze and report benchmark results."""
        print("\nBenchmark Results:")
        print("==================")
        
        for approach, metrics in results.items():
            print(f"{approach.capitalize()}: {metrics['time']:.2f}ms, "
                  f"{metrics['queries']} queries, "
                  f"{metrics['memory']:.2f}MB")
        
        # Calculate relative performance
        baseline = results['naive']
        for approach, metrics in results.items():
            if approach != 'naive':
                time_ratio = metrics['time'] / baseline['time']
                query_ratio = metrics['queries'] / baseline['queries'] if baseline['queries'] > 0 else 0
                
                print(f"{approach} vs naive: "
                      f"{time_ratio:.2f}x time, "
                      f"{query_ratio:.2f}x queries")
    
    def _assert_performance_improvements(self, results):
        """Assert that optimizations actually improve performance."""
        
        # Optimized should be better than naive
        self.assertLess(
            results['optimized']['time'],
            results['naive']['time'],
            "Optimized approach should be faster than naive"
        )
        
        self.assertLessEqual(
            results['optimized']['queries'],
            results['naive']['queries'],
            "Optimized approach should not use more queries"
        )
        
        # Cached should be fastest
        self.assertLess(
            results['cached']['time'],
            results['optimized']['time'],
            "Cached approach should be fastest"
        )
```

### Load Testing Integration

```python
class LoadTestingTestCase(DjangoPerformanceAPITestCase):
    def test_simulated_load_performance(self):
        """Test performance under simulated load."""
        
        # Create realistic load data
        self._create_load_test_data()
        
        # Simulate concurrent requests
        concurrent_results = []
        
        for i in range(10):  # Simulate 10 concurrent requests
            with self.monitor_django_view(f"load_test_{i}") as monitor:
                response = self.client.get('/api/users/')
                concurrent_results.append({
                    'response_time': monitor.metrics.response_time,
                    'query_count': monitor.metrics.query_count,
                    'status_code': response.status_code
                })
        
        # Analyze load test results
        avg_response_time = sum(r['response_time'] for r in concurrent_results) / len(concurrent_results)
        max_response_time = max(r['response_time'] for r in concurrent_results)
        
        # Load test assertions
        self.assertLess(avg_response_time, 300, "Average response time under load")
        self.assertLess(max_response_time, 500, "Maximum response time under load")
        
        # All requests should succeed
        self.assertTrue(all(r['status_code'] == 200 for r in concurrent_results))
    
    def _create_load_test_data(self):
        """Create data that simulates production load."""
        # Create enough data to stress the system
        for i in range(500):
            User.objects.create_user(f'load_user_{i}', f'load{i}@example.com')
```

---

## Custom Extensions

### Custom Monitor Classes

```python
class CustomAPIMonitor(DjangoPerformanceAPITestCase):
    """Custom monitoring extensions."""
    
    def monitor_custom_operation(self, operation_name, custom_metrics=None):
        """Create custom monitor with additional metrics."""
        
        class CustomMonitor:
            def __init__(self, name, custom_metrics):
                self.operation_name = name
                self.custom_metrics = custom_metrics or {}
                self.base_monitor = monitor_django_view(name)
            
            def __enter__(self):
                self.start_time = time.time()
                self.base_monitor.__enter__()
                return self
            
            def __exit__(self, exc_type, exc_val, exc_tb):
                self.end_time = time.time()
                result = self.base_monitor.__exit__(exc_type, exc_val, exc_tb)
                
                # Add custom metrics
                base_metrics = self.base_monitor.metrics
                base_metrics.custom_duration = self.end_time - self.start_time
                base_metrics.custom_metrics = self.custom_metrics
                
                return result
            
            @property
            def metrics(self):
                return self.base_monitor.metrics
        
        return CustomMonitor(operation_name, custom_metrics)
    
    def test_with_custom_monitor(self):
        """Use custom monitor with additional metrics."""
        
        with self.monitor_custom_operation("custom_op", {"version": "1.0"}) as monitor:
            response = self.client.get('/api/custom/')
        
        # Access both standard and custom metrics
        metrics = monitor.metrics
        self.assertLess(metrics.response_time, 200)
        self.assertEqual(metrics.custom_metrics["version"], "1.0")
```

### Performance Analysis Extensions

```python
class AnalysisExtensionsTestCase(DjangoPerformanceAPITestCase):
    """Custom analysis and reporting extensions."""
    
    def create_enhanced_dashboard(self, metrics, title="Performance Analysis"):
        """Create custom performance dashboard."""
        
        dashboard = f"""
{title}
{'=' * len(title)}

🔍 Basic Metrics:
   Response Time: {metrics.response_time:.2f}ms
   Database Queries: {metrics.query_count}
   Memory Usage: {metrics.memory_overhead:.2f}MB
   Cache Hit Ratio: {metrics.cache_hit_ratio:.2%}

📊 Performance Analysis:
   Efficiency Score: {self._calculate_efficiency_score(metrics):.1f}/100
   Scalability Rating: {self._calculate_scalability_rating(metrics)}
   Optimization Potential: {self._calculate_optimization_potential(metrics):.1f}%

🎯 Recommendations:
{self._generate_optimization_recommendations(metrics)}

📈 Trend Analysis:
{self._generate_trend_analysis(metrics)}
        """
        
        return dashboard
    
    def _calculate_efficiency_score(self, metrics):
        """Calculate custom efficiency score."""
        score = 100
        
        # Penalize based on response time
        if metrics.response_time > 100:
            score -= (metrics.response_time - 100) / 10
        
        # Penalize based on query count
        if metrics.query_count > 5:
            score -= (metrics.query_count - 5) * 5
        
        # Reward cache performance
        score += metrics.cache_hit_ratio * 20
        
        return max(0, min(100, score))
    
    def _calculate_scalability_rating(self, metrics):
        """Calculate scalability rating."""
        if metrics.query_count < 5 and metrics.response_time < 100:
            return "Excellent"
        elif metrics.query_count < 10 and metrics.response_time < 200:
            return "Good"
        elif metrics.query_count < 20 and metrics.response_time < 500:
            return "Fair"
        else:
            return "Poor"
    
    def _generate_optimization_recommendations(self, metrics):
        """Generate custom optimization recommendations."""
        recommendations = []
        
        if metrics.query_count > 10:
            recommendations.append("   • Consider query optimization and caching")
        
        if metrics.cache_hit_ratio < 0.7:
            recommendations.append("   • Implement or improve caching strategy")
        
        if metrics.response_time > 300:
            recommendations.append("   • Investigate response time bottlenecks")
        
        if metrics.memory_overhead > 50:
            recommendations.append("   • Optimize memory usage")
        
        return '\n'.join(recommendations) if recommendations else "   • Performance is already well optimized"
    
    def _generate_trend_analysis(self, metrics):
        """Generate trend analysis (would use historical data in real implementation)."""
        return "   • Baseline established for future trend analysis"
    
    def test_with_enhanced_dashboard(self):
        """Test using enhanced dashboard."""
        
        with self.monitor_django_view("dashboard_test") as monitor:
            response = self.client.get('/api/test/')
        
        # Generate and display enhanced dashboard
        dashboard = self.create_enhanced_dashboard(monitor.metrics, "Test Endpoint Analysis")
        print(dashboard)
        
        # Make assertions based on dashboard calculations
        efficiency_score = self._calculate_efficiency_score(monitor.metrics)
        self.assertGreater(efficiency_score, 70, "Efficiency score should be above 70")
```

---

## Expert Best Practices

### 1. Monitoring Strategy

```python
class MonitoringStrategyTestCase(DjangoPerformanceAPITestCase):
    """Demonstrate expert monitoring strategies."""
    
    def test_strategic_monitoring_points(self):
        """Monitor at strategic points for maximum insight."""
        
        # Monitor database setup
        with self.monitor_django_model("test_data_creation") as setup_monitor:
            self._create_test_data()
        
        # Monitor API endpoint
        with self.monitor_django_view("api_request") as api_monitor:
            response = self.client.get('/api/strategic/')
        
        # Monitor response processing
        with self.monitor_serializer("response_processing") as process_monitor:
            processed_data = self._process_response(response.data)
        
        # Strategic analysis
        total_time = (setup_monitor.metrics.response_time + 
                     api_monitor.metrics.response_time + 
                     process_monitor.metrics.response_time)
        
        # Identify bottlenecks
        bottleneck_analysis = {
            'setup': setup_monitor.metrics.response_time / total_time,
            'api': api_monitor.metrics.response_time / total_time,
            'processing': process_monitor.metrics.response_time / total_time
        }
        
        print(f"Time distribution: {bottleneck_analysis}")
        
        # Assert balanced performance
        self.assertLess(max(bottleneck_analysis.values()), 0.7, 
                       "No single phase should dominate total time")
    
    def _create_test_data(self):
        """Create test data."""
        for i in range(10):
            User.objects.create_user(f'strategic_user_{i}', f'strategic{i}@example.com')
    
    def _process_response(self, data):
        """Process response data."""
        return [item for item in data if item.get('active', True)]
```

### 2. Performance Regression Prevention

```python
class RegressionPreventionTestCase(DjangoPerformanceAPITestCase):
    """Prevent performance regressions with expert techniques."""
    
    def test_performance_contract(self):
        """Establish and enforce performance contracts."""
        
        # Define performance contract
        performance_contract = {
            'max_response_time': 200,
            'max_query_count': 8,
            'max_memory_overhead': 30,
            'min_cache_hit_ratio': 0.7
        }
        
        with self.monitor_django_view("contract_test") as monitor:
            response = self.client.get('/api/contract/')
        
        # Enforce contract
        self._enforce_performance_contract(monitor.metrics, performance_contract)
    
    def _enforce_performance_contract(self, metrics, contract):
        """Enforce performance contract with detailed reporting."""
        
        violations = []
        
        if metrics.response_time > contract['max_response_time']:
            violations.append(f"Response time: {metrics.response_time:.2f}ms > {contract['max_response_time']}ms")
        
        if metrics.query_count > contract['max_query_count']:
            violations.append(f"Query count: {metrics.query_count} > {contract['max_query_count']}")
        
        if metrics.memory_overhead > contract['max_memory_overhead']:
            violations.append(f"Memory overhead: {metrics.memory_overhead:.2f}MB > {contract['max_memory_overhead']}MB")
        
        if metrics.cache_hit_ratio < contract['min_cache_hit_ratio']:
            violations.append(f"Cache hit ratio: {metrics.cache_hit_ratio:.2%} < {contract['min_cache_hit_ratio']:.2%}")
        
        if violations:
            self.fail(f"Performance contract violations:\n" + "\n".join(f"  • {v}" for v in violations))
    
    def test_performance_budget(self):
        """Implement performance budgeting."""
        
        # Define performance budget (total allowable cost)
        budget = {
            'total_time_budget': 1000,  # 1 second total
            'query_budget': 50,         # 50 queries total
            'memory_budget': 200        # 200MB total
        }
        
        operations = [
            ('/api/budget/1/', 'operation_1'),
            ('/api/budget/2/', 'operation_2'),
            ('/api/budget/3/', 'operation_3')
        ]
        
        total_spent = {'time': 0, 'queries': 0, 'memory': 0}
        
        for url, operation_name in operations:
            with self.monitor_django_view(operation_name) as monitor:
                response = self.client.get(url)
            
            # Add to budget spending
            total_spent['time'] += monitor.metrics.response_time
            total_spent['queries'] += monitor.metrics.query_count
            total_spent['memory'] += monitor.metrics.memory_overhead
        
        # Check budget compliance
        self.assertLess(total_spent['time'], budget['total_time_budget'], 
                       f"Exceeded time budget: {total_spent['time']:.2f}ms")
        self.assertLess(total_spent['queries'], budget['query_budget'],
                       f"Exceeded query budget: {total_spent['queries']}")
        self.assertLess(total_spent['memory'], budget['memory_budget'],
                       f"Exceeded memory budget: {total_spent['memory']:.2f}MB")
```

### 3. Advanced Debugging

```python
class AdvancedDebuggingTestCase(DjangoPerformanceAPITestCase):
    """Advanced debugging techniques."""
    
    def test_performance_profiling(self):
        """Detailed performance profiling."""
        
        with self.monitor_django_view("profiling_test") as monitor:
            # Enable detailed profiling
            with self._enable_query_profiling():
                response = self.client.get('/api/profile/')
        
        metrics = monitor.metrics
        
        # Analyze profiling data
        self._analyze_query_performance(metrics)
        self._analyze_memory_hotspots(metrics)
        self._generate_optimization_report(metrics)
    
    @contextmanager
    def _enable_query_profiling(self):
        """Enable detailed query profiling."""
        # Implementation would enable Django query logging
        try:
            yield
        finally:
            pass
    
    def _analyze_query_performance(self, metrics):
        """Analyze individual query performance."""
        # In real implementation, would analyze query logs
        print(f"Query analysis for {metrics.operation_name}")
    
    def _analyze_memory_hotspots(self, metrics):
        """Identify memory usage hotspots."""
        # In real implementation, would use memory profiling
        print(f"Memory analysis for {metrics.operation_name}")
    
    def _generate_optimization_report(self, metrics):
        """Generate detailed optimization recommendations."""
        # Generate comprehensive optimization strategy
        print(f"Optimization report for {metrics.operation_name}")
```

---

## Test Data Setup Strategy

### ⚠️ Critical Performance Testing Pattern: Strategic Data Setup

**IMPORTANT**: When using `DjangoPerformanceAPITestCase` with manual monitoring, be strategic about when and where you create test data. While you have explicit control over monitoring, test data creation can still impact your performance measurements.

#### ❌ Inefficient Pattern (Avoid)

```python
class PoorSetupTestCase(DjangoPerformanceAPITestCase):
    def test_search_performance(self):
        # ❌ BAD: Creating test data during monitoring period
        with self.monitor_django_view("search_operation") as monitor:
            # Data creation is now included in performance measurement!
            for i in range(100):
                User.objects.create_user(f'search_user_{i}', f'user{i}@test.com')
            
            # The actual operation we want to measure
            response = self.client.get('/api/users/search/?q=search')
        
        # Performance metrics now include data creation overhead
        self.assertResponseTimeLess(monitor, 500)  # Had to increase threshold!
```

#### ✅ Strategic Pattern (Best Practice)

```python
class OptimizedSetupTestCase(DjangoPerformanceAPITestCase):
    @classmethod
    def setUpClass(cls):
        """Heavy setup work done once, outside any monitoring."""
        super().setUpClass()
        cls._create_bulk_search_data()
    
    @classmethod
    def _create_bulk_search_data(cls):
        """Create test data efficiently using bulk operations."""
        # Bulk creation is faster and not monitored
        users = []
        for i in range(1000):
            users.append(User(
                username=f'search_user_{i}',
                email=f'user{i}@test.com',
                first_name=f'User{i}',
                last_name='SearchTest'
            ))
        User.objects.bulk_create(users, batch_size=100)
    
    def test_search_performance_isolated(self):
        """Test only the search operation with clean metrics."""
        # ✅ GOOD: Only monitor the actual operation
        with self.monitor_django_view("pure_search_operation") as monitor:
            response = self.client.get('/api/users/search/?q=search')
        
        # Clean performance measurement of just the search
        self.assertResponseTimeLess(monitor, 200)  # Realistic threshold
        self.assertQueriesLess(monitor, 5)         # Optimized query count
```

### Real-World Expert Pattern from Production

Here's how to structure complex performance tests with strategic setup:

```python
class ExpertUserSearchTestCase(DjangoPerformanceAPITestCase):
    @classmethod
    def setUpClass(cls):
        """Setup complex test scenarios once."""
        super().setUpClass()
        
        # Create realistic data volumes outside monitoring
        cls._setup_realistic_user_base()
        cls._setup_friend_relationships()
        cls._setup_privacy_settings()
    
    @classmethod
    def _setup_realistic_user_base(cls):
        """Create large user base efficiently."""
        # Use efficient bulk operations
        users = []
        for i in range(2000):
            users.append(User(
                username=f'perf_user_{i}',
                email=f'perf{i}@test.com',
                first_name=f'User{i}',
                last_name='Performance'
            ))
        User.objects.bulk_create(users, batch_size=500)
        
        # Create user profiles in bulk
        profiles = []
        for user in User.objects.filter(username__startswith='perf_user_'):
            profiles.append(UserProfile(
                user=user,
                bio=f'Performance test user {user.username}'
            ))
        UserProfile.objects.bulk_create(profiles, batch_size=500)
    
    @classmethod
    def _setup_friend_relationships(cls):
        """Setup complex relationship patterns."""
        users = list(User.objects.filter(username__startswith='perf_user_'))
        
        # Create realistic friend networks efficiently
        for i in range(0, len(users), 10):
            user_group = users[i:i+10]
            for user in user_group:
                # Each user is friends with 2-3 others in their group
                friends = user_group[1:4] if user == user_group[0] else user_group[:3]
                user.profile.friends.add(*friends)
    
    def setUp(self):
        """Light per-test setup."""
        super().setUp()
        
        # Only create essential auth user per test
        self.test_user = User.objects.create_user(
            username='test_authenticator',
            email='test@auth.com'
        )
        self.client.force_authenticate(user=self.test_user)
    
    def test_simple_search_clean_measurement(self):
        """Test search with clean performance measurement."""
        # All data already exists, only measure the search operation
        with self.monitor_django_view("isolated_search") as monitor:
            response = self.client.get('/api/users/search/?q=perf_user')
        
        # Clean assertions on just the search operation
        self.assertResponseTimeLess(monitor, 150)
        self.assertQueriesLess(monitor, 4)  # Expect exactly 4 optimized queries
        self.assertMemoryLess(monitor, 25)
        
        # Verify search worked
        self.assertEqual(response.status_code, 200)
        self.assertGreater(len(response.data['results']), 0)
    
    def test_complex_filtered_search(self):
        """Test complex search with realistic filters."""
        # Create some test-specific data if needed
        premium_user = User.objects.create_user('premium_test', 'premium@test.com')
        premium_user.profile.account_type = 'premium'
        premium_user.profile.save()
        
        # Monitor only the actual search operation
        with self.monitor_django_view("complex_filtered_search") as monitor:
            response = self.client.get(
                '/api/users/search/?q=premium&account_type=premium&sort=recent'
            )
        
        # More lenient thresholds for complex operations
        self.assertResponseTimeLess(monitor, 300)
        self.assertQueriesLess(monitor, 8)
        
        # Verify correct filtering
        self.assertEqual(response.status_code, 200)
        for user in response.data['results']:
            if user['username'] == 'premium_test':
                self.assertEqual(user['account_type'], 'premium')
    
    def test_comprehensive_search_analysis(self):
        """Use comprehensive analysis for detailed insights."""
        
        # Run comprehensive analysis on the search operation
        metrics = self.run_comprehensive_analysis(
            operation_name="UserSearchDetailed",
            test_function=lambda: self.client.get('/api/users/search/?q=perf&limit=50'),
            operation_type="search_view",
            expect_response_under=200,
            expect_queries_under=6,
            expect_memory_under=40,
            expect_cache_hit_ratio_above=0.7,
            print_analysis=True,
            auto_detect_n_plus_one=True,
            show_scoring=True,
            operation_context={
                'search_term': 'perf',
                'result_limit': 50,
                'data_volume': 'large'
            }
        )
        
        # Assert comprehensive performance
        self.assertNoNPlusOne(metrics)
        self.assertGoodCachePerformance(metrics)
        
        # Custom analysis
        search_efficiency = len(metrics.search_results) / metrics.query_count if metrics.query_count > 0 else 0
        self.assertGreater(search_efficiency, 10, "Search should return many results per query")
    
    def test_monitoring_multiple_phases(self):
        """Monitor different phases of a complex operation separately."""
        
        # Phase 1: User authentication and permission check
        with self.monitor_django_view("auth_phase") as auth_monitor:
            self.client.force_authenticate(user=self.test_user)
            auth_response = self.client.get('/api/auth/check/')
        
        # Phase 2: Main search operation
        with self.monitor_django_view("search_phase") as search_monitor:
            search_response = self.client.get('/api/users/search/?q=perf_user')
        
        # Phase 3: Result post-processing
        with self.monitor_django_view("processing_phase") as process_monitor:
            processed_results = self._enrich_search_results(search_response.data['results'])
        
        # Analyze each phase independently
        self.assertResponseTimeLess(auth_monitor, 50)    # Auth should be very fast
        self.assertResponseTimeLess(search_monitor, 200) # Search is main operation
        self.assertResponseTimeLess(process_monitor, 100) # Processing should be efficient
        
        # Total operation analysis
        total_time = (auth_monitor.metrics.response_time + 
                     search_monitor.metrics.response_time + 
                     process_monitor.metrics.response_time)
        
        self.assertLess(total_time, 350, "Total operation should complete efficiently")
        
        # Identify bottlenecks
        if search_monitor.metrics.response_time > 150:
            print("⚠️  Search phase is the bottleneck - consider query optimization")
        
        if process_monitor.metrics.response_time > 75:
            print("⚠️  Processing phase is slow - consider algorithm optimization")
    
    def _enrich_search_results(self, results):
        """Simulate result post-processing."""
        # Add additional data to search results
        enriched = []
        for result in results:
            enriched_result = result.copy()
            enriched_result['enriched_data'] = f"Processed_{result['id']}"
            enriched.append(enriched_result)
        return enriched
```

### Key Principles for Expert Performance Testing

1. **Separate Setup from Measurement**: Create test data in `setUpClass()` or strategic helper methods
2. **Use Bulk Operations**: `bulk_create()`, `bulk_update()` for efficient data creation  
3. **Monitor Specific Phases**: Use multiple monitors to identify bottlenecks
4. **Realistic Data Volumes**: Test with production-like data sizes
5. **Strategic Assertions**: Different thresholds for different operation complexities

### Advanced Monitoring Patterns

```python
class AdvancedMonitoringTestCase(DjangoPerformanceAPITestCase):
    def test_conditional_monitoring(self):
        """Monitor conditionally based on operation complexity."""
        
        # Light operation - strict monitoring
        with self.monitor_django_view("light_operation") as light_monitor:
            response = self.client.get('/api/users/me/')
        
        self.assertResponseTimeLess(light_monitor, 50)   # Very strict
        self.assertQueriesLess(light_monitor, 2)         # Minimal queries
        
        # Heavy operation - appropriate monitoring  
        with self.monitor_django_view("heavy_operation") as heavy_monitor:
            heavy_monitor.expect_response_under(500)     # More lenient
            heavy_monitor.expect_queries_under(15)       # Account for complexity
            
            response = self.client.get('/api/users/analytics/complex/')
        
        # The monitor automatically validates expectations on exit
        
    def test_comparative_monitoring(self):
        """Compare different implementation approaches."""
        
        # Approach 1: Basic implementation
        with self.monitor_django_view("basic_approach") as basic_monitor:
            response1 = self.client.get('/api/data/basic/')
        
        # Approach 2: Optimized implementation  
        with self.monitor_django_view("optimized_approach") as opt_monitor:
            response2 = self.client.get('/api/data/optimized/')
        
        # Assert optimization actually improved performance
        self.assertLess(
            opt_monitor.metrics.response_time,
            basic_monitor.metrics.response_time,
            "Optimized approach should be faster"
        )
        
        self.assertLessEqual(
            opt_monitor.metrics.query_count,
            basic_monitor.metrics.query_count,
            "Optimized approach should not use more queries"
        )
        
        # Calculate and report improvement
        improvement = ((basic_monitor.metrics.response_time - opt_monitor.metrics.response_time) 
                      / basic_monitor.metrics.response_time * 100)
        
        print(f"Performance improvement: {improvement:.1f}% faster")
        self.assertGreater(improvement, 20, "Should achieve at least 20% improvement")
```

By following these expert patterns, you get precise, meaningful performance measurements that accurately reflect your application's real-world performance characteristics.

---

## Production-Grade Performance Testing Patterns

### Simple, Clean Performance Testing (Recommended for Most Use Cases)

Based on real production code, here's how to write clean, maintainable performance tests:

```python
class PendingFriendRequestsPerformanceTest(DjangoPerformanceAPITestCase):
    """
    Simple performance tests for friend request API endpoints.
    
    Each test monitors the API call and checks 3 key metrics:
    - Response time (should be fast)
    - Memory usage (should be reasonable)  
    - Query count (should be optimized)
    
    Note: Memory assertions use 150MB threshold to account for:
    - Django framework baseline (~90-100MB)
    - Test database and fixtures
    - Mercury monitoring overhead
    - Python garbage collection delays
    """
    
    @classmethod
    def setUpTestData(cls):
        """Create all test data once using fixtures."""
        # Create main test user
        cls.test_user = User.objects.create_user(
            username='perf_test_user',
            email='perf@test.com',
            password='testpass123'
        )
        
        # Create bulk users for performance testing (25 users)
        cls.bulk_users = create_bulk_test_users('perf', 25)
        
        # Create students and teachers using fixtures
        cls.students = create_students_bulk()
        cls.teachers = create_teachers_bulk()
        
        # Set up some friend relationships
        setup_friend_relationships(cls.students, cls.teachers)
        
        # Create friend requests TO our test user from bulk users
        cls.incoming_requests = []
        for i, sender in enumerate(cls.bulk_users[:10]):
            request = ProfileFriendRequest.objects.create(
                sender=sender.profile,
                receiver=cls.test_user.profile,
                message=f"Friend request {i}"
            )
            cls.incoming_requests.append(request)
    
    def setUp(self):
        """Set up authenticated client for each test."""
        self.client = APIClient()
        self.client.force_authenticate(user=self.test_user)
    
    def test_list_pending_requests_performance(self):
        """Test performance of listing pending friend requests."""
        if MERCURY_AVAILABLE:
            # Monitor the API call
            with monitor_django_view("list_pending_requests") as monitor:
                response = self.client.get('/api/friend-requests/pending/')
            
            # Regular assertions
            self.assertEqual(response.status_code, status.HTTP_200_OK)
            self.assertEqual(len(response.data['results']), 10)  # We have 10 incoming requests
            
            # Performance assertions - the key part!
            self.assertResponseTimeLess(monitor.metrics, 100, "List requests should be fast")
            self.assertMemoryLess(monitor.metrics, 150, "Should use reasonable memory")
            self.assertQueriesLess(monitor.metrics, 5, "Should use optimized queries")
        else:
            # Fallback without monitoring
            response = self.client.get('/api/friend-requests/pending/')
            self.assertEqual(response.status_code, status.HTTP_200_OK)
    
    def test_send_friend_request_performance(self):
        """Test performance of sending a friend request."""
        # Use a bulk user that doesn't have a friend request yet
        receiver = self.bulk_users[20]  # Use user at index 20 (no existing requests)
        
        if MERCURY_AVAILABLE:
            # Monitor the API call
            with monitor_django_view("send_friend_request") as monitor:
                response = self.client.post(
                    '/api/friend-requests/send/',
                    data=json.dumps({'receiver_profile_id': receiver.profile.id}),
                    content_type='application/json'
                )
            
            # Regular assertions
            self.assertEqual(response.status_code, status.HTTP_201_CREATED)
            self.assertIn('request_id', response.data)
            
            # Performance assertions
            self.assertResponseTimeLess(monitor.metrics, 150, "Send request should be fast")
            self.assertMemoryLess(monitor.metrics, 150, "Should use minimal memory")
            self.assertQueriesLess(monitor.metrics, 10, "Should minimize queries")
        else:
            response = self.client.post(
                '/api/friend-requests/send/',
                data=json.dumps({'receiver_profile_id': receiver.profile.id}),
                content_type='application/json'
            )
            self.assertEqual(response.status_code, status.HTTP_201_CREATED)
```

### Advanced Demonstration with Expert Patterns

Here's how to showcase advanced performance testing features:

```python
class AdvancedMercuryDemo(DjangoPerformanceAPITestCase):
    """
    Advanced demonstration of manual monitoring with educational value.
    
    Shows expert techniques:
    - Manual monitoring vs automated monitoring
    - Custom thresholds and expectations
    - N+1 query detection patterns
    - Complex business logic performance testing
    """
    
    def setUp(self):
        """Set up test data for friend request scenarios."""
        super().setUp()
        
        # Clean up any existing test data
        User.objects.filter(username__startswith='demo_').delete()
        
        # Create test users for complex scenarios
        self.sender_user = User.objects.create_user(
            username='demo_sender',
            email='sender@demo.com',
            first_name='Alice',
            last_name='Sender'
        )
        
        self.receiver_user = User.objects.create_user(
            username='demo_receiver', 
            email='receiver@demo.com',
            first_name='Bob',
            last_name='Receiver'
        )
        
        # Set up authenticated client
        self.client = APIClient()
        self.client.force_authenticate(user=self.sender_user)
    
    def test_friend_request_creation_manual_monitoring(self):
        """
        Test friend request creation with manual monitoring.
        
        Demonstrates:
        1. Explicit monitoring control with context managers
        2. Direct access to performance metrics
        3. Custom assertion patterns
        4. Business logic validation combined with performance testing
        """
        print("\n📊 Testing Friend Request Creation (Manual Monitoring)...")
        
        # Manual monitoring gives you precise control
        with monitor_django_view("friend_request_manual_demo") as monitor:
            # Everything inside this context is monitored
            response = self.client.post('/api/friend-requests/send/', {
                'receiver_profile_id': self.receiver_user.profile.id
            })
        
        # Direct access to performance metrics
        metrics = monitor.metrics
        print(f"🔍 Direct Metrics Access:")
        print(f"   Response Time: {metrics.response_time:.2f}ms")
        print(f"   Query Count: {metrics.query_count}")
        print(f"   Memory Usage: {metrics.memory_overhead:.2f}MB")
        
        # Standard functional assertions
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertIn('detail', response.data)
        self.assertIn('request_id', response.data)
        
        # Performance assertions using base class methods
        self.assertResponseTimeLess(metrics, 200, "Friend request creation should be fast")
        self.assertQueriesLess(metrics, 15, "Should not require excessive queries")
        self.assertMemoryLess(metrics, 100, "Memory usage should be reasonable")
        
        # Verify business logic worked
        friend_request = ProfileFriendRequest.objects.filter(
            sender=self.sender_user.profile,
            receiver=self.receiver_user.profile
        ).first()
        self.assertIsNotNone(friend_request)
        
        print("✅ Manual monitoring and assertions completed")
    
    def test_comprehensive_analysis_pattern(self):
        """
        Demonstrate the comprehensive analysis method for complex scenarios.
        
        This shows how to use run_comprehensive_analysis method
        for detailed performance evaluation with custom expectations.
        """
        print("🎯 Comprehensive Analysis: Complex Friend Request Scenario")
        
        # Define the operation to analyze
        def complex_friend_request_operation():
            # Create friend request
            response1 = self.client.post('/api/friend-requests/send/', {
                'receiver_profile_id': self.receiver_user.profile.id
            })
            
            # Get the created request 
            friend_request = ProfileFriendRequest.objects.get(
                sender=self.sender_user.profile,
                receiver=self.receiver_user.profile
            )
            
            # Switch users and accept
            self.client.force_authenticate(user=self.receiver_user)
            response2 = self.client.post(f'/api/friend-requests/{friend_request.pk}/accept/')
            
            return response1, response2
        
        # Run comprehensive analysis with custom expectations
        metrics = self.run_comprehensive_analysis(
            operation_name="complex_friend_request_flow",
            test_function=complex_friend_request_operation,
            operation_type="create_view",         # Helps set appropriate thresholds
            expect_response_under=800,            # Allow time for complex operation
            expect_queries_under=30,              # Multiple operations expected
            expect_memory_under=120,              # Higher memory tolerance
            print_analysis=True,                  # Show detailed analysis
            show_scoring=True,                    # Include performance scoring
            auto_detect_n_plus_one=True          # Check for N+1 patterns
        )
        
        # The comprehensive analysis provides detailed insights
        print(f"📋 Comprehensive Analysis Results:")
        print(f"   Overall Grade: {metrics.performance_score.grade}")
        print(f"   Database Efficiency: {metrics.performance_score.database_efficiency:.1f}%")
        print(f"   Response Time Score: {metrics.performance_score.response_time_score:.1f}%")
        print(f"   Memory Efficiency: {metrics.performance_score.memory_efficiency:.1f}%")
        
        print("✅ Comprehensive analysis completed with detailed insights")
    
    def test_n_plus_one_detection_demonstration(self):
        """
        Intentionally create N+1 queries to demonstrate detection.
        
        This test purposely creates a performance issue to show how
        manual monitoring can detect and help debug N+1 query patterns.
        
        NOTE: This test is EXPECTED to trigger performance warnings!
        """
        print("\n🔍 Demonstrating N+1 Query Detection...")
        print("⚠️  This test intentionally creates N+1 queries for educational purposes")
        
        # Create multiple users to amplify N+1 effect
        bulk_users = []
        for i in range(5):
            user = User.objects.create_user(
                username=f'demo_bulk_{i}',
                email=f'bulk{i}@demo.com'
            )
            bulk_users.append(user)
        
        # Create friend requests that will cause N+1 when accessed inefficiently
        for user in bulk_users:
            ProfileFriendRequest.objects.create(
                sender=self.sender_user.profile,
                receiver=user.profile
            )
        
        # Monitor the potentially problematic endpoint
        with monitor_django_view("n_plus_one_demo") as monitor:
            response = self.client.get('/api/friend-requests/pending/?type=sent')
        
        metrics = monitor.metrics
        
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        
        # Analyze N+1 patterns manually
        print(f"📊 N+1 Analysis:")
        print(f"   Query Count: {metrics.query_count}")
        print(f"   Result Count: {len(response.data['results'])}")
        
        if metrics.query_count > len(response.data['results']) + 2:
            print("🚨 Potential N+1 detected: Query count exceeds expected pattern")
            print("💡 Consider using select_related() or prefetch_related()")
        else:
            print("✅ Query pattern looks optimized")
        
        print("🎓 This demonstrates how to manually detect and debug N+1 issues")
```

### Integration Patterns for Production Code

```python
class IntegratedPerformanceDemo(DjangoPerformanceAPITestCase):
    """
    Demonstration of integrating performance testing with real business logic.
    
    Shows how to combine:
    - Functional testing with performance validation
    - Complex business operations monitoring
    - Error handling with performance implications
    """
    
    def setUp(self):
        """Set up for integration tests."""
        super().setUp()
        
        # Create test users with different roles
        self.admin_user = User.objects.create_user(
            username='integrated_admin',
            email='admin@integrated.com',
            is_superuser=True,
            is_staff=True
        )
        
        self.regular_user = User.objects.create_user(
            username='integrated_user',
            email='user@integrated.com'
        )
        
        self.client = APIClient()
    
    def test_permission_performance_integration(self):
        """
        Test how authentication and permissions affect performance.
        
        Demonstrates monitoring different user contexts and their
        performance implications.
        """
        print("🔗 Testing Permission Performance Impact")
        
        # Test anonymous user performance
        with monitor_django_view("anonymous_access") as anon_monitor:
            response = self.client.get('/api/friend-requests/pending/')
        
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
        self.assertResponseTimeLess(anon_monitor.metrics, 50, "Auth check should be very fast")
        
        # Test regular user performance
        self.client.force_authenticate(user=self.regular_user)
        
        with monitor_django_view("regular_user_access") as regular_monitor:
            response = self.client.get('/api/friend-requests/pending/')
        
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertResponseTimeLess(regular_monitor.metrics, 200, "Regular access should be fast")
        
        # Test admin user performance (might have different queries)
        self.client.force_authenticate(user=self.admin_user)
        
        with monitor_django_view("admin_user_access") as admin_monitor:
            response = self.client.get('/api/friend-requests/pending/')
        
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        
        # Compare performance across user types
        print(f"📊 Permission Performance Comparison:")
        print(f"   Anonymous: {anon_monitor.metrics.response_time:.1f}ms")
        print(f"   Regular: {regular_monitor.metrics.response_time:.1f}ms")
        print(f"   Admin: {admin_monitor.metrics.response_time:.1f}ms")
        
        # Admin should not be significantly slower than regular users
        self.assertLess(
            admin_monitor.metrics.response_time,
            regular_monitor.metrics.response_time * 2,
            "Admin performance should not be drastically worse"
        )
        
        print("✅ Permission-based performance analysis complete")
    
    def test_error_handling_performance(self):
        """
        Test how error conditions affect performance.
        
        Important: Error handling should be fast and not cause
        performance degradation.
        """
        print("⚠️  Testing Error Handling Performance")
        
        self.client.force_authenticate(user=self.regular_user)
        
        # Test duplicate friend request error
        ProfileFriendRequest.objects.create(
            sender=self.regular_user.profile,
            receiver=self.admin_user.profile
        )
        
        with monitor_django_view("duplicate_request_error") as error_monitor:
            response = self.client.post('/api/friend-requests/send/', {
                'receiver_profile_id': self.admin_user.profile.id
            })
        
        # Should be an error response
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
        
        # Error handling should still be fast
        self.assertResponseTimeLess(error_monitor.metrics, 100, "Error responses should be fast")
        self.assertQueriesLess(error_monitor.metrics, 5, "Error checks should be efficient")
        
        print(f"📊 Error Handling Metrics:")
        print(f"   Response Time: {error_monitor.metrics.response_time:.1f}ms")
        print(f"   Query Count: {error_monitor.metrics.query_count}")
        
        print("✅ Error handling performance validated")
```

### Key Production Patterns from Real Code

1. **Simple 3-Metric Pattern**: Focus on response time, memory, and query count
2. **setUpTestData for Efficiency**: Create test data once, use many times
3. **Realistic Memory Thresholds**: Account for Django baseline (~150MB total)
4. **Graceful Fallbacks**: Handle Mercury unavailability elegantly
5. **Educational Value**: Include print statements and explanations
6. **Business Logic Integration**: Combine functional and performance testing
7. **Error Condition Testing**: Ensure error paths are also performant

These patterns from real production code show how to write maintainable, educational, and comprehensive performance tests that provide genuine value to development teams.

---

This expert-level guide demonstrates the full power and flexibility of `DjangoPerformanceAPITestCase` for sophisticated performance testing scenarios. The explicit control it provides makes it ideal for complex applications where precise performance monitoring and custom analysis workflows are required.