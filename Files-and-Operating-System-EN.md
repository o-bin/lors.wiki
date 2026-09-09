# Files and Operating System in Lors

Lors provides native primitives for filesystem access and operating system interaction without third-party dependencies.

---

## 1. Filesystem Operations

### 1. Writing to a File: `file_write`
`file_write(path : series, content : series)` creates or overwrites a file on disk:

```lors
algorithm genesis() -> whole
begin
    datum path : series = "config.txt";
    datum data : series = "port=8080\nmode=production";

    file_write(path, data);
    reveal("File saved successfully.");

    result 0;
end
```

### 2. Reading from a File: `file_read`
`file_read(path : series) -> series` reads and returns the entire file content as a string:

```lors
algorithm genesis() -> whole
begin
    datum path : series = "config.txt";
    datum content : series = file_read(path);

    reveal("File content:");
    reveal(content);

    result 0;
end
```

### 3. Checking File Existence: `file_exists`
`file_exists(path : series) -> state` returns `true` if the file is present on disk:

```lors
algorithm genesis() -> whole
begin
    datum path : series = "user_data.txt";

    verify (file_exists(path)) then
        datum info : series = file_read(path);
        reveal("Loaded: " + info);
    otherwise
        reveal("File not found. Initializing...");
        file_write(path, "default_user");
    conclude

    result 0;
end
```

### 4. Deleting a File: `file_remove`
`file_remove(path : series)` removes a file from disk:

```lors
algorithm genesis() -> whole
begin
    datum temp_path : series = "temp.log";
    
    verify (file_exists(temp_path)) then
        file_remove(temp_path);
        reveal("Temporary file deleted.");
    conclude

    result 0;
end
```

---

## 2. Operating System Facilities

### 1. Environment Variables: `env_get`
`env_get(var_name : series) -> series` reads system environment variables (equivalent to C `getenv`). Returns an empty string `""` if undefined:

```lors
algorithm genesis() -> whole
begin
    datum home_dir : series = env_get("HOME");
    datum user_name : series = env_get("USER");

    reveal("Current user: " + user_name);
    reveal("Home directory: " + home_dir);

    result 0;
end
```

### 2. Executing Shell Commands: `execute_system`
Executes an arbitrary shell command via `system()` and returns its integer exit status (`whole`):

```lors
algorithm genesis() -> whole
begin
    datum status_code : whole = execute_system("mkdir -p backups");

    verify (status_code == 0) then
        reveal("Directory created successfully.");
    otherwise
        reveal("Failed with status code: " + to_string(status_code));
    conclude

    result 0;
end
```

### 3. Immediate Termination: `exit_program`
Aborts program execution immediately, returning an exit code to the operating system:

```lors
algorithm genesis() -> whole
begin
    datum key_file : series = "license.key";

    verify (not file_exists(key_file)) then
        reveal("Fatal error: License key not found.");
        exit_program(1); // Exits immediately with code 1
    conclude

    result 0;
end
```
