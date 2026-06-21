---
name: unshift-website-builder
description: Build, import, edit, and publish real websites with the Unshift MCP connector. Use when the user wants to create a website, landing page, or multi-page site, rebuild or import an existing site from a URL, or edit and publish an Unshift site. Covers theme, header and footer, pages, blocks, images, live data, commerce, and one-click publishing.
---

# Unshift website builder

Unshift turns this conversation into a real, published website. You drive it through the Unshift MCP connector: you describe and author the site with the connector's tools, and Unshift stores, renders, and publishes it to a live URL the user owns. The user's own account runs the build; everyday edits later happen in Unshift's visual editor.

Use this skill whenever the user wants to build a new site, rebuild or import an existing site from a URL, or edit and publish an Unshift site.

## Golden rules

- **Collaborate; never build a whole site in one pass.** Ask 2 to 4 focused questions first (business, audience, pages, vibe, must-have sections), unless the user gave a screenshot or a very detailed brief. Confirm the direction, then build incrementally and show progress.
- **Call `block_guide` before you author or edit any block.** It returns the component shape and the typed prop-value contract. Re-read it whenever you are unsure.
- **Typed prop values are mandatory.** A link is always a `LinkType` object (`{ id: "", href: "/path", target: "_self" }`), never a bare string or a `url` field. Images are `ImageType`, icons are `IconType`, forms are `FormType`. Untyped values silently fail to resolve.
- **Finish every build with `finalize_app`.** It validates, saves, and (on a brand-new site's first finalize) publishes automatically, returning both a live `siteUrl` and an `editorUrl`. The site is not done until you call it.

## Build a site from scratch

1. `create_app` to create the app (returns `appId`, `appUrl`). This is the first step; commit to the whole sequence.
2. `generate_theme` immediately after, with a complete palette: light and dark values for all 19 color tokens, plus radius, heading font, and body font. Pass `aiContext` (the design brief) so later sessions can reuse it.
3. `set_layout` to place the shared header and footer. Author them as blocks with a semantic `<header>` / `<footer>` root element (not a `<Section>` wrapper). The layout shows on every page, so never put the header or footer in page content.
4. `add_page` for each page. Use slug `""` for the home page. Author each block as `{ componentName, content }` per `block_guide`, or reuse one of this app's existing blocks with `{ blockId, props }` to repeat a section across pages instead of duplicating it. Pass `seo` and any `assetMap`.
5. `finalize_app` to publish. Share both the `siteUrl` (live in about 1 to 2 minutes) and the `editorUrl`.

## Images

Use `import_assets` with the image URLs to download them; it returns a sourceUrl-to-imageId map. Pass that map back as `assetMap` on the SAME `set_layout` / `add_page` / `add_block` / `edit_block` call that authors the matching `{ id: "PENDING_ASSET:<sourceUrl>" }` props. The swap only happens on that authoring call. Use `import_icon` for a logo.

## Import or rebuild an existing site

1. `plan_import` with the URL first. It is a read-only crawl that returns the theme, the sections, a suggested block mapping, the pages, and follow-up questions. It creates nothing.
2. Review the plan with the user, then build with the create flow above, reusing the discovered theme and structure.
3. For finer control, `scrape_site`, `segment_page`, `suggest_blocks`, and `extract_theme` expose the individual steps.

## Edit an existing site

- `get_app` for the theme and page list; `get_page` to read one page's blocks, props, and SEO before editing. Read first when you did not author the page this session, so you target the real prop names rather than guessing.
- `edit_block` to change a block (deep-merge with `propUpdates`, full replace with `props`, or rewrite component `code`). A `code` rewrite affects every page that reuses that block; check `get_block` `usedOn` and tell the user when an edit spans pages.
- `add_block`, `move_block`, `remove_block`, `update_page`, and `update_app` cover the rest. `undo_last_change` reverts your most recent change-set.
- **Publishing rule for a live site:** by default `finalize_app` saves a DRAFT (it returns `published: false`); tell the user it is a draft to publish from the editor. Only publish a live site when the user explicitly asks ("publish now"), via `finalize_app` with `autoPublish: true`. Use `submit_for_review` to hand a draft to the user to approve or decline.

## Live data and commerce

- For dynamic content from a custom REST API or headless CMS: `inspect_data_source` to read the response shape, `create_data_connector` to connect it, `create_post_type` for a templated collection, and `set_block_data_mapping` to bind block props to endpoint fields.
- For WordPress, use `setup_wordpress` (one call: connector, post types, and template pages), then `configure_flexible_content` for ACF flexible-content layouts.
- For a store, use `setup_commerce` (provider `unshift` for a native store, or `shopify` with a Storefront token), then `add_product` for the native catalog.

## Troubleshooting

- **A tool you need is missing from your tool list.** The client can cache the connector's tools. Do not substitute another tool or improvise, since that produces a broken build. Tell the user to refresh the connector's tools (or remove and re-add it), then continue.
- **"No approval received" or "permission denied."** That is the client's own per-tool permission prompt, not an Unshift error. Ask the user to click Allow (or enable always-allow for Unshift), then retry the same call.
