# Drupal — Structured Editorial CMS Prototype

**Prototype site:** `~/vellum` → https://vellum.ddev.site · repo: https://github.com/sghaneka/vellum
**Sandbox site:** `~/drupal` → https://drupal.ddev.site (course exercises, throwaway experiments)
**Status:** Phase 1 complete (2026-12-06)

## 1. Objective

Build a working Drupal prototype to understand its native capabilities before engaging the Drupal development team in detailed requirements and architecture discussions.

The prototype will focus on structured content authoring, article templates, editorial workflows and downstream JSON publishing rather than public website development.

### Development principles

- Configuration first.
- Contributed modules second.
- Custom development third.
- Reuse Drupal's native APIs and components.
- Use Claude to assist with custom module development.
- Have experienced Drupal developers review the prototype.

## 2. Target Architecture

Analyst → Drupal Editorial CMS → Approval Workflow → Publishing Module → Structured JSON → Downstream Publishing System

Drupal responsibilities:

- Structured content authoring
- Article templates
- Rich text editing
- Image and media management
- Metadata and tagging
- Content storage and revisions
- Editorial workflows
- Roles and permissions
- Reliable publishing handoff

Downstream responsibilities:

- Document storage
- Content transformation
- OpenSearch indexing
- Website rendering and styling
- Content distribution

## 3. Fundamental Drupal Concepts

| Concept | Description |
|---|---|
| Entity | An object managed by Drupal |
| Node | A content entity, such as an article |
| Bundle | A subtype of an entity, such as Research Article |
| Field | A property of an entity |
| Paragraph | A reusable structured content entity |
| Widget | UI component used to edit a field |
| Formatter | Component used to display a field |
| Revision | A saved version of content |
| Taxonomy | Classification and tagging system |
| Module | A package that extends Drupal functionality |

Custom modules should generally use Drupal's Entity API rather than accessing database tables directly.

## 4. Configuration Management

Drupal separates application code, configuration and content.

### Application Code

- Drupal Core
- Contributed modules
- Custom PHP modules
- Composer dependencies

### Configuration

- Content types
- Field definitions
- Paragraph types
- Form layouts
- Text editor settings
- Roles and permissions
- Editorial workflows

### Content

- Research articles
- Article sections
- Media assets
- User accounts
- Article revisions

Configuration is initially stored in the database and can be exported to YAML files for version control.
In `vellum`, exported config lives in `config/sync/` (moved outside the web root).

### Essential Commands

| Command | Purpose |
|---|---|
| `ddev start` | Start local environment |
| `ddev stop` | Stop local environment |
| `ddev launch` | Open Drupal in browser |
| `ddev describe` | Display environment details |
| `ddev drush cex -y` | Export configuration |
| `ddev drush cim -y` | Import configuration |
| `ddev drush config:status` | Check configuration differences |
| `ddev drush cr` | Rebuild caches |
| `ddev export-db` | Export database |

### Configuration Development Workflow

1. Make changes through the Drupal administration interface.
2. Export configuration to YAML.
3. Inspect changes in VS Code.
4. Commit configuration to Git.
5. Import configuration into another compatible environment.

Configuration export does not include articles, user accounts or uploaded files.

## 5. Learning Roadmap

### Phase 1 — Drupal Fundamentals ✅

- [x] Install Drupal using DDEV and WSL2
- [x] Understand local Docker architecture
- [x] Create Research Article content type
- [x] Define custom fields
- [x] Configure form display
- [x] Create sample articles
- [x] Export configuration to YAML
- [x] Set up Git version control
- [x] Explore configuration import

> **Phase 1 result (vellum):** Research Article with 8 metadata fields (document type, company, sector, analyst, rating, publication date, tags, template version), Companies and Sectors vocabularies, 3 sample articles, and new revisions on every save. Config is exported to `config/sync/` and pushed to GitHub. An import demo confirmed that YAML → DB works and that `cim` overwrites changes made only in the DB.

### Phase 2 — Editorial Experience

- [ ] Configure CKEditor 5
- [ ] Configure text formats
- [ ] Enable inline images
- [ ] Configure Media Library
- [ ] Enable tables and captions
- [ ] Configure image styles
- [ ] Explore taxonomy and tagging

### Phase 3 — Structured Documents

- [ ] Install Paragraphs module
- [ ] Create reusable Research Section paragraph type
- [ ] Create image and chart paragraph types
- [ ] Add repeatable sections to Research Article
- [ ] Experiment with section ordering
- [ ] Define mandatory and optional sections
- [ ] Explore section-level validation

### Phase 4 — Article Templates

- [ ] Define Company Research template
- [ ] Define Credit Research template
- [ ] Define Market Research template
- [ ] Allow analysts to select a template
- [ ] Automatically populate predefined sections
- [ ] Explore administrator-managed templates
- [ ] Validate required sections before publishing

