<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Guide for Operator Tags</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This guide provides detailed instructions for implementing Operator Tags on your website, from basic setup to advanced configurations.</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Table of Contents</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><a href="#getting-started">Getting Started</a></li><li><a href="#basic-implementation">Basic Implementation</a></li><li><a href="#advanced-implementation">Advanced Implementation</a></li><li><a href="#implementation-by-website-type">Implementation by Website Type</a></li><li><a href="#integration-with-frameworks">Integration with Frameworks</a></li><li><a href="#testing-and-validation">Testing and Validation</a></li><li><a href="#common-patterns">Common Patterns</a></li><li><a href="#troubleshooting">Troubleshooting</a></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Getting Started</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Prerequisites</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Before implementing Operator Tags, ensure you:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Understand the<span class="Apple-converted-space"> </span><a href="Core-Concepts">core concepts</a><span class="Apple-converted-space"> </span>of the standard</li><li>Have access to modify your website's HTML</li><li>Have identified content that needs AI interaction controls</li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Planning Your Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Start by mapping out which parts of your website need Operator Tags:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>Identify sensitive information</strong><span class="Apple-converted-space"> </span>that should be protected</li><li><strong>Identify public information</strong><span class="Apple-converted-space"> </span>that should be accessible</li><li><strong>Map interactive elements</strong><span class="Apple-converted-space"> </span>like forms and buttons</li><li><strong>Note content with special requirements</strong><span class="Apple-converted-space"> </span>(must-read notices, attribution needs)</li></ol><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Create a simple table like this:</p>
Content Type | Access Level | Special Requirements | Attributes Needed
-- | -- | -- | --
Product descriptions | Allow | None | operator-access="allow"
Internal pricing notes | Deny | None | operator-access="deny"
Contact form | Allow | AI can fill fields | operator-can-fill="true"
Legal disclaimer | Allow | Must be presented | operator-must-read="true"

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Basic Implementation</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Adding Operator Tags to HTML</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The most common implementation is to add operator attributes directly to HTML elements:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Basic access control --&gt;
&lt;div operator-access="allow" operator-info="company description"&gt;
    Our company provides innovative solutions for businesses.
&lt;/div&gt;

&lt;!-- Restricted content --&gt;
&lt;div operator-access="deny" operator-info="internal notes"&gt;
    Target profit margin: 45%
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Essential Attributes to Start With</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Begin with these fundamental attributes:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>operator-access</strong>: Controls whether AI can access content</p><pre><code class="language-html">&lt;div operator-access="allow"&gt;...&lt;/div&gt;   &lt;!-- AI can access --&gt;
&lt;div operator-access="deny"&gt;...&lt;/div&gt;    &lt;!-- AI cannot access --&gt;
</code></pre></li><li><p><strong>operator-info</strong>: Provides context about the element</p><pre><code class="language-html">&lt;div operator-info="product description"&gt;...&lt;/div&gt;
</code></pre></li><li><p><strong>operator-must-read</strong>: Marks content that must be presented to users</p><pre><code class="language-html">&lt;div operator-must-read="true"&gt;Important disclaimer...&lt;/div&gt;
</code></pre></li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Using the Custom Operator Element</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For standalone information, use the dedicated<span class="Apple-converted-space"> </span><code>&lt;operator&gt;</code><span class="Apple-converted-space"> </span>element:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;operator operator-info="disclaimer" operator-must-read="true"&gt;
    The information provided is for general informational purposes only.
&lt;/operator&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Adding HTTP Headers</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For page-wide settings, use HTTP headers:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>Operator-Access: allow
Operator-No-Screenshot: true
Operator-Privacy-Level: medium
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">In Apache<span class="Apple-converted-space"> </span><code>.htaccess</code>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>&lt;IfModule mod_headers.c&gt;
    Header set Operator-Access "allow"
    Header set Operator-No-Screenshot "true"
&lt;/IfModule&gt;
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">In Nginx:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>add_header Operator-Access "allow";
add_header Operator-No-Screenshot "true";
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Advanced Implementation</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Access Control Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implement granular access control for different content types:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Basic allowed content --&gt;
&lt;div operator-access="allow"&gt;
    Public information...
&lt;/div&gt;

&lt;!-- Completely restricted content --&gt;
&lt;div operator-access="deny"&gt;
    Internal information...
&lt;/div&gt;

&lt;!-- Conditionally accessible content --&gt;
&lt;div operator-access="conditional" operator-must-pay="true"&gt;
    Premium content...
&lt;/div&gt;

&lt;!-- Content requiring authentication --&gt;
&lt;div operator-access="conditional" operator-must-authenticate="true"&gt;
    Member-only content...
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Interactive Controls Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Control how AI can interact with your website:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Form with mixed field permissions --&gt;
&lt;form&gt;
    &lt;label for="name"&gt;Name:&lt;/label&gt;
    &lt;input type="text" id="name" 
           operator-can-fill="true" 
           operator-info="user name field"&gt;
    
    &lt;label for="email"&gt;Email:&lt;/label&gt;
    &lt;input type="email" id="email" 
           operator-can-fill="true" 
           operator-info="user email field"&gt;
    
    &lt;label for="cc"&gt;Credit Card:&lt;/label&gt;
    &lt;input type="text" id="cc" 
           operator-can-fill="false" 
           operator-info="credit card field"&gt;
    
    &lt;button type="submit" 
            operator-can-click="true" 
            operator-info="submit form button"&gt;
        Submit
    &lt;/button&gt;
&lt;/form&gt;

&lt;!-- Navigation controls --&gt;
&lt;nav&gt;
    &lt;a href="about.html" operator-can-navigate="true"&gt;About&lt;/a&gt;
    &lt;a href="admin.html" operator-can-navigate="false"&gt;Admin&lt;/a&gt;
&lt;/nav&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Content Protection Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implement content protection for different media and information:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Prevent screenshots of images --&gt;
&lt;div operator-no-screenshot="true"&gt;
    &lt;img src="product-prototype.jpg" alt="Prototype image"&gt;
&lt;/div&gt;

&lt;!-- Prevent quoting of sensitive content --&gt;
&lt;div operator-no-quote="true"&gt;
    Internal strategy notes...
&lt;/div&gt;

&lt;!-- Prevent summarization of legal content --&gt;
&lt;div operator-no-summarize="true"&gt;
    Terms and conditions...
&lt;/div&gt;

&lt;!-- Specify attribution requirements --&gt;
&lt;div operator-attribution="© 2025 Example Inc."&gt;
    Original research findings...
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Privacy Protection Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implement privacy protection for sensitive data:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Mark PII --&gt;
&lt;div operator-pii="true"&gt;
    User personal information...
&lt;/div&gt;

&lt;!-- Set privacy level --&gt;
&lt;div operator-privacy-level="high"&gt;
    Financial information...
&lt;/div&gt;

&lt;!-- Prevent storage of transient info --&gt;
&lt;div operator-no-store="true"&gt;
    Temporary security token...
