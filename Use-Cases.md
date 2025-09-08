# Use Cases

This page demonstrates real-world scenarios where ALT-file-utils provides robust solutions.

## Table of Contents

1. [Configuration Management](#configuration-management)
2. [Data Pipeline Processing](#data-pipeline-processing)
3. [Log File Management](#log-file-management)
4. [Backup and Recovery](#backup-and-recovery)
5. [Database Export/Import](#database-exportimport)
6. [Web Scraping and Caching](#web-scraping-and-caching)
7. [Multi-Process File Handling](#multi-process-file-handling)
8. [CI/CD Integration](#cicd-integration)
9. [Scientific Data Processing](#scientific-data-processing)
10. [Application State Management](#application-state-management)

---

## Configuration Management

### Multi-Environment Configuration

**Problem**: Managing configuration files across development, staging, and production environments with safe updates and validation.

```python
from alt_file_utils import (
    safe_json_load, safe_json_dump, safe_yaml_load,
    ensure_directory, atomic_write, FileReadError
)
import os
from typing import Dict, Any

class EnvironmentConfig:
    """Manage multi-environment configuration with validation and safe updates."""
    
    def __init__(self, base_dir: str = "config"):
        self.base_dir = ensure_directory(base_dir)
        self.environments = ["development", "staging", "production"]
        self._cache = {}
    
    def get_config(self, env: str = None) -> Dict[str, Any]:
        """Get configuration for specified environment."""
        if env is None:
            env = os.getenv("APP_ENV", "development")
        
        if env not in self.environments:
            raise ValueError(f"Unknown environment: {env}")
        
        # Check cache
        if env in self._cache:
            return self._cache[env]
        
        # Load base config
        base_config = self._load_base_config()
        
        # Load environment-specific config
        env_config = self._load_env_config(env)
        
        # Merge configs (env overrides base)
        merged_config = {**base_config, **env_config}
        
        # Validate configuration
        self._validate_config(merged_config, env)
        
        # Cache result
        self._cache[env] = merged_config
        return merged_config
    
    def _load_base_config(self) -> Dict[str, Any]:
        """Load base configuration."""
        base_file = self.base_dir / "base.json"
        try:
            return safe_json_load(base_file)
        except FileReadError:
            # Create default base config
            default_base = {
                "app_name": "MyApplication",
                "version": "1.0.0",
                "features": {
                    "logging": True,
                    "metrics": True
                }
            }
            safe_json_dump(default_base, base_file)
            return default_base
    
    def _load_env_config(self, env: str) -> Dict[str, Any]:
        """Load environment-specific configuration."""
        env_file = self.base_dir / f"{env}.json"
        try:
            return safe_json_load(env_file)
        except FileReadError:
            # Return empty config for env-specific
            return {}
    
    def _validate_config(self, config: Dict[str, Any], env: str):
        """Validate configuration completeness."""
        required_keys = ["app_name", "version"]
        
        if env == "production":
            required_keys.extend(["database_url", "secret_key"])
        
        missing = [key for key in required_keys if key not in config]
        if missing:
            raise ValueError(f"Missing required config keys for {env}: {missing}")
    
    def update_config(self, env: str, updates: Dict[str, Any]):
        """Safely update environment configuration."""
        current = self.get_config(env)
        
        # Create backup before update
        backup_file = self.base_dir / f"{env}.backup.json"
        safe_json_dump(current, backup_file)
        
        try:
            # Merge updates
            updated = {**current, **updates}
            
            # Validate before saving
            self._validate_config(updated, env)
            
            # Save atomically
            env_file = self.base_dir / f"{env}.json"
            safe_json_dump(updated, env_file, indent=2)
            
            # Clear cache
            self._cache.pop(env, None)
            
        except Exception as e:
            # Restore from backup on failure
            safe_copy(backup_file, self.base_dir / f"{env}.json")
            raise
        finally:
            # Clean up backup
            safe_delete(backup_file)
```

---

## Data Pipeline Processing

### ETL Pipeline with Error Recovery

**Problem**: Processing large datasets with multiple transformation steps, handling failures gracefully.

```python
from alt_file_utils import (
    safe_json_load, safe_json_dump, temporary_directory,
    ensure_directory, safe_copy, FileReadError
)
from pathlib import Path
from typing import List, Dict, Any
import logging

logger = logging.getLogger(__name__)

class DataPipeline:
    """Robust ETL pipeline with checkpointing and error recovery."""
    
    def __init__(self, work_dir: str = "pipeline"):
        self.work_dir = ensure_directory(work_dir)
        self.stages_dir = ensure_directory(self.work_dir / "stages")
        self.checkpoint_dir = ensure_directory(self.work_dir / "checkpoints")
    
    def process(self, input_file: str, stages: List[callable]):
        """Process data through multiple stages with checkpointing."""
        input_path = Path(input_file)
        pipeline_id = input_path.stem
        
        # Check for existing checkpoint
        last_stage = self._find_last_checkpoint(pipeline_id)
        start_stage = last_stage + 1 if last_stage >= 0 else 0
        
        # Load initial data or from checkpoint
        if start_stage == 0:
            current_data = safe_json_load(input_file)
        else:
            checkpoint_file = self.checkpoint_dir / f"{pipeline_id}_stage_{last_stage}.json"
            current_data = safe_json_load(checkpoint_file)
            logger.info(f"Resuming from stage {start_stage}")
        
        # Process through stages
        for i, stage_func in enumerate(stages[start_stage:], start=start_stage):
            stage_name = stage_func.__name__
            logger.info(f"Processing stage {i}: {stage_name}")
            
            try:
                # Process with temporary output
                with temporary_directory(prefix=f"stage_{i}_") as temp_dir:
                    temp_output = temp_dir / "output.json"
                    
                    # Run transformation
                    result = stage_func(current_data)
                    
                    # Validate result
                    if not isinstance(result, (dict, list)):
                        raise ValueError(f"Stage {stage_name} must return dict or list")
                    
                    # Save stage output
                    safe_json_dump(result, temp_output)
                    
                    # Create checkpoint
                    checkpoint_file = self.checkpoint_dir / f"{pipeline_id}_stage_{i}.json"
                    safe_copy(temp_output, checkpoint_file)
                    
                    # Update current data
                    current_data = result
                    
            except Exception as e:
                logger.error(f"Stage {i} ({stage_name}) failed: {e}")
                self._save_error_report(pipeline_id, i, stage_name, str(e))
                raise
        
        # Save final output
        output_file = self.work_dir / f"{pipeline_id}_final.json"
        safe_json_dump(current_data, output_file)
        
        # Clean up checkpoints on success
        self._cleanup_checkpoints(pipeline_id)
        
        return output_file
    
    def _find_last_checkpoint(self, pipeline_id: str) -> int:
        """Find the last successful checkpoint."""
        checkpoints = list(self.checkpoint_dir.glob(f"{pipeline_id}_stage_*.json"))
        if not checkpoints:
            return -1
        
        # Extract stage numbers
        stages = []
        for cp in checkpoints:
            try:
                stage_num = int(cp.stem.split("_")[-1])
                stages.append(stage_num)
            except ValueError:
                continue
        
        return max(stages) if stages else -1
    
    def _save_error_report(self, pipeline_id: str, stage: int, 
                          stage_name: str, error: str):
        """Save error details for debugging."""
        error_file = self.work_dir / f"{pipeline_id}_error.json"
        error_data = {
            "pipeline_id": pipeline_id,
            "failed_stage": stage,
            "stage_name": stage_name,
            "error": error,
            "timestamp": datetime.now().isoformat()
        }
        safe_json_dump(error_data, error_file)
    
    def _cleanup_checkpoints(self, pipeline_id: str):
        """Remove checkpoints after successful completion."""
        for checkpoint in self.checkpoint_dir.glob(f"{pipeline_id}_stage_*.json"):
            safe_delete(checkpoint)
```

---

## Log File Management

### Rotating Log Handler

**Problem**: Managing application logs with rotation, compression, and archival.

```python
from alt_file_utils import (
    atomic_write, safe_copy, safe_delete, 
    get_file_size, ensure_directory
)
import gzip
import time
from datetime import datetime
from pathlib import Path

class RotatingFileLogger:
    """Thread-safe rotating file logger with compression."""
    
    def __init__(self, log_file: str, max_size: int = 10*1024*1024, 
                 max_files: int = 5, compress: bool = True):
        self.log_file = Path(log_file)
        self.max_size = max_size
        self.max_files = max_files
        self.compress = compress
        ensure_directory(self.log_file.parent)
    
    def write(self, message: str):
        """Write message to log with automatic rotation."""
        # Add timestamp
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log_entry = f"[{timestamp}] {message}\n"
        
        # Check if rotation needed
        if self.log_file.exists() and get_file_size(self.log_file) >= self.max_size:
            self._rotate()
        
        # Append to log file atomically
        self._append_atomic(log_entry)
    
    def _append_atomic(self, content: str):
        """Append to file atomically to prevent corruption."""
        # Read existing content if file exists
        existing = ""
        if self.log_file.exists():
            with open(self.log_file, 'r') as f:
                existing = f.read()
        
        # Write atomically
        with atomic_write(self.log_file) as f:
            f.write(existing)
            f.write(content)
    
    def _rotate(self):
        """Rotate log files with optional compression."""
        # Shift existing rotated files
        for i in range(self.max_files - 1, 0, -1):
            old_name = self._get_archive_name(i)
            new_name = self._get_archive_name(i + 1)
            
            if old_name.exists():
                if i == self.max_files - 1:
                    # Delete oldest
                    safe_delete(old_name)
                else:
                    # Rename
                    safe_copy(old_name, new_name)
                    safe_delete(old_name)
        
        # Rotate current file
        archive_name = self._get_archive_name(1)
        
        if self.compress:
            # Compress current log
            self._compress_file(self.log_file, archive_name)
            safe_delete(self.log_file)
        else:
            # Just rename
            safe_copy(self.log_file, archive_name)
            safe_delete(self.log_file)
    
    def _get_archive_name(self, index: int) -> Path:
        """Get archive file name for given index."""
        if self.compress:
            return self.log_file.parent / f"{self.log_file.name}.{index}.gz"
        else:
            return self.log_file.parent / f"{self.log_file.name}.{index}"
    
    def _compress_file(self, source: Path, dest: Path):
        """Compress file using gzip."""
        with open(source, 'rb') as f_in:
            with atomic_write(dest, mode='wb') as f_out:
                with gzip.GzipFile(fileobj=f_out, mode='wb') as gz:
                    gz.write(f_in.read())
```

---

## Backup and Recovery

### Incremental Backup System

**Problem**: Creating reliable backups with versioning and easy recovery.

```python
from alt_file_utils import (
    safe_json_load, safe_json_dump, safe_copy,
    ensure_directory, get_file_size, atomic_write
)
import hashlib
from datetime import datetime
from pathlib import Path
from typing import Dict, List

class BackupManager:
    """Incremental backup system with deduplication."""
    
    def __init__(self, backup_dir: str = "backups"):
        self.backup_dir = ensure_directory(backup_dir)
        self.manifest_file = self.backup_dir / "manifest.json"
        self.manifest = self._load_manifest()
    
    def backup(self, source_path: str, backup_name: str = None):
        """Create incremental backup of file or directory."""
        source = Path(source_path)
        if backup_name is None:
            backup_name = source.name
        
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        
        if source.is_file():
            self._backup_file(source, backup_name, timestamp)
        elif source.is_dir():
            self._backup_directory(source, backup_name, timestamp)
        else:
            raise ValueError(f"Source not found: {source}")
        
        # Save updated manifest
        self._save_manifest()
    
    def _backup_file(self, source: Path, name: str, timestamp: str):
        """Backup single file with deduplication."""
        # Calculate file hash
        file_hash = self._calculate_hash(source)
        
        # Check if content already backed up
        existing = self._find_by_hash(file_hash)
        
        if existing:
            # Just add reference to existing backup
            self._add_manifest_entry(name, timestamp, existing['stored_as'], 
                                   file_hash, get_file_size(source))
        else:
            # Store new file
            stored_name = f"{timestamp}_{file_hash[:8]}_{source.name}"
            stored_path = self.backup_dir / "files" / stored_name
            ensure_directory(stored_path.parent)
            
            safe_copy(source, stored_path)
            
            self._add_manifest_entry(name, timestamp, str(stored_path.relative_to(self.backup_dir)),
                                   file_hash, get_file_size(source))
    
    def _backup_directory(self, source: Path, name: str, timestamp: str):
        """Backup directory recursively."""
        for file_path in source.rglob("*"):
            if file_path.is_file():
                relative_path = file_path.relative_to(source.parent)
                backup_name = f"{name}/{relative_path}"
                self._backup_file(file_path, backup_name, timestamp)
    
    def restore(self, backup_name: str, restore_path: str, 
                timestamp: str = None) -> List[Path]:
        """Restore backup to specified location."""
        restore_dir = ensure_directory(restore_path)
        restored_files = []
        
        # Find matching backups
        entries = self._find_backups(backup_name, timestamp)
        
        if not entries:
            raise ValueError(f"No backup found for {backup_name}")
        
        for entry in entries:
            # Determine restore path
            if "/" in entry['name']:
                # Preserve directory structure
                relative_path = Path(entry['name']).relative_to(
                    Path(entry['name']).parts[0]
                )
                target = restore_dir / relative_path
            else:
                target = restore_dir / Path(entry['name']).name
            
            # Restore file
            ensure_directory(target.parent)
            source = self.backup_dir / entry['stored_as']
            safe_copy(source, target)
            restored_files.append(target)
            
            print(f"Restored: {entry['name']} -> {target}")
        
        return restored_files
    
    def list_backups(self, name_filter: str = None) -> List[Dict]:
        """List available backups."""
        backups = []
        
        for entry in self.manifest.get('backups', []):
            if name_filter and name_filter not in entry['name']:
                continue
            
            backups.append({
                'name': entry['name'],
                'timestamp': entry['timestamp'],
                'size': entry['size'],
                'date': datetime.strptime(entry['timestamp'], "%Y%m%d_%H%M%S")
            })
        
        # Sort by date descending
        backups.sort(key=lambda x: x['date'], reverse=True)
        return backups
    
    def _calculate_hash(self, file_path: Path) -> str:
        """Calculate SHA256 hash of file."""
        hasher = hashlib.sha256()
        with open(file_path, 'rb') as f:
            for chunk in iter(lambda: f.read(8192), b''):
                hasher.update(chunk)
        return hasher.hexdigest()
    
    def _load_manifest(self) -> Dict:
        """Load backup manifest."""
        try:
            return safe_json_load(self.manifest_file)
        except FileReadError:
            return {'version': '1.0', 'backups': []}
    
    def _save_manifest(self):
        """Save backup manifest."""
        safe_json_dump(self.manifest, self.manifest_file, indent=2)
    
    def _add_manifest_entry(self, name: str, timestamp: str, 
                           stored_as: str, file_hash: str, size: int):
        """Add entry to manifest."""
        self.manifest['backups'].append({
            'name': name,
            'timestamp': timestamp,
            'stored_as': stored_as,
            'hash': file_hash,
            'size': size
        })
    
    def _find_by_hash(self, file_hash: str) -> Dict:
        """Find existing backup by hash."""
        for entry in self.manifest.get('backups', []):
            if entry.get('hash') == file_hash:
                return entry
        return None
    
    def _find_backups(self, name: str, timestamp: str = None) -> List[Dict]:
        """Find backups matching criteria."""
        matches = []
        
        for entry in self.manifest.get('backups', []):
            if entry['name'] == name or entry['name'].startswith(f"{name}/"):
                if timestamp is None or entry['timestamp'] == timestamp:
                    matches.append(entry)
        
        return matches
```

---

## Database Export/Import

### Safe Database Dump Handler

**Problem**: Exporting and importing database data with validation and error recovery.

```python
from alt_file_utils import (
    safe_json_dump, safe_json_load, atomic_write,
    temporary_directory, ensure_directory
)
import sqlite3
from typing import Dict, List, Any
from datetime import datetime

class DatabaseExporter:
    """Safe database export/import with schema validation."""
    
    def __init__(self, db_path: str):
        self.db_path = db_path
    
    def export_to_json(self, output_file: str, tables: List[str] = None):
        """Export database tables to JSON with metadata."""
        with temporary_directory() as temp_dir:
            # Export schema first
            schema = self._export_schema()
            schema_file = temp_dir / "schema.json"
            safe_json_dump(schema, schema_file)
            
            # Export data
            export_data = {
                'export_date': datetime.now().isoformat(),
                'source_database': self.db_path,
                'schema_version': schema['version'],
                'tables': {}
            }
            
            conn = sqlite3.connect(self.db_path)
            conn.row_factory = sqlite3.Row
            
            try:
                # Get table list
                if tables is None:
                    cursor = conn.execute(
                        "SELECT name FROM sqlite_master WHERE type='table'"
                    )
                    tables = [row['name'] for row in cursor.fetchall()]
                
                # Export each table
                for table in tables:
                    print(f"Exporting table: {table}")
                    
                    # Get table data
                    cursor = conn.execute(f"SELECT * FROM {table}")
                    rows = [dict(row) for row in cursor.fetchall()]
                    
                    # Get row count for validation
                    count_cursor = conn.execute(f"SELECT COUNT(*) as cnt FROM {table}")
                    expected_count = count_cursor.fetchone()['cnt']
                    
                    if len(rows) != expected_count:
                        raise ValueError(f"Row count mismatch for {table}")
                    
                    export_data['tables'][table] = {
                        'schema': schema['tables'].get(table, {}),
                        'row_count': len(rows),
                        'data': rows
                    }
                
                # Write atomically
                safe_json_dump(export_data, output_file, indent=2)
                print(f"Export complete: {output_file}")
                
            finally:
                conn.close()
    
    def import_from_json(self, import_file: str, validate_schema: bool = True):
        """Import database from JSON with validation."""
        # Load import data
        import_data = safe_json_load(import_file)
        
        # Validate schema if requested
        if validate_schema:
            current_schema = self._export_schema()
            import_schema_version = import_data.get('schema_version', '0.0')
            
            if current_schema['version'] != import_schema_version:
                raise ValueError(
                    f"Schema version mismatch: "
                    f"current={current_schema['version']}, "
                    f"import={import_schema_version}"
                )
        
        # Create backup before import
        backup_file = f"{self.db_path}.backup_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        safe_copy(self.db_path, backup_file)
        
        conn = sqlite3.connect(self.db_path)
        
        try:
            # Import each table
            for table_name, table_data in import_data['tables'].items():
                print(f"Importing table: {table_name}")
                
                # Clear existing data
                conn.execute(f"DELETE FROM {table_name}")
                
                # Import rows
                rows = table_data['data']
                if rows:
                    # Get column names from first row
                    columns = list(rows[0].keys())
                    placeholders = ','.join(['?' for _ in columns])
                    
                    query = f"INSERT INTO {table_name} ({','.join(columns)}) VALUES ({placeholders})"
                    
                    for row in rows:
                        values = [row[col] for col in columns]
                        conn.execute(query, values)
                
                # Verify row count
                cursor = conn.execute(f"SELECT COUNT(*) as cnt FROM {table_name}")
                actual_count = cursor.fetchone()['cnt']
                expected_count = table_data['row_count']
                
                if actual_count != expected_count:
                    raise ValueError(
                        f"Import verification failed for {table_name}: "
                        f"expected {expected_count} rows, got {actual_count}"
                    )
            
            conn.commit()
            print("Import complete and verified")
            
            # Remove backup on success
            safe_delete(backup_file)
            
        except Exception as e:
            # Restore from backup on failure
            conn.close()
            safe_copy(backup_file, self.db_path, overwrite=True)
            print(f"Import failed, restored from backup: {e}")
            raise
        finally:
            if conn:
                conn.close()
    
    def _export_schema(self) -> Dict:
        """Export database schema information."""
        schema = {
            'version': '1.0',
            'tables': {}
        }
        
        conn = sqlite3.connect(self.db_path)
        
        try:
            # Get all tables
            cursor = conn.execute(
                "SELECT name, sql FROM sqlite_master WHERE type='table'"
            )
            
            for row in cursor.fetchall():
                table_name = row['name']
                
                # Get column info
                col_cursor = conn.execute(f"PRAGMA table_info({table_name})")
                columns = []
                
                for col in col_cursor.fetchall():
                    columns.append({
                        'name': col['name'],
                        'type': col['type'],
                        'nullable': not col['notnull'],
                        'default': col['dflt_value'],
                        'primary_key': bool(col['pk'])
                    })
                
                schema['tables'][table_name] = {
                    'create_sql': row['sql'],
                    'columns': columns
                }
            
        finally:
            conn.close()
        
        return schema
```

---

## Web Scraping and Caching

### Persistent Web Cache

**Problem**: Caching web scraping results with expiration and error handling.

```python
from alt_file_utils import (
    safe_json_load, safe_json_dump, safe_delete,
    ensure_directory, FileReadError
)
import requests
import hashlib
from datetime import datetime, timedelta
from pathlib import Path
from typing import Optional, Dict, Any

class WebCache:
    """Persistent cache for web scraping with expiration."""
    
    def __init__(self, cache_dir: str = "web_cache", 
                 default_ttl: int = 3600):
        self.cache_dir = ensure_directory(cache_dir)
        self.default_ttl = default_ttl  # seconds
        self.index_file = self.cache_dir / "index.json"
        self.index = self._load_index()
    
    def get(self, url: str, ttl: int = None) -> Optional[str]:
        """Get cached content if available and not expired."""
        cache_key = self._url_to_key(url)
        
        if cache_key not in self.index:
            return None
        
        entry = self.index[cache_key]
        
        # Check expiration
        expires_at = datetime.fromisoformat(entry['expires_at'])
        if datetime.now() > expires_at:
            # Expired, remove from cache
            self._remove_from_cache(cache_key)
            return None
        
        # Load cached content
        cache_file = self.cache_dir / entry['filename']
        try:
            data = safe_json_load(cache_file)
            return data['content']
        except FileReadError:
            # Cache file missing, clean up index
            self._remove_from_cache(cache_key)
            return None
    
    def set(self, url: str, content: str, ttl: int = None,
            headers: Dict[str, str] = None):
        """Cache web content with expiration."""
        if ttl is None:
            ttl = self.default_ttl
        
        cache_key = self._url_to_key(url)
        filename = f"{cache_key}.json"
        cache_file = self.cache_dir / filename
        
        # Prepare cache data
        cache_data = {
            'url': url,
            'content': content,
            'headers': headers or {},
            'cached_at': datetime.now().isoformat(),
            'ttl': ttl
        }
        
        # Save cache file
        safe_json_dump(cache_data, cache_file)
        
        # Update index
        self.index[cache_key] = {
            'url': url,
            'filename': filename,
            'cached_at': cache_data['cached_at'],
            'expires_at': (datetime.now() + timedelta(seconds=ttl)).isoformat()
        }
        self._save_index()
    
    def fetch(self, url: str, ttl: int = None, 
              force_refresh: bool = False, **kwargs) -> str:
        """Fetch URL with caching."""
        # Check cache first
        if not force_refresh:
            cached = self.get(url, ttl)
            if cached is not None:
                return cached
        
        # Fetch fresh content
        response = requests.get(url, **kwargs)
        response.raise_for_status()
        
        # Cache the response
        self.set(url, response.text, ttl, dict(response.headers))
        
        return response.text
    
    def clear_expired(self):
        """Remove expired entries from cache."""
        now = datetime.now()
        expired_keys = []
        
        for cache_key, entry in self.index.items():
            expires_at = datetime.fromisoformat(entry['expires_at'])
            if now > expires_at:
                expired_keys.append(cache_key)
        
        for key in expired_keys:
            self._remove_from_cache(key)
        
        return len(expired_keys)
    
    def clear_all(self):
        """Clear entire cache."""
        # Remove all cache files
        for cache_file in self.cache_dir.glob("*.json"):
            if cache_file.name != "index.json":
                safe_delete(cache_file)
        
        # Clear index
        self.index = {}
        self._save_index()
    
    def get_stats(self) -> Dict[str, Any]:
        """Get cache statistics."""
        total_entries = len(self.index)
        
        # Count expired
        now = datetime.now()
        expired = sum(1 for entry in self.index.values()
                     if datetime.fromisoformat(entry['expires_at']) < now)
        
        # Calculate cache size
        total_size = sum(
            get_file_size(self.cache_dir / entry['filename'])
            for entry in self.index.values()
            if (self.cache_dir / entry['filename']).exists()
        )
        
        return {
            'total_entries': total_entries,
            'active_entries': total_entries - expired,
            'expired_entries': expired,
            'cache_size_bytes': total_size,
            'cache_size_mb': round(total_size / (1024 * 1024), 2)
        }
    
    def _url_to_key(self, url: str) -> str:
        """Convert URL to cache key."""
        return hashlib.md5(url.encode()).hexdigest()
    
    def _load_index(self) -> Dict:
        """Load cache index."""
        try:
            return safe_json_load(self.index_file)
        except FileReadError:
            return {}
    
    def _save_index(self):
        """Save cache index."""
        safe_json_dump(self.index, self.index_file, indent=2)
    
    def _remove_from_cache(self, cache_key: str):
        """Remove entry from cache."""
        if cache_key in self.index:
            # Remove file
            filename = self.index[cache_key]['filename']
            cache_file = self.cache_dir / filename
            safe_delete(cache_file)
            
            # Remove from index
            del self.index[cache_key]
            self._save_index()

# Example usage
cache = WebCache(default_ttl=3600)  # 1 hour default

# Fetch with caching
content = cache.fetch('https://api.example.com/data')

# Force refresh
fresh_content = cache.fetch('https://api.example.com/data', force_refresh=True)

# Custom TTL
weather_data = cache.fetch('https://api.weather.com/current', ttl=300)  # 5 minutes

# Clean up
removed = cache.clear_expired()
print(f"Removed {removed} expired entries")
```

---

## Multi-Process File Handling

### Process-Safe Counter

**Problem**: Maintaining counters or shared state across multiple processes.

```python
from alt_file_utils import (
    safe_json_load, safe_json_dump, atomic_write,
    FileReadError, retry_on_failure
)
import time
import os
from pathlib import Path
from typing import Dict, Any

class ProcessSafeCounter:
    """Thread and process-safe persistent counter."""
    
    def __init__(self, counter_file: str = "counter.json"):
        self.counter_file = Path(counter_file)
        self._ensure_counter_exists()
    
    def _ensure_counter_exists(self):
        """Initialize counter file if it doesn't exist."""
        try:
            safe_json_load(self.counter_file)
        except FileReadError:
            initial_data = {
                'value': 0,
                'last_updated': time.time(),
                'pid': os.getpid()
            }
            safe_json_dump(initial_data, self.counter_file)
    
    @retry_on_failure(max_attempts=5, delay=0.1)
    def increment(self, amount: int = 1) -> int:
        """Increment counter atomically."""
        # Read current value
        data = safe_json_load(self.counter_file)
        current_value = data['value']
        
        # Update
        new_value = current_value + amount
        data['value'] = new_value
        data['last_updated'] = time.time()
        data['pid'] = os.getpid()
        
        # Write atomically
        safe_json_dump(data, self.counter_file)
        
        return new_value
    
    @retry_on_failure(max_attempts=5, delay=0.1)
    def get(self) -> int:
        """Get current counter value."""
        data = safe_json_load(self.counter_file)
        return data['value']
    
    @retry_on_failure(max_attempts=5, delay=0.1)
    def reset(self) -> int:
        """Reset counter to zero."""
        old_value = self.get()
        
        data = {
            'value': 0,
            'last_updated': time.time(),
            'pid': os.getpid(),
            'last_reset': time.time(),
            'value_before_reset': old_value
        }
        safe_json_dump(data, self.counter_file)
        
        return old_value

class DistributedJobQueue:
    """Simple file-based job queue for multi-process coordination."""
    
    def __init__(self, queue_dir: str = "job_queue"):
        self.queue_dir = ensure_directory(queue_dir)
        self.pending_dir = ensure_directory(self.queue_dir / "pending")
        self.processing_dir = ensure_directory(self.queue_dir / "processing")
        self.completed_dir = ensure_directory(self.queue_dir / "completed")
        self.failed_dir = ensure_directory(self.queue_dir / "failed")
    
    def add_job(self, job_data: Dict[str, Any]) -> str:
        """Add job to queue."""
        job_id = f"{time.time()}_{os.getpid()}_{hash(str(job_data))}"
        job_file = self.pending_dir / f"{job_id}.json"
        
        job_info = {
            'id': job_id,
            'data': job_data,
            'created_at': time.time(),
            'status': 'pending'
        }
        
        safe_json_dump(job_info, job_file)
        return job_id
    
    @retry_on_failure(max_attempts=3, delay=0.1)
    def get_next_job(self) -> Optional[Dict[str, Any]]:
        """Get next job from queue (process-safe)."""
        # Find oldest pending job
        pending_files = sorted(self.pending_dir.glob("*.json"))
        
        for job_file in pending_files:
            try:
                # Try to claim the job by moving it
                processing_file = self.processing_dir / job_file.name
                
                # Atomic rename to claim
                job_file.rename(processing_file)
                
                # Load job data
                job_info = safe_json_load(processing_file)
                job_info['status'] = 'processing'
                job_info['started_at'] = time.time()
                job_info['worker_pid'] = os.getpid()
                
                # Update job file
                safe_json_dump(job_info, processing_file)
                
                return job_info
                
            except (FileNotFoundError, OSError):
                # Another process got it first
                continue
        
        return None
    
    def complete_job(self, job_id: str, result: Any = None):
        """Mark job as completed."""
        processing_file = self.processing_dir / f"{job_id}.json"
        completed_file = self.completed_dir / f"{job_id}.json"
        
        # Load job info
        job_info = safe_json_load(processing_file)
        
        # Update status
        job_info['status'] = 'completed'
        job_info['completed_at'] = time.time()
        job_info['result'] = result
        job_info['duration'] = time.time() - job_info['started_at']
        
        # Save to completed
        safe_json_dump(job_info, completed_file)
        
        # Remove from processing
        safe_delete(processing_file)
    
    def fail_job(self, job_id: str, error: str):
        """Mark job as failed."""
        processing_file = self.processing_dir / f"{job_id}.json"
        failed_file = self.failed_dir / f"{job_id}.json"
        
        # Load job info
        job_info = safe_json_load(processing_file)
        
        # Update status
        job_info['status'] = 'failed'
        job_info['failed_at'] = time.time()
        job_info['error'] = error
        job_info['duration'] = time.time() - job_info['started_at']
        
        # Save to failed
        safe_json_dump(job_info, failed_file)
        
        # Remove from processing
        safe_delete(processing_file)
```

---

## CI/CD Integration

### Build Artifact Manager

**Problem**: Managing build artifacts with versioning and cleanup policies.

```python
from alt_file_utils import (
    safe_json_dump, safe_json_load, safe_copy,
    safe_delete, ensure_directory, get_file_size,
    temporary_directory
)
import shutil
from datetime import datetime, timedelta
from pathlib import Path
from typing import Dict, List, Optional

class ArtifactManager:
    """Manage CI/CD build artifacts with retention policies."""
    
    def __init__(self, artifact_dir: str = "artifacts"):
        self.artifact_dir = ensure_directory(artifact_dir)
        self.metadata_file = self.artifact_dir / "metadata.json"
        self.metadata = self._load_metadata()
    
    def store_artifact(self, artifact_path: str, build_info: Dict[str, Any]) -> str:
        """Store build artifact with metadata."""
        artifact = Path(artifact_path)
        
        if not artifact.exists():
            raise FileNotFoundError(f"Artifact not found: {artifact}")
        
        # Generate artifact ID
        artifact_id = self._generate_artifact_id(build_info)
        
        # Create artifact directory
        artifact_dir = ensure_directory(
            self.artifact_dir / artifact_id
        )
        
        # Copy artifact
        if artifact.is_file():
            dest = artifact_dir / artifact.name
            safe_copy(artifact, dest)
            artifact_files = [artifact.name]
        else:
            # Copy directory
            dest = artifact_dir / artifact.name
            shutil.copytree(artifact, dest)
            artifact_files = [
                str(f.relative_to(artifact_dir))
                for f in artifact_dir.rglob("*") if f.is_file()
            ]
        
        # Store metadata
        metadata_entry = {
            'artifact_id': artifact_id,
            'build_info': build_info,
            'files': artifact_files,
            'size_bytes': self._calculate_size(artifact_dir),
            'stored_at': datetime.now().isoformat(),
            'accessed_at': datetime.now().isoformat()
        }
        
        self.metadata['artifacts'][artifact_id] = metadata_entry
        self._save_metadata()
        
        return artifact_id
    
    def get_artifact(self, artifact_id: str, 
                    extract_to: Optional[str] = None) -> Path:
        """Retrieve artifact by ID."""
        if artifact_id not in self.metadata['artifacts']:
            raise ValueError(f"Artifact not found: {artifact_id}")
        
        artifact_dir = self.artifact_dir / artifact_id
        
        if not artifact_dir.exists():
            # Remove from metadata if directory missing
            del self.metadata['artifacts'][artifact_id]
            self._save_metadata()
            raise FileNotFoundError(f"Artifact files missing: {artifact_id}")
        
        # Update access time
        self.metadata['artifacts'][artifact_id]['accessed_at'] = \
            datetime.now().isoformat()
        self._save_metadata()
        
        if extract_to:
            # Copy to requested location
            dest = ensure_directory(extract_to)
            shutil.copytree(artifact_dir, dest, dirs_exist_ok=True)
            return dest
        
        return artifact_dir
    
    def list_artifacts(self, build_filter: Optional[Dict] = None) -> List[Dict]:
        """List artifacts with optional filtering."""
        artifacts = []
        
        for artifact_id, metadata in self.metadata['artifacts'].items():
            # Apply filter if provided
            if build_filter:
                match = all(
                    metadata['build_info'].get(k) == v
                    for k, v in build_filter.items()
                )
                if not match:
                    continue
            
            artifacts.append({
                'artifact_id': artifact_id,
                'build_info': metadata['build_info'],
                'size_mb': round(metadata['size_bytes'] / (1024 * 1024), 2),
                'stored_at': metadata['stored_at'],
                'accessed_at': metadata['accessed_at']
            })
        
        # Sort by stored date
        artifacts.sort(
            key=lambda x: x['stored_at'],
            reverse=True
        )
        
        return artifacts
    
    def cleanup(self, retention_days: int = 30, 
                keep_last_n: int = 5) -> Dict[str, int]:
        """Clean up old artifacts based on retention policy."""
        now = datetime.now()
        cutoff_date = now - timedelta(days=retention_days)
        
        # Get artifacts sorted by date
        artifacts = sorted(
            self.metadata['artifacts'].items(),
            key=lambda x: x[1]['stored_at'],
            reverse=True
        )
        
        removed_count = 0
        kept_count = 0
        freed_bytes = 0
        
        for i, (artifact_id, metadata) in enumerate(artifacts):
            stored_date = datetime.fromisoformat(metadata['stored_at'])
            
            # Keep last N artifacts regardless of age
            if i < keep_last_n:
                kept_count += 1
                continue
            
            # Remove if older than retention period
            if stored_date < cutoff_date:
                artifact_dir = self.artifact_dir / artifact_id
                
                if artifact_dir.exists():
                    freed_bytes += metadata['size_bytes']
                    shutil.rmtree(artifact_dir)
                
                del self.metadata['artifacts'][artifact_id]
                removed_count += 1
            else:
                kept_count += 1
        
        self._save_metadata()
        
        return {
            'removed': removed_count,
            'kept': kept_count,
            'freed_mb': round(freed_bytes / (1024 * 1024), 2)
        }
    
    def _generate_artifact_id(self, build_info: Dict) -> str:
        """Generate unique artifact ID."""
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        
        # Use build number if available
        if 'build_number' in build_info:
            return f"build_{build_info['build_number']}_{timestamp}"
        
        # Use commit hash if available
        if 'commit' in build_info:
            commit_short = build_info['commit'][:8]
            return f"commit_{commit_short}_{timestamp}"
        
        # Fallback to timestamp only
        return f"artifact_{timestamp}"
    
    def _calculate_size(self, directory: Path) -> int:
        """Calculate total size of directory."""
        total = 0
        for file in directory.rglob("*"):
            if file.is_file():
                total += get_file_size(file)
        return total
    
    def _load_metadata(self) -> Dict:
        """Load artifact metadata."""
        try:
            return safe_json_load(self.metadata_file)
        except FileReadError:
            return {
                'version': '1.0',
                'artifacts': {}
            }
    
    def _save_metadata(self):
        """Save artifact metadata."""
        safe_json_dump(self.metadata, self.metadata_file, indent=2)
```

---

## Scientific Data Processing

### Experiment Data Handler

**Problem**: Managing scientific experiment data with reproducibility and data integrity.

```python
from alt_file_utils import (
    safe_json_dump, safe_json_load, atomic_write,
    ensure_directory, safe_copy, get_file_size
)
import hashlib
import numpy as np
from datetime import datetime
from pathlib import Path
from typing import Dict, List, Any, Optional

class ExperimentDataManager:
    """Manage scientific experiment data with full provenance."""
    
    def __init__(self, data_dir: str = "experiments"):
        self.data_dir = ensure_directory(data_dir)
        self.metadata_file = self.data_dir / "experiments.json"
        self.metadata = self._load_metadata()
    
    def create_experiment(self, name: str, parameters: Dict[str, Any],
                         description: str = "") -> str:
        """Create new experiment with parameters."""
        # Generate experiment ID
        exp_id = f"{name}_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        
        # Create experiment directory
        exp_dir = ensure_directory(self.data_dir / exp_id)
        
        # Save experiment info
        exp_info = {
            'id': exp_id,
            'name': name,
            'description': description,
            'parameters': parameters,
            'created_at': datetime.now().isoformat(),
            'data_files': [],
            'results': {},
            'status': 'created'
        }
        
        # Save experiment metadata
        safe_json_dump(exp_info, exp_dir / "experiment.json")
        
        # Update global metadata
        self.metadata['experiments'][exp_id] = {
            'name': name,
            'created_at': exp_info['created_at'],
            'status': 'created'
        }
        self._save_metadata()
        
        return exp_id
    
    def save_data(self, exp_id: str, data_name: str,
                  data: np.ndarray, metadata: Optional[Dict] = None):
        """Save numpy array data with metadata and checksums."""
        exp_dir = self._get_exp_dir(exp_id)
        data_file = exp_dir / f"{data_name}.npz"
        
        # Calculate checksum before saving
        data_hash = hashlib.sha256(data.tobytes()).hexdigest()
        
        # Save data with compression
        with atomic_write(data_file, mode='wb') as f:
            np.savez_compressed(
                f,
                data=data,
                metadata=metadata or {},
                checksum=data_hash
            )
        
        # Update experiment info
        exp_info = self._load_exp_info(exp_id)
        
        data_entry = {
            'name': data_name,
            'shape': list(data.shape),
            'dtype': str(data.dtype),
            'size_bytes': get_file_size(data_file),
            'checksum': data_hash,
            'saved_at': datetime.now().isoformat(),
            'metadata': metadata or {}
        }
        
        # Add or update data file entry
        exp_info['data_files'] = [
            d for d in exp_info['data_files'] 
            if d['name'] != data_name
        ]
        exp_info['data_files'].append(data_entry)
        
        self._save_exp_info(exp_id, exp_info)
    
    def load_data(self, exp_id: str, data_name: str,
                  verify_checksum: bool = True) -> tuple[np.ndarray, Dict]:
        """Load data with optional checksum verification."""
        exp_dir = self._get_exp_dir(exp_id)
        data_file = exp_dir / f"{data_name}.npz"
        
        if not data_file.exists():
            raise FileNotFoundError(f"Data file not found: {data_name}")
        
        # Load data
        with np.load(data_file, allow_pickle=True) as npz:
            data = npz['data']
            metadata = npz['metadata'].item() if 'metadata' in npz else {}
            stored_checksum = str(npz['checksum']) if 'checksum' in npz else None
        
        # Verify checksum if requested
        if verify_checksum and stored_checksum:
            calculated_checksum = hashlib.sha256(data.tobytes()).hexdigest()
            if calculated_checksum != stored_checksum:
                raise ValueError(
                    f"Checksum mismatch for {data_name}: "
                    f"data may be corrupted"
                )
        
        return data, metadata
    
    def save_results(self, exp_id: str, results: Dict[str, Any]):
        """Save experiment results."""
        exp_info = self._load_exp_info(exp_id)
        
        # Update results
        exp_info['results'].update(results)
        exp_info['updated_at'] = datetime.now().isoformat()
        exp_info['status'] = 'completed'
        
        self._save_exp_info(exp_id, exp_info)
        
        # Also save results separately for easy access
        exp_dir = self._get_exp_dir(exp_id)
        safe_json_dump(results, exp_dir / "results.json", indent=2)
    
    def create_checkpoint(self, exp_id: str, checkpoint_name: str):
        """Create a checkpoint of current experiment state."""
        exp_dir = self._get_exp_dir(exp_id)
        checkpoint_dir = ensure_directory(exp_dir / "checkpoints")
        
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        checkpoint_id = f"{checkpoint_name}_{timestamp}"
        
        # Copy current state
        checkpoint_path = checkpoint_dir / checkpoint_id
        ensure_directory(checkpoint_path)
        
        # Copy all data files
        for data_file in exp_dir.glob("*.npz"):
            safe_copy(data_file, checkpoint_path / data_file.name)
        
        # Copy experiment info
        safe_copy(
            exp_dir / "experiment.json",
            checkpoint_path / "experiment.json"
        )
        
        # Save checkpoint metadata
        checkpoint_info = {
            'checkpoint_id': checkpoint_id,
            'checkpoint_name': checkpoint_name,
            'created_at': datetime.now().isoformat(),
            'experiment_status': self._load_exp_info(exp_id)['status']
        }
        
        safe_json_dump(
            checkpoint_info,
            checkpoint_path / "checkpoint.json"
        )
        
        return checkpoint_id
    
    def restore_checkpoint(self, exp_id: str, checkpoint_id: str):
        """Restore experiment from checkpoint."""
        exp_dir = self._get_exp_dir(exp_id)
        checkpoint_path = exp_dir / "checkpoints" / checkpoint_id
        
        if not checkpoint_path.exists():
            raise ValueError(f"Checkpoint not found: {checkpoint_id}")
        
        # Backup current state
        self.create_checkpoint(exp_id, "auto_backup_before_restore")
        
        # Restore files
        for file_path in checkpoint_path.glob("*.npz"):
            safe_copy(file_path, exp_dir / file_path.name, overwrite=True)
        
        # Restore experiment info
        safe_copy(
            checkpoint_path / "experiment.json",
            exp_dir / "experiment.json",
            overwrite=True
        )
    
    def compare_experiments(self, exp_id1: str, exp_id2: str) -> Dict:
        """Compare parameters and results of two experiments."""
        exp1 = self._load_exp_info(exp_id1)
        exp2 = self._load_exp_info(exp_id2)
        
        comparison = {
            'experiment_1': {
                'id': exp_id1,
                'name': exp1['name'],
                'created_at': exp1['created_at']
            },
            'experiment_2': {
                'id': exp_id2,
                'name': exp2['name'],
                'created_at': exp2['created_at']
            },
            'parameter_diff': self._compare_dicts(
                exp1['parameters'],
                exp2['parameters']
            ),
            'results_diff': self._compare_dicts(
                exp1.get('results', {}),
                exp2.get('results', {})
            )
        }
        
        return comparison
    
    def _compare_dicts(self, dict1: Dict, dict2: Dict) -> Dict:
        """Compare two dictionaries and return differences."""
        all_keys = set(dict1.keys()) | set(dict2.keys())
        diff = {}
        
        for key in all_keys:
            if key not in dict1:
                diff[key] = {'exp1': None, 'exp2': dict2[key]}
            elif key not in dict2:
                diff[key] = {'exp1': dict1[key], 'exp2': None}
            elif dict1[key] != dict2[key]:
                diff[key] = {'exp1': dict1[key], 'exp2': dict2[key]}
        
        return diff
    
    def _get_exp_dir(self, exp_id: str) -> Path:
        """Get experiment directory."""
        exp_dir = self.data_dir / exp_id
        if not exp_dir.exists():
            raise ValueError(f"Experiment not found: {exp_id}")
        return exp_dir
    
    def _load_exp_info(self, exp_id: str) -> Dict:
        """Load experiment info."""
        exp_dir = self._get_exp_dir(exp_id)
        return safe_json_load(exp_dir / "experiment.json")
    
    def _save_exp_info(self, exp_id: str, exp_info: Dict):
        """Save experiment info."""
        exp_dir = self._get_exp_dir(exp_id)
        safe_json_dump(exp_info, exp_dir / "experiment.json", indent=2)
        
        # Update global metadata
        self.metadata['experiments'][exp_id].update({
            'name': exp_info['name'],
            'status': exp_info['status'],
            'updated_at': exp_info.get('updated_at', exp_info['created_at'])
        })
        self._save_metadata()
    
    def _load_metadata(self) -> Dict:
        """Load global metadata."""
        try:
            return safe_json_load(self.metadata_file)
        except FileReadError:
            return {
                'version': '1.0',
                'experiments': {}
            }
    
    def _save_metadata(self):
        """Save global metadata."""
        safe_json_dump(self.metadata, self.metadata_file, indent=2)
```

---

## Application State Management

### Application Settings Manager

**Problem**: Managing application settings with validation, migration, and user preferences.

```python
from alt_file_utils import (
    safe_json_load, safe_json_dump, safe_yaml_load,
    safe_yaml_dump, ensure_directory, safe_copy,
    FileReadError, FileParseError
)
from typing import Dict, Any, Optional, List
from pathlib import Path
import os

class SettingsManager:
    """Manage application settings with schema validation and migration."""
    
    def __init__(self, app_name: str, config_dir: Optional[str] = None):
        self.app_name = app_name
        
        # Determine config directory
        if config_dir:
            self.config_dir = ensure_directory(config_dir)
        else:
            # Use platform-specific config directory
            self.config_dir = self._get_platform_config_dir()
        
        self.settings_file = self.config_dir / "settings.json"
        self.schema_file = self.config_dir / "schema.json"
        self.defaults_file = self.config_dir / "defaults.json"
        
        # Load or initialize
        self.settings = self._load_settings()
        self.schema_version = self._get_schema_version()
    
    def get(self, key: str, default: Any = None) -> Any:
        """Get setting value with dot notation support."""
        keys = key.split('.')
        value = self.settings
        
        for k in keys:
            if isinstance(value, dict) and k in value:
                value = value[k]
            else:
                return default
        
        return value
    
    def set(self, key: str, value: Any):
        """Set setting value with dot notation support."""
        keys = key.split('.')
        target = self.settings
        
        # Navigate to nested key
        for k in keys[:-1]:
            if k not in target:
                target[k] = {}
            target = target[k]
        
        # Set value
        target[keys[-1]] = value
        
        # Save settings
        self._save_settings()
    
    def update(self, updates: Dict[str, Any]):
        """Update multiple settings at once."""
        def deep_update(target: Dict, source: Dict):
            for key, value in source.items():
                if isinstance(value, dict) and key in target:
                    deep_update(target[key], value)
                else:
                    target[key] = value
        
        deep_update(self.settings, updates)
        self._save_settings()
    
    def reset(self, key: Optional[str] = None):
        """Reset settings to defaults."""
        if key:
            # Reset specific key
            default_value = self._get_default(key)
            if default_value is not None:
                self.set(key, default_value)
        else:
            # Reset all settings
            self.settings = self._load_defaults()
            self._save_settings()
    
    def validate(self) -> List[str]:
        """Validate settings against schema."""
        errors = []
        
        if not self.schema_file.exists():
            return errors
        
        schema = safe_json_load(self.schema_file)
        
        # Check required fields
        for field in schema.get('required', []):
            if self.get(field) is None:
                errors.append(f"Required field missing: {field}")
        
        # Check field types
        for field, field_schema in schema.get('properties', {}).items():
            value = self.get(field)
            if value is not None:
                expected_type = field_schema.get('type')
                if expected_type and not self._check_type(value, expected_type):
                    errors.append(
                        f"Invalid type for {field}: "
                        f"expected {expected_type}, got {type(value).__name__}"
                    )
        
        return errors
    
    def export_settings(self, export_path: str, format: str = 'json'):
        """Export settings to file."""
        export_path = Path(export_path)
        
        if format == 'json':
            safe_json_dump(self.settings, export_path, indent=2)
        elif format == 'yaml':
            safe_yaml_dump(self.settings, export_path)
        else:
            raise ValueError(f"Unsupported format: {format}")
    
    def import_settings(self, import_path: str, merge: bool = False):
        """Import settings from file."""
        import_path = Path(import_path)
        
        # Load imported settings
        try:
            if import_path.suffix in ['.yaml', '.yml']:
                imported = safe_yaml_load(import_path)
            else:
                imported = safe_json_load(import_path)
        except (FileReadError, FileParseError) as e:
            raise ValueError(f"Failed to import settings: {e}")
        
        # Backup current settings
        backup_file = self.settings_file.with_suffix('.backup.json')
        safe_copy(self.settings_file, backup_file)
        
        try:
            if merge:
                # Merge with existing
                self.update(imported)
            else:
                # Replace entirely
                self.settings = imported
                self._save_settings()
            
            # Validate after import
            errors = self.validate()
            if errors:
                # Restore backup
                safe_copy(backup_file, self.settings_file, overwrite=True)
                self.settings = self._load_settings()
                raise ValueError(f"Validation failed: {errors}")
            
        finally:
            # Clean up backup
            safe_delete(backup_file)
    
    def migrate_schema(self, new_schema_version: str,
                      migration_func: callable):
        """Migrate settings to new schema version."""
        current_version = self.schema_version
        
        # Backup before migration
        backup_dir = ensure_directory(self.config_dir / "backups")
        backup_file = backup_dir / f"settings_v{current_version}.json"
        safe_copy(self.settings_file, backup_file)
        
        try:
            # Apply migration
            migrated_settings = migration_func(self.settings.copy())
            
            # Validate migrated settings
            self.settings = migrated_settings
            errors = self.validate()
            
            if errors:
                raise ValueError(f"Migration validation failed: {errors}")
            
            # Update schema version
            self.settings['_schema_version'] = new_schema_version
            self._save_settings()
            self.schema_version = new_schema_version
            
        except Exception as e:
            # Restore from backup
            safe_copy(backup_file, self.settings_file, overwrite=True)
            self.settings = self._load_settings()
            raise
    
    def _get_platform_config_dir(self) -> Path:
        """Get platform-specific config directory."""
        if os.name == 'nt':  # Windows
            base = Path(os.environ.get('APPDATA', '~'))
        elif os.name == 'posix':
            if 'darwin' in os.sys.platform:  # macOS
                base = Path('~/Library/Application Support')
            else:  # Linux
                base = Path(os.environ.get('XDG_CONFIG_HOME', '~/.config'))
        else:
            base = Path('~')
        
        config_dir = base.expanduser() / self.app_name
        return ensure_directory(config_dir)
    
    def _load_settings(self) -> Dict:
        """Load settings from file."""
        try:
            return safe_json_load(self.settings_file)
        except FileReadError:
            # Load defaults if no settings exist
            return self._load_defaults()
    
    def _load_defaults(self) -> Dict:
        """Load default settings."""
        if self.defaults_file.exists():
            return safe_json_load(self.defaults_file)
        
        # Hardcoded defaults
        return {
            '_schema_version': '1.0',
            'general': {
                'theme': 'light',
                'language': 'en'
            },
            'advanced': {
                'debug_mode': False,
                'log_level': 'INFO'
            }
        }
    
    def _save_settings(self):
        """Save settings to file."""
        safe_json_dump(self.settings, self.settings_file, indent=2)
    
    def _get_schema_version(self) -> str:
        """Get current schema version."""
        return self.settings.get('_schema_version', '1.0')
    
    def _get_default(self, key: str) -> Any:
        """Get default value for a key."""
        defaults = self._load_defaults()
        return self._get_nested(defaults, key)
    
    def _get_nested(self, data: Dict, key: str) -> Any:
        """Get nested value using dot notation."""
        keys = key.split('.')
        value = data
        
        for k in keys:
            if isinstance(value, dict) and k in value:
                value = value[k]
            else:
                return None
        
        return value
    
    def _check_type(self, value: Any, expected_type: str) -> bool:
        """Check if value matches expected type."""
        type_map = {
            'string': str,
            'number': (int, float),
            'integer': int,
            'boolean': bool,
            'array': list,
            'object': dict
        }
        
        expected = type_map.get(expected_type)
        if expected:
            return isinstance(value, expected)
        
        return True
```
