<html>
<body>
<p>Complete guide to using the Advanced Image Labeling Tool for your annotation workflows.</p>
<h2>Application Interface</h2>
<p>The tool features a modern dark theme with three main panels:</p>
<ul>
<li><strong>Left Panel</strong>: File operations and image list</li>
<li><strong>Center Panel</strong>: Canvas with zoom controls</li>
<li><strong>Right Panel</strong>: Tools, labels, and annotations</li>
</ul>
<h2>Getting Started</h2>
<h3>Loading Images</h3>
<p><strong>Load Single Image:</strong></p>
<ol>
<li>Click "Load Single Image" or use <code>Ctrl+I</code></li>
<li>Select your image file</li>
<li>Image appears in the main canvas</li>
</ol>
<p><strong>Load Image Folder:</strong></p>
<ol>
<li>Click "Load Folder" or use <code>Ctrl+O</code></li>
<li>Select folder containing images</li>
<li>All supported images appear in the left panel</li>
<li>Click any image to switch between them</li>
</ol>
<p><strong>Supported Formats:</strong> JPG, JPEG, PNG, BMP, GIF, TIFF</p>
<h3>Creating Labels</h3>
<p>Labels are required before creating annotations:</p>
<ol>
<li>Click <strong>"Add"</strong> button in the Labels section (or <code>Ctrl+N</code>)</li>
<li>Enter label name (e.g., "person", "car", "background")</li>
<li>Choose label color using the color picker</li>
<li>Label appears in the labels list with the selected color</li>
<li>Click on a label to select it for annotation</li>
</ol>
<p><strong>Label Management:</strong></p>
<ul>
<li><strong>Edit</strong>: Modify label name and color (updates all annotations)</li>
<li><strong>Delete</strong>: Remove label (removes from annotations with confirmation)</li>
</ul>
<h2>Annotation Tools</h2>
<h3>Point Tool</h3>
<ul>
<li><strong>Shortcut</strong>: Press <code>P</code> or select from dropdown</li>
<li><strong>Usage</strong>: Click anywhere on image to place a point</li>
<li><strong>Best for</strong>: Landmark detection, keypoint labeling</li>
</ul>
<h3>Rectangle Tool</h3>
<ul>
<li><strong>Shortcut</strong>: Press <code>R</code> or select from dropdown</li>
<li><strong>Usage</strong>: Click and drag to create rectangles</li>
<li><strong>Minimum Drag</strong>: Small drag distance required (prevents accidental single clicks)</li>
<li><strong>Best for</strong>: Object detection, bounding boxes</li>
</ul>
<h3>Circle Tool</h3>
<ul>
<li><strong>Shortcut</strong>: Press <code>C</code> or select from dropdown</li>
<li><strong>Usage</strong>: Click and drag to create circles (bounding box style)</li>
<li><strong>Minimum Drag</strong>: Small drag distance required</li>
<li><strong>Best for</strong>: Circular objects, regions of interest</li>
</ul>
<h3>Polygon Tool</h3>
<ul>
<li><strong>Shortcut</strong>: Press <code>G</code> or select from dropdown</li>
<li><strong>Usage</strong>:
<ul>
<li>Click to add vertices (minimum 3 required)</li>
<li>Right-click or press <code>Enter</code> to complete</li>
<li>Press <code>Esc</code> to cancel current polygon</li>
</ul>
</li>
<li><strong>Visual Feedback</strong>: Points and lines shown during creation</li>
<li><strong>Best for</strong>: Complex shapes, segmentation masks</li>
</ul>
<h2>Working with Annotations</h2>
<h3>Selecting and Editing</h3>
<p><strong>Select Annotation:</strong></p>
<ul>
<li>Click on annotation in the list (right panel)</li>
<li>Selected annotations show highlighted on canvas</li>
</ul>
<p><strong>Edit Mode:</strong></p>
<ul>
<li>Click "Edit" button or double-click annotation</li>
<li><strong>White handles</strong> appear for vertex manipulation</li>
<li><strong>Drag vertices</strong>: Resize or reshape annotation</li>
<li><strong>Drag edges</strong>: Move entire annotation</li>
<li><strong>Exit</strong>: Click outside annotation or press <code>Esc</code></li>
</ul>
<h3>Annotation Operations</h3>
<p><strong>Delete Annotation:</strong></p>
<ul>
<li>Select annotation and click "Delete" or press <code>Delete</code> key</li>
<li>Confirmation dialog appears</li>
</ul>
<p><strong>Undo/Redo:</strong></p>
<ul>
<li><code>Ctrl+Z</code>: Undo last action (50-step history)</li>
<li><code>Ctrl+Y</code>: Redo undone action</li>
<li>Available from Edit menu or toolbar buttons</li>
</ul>
<h2>Navigation and View</h2>
<h3>Zoom Controls</h3>
<ul>
<li><strong>Mouse Wheel</strong>: Zoom in/out around cursor position</li>
<li><strong>Zoom In/Out Buttons</strong>: Incremental zoom controls</li>
<li><strong>Fit to Window</strong>: Scale image to fit canvas (<code>Ctrl+0</code>)</li>
<li><strong>Reset Zoom</strong>: Return to 100% scale</li>
<li><strong>Zoom Range</strong>: 10% to 500%</li>
</ul>
<h3>Pan Mode</h3>
<ul>
<li><strong>Toggle</strong>: Click "Pan Mode" button or press <code>Space</code></li>
<li><strong>Active</strong>: Cursor changes to hand, drag to move around</li>
<li><strong>Status</strong>: Button shows "ON/OFF" and changes color</li>
</ul>
<h2>File Operations</h2>
<h3>Saving Work</h3>
<p><strong>Individual Files</strong> (<code>Ctrl+S</code>):</p>
<ul>
<li>Saves annotations as <code>[image_name]_annotations.json</code></li>
<li>One file per image in same directory</li>
<li>Includes image path, annotations, labels, and metadata</li>
</ul>
<p><strong>Master Dataset</strong> (<code>Ctrl+Shift+S</code>):</p>
<ul>
<li>Single JSON file containing all annotations</li>
<li>Includes dataset statistics and creation date</li>
<li>Portable format for project sharing</li>
</ul>
<h3>Loading Annotations</h3>
<p><strong>Individual Files</strong> (<code>Ctrl+L</code>):</p>
<ul>
<li>Loads <code>*_annotations.json</code> files from image directories</li>
<li>Automatically matches files to loaded images</li>
</ul>
<p><strong>Master Dataset</strong> (<code>Ctrl+Shift+L</code>):</p>
<ul>
<li>Loads complete dataset from single JSON file</li>
<li>Handles relative and absolute image paths</li>
<li>Shows loading status for found/missing images</li>
</ul>
<h3>Import/Export Formats</h3>
<p><strong>COCO Format Export:</strong></p>
<ul>
<li>Industry standard for machine learning</li>
<li>Converts all annotation types to COCO structure</li>
<li>Includes categories, images, and annotations sections</li>
<li>Points converted to small bounding boxes</li>
<li>Polygons preserved as segmentation data</li>
</ul>
<p><strong>Pascal VOC Export:</strong></p>
<ul>
<li>XML format for each image</li>
<li>Bounding boxes for all annotation types</li>
<li>Polygon data included as additional elements</li>
<li>Compatible with Pascal VOC tools</li>
</ul>
<p><strong>COCO Import:</strong></p>
<ul>
<li>Reads standard COCO JSON files</li>
<li>Creates labels from categories</li>
<li>Converts bounding boxes to rectangles</li>
<li>Handles segmentation as polygons</li>
</ul>
<h2>Keyboard Shortcuts</h2>
<h3>File Operations</h3>

