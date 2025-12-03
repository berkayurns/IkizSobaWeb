# İkiz Soba E-Commerce Design Guidelines

## Design Approach
**Reference-Based Approach** - Drawing inspiration from modern e-commerce leaders (Shopify stores, Etsy, Turkish e-commerce sites) with emphasis on product photography, trust-building, and seamless purchasing flow.

## Core Design Principles
- **Product-First**: Showcase stoves with high-quality imagery as the hero
- **Turkish Market Appeal**: Clean, trustworthy design with warm undertones
- **Conversion-Optimized**: Clear CTAs, minimal friction in purchase flow
- **Trust Signals**: Emphasize quality, certifications, customer satisfaction

## Typography
**Font Family**: 
- Headings: 'Montserrat' (Google Fonts) - Bold, 700 weight
- Body: 'Inter' (Google Fonts) - Regular 400, Medium 500
- Accent/Numbers: Same as body

**Hierarchy**:
- H1: text-4xl md:text-5xl lg:text-6xl, font-bold
- H2: text-3xl md:text-4xl, font-bold
- H3: text-2xl md:text-3xl, font-semibold
- Body: text-base md:text-lg
- Small/Meta: text-sm

## Layout System
**Spacing Units**: Tailwind units of 4, 6, 8, 12, 16, 20, 24
- Component padding: p-6, p-8
- Section spacing: py-16, py-20, py-24
- Element gaps: gap-4, gap-6, gap-8

**Container Strategy**:
- Max-width: max-w-7xl for content sections
- Full-width: Product grids and hero sections extend to screen edges with inner containers

## Component Library

### Navigation
- Sticky header with logo (left), category menu (center), cart icon with item count badge (right)
- Search bar prominently placed
- Mobile: Hamburger menu with slide-in drawer
- Category mega-menu on hover for desktop

### Homepage
1. **Hero Section** (80vh): Full-width product showcase with 2-3 rotating hero stoves, overlay text with main value proposition "Türkiye'nin En Güvenilir Soba Markası", CTA button with blurred background
2. **Featured Categories** (3-column grid): Odun Sobaları, Kömür Sobaları, Çok Amaçlı Sobalar with category images
3. **Best Sellers** (4-column product grid): Top selling models with quick view
4. **Why İkiz Soba** (2-column): Trust signals - years in business, warranty info, certifications
5. **Customer Testimonials** (3-card carousel): Real customer photos with stoves, ratings
6. **Newsletter/Contact CTA**: Email signup with heating season tips

### Product Catalog Page
- **Filters Sidebar** (left, 1/4 width): Price range, fuel type, heating capacity, features
- **Product Grid** (right, 3/4 width): 3-column grid (lg), 2-column (md), 1-column (mobile)
- **Product Cards**: Large product image, model name, price (prominent), key specs (3-4 bullets), "Detayları Gör" button, "Sepete Ekle" quick action
- Sorting options: Popularity, Price (low-high, high-low), Newest

### Product Detail Page
- **Image Gallery** (left, 60%): Main large image with 4-5 thumbnail navigation below, zoom on hover
- **Product Info** (right, 40%): 
  - Model name (H1)
  - Star rating + review count
  - Price (text-3xl, font-bold)
  - Key features (icon + text list)
  - Quantity selector
  - "Sepete Ekle" primary CTA (large, prominent)
  - "Taksit Seçenekleri" secondary link
- **Tabs Section** (full-width below): Teknik Özellikler, Kullanım Kılavuzu, Müşteri Yorumları, Sertifikalar
- **Related Products** (4-column grid): "Benzer Ürünler" carousel

### Shopping Cart
- **Cart Items**: Product image thumbnail, name, price, quantity controls, remove button
- **Summary Sidebar** (sticky on desktop): Subtotal, shipping estimate, total, "Ödemeye Geç" CTA
- **Trust Elements**: Free shipping threshold indicator, secure payment badges
- Empty cart state with "Alışverişe Devam Et" link

### Checkout Flow
- **Progress Indicator**: Shipping → Payment → Confirmation (3 steps)
- **Form Layout**: Single column, grouped sections with clear labels
- **Order Summary**: Sticky sidebar (desktop) showing cart items and total
- **Payment Section**: Card input fields, "Güvenli Ödeme" badge with SSL icon

### Footer
- **4-column layout**: 
  - Company info + logo
  - Quick links (Hakkımızda, İletişim, SSS)
  - Customer service (İade Politikası, Garanti, Teslimat)
  - Contact details + social icons
- **Bottom bar**: Copyright, payment method logos, security badges

## Images Strategy
**Critical Images**:
- **Homepage Hero**: 3 high-quality lifestyle shots of stoves in modern Turkish homes (rotating carousel)
- **Product Cards**: Professional product photography on white/neutral background (square format, 1:1)
- **Product Detail**: 5-6 angles per product including close-ups of features, in-use context shots
- **Category Banners**: Atmospheric images showing stove types in appropriate settings
- **Trust Section**: Certificates, awards, facility photos
- **Testimonials**: Real customer photos with their stoves

## Interaction Patterns
- **Product Quick View**: Modal popup from catalog hover
- **Cart Preview**: Slide-in panel from cart icon click
- **Image Gallery**: Click to enlarge with lightbox
- **Filters**: Instant filter with smooth transitions
- **Add to Cart**: Success feedback with mini cart preview animation

## Accessibility
- Focus states on all interactive elements (ring-2 ring-offset-2)
- Semantic HTML throughout
- ARIA labels for cart count, navigation
- Keyboard navigation for all interactive elements
- Sufficient color contrast for Turkish text readability

## Mobile Optimization
- Bottom sticky "Sepete Ekle" bar on product pages
- Collapsible filter accordion on catalog
- Simplified checkout forms with auto-complete
- Touch-friendly spacing (min 44px tap targets)
- Optimized image loading with lazy loading

This design creates a professional, trustworthy e-commerce experience that showcases İkiz Soba products effectively while maintaining Turkish market sensibilities and modern web standards.