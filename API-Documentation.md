# API Documentation

APIGate provides multiple ways to document your API for consumers.

---

## Built-in Documentation

### Customer Docs Portal

APIGate generates customer-facing API documentation from your route configuration:

Access at: `/docs`

Features:
- Auto-generated from routes
- Try-it-out functionality
- Code examples in multiple languages
- Authentication guide

### Admin API Docs

Swagger/OpenAPI documentation for the admin API:

Access at: `/admin/swagger`

---

## Customizing Documentation

### Route Descriptions

Add descriptions to routes:

```bash
apigate routes update <id> --description "Get user profile by ID"
```

### Custom Docs Pages

Customize the docs portal:

```bash
# Set custom intro text
apigate settings set docs.intro "Welcome to the Acme API"

# Set custom logo
apigate settings set docs.logo_url "https://example.com/logo.png"
```

---

## OpenAPI Export

Export your API as OpenAPI spec:

```bash
apigate docs export --format openapi > api.yaml
```

---

## See Also

- [[JSON-API-Format]] - Response format documentation
- [[API-Reference]] - Admin API reference
- [[Customer-Portal]] - Portal customization
