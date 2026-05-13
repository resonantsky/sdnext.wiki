# Reprocess

Reprocess is a top-level option that lets you run a previously generated image again with different parameters.

## Use cases

Examples where Reprocess is useful:

- Generate quickly first (for example, fewer steps or fast VAE), then increase steps or switch VAE and reprocess if you like the result.
- Run your normal workflow first, then enable Detailer, HiRes, or Refine and reprocess.
- If HiRes used too much denoising, go back to the pre-HiRes latent and reprocess with adjusted strength.

## How it works

Reprocess works at latent level. Any workflow step that runs in latent space adds entries to Reprocess history.

For example, these operations add history entries:

- Generate
- HiRes
- Detailer
- Refine

> [!TIP]
> Reprocess uses the most recent latent by default.
> You can review full latent history in *Networks -> History* and choose a specific entry to reprocess.
> History length is configurable in *Settings -> Networks*.
