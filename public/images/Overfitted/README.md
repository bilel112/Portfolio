# Overfitted — AI-assisted fashion commerce

Overfitted is a team project from the HexaMind team (ESPRIT, Data Science specialisation, 2025–2026). It combines a React storefront and admin interface with a FastAPI service for product management, image analysis, visual similarity, body-type guidance, outfit recommendations, and audio descriptions.

> **Implementation note:** this repository contains both runtime features and research prototypes. The model catalogue below distinguishes what the API actually calls from architectures that appear only in notebooks or are not connected to an API route.

![Storefront](frontend/screen/screen1.png)

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Models and algorithms](#models-and-algorithms)
- [Technology stack](#technology-stack)
- [Repository layout](#repository-layout)
- [Run locally](#run-locally)
- [API reference](#api-reference)
- [Data and persistence](#data-and-persistence)
- [Experiments and evaluation](#experiments-and-evaluation)
- [Limitations and implementation notes](#limitations-and-implementation-notes)
- [Documentation and credits](#documentation-and-credits)

## Features

| Capability | What the current implementation does | Main implementation |
|---|---|---|
| Product catalog | Uploads product images and metadata, stores products as drafts, and publishes them to the storefront. | `backend/routes/products.py`, `backend/models.py` |
| Product descriptions | Uses BLIP to caption the first product image, then combines the caption with category- and tag-aware templates. Falls back to templates if BLIP is unavailable. | `backend/services/cagr.py` |
| Similar products | Embeds product images with a ViT encoder and searches a FAISS inner-product index; results are limited to published products in the same category and can be re-ranked by shared color tags. | `backend/services/similarity.py`, `backend/routes/products.py` |
| Body-type guidance | Extracts pose landmarks from a full-body image or accepts quiz answers, classifies one of five silhouettes, and suggests catalog items using fit-tag rules. | `backend/services/morpho_pose.py`, `backend/services/morpho_model.py` |
| Outfit recommendations (RecoPack) | Combines browsing events, image embeddings, tags, body-fit rules, occasion signals, color harmony, budget, and a diversity penalty. | `backend/services/reco_pack_model.py`, `backend/services/reco_pack_enrichment.py`, `backend/services/compat_graph.py` |
| Image quality checks | Applies OpenCV/NumPy image heuristics to supported garment categories during upload. This is not the ResNet experiment. | `backend/services/damage_detection.py` |
| Social captions and ad images | Builds social captions from templates and composes a square product advertisement with Pillow; no generative text/image model is used for these outputs. | `backend/routes/products.py`, `backend/services/ad_generator.py` |
| Audio descriptions | Attempts Coqui TTS and falls back to `pyttsx3`; audio is generated asynchronously after publishing. | `backend/services/tts.py` |
| Glasses try-on | Overlays glasses on a live webcam view in the browser using MediaPipe Face Mesh. | `frontend/src/components/GlassesTryOn/` |

## Architecture

```mermaid
flowchart LR
    Shopper[Shopper browser<br/>React 16 storefront] -->|HTTP /api/*| API[FastAPI application]
    Admin[Admin browser<br/>React 19 + Vite] -->|HTTP /api/* and /static/*| API

    API --> Products[Product routes]
    API --> Morpho[Body analysis routes]
    API --> Reco[RecoPack routes]

    Products --> BLIP[BLIP image captioning]
    Products --> Vision[ViT image encoder]
    Vision --> FAISS[(FAISS IndexFlatIP<br/>static/faiss.index)]
    Products --> Damage[OpenCV image checks]
    Products --> Speech[Coqui TTS / pyttsx3]
    Morpho --> Pose[MediaPipe PoseLandmarker<br/>BlazePose Lite]
    Morpho --> RBF[Fixed-prototype RBF classifier]
    Reco --> Score[Heuristic multi-signal ranking]
    Score --> FAISS

    API --> DB[(SQLAlchemy database<br/>SQLite by default)]
    API --> Files[(static/ product images,<br/>audio, and generated ads)]
    Reco --> Sessions[(static/reco session JSON)]
```

The API entry point is `backend/main.py`. It creates database tables at startup, mounts `/static`, registers the product, morphology, and RecoPack routers, starts background preload attempts for BLIP and TTS, and exposes `/health`. The FastAPI interactive documentation is available at `/docs` while the backend is running.

The storefront is a Create React App application (`frontend/`, normally port 3000). The admin is a separate Vite application (`admin/`, port 3001). The root Docker Compose configuration starts only the backend; it does not start either JavaScript app or a database server.

## Models and algorithms

### Models called by runtime features

| Model / method | Use in the application | Important details |
|---|---|---|
| **Salesforce BLIP — `Salesforce/blip-image-captioning-base`** | Product-image captioning for `POST /api/products/generate-description`. | Loaded through Hugging Face Transformers on first use and may download weights. The generated caption is wrapped in deterministic ecommerce copy. If model loading or inference fails, the service returns a template-based description. This is the captioner used by the API; custom CAGR is not called here. |
| **timm ViT-B/16 — `vit_base_patch16_224`** | Product-image feature extraction for similarity search and RecoPack style signals. | Uses pretrained timm encoder weights and produces 196 patch features for a 224×224 image. A 768→512 projection is applied, features are averaged and L2-normalized, then stored/searched with FAISS. The projection has no checkpoint loader in the runtime path, so it is newly initialized in a fresh process. The checked-in FAISS index may therefore not be compatible with newly generated embeddings; validate/rebuild the index before relying on similarity ranking. |
| **FAISS `IndexFlatIP`** | Exact inner-product search over normalized image embeddings. | This is an indexing/search method, not a learned model. With normalized vectors, inner product is used as cosine similarity. The persisted index is `static/faiss.index`. |
| **MediaPipe Pose Landmarker — BlazePose Lite** | Server-side body keypoint extraction for photo analysis. | Uses the `pose_landmarker_lite.task` asset and returns 33 landmarks. The service derives shoulder, hip, waist-proxy, torso, and leg ratios. The waist width is interpolated between shoulder and hip landmarks; it is not a directly detected waist landmark. The asset is included under `static/morpho/` and is downloaded if missing. |
| **RBF body-type classifier** | Maps measured or quiz-derived ratios to hourglass, pear, rectangle, apple, or inverted triangle. | A small NumPy implementation with five fixed anthropometric prototype centers and Gaussian radial-basis activations. It has no trained checkpoint and is not fitted at runtime. Product-fit suggestions are separate tag/rule scores. |
| **RecoPack ranking and compatibility signals** | Builds outfit packs from published catalog items and optional browsing/session signals. | Uses ViT vectors, weighted user history (view 1.0, cart 2.0, purchase 3.0, like 1.5), seed similarity, tag overlap, body-fit rules, occasion/formality heuristics, color harmony, budget, and a diversity penalty. There is no separate trained RecoPack model. The “compatibility graph” is a dense in-memory similarity matrix (visual similarity plus tag Jaccard), not a graph neural network. |
| **OpenCV/NumPy damage heuristics** | Checks uploaded clothing images for tear-, stain-, and edge-like signals. | Hand-written image processing and thresholds; runs for selected clothing categories. It is not a learned damage classifier and is not the ResNet-18 notebook experiment. Errors and unreadable images are treated as not damaged. |
| **Coqui TTS — `tts_models/en/ljspeech/tacotron2-DDC`** | Optional text-to-speech for published product descriptions. | The service attempts Coqui if the `TTS` package is installed; otherwise it falls back to `pyttsx3`. `TTS` is **not** in `requirements.txt`, while `pyttsx3` is. Coqui model files may download on first use. Output may be WAV or MP3 depending on the backend and `ffmpeg` availability. |
| **MediaPipe Face Mesh (browser)** | Locates facial landmarks for the glasses overlay/try-on component. | Runs in the storefront browser using the MediaPipe JavaScript packages and camera access; it is separate from the server-side BlazePose body analysis. |

### Implemented but not connected as a runtime model/route

| Component | Status |
|---|---|
| **Custom CAGR v3 captioner** (`backend/services/cagr_model.py`) | Defines a ViT-B/16 patch encoder, goal embeddings, factual/counterfactual attention, top-2-of-4 expert routing, and a four-layer Transformer decoder. The API does not instantiate `CAGRModel` or load its checkpoint/vocabulary; `CAGR_CHECKPOINT` and `CAGR_VOCAB` in `.env.example` are not read by the current backend path. `backend/models/cagr_checkpoint/` contains no trained weights in this repository. Treat the model as research/training code, not the live product captioner. |
| **Color variants** (`backend/services/color_variant.py`) | LAB/OpenCV recoloring code exists, but the main FastAPI app does not expose it through a route. |
| **360-degree view synthesis** (`notebooks/rotation_360.ipynb`) | Notebook experiment only. The storefront carousel rotates among uploaded product images; it does not generate a 3D or 360-degree view from a single image. |

### Notebook-only model experiments

- **ResNet-18 damage detection** — `notebooks/03_resnet18_damage_detection.ipynb` explores a pretrained ImageNet ResNet-18 on a small synthetic intact/damaged dataset. It is not used by the upload-time OpenCV checks.
- **CAGR training** — `notebooks/05b_cagr_training_kaggle.ipynb` describes training on Flickr8k and saving `cagr_best.pth` plus a vocabulary file. These trained artifacts are not included in the repository or loaded by the API.
- **BLIP, ViT/FAISS, RBF, RecoPack, and TTS notebooks** — provide experiments or demos corresponding to the services above; see [Experiments and evaluation](#experiments-and-evaluation).

## Technology stack

| Layer | Technologies |
|---|---|
| API | Python 3.11 (Docker base), FastAPI, Uvicorn, Pydantic, SQLAlchemy |
| Computer vision and ML | PyTorch, torchvision, timm, Hugging Face Transformers, MediaPipe, OpenCV, Pillow, NumPy, FAISS CPU |
| Audio | `pyttsx3` (declared dependency), optional Coqui TTS, optional `ffmpeg` conversion |
| Storefront | React 16, Create React App / `react-scripts`, React Router 5, Redux 4, Redux Thunk, Axios, Bootstrap 4, React Bootstrap, Sass/CSS |
| Admin | React 19, Vite 8, CoreUI, React Router 7, Redux 5, Chart.js, Sass |
| Persistence | SQLite by default through SQLAlchemy; PyMySQL is declared for MySQL URLs; product media and indexes are files under `static/` |
| Deployment | Docker and Docker Compose for the backend service only |

## Repository layout

```text
backend/
  main.py                 FastAPI app and router registration
  routes/                 Product, morphology, and RecoPack endpoints
  services/               Captioning, vision, pose, ranking, TTS, and image utilities
  models.py, db.py        SQLAlchemy product model and database setup
  schemas.py               Product API schemas
  models/cagr_checkpoint/  Checkpoint location placeholder (weights not included)
frontend/                  React storefront
admin/                     React/CoreUI admin dashboard
static/
  products/                Product images, audio and generated advertisements
  dataset/                 Sample/ABO-derived data and image assets
  morpho/                  MediaPipe pose task asset
  faiss.index              Persisted FAISS vector index
notebooks/                 Model experiments, training and demos
scripts/                   Dataset download, category and seed utilities
docs/                      Architecture, deep-learning, damage and CAGR reports
demo_images/               Demo images
requirements.txt            Python backend dependencies
.env.example                Example environment variables
Dockerfile / docker-compose.yml
```

## Run locally

Use Python 3.11 for the backend environment (the Dockerfile uses Python 3.11). The project pins older versions of PyTorch and other packages; newer Python versions may not have compatible wheels.

### 1. Configure and run the backend

From the repository root, create a virtual environment and install the dependencies:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create `.env` from `.env.example`, then set a database URL supported by the installed driver. The simplest local option is SQLite:

```dotenv
DATABASE_URL=sqlite:///./fashionai.db
STATIC_DIR=./static
TTS_MODEL=tts_models/en/ljspeech/tacotron2-DDC
```

The checked-in `.env.example` uses a PostgreSQL URL, but the repository does not install a PostgreSQL driver or start a PostgreSQL service. Do not use that example URL unchanged unless you separately install/configure PostgreSQL support. SQLite is the configured default when `DATABASE_URL` is omitted.

Start the API from the repository root:

```bash
python -m uvicorn backend.main:app --reload --port 8000
```

- Health check: <http://localhost:8000/health>
- Interactive API docs: <http://localhost:8000/docs>

BLIP and TTS preload attempts run in background threads at startup. BLIP/timm weights can be downloaded on first use, so initial startup or first inference may need network access and disk space. The body-pose task file is already present; if it is removed, the service attempts to download it.

### 2. Run the storefront

Open a second terminal:

```bash
cd frontend
npm install
npm start
```

Open <http://localhost:3000>. The newer catalog, product detail, morphology, similarity, and outfit recommendation features call the API at `http://localhost:8000`; run the backend for those features. Some banners and legacy/template content are static. `frontend/package.json` also defines a development proxy to port 8000.

### 3. Run the admin dashboard

Open another terminal:

```bash
cd admin
npm install
npm start
```

Vite serves the dashboard on port 3001. In development, `admin/vite.config.mjs` proxies `/api` and `/static` to `http://localhost:8000`. Product upload and publishing require the backend. Dashboard sample metrics and the login screen are presentation/demo UI, not live analytics or authentication.

### Docker

The root Compose file starts only the FastAPI backend and requires a root `.env` file:

```bash
# create and edit .env first
docker compose up --build
```

It exposes the API on port 8000 and mounts `static/` and `backend/models/`. It does not start the frontend, admin, or a database service. If using SQLite in Docker, add a persistent volume for the database file or use a separately managed database; otherwise the container's database file may not survive replacement.

## API reference

All API routes below are implemented by the FastAPI application in `backend/main.py`.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Basic health response. |
| `GET` | `/api/products` | List products; supports `category`, `page`, `limit`, and `status` query parameters. Defaults to published products. |
| `GET` | `/api/products/categories` | Published category counts. |
| `GET` | `/api/products/{product_id}` | Get a published product. |
| `GET` | `/api/products/{product_id}/similar` | Up to six same-category published products ranked using available embeddings and color tags. |
| `POST` | `/api/products/upload` | Multipart upload of product metadata and one or more images; creates a draft and runs image checks. |
| `POST` | `/api/products/generate-description` | Generate an image-based product description using BLIP with template fallback. |
| `POST` | `/api/products/generate-caption` | Create Instagram/Facebook copy from templates and the supplied description. |
| `POST` | `/api/products/generate-advertisement-image` | Compose a product ad image using Pillow. |
| `POST` | `/api/products/publish` | Publish a product, attempt image embedding, and schedule TTS in the background. |
| `GET` | `/api/products/dataset/manifest` | Read the generated sample dataset manifest. |
| `POST` | `/api/products/dataset/import` | Import one generated sample image as a draft product. |
| `POST` | `/api/morpho/analyze-photo` | Estimate body ratios from a base64 image using MediaPipe Pose. |
| `POST` | `/api/morpho/analyze-quiz` | Classify ratios derived from `shoulder`, `waist`, and `hips` quiz answers. |
| `POST` | `/api/morpho/recommend` | Return a rule-based body-type outfit pack, optionally limited by budget. |
| `POST` | `/api/reco-pack/session/event` | Record a `view`, `cart`, `purchase`, or `like` event for a session. |
| `POST` | `/api/reco-pack/recommend` | Rank an outfit pack using session history and optional seed, budget, and slot template. |

Request and response schemas are defined in `backend/schemas.py`, `backend/morpho_schemas.py`, and `backend/reco_pack_schemas.py`. See `/docs` for interactive request examples.

Example:

```bash
curl http://localhost:8000/api/products
curl http://localhost:8000/api/products/<product-id>/similar
```

## Data and persistence

- **Products:** SQLAlchemy `Product` records in the configured SQL database. The default is `sqlite:///./fashionai.db`; tables are created when the app imports. There is no migration framework in the current setup.
- **Product media:** uploaded images, generated ad images and TTS output are stored below `static/products/` and served from `/static/`.
- **Image vectors:** FAISS index at `static/faiss.index` (or under the configured `STATIC_DIR`). A product stores the corresponding `embedding_id` in its database row.
- **RecoPack sessions:** event history and body-type result JSON under `static/reco/`, with a bounded event history per session.
- **Sample/dataset files:** dataset manifest/images under `static/dataset/`. `scripts/download_abo_dataset.py` fetches data from the external Amazon Berkeley Objects dataset; it is separate from the Flickr8k caption-training data.

Keep the database, `static/`, and any model checkpoints that you add backed up together. Database product records refer to media paths and FAISS row IDs.

## Experiments and evaluation

| Notebook/report | Purpose and status |
|---|---|
| `notebooks/01_morpho_rbf.ipynb` | RBF body-type classification and fit recommendation demonstration. |
| `notebooks/02_blip_description.ipynb` | BLIP captioning and ecommerce description experiment. |
| `notebooks/03_resnet18_damage_detection.ipynb` | ResNet-18 experiment using synthetic intact/damaged examples; not the runtime upload checker. |
| `notebooks/04_recopack_scoring.ipynb` | Multi-signal outfit-ranking demo; production route code is under `backend/services/reco_pack_*.py`. |
| `notebooks/05_cagr_model.ipynb` | CAGR architecture/training demonstration. |
| `notebooks/05b_cagr_training_kaggle.ipynb` | Kaggle-oriented CAGR training workflow using Flickr8k; expects the dataset and writes checkpoint/vocabulary artifacts outside this repository. |
| `notebooks/06_social_media_ad_generator.ipynb` | BLIP-assisted/template social copy and Pillow ad-image demo. |
| `notebooks/similarity_vit_faiss.ipynb` | ViT embeddings and FAISS similarity demo. |
| `notebooks/audio_tts.ipynb` | Coqui Tacotron2-DDC speech-synthesis demo. |
| `notebooks/rotation_360.ipynb` | Experimental view-synthesis workflow; no bundled trained weights or production API integration. |
| `docs/CAGR_v3_report.html` | Reports a Kaggle CAGR experiment BLEU-4 of 0.2307 (rounded to 0.23 in earlier documentation). This is a notebook/report result, not evidence that the trained checkpoint ships with or powers the API. |

## Limitations and implementation notes

- The current API has no authentication or authorization, and `backend/main.py` allows all CORS origins. Do not expose it publicly without adding appropriate access controls and deployment configuration.
- The admin login screen does not authenticate users; several dashboard figures are hard-coded demo content.
- The storefront contains both newer FastAPI-backed pages and older Redux flows. Some legacy actions call unprefixed `/products`, `/search`, `/variants`, or `/users/...` endpoints that are not registered by the root FastAPI app. A separate legacy Express app exists under `frontend/server/ecommerce/` but is not part of the root Compose deployment.
- The example PostgreSQL URL is not ready to use with the listed requirements. SQLite is the simplest local configuration; PyMySQL is present for MySQL-compatible URLs.
- The custom CAGR checkpoint and vocabulary files are absent, and their example environment variables are not consumed by the active description endpoint. BLIP is the active product caption model.
- Coqui `TTS` is optional and omitted from `requirements.txt`; the supported dependency-list fallback is `pyttsx3`.
- Color-variant recoloring and 360-degree synthesis are not exposed as working FastAPI storefront features. The current image carousel displays available product photos.
- Similarity quality depends on the FAISS index and encoder projection being compatible. No projection checkpoint loader is present in the runtime path; rebuild and validate the index before treating the scores as calibrated.
- `docker-compose.yml` runs only the API and does not provision a database. It also does not mount a database file by default when using SQLite.

## Documentation and credits

- [Architecture overview](docs/architecture.html)
- [Architecture and technologies](docs/architecture_tech.html)
- [Deep-learning guide](docs/deep_learning_guide.html)
- [Damage-detection notes](docs/damage_detection.html)
- [CAGR v3 evaluation report](docs/CAGR_v3_report.html)

The storefront is based on the open-source **fashion-cube** template; the admin uses the **CoreUI Free React Admin Template**. The AI services and backend are the HexaMind team project. Pretrained models and datasets retain their respective upstream licenses and terms; review those terms before redistribution or commercial deployment.
