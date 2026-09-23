# UI Integration Tests (Playwright)

This project contains end-to-end UI tests for the React admin client in `Toralux.Open.IdentityServer.Admin`.

## Scope

The suite covers:

1. Full authentication path (redirect to STS and back)
2. `Clients` list + seeded client detail
3. `Clients` create/edit/persistence flow, followed by a second pass that clears every optional value, empties every list and flips every switch, then reads the stored client back through the API
4. `Users` list + seeded user detail
5. `Users` create/edit/persistence flow
6. `Roles` list + seeded role detail
7. `Roles` create/edit/persistence flow
8. `ApiResources` list + seeded API resource detail
9. `ApiResources` create/edit/persistence flow
10. `IdentityResources` list + seeded identity resource detail
11. `IdentityResources` create/edit/persistence flow
12. `IdentityProviders` list + detail (existing providers)
13. `IdentityProviders` create/edit/persistence flow
14. `ApiScopes` list + seeded API scope detail
15. `ApiScopes` create/edit/persistence flow
16. `ConfigurationRules` page availability
17. `ConfigurationRules` create/edit/persistence for different parameter types (including the FAPI 2.0 signing algorithm rules) + duplicate-rule prevention
19. `ConfigurationRules` to `ConfigurationIssues`: an enabled rule reports an issue with its placeholders filled in, the issue links to the client, and disabling the rule removes it
20. Client wizard for the high secure client type: starts with a shared secret, warns about it and enforces the DPoP settings
21. Client `Integration` tab: generated setup code follows the unsaved form, grant types, scopes, client authentication and the tab's own settings
22. Saving an edit form without changes keeps the stored data: clients, API resources, API scopes, identity resources, identity providers, users and roles are stored through the API once with every optional value empty (NULL as older versions leave it) and once with every value set, the form is saved untouched and the stored entity has to stay the same
23. Identity management switched off (`AdminConfiguration:BasicConfiguration:IdentityManagementEnabled`): users and roles leave the navigation, the dashboard and the command palette, no identity endpoint is called, and the user and role pages lead to the dashboard

## Test Structure

- `tests/clients.spec.ts` - test orchestration only (short entrypoint)
- `tests/client-wizard-high-secure.spec.ts` - secret step of the wizard for the high secure client type; deletes the client it creates
- `tests/client-integration.spec.ts` - setup code generation on the client `Integration` tab; changes the form without saving
- `tests/save-without-changes.spec.ts` - untouched save of every edit form; creates its entities through the API and deletes them again

## Reports

- HTML report: `playwright-report/index.html`
- Traces/videos/screenshots on failure: `test-results/`
