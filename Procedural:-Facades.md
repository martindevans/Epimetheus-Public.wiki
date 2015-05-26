A facade is a flat section of wall, internal or external. Facades are effectively embossed; "stamps" are placed on the facade and remove chunks of material.

Facades are designed with a 2D layout system, elements are laid out on the surface of the facade and eventually elements will place stamps.

# Facade Elements

## All Elements
All elements share certain common properties

 - MinWidth
 	- Numeric value indicating the minimum width of this element (default: 0)
 - MaxWidth
  	- Numeric value indicating the maximum width of this element (default: PositiveInfinity)
 - PreferredWidth
        - The starting width of this element when layout begins (default: Average(MinWidth, MaxWidth))
 - MinHeight
  	- Numeric value indicating the minimum height of this element (default: 0)
 - MaxHeight
	- Numeric value indicating the maximum height of this element (default: PositiveInfinity)
 - PreferredHeight
        - The starting height of this element when layout begins (default: Average(MinWidth, MaxWidth))
 - Margin
 	- Empty space which is always included around this element, has 4 child properties
 	- Left
 		- Numeric value indicating the size of the margin to the left of this element (default: 0)
 	- Right
 		- Numeric value indicating the size of the margin to the right of this element (default: 0)
 	- Top
 		- Numeric value indicating the size of the margin above this element (default: 0)
 	- Bottom
 		- Numeric value indicating the size of the margin below this element (default: 0)
 - Children
 	- Child elements of this element. Usage depends of element type

## Fallback
Layout of elements may fail, when this happens the failure bubbles up until it is caught by a fallback. A fallback will render the first child element which does not fail, If all children fail then a fallback will render nothing.
 	
## Stack
Stacks facades in order

### Properties
 - Orientation
 	- Possible Values: "Horizontal", "Vertical"
 	- Indicates which direction children will be stacked in
 - HorizontalAlignment
 	- Possible Values: "Left", "Right"
 	- Indicates if children will be pressed up against the right or left of this stack (i.e. if spare space will be put on the right, or the left)
 - VerticalAlignment
 	- PossibleValues: "Top", "Bottom"
 	- Indicates if children will be pressed up against the top or the bottom of this stack (i.e. if spare space will be put on the bottom, or the top)
 - Spacing
 	- Possible Values: "None", "Uniform", "Maximize", "Minimize"
 	- Indicates how spacing between nodes should be managed:
 		- None: No space is allowed between elements, if space *must* be inserted the entire stack will not render (search for a fallback)
 		- Uniform: Space between elements will all be the same width (i.e. spare space is uniformly distributed)
 		- Maximize: Space between elements will be maximised, elements will all have their minimum allowed width
 		- Minimize: Space between elements will be minimised, elements will be widened as much as possible to reduce space
 		
## Spacer
Creates empty space between elements

### Properties
 - MinWidth
 	Numeric value indicating the minimum width of this element