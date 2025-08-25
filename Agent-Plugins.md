# Agent Plugins - AI and Automation Integration

> **Enabling AI agents and CI/CD systems to use Mercury while preserving human decision-making for critical choices.**

## Philosophy: Structured Automation

Agent plugins follow these principles:
- **Machine-readable output**: JSON, structured data
- **Predictable behavior**: No interactive prompts
- **Human decision points**: Preserve critical choices
- **Safe automation**: Only auto-fix trivial issues

## The 80-20 Balance for Agents

Following the [80-20 Human-in-the-Loop philosophy](https://github.com/80-20-Human-In-The-Loop/Community/wiki/Tutorial-How-To-Write-80-20-Tools):

### 80% Automation (What Agents Can Do)
- Run tests automatically
- Collect performance metrics
- Identify patterns and issues
- Generate reports
- Fix trivial problems

### 20% Human Decisions (What Agents Must Defer)
- Architectural changes
- Performance trade-offs
- Security implications
- Breaking changes
- Business logic decisions

## Enabling Agent Mode

### Quick Setup
```bash
# Set agent profile
mercury-test --profile agent

# Or use directly
mercury-test --agent
```

### Configuration
```toml
# mercury_config.toml
[mercury]
profile = "agent"

[profiles.agent]
plugins.enabled = ["discovery"]
output_format = "json"
interactive = false
auto_fix_trivial = true
preserve_human_decisions = true
```

## Core Agent Features

### 📋 Structured JSON Output

All output is machine-parseable:

```bash
$ mercury-test --agent

{
  "status": "completed",
  "summary": {
    "total_tests": 45,
    "passed": 42,
    "failed": 3,
    "performance_issues": 7
  },
  "performance": {
    "total_time": 23.45,
    "total_queries": 567,
    "total_memory_mb": 234.5,
    "grade": "B"
  },
  "issues": [
    {
      "test": "api.tests.UserListTest.test_list_users",
      "type": "n_plus_one",
      "severity": "high",
      "location": "api/views.py:45",
      "queries": 234,
      "suggestion": "Add .select_related('profile')",
      "auto_fixable": false,
      "requires_human_review": true,
      "reason": "Modifying query structure affects API response"
    }
  ],
  "actions_taken": [],
  "actions_deferred": [
    {
      "action": "fix_n_plus_one",
      "reason": "Requires architectural decision",
      "human_input_needed": "Decide between select_related or prefetch_related based on data size"
    }
  ]
}
```

### 🤖 Non-Interactive Execution

Agent mode never prompts for input:

```python
# Normal mode might ask:
"Found multiple manage.py files. Which one? (1/2/3):"

# Agent mode returns structured data:
{
  "status": "multiple_choices",
  "choices": [
    {"id": 1, "path": "/project/manage.py"},
    {"id": 2, "path": "/project/backend/manage.py"}
  ],
  "action": "using_first",
  "reason": "Non-interactive mode"
}
```

### 🔒 Safe Automation Levels

Agent mode categorizes fixes by safety:

```python
{
  "automation_levels": {
    "level_1_trivial": {
      "description": "Safe to auto-fix",
      "examples": ["unused_imports", "trailing_whitespace"],
      "auto_fix": true
    },
    "level_2_routine": {
      "description": "Usually safe but needs verification",
      "examples": ["missing_migrations", "simple_index"],
      "auto_fix": false,
      "suggestion_provided": true
    },
    "level_3_complex": {
      "description": "Requires human decision",
      "examples": ["n_plus_one", "database_schema"],
      "auto_fix": false,
      "human_review_required": true
    }
  }
}
```

## AI Agent Integration

### Claude/ChatGPT Integration

```python
# Use Mercury in AI workflows
import subprocess
import json

def analyze_django_performance(project_path):
    """Run Mercury analysis for AI processing."""
    
    result = subprocess.run(
        ['mercury-test', '--agent', '--export-metrics=json'],
        cwd=project_path,
        capture_output=True,
        text=True
    )
    
    data = json.loads(result.stdout)
    
    # AI can now process structured data
    return {
        "performance_grade": data["performance"]["grade"],
        "critical_issues": [
            i for i in data["issues"] 
            if i["severity"] == "critical"
        ],
        "requires_human": data["actions_deferred"]
    }
```

### MCP Server Integration (Coming Soon)

```python
# Future: MCP server for Mercury
from mcp import tool, server

@server(name="mercury-mcp")
class MercuryMCP:
    @tool()
    def analyze_performance(
        self, 
        path: str,
        auto_fix: bool = False
    ) -> dict:
        """Analyze Django app performance."""
        
        result = run_mercury_analysis(path)
        
        return {
            "issues_found": len(result["issues"]),
            "auto_fixed": result["actions_taken"] if auto_fix else [],
            "human_review_needed": result["actions_deferred"],
            "metrics": result["performance"]
        }
    
    @tool()
    def explain_issue(self, issue_type: str) -> dict:
        """Get explanation for performance issue."""
        
        explanations = {
            "n_plus_one": {
                "what": "Multiple queries for related data",
                "impact": "Linear performance degradation",
                "fix": "Use select_related or prefetch_related"
            }
        }
        
        return explanations.get(issue_type, {})
```

### GitHub Actions Integration

```yaml
# .github/workflows/mercury-performance.yml
name: Mercury Performance Analysis

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  performance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install Mercury
        run: pip install django-mercury-performance
      
      - name: Run Performance Tests
        id: mercury
        run: |
          mercury-test --agent --output-file=results.json
          echo "results=$(cat results.json | jq -c .)" >> $GITHUB_OUTPUT
      
      - name: Comment PR
        uses: actions/github-script@v6
        with:
          script: |
            const results = JSON.parse('${{ steps.mercury.outputs.results }}');
            const comment = `
            ## 📊 Mercury Performance Report
            
            **Grade**: ${results.performance.grade}
            **Tests**: ${results.summary.passed}/${results.summary.total_tests} passed
            **Performance Issues**: ${results.summary.performance_issues}
            
            ### Critical Issues
            ${results.issues
              .filter(i => i.severity === 'critical')
              .map(i => `- ${i.type} in ${i.test}`)
              .join('\n')}
            
            ### Required Human Review
            ${results.actions_deferred
              .map(a => `- ${a.reason}`)
              .join('\n')}
            `;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: comment
            });
```

## Agent Output Formats

### JSON (Default)
```bash
mercury-test --agent --format=json
```

### YAML
```bash
mercury-test --agent --format=yaml
```

### JUnit XML (for CI)
```bash
mercury-test --agent --format=junit
```

### Prometheus Metrics
```bash
mercury-test --agent --format=prometheus

# Output:
mercury_test_duration_seconds{test="api.UserTest"} 0.045
mercury_test_queries_total{test="api.UserTest"} 12
mercury_test_memory_bytes{test="api.UserTest"} 24117248
```

## Automation Patterns

### Continuous Monitoring

```python
#!/usr/bin/env python
"""Continuous performance monitoring with Mercury."""

import json
import time
import subprocess
from datetime import datetime

def monitor_performance():
    """Run Mercury in agent mode for monitoring."""
    
    while True:
        # Run analysis
        result = subprocess.run(
            ['mercury-test', '--agent'],
            capture_output=True,
            text=True
        )
        
        data = json.loads(result.stdout)
        
        # Check for degradation
        if data['performance']['grade'] < 'B':
            send_alert({
                'severity': 'warning',
                'message': f"Performance degraded to grade {data['performance']['grade']}",
                'issues': data['issues']
            })
        
        # Check for critical issues
        critical = [i for i in data['issues'] if i['severity'] == 'critical']
        if critical:
            send_alert({
                'severity': 'critical',
                'message': f"Found {len(critical)} critical issues",
                'issues': critical
            })
        
        # Log metrics
        log_metrics(data['performance'])
        
        # Wait before next run
        time.sleep(3600)  # Run hourly

if __name__ == '__main__':
    monitor_performance()
```

### Automated PR Reviews

```python
def review_pr_performance(pr_branch: str, base_branch: str = 'main'):
    """Compare performance between branches."""
    
    # Test base branch
    subprocess.run(['git', 'checkout', base_branch])
    base_result = run_mercury_agent()
    
    # Test PR branch
    subprocess.run(['git', 'checkout', pr_branch])
    pr_result = run_mercury_agent()
    
    # Compare results
    comparison = {
        'performance_change': pr_result['grade'] - base_result['grade'],
        'query_change': pr_result['total_queries'] - base_result['total_queries'],
        'time_change': pr_result['total_time'] - base_result['total_time'],
        'new_issues': find_new_issues(base_result, pr_result),
        'fixed_issues': find_fixed_issues(base_result, pr_result)
    }
    
    # Generate review
    return generate_review_comment(comparison)
```

### Batch Processing

```python
def analyze_multiple_projects(projects: list):
    """Analyze multiple Django projects in batch."""
    
    results = {}
    
    for project in projects:
        result = subprocess.run(
            ['mercury-test', '--agent'],
            cwd=project['path'],
            capture_output=True,
            text=True
        )
        
        results[project['name']] = json.loads(result.stdout)
    
    # Generate comparative report
    return {
        'timestamp': datetime.now().isoformat(),
        'projects': results,
        'summary': {
            'total_projects': len(projects),
            'average_grade': calculate_average_grade(results),
            'common_issues': find_common_issues(results),
            'best_performer': find_best_performer(results),
            'needs_attention': find_worst_performers(results)
        }
    }
```

## Agent Configuration Examples

### CI/CD Pipeline Config
```toml
[profiles.agent]
plugins.enabled = ["discovery"]
output_format = "json"
fail_on_grade_below = "B"
export_artifacts = true
artifact_path = "./test-results/"

[agent]
non_interactive = true
timeout_seconds = 300
retry_on_failure = 2
parallel_execution = true
```

### Monitoring Bot Config
```toml
[profiles.agent]
plugins.enabled = ["discovery", "metrics_exporter"]
output_format = "prometheus"
metrics_endpoint = "http://prometheus:9090/metrics"

[monitoring]
track_trends = true
baseline_comparison = true
alert_on_regression = true
regression_threshold = 0.15  # 15% slower = alert
```

### AI Assistant Config
```toml
[profiles.agent]
plugins.enabled = ["discovery", "explainer"]
output_format = "json"
include_explanations = true
include_fix_suggestions = true
categorize_by_complexity = true

[ai_integration]
defer_complex_decisions = true
provide_context = true
include_code_snippets = true
```

## Best Practices for Agent Mode

### 1. Always Preserve Human Decisions

```python
{
  "issue": "database_schema_change",
  "auto_fix": false,
  "reason": "Database migrations require human review",
  "considerations": [
    "Will this require downtime?",
    "Is the migration reversible?",
    "Impact on existing data?"
  ],
  "suggested_action": "Review migration before applying"
}
```

### 2. Provide Clear Action Items

```python
{
  "actions": {
    "automated": [
      "Removed 12 unused imports",
      "Fixed 3 indentation issues"
    ],
    "manual_required": [
      {
        "action": "Fix N+1 query in UserListView",
        "location": "api/views.py:45",
        "suggestion": "Add .select_related('profile')",
        "command": "# Add to line 45:\nusers = User.objects.select_related('profile').all()"
      }
    ]
  }
}
```

### 3. Include Confidence Levels

```python
{
  "suggestions": [
    {
      "issue": "slow_query",
      "fix": "Add index on user.email",
      "confidence": 0.95,
      "reasoning": "Email field used in WHERE clause frequently"
    },
    {
      "issue": "memory_usage",
      "fix": "Use iterator() for large querysets",
      "confidence": 0.60,
      "reasoning": "Depends on actual data size in production"
    }
  ]
}
```

### 4. Batch Operations Efficiently

```python
# Good: Single run with all tests
mercury-test --agent --parallel 8

# Bad: Multiple sequential runs
mercury-test --agent app1
mercury-test --agent app2
mercury-test --agent app3
```

### 5. Handle Errors Gracefully

```python
{
  "status": "partial_success",
  "completed": ["app1", "app2"],
  "failed": [
    {
      "app": "app3",
      "error": "Import error in models.py",
      "traceback": "...",
      "suggestion": "Check for missing dependencies"
    }
  ],
  "can_continue": true
}
```

## Future Agent Features (Roadmap)

### Intelligent Auto-Fix
```python
# Future: Smart fixing with rollback
{
  "auto_fix_session": {
    "id": "fix_2024_01_15_001",
    "changes_made": [...],
    "rollback_available": true,
    "verification_tests": ["test_user_api", "test_performance"]
  }
}
```

### Learning from Patterns
```python
# Future: Pattern recognition
{
  "patterns_detected": [
    {
      "pattern": "n_plus_one_in_serializers",
      "frequency": 8,
      "suggestion": "Create base serializer with prefetch_related",
      "similar_fixes": ["commit_abc123", "commit_def456"]
    }
  ]
}
```

### AI Collaboration Mode
```python
# Future: Two-way AI communication
{
  "requires_clarification": [
    {
      "issue": "ambiguous_performance_target",
      "question": "Should we optimize for speed or memory?",
      "context": "Trade-off between 50ms response and 10MB memory",
      "options": ["speed", "memory", "balanced"]
    }
  ]
}
```

## Integration Examples

### With Claude/ChatGPT
```python
# In your AI prompt
prompt = f"""
Analyze this Django performance report and suggest improvements:

{json.dumps(mercury_results, indent=2)}

Focus on:
1. Critical performance issues
2. Issues requiring human decision
3. Architectural improvements
"""
```

### With Terraform/Ansible
```yaml
# ansible playbook
- name: Run Mercury Performance Check
  command: mercury-test --agent
  register: mercury_result
  
- name: Parse Mercury Results
  set_fact:
    performance_data: "{{ mercury_result.stdout | from_json }}"
    
- name: Fail if Performance Degraded
  fail:
    msg: "Performance grade {{ performance_data.performance.grade }} is below threshold"
  when: performance_data.performance.grade < 'B'
```

## Next Steps

- Learn about [Why Plugins](Why-Plugins) for architecture understanding
- Explore [Student Plugins](Student-Plugins) for educational features
- Check [Expert Plugins](Expert-Plugins) for professional use
- Build [Custom Plugins](Custom-Plugins) for your needs

---

*Agent mode: Enabling AI and automation while preserving human wisdom in software development.*