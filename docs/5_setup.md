# api.anikethchavare.com / docs / 5_setup.md

This document provides step-by-step instructions on how to configure, run, and deploy the API application in a local environment.

<hr>

## 1. 💻 Local Setup & Deployment

Ensure you have **Python 3.10+**, a **MongoDB** database (e.g., MongoDB Atlas), and an **Ably** account ready before proceeding.

1. **Download & Install:** Clone the repository via Git or download and extract the source ZIP file of the latest release.

    ```bash
    git clone https://github.com/anikethchavare/api.anikethchavare.com.git
    cd api.anikethchavare.com
    pip install -r requirements.txt uvicorn
    ```

2. **Environment Setup:** Add your `MONGODB_URI`, `UPSTASH_REDIS_URL`, and `ABLY_API_KEY` to a `.env` file in the root directory. `UPSTASH_REDIS_URL` is the URL of your Upstash Redis instance (used for rate limiting).

    ```env
    MONGODB_URI=<YOUR_MONGODB_CONNECTION_STRING>
    UPSTASH_REDIS_URL=<YOUR_UPSTASH_REDIS_CONNECTION_STRING>
    ABLY_API_KEY=<YOUR_ABLY_API_KEY>
    ```

3. **Launch:** Start the local development server.

    ```bash
    uvicorn server:app --reload
    ```

**Note:** For local development, setting `UPSTASH_REDIS_URL="memory://"` forces the application to track rate limits directly inside your local computer's volatile RAM.

<hr>

## 2. ⚡ Deploy to Vercel

Since the core engine is optimized for serverless environments, you can deploy it to Vercel using either the command line interface or the web dashboard.

### Option A: Via Vercel CLI (Terminal)

1. **Install Vercel CLI:** If you haven't already, install the utility globally via npm:

    ```bash
    npm install -g vercel
    ```

2. **Deploy & Link:** Open your terminal in the root directory and initialize the deployment process:

    ```bash
    vercel
    ```

Follow the terminal prompts to log in, create a new project, and link your repository.

3. **Set Environment Variables:** When prompted or after initialization, add your production environment variables:

    ```bash
    vercel env add MONGODB_URI
    vercel env add UPSTASH_REDIS_URL
    vercel env add ABLY_API_KEY
    ```

### Option B: Via Vercel Dashboard (Browser)

1. **Push to Git:** Ensure your latest project changes are committed and pushed to your GitHub repository.
2. **Import Project:** Go to the [Vercel Dashboard](https://vercel.com), click **Add New...**, and select **Project**.
3. **Connect Repository:** Find and import your repository from your connected Git account.
4. **Configure Environment Variables:** Under **Environment Variables**, add `MONGODB_URI` (your MongoDB Atlas connection string), `UPSTASH_REDIS_URL` (your Upstash Redis URL), and `ABLY_API_KEY`.
5. **Deploy:** Click **Deploy**. Vercel will automatically build and assign a production URL to your deployment.

<hr>

## 3. 🔧 Testing Architecture

The test suite utilizes a localized environment structure to run integration tests without needing live network access to production third-party resources.

* **Rate Limiting Isolation:** During `pytest` runs, the configuration hooks intercept external service requirements and mock/force `memory://` as the tracking backend. This prevents local development tests from consuming production Upstash service limits.
* **Database Mocking:** Testing workflows simulate isolated execution paths ensuring that tests do not write to or pollute the live MongoDB Atlas database.

<hr>

## 4. 🧭 Next Guide

* **[v1/1_core.md](./v1/1_core.md) $\rightarrow$** Proceed to the **Version 1** core documentation to explore the primary API endpoints, request patterns, and integration workflows.