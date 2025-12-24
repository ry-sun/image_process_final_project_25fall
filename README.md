# Final Project of 25fall Image Processing Course

```bash
uv sync # install dependencies
wget https://dl.fbaipublicfiles.com/segment_anything/sam_vit_b_01ec64.pth # download SAM checkpoint
mkdir -p checkpoints
mv sam_vit_b_01ec64.pth checkpoints/sam_vit_b_01ec64.pth
uv run image-process-backend --reload --port 8001
```

then open `frontend/index.html` in your browser.

## Environment Variables

- `SAM_CHECKPOINT`: path to the SAM checkpoint. Default: `checkpoints/sam_vit_b_01ec64.pth` (Optional)
- `SAM_MODEL_TYPE`: model type. Default: `vit_b`, options: `vit_b`, `vit_l`, `vit_h` (Optional)
- `OPENROUTER_API_KEY`: API key for OpenRouter.
- `OPENROUTER_MODEL`: model for OpenRouter. Default: `google/gemini-3-pro-image-preview` (Optional)
- `OPENROUTER_HTTP_REFERER`: HTTP referer for OpenRouter. (Optional)
- `OPENROUTER_X_TITLE`: X-Title for OpenRouter. (Optional)
