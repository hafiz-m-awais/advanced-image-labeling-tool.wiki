# Developer Guide

Guide for developers who want to contribute to or extend the Advanced Image Labeling Tool.

## Architecture Overview

The application follows a modular architecture with clear separation of concerns:

```
src/
├── image_labeling_tool.py      # Main controller/coordinator
├── ui_manager.py              # UI components and styling
├── canvas_manager.py          # Drawing and display logic
├── annotation_manager.py      # Annotation data management
├── event_handler.py           # User interaction handling
├── file_io_manager.py         # Import/export operations
├── menu_manager.py            # Menu system
├── constants.py               # Application constants
└── utils.py                   # Utility functions
```

## Development Setup

### Prerequisites
- Python 3.6+
- Git
- Virtual environment tool

### Setup Steps
```bash
# Clone the repository
git clone https://github.com/hafiz-m-awais/advanced-image-labeling-tool.git
cd advanced-image-labeling-tool

# Create and activate virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac

# Install development dependencies
pip install -r requirements.txt

# Install additional development tools (optional)
pip install black flake8 pytest
```

### Running in Development Mode
```bash
# Run the application
python main.py

# Run with debug output
python main.py --debug
```

## Code Style Guidelines

### Python Style
- Follow PEP 8 guidelines
- Use type hints where appropriate
- Maximum line length: 88 characters
- Use meaningful variable and function names

### Code Organization
- Keep classes focused on single responsibilities
- Use dependency injection where possible
- Add comprehensive docstrings
- Include error handling for all external operations

### Example Code Style
```python
from typing import List, Optional, Tuple

class AnnotationManager:
    """Manages annotation data and operations."""
    
    def create_annotation(
        self, 
        annotation_type: str, 
        coordinates: List[float], 
        label: str,
        color: str = "#FF0000"
    ) -> Optional[dict]:
        """
        Create a new annotation with validation.
        
        Args:
            annotation_type: Type of annotation (point, rectangle, etc.)
            coordinates: List of coordinate values
            label: Label name for the annotation
            color: Hex color code
            
        Returns:
            Dictionary containing annotation data, None if invalid
        """
        try:
            # Implementation here
            pass
        except Exception as e:
            self.logger.error(f"Failed to create annotation: {e}")
            return None
```

## Component Details

### Main Controller (`image_labeling_tool.py`)
- Coordinates all other components
- Manages application lifecycle
- Handles high-level operations

### UI Manager (`ui_manager.py`)
- Creates and manages all UI components
- Handles styling and themes
- Manages layout and responsive design

### Canvas Manager (`canvas_manager.py`)
- Handles image display and rendering
- Manages zoom, pan, and view operations
- Draws annotations on canvas

### Annotation Manager (`annotation_manager.py`)
- Stores and validates annotation data
- Provides CRUD operations for annotations
- Manages annotation selection and editing

## Adding New Features

### Adding a New Annotation Type

1. **Update Constants**
```python
# constants.py
ANNOTATION_TYPES = {
    'point': 'Point',
    'rectangle': 'Rectangle', 
    'circle': 'Circle',
    'polygon': 'Polygon',
    'your_new_type': 'YourNewType'  # Add here
}
```

2. **Extend Canvas Manager**
```python
# canvas_manager.py
def draw_your_new_type(self, annotation_data):
    """Draw your new annotation type."""
    # Implementation for drawing
    pass

def create_your_new_type_handles(self, annotation):
    """Create editing handles for your new type."""
    # Implementation for handles
    pass
```

3. **Update UI Manager**
```python
# ui_manager.py
def create_tools_frame(self):
    # Add button for new tool
    self.your_new_type_btn = tk.Button(
        tools_frame,
        text="Your Tool",
        command=lambda: self.controller.set_tool('your_new_type')
    )
```

### Adding Export Formats

1. **Extend File IO Manager**
```python
# file_io_manager.py
def export_to_your_format(self, annotations, output_path):
    """Export annotations to your custom format."""
    try:
        # Conversion logic here
        with open(output_path, 'w') as f:
            # Write your format
            pass
        return True
    except Exception as e:
        self.logger.error(f"Export failed: {e}")
        return False
```

2. **Update Menu**
```python
# menu_manager.py
export_menu.add_command(
    label="Your Format",
    command=lambda: self.controller.export_annotations('your_format')
)
```

## Testing

### Running Tests
```bash
# Run all tests
python -m pytest tests/

# Run specific test file
python -m pytest tests/test_annotation_manager.py

# Run with coverage
python -m pytest --cov=src tests/
```

### Writing Tests
```python
# tests/test_your_feature.py
import unittest
from src.annotation_manager import AnnotationManager

class TestYourFeature(unittest.TestCase):
    def setUp(self):
        self.manager = AnnotationManager()
    
    def test_your_functionality(self):
        result = self.manager.your_method()
        self.assertEqual(result, expected_value)
```

## Building and Packaging

### Create Executable
```bash
# Install PyInstaller if not already installed
pip install pyinstaller

# Build executable using spec file
pyinstaller build.spec

# Executable will be in dist/ folder
```

### Create Installer
1. Install [[Inno Setup](https://jrsoftware.org/isdl.php)](https://jrsoftware.org/isdl.php)
2. Open `installer_awais.iss`
3. Compile to create Windows installer

### Build Process Overview
```bash
# Complete build process
python -m pytest                    # Run tests
pyinstaller build.spec              # Create executable
iscc installer_awais.iss           # Create installer
```

## Contributing Guidelines

### Before Contributing
1. Check existing [issues](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/issues)
2. Create issue for new features or bugs
3. Fork the repository
4. Create feature branch

### Pull Request Process
1. **Create Branch**
```bash
git checkout -b feature/your-feature-name
```

2. **Make Changes**
- Follow code style guidelines
- Add tests for new functionality
- Update documentation

3. **Test Changes**
```bash
python -m pytest
python main.py  # Manual testing
```

4. **Submit PR**
- Clear description of changes
- Reference related issues
- Include screenshots for UI changes

### Code Review Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass and coverage maintained
- [ ] Documentation updated
- [ ] No breaking changes (or properly documented)
- [ ] Error handling implemented
- [ ] Performance considerations addressed

## Debugging

### Debug Mode
```bash
# Enable debug logging
python main.py --debug
```

### Common Issues
- **Import errors**: Check virtual environment activation
- **UI not responsive**: Verify event loop isn't blocked
- **Memory leaks**: Check for proper cleanup in managers
- **Slow performance**: Profile with cProfile

### Logging