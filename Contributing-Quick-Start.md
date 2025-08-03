# Contributing Quick Start

Make your first contribution to Django Mercury in 30 minutes. Welcome to our **Fair, Free, Open** community.

## Before You Start

Django Mercury welcomes contributors of all experience levels:
- **First-time contributors**: We have mentoring and good first issues
- **Python developers**: Help improve the Python components  
- **C developers**: Work on high-performance C extensions
- **Documentation writers**: Make our docs clearer and more inclusive
- **Testers**: Help us find bugs and edge cases

## Quick Setup (5 minutes)

### 1. Fork & Clone
```bash
# Fork the repository on GitHub first, then:
git clone https://github.com/YOUR-USERNAME/Django-Mercury-Performance-Testing.git
cd Django-Mercury-Performance-Testing
```

### 2. Set Up Development Environment
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# Install in development mode
pip install -e ".[dev]"
```

### 3. Verify Setup
```bash
# Run Python tests
python test_runner.py --coverage --verbose

# Run C tests (Linux/macOS)
./c_test_runner.sh test
```

## Good First Issues

### **Documentation** (Good for beginners)
- Fix typos or unclear explanations
- Add more examples to existing guides
- Improve code comments
- Translate documentation

### **Python** (Python developers)
- Add new performance assertions
- Improve error messages  
- Add test cases for edge cases
- Optimize pure Python fallbacks

### **C Extensions** (C developers)
- Optimize performance bottlenecks
- Add memory safety checks
- Improve cross-platform compatibility
- Add new performance metrics

### **Testing** (All levels)
- Add test cases for different Django versions
- Test on different Python versions
- Find and report bugs
- Improve test coverage

## Making Your First Contribution

### 1. Find an Issue
- Browse [Good First Issues](https://github.com/Django-Mercury/Performance-Testing/labels/good%20first%20issue)
- Look for `help-wanted` labels
- Check the **[Community Values](Community-Values)** page

### 2. Create a Branch
```bash
git checkout -b feature/your-contribution
```

### 3. Make Your Changes
Follow our coding standards:
- **Python**: [Contributing Python Standards](Contributing-Python-Standards)
- **C**: [Contributing C Standards](Contributing-C-Standards)
- **Documentation**: [Write clearly and inclusively](Contributing-Documentation-Standards)

### 4. Test Your Changes
```bash
# Python tests
python test_runner.py --coverage

# C tests (if applicable)
./c_test_runner.sh test

# Style checks
black django_mercury/
ruff check django_mercury/
```

### 5. Submit Pull Request
```bash
git add .
git commit -m "feat: add performance assertion for memory usage

- Add assertMemoryEfficient method to DjangoPerformanceAPITestCase
- Include test cases for different memory thresholds  
- Update documentation with usage examples

Closes #123"

git push origin feature/your-contribution
```

Then create a Pull Request on GitHub!

## Pull Request Guidelines

### **Title Format**
```
type: brief description

Examples:
feat: add new performance metric for cache hits
fix: resolve N+1 detection false positives  
docs: improve quick start guide clarity
test: add edge cases for memory profiling
```

### **Description Template**
```markdown
## Summary
Brief description of what this PR does.

## Changes
- List the main changes
- Include any breaking changes
- Mention new features or fixes

## Testing
- [ ] Tests pass locally
- [ ] Added new tests if needed
- [ ] Documentation updated

## Closes
Fixes #issue-number
```

## Learning Resources

### **Understanding Django Mercury**
- **[Architecture Overview](Architecture-Overview)**: How the system works
- **[Development Testing Python](Development-Testing-Python)**: Python testing guide
- **[Development Testing C](Development-Testing-C)**: C extension testing

### **Development Standards**
- **[Contributing Python Standards](Contributing-Python-Standards)**: Code style, testing, type hints
- **[Contributing C Standards](Contributing-C-Standards)**: Memory safety, performance, portability  
- **[Code of Conduct](Code-of-Conduct)**: Community guidelines

## Getting Help

### **Stuck? Need guidance?**
- **Discord**: Join our development chat
- **GitHub Discussions**: Ask questions and share ideas
- **Mentorship**: Request a mentor for your first contribution
- **Office Hours**: Weekly community calls

### **Review Process**
1. **Automated Checks**: CI/CD runs tests and style checks
2. **Code Review**: Maintainers and community provide feedback
3. **Iteration**: Make changes based on feedback
4. **Approval**: Once approved, we'll merge your contribution!

## Recognition

We celebrate all contributions:
- **Contributors.md**: Your name added to our contributors list
- **Release Notes**: Significant contributions mentioned
- **Community Spotlight**: Featured in our community updates
- **Mentorship Opportunities**: Help other new contributors

## Why Contribute?

Django Mercury is built for **educational equity**:
- Help students learn programming with slow internet connections
- Make performance testing accessible to developers worldwide
- Build tools that teach, not just detect problems
- Support the **Human-in-the-Loop** philosophy

### **Your Impact**
- **Students in Palestine**: Get better performance in their learning apps
- **Developers in Nigeria**: Learn optimization techniques through clear guidance
- **Teachers everywhere**: Use tools that work on resource-constrained hardware

---

**Ready to make your mark? Pick an issue and let's build something amazing together! 🚀**

*Questions? Check [Getting Help](Getting-Help) or reach out to the community.*