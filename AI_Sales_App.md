# AI-Powered Daily Sales & Sourcing Workflow

This document outlines an end-to-end application to ingest daily sales data from PDF/images, turn it into purchase orders (POs) with fixed pricing, capture vendor availability, generate invoices, dispatch delivery partners with simple route mapping, and reconcile retailer bills when items are unavailable.

## High-Level Flow
1. **Ingest sales evidence** (PDF/image uploads) and extract structured line items.
2. **Normalize with fixed price list** to create POs for each vendor.
3. **Vendor portal** link allows item availability selection and invoice generation.
4. **Dispatch delivery** by assigning riders and generating a nearest-first route map for retailers.
5. **Reconcile mismatches** by revising retailer bills and issuing revised downloadable invoices.

## Core Components
- **Document ingestion service**: Accepts PDF/image uploads, orchestrates OCR (e.g., Tesseract, Textract, or Vision API), and passes text to an LLM-based parser fine-tuned or prompted on your receipt templates.
- **Line-item extractor**: Uses JSON schemas to capture `retailer`, `sku`, `quantity`, `unit`, `date`, `source_doc_id`, plus confidence scores and bounding boxes for auditability.
- **Pricing service**: Stores the fixed price list with effective dates, bulk tiers, and currency; exposes pricing lookups to lock PO prices. Supports uploads (CSV/XLSX) with validation and staging before activation.
- **PO generator**: Groups sales line items by vendor, applies fixed pricing, and creates a PO with status transitions (`draft -> sent -> acknowledged`).
- **Vendor portal**: Tokenized/expiring link for each PO where vendors tick available SKUs/quantities, optionally propose ETA or alternates. Generates a signed PDF invoice from their selections.
- **Dispatch module**: Lets admins assign a rider/delivery partner to an invoice. Builds a simple nearest-neighbor route (greedy from starting hub to closest retailer next). Exports route map (GeoJSON/Google Maps URL) and stop list.
- **Reconciliation engine**: Diffs original sales order vs. vendor-confirmed invoice, flags shortages, and regenerates a revised retailer bill with updated totals/credits for download and email.

## Data Model (illustrative)
- `Retailer(id, name, address, geo_lat, geo_lng, contact)`
- `Vendor(id, name, contact_email)`
- `PriceList(id, version, effective_from, effective_to)`
- `PriceListItem(price_list_id, sku, fixed_price, uom)`
- `SalesDoc(id, upload_url, type[pdf|image], extracted_json, status, created_at)`
- `SalesLineItem(sales_doc_id, retailer_id, sku, quantity, unit, price_locked_from_price_list_id)`
- `PurchaseOrder(id, vendor_id, status, pdf_url, expires_at)`
- `PurchaseOrderLineItem(po_id, sales_line_item_id, sku, quantity, fixed_price)`
- `Invoice(id, po_id, vendor_confirmed_at, pdf_url, rider_id nullable)`
- `InvoiceLineItem(invoice_id, po_line_item_id, sku, quantity_fulfilled, fixed_price)`
- `RouteStop(id, invoice_id, retailer_id, sequence, eta, distance_km)`
- `RevisedBill(id, retailer_id, original_invoice_id, pdf_url, reason)`

## API Sketch
- `POST /uploads` – receive PDF/image; return `sales_doc_id`.
- `POST /sales/{id}/extract` – trigger OCR+LLM parsing; store extracted JSON.
- `POST /price-lists` – upload CSV/XLSX; validate and activate fixed prices.
- `POST /purchase-orders/generate` – create POs from sales docs using current fixed prices.
- `POST /purchase-orders/{id}/send` – email vendor link with signed token.
- `POST /vendor/availability` – vendor posts available items; returns invoice preview.
- `POST /invoices/{id}/finalize` – lock invoice PDF and totals.
- `POST /dispatch/{invoice_id}` – assign rider and generate route map (nearest-first).
- `POST /reconcile/{invoice_id}` – compute deltas vs. original sales; emit revised retailer bills.

## Route Map Logic (greedy nearest-first)
1. Start at warehouse/hub coordinates.
2. While retailers remain, pick the closest next stop by haversine distance.
3. Record sequence, cumulative distance, and ETA based on configurable average speed/service time.
4. Export:
   - **GeoJSON** for custom map rendering, or
   - **Google Maps Directions URL** concatenating waypoints.

## Invoice & PO PDFs
- Use a template engine (e.g., React PDF, WeasyPrint, or wkhtmltopdf) with:
  - Line items and totals at fixed price
  - Vendor selections and shortages
  - QR code/link back to portal for status checks
  - Signatures and timestamps

## Fixed Price Management
- Versioned price lists with activation windows; only the active version is used for PO creation.
- Upload flow: `draft -> validated -> active`; include delta report to highlight SKU changes.
- Prevent PO creation if a required SKU is missing a fixed price.

## Mismatch Handling & Bill Revision
- Compute variance: `ordered_qty - fulfilled_qty` per SKU.
- Present shortages to admin; allow acceptance or substitution.
- Generate **Revised Bill** PDF per retailer showing:
  - Original total vs. new total
  - Line-level quantity/price deltas
  - Credit/adjustment note IDs
- Maintain an audit trail linking revised bills to the source invoice and sales docs.

## Security & Access Control
- Signed, expiring vendor links; OTP/email verification for final submission.
- Role-based access (admin, vendor, rider) with least privilege.
- Encrypt uploads at rest; virus-scan PDFs/images; PII minimization.

## Operational Notes
- **Observability**: Capture parsing confidence, exception rates, and manual review queue size.
- **Fallbacks**: Manual edit UI for low-confidence extractions; human-in-the-loop before PO send.
- **Scalability**: Decouple OCR/LLM via jobs; pre-generate thumbnails for quick review.
- **Data residency**: Keep OCR/LLM processing region-bound if required.

## Tech Stack Suggestions
- **Backend**: Python/FastAPI or Node/NestJS; PostgreSQL + PostGIS for geospatial.
- **AI**: OCR (Tesseract, Amazon Textract, or Azure Vision) + LLM extraction with structured output guardrails.
- **Frontend**: React + component library; vendor/rider portals as shared SPA with role gating.
- **Infra**: Object storage for uploads/PDFs; worker queue (Celery/BullMQ); map/routing via Google Maps or open-source (`osmnx`, `openrouteservice`).

This blueprint can be incrementally implemented: start with ingestion + fixed pricing + PO creation, then add vendor portal/invoicing, dispatch routing, and reconciliation workflows.
