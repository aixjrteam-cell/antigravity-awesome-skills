---
name: asterlane-design
description: Design analysis and implementation guide for Asterlane's luxury Shopify e-commerce store — covering editorial aesthetic, faceted navigation, texture-forward product display, and conversion patterns for premium home décor brands.
risk: safe
source: community
date_added: '2026-03-27'
tags: [shopify, ecommerce, design, luxury, ui-ux, home-decor]
tools: [claude, cursor, gemini]
---

# Asterlane Design Analysis

## Overview

[Asterlane](https://asterlane.com) is an Indian luxury rug and carpet brand whose Shopify store exemplifies the editorial e-commerce aesthetic — premium product photography, faceted multi-dimensional navigation, and a brand voice anchored in sensory language ("a gentle harmony of color, texture, and emotion"). This skill captures the design patterns and implementation guidance derived from that store for use when building similar luxury home décor Shopify experiences.

## When to Use This Skill

- Building or redesigning a luxury home décor Shopify store
- Implementing faceted navigation by size, style, and room
- Designing product pages for tactile goods (rugs, textiles, furniture) where texture communication is critical
- Establishing a premium brand identity for an Indian or South Asian market
- Auditing an existing Shopify store against luxury e-commerce best practices

---

## Design System Analysis

### Brand Positioning

| Attribute       | Asterlane Value                                      |
|-----------------|------------------------------------------------------|
| **Tagline**     | "A gentle harmony of color, texture, and emotion"   |
| **Market**      | Indian luxury home décor (INR pricing)              |
| **Product**     | Machine-made rugs — polypropylene, viscose, polyester |
| **Aesthetic**   | Editorial minimalism, warmth, premium craftsmanship  |
| **Tone**        | Aspirational, sensory, design-forward                |

---

### Navigation Architecture

Asterlane uses **three-dimensional faceted navigation** — customers can discover products via size, style, or room context. This mirrors how customers actually shop for rugs.

```
Primary Navigation
├── By Size
│   ├── /collections/small-rugs
│   ├── /collections/medium-rugs
│   └── /collections/large-rugs
├── By Style
│   ├── /collections/modern-rugs
│   ├── /collections/classic-rugs
│   ├── /collections/designer-rugs
│   ├── /collections/traditional-rugs
│   └── /collections/minimalistic-rugs
├── By Room
│   ├── /collections/living-room-rugs
│   └── /collections/dining-room-rugs  (inferred)
└── By Range
    └── /collections/essentials
```

**Implementation in Shopify `shopify.app.toml` / theme navigation:**

```liquid
{% comment %} Mega menu with faceted rug navigation {% endcomment %}
<nav class="site-nav">
  <ul>
    <li class="has-dropdown">
      <a href="/collections/rugs">Shop Rugs</a>
      <ul class="dropdown mega-menu">
        <li class="dropdown-col">
          <span class="dropdown-heading">By Size</span>
          <a href="/collections/small-rugs">Small Rugs</a>
          <a href="/collections/medium-rugs">Medium Rugs</a>
          <a href="/collections/large-rugs">Large Rugs</a>
        </li>
        <li class="dropdown-col">
          <span class="dropdown-heading">By Style</span>
          <a href="/collections/modern-rugs">Modern</a>
          <a href="/collections/classic-rugs">Classic</a>
          <a href="/collections/designer-rugs">Designer</a>
          <a href="/collections/traditional-rugs">Traditional</a>
          <a href="/collections/minimalistic-rugs">Minimalistic</a>
        </li>
        <li class="dropdown-col">
          <span class="dropdown-heading">By Room</span>
          <a href="/collections/living-room-rugs">Living Room</a>
          <a href="/collections/dining-room-rugs">Dining Room</a>
        </li>
      </ul>
    </li>
  </ul>
</nav>
```

---

### Visual Design Principles

#### 1. Luxury Editorial Aesthetic

Premium rug stores must feel like a design magazine. Key principles:

- **Generous whitespace** — let each product breathe; avoid dense grids
- **Full-bleed lifestyle photography** — show rugs in real room settings, not just flat product shots
- **Muted, warm color palette** — cream, off-white, warm beige, terracotta, sage green accents
- **Serif + sans-serif pairing** — serif for headings (elegance), clean sans for body (clarity)

```css
:root {
  /* Asterlane-inspired color palette */
  --color-background: #FAF8F5;      /* warm off-white */
  --color-surface: #FFFFFF;
  --color-text-primary: #2C2C2C;    /* near-black for warmth */
  --color-text-secondary: #6B6560;  /* warm mid-gray */
  --color-accent: #8B6F4E;          /* warm caramel/terracotta */
  --color-accent-light: #D4B896;    /* muted gold */
  --color-border: #E8E2DB;          /* subtle warm border */
  --color-sale: #B85C3A;            /* terracotta for sale badges */

  /* Typography */
  --font-heading: 'Cormorant Garamond', Georgia, serif;
  --font-body: 'DM Sans', 'Inter', sans-serif;

  /* Spacing */
  --space-product-gap: 32px;
  --space-section-padding: 80px 40px;
}
```

#### 2. Product Grid Design

```css
.collection-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-product-gap);
  padding: 40px;
}

.product-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  overflow: hidden;
  position: relative;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
}

/* Aspect ratio lock for rug images — critical for visual consistency */
.product-card__image-wrapper {
  aspect-ratio: 3/4;   /* portrait for most rugs */
  overflow: hidden;
}

.product-card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.product-card:hover .product-card__image {
  transform: scale(1.04);  /* subtle zoom on hover */
}
```

#### 3. Product Page — Texture Communication

The hardest challenge for rug stores is conveying texture online. Address this with:

```liquid
{% comment %} Product page — detail-forward layout {% endcomment %}
<section class="product-detail">
  <div class="product-detail__gallery">
    <!-- Primary: lifestyle shot (rug in room context) -->
    <div class="gallery__hero">
      <img
        src="{{ product.images[0] | img_url: '1200x' }}"
        alt="{{ product.title }} in room setting"
        class="gallery__img--lifestyle"
      >
    </div>

    <!-- Secondary: flat product shot for color/pattern accuracy -->
    <div class="gallery__flat">
      <img
        src="{{ product.images[1] | img_url: '800x' }}"
        alt="{{ product.title }} — flat view"
      >
    </div>

    <!-- Tertiary: texture close-up (critical for rugs) -->
    <div class="gallery__detail">
      <img
        src="{{ product.images[2] | img_url: '800x' }}"
        alt="{{ product.title }} — pile detail"
        class="gallery__img--texture"
      >
    </div>
  </div>

  <div class="product-detail__info">
    <p class="product-detail__collection">{{ collection.title }}</p>
    <h1 class="product-detail__title">{{ product.title }}</h1>

    <!-- Material callout — key purchase decision for rugs -->
    <div class="product-detail__material">
      {% for tag in product.tags %}
        {% if tag contains 'material:' %}
          <span class="material-badge">{{ tag | remove: 'material:' }}</span>
        {% endif %}
      {% endfor %}
    </div>

    <!-- Size selector (primary variant for rugs) -->
    <div class="product-detail__sizes">
      <p class="variant-label">Select Size</p>
      <div class="size-grid">
        {% for variant in product.variants %}
          <button
            class="size-btn{% if variant.available == false %} size-btn--unavailable{% endif %}"
            data-variant-id="{{ variant.id }}"
            {% unless variant.available %}disabled{% endunless %}
          >
            {{ variant.title }}
          </button>
        {% endfor %}
      </div>
    </div>

    <div class="product-detail__pricing">
      {% if product.compare_at_price > product.price %}
        <span class="price--sale">{{ product.price | money }}</span>
        <span class="price--compare">{{ product.compare_at_price | money }}</span>
        <span class="badge--sale">
          {{ product.compare_at_price | minus: product.price | times: 100.0 | divided_by: product.compare_at_price | round }}% OFF
        </span>
      {% else %}
        <span class="price">{{ product.price | money }}</span>
      {% endif %}
    </div>

    <button class="btn btn--primary btn--full" data-add-to-cart>
      Add to Cart
    </button>

    <!-- Trust indicators — essential for luxury online purchases -->
    <div class="product-detail__trust">
      <div class="trust-item">
        <span class="trust-icon">✓</span>
        <span>Free shipping above ₹5,000</span>
      </div>
      <div class="trust-item">
        <span class="trust-icon">✓</span>
        <span>Easy 30-day returns</span>
      </div>
      <div class="trust-item">
        <span class="trust-icon">✓</span>
        <span>Secure payment</span>
      </div>
    </div>
  </div>
</section>
```

---

### Collection Page Optimization

```liquid
{% comment %} Collection header — editorial tone {% endcomment %}
<header class="collection-header">
  <div class="collection-header__inner">
    <p class="collection-header__eyebrow">{{ collection.title }}</p>
    <h1 class="collection-header__title">
      {% case collection.handle %}
        {% when 'modern-rugs' %}
          Contemporary Design for Modern Spaces
        {% when 'traditional-rugs' %}
          Timeless Elegance, Ancient Craft
        {% when 'minimalistic-rugs' %}
          Less is More. Beauty is Everything.
        {% when 'designer-rugs' %}
          Every Floor Tells a Story
        {% else %}
          {{ collection.title }}
      {% endcase %}
    </h1>
    {% if collection.description != blank %}
      <div class="collection-header__desc">{{ collection.description }}</div>
    {% endif %}
  </div>
</header>

{% comment %} Filter bar for collection refinement {% endcomment %}
<div class="collection-filter-bar">
  <div class="filter-group">
    <span class="filter-label">Sort by:</span>
    <select class="filter-select" id="sort-select">
      <option value="manual">Featured</option>
      <option value="price-ascending">Price: Low to High</option>
      <option value="price-descending">Price: High to Low</option>
      <option value="created-descending">Newest First</option>
    </select>
  </div>
  <span class="filter-count">{{ collection.products_count }} products</span>
</div>
```

---

### Conversion Optimization Patterns

#### Pricing Display (INR-aware)

```liquid
{% comment %} Sale pricing with percentage badge — high-conversion pattern {% endcomment %}
<div class="price-block">
  {% if product.compare_at_price_max > product.price_min %}
    <span class="price price--sale">{{ product.price_min | money }}</span>
    <span class="price price--compare">{{ product.compare_at_price_max | money }}</span>
    {% assign discount = product.compare_at_price_max | minus: product.price_min %}
    {% assign discount_pct = discount | times: 100 | divided_by: product.compare_at_price_max %}
    <span class="badge-sale">{{ discount_pct }}% off</span>
  {% else %}
    <span class="price">{{ product.price_min | money }}</span>
  {% endif %}
</div>
```

#### Room Visualizer CTA

```html
<!-- Encourage consideration for high-AOV purchases -->
<div class="room-visualizer-cta">
  <p>Not sure about the size?</p>
  <a href="/pages/size-guide" class="btn btn--ghost">
    View Size Guide →
  </a>
</div>
```

---

### Shopify Theme Recommendations

For stores with Asterlane's positioning, these themes provide the best starting point:

| Theme | Fit | Key Strength |
|-------|-----|--------------|
| **Habitat / Merino** | ★★★★★ | Built for rugs/carpets; size-based navigation baked in |
| **Pipeline** | ★★★★☆ | Editorial, image-forward, clean |
| **Broadcast** | ★★★★☆ | Video hero support, strong brand storytelling |
| **Impulse** | ★★★☆☆ | Marketing tools + modern design; needs customization |
| **Dawn (free)** | ★★★☆☆ | Solid baseline; requires significant customization |

---

### Mobile Experience (INR Market)

India's mobile-first shoppers demand fast, thumb-friendly interfaces:

```css
@media (max-width: 768px) {
  .collection-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    padding: 16px;
  }

  .product-card__image-wrapper {
    aspect-ratio: 1/1;  /* square on mobile to maximise grid density */
  }

  /* Bottom navigation for mobile — higher engagement than hamburger */
  .mobile-bottom-nav {
    display: flex;
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: white;
    border-top: 1px solid var(--color-border);
    z-index: 100;
    padding-bottom: env(safe-area-inset-bottom);
  }

  .mobile-bottom-nav__item {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 8px 0;
    font-size: 11px;
    min-height: 44px; /* WCAG touch target */
  }
}
```

---

## Key Design Decisions Unique to Rug E-Commerce

1. **Dual image format per product**: Always pair a lifestyle shot (emotional) with a flat overhead shot (factual — for colour and pattern accuracy).

2. **Pile height as a variant or metafield**: Customers need to know if a rug will be plush or flat — surface this prominently.

3. **Room context sections**: Homepage sections organized by room (Living Room, Bedroom, Dining Room) reduce decision fatigue compared to style-only navigation.

4. **Size guide as a trust anchor**: A clear size guide page (linked from every product) is the single highest-impact conversion tool for rug stores. Without it, customers abandon.

5. **Washability badge**: Machine-washable rugs command a significant premium in the Indian market — surface this with a dedicated badge on applicable products.

---

## Anti-Patterns to Avoid

- **Flat product images only** — rugs sold without lifestyle context see 40-60% lower conversion
- **Single navigation dimension** — offering only "All Rugs" with no size/style facets forces excessive browsing
- **Generic luxury aesthetics** — the Indian market responds to warm, earthy tones over cold blue/grey European luxury palettes
- **Hiding the size guide** — link it from the product page variant selector, not buried in the footer
- **Cramped mobile grid** — single-column mobile layouts work better for rugs than 3-column; respect the product

---

## Related Skills

- `shopify-development` — Shopify CLI, GraphQL API, theme development reference
- `antigravity-design-expert` — Glassmorphism, spatial depth, and motion design patterns
- `ui-ux-pro-max` — Comprehensive UI style palettes and component patterns
- `seo-content-writer` — Editorial product descriptions for luxury positioning
- `page-cro` — Conversion rate optimization for product and collection pages
