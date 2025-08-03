# Development Testing C

Learn how to create, fix, and run tests with the Django Mercury C testing system.

## Understanding the C Test System

Django Mercury uses a comprehensive C testing framework built around the `c_test_runner.sh` script. The system helps you test C extensions safely and efficiently.

### **What Makes Our C Testing Special**

**Memory Safety Focus**: Every test includes memory leak detection and safety checks
**Performance Monitoring**: Tests are categorized by execution speed for optimization
**Cross-Platform Support**: Tests work on Linux, macOS, and Windows environments
**Educational Feedback**: Clear error messages help you learn C performance concepts

## Quick Start

### **Run All C Tests**
```bash
./c_test_runner.sh
```

### **Run Tests with Coverage Analysis**
```bash
./c_test_runner.sh coverage
```

### **Run All Tests and Coverage**
```bash
./c_test_runner.sh all
```

### **Run Memory Safety Checks**
```bash
./c_test_runner.sh memcheck
```

### **Run Performance Benchmarks**
```bash
./c_test_runner.sh benchmark
```

## Available Commands

The `c_test_runner.sh` script provides several testing modes:

- **test** - Run simple C tests (default)
- **coverage** - Run tests with coverage analysis
- **all** - Run all tests and coverage
- **clean** - Clean test artifacts
- **build** - Build C libraries only
- **benchmark** - Run performance benchmarks
- **memcheck** - Run memory safety checks (Linux only)
- **help** - Show help message

## Test Structure

Django Mercury organizes C tests by complexity and functionality:

```
c_core/tests/
├── simple_test_*.c          # Basic functionality tests
├── comprehensive_test_*.c   # Complex integration tests
├── edge_test_*.c           # Edge cases and error conditions
└── coverage/               # Coverage analysis output
```

### **Simple Tests** (`simple_test_*.c`)
Basic unit tests for individual functions:
- `simple_test_metrics_engine.c` - Metrics calculation functions
- `simple_test_performance_monitor.c` - Core monitoring operations
- `simple_test_query_analyzer.c` - SQL query analysis
- `simple_test_test_orchestrator.c` - Test coordination
- `simple_test_common.c` - Common utility functions
- `simple_test_advanced.c` - Advanced feature tests

### **Comprehensive Tests** (`comprehensive_test_*.c`)
Integration tests that test multiple components together:
- `comprehensive_test_performance_monitor.c` - Full monitoring workflows
- `comprehensive_test_test_orchestrator.c` - Complex test scenarios

### **Edge Tests** (`edge_test_*.c`)
Error handling and boundary condition tests:
- `edge_test_performance_monitor.c` - Error conditions and limits
- `edge_test_test_orchestrator.c` - Failure scenarios

## Writing Your First C Test

### **Basic Test Structure**

```c
/**
 * @file simple_test_my_feature.c
 * @brief Test suite for my new feature functionality
 * @author Your Name
 * @date Current Date
 * 
 * This file tests the basic functionality of my new feature,
 * including normal operations and error handling.
 */

#include <stdio.h>
#include <stdlib.h>
#include <assert.h>
#include <string.h>

// Include the header for the module being tested
#include "my_feature.h"

/**
 * @brief Test basic functionality of my feature
 * @return 0 on success, 1 on failure
 */
int test_basic_functionality() {
    printf("Testing basic functionality...\n");
    
    // Arrange: Set up test data
    const char* input = "test_input";
    char output[256];
    
    // Act: Run the function being tested
    int result = my_feature_process(input, output, sizeof(output));
    
    // Assert: Check the results
    if (result != 0) {
        printf("ERROR: Expected success, got error code %d\n", result);
        return 1;
    }
    
    if (strcmp(output, "expected_output") != 0) {
        printf("ERROR: Expected 'expected_output', got '%s'\n", output);
        return 1;
    }
    
    printf("✅ Basic functionality test passed\n");
    return 0;
}

/**
 * @brief Test error handling with invalid input
 * @return 0 on success, 1 on failure
 */
int test_error_handling() {
    printf("Testing error handling...\n");
    
    char output[256];
    
    // Test with NULL input - should return error
    int result = my_feature_process(NULL, output, sizeof(output));
    if (result == 0) {
        printf("ERROR: Expected error with NULL input, got success\n");
        return 1;
    }
    
    // Test with NULL output buffer - should return error
    result = my_feature_process("test", NULL, 256);
    if (result == 0) {
        printf("ERROR: Expected error with NULL output, got success\n");
        return 1;
    }
    
    printf("✅ Error handling test passed\n");
    return 0;
}

/**
 * @brief Main test runner
 * @return 0 if all tests pass, 1 if any test fails
 */
int main() {
    printf("🚀 Starting My Feature Test Suite\n");
    printf("================================\n");
    
    int failed_tests = 0;
    
    // Run all test functions
    failed_tests += test_basic_functionality();
    failed_tests += test_error_handling();
    
    printf("\n📊 Test Results:\n");
    if (failed_tests == 0) {
        printf("✅ All tests passed!\n");
        return 0;
    } else {
        printf("❌ %d test(s) failed\n", failed_tests);
        return 1;
    }
}
```

