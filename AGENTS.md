# Simply Send WordPress plugin

- Write the product name as Simply Send. Create or update documentation only when requested. Follow the shared Product rules in `../simple-send-email-saas/AGENTS.md` for timestamps, cost, compatibility, and verification.
- Start at `simply-send.php` and the relevant class under `includes/`. Settings, admin behavior, and mail delivery live in separate classes. Follow the WordPress hook to its implementation.
- Preserve the existing capability checks, nonce verification, and sanitization around admin actions. For a mail change, inspect the existing attachment and regression coverage in `tests/`.
- Trace an affected API request to `../simple-send-email-saas` when plugin behavior depends on the service contract.
