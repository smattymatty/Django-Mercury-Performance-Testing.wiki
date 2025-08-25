# 🔄 Workflow Best Practices

> **Integrate Django Mercury into your development workflow for continuous performance awareness.**

## Core Principle: Performance as a Habit

Don't wait for performance problems. Make performance testing part of your daily workflow:
- **Write code** → **Test performance** → **Optimize** → **Repeat**
- Start with learning mode, progress to expert mode
- Automate what you've learned

## Development Workflows

### 🎯 The Investigation → Production Pattern

The recommended workflow for finding and fixing performance issues:

#### Step 1: Quick Investigation
```python
# tests/test_investigate.py
from django_mercury import DjangoMercuryAPITestCase

class InvestigatePerformance(DjangoMercuryAPITestCase):
    """Temporary test class for investigation."""
    
    def test_suspicious_endpoint(self):
        # Just test it - Mercury monitors automatically
        response = self.client.get('/api/suspicious-endpoint/')
        # Check the performance report
```

Run and analyze:
```bash
mercury-test tests.test_investigate

# Output shows issues:
# ⚠️ N+1 queries detected
# ⚠️ Response time: 450ms
```

#### Step 2: Create Production Tests
Once you've identified issues, create permanent tests:

```python
# tests/test_performance.py
from django_mercury import DjangoPerformanceAPITestCase
from django_mercury import monitor_django_view

class ProductionPerformanceTests(DjangoPerformanceAPITestCase):
    """Permanent performance regression tests."""
    
    def test_user_api_performance(self):
        with monitor_django_view("user_list") as monitor:
            response = self.client.get('/api/users/')
        
        # Enforce performance standards
        self.assertResponseTimeLess(monitor, 100)  # Was 450ms, now must be <100ms
        self.assertQueriesLess(monitor, 5)         # Was N+1, now must be optimized
        
        # These will fail if performance regresses
```

#### Step 3: Maintain Standards
```bash
# Run before every commit
mercury-test tests.test_performance

# Add to pre-commit hook
echo "mercury-test tests.test_performance --fail-fast" >> .git/hooks/pre-commit
```

### 📈 Progressive Skill Development

Start as a student, become an expert:

#### Phase 1: Learning (Weeks 1-2)
```bash
# Use student profile
mercury-test --profile student

# Learn from every test
mercury-test --learn

# Get guidance
mercury-test --wizard
```

#### Phase 2: Practicing (Weeks 3-4)
```bash
# Reduce educational features gradually
mercury-test --no-wizard  # Stop using wizard

# But keep learning
mercury-test --learn --quiz  # Quick quizzes
```

#### Phase 3: Proficiency (Week 5+)
```bash
# Switch to expert profile
mercury-test --profile expert

# Use advanced features
mercury-test --parallel 8 --fail-fast
```

### 🔍 Test-Driven Performance (TDP)

Write performance tests BEFORE implementing features:

```python
# Step 1: Write the performance test first
class TestNewFeature(DjangoPerformanceAPITestCase):
    def test_new_feature_performance(self):
        with monitor_django_view("new_feature") as monitor:
            response = self.client.post('/api/new-feature/', {...})
        
        # Define performance requirements upfront
        self.assertResponseTimeLess(monitor, 200)  # Must be under 200ms
        self.assertQueriesLess(monitor, 10)        # Maximum 10 queries
        self.assertMemoryLess(monitor, 50)         # Under 50MB memory

# Step 2: Implement the feature
# Step 3: Optimize until tests pass
```

## Team Workflows

### 👥 Shared Performance Standards

Create team-wide performance configuration:

```toml
# mercury_config.toml (commit to repo)
[mercury]
profile = "team"

[profiles.team]
plugins.enabled = ["discovery", "team_standards"]
thresholds.response_time_ms = 100
thresholds.query_count_max = 20
thresholds.memory_overhead_mb = 50

[team_standards]
enforce_on_commit = true
block_merge_on_regression = true
alert_slack_webhook = "${SLACK_WEBHOOK}"
```

### 📊 Performance Reviews in PRs

#### PR Template
```markdown
## Performance Impact

- [ ] Ran `mercury-test` locally
- [ ] No performance regressions
- [ ] New endpoints have performance tests

### Performance Metrics
```bash
mercury-test --compare-baseline
```

<paste output here>
```

