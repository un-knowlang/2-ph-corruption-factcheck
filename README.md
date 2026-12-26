{
  "id": "fc-001",
  "slug": "dpwh-ghost-flood-control-claim",
  "title": "Claim that ₱500M flood control project in Bulacan was completed in 2024",
  "verdict": "False",
  "claim_date": "2025-02-14",
  "checked_date": "2025-02-18",
  "claimant": "Social media post",
  "agency_or_topic": "DPWH / Flood Control",
  "tags": ["infrastructure", "bulacan", "procurement"],
  "summary": "Public procurement records and inspection logs show the contract remained suspended in 2024.",
  "analysis": "Cross-checking PhilGEPS award notices against regional inspection disclosures shows work stalled after initial site clearing.",
  "sources": [
    {
      "title": "PhilGEPS Procurement Notice",
      "url": "https://example.gov.ph/notice-123"
    }
  ]
}
import argparse
import html
import json
import re
from pathlib import Path


def slugify(text: str) -> str:
    slug = re.sub(r"[^a-z0-9]+", "-", text.lower()).strip("-")
    return slug or "entry"


def load_entries(entries_dir: Path) -> list[dict]:
    if not entries_dir.exists():
        raise FileNotFoundError(f"Entries directory not found: {entries_dir}")

    entries: list[dict] = []
    for path in sorted(entries_dir.glob("*.json")):
        raw = json.loads(path.read_text(encoding="utf-8"))
        if not isinstance(raw, dict):
            raise ValueError(f"{path} must contain a JSON object")

        entry_id = str(raw.get("id") or path.stem).strip()
        title = str(raw.get("title") or "").strip()
        if not title:
            raise ValueError(f"{path} is missing a non-empty 'title'")

        slug = slugify(str(raw.get("slug") or f"{entry_id}-{title}"))
        tags = [str(t).strip() for t in raw.get("tags", []) if str(t).strip()]
        sources = []
        for src in raw.get("sources", []):
            if isinstance(src, dict) and src.get("url"):
                sources.append({
                    "title": str(src.get("title") or src["url"]).strip(),
                    "url": str(src["url"]).strip(),
                })

        entries.append({
            "id": entry_id,
            "slug": slug,
            "title": title,
            "verdict": str(raw.get("verdict") or "Unverified").strip(),
            "claim_date": str(raw.get("claim_date") or "").strip(),
            "checked_date": str(raw.get("checked_date") or "").strip(),
            "claimant": str(raw.get("claimant") or "Unspecified").strip(),
            "agency_or_topic": str(raw.get("agency_or_topic") or "General").strip(),
            "tags": tags,
            "summary": str(raw.get("summary") or "").strip(),
            "analysis": str(raw.get("analysis") or "").strip(),
            "sources": sources,
            "md_path": f"md/{slug}.md",
            "html_path": f"html/{slug}.html",
        })

    entries.sort(key=lambda e: (e["checked_date"] or e["claim_date"], e["id"]), reverse=True)
    return entries


def render_markdown(entry: dict) -> str:
    lines = [
        f"# {entry['title']}",
        "",
        f"- **ID:** `{entry['id']}`",
        f"- **Verdict:** {entry['verdict']}",
        f"- **Claim Date:** {entry['claim_date'] or 'N/A'}",
        f"- **Checked Date:** {entry['checked_date'] or 'N/A'}",
        f"- **Claimant:** {entry['claimant']}",
        f"- **Topic / Agency:** {entry['agency_or_topic']}",
    ]
    if entry["tags"]:
        lines.append(f"- **Tags:** {', '.join(entry['tags'])}")

    lines.extend(["", "## Summary", "", entry["summary"] or "_No summary provided._"])
    lines.extend(["", "## Fact-Check Analysis", "", entry["analysis"] or "_No analysis provided._"])
    lines.extend(["", "## Sources", ""])

    if entry["sources"]:
        for src in entry["sources"]:
            lines.append(f"- [{src['title']}]({src['url']})")
    else:
        lines.append("- _No sources listed._")

    lines.append("")
    return "\n".join(lines)


