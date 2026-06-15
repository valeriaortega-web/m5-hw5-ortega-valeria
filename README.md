# m5-hw5-ortega-valeria

# Accessibility Audit

## Tool Used

- Lighthouse Accessibility Audit

## Issues Found

### Missing Landmark Regions

The website used generic <div> elements for major sections of the page, including the navigation, main content, and footer. 

Fix: Replaced generic containers with semantic HTML elements such as <nav>, <main>, and <footer>.

### Heading Structure

The page contained an <h1> heading followed by multiple <h3> headings, skipping the <h2> level.

Fix: Updated the headings to follow a logical hierarchy by changing the section headings to <h2> elements.

### Form Labels

The contact form relied solely on placeholder text to identify form fields. Placeholders are not a replacement for labels and may not be read consistently by screen readers.

Fix: Added descriptive labels for each form field and associated them with the appropriate input elements.

### Submit Button

The "Send Message" control was created using a <div> element styled as a button. Because a <div> is not inherently interactive, it is not fully accessible to keyboard users or screen readers.

Fix: Replaced the <div> with a semantic <button type="submit"> element.

### Skip Navigation

The page did not provide a way for keyboard users to bypass the navigation menu and move directly to the main content.

Fix: Added a "Skip to Main Content" link to improve keyboard accessibility.

### Decorative Icon

The phone icon in the footer could be announced by screen readers even though it is decorative and does not add meaningful information.

Fix: Marked the icon as decorative so it is ignored by assistive technologies.

### Color Contrast in Nav

The navigation items had low-contrast text, making them difficult to read against the background.

Fix: Changed the text color to white to improve contrast and ensure better readability against the gray background. 

### Color Contrast in Title

The title text was light pink and had low contrast against the black-and-white background image, making it difficult to read.

Fix: Added a solid color background behind the title to improve contrast and ensure the text is clearly readable.

### Color Contrast in Form 

The form title, labels, and button had low contrast against the form background, making them difficult to read.

Fix: Updated the text color to #333 to improve readability and maintain consistency with the rest of the page’s design.
