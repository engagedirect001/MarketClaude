# COMMANDS.md - MarketClaude Command Execution Framework

Command execution framework for Claude Code MarketClaude integration.

## Command System Architecture

### Core Command Structure
```yaml
---
command: "/mc:{command-name}"
category: "Primary marketing classification"
purpose: "Marketing objective"
wave-enabled: true|false
performance-profile: "optimization|standard|complex"
---
```

### Marketing Command Processing Pipeline
1. **Input Parsing**: $ARGUMENTS with @, !, --
2. **Context Resolution**: Auto-persona activation and marketing tool selection
3. **Brand Validation**: Brand guideline compliance check
4. **Campaign Integration**: Link to existing campaigns and funnels
5. **Performance Tracking**: Analytics and conversion tracking setup

## Core Marketing Commands

### Campaign Management
**`/mc:campaign $ARGUMENTS`**
- **Auto-Persona**: Brand, Performance, Creative
- **MCP Integration**: CRM, Email, Social Media platforms
- **Purpose**: End-to-end campaign creation and management
- **Arguments**: `[campaign-type]`, `--channel`, `--audience`, `--budget`

**`/mc:content $ARGUMENTS`** 
- **Auto-Persona**: Creative, Brand, Copy
- **MCP Integration**: Content management systems, design tools
- **Purpose**: Brand-aligned content generation across formats
- **Arguments**: `[content-type]`, `--platform`, `--audience`, `--tone`

### Analytics & Optimization
**`/mc:analyze $ARGUMENTS`**
- **Auto-Persona**: Performance, Data, Analyzer
- **MCP Integration**: Analytics platforms, reporting tools
- **Purpose**: Marketing performance analysis and insights
- **Arguments**: `[data-source]`, `--metric`, `--timeframe`, `--segment`

**`/mc:optimize $ARGUMENTS`**
- **Auto-Persona**: Performance, Automation, Growth
- **MCP Integration**: A/B testing tools, conversion platforms
- **Purpose**: Campaign and funnel optimization
- **Arguments**: `[target]`, `--kpi`, `--test-type`, `--duration`

### Audience & Segmentation
**`/mc:segment $ARGUMENTS`**
- **Auto-Persona**: Data, Performance, Strategic
- **MCP Integration**: CRM, customer data platforms
- **Purpose**: Audience segmentation and targeting
- **Arguments**: `[criteria]`, `--platform`, `--size`, `--behavior`

**`/mc:research $ARGUMENTS`**
- **Auto-Persona**: Strategic, Competitive, Data
- **MCP Integration**: Market research tools, social listening
- **Purpose**: Market and competitive intelligence
- **Arguments**: `[topic]`, `--competitor`, `--industry`, `--trend`

### Automation & Workflows
**`/mc:automate $ARGUMENTS`**
- **Auto-Persona**: Automation, Technical, Operations
- **MCP Integration**: Marketing automation platforms, webhooks
- **Purpose**: Marketing workflow automation
- **Arguments**: `[workflow-type]`, `--trigger`, `--action`, `--frequency`

**`/mc:measure $ARGUMENTS`**
- **Auto-Persona**: Performance, Data, Strategic
- **MCP Integration**: Analytics, attribution, reporting tools
- **Purpose**: Performance measurement and attribution
- **Arguments**: `[metric]`, `--channel`, `--timeframe`, `--attribution`

### Strategic & Planning
**`/mc:strategy $ARGUMENTS`**
- **Auto-Persona**: Strategic, Brand, Competitive
- **MCP Integration**: Planning tools, market intelligence
- **Purpose**: Marketing strategy development
- **Arguments**: `[focus-area]`, `--timeframe`, `--market`, `--objectives`

**`/mc:budget $ARGUMENTS`**
- **Auto-Persona**: Strategic, Performance, Operations
- **MCP Integration**: Financial planning, attribution tools
- **Purpose**: Marketing budget planning and allocation
- **Arguments**: `[scope]`, `--channel`, `--timeframe`, `--roi-target`

## Additional Marketing Commands

**`/mc:brand [guidelines] [flags]`** - Brand consistency enforcement
**`/mc:social [platform] [flags]`** - Social media management  
**`/mc:email [campaign-type] [flags]`** - Email marketing workflows
**`/mc:funnel [stage] [flags]`** - Conversion funnel optimization
**`/mc:competitor [analysis-type] [flags]`** - Competitive analysis
**`/mc:report [report-type] [flags]`** - Marketing reporting and dashboards

## Performance Profiles
- **optimization**: High-performance with real-time data and automation
- **standard**: Balanced performance for routine marketing operations  
- **complex**: Resource-intensive for comprehensive campaign analysis