### **Performance Monitoring Test**

```c
/**
 * @brief Test performance monitoring functionality
 * @return 0 on success, 1 on failure
 */
int test_performance_monitoring() {
    printf("Testing performance monitoring...\n");
    
    // Initialize performance monitor
    PerformanceMonitor* monitor = performance_monitor_create("test_operation");
    if (!monitor) {
        printf("ERROR: Failed to create performance monitor\n");
        return 1;
    }
    
    // Start monitoring
    performance_monitor_start(monitor);
    
    // Simulate work that takes some time
    usleep(10000); // 10 milliseconds
    
    // Stop monitoring
    performance_monitor_stop(monitor);
    
    // Check that time was measured
    double response_time = performance_monitor_get_response_time(monitor);
    if (response_time < 0.005) { // Less than 5ms
        printf("ERROR: Response time too low: %f\n", response_time);
        performance_monitor_destroy(monitor);
        return 1;
    }
    
    if (response_time > 0.1) { // More than 100ms
        printf("ERROR: Response time too high: %f\n", response_time);
        performance_monitor_destroy(monitor);
        return 1;
    }
    
    // Clean up
    performance_monitor_destroy(monitor);
    
    printf("✅ Performance monitoring test passed (%.3fms)\n", response_time * 1000);
    return 0;
}
```

### **Memory Safety Test**

```c
/**
 * @brief Test memory allocation and deallocation
 * @return 0 on success, 1 on failure
 */
int test_memory_safety() {
    printf("Testing memory safety...\n");
    
    // Test multiple allocations and deallocations
    for (int i = 0; i < 100; i++) {
        char* buffer = malloc(1024);
        if (!buffer) {
            printf("ERROR: Failed to allocate memory on iteration %d\n", i);
            return 1;
        }
        
        // Use the buffer to ensure it's valid
        memset(buffer, 0x42, 1024);
        
        // Check the buffer was written correctly
        if (buffer[0] != 0x42 || buffer[1023] != 0x42) {
            printf("ERROR: Buffer corruption detected on iteration %d\n", i);
            free(buffer);
            return 1;
        }
        
        free(buffer);
    }
    
    printf("✅ Memory safety test passed (100 allocations)\n");
    return 0;
}
```

## Running Tests

### **Basic Test Execution**

```bash
# Run all tests
./c_test_runner.sh

# Run specific test type
./c_test_runner.sh test

# Clean and rebuild
./c_test_runner.sh clean
./c_test_runner.sh build
```

### **Coverage Analysis**

```bash
# Run tests with coverage
./c_test_runner.sh coverage

# This generates:
# - Console coverage report
# - HTML coverage report in c_core/tests/coverage/
# - Line-by-line coverage analysis
```

### **Memory Safety Checks**

```bash
# Run memory checks (Linux only - requires valgrind)
./c_test_runner.sh memcheck

# This checks for:
# - Memory leaks
# - Buffer overflows
# - Use of uninitialized memory
# - Double-free errors
```

