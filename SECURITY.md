# Security Policy

## Reporting a Vulnerability
Please report security issues privately via GitHub Security Advisories or directly to the maintainer.

## Notes on Client-Side Admin Console
`admin.html` uses client-side SHA-256 PIN verification with rate-limiting for static GitHub Pages hosting. For high-value production payment verification, pair it with a backend/webhook or Supabase/Edge Function verification.
