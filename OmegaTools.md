# Tools Available to Omega

Omega is equipped with a set of tools that enable it to interact with napari, search for images, and more. Tools are automatically selected by the LLM based on your request.

---

## Napari Tools

These tools give Omega direct access to the napari viewer and its layers.

### NapariViewerControlTool
Control and adjust parameters of the napari viewer: manipulate layers (images, labels, points, tracks, shapes, meshes), change viewer settings, and perform operations on layer data.

**Example prompts:**
- "Switch the viewer to 3D mode"
- "Rename the selected layer to 'nuclei'"
- "Change the colormap of the first layer to 'magma'"

### NapariViewerExecutionTool
Execute arbitrary Python code with access to the napari viewer instance and its layers. Used for tasks that require custom processing, transformations, or analysis.

**Example prompts:**
- "Downscale the image by a factor of 3"
- "Split the two channels into separate layers"
- "Compute the mean intensity of each label"

### NapariViewerQueryTool
Query information about the viewer's state, its layers, and their contents. Returns concise answers without modifying the viewer.

**Example prompts:**
- "How many layers are in the viewer?"
- "What are the dimensions of the image on layer 0?"
- "How many channels does this image have?"

### NapariWidgetMakerTool
Generate interactive [magicgui](https://pyapp-kit.github.io/magicgui/) widgets for napari. Widgets take layers as input, expose parameters, and return new layers.

**Example prompts:**
- "Make a Gaussian blur widget with a sigma parameter"
- "Create a widget to blend two images"
- "Make an image sharpening filter widget with relevant parameters"

### NapariFileOpenTool
Open image files in napari from local file paths or URLs. Supports common formats (TIFF, PNG, JPEG, Zarr, etc.).

**Example prompts:**
- "Open this file: https://example.com/cells.tif"
- "Open the file at /home/user/data/image.tif"

### NapariViewerVisionTool
Use vision-capable LLM models to analyze what is visible on the viewer's canvas or on a specific layer. Helps determine next steps for processing or analysis.

**Example prompts:**
- "What do you see in the current view?"
- "Count the bright spots in this image"
- "Describe the structures visible in this microscopy image"

**Note:** This tool is only available when a vision-capable model is configured.

### CellAndNucleiSegmentationTool
Specialized tool for segmenting cells and nuclei using three algorithms:

| Algorithm | Description | Dependencies |
|-----------|-------------|--------------|
| **Cellpose** | Deep learning-based cell segmentation (cyto, cyto2, cyto3, nuclei models) | `cellpose` (auto-installed on first use) |
| **StarDist** | Star-convex polygon-based nucleus detection (versatile_fluo, versatile_he models) | `stardist` (auto-installed on first use) |
| **Classic** | Threshold-based segmentation (Otsu, Li, Triangle, Yen, Isodata, Mean, Minimum) -- fast, no GPU | None (built-in) |

**Example prompts:**
- "Segment the nuclei using Cellpose"
- "Use StarDist to detect cells in this fluorescence image"
- "Segment the image using the classic method"

See [[Segmentation Tools|SegmentationTool]] for more details.

### ImageDenoisingTool
Denoise images using the [Aydin](https://github.com/royerlab/aydin) library. Supports multiple denoising algorithms.

**Example prompts:**
- "Denoise this image"
- "Remove noise from the selected layer"

**Note:** Not available on Apple Silicon (M1/M2/M3) due to Aydin compatibility.

---

## Image Search Tool

### WebImageSearchTool
Search the web for images and open them directly in napari.

**Example prompts:**
- "Open a photo of Albert Einstein in napari"
- "Find 5 images of cell mitosis and open them"

---

## Built-in Web Search

Some LLM models support a built-in web search capability. When enabled via the "Web search tool" checkbox in the settings, models that support this feature can search the web natively as part of their reasoning. This is not a separate tool but a model-level feature.

---

## Summary

| Tool | Always available? |
|------|-------------------|
| NapariViewerControlTool | Yes |
| NapariViewerExecutionTool | Yes |
| NapariViewerQueryTool | Yes |
| NapariWidgetMakerTool | Yes |
| NapariFileOpenTool | Yes |
| WebImageSearchTool | Yes |
| CellAndNucleiSegmentationTool | Yes |
| NapariViewerVisionTool | Only with vision-capable models |
| ImageDenoisingTool | Not on Apple Silicon |
| Built-in Web Search | Only with models that support it |

---

## External Tools (Plugin Extensibility)

External Python packages can register additional tools for Omega via [entry points](https://packaging.python.org/en/latest/specifications/entry-points/). Any class that subclasses `BaseOmegaTool` and is declared under the `napari_chatgpt.tools` entry point group will be discovered and loaded automatically on startup.

See [[Extending Omega|Extensibility]] for full details and examples.

---

## How Tool Selection Works

Omega automatically selects the appropriate tool based on your request. You don't need to specify which tool to use -- just describe what you want in natural language. If Omega uses the wrong tool, you can guide it by being more specific in your prompt. For example:

- "Use the segmentation tool to segment the nuclei" (directs to CellAndNucleiSegmentationTool)
- "Make a widget for..." (directs to NapariWidgetMakerTool)
