# Accounting Export Module ("ledger" as used) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship an out-of-tree module that emits the flat monthly accountant export (transactions.csv + PDFs) from native 3.x documents.

**Architecture:** Read-only module over existing models; zero core schema changes. One row per document (invoices, credit notes, bills, supplier credits) with the Dolibarr column set; PDFs bundled by unique_hash like Dolibarr's Facture folders.

**Tech Stack:** PHP 8.4, Laravel 13, nwidart module host (`invoiceshelf/modules` SDK), Pest 4, Spatie MediaLibrary (PDF attachments).

**Spec:** Monthly accountant export: flat `transactions.csv` + PDF bundle (Dolibarr-shaped) built read-only from native invoices, credit notes, bills, and supplier credits. Double-entry GL and FEC output are separate later modules.

## Global Constraints

- Out-of-tree module only: no migrations or model changes in core `app/Domains/*`.
- One row per document: customer invoices, credit notes (negative), bills, supplier credits — no payment/allocation rows.
- Credit notes: `invoices.type = 'CREDIT_NOTE'`, totals stored negative (`app/Support/CreditNoteAmounts.php` sign convention); derive Sens from type/sign, no sens column on the model.
- Money columns are integer minor units with `base_*` twins; export document currency, never re-convert.
- Timbre fiscal: tax types are percent-only in 3.x — represent via custom field or documented export-side constant, never a core tax change.
- Code: custom field on customer/supplier (`customers.prefix` is partial fit only).
**Non-goals:** E-invoicing compliance (plan B), Dolibarr data migration mapping (plan C), double-entry GL / FEC output — each a separate later module.
- Module install path is the marketplace API (`POST /api/v1/modules/install`); `php artisan module:install` door is broken — do not depend on it.

## Review Focus

- Draft invoices must never appear in the export; only sent+ states post — test with a draft in the fixture period.
- Credit-note row is the exact negation layout of its invoice row with Sens flipped — test sign on totals and Sens derivation.
- Documents with 2–3 distinct tax types split Taxes/TVA vs Taxes 2/3 deterministically (rate-ordered) — test a 2-rate and a 3-rate document.
- Missing Code / Timbre custom fields degrade to empty cell + documented constant, never a crash — test documents without those fields set.
- Foreign-currency documents export document-currency amounts with base_* available as extra columns only — test one EUR-company / USD-document pair for no silent conversion.

---

### Task 1: Module skeleton + empty-period export

**Files:**
- Create: `Modules/AccountingExport/module.json` (slug, version, compat pin)
- Create: `Modules/AccountingExport/routes/api.php` (company-scoped export routes)
- Create: `Modules/AccountingExport/src/AccountingExportServiceProvider.php`
- Test: `Modules/AccountingExport/tests/ExportSmokeTest.php`

**Interfaces:**
- Consumes: `App\Platform\Modules\Contracts\ModuleSettingsStore` (settings get/set), company `<id>` header scoping (missing header 403s — always send it)
- Produces: `GET /api/v1/accounting-export/transactions?from=YYYY-MM-DD&to=YYYY-MM-DD` → `text/csv` (header row only when period empty)

- [ ] **Step 1: Write the failing test**

```php
it('returns only the header row for an empty period', function () {
    $response = $this->getJson('/api/v1/accounting-export/transactions?from=2026-09-01&to=2026-09-30', ['company' => $this->company->id]);
    $response->assertOk();
    expect($response->headers->get('Content-Type'))->toContain('text/csv');
    expect(substr_count($response->streamedContent(), "\n"))->toBe(1);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test Modules/AccountingExport/tests/ExportSmokeTest.php`
Expected: FAIL with "route not defined" / 404

- [ ] **Step 3: Implement module manifest, service provider, and CSV route in `Modules/AccountingExport/`**

