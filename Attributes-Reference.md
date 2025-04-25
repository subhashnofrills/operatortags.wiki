<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Operator Tags: Attributes Reference</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This page provides a comprehensive reference for all attributes in the Operator Tags standard.</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Core Attributes</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Basic attributes that provide context and information.</p>
Attribute | Description | Values | Example
-- | -- | -- | --
operator-info | Descriptive information about the element | String | operator-info="product pricing information"
operator-label | Short label for reference | String | operator-label="price-tag"
operator-role | Semantic role of the element | String | operator-role="navigation"
operator-importance | Importance level for AI processing | critical, high, medium, low | operator-importance="high"
operator-version | Version of the operator tag specification | String (semver) | operator-version="1.0.0"

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Usage Examples</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Basic Page Section Control</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div operator-info="company description" operator-access="allow"&gt;
    Our company provides innovative solutions for businesses.
&lt;/div&gt;

&lt;div operator-info="internal strategy" operator-access="deny"&gt;
    Our next product launch is scheduled for Q3 2025.
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Form Field Control</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;form operator-info="contact form"&gt;
    &lt;label for="name"&gt;Name:&lt;/label&gt;
    &lt;input type="text" id="name" operator-can-fill="true" operator-info="user name"&gt;
    
    &lt;label for="email"&gt;Email:&lt;/label&gt;
    &lt;input type="email" id="email" operator-can-fill="true" operator-info="user email" operator-pii="true"&gt;
    
    &lt;label for="cc"&gt;Credit Card:&lt;/label&gt;
    &lt;input type="text" id="cc" operator-can-fill="false" operator-info="credit card" operator-pii="true"&gt;
    
    &lt;button type="submit" operator-can-click="true"&gt;Submit&lt;/button&gt;
&lt;/form&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Must-Read Content</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;operator operator-info="legal disclaimer" operator-must-read="true"&gt;
    The information provided on this website does not constitute professional advice.
    Always consult with a qualified professional before making any decisions.
&lt;/operator&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Conditional Access</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;section operator-access="conditional" operator-must-pay="true" operator-info="premium content"&gt;
    &lt;h2&gt;Premium Analysis&lt;/h2&gt;
    &lt;p&gt;Our in-depth analysis shows that market trends are moving toward...&lt;/p&gt;
&lt;/section&gt;
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Notes</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Attributes can be combined as needed</li><li>More specific attributes take precedence over general ones</li><li>When attributes conflict, the most restrictive should be applied</li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Further Reading</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><a href="Implementation-Guide">Implementation Guide</a></li><li><a href="Best-Practices">Best Practices</a></li><li><a href="Testing-Tools">Testing Tools</a></li></ul># Operator Tags: Attributes Reference

This page provides a comprehensive reference for all attributes in the Operator Tags standard.

## Core Attributes

Basic attributes that provide context and information.

| Attribute | Description | Values | Example |
|-----------|-------------|--------|---------|
| `operator-info` | Descriptive information about the element | String | `operator-info="product pricing information"` |
| `operator-label` | Short label for reference | String | `operator-label="price-tag"` |
| `operator-role` | Semantic role of the element | String | `operator-role="navigation"` |
| `operator-importance` | Importance level for AI processing | critical, high, medium, low | `operator-importance="high"` |
| `operator-version` | Version of the operator tag specification | String (semver) | `operator-version="1.0.0"` |

## Access Control Attributes

Control whether and how AI agents can access your content.

| Attribute | Description | Values | Example |
|-----------|-------------|--------|---------|
| `operator-access` | Basic access permission | allow, deny, conditional | `operator-access="allow"` |
| `operator-must-pay` | Content requires payment | Boolean or details | `operator-must-pay="true"` |
| `operator-must-authenticate` | Requires authentication | Boolean | `operator-must-authenticate="true"` |
| `operator-must-read` | Content must be presented to users | Boolean | `operator-must-read="true"` |
| `operator-access-level` | Required access level | public, registered, premium, admin | `operator-access-level="premium"` |
| `operator-condition` | Custom condition for access | String | `operator-condition="subscription-active"` |

## Interaction Attributes

Define how AI agents can interact with elements.

