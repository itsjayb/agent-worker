# Gemini Model Fallback Order Documentation

This document describes the fallback order for Gemini models used in the agent-worker service.

## Overview
When the primary Gemini model encounters rate limits, capacity issues, or unrecoverable errors, the system attempts to fall back to alternative models in a predefined sequence.

## Fallback Sequence
1. **Primary Model**: `gemini-1.5-pro-latest`
   - Used for complex reasoning tasks and default execution.
2. **Secondary Model**: `gemini-1.5-flash-latest`
   - Used as the first fallback when the primary model is unavailable or encounters rate limits.
3. **Tertiary Model**: `gemini-1.0-pro`
   - Used as a final fallback for basic text generation before failing completely.

## Configuration
Fallback behavior can be adjusted via environment variables in the deployment configuration.