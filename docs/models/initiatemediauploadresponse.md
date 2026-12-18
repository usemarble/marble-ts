# InitiateMediaUploadResponse

## Example Usage

```typescript
import { InitiateMediaUploadResponse } from "@usemarble/sdk/models";

let value: InitiateMediaUploadResponse = {
  upload: {
    url: "https://crushing-adviser.info/",
    method: "PUT",
    headers: {
      "Content-Type": "image/png",
    },
    token: "<value>",
    expiresAt: new Date("2026-12-17T10:10:00Z"),
  },
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `upload`                                                   | [models.MediaUploadTarget](../models/mediauploadtarget.md) | :heavy_check_mark:                                         | N/A                                                        |