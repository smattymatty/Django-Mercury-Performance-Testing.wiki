# Contributing C Standards

Code standards and best practices for C extension contributions to Django Mercury.

## Philosophy

Django Mercury C extensions must be:
- **Safe**: Memory-safe with no leaks or undefined behavior
- **Fast**: Performance-optimized for critical paths
- **Portable**: Works across Linux, macOS, and Windows
- **Maintainable**: Clear code that Python developers can understand
- **Educational**: Demonstrates good C practices for learning

## Architecture

### **Actual C Core Structure**
```
django_mercury/c_core/
├── common.h                # Shared structures and utilities (594 lines)
├── common.c                # Cross-platform implementations
├── performance_monitor.c   # Enhanced performance monitoring
├── query_analyzer.c        # High-performance SQL analysis
├── metrics_engine.c        # Metrics calculation engine
├── test_orchestrator.c     # Test coordination engine
├── analyzer_wrapper.c      # Python C API for query analyzer
├── metrics_wrapper.c       # Python C API for metrics engine
├── orchestrator_wrapper.c  # Python C API for test orchestrator
├── Makefile               # Cross-platform build system
└── tests/                 # Comprehensive C test suite
    ├── simple_test_*.c    # Basic unit tests
    ├── comprehensive_test_*.c  # Full feature tests
    └── edge_test_*.c      # Edge case tests
```

### **Python Integration**
- **Python Wrappers**: Each C module has a `*_wrapper.c` file
- **Error Handling**: C errors converted to Python exceptions
- **Memory Management**: Proper reference counting for Python objects
- **Threading**: Thread-safe design for Django's threading model

## Code Style

### **Naming Conventions (Based on Actual Code)**
```c
// ✅ Good: Clear, descriptive names (from actual codebase)
typedef struct {
    uint64_t start_time_ns;
    uint32_t session_query_count;
    size_t memory_peak_bytes;
    char operation_name[256];
} EnhancedPerformanceMetrics_t;

// Function names: mercury_module_action
MercuryError mercury_init(void);
MercuryTimestamp mercury_get_timestamp(void);
uint64_t mercury_hash_string(const char* str);

// Constants: ALL_CAPS with MERCURY prefix
#define MERCURY_MAX_STRING_LENGTH 4096
#define MERCURY_CACHE_LINE_SIZE 64
#define N_PLUS_ONE_THRESHOLD 12

// ❌ Avoid: Unclear abbreviations
typedef struct {
    double rt;    // response time? runtime?
    uint32_t qc;  // Not obvious
    size_t mb;    // Could be anything
} perf_t;
```

### **Formatting Standards**
```c
// Indentation: 4 spaces (no tabs)
int performance_monitor_init(performance_monitor_t *monitor, 
                           const char *operation_name) {
    if (!monitor || !operation_name) {
        return -1;  // Error: invalid parameters
    }
    
    // Initialize struct members
    monitor->start_time = 0.0;
    monitor->end_time = 0.0;
    monitor->query_count = 0;
    
    // Allocate operation name (with null terminator)
    size_t name_len = strlen(operation_name);
    monitor->operation_name = malloc(name_len + 1);
    if (!monitor->operation_name) {
        return -1;  // Error: memory allocation failed
    }
    
    strcpy(monitor->operation_name, operation_name);
    return 0;  // Success
}

// Braces: K&R style (opening brace on same line)
if (condition) {
    do_something();
} else {
    do_something_else();
}

// Switch statements: aligned case labels
switch (metric_type) {
case METRIC_RESPONSE_TIME:
    process_response_time(value);
    break;
case METRIC_QUERY_COUNT:
    process_query_count(value);
    break;
default:
    log_error("Unknown metric type: %d", metric_type);
    break;
}
```

## Memory Safety

