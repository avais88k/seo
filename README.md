# SEO Content Generator

An automated n8n workflow that generates location-specific SEO content for local businesses by analyzing competitors and leveraging AI.

## Features

- **Competitor Analysis**: Scrapes SERP results and competitor websites
- **Location Intelligence**: Converts coordinates to addresses and gathers local context
- **AI Content Generation**: Creates SEO-optimized titles, meta descriptions, and content
- **Multi-keyword Processing**: Handles multiple service keywords simultaneously
- **Webhook Integration**: API-driven workflow execution

## Tech Stack

- **n8n** - Workflow automation platform
- **OpenAI GPT** - Content generation
- **Serper API** - Search engine results
- **OpenCage API** - Geocoding services
- **Jina AI** - Web content extraction
- **Tavily API** - Local context data

## Setup

### Prerequisites
- n8n instance (cloud or self-hosted)
- API keys for required services

### API Keys Required
```env
SERPER_API_KEY=your_serper_key
OPENCAGE_API_KEY=your_opencage_key
JINA_API_KEY=your_jina_key
TAVILY_API_KEY=your_tavily_key
OPENAI_API_KEY=your_openai_key
```

### Installation

1. Import the workflow into n8n:
   ```bash
   # Import SEO.json into your n8n instance
   ```

2. Configure API credentials in each node:
   - Replace `YOUR_*_API_KEY` placeholders with actual keys
   - Update the Mock Data Source with your business data

3. Activate the workflow

## Usage

### Input Format
Send POST request to webhook endpoint:
```json
{
  "keywords": ["hvac contractor near me", "ac repair"],
  "locations": [
    {"lat": 26.8909235, "lng": -82.3416193}
  ]
}
```

### Output Format
```json
{
  "title": "SEO optimized title",
  "meta_description": "Meta description",
  "content": "Full markdown content"
}
```

## Workflow Components

1. **Data Input** - Webhook receives business data
2. **Location Processing** - Converts coordinates to addresses
3. **SERP Analysis** - Fetches competitor search results
4. **Content Scraping** - Extracts competitor website content
5. **Gap Analysis** - AI identifies content opportunities
6. **Content Generation** - Creates optimized content
7. **Output Delivery** - Returns generated content

## Configuration

### Mock Data Source
Replace the mock data in the "Mock Data Source" node with your actual business information:

```javascript
const mockData = {
  keywords: ["your", "service", "keywords"],
  locations: [
    { lat: your_latitude, lng: your_longitude }
  ]
};
```

### Rate Limits
- Built-in delays prevent API rate limiting
- Adjust wait times based on your API plan limits

## API Endpoints

- **Webhook URL**: `https://your-n8n-instance.com/webhook/SEO`
- **Method**: POST
- **Content-Type**: application/json

## Troubleshooting

### Common Issues
- **API Rate Limits**: Increase wait times between requests
- **Invalid Coordinates**: Ensure lat/lng are valid decimal degrees
- **Missing API Keys**: Verify all placeholder keys are replaced

### Debug Mode
Enable debug logging in n8n to trace workflow execution and identify issues.

## License

MIT License - See LICENSE file for details

## Contributing

1. Fork the repository
2. Create feature branch
3. Submit pull request

## Support

For issues and questions, please create an issue in the repository.