&lt;/div&gt;

&lt;!-- Specify data category --&gt;
&lt;div operator-data-category="health"&gt;
    Medical information...
&lt;/div&gt;
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation by Website Type</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">E-commerce Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For e-commerce websites:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Product page with mixed content --&gt;
&lt;div class="product-page"&gt;
    &lt;!-- Product information (public) --&gt;
    &lt;div operator-access="allow" operator-info="product details"&gt;
        &lt;h1&gt;Ultra HD Smart TV&lt;/h1&gt;
        &lt;div operator-access="allow" operator-no-screenshot="true" operator-info="product images"&gt;
            &lt;img src="tv-front.jpg" alt="TV front view"&gt;
        &lt;/div&gt;
        &lt;div operator-info="product description"&gt;
            &lt;p&gt;Experience stunning 4K resolution and smart features...&lt;/p&gt;
        &lt;/div&gt;
        &lt;div operator-info="pricing information"&gt;
            &lt;p&gt;Regular Price: $1,299.99&lt;/p&gt;
            &lt;p&gt;Sale Price: $999.99&lt;/p&gt;
        &lt;/div&gt;
    &lt;/div&gt;
    
    &lt;!-- Internal business information (restricted) --&gt;
    &lt;div operator-access="deny" operator-info="internal pricing"&gt;
        &lt;p&gt;Cost: $600, Target margin: 40%&lt;/p&gt;
        &lt;p&gt;Competitor pricing: $1,099 at BestBuy&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;!-- Interactive elements --&gt;
    &lt;button operator-can-click="true" operator-info="add to cart button"&gt;
        Add to Cart
    &lt;/button&gt;
    
    &lt;!-- Customer reviews (public) --&gt;
    &lt;div operator-access="allow" operator-info="customer reviews"&gt;
        &lt;div class="review"&gt;★★★★★ Amazing picture quality! - John D.&lt;/div&gt;
    &lt;/div&gt;
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Blog/Media Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For blog or media websites:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;article&gt;
    &lt;!-- Article title and metadata (public) --&gt;
    &lt;h1 operator-access="allow" operator-info="article title"&gt;
        10 Ways to Improve Your Website Performance
    &lt;/h1&gt;
    
    &lt;div operator-access="allow" operator-info="article metadata"&gt;
        &lt;p&gt;By Jane Smith | Published: April 20, 2025&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;!-- Free preview (public) --&gt;
    &lt;div operator-access="allow" operator-info="article preview"&gt;
        &lt;p&gt;Website performance is crucial for user experience and search engine rankings.
           In this article, we'll explore techniques to enhance your site's speed and efficiency.&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;!-- Paywall notice (public) --&gt;
    &lt;div operator-access="allow" operator-info="paywall notice"&gt;
        &lt;p&gt;To continue reading, please subscribe to our premium content.&lt;/p&gt;
        &lt;button operator-can-click="true" operator-info="subscription button"&gt;
            Subscribe Now
        &lt;/button&gt;
    &lt;/div&gt;
    
    &lt;!-- Premium content (conditional) --&gt;
    &lt;div operator-access="conditional" 
         operator-must-pay="true" 
         operator-info="premium article content"&gt;
        &lt;h2&gt;1. Optimize Your Images&lt;/h2&gt;
        &lt;p&gt;Image optimization is one of the most effective ways to improve page load times...&lt;/p&gt;
        &lt;!-- Rest of premium content --&gt;
    &lt;/div&gt;
    
    &lt;!-- Attribution requirement --&gt;
    &lt;div operator-attribution="© 2025 TechBlog Inc."&gt;
        &lt;p&gt;This article includes proprietary research conducted by our team.&lt;/p&gt;
    &lt;/div&gt;
&lt;/article&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Form-Heavy Website Implementation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For websites with many forms:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;form operator-info="contact form"&gt;
    &lt;div class="form-section"&gt;
        &lt;h2&gt;Contact Information&lt;/h2&gt;
        
        &lt;label for="name"&gt;Full Name:&lt;/label&gt;
        &lt;input type="text" id="name" 
               operator-can-fill="true" 
               operator-info="customer name field"&gt;
        
        &lt;label for="email"&gt;Email:&lt;/label&gt;
        &lt;input type="email" id="email" 
               operator-can-fill="true" 
               operator-info="customer email field" 
               operator-pii="true"&gt;
        
        &lt;label for="phone"&gt;Phone:&lt;/label&gt;
        &lt;input type="tel" id="phone" 
               operator-can-fill="true" 
               operator-info="customer phone field" 
               operator-pii="true"&gt;
    &lt;/div&gt;
    
    &lt;div class="form-section" operator-privacy-level="high"&gt;
        &lt;h2&gt;Sensitive Information&lt;/h2&gt;
        
        &lt;label for="ssn"&gt;Social Security Number:&lt;/label&gt;
        &lt;input type="text" id="ssn" 
               operator-can-fill="false" 
               operator-info="ssn field" 
               operator-pii="true"&gt;
        
        &lt;label for="income"&gt;Annual Income:&lt;/label&gt;
        &lt;input type="text" id="income" 
               operator-can-fill="false" 
               operator-info="income field" 
               operator-pii="true"&gt;
    &lt;/div&gt;
    
    &lt;div class="form-section"&gt;
        &lt;h2&gt;Preferences&lt;/h2&gt;
        
        &lt;label for="topics"&gt;Topics of Interest:&lt;/label&gt;
        &lt;select id="topics" 
                operator-can-select="true" 
                operator-info="topics selection"&gt;
            &lt;option value="tech"&gt;Technology&lt;/option&gt;
            &lt;option value="health"&gt;Health&lt;/option&gt;
            &lt;option value="finance"&gt;Finance&lt;/option&gt;
        &lt;/select&gt;
        
        &lt;label&gt;
            &lt;input type="checkbox" 
                   operator-can-fill="true" 
                   operator-info="newsletter opt-in"&gt;
            Subscribe to newsletter
        &lt;/label&gt;
    &lt;/div&gt;
    
    &lt;button type="submit" 
            operator-can-click="true" 
            operator-info="submit form button"&gt;
        Submit
    &lt;/button&gt;
&lt;/form&gt;
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Integration with Frameworks</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">React Integration</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For React applications:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-jsx">// Component with Operator Tags
function ProductCard({ product }) {
  return (
    &lt;div className="product-card" 
         operator-access="allow" 
         operator-info="product card"&gt;
      &lt;h2 operator-info="product name"&gt;{product.name}&lt;/h2&gt;
      &lt;div operator-no-screenshot="true" operator-info="product image"&gt;
        &lt;img src={product.image} alt={product.name} /&gt;
      &lt;/div&gt;
      &lt;p operator-info="product description"&gt;{product.description}&lt;/p&gt;
      &lt;p operator-info="product price"&gt;${product.price}&lt;/p&gt;
      &lt;button 
        operator-can-click="true" 
        operator-info="add to cart button"
        onClick={() =&gt; addToCart(product)}
      &gt;
        Add to Cart
      &lt;/button&gt;
    &lt;/div&gt;
  );
}
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Or use a custom attribute helper:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-jsx">// Helper for operator attributes
function withOperatorAttrs(props, operatorProps) {
  const attrs = {};
  Object.entries(operatorProps).forEach(([key, value]) =&gt; {
    attrs[`operator-${key}`] = value;
  });
  return { ...props, ...attrs };
}