#### Automated PR Comments
```yaml
# .github/workflows/mercury-pr.yml
name: Mercury Performance Check

on: [pull_request]

jobs:
  performance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Checkout base branch
        run: |
          git fetch origin ${{ github.base_ref }}
          git checkout origin/${{ github.base_ref }}
      
      - name: Record baseline
        run: mercury-test --profile expert --record-baseline
      
      - name: Checkout PR branch
        run: git checkout ${{ github.head_ref }}
      
      - name: Compare performance
        id: perf
        run: |
          mercury-test --profile expert --compare-baseline --format=json > results.json
          echo "results=$(cat results.json)" >> $GITHUB_OUTPUT
      
      - name: Comment on PR
        uses: actions/github-script@v6
        with:
          script: |
            const results = JSON.parse('${{ steps.perf.outputs.results }}');
            
            let comment = '## 📊 Performance Impact\n\n';
            
            if (results.regressions.length > 0) {
              comment += '⚠️ **Performance Regressions Detected**\n\n';
              results.regressions.forEach(r => {
                comment += `- ${r.test}: ${r.metric} increased by ${r.change}%\n`;
              });
            } else {
              comment += '✅ No performance regressions detected\n';
            }
            
            if (results.improvements.length > 0) {
              comment += '\n🎉 **Performance Improvements**\n\n';
              results.improvements.forEach(i => {
                comment += `- ${i.test}: ${i.metric} improved by ${i.change}%\n`;
              });
            }
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: comment
            });
```

### 🚀 Deployment Workflows

#### Pre-deployment Checks
```bash
#!/bin/bash
# scripts/pre-deploy.sh

echo "Running pre-deployment performance checks..."

# Run comprehensive tests
mercury-test --profile expert --parallel 8

# Check against production baseline
mercury-test --compare-baseline --baseline=production

# Export metrics for monitoring
mercury-test --export-metrics=json > deploy-metrics.json

# Fail if performance degraded
if [ $? -ne 0 ]; then
    echo "❌ Performance regression detected. Deployment blocked."
    exit 1
fi

echo "✅ Performance checks passed. Ready to deploy."
```

#### Post-deployment Monitoring
```python
# monitoring/performance_monitor.py
import schedule
import time
from django_mercury import run_performance_suite

def monitor_production():
    """Run performance tests against production."""
    results = run_performance_suite(
        profile="agent",
        target_url="https://production.example.com"
    )
    
    if results['grade'] < 'B':
        send_alert(
            "Performance degradation in production",
            results
        )
    
    # Log metrics to monitoring system
    send_to_datadog(results['metrics'])

# Run every hour
schedule.every().hour.do(monitor_production)

while True:
    schedule.run_pending()
    time.sleep(60)
```

## CI/CD Integration

### 🔧 GitHub Actions

```yaml
# .github/workflows/performance.yml
name: Performance Testing

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # Nightly performance regression test

jobs:
  performance-test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        profile: [expert, agent]
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install django-mercury-performance
      
      - name: Run Mercury Tests
        run: |
          mercury-test \
            --profile ${{ matrix.profile }} \
            --parallel 4 \
            --export-metrics=json \
            --output-file=mercury-${{ matrix.profile }}.json
      
      - name: Upload Results
        uses: actions/upload-artifact@v3
        with:
          name: performance-results-${{ matrix.profile }}
          path: mercury-${{ matrix.profile }}.json
      
      - name: Check Performance Gates
        run: |
          python scripts/check_performance_gates.py mercury-${{ matrix.profile }}.json
```

### 🐳 Docker Integration

```dockerfile
# Dockerfile.test
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt
RUN pip install django-mercury-performance

COPY . .

# Run performance tests
CMD ["mercury-test", "--profile", "agent", "--format", "json"]
```

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: testdb
      POSTGRES_PASSWORD: testpass
  
  performance-test:
    build:
      context: .
      dockerfile: Dockerfile.test
    depends_on:
      - db
    environment:
      DATABASE_URL: postgresql://postgres:testpass@db/testdb
    volumes:
      - ./test-results:/app/test-results
    command: >
      mercury-test 
      --profile agent 
      --export-metrics=json 
      --output-file=/app/test-results/metrics.json
```

## Common Patterns

### 🎯 The Performance Budget Pattern

Set and enforce performance budgets:

```python
# tests/test_performance_budget.py
from django_mercury import DjangoPerformanceAPITestCase

class PerformanceBudgetTests(DjangoPerformanceAPITestCase):
    """Enforce performance budgets across the application."""
    
    # Define budgets
    BUDGETS = {
        'home_page': {'time': 100, 'queries': 5},
        'api_list': {'time': 200, 'queries': 10},
        'api_detail': {'time': 50, 'queries': 3},
        'search': {'time': 300, 'queries': 20},
    }
    
    def test_performance_budgets(self):
        """Test all endpoints against their budgets."""
        for endpoint, budget in self.BUDGETS.items():
            with self.subTest(endpoint=endpoint):
                with monitor_django_view(endpoint) as monitor:
                    response = self.client.get(f'/{endpoint}/')
                
                self.assertResponseTimeLess(
                    monitor, 
                    budget['time'],
                    f"{endpoint} exceeds time budget"
                )
                self.assertQueriesLess(
                    monitor,
                    budget['queries'],
                    f"{endpoint} exceeds query budget"
                )