### **Performance Benchmarks**

```bash
# Run performance benchmarks
./c_test_runner.sh benchmark

# This measures:
# - Function execution times
# - Memory usage patterns
# - CPU utilization
```

## Understanding Test Output

### **Basic Test Output**

```
╔════════════════════════════════════════════════════════════╗
║          Django Mercury C Core Test Runner                ║
╚════════════════════════════════════════════════════════════╝

ℹ️  Running simple C tests...
🔧 Simple tests
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🚀 Starting Simple Test Suite
================================
Testing basic functionality...
✅ Basic functionality test passed
Testing error handling...
✅ Error handling test passed

📊 Test Results:
✅ All tests passed!

✅ Simple tests completed successfully!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ C test runner completed!
```

### **Coverage Analysis Output**

```
📊 Coverage Summary:
File: performance_monitor.c
Lines: 245 / 280 (87.5%)
Functions: 18 / 20 (90.0%)
Branches: 142 / 168 (84.5%)

Overall Coverage: 87.3%

Uncovered Lines:
  performance_monitor.c:156 - Error handling path
  performance_monitor.c:203 - Cleanup edge case
  query_analyzer.c:89 - Complex query parsing
```

### **Memory Check Output**

```
==12345== Memcheck, a memory error detector
==12345== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==12345== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==12345== Command: ./simple_test_performance_monitor
==12345==

✅ All tests passed!

==12345==
==12345== HEAP SUMMARY:
==12345==     in use at exit: 0 bytes in 0 blocks
==12345==   total heap usage: 150 allocs, 150 frees, 76,800 bytes allocated
==12345==
==12345== All heap blocks were freed -- no leaks are possible
==12345==
==12345== For lists of detected and suppressed errors, rerun with: -s
==12345== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

## Debugging C Test Failures

### **Compilation Errors**

```bash
# Check if required tools are installed
./c_test_runner.sh help

# Install missing tools on Ubuntu/Debian
sudo apt-get install build-essential

# Install missing tools on macOS
xcode-select --install
```

### **Runtime Errors**

```bash
# Run with debug symbols
cd c_core
make clean
make CFLAGS="-g -O0" test

# Use gdb for debugging
gdb ./simple_test_performance_monitor
(gdb) run
(gdb) bt  # Show backtrace on crash
```

### **Memory Errors**

```bash
# Check for memory leaks
./c_test_runner.sh memcheck

# Use AddressSanitizer for detailed error info
cd c_core
make clean
make CFLAGS="-fsanitize=address -g" test
```

## Writing Effective C Tests

### **Test Naming Conventions**

```c
// ✅ Good: Descriptive test names
int test_calculates_performance_score_correctly_for_fast_response();
int test_handles_null_pointer_gracefully();
int test_memory_allocation_failure_recovery();

// ❌ Bad: Unclear test names
int test1();
int test_performance();
int test_stuff();
```

### **Error Handling**

```c
// ✅ Good: Check all return values
int test_file_operations() {
    FILE* file = fopen("test.txt", "w");
    if (!file) {
        printf("ERROR: Failed to open file for writing\n");
        return 1;
    }
    
    int write_result = fprintf(file, "test data");
    if (write_result < 0) {
        printf("ERROR: Failed to write to file\n");
        fclose(file);
        return 1;
    }
    
    fclose(file);
    return 0;
}

// ❌ Bad: Ignore return values
int test_file_operations_bad() {
    FILE* file = fopen("test.txt", "w");
    fprintf(file, "test data");  // No error checking
    fclose(file);
    return 0;
}
```

### **Memory Management**

```c
// ✅ Good: Always free allocated memory
int test_with_proper_cleanup() {
    char* buffer = malloc(1024);
    if (!buffer) {
        return 1;  // Allocation failed
    }
    
    // Use buffer...
    
    free(buffer);  // Always free
    return 0;
}

