# /mc:content - Content Creation & Management Command

AI-powered content creation with brand consistency, audience optimization, and multi-channel distribution.

## Command Structure
```yaml
---
command: "/mc:content"
category: "Content Creation & Strategy" 
purpose: "Brand-aligned content generation across formats and channels"
wave-enabled: true
performance-profile: "standard"
---
```

## Auto-Persona Activation
- **Primary**: Creative, Brand, Content
- **Secondary**: Strategic, Performance (optimization-focused)
- **Collaborative**: Multi-persona for complex content strategies

## MCP Server Integration
- **Content Management**: WordPress, Contentful, Notion
- **Design Tools**: Canva, Figma, Adobe Creative Suite
- **Social Media**: Buffer, Hootsuite, Later
- **SEO Tools**: SEMrush, Ahrefs, Moz
- **Analytics**: Google Analytics, Social Media Analytics

## Usage Patterns

### Content Creation by Type
```
/mc:content "Blog post about email marketing trends"
/mc:content "Social media campaign for product launch" --platform instagram,linkedin
/mc:content "Email newsletter series" --frequency weekly --segments 3
/mc:content "Video script for product demo" --length 2min --audience technical
```

### Content Strategy Development
```
/mc:content "Q1 Content Strategy"
  --content-types "blog,social,email,video,webinar"
  --themes "thought_leadership,product_education,customer_stories"
  --distribution "owned,earned,paid"
  --seo-focus "marketing_automation,lead_generation"
```

### Brand-Specific Content
```
/mc:content "Thought leadership article series"
  --brand-voice "authoritative,helpful,data-driven" 
  --target-persona "marketing_directors,vp_marketing"
  --content-pillar "marketing_strategy"
  --cta "demo_request"
```

## Command Processing Flow

### 1. Content Strategy & Planning
**Strategic & Brand Persona Activation**
- Analyze content objectives and target audience
- Develop content themes and messaging framework
- Create content calendar and distribution strategy
- Ensure alignment with overall marketing strategy

### 2. Content Creation & Optimization
**Creative & Content Persona Activation**  
- Generate content based on brief and brand guidelines
- Optimize for SEO and audience engagement
- Create variations for different channels and audiences
- Ensure brand voice and tone consistency

### 3. Distribution & Promotion
**Performance & Automation Persona Activation**
- Optimize content for each distribution channel
- Set up automated distribution workflows
- Configure performance tracking and analytics
- Plan content promotion and amplification strategy

## Content Types & Specifications

### Blog Content
```yaml
blog_content:
  structure:
    - headline: "SEO-optimized, attention-grabbing"
    - introduction: "Hook, problem statement, preview"
    - body: "Structured sections with headers, data, examples"
    - conclusion: "Summary, key takeaways, clear CTA"
  optimization:
    - seo_keywords: "Primary and secondary keyword integration"
    - readability: "Flesch-Kincaid score 60+"
    - length: "1500-3000 words (topic dependent)"
    - internal_links: "3-5 relevant internal links"
```

### Social Media Content
```yaml
social_content:
  platforms:
    linkedin:
      - post_length: "150-300 characters for optimal engagement"
      - hashtags: "3-5 relevant industry hashtags"
      - content_types: "industry_insights,company_updates,thought_leadership"
    instagram:
      - visual_focus: "High-quality images/graphics required"
      - caption_length: "125-150 characters"
      - story_content: "Behind-scenes,quick_tips,polls"
    twitter:
      - character_limit: "280 characters max"
      - thread_strategy: "Break complex topics into threads"
      - engagement_tactics: "Questions,polls,retweets_with_commentary"
```

### Email Marketing Content
```yaml
email_content:
  types:
    newsletter:
      - subject_line: "35-50 characters for mobile optimization"
      - preview_text: "90-110 characters"
      - content_structure: "Header,main_content,social_links,unsubscribe"
    nurture_sequence:
      - email_1: "Welcome and value proposition"
      - email_2: "Educational content and social proof"  
      - email_3: "Product demo or trial offer"
      - email_4: "Customer success stories"
      - email_5: "Special offer or consultation CTA"
```

### Video Content
```yaml
video_content:
  script_structure:
    - hook: "First 3 seconds to capture attention"
    - introduction: "Problem statement and credibility"
    - body: "Solution presentation with visuals/examples"
    - conclusion: "Summary and strong CTA"
  optimization:
    - length: "2-10 minutes depending on platform and purpose"
    - captions: "Auto-generated and manually reviewed"
    - thumbnails: "A/B tested for click-through optimization"
```

## Brand Consistency Framework

### Voice & Tone Guidelines
```yaml
brand_voice:
  personality_traits:
    - authoritative: "Industry expertise and thought leadership"
    - helpful: "Solutions-focused and educational"
    - data_driven: "Evidence-based recommendations"
    - approachable: "Professional but conversational"

  tone_variations:
    educational_content: "Informative, authoritative, helpful"
    social_media: "Conversational, engaging, authentic"  
    sales_content: "Confident, benefit-focused, urgency"
    customer_support: "Empathetic, solution-oriented, patient"
```

### Content Quality Standards
```yaml
quality_checklist:
  accuracy:
    - fact_checking: "Verify all statistics and claims"
    - source_citation: "Link to authoritative sources"
    - expert_review: "SME validation for technical content"

  brand_alignment:
    - voice_consistency: "Match established brand voice"
    - visual_standards: "Adhere to brand style guide"
    - messaging_alignment: "Support key brand messages"

  optimization:
    - seo_best_practices: "Keyword optimization without keyword stuffing"
    - mobile_optimization: "Mobile-friendly formatting"
    - accessibility: "Alt text, proper heading structure"
```

## Advanced Features

### AI-Powered Content Enhancement
- **Content Optimization**: AI-powered suggestions for engagement and conversion
- **Personalization**: Dynamic content adaptation for different audience segments
- **A/B Testing**: Automated content variation testing and optimization
- **Performance Prediction**: AI models to predict content performance

### Multi-Channel Distribution
- **Automated Publishing**: Scheduled content distribution across channels
- **Format Adaptation**: Auto-adapt content for different platform requirements
- **Cross-Promotion**: Coordinate content promotion across all marketing channels
- **Repurposing Strategy**: Transform long-form content into multiple formats

### Content Performance Analytics
- **Engagement Tracking**: Monitor likes, shares, comments, and time-on-page
- **Conversion Attribution**: Track content impact on lead generation and sales
- **SEO Performance**: Monitor search rankings and organic traffic
- **ROI Analysis**: Calculate content marketing return on investment

## Integration Examples

### WordPress Content Management
```javascript
// Auto-publish optimized blog content
const contentPublishing = {
  title: "AI-Generated SEO Title",
  content: "Optimized blog content with proper formatting",
  categories: ["Marketing Strategy", "Lead Generation"],
  tags: ["email marketing", "automation", "ROI"],
  seo_settings: {
    meta_description: "160-character SEO description",
    focus_keyword: "email marketing automation",
    canonical_url: "custom_canonical_if_needed"
  }
}
```

### Social Media Automation
```javascript
// Multi-platform social media scheduling
const socialDistribution = {
  content_variations: {
    linkedin: "Professional, industry-focused version",
    twitter: "Concise version with relevant hashtags", 
    instagram: "Visual-first version with engaging caption"
  },
  scheduling: {
    linkedin: "Tuesday 9AM EST",
    twitter: "Monday 2PM EST",
    instagram: "Wednesday 11AM EST"
  }
}
```

This content command provides comprehensive content creation and management capabilities while ensuring brand consistency and optimization across all marketing channels.
