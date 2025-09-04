# Contributing to RAG Course Project

Thank you for your interest in contributing to this RAG (Retrieval-Augmented Generation) project! This document provides guidelines and information for contributors.

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Git
- Basic understanding of RAG, LangChain, and vector databases

### Development Setup

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/your-username/Rag.git
   cd Rag
   ```
3. Set up development environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. Create your `.env` file from `.env.example`

## 📝 How to Contribute

### 🐛 Reporting Bugs

- Use the GitHub issue tracker
- Include a clear description and steps to reproduce
- Add relevant code snippets or notebook cells
- Mention your Python version and OS

### 💡 Suggesting Features

- Open an issue with the "enhancement" label
- Clearly describe the feature and its benefits
- Consider how it fits with the existing project structure

### 🔧 Code Contributions

#### Branch Naming

- `feature/description` for new features
- `fix/description` for bug fixes
- `docs/description` for documentation updates
- `refactor/description` for code improvements

#### Jupyter Notebooks

- Clear, well-documented cells
- Include markdown explanations
- Test all code cells before submitting
- Follow the existing notebook structure

#### Python Code

- Follow PEP 8 style guidelines
- Add docstrings for functions and classes
- Include type hints where appropriate
- Write meaningful variable names

#### Example Code Structure

```python
def process_documents(
    documents: List[Document],
    chunk_size: int = 1000
) -> List[Document]:
    """
    Process documents by splitting them into chunks.

    Args:
        documents: List of documents to process
        chunk_size: Size of each chunk in characters

    Returns:
        List of processed document chunks
    """
    # Implementation here
    pass
```

## 📚 Project Structure Guidelines

### Notebook Organization

- Each major technique gets its own directory
- Number directories for logical progression
- Include sample data and clear examples
- Add markdown cells explaining concepts

### Code Standards

- Keep notebooks focused on single concepts
- Extract reusable code into utility modules
- Include error handling and validation
- Add comments explaining complex logic

## 🧪 Testing

### Before Submitting

- Run all notebook cells from top to bottom
- Test with different embedding models
- Verify vector store operations work
- Check that environment variables load correctly

### Testing Checklist

- [ ] All imports work correctly
- [ ] Environment variables are properly loaded
- [ ] Vector stores can be created and queried
- [ ] Sample data loads without errors
- [ ] All code cells execute successfully

## 📖 Documentation

### Notebook Documentation

- Start with a clear title and overview
- Explain the technique being demonstrated
- Include practical examples and use cases
- Add troubleshooting notes for common issues

### Code Comments

```python
# Load documents and split into chunks
loader = TextLoader("sample_data/doc_0.txt")
documents = loader.load()

# Use semantic chunking for better context preservation
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,  # Optimal size for most embedding models
    chunk_overlap=200  # Preserve context between chunks
)
chunks = splitter.split_documents(documents)
```

## 🔄 Pull Request Process

### Before Opening a PR

1. Update documentation if needed
2. Test your changes thoroughly
3. Ensure your branch is up to date with main
4. Write a clear commit message

### PR Guidelines

- **Title**: Clear, descriptive summary
- **Description**: Explain what changes were made and why
- **Testing**: Describe how you tested the changes
- **Screenshots**: Include notebook outputs if relevant

### Example PR Description

```markdown
## Changes Made

- Added new query expansion technique using embeddings
- Implemented semantic similarity for query enhancement
- Added example notebook demonstrating the technique

## Testing

- Tested with multiple embedding models
- Verified query expansion improves retrieval quality
- All notebook cells execute without errors

## Related Issues

Closes #123
```

## 🏷️ Versioning and Releases

### Semantic Versioning

- Major: Breaking changes to API or structure
- Minor: New features, backward compatible
- Patch: Bug fixes and improvements

### Release Notes

- Document new features and improvements
- List any breaking changes
- Include migration guides if needed

## 🤝 Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn and improve
- Focus on the technical merits

### Communication

- Use clear, professional language
- Be patient with new contributors
- Share knowledge and resources
- Ask questions when uncertain

## 📞 Getting Help

### Resources

- Project documentation in README.md
- LangChain official documentation
- ChromaDB documentation
- Vector database concepts and tutorials

### Support Channels

- GitHub Issues for bugs and feature requests
- Discussions for questions and ideas
- Email maintainers for sensitive issues

## 🙏 Recognition

### Contributors

All contributors are recognized in:

- README.md acknowledgments
- Release notes
- Project documentation

### Types of Contributions

- Code contributions
- Documentation improvements
- Bug reports and testing
- Feature suggestions and feedback
- Community support and mentoring

---

Thank you for contributing to making RAG technology more accessible and effective! 🚀