### **Memory Management Patterns**
```c
// ✅ Good: RAII-style resource management
typedef struct {
    char *data;
    size_t capacity;
    size_t length;
} string_buffer_t;

string_buffer_t* string_buffer_create(size_t initial_capacity) {
    string_buffer_t *buf = malloc(sizeof(string_buffer_t));
    if (!buf) return NULL;
    
    buf->data = malloc(initial_capacity);
    if (!buf->data) {
        free(buf);  // Clean up on failure
        return NULL;
    }
    
    buf->capacity = initial_capacity;
    buf->length = 0;
    return buf;
}

void string_buffer_destroy(string_buffer_t *buf) {
    if (buf) {
        free(buf->data);  // Free data first
        free(buf);        // Then free struct
    }
}

// ✅ Good: Always check allocations
char* safe_strdup(const char *src) {
    if (!src) return NULL;
    
    size_t len = strlen(src) + 1;
    char *dst = malloc(len);
    if (!dst) {
        // Log error but don't crash
        fprintf(stderr, "Memory allocation failed in safe_strdup\n");
        return NULL;
    }
    
    memcpy(dst, src, len);
    return dst;
}

// ❌ Avoid: Memory leaks and unsafe practices
char* unsafe_function(const char *input) {
    char *result = malloc(1000);  // No null check!
    strcpy(result, input);        // Buffer overflow risk!
    return result;                // Caller must remember to free
}
```

### **Error Handling**
```c
// Error codes: negative for errors, zero for success, positive for info
#define PERF_SUCCESS          0
#define PERF_ERROR_NULL_PTR  -1
#define PERF_ERROR_NO_MEMORY -2
#define PERF_ERROR_INVALID   -3

int query_analyzer_add_query(query_analyzer_t *analyzer, const char *sql) {
    // Input validation
    if (!analyzer) return PERF_ERROR_NULL_PTR;
    if (!sql) return PERF_ERROR_NULL_PTR;
    
    // Check capacity
    if (analyzer->query_count >= analyzer->max_queries) {
        return PERF_ERROR_INVALID;
    }
    
    // Allocate memory for query
    char *sql_copy = safe_strdup(sql);
    if (!sql_copy) {
        return PERF_ERROR_NO_MEMORY;
    }
    
    // Store query
    analyzer->queries[analyzer->query_count] = sql_copy;
    analyzer->query_count++;
    
    return PERF_SUCCESS;
}
```

## Python Integration

### **Python C API Patterns**
```c
#include <Python.h>
#include "common.h"

// Python object wrapper for C struct
typedef struct {
    PyObject_HEAD
    performance_monitor_t *monitor;
} PyPerformanceMonitor;

// Object creation
static PyObject* PyPerformanceMonitor_new(PyTypeObject *type, 
                                         PyObject *args, PyObject *kwds) {
    PyPerformanceMonitor *self;
    
    self = (PyPerformanceMonitor*)type->tp_alloc(type, 0);
    if (self != NULL) {
        self->monitor = performance_monitor_create();
        if (!self->monitor) {
            Py_DECREF(self);
            PyErr_SetString(PyExc_MemoryError, "Failed to create performance monitor");
            return NULL;
        }
    }
    
    return (PyObject*)self;
}

// Object destruction  
static void PyPerformanceMonitor_dealloc(PyPerformanceMonitor *self) {
    if (self->monitor) {
        performance_monitor_destroy(self->monitor);
    }
    Py_TYPE(self)->tp_free((PyObject*)self);
}

// Method implementation
static PyObject* PyPerformanceMonitor_start(PyPerformanceMonitor *self, 
                                          PyObject *args) {
    if (!self->monitor) {
        PyErr_SetString(PyExc_RuntimeError, "Monitor not initialized");
        return NULL;
    }
    
    int result = performance_monitor_start(self->monitor);
    if (result != PERF_SUCCESS) {
        PyErr_SetString(PyExc_RuntimeError, "Failed to start monitoring");
        return NULL;
    }
    
    Py_RETURN_NONE;
}

// Method table
static PyMethodDef PyPerformanceMonitor_methods[] = {
    {"start", (PyCFunction)PyPerformanceMonitor_start, METH_NOARGS,
     "Start performance monitoring"},
    {NULL}  // Sentinel
};

// Type definition
static PyTypeObject PyPerformanceMonitorType = {
    PyVarObject_HEAD_INIT(NULL, 0)
    .tp_name = "django_mercury._c_performance.PerformanceMonitor",
    .tp_doc = "Performance monitoring object",
    .tp_basicsize = sizeof(PyPerformanceMonitor),
    .tp_itemsize = 0,
    .tp_flags = Py_TPFLAGS_DEFAULT,
    .tp_new = PyPerformanceMonitor_new,
    .tp_dealloc = (destructor)PyPerformanceMonitor_dealloc,
    .tp_methods = PyPerformanceMonitor_methods,
};
```

