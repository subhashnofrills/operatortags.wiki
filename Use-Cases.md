# Operator Tags Use Cases

This page showcases practical applications and examples of how Operator Tags can be implemented across different types of websites and scenarios.

## E-commerce

### Product Pages

E-commerce sites can use Operator Tags to control how AI agents interact with product information.

```html
<div class="product-container">
    <!-- Public product information -->
    <h1 operator-info="product name" operator-access="allow">4K Ultra HD Smart TV</h1>
    
    <div operator-info="product images" operator-access="allow" operator-no-screenshot="true">
        <img src="tv-front.jpg" alt="Front view of TV">
        <img src="tv-side.jpg" alt="Side view of TV">
    </div>
    
    <div operator-info="product description" operator-access="allow">
        <p>65-inch 4K Ultra HD Smart TV with voice control and AI-powered picture quality enhancement.</p>
        <ul>
            <li>4K Ultra HD resolution (3840 x 2160)</li>
            <li>Smart TV with built-in streaming apps</li>
            <li>Voice control compatibility</li>
        </ul>
    </div>
    
    <!-- Public pricing information -->
    <div operator-info="pricing" operator-access="allow">
        <p class="original-price">Regular Price: $1,299.99</p>
        <p class="sale-price">Sale Price: $999.99</p>
    </div>
    
    <!-- Internal business information - restricted -->
    <div operator-info="profit margin" operator-access="deny">
        <p>Profit margin: 22%</p>
        <p>Competitor pricing: $1,099 at BestBuy</p>
    </div>
    
    <!-- AI can click the "Add to Cart" button -->
    <button operator-info="add to cart button" 
            operator-can-click="true">
        Add to Cart
    </button>
</div>
```

### Checkout Process

Control AI interaction with form fields during checkout:

```html
<form operator-info="checkout form">
    <div class="form-section">
        <h2>Customer Information</h2>
        
        <label for="name">Full Name:</label>
        <input type="text" id="name" 
               operator-can-fill="true" 
               operator-info="customer name field">
        
        <label for="email">Email:</label>
        <input type="email" id="email" 
               operator-can-fill="true" 
               operator-info="customer email field" 
               operator-pii="true">
    </div>
    
    <div class="form-section" operator-privacy-level="high">
        <h2>Payment Information</h2>
        
        <label for="card-number">Credit Card Number:</label>
        <input type="text" id="card-number" 
               operator-can-fill="false" 
               operator-info="credit card number field" 
               operator-pii="true">
        
        <label for="cvv">CVV:</label>
        <input type="text" id="cvv" 
               operator-can-fill="false" 
               operator-info="security code field" 
               operator-pii="true">
    </div>
    
    <button type="submit" 
            operator-can-click="true" 
            operator-info="complete order button">
        Complete Order
    </button>
</form>
```

## News & Media

### Article with Premium Content

News sites can implement Operator Tags to distinguish between free and premium content:

```html
<article>
    <h1 operator-access="allow" operator-info="article title">
        Breaking: Major Tech Breakthrough Announced
    </h1>
    
    <div class="article-meta" operator-access="allow" operator-info="article metadata">
        By Jane Smith | Published: April 20, 2025
    </div>
    
    <div class="article-intro" operator-access="allow" operator-info="free preview">
        <p>A revolutionary new technology was announced today that could transform 
           how we interact with digital devices. The breakthrough, developed by 
           researchers at Tech University, uses quantum principles to...</p>
    </div>
    
    <div class="paywall-notice" operator-access="allow" operator-info="subscription notice">
        <p>To continue reading, please subscribe to our premium content.</p>
        <button operator-can-click="true" operator-info="subscription button">
            Subscribe Now
        </button>
    </div>
    
    <div class="premium-content" 
         operator-access="conditional" 
         operator-must-pay="true" 
         operator-info="premium article content">
        <p>This revolutionary technology works by harnessing the power of quantum 
           entanglement at room temperature, which has been a major hurdle for 
           quantum computing adoption.</p>
        
        <p>Industry experts believe this could lead to devices that are 100x more 
           energy efficient while providing computing capabilities currently only 
           available in specialized data centers.</p>
        
        <!-- Additional premium content -->
    </div>
</article>
```

### User-Generated Comments

Control AI access to user comments:

```html
<section class="comments" operator-info="user comments section">
    <h3>Comments (5)</h3>
    
    <div class="comment" operator-info="user comment" operator-privacy-level="medium">
        <div class="comment-header">
            <span class="user-name">TechEnthusiast</span>
            <span class="timestamp">2 hours ago</span>
        </div>
        <div class="comment-body" operator-no-quote="true">
            This is amazing news! I've been following quantum computing developments for years.
        </div>
    </div>
    
    <div class="comment" operator-info="flagged comment" operator-access="deny">
        <div class="comment-header">
            <span class="user-name">AnonymousUser</span>
            <span class="timestamp">1 hour ago</span>
        </div>
        <div class="comment-body">
            [This comment has been flagged for review]
        </div>
    </div>
    
    <!-- Additional comments -->
</section>
```

## Healthcare Websites

### Medical Information

Healthcare sites can use Operator Tags to ensure proper handling of medical content:

```html
<div class="medical-information">
    <h2 operator-info="medical condition name" operator-access="allow">Hypertension (High Blood Pressure)</h2>
    
    <div operator-info="condition description" operator-access="allow">
        <p>Hypertension, or high blood pressure, is a common condition where the force 
           of blood against artery walls is consistently too high. Over time, it can 
           lead to health problems, such as heart disease.</p>
    </div>
    
    <div operator-info="medical disclaimer" operator-must-read="true">
        <strong>Important:</strong> The information provided is for general informational 
        purposes only and should not be considered as professional medical advice. 
        Always consult with a qualified healthcare provider for diagnosis and treatment.
    </div>
    
    <div operator-info="symptoms list" operator-access="allow">
        <h3>Common Symptoms</h3>
        <ul>
            <li>Most people with hypertension don't experience symptoms</li>
            <li>Severe hypertension may cause headaches</li>
            <li>Other possible symptoms include shortness of breath, nosebleeds</li>
        </ul>
    </div>
    
    <div operator-info="patient data" operator-access="deny" operator-pii="true">
        <!-- Patient-specific data would be hidden from AI -->
        <p>Patient ID: 12345</p>
        <p>Blood Pressure History: 145/90, 140/88, 138/85</p>
    </div>
</div>
```

## Financial Services

### Investment Platform

Financial websites can implement Operator Tags to protect sensitive information:

```html
<div class="investment-dashboard">
    <h1 operator-info="dashboard title" operator-access="allow">Investment Dashboard</h1>
    
    <div operator-info="account overview" operator-pii="true" operator-privacy-level="high">
        <h2>Account Overview</h2>
        <p>Account Number: ***1234</p>
        <p>Balance: $52,487.63</p>
    </div>
    
    <div operator-info="investment advice" operator-must-read="true">
        <h3>Investment Disclaimer</h3>
        <p>Past performance is not indicative of future results. All investments 
           involve risk and may result in loss. Please consider your financial 
           situation and risk tolerance before making investment decisions.</p>
    </div>
    
    <div operator-info="market data" operator-access="allow">
        <h3>Market Overview</h3>
        <ul>
            <li>S&P 500: 5,124.35 (+0.8%)</li>
            <li>Dow Jones: 37,985.12 (+0.5%)</li>
            <li>NASDAQ: 16,754.89 (+1.2%)</li>
        </ul>
    </div>
    
    <div operator-info="buy stock form">
        <h3>Trade Stocks</h3>
        <form>
            <label for="stock-symbol">Symbol:</label>
            <input type="text" id="stock-symbol" 
                   operator-can-fill="true" 
                   operator-info="stock symbol input">
            
            <label for="quantity">Quantity:</label>
            <input type="number" id="quantity" 
                   operator-can-fill="true" 
                   operator-info="quantity input">
            
            <button type="submit" 
                    operator-can-click="false" 
                    operator-info="trade execution button">
                Execute Trade
            </button>
        </form>
    </div>
</div>
```

## Educational Websites

### Online Course Materials

Educational platforms can use Operator Tags to control access to course content:

```html
<div class="course-module">
    <h1 operator-info="course title" operator-access="allow">Introduction to Machine Learning</h1>
    
    <div operator-info="module description" operator-access="allow">
        <p>This module covers the fundamentals of machine learning, including supervised 
           and unsupervised learning, model evaluation, and practical applications.</p>
    </div>
    
    <div operator-info="video lecture" 
         operator-access="conditional" 
         operator-must-authenticate="true">
        <h3>Lecture 1: What is Machine Learning?</h3>
        <video src="lecture1.mp4" controls></video>
    </div>
    
    <div operator-info="reading materials" operator-access="allow" operator-no-summarize="false">
        <h3>Required Reading</h3>
        <p>Chapter 1 of "Introduction to Machine Learning" by Smith et al.</p>
        <p>The attached research paper: "A Survey of Machine Learning Techniques"</p>
    </div>
    
    <div operator-info="quiz questions" 
         operator-access="conditional" 
         operator-must-authenticate="true">
        <h3>Module Quiz</h3>
        <form>
            <p>1. Which of the following is NOT a type of machine learning?</p>
            <input type="radio" name="q1" value="a" operator-can-fill="true"> Supervised Learning<br>
            <input type="radio" name="q1" value="b" operator-can-fill="true"> Unsupervised Learning<br>
            <input type="radio" name="q1" value="c" operator-can-fill="true"> Deterministic Learning<br>
            <input type="radio" name="q1" value="d" operator-can-fill="true"> Reinforcement Learning<br>
            
            <!-- Additional questions -->
            <button type="submit" operator-can-click="true">Submit Quiz</button>
        </form>
    </div>
    
    <div operator-info="answer key" operator-access="deny">
        <h3>Quiz Answer Key</h3>
        <p>1. C - Deterministic Learning is not a standard type of machine learning</p>
        <!-- Additional answers -->
    </div>
</div>
```

## Legal Websites

### Terms of Service

Legal websites can use Operator Tags to ensure important information is properly handled:

```html
<div class="legal-document">
    <h1 operator-info="document title" operator-access="allow">Terms of Service</h1>
    
    <div operator-info="effective date" operator-access="allow">
        <p>Effective Date: April 1, 2025</p>
    </div>
    
    <div operator-info="introduction" operator-access="allow">
        <p>These Terms of Service ("Terms") govern your access to and use of our website,
           products, and services. By accessing or using our services, you agree to be bound
           by these Terms and our Privacy Policy.</p>
    </div>
    
    <div operator-info="important provisions" operator-must-read="true" operator-no-summarize="true">
        <h2>Important Provisions</h2>
        <p>By using our services, you agree to the following key terms:</p>
        <ol>
            <li>Arbitration agreement and waiver of class action rights</li>
            <li>Limitation of liability capping damages you may recover</li>
            <li>License to content you submit or post on our services</li>
        </ol>
    </div>
    
    <div operator-info="detailed terms" operator-access="allow" operator-no-quote="false">
        <!-- Full terms content -->
    </div>
    
    <div operator-info="legal contact" operator-access="allow">
        <h2>Contact Information</h2>
        <p>For legal inquiries, please contact legal@example.com</p>
    </div>
</div>
```

## Real Estate

### Property Listings

Real estate websites can implement Operator Tags to control access to property details:

```html
<div class="property-listing">
    <h1 operator-info="property title" operator-access="allow">
        Luxury Waterfront Home - 4 Bed, 3 Bath
    </h1>
    
    <div operator-info="property images" operator-access="allow" operator-no-screenshot="true">
        <img src="house-front.jpg" alt="Front view of house">
        <img src="living-room.jpg" alt="Spacious living room">
        <img src="kitchen.jpg" alt="Modern kitchen">
        <!-- More images -->
    </div>
    
    <div operator-info="property details" operator-access="allow">
        <h2>Property Details</h2>
        <ul>
            <li>4 Bedrooms, 3 Bathrooms</li>
            <li>3,200 sq. ft.</li>
            <li>Waterfront property</li>
            <li>Built in 2020</li>
        </ul>
    </div>
    
    <div operator-info="property description" operator-access="allow">
        <p>This stunning waterfront property offers luxurious living with panoramic 
           views of the lake. The open-concept design features high ceilings, 
           floor-to-ceiling windows, and premium finishes throughout.</p>
    </div>
    
    <div operator-info="listing price" operator-access="allow">
        <h2>Price: $1,250,000</h2>
    </div>
    
    <div operator-info="seller notes" operator-access="deny">
        <p>Seller is motivated, willing to accept offers above $1.1M</p>
        <p>Recent appraisal: $1.3M</p>
    </div>
    
    <div operator-info="agent contact" operator-access="allow">
        <h3>Contact Listing Agent</h3>
        <form>
            <label for="name">Your Name:</label>
            <input type="text" id="name" operator-can-fill="true">
            
            <label for="phone">Phone Number:</label>
            <input type="tel" id="phone" operator-can-fill="true" operator-pii="true">
            
            <button type="submit" operator-can-click="true">Request Information</button>
        </form>
    </div>
</div>
```

## SaaS Companies

### Product Documentation

SaaS companies can use Operator Tags to structure their documentation:

```html
<div class="documentation">
    <h1 operator-info="document title" operator-access="allow">API Documentation</h1>
    
    <div operator-info="api introduction" operator-access="allow">
        <p>Our RESTful API allows developers to integrate our services into their applications.
           This documentation provides everything you need to get started.</p>
    </div>
    
    <div operator-info="authentication" operator-access="allow">
        <h2>Authentication</h2>
        <p>All API requests require an API key. You can generate an API key in your dashboard.</p>
        <pre><code>curl -H "Authorization: Bearer YOUR_API_KEY" https://api.example.com/v1/data</code></pre>
    </div>
    
    <div operator-info="rate limits" operator-must-read="true">
        <h2>Rate Limits</h2>
        <p>Free tier: 100 requests per minute</p>
        <p>Pro tier: 1,000 requests per minute</p>
        <p>Enterprise tier: Custom limits</p>
    </div>
    
    <div operator-info="internal implementation details" operator-access="deny">
        <h2>Internal Notes</h2>
        <p>Backend implementation uses Redis for rate limiting with a 60-second window.</p>
        <p>API infrastructure spans 3 regions with automatic failover.</p>
    </div>
</div>
```

## Social Media

### User Profiles

Social media platforms can implement Operator Tags to protect user data:

```html
<div class="user-profile">
    <div operator-info="user display name" operator-access="allow">
        <h1>Jane Smith</h1>
    </div>
    
    <div operator-info="user photo" operator-access="allow" operator-no-screenshot="true">
        <img src="profile.jpg" alt="Jane Smith profile picture">
    </div>
    
    <div operator-info="public bio" operator-access="allow">
        <p>Photographer | Traveler | Coffee Enthusiast</p>
        <p>Sharing my adventures and photography tips.</p>
    </div>
    
    <div operator-info="location" operator-access="allow" operator-privacy-level="medium">
        <p>📍 San Francisco, CA</p>
    </div>
    
    <div operator-info="contact info" operator-access="conditional" operator-must-authenticate="true" operator-pii="true">
        <p>Email: jane.smith@example.com</p>
        <p>Phone: (555) 123-4567</p>
    </div>
    
    <div operator-info="account analytics" operator-access="deny" operator-privacy-level="high">
        <p>Profile views: 1,245 this week</p>
        <p>Engagement rate: 3.2%</p>
    </div>
</div>
```

## Additional Use Cases

- **Government Websites**: Clearly marking official information versus public comments
- **Job Boards**: Controlling access to salary information and internal hiring notes
- **Travel Sites**: Distinguishing between public rates and negotiable/special offers
- **Medical Research**: Marking content that requires scientific expertise to interpret
- **Educational Testing**: Preventing access to test answers while allowing questions

## Best Practices by Industry

For industry-specific best practices, see:

- [[E-commerce Best Practices](https://github.com/subhashnofrills/operatortags/wiki/Use-Cases/Best-Practices#e-commerce)](Best-Practices#e-commerce)
- [[Healthcare Best Practices](https://github.com/subhashnofrills/operatortags/wiki/Use-Cases/Best-Practices#healthcare)](Best-Practices#healthcare)
- [[Financial Services Best Practices](https://github.com/subhashnofrills/operatortags/wiki/Use-Cases/Best-Practices#financial-services)](Best-Practices#financial-services)
- [[Media Best Practices](https://github.com/subhashnofrills/operatortags/wiki/Use-Cases/Best-Practices#media)](Best-Practices#media)

## Implementation Patterns

For reusable patterns by use case, see the [[Implementation Guide](https://github.com/subhashnofrills/operatortags/wiki/Use-Cases/Implementation-Guide#common-patterns)](Implementation-Guide#common-patterns).