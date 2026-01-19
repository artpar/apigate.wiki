# Branding

Customize the look and feel of APIGate's customer-facing pages.

---

## Overview

Branding applies to:
- Customer portal
- API documentation
- Login/signup pages
- Email templates

---

## Basic Branding

### Logo

```bash
apigate settings set branding.logo_url "https://example.com/logo.png"
apigate settings set branding.favicon_url "https://example.com/favicon.ico"
```

### Colors

```bash
apigate settings set branding.primary_color "#4F46E5"
apigate settings set branding.secondary_color "#10B981"
```

### Company Info

```bash
apigate settings set branding.company_name "Acme Corp"
apigate settings set branding.support_email "support@acme.com"
apigate settings set branding.website_url "https://acme.com"
```

---

## Custom CSS

Inject custom CSS:

```bash
apigate settings set branding.custom_css "
.header { background: linear-gradient(...); }
.button { border-radius: 8px; }
"
```

---

## Custom HTML

Add custom HTML to pages:

```bash
# Header HTML (analytics, etc.)
apigate settings set branding.head_html "<script>...</script>"

# Footer HTML
apigate settings set branding.footer_html "<p>© 2024 Acme Corp</p>"
```

---

## Email Templates

Customize email templates at:

```
templates/email/
├── base.html
├── welcome.html
├── password-reset.html
└── ...
```

See [[Email-Configuration]] for details.

---

## See Also

- [[Customer-Portal]] - Portal configuration
- [[Configuration]] - All settings