def render_html_page(entry: dict) -> str:
    esc = html.escape
    tags_html = "".join(f'<span class="tag">{esc(t)}</span>' for t in entry["tags"])
    sources_html = (
        "\n".join(
            f'<li><a href="{esc(s["url"])}" rel="noopener noreferrer">{esc(s["title"])}</a></li>'
            for s in entry["sources"]
        )
        or "<li>No sources listed.</li>"
    )
    return f"""<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>{esc(entry["title"])}</title>
  <style>
    body {{ font-family: system-ui, sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 1rem; line-height: 1.6; }}
    .meta {{ color: #444; font-size: 0.95rem; margin-bottom: 1.5rem; }}
    .verdict {{ font-weight: 700; padding: 0.2rem 0.5rem; border: 1px solid #888; border-radius: 4px; }}
    .tag {{ display: inline-block; background: #f0f0f0; padding: 0.15rem 0.5rem; border-radius: 4px; margin-right: 0.35rem; font-size: 0.85rem; }}
  </style>
</head>
<body>
  <p><a href="../index.html">&larr; All entries</a></p>
  <h1>{esc(entry["title"])}</h1>
  <div class="meta">
    <span class="verdict">{esc(entry["verdict"])}</span>
    <span>ID: {esc(entry["id"])}</span>
    <span>Checked: {esc(entry["checked_date"] or "N/A")}</span>
    <span>Topic: {esc(entry["agency_or_topic"])}</span>
    <div style="margin-top: 0.5rem;">{tags_html}</div>
  </div>
  <h2>Summary</h2>
  <p>{esc(entry["summary"])}</p>
  <h2>Fact-Check Analysis</h2>
  <p>{esc(entry["analysis"])}</p>
  <h2>Sources</h2>
  <ul>
    {sources_html}
  </ul>
</body>
</html>
"""


def render_index_html(entries: list[dict]) -> str:
    esc = html.escape
    items_html = "\n".join(
        f'<li><a href="{esc(e["html_path"])}">{esc(e["title"])}</a> '
        f'<strong>[{esc(e["verdict"])}]</strong> '
        f'<small>({esc(e["checked_date"] or e["claim_date"] or "undated")})</small></li>'
        for e in entries
    )
    return f"""<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Fact-Check Index</title>
  <style>
    body {{ font-family: system-ui, sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 1rem; line-height: 1.6; }}
    li {{ margin-bottom: 0.6rem; }}
  </style>
</head>
<body>
  <h1>Fact-Check Entries</h1>
  <p>Total entries: {len(entries)} &middot; <a href="search-index.json">Search JSON</a></p>
  <ul>
    {items_html}
  </ul>
</body>
</html>
"""


def build(entries_dir: Path, out_dir: Path) -> None:
    entries = load_entries(entries_dir)
    md_dir = out_dir / "md"
    html_dir = out_dir / "html"
    md_dir.mkdir(parents=True, exist_ok=True)
    html_dir.mkdir(parents=True, exist_ok=True)

    search_records = []
    for entry in entries:
        (md_dir / f"{entry['slug']}.md").write_text(render_markdown(entry), encoding="utf-8")
        (html_dir / f"{entry['slug']}.html").write_text(render_html_page(entry), encoding="utf-8")

        search_text = " ".join([
            entry["id"],
            entry["title"],
            entry["verdict"],
            entry["claimant"],
            entry["agency_or_topic"],
            " ".join(entry["tags"]),
            entry["summary"],
            entry["analysis"],
        ]).lower()

        search_records.append({
            "id": entry["id"],
            "slug": entry["slug"],
            "title": entry["title"],
            "verdict": entry["verdict"],
            "claim_date": entry["claim_date"],
            "checked_date": entry["checked_date"],
            "agency_or_topic": entry["agency_or_topic"],
            "tags": entry["tags"],
            "summary": entry["summary"],
            "md_path": entry["md_path"],
            "html_path": entry["html_path"],
            "search_text": search_text,
        })

    (out_dir / "search-index.json").write_text(
        json.dumps(search_records, ensure_ascii=False, indent=2),
        encoding="utf-8",
    )
    (out_dir / "index.html").write_text(render_index_html(entries), encoding="utf-8")
    print(f"Built {len(entries)} entries into {out_dir}")


def main() -> None:
    parser = argparse.ArgumentParser(description="Build searchable JSON, Markdown, and HTML from fact-check JSON.")
    parser.add_argument("--entries-dir", type=Path, default=Path("data/entries"))
    parser.add_argument("--
python scripts/build_factchecks.py --entries-dir data/entries --out-dir dist
