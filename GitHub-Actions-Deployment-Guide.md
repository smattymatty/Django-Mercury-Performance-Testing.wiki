# 🚀 GitHub Actions Deployment Guide

> **Making deployment accessible to everyone through the 80-20 Human in the Loop philosophy**

## 📋 Table of Contents

- [What is GitHub Actions?](#what-is-github-actions)
- [The 80-20 Philosophy in Deployment](#the-80-20-philosophy-in-deployment)
- [How Our Workflows Work](#how-our-workflows-work)
- [For Beginners](#for-beginners-your-first-deployment)
- [For Experts](#for-experts-advanced-configuration)

---

## What is GitHub Actions?

GitHub Actions is like a robot assistant that helps with your code. When you push code to GitHub, this robot can:

- ✅ Test your code automatically
- 📦 Build packages for others to use
- 🌍 Publish your work to PyPI (Python Package Index)
- 🔄 Do all of this on Windows, Mac, and Linux

**In simple terms**: GitHub Actions saves you time by doing repetitive tasks automatically.

### Why This Matters

Without automation:
- You test on your computer only (might miss bugs on other systems)
- You build packages manually (takes time, prone to errors)
- You upload to PyPI manually (easy to forget steps)

With GitHub Actions:
- Tests run on 9 different setups automatically
- Packages build for all platforms while you sleep
- Publishing happens with one click or tag

---

## The 80-20 Philosophy in Deployment

Our deployment follows the **80-20 Human in the Loop** principle:

### 80% Automated (What the Robot Does)

```yaml
# The robot handles:
- Running 800+ tests on 3 operating systems
- Building packages for 5+ Python versions
- Checking code quality
- Creating distribution files
- Uploading to PyPI
```

### 20% Human Control (What You Decide)

```yaml
# Humans decide:
- When to release (create a version tag)
- What version number to use
- Whether tests must pass before release
- Which platforms to support
- Security and API tokens
```

### Why This Balance Works

**Full automation (100%) is dangerous**:
- Broken code could deploy automatically
- Security issues might slip through
- No human review of what ships to users

**Our approach (80-20) is safer**:
- Humans control WHEN deployment happens
- Robots handle HOW deployment works
- Humans can stop bad releases
- Robots can't make security decisions

---

## How Our Workflows Work

We have two main workflows:

### 1. Test Build (`test_build.yml`)

**What it does**: Quick check that the package can build

**When it runs**: Every push to main branch

**Simple diagram**:
```
Code Push → Build Test → Import Test → ✅ or ❌
```

### 2. Build and Deploy (`build_wheels.yml`)

**What it does**: Complete testing, building, and deployment

**When it runs**: 
- Every push to main
- When you create a version tag (v1.0.0)
- Manual trigger for test releases

**Complete flow**:
```
         ┌─────────────┐
         │ Code Push   │
         └──────┬──────┘
                │
    ┌───────────┴───────────┐
    │                       │
    ▼                       ▼
┌─────────┐          ┌─────────────┐
│ Tests   │          │ Build Wheels│
│ (3 OS)  │          │ (All OS)    │
└────┬────┘          └──────┬──────┘
     │                      │
     │ (Tests can fail)     │
     │                      │
     └──────────┬───────────┘
                │
                ▼
         ┌─────────────┐
         │Check Builds │
         └──────┬──────┘
                │
    ┌───────────┴───────────┐
    │                       │
    ▼                       ▼
┌──────────┐         ┌─────────────┐
│Test PyPI │         │ Real PyPI   │
│(Manual)  │         │ (Tags only) │
└──────────┘         └─────────────┘
```

### Key Design Decisions

1. **Tests Don't Block Deployment**
   - Why: Sometimes we need to ship fixes even if some tests fail
   - Human decides if failures are acceptable

2. **C Extensions Are Optional**
   - Why: Not all systems can build C code
   - Falls back to pure Python automatically

3. **Multiple Python Versions**
   - Why: Users have different Python installations
   - We support Python 3.8 to 3.12

---

## For Beginners: Your First Deployment

### Understanding the Basics

Think of deployment like mailing a package:
1. Test it works (run tests)
2. Pack it nicely (build wheels)
3. Send it out (publish to PyPI)

### Step 1: Watch Automatic Tests

When you push code:

```bash
git add .
git commit -m "Fix bug in performance monitor"
git push
```

GitHub Actions starts automatically! Watch it work:

1. Go to your repository on GitHub
2. Click "Actions" tab
3. See your workflow running

**What you'll see**:
- 🟡 Yellow dot = running
- ✅ Green check = passed
- ❌ Red X = failed

### Step 2: Create a Test Release

Want to test the full process?

1. Go to "Actions" tab
2. Click "Build and Test Wheels"
3. Click "Run workflow"
4. Check "Publish to Test PyPI"
5. Click green "Run workflow" button

### Step 3: Make a Real Release

Ready to share with the world?

```bash
# 1. Update version in setup.py
# Change version = "0.5.10" to version = "0.5.11"

# 2. Commit the change
git add setup.py
git commit -m "Bump version to 0.5.11"

# 3. Create a version tag
git tag v0.5.11

# 4. Push everything
git push origin main
git push origin v0.5.11
```

The workflow runs automatically and publishes to PyPI!

### Understanding Failures

Tests failed? Don't panic!

**Common reasons**:
- Tests work on your computer but fail on others
- Windows has different behavior than Mac/Linux
- Network issues during testing

**What to do**:
1. Click on the failed job
2. Read the error message
3. Fix the issue or ask for help
4. Push again

---

## For Experts: Advanced Configuration

### Workflow Architecture

Our dual-workflow system provides flexibility:

```yaml
test_build.yml:
  purpose: Rapid feedback on build viability
  runtime: ~2 minutes
  triggers: [push:main, workflow_dispatch]
  
build_wheels.yml:
  purpose: Full CI/CD pipeline
  runtime: ~15-30 minutes
  triggers: [push:main, push:tags:v*, PR, workflow_dispatch]
```

### Key Configuration Points

#### 1. Test Matrix Strategy

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest, windows-latest]
    python-version: ['3.8', '3.10', '3.12']
```

**Customization options**:
- Add `python-version: ['3.9', '3.11']` for complete coverage
- Remove `windows-latest` if Windows support isn't needed
- Add `ubuntu-20.04` for older Linux compatibility

#### 2. C Extension Handling

```yaml
- name: Build C libraries (Linux/macOS)
  if: runner.os != 'Windows'
  run: |
    if ! make ci; then
      echo "WARNING: C library build failed, will use pure Python mode"
      echo "DJANGO_MERCURY_PURE_PYTHON=1" >> $GITHUB_ENV
      exit 0  # Don't fail the build
    fi
```

**Design philosophy**:
- Graceful degradation over hard failures
- Performance optimization when possible
- Universal compatibility as baseline

#### 3. Publishing Configuration

```yaml
publish:
  needs: [check_build]  # Note: NOT dependent on test_wheels
  if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/v')
```

**Security considerations**:
- Requires `PYPI_API_TOKEN` secret
- Only triggers on protected tags
- Manual approval possible via `workflow_dispatch`

### Advanced Patterns

#### Custom Wheel Building

```yaml
env:
  CIBW_BUILD: "cp38-* cp39-* cp310-* cp311-* cp312-*"
  CIBW_SKIP: "*-musllinux_* *-win32"
  CIBW_ARCHS_LINUX: "x86_64"
  CIBW_ARCHS_MACOS: "x86_64 arm64 universal2"
```

#### Platform-Specific Tests

```yaml
- name: Windows-specific tests
  if: runner.os == 'Windows'
  run: |
    # Handle Windows path separators
    python -m pytest tests/windows_specific/
```
