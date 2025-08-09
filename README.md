# UI Expert MCP Server

A Model Context Protocol (MCP) server that provides UI/UX design expertise and frontend development tools for creating modern, professional user interfaces.

## Features

🎨 **UI/UX Analysis** - Analyze existing interfaces and get professional improvement recommendations

🎯 **Design Token Generation** - Create comprehensive design systems with colors, typography, spacing, and more

🔧 **Component Improvement** - Enhance existing components with best practices and modern patterns

🚀 **Component Creation** - Generate new UI components with proper structure and styling

## Installation

### Using npx (recommended)
```bash
npx @reallygood83/ui-expert-mcp
```

### Global installation
```bash
npm install -g @reallygood83/ui-expert-mcp
```

### Local installation
```bash
npm install @reallygood83/ui-expert-mcp
```

## Configuration

Add to your Claude Desktop configuration file:

### macOS
`~/Library/Application Support/Claude/claude_desktop_config.json`

### Windows
`%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "ui-expert": {
      "command": "npx",
      "args": ["-y", "@reallygood83/ui-expert-mcp"]
    }
  }
}
```

## Available Tools

### 1. analyze_ui
Analyzes current UI/UX and provides comprehensive improvement recommendations.

**Parameters:**
- `framework` (required): Frontend framework (react, vue, angular, etc)
- `currentIssues` (required): Array of current UI/UX issues
- `targetAudience` (optional): Target user demographic
- `designStyle` (optional): Desired design style

**Example:**
```typescript
{
  "framework": "react",
  "currentIssues": ["Inconsistent spacing", "Poor mobile experience"],
  "targetAudience": "Professional users aged 25-45",
  "designStyle": "modern minimal"
}
```

### 2. generate_design_tokens
Generates a complete design token system for consistent styling.

**Parameters:**
- `style` (required): Design style - "modern", "minimal", "corporate", "playful", or "elegant"
- `primaryColor` (optional): Primary brand color in hex format
- `darkMode` (optional): Include dark mode tokens

**Example:**
```typescript
{
  "style": "modern",
  "primaryColor": "#3b82f6",
  "darkMode": true
}
```

### 3. improve_component
Improves existing UI components with modern best practices.

**Parameters:**
- `componentCode` (required): Current component code
- `framework` (required): Frontend framework
- `improvements` (optional): Specific improvements requested
- `accessibility` (optional): Focus on accessibility improvements

**Example:**
```typescript
{
  "componentCode": "<Button onClick={handleClick}>Click me</Button>",
  "framework": "react",
  "improvements": ["Add loading state", "Improve animations"],
  "accessibility": true
}
```

### 4. create_component
Creates new UI components with modern patterns and best practices.

**Parameters:**
- `componentType` (required): Type of component (button, card, navbar, etc)
- `framework` (required): Frontend framework
- `variant` (optional): Component variant
- `responsive` (optional): Make component responsive (default: true)
- `props` (optional): Additional component properties

**Example:**
```typescript
{
  "componentType": "card",
  "framework": "react",
  "variant": "elevated",
  "responsive": true,
  "props": {
    "hasImage": true,
    "hasActions": true
  }
}
```

## Usage Examples

### In Claude Desktop

Once configured, you can use the UI Expert tools in Claude Desktop:

1. **Analyze your current UI:**
   ```
   "Please analyze my React app's UI and suggest improvements. 
   Main issues: inconsistent colors, poor mobile layout, and confusing navigation."
   ```

2. **Generate a design system:**
   ```
   "Create a modern design token system for my startup. 
   Our primary color is #10b981 and we need both light and dark modes."
   ```

3. **Improve a component:**
   ```
   "Here's my Button component code. Can you improve it with better accessibility 
   and add loading states?"
   ```

4. **Create a new component:**
   ```
   "Create a responsive Card component for React with image support 
   and action buttons."
   ```

## Design Styles

The server supports multiple design styles:

- **Modern**: Clean lines, subtle shadows, balanced spacing
- **Minimal**: No borders, minimal shadows, focused on content
- **Corporate**: Professional, structured, reliable appearance  
- **Playful**: Rounded corners, vibrant shadows, friendly feel
- **Elegant**: Refined, subtle, sophisticated aesthetics

## Development

### Setup
```bash
git clone https://github.com/reallygood83/ui-expert-mcp.git
cd ui-expert-mcp
npm install
```

### Build
```bash
npm run build
```

### Development Mode
```bash
npm run dev
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**reallygood83**

## Acknowledgments

- Built for the Model Context Protocol (MCP) ecosystem
- Designed to work seamlessly with Claude Desktop
- Inspired by modern UI/UX best practices

## Support

If you encounter any issues or have questions, please file an issue on the [GitHub repository](https://github.com/reallygood83/ui-expert-mcp/issues).