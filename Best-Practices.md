# Best Practices for Operator Tags

This guide provides recommended best practices for implementing Operator Tags effectively across different types of websites and applications.

## General Best Practices

### 1. Be Explicit with Access Controls

Always be explicit about access permissions rather than relying on default behavior:

```html
<!-- Good: Explicitly allow access -->
<div operator-access="allow">
    Public information that AI can process.
</div>

<!-- Good: Explicitly deny access -->
<div operator-access="deny">
    Sensitive information that AI should not process.
</div>

<!-- Avoid: Unclear permissions -->
<div>
    Content with ambiguous access permissions.
</div>
```

### 2. Use Specific Descriptive Information

Provide clear, specific descriptions in the `operator-info` attribute:

```html
<!-- Good: Specific description -->
<div operator-info="quarterly financial results table">
    <!-- Financial data -->
</div>

<!-- Avoid: Vague description -->
<div operator-info="data">
    <!-- Financial data -->
</div>
```

### 3. Apply Tags at Appropriate Levels

Apply tags to container elements when appropriate to avoid excessive tagging:

```html
<!-- Good: Container-level tagging -->
<section operator-access="allow" operator-info="company history">
    <h2>Our History</h2>
    <p>Founded in 2010, our company has...</p>
    <p>In 2015, we expanded to international markets...</p>
</section>

<!-- Avoid: Excessive tagging -->
<section>
    <h2 operator-access="allow" operator-info="company history heading">Our History</h2>
    <p operator-access="allow" operator-info="company founding">Founded in 2010, our company has...</p>
    <p operator-access="allow" operator-info="company expansion">In 2015, we expanded to international markets...</p>
</section>
```

### 4. Prioritize Critical Elements

Focus on tagging the most important elements first:

1. **Sensitive information** that should be protected
2. **Must-read content** like disclaimers or notices
3. **Interactive elements** like buttons and forms
4. **Structural elements** that provide context

### 5. Be Consistent with Naming Conventions

Use consistent naming patterns in your attributes:

```html
<!-- Good: Consistent naming pattern -->
<div operator-info="product description">...</div>
<div operator-info="product specifications">...</div>
<div operator-info="product reviews">...</div>

<!-- Avoid: Inconsistent naming -->
<div operator-info="description of product">...</div>
<div operator-info="specs">...</div>
<div operator-info="what users think">...</div>
```

### 6. Use Appropriate Privacy Controls

Be thorough with privacy protections for sensitive data:

```html
<!-- Good: Comprehensive privacy protection -->
<div operator-pii="true" 
     operator-privacy-level="high" 
     operator-no-store="true"
     operator-data-category="financial">
    Account number: **** **** **** 1234
</div>

<!-- Avoid: Insufficient privacy protection -->
<div operator-pii="true">
    Account number: **** **** **** 1234
</div>
```

### 7. Test Your Implementation

Regularly test your implementation using the provided testing tools:

1. Use the highlighting tool to visualize your tags
2. Test interactive elements with the clicking tool
3. Verify form fields with the typing tool

## Industry-Specific Best Practices

### E-commerce

E-commerce sites should focus on these practices:

1. **Product Information**: Mark product details, images, and pricing as accessible
   ```html
   <div operator-access="allow" operator-info="product details">
       <h1>Product Name</h1>
       <p>Product description...</p>
       <p>Price: $99.99</p>
   </div>
   ```

2. **Internal Business Data**: Protect pricing strategies, margins, and inventory levels
   ```html
   <div operator-access="deny" operator-info="internal pricing strategy">
       <p>Cost: $50, Target margin: 50%</p>
       <p>Minimum acceptable price: $79.99</p>
   </div>
   ```

3. **Interactive Elements**: Enable AI to interact with shopping functions
   ```html
   <button operator-can-click="true" operator-info="add to cart button">
       Add to Cart
   </button>
   ```

4. **Product Images**: Prevent unauthorized use while allowing viewing
   ```html
   <div operator-access="allow" operator-no-screenshot="true" operator-info="product images">
       <img src="product1.jpg" alt="Product view">
       <img src="product2.jpg" alt="Product side view">
   </div>
   ```

5. **Customer Reviews**: Allow access but protect reviewer privacy
   ```html
   <div operator-access="allow" operator-info="customer reviews">
       <div operator-privacy-level="medium">
           <p>★★★★☆ Great product! - J.S.</p>
       </div>
   </div>
   ```

### Healthcare

Healthcare sites should implement these practices:

1. **Medical Disclaimers**: Mark important disclaimers as must-read
   ```html
   <div operator-must-read="true" operator-info="medical disclaimer">
       <p>This information is not a substitute for professional medical advice.</p>
   </div>
   ```

