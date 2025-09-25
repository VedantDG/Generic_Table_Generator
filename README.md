## Generic Table Generator

A small, dependency-free utility to render HTML tables from plain JavaScript arrays of objects. It reads an array, derives headers from object keys, and renders a styled, responsive table into the page.

### Features
- Simple API: pass an array of objects and a title
- Auto-generated headers from object keys
- Clean, responsive default styling
- Works with any key names (underscores are converted to spaces and uppercased for headers)
- No build tools or dependencies required

### Project Structure
```text
Generic Table/
├─ generic_table.html   # Demo page and the implementation (inline CSS + JS)
└─ README.md            # This file
```

### Quick Start
1. Open `generic_table.html` directly in a modern browser (Chrome, Edge, Firefox, Safari).
2. You will see two example tables rendered: "Personal Information" and "Employee Data".

### Usage
The core function is `generic_table(arr, title)`. It:
- Creates a wrapped section with a title
- Builds a table where columns are derived from the keys of the first object in `arr`
- Renders each object as a row in the table body
- Appends the section inside the element with id `table`

Minimal example:
```html
<div id="table"></div>

<script>
  var data = [
    { name: "Alice", location: "Pune" },
    { name: "Bob", location: "Bengaluru" }
  ];

  generic_table(data, "Users");
  // Renders a titled table into #table
</script>
```

Example from the demo:
```html
<script>
  var info = [
    { name: "abc", location: "Mumbai" },
    { name: "xyz", location: "Delhi" }
  ];

  var employee = [
    { emp_id: 101, dept: "HR", Salary: 1000000 },
    { emp_id: 102, dept: "IT", Salary: 9000 }
  ];

  generic_table(info, "Personal Information");
  generic_table(employee, "Employee Data");
</script>
```

### Data Requirements and Behavior
- `arr` must be a non-empty array of objects.
- Column headers are taken from `Object.keys(arr[0])`.
- Headers are transformed by replacing underscores with spaces and converting to uppercase (e.g., `emp_id` → `EMP ID`).
- All objects should share the same set of keys for consistent columns.

### Styling
`generic_table.html` includes default CSS for a clean look:
- Header row background, alternating row colors, hover effect
- Padding and subtle shadows
- Responsive layout with full-width table

To customize styles, modify the `<style>` block in `generic_table.html` or move styles to a separate CSS file and update the page to load it via `<link>`.

### Extending the Utility
If you want to evolve this into a reusable module:
- Extract the `generic_table` function into a separate JS file (e.g., `table.js`).
- Export it (for modules) or attach to `window` (for script usage).
- Add optional parameters for:
  - Custom header labels or a key-to-label map
  - Column order control
  - Cell formatters (e.g., currency formatting)
  - Empty-state rendering when `arr` is empty
  - Accessibility enhancements (ARIA attributes, `scope` for headers)

### Browser Support
Works in all modern browsers. No transpilation or polyfills are required for the current implementation.

### Development
There is no build step. Edit `generic_table.html` and refresh the browser.

Suggested improvements for future iterations:
- Input validation and clear error messages for empty arrays
- Optional sorting, filtering, and pagination
- Keyboard navigation and improved accessibility
- Unit tests using a lightweight test runner and DOM environment

### Troubleshooting
- Nothing renders: Ensure the element with id `table` exists and the script runs after it is in the DOM.
- Wrong headers: Confirm the first object in the array has the intended keys and that all rows share those keys.
- Encoding or font issues: Check your browser’s default encoding and the page’s `<meta charset="UTF-8">` tag.

### License
Choose a license appropriate for your needs (e.g., MIT). If you add one, include a `LICENSE` file at the repository root and reference it here.

### Contributing
Contributions are welcome. Please open an issue to discuss proposed changes and submit a pull request with a clear description, before-and-after screenshots (if UI changes), and concise commits.


