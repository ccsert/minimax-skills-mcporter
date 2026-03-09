# MiniMax Tool References

## Official Tool Doc: `MiniMax.web_search`

```ts
/**
 * You MUST use this tool whenever you need to search for real-time or external information on the web.
 * A web search API that works just like Google Search.
 * Args:
 * query (str): The search query. Aim for 3-5 keywords for best results. For time-sensitive topics,
 * include the current date (e.g. `latest iPhone 2025`).
 * Search Strategy:
 * - If no useful results are returned, try rephrasing your query with different keywords.
 * Returns:
 * A JSON object containing the search results, structured as follows:
 * {
 * "organic": [
 * {
 * "title": "string - The title of the search result",
 * "link": "string - The URL link to the result",
 * "snippet": "string - A brief description or excerpt",
 * "date": "string - The date of the result"
 * }
 * ],
 * "related_searches": [
 * {
 * "query": "string - A related search query suggestion"
 * }
 * ],
 * "base_resp": {
 * "status_code": "int - Response status code",
 * "status_msg": "string - Response status message"
 * }
 * }
 */
function web_search(query: string): TextContent;
```

### mcporter Call Example

```text
call MiniMax.web_search query="黄金价格"
```

## Official Tool Doc: `MiniMax.understand_image`

```ts
/**
 * You MUST use this tool whenever you need to analyze, describe, or extract information from an image,
 * including when you get an image from user input or any task-related image.
 * An LLM-powered vision tool that can analyze and interpret image content from local files or URLs
 * based on your instructions.
 * Only JPEG, PNG, and WebP formats are supported. Other formats (e.g. PDF, GIF, PSD, SVG) are not
 * supported.
 * Args:
 * prompt (str): A text prompt describing what you want to analyze or extract from the image.
 * image_source (str): The location of the image to analyze.
 * Accepts:
 * - HTTP/HTTPS URL: "https://example.com/image.jpg"
 * - Local file path:
 * - Relative path: "images/photo.png"
 * - Absolute path: "/Users/username/Documents/image.jpg"
 * IMPORTANT: If the file path starts with an @ symbol, you MUST strip the @ prefix before passing it
 * to this function.
 * For example:
 * - "@Documents/photo.jpg" → "Documents/photo.jpg"
 * - "@/Users/username/image.png" → "/Users/username/image.png"
 * Supported formats: JPEG, PNG, WebP
 * Returns:
 * A text description of the image analysis result.
 */
function understand_image(prompt: string, image_source: string): TextContent;
```

### mcporter Call Examples

```text
call MiniMax.understand_image prompt="提取图片中的全部文字，并标出关键数字" image_source="/absolute/path/to/image.png"
call MiniMax.understand_image prompt="描述这个界面的主要布局、按钮和报错信息" image_source="https://example.com/screenshot.webp"
```

## Practical Notes

- mcporter 是接入层名称，调用时仍然使用 `MiniMax.*`。
- `web_search` 返回结构化搜索结果，优先读取 `organic`，并检查 `base_resp`。
- `understand_image` 仅支持 JPEG、PNG、WebP。
- 图片路径若带 `@` 前缀，调用前必须去掉。