```

### 🔄 The Continuous Optimization Loop

```python
# scripts/optimize.py
#!/usr/bin/env python
"""Continuous optimization helper."""

import subprocess
import json

def optimization_loop():
    """Run optimization loop until performance is acceptable."""
    
    while True:
        # Run tests
        result = subprocess.run(
            ['mercury-test', '--profile', 'expert', '--format', 'json'],
            capture_output=True,
            text=True
        )
        
        data = json.loads(result.stdout)
        
        # Check if we meet targets
        if data['performance']['grade'] >= 'B':
            print("✅ Performance targets met!")
            break
        
        # Show worst offenders
        worst = sorted(
            data['issues'], 
            key=lambda x: x['severity_score'],
            reverse=True
        )[:3]
        
        print("\n🎯 Focus on these issues:")
        for issue in worst:
            print(f"  - {issue['type']} in {issue['test']}")
            print(f"    Suggestion: {issue['suggestion']}")
        
        input("\nPress Enter after making changes...")
```

### 📊 The Baseline Comparison Pattern

Track performance over time:

```bash
# Record baseline for each release
git checkout v1.0.0
mercury-test --record-baseline --baseline-name=v1.0.0

git checkout v1.1.0
mercury-test --record-baseline --baseline-name=v1.1.0

# Compare releases
mercury-test --compare-baselines v1.0.0 v1.1.0
```

## Anti-Patterns to Avoid

### ❌ Don't: Test in Production Only

```python
# BAD: No local performance testing
def deploy():
    run_tests()  # Regular tests only
    deploy_to_production()
    # Find out about performance issues from users 😱
```

### ✅ Do: Test Locally First

```python
# GOOD: Test performance before deploy
def deploy():
    run_tests()
    run_performance_tests()  # Mercury tests
    if performance_acceptable():
        deploy_to_production()
```

### ❌ Don't: Ignore Educational Features

```bash
# BAD: Jump straight to expert mode
mercury-test --profile expert  # Missing learning opportunity
```

### ✅ Do: Learn From Your Tests

```bash
# GOOD: Use educational features to understand
mercury-test --profile student  # Learn why things are slow
mercury-test --learn n1-queries  # Understand the problem
# Then switch to expert when ready
```

### ❌ Don't: Fix Without Understanding

```python
# BAD: Blindly apply suggestions
def fix_performance():
    # Copy-paste fix without understanding
    queryset = User.objects.select_related('profile').prefetch_related('groups')
```

### ✅ Do: Understand the Problem

```python
# GOOD: Understand why and make informed decisions
def fix_performance():
    # Learned from Mercury: N+1 from profile access
    # Decision: select_related better than prefetch here
    # because one-to-one relationship
    queryset = User.objects.select_related('profile')
```

### ❌ Don't: Test Everything at Once

```bash
# BAD: Overwhelming output
mercury-test  # Runs entire test suite, hard to focus
```

### ✅ Do: Target Specific Areas

```bash
# GOOD: Focused testing
mercury-test api.tests  # Just API tests
mercury-test users.tests.TestUserPerformance  # Specific class
mercury-test -k "slow"  # Tests matching pattern
```

## Best Practices Summary

### 1. Start Simple, Grow Complex
- Begin with `DjangoMercuryAPITestCase` for investigation
- Move to `DjangoPerformanceAPITestCase` for production
- Add CI/CD integration as you mature

### 2. Make It Visible
- Add performance metrics to PRs
- Display dashboards
- Celebrate improvements

### 3. Automate Gradually
- Start with manual checks
- Add pre-commit hooks
- Integrate with CI/CD
- Enable production monitoring

### 4. Learn Continuously
- Use educational mode regularly
- Share knowledge with team
- Document patterns you discover

### 5. Set Realistic Goals
- Start with Grade C (acceptable)
- Aim for Grade B (good)
- Achieve Grade A for critical paths

## Quick Reference

### Daily Development
```bash
# Morning: Check baseline
mercury-test --compare-baseline

# During development: Test changes
mercury-test app.tests --fail-fast

# Before commit: Full check
mercury-test --parallel 4
```

### Weekly Team Sync
```bash
# Generate team report
mercury-test --profile expert --export-metrics=html > weekly-report.html

# Review worst performers
mercury-test --show-worst 10
```

### Release Checklist
- [ ] Run full performance suite
- [ ] Compare against previous release
- [ ] Document any regressions
- [ ] Update performance budgets
- [ ] Record new baseline

## Next Steps

- **Learn More**: [Educational Mode](Educational-Mode)
- **Understand Output**: [Understanding Reports](Understanding-Reports)  
- **Customize**: [Plugin System](Why-Plugins)
- **Get Help**: [Community Support](Getting-Help)

---

*Remember: Performance is not a feature, it's a practice. Make it part of your workflow.*