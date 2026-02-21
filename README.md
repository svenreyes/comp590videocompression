# COMP 590 Video Compression — Assignment 1

## Approach

I use **spatial + temporal prediction** with **16 arithmetic coding contexts**.

- **Prediction:** For each pixel, the predictor is the **median** of the left neighbor, the above neighbor, and the same pixel in the prior frame (or 128 where a neighbor or prior doesn’t exist). The **residual** is `(current - pred + 256) % 256`, and that’s what gets encoded (one symbol per pixel).

- **Contexts:** There are 16 contexts. The context is chosen by quantizing the local gradient: `context_id = min(15, |left - above| / 16)`, so smoother areas and edges use different probability models. Encoder and decoder use the same prediction and context rule, so the scheme is lossless.

## Compression ratio

On **bourne.mp4** (10 frames): **6.41×**.
