# Stock & Script: Midnight Market

A progressive, code-driven 3D block supermarket automation game inspired by code-to-play automation games, featuring an original storyline, front-of-shelf spatial rules, and a hands-on Python-style coding tutorial.

## Play / Host on GitHub Pages
This demo is completely self-contained in a single static file ([`index.html`](./index.html)) with zero build steps or external dependencies:

1. Upload `index.html` (and this `README.md`) to your GitHub repository.
2. Go to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch** (`main` / `/ (root)`).
4. Open your published GitHub Pages URL to play directly in any browser!

You can also open `index.html` locally in any modern browser.

## How to Play
* Write Python-style commands in **`tote_01.py`** (or click the **Quick Insert** command chips below the editor) and press **▶ Run**.
* **Solid 3D Block Rule:** Shelves, Loading Docks, Walk-In Freezers, and Checkout Counters are solid 3D blocks. Stand on the **glowing yellow Action Pad** directly in front of a block to interact with it.

### Core Bot Commands
* **Movement:** `move(NORTH | SOUTH | EAST | WEST)`, `move_to(x, y)`
* **Front-of-Block Actions:** `grab()` (in front of Dock), `restock()` (in front of Shelf/Freezer), `bin_item()` (clear spoiled items), `ring_up()` (in front of Checkout), `mop()` (clean puddle on current tile)
* **Sensors:** `carrying()`, `is_spill()`, `get_expiry()`, `shelf_stock()`
