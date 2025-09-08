# Usage Guide

This guide provides practical examples and tutorials for using ALT-file-utils in your projects.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Basic File Operations](#basic-file-operations)
3. [Working with JSON](#working-with-json)
4. [Working with YAML](#working-with-yaml)
5. [Working with TOML](#working-with-toml)
6. [Error Handling](#error-handling)
7. [Retry Logic](#retry-logic)
8. [Temporary Files](#temporary-files)
9. [Advanced Patterns](#advanced-patterns)

---

## Getting Started

### Installation

```bash
# Basic installation
pip install ALT-file-utils

# With TOML support for Python < 3.11
pip install "ALT-file-utils[toml]"
```

### Basic Import

```python
# Import commonly used functions
from alt_file_utils import (
    atomic_write,
    safe_file_read,
    safe_file_write,
    safe_json_dump,
    safe_json_load,
    ensure_directory
)

# Import specific exceptions for error handling
from alt_file_utils import FileReadError, FileWriteError, FileParseError
```

---

## Basic File Operations

### Writing Files Safely

The most important feature of ALT-file-utils is atomic writing:

```python
# Simple text file write
safe_file_write("Hello, World!", "output.txt")

# Write with custom encoding
safe_file_write("Bonjour, Monde!", "french.txt", encoding="utf-8")

# Write binary data
image_data = b"\x89PNG\r\n\x1a\n..."
safe_file_write(image_data, "image.png", mode="wb")
```

### Reading Files Safely

```python
# Read text file
content = safe_file_read("input.txt")

# Read with specific encoding
content = safe_file_read("data.csv", encoding="latin-1")

# Handle missing files gracefully
try:
    content = safe_file_read("optional_config.txt")
except FileReadError:
    content = "default configuration"
```

### Atomic Write Context Manager

For more control, use the `atomic_write` context manager:

```python
# Write multiple lines
with atomic_write("report.txt") as f:
    f.write("Sales Report\n")
    f.write("=" * 50 + "\n")
    for item, count in sales_data.items():
        f.write(f"{item}: {count}\n")

# Binary mode with progress
with atomic_write("large_file.bin", mode="wb") as f:
    for chunk in download_chunks():
        f.write(chunk)
        update_progress_bar()
```

### Copying Files

```python
# Simple copy
safe_copy("original.txt", "backup.txt")

# Copy to another directory
safe_copy("data.csv", "archive/data_2024.csv")

# Prevent accidental overwrite
try:
    safe_copy("source.txt", "dest.txt", overwrite=False)
except FileOperationError:
    print("Destination already exists!")
```

### Directory Management

```python
# Create directory structure
log_dir = ensure_directory("logs/2024/january")

# Create and use immediately
output_dir = ensure_directory("output")
safe_file_write(results, output_dir / "results.txt")

# Build complex directory trees
for year in range(2020, 2025):
    for month in range(1, 13):
        ensure_directory(f"archive/{year}/{month:02d}")
```

---

## Working with JSON

### Basic JSON Operations

```python
# Save configuration
config = {
    "app_name": "MyApp",
    "version": "1.0.0",
    "settings": {
        "debug": False,
        "port": 8080
    }
}
safe_json_dump(config, "config.json")

# Load configuration
config = safe_json_load("config.json")
print(f"Running {config['app_name']} on port {config['settings']['port']}")
```

### JSON with Custom Formatting

```python
# Pretty print with 4-space indent
safe_json_dump(data, "pretty.json", indent=4)

# Compact JSON (no whitespace)
safe_json_dump(data, "compact.json", indent=None)

# Sort keys alphabetically
safe_json_dump(data, "sorted.json", sort_keys=True)

# Handle Unicode properly
safe_json_dump({"message": "Hello 世界"}, "unicode.json", ensure_ascii=False)
```

### Handling JSON Errors

```python
def load_user_preferences():
    """Load user preferences with fallback to defaults."""
    try:
        return safe_json_load("preferences.json")
    except FileReadError:
        # File doesn't exist, use defaults
        defaults = {"theme": "light", "language": "en"}
        safe_json_dump(defaults, "preferences.json")
        return defaults
    except FileParseError:
        # Corrupted JSON, backup and reset
        safe_copy("preferences.json", "preferences.backup.json")
        defaults = {"theme": "light", "language": "en"}
        safe_json_dump(defaults, "preferences.json")
        return defaults
```

---

## Working with YAML

### Configuration Files

```python
# Database configuration
db_config = {
    "development": {
        "host": "localhost",
        "port": 5432,
        "database": "myapp_dev",
        "credentials": {
            "username": "dev_user",
            "password": "dev_pass"
        }
    },
    "production": {
        "host": "db.example.com",
        "port": 5432,
        "database": "myapp_prod",
        "credentials": {
            "username": "prod_user",
            "password": "${DB_PASSWORD}"  # Environment variable
        }
    }
}

safe_yaml_dump(db_config, "database.yml")

# Load and use
config = safe_yaml_load("database.yml")
env = os.getenv("APP_ENV", "development")
db_settings = config[env]
```

### Multi-Document YAML

```python
# Note: For multi-document YAML, you'll need to use yaml directly
# with atomic_write for safety
import yaml

documents = [
    {"name": "doc1", "type": "example"},
    {"name": "doc2", "type": "sample"}
]

with atomic_write("multi.yml") as f:
    yaml.dump_all(documents, f)
```

---

## Working with TOML

### Reading Project Configuration

```python
# Load pyproject.toml
try:
    project = safe_toml_load("pyproject.toml")
    
    # Access project metadata
    name = project["project"]["name"]
    version = project["project"]["version"]
    dependencies = project["project"]["dependencies"]
    
    print(f"{name} v{version}")
    print(f"Dependencies: {', '.join(dependencies)}")
    
except RuntimeError:
    print("TOML support not available. Install tomli or use Python 3.11+")
except FileParseError as e:
    print(f"Invalid TOML: {e}")
```

---

## Error Handling

### Comprehensive Error Handling

```python
from alt_file_utils import (
    FileReadError,
    FileWriteError,
    FileParseError,
    FileOperationError
)

def process_data_file(filepath):
    """Process a data file with comprehensive error handling."""
    try:
        # Try to load as JSON first
        data = safe_json_load(filepath)
        format_type = "json"
    except FileParseError:
        try:
            # Try YAML if JSON fails
            data = safe_yaml_load(filepath)
            format_type = "yaml"
        except FileParseError:
            return None, "Invalid file format (not JSON or YAML)"
    except FileReadError as e:
        return None, f"Cannot read file: {e}"
    
    # Process data
    try:
        processed = transform_data(data)
        output_file = filepath.replace(f".{format_type}", "_processed.json")
        safe_json_dump(processed, output_file)
        return processed, None
    except FileWriteError as e:
        return None, f"Cannot write output: {e}"
```

### Logging Errors

```python
import logging

logger = logging.getLogger(__name__)

def safe_load_config(config_file):
    """Load configuration with logging."""
    try:
        config = safe_json_load(config_file)
        logger.info(f"Loaded configuration from {config_file}")
        return config
    except FileReadError:
        logger.warning(f"Config file {config_file} not found, using defaults")
        return get_default_config()
    except FileParseError as e:
        logger.error(f"Invalid config file: {e}")
        raise
```

---

## Retry Logic

### Basic Retry Usage

```python
from alt_file_utils import retry_on_failure

# Retry file operations on network drives
@retry_on_failure(max_attempts=5, delay=2.0)
def save_to_network_drive(data, path):
    """Save data to potentially unreliable network drive."""
    safe_json_dump(data, path)

# Custom retry for specific exceptions
@retry_on_failure(
    max_attempts=3,
    delay=0.5,
    exceptions=(ConnectionError, TimeoutError)
)
def fetch_and_save(url, filepath):
    """Fetch data from API and save to file."""
    response = requests.get(url, timeout=10)
    response.raise_for_status()
    safe_json_dump(response.json(), filepath)
```

### Manual Retry Pattern

```python
def robust_file_read(filepath, max_attempts=3):
    """Read file with manual retry logic and exponential backoff."""
    for attempt in range(max_attempts):
        try:
            return safe_file_read(filepath)
        except FileReadError as e:
            if attempt == max_attempts - 1:
                raise
            
            wait_time = 2 ** attempt  # Exponential backoff
            logger.warning(f"Read failed, retrying in {wait_time}s: {e}")
            time.sleep(wait_time)
```

---

## Temporary Files

### Using Temporary Directories

```python
from alt_file_utils import temporary_directory

def process_large_dataset(input_file):
    """Process large dataset using temporary storage."""
    with temporary_directory(prefix="dataset_") as temp_dir:
        # Split into chunks
        chunks = []
        for i, chunk in enumerate(read_chunks(input_file)):
            chunk_file = temp_dir / f"chunk_{i:04d}.json"
            safe_json_dump(chunk, chunk_file)
            chunks.append(chunk_file)
        
        # Process chunks
        results = []
        for chunk_file in chunks:
            data = safe_json_load(chunk_file)
            results.append(process_chunk(data))
        
        # Merge results
        return merge_results(results)
    # temp_dir and all contents are automatically deleted
```

### Temporary File Patterns

```python
def create_backup(original_file):
    """Create a backup with rollback capability."""
    from datetime import datetime
    
    # Create timestamped backup
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    backup_file = f"{original_file}.backup_{timestamp}"
    
    try:
        # Create backup
        safe_copy(original_file, backup_file)
        
        # Modify original
        data = safe_json_load(original_file)
        data["modified"] = timestamp
        safe_json_dump(data, original_file)
        
        # Clean up backup on success
        safe_delete(backup_file)
        
    except Exception as e:
        # Restore from backup on failure
        if Path(backup_file).exists():
            safe_copy(backup_file, original_file, overwrite=True)
            safe_delete(backup_file)
        raise
```

---

## Advanced Patterns

### Configuration Management System

```python
class ConfigManager:
    """Manage application configuration with multiple formats."""
    
    def __init__(self, config_dir="config"):
        self.config_dir = ensure_directory(config_dir)
        self.config_cache = {}
    
    def load_config(self, name, format="json"):
        """Load configuration file with caching."""
        cache_key = f"{name}.{format}"
        
        if cache_key in self.config_cache:
            return self.config_cache[cache_key]
        
        filepath = self.config_dir / f"{name}.{format}"
        
        try:
            if format == "json":
                config = safe_json_load(filepath)
            elif format == "yaml":
                config = safe_yaml_load(filepath)
            elif format == "toml":
                config = safe_toml_load(filepath)
            else:
                raise ValueError(f"Unsupported format: {format}")
            
            self.config_cache[cache_key] = config
            return config
            
        except FileReadError:
            # Create default config
            default = self.get_default_config(name)
            self.save_config(name, default, format)
            return default
    
    def save_config(self, name, config, format="json"):
        """Save configuration file."""
        filepath = self.config_dir / f"{name}.{format}"
        
        if format == "json":
            safe_json_dump(config, filepath, indent=2)
        elif format == "yaml":
            safe_yaml_dump(config, filepath)
        else:
            raise ValueError(f"Cannot save {format} format")
        
        # Update cache
        self.config_cache[f"{name}.{format}"] = config
```

### File Watcher with Safe Updates

```python
import time
from pathlib import Path

class SafeFileWatcher:
    """Watch and safely update files."""
    
    def __init__(self, watch_dir):
        self.watch_dir = Path(watch_dir)
        self.file_states = {}
    
    def watch(self, callback, interval=1.0):
        """Watch directory for changes."""
        while True:
            for filepath in self.watch_dir.glob("*.json"):
                try:
                    current_size = get_file_size(filepath)
                    last_size = self.file_states.get(filepath, -1)
                    
                    if current_size != last_size and not is_file_locked(filepath):
                        # File changed and not locked
                        try:
                            data = safe_json_load(filepath)
                            callback(filepath, data)
                            self.file_states[filepath] = current_size
                        except FileParseError:
                            # Wait for complete write
                            pass
                            
                except FileReadError:
                    # File deleted
                    self.file_states.pop(filepath, None)
            
            time.sleep(interval)
```

### Batch Processing with Progress

```python
def batch_process_files(input_dir, output_dir, process_func):
    """Process multiple files with progress tracking and error recovery."""
    input_path = Path(input_dir)
    output_path = ensure_directory(output_dir)
    
    # Find all files to process
    files = list(input_path.glob("*.json"))
    total = len(files)
    
    # Track progress
    processed = 0
    failed = []
    
    # Process each file
    for i, filepath in enumerate(files):
        print(f"Processing {i+1}/{total}: {filepath.name}")
        
        try:
            # Read input
            data = safe_json_load(filepath)
            
            # Process
            result = process_func(data)
            
            # Write output
            output_file = output_path / filepath.name
            safe_json_dump(result, output_file)
            
            processed += 1
            
        except Exception as e:
            print(f"Failed to process {filepath.name}: {e}")
            failed.append((filepath, str(e)))
    
    # Save error report
    if failed:
        error_report = {
            "timestamp": datetime.now().isoformat(),
            "processed": processed,
            "failed": len(failed),
            "errors": [
                {"file": str(f.name), "error": e} 
                for f, e in failed
            ]
        }
        safe_json_dump(error_report, output_path / "errors.json")
    
    return processed, failed
```

### Safe File Rotation

```python
def rotate_log_files(log_file, max_files=5):
    """Safely rotate log files."""
    log_path = Path(log_file)
    
    if not log_path.exists():
        return
    
    # Rotate existing files
    for i in range(max_files - 1, 0, -1):
        old_file = f"{log_file}.{i}"
        new_file = f"{log_file}.{i + 1}"
        
        if Path(old_file).exists():
            if i == max_files - 1:
                # Delete oldest
                safe_delete(old_file)
            else:
                # Rotate
                safe_copy(old_file, new_file, overwrite=True)
                safe_delete(old_file)
    
    # Move current to .1
    safe_copy(log_file, f"{log_file}.1", overwrite=True)
    safe_delete(log_file)
```
