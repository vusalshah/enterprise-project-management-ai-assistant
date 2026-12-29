# Knowledge Base

This folder describes the document structure used by the Enterprise Project Management AI Assistant.

## Purpose

The Knowledge Base provides project-related reference information to support AI-assisted project management analysis and responses.

## Document Sources

Source documents are maintained in Google Drive and are intended to be processed by the Knowledge Base Ingestion workflow.

## Processing Approach

The intended ingestion process includes:

1. Retrieving source documents from Google Drive.
2. Extracting document text.
3. Splitting text into manageable chunks.
4. Generating vector embeddings using Google Gemini.
5. Storing document chunks and embeddings in Supabase.
6. Retrieving relevant information through vector similarity search.

## Current Status

The ingestion workflow is provided as a learning example. Its complete end-to-end operation has not yet been independently validated.

## Important

Do not upload confidential project information, personal data, API keys, credentials, or private operational records to this public repository.
