## Code Review Exercise

## Issue 1
Problem: The “More Info” controls were built with anchor tags that did not have `href` attributes.
Why it is a problem: Anchor tags are meant for navigation. Using them as popup controls is not semantic HTML and can reduce accessibility and keyboard usability.
Fix: I replaced the anchor tags with `<button type="button">` so they behave like proper interactive controls.

## Issue 2
Problem: Some popup close buttons did not have accessible labels.
Why it is a problem: Screen reader users may only hear “button” and not know that the button closes the popup window.
Fix: I added `aria-label="Close popup window"` and `title="Close popup window"` to the close buttons.

## Issue 3
Problem: The form used visible text in `<span>` elements instead of proper `<label>` elements for inputs.
Why it is a problem: This weakens accessibility because labels are not properly associated with form controls.
Fix: I replaced the span-based labels with `<label for="...">` elements linked to each input by `id`.

## Issue 4
Problem: The form layout used paragraph tags as wrappers for labels and inputs.
Why it is a problem: Paragraph elements are intended for text content, not form layout. This is poor semantic HTML structure.
Fix: I replaced those paragraph wrappers with `<div>` containers.

## Issue 5
Problem: The checkbox question for cat breeds was not grouped semantically.
Why it is a problem: Related form options should be grouped so screen readers can understand them as part of one question.
Fix: I replaced the generic container with a `<fieldset>` and `<legend>` for the breed checkboxes.

## Issue 6
Problem: The submit and reset buttons were placed outside the form.
Why it is a problem: Buttons outside the form may not submit or reset the form correctly.
Fix: I moved the submit and reset buttons inside the `<form>` element.

## Issue 7
Problem: The JavaScript used fragile DOM traversal with multiple `parentElement` calls and included a debug `console.log`.
Why it is a problem: Repeated parent traversal is harder to maintain, and debug logs should not remain in production code.
Fix: I removed the `console.log` and updated the popup code to use cleaner DOM selection with `closest()`.

## Issue 8
Problem: The stylesheet had misspelled custom property names such as “transpaent.”
Why it is a problem: Misspelled variable names reduce readability and make the stylesheet harder to maintain.
Fix: I renamed the variables to clearer names such as `--darker-blue-transparent` and updated their uses.

## Issue 9
Problem: Interactive elements did not have strong keyboard focus styling.
Why it is a problem: Keyboard users need visible focus indicators to know which control is active.
Fix: I added `:focus` styles for buttons, links, inputs, and textareas.

## Issue 10
Problem: The popup overlay did not have a clear stacking order.
Why it is a problem: Without a z-index, overlay content can appear behind other page elements.
Fix: I added a `z-index` value to the popup overlay container.
