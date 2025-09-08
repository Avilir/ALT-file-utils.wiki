# Best Practices

This guide provides recommendations and patterns for effectively using ALT-file-utils in production applications.

## Table of Contents

1. [General Guidelines](#general-guidelines)
2. [Error Handling Strategies](#error-handling-strategies)
3. [Performance Optimization](#performance-optimization)
4. [Security Considerations](#security-considerations)
5. [Testing Your File Operations](#testing-your-file-operations)
6. [Logging and Monitoring](#logging-and-monitoring)
7. [Platform-Specific Considerations](#platform-specific-considerations)
8. [Common Pitfalls](#common-pitfalls)
9. [Design Patterns](#design-patterns)
10. [Migration Guide](#migration-guide)

---

## General Guidelines

### 1. Always Use Atomic Operations for Critical Data

```python
# ❌ BAD: Direct write can corrupt file if interrupted
with open('important_data.json', 'w') as f:
    json.dump(critical_data, f)

# ✅ GOOD: Atomic write ensures data integrity
safe_json_dump(critical_data, 'important_data.json')
```

### 2. Handle Specific Exceptions

```python
# ❌ BAD: Generic exception handling
try:
    data = safe_json_load('config.json')
except Exception:
    data = {}

# ✅ GOOD: Handle specific exceptions appropriately
try:
    data = safe_json_load('config.json')
except FileReadError:
    # File doesn't exist - use defaults
    data = get_default_config()
    safe_json_dump(data, 'config.json')
except FileParseError:
    # File exists but corrupted - backup and recreate
    logger.error("Config file corrupted, creating backup")
    safe_copy('config.json', 'config.backup.json')
    data = get_default_config()
    safe_json_dump(data, 'config.json')
```

### 3. Use Context Managers for Resource Management

```python
# ✅ GOOD: Automatic cleanup with context managers
with temporary_directory() as temp_dir:
    process_files_in(temp_dir)
    # Directory automatically cleaned up

with atomic_write('output.txt') as f:
    generate_report(f)
    # File atomically written on success
```

### 4. Validate Data Before Writing

```python
def save_user_data(user_data: dict, filepath: str):
    """Save user data with validation."""
    # Validate before writing
    required_fields = ['id', 'username', 'email']
    missing = [f for f in required_fields if f not in user_data]
    
    if missing:
        raise ValueError(f"Missing required fields: {missing}")
    
    # Validate email format
    if not is_valid_email(user_data['email']):
        raise ValueError("Invalid email format")
    
    # Save only after validation passes
    safe_json_dump(user_data, filepath)
```

---

## Error Handling Strategies

### Graceful Degradation

```python
class ConfigLoader:
    """Load configuration with fallback strategies."""
    
    def load_config(self) -> dict:
        """Load config with multiple fallback options."""
        # Try primary config
        try:
            return safe_json_load('config.json')
        except FileReadError:
            pass
        
        # Try backup config
        try:
            return safe_json_load('config.backup.json')
        except FileReadError:
            pass
        
        # Try user config
        try:
            user_config_path = Path.home() / '.myapp' / 'config.json'
            return safe_json_load(user_config_path)
        except FileReadError:
            pass
        
        # Use defaults
        return self.get_default_config()
```

### Retry with Exponential Backoff

```python
def save_with_backoff(data: dict, filepath: str, max_attempts: int = 5):
    """Save with exponential backoff retry."""
    for attempt in range(max_attempts):
        try:
            safe_json_dump(data, filepath)
            return
        except FileWriteError as e:
            if attempt == max_attempts - 1:
                raise
            
            # Exponential backoff: 1s, 2s, 4s, 8s...
            wait_time = 2 ** attempt
            logger.warning(f"Save failed, retrying in {wait_time}s: {e}")
            time.sleep(wait_time)
```

### Transaction-Like Operations

```python
def update_database_files(updates: dict):
    """Update multiple files transactionally."""
    backup_files = []
    
    try:
        # Create backups
        for filepath in updates:
            backup_path = f"{filepath}.backup"
            if Path(filepath).exists():
                safe_copy(filepath, backup_path)
                backup_files.append((filepath, backup_path))
        
        # Apply updates
        for filepath, data in updates.items():
            safe_json_dump(data, filepath)
        
        # Success - clean up backups
        for _, backup_path in backup_files:
            safe_delete(backup_path)
            
    except Exception as e:
        # Rollback on failure
        logger.error(f"Update failed, rolling back: {e}")
        for filepath, backup_path in backup_files:
            if Path(backup_path).exists():
                safe_copy(backup_path, filepath, overwrite=True)
                safe_delete(backup_path)
        raise
```

---

## Performance Optimization

### Batch Operations

```python
# ❌ BAD: Multiple small writes
for i, item in enumerate(items):
    safe_json_dump(item, f"item_{i}.json")

# ✅ GOOD: Batch write
with temporary_directory() as temp_dir:
    # Write to temp files
    temp_files = []
    for i, item in enumerate(items):
        temp_file = temp_dir / f"item_{i}.json"
        safe_json_dump(item, temp_file)
        temp_files.append(temp_file)
    
    # Move all at once
    output_dir = ensure_directory("output")
    for temp_file in temp_files:
        safe_copy(temp_file, output_dir / temp_file.name)
```

### Lazy Loading

```python
class DataManager:
    """Lazy load large datasets."""
    
    def __init__(self, data_dir: str):
        self.data_dir = Path(data_dir)
        self._cache = {}
    
    def get_dataset(self, name: str) -> dict:
        """Load dataset with caching."""
        if name not in self._cache:
            filepath = self.data_dir / f"{name}.json"
            self._cache[name] = safe_json_load(filepath)
        return self._cache[name]
    
    def clear_cache(self):
        """Clear memory cache."""
        self._cache.clear()
```

### Streaming Large Files

```python
def process_large_json_array(filepath: str):
    """Process large JSON array without loading entire file."""
    import ijson
    
    with open(filepath, 'rb') as f:
        # Stream parse JSON array
        parser = ijson.items(f, 'item')
        
        for item in parser:
            # Process one item at a time
            process_item(item)
            
            # Optionally save results incrementally
            if should_save_checkpoint():
                save_checkpoint()
```

---

## Security Considerations

### Path Traversal Prevention

```python
def safe_path_join(base_dir: str, user_input: str) -> Path:
    """Safely join paths preventing directory traversal."""
    base = Path(base_dir).resolve()
    
    # Remove any path traversal attempts
    clean_input = user_input.replace('..', '').replace('/', '_')
    
    # Join and resolve
    target = (base / clean_input).resolve()
    
    # Ensure target is within base directory
    if not str(target).startswith(str(base)):
        raise ValueError("Path traversal detected")
    
    return target
```

### Sensitive Data Handling

```python
import os
from cryptography.fernet import Fernet

class SecureStorage:
    """Store sensitive data encrypted."""
    
    def __init__(self, key: bytes = None):
        if key is None:
            key = os.environ.get('ENCRYPTION_KEY', '').encode()
        if not key:
            raise ValueError("Encryption key required")
        
        self.cipher = Fernet(key)
    
    def save_encrypted(self, data: dict, filepath: str):
        """Save data encrypted."""
        # Serialize to JSON
        json_data = json.dumps(data)
        
        # Encrypt
        encrypted = self.cipher.encrypt(json_data.encode())
        
        # Write atomically
        with atomic_write(filepath, mode='wb') as f:
            f.write(encrypted)
    
    def load_encrypted(self, filepath: str) -> dict:
        """Load and decrypt data."""
        # Read encrypted data
        encrypted = Path(filepath).read_bytes()
        
        # Decrypt
        decrypted = self.cipher.decrypt(encrypted)
        
        # Parse JSON
        return json.loads(decrypted.decode())
```

### Permission Management

```python
import stat

def save_with_permissions(data: dict, filepath: str, 
                         mode: int = stat.S_IRUSR | stat.S_IWUSR):
    """Save file with specific permissions."""
    # Save file
    safe_json_dump(data, filepath)
    
    # Set permissions (owner read/write only by default)
    os.chmod(filepath, mode)

# Example: Save config readable only by owner
save_with_permissions(
    config_data,
    'private_config.json',
    mode=stat.S_IRUSR | stat.S_IWUSR  # 0o600
)
```

---

## Testing Your File Operations

### Mock File Operations

```python
import pytest
from unittest.mock import patch, MagicMock
from alt_file_utils import safe_json_load, FileReadError

def test_config_loader_missing_file():
    """Test handling of missing config file."""
    with patch('alt_file_utils.safe_json_load') as mock_load:
        mock_load.side_effect = FileReadError("File not found")
        
        loader = ConfigLoader()
        config = loader.load_config()
        
        # Should return defaults
        assert config == loader.get_default_config()

def test_data_processor_retry():
    """Test retry logic."""
    mock_save = MagicMock(
        side_effect=[FileWriteError("Failed"), None]
    )
    
    with patch('alt_file_utils.safe_json_dump', mock_save):
        processor = DataProcessor()
        processor.save_results({'result': 'data'})
        
        # Should retry once
        assert mock_save.call_count == 2
```

### Test with Temporary Files

```python
def test_file_processing(tmp_path):
    """Test file processing with pytest tmp_path."""
    # Create test data
    test_file = tmp_path / "test_data.json"
    test_data = {"items": [1, 2, 3]}
    safe_json_dump(test_data, test_file)
    
    # Process file
    processor = FileProcessor()
    result_file = processor.process(test_file)
    
    # Verify results
    result = safe_json_load(result_file)
    assert result["processed"] == True
    assert len(result["items"]) == 3
```

### Integration Tests

```python
class TestDataPipeline:
    """Integration tests for data pipeline."""
    
    def test_full_pipeline(self, tmp_path):
        """Test complete pipeline execution."""
        # Setup
        input_file = tmp_path / "input.json"
        safe_json_dump({"raw_data": [1, 2, 3]}, input_file)
        
        # Run pipeline
        pipeline = DataPipeline(work_dir=tmp_path / "pipeline")
        output_file = pipeline.process(
            input_file,
            stages=[normalize_data, transform_data, validate_data]
        )
        
        # Verify output
        assert output_file.exists()
        result = safe_json_load(output_file)
        assert "processed_data" in result
        
        # Verify checkpoints cleaned up
        checkpoint_files = list(pipeline.checkpoint_dir.glob("*.json"))
        assert len(checkpoint_files) == 0
```

---

## Logging and Monitoring

### Structured Logging

```python
import logging
import json
from datetime import datetime

class FileOperationLogger:
    """Log file operations with structured data."""
    
    def __init__(self, logger_name: str = "file_ops"):
        self.logger = logging.getLogger(logger_name)
    
    def log_operation(self, operation: str, filepath: str,
                     success: bool, details: dict = None):
        """Log file operation with context."""
        log_data = {
            'timestamp': datetime.now().isoformat(),
            'operation': operation,
            'filepath': str(filepath),
            'success': success,
            'details': details or {}
        }
        
        if success:
            self.logger.info(json.dumps(log_data))
        else:
            self.logger.error(json.dumps(log_data))
    
    def with_logging(self, operation: str):
        """Decorator to log file operations."""
        def decorator(func):
            def wrapper(filepath, *args, **kwargs):
                try:
                    result = func(filepath, *args, **kwargs)
                    self.log_operation(operation, filepath, True,
                                     {'result': 'success'})
                    return result
                except Exception as e:
                    self.log_operation(operation, filepath, False,
                                     {'error': str(e)})
                    raise
            return wrapper
        return decorator

# Usage
logger = FileOperationLogger()

@logger.with_logging("json_save")
def save_config(filepath: str, config: dict):
    safe_json_dump(config, filepath)
```

### Performance Monitoring

```python
import time
from functools import wraps

def monitor_performance(func):
    """Monitor file operation performance."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        
        try:
            result = func(*args, **kwargs)
            duration = time.time() - start_time
            
            # Log performance metrics
            logger.info(f"{func.__name__} completed in {duration:.3f}s")
            
            # Send to monitoring system
            if duration > 1.0:  # Alert on slow operations
                send_alert(f"Slow file operation: {func.__name__} "
                          f"took {duration:.3f}s")
            
            return result
            
        except Exception as e:
            duration = time.time() - start_time
            logger.error(f"{func.__name__} failed after {duration:.3f}s: {e}")
            raise
    
    return wrapper

@monitor_performance
def process_large_file(filepath: str):
    data = safe_json_load(filepath)
    # Process data...
    return processed_data
```

---

## Platform-Specific Considerations

### Windows File Locking

```python
import sys
import time

def windows_safe_delete(filepath: str, max_attempts: int = 5):
    """Delete file with Windows file locking handling."""
    if sys.platform != 'win32':
        safe_delete(filepath)
        return
    
    for attempt in range(max_attempts):
        try:
            safe_delete(filepath)
            return
        except FileOperationError as e:
            if "being used by another process" in str(e) and \
               attempt < max_attempts - 1:
                time.sleep(0.5)
                continue
            raise
```

### Cross-Platform Paths

```python
from pathlib import Path

def get_user_data_dir(app_name: str) -> Path:
    """Get platform-specific user data directory."""
    if sys.platform == 'win32':
        base = Path(os.environ['APPDATA'])
    elif sys.platform == 'darwin':
        base = Path.home() / 'Library' / 'Application Support'
    else:  # Linux and others
        base = Path.home() / '.local' / 'share'
    
    return ensure_directory(base / app_name)
```

### File System Limitations

```python
def sanitize_filename(filename: str, max_length: int = 255) -> str:
    """Sanitize filename for cross-platform compatibility."""
    # Remove invalid characters
    invalid_chars = '<>:"|?*' if sys.platform == 'win32' else '/'
    for char in invalid_chars:
        filename = filename.replace(char, '_')
    
    # Handle reserved names on Windows
    if sys.platform == 'win32':
        reserved = ['CON', 'PRN', 'AUX', 'NUL'] + \
                  [f'COM{i}' for i in range(1, 10)] + \
                  [f'LPT{i}' for i in range(1, 10)]
        name_part = filename.split('.')[0].upper()
        if name_part in reserved:
            filename = f"_{filename}"
    
    # Limit length
    if len(filename) > max_length:
        name, ext = os.path.splitext(filename)
        max_name_length = max_length - len(ext)
        filename = name[:max_name_length] + ext
    
    return filename
```

---

## Common Pitfalls

### 1. Not Handling Unicode Properly

```python
# ❌ BAD: Default encoding might not handle Unicode
with open('data.txt', 'w') as f:
    f.write('Hello 世界')

# ✅ GOOD: Explicit UTF-8 encoding
safe_file_write('Hello 世界', 'data.txt', encoding='utf-8')
```

### 2. Forgetting to Create Parent Directories

```python
# ❌ BAD: Fails if directory doesn't exist
safe_json_dump(data, 'output/results/data.json')

# ✅ GOOD: Ensure directory exists
output_file = Path('output/results/data.json')
ensure_directory(output_file.parent)
safe_json_dump(data, output_file)
```

### 3. Not Validating User Input

```python
# ❌ BAD: Direct use of user input
def save_user_file(filename: str, content: str):
    safe_file_write(content, f"uploads/{filename}")

# ✅ GOOD: Validate and sanitize
def save_user_file(filename: str, content: str):
    # Sanitize filename
    clean_name = sanitize_filename(filename)
    
    # Ensure within uploads directory
    upload_dir = Path('uploads').resolve()
    file_path = (upload_dir / clean_name).resolve()
    
    if not str(file_path).startswith(str(upload_dir)):
        raise ValueError("Invalid filename")
    
    safe_file_write(content, file_path)
```

### 4. Inefficient JSON Updates

```python
# ❌ BAD: Read, modify, write entire file for small change
def add_user(username: str):
    data = safe_json_load('users.json')
    data['users'].append(username)
    safe_json_dump(data, 'users.json')

# ✅ GOOD: Use a database or more efficient storage for frequent updates
# Or batch updates when possible
class UserManager:
    def __init__(self):
        self.pending_additions = []
    
    def add_user(self, username: str):
        self.pending_additions.append(username)
        
        # Batch write every 100 users or on flush
        if len(self.pending_additions) >= 100:
            self.flush()
    
    def flush(self):
        if not self.pending_additions:
            return
        
        data = safe_json_load('users.json')
        data['users'].extend(self.pending_additions)
        safe_json_dump(data, 'users.json')
        self.pending_additions.clear()
```

---

## Design Patterns

### Repository Pattern

```python
from abc import ABC, abstractmethod
from typing import Optional, List

class FileRepository(ABC):
    """Abstract base for file-based repositories."""
    
    @abstractmethod
    def save(self, entity_id: str, data: dict) -> None:
        pass
    
    @abstractmethod
    def load(self, entity_id: str) -> Optional[dict]:
        pass
    
    @abstractmethod
    def delete(self, entity_id: str) -> None:
        pass
    
    @abstractmethod
    def list_all(self) -> List[str]:
        pass

class JsonFileRepository(FileRepository):
    """JSON file-based repository implementation."""
    
    def __init__(self, base_dir: str):
        self.base_dir = ensure_directory(base_dir)
    
    def save(self, entity_id: str, data: dict) -> None:
        filepath = self.base_dir / f"{entity_id}.json"
        safe_json_dump(data, filepath)
    
    def load(self, entity_id: str) -> Optional[dict]:
        filepath = self.base_dir / f"{entity_id}.json"
        try:
            return safe_json_load(filepath)
        except FileReadError:
            return None
    
    def delete(self, entity_id: str) -> None:
        filepath = self.base_dir / f"{entity_id}.json"
        safe_delete(filepath)
    
    def list_all(self) -> List[str]:
        return [
            f.stem for f in self.base_dir.glob("*.json")
        ]
```

### Unit of Work Pattern

```python
class FileUnitOfWork:
    """Track changes and commit atomically."""
    
    def __init__(self):
        self.new_files = {}
        self.updated_files = {}
        self.deleted_files = set()
        self._original_state = {}
    
    def add_new(self, filepath: str, content: Any):
        """Register new file to create."""
        self.new_files[filepath] = content
    
    def update(self, filepath: str, content: Any):
        """Register file update."""
        if filepath not in self._original_state:
            # Backup original
            try:
                self._original_state[filepath] = safe_json_load(filepath)
            except FileReadError:
                pass
        
        self.updated_files[filepath] = content
    
    def delete(self, filepath: str):
        """Register file deletion."""
        self.deleted_files.add(filepath)
    
    def commit(self):
        """Apply all changes atomically."""
        completed = []
        
        try:
            # Create new files
            for filepath, content in self.new_files.items():
                safe_json_dump(content, filepath)
                completed.append(('new', filepath))
            
            # Update existing files
            for filepath, content in self.updated_files.items():
                safe_json_dump(content, filepath)
                completed.append(('update', filepath))
            
            # Delete files
            for filepath in self.deleted_files:
                safe_delete(filepath)
                completed.append(('delete', filepath))
            
            # Clear tracking
            self.new_files.clear()
            self.updated_files.clear()
            self.deleted_files.clear()
            self._original_state.clear()
            
        except Exception as e:
            # Rollback on failure
            self._rollback(completed)
            raise
    
    def _rollback(self, completed: List[tuple]):
        """Rollback completed operations."""
        for operation, filepath in reversed(completed):
            try:
                if operation == 'new':
                    safe_delete(filepath)
                elif operation == 'update':
                    if filepath in self._original_state:
                        safe_json_dump(
                            self._original_state[filepath],
                            filepath
                        )
                elif operation == 'delete':
                    # Can't easily restore deleted files
                    logger.error(f"Cannot restore deleted file: {filepath}")
            except Exception as e:
                logger.error(f"Rollback failed for {filepath}: {e}")
```

---

## Migration Guide

### Migrating from Standard Library

```python
# Before: Using standard library
import json
import os

def save_data(data, filename):
    # Create directory
    os.makedirs(os.path.dirname(filename), exist_ok=True)
    
    # Write to temp file
    temp_file = filename + '.tmp'
    with open(temp_file, 'w') as f:
        json.dump(data, f)
    
    # Rename
    os.rename(temp_file, filename)

# After: Using ALT-file-utils
from alt_file_utils import safe_json_dump

def save_data(data, filename):
    safe_json_dump(data, filename)
```

### Migrating Error Handling

```python
# Before: Generic exception handling
try:
    with open('config.json') as f:
        config = json.load(f)
except (IOError, json.JSONDecodeError):
    config = {}

# After: Specific exception handling
from alt_file_utils import safe_json_load, FileReadError, FileParseError

try:
    config = safe_json_load('config.json')
except FileReadError:
    config = create_default_config()
except FileParseError as e:
    logger.error(f"Config corrupted: {e}")
    config = create_default_config()
```

### Gradual Migration Strategy

```python
class MigrationHelper:
    """Helper for gradual migration to ALT-file-utils."""
    
    def __init__(self, use_atomic: bool = False):
        self.use_atomic = use_atomic
    
    def save_json(self, data: dict, filepath: str):
        """Save JSON with optional atomic write."""
        if self.use_atomic:
            # New way
            safe_json_dump(data, filepath)
        else:
            # Old way (for compatibility)
            with open(filepath, 'w') as f:
                json.dump(data, f)
    
    def load_json(self, filepath: str) -> dict:
        """Load JSON with consistent error handling."""
        try:
            if self.use_atomic:
                return safe_json_load(filepath)
            else:
                with open(filepath) as f:
                    return json.load(f)
        except (IOError, OSError, json.JSONDecodeError) as e:
            # Convert to ALT-file-utils exceptions
            if isinstance(e, (IOError, OSError)):
                raise FileReadError(str(e))
            else:
                raise FileParseError(str(e))

# Usage during migration
helper = MigrationHelper(use_atomic=True)  # Enable gradually
data = helper.load_json('data.json')
helper.save_json(data, 'output.json')
```

---

## Summary

Key takeaways for using ALT-file-utils effectively:

1. **Always use atomic operations** for critical data
2. **Handle specific exceptions** rather than catching all
3. **Validate data** before writing to prevent corruption
4. **Use context managers** for automatic resource cleanup
5. **Consider platform differences** in your implementation
6. **Test thoroughly** with both success and failure cases
7. **Monitor performance** of file operations in production
8. **Follow security best practices** when handling user input

Remember: File I/O is often a source of bugs and data corruption. ALT-file-utils provides the tools to handle files safely, but it's up to you to use them correctly. When in doubt, err on the side of safety and data integrity.
