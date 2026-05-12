PR Summary for [3509 beets ](https://github.com/beetbox/beets/pull/3509/)

This pull request adds a new plugin for the Fish shell that enables tab completion for Beets commands. Before this feature was introduced, users of the Fish shell had to manually remember Beets commands, subcommands, flags, and query fields while working in the terminal. This reduced usability, especially for users with large command sets or many installed plugins.

The new plugin introduces a beet fish command that automatically generates a Fish shell completion file named beet.fish inside the Fish configuration directory. The generated completion file supports completion for core Beets commands, plugin commands, option flags, album and track fields, and optionally even field values from the user’s library. The feature improves command-line productivity and makes the Beets interface more user-friendly for Fish shell users.

Technical Changes
Files Modified
beetsplug/fish.py
Added the complete Fish shell completion plugin implementation.
Added command parsing and completion generation logic.
Added support for field and field-value completions.
docs/plugins/fish.rst
Added detailed documentation for installation, usage, and options.
docs/plugins/index.rst
Registered the Fish plugin in the plugin documentation index.
docs/changelog.rst
Added changelog entry describing the new feature.
Implementation Approach

The implementation introduces a new plugin class called FishPlugin inside beetsplug/fish.py. This plugin extends the existing Beets plugin architecture using the BeetsPlugin base class. A new command named fish is registered through the plugin’s commands() method. When users execute beet fish, the plugin generates a Fish shell completion script automatically.

The plugin first gathers all available Beets commands, including commands added by external plugins. It also collects album and track fields from the Beets library system. These commands and fields are then formatted into Fish shell completion syntax using helper functions such as get_cmds_list(), get_standard_fields(), and get_all_commands().

The generated output is written to ~/.config/fish/completions/beet.fish, which Fish shell automatically loads for tab completion support. Additional options such as --extravalues allow users to include database values like artist names or genres in completions. The implementation also includes helper functions for formatting, escaping special characters, and cleaning whitespace to ensure compatibility with Fish shell syntax.

Potential Impact

This pull request mainly affects the command-line usability and plugin ecosystem of Beets. Fish shell users benefit from faster command discovery, easier navigation, and reduced typing effort through automatic tab completion. The plugin system is also extended by adding a new shell integration feature without modifying the core music library logic. Documentation and changelog updates improve maintainability and user adoption. Since the feature is implemented as an independent plugin, the risk of affecting existing Beets functionality is relatively low.

---

## PR #3145 – Playlist Plugin

**Repository:** [beetbox/beets](https://github.com/beetbox/beets/pull/3145)

### Summary

This PR adds a playlist plugin that lets you search your Beets library using M3U playlist files. Previously, if you had a playlist from another music player, you couldn't directly query your Beets library against it. Now you can run commands like `beet ls playlist:favorites` or `beet ls playlist:/path/to/file.m3u` and get back matching tracks from your library.

The plugin reads playlist files, normalizes the file paths inside them, and matches them against what's in your Beets database. It handles both absolute paths and relative paths (relative to your library, playlist directory, or a custom location). This makes it easier to bridge Beets and other music players.

### Technical Changes

**Modified Files:**

- **beetsplug/playlist.py** – The main plugin
  - `PlaylistPlugin` class extending the plugin architecture
  - Custom `PlaylistQuery` and `PlaylistType` for query integration
  - Playlist file parsing and path resolution logic
- **docs/plugins/playlist.rst** – Configuration and usage docs
- **docs/plugins/index.rst** – Plugin registry update
- **docs/changelog.rst** – Release notes
- **test/test_playlist.py** – Test suite
  - Tests for basic playlist queries
  - Edge cases (missing files, invalid entries)
  - Windows/Unix path handling
  - Python 2.7 compatibility tests

### Implementation Approach

The plugin extends the query system by creating a custom query type. When you write `playlist:favorites`, Beets treats it like a searchable field.

Here's what happens:

1. User runs `beet ls playlist:test`
2. Plugin looks for an M3U file (either absolute path or in the configured directory)
3. Plugin reads the file line by line, ignoring comments (lines starting with `#`)
4. Each file path in the playlist is normalized
5. Plugin builds a database query that matches these paths against track paths in the library
6. Results are returned just like any other query

The configuration options let you control how relative paths work:

- `relative_to: library` – Paths are relative to your music library folder
- `relative_to: playlist` – Paths are relative to the playlist file itself
- `relative_to: /custom/path` – Paths are relative to a custom location

The PR also included important fixes for cross-platform compatibility—Windows path quoting, case-sensitive path handling, and Python 2.7 support.

### Potential Impact

**Scope:** Affects query system and filesystem integration.

- **Users:** Can now use external playlists as search filters—useful for syncing with other players
- **System:** Adds custom query types without modifying core search logic
- **Performance:** Large playlists are efficiently converted to database queries
- **Compatibility:** Works across Windows, Linux, and different Python versions
- **Risk:** Moderate—interacts with database and filesystem; good test coverage mitigates this