2. **General Health Information**: Allow access to educational content
   ```html
   <div operator-access="allow" operator-info="health education">
       <h2>Understanding Diabetes</h2>
       <p>Diabetes is a condition that affects how your body uses blood sugar...</p>
   </div>
   ```

3. **Patient Information**: Protect all patient data
   ```html
   <div operator-access="deny" operator-pii="true" operator-privacy-level="critical">
       <p>Patient ID: 12345</p>
       <p>Medical Record Number: 678901</p>
   </div>
   ```

4. **Medical Forms**: Control which fields AI can fill
   ```html
   <form operator-info="patient intake form">
       <input type="text" operator-can-fill="true" operator-info="patient name">
       <input type="date" operator-can-fill="true" operator-info="date of birth">
       <input type="text" operator-can-fill="false" operator-info="insurance number">
   </form>
   ```

5. **Treatment Information**: Prevent summary or translation of critical information
   ```html
   <div operator-no-summarize="true" operator-no-translate="true" operator-info="medication instructions">
       <p>Take one tablet by mouth twice daily with food.</p>
   </div>
   ```

### Financial Services

Financial websites should follow these practices:

1. **Disclaimers and Disclosures**: Mark as must-read
   ```html
   <div operator-must-read="true" operator-info="investment disclaimer">
       <p>Past performance is not indicative of future results. All investments involve risk.</p>
   </div>
   ```

2. **Public Market Data**: Allow access to general market information
   ```html
   <div operator-access="allow" operator-info="market overview">
       <p>S&P 500: 5,120.43 (↑0.8%)</p>
       <p>Dow Jones: 38,790.15 (↑0.5%)</p>
   </div>
   ```

3. **Account Information**: Protect all account data
   ```html
   <div operator-access="deny" operator-pii="true" operator-privacy-level="high">
       <p>Account Number: ****1234</p>
       <p>Balance: $52,489.75</p>
   </div>
   ```

4. **Transaction Forms**: Restrict AI from executing transactions
   ```html
   <form operator-info="transfer form">
       <input type="text" operator-can-fill="true" operator-info="transfer amount">
       <button type="submit" operator-can-click="false" operator-info="execute transfer button">
           Transfer Funds
       </button>
   </form>
   ```

5. **Premium Research**: Use conditional access for paid content
   ```html
   <div operator-access="conditional" operator-must-pay="true" operator-info="market research">
       <h2>Q2 2025 Market Outlook</h2>
       <p>Our analysis suggests the following sectors will outperform...</p>
   </div>
   ```

### Media and Publishing

Media sites should implement these practices:

1. **Article Content**: Control access based on subscription model
   ```html
   <article>
       <h1 operator-access="allow" operator-info="article headline">
           Breaking News: Major Discovery Announced
       </h1>
       
       <div operator-access="allow" operator-info="article preview">
           <p>Scientists have announced a groundbreaking discovery that could change...</p>
       </div>
       
       <div operator-access="conditional" operator-must-pay="true" operator-info="premium content">
           <p>The discovery, made by researchers at the University of...</p>
       </div>
   </article>
   ```

2. **Attribution Requirements**: Specify attribution for content
   ```html
   <div operator-attribution="© 2025 Example News. All rights reserved." operator-info="news report">
       <p>Our investigative team has uncovered evidence of...</p>
   </div>
   ```

3. **User Comments**: Control access to community content
   ```html
   <div operator-access="allow" operator-privacy-level="medium" operator-info="user comments">
       <div class="comment">Interesting perspective! - User123</div>
   </div>
   ```

4. **Multimedia Content**: Protect videos and images
   ```html
   <div operator-access="allow" operator-no-screenshot="true" operator-info="exclusive footage">
       <video src="breaking-news.mp4" controls></video>
   </div>
   ```

## Specialized Scenarios

### Forms and Interactive Elements

For forms and interactive elements:

1. **Form Field Control**: Be specific about which fields can be filled
   ```html
   <form>
       <!-- AI can fill this field -->
       <input type="text" id="name" operator-can-fill="true" operator-info="name field">
       
       <!-- AI cannot fill this sensitive field -->
       <input type="password" id="password" operator-can-fill="false" operator-info="password field">
       
       <!-- AI can select from options -->
       <select operator-can-select="true" operator-info="country selection">
           <option value="us">United States</option>
           <option value="ca">Canada</option>
       </select>
   </form>
   ```

2. **Button Permissions**: Control which buttons AI can activate
   ```html
   <!-- AI can click this primary action -->
   <button operator-can-click="true" operator-info="submit form button">Submit</button>
   
   <!-- AI cannot click this sensitive action -->
   <button operator-can-click="false" operator-info="delete account button">Delete Account</button>
   ```

3. **Navigation Controls**: Manage AI navigation abilities
   ```html
   <!-- AI can navigate to this page -->
   <a href="help.html" operator-can-navigate="true" operator-info="help page link">Help</a>
   
   <!-- AI cannot navigate to admin areas -->
   <a href="admin.html" operator-can-navigate="false" operator-info="admin link">Admin Panel</a>
   ```