| Attribute | Description | Values | Example |
|-----------|-------------|--------|---------|
| `operator-can-click` | Whether AI can click the element | Boolean | `operator-can-click="true"` |
| `operator-can-fill` | Whether AI can fill form fields | Boolean | `operator-can-fill="true"` |
| `operator-can-navigate` | Whether AI can navigate to linked resources | Boolean | `operator-can-navigate="true"` |
| `operator-can-select` | Whether AI can select options | Boolean | `operator-can-select="true"` |
| `operator-interaction` | General interaction permissions | none, read, limited, full | `operator-interaction="limited"` |

## Content Control Attributes

Control how your content can be used, shared, or reproduced.

| Attribute | Description | Values | Example |
|-----------|-------------|--------|---------|
| `operator-no-screenshot` | Prevents taking screenshots | Boolean | `operator-no-screenshot="true"` |
| `operator-no-quote` | Prevents quoting the content | Boolean | `operator-no-quote="true"` |
| `operator-no-summarize` | Prevents summarizing the content | Boolean | `operator-no-summarize="true"` |
| `operator-no-translate` | Prevents translation | Boolean | `operator-no-translate="true"` |
| `operator-attribution` | Attribution requirements | String | `operator-attribution="© 2025 Example Inc."` |
| `operator-license` | License information | String | `operator-license="CC-BY-4.0"` |

## Semantic Attributes

Provide contextual understanding for content.

| Attribute | Description | Values | Example |
|-----------|-------------|--------|---------|
| `operator-content-type` | Type of content contained | String | `operator-content-type="product-description"` |
| `operator-language` | Language of the content | ISO language code | `operator-language="en-US"` |
| `operator-sentiment` | Intended sentiment | positive, negative, neutral | `operator-sentiment="positive"` |
| `operator-context` | Additional context | String | `operator-context="financial advice disclaimer"` |
| `operator-entity` | Entity information | String | `operator-entity="organization: Acme Inc."` |

## Privacy Attributes

Specify privacy requirements for content.

| Attribute | Description | Values | Example |
|-----------|-------------|--------|---------|
| `operator-pii` | Indicates presence of PII | Boolean | `operator-pii="true"` |
| `operator-no-store` | Content should not be stored | Boolean | `operator-no-store="true"` |
| `operator-no-process` | Content should not be processed | Boolean | `operator-no-process="true"` |
| `operator-privacy-level` | Privacy sensitivity level | public, low, medium, high, critical | `operator-privacy-level="high"` |
| `operator-data-category` | Category of data | String | `operator-data-category="health"` |

## Usage Examples

### Basic Page Section Control

```html
<div operator-info="company description" operator-access="allow">
    Our company provides innovative solutions for businesses.
</div>

<div operator-info="internal strategy" operator-access="deny">
    Our next product launch is scheduled for Q3 2025.
</div>
```

### Form Field Control

```html
<form operator-info="contact form">
    <label for="name">Name:</label>
    <input type="text" id="name" operator-can-fill="true" operator-info="user name">
    
    <label for="email">Email:</label>
    <input type="email" id="email" operator-can-fill="true" operator-info="user email" operator-pii="true">
    
    <label for="cc">Credit Card:</label>
    <input type="text" id="cc" operator-can-fill="false" operator-info="credit card" operator-pii="true">
    
    <button type="submit" operator-can-click="true">Submit</button>
</form>
```

### Must-Read Content

```html
<operator operator-info="legal disclaimer" operator-must-read="true">
    The information provided on this website does not constitute professional advice.
    Always consult with a qualified professional before making any decisions.
</operator>
```

### Conditional Access

```html
<section operator-access="conditional" operator-must-pay="true" operator-info="premium content">
    <h2>Premium Analysis</h2>
    <p>Our in-depth analysis shows that market trends are moving toward...</p>
</section>
```

## Implementation Notes

- Attributes can be combined as needed
- More specific attributes take precedence over general ones
- When attributes conflict, the most restrictive should be applied

## Further Reading

- [[Implementation Guide](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide)](Implementation-Guide)
- [[Best Practices](https://github.com/subhashnofrills/operatortags/wiki/Best-Practices)](Best-Practices)
- [[Testing Tools](https://github.com/subhashnofrills/operatortags/wiki/Testing-Tools)](Testing-Tools)