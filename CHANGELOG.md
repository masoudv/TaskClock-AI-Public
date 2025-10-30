# Changelog

All notable changes to the TaskClock AI extension will be documented in this file.

## [1.1.0] - 2025-10-29

### ✨ Added
- **Advanced Cost Tracking System**
  - Multi-currency support (USD, EUR, GBP, JPY, CAD, AUD, CHF, CNY, INR, BRL)
  - Iranian currency support: Rial (IRR) and Toman (IRT) with Persian numerals
  - Real-time cost calculation and display in status bar
  - Project-specific hourly rates with persistent storage
  - One-click rate setting via 💰 button in sidebar

- **Intelligent Project Detection**
  - Automatic project detection from workspace folders
  - Smart filtering of temp directories (.vite/deps_temp_*, cache folders, etc.)
  - Multi-workspace support with active file detection
  - Fallback detection from open documents

- **Enterprise-grade Storage System**
  - Atomic write operations with crash protection
  - Automatic backup creation before data writes
  - Data corruption detection and recovery
  - Seamless data migration with version management
  - Multiple backup retention (up to 10 backups)

- **Enhanced User Interface**
  - Modern sidebar with real-time project updates
  - Smart cost display: "💰 Set rate" for projects without rates
  - Clickable cost elements for easy rate setting
  - Visual indicators for active/inactive projects
  - Improved status bar with live cost tracking

### 🔧 Improved
- **Timer Management**
  - Session-based tracking with proper state management
  - Auto-pause/resume functionality with idle detection
  - Event-driven architecture for real-time UI updates
  - Better error handling and recovery

- **Data Reliability**
  - Replaced old storage system with robust StorageManager
  - Added comprehensive data validation
  - Implemented atomic operations for data safety
  - Enhanced backup and recovery mechanisms

### 🐛 Fixed
- Fixed temp directory detection (no more tracking of build tool temp folders)
- Resolved circular dependency issues in core modules
- Fixed cost display not showing in status bar
- Improved project switching reliability
- Better handling of edge cases in multi-workspace setups

### 🏗️ Technical
- Complete architecture rewrite with modern patterns
- Separation of concerns with dedicated managers
- Event-driven communication between components
- Comprehensive error handling and logging
- Performance optimizations and memory usage improvements

## [1.0.0] - 2025-10-28

### ✨ Initial Release
- Basic time tracking functionality
- Simple project detection
- Status bar integration
- Sidebar project list
- Basic data persistence

---

## Legend
- ✨ Added: New features
- 🔧 Improved: Enhancements to existing features
- 🐛 Fixed: Bug fixes
- 🏗️ Technical: Technical improvements and refactoring