Register via the SDK host (migrations auto-run by the installer); scope every query by `company_id` from the header.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test Modules/AccountingExport/tests/ExportSmokeTest.php`
Expected: PASS
- [ ] **Step 5: Commit**

```bash
git add Modules/AccountingExport
git commit -m "feat(accounting-export): module skeleton with empty-period CSV"
```

### Task 2: Document row builders (invoices, credit notes, bills, supplier credits)

**Files:**
- Create: `Modules/AccountingExport/src/RowBuilders/InvoiceRowBuilder.php`
- Create: `Modules/AccountingExport/src/RowBuilders/BillRowBuilder.php`
- Create: `Modules/AccountingExport/src/RowBuilders/SupplierCreditRowBuilder.php`
- Create: `Modules/AccountingExport/src/AccountingExportQuery.php`
- Test: `Modules/AccountingExport/tests/RowBuilderTest.php`

**Interfaces:**
- Consumes: `App\Domains\Sales\Models\Invoice` (type, dates, number, sub_total/total/tax, due_amount/paid_status, customer + customer_snapshot, unique_hash), `App\Domains\Purchases\Models\Bill` (same shape + supplier_snapshot), `App\Domains\Purchases\Models\SupplierCredit`
- Produces: `AccountingExportQuery::rows(int $companyId, Carbon $from, Carbon $to): Collection<array>` — one assoc array per document keyed to the 15 Dolibarr columns (Type, Date, Date échéance, Réf., Total HT/TTC/TVA, Taxes 2/3, Timbre fiscal, Payé, Document, Tiers, Code, Pays, Numéro de TVA, Sens)

- [ ] **Step 1: Write the failing test**

```php
it('builds one row per document with credit notes negative', function () {
    // Fixture: 1 invoice (HT 10000, TVA 2000), 1 credit note on it, 1 bill, 1 supplier credit, all Sept 2026.
    // Plus 1 draft invoice and 1 USD-document on the EUR company: draft excluded, amounts in document currency.
    $rows = app(AccountingExportQuery::class)->rows($this->company->id, Carbon::parse('2026-09-01'), Carbon::parse('2026-09-30'));
    expect($rows)->toHaveCount(4);
    expect($rows->firstWhere('Réf.', 'INV-DRAFT'))->toBeNull();
    expect($rows->firstWhere('Réf.', 'INV-0001')['Total TTC'])->toBe(12000);
    expect($rows->firstWhere('Type', 'credit_note')['Total TTC'])->toBeLessThan(0);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test Modules/AccountingExport/tests/RowBuilderTest.php`
Expected: FAIL with "class not found"

- [ ] **Step 3: Implement `AccountingExportQuery::rows()` and the three builders in `Modules/AccountingExport/src/`**

Rules: exclude `status = draft`; prefer `*_snapshot` name/VAT/address at record time, fall back to live relation; `Payé` from `paid_status`/`due_amount == 0`; `Sens` from document direction + sign; per-line taxes ordered by rate into TVA/Taxes 2/Taxes 3; amounts in document currency minor units.

- [ ] **Step 4: Run test to verify it passes**

Run: `php artisan test Modules/AccountingExport/tests/RowBuilderTest.php`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add Modules/AccountingExport/src Modules/AccountingExport/tests/RowBuilderTest.php
git commit -m "feat(accounting-export): document row builders for invoice/bill/credit"
```

### Task 3: Code + Timbre fiscal custom-field wiring

**Files:**
- Create: `Modules/AccountingExport/src/CustomFieldResolver.php`
- Modify: `Modules/AccountingExport/tests/RowBuilderTest.php` (add missing-field cases)
- Test: same file, two new cases

**Interfaces:**
- Consumes: `App\Domains\Metadata\Concerns\HasCustomFields::fields()` (slugs `export_code`, `timbre_fiscal`), `ModuleSettingsStore::get('accounting-export.timbre_default')`
- Produces: `CustomFieldResolver::codeFor(Model $owner): string`, `CustomFieldResolver::timbreFor(Model $doc): int`

- [ ] **Step 1: Write the failing tests**

```php
it('leaves Code empty and Timbre at the configured default when fields are missing', function () {
    expect(app(CustomFieldResolver::class)->codeFor($this->customerWithoutCode))->toBe('');
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `php artisan test Modules/AccountingExport/tests/RowBuilderTest.php`
Expected: FAIL with "class not found"

- [ ] **Step 3: Implement `CustomFieldResolver` in `Modules/AccountingExport/src/CustomFieldResolver.php`**

Read answers by slug via the `fields()` morph relation; missing Code → `''`; missing Timbre → settings default (documented constant), never null.

- [ ] **Step 4: Run tests to verify they pass**

Run: `php artisan test Modules/AccountingExport/tests/RowBuilderTest.php`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add Modules/AccountingExport/src/CustomFieldResolver.php Modules/AccountingExport/tests/RowBuilderTest.php
git commit -m "feat(accounting-export): Code and Timbre fiscal custom-field resolution"
```

### Task 4: CSV emission + PDF bundle (Dolibarr folder shape)

**Files:**
- Create: `Modules/AccountingExport/src/TransactionsCsvWriter.php`
- Create: `Modules/AccountingExport/src/AccountingExportBundle.php`
- Test: `Modules/AccountingExport/tests/BundleTest.php`

**Interfaces:**
- Consumes: `AccountingExportQuery::rows()` from Task 2, Spatie MediaLibrary PDF attachments + `Invoice::unique_hash` PDF URLs
- Produces: `GET /api/v1/accounting-export/bundle?from&to` → zip with `transactions.csv` + `Facture/*.pdf` + `Facture_fournisseur/*.pdf`; `TransactionsCsvWriter::write(Collection $rows): string`

- [ ] **Step 1: Write the failing test**

```php
it('bundles the CSV with PDFs under Dolibarr folder names', function () {
    $response = $this->get('/api/v1/accounting-export/bundle?from=2026-09-01&to=2026-09-30', ['company' => $this->company->id]);
    $response->assertOk();
    $zip = new ZipArchive; $zip->open($this->tempZip($response->streamedContent()));
    expect($zip->locateName('transactions.csv'))->not->toBeFalse();
    expect($zip->locateName('Facture/INV-0001.pdf'))->not->toBeFalse();
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php artisan test Modules/AccountingExport/tests/BundleTest.php`
Expected: FAIL with 404

- [ ] **Step 3: Implement `TransactionsCsvWriter::write()` and `AccountingExportBundle` in `Modules/AccountingExport/src/`**

Exact 15-column header order from the September package; `;`- vs `,`-separator matches the real file; PDF filenames `<Réf>-<unique_hash>.pdf`; stream the zip, never build it fully in memory.

- [ ] **Step 4: Run tests to verify they pass**

Run: `php artisan test Modules/AccountingExport/tests/BundleTest.php Modules/AccountingExport/tests/RowBuilderTest.php`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add Modules/AccountingExport/src Modules/AccountingExport/tests/BundleTest.php
git commit -m "feat(accounting-export): CSV emission and Dolibarr-shaped PDF bundle"
```

### Task 5: Accountant acceptance run (one real month, then upstream pitch)

**Files:**
- Create: `Modules/AccountingExport/docs/accountant-reconciliation.md`
- Create: `Modules/AccountingExport/docs/upstream-pitch.md`
- Test: manual acceptance only (no new automated test)

**Interfaces:**
- Consumes: real September package (`comptabilite-septembre/3_Septembre2026/transactions.csv`) + module bundle output for the same period
- Produces: reconciliation doc (column-wise diff procedure, sign-off line) + upstream pitch ("accountant export for Dolibarr migrants")

- [ ] **Step 1: Write the reconciliation checklist**

Column-wise byte comparison procedure: header order, separator, per-column verdict table (13 native/derived, Timbre + Code via Task 3), draft-exclusion proof, credit-note sign proof.

- [ ] **Step 2: Run the comparison on the real month**

Run: `diff <(csvclean real.csv) <(csvclean module.csv)` per the doc; attach the accountant's sign-off.
Expected: zero unexplained column diffs

- [ ] **Step 3: Draft the upstream pitch in `Modules/AccountingExport/docs/upstream-pitch.md`**

"Accountant export for Dolibarr migrants — low controversy, no schema changes"; FEC explicitly a separate later module.

- [ ] **Step 4: Commit docs**

```bash
git add Modules/AccountingExport/docs
git commit -m "docs(accounting-export): accountant reconciliation and upstream pitch"
```
