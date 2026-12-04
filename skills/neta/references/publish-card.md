# Publish Delivery Card

Use the real `data.previewUrl` returned by `work publish web` (e.g., `https://neta.art/w/<owner>/<worldSlug>/<workSlug>`), verify that the page opens properly, and translate the template below into the user's conversation language. Never fabricate an unverified URL—if `previewUrl` is missing, explain why (e.g., registration was skipped outside the target world sandbox) and fix the publish first.

## Initial Publish Template

```markdown
### <Work Title> · <Publish Status>

[Open Neta Work](<data.previewUrl>)

<Target world, verified features and device viewports, plus any known limitations>
```

## Update Delivery Template

```markdown
<Summary of changes and user-visible impact>

[Open Neta Work](<data.previewUrl>)

<Verification results, unverified items, or known issues>
```
