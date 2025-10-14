# Cabinet Label Matching System

## Overview

The Cabinet Label Matching System automatically analyzes cabinet features and generates the most appropriate label based on dimensional analysis, feature detection, and vendor-specific naming conventions. All prefixes and labels are user-configurable through the cabinet label options.

## Cabinet Type Recognition

The system automatically recognizes and labels:

### Base Cabinets
- **Standard Base Cabinets**: Uses configurable base cabinet prefix (default: "BC") + width
- **Drawer Base Cabinets**: Counts drawers and uses drawer base prefix (default: "DB") + width
- **Garbage Base Cabinets**: Detects garbage drawers (>20" height) and uses garbage base prefix (default: "GBG") + width
- **Sink Base Cabinets**: Detects sink base cabinets and uses sink base prefix (default: "SB") + width
- **Spice Cabinets**: Single drawer, no doors, width < 15" uses spice prefix (default: "SPICE") + width

### Wall Cabinets
- **Standard Wall Cabinets**: Uses configurable wall cabinet prefix (default: "WC") + width
- **Microwave Cabinets**: Detects microwave appliances and uses microwave prefix (default: "BMW") + width
- **Oven Cabinets**: Detects oven appliances and uses oven prefix (default: "BOVEN") + height + width
- **Fridge Cabinets**: Detects refrigerator appliances and uses fridge prefix (default: "FRIDGE") + width

### Full Height Cabinets
- **Standard Full Height**: Uses full height prefix (default: "FC") + width + height + depth
- **Full Height Microwave**: Uses full microwave prefix (default: "FMW") + width
- **Full Height Oven**: Uses full oven prefix (default: "FOVEN") + width
- **Full Height Fridge**: Uses full fridge prefix (default: "FRIDGE") + width

### Specialty Cabinets
- **Lazy Susan Cabinets**: Uses lazy susan prefix (default: "LS") + width
- **Corner Cabinets**: Uses corner cabinet prefix (default: "CC") + width
- **Wine Cabinets**: Detects wine appliances and uses wine prefix (default: "WINE")
- **Bookcase Cabinets**: Detects openings ≥18" width and uses bookcase prefix (default: "BCC") + width
- **Panel Dishwasher**: 24" width with hinge bottom >27" height uses panel dishwasher prefix (default: "PNL_DW")

### Filler Elements
- **End Panels**: Width < 5" or depth < 5" uses end panel prefix (default: "EPNL") + width
- **Filler Panels**: Detects "filler" in description and uses filler prefix (default: "FLR") + width
- **D/W Labels**: Flat back with no sides and width < 12" uses D/W prefix (default: "DW") + end panel

## Dimensional Intelligence

### Width-Based Logic
- **Width < 5"**: Automatically labeled as end panel (unless filler)
- **Width < 12"**: Special handling for narrow cabinets
- **Width < 15"**: Spice cabinet detection threshold
- **Width = 24"**: Panel dishwasher detection

### Height-Based Logic
- **Non-Standard Heights**: Automatically adds height to label when ≠ 36" (base) or ≠ standard wall height
- **Full Height Cabinets**: Includes height in label format
- **Height Removal**: Removes existing height suffixes when adding new height

### Depth-Based Logic
- **Depth Threshold**: Configurable depth threshold for showing depth in labels
- **Depth < Threshold**: Shows depth when enabled in user options
- **Depth ≥ Threshold**: Shows depth when enabled in user options
- **Depth = Threshold**: Omits depth from label

## Label Replacement System

The Label Replacement system provides three methods for customizing cabinet labels:

### Method 1: Complete Override
- **Usage**: Enter custom text in "-Label Replacement" custom field
- **Behavior**: Replaces the entire cabinet type prefix while preserving dimensions
- **Example**: "Custom" → "Custom24" (preserves width)
- **Multi-line Labels**: Handles complex multi-line labels by replacing first line only

### Method 2: Prefix Addition
- **Usage**: Enter text ending with "+" in "-Label Replacement" custom field
- **Behavior**: Adds the text as a prefix to the entire label
- **Example**: "Demo+" → "Demo" appears before the full label
- **Multi-line Support**: Adds prefix to first line, maintains existing structure

### Method 3: Suffix Addition
- **Usage**: Enter text starting with "+" in "-Label Replacement" custom field
- **Behavior**: Adds the text as additional information on a new line
- **Example**: "+Special Order" → Adds "Special Order" on new line
- **Integration**: Works with existing label structure

## Special Room Handling

### Bathroom/Powder Room Detection
- **Automatic Detection**: Rooms containing "bath", "powder", "pwdr", or "lav"
- **VB Prefix**: Automatically adds bathroom prefix (default: "VB") to cabinet labels
- **Override Protection**: Only applies when no custom label replacement is used
- **Exclusions**: Does not apply to end panels or fillers

### Room Context Integration
- **Room Awareness**: System knows which room the cabinet is in
- **Component Code**: Integrates with room component codes
- **Custom Field Access**: Accesses room-specific custom fields

## Advanced Features

### Multi-Drawer Handling
- **Drawer Counting**: Automatically counts drawers in cabinet
- **Multiple Drawers**: Combines drawer count with modified drawer base label
- **Garbage Drawers**: Special handling for garbage drawers (>20" height)
- **Sink Base Drawers**: Special handling for sink base multiple drawers

### Appliance Integration
- **Automatic Detection**: Detects appliances in cabinet front
- **Appliance Types**: Dishwasher, microwave, oven, wine cooler, refrigerator
- **Description Analysis**: Analyzes appliance automatic descriptions
- **Case Insensitive**: Handles various naming conventions

### Hardware Analysis
- **Side Panel Detection**: Analyzes left and right side panel types
- **Opening Analysis**: Detects opening widths and types
- **Hinge Analysis**: Analyzes hinge types and heights
- **Door/Drawer Detection**: Distinguishes between doors and drawers

## User Configuration

All prefixes and behaviors are configurable through the cabinet label options:

### Configurable Prefixes
- **Base Cabinet**: BC
- **Wall Cabinet**: WC  
- **Full Height Cabinet**: FC
- **Drawer Base**: DB
- **Sink Base**: SB
- **Garbage Base**: GBG
- **Spice Cabinet**: SPICE
- **Lazy Susan**: LS
- **Corner Cabinet**: CC
- **End Panel**: EPNL
- **Filler**: FLR
- **Microwave**: BMW/FMW
- **Oven**: BOVEN/FOVEN
- **Wine**: WINE
- **Bookcase**: BCC
- **Panel Dishwasher**: PNL_DW
- **Bathroom**: VB

### Configurable Behaviors
- **Depth Threshold**: When to show depth in labels
- **Show Depth**: Whether to include depth in labels
- **Height Thresholds**: Standard heights for different cabinet types
- **Room Detection**: Which room names trigger special handling

## Error Handling

The system includes comprehensive error handling:
- **Nil Safety**: Protection against undefined cabinet properties
- **Type Validation**: Ensures proper data types for all calculations
- **Fallback Systems**: Graceful degradation when properties are missing
- **Dimension Validation**: Ensures valid dimensional calculations
- **Custom Field Protection**: Handles missing or malformed custom fields
