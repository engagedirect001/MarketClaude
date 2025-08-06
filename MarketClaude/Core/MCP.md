# MCP.md - MarketClaude MCP Server Integration

Marketing-specific MCP (Model Context Protocol) server integrations for enhanced functionality.

## Core Marketing MCP Servers

### Email Marketing Integration
**Mailchimp MCP Server**
```json
{
  "name": "mailchimp-mcp", 
  "description": "Mailchimp API integration for email campaigns",
  "capabilities": ["campaign_management", "list_management", "analytics", "automation"],
  "auto_connect": ["email", "campaign", "automate", "measure"]
}
```

**Resend MCP Server** 
```json
{
  "name": "resend-mcp",
  "description": "Resend API for transactional emails",
  "capabilities": ["transactional_email", "templates", "analytics"],
  "auto_connect": ["email", "automate"]
}
```

### CRM & Customer Data
**HubSpot MCP Server**
```json
{
  "name": "hubspot-mcp",
  "description": "HubSpot CRM and marketing automation",
  "capabilities": ["crm", "lead_management", "marketing_automation", "analytics"],
  "auto_connect": ["segment", "automate", "measure", "funnel"]
}
```

**Salesforce MCP Server**
```json
{
  "name": "salesforce-mcp", 
  "description": "Salesforce CRM integration",
  "capabilities": ["crm", "lead_scoring", "opportunity_tracking"],
  "auto_connect": ["segment", "measure", "funnel"]
}
```

### Analytics & Performance
**Google Analytics MCP Server**
```json
{
  "name": "google-analytics-mcp",
  "description": "Google Analytics 4 integration", 
  "capabilities": ["web_analytics", "conversion_tracking", "audience_insights"],
  "auto_connect": ["analyze", "measure", "research", "segment"]
}
```

**Facebook Ads MCP Server**
```json
{
  "name": "facebook-ads-mcp",
  "description": "Meta advertising platform integration",
  "capabilities": ["campaign_management", "audience_targeting", "performance_analytics"],
  "auto_connect": ["campaign", "analyze", "optimize", "segment"]
}
```

**Google Ads MCP Server**
```json
{
  "name": "google-ads-mcp",
  "description": "Google Ads API integration",
  "capabilities": ["search_ads", "display_ads", "performance_tracking", "keyword_research"],
  "auto_connect": ["campaign", "research", "optimize", "budget"]
}
```

### Social Media Management  
**Social Media MCP Server**
```json
{
  "name": "social-media-mcp",
  "description": "Multi-platform social media management",
  "capabilities": ["post_scheduling", "engagement_tracking", "social_listening"],
  "auto_connect": ["social", "content", "research", "measure"]
}
```

**LinkedIn Ads MCP Server**
```json
{
  "name": "linkedin-ads-mcp", 
  "description": "LinkedIn advertising integration",
  "capabilities": ["b2b_advertising", "lead_generation", "audience_targeting"],
  "auto_connect": ["campaign", "segment", "research"]
}
```

### Content & Creative
**Content Management MCP Server**
```json
{
  "name": "content-management-mcp",
  "description": "Content creation and management tools",
  "capabilities": ["content_generation", "asset_management", "workflow_automation"],
  "auto_connect": ["content", "brand", "social"]
}
```

**Design Tools MCP Server**
```json
{
  "name": "design-tools-mcp",
  "description": "Creative design platform integration", 
  "capabilities": ["graphic_design", "brand_assets", "template_management"],
  "auto_connect": ["content", "brand", "creative"]
}
```

### Market Intelligence
**Competitive Intelligence MCP Server**
```json
{
  "name": "competitive-intel-mcp",
  "description": "Competitive analysis and market intelligence",
  "capabilities": ["competitor_tracking", "market_analysis", "trend_identification"],
  "auto_connect": ["research", "competitor", "strategy"]
}
```

**SEO Tools MCP Server**
```json
{
  "name": "seo-tools-mcp",
  "description": "SEO analysis and optimization tools",
  "capabilities": ["keyword_research", "rank_tracking", "technical_seo"],
  "auto_connect": ["research", "content", "optimize"]
}
```

## MCP Server Auto-Connection Rules

### Command-Based Activation
MarketClaude automatically connects to relevant MCP servers based on the command being executed:

**Campaign Management** (`/mc:campaign`)
- Activates: Email platform MCPs, Social media MCPs, Advertising platform MCPs
- Purpose: Enable full campaign creation and management across channels

**Analytics & Measurement** (`/mc:analyze`, `/mc:measure`) 
- Activates: Analytics MCPs, Advertising platform MCPs, CRM MCPs
- Purpose: Gather comprehensive performance data and insights

**Content Creation** (`/mc:content`)
- Activates: Content management MCPs, Design MCPs, Social media MCPs
- Purpose: Create and manage content across all marketing channels

**Audience Research** (`/mc:research`, `/mc:segment`)
- Activates: Analytics MCPs, CRM MCPs, Competitive intelligence MCPs
- Purpose: Gather audience insights and market intelligence

### Context-Aware Integration
MCP servers provide contextual information based on:
- Current campaign objectives
- Target audience segments  
- Marketing channel requirements
- Performance optimization needs
- Brand guidelines and compliance

### Data Flow Architecture
```
MarketClaude Command → Auto-Connect MCPs → Data Retrieval → Analysis → Recommendations → Action Items
```

## MCP Server Configuration

### Installation Requirements
Each MCP server requires proper authentication and configuration:

```bash
# Example installation commands
npm install @marketclaude/mailchimp-mcp
npm install @marketclaude/hubspot-mcp  
npm install @marketclaude/google-analytics-mcp
npm install @marketclaude/facebook-ads-mcp
```

### Configuration Template
```json
{
  "mcp_servers": {
    "marketing": {
      "email_platforms": ["mailchimp-mcp", "resend-mcp"],
      "crm_platforms": ["hubspot-mcp", "salesforce-mcp"],
      "analytics_platforms": ["google-analytics-mcp"],
      "advertising_platforms": ["facebook-ads-mcp", "google-ads-mcp"],
      "social_platforms": ["social-media-mcp"],
      "intelligence_platforms": ["competitive-intel-mcp", "seo-tools-mcp"]
    }
  },
  "auto_connect_rules": {
    "campaign": ["email_platforms", "social_platforms", "advertising_platforms"],
    "analyze": ["analytics_platforms", "crm_platforms"],
    "content": ["social_platforms", "content_platforms"],
    "research": ["intelligence_platforms", "analytics_platforms"]
  }
}
```

This MCP integration enables MarketClaude to seamlessly work with your existing marketing technology stack while providing intelligent automation and optimization recommendations.