### Phase 5 — Editorial Workflows

- [ ] Create Analyst role
- [ ] Create Approver role
- [ ] Configure permissions
- [ ] Enable Content Moderation
- [ ] Define editorial workflow
- [ ] Implement approval and rejection
- [ ] Explore revision history
- [ ] Explore content locking
- [ ] Evaluate track changes and comments

### Phase 6 — Custom Module Development

Use Claude to assist with:

- [ ] Custom module structure
- [ ] Drupal services and dependency injection
- [ ] Entity API operations
- [ ] Automatic article template population
- [ ] External REST API integration
- [ ] LLM-generated metadata and tags
- [ ] Custom validation
- [ ] Publishing event handling
- [ ] Structured JSON serialization

### Phase 7 — Downstream Publishing

- [ ] Define JSON document contract
- [ ] Serialize document-level metadata
- [ ] Serialize individual article sections
- [ ] Resolve embedded media references
- [ ] Publish approved document revisions
- [ ] Create mock NestJS receiving endpoint
- [ ] Explore asynchronous publishing
- [ ] Explore transactional outbox pattern
- [ ] Handle retries and duplicate messages
- [ ] Track downstream delivery status

## 6. Proposed Article Structure

### Document Metadata

- Title
- Company
- Analyst
- Sector
- Rating
- Publication date
- Document type
- Template version
- Tags

### Document Sections

Each section may contain:

- Unique section identifier
- Section key
- Heading
- Section type
- Rich text content
- Inline images
- Tables
- Charts
- Media references
- Display order

### Example Company Research Template

1. Executive Summary
2. Company Overview
3. Financial Analysis
4. Valuation
5. Risk Factors
6. Conclusion

The analyst selects a template, and Drupal automatically populates the predefined sections. The analyst can then author content within each section.

## 7. Proposed Editorial Workflow

Draft → In Review → Approved → Publishing → Published

Alternative transitions:

- In Review → Returned to Analyst
- Publishing → Delivery Failed
- Delivery Failed → Retry Publishing

Editorial approval and downstream delivery status should be tracked independently.

## 8. Proposed Publishing Contract

The publishing module should generate a versioned JSON document containing:

- Document ID
- Revision ID
- Schema version
- Template version
- Document metadata
- Ordered document sections
- Media references
- Publication timestamp

The downstream system should not depend on Drupal's internal database structure or native entity representation.

## 9. Learning Priorities

| Topic | Priority |
|---|---|
| Content types and fields | Essential |
| Paragraphs | Essential |
| Article templates | Essential |
| CKEditor and Media Library | Essential |
| Editorial workflows | Essential |
| Configuration management | High |
| Roles and permissions | High |
| Entity API | High |
| Custom module architecture | High |
| PHP syntax | Basic understanding |
| Database internals | Conceptual understanding |
| Twig templates | Low |
| Public website theming | Low |
| SEO | Low |

## 10. Prototype Success Criteria

Demonstrate the following end-to-end scenario:

1. Analyst logs into Drupal.
2. Analyst selects a research article template.
3. Drupal generates predefined document sections.
4. Analyst writes formatted content and inserts images and tables.
5. External APIs provide additional metadata.
6. AI generates suggested tags.
7. Analyst submits the article for approval.
8. Approver reviews and approves the article.
9. Drupal generates structured JSON.
10. A mock downstream NestJS service receives the document.

## 11. Developer Review

After completing the prototype, engage the Drupal development team to discuss:

- Suitability of the proposed content model
- Native versus custom functionality
- Existing contributed modules
- Template management
- Editorial usability
- Security and access control
- Revision management
- Performance and scalability
- Publishing reliability
- AWS deployment architecture
- Automated testing
- Long-term maintainability

The prototype is intended to facilitate architectural discussions, not dictate the final production implementation.

## 12. Open Questions and Notes

Points from the plan review to raise with the dev team:

- **Templates (Phase 4):** Drupal has no built-in feature for this, so it will likely need a small custom module that creates the sections when an article is made.
- **Workflow (Phase 5):** keep delivery states (Publishing / Delivery Failed / Retry) out of Content Moderation and track them separately, for example in an outbox.
- **Track changes and comments:** these are **paid** CKEditor 5 add-ons from CKSource. Check licensing early.
- **Content locking:** look at the contributed `content_lock` module.
- **AI tags (Phase 6):** look at the contributed AI module (`drupal/ai`) before writing custom code.
- **JSON (Phase 7):** core JSON:API mirrors Drupal's internal structure, so plan a custom serializer for the versioned contract. The Queue API fits the outbox and retries pattern.
