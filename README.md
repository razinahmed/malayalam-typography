# Malayalam Typography

![CSS](https://img.shields.io/badge/CSS-Typography-blue)
![Malayalam](https://img.shields.io/badge/Malayalam-Script-red)
![License](https://img.shields.io/badge/License-MIT-green)

A comprehensive web typography system for the Malayalam script. Provides font-face declarations, responsive type scales, line-height tuning, and spacing adjustments specifically calibrated for Malayalam text rendering on the web.

## Features

- Optimized font stacks for Malayalam script display
- Responsive type scale with fluid sizing
- Line-height and letter-spacing tuned for Malayalam readability
- CSS custom properties for easy theme integration
- Dark mode support with appropriate contrast ratios
- Compatible with all modern browsers

## Tech Stack

| Technology | Purpose                |
|------------|------------------------|
| CSS3       | Typography system      |
| Web Fonts  | Malayalam typefaces     |
| Make       | Build automation       |

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/razinahmed/malayalam-typography.git
cd malayalam-typography
```

2. Include the stylesheet:

```html
<link rel="stylesheet" href="styles/theme.css" />
```

3. Apply to your content:

```html
<p class="malayalam-text">
  കേരളം ഇന്ത്യയുടെ തെക്കേ അറ്റത്തുള്ള ഒരു സംസ്ഥാനമാണ്.
</p>
```

## Typography Scale

| Class          | Usage            |
|----------------|------------------|
| `.ml-display`  | Display headings |
| `.ml-headline` | Section headings |
| `.ml-body`     | Body text        |
| `.ml-caption`  | Captions & notes |

## Theme Variables

| Variable       | Value     | Description       |
|----------------|-----------|-------------------|
| `--primary`    | `#00d4aa` | Accent color      |
| `--background` | `#1e1e2e` | Background color  |

## Build

```bash
make build
make test
```

## Project Structure

```
malayalam-typography/
  styles/
    theme.css       # Typography definitions
  Makefile          # Build commands
  LICENSE           # MIT License
```

## Contributing

Contributions are welcome, especially improvements to font rendering, accessibility, and support for additional Malayalam typefaces.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