// Usage
function ProductCard({ product }) {
  return (
    &lt;div {...withOperatorAttrs({className: "product-card"}, {
      access: "allow",
      info: "product card"
    })}&gt;
      {/* Content */}
    &lt;/div&gt;
  );
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Vue Integration</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For Vue applications:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-vue">&lt;template&gt;
  &lt;div class="product-card" 
       operator-access="allow" 
       operator-info="product card"&gt;
    &lt;h2 operator-info="product name"&gt;{{ product.name }}&lt;/h2&gt;
    &lt;div operator-no-screenshot="true" operator-info="product image"&gt;
      &lt;img :src="product.image" :alt="product.name" /&gt;
    &lt;/div&gt;
    &lt;p operator-info="product description"&gt;{{ product.description }}&lt;/p&gt;
    &lt;p operator-info="product price"&gt;${{ product.price }}&lt;/p&gt;
    &lt;button 
      operator-can-click="true" 
      operator-info="add to cart button"
      @click="addToCart(product)"
    &gt;
      Add to Cart
    &lt;/button&gt;
  &lt;/div&gt;
&lt;/template&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Angular Integration</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For Angular applications:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div class="product-card" 
     operator-access="allow" 
     operator-info="product card"&gt;
  &lt;h2 operator-info="product name"&gt;{{ product.name }}&lt;/h2&gt;
  &lt;div operator-no-screenshot="true" operator-info="product image"&gt;
    &lt;img [src]="product.image" [alt]="product.name" /&gt;
  &lt;/div&gt;
  &lt;p operator-info="product description"&gt;{{ product.description }}&lt;/p&gt;
  &lt;p operator-info="product price"&gt;${{ product.price }}&lt;/p&gt;
  &lt;button 
    operator-can-click="true" 
    operator-info="add to cart button"
    (click)="addToCart(product)"
  &gt;
    Add to Cart
  &lt;/button&gt;
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Server-Side Rendering</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For server-rendered applications:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">// Node.js with Express example
app.get('/product/:id', (req, res) =&gt; {
  const product = getProduct(req.params.id);
  
  res.send(`
    &lt;div class="product-card" 
         operator-access="allow" 
         operator-info="product card"&gt;
      &lt;h2 operator-info="product name"&gt;${product.name}&lt;/h2&gt;
      &lt;div operator-no-screenshot="true" operator-info="product image"&gt;
        &lt;img src="${product.image}" alt="${product.name}" /&gt;
      &lt;/div&gt;
      &lt;p operator-info="product description"&gt;${product.description}&lt;/p&gt;
      &lt;p operator-info="product price"&gt;${product.price}&lt;/p&gt;
      &lt;button 
        operator-can-click="true" 
        operator-info="add to cart button"
        onclick="addToCart(${product.id})"
      &gt;
        Add to Cart
      &lt;/button&gt;
    &lt;/div&gt;
  `);
});
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Testing and Validation</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Using the Testing Tools</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Operator Tags provides several testing tools to validate your implementation:</p><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Highlighting Tool</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">To visualize operator tags on your website:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash"># Install dependencies
npm install playwright

# Highlight all operator tags
node playwright-highlight-operator-tags.js https://your-website.com

# Filter by specific attribute
node playwright-highlight-operator-tags.js https://your-website.com operator-access
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Interactive Testing Tool</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">To test interactive elements:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash"># Test clicking on elements with operator tags
node playwright-operator-interactive.js https://your-website.com

# Specifically test elements with operator-can-click="true"
node playwright-operator-interactive.js https://your-website.com operator-can-click true
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Form Testing Tool</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">To test form fields:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash"># Test elements with operator-can-fill="true"
node playwright-operator-typing.js https://your-website.com

# Test all input elements
node playwright-operator-typing.js https://your-website.com "" ""
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Manual Validation Checklist</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Use this checklist to manually validate your implementation:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Access Control</strong></p><ul><li>[ ] Verify public content has<span class="Apple-converted-space"> </span><code>operator-access="allow"</code></li><li>[ ] Verify sensitive content has<span class="Apple-converted-space"> </span><code>operator-access="deny"</code></li><li>[ ] Check that conditional content has appropriate conditions</li></ul></li><li><p><strong>Interactive Elements</strong></p><ul><li>[ ] Verify form fields have appropriate<span class="Apple-converted-space"> </span><code>operator-can-fill</code><span class="Apple-converted-space"> </span>values</li><li>[ ] Check that buttons have appropriate<span class="Apple-converted-space"> </span><code>operator-can-click</code><span class="Apple-converted-space"> </span>values</li><li>[ ] Validate navigation links have<span class="Apple-converted-space"> </span><code>operator-can-navigate</code><span class="Apple-converted-space"> </span>values</li></ul></li><li><p><strong>Content Protection</strong></p><ul><li>[ ] Ensure sensitive images have<span class="Apple-converted-space"> </span><code>operator-no-screenshot="true"</code></li><li>[ ] Verify content with copyright has<span class="Apple-converted-space"> </span><code>operator-attribution</code><span class="Apple-converted-space"> </span>set</li><li>[ ] Check legal content has<span class="Apple-converted-space"> </span><code>operator-no-summarize="true"</code><span class="Apple-converted-space"> </span>if needed</li></ul></li><li><p><strong>Privacy</strong></p><ul><li>[ ] Confirm PII is marked with<span class="Apple-converted-space"> </span><code>operator-pii="true"</code></li><li>[ ] Verify sensitive data has appropriate<span class="Apple-converted-space"> </span><code>operator-privacy-level</code></li></ul></li></ol><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Common Patterns</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Access Control Patterns</h3><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Public Information Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For content that should be freely accessible:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div operator-access="allow" operator-info="public information"&gt;
    Content that AI agents can freely access and process.
&lt;/div&gt;
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Restricted Information Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For sensitive information that should be protected:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div operator-access="deny" operator-info="sensitive information"&gt;
    Internal information that should not be processed by AI agents.
&lt;/div&gt;
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Paywall Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For premium content behind a paywall:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Free preview --&gt;
&lt;div operator-access="allow" operator-info="article preview"&gt;
    The first part of the content as a preview...
&lt;/div&gt;

&lt;!-- Paywall notice --&gt;
&lt;div operator-access="allow" operator-info="paywall notice"&gt;
    &lt;p&gt;To continue reading, please subscribe.&lt;/p&gt;
    &lt;button operator-can-click="true"&gt;Subscribe&lt;/button&gt;
&lt;/div&gt;

&lt;!-- Premium content --&gt;
&lt;div operator-access="conditional" 
     operator-must-pay="true" 
     operator-info="premium content"&gt;
    The rest of the content behind the paywall...
&lt;/div&gt;
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Authentication Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For content requiring user authentication:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;!-- Public teaser --&gt;
&lt;div operator-access="allow" operator-info="member content teaser"&gt;
    Preview of members-only content...
&lt;/div&gt;

&lt;!-- Authentication notice --&gt;
&lt;div operator-access="allow" operator-info="login notice"&gt;
    &lt;p&gt;Please log in to view this content.&lt;/p&gt;
    &lt;button operator-can-click="true"&gt;Log In&lt;/button&gt;
&lt;/div&gt;

&lt;!-- Members-only content --&gt;
&lt;div operator-access="conditional" 
     operator-must-authenticate="true" 
     operator-info="members-only content"&gt;
    Content for authenticated members...
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Form Interaction Patterns</h3><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Contact Form Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For standard contact forms:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;form operator-info="contact form"&gt;
    &lt;label for="name"&gt;Name:&lt;/label&gt;
    &lt;input type="text" id="name" 
           operator-can-fill="true" 
           operator-info="name field"&gt;
    
    &lt;label for="email"&gt;Email:&lt;/label&gt;
    &lt;input type="email" id="email" 
           operator-can-fill="true" 
           operator-info="email field" 
           operator-pii="true"&gt;
    
    &lt;label for="message"&gt;Message:&lt;/label&gt;
    &lt;textarea id="message" 
              operator-can-fill="true" 
              operator-info="message field"&gt;&lt;/textarea&gt;
    
    &lt;button type="submit" 
            operator-can-click="true" 
            operator-info="submit button"&gt;
        Send Message
    &lt;/button&gt;
&lt;/form&gt;
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Mixed Permission Form Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For forms with varying field permissions:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;form operator-info="registration form"&gt;
    &lt;!-- AI can fill these fields --&gt;
    &lt;div&gt;
        &lt;label for="username"&gt;Username:&lt;/label&gt;
        &lt;input type="text" id="username" 
               operator-can-fill="true" 
               operator-info="username field"&gt;
    &lt;/div&gt;
    
    &lt;!-- AI cannot fill these sensitive fields --&gt;
    &lt;div&gt;
        &lt;label for="password"&gt;Password:&lt;/label&gt;
        &lt;input type="password" id="password" 
               operator-can-fill="false" 
               operator-info="password field"&gt;
    &lt;/div&gt;
    
    &lt;!-- AI can select options --&gt;
    &lt;div&gt;
        &lt;label for="country"&gt;Country:&lt;/label&gt;
        &lt;select id="country" 
                operator-can-select="true" 
                operator-info="country selection"&gt;
            &lt;option value="us"&gt;United States&lt;/option&gt;
            &lt;option value="ca"&gt;Canada&lt;/option&gt;
            &lt;!-- More options --&gt;
        &lt;/select&gt;
    &lt;/div&gt;
    
    &lt;button type="submit" 
            operator-can-click="true" 
            operator-info="register button"&gt;
        Register
    &lt;/button&gt;
&lt;/form&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Privacy Protection Patterns</h3><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">PII Protection Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For protecting personally identifiable information:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div operator-privacy-level="high" operator-info="user profile"&gt;
    &lt;!-- Public information --&gt;
    &lt;h2 operator-access="allow" operator-info="user display name"&gt;
        JohnD
    &lt;/h2&gt;
    
    &lt;!-- Protected PII --&gt;
    &lt;div operator-pii="true" operator-access="deny" operator-info="personal info"&gt;
        &lt;p&gt;Full Name: John Doe&lt;/p&gt;
        &lt;p&gt;Email: john.doe@example.com&lt;/p&gt;
        &lt;p&gt;Phone: (555) 123-4567&lt;/p&gt;
    &lt;/div&gt;
&lt;/div&gt;
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Healthcare Data Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For healthcare information:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div operator-info="medical record"&gt;
    &lt;!-- Public health information --&gt;
    &lt;div operator-access="allow" operator-info="general health info"&gt;
        &lt;h2&gt;Hypertension Information&lt;/h2&gt;
        &lt;p&gt;General information about managing hypertension...&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;!-- Medical disclaimer --&gt;
    &lt;div operator-must-read="true" operator-info="medical disclaimer"&gt;
        &lt;p&gt;This information is not a substitute for professional medical advice.&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;!-- Patient-specific information --&gt;
    &lt;div operator-access="deny" 
         operator-pii="true" 
         operator-privacy-level="critical" 
         operator-data-category="health"
         operator-info="patient medical data"&gt;
        &lt;p&gt;Patient ID: 12345&lt;/p&gt;
        &lt;p&gt;Blood Pressure: 120/80 mmHg&lt;/p&gt;
        &lt;p&gt;Medications: Lisinopril 10mg daily&lt;/p&gt;
    &lt;/div&gt;
&lt;/div&gt;
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Content Protection Patterns</h3><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Creative Content Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For protecting creative works:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;article operator-info="original article"&gt;
    &lt;h1 operator-access="allow" operator-info="article title"&gt;
        Original Research: AI Impact on Web Design
    &lt;/h1&gt;
    
    &lt;div operator-access="allow" 
         operator-no-quote="false" 
         operator-attribution="© 2025 Example Research, CC-BY-4.0"
         operator-info="research content"&gt;
        &lt;p&gt;Our research reveals several key findings about AI's impact on web design...&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;figure operator-access="allow" 
            operator-no-screenshot="true"
            operator-info="proprietary diagram"&gt;
        &lt;img src="research-diagram.png" alt="Research findings diagram"&gt;
        &lt;figcaption&gt;Figure 1: AI Impact Analysis&lt;/figcaption&gt;
    &lt;/figure&gt;
&lt;/article&gt;
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Legal Content Pattern</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For legal documents:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-html">&lt;div operator-info="legal document"&gt;
    &lt;h1 operator-access="allow" operator-info="document title"&gt;
        Terms of Service
    &lt;/h1&gt;
    
    &lt;div operator-must-read="true" operator-info="important notice"&gt;
        &lt;p&gt;By using our service, you agree to these terms. Please read them carefully.&lt;/p&gt;
    &lt;/div&gt;
    
    &lt;div operator-access="allow" 
         operator-no-summarize="true" 
         operator-no-translate="true"
         operator-info="legal terms"&gt;
        &lt;h2&gt;1. Acceptance of Terms&lt;/h2&gt;
        &lt;p&gt;By accessing or using our services, you agree to be bound by these Terms...&lt;/p&gt;
        
        &lt;!-- More terms --&gt;
    &lt;/div&gt;
&lt;/div&gt;
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Troubleshooting</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Common Issues and Solutions</h3><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Tags Not Being Applied Correctly</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Problem</strong>: Elements are not showing operator-tag behavior.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Solutions</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Verify syntax is correct (no typos in attribute names)</li><li>Check for conflicting attributes</li><li>Use the highlighting tool to confirm tag application</li><li>Ensure nested elements aren't creating conflicts</li></ul><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Performance Concerns</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Problem</strong>: Too many operator tags causing performance issues.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Solutions</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Apply tags to container elements instead of every child</li><li>Use HTTP headers for site-wide policies</li><li>Focus on critical elements only</li><li>Implement tags progressively, starting with key sections</li></ul><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Framework Integration Issues</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Problem</strong>: Difficulties adding custom attributes in frameworks.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Solutions</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>For React, use<span class="Apple-converted-space"> </span><code>{...{"operator-access": "allow"}}</code><span class="Apple-converted-space"> </span>syntax</li><li>For Vue, use<span class="Apple-converted-space"> </span><code>v-bind:operator-access="'allow'"</code><span class="Apple-converted-space"> </span>or<span class="Apple-converted-space"> </span><code>:operator-access="'allow'"</code></li><li>Use component wrappers to standardize tag application</li><li>Create helper functions to generate operator attributes</li></ul><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Tag Inheritance Questions</h4><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Problem</strong>: Confusion about how nested elements inherit tags.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Solutions</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Generally, child attributes override parent attributes</li><li>Be explicit rather than relying on inheritance</li><li>Use the highlighting tool to visualize actual tag application</li><li>Document your inheritance approach for consistency</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Getting Help</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">If you encounter issues not covered here:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Check the<span class="Apple-converted-space"> </span><a href="FAQs">FAQs</a><span class="Apple-converted-space"> </span>for common questions</li><li>Use the<span class="Apple-converted-space"> </span><a href="Testing-Tools">testing tools</a><span class="Apple-converted-space"> </span>to diagnose problems</li><li>Search existing<span class="Apple-converted-space"> </span><a href="https://github.com/OperatorTags/operator-tags/issues">GitHub issues</a></li><li>Ask in the<span class="Apple-converted-space"> </span><a href="https://github.com/OperatorTags/operator-tags/discussions">GitHub Discussions</a></li><li>Open a new issue for bugs or feature requests</li></ol><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Deployment Considerations</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Production Performance</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">For optimal performance in production:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>Minification</strong>: Ensure your HTML minifier preserves operator attributes</li><li><strong>HTTP Headers</strong>: Use HTTP headers for site-wide policies when possible</li><li><strong>Selective Application</strong>: Target specific sections rather than tagging everything</li><li><strong>Cache Headers</strong>: Set appropriate cache headers to reduce load times</li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Documentation</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Document your implementation for your team:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Create internal guidelines for content creators</li><li>Document which sections of your site use Operator Tags</li><li>Establish patterns for consistent implementation</li><li>Track changes to your Operator Tags implementation</li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Monitoring</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Monitor the effectiveness of your implementation:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Regularly check for missed sensitive content</li><li>Test with AI assistants to verify behavior</li><li>Update tags as your content changes</li><li>Stay current with the latest standard updates</li></ol><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Next Steps</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">After implementing Operator Tags:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Review the<span class="Apple-converted-space"> </span><a href="Best-Practices">Best Practices</a><span class="Apple-converted-space"> </span>guide</li><li>Explore<span class="Apple-converted-space"> </span><a href="Use-Cases">Use Cases</a><span class="Apple-converted-space"> </span>for industry-specific implementations</li><li>Consider contributing to the standard</li><li>Add the Operator Tags badge to your site to show compliance</li></ol><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">By following this implementation guide, you'll be able to effectively implement Operator Tags on your website and control how AI agents interact with your content.</p>
# Implementation Guide for Operator Tags

This guide provides detailed instructions for implementing Operator Tags on your website, from basic setup to advanced configurations.

## Table of Contents
- [[Getting Started](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#getting-started)](#getting-started)
- [[Basic Implementation](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#basic-implementation)](#basic-implementation)
- [[Advanced Implementation](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#advanced-implementation)](#advanced-implementation)
- [[Implementation by Website Type](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#implementation-by-website-type)](#implementation-by-website-type)
- [[Integration with Frameworks](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#integration-with-frameworks)](#integration-with-frameworks)
- [[Testing and Validation](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#testing-and-validation)](#testing-and-validation)
- [[Common Patterns](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#common-patterns)](#common-patterns)
- [[Troubleshooting](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/_edit#troubleshooting)](#troubleshooting)

## Getting Started

### Prerequisites

Before implementing Operator Tags, ensure you:

1. Understand the [[core concepts](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/Core-Concepts)](Core-Concepts) of the standard
2. Have access to modify your website's HTML
3. Have identified content that needs AI interaction controls

### Planning Your Implementation

Start by mapping out which parts of your website need Operator Tags:

1. **Identify sensitive information** that should be protected
2. **Identify public information** that should be accessible
3. **Map interactive elements** like forms and buttons
4. **Note content with special requirements** (must-read notices, attribution needs)

Create a simple table like this:

| Content Type | Access Level | Special Requirements | Attributes Needed |
|--------------|--------------|----------------------|-------------------|
| Product descriptions | Allow | None | operator-access="allow" |
| Internal pricing notes | Deny | None | operator-access="deny" |
| Contact form | Allow | AI can fill fields | operator-can-fill="true" |
| Legal disclaimer | Allow | Must be presented | operator-must-read="true" |

## Basic Implementation

### Adding Operator Tags to HTML

The most common implementation is to add operator attributes directly to HTML elements:

```html
<!-- Basic access control -->
<div operator-access="allow" operator-info="company description">
    Our company provides innovative solutions for businesses.
</div>

<!-- Restricted content -->
<div operator-access="deny" operator-info="internal notes">
    Target profit margin: 45%
</div>
```

### Essential Attributes to Start With

Begin with these fundamental attributes:

1. **operator-access**: Controls whether AI can access content
   ```html
   <div operator-access="allow">...</div>   <!-- AI can access -->
   <div operator-access="deny">...</div>    <!-- AI cannot access -->
   ```

2. **operator-info**: Provides context about the element
   ```html
   <div operator-info="product description">...</div>
   ```

3. **operator-must-read**: Marks content that must be presented to users
   ```html
   <div operator-must-read="true">Important disclaimer...</div>
   ```

### Using the Custom Operator Element

For standalone information, use the dedicated `<operator>` element:

```html
<operator operator-info="disclaimer" operator-must-read="true">
    The information provided is for general informational purposes only.
</operator>
```

### Adding HTTP Headers

For page-wide settings, use HTTP headers:

```
Operator-Access: allow
Operator-No-Screenshot: true
Operator-Privacy-Level: medium
```

In Apache `.htaccess`:
```
<IfModule mod_headers.c>
    Header set Operator-Access "allow"
    Header set Operator-No-Screenshot "true"
</IfModule>
```

In Nginx:
```
add_header Operator-Access "allow";
add_header Operator-No-Screenshot "true";
```

## Advanced Implementation

### Access Control Implementation

Implement granular access control for different content types:

```html
<!-- Basic allowed content -->
<div operator-access="allow">
    Public information...
</div>

<!-- Completely restricted content -->
<div operator-access="deny">
    Internal information...
</div>

<!-- Conditionally accessible content -->
<div operator-access="conditional" operator-must-pay="true">
    Premium content...
</div>

<!-- Content requiring authentication -->
<div operator-access="conditional" operator-must-authenticate="true">
    Member-only content...
</div>
```

### Interactive Controls Implementation

Control how AI can interact with your website:

```html
<!-- Form with mixed field permissions -->
<form>
    <label for="name">Name:</label>
    <input type="text" id="name" 
           operator-can-fill="true" 
           operator-info="user name field">
    
    <label for="email">Email:</label>
    <input type="email" id="email" 
           operator-can-fill="true" 
           operator-info="user email field">
    
    <label for="cc">Credit Card:</label>
    <input type="text" id="cc" 
           operator-can-fill="false" 
           operator-info="credit card field">
    
    <button type="submit" 
            operator-can-click="true" 
            operator-info="submit form button">
        Submit
    </button>
</form>

<!-- Navigation controls -->
<nav>
    <a href="about.html" operator-can-navigate="true">About</a>
    <a href="admin.html" operator-can-navigate="false">Admin</a>
</nav>
```

### Content Protection Implementation

Implement content protection for different media and information:

```html
<!-- Prevent screenshots of images -->
<div operator-no-screenshot="true">
    <img src="product-prototype.jpg" alt="Prototype image">
</div>

<!-- Prevent quoting of sensitive content -->
<div operator-no-quote="true">
    Internal strategy notes...
</div>

<!-- Prevent summarization of legal content -->
<div operator-no-summarize="true">
    Terms and conditions...
</div>

<!-- Specify attribution requirements -->
<div operator-attribution="© 2025 Example Inc.">
    Original research findings...
</div>
```

### Privacy Protection Implementation

Implement privacy protection for sensitive data:

```html
<!-- Mark PII -->
<div operator-pii="true">
    User personal information...
</div>

<!-- Set privacy level -->
<div operator-privacy-level="high">
    Financial information...
</div>

<!-- Prevent storage of transient info -->
<div operator-no-store="true">
    Temporary security token...
</div>

<!-- Specify data category -->
<div operator-data-category="health">
    Medical information...
</div>
```

## Implementation by Website Type

### E-commerce Implementation

For e-commerce websites:

```html
<!-- Product page with mixed content -->
<div class="product-page">
    <!-- Product information (public) -->
    <div operator-access="allow" operator-info="product details">
        <h1>Ultra HD Smart TV</h1>
        <div operator-access="allow" operator-no-screenshot="true" operator-info="product images">
            <img src="tv-front.jpg" alt="TV front view">
        </div>
        <div operator-info="product description">
            <p>Experience stunning 4K resolution and smart features...</p>
        </div>
        <div operator-info="pricing information">
            <p>Regular Price: $1,299.99</p>
            <p>Sale Price: $999.99</p>
        </div>
    </div>
    
    <!-- Internal business information (restricted) -->
    <div operator-access="deny" operator-info="internal pricing">
        <p>Cost: $600, Target margin: 40%</p>
        <p>Competitor pricing: $1,099 at BestBuy</p>
    </div>
    
    <!-- Interactive elements -->
    <button operator-can-click="true" operator-info="add to cart button">
        Add to Cart
    </button>
    
    <!-- Customer reviews (public) -->
    <div operator-access="allow" operator-info="customer reviews">
        <div class="review">★★★★★ Amazing picture quality! - John D.</div>
    </div>
</div>
```

### Blog/Media Implementation

For blog or media websites:

```html
<article>
    <!-- Article title and metadata (public) -->
    <h1 operator-access="allow" operator-info="article title">
        10 Ways to Improve Your Website Performance
    </h1>
    
    <div operator-access="allow" operator-info="article metadata">
        <p>By Jane Smith | Published: April 20, 2025</p>
    </div>
    
    <!-- Free preview (public) -->
    <div operator-access="allow" operator-info="article preview">
        <p>Website performance is crucial for user experience and search engine rankings.
           In this article, we'll explore techniques to enhance your site's speed and efficiency.</p>
    </div>
    
    <!-- Paywall notice (public) -->
    <div operator-access="allow" operator-info="paywall notice">
        <p>To continue reading, please subscribe to our premium content.</p>
        <button operator-can-click="true" operator-info="subscription button">
            Subscribe Now
        </button>
    </div>
    
    <!-- Premium content (conditional) -->
    <div operator-access="conditional" 
         operator-must-pay="true" 
         operator-info="premium article content">
        <h2>1. Optimize Your Images</h2>
        <p>Image optimization is one of the most effective ways to improve page load times...</p>
        <!-- Rest of premium content -->
    </div>
    
    <!-- Attribution requirement -->
    <div operator-attribution="© 2025 TechBlog Inc.">
        <p>This article includes proprietary research conducted by our team.</p>
    </div>
</article>
```

### Form-Heavy Website Implementation

For websites with many forms:

```html
<form operator-info="contact form">
    <div class="form-section">
        <h2>Contact Information</h2>
        
        <label for="name">Full Name:</label>
        <input type="text" id="name" 
               operator-can-fill="true" 
               operator-info="customer name field">
        
        <label for="email">Email:</label>
        <input type="email" id="email" 
               operator-can-fill="true" 
               operator-info="customer email field" 
               operator-pii="true">
        
        <label for="phone">Phone:</label>
        <input type="tel" id="phone" 
               operator-can-fill="true" 
               operator-info="customer phone field" 
               operator-pii="true">
    </div>
    
    <div class="form-section" operator-privacy-level="high">
        <h2>Sensitive Information</h2>
        
        <label for="ssn">Social Security Number:</label>
        <input type="text" id="ssn" 
               operator-can-fill="false" 
               operator-info="ssn field" 
               operator-pii="true">
        
        <label for="income">Annual Income:</label>
        <input type="text" id="income" 
               operator-can-fill="false" 
               operator-info="income field" 
               operator-pii="true">
    </div>
    
    <div class="form-section">
        <h2>Preferences</h2>
        
        <label for="topics">Topics of Interest:</label>
        <select id="topics" 
                operator-can-select="true" 
                operator-info="topics selection">
            <option value="tech">Technology</option>
            <option value="health">Health</option>
            <option value="finance">Finance</option>
        </select>
        
        <label>
            <input type="checkbox" 
                   operator-can-fill="true" 
                   operator-info="newsletter opt-in">
            Subscribe to newsletter
        </label>
    </div>
    
    <button type="submit" 
            operator-can-click="true" 
            operator-info="submit form button">
        Submit
    </button>
</form>
```

## Integration with Frameworks

### React Integration

For React applications:

```jsx
// Component with Operator Tags
function ProductCard({ product }) {
  return (
    <div className="product-card" 
         operator-access="allow" 
         operator-info="product card">
      <h2 operator-info="product name">{product.name}</h2>
      <div operator-no-screenshot="true" operator-info="product image">
        <img src={product.image} alt={product.name} />
      </div>
      <p operator-info="product description">{product.description}</p>
      <p operator-info="product price">${product.price}</p>
      <button 
        operator-can-click="true" 
        operator-info="add to cart button"
        onClick={() => addToCart(product)}
      >
        Add to Cart
      </button>
    </div>
  );
}
```

Or use a custom attribute helper:

```jsx
// Helper for operator attributes
function withOperatorAttrs(props, operatorProps) {
  const attrs = {};
  Object.entries(operatorProps).forEach(([key, value]) => {
    attrs[`operator-${key}`] = value;
  });
  return { ...props, ...attrs };
}

// Usage
function ProductCard({ product }) {
  return (
    <div {...withOperatorAttrs({className: "product-card"}, {
      access: "allow",
      info: "product card"
    })}>
      {/* Content */}
    </div>
  );
}
```

### Vue Integration

For Vue applications:

```vue
<template>
  <div class="product-card" 
       operator-access="allow" 
       operator-info="product card">
    <h2 operator-info="product name">{{ product.name }}</h2>
    <div operator-no-screenshot="true" operator-info="product image">
      <img :src="product.image" :alt="product.name" />
    </div>
    <p operator-info="product description">{{ product.description }}</p>
    <p operator-info="product price">${{ product.price }}</p>
    <button 
      operator-can-click="true" 
      operator-info="add to cart button"
      @click="addToCart(product)"
    >
      Add to Cart
    </button>
  </div>
</template>
```

### Angular Integration

For Angular applications:

```html
<div class="product-card" 
     operator-access="allow" 
     operator-info="product card">
  <h2 operator-info="product name">{{ product.name }}</h2>
  <div operator-no-screenshot="true" operator-info="product image">
    <img [src]="product.image" [alt]="product.name" />
  </div>
  <p operator-info="product description">{{ product.description }}</p>
  <p operator-info="product price">${{ product.price }}</p>
  <button 
    operator-can-click="true" 
    operator-info="add to cart button"
    (click)="addToCart(product)"
  >
    Add to Cart
  </button>
</div>
```

### Server-Side Rendering

For server-rendered applications:

```javascript
// Node.js with Express example
app.get('/product/:id', (req, res) => {
  const product = getProduct(req.params.id);
  
  res.send(`
    <div class="product-card" 
         operator-access="allow" 
         operator-info="product card">
      <h2 operator-info="product name">${product.name}</h2>
      <div operator-no-screenshot="true" operator-info="product image">
        <img src="${product.image}" alt="${product.name}" />
      </div>
      <p operator-info="product description">${product.description}</p>
      <p operator-info="product price">${product.price}</p>
      <button 
        operator-can-click="true" 
        operator-info="add to cart button"
        onclick="addToCart(${product.id})"
      >
        Add to Cart
      </button>
    </div>
  `);
});
```

## Testing and Validation

### Using the Testing Tools

Operator Tags provides several testing tools to validate your implementation:

#### Highlighting Tool

To visualize operator tags on your website:

```bash
# Install dependencies
npm install playwright

# Highlight all operator tags
node playwright-highlight-operator-tags.js https://your-website.com

# Filter by specific attribute
node playwright-highlight-operator-tags.js https://your-website.com operator-access
```

#### Interactive Testing Tool

To test interactive elements:

```bash
# Test clicking on elements with operator tags
node playwright-operator-interactive.js https://your-website.com

# Specifically test elements with operator-can-click="true"
node playwright-operator-interactive.js https://your-website.com operator-can-click true
```

#### Form Testing Tool

To test form fields:

```bash
# Test elements with operator-can-fill="true"
node playwright-operator-typing.js https://your-website.com

# Test all input elements
node playwright-operator-typing.js https://your-website.com "" ""
```

### Manual Validation Checklist

Use this checklist to manually validate your implementation:

1. **Access Control**
   - [ ] Verify public content has `operator-access="allow"`
   - [ ] Verify sensitive content has `operator-access="deny"`
   - [ ] Check that conditional content has appropriate conditions

2. **Interactive Elements**
   - [ ] Verify form fields have appropriate `operator-can-fill` values
   - [ ] Check that buttons have appropriate `operator-can-click` values
   - [ ] Validate navigation links have `operator-can-navigate` values

3. **Content Protection**
   - [ ] Ensure sensitive images have `operator-no-screenshot="true"`
   - [ ] Verify content with copyright has `operator-attribution` set
   - [ ] Check legal content has `operator-no-summarize="true"` if needed

4. **Privacy**
   - [ ] Confirm PII is marked with `operator-pii="true"`
   - [ ] Verify sensitive data has appropriate `operator-privacy-level`

## Common Patterns

### Access Control Patterns

#### Public Information Pattern

For content that should be freely accessible:

```html
<div operator-access="allow" operator-info="public information">
    Content that AI agents can freely access and process.
</div>
```

#### Restricted Information Pattern

For sensitive information that should be protected:

```html
<div operator-access="deny" operator-info="sensitive information">
    Internal information that should not be processed by AI agents.
</div>
```

#### Paywall Pattern

For premium content behind a paywall:

```html
<!-- Free preview -->
<div operator-access="allow" operator-info="article preview">
    The first part of the content as a preview...
</div>

<!-- Paywall notice -->
<div operator-access="allow" operator-info="paywall notice">
    <p>To continue reading, please subscribe.</p>
    <button operator-can-click="true">Subscribe</button>
</div>

<!-- Premium content -->
<div operator-access="conditional" 
     operator-must-pay="true" 
     operator-info="premium content">
    The rest of the content behind the paywall...
</div>
```

#### Authentication Pattern

For content requiring user authentication:

```html
<!-- Public teaser -->
<div operator-access="allow" operator-info="member content teaser">
    Preview of members-only content...
</div>

<!-- Authentication notice -->
<div operator-access="allow" operator-info="login notice">
    <p>Please log in to view this content.</p>
    <button operator-can-click="true">Log In</button>
</div>

<!-- Members-only content -->
<div operator-access="conditional" 
     operator-must-authenticate="true" 
     operator-info="members-only content">
    Content for authenticated members...
</div>
```

### Form Interaction Patterns

#### Contact Form Pattern

For standard contact forms:

```html
<form operator-info="contact form">
    <label for="name">Name:</label>
    <input type="text" id="name" 
           operator-can-fill="true" 
           operator-info="name field">
    
    <label for="email">Email:</label>
    <input type="email" id="email" 
           operator-can-fill="true" 
           operator-info="email field" 
           operator-pii="true">
    
    <label for="message">Message:</label>
    <textarea id="message" 
              operator-can-fill="true" 
              operator-info="message field"></textarea>
    
    <button type="submit" 
            operator-can-click="true" 
            operator-info="submit button">
        Send Message
    </button>
</form>
```

#### Mixed Permission Form Pattern

For forms with varying field permissions:

```html
<form operator-info="registration form">
    <!-- AI can fill these fields -->
    <div>
        <label for="username">Username:</label>
        <input type="text" id="username" 
               operator-can-fill="true" 
               operator-info="username field">
    </div>
    
    <!-- AI cannot fill these sensitive fields -->
    <div>
        <label for="password">Password:</label>
        <input type="password" id="password" 
               operator-can-fill="false" 
               operator-info="password field">
    </div>
    
    <!-- AI can select options -->
    <div>
        <label for="country">Country:</label>
        <select id="country" 
                operator-can-select="true" 
                operator-info="country selection">
            <option value="us">United States</option>
            <option value="ca">Canada</option>
            <!-- More options -->
        </select>
    </div>
    
    <button type="submit" 
            operator-can-click="true" 
            operator-info="register button">
        Register
    </button>
</form>
```

### Privacy Protection Patterns

#### PII Protection Pattern

For protecting personally identifiable information:

```html
<div operator-privacy-level="high" operator-info="user profile">
    <!-- Public information -->
    <h2 operator-access="allow" operator-info="user display name">
        JohnD
    </h2>
    
    <!-- Protected PII -->
    <div operator-pii="true" operator-access="deny" operator-info="personal info">
        <p>Full Name: John Doe</p>
        <p>Email: john.doe@example.com</p>
        <p>Phone: (555) 123-4567</p>
    </div>
</div>
```

#### Healthcare Data Pattern

For healthcare information:

```html
<div operator-info="medical record">
    <!-- Public health information -->
    <div operator-access="allow" operator-info="general health info">
        <h2>Hypertension Information</h2>
        <p>General information about managing hypertension...</p>
    </div>
    
    <!-- Medical disclaimer -->
    <div operator-must-read="true" operator-info="medical disclaimer">
        <p>This information is not a substitute for professional medical advice.</p>
    </div>
    
    <!-- Patient-specific information -->
    <div operator-access="deny" 
         operator-pii="true" 
         operator-privacy-level="critical" 
         operator-data-category="health"
         operator-info="patient medical data">
        <p>Patient ID: 12345</p>
        <p>Blood Pressure: 120/80 mmHg</p>
        <p>Medications: Lisinopril 10mg daily</p>
    </div>
</div>
```

### Content Protection Patterns

#### Creative Content Pattern

For protecting creative works:

```html
<article operator-info="original article">
    <h1 operator-access="allow" operator-info="article title">
        Original Research: AI Impact on Web Design
    </h1>
    
    <div operator-access="allow" 
         operator-no-quote="false" 
         operator-attribution="© 2025 Example Research, CC-BY-4.0"
         operator-info="research content">
        <p>Our research reveals several key findings about AI's impact on web design...</p>
    </div>
    
    <figure operator-access="allow" 
            operator-no-screenshot="true"
            operator-info="proprietary diagram">
        <img src="research-diagram.png" alt="Research findings diagram">
        <figcaption>Figure 1: AI Impact Analysis</figcaption>
    </figure>
</article>
```

#### Legal Content Pattern

For legal documents:

```html
<div operator-info="legal document">
    <h1 operator-access="allow" operator-info="document title">
        Terms of Service
    </h1>
    
    <div operator-must-read="true" operator-info="important notice">
        <p>By using our service, you agree to these terms. Please read them carefully.</p>
    </div>
    
    <div operator-access="allow" 
         operator-no-summarize="true" 
         operator-no-translate="true"
         operator-info="legal terms">
        <h2>1. Acceptance of Terms</h2>
        <p>By accessing or using our services, you agree to be bound by these Terms...</p>
        
        <!-- More terms -->
    </div>
</div>
```

## Troubleshooting

### Common Issues and Solutions

#### Tags Not Being Applied Correctly

**Problem**: Elements are not showing operator-tag behavior.

**Solutions**:
- Verify syntax is correct (no typos in attribute names)
- Check for conflicting attributes
- Use the highlighting tool to confirm tag application
- Ensure nested elements aren't creating conflicts

#### Performance Concerns

**Problem**: Too many operator tags causing performance issues.

**Solutions**:
- Apply tags to container elements instead of every child
- Use HTTP headers for site-wide policies
- Focus on critical elements only
- Implement tags progressively, starting with key sections

#### Framework Integration Issues

**Problem**: Difficulties adding custom attributes in frameworks.

**Solutions**:
- For React, use `{...{"operator-access": "allow"}}` syntax
- For Vue, use `v-bind:operator-access="'allow'"` or `:operator-access="'allow'"`
- Use component wrappers to standardize tag application
- Create helper functions to generate operator attributes

#### Tag Inheritance Questions

**Problem**: Confusion about how nested elements inherit tags.

**Solutions**:
- Generally, child attributes override parent attributes
- Be explicit rather than relying on inheritance
- Use the highlighting tool to visualize actual tag application
- Document your inheritance approach for consistency

### Getting Help

If you encounter issues not covered here:

1. Check the [[FAQs](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/FAQs)](FAQs) for common questions
2. Use the [[testing tools](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/Testing-Tools)](Testing-Tools) to diagnose problems
3. Search existing [[GitHub issues](https://github.com/OperatorTags/operator-tags/issues)](https://github.com/OperatorTags/operator-tags/issues)
4. Ask in the [[GitHub Discussions](https://github.com/OperatorTags/operator-tags/discussions)](https://github.com/OperatorTags/operator-tags/discussions)
5. Open a new issue for bugs or feature requests

## Deployment Considerations

### Production Performance

For optimal performance in production:

1. **Minification**: Ensure your HTML minifier preserves operator attributes
2. **HTTP Headers**: Use HTTP headers for site-wide policies when possible
3. **Selective Application**: Target specific sections rather than tagging everything
4. **Cache Headers**: Set appropriate cache headers to reduce load times

### Documentation

Document your implementation for your team:

1. Create internal guidelines for content creators
2. Document which sections of your site use Operator Tags
3. Establish patterns for consistent implementation
4. Track changes to your Operator Tags implementation

### Monitoring

Monitor the effectiveness of your implementation:

1. Regularly check for missed sensitive content
2. Test with AI assistants to verify behavior
3. Update tags as your content changes
4. Stay current with the latest standard updates

## Next Steps

After implementing Operator Tags:

1. Review the [[Best Practices](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/Best-Practices)](Best-Practices) guide
2. Explore [[Use Cases](https://github.com/subhashnofrills/operatortags/wiki/Implementation-Guide/Use-Cases)](Use-Cases) for industry-specific implementations
3. Consider contributing to the standard
4. Add the Operator Tags badge to your site to show compliance

By following this implementation guide, you'll be able to effectively implement Operator Tags on your website and control how AI agents interact with your content.