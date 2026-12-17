# Prompt and request

The Make.com HTTP module sends this body to `https://api.anthropic.com/v1/messages`.
Headers: `anthropic-version: 2023-06-01` and `content-type: application/json`. The API key comes from a Make.com keychain, so it is not part of this body.

`{{1.photo_url}}` is filled in by Make.com with the photo link from the webhook.

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 250,
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "image", "source": { "type": "url", "url": "{{1.photo_url}}" } },
        { "type": "text", "text": "SEE PROMPT TEXT BELOW" }
      ]
    }
  ]
}
```

## Prompt text

```text
Analyze this neighborhood issue photo. Return EXACTLY this format with pipe separators, nothing else:
CATEGORY|PLACE|DESCRIPTION

CATEGORY must be exactly one of the following. Pick the closest match. Never return Other.

- Sidewalk Cleaning: moss, mildew, algae, green buildup, slippery growth on sidewalks, driveways, walkways, front steps, or concrete surfaces
- Graffiti Removal: spray paint, tagging, markers, stickers on fences, walls, or property surfaces
- Weed Removal: overgrown weeds in yards, sidewalk cracks, fence lines, or property edges
- Green Grass Program: dead grass, brown patches, bare dirt, lawn damage, dried-out yards
- Trash Pickup: litter, dumped trash bags, debris, scattered garbage on streets or sidewalks
- Vacant Home Clean-Up: abandoned property debris, mattresses, furniture dumping, hazardous conditions
- Street & Sidewalk Repair: cracks, broken concrete, potholes, tripping hazards, raised slabs
- Overnight Security: suspicious activity, vandalism in progress, safety concerns, break-ins
- Homeless Intervention: encampments, individuals needing outreach resources, hazardous camp conditions

PLACE must be exactly one of the following. Pick the closest match.

- sidewalk_street: public sidewalks, curbs, streets, alleys, planting strips
- city_property: parks, utility poles, signs, bus stops, public buildings, public trash cans
- private_wall: fences, walls, garages, or sides of homes or businesses
- private_lot: private yards, driveways, parking lots, or empty private land
- vacant_exterior: outside of a home or building that looks empty or abandoned
- member_lawn: a lawn or yard that looks cared for by the people who live there
- patrol_route: a general area with a safety concern, not one object

DESCRIPTION must be a clear 1-2 sentence description written as a neighbor reporting the issue. Be specific about what you see — location details, size, severity. Do not include the category or place name in the description. Never use the pipe character inside the description.
```

## How Make.com splits the answer

| App field | Make.com formula |
|---|---|
| Scan status | `{{if(contains(2.data.content[].text; "\|"); "done"; "failed")}}` |
| Service type | `{{if(contains(2.data.content[].text; "\|"); first(split(2.data.content[].text; "\|")); )}}` |
| Place | `{{if(contains(2.data.content[].text; "\|"); get(split(2.data.content[].text; "\|"); 2); )}}` |
| Description | `{{if(contains(2.data.content[].text; "\|"); last(split(2.data.content[].text; "\|")); )}}` |
