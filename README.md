# MECADO

MECADO is a French-language demo storefront built with Hugo. A Python script turns a folder of product photos into categorized Markdown product pages and copies the matching images into the storefront.

**Example:** `chips_nature.png` → **Chips Nature** → **Salées** → a Hugo product page. Categories come from filename keywords; unmatched items go to **Nouveautés**.

![MECADO homepage with a sample catalog](docs/images/storefront.jpg)

*Local demo using sample product listings. Contact banner omitted from the screenshot.*

## Preview the storefront

Install [Hugo Extended](https://gohugo.io/installation/). The Netlify build is pinned to **0.120.4**. Python 3 is needed only for the catalog generator.

```bash
git clone https://github.com/mouaadarejdal-beep/my-shop.git mecado
cd mecado
hugo server
```

Open the local URL Hugo prints. The repository already includes product content; you don’t need to run the generator to preview it.

## Try the catalog generator safely

> Use a disposable directory. With valid input present, `estore_products.py` deletes and recreates `content/products/` and `static/images/products/` relative to your current working directory. It generates random sample prices and product IDs, not real inventory data.

From the repository root, replace the path below with a local PNG you can use for a demo:

```bash
scratch="$(mktemp -d)"
mkdir -p "$scratch/source_images"
cp estore_products.py "$scratch/"
cp /path/to/product-photo.png "$scratch/source_images/chips_nature.png"

(
  cd "$scratch" &&
  python3 estore_products.py &&
  cat content/products/product-0.md
)
```

Look for `title: "Chips Nature"`, `categories: ["Salées"]`, and `image: "/images/products/chips_nature.png"`. The script also copies the original image to `static/images/products/chips_nature.png` inside the scratch directory. The original checkout is not modified.

## Build

```bash
hugo --gc --minify
```

Hugo writes to `public/`. Netlify uses the same command and publishes that directory, without regenerating the catalog. Use these commands instead of the legacy `UPDATE_SITE.bat`.

| Path | Purpose |
| --- | --- |
| `estore_products.py` | Catalog generator (Python standard library) |
| `source_images/` | Input photos |
| `content/products/` | Hugo product entries |
| `static/images/products/` | Published product images |
| `layouts/` | Storefront templates |
| `netlify.toml` | Hosting and build settings |

**Project status:** Personal portfolio demo with sample product data.

