# Documentation Ownership

This map prevents the README, wiki and repository documents from becoming
three conflicting manuals. Link to the owner instead of copying its detailed
content elsewhere.

## Wiki-owned subjects

The GitHub wiki is the maintained source of truth for:

- installation walkthrough and first-time setup;
- current Instructions for Use;
- user troubleshooting;
- readable feature explanations and navigation;
- long-form project history and design narrative.

Primary pages are [Getting Started](Getting-Started),
[Instructions for Use](Instructions-for-Use), [Troubleshooting](Troubleshooting)
and [Home](Home).

## Repository-owned subjects

The main `Buster1959/ZEAL-Heat` repository remains the source of truth for material
that must change atomically with code or be verified in CI:

- code, manifests, licences and HACS packaging;
- architecture, scheduler and panel API contracts;
- persisted data schemas and decision constraints;
- automated tests, fixtures and live acceptance records;
- release notes, version state and contributor workflow;
- screenshot/image assets referenced by the wiki.

The repository README is deliberately a concise landing page containing the
product summary, essential safety warning, installation entry point, current
release status and links. It is not a second user manual.

## Update rule

1. Change detailed user behaviour in the relevant wiki owner page.
2. Change code contracts and acceptance evidence in the repository owner file.
3. Keep non-owner locations to a short summary and link.
4. When code and user behaviour change together, update both repositories in
   the same work block and cite both commits.
5. Never delete repository technical contracts merely because a readable wiki
   summary exists.

The wiki is distributed separately from downloaded integration releases. The
repository README therefore retains the minimum installation and safety
information needed to identify the project and reach the maintained wiki.

## Sibling product

ZEAL-Heat shares its brand family with [ZEAL-Dry](https://github.com/Buster1959/ZEAL-Dry)
— airborne moisture and condensation protection for Home Assistant. The two
are independent integrations with independent documentation sets; this
ownership map only covers ZEAL-Heat. See ZEAL-Dry's own
[Documentation Ownership](https://github.com/Buster1959/ZEAL-Dry/wiki/Documentation-Ownership)
page for that project's equivalent split.
