# Cloud Image Gallery (Node.js + AWS S3)

A lightweight full-stack cloud storage and image gallery web application built with **Node.js**, **Express**, and **Amazon S3**. Users can upload, preview, download, and delete images, PDFs, and general files stored directly in an S3 bucket—using in-memory upload buffering and time-limited **presigned URLs** so files can be served securely from a private bucket without writing temporary files to server disk.

![Cloud Image Gallery Preview](assets/gallery_preview.jpg)

## Architecture

```mermaid
flowchart LR
    A["Browser UI (index.html)"] -->|REST API & FormData| B["Express Server (server.js)"]
    B -->|Multer Memory Buffer + AWS SDK| C["Amazon S3 Bucket"]
    C -->|Direct File Delivery| A
```

## Features

- **Stateless In-Memory Uploads:** Uses `multer.memoryStorage()` to buffer `multipart/form-data` uploads in RAM and stream them directly to S3 (`s3.upload`) while preserving MIME `ContentType`.
- **Secure Presigned Access:** Lists bucket contents via `s3.listObjectsV2` and issues **1-hour expiring presigned URLs** (`s3.getSignedUrl`), avoiding public bucket permissions.
- **Multi-Format Gallery UI ([`index.html`](index.html)):** Dynamically renders thumbnails for images (`jpg`, `jpeg`, `png`, `gif`) with click-to-open full view, inline `<embed>` previews for PDFs, and direct links for other file types, with one-click deletion and live gallery refresh.
- **Environment-Managed Credentials:** Loads AWS credentials and region via `dotenv` (`.env` gitignored; template provided in [`.env.example`](.env.example)).

## API Endpoints

| Method & Route | Description |
| :--- | :--- |
| `GET /` | Serves the gallery frontend (`index.html`) |
| `POST /upload` | Uploads a single `file` (`multipart/form-data`) directly to S3 |
| `GET /files` | Lists objects in S3 and returns keys with 1-hour presigned URLs |
| `GET /download/:key` | Streams the requested S3 object back as a file attachment |
| `DELETE /delete-file` | Deletes the specified `fileName` object from S3 (JSON body) |

## Tech Stack

`Node.js (>=20)` · `Express` · `AWS S3 (aws-sdk)` · `Multer` · `dotenv` · `HTML / CSS / JavaScript`

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Configure AWS credentials:** Copy [`.env.example`](.env.example) to `.env` and fill in your credentials and region:
   ```env
   AWS_ACCESS_KEY_ID=your_access_key_here
   AWS_SECRET_ACCESS_KEY=your_secret_key_here
   AWS_REGION=us-east-1
   ```
3. **Set your S3 bucket name:** Update `'cloud-storage-project'` in [`server.js`](server.js) to match your S3 bucket (ensure your IAM user has `s3:PutObject`, `s3:GetObject`, `s3:ListBucket`, and `s3:DeleteObject` permissions).
4. **Start the server:**
   ```bash
   npm start
   ```
   Open `http://localhost:3000` in your browser.

---

**Author:** Kreshnayogi Dava Berliansyach · **License:** ISC
