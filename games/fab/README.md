# Flesh and Blood (`fab`) — `riftsight-vision` Game Definition

This directory adds **Flesh and Blood** support to `riftsight-vision` (`cardvision`) for
FindTheLine's tournament VOD and digital gameplay board-state extraction pipeline.

## Key Design Decisions

- **`"identity": "printing"`** in `catalog.json`:
  Flesh and Blood prints Red (Pitch 1), Yellow (Pitch 2), and Blue (Pitch 3) versions of the
  same card name (e.g., *Snatch*). Using `"identity": "printing"` guarantees that each
  canonical `(name, pitch)` card (`printingOf: null`) is recognized as a distinct identity,
  while alternate set/art printings of that exact `(name, pitch)` share `printingOf` pointing
  directly to the canonical card ID.
- **FindTheLine 1:1 ID alignment**:
  Every entry stores `extra.findtheline_id` matching `fab/data/cards.json` in FindTheLine.
- **Sources (`sources.json`)**:
  Marks `digital/talishar` and `digital/felt-table` in `bottomBandCutoff` for digital client
  hand-row trimming during detector/recognizer training.

## Regenerating `catalog.json`

From the FindTheLine repository root:

```bash
python3 -m fab.pipeline.fetcher
python3 -m fab.pipeline.normalizer
python3 -m fab.pipeline.export_vision_catalog
```

## Validating the Catalog

```bash
cd vision
.venv/bin/python -c "from cardvision.core.catalog import load_catalog; c = load_catalog('games/fab/catalog.json'); print(c.game, c.identity, len(c.cards), 'cards,', len(c.identities()), 'identities')"
```

## Building a Reference Bank / Training

1. Fetch or point to local card art (or resolve directly from the LSS S3 URLs in `catalog.json`).
2. Build an embedding bank:
   `cardvision build-bank --catalog games/fab/catalog.json --model <recognizer.onnx> --out local/fab/bank`
3. Train detector / recognizer using `train-detector.toml` and `train-recognizer.toml` once
   labeled Flesh and Blood tournament/Talishar frames are added.
