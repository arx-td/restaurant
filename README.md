# La Brasa - Meat Resto Website

A clean, minimal, and elegant website for La Brasa restaurant in Brussels, Belgium.

## 📁 File Structure

```
la-brasa-website/
├── index.html          # Home page (Accueil)
├── menu.html           # Menu page
├── event-rooms.html    # Event Rooms page (Sale d'Événement)
├── reservation.html    # Reservation page with deposit calculator
├── about.html          # About page (A Propros)
├── contact.html        # Contact page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript for interactions
├── images/             # Folder for images (to be added)
└── README.md           # This file
```

## 🎨 Design System

### Colors
- **Primary Brown:** `#A65D3F`
- **Cream/Beige:** `#F5F0E8`
- **White:** `#FFFFFF`
- **Dark Text:** `#2D2D2D`

### Fonts
- **Headings:** Cinzel (Google Fonts)
- **Body:** Montserrat (Google Fonts)

## 🚀 How to Use

### 1. Basic Setup
Simply open `index.html` in a web browser to view the website locally.

### 2. Adding Images
Create an `images` folder and add your images:
- Replace placeholder areas with actual restaurant photos
- Recommended image formats: JPG, PNG, WebP
- Optimize images for web (compress before uploading)

### 3. Customizing Content
- Edit HTML files directly to change text content
- Modify `styles.css` to adjust colors, fonts, or spacing
- Update links in navigation and footer as needed

## 📅 Reservation System

The reservation page includes:
- Date picker (minimum date = today)
- Time selector (based on opening hours)
- Guest count selector (1-15+)
- **Automatic deposit calculator:** Guests × 10€
- Form validation

### To integrate payments:
1. **WooCommerce (WordPress)**
   - Install WooCommerce plugin
   - Create a variable product for reservations
   - Set price based on guest count

2. **Stripe Integration**
   - Add Stripe.js library
   - Create payment intent on form submit
   - Process payment before confirmation

3. **PayPal Integration**
   - Add PayPal SDK
   - Create order with dynamic amount
   - Capture payment on approval

## 📱 Responsive Breakpoints

- **Desktop:** 1024px+
- **Tablet:** 768px - 1023px
- **Mobile:** < 768px

## 🔧 WordPress/Elementor Implementation

### Recommended Steps:
1. Install WordPress + Elementor Pro
2. Create pages matching the structure
3. Import color palette and fonts
4. Use Elementor containers to match layouts
5. Install booking plugin (Amelia, BookingPress, etc.)
6. Configure WooCommerce for payment processing

### Suggested Plugins:
- **Elementor Pro** - Page builder
- **Amelia** or **BookingPress** - Booking system
- **WooCommerce** - Payment processing
- **Stripe/PayPal** - Payment gateways

## 📞 Contact Information

**La Brasa - Meat Resto**
- Address: BD Emile Bockstael 211, 1020 Bruxelles
- Phone: 0484 98 60 09
- Email: contact@labrsa.com
- TVA: BE1008793664

### Opening Hours:
- Monday: Closed
- Tuesday: 17:00 - 00:00
- Wednesday: 17:00 - 00:00
- Thursday: 15:00 - 00:00
- Friday: 15:00 - 00:00
- Saturday: 15:00 - 00:00
- Sunday: 15:00 - 00:00

## 📋 Checklist for Go-Live

- [ ] Replace placeholder images with real photos
- [ ] Update menu content
- [ ] Test all navigation links
- [ ] Configure payment gateway
- [ ] Set up email notifications
- [ ] Test reservation form
- [ ] Mobile responsiveness check
- [ ] Browser compatibility test
- [ ] SEO meta tags
- [ ] Google Analytics setup
- [ ] Social media links

## 📄 License

This website template was created for La Brasa restaurant. 
All rights reserved.

---

**Note:** The placeholder landscape images (green hills with clouds) should be replaced with actual restaurant photos before going live.
