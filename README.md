# Native Skills Pack — Programming, Design, Photo, Video, Motion, Networking

A curated pack of **26 original native agent skills**, written from scratch for this
pack. Topics were selected by auditing the community catalog
[awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills)
(907 original skills, MIT) plus a local collection of design/motion/photo/video and
web-design skills. **Collected from the original sources, reviewed in full, and rewritten
as native skills — no third-party skill text, code, scripts or installers are copied here.**

Domains: programming, networking/operations, web design, graphic/design systems,
photography/image pipelines, video, motion and subtitles — with Persian RTL adaptations
where the source material had none.

## Skills in this pack

| Skill | Domain | What it does | Inspired by (original source, MIT) |
|---|---|---|---|
| `api_integration_resilience` | Programming | Build resilient API clients and webhook receivers: timeouts, jittered retries, idempotency, signature verification, rate-limit budgeting and redacted logging for payment, messaging and pricing APIs. | [api-integration-specialist](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/api-integration-specialist) + [webhook-patterns](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/webhook-patterns) |
| `php_sqlite_panel_engineering` | Programming | Engineer plain-PHP panels and bots on SQLite: strict domain logic, constraints as rules, money as integer minor units, expand-then-contract migrations, WAL and backup discipline. | [php-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/php-pro) + [database-designer](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/database-designer) |
| `electron_desktop_engineering` | Programming | Build secure Electron apps: main/renderer/preload separation, typed minimal IPC validated in main, sandboxed renderer, safeStorage secrets, signed updates and installed-artifact testing. | [electron-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/electron-pro) |
| `kotlin_compose_android` | Programming | Write Kotlin/Compose Android with null-safety discipline, sealed UI states, structured coroutines, and recomposition performance profiling for lag-free tabs and lists. | [kotlin-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/kotlin-pro) + [jetpack-compose-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/jetpack-compose-pro) |
| `typescript_strict_contracts` | Programming | Use strict TypeScript as a contract system: strict tsconfig ratchet, discriminated-union state modeling, unknown-plus-boundary parsing, branded IDs and exhaustive checks. | [typescript-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/typescript-pro) |
| `vps_nginx_systemd_operations` | Networking / Operations | Operate always-on VPS services: nginx reverse-proxy/TLS/cache/rate-limit patterns, systemd units with restart limits and sandboxing, journal caps and safe reload discipline. | [nginx-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/nginx-pro) + [systemd-expert](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/systemd-expert) |
| `cloudflare_site_operations` | Networking / Operations | Operate Cloudflare per-site, not by blanket rule: proxy on/off decisions, cache purge strategy, WAF simulate-tune-enforce, Full (strict) TLS and bot rules that keep crawlers and monitors working. | [cloudflare-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/cloudflare-pro) |
| `owasp_panel_security` | Programming / Security | Review panels, bots and plugins against OWASP ASVS: classify, threat-model, verify IDOR, injection, session, logging and deny-by-default authorization before release. | [owasp-security](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/owasp-security) |
| `pwa_service_worker_commerce` | Programming / Design | Run a commerce PWA service worker safely: versioned caches per resource type, update prompt instead of forced takeover, and a hard never-cache list for cart, checkout, price and stock. | [pwa-craftsman](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/pwa-craftsman) + [service-worker-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/service-worker-pro) |
| `skill_curation_safety` | Programming / Automation | Import third-party agent skills safely: read-only acquisition, full-text review, license and original-source audit, scan for credential harvesting, exfiltration and destructive instructions, dedupe and audit log. | [skill-curator](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/skill-curator) |
| `checkout_reuse_verification` | Programming / Commerce | Verify a payment link or checkout is truly reusable by a second buyer: provider product shape, reuse/expiry/currency from docs and dashboard, hidden until proven, small real purchase test only with approval. | [reusable-checkout-setup](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/reusable-checkout-setup) + [conversion-optimizer](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/conversion-optimizer) |
| `aeo_geo_content` | Design / Content | Write content answer engines can cite: answer-first headings, definition blocks, comparison tables, freshness dates and a prompt-citation benchmark, without thin FAQ spam or fake schema. | [aeo-geo](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/aeo-geo) |
| `web_accessibility_rtl` | Design | Implement WCAG 2.2 AA on Persian RTL sites and apps: semantic HTML, keyboard/focus order in RTL, contrast on glass surfaces, reduced motion, lang/dir checks and a manual test matrix. | [web-accessibility](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/web-accessibility) + [accessibility-design-checker](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/accessibility-design-checker) |
| `design_system_tokens_rtl` | Design | Govern UI with semantic design tokens across site, app and panels: single source of truth, RTL logical properties, Persian type roles, component states and adoption over completeness. | [design-systems](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/design-systems) |
| `product_image_pipeline` | Photo / Design | Run a product-photo pipeline: lossless masters, format matrix, fixed output standard, EXIF/GPS stripping, alt text and filenames, non-destructive batches and 100% visual QC. | [image-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/image-pro) |
| `subtitle_craft_persian` | Video / Motion | Craft Persian subtitles and captions: cue timing and line limits, phrase-boundary breaks, ZWNJ-aware wrapping, sidecar-first delivery and phone-size readability QC. | [subtitle-pro](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/subtitle-pro) |
| `thumbnail_title_packaging` | Video / Design | Package video thumbnail and title as one unit: three-element composition, no verbatim repeat, 120px mobile readability, honest curiosity and approval-gated A/B swaps judged on CTR and watch time. | [thumbnail-maker](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/thumbnail-maker) |
| `video_editorial_craft` | Video / Motion | Edit video with editorial judgment: hook first, radio edit, pacing as retention, J/L cuts, loudness, color correct-then-grade, product-motion rules and fresh-eyes export review. | [video-editor](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/video-editor) |
| `animation_reference_recreation` | Video / Motion | Analyze a reference animation (Instagram, Pinterest, any site) and recreate its motion language — timing, easing, stagger, technique — as original GSAP/CSS/SVG/Remotion code, without copying assets or artwork. | Audited claim about [reanimate](https://github.com/reanimate/reanimate) (Unlicense) — see catalog verdict below; native text, no code copied |
| `gsc_performance_report_generic` | Design / Content | Produce evidence-based Search Console reports: exact periods, cannibalisation, indexation, Core Web Vitals field data and prioritised actions without invented volume or unapproved changes. | [gsc-performance-report](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/gsc-performance-report) |
| `open_seo_research_workflows` | Design / Content | Run evidence-based SEO research workflows — keyword research and clustering, competitor and backlink analysis, site audits, rank tracking and AI-visibility checks — with sourced data, cost awareness and no invented volume. | [OpenSEO](https://github.com/every-app/open-seo) (MIT, Copyright (c) 2026 Ben Senescu) |
| `scheduled_approval_gate_generic` | Programming / Automation | Run scheduled agent work behind approval gates: one-time vs recurring authorisation, dry-run previews, idempotency locks, quiet hours and a full audit report; never auto-publish, pay, delete or post. | [scheduled-approval-gate](https://github.com/aicodedecode/awesome-muse-skills/tree/main/skills/scheduled-approval-gate) |
| `learn_by_building` | Programming / Learning | Learn programming by recreating small systems and finishing tiered projects: spec first, build in slices, test, explain. | Topic inspired by [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) (no license file found — catalog/topic only, nothing copied) + [project-based-learning](https://github.com/practical-tutorials/project-based-learning) (MIT) |
| `free_api_discovery_evaluation` | Programming | Find and evaluate free public APIs: auth, rate limits, terms, freshness, Iran accessibility, exit plan; keys never in chat. | Topic inspired by [public-apis](https://github.com/public-apis/public-apis) (MIT list; each listed API keeps its own terms) |
| `llm_app_patterns` | Programming / AI | LLM features with grounded retrieval, structured outputs, tool boundaries, evals, cost and fallback; draft-then-approve. | Topic inspired by [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) (Apache-2.0; no app code copied) |
| `app_idea_scoping` | Programming / Product | Turn an idea into buildable scope: user stories, tiered MVP, data model, surfaces, risks, kill/continue test. | Topic inspired by [app-ideas](https://github.com/florinpop17/app-ideas) (MIT) |

## Install

Each skill is a folder under `skills/` containing `SKILL.md` (the playbook) and
`skill.yaml` (name/title/description/category metadata).

- **Muse custom skills:** copy a skill folder into `~/workspace/custom-skills/`
  (for example `cp -r skills/web_accessibility_rtl ~/workspace/custom-skills/`), then
  verify it is found by skill search before relying on it.
- **Other agents (Agent Skills format):** point your agent at the `SKILL.md` file, or
  paste its contents into chat and ask the agent to remember it for the relevant topic.
- **Read before you install.** A skill is instructions your agent will follow. These
  skills contain no scripts, no installers and no network calls.

## Previous design / motion / photo / video / web-design skills (catalog)

These were audited for source and license and are **listed, not copied**: several are
full repositories with executable code, one is GPL-3.0, and some have no verifiable
license. Install them from their original sources under their own licenses.
Private/project-specific references found during the audit were excluded from this pack.

| Skill | Domain | Original source | License found | Audit verdict |
|---|---|---|---|---|
| 21st / 21st-ai / 21st-design-sync / 21st-registry / 21st-video | Web design / motion | https://21st.dev | No license file found in local copy | Catalog only — install from original source; API keys stay in secure storage, never in repo |
| adobe-agent-skills | Design | https://github.com/aedev-tools/adobe-agent-skills | Apache-2.0 | Catalog only — full repo with code; get from original source with its LICENSE/NOTICE |
| astryx | Web design | (no source recorded locally) | No license found | Catalog only — do not redistribute until source/license verified |
| bang-motion | Motion | https://github.com/bangtutorial/bang-motion | MIT | Catalog only — get from original source |
| barty-motion-graphics | Motion | https://github.com/Barty-Bart/motion-graphics | MIT | Catalog only — get from original source |
| charlie-motion-graphics | Motion | https://github.com/charlie947/motion-graphics-skills | MIT | Catalog only — get from original source |
| cinematic-3d | Web design / motion | (local custom skill) | No license; contained a private project URL | Excluded from redistribution; private references removed from this pack |
| claude-remotion-skill | Video / motion | https://github.com/haidrrrry/claude-remotion-skill | MIT | Catalog only — contains binary demo media; get from original source |
| diffusion-lottie | Motion | https://github.com/diffusionstudio/lottie | MIT (Diffusion Studio Inc.) | Catalog only — get from original source |
| ffmpeg-skill | Video | https://github.com/kajisho5/ffmpeg-skill | MIT | Catalog only — get from original source |
| frontend-design | Web design | (local copy, LICENSE.txt) | Apache-2.0 per LICENSE.txt | Catalog only — redistribute only with Apache-2.0 terms and notices |
| glisse | Web design | https://glisse.kelvinzhang.ca | No license found | Catalog only — do not redistribute until license verified |
| gsap-skills | Motion / web design | https://github.com/greensock/gsap-skills | MIT (GreenSock) | Catalog only — get from original source; GSAP library itself has its own license |
| hairline-adopt / hairline-create | Design | (local custom skills) | No license found; contains executable JS | Catalog only — do not redistribute until source/license verified |
| hallmark | Web design | (local copy with LICENSE) | MIT (Hallmark contributors) | Catalog only — get from original source |
| hyperframes | Video / motion | https://github.com/heygen-com/hyperframes | Apache-2.0 | Catalog only — full repo; get from original source with LICENSE/NOTICE |
| lottiefiles-motion-design | Motion | https://github.com/LottieFiles/motion-design-skill | MIT (LottieFiles) | Catalog only — get from original source |
| manim-skill | Motion / video | https://github.com/adithya-s-k/manim_skill | MIT | Catalog only — get from original source |
| motion-skills-iart | Motion | https://github.com/iart-ai/motion-skills | MIT (iart.ai) | Catalog only — get from original source |
| openmontage | Video | https://github.com/OpenMontageInc/OpenMontage | GPL-3.0 | Catalog only — copyleft; never merge into this MIT pack |
| pixel2motion | Motion | https://github.com/nolangz/pixel2motion | MIT | Catalog only — get from original source |
| reanimate | Motion / math animation | https://github.com/reanimate/reanimate | Unlicense (public domain) | Catalog only — **not an agent skill and does not copy animations from Instagram/Pinterest or any site.** It is a Haskell library for coding declarative SVG/math animations (inspired by manim), rendered via ffmpeg/LaTeX/Inkscape/Blender. Installing it means a Haskell Stack toolchain; only justified for math-explainer work. The native `animation_reference_recreation` skill above covers the reference-recreation workflow truthfully |
| remotion-skills | Video / motion | https://github.com/remotion-dev/skills | No clear license in local copy; Remotion has its own licensing | Catalog only — verify Remotion license before any redistribution/commercial use |
| ui-ux-pro-max | Web design | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT (Copyright (c) 2024 Next Level Builder) | Catalog — redistribution allowed by MIT with copyright/permission notice included; install from original source |
| 3dviz-pro-max | 3D / motion / design | https://github.com/viettranx/3dviz-pro-max | MIT (Copyright (c) 2026 Viettranx) | Catalog — redistribution allowed by MIT with copyright/permission notice included; install from original source |
| open-seo (OpenSEO) | SEO app / MCP / agent skills | https://github.com/every-app/open-seo | MIT (Copyright (c) 2026 Ben Senescu) | Catalog — full app with executable code, MCP server and bundled skills; not copied into this pack. Install/self-host only from original source; needs a DataForSEO API key (pay-as-you-go) or hosted plan. Native `open_seo_research_workflows` above covers the workflow method without the app |
| unslop | Design / content | https://heydamir.design/unslop | CC-BY-4.0 | Catalog only — attribution required if redistributed |
| video-shotcraft | Video / motion | https://github.com/Vincentwei1021/video-shotcraft | Apache-2.0 | Catalog only — get from original source with LICENSE/NOTICE |

## Attribution and licenses

- This pack's native skill text is original and released under the MIT License
  (see `LICENSE`).
- Topic inspiration came from skills in
  [awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills),
  Copyright (c) 2026 Awesome Muse Skills contributors, MIT License. Each native
  skill above links its original source skill(s). No text was copied; adaptations
  (Persian RTL, commerce never-cache rules, per-site proxy decisions, approval gates)
  are this pack's own. `open_seo_research_workflows` topic inspiration: OpenSEO
  (https://github.com/every-app/open-seo), Copyright (c) 2026 Ben Senescu, MIT License;
  no text or code copied.
- Catalog entries keep their own licenses as listed; this pack grants no rights to them.
- No secrets, credentials, private URLs or project-specific rules are included.

## Safety notes

- Nothing here auto-publishes, pays, deletes or posts; gated actions stay approval-first.
- Third-party skills from any catalog should pass the `skill_curation_safety` review
  in this pack before installation.