// ✅ Good: Check for allocation failure
int test_allocation_handling() {
    for (int i = 0; i < 1000; i++) {
        char* ptr = malloc(1024 * 1024);  // 1MB
        if (!ptr) {
            printf("Allocation failed at iteration %d (expected)\n", i);
            break;  // Handle failure gracefully
        }
        free(ptr);
    }
    return 0;
}
```

### **Performance Testing**

```c
// ✅ Good: Measure actual performance
int test_performance_requirements() {
    clock_t start = clock();
    
    // Run the operation 1000 times
    for (int i = 0; i < 1000; i++) {
        my_fast_function("test_data");
    }
    
    clock_t end = clock();
    double cpu_time = ((double)(end - start)) / CLOCKS_PER_SEC;
    double time_per_call = cpu_time / 1000.0;
    
    // Should complete in under 1ms per call
    if (time_per_call > 0.001) {
        printf("ERROR: Function too slow: %.3fms per call\n", time_per_call * 1000);
        return 1;
    }
    
    printf("✅ Performance test passed: %.3fms per call\n", time_per_call * 1000);
    return 0;
}
```

## Adding New Test Files

### **Create New Test File**

1. Create test file in appropriate category:
```bash
touch c_core/tests/simple_test_my_feature.c
```

2. Add Doxygen documentation header:
```c
/**
 * @file simple_test_my_feature.c
 * @brief Test suite for my feature functionality
 * @author Your Name
 * @date 2024-01-01
 * 
 * Tests the my_feature module including:
 * - Basic functionality
 * - Error handling
 * - Performance characteristics
 * - Memory safety
 */
```

3. Update Makefile to include new test:
```makefile
# Add to SIMPLE_TESTS variable
SIMPLE_TESTS += simple_test_my_feature
```

### **Test File Categories**

**Simple Tests**: Test individual functions
- File pattern: `simple_test_*.c`
- Focus: Unit testing single functions
- Runtime: < 1 second

**Comprehensive Tests**: Test component integration
- File pattern: `comprehensive_test_*.c`
- Focus: Multiple components working together
- Runtime: < 5 seconds

**Edge Tests**: Test error conditions
- File pattern: `edge_test_*.c`
- Focus: Error handling and boundary conditions
- Runtime: < 2 seconds

## Common Testing Patterns

### **Testing Functions with Output Parameters**

```c
int test_function_with_output() {
    char output[256];
    size_t output_len = sizeof(output);
    
    int result = my_function("input", output, &output_len);
    
    if (result != 0) {
        printf("ERROR: Function returned error: %d\n", result);
        return 1;
    }
    
    if (output_len == 0) {
        printf("ERROR: No output generated\n");
        return 1;
    }
    
    if (strcmp(output, "expected") != 0) {
        printf("ERROR: Wrong output: '%s'\n", output);
        return 1;
    }
    
    return 0;
}
```

### **Testing Thread Safety**

```c
#include <pthread.h>

typedef struct {
    int thread_id;
    int* shared_counter;
    pthread_mutex_t* mutex;
} thread_data_t;

void* worker_thread(void* arg) {
    thread_data_t* data = (thread_data_t*)arg;
    
    for (int i = 0; i < 1000; i++) {
        pthread_mutex_lock(data->mutex);
        (*data->shared_counter)++;
        pthread_mutex_unlock(data->mutex);
    }
    
    return NULL;
}

int test_thread_safety() {
    const int num_threads = 4;
    pthread_t threads[num_threads];
    thread_data_t thread_data[num_threads];
    int shared_counter = 0;
    pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
    
    // Start threads
    for (int i = 0; i < num_threads; i++) {
        thread_data[i].thread_id = i;
        thread_data[i].shared_counter = &shared_counter;
        thread_data[i].mutex = &mutex;
        
        if (pthread_create(&threads[i], NULL, worker_thread, &thread_data[i]) != 0) {
            printf("ERROR: Failed to create thread %d\n", i);
            return 1;
        }
    }
    
    // Wait for threads to complete
    for (int i = 0; i < num_threads; i++) {
        pthread_join(threads[i], NULL);
    }
    
    // Check result
    int expected = num_threads * 1000;
    if (shared_counter != expected) {
        printf("ERROR: Expected %d, got %d (thread safety issue)\n", expected, shared_counter);
        return 1;
    }
    
    printf("✅ Thread safety test passed: %d increments\n", shared_counter);
    return 0;
}
```

## Test Maintenance

### **Keep Tests Fast**

```bash
# Monitor test performance
time ./c_test_runner.sh test

