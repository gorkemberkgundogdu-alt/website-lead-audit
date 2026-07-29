# Website Lead Audit

Create a premium pre-sales opportunity snapshot for a prospect’s website.

This skill is for design studios, product designers, and digital strategists who want to turn an early website review into a useful, credible conversation—not a generic SEO report. It examines the experience through UI/UX quality, brand perception, project storytelling, case-study structure, service-page usefulness, and the path to a project conversation.

It can be used in both **Codex** and **Claude Code**.

## What it produces

Given a prospect URL, the skill creates a self-contained HTML audit. The output is designed to be shared before a redesign conversation and includes:

- an evidence-led assessment of the current experience;
- three to five connected UX/UI findings, each with a practical direction;
- Hero and UI-system Do / Don’t guidance;
- a portfolio-to-case-study content model;
- a service-to-project-conversation user journey;
- three responsive visual concepts: hero/banner, selected-project or case-study module, and footer/contact;
- a short technical foundation covering responsive quality, performance, semantic structure, media handling, redirects, technical SEO, and GEO;
- a three-phase delivery framework: UX & information architecture, UI system & responsive prototype, and build/migration/launch.

SEO, GEO, and technical quality are intentionally supporting foundations. The skill does not promise ranking, traffic, or conversion gains.

## Principles

- Treat a strong studio’s website as an under-expressed portfolio, not a broken product.
- Keep every observation grounded in the supplied site or approved source material.
- Never invent project names, clients, scope, outcomes, awards, dates, metrics, or testimonials.
- Use verified project visuals only. When source information is missing, use editorial wireframes instead of plausible fictional content.
- Build visual concepts as responsive HTML/CSS components, not as paragraphs describing a possible design.
- Use calm, specific Turkish by default; request another language when needed.

## Install in Codex

### Personal installation

Clone or download this repository, then copy the entire folder to your personal Codex skills directory.

**Windows / PowerShell**

```powershell
git clone https://github.com/gorkemberkgundogdu-alt/website-lead-audit.git
Copy-Item .\website-lead-audit "$env:USERPROFILE\.codex\skills\website-lead-audit" -Recurse
```

Start a new Codex task, or refresh Codex if the skill list is already open. Then invoke it with:

```text
$website-lead-audit
```

### Use it in Codex

Paste a prompt such as:

```text
$website-lead-audit

Hedef site: https://example.com

Bu lead için Türkçe, premium bir dijital portfolyo opportunity snapshot hazırla.
Ana odak UI/UX kalitesi, marka algısı, proje anlatımı, case study sistemi,
hizmet sayfaları ve proje görüşmesi yolculuğu olsun. Audit içinde responsive
örnek hero, seçili proje/case-study bölümü ve footer/contact bölümü tasarla.
Gerçek proje bilgisi doğrulanmamışsa sahte veri kullanma; editoryal wireframe kullan.
Çıktıyı self-contained HTML olarak oluştur ve dosya yolunu paylaş.
```

The skill can also trigger from natural requests such as: “Bu site için free audit hazırla: https://example.com”. Using `$website-lead-audit` is the most explicit option.

## Install in Claude Code

Skills can be personal (available in every project) or project-scoped.

### Personal installation

**Windows / PowerShell**

```powershell
git clone https://github.com/gorkemberkgundogdu-alt/website-lead-audit.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item .\website-lead-audit "$env:USERPROFILE\.claude\skills\website-lead-audit" -Recurse
```

### Project installation

Copy the repository contents into the project structure below:

```text
your-project/
└── .claude/
    └── skills/
        └── website-lead-audit/
            ├── SKILL.md
            └── references/
                └── audit-template.html
```

Start Claude Code from the project directory:

```powershell
claude
```

Then call the skill inside Claude Code:

```text
/website-lead-audit
https://example.com için premium bir lead audit hazırla.
```

Restart Claude Code if you created the top-level skills directory while a session was already open.

## Repository structure

```text
website-lead-audit/
├── SKILL.md                        # Core workflow and quality bar
├── agents/
│   └── openai.yaml                 # Codex interface metadata
└── references/
    └── audit-template.html         # Self-contained HTML output skeleton
```

## Contributing

Pull requests are welcome when they improve the skill’s reliability, evidence standards, or visual output quality. Direct push access is intentionally limited to the repository owner.

Please keep proposed changes aligned with the core approach:

- product and portfolio experience before technical growth tactics;
- no invented data or unsupported claims;
- responsive visual concepts that serve a specific finding;
- technical SEO/GEO as a foundation, never as a guaranteed outcome.

Opening a pull request does not imply acceptance; each proposal is reviewed for usefulness, clarity, and fit with the skill’s purpose.