Action | Shortcut
-- | --
Load Single Image | Ctrl+I
Load Folder | Ctrl+O
Save Annotations | Ctrl+S
Save Master Dataset | Ctrl+Shift+S
Load Annotations | Ctrl+L
Load Master Dataset | Ctrl+Shift+L


<h2>Best Practices</h2>
<h3>Workflow Recommendations</h3>
<ol>
<li><strong>Load images first</strong>, then create labels</li>
<li><strong>Use consistent naming</strong> for labels across projects</li>
<li><strong>Select label before annotating</strong> (required step)</li>
<li><strong>Save frequently</strong> - auto-save not implemented</li>
<li><strong>Use appropriate tools</strong> for each annotation type</li>
</ol>
<h3>Quality Control</h3>
<ul>
<li><strong>Zoom in</strong> for precise vertex placement (up to 500%)</li>
<li><strong>Use edit mode</strong> for fine adjustments after creation</li>
<li><strong>Review annotations</strong> in the list panel</li>
<li><strong>Test exports</strong> in your target ML framework</li>
<li><strong>Check polygon completion</strong> - ensure all vertices are captured</li>
</ul>
<h3>Performance Tips</h3>
<ul>
<li><strong>Close large projects</strong> when switching between datasets</li>
<li><strong>Use master datasets</strong> for projects with many images</li>
<li><strong>Work with reasonable image sizes</strong> (&lt; 4K resolution recommended)</li>
<li><strong>Batch similar annotations</strong> to improve efficiency</li>
</ul>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<p><strong>"No Label Selected" Warning:</strong></p>
<ul>
<li>You must select a label before creating annotations</li>
<li>Click on a label in the Labels list to select it</li>
</ul>
<p><strong>Rectangle/Circle Won't Create:</strong></p>
<ul>
<li>Minimum drag distance required for these tools</li>
<li>Make sure to drag, not just click</li>
</ul>
<p><strong>Polygon Won't Complete:</strong></p>
<ul>
<li>Need minimum 3 vertices</li>
<li>Right-click or press <code>Enter</code> to finish</li>
<li>Press <code>Esc</code> to cancel and start over</li>
</ul>
<p><strong>Image Won't Load:</strong></p>
<ul>
<li>Check file format is supported</li>
<li>Ensure file isn't corrupted or locked by another program</li>
</ul>
<p><strong>Annotations Not Visible:</strong></p>
<ul>
<li>Check if annotation color is too similar to background</li>
<li>Try zooming in to see small annotations</li>
<li>Verify the annotation was actually created (check list panel)</li>
</ul>
<h3>Performance Issues</h3>
<p><strong>Slow Response:</strong></p>
<ul>
<li>Close other applications to free memory</li>
<li>Work with smaller images if possible</li>
<li>Restart application if it becomes unresponsive</li>
</ul>
<p><strong>Large File Handling:</strong></p>
<ul>
<li>Master datasets with 100+ images may load slowly</li>
<li>Consider splitting very large projects</li>
<li>Use individual annotation files for better performance</li>
</ul>
<p>For additional help, see the <a href="https://claude.ai/chat/Developer-Guide">Developer Guide</a> or <a href="https://github.com/hafiz-m-awais/advanced-image-labeling-tool/issues">create an issue</a>.</p></body></html><!--EndFragment-->
</body>
</html>
Complete guide to using the Advanced Image Labeling Tool for your annotation workflows.

## Application Interface

The tool features a modern dark theme with three main panels:
- **Left Panel**: File operations and image list
- **Center Panel**: Canvas with zoom controls
- **Right Panel**: Tools, labels, and annotations

## Getting Started

### Loading Images

**Load Single Image:**
1. Click "Load Single Image" or use `Ctrl+I`
2. Select your image file
3. Image appears in the main canvas

**Load Image Folder:**
1. Click "Load Folder" or use `Ctrl+O`
2. Select folder containing images
3. All supported images appear in the left panel
4. Click any image to switch between them

**Supported Formats:** JPG, JPEG, PNG, BMP, GIF, TIFF

### Creating Labels

Labels are required before creating annotations:

1. Click **"Add"** button in the Labels section (or `Ctrl+N`)
2. Enter label name (e.g., "person", "car", "background")
3. Choose label color using the color picker
4. Label appears in the labels list with the selected color
5. Click on a label to select it for annotation

**Label Management:**
- **Edit**: Modify label name and color (updates all annotations)
- **Delete**: Remove label (removes from annotations with confirmation)

## Annotation Tools

### Point Tool
- **Shortcut**: Press `P` or select from dropdown
- **Usage**: Click anywhere on image to place a point
- **Best for**: Landmark detection, keypoint labeling

### Rectangle Tool
- **Shortcut**: Press `R` or select from dropdown
- **Usage**: Click and drag to create rectangles
- **Minimum Drag**: Small drag distance required (prevents accidental single clicks)
- **Best for**: Object detection, bounding boxes

### Circle Tool
- **Shortcut**: Press `C` or select from dropdown
- **Usage**: Click and drag to create circles (bounding box style)
- **Minimum Drag**: Small drag distance required
- **Best for**: Circular objects, regions of interest

### Polygon Tool
- **Shortcut**: Press `G` or select from dropdown
- **Usage**: 
  - Click to add vertices (minimum 3 required)
  - Right-click or press `Enter` to complete
  - Press `Esc` to cancel current polygon
- **Visual Feedback**: Points and lines shown during creation
- **Best for**: Complex shapes, segmentation masks

## Working with Annotations

### Selecting and Editing

**Select Annotation:**
- Click on annotation in the list (right panel)
- Selected annotations show highlighted on canvas

**Edit Mode:**
- Click "Edit" button or double-click annotation
- **White handles** appear for vertex manipulation
- **Drag vertices**: Resize or reshape annotation
- **Drag edges**: Move entire annotation
- **Exit**: Click outside annotation or press `Esc`

### Annotation Operations

**Delete Annotation:**
- Select annotation and click "Delete" or press `Delete` key
- Confirmation dialog appears