### **Error Conversion**
```c
// Convert C errors to Python exceptions
void set_python_error_from_c_error(int c_error_code) {
    switch (c_error_code) {
    case PERF_ERROR_NULL_PTR:
        PyErr_SetString(PyExc_ValueError, "Null pointer provided");
        break;
    case PERF_ERROR_NO_MEMORY:
        PyErr_SetString(PyExc_MemoryError, "Memory allocation failed");
        break;
    case PERF_ERROR_INVALID:
        PyErr_SetString(PyExc_ValueError, "Invalid parameter or state");
        break;
    default:
        PyErr_Format(PyExc_RuntimeError, "Unknown error code: %d", c_error_code);
        break;
    }
}
```

## Performance Optimization

### **Critical Path Optimization**
```c
// ✅ Good: Optimized for common case
static inline double get_current_time_ms(void) {
    // Use high-resolution timer when available
    #ifdef _WIN32
        LARGE_INTEGER frequency, counter;
        QueryPerformanceFrequency(&frequency);
        QueryPerformanceCounter(&counter);
        return (double)counter.QuadPart * 1000.0 / frequency.QuadPart;
    #else
        struct timespec ts;
        clock_gettime(CLOCK_MONOTONIC, &ts);
        return ts.tv_sec * 1000.0 + ts.tv_nsec / 1000000.0;
    #endif
}

// ✅ Good: Branch prediction hints
#define likely(x)   __builtin_expect(!!(x), 1)
#define unlikely(x) __builtin_expect(!!(x), 0)

int process_query(query_analyzer_t *analyzer, const char *sql) {
    // Common case: valid input
    if (likely(analyzer && sql)) {
        return do_fast_path(analyzer, sql);
    }
    
    // Error case: less common
    if (unlikely(!analyzer)) {
        return PERF_ERROR_NULL_PTR;
    }
    
    return PERF_ERROR_INVALID;
}

// ✅ Good: Cache-friendly data structures
typedef struct {
    // Hot data: accessed frequently
    uint32_t query_count;
    double total_time;
    
    // Cold data: accessed rarely  
    char operation_name[256];
    uint64_t creation_timestamp;
} performance_metrics_t;
```

### **Memory Access Patterns**
```c
// ✅ Good: Sequential access pattern
void process_queries_fast(query_t *queries, size_t count) {
    // Process in order for cache efficiency
    for (size_t i = 0; i < count; i++) {
        analyze_query(&queries[i]);
    }
}

// ❌ Avoid: Random access pattern
void process_queries_slow(query_t *queries, size_t count) {
    // Random access kills cache performance
    for (size_t i = 0; i < count; i++) {
        size_t random_index = rand() % count;
        analyze_query(&queries[random_index]);
    }
}
```

## Testing Standards

### **Unit Testing**
```c
// tests/test_performance_monitor.c
#include <assert.h>
#include <stdio.h>
#include "common.h"

void test_performance_monitor_init(void) {
    performance_monitor_t monitor;
    
    // Test successful initialization
    int result = performance_monitor_init(&monitor, "test_operation");
    assert(result == PERF_SUCCESS);
    assert(monitor.operation_name != NULL);
    assert(strcmp(monitor.operation_name, "test_operation") == 0);
    
    // Cleanup
    performance_monitor_cleanup(&monitor);
    
    printf("✅ test_performance_monitor_init passed\n");
}

void test_performance_monitor_null_input(void) {
    performance_monitor_t monitor;
    
    // Test null pointer handling
    int result = performance_monitor_init(NULL, "test");
    assert(result == PERF_ERROR_NULL_PTR);
    
    result = performance_monitor_init(&monitor, NULL);
    assert(result == PERF_ERROR_NULL_PTR);
    
    printf("✅ test_performance_monitor_null_input passed\n");
}

int main(void) {
    printf("🧪 Running C unit tests...\n");
    
    test_performance_monitor_init();
    test_performance_monitor_null_input();
    
    printf("🎉 All tests passed!\n");
    return 0;
}
```

