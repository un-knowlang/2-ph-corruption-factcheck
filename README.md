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
    verdicts = sorted({e["verdict"] for e in entries if e["verdict"]})
    options_html = ['<option value="">All verdicts</option>'] + [
        f'<option value="{html.escape(v)}">{html.escape(v)}</option>' for v in verdicts
    ]
    verdict_options = "\n      ".join(options_html)

    return f"""<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Fact-Check Index</title>
  <style>
    body {{ font-family: system-ui, sans-serif; max-width: 820px; margin: 2rem auto; padding: 0 1rem; line-height: 1.6; color: #1a1a1a; }}
    .controls {{ display: flex; flex-wrap: wrap; gap: 0.75rem; margin: 1.25rem 0; }}
    input[type="search"], select {{ padding: 0.55rem 0.75rem; font-size: 1rem; border: 1px solid #bbb; border-radius: 6px; }}
    input[type="search"] {{ flex: 1 1 280px; }}
    .count {{ color: #444; font-size: 0.95rem; margin-bottom: 1rem; }}
    .card {{ border: 1px solid #ddd; border-radius: 8px; padding: 1rem; margin-bottom: 0.9rem; }}
    .card-top {{ display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem; margin-bottom: 0.35rem; }}
    .verdict {{ font-weight: 700; font-size: 0.85rem; padding: 0.15rem 0.5rem; border: 1px solid #888; border-radius: 4px; background: #f8f8f8; }}
    .meta {{ color: #555; font-size: 0.88rem; }}
    .summary {{ margin: 0.4rem 0 0; color: #333; }}
  </style>
</head>
<body>
  <h1>Fact-Check Entries</h1>
  <p>Total indexed entries: {len(entries)} &middot; <a href="search-index.json">Raw search-index.json</a></p>

  <div class="controls">
    <input id="search-input" type="search" placeholder="Search by keyword, ID, agency, tag, or claim..." aria-label="Search fact-checks" />
    <select id="verdict-filter" aria-label="Filter by verdict">
      {verdict_options}
    </select>
  </div>

  <div id="result-count" class="count">Loading entries...</div>
  <div id="results"></div>

  <script>
    const searchInput = document.getElementById("search-input");
    const verdictFilter = document.getElementById("verdict-filter");
    const resultsEl = document.getElementById("results");
    const countEl = document.getElementById("result-count");
    let records = [];

    function escapeHtml(value) {{
      return String(value ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }}

    function renderResults() {{
      const query = searchInput.value.trim().toLowerCase();
      const selectedVerdict = verdictFilter.value;

      const filtered = records.filter((item) => {{
        const matchesVerdict = !selectedVerdict || item.verdict === selectedVerdict;
        const haystack = item.search_text || "";
        const matchesQuery = !query || haystack.includes(query);
        return matchesVerdict && matchesQuery;
      }});

      countEl.textContent = `Showing ${{filtered.length}} of ${{records.length}} entries`;

      if (filtered.length === 0) {{
        resultsEl.innerHTML = "<p>No matching fact-check entries found.</p>";
        return;
      }}

      resultsEl.innerHTML = filtered
        .map((item) => {{
          const dateText = item.checked_date || item.claim_date || "undated";
          const tagsText = Array.isArray(item.tags) && item.tags.length ? ` &middot; Tags: ${{item.tags.join(", ")}}` : "";
          return `
            <article class="card">
              <div class="card-top">
                <span class="verdict">${{escapeHtml(item.verdict)}}</span>
                <a href="${{escapeHtml(item.html_path)}}"><strong>${{escapeHtml(item.title)}}</strong></a>
              </div>
              <div class="meta">
                ID: ${{escapeHtml(item.id)}} &middot; Date: ${{escapeHtml(dateText)}} &middot; Topic: ${{escapeHtml(item.agency_or_topic)}}${{escapeHtml(tagsText)}}
              </div>
              <p class="summary">${{escapeHtml(item.summary)}}</p>
            </article>
          `;
        }})
        .join("");
    }}

    fetch("search-index.json")
      .then((res) => {{
        if (!res.ok) throw new Error(`HTTP ${{res.status}}`);
        return res.json();
      }})
      .then((data) => {{
        records = Array.isArray(data) ? data : [];
        renderResults();
      }})
      .catch((err) => {{
        countEl.textContent = "Could not load search-index.json.";
        resultsEl.innerHTML = `<p>Error loading search index: ${{escapeHtml(err.message)}}</p>`;
      }});

    searchInput.addEventListener("input", renderResults);
    verdictFilter.addEventListener("change", renderResults);
  </script>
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
    parser.add_argument("--out-dir", type=Path, default=Path("dist"))
    args = parser.parse_args()
    build(args.entries_dir, args.out_dir)


if __name__ == "__main__":
    main()
