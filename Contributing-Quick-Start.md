# Contributing Quick Start

Make your first contribution to Django Mercury in 30 minutes. Welcome to our **Fair, Free, Open** community.

## Before You Start

Django Mercury welcomes contributors of all experience levels:
- **First-time contributors**: We have mentoring and good first issues
- **Python developers**: Help improve the Python components  
- **C developers**: Work on high-performance C extensions
- **Documentation writers**: Make our docs clearer and more inclusive
- **Testers**: Help us find bugs and edge cases

> **Note**: We maintain high code quality through a thorough review process. Every contribution requires multiple approvals to ensure safety, learning, and maintainability. Don't worry - we'll guide you through it!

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

> **Important**: All changes must be submitted via Pull Request. Direct pushes to main or development branches are not allowed. This ensures every change gets proper review and maintains our quality standards.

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

### **Review Requirements**

> **Important**: Django Mercury has strict review requirements to maintain quality and ensure learning opportunities:

- **3 Required Approvals**: Every PR needs approval from 3 reviewers
- **Code Owner Approval**: Changes to core files require approval from designated code owners
- **Conversation Resolution**: All review comments must be resolved before merging
- **Fresh Reviews**: New commits dismiss previous approvals - reviewers must re-approve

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

## Review Checklist
- [ ] Code follows project standards
- [ ] No security vulnerabilities introduced
- [ ] Performance impact considered
- [ ] Breaking changes documented

## Closes
Fixes #issue-number
```

### **Tips for Faster Reviews**
- Keep PRs small and focused on one issue
- Write clear commit messages
- Respond promptly to review comments
- Test thoroughly before requesting review
- Be patient - quality takes time!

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

Our thorough review process ensures quality and learning:

1. **Automated Checks**: CI/CD runs tests, style checks, and security scans
2. **Initial Review**: First reviewer provides feedback and opens conversations
3. **Resolve Conversations**: Address all feedback and mark conversations as resolved
4. **Multiple Approvals**: Get 3 approvals (including code owners if needed)
   - Note: Pushing new commits will dismiss existing approvals
   - Reviewers must re-approve after seeing your changes
5. **Final Checks**: Ensure all conversations are resolved and CI passes
6. **Merge**: A maintainer will merge once all requirements are met

**What if my PR is stuck?**
- Check that all conversations are resolved
- Ensure CI checks are passing
- Politely request review in the PR comments
- Join our Discord for help

## Recognition

We celebrate all contributions:
- **Contributors.md**: Your name added to our contributors list
- **Release Notes**: Significant contributions mentioned
- **Community Spotlight**: Featured in our community updates
- **Mentorship Opportunities**: Help other new contributors

## Important Notes About Our Review Process

### **Why Such Strict Requirements?**

Our review requirements might seem strict, but they serve important purposes:

1. **Quality Assurance**: Multiple reviewers catch different issues
2. **Knowledge Sharing**: Reviews are learning opportunities for everyone
3. **Safety**: Critical code needs careful examination
4. **Community Building**: Reviews help you connect with other contributors

### **For New Contributors**

Don't be intimidated! We're here to help:
- **Mentorship Available**: Request a mentor for your first PR
- **Patient Reviews**: We explain our feedback clearly
- **Learning Focus**: Reviews are teaching moments, not criticism
- **Community Support**: Discord and discussions for questions

### **Review Timeline**

- Small PRs (< 100 lines): Usually reviewed within 2-3 days
- Medium PRs (100-500 lines): May take 3-5 days
- Large PRs (> 500 lines): Consider splitting into smaller PRs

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