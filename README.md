# OUI + ShadCN + OpenSearch UX

> A modern web application built with semantic HTML, CSS Grid, and accessible design patterns.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## 🎨 Design System

This project follows a semantic-first approach to UI development:

- **Semantic HTML5** - Proper use of nav, main, article, section, aside
- **Semantic Color Tokens** - No hardcoded colors, adapts to light/dark modes
- **CSS Grid & Container Queries** - Responsive layouts that work in any context
- **Composable Components** - All components accept className and forward refs

### Color System

We use semantic tokens that automatically adapt to light and dark modes:

```jsx
// Status indicators
<Badge className="bg-success/10 text-success">Healthy</Badge>
<Badge className="bg-warning/10 text-warning">Warning</Badge>
<Badge className="bg-destructive/10 text-destructive">Error</Badge>

// UI elements
<Card className="bg-card text-card-foreground">
  <p className="text-muted-forThis isecondary text</p>
</Card>
```

### Responsive Patterns

Components use container queries for true context-aware responsiveness:

```jsx
<main className="@container">
  <div className="grid grid-cols-1 @md:grid-cols-2 @lg:grid-cols-3 gap-4">
    {/* Works in split views, sidebars, modals */}
  </div>
</main>
```

## 📁 Project Structure

```
src/
├── components/     # Reusable UI components
├── lib/           # Utilities and helpers
├── styles/        # Global styles and tokens
└── app/           # Application pages
```

## ♿ Accessibility

All components are built with accessibility in mind:

- Proper ARIA labels and descriptions
- Keyboard navigation support
- Screen reader friendly
- Semantic HTML structure

## 🛠️ Development Guidelines

### Before Creating New Components

1. Search for existing patterns: `grep -r "ComponentName" src/`
2. Check if a similar component exists
3. Reuse and compose existing components when possible

### Component Checklist

- [ ] Uses semantic HTML5 elements
- [ ] Uses semantic color tokens exclusively
- [ ] Implements CSS Grid for layouts
- [ ] Uses container queries for reusable components
- [ ] Accepts className prop with `cn()` utility
- [ ] Forwards refs with `forwardRef`
- [ ] Includes proper ARIA labels
- [ ] Supports light/dark modes automatically

## 📚 Resources

- [Semantic HTML Guide](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
- [Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries)
- [ARIA Best Practices](https://www.w3.org/WAI/ARIA/apg/)

## 📝 License

[Your License Here]
