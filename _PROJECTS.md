# Project Registry (internal)

Internal numbering for project pages. Numbers are not shown on the site.
Each numbered page carries `<body data-project="NN">` so a page can be matched to this list.

**Next number to assign: 13**

## Numbered

| No. | Page | Title | Client | Year | Video ID | Template |
|-----|------|-------|--------|------|----------|----------|
| 01 | `project-naturalization-stories.html` | Naturalization Stories Oral History Project | Western District of Oklahoma Historical Society | 2026 | `1934hSA1EQ4` | Case File (red) |
| 02 | `project-matador.html` | Matador AI × Fowler Toyota | Fame Crew (brand: Matador AI; featuring Fowler Toyota) | 2026 | `7e94rQteHJQ` | Case File (red), shared `css/project-case.css` |

| 03 | `project-where-the-flowers-bloom.html` | Where the Flowers Bloom | OKC 48 Hour Film Project | 2025 | `T2Ek9afAnC0` (full film) | Case File (red) |
| 04 | `project-from-a-distance.html` | From a Distance | Triangle Rock Productions | 2026 | `GF3jYocnt6M` | Case File (red) |
| 05 | `project-uplifting.html` | Up(LIFTING) | Triangle Rock Productions | 2025 | `4HBpeZ4Dtf0` | Case File (red) |
| 06 | `project-pillar.html` | Pillar: Beyond the Frontline | Triangle Rock Productions | 2025 | `QQsAhNhSqkc` (trailer) | Case File (red) |
| 07 | `project-emt.html` | The Best Part of Someone's Worst Day | Triangle Rock Productions | 2025 | `IPJmoIgJL4g` | Case File (red) |
| 08 | `project-moore.html` | Moore Animal Shelter and Adoption Center | Moore Animal Shelter and Adoption Center | 2025 | `Vd_rPDPIICA` | Case File (red) |

| 09 | `project-nowait.html` | No Wait Hot Water | No Wait Hot Water (Tulsa, OK) | 2025 | `9uSwhGK5Q0s` (Don and Sue), `7wyq_S5DVms` (David and Jayne) | Case File (red) |

| 10 | `project-bridges.html` | Bridges Auction & Sales Co. | Bridges Auction & Sales Co. (Chickasha, OK) | 2026 | `VQGLfKnnEFA` | Case File (red) |
| 11 | `project-enbrighten.html` | Enbrighten Wifi Galaxy Titan Towers | Jasco Products / Enbrighten (OKC) | 2025 | `_dCK52lBLJQ` | Case File (red) |
| 12 | `project-avl.html` | St. Vitus Audio System Upgrade | Limitless AVL (Tulsa, OK) | 2024 | `jUrSGfyTId8` | Case File (red) |

Next-project links run 01 → 02 → … → 12 → 01.

## Not upgraded

- `project-classical-violence.html` (separate custom page; leave as is)

## Design conventions (project pages 01 and 02)

- Layout and styles live in `css/project-case.css` (classes prefixed `nat-`). New pages link it after `css/style.css`.
- Hero photo is set per page on `.nat-hero-bg`; overlay strength via `--hero-left` / `--hero-top` on `.nat-hero`.
- Red accent `#C41E1E`; labels in IBM Plex Mono; lists use the red triangle marker (`.nat-list`).
- Video sits in the viewfinder-corner frame (`.nat-frame`). Copy says "we", not "I".
- Every page ends with the "Need something like this?" call to action (`index.html?type=commercial#contact`) and a "Next project" link.

## Open items

- Matador (02): hero backdrop is the YouTube thumbnail (has baked-in graphics); swap in a clean frame. Services still lists "Crew hiring & team leadership"; consider "Cinematography".
- Naturalization (01): confirm the series cards are the oral histories you edited (Victor Gorin removed). Confirm the Historical Society is fine with their logo.
- Neither page is linked from the homepage grid yet.
- Next project link order is a loop between 01 and 02 for now.
- Check pages on mobile before pushing.
- Nothing from this session has been pushed to GitHub yet.
- Older to-dos: push kadenwittig.com OG tag changes; delete `oldproject-classical-violence.html`; fix master-credits.md (The Woman on the Other Side director is Imole Ladipo).

## How to add a project

1. Take the next number above and add a row to the table.
2. Put `data-project="NN"` on the page's `<body>`.
3. Bump "Next number to assign".
