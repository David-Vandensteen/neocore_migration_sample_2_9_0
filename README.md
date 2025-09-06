# NeoCore Migration Sample v2.9.0

## 🧪 For NeoCore Developers Only

**This repository is exclusively intended for NeoCore framework developers to test migration scenarios from v2.9.0**

## Purpose

This sample project serves as a **controlled testing environment** for validating the NeoCore migration script (`_upgrade.ps1`) from **NeoCore v2.9.0** (the latest v2 release). It contains:

- **Authentic v2.9.0 project structure** with late v2-era patterns
- **Latest v2 API usage** before v3 breaking changes
- **Final v2 project.xml format** that requires v3 migration
- **Deprecated files** that should be automatically removed during migration
- **Real-world v2.9.0 scenarios** for comprehensive migration validation

## Repository Structure

```
neocore_migration_sample_2_9_0/
├── README.md                   # This file
├── .gitignore                  # Git ignore patterns
├── neocore/                    # NeoCore v2.9.0 framework files
│   ├── manifest.xml           # Framework version manifest v2.9.0
│   ├── src-lib/               # NeoCore v2.9.0 library
│   └── toolchain/             # Build tools and utilities
└── src/                       # Sample project source
    ├── project.xml            # v2.9.0 project configuration
    ├── main.c                 # C code with v2.9.0 patterns
    ├── Makefile               # Legacy build configuration
    ├── common_crt0_cd.s       # DEPRECATED - should be removed
    ├── crt0_cd.s              # DEPRECATED - should be removed
    ├── mak.bat                # Build script (Windows)
    ├── mak.ps1                # Build script (PowerShell)
    └── assets/                # Sample game assets
        └── gfx/               # Graphics assets
```

## Migration Test Scenarios

### 🎯 **Primary Test Cases for v2.9.0**

1. **Latest v2 → v3 Migration**
   - **Direct migration** from v2.9.0 → v3.0.0
   - **Final v2 project.xml** structure migration
   - **Latest v2 API patterns** detection and conversion
   - **End-of-v2-lifecycle** compatibility verification

2. **Project.xml v2.9.0 Migration**
   - Legacy v2.9.0 structure → Modern v3 structure
   - Platform element addition (`<platform>cd</platform>`)
   - Build path configurations update
   - Compiler path standardization
   - Missing v3 elements addition (DAT setup, fixdata, emulator configs)

3. **v2.9.0 Specific API Analysis**
   - Detection of **latest v2 API calls** before v3 breaking changes
   - **Final v2 function signatures** validation
   - **Pre-v3 logging system** usage patterns
   - **Late v2 type system** usage detection

4. **Deprecated Files Cleanup (v2.9.0)**
   - Automatic removal of `common_crt0_cd.s`
   - Automatic removal of `crt0_cd.s`
   - Legacy build artifacts cleanup
   - v2.9.0-specific obsolete file detection

### 🔍 **V2.9.0 Specific Features**

This sample is particularly valuable for testing:

- **Latest v2 stability**: Migration from the most stable v2 release
- **Minimal legacy debt**: v2.9.0 had fewer legacy patterns than earlier v2 versions
- **Direct v2→v3 path**: Most common real-world migration scenario
- **Production readiness**: v2.9.0 was widely used in production

## Testing Instructions

### 🚀 **Quick Test**

From the NeoCore v3 repository root:

```bash
# Run migration script on this sample
.\bootstrap\scripts\project\upgrade.bat -projectSrcPath "samples\neocore_migration_sample_2_9_0\src" -projectNeocorePath "samples\neocore_migration_sample_2_9_0\neocore"
```

### 📋 **Expected Migration Results**

After successful migration, verify:

- ✅ **project.xml updated** to v3 format with all required elements
- ✅ **Deprecated files removed**: `common_crt0_cd.s`, `crt0_cd.s`
- ✅ **Makefile replaced** with NeoCore v3 version
- ✅ **NeoCore files updated** to v3 (src-lib, toolchain, manifest.xml)
- ✅ **Build system functional** (`mak` command works)
- ✅ **C code compatibility** warnings displayed if any

### 🎯 **Success Criteria**

- Migration script completes without errors
- All deprecated files are automatically removed
- project.xml contains proper v3 structure
- C code analysis detects v2.9.0 → v3 compatibility issues
- Migrated project builds successfully with NeoCore v3

## Migration Log Analysis

Check the generated `upgrade.log` for:

- ✅ **Version detection**: "Found NeoCore v2.9.0" → "Target: v3.0.0"
- ✅ **File operations**: Successful copy/remove operations
- ✅ **XML migration**: project.xml structure updates
- ⚠️ **Code warnings**: v2.9.0 API usage that needs manual updates

## Real-World Relevance

This sample represents:

- **Most common migration scenario**: v2.9.0 was the recommended v2 version
- **Production code patterns**: Real usage patterns from v2.9.0 projects
- **Minimal technical debt**: Latest v2 fixes and improvements
- **Direct upgrade path**: Skip intermediate versions, go straight to v3

---

## Development Notes

**For NeoCore maintainers**: This sample should remain **unchanged** to preserve v2.9.0 baseline for regression testing.

**Migration validation**: Any changes to the migration script should be tested against this sample to ensure v2.9.0 → v3.0.0 compatibility is maintained.
