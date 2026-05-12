# Part 3: Prompt Preparation (#3145)

## 3.1.1 Repository Context

Beets is a Python command-line music library manager—essentially a personal database for music collections. It's designed for serious music enthusiasts who need to organize thousands of tracks across multiple folders and devices. The core functionality lets users import music files, automatically fetch metadata from online databases, rename files according to consistent patterns, and search their library using powerful queries.

The primary users are music collectors with large libraries (often 10,000+ tracks) who value automation and consistency. These users typically work in terminals and prefer scriptable solutions over GUI tools. Power users include developers who want to integrate music organization into custom workflows. Since Beets supports plugins, it appeals to technical users who want to extend functionality without forking the codebase.

The repository solves several interconnected problems. First, music files become scattered across folders with inconsistent metadata—tags are incomplete, incorrect, or missing entirely. Second, different music players organize libraries differently, creating compatibility issues. Third, users often maintain manual playlists externally, but these don't integrate with their primary music management tool.

Beets addresses these challenges by maintaining a centralized, queryable database. When you import music, Beets uses MusicBrainz and other APIs to fetch accurate metadata, standardize tags, and rename files consistently. The plugin architecture means users can extend functionality without modifying core code—adding features like format conversion, playlist management, or external service integration without risk of breaking the main application. This makes Beets flexible enough for diverse workflows while remaining stable and maintainable.

### 3.1.2 Pull Request Description

This PR adds a playlist plugin that enables users to query their Beets music library using M3U playlist files. Previously, Beets supported searching by metadata fields (artist, album, genre, year, etc.) but had no way to filter tracks based on existing playlists. This created a workflow gap: users who maintained playlists in external music players (Spotify, VLC, etc.) or had legacy playlists couldn't leverage those playlists within Beets without manually re-creating them.

Before this change, if you wanted to find all tracks from a specific playlist in your Beets library, you'd have to manually locate and open the .m3u file, identify the file paths, and search for each track individually—extremely tedious for playlists with hundreds of songs.

After the implementation, users can run commands like `beet ls playlist:favorites` or `beet ls playlist:/path/to/file.m3u`. The plugin reads the playlist file, extracts all file paths from it, and returns all matching tracks stored in the Beets database. This bridges the gap between external playlist management and Beets' query system.

The implementation includes configuration options for handling path relativity. M3U files often use relative paths (e.g., `../music/artist/song.mp3`) that need to be resolved relative to either the library directory, the playlist file's location, or a custom location. The PR adds configuration options to handle this flexibly. Additionally, it includes Windows compatibility fixes (path quoting issues, backslash handling) and comprehensive tests for cross-platform reliability. The feature integrates seamlessly with existing query syntax, meaning users can combine it with other search criteria: `beet ls playlist:summer year:2020 genre:rock` returns rock songs from summer 2020 playlists.

### 3.1.3 Acceptance Criteria

The implementation should:

- Locate and read M3U files when given a playlist name or path
- Return matching tracks from the library when they exist in the playlist
- Ignore comment lines (starting with `#`) in playlist files gracefully
- Handle missing playlists without crashing (return empty results instead)
- Correctly resolve relative paths based on configuration
- Work with both Windows and Unix file paths
- Handle playlists with tracks from different directories
- Treat empty playlists the same as missing ones (no results, no errors)
- Only return tracks that actually exist in the library
- Be covered by comprehensive tests for various scenarios

### 3.1.4 Edge Cases to Handle

1. **Missing Playlists** – If a user references a playlist that doesn't exist, the plugin should return empty results, not throw an exception.

2. **Mixed Path Types** – Playlists might contain both absolute paths (`/home/user/song.mp3`) and relative paths (`../music/song.mp3`). The plugin needs to normalize everything based on the `relative_to` setting.

3. **Cross-Platform Paths** – Windows uses backslashes, macOS/Linux use forward slashes. Paths might contain spaces, special characters, or different encodings. The plugin should normalize them to work consistently.

4. **Empty Playlist Files** – A valid M3U file with no tracks shouldn't crash the system; it should just return no results.

5. **Large Playlists** – Reading and processing a playlist with thousands of tracks shouldn't bottleneck the query system. The code should efficiently convert playlist paths into a database query.

### 3.1.5 Initial Prompt

You are working on the **Beets music library management project**, a Python command-line application used by music enthusiasts to organize, tag, and search large music collections. Your task is to implement a new **playlist plugin** that integrates M3U playlist files into Beets' query system.

**Background:** Beets maintains a searchable database of music tracks. Users can query this database using metadata fields (artist, album, genre, year, etc.). However, many users maintain playlists in external music players (Spotify, VLC, iTunes, etc.) as M3U files. Currently, there's no way to query the Beets library using these playlists—a significant workflow gap.

**Your Task:** Create a plugin that allows users to query their music library using M3U playlist files.

**Required Functionality:**

- Users should be able to run: `beet ls playlist:myplaylist` (searches for `myplaylist.m3u`)
- Users should be able to run: `beet ls playlist:/path/to/file.m3u` (uses absolute path)
- The plugin must parse M3U files, ignore comment lines (starting with `#`), and extract file paths
- Support configuration options: `playlist_dir` (where to search for playlists) and `relative_to` (how to resolve relative paths)
- The `relative_to` option must support three modes:
  - `library` – resolve paths relative to the Beets music library directory
  - `playlist` – resolve paths relative to the playlist file's location
  - `/custom/path` – resolve paths relative to a specified directory

**Robustness Requirements:**

- Handle missing playlist files gracefully (return empty results, don't crash)
- Handle empty playlist files without errors
- Support both Windows and Unix-style file paths
- Work correctly with playlists containing tracks from different directories
- Return only tracks that actually exist in the Beets library database
- Efficiently process large playlists without significantly impacting query performance

**Implementation Requirements:**

- Create `beetsplug/playlist.py` – the plugin implementation
- Create plugin documentation in `docs/plugins/playlist.rst`
- Update `docs/plugins/index.rst` to register the plugin
- Update `docs/changelog.rst` with the feature
- Create comprehensive tests in `test/test_playlist.py` covering:
  - Basic playlist name queries
  - Absolute path queries
  - Missing/nonexistent playlists
  - Path normalization across Windows and Unix
  - Large playlists (performance)
  - Empty playlist files
  - Relative path resolution in all three modes

**Code Style Requirements:**
Follow the existing Beets codebase conventions. Study the existing plugin architecture (other plugins in `beetsplug/`) to understand the base classes, command registration, and query integration patterns.

**Testing Requirements:**
Your test suite must verify cross-platform compatibility. Include tests on both Windows and Unix systems if possible, or use platform-agnostic path handling that's been verified manually.
