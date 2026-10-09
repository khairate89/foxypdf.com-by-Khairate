# 🦊 FoxyPDF 2.0 by Khairate

**A modern, multilingual PDF toolbox built to make everyday document work simpler.**

FoxyPDF is a web-based collection of PDF tools designed around a straightforward idea: working with documents should be fast, accessible, and easy to understand. The project brings common PDF tasks into one clean interface, with an emphasis on practical workflows rather than complicated menus.

**Website:** [foxypdf.com](https://foxypdf.com)  
**Status:** Deployed and Live

## Project goals

- **Useful PDF tools in one place:** Organize, edit, annotate, convert, and prepare documents.
- **Workspace-first UX:** Put uploads, document previews, and actions ahead of lengthy explanatory content.
- **Responsive and accessible:** Support desktop and mobile workflows with clear controls.
- **Multilingual by design:** Localized routes, content, and interface patterns, including right-to-left support.
- **Performance-conscious:** Lightweight public pages and lazy-loaded document processing components.
- **Privacy-conscious:** Process files in the browser where feasible; use isolated, temporary server processing where necessary.

## PDF capabilities

| Category | Examples |
| --- | --- |
| Page organization | Merge, split, extract, reorder, rotate, duplicate, and delete PDF pages |
| Editing and annotation | Add text, images, shapes, drawings, annotations, and visual signatures |
| Document preparation | Crop, watermark, and adjust page layouts |
| Image and text workflows | Convert supported images to PDF; export pages or extract text |
| Advanced server processing | Office-to-PDF and PDF-to-Office conversion, compression, OCR, repair, and web optimization |

**Release status:** Browser-based tools form the initial release scope. Advanced server-side tools are implemented as adapters but remain unpublished while native Linux integration, security, and output validation are completed. A visual signature is not a cryptographic digital signature; cropping is not secure redaction.

## Technology stack

### Frontend and application

| Technology | Role |
| --- | --- |
| **Next.js (App Router)** | Web application framework, routing, server-rendered public pages, and metadata |
| **React** | Interactive PDF workspaces and reusable UI components |
| **TypeScript** | Typed application logic and shared interfaces |
| **PDF.js** | PDF rendering, previews, and page navigation in the browser |
| **Browser-side PDF utilities** | Local document operations where technically feasible |
| **Centralized tool registry** | Shared definitions for tools, publication status, navigation, and localization |
| **Lazy loading** | Defers heavyweight PDF features until users need them |

### Backend, conversion, and jobs

| Technology | Role |
| --- | --- |
| **Node.js / TypeScript services** | Application-side processing orchestration and job lifecycle |
| **Redis** | Background job queues and coordination between application and workers |
| **Dedicated conversion workers** | Run resource-intensive document tasks separately from the web interface |
| **LibreOffice** | Office document import/export and supported PDF conversions |
| **Python document tooling** | Specialized PDF processing and document reconstruction workflows |
| **qpdf and PyMuPDF** | PDF structure, validation, manipulation, rendering, and related processing tasks |
| **OCR tooling** | Text recognition for scanned or image-based documents |
| **S3-compatible object storage** | Private temporary file handling for operations requiring server uploads |
| **MinIO** | S3-compatible storage implementation used in development/private staging |

### Infrastructure and delivery

| Technology | Role |
| --- | --- |
| **Docker** | Isolated, reproducible application and worker containers |
| **Docker Compose** | Coordinates the web app, Redis, storage, workers, and supporting services |
| **Ubuntu Linux** | Server operating system and native document-processing runtime |
| **Cloudflare** | DNS, HTTPS edge delivery, caching controls, and web security |
| **SSH** | Secure administrative and deployment access |
| **AppArmor, seccomp, and Bubblewrap** | Defense-in-depth controls for untrusted document processing in the Linux environment |

These technologies have different verification states: the infrastructure and deployment configuration exist, but successful end-to-end production operation and every native converter are **not yet claimed**.

## Architecture overview

FoxyPDF separates fast, interactive browser workflows from operations that require native software or substantial computing resources.

**Browser-first workflow**  
For supported tools, a user opens the workspace, processes the document locally in the browser, and downloads the result. Heavy PDF libraries load on demand rather than on every page visit.

**Server-processing workflow**  
For operations such as Office conversion or OCR, the application accepts a temporary upload, creates a background job, and delegates processing to a dedicated worker. Redis coordinates jobs, and private S3-compatible storage holds temporary inputs and outputs. The application provides job status and controlled result retrieval.

**Container orchestration**  
Docker Compose defines separate services for the web application, Redis, object storage, conversion workers, and maintenance tasks. Internal services are intended to communicate over private container networks rather than exposing Redis or storage administration endpoints publicly.

**Resource management**  
Processing workers use concurrency limits, execution deadlines, file-size controls, and cleanup policies. Private staging initially limits heavy processing to one concurrent job to fit a small VPS. Real capacity and performance must be measured before production release.

## Security and privacy design

- **Local processing where possible:** Browser-based tools can operate without sending the document to the server.
- **Explicit server-side handling:** Converters, OCR, and other native operations may require temporary uploads.
- **Private storage:** Uploaded documents and results are intended to remain in non-public object storage, with controlled access and expiration.
- **Worker isolation:** Linux processing is designed around non-root containers, dropped capabilities, no-new-privileges, AppArmor, seccomp, and Bubblewrap isolation.
- **Bounded workloads:** Job concurrency, timeouts, temporary disk usage, and cleanup are part of the processing design.
- **Edge protections:** Cloudflare provides TLS termination and configurable security and caching rules; application-level protections remain necessary.
- **No blanket privacy claims:** Processing location and security properties depend on the selected tool.

Security mechanisms and automated tests are part of the design; final guarantees depend on successful deployment and runtime validation.

## Languages and internationalization

FoxyPDF is designed for **10 languages**:

English · German · Portuguese · Japanese · Italian · Spanish · Hebrew · French · Thai · Russian

English and German are the initial published locales. Other translations remain under review. The architecture accounts for localized navigation, metadata, canonical and `hreflang` relationships, and Hebrew right-to-left layouts.

## SEO, accessibility, and performance

The application is designed with server-rendered public content, semantic metadata, localized routes, canonical URLs, sitemaps, and clear separation between published and review-only pages. PDF processing components are loaded only when needed, and tool workspaces prioritize the user's task.

Private staging deliberately blocks indexing. Public search performance, real-user Core Web Vitals, and indexing results can only be assessed after an approved production deployment.

## Testing and release approach

The project uses TypeScript checks, linting, unit tests, browser workflow tests, and Linux integration tests. Native processing validation covers document output quality, corrupted or hostile inputs, cancellation, deadlines, temporary file cleanup, and private storage behavior.

**Current status:** Source and staging configuration have been prepared for a Linux/Docker deployment. Advanced conversion tools remain unpublished until their real container execution, outputs, and security controls pass validation. This README describes the project architecture and intended behavior, not a claim that every component is already production-ready.

## Vision

**Powerful PDF tools should feel simple.** FoxyPDF 2.0 aims to make document work approachable while maintaining a technically sound foundation for performance, privacy, and dependable processing.

---

**FoxyPDF 2.0** · [foxypdf.com](https://foxypdf.com)
