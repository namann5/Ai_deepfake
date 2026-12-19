# DeepScan

An academic team project that flags potentially synthetic images and video. A React UI sends uploads to an Express API, which calls a separate inference service. The API reports image metadata findings alongside the model result. The verdict is a model prediction, not proof of authenticity.

**Naman Singh’s contribution:** Express backend and testing. [My scan-history change](https://github.com/namann5/Ai_deepfake/commit/4c64ce3ab0e7a2517695a23b46b033cc13127eab) keeps returning scan results when MongoDB is disconnected, without saving a history entry.

## Quick start

With Docker and Docker Compose installed:

```sh
git clone https://github.com/namann5/Ai_deepfake.git
cd Ai_deepfake
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

Open the [development frontend](http://localhost:3001). The [Express API](http://localhost:5000) and [inference service](http://localhost:7000) run separately. Use a media file you own or are allowed to test.

## How a scan works

1. The React client uploads a file to Express.
2. Express validates the upload and calls the inference service. For images it also analyzes EXIF metadata.
3. The API returns a model-led verdict; image metadata is supplied separately. MongoDB stores scan history when connected.

## API

| Route | Request | Purpose |
|---|---|---|
| `POST /api/analyze` | Multipart `image`; optional `description` | Image verdict and metadata findings |
| `POST /api/analyze-video` | Multipart `video` | Video verdict; metadata analysis is skipped |
| `GET /api/results` | Optional `page` and `limit` | Paginated scan history |
| `GET /api/results/:id` | Result ID | One saved scan |

Illustrative fields from a successful image response when the history store is disconnected:

```json
{
  "prediction": "deepfake",
  "confidence": 0.724,
  "score": 72.4,
  "verdict": "SYNTHETIC",
  "breakdown": { "model_score": 72.4, "metadata_score": 35 },
  "id": null
}
```

## Limits

- Image EXIF can be absent or altered. It’s context, not proof.
- Returning results without history applies when MongoDB is already disconnected. It does not guarantee a successful scan if the inference service or an in-flight write fails.
- No accuracy or latency guarantee is implied by the example response.

[API implementation](./deepscan-backend/routes/analyze.js) · [Docker services](./docker-compose.yml)

## Team

| Name | Role |
|---|---|
| **Anurag Singh** | Backend & System Analysis |
| **Arpita Raj** | Frontend & UI Design |
| **Harshita Nagpal** | Frontend & Documentation |
| **Naman Singh** | Backend & Testing |

**Supervisor:** Mr. Abhishek Singh · **Submitted To:** Mr. Sanjay Madaan
