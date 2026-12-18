# SAFAR ÉLECTROMÉNAGER

Responsive storefront demo built with the same stack as NexShield:
- Node.js
- Express.js
- EJS templates
- HTML5, CSS3 and vanilla JavaScript

## Run locally

1. Install Node.js (LTS).
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm start`.
5. Open `http://localhost:3000`.

## Project structure

```text
safar_electromenager/
├── app.js
├── package.json
├── README.md
├── views/
│   ├── index.ejs
│   ├── catalogue.ejs
│   ├── product.ejs
│   ├── contact.ejs
│   ├── not-found.ejs
│   └── partials/
│       ├── header.ejs
│       ├── footer.ejs
│       └── product-card.ejs
└── public/
    ├── css/style.css
    └── js/app.js
```

## Before using it as the real shop website

This is a polished front-end and Express demo with sample products and indicative installment examples. Replace sample product names, photos, prices, installment terms, and contact information with verified shop data. The contact form currently displays a demo confirmation and does not send or store messages. The cart is stored in the visitor's browser and is not an order-processing system. Add a database, admin authentication, order workflow, privacy notice, and a real contact/WhatsApp/email integration before accepting real orders or customer documents.