### **Memory Testing**
```c
// Test with Valgrind to detect memory leaks
void test_memory_safety(void) {
    for (int i = 0; i < 1000; i++) {
        performance_monitor_t *monitor = performance_monitor_create();
        assert(monitor != NULL);
        
        // Do some operations
        performance_monitor_start(monitor);
        performance_monitor_stop(monitor);
        
        // Must free all memory
        performance_monitor_destroy(monitor);
    }
    
    printf("✅ Memory safety test completed\n");
}
```

## Cross-Platform Support

### **Platform Abstractions**
```c
// common.h - Platform-specific definitions
#ifdef _WIN32
    #include <windows.h>
    #define PLATFORM_WINDOWS
    typedef HANDLE thread_handle_t;
#elif defined(__APPLE__)
    #include <mach/mach_time.h>
    #define PLATFORM_MACOS
    typedef pthread_t thread_handle_t;
#else
    #include <unistd.h>
    #define PLATFORM_LINUX
    typedef pthread_t thread_handle_t;
#endif

// Platform-specific implementations
double get_system_memory_usage(void) {
    #ifdef PLATFORM_WINDOWS
        MEMORYSTATUSEX status;
        status.dwLength = sizeof(status);
        GlobalMemoryStatusEx(&status);
        return (double)(status.ullTotalPhys - status.ullAvailPhys);
    #elif defined(PLATFORM_MACOS)
        // macOS implementation
        return get_macos_memory_usage();
    #else
        // Linux implementation
        return get_linux_memory_usage();
    #endif
}
```

## Documentation Standards

### **Doxygen Documentation Requirements**

**All public functions MUST have Doxygen documentation.** This is mandatory for Django Mercury C code.
**File Headers** (from actual common.h):
```c
/**
 * @file common.h
 * @brief Shared structures and utilities for Mercury Performance Testing Framework
 * 
 * This header contains common data structures, utility functions, and cross-platform
 * compatibility macros used across all three high-performance C libraries:
 * - libquery_analyzer.so
 * - libmetrics_engine.so  
 * - libtest_orchestrator.so
 *
 * Features:
 * - Cross-platform compatibility (Linux, macOS, Windows)
 * - Memory-safe data structures with explicit cleanup
 * - High-performance timing and hashing utilities
 * - SIMD-aware data alignment for optimal performance
 * - Thread-safe atomic operations
 */
```

**Function Documentation** (from actual code):
```c
/**
 * @brief Get high-resolution timestamp
 * 
 * Retrieves a high-precision timestamp using the best available
 * platform-specific timing mechanism.
 * 
 * @return MercuryTimestamp containing current time in nanoseconds
 */
MERCURY_INLINE MercuryTimestamp mercury_get_timestamp(void);

/**
 * @brief FNV-1a hash function for fast string hashing
 * 
 * Implements the FNV-1a (Fowler-Noll-Vo) hash algorithm which provides
 * fast computation with good distribution properties.
 * 
 * @param data Pointer to data to hash
 * @param len Length of data in bytes
 * @return 64-bit hash value
 */
MERCURY_INLINE uint64_t mercury_fnv1a_hash(const char* data, size_t len);
```

**Structure Documentation** (from actual code):
```c
/**
 * @struct MercuryTimestamp
 * @brief High-resolution timestamp structure for precise timing
 * 
 * @var MercuryTimestamp::nanoseconds
 * Absolute time in nanoseconds since epoch
 * 
 * @var MercuryTimestamp::sequence
 * Sequence number for ordering events that occur at the same nanosecond
 */
typedef struct MERCURY_ALIGNED(8) {
    uint64_t nanoseconds;
    uint32_t sequence;
} MercuryTimestamp;
```

