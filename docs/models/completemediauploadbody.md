# CompleteMediaUploadBody

## Example Usage

```typescript
import { CompleteMediaUploadBody } from "@usemarble/sdk/models";

let value: CompleteMediaUploadBody = {
  token: "<value>",
  name: "Hero image",
  alt: "Dashboard screenshot",
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           | Example                                               |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `token`                                               | *string*                                              | :heavy_check_mark:                                    | The token returned by the initiate endpoint.          |                                                       |
| `name`                                                | *string*                                              | :heavy_minus_sign:                                    | Display name. Overrides the name given at initiation. | Hero image                                            |
| `alt`                                                 | *string*                                              | :heavy_minus_sign:                                    | N/A                                                   | Dashboard screenshot                                  |