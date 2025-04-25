# Getting Started with Operator Tags

This guide will help you quickly implement Operator Tags on your website and start controlling how AI agents interact with your content.

## Basic Implementation

The simplest way to start using Operator Tags is to add attributes to your HTML elements. There are three main ways to implement the standard:

### 1. HTML Attributes

Add `operator-` attributes directly to your HTML elements:

```html
<div operator-info="product description" operator-access="allow">
    Our product is designed to provide maximum efficiency while minimizing environmental impact.
</div>

<div operator-info="internal notes" operator-access="deny">
    Profit margin: 45%, Competitor pricing: $499
</div>
```

### 2. Custom Element

Use the dedicated `<operator>` element for standalone information:

```html
<operator operator-info="disclaimer" operator-must-read="true">
    The information provided is for general informational purposes only and should not be considered as professional advice.
</operator>
```

### 3. HTTP Headers

For page-wide settings, use HTTP headers:

```
Operator-Access: allow
Operator-No-Screenshot: true
Operator-Privacy-Level: medium
```

## 5-Minute Quick Start

Here's how to implement basic Operator Tags on your website in 5 minutes:

1. **Identify content sections** that need AI controls
2. **Add basic attributes**:
   - `operator-info`: Descriptive information about the element
   - `operator-access`: Control whether AI can access the content ("allow", "deny", or "conditional")
3. **Test your implementation** using our [testing tools](Testing-Tools)

### Example: Basic Page with Operator Tags

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website with Operator Tags</title>
</head>
<body>
    <header>
        <h1 operator-info="site title" operator-access="allow">My Company</h1>
        <nav operator-info="main navigation" operator-access="allow">
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">Products</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section operator-info="public product info" operator-access="allow">
            <h2>Our Products</h2>
            <p>We offer high-quality solutions for your needs.</p>
        </section>

        <section operator-info="pricing information" operator-access="allow">
            <h2>Pricing</h2>
            <p>Our product costs $199 per month.</p>
        </section>

        <section operator-info="internal strategy" operator-access="deny">
            <h2>Internal Notes</h2>
            <p>We plan to increase prices by 10% next quarter.</p>
        </section>
    </main>

    <footer operator-info="page footer" operator-access="allow">
        <p>&copy; 2025 My Company</p>
    </footer>
</body>
</html>
```

## Key Attributes to Start With

These core attributes provide a good foundation:

| Attribute | Description | Example |
|-----------|-------------|---------|
| `operator-info` | Describes content purpose | `operator-info="product description"` |
| `operator-access` | Controls AI access | `operator-access="allow"` |
| `operator-must-read` | Content must be presented | `operator-must-read="true"` |
| `operator-no-quote` | Prevents quoting | `operator-no-quote="true"` |
| `operator-no-screenshot` | Prevents screenshots | `operator-no-screenshot="true"` |

## Next Steps

After implementing basic Operator Tags, you can:

1. Explore [more advanced attributes](Attributes-Reference)
2. Review [best practices](Best-Practices) for implementation
3. Test your implementation with our [testing tools](Testing-Tools)
4. Check out [common use cases](Use-Cases) for inspiration

## Need Help?

- Join our [community discussions](https://github.com/OperatorTags/operator-tags/discussions)
- Check the [FAQs](FAQs)
- Report issues on [GitHub](https://github.com/OperatorTags/operator-tags/issues)