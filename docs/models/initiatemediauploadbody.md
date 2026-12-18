# InitiateMediaUploadBody

## Example Usage

```typescript
import { InitiateMediaUploadBody } from "@usemarble/sdk/models";

let value: InitiateMediaUploadBody = {
  contentType: "image/png",
  size: 482133,
  name: "Hero image",
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  | Example                                                                                      |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `contentType`                                                                                | *string*                                                                                     | :heavy_check_mark:                                                                           | MIME type of the file. Send the same value as the Content-Type header when you PUT the file. | image/png                                                                                    |
| `size`                                                                                       | *number*                                                                                     | :heavy_check_mark:                                                                           | Exact file size in bytes. The PUT must send this many bytes. Maximum: 250 MiB.               | 482133                                                                                       |
| `name`                                                                                       | *string*                                                                                     | :heavy_minus_sign:                                                                           | Display name for the media asset.                                                            | Hero image                                                                                   |