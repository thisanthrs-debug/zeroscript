# Initial API agreement

The full contract is defined in PRD.md Sections 13–15. Member 2 owns server schemas and exports FastAPI's OpenAPI document here when the application skeleton is implemented.

Use snake_case payload fields. All editable operations include expected_revision. Generation and publication operations use an Idempotency-Key header bound to the owner, operation, and payload.

## Shared fixture

Use ../fixtures/plan_draft.json in both interfaces until the live endpoints are connected. Its source and package asset IDs are fictional placeholders. Add matching fictional asset files during demo preparation.

The fixture starts in review_required and contains blocking review issues. Run it through the same review and publication gates as an extracted draft.

## Error response

```json
{
  "error": {
    "code": "REVIEW_REQUIRED",
    "message": "Resolve the flagged instruction before publishing.",
    "field_ids": ["demo-med-a.instructions.demo-instruction-a.quantity"],
    "retryable": false
  }
}
```

## Contract changes

1. Agree on field and behavior changes with the affected teammate.
2. Update Pydantic models, frontend types, fixture examples, and callers together.
3. Check the same sample through both interfaces.
4. Merge a small pull request and verify the deployed flow.
