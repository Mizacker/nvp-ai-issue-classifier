# Neighborhood Value Plus AI Issue Classifier

**Claude vision turns a neighbor's photo into a ready-to-send service report: the right service, the right place type, and a clear description, in about 3 seconds for about $0.02.**

![Status](https://img.shields.io/badge/status-working_in_app,_pre--launch-2ea44f)
![Claude](https://img.shields.io/badge/Claude_Sonnet-vision-D97757?logo=anthropic&logoColor=white)
![Make.com](https://img.shields.io/badge/Make.com-automation-6D00CC?logo=make&logoColor=white)
![Glide](https://img.shields.io/badge/Glide-app-111111)

Built for [Neighborhood Value Plus](https://neighborhoodvalueplus.com), a neighborhood services platform.

## At a glance

| Cost per scan | AI response time | What it returns |
|---|---|---|
| **~$0.02** | **~3 seconds** | **1 of 9 services, 1 of 7 place types, 1 to 2 sentence description** |

<!-- ADD: a screenshot of the "AI suggestion · check it" card with no names, addresses or IDs showing.
     Save it as docs/ai-card.png in this repository, then replace this comment with:
     ![AI suggestion card in the Neighborhood Value Plus app](docs/ai-card.png) -->

## The problem

Neighbors want to report graffiti, dumped trash or a broken sidewalk, but long forms make people give up, and many pick the wrong category. A wrong category sends the job to the wrong crew and slows the fix.

## The solution

1. A neighbor takes a photo in the Neighborhood Value Plus app and taps **Scan with AI**.
2. Claude looks at the photo and answers in one line: `TYPE|PLACE|DESCRIPTION`.
   - **TYPE:** 1 of 9 Neighborhood Value Plus services, such as Graffiti Removal, Trash Pickup or Street & Sidewalk Repair. "Other" is not allowed.
   - **PLACE:** 1 of 7 place types, such as `sidewalk_street`, `private_wall` or `city_property`. The app uses it to show the right notice, like the 72-hour notice for private property.
   - **DESCRIPTION:** 1 to 2 sentences, written the way a neighbor would report it.
3. The app shows an **"AI suggestion · check it"** card. The neighbor can change anything before sending.

## Architecture

```mermaid
flowchart LR
    A["Neighbor takes a photo<br/>(Glide app)"] --> B["App marks the scan<br/>'scanning'"]
    B --> C["Make.com webhook"]
    C --> D["Claude Sonnet vision<br/>reads the photo"]
    D --> E["Make splits the answer<br/>TYPE / PLACE / DESCRIPTION"]
    E --> F["App shows the<br/>AI suggestion card"]
    F --> G["Neighbor checks it<br/>and sends"]
    D -.->|error| H["Error path marks<br/>the scan 'failed'"]
    H --> I["Neighbor picks the<br/>type by hand"]
```

| Make.com module | Job |
|---|---|
| 1. Webhook | Receives the photo link and the app row from Glide |
| 4. Glide: update row | Sets the scan status to `scanning`, so the app shows a loading state |
| 2. HTTP: Claude API | Sends the photo and the prompt to Claude (full prompt in [`prompt.md`](prompt.md)) |
| 3. Glide: update row | Splits the answer on `\|` and writes type, place, description and status `done` back to the app |
| 5. Error route | If the AI call fails, sets status `failed` and clears the fields, so the form still works by hand |

## Engineering decisions

| Decision | Why |
|---|---|
| One-line answer with a fixed separator (`TYPE\|PLACE\|DESCRIPTION`), and no `\|` allowed inside the description | Make.com can split it with one formula. No extra parsing step that could break. |
| Closed lists, each with what it looks like ("moss, mildew, algae on sidewalks...") | Keeps every answer inside the exact names the app understands. |
| "Never return Other" | Every report lands with a real crew instead of a catch-all pile. |
| Shown as a suggestion the neighbor confirms | A person stays in charge of what gets sent. |
| Sonnet for launch, Haiku as a later cost test | Accuracy matters most at launch. At ~$0.02 a scan, Sonnet is affordable. |

## Reliability and security

- **Fails safely:** a failed scan never blocks a report. The error route marks it failed and the neighbor picks the type by hand.
- **Clear states:** the app tracks `scanning`, `done` and `failed`, so the screen always matches what happened.
- **Locked-down API key:** the Anthropic key lives in a Make.com keychain that only sends it to `api.anthropic.com`. It is never stored as plain text in the scenario or its exports.

## Results

| Test | Result |
|---|---|
| Live test, Nov 22, 2026 | Fence photo: `Graffiti Removal`, `private_wall`, plus a correct 2-sentence description ([full answer](example-response.json)) |
| Live test, Nov 25, 2026 | Street photo: `Trash Pickup`, `sidewalk_street`, plus a 2-sentence description |
| Cost | ~$0.02 per scan (about 5,500 input and 80 output tokens on Claude Sonnet) |
| Speed | ~3 seconds for the Claude step |

## What broke and how I fixed it

| Problem | How I found it | Fix |
|---|---|---|
| Scans stopped working when the old Sonnet model was retired | Make.com run history showed a "model not found" error | Updated to the current Sonnet model |
| Some AI answers didn't show in the app | The AI's type names didn't match the app's list | Matched both lists exactly |
| Adding the PLACE field wiped other field mappings | Only the new field came through after a scan | Rebuilt the mappings and re-tested end to end |
| Scans failed with no visible reason | Traced the error to an empty API balance | Refilled it and confirmed the next scan worked |
| An earlier API key was visible in a scenario export | Security review | Replaced the key and moved it into a locked keychain |

## Limitations

- One issue per photo. A photo with two problems gets the closest single type.
- The 9 types are fixed to Neighborhood Value Plus services, so it isn't a general-purpose classifier.
- Accuracy on a large labeled set isn't measured yet (see next steps).

## Next steps

- **Accuracy test:** run the prompt on a labeled set of photos and publish the score here.
- **Cost test:** compare Claude Haiku against Sonnet on the same set.
- **Monitoring:** log every scan result and how often neighbors change the AI's pick.

## What's in this repository

- `README.md`: this case study
- [`prompt.md`](prompt.md): the full prompt, the request body and the split formulas
- [`example-response.json`](example-response.json): a real answer from the live test, with private details removed
