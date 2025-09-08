# ALT-file-utils Wiki Documentation

This directory contains the complete documentation for the ALT-file-utils GitHub wiki.

## Structure

- **Home.md** - Main landing page with overview and quick start
- **API-Reference.md** - Complete API documentation for all functions
- **Usage-Guide.md** - Practical examples and tutorials
- **Use-Cases.md** - Real-world scenarios and solutions
- **Best-Practices.md** - Tips, patterns, and recommendations
- **_Sidebar.md** - Navigation sidebar for the wiki

## Setting Up the Wiki

To use these docs in your GitHub wiki:

1. Clone your wiki repository:
   ```bash
   git clone https://github.com/Avilir/ALT-file-utils.wiki.git
   ```

2. Copy all markdown files from this directory to the wiki repo:
   ```bash
   cp docs/wiki/*.md /path/to/ALT-file-utils.wiki/
   ```

3. Commit and push to update the wiki:
   ```bash
   cd /path/to/ALT-file-utils.wiki/
   git add .
   git commit -m "Add comprehensive documentation"
   git push
   ```

## Documentation Standards

- Each page is self-contained with its own table of contents
- Code examples are provided for all major features
- Real-world use cases demonstrate practical applications
- Best practices guide users toward robust implementations

## Maintenance

When updating the documentation:

1. Update the relevant markdown file(s)
2. Ensure all code examples are tested and working
3. Update the table of contents if adding new sections
4. Keep the API Reference in sync with code changes

## Local Preview

To preview the documentation locally:

```bash
# Install grip (GitHub Readme Instant Preview)
pip install grip

# Preview a file
grip docs/wiki/Home.md

# Open http://localhost:6419 in your browser
```