### Paywalled Content

For premium or subscription content:

1. **Clear Boundaries**: Clearly mark what's free and what's paid
   ```html
   <article>
       <!-- Free preview -->
       <div operator-access="allow" operator-info="free preview">
           <p>The first three paragraphs of the article...</p>
       </div>
       
       <!-- Paywall notice -->
       <div operator-access="allow" operator-info="paywall notice">
           <p>To continue reading, please subscribe.</p>
       </div>
       
       <!-- Premium content -->
       <div operator-access="conditional" operator-must-pay="true" operator-info="premium content">
           <p>The rest of the article continues here...</p>
       </div>
   </article>
   ```

2. **Subscription Options**: Allow AI to see subscription details
   ```html
   <div operator-access="allow" operator-info="subscription options">
       <h3>Subscribe to continue reading</h3>
       <ul>
           <li>Monthly: $9.99/month</li>
           <li>Annual: $99/year (save 17%)</li>
       </ul>
       <button operator-can-click="true" operator-info="subscribe button">Subscribe Now</button>
   </div>
   ```

### Legal and Compliance Content

For legal and compliance information:

1. **Must-Read Notices**: Ensure important notices are presented
   ```html
   <div operator-must-read="true" operator-info="legal disclaimer">
       <p>The information provided is for general information purposes only and does not 
          constitute legal advice. Consult with an attorney for specific legal needs.</p>
   </div>
   ```

2. **Terms of Service**: Control how legal terms are handled
   ```html
   <div operator-no-summarize="true" operator-info="terms of service">
       <h2>Terms of Service</h2>
       <!-- Legal terms that shouldn't be summarized -->
   </div>
   ```

3. **Privacy Policies**: Provide context for privacy information
   ```html
   <div operator-content-type="privacy-policy" operator-info="privacy policy">
       <h2>Privacy Policy</h2>
       <p>This privacy policy describes how we collect and use your information...</p>
   </div>
   ```

## Performance Considerations

### Optimize Tag Usage

To minimize performance impact:

1. **Be Selective**: Only tag elements that need special handling
2. **Use Container Elements**: Tag parent containers instead of every child element
3. **Prioritize Critical Content**: Focus on sensitive or interactive elements first

### Page Load Impact

Minimize impact on page load:

1. **Avoid Redundancy**: Don't repeat the same attributes unnecessarily
2. **Use HTTP Headers** for site-wide policies rather than tagging every page
3. **Consider Minification**: Ensure your build process handles operator tags appropriately

## Accessibility Compatibility

Ensure Operator Tags work well with accessibility features:

1. **Complement ARIA**: Use both ARIA and Operator Tags where appropriate
   ```html
   <button aria-label="Close dialog" 
           operator-info="close dialog button" 
           operator-can-click="true">
       ×
   </button>
   ```

2. **Maintain Semantic Structure**: Don't compromise semantic HTML
   ```html
   <!-- Good: Maintains semantic structure -->
   <nav operator-info="main navigation" operator-access="allow">
       <ul>
           <li><a href="#">Home</a></li>
       </ul>
   </nav>
   
   <!-- Avoid: Compromises semantics -->
   <div operator-info="main navigation" operator-access="allow">
       <a href="#">Home</a>
   </div>
   ```

## Implementation Checklist

Use this checklist when implementing Operator Tags:

1. **Essential Tags**
   - [ ] Add `operator-access` to control content access
   - [ ] Add `operator-info` to provide context
   - [ ] Mark sensitive data with `operator-access="deny"`
   - [ ] Mark must-read content with `operator-must-read="true"`

2. **Interactive Elements**
   - [ ] Add `operator-can-click` to buttons
   - [ ] Add `operator-can-fill` to form fields
   - [ ] Add `operator-can-navigate` to links

3. **Content Protection**
   - [ ] Add `operator-no-screenshot` for protected images
   - [ ] Add `operator-no-quote` for content that shouldn't be quoted
   - [ ] Add `operator-attribution` for content requiring attribution

4. **Privacy Controls**
   - [ ] Mark PII with `operator-pii="true"`
   - [ ] Set privacy levels with `operator-privacy-level`
   - [ ] Add `operator-no-store` for sensitive transient data

5. **Testing**
   - [ ] Use the highlighting tool to visualize tags
   - [ ] Test interactive elements with the clicking tool
   - [ ] Verify form fields with the typing tool

6. **Documentation**
   - [ ] Document your implementation approach
   - [ ] Create internal guidelines for content creators
   - [ ] Track which sections of your site use Operator Tags

By following these best practices, you'll create a more effective implementation of Operator Tags that helps AI agents interact appropriately with your web content.