# Profile slow tests
valgrind --tool=callgrind ./simple_test_slow_function
kcachegrind callgrind.out.*
```

### **Maintain High Coverage**

```bash
# Check coverage regularly
./c_test_runner.sh coverage

# Target coverage levels:
# - Functions: > 95%
# - Lines: > 90%
# - Branches: > 85%
```

### **Update Tests When Code Changes**

**When adding new functions**:
1. Write tests first (Test-Driven Development)
2. Ensure new code has test coverage
3. Add Doxygen documentation

**When fixing bugs**:
1. Write a test that reproduces the bug
2. Fix the bug so the test passes
3. Ensure the fix doesn't break other tests

## Advanced Testing Techniques

### **Testing Error Recovery**

```c
int test_error_recovery() {
    // Simulate low memory condition
    for (int i = 0; i < 100; i++) {
        void* ptr = malloc(1024 * 1024);  // Try to allocate 1MB
        if (!ptr) {
            // Test that system handles allocation failure gracefully
            int result = my_function_with_fallback("test_data");
            if (result != ERROR_NO_MEMORY) {
                printf("ERROR: Expected ERROR_NO_MEMORY, got %d\n", result);
                return 1;
            }
            printf("✅ Error recovery test passed\n");
            return 0;
        }
        // Don't free - intentionally exhaust memory
    }
    
    printf("WARNING: Could not trigger out-of-memory condition\n");
    return 0;
}
```

### **Testing Performance Boundaries**

```c
int test_performance_boundaries() {
    // Test with small input
    clock_t start = clock();
    int result = my_function_small_input();
    clock_t end = clock();
    double small_time = ((double)(end - start)) / CLOCKS_PER_SEC;
    
    if (result != 0 || small_time > 0.001) {
        printf("ERROR: Small input test failed\n");
        return 1;
    }
    
    // Test with large input
    start = clock();
    result = my_function_large_input();
    end = clock();
    double large_time = ((double)(end - start)) / CLOCKS_PER_SEC;
    
    if (result != 0 || large_time > 0.1) {
        printf("ERROR: Large input test failed\n");
        return 1;
    }
    
    // Performance should scale reasonably
    if (large_time / small_time > 1000) {
        printf("WARNING: Performance scaling issue detected\n");
    }
    
    return 0;
}
```

## Contributing C Tests

### **Before Submitting Tests**

1. **Run full test suite**:
```bash
./c_test_runner.sh all
```

2. **Check memory safety**:
```bash
./c_test_runner.sh memcheck
```

3. **Check coverage**:
```bash
./c_test_runner.sh coverage
```

4. **Verify cross-platform compatibility**:
- Test on multiple operating systems
- Check for platform-specific code paths

### **C Code Quality Guidelines**

**Doxygen Documentation**: All public functions must have complete Doxygen comments
```c
/**
 * @brief Calculate performance score based on metrics
 * @param metrics Pointer to performance metrics structure
 * @param baseline Baseline values for comparison
 * @return Performance score (0-100) or -1 on error
 * 
 * This function calculates a performance score by comparing
 * current metrics against baseline values. Higher scores
 * indicate better performance.
 * 
 * @note This function is thread-safe
 * @warning metrics and baseline must not be NULL
 */
int calculate_performance_score(const PerformanceMetrics* metrics, 
                               const PerformanceBaseline* baseline);
```

**Error Handling**: Always check return values and handle errors gracefully
**Memory Management**: No memory leaks, always pair malloc/free
**Thread Safety**: Document thread safety guarantees
**Performance**: Optimize for speed while maintaining readability

---

**Following this guide helps you write fast, safe C tests that help Django Mercury remain reliable and educational for developers worldwide.**