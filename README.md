# Cigale

A modern, interactive web-based design tool for creating house layouts using only area measurements (sqm), without needing exact wall-to-wall dimensions.

**Created with Claude (Anthropic)** ✨

## Overview

Area Designer simplifies the process of visualizing home layouts. Instead of measuring every wall and calculating exact dimensions, you can:

- **Input just the area (sqm)** and the width you want
- **Get the height automatically calculated**
- **Create multiple rooms/spaces** on an infinite canvas
- **Resize flexibly** while keeping the area constant
- **Manipulate and export** your complete layout

Perfect for:
- Quick home renovation planning
- Furniture arrangement visualization
- Real estate layout sketching
- Interior design concept development
- Space planning when you only have area information

## Features

### 🎨 Design Canvas
- **Infinite canvas** with grid background for reference
- **4000×4000px workspace** - plenty of space for any layout
- **Dark theme** professional interface optimized for design work
- **Smooth interactions** with real-time feedback

### 📐 Rectangle Management
- **Add rectangles** by specifying area (sqm) and width (m)
- **Locked area resizing** - resize width/height while area stays constant
- **Drag to move** rectangles anywhere on the canvas
- **Individual selection** with visual highlighting
- **Delete** unwanted spaces

### 🖱️ Multi-Selection & Batch Operations
- **Ctrl/Cmd + Click** to select multiple rectangles
- **Drag all selected** rectangles together while maintaining relative positions
- **Delete multiple** spaces at once
- **Visual distinction** between single (pink) and multi-selected (purple) rectangles

### 🔍 Zoom & Pan
- **Zoom buttons** (+ Zoom In / - Zoom Out)
- **Mouse wheel zoom** - scroll up/down to zoom
- **Free panning** - scroll around the canvas when zoomed
- **Zoom range**: 20% to 300%
- **Live zoom indicator** showing current zoom level

### 📊 Real-Time Properties
- **Live dimension overlays** on each rectangle showing:
  - Area (m²)
  - Width (m)
  - Height (m)
- **Right panel properties** displaying:
  - Selected area
  - Dimensions
  - Position coordinates
- **Left panel rectangle list** for quick navigation

### 📁 File Management
- **Save to JSON** - Download your layout as a JSON file with all rectangles, positions, and dimensions
- **Load from JSON** - Restore a previously saved layout perfectly
- **Export to PNG** - Create a shareable image of your design
- **Import from PNG** - Reconstruct layouts from exported PNG files using intelligent cyan rectangle detection

## Quick Start

### 1. Open the App
Simply open `area_designer.html` in any modern web browser. No installation or dependencies required.

### 2. Create Your First Rectangle
1. **Area (sqm)**: Enter the area of your space (e.g., 25 for a 25m² room)
2. **Width (m)**: Enter the width you'd like (e.g., 5)
3. **Click "Add Rectangle"** - the height will be calculated automatically (5m² ÷ 5m = 5m)

### 3. Manipulate & Position
- **Drag** rectangles to move them around
- **Drag the bottom-right handle** to resize while keeping area locked
- **Select rectangles** by clicking them (pink highlight = selected)

### 4. Multi-Select & Batch Move
- Hold **Ctrl (Windows/Linux) or Cmd (Mac)** and click to add rectangles to selection
- Selected rectangles turn purple
- Click and drag any selected rectangle to move them all together

### 5. Export Your Design
- Click **"📥 Export PNG"** button to share as image
- Click **"💾 Save"** to download JSON file for later editing

### 6. Load a Previous Design
- Click **"📂 Open"** to load a saved `.json` file
- Your entire layout is restored exactly as it was

### 7. Import from PNG
- Click **"🖼️ Import Image"** to load a previously exported PNG
- The app automatically detects rectangles and recreates your layout

## Usage Guide

### Workflow Tips

**Creating a House Layout**
1. Start with each room/space as a separate rectangle
2. Use the real area measurements for each space
3. Adjust width/height ratio for how you envision the space
4. Position them relative to each other on the canvas
5. Export when satisfied with your layout

**Resizing While Keeping Area Constant**
- The area is "locked" - resizing one dimension automatically adjusts the other
- Useful for exploring different aspect ratios for the same space
- Example: A 20m² room can be 4m × 5m or 2m × 10m - both have the same area

**Batch Moving Spaces**
- Useful for adjusting overall layout without changing individual positions
- Ctrl/Cmd + Click to select multiple spaces
- Drag to move them as a group

**Saving Your Work**
1. After creating your layout, click **"💾 Save"**
2. A JSON file downloads with your design
3. Later, click **"📂 Open"** and select the JSON file
4. Your layout is restored perfectly with all positions and dimensions preserved

**Sharing Your Design**
1. Create your layout in Cigale
2. Click **"📥 Export PNG"** to create an image
3. Share the PNG with others
4. They can import it with **"🖼️ Import Image"** if they want to continue editing

### Keyboard & Mouse Shortcuts

