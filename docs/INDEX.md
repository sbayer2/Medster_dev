# Medster Documentation Index

This directory contains comprehensive documentation for the Medster autonomous clinical case analysis agent.

## Quick Reference

- **Project Instructions**: See `/CLAUDE.md` in project root
- **Main README**: See `/README.md` in project root

## Documentation Structure

### 📚 Core Documentation

- **[ENHANCEMENTS.md](./ENHANCEMENTS.md)** - Feature enhancements, improvements, and development history
- **[CHANGELOG.md](./CHANGELOG.md)** - Version history and release notes
- **[MCP_INTEGRATION_SUCCESS.md](./MCP_INTEGRATION_SUCCESS.md)** - MCP (Model Context Protocol) integration documentation and success notes

### 🚀 Deployment Documentation

Located in `docs/deployment/`:

- **[DEPLOYMENT.md](./deployment/DEPLOYMENT.md)** - General deployment documentation
- **[DEPLOYMENT_GUIDE.md](./deployment/DEPLOYMENT_GUIDE.md)** - Comprehensive deployment guide
- **[DEPLOYMENT_GCS.md](./deployment/DEPLOYMENT_GCS.md)** - Google Cloud Storage deployment guide (faster deployments)

### 🔧 Component Documentation

- **[frontend.md](./frontend.md)** - Frontend application documentation (Vue.js interface)
- **[dexter-reference.md](./dexter-reference.md)** - Dexter architecture reference (core agent framework)
- **[coherent-data.md](./coherent-data.md)** - Coherent Data Set documentation (SYNTHEA/FHIR data)

## Documentation Usage for Claude Code

This documentation structure is optimized for Claude Code accessibility:

1. **Token Efficiency**: Documentation is organized to minimize context usage
2. **Clear Navigation**: Use this index to locate specific topics
3. **Logical Grouping**: Related documents are grouped together (e.g., deployment docs)

## Excluded from docs/ Directory

The following files remain in the project root for specific reasons:

- **CLAUDE.md** - Project-wide instructions for Claude Code (must stay in root)
- **MCP_DEBUGGING_SESSION_SUMMARY.md** - Session-specific debugging notes (ephemeral)
- **README.md** - Main project README (conventional location)

## Key Topics by Category

### Agent Architecture
- Core loop implementation → See `dexter-reference.md`
- Task planning and decomposition → See `/CLAUDE.md` sections on Planning
- Tool registration and usage → See `/CLAUDE.md` sections on Tools

### Data Sources
- FHIR/SYNTHEA patient data → See `coherent-data.md`
- Multimodal data (DICOM, ECG) → See `/CLAUDE.md` Multimodal section
- MCP server integration → See `MCP_INTEGRATION_SUCCESS.md`

### Development
- Feature history → See `ENHANCEMENTS.md`
- Version changes → See `CHANGELOG.md`
- Deployment options → See `deployment/` directory

### Production Deployment
- Standard deployment → See `deployment/DEPLOYMENT.md`
- Detailed guide → See `deployment/DEPLOYMENT_GUIDE.md`
- Fast GCS deployment → See `deployment/DEPLOYMENT_GCS.md`

## Maintenance Notes

When adding new documentation:
1. Place deployment docs in `docs/deployment/`
2. Place component docs in `docs/` root
3. Update this INDEX.md with new entries
4. Keep CLAUDE.md for project-wide instructions only

---

**Last Updated**: December 2025
**Maintained by**: Claude Code development sessions
