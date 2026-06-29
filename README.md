# Cloudinary Upload Service

A Node/Express service that accepts file uploads via Multer and stores them on Cloudinary.

## Features

- Uploads files via `multipart/form-data` with a single `image` field.
- Size limit of 5MB enforced by Multer.
- Mime type filtering (accepts only images).
- Direct upload to Cloudinary using the official SDK (`cloudinary.uploader.upload_stream`).
- Detailed error handling and informative HTTP status codes.

## Setup

1. Copy `.env.example` to `.env` and fill in your Cloudinary credentials. You can get these from your Cloudinary dashboard.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the server:
   ```bash
   node index.js
   ```

## Usage

You can test the endpoint using `curl`. Make sure you have a valid image file to upload.

```bash
curl -X POST -F "image=@/path/to/your/image.jpg" http://localhost:3000/upload
```

### Expected Response on Success (200 OK)

```json
{
  "secure_url": "https://res.cloudinary.com/your_cloud_name/image/upload/v1234567890/uploads/image_name.jpg",
  "public_id": "uploads/image_name"
}
```

### Expected Response on Error (e.g., 400 Bad Request)

```json
{
  "error": "File is too large. Maximum size is 5MB."
}
```
