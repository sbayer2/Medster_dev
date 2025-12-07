# Changelog

All notable changes to the Medster project will be documented in this file.

## [Unreleased] - 2024-12-04

### Added
- **Comorbidity Analysis Detection**: Agent now automatically detects when comprehensive patient analysis is required and uses `generate_and_run_analysis` instead of shallow batch tools
- **Enhanced Loop Detection**: Improved error handling for repeating actions - now returns proper error messages with partial results instead of causing 500 errors
- **Progress Logging**: Real-time progress updates during batch operations for better visibility
- **Explicit Tool Selection Logic**: Hard-coded checks for comorbidity/comprehensive tasks to ensure correct tool usage

### Changed
- **ACTION_SYSTEM_PROMPT**: Added explicit guidance forbidding `analyze_batch_conditions` for comorbidity, medication, labs, and comprehensive patient reviews
- **VALIDATION_SYSTEM_PROMPT**: Enhanced with "Shallow Batch Analysis Detection" to recognize incomplete results from batch tools
- **Agent Loop Logic**: Added comorbidity task detection similar to MCP task detection (lines 299-310 in `agent.py`)
- **Loop Abort Behavior**: Changed from returning `None` to generating proper error response with collected data

### Fixed
- **500 Internal Server Error**: Fixed loop detection abort that was returning `None` instead of a proper response
- **Batch Analysis Loops**: Resolved issue where agent would repeatedly call `analyze_batch_conditions` for comorbidity queries
- **Tool Selection**: Agent now correctly chooses `generate_and_run_analysis` for AND logic queries (e.g., "Hypertension AND Diabetes")

### Technical Details

#### Modified Files
1. **src/medster/agent.py**
   - Lines 261-268: Enhanced loop detection with proper error response
   - Lines 299-310: Added comorbidity task detection logic

2. **src/medster/prompts.py**
   - Lines 97-108: Enhanced batch analysis guidelines in ACTION_SYSTEM_PROMPT
   - Lines 248-262: Added shallow batch analysis detection in VALIDATION_SYSTEM_PROMPT

3. **frontend/src/components/ChatWindow.tsx**
   - Line 20: Updated welcome message from "Gemini 3" to "Claude Sonnet 4.5"

#### Removed Dependencies
- Removed `langchain-google-genai>=3.2.0` and 14 transitive Google/Gemini packages
- Cleaned up legacy `GOOGLE_API_KEY` references from `.env`

### Performance Improvements
- **Efficient Batch Processing**: Code generation now stops early when target count is reached (e.g., finding 6 patients stops at 20 analyzed instead of 200)
- **Smart Condition Matching**: Uses multiple search terms for better recall (e.g., "hypertension", "high blood pressure", "HTN")

### Deployment
- **Local Testing**: Updated `walkthrough.md` with correct `PYTHONPATH=src` setup for `src` layout
- **Google Cloud Ready**: All changes compatible with Cloud Run deployment
- **Claude Sonnet 4.5**: Exclusive integration verified across all LLM operations

## [0.1.0] - Initial Release

### Features
- Autonomous clinical case analysis agent
- Claude Sonnet 4.5 integration
- FHIR data analysis
- MCP server integration for specialist analysis
- Vision analysis for DICOM and ECG images
- Next.js frontend with NextAuth authentication
- FastAPI backend with uvicorn