| Action | Input |
|--------|-------|
| **Select** | Click rectangle |
| **Multi-Select** | Ctrl/Cmd + Click or checkbox |
| **Move** | Drag rectangle |
| **Resize (Locked Area)** | Drag bottom-right handle |
| **Zoom In** | Scroll up or + Button |
| **Zoom Out** | Scroll down or - Button |
| **Pan** | Scroll horizontally/vertically |
| **Delete** | Select + Delete button |
| **Save Layout** | 💾 Save button |
| **Load Layout** | 📂 Open button |
| **Export Image** | 📥 Export PNG button |
| **Import Image** | 🖼️ Import Image button |

## Interface Breakdown

### Left Sidebar
- **DESIGNER Section**: Add/delete rectangles, set area and width
- **ZOOM Section**: Control zoom level, see percentage
- **RECTANGLES Section**: List of all rectangles for quick selection

### Canvas
- Central workspace with grid background
- Click empty space to deselect
- Scroll to pan when zoomed in
- Grid: 30px × 30px squares

### Right Sidebar
- **PROPERTIES Section**: Displays selected rectangle details
  - Area (m²)
  - Width (m)
  - Height (m)
  - Position X/Y (pixels)

## File Formats

### JSON Save Format
When you save your layout, it creates a `.json` file containing:

```json
{
  "version": "1.0",
  "timestamp": "2026-05-14T12:34:56.789Z",
  "rectangles": [
    {
      "id": 1234567890,
      "x": 50,
      "y": 50,
      "width": 312,
      "height": 337,
      "area": 10.5
    }
  ]
}
```

**Preserved data:**
- `x, y` - Position on canvas
- `width, height` - Dimensions in pixels
- `area` - Area in square meters
- `id` - Unique rectangle identifier

### PNG Export Format
Exports a clean PNG with:
- Dark background (#0f1419)
- All rectangles with cyan borders
- Dimension overlays (Area · Width × Height)
- Auto-cropped with 50px padding

### PNG Import
Intelligently detects:
- Cyan-colored rectangle borders (#00d9ff)
- Connected components using flood-fill algorithm
- Bounds and dimensions of each rectangle
- Recreates layout maintaining relative positions

### Built With
- **HTML5** - Structure
- **CSS3** - Styling with CSS variables for theming
- **Vanilla JavaScript** - No dependencies, pure ES6+
- **Canvas API** - For PNG export
- **Custom Grid Background** - Using CSS gradients

### Browser Support
Works on all modern browsers:
- Chrome/Chromium
- Firefox
- Safari
- Edge

### Performance
- Handles 50+ rectangles smoothly
- Zoom and pan optimized for responsiveness
- Efficient DOM updates
- No external dependencies = fast load time

## Design Philosophy

Area Designer was built with a focus on:
- **Simplicity**: Just area and width - that's all you need
- **Intuitive interaction**: Natural drag-and-drop workflow
- **Visual clarity**: Dark theme with high-contrast colors
- **Professional appearance**: Refined typography and spacing
- **No friction**: Everything you need, nothing you don't

## Tips & Best Practices

### For Accurate Layouts
1. **Use real area measurements** from property documents
2. **Estimate reasonable width/height ratios** based on typical room proportions
3. **Cross-reference** with floor plans if available
4. **Export and review** - sometimes sketching it out reveals issues

### For Complex Layouts
1. **Zoom in** (up to 300%) for precise positioning
2. **Use multi-select** to align groups of rooms
3. **Work in sections** - design one area, then move to the next
4. **Export frequently** - keep versions as you iterate

### Color Coding in the App
- **Cyan (#00d9ff)**: Default rectangle borders and text
- **Pink (#ff006e)**: Single selected rectangle
- **Purple (#8338ec)**: Multi-selected rectangles
- **Dark background (#0f1419)**: Professional appearance

## Limitations & Notes

- **Zooming is visual only** - doesn't affect underlying dimensions
- **Area is strictly locked** when resizing - one dimension always adjusts
- **PNG export** captures current viewport bounds with padding
- **Canvas size** is 4000×4000px - sufficient for most layouts
- **Dimensions are in meters (m) and square meters (m²)** - adjust mentally for other units

## Future Enhancement Ideas

Potential features that could be added:
- Undo/redo functionality
- Snap-to-grid option
- Room labels/naming
- Color coding by room type
- SVG export option
- Measurement units toggle (m/ft)
- Grid size customization
- Perimeter calculation
- Duplicate rectangles
- Rotate/flip rectangles
- Cloud sync for layouts
- Collaboration/sharing features

## Credits

**Created by**: Claude (Anthropic)  
**Date**: 2026  
**Purpose**: Simplify house layout design for those who only have area measurements

Built as a practical tool for anyone planning home renovations or furniture arrangements without precise wall-to-wall dimensions.

## License

Free to use and modify. Share and build upon it!

## Support

If you encounter any issues:
1. Try refreshing the page
2. Clear your browser cache
3. Try a different modern browser
4. Check the browser console for any error messages

## Enjoy Designing! 🏡

Start with an area measurement, add your spaces, and create your perfect layout.

---

*Cigale - Making home layout planning simple since 2026.*
