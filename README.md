# GPT Image Brand Consistency

One product, many scenes. Start from a hero image and chain edits with **GPT Image 2.6** through [CometAPI](https://www.cometapi.com/models/openai/gpt-image-2-6/?utm_source=google&utm_medium=github&utm_campaign=bom).

Each round uses the previous output as input to create a new setting or composition. Compare the results with the original to check whether the product's logo, label, color, and shape remain consistent.

## How it works

1. Load your original product image.
2. Apply four scene changes with the same product-preservation instructions.
3. Save each result as a separate image.
4. Manually review each round for visual drift.

Repeated instructions can help preserve details, but they do not guarantee exact consistency. This script generates edits; it does not automatically verify them.

## Setup

Requires Python 3.9 or later.

```bash
pip install openai

export COMETAPI_KEY="your_key_here"
export COMETAPI_MODEL="gpt-image-2.6-sunburst"
```

Check the [model page](https://www.cometapi.com/models/openai/gpt-image-2-6/?utm_source=google&utm_medium=github&utm_campaign=bom) for current model identifiers, editing support, and pricing.

Save the script below as `chain.py`.

## Run

```bash
python chain.py hero.png
```

Outputs are saved in `brand_outputs/`:

```text
round_1.png
round_2.png
round_3.png
round_4.png
```

Choose a different output directory:

```bash
python chain.py hero.png --output-dir beach_campaign
```

To use the original image for every edit instead of chaining outputs:

```bash
python chain.py hero.png --from-original --output-dir original_reference
```

## Script (`chain.py`)

```python
import argparse
import base64
import binascii
import os
import sys
from pathlib import Path

from openai import OpenAI, OpenAIError


LOCK = (
    "Preserve the product's shape, color, logo, label text, "
    "materials, and proportions. "
    "Only change the scene or composition described. "
    "Keep the entire product visible."
)

ROUNDS = [
    "Place the product on a sunny beach towel for a summer campaign.",
    "Place the product on a cozy winter cabin table with soft warm light.",
    "Create a flat-lay on pastel pink paper with a few fresh flowers.",
    "Create a square composition with the product centered "
    "on a plain white background for a marketplace listing.",
]


def main():
    parser = argparse.ArgumentParser(
        description="Create product image edits for consistency review."
    )
    parser.add_argument("image", type=Path, help="Original product image")
    parser.add_argument(
        "--output-dir",
        type=Path,
        default=Path("brand_outputs"),
    )
    parser.add_argument(
        "--from-original",
        action="store_true",
        help="Use the original image as input for every round",
    )
    args = parser.parse_args()

    if not args.image.is_file():
        parser.error(f"Image not found: {args.image}")

    api_key = os.environ.get("COMETAPI_KEY")
    if not api_key:
        parser.error("Set COMETAPI_KEY before running.")

    targets = [
        args.output_dir / f"round_{i}.png"
        for i in range(1, len(ROUNDS) + 1)
    ]

    if any(path.exists() for path in targets):
        parser.error(
            "Output files already exist. Choose another --output-dir."
        )

    client = OpenAI(
        base_url="https://api.cometapi.com/v1",
        api_key=api_key,
        timeout=240,
        max_retries=2,
    )
    model = os.environ.get(
        "COMETAPI_MODEL",
        "gpt-image-2.6-sunburst",
    )

    current = args.image

    try:
        args.output_dir.mkdir(parents=True, exist_ok=True)

        for index, (step, target) in enumerate(
            zip(ROUNDS, targets), start=1
        ):
            source = args.image if args.from_original else current

            with source.open("rb") as image:
                result = client.images.edit(
                    model=model,
                    image=image,
                    prompt=f"{step}\n\n{LOCK}",
                    output_format="png",
                )

            if not result.data or not result.data[0].b64_json:
                raise ValueError(
                    "No base64 image returned. Check endpoint support."
                )

            image_bytes = base64.b64decode(
                result.data[0].b64_json,
                validate=True,
            )

            if not image_bytes.startswith(b"\x89PNG\r\n\x1a\n"):
                raise ValueError("The returned image is not a PNG.")

            with target.open("xb") as output:
                output.write(image_bytes)

            current = target
            print(f"Round {index}: {target}")

    except (OpenAIError, OSError, ValueError, binascii.Error) as exc:
        print(f"Editing stopped: {exc}", file=sys.stderr)
        return 1
    finally:
        client.close()

    print("\nCompare every round with the original before publishing.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## Review checklist

Compare each output with the original hero image:

- **Logo:** Are the lettering, placement, and proportions correct?
- **Label:** Is all text accurate and readable?
- **Color:** Has the product color shifted beyond the lighting change?
- **Shape:** Are edges, caps, handles, and other features preserved?
- **Details:** Are materials, textures, and packaging consistent?

## Tips

- Start with a sharp image where the product and label are clearly visible.
- Keep `LOCK` identical across rounds for consistent instructions.
- Chained edits can accumulate drift. Try `--from-original` if details change.
- Review outputs before using them in listings or campaigns.
- Each round makes a separate API request and may incur charges.

## Links

- [GPT Image 2.6 model page and pricing](https://www.cometapi.com/models/openai/gpt-image-2-6/?utm_source=google&utm_medium=github&utm_campaign=bom)
- [CometAPI documentation](https://apidoc.cometapi.com)

## License

MIT. Add an MIT `LICENSE` file when publishing this repository.

*Disclosure: links to CometAPI may be affiliate links.*
