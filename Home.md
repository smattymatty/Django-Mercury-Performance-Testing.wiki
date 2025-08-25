# Django Mercury Wiki

> **Test Django app speed. Learn why it's slow. Fix it.**

Django Mercury embodies the [80-20 Human-in-the-Loop philosophy](https://github.com/80-20-Human-In-The-Loop/Community/wiki/Tutorial-How-To-Write-80-20-Tools) - automating repetitive analysis while preserving human learning and decision-making.

## 🚀 Quick Navigation

### For New Users
- [⚡ Quick Start Guide](Quick-Start) - Install and use Mercury in 5 minutes
- [🔄 Workflow Best Practices](Workflow-Best-Practices) - Integrate Mercury into your development workflow
- [🎓 Educational Mode](Educational-Mode) - Learn performance optimization interactively
- [📊 Understanding Reports](Understanding-Reports) - Read and interpret performance grades

### For Contributors
- [🛠️ Development Setup](Development-Environment-Setup) - Set up your development environment
- [🐍 Python Standards](Python-Standards) - Code style and contribution guidelines
- [🧪 Testing Guide](Testing-Python) - How to test your contributions

### Plugin System
- [🔌 Why Plugins?](Why-Plugins) - The 80-20 architecture philosophy
- [🎓 Student Plugins](Student-Plugins) - Educational tools for learning
- [💼 Expert Plugins](Expert-Plugins) - Professional efficiency tools
- [🤖 Agent Plugins](Agent-Plugins) - AI integration and automation

## 🎯 The Three Audiences Pattern

Django Mercury adapts to your needs through profiles:

```bash
# First-time setup - choose your profile
mercury-test --profile student  # Educational mode with quizzes
mercury-test --profile expert   # Fast, efficient testing
mercury-test --profile agent    # Structured output for AI/CI
```

Each profile automatically configures the right plugins for your workflow.

## 📚 Core Concepts

### Performance Testing Philosophy
- **80% Automation**: Mercury handles query counting, timing, memory tracking
- **20% Human Intelligence**: You understand the context and make optimization decisions

### Educational Mission
Mercury was created for [EduLite](https://github.com/ibrahim-sisar/EduLite) to help students learn with limited internet. Our tools work for:
- Students on slow connections
- Developers with older hardware
- Global contributors with varying resources

### Plugin Architecture
Mercury uses a **small core, big plugin** design:
- Minimal core functionality
- Rich plugin ecosystem
- Profile-based plugin configuration
- Audience-aware features

## 🔧 Common Tasks

### Running Tests with Mercury
```python
# Automatic monitoring (investigation)
from django_mercury import DjangoMercuryAPITestCase

class MyTest(DjangoMercuryAPITestCase):
    def test_api(self):
        response = self.client.get('/api/endpoint/')
        # Mercury monitors automatically!

# Manual control (production)
from django_mercury import DjangoPerformanceAPITestCase
from django_mercury import monitor_django_view

class MyTest(DjangoPerformanceAPITestCase):
    def test_with_assertions(self):
        with monitor_django_view("operation") as monitor:
            response = self.client.get('/api/endpoint/')
        
        self.assertResponseTimeLess(monitor, 100)
        self.assertQueriesLess(monitor, 10)
```

### Using Plugins
```bash
# List available plugins for your profile
mercury-test --list-plugins

# Use specific plugin features
mercury-test --wizard           # Interactive test selection
mercury-test --learn            # Start learning mode
mercury-test --search-deep      # Deep project discovery
```

## 📖 Documentation Structure

### User Guides
- **Getting Started**: Installation, basic usage, first tests
- **API Reference**: Complete API documentation
- **Test Case Examples**: Real-world usage patterns

### Plugin Documentation
- **Plugin System Overview**: Architecture and design
- **Creating Plugins**: Build your own extensions
- **Plugin Configuration**: Profile-based settings

### Contributing
- **Development Setup**: Environment configuration
- **Coding Standards**: Python and C guidelines
- **Testing Requirements**: Quality assurance

## 🌟 Project Values

### Fair, Free, Open
- **Fair**: Equal opportunity for all contributors
- **Free**: No barriers to participation
- **Open**: Transparent development

### Human-in-the-Loop
- Tools make developers smarter, not obsolete
- Automate the mundane, preserve the meaningful
- Every error is a learning opportunity

## 🆘 Getting Help

- **Quick Questions**: Check [Getting Help](Getting-Help)
- **Bug Reports**: [GitHub Issues](https://github.com/80-20-Human-In-The-Loop/Django-Mercury-Performance-Testing/issues)
- **Discussions**: [GitHub Discussions](https://github.com/80-20-Human-In-The-Loop/Django-Mercury-Performance-Testing/discussions)
- **Community**: [80-20 Human-in-the-Loop](https://github.com/80-20-Human-In-The-Loop/Community)

## 📊 Latest Release

Current version: **1.0.0**
- ✅ Plugin system with profile support
- ✅ Educational mode with quizzes
- ✅ Smart project discovery
- ✅ Performance grading (S, A+, A, B, C, D, F)

---

*Django Mercury: Making performance testing accessible to developers worldwide.*

Built with ❤️ by the [80-20 Human-in-the-Loop](https://github.com/80-20-Human-In-The-Loop) community.