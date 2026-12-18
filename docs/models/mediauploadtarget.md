# MediaUploadTarget

## Example Usage

```typescript
import { MediaUploadTarget } from "@usemarble/sdk/models";

let value: MediaUploadTarget = {
  url: "https://front-sanity.com/",
  method: "PUT",
  headers: {
    "Content-Type": "image/png",
  },
  token: "<value>",
  expiresAt: new Date("2026-12-17T10:10:00Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `url`                                                                                         | *string*                                                                                      | :heavy_check_mark:                                                                            | Signed URL. PUT the raw file bytes here before it expires.                                    |                                                                                               |
| `method`                                                                                      | [models.MediaUploadMethod](../models/mediauploadmethod.md)                                    | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `headers`                                                                                     | Record<string, *string*>                                                                      | :heavy_check_mark:                                                                            | Headers the PUT request must send, exactly as given.                                          | {<br/>"Content-Type": "image/png"<br/>}                                                       |
| `token`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | Pass this to the complete endpoint after the PUT.                                             |                                                                                               |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           | 2026-12-17T10:10:00Z                                                                          |