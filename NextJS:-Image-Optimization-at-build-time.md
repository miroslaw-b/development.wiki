Dependencies:
```bash
npm install --save-dev next-export-optimize-images
```

Code:
```typescript
// next.config.ts

import type { NextConfig } from "next";
import withExportImages from "next-export-optimize-images";

const nextConfig: NextConfig = withExportImages({
  output: "export",
  images: {
    qualities: [100],
    loader: "custom",
    loaderFile: "./image-loader.js",
  },
});

export default nextConfig;
```

```javascript
// image-loader.js

export default function imageLoader({ src, width, quality }) {
  const newSrc = src.replace(/\.([a-z]+)$/g, `_${width}.$1`);
  return `/_next/static/chunks/images/${newSrc}`;
}
```