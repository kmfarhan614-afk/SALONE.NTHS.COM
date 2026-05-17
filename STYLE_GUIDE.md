# Salone Website - Style Guide

## 📐 Design System

### Color Palette

#### Primary Colors
- **Gold**: #d4af37 (Primary accent color)
- **Light Gold**: #f0d968 (Hover states, highlights)
- **Dark Gold**: #b8860b (Alternative accent)

#### Background Colors
- **Black**: #0a0a0a (Main background)
- **Dark Gray**: #1a1a1a (Secondary background)
- **Medium Gray**: #2d2d2d (Tertiary background)

#### Text Colors
- **Light Text**: #e0e0e0 (Primary text)
- **Medium Text**: #b0b0b0 (Secondary text)
- **Dark Text**: #000000 (On gold backgrounds)

### Typography

#### Font Family
- **Primary**: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Fallback**: System fonts for better performance

#### Font Sizes
- **H1**: 3rem (Hero titles)
- **H2**: 2.5rem (Section titles)
- **H3**: 1.5rem (Subsection titles)
- **H4**: 1.3rem (Card titles)
- **Body**: 1rem (Regular text)
- **Small**: 0.9rem (Secondary text)

#### Font Weights
- **Regular**: 400
- **Medium**: 500
- **Semi-bold**: 600
- **Bold**: 700

### Spacing System

#### Margins & Padding
- **XS**: 0.5rem
- **S**: 1rem
- **M**: 1.5rem
- **L**: 2rem
- **XL**: 3rem
- **XXL**: 4rem

### Border Radius
- **Small**: 5px (Form inputs, buttons)
- **Medium**: 10px (Cards, containers)
- **Large**: 25px (Pill buttons)

### Shadows

#### Box Shadows
- **Light**: `0 4px 15px rgba(212, 175, 55, 0.1)`
- **Medium**: `0 8px 25px rgba(212, 175, 55, 0.2)`
- **Heavy**: `0 10px 30px rgba(212, 175, 55, 0.3)`

#### Text Shadows
- **Default**: `2px 2px 4px rgba(0, 0, 0, 0.5)`

### Transitions & Animations

#### Standard Transitions
- **Duration**: 0.3s
- **Timing**: ease
- **Properties**: color, transform, box-shadow, border-color

#### Hover Effects
- **Scale**: 1.05 (Images, cards)
- **Translate**: -2px to -5px (Buttons, links)
- **Opacity**: 0 to 1 (Overlays)

### Gradients

#### Primary Gradient
```css
linear-gradient(135deg, #d4af37 0%, #f0d968 100%)
```

#### Background Gradient
```css
linear-gradient(135deg, #2d2d2d 0%, #1a1a1a 100%)
```

#### Dark Gradient
```css
linear-gradient(135deg, #1a1a1a 0%, #0a0a0a 100%)
```

## 🎨 Component Styles

### Buttons

#### Primary Button (CTA)
- Background: Gold gradient
- Color: Black text
- Padding: 1rem 2.5rem
- Border-radius: 50px
- Font-weight: Bold
- Hover: Translate up 2px, enhanced shadow

#### Secondary Button
- Background: Transparent
- Border: 2px solid gold
- Color: Gold text
- Padding: 0.7rem 1.5rem
- Hover: Gold background, black text

### Cards

#### Feature Card
- Background: Dark gradient
- Border: 2px solid gold (left side)
- Padding: 2rem
- Border-radius: 10px
- Hover: Translate up 5px, enhanced shadow

#### Service Card
- Background: Dark gradient
- Border: 2px solid gold
- Padding: 2.5rem
- Border-radius: 10px
- Hover: Translate up 10px, enhanced shadow

### Forms

#### Input Fields
- Background: #1a1a1a
- Border: 1px solid gold
- Color: Light text
- Padding: 0.8rem
- Border-radius: 5px
- Focus: Gold border, glow effect

#### Labels
- Color: Gold
- Font-weight: 600
- Margin-bottom: 0.5rem

### Navigation

#### Header
- Background: Dark gradient
- Border-bottom: 2px solid gold
- Position: Sticky
- Z-index: 1000

#### Links
- Color: Light text
- Hover: Gold color
- Transition: 0.3s ease

### Sections

#### Hero Section
- Padding: 6rem 2rem
- Background: Dark gradient
- Border-bottom: 2px solid gold
- Text-align: Center

#### Container
- Max-width: 1200px
- Margin: 0 auto
- Padding: 0 2rem

## 📱 Responsive Breakpoints

### Desktop
- **Width**: 1200px and above
- **Grid Columns**: 3-4 columns
- **Font Sizes**: Full size

### Tablet
- **Width**: 768px - 1199px
- **Grid Columns**: 2 columns
- **Font Sizes**: Slightly reduced

### Mobile
- **Width**: Below 768px
- **Grid Columns**: 1 column
- **Font Sizes**: Reduced for readability
- **Padding**: Reduced margins

## 🎯 Design Principles

### 1. Luxury & Elegance
- Use gold accents sparingly for maximum impact
- Maintain clean, uncluttered layouts
- Emphasize whitespace and breathing room

### 2. Consistency
- Use the same color palette across all pages
- Maintain consistent typography hierarchy
- Apply uniform spacing and alignment

### 3. Accessibility
- Ensure sufficient color contrast
- Use semantic HTML structure
- Provide alt text for images
- Support keyboard navigation

### 4. Performance
- Optimize images for web
- Minimize CSS and JavaScript
- Use efficient gradients
- Lazy load content when possible

### 5. User Experience
- Clear call-to-action buttons
- Intuitive navigation
- Fast loading times
- Mobile-first approach

## 🔄 Interactive Elements

### Hover States
- Links: Change color to gold
- Buttons: Translate up, enhanced shadow
- Cards: Translate up, enhanced shadow
- Images: Scale up slightly

### Focus States
- Form inputs: Gold border, glow effect
- Links: Underline or color change
- Buttons: Visible focus ring

### Active States
- Navigation links: Gold color
- Filter buttons: Gold background
- Pagination: Gold background

## 📐 Grid System

### Main Grid
- **Columns**: 12 columns
- **Gap**: 2rem
- **Max-width**: 1200px

### Component Grids
- **Auto-fit**: minmax(250px, 1fr) to minmax(300px, 1fr)
- **Gap**: 2rem
- **Responsive**: Adjusts columns based on screen size

## 🎬 Animation Guidelines

### Fade In
```css
animation: fadeIn 0.3s ease;
```

### Slide In
```css
animation: slideIn 0.3s ease;
```

### Scale Up
```css
transform: scale(1.05);
transition: all 0.3s ease;
```

## 📋 Best Practices

### DO
✅ Use gold accents for important elements
✅ Maintain consistent spacing
✅ Keep text readable with good contrast
✅ Use smooth transitions
✅ Test on multiple devices
✅ Optimize images
✅ Use semantic HTML

### DON'T
❌ Overuse animations
❌ Mix too many fonts
❌ Use low contrast text
❌ Clutter the layout
❌ Ignore mobile users
❌ Use auto-playing media
❌ Break the color scheme

## 🔧 Implementation Tips

1. **Start with mobile**: Design for small screens first
2. **Use CSS variables**: For easier theme management
3. **Test accessibility**: Use WCAG guidelines
4. **Optimize performance**: Minimize file sizes
5. **Maintain consistency**: Follow this guide strictly
6. **Document changes**: Keep this guide updated
7. **Get feedback**: Test with real users

---

**Last Updated**: May 17, 2026
**Version**: 1.0
**Status**: Active
