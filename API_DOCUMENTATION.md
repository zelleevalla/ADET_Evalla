# Photo Poet API with Demo Fallback

## Overview
A complete API implementation for the Photo Poet application that generates poems from images. The system includes three tiers of fallback to ensure the app always works:

1. **API Endpoints** - REST API routes that handle requests
2. **Direct Flow** - Fallback to the Genkit flows if API fails
3. **Demo Mode** - Pre-generated poems as final fallback

## API Endpoints

### 1. Generate Poem
**Endpoint:** `POST /api/generate-poem`

**Request Body:**
```json
{
  "photoDataUri": "data:image/jpeg;base64,...",
  "stylePreferences": "Tone: romantic. Length: medium."
}
```

**Response:**
```json
{
  "success": true,
  "poem": "Your generated poem...",
  "source": "api" | "demo"
}
```

---

### 2. Regenerate with Length
**Endpoint:** `POST /api/regenerate-poem/length`

**Request Body:**
```json
{
  "photoDataUri": "data:image/jpeg;base64,...",
  "poemLength": "short" | "medium" | "long"
}
```

**Response:**
```json
{
  "success": true,
  "poem": "Your generated poem...",
  "source": "api" | "demo"
}
```

---

### 3. Regenerate with Tone
**Endpoint:** `POST /api/regenerate-poem/tone`

**Request Body:**
```json
{
  "photoDataUri": "data:image/jpeg;base64,...",
  "tone": "romantic" | "melancholic" | "whimsical" | etc.
}
```

**Response:**
```json
{
  "success": true,
  "poem": "Your generated poem...",
  "source": "api" | "demo"
}
```

---

## Files Created/Modified

### New Files:
1. **`src/app/api/generate-poem/route.ts`** - Main poem generation endpoint
2. **`src/app/api/regenerate-poem/length/route.ts`** - Length-based regeneration endpoint
3. **`src/app/api/regenerate-poem/tone/route.ts`** - Tone-based regeneration endpoint

### Modified Files:
1. **`src/lib/actions.ts`** - Updated to use API endpoints with fallback logic

## How the Fallback System Works

```
User Upload Image
        ↓
Try API Endpoint (/api/generate-poem)
        ↓
   Success? ─→ Return poem with source: "api"
        ↓ No
Try Direct Genkit Flow
        ↓
   Success? ─→ Return poem with source: "direct-flow"
        ↓ No
Use Demo Poem (Random from 5 pre-written poems)
        ↓
Return poem with source: "demo-fallback"
```

## Demo Poems
The system includes 5 pre-written example poems that are used when:
- The Genkit AI service is unavailable
- The API endpoint fails
- Network errors occur
- Any unexpected error happens

This ensures the app always returns a valid poem without breaking.

## Usage

### From the Frontend Component
The app automatically uses these endpoints through the action functions:

```typescript
import { handleGeneratePoem } from '@/lib/actions';

// This will try API → direct flow → demo, in that order
const result = await handleGeneratePoem(imageDataUri, stylePreferences);

if (result.success) {
  console.log(`Poem: ${result.poem}`);
  console.log(`Source: ${result.source}`); // 'api', 'direct-flow', or 'demo-fallback'
}
```

### Direct API Usage
You can also call the endpoints directly:

```typescript
const response = await fetch('/api/generate-poem', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    photoDataUri: 'data:image/jpeg;base64,...',
    stylePreferences: 'Tone: romantic. Length: short.'
  })
});

const data = await response.json();
```

## Benefits

✅ **Always Works** - Never crashes, always returns a poem
✅ **Graceful Degradation** - Quality depends on availability (API > Direct > Demo)
✅ **Dev Friendly** - Demo mode lets you test without Genkit setup
✅ **Production Ready** - API endpoints are proper REST interfaces
✅ **Source Tracking** - You can see where each poem came from
✅ **Error Handling** - Comprehensive error handling at each level

## Testing

### Test with Demo Mode
The demo mode is automatically triggered if:
1. Genkit service is not configured
2. API keys are invalid
3. Network is down
4. Any error occurs

You can verify it's working by checking the `source` field in responses:
- `"source": "api"` - Using real AI
- `"source": "demo"` - API endpoint in demo mode
- `"source": "direct-flow"` - Direct Genkit flow
- `"source": "demo-fallback"` - Final fallback demo

## Future Enhancements
- Add image analysis capabilities
- Create more demo poems
- Add caching for repeated images
- Implement rate limiting
- Add authentication if needed