### **Implementation Comments**
```c
int query_analyzer_detect_n_plus_one(query_analyzer_t *analyzer) {
    if (!analyzer) return PERF_ERROR_NULL_PTR;
    
    // N+1 detection algorithm:
    // 1. Group queries by SQL pattern (ignoring parameter values)
    // 2. Look for patterns with >5 similar queries
    // 3. Calculate severity based on query count and timing
    
    hash_map_t *query_groups = hash_map_create();
    if (!query_groups) return PERF_ERROR_NO_MEMORY;
    
    // Group queries by normalized SQL
    for (size_t i = 0; i < analyzer->query_count; i++) {
        char *normalized = normalize_sql(analyzer->queries[i].sql);
        if (!normalized) continue;  // Skip malformed queries
        
        // Increment count for this SQL pattern
        int *count = hash_map_get(query_groups, normalized);
        if (count) {
            (*count)++;
        } else {
            int *new_count = malloc(sizeof(int));
            *new_count = 1;
            hash_map_set(query_groups, normalized, new_count);
        }
        
        free(normalized);
    }
    
    // Analyze groups for N+1 patterns
    hash_map_iterator_t iter = hash_map_begin(query_groups);
    while (!hash_map_iterator_done(&iter)) {
        int count = *(int*)hash_map_iterator_value(&iter);
        
        if (count > N_PLUS_ONE_THRESHOLD) {
            // Found N+1 pattern!
            analyzer->n_plus_one_detected = true;
            analyzer->n_plus_one_severity = calculate_severity(count);
        }
        
        hash_map_iterator_next(&iter);
    }
    
    hash_map_destroy(query_groups);
    return PERF_SUCCESS;
}
```

## Debugging and Build System

### **Actual Build System**

Django Mercury uses a sophisticated cross-platform Makefile:

```makefile
# From actual Makefile - platform detection
UNAME_S := $(shell uname -s 2>/dev/null || echo "Unknown")
UNAME_M := $(shell uname -m 2>/dev/null || echo "Unknown")

# Architecture-specific optimizations
ifeq ($(ARCH),x86_64)
    OPT_FLAGS += -march=native -mtune=native
endif

# Base compiler flags
CFLAGS := -std=c11 -fPIC -Wall -Wextra -Wno-unused-parameter
CFLAGS += -D_GNU_SOURCE -D_POSIX_C_SOURCE=200809L

# Optimization flags
OPT_FLAGS := -O3 -flto -ffast-math
```

**Debug Build Support:**
```makefile
# Debug builds with AddressSanitizer
make debug

# Release builds with full optimization
make release

# Profile-guided optimization
make profile
```

### **Testing and Coverage**

Django Mercury has comprehensive C testing:

```bash
# Run all C tests
./c_test_runner.sh test

# Generate coverage reports
./c_test_runner.sh coverage

# Memory leak detection
./c_test_runner.sh memcheck

# Performance benchmarks
./c_test_runner.sh benchmark
```

**Actual Test Structure:**
```
tests/
├── simple_test_*.c           # Basic unit tests
├── comprehensive_test_*.c    # Full feature tests  
├── edge_test_*.c            # Edge case tests
├── coverage_boost_test.c    # Coverage improvement
└── unused_functions_test.c  # Dead code detection
```

## Platform-Specific Notes

**Linux:**
- Uses clock_gettime(CLOCK_MONOTONIC) for timing
- Supports AddressSanitizer and Valgrind
- SIMD optimizations with SSE2/AVX

**macOS:**
- Uses mach_absolute_time() for high-precision timing
- Clang compiler with architecture detection
- Universal binary support for Intel/Apple Silicon

**Windows:**
- Uses QueryPerformanceCounter() for timing
- Visual Studio Build Tools support
- Pure Python fallback when C compiler unavailable

---

**These standards ensure Django Mercury's C extensions are safe, fast, and maintainable across all platforms.**

*Next: [Development Testing C](Development-Testing-C)*