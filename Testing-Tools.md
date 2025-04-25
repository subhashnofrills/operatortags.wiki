# Testing Tools for Operator Tags

This page provides information about tools to help you test, validate, and visualize your Operator Tags implementation.

## Overview

We offer several Playwright-based testing tools to help you:

1. **Identify and highlight** elements with Operator Tags
2. **Interact with tagged elements** to test behavior
3. **Fill out forms** with operator-can-fill attributes
4. **Validate** your implementation against the specification

## Installation

These tools require Node.js and Playwright. To install the dependencies:

```bash
# Install Node.js first if you don't have it
# Then install Playwright
npm install playwright
```

## 1. Highlighting Tool

The highlighting tool (`playwright-highlight-operator-tags.js`) helps you visualize elements with operator tags on your website.

### Usage

```bash
# Basic usage - highlights all operator tags
node playwright-highlight-operator-tags.js https://your-website.com

# Filter by specific attribute
node playwright-highlight-operator-tags.js https://your-website.com operator-access

# Filter by specific attribute and value
node playwright-highlight-operator-tags.js https://your-website.com operator-access deny
```

### Features

- Visually highlights elements with operator tags
- Creates badges showing the operator attributes
- Provides console output with statistics on tag usage
- Lets you explore the page to see highlighted elements

### Example Output

```
Found 27 elements with operator tags
Breakdown by attribute type:
{
  'operator-info': 20,
  'operator-access': 15,
  'operator-no-screenshot': 3,
  'operator-must-read': 2
}
Elements have been highlighted on the page.
Press Enter to exit...
```

## 2. Interactive Clicking Tool

The interactive tool (`playwright-operator-interactive.js`) allows you to not only highlight elements but also interactively click on them to test behavior.

### Usage

```bash
# Basic usage with interactive clicking
node playwright-operator-interactive.js https://your-website.com

# Focus on elements with operator-can-click="true"
node playwright-operator-interactive.js https://your-website.com operator-can-click true

# Disable interactive mode (highlighting only)
node playwright-operator-interactive.js https://your-website.com --no-click
```

### Features

- Highlights elements with operator tags
- Allows you to select elements by clicking on them
- Provides a control panel with options:
  - Click the selected element
  - Show all tagged elements
  - Exit interactive mode
- Simulates how an AI agent might interact with your site

### How to Use

1. Run the tool with your website URL
2. Click on any highlighted element to select it (it will turn blue)
3. Use the control panel buttons to interact with the element
4. Click "Exit Interactive Mode" when finished

## 3. Form Filling Tool

The form filling tool (`playwright-operator-typing.js`) is specialized for testing input fields with operator tags, particularly those with the `operator-can-fill` attribute.

### Usage

```bash
# Test elements with operator-can-fill="true"
node playwright-operator-typing.js https://your-website.com

# Test all input elements regardless of operator tags
node playwright-operator-typing.js https://your-website.com "" ""

# Test elements with specific attributes
node playwright-operator-typing.js https://your-website.com operator-access allow
```

### Features

- Identifies and highlights form fields
- Differentiates between fillable and non-fillable fields
- Provides a control panel with advanced options:
  - Type custom text into selected elements
  - Fill all fields simultaneously
  - Generate context-aware random data
  - Clear all fields
  - Submit forms
- Tests how AI agents might interact with your forms

### How to Use

1. Run the tool with your website URL
2. Click on any highlighted input element to select it
3. Enter text in the "Text to Type" field
4. Use the control panel buttons to interact with the forms
5. Try the "Generate Random Data" feature to automatically fill appropriate data based on field types

## Validation Tool (Coming Soon)

We're developing a validation tool that will check your implementation against the Operator Tags specification and report any issues or recommendations.

Features will include:
- Compliance checking
- Best practices suggestions
- Accessibility compatibility assessment
- Performance impact analysis

## Custom Testing

You can also extend these tools or create your own tests using the Playwright API. Here's a simple example:

```javascript
const { chromium } = require('playwright');

async function testOperatorTags(url) {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(url);
  
  // Find elements with operator-access="deny"
  const restrictedElements = await page.$$('[operator-access="deny"]');
  console.log(`Found ${restrictedElements.length} restricted elements`);
  
  // Test other operator tags as needed
  
  await browser.close();
}

testOperatorTags('https://your-website.com');
```

## Getting Help

If you encounter issues with the testing tools:

1. Check you have the latest version of Node.js and Playwright
2. Ensure your website is accessible and doesn't have CORS restrictions
3. Post in the [[GitHub Discussions](https://github.com/OperatorTags/operator-tags/discussions)](https://github.com/OperatorTags/operator-tags/discussions) for community support

## Contributing

We welcome contributions to improve these testing tools. If you have ideas or improvements:

1. Fork the repository
2. Make your changes
3. Submit a pull request

See the [[Contributing](https://github.com/subhashnofrills/operatortags/wiki/Contributing)](Contributing) page for more details.

## Download

All testing tools are available in the [[GitHub repository](https://github.com/OperatorTags/operator-tags)](https://github.com/OperatorTags/operator-tags).