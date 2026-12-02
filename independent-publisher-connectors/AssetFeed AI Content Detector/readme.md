# AssetFeed AI Content Detector
Estimates how much of an English text reads as AI-written. The connector returns the AI-written share, a verdict and a score for each text segment. The result is a probabilistic estimate, not proof.

## Publisher: AssetFeed

## Prerequisites
You need an AssetFeed account and an API key:
1. Sign up at [https://assetfeed.com](https://assetfeed.com).
2. Create an API key at [https://assetfeed.com/api-keys](https://assetfeed.com/api-keys).
3. Free accounts get 100 credits a month. Detection costs 1 credit per 100 words. See [https://assetfeed.com/pricing](https://assetfeed.com/pricing).

To try the detector before you build a flow, use the free check in the browser: [https://assetfeed.com/ai-content-detector](https://assetfeed.com/ai-content-detector).

## Supported Operations
### Check text for AI-written content
Sends an English text of 50 to 30,000 words, one paragraph per line, and returns the AI-written share (`ai_fraction`), the share the detector could not classify (`unsure_fraction`), a verdict, the word count and the scores for each text segment.

## Obtaining Credentials
Create an API key on the [API keys page](https://assetfeed.com/api-keys) and paste it into the **API Key** field when you create the connection. The connector sends it in the `X-Api-Token` header.

## Known Issues and Limitations
- English text only. Text under 50 words or in another language is not scored; the response has `status` set to `too_short` or `unsupported_language`.
- 20 requests a minute for each account.
- Checks made with an API key are not stored.

## API Documentation
API: [https://assetfeed.com/ai-content-detector/api](https://assetfeed.com/ai-content-detector/api)
<br/>
Terms of Service: [https://assetfeed.com/terms-of-service](https://assetfeed.com/terms-of-service)
