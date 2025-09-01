# Advanced Image Labeling Tool Wiki

Welcome to the Advanced Image Labeling Tool documentation. This professional desktop application is designed for computer vision annotation workflows with a modern interface and comprehensive export capabilities.

## Quick Links

- **[Installation Guide](Installation-Guide)** - Get started with the tool
- **[User Manual](User-Manual)** - Complete usage instructions
- **[Developer Guide](Developer-Guide)** - Contributing and development setup

## Architecture Overview

The application follows a modular architecture with clean separation of concerns:

- **`ImageLabelingTool`** - Main controller coordinating all components
- **`UIManager`** - Handles UI creation, styling, and dark theme
- **`CanvasManager`** - Manages drawing, zooming, panning, and display
- **`AnnotationManager`** - Stores and validates annotation data with undo/redo
- **`FileIOManager`** - Handles JSON, COCO, and Pascal VOC import/export
- **`MenuManager`** - Creates menu system with keyboard shortcuts
- **`EventHandler`** - Manages all mouse, keyboard, and UI events

## Key Features

### Annotation Capabilities
- **Point Annotations**: Precise landmark marking
- **Rectangle Annotations**: Bounding box detection with minimum drag requirement
- **Circle Annotations**: Circular region marking
- **Polygon Annotations**: Complex shape outlining with vertex editing

### Professional Interface
- **Modern Dark Theme**: Colors defined in `constants.py`
- **Zoom & Pan**: Mouse wheel zooming, pan mode with visual feedback
- **Edit Mode**: Vertex-level editing with white handles for precision
- **Undo/Redo**: 50-step history with `Ctrl+Z`/`Ctrl+Y`

### Export Formats
- **Custom JSON**: Complete annotation data with metadata
- **COCO Format**: Industry standard for machine learning
- **Pascal VOC**: XML format with polygon support

## Technical Specifications

- **Language**: Python 3.6+
- **UI Framework**: Tkinter with PIL for image handling
- **Image Formats**: JPG, PNG, BMP, GIF, TIFF
- **Zoom Range**: 10% to 500% with smooth scaling
- **Undo History**: 50 operations (configurable in `DEFAULTS`)

## System Requirements

- **Operating System**: Windows 7/8/10/11 (64-bit)
- **Memory**: 4GB RAM minimum, 8GB recommended
- **Storage**: 100MB for installation
- **Python**: 3.6+ (for source installation only)

## Getting Help

- **Issues**: [Report bugs or request features](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/issues)
- **Source Code**: [GitHub Repository](https://github.com/hafiz-m-awais/advanced-image-labeling-tool)

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/blob/main/LICENSE.txt) file for details.