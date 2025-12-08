# DICOM Vision Analysis Fix - December 2025

## Problem Summary

The Medster agent was stuck in an endless loop when trying to analyze DICOM images, resulting in costly API calls without producing visual analysis.

## Symptoms

1. Agent reported: *"The DICOM file was successfully located... but the image data could not be loaded from Google Cloud Storage for vision AI analysis"*
2. Metadata extraction worked correctly
3. Vision analysis never occurred
4. Agent kept retrying in a loop

## Root Cause Analysis

### Error Identified

```
Error converting DICOM to PNG from GCS: Cannot handle this data type: (1, 1, 256), |u1
```

### Technical Explanation

The Coherent Data Set DICOM files have unusual pixel array dimensions:
- Expected: `(256, 256)` - standard 2D medical image
- Actual: `(1, 1, 256)` - multi-dimensional array with single-frame dimensions

The `convert_dicom_to_png_from_gcs()` function in `gcs_storage.py` was missing array dimension handling that existed in the local `image_utils.py`.

**Why it failed silently:**
- The exception was caught and logged, returning `None`
- The agent received `None` for the image and concluded data wasn't available
- This triggered retry logic, creating an endless loop

## Solution

Updated `src/medster/utils/gcs_storage.py` with proper multi-dimensional array handling:

```python
# Handle multi-dimensional arrays (3D volumes, unusual shapes)
# Squeeze single-frame dimensions: (1, 1, 256) → (256,) or (256, 256, 1) → (256, 256)
while pixel_array.ndim > 2 and 1 in pixel_array.shape:
    pixel_array = np.squeeze(pixel_array)

# If still 3D (true multi-frame), take middle slice
if pixel_array.ndim == 3:
    middle_slice = pixel_array.shape[0] // 2
    pixel_array = pixel_array[middle_slice, :, :]

# If 1D (unusual format), try to reshape to square
if pixel_array.ndim == 1:
    size = int(np.sqrt(len(pixel_array)))
    if size * size == len(pixel_array):
        pixel_array = pixel_array.reshape(size, size)
```

### Additional Improvements

1. **VOI LUT Application** - Added windowing for better contrast in medical images
2. **Proper Normalization** - Fixed normalization to handle edge cases (max=0)
3. **Debug Logging** - Added warnings for better troubleshooting

## Verification

**Before fix:**
```
PNG base64: FAILED
Error: Cannot handle this data type: (1, 1, 256), |u1
```

**After fix:**
```
Testing 3 files...
Abe604_Frami345_b8dd1798-beef-094d-1be4-... OK (85516 chars)
Adolfo777_Yost751_c7217682-6110-1ca5-199... OK (85212 chars)
Ahmad985_Carter549_a1e1261c-a48c-42f7-ec... OK (86408 chars)
```

## Files Modified

| File | Change |
|------|--------|
| `src/medster/utils/gcs_storage.py` | Added multi-dimensional array handling in `convert_dicom_to_png_from_gcs()` |

## Commit

```
fix: DICOM multi-dimensional array handling for GCS conversion
```

## Lessons Learned

1. **Silent failures in try/except** - Returning `None` without proper error propagation can hide critical bugs
2. **Data format assumptions** - Medical imaging data can have non-standard dimensions
3. **Parity between local/cloud code** - The local `image_utils.py` had this handling but `gcs_storage.py` didn't

## Related Documentation

- `/CLAUDE.md` - Multimodal Analysis Capabilities section
- `/docs/coherent-data.md` - Coherent Data Set structure
- `/src/medster/utils/image_utils.py` - Local DICOM handling (reference implementation)

---

**Fixed:** December 8, 2025
**Impact:** Enables DICOM vision analysis in cloud deployment