**Undo/Redo:**
- `Ctrl+Z`: Undo last action (50-step history)
- `Ctrl+Y`: Redo undone action
- Available from Edit menu or toolbar buttons

## Navigation and View

### Zoom Controls
- **Mouse Wheel**: Zoom in/out around cursor position
- **Zoom In/Out Buttons**: Incremental zoom controls
- **Fit to Window**: Scale image to fit canvas (`Ctrl+0`)
- **Reset Zoom**: Return to 100% scale
- **Zoom Range**: 10% to 500%

### Pan Mode
- **Toggle**: Click "Pan Mode" button or press `Space`
- **Active**: Cursor changes to hand, drag to move around
- **Status**: Button shows "ON/OFF" and changes color

## File Operations

### Saving Work

**Individual Files** (`Ctrl+S`):
- Saves annotations as `[image_name]_annotations.json`
- One file per image in same directory
- Includes image path, annotations, labels, and metadata

**Master Dataset** (`Ctrl+Shift+S`):
- Single JSON file containing all annotations
- Includes dataset statistics and creation date
- Portable format for project sharing

### Loading Annotations

**Individual Files** (`Ctrl+L`):
- Loads `*_annotations.json` files from image directories
- Automatically matches files to loaded images

**Master Dataset** (`Ctrl+Shift+L`):
- Loads complete dataset from single JSON file
- Handles relative and absolute image paths
- Shows loading status for found/missing images

### Import/Export Formats

**COCO Format Export:**
- Industry standard for machine learning
- Converts all annotation types to COCO structure
- Includes categories, images, and annotations sections
- Points converted to small bounding boxes
- Polygons preserved as segmentation data

**Pascal VOC Export:**
- XML format for each image
- Bounding boxes for all annotation types
- Polygon data included as additional elements
- Compatible with Pascal VOC tools

**COCO Import:**
- Reads standard COCO JSON files
- Creates labels from categories
- Converts bounding boxes to rectangles
- Handles segmentation as polygons

## Keyboard Shortcuts

### File Operations
| Action | Shortcut |
|--------|----------|
| Load Single Image | `Ctrl+I` |
| Load Folder | `Ctrl+O` |
| Save Annotations | `Ctrl+S` |
| Save Master Dataset | `Ctrl+Shift+S` |
| Load Annotations | `Ctrl+L` |
| Load Master Dataset | `Ctrl+Shift+L` |

### Editing
| Action | Shortcut |
|--------|----------|
| Add Label | `Ctrl+N` |
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Y` |
| Delete Selected | `Delete` |

### Tools & Navigation
| Action | Shortcut |
|--------|----------|
| Point Tool | `P` |
| Rectangle Tool | `R` |
| Circle Tool | `C` |
| Polygon Tool | `G` |
| Cancel Drawing | `Esc` |
| Complete Polygon | `Enter` |

## Best Practices

### Workflow Recommendations
1. **Load images first**, then create labels
2. **Use consistent naming** for labels across projects
3. **Select label before annotating** (required step)
4. **Save frequently** - auto-save not implemented
5. **Use appropriate tools** for each annotation type

### Quality Control
- **Zoom in** for precise vertex placement (up to 500%)
- **Use edit mode** for fine adjustments after creation
- **Review annotations** in the list panel
- **Test exports** in your target ML framework
- **Check polygon completion** - ensure all vertices are captured

### Performance Tips
- **Close large projects** when switching between datasets
- **Use master datasets** for projects with many images
- **Work with reasonable image sizes** (< 4K resolution recommended)
- **Batch similar annotations** to improve efficiency

## Troubleshooting

### Common Issues

**"No Label Selected" Warning:**
- You must select a label before creating annotations
- Click on a label in the Labels list to select it

**Rectangle/Circle Won't Create:**
- Minimum drag distance required for these tools
- Make sure to drag, not just click

**Polygon Won't Complete:**
- Need minimum 3 vertices
- Right-click or press `Enter` to finish
- Press `Esc` to cancel and start over

**Image Won't Load:**
- Check file format is supported
- Ensure file isn't corrupted or locked by another program

**Annotations Not Visible:**
- Check if annotation color is too similar to background
- Try zooming in to see small annotations
- Verify the annotation was actually created (check list panel)

### Performance Issues

**Slow Response:**
- Close other applications to free memory
- Work with smaller images if possible
- Restart application if it becomes unresponsive

**Large File Handling:**
- Master datasets with 100+ images may load slowly
- Consider splitting very large projects
- Use individual annotation files for better performance

For additional help, see the [[Developer Guide](https://claude.ai/chat/Developer-Guide)](Developer-Guide) or [[create an issue](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/issues)](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/issues).