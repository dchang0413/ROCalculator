
# Browser Automation Rules

The configured LLM is strictly text-only.
It does not support image or multimodal inputs.

## Mandatory Playwright Rules

- NEVER call `browser_take_screenshot`.
- NEVER request screenshots or visual inspection.
- NEVER send images to the model.
- NEVER use image-based browser analysis.

## Approved inspection methods

Use the following methods instead:

- `browser_snapshot` for accessibility snapshots.
- `browser_evaluate` for DOM and JavaScript inspection.
- `browser_click` for interactions.
- `browser_type` for text input.
- `browser_navigate` for navigation.
- Browser console and network inspection tools when needed.

For HTML inspection, use JavaScript:

`document.documentElement.outerHTML`

For CSS inspection, use:

`getComputedStyle(element)`

Always return browser findings as text.
If visual inspection seems necessary, explain the limitation and continue with DOM-based analysis.
