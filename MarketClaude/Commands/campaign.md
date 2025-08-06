# /mc:campaign - Campaign Management Command

Strategic campaign creation and management with intelligent orchestration across marketing channels.

## Command Structure
```yaml
---
command: "/mc:campaign"
category: "Campaign Management & Orchestration"
purpose: "End-to-end campaign creation, management, and optimization"
wave-enabled: true
performance-profile: "optimization"
---
```

## Auto-Persona Activation
- **Primary**: Brand, Performance, Strategic
- **Secondary**: Creative, Content, Automation (context-dependent)
- **Collaborative**: Multi-persona for complex campaigns

## MCP Server Integration
- **Email Platforms**: Mailchimp, Resend, ConvertKit
- **Social Media**: Buffer, Hootsuite, Sprout Social
- **Advertising**: Facebook Ads, Google Ads, LinkedIn Ads
- **CRM**: HubSpot, Salesforce, Pipedrive
- **Analytics**: Google Analytics, Adobe Analytics

## Usage Patterns

### Basic Campaign Creation
```
/mc:campaign "Q1 Product Launch"
/mc:campaign "Holiday Sales Campaign" --channel email,social --budget 50000
/mc:campaign "Lead Generation Campaign" --audience enterprise --funnel awareness
```

### Advanced Campaign Management
```
/mc:campaign "Integrated Brand Campaign" 
  --channels email,social,paid,content
  --audience "tech_professionals,decision_makers"
  --budget 100000
  --duration 90days
  --objectives "brand_awareness,lead_generation"
  --kpi "reach,engagement,mqls,pipeline"
```

### Multi-Channel Orchestration
```
/mc:campaign "Product Launch Sequence"
  --sequence true
  --phase1 "teaser,social,influencer"
  --phase2 "announcement,email,pr"  
  --phase3 "launch,paid,retargeting"
  --coordination true
```

## Command Processing Flow

### 1. Campaign Strategy Development
**Strategic Persona Activation**
- Analyze campaign objectives and success criteria
- Develop messaging strategy and positioning
- Create audience targeting and segmentation plan
- Design customer journey and touchpoint mapping

### 2. Creative & Content Planning  
**Creative & Brand Persona Activation**
- Develop creative concepts and messaging framework
- Ensure brand consistency across all materials
- Create content calendar and asset requirements
- Design creative templates and brand guidelines

### 3. Channel Strategy & Integration
**Performance & Automation Persona Activation**
- Select optimal marketing channels based on audience and objectives
- Set up tracking and attribution across all touchpoints
- Configure marketing automation workflows
- Establish performance benchmarks and optimization triggers

### 4. Campaign Execution Planning
**All Personas Collaborative**
- Create detailed campaign timeline and milestones
- Assign responsibilities and approval workflows
- Set up performance monitoring and reporting
- Establish optimization and testing protocols

## Output Specifications

### Campaign Strategy Document
```markdown
# Campaign: [Campaign Name]

## Executive Summary
- **Objective**: Primary campaign goal and success metrics
- **Target Audience**: Detailed persona and segmentation
- **Budget Allocation**: Channel-specific budget distribution
- **Timeline**: Launch schedule and key milestones

## Strategic Framework
- **Positioning**: Key messaging and value proposition
- **Customer Journey**: Awareness → Consideration → Decision → Retention
- **Channel Mix**: Selected channels and rationale
- **Success Metrics**: KPIs and measurement framework

## Creative Direction
- **Brand Guidelines**: Voice, tone, visual identity
- **Messaging Framework**: Core messages by audience segment
- **Content Requirements**: Asset types and specifications
- **Creative Calendar**: Content production and publication schedule

## Implementation Plan
- **Phase 1**: Pre-launch setup and content creation
- **Phase 2**: Campaign launch and initial optimization
- **Phase 3**: Performance optimization and scaling
- **Phase 4**: Results analysis and post-campaign evaluation
```

### Technical Implementation
```yaml
campaign_configuration:
  name: "Q1_Product_Launch"
  channels:
    email:
      platform: "mailchimp"
      segments: ["existing_customers", "prospects", "leads"]
      automation: "welcome_series,nurture_sequence"
    social:
      platforms: ["linkedin", "twitter", "facebook"]  
      content_types: ["posts", "stories", "videos"]
      scheduling: "buffer_integration"
    paid:
      platforms: ["google_ads", "facebook_ads", "linkedin_ads"]
      budget_allocation: "search:40%, social:35%, display:25%"
      targeting: "lookalike_audiences,keyword_targets"
  tracking:
    utm_parameters: true
    conversion_pixels: ["facebook", "google", "linkedin"]
    attribution_model: "data_driven"
    reporting_frequency: "weekly"
```

## Advanced Features

### Campaign Orchestration
- **Cross-Channel Messaging**: Coordinated messaging across all touchpoints
- **Timing Optimization**: AI-powered send time optimization
- **Audience Synchronization**: Unified audience management across platforms
- **Performance Balancing**: Dynamic budget allocation based on performance

### AI-Powered Optimization
- **Predictive Audiences**: AI-generated lookalike and custom audiences  
- **Dynamic Creative**: Automated creative testing and optimization
- **Bid Optimization**: Automated bid management across paid channels
- **Content Optimization**: AI-powered content performance improvement

### Performance Intelligence
- **Real-time Dashboards**: Live campaign performance monitoring
- **Automated Alerts**: Performance threshold and anomaly detection
- **Predictive Analytics**: Forecast campaign performance and outcomes
- **Attribution Modeling**: Multi-touch attribution and customer journey analysis

## Integration Examples

### HubSpot Campaign Integration
```javascript
// Auto-generate HubSpot campaign and workflows
const campaignSetup = {
  name: "Q1_Product_Launch",
  workflows: [
    "email_nurture_sequence",
    "lead_scoring_model", 
    "sales_notification_triggers"
  ],
  lists: [
    "campaign_audience",
    "engaged_prospects",
    "conversion_ready"
  ]
}
```

### Google Analytics Campaign Tracking
```javascript
// Auto-configure GA4 campaign tracking
const analyticsConfig = {
  campaign_parameters: {
    source: "marketclaude",
    medium: "integrated_campaign",
    campaign: "q1_product_launch",
    term: "product_keywords",
    content: "campaign_creative_v1"
  },
  conversion_events: [
    "lead_generation",
    "demo_request", 
    "trial_signup",
    "purchase"
  ]
}
```

This campaign command provides comprehensive campaign management capabilities while maintaining the systematic approach and evidence-based methodology that makes SuperClaude effective for development workflows.
