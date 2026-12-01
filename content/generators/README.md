# Generators

Some drills work best with fresh numbers every time (for example, adding fractions). Instead of
writing 100 fixed questions, a question file can point to a generator:

```json
{ "id": "arithmetic-grade-1-l1-004", "generator": "add-fractions", "params": { "maxDen": 10 } }
```

The generator code will live in the app once a stack is chosen. This folder holds the **spec**
for each generator, so the behaviour is agreed before it is coded.

## Generators

| Name | Makes | Params |
|------|-------|--------|
| `add-fractions` | `a/b + c/d`, answer in simplest form | `maxDen`: largest denominator |

When adding a generator, add a row here with what it makes, its params, and how the answer
is formatted.
