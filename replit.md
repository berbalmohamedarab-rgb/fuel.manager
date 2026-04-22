# Project Overview

A frontend-only React + TypeScript + Vite application originally built with Lovable. It is a truck fleet management tool with pages for trucks, daily logs, refuels, and reports.

## Tech Stack

- **Framework**: React 18 with TypeScript
- **Build tool**: Vite 5 (port 5000)
- **Styling**: Tailwind CSS + shadcn/ui (Radix UI components)
- **State management**: Zustand (via `src/lib/store.ts`)
- **Routing**: React Router v6
- **Forms**: React Hook Form + Zod
- **Charts**: Recharts
- **Export**: xlsx-js-style (Excel export)
- **Screenshot**: html2canvas (for report image generation)
- **Data fetching**: TanStack React Query

## Project Structure

```
src/
  pages/          # Route-level page components
  components/     # Shared UI components (AppLayout, NavLink, shadcn ui/)
  hooks/          # Custom React hooks
  lib/            # Utilities, types, store, calculations, Excel export
  App.tsx         # Router setup
  main.tsx        # Entry point
```

## Development

- Run: `npm run dev` (starts Vite dev server on port 5000)
- Build: `npm run build`

## Key Features

### Feature 1: Truck Category Management
- **Categories**: Each truck now has a category selected from 4 fixed options:
  - Benne à Grappin
  - Benne la ligne
  - Engins Liebherr
  - Presse
- **Truck Creation**: Required category field in "Add New Truck" form
- **Display**: Categories shown in the Trucks table and used throughout the app
- **Data Persistence**: Categories stored and updated with truck data

### Feature 2: Monthly Fuel Usage by Category
A new **"Consommation Mensuelle"** page (accessible from main navigation) that:
- **Month selector**: Choose any month using date picker
- **Table layout**: 
  - First column: Date (DD/MM/YYYY)
  - Next columns: One per category (Benne à Grappin, Benne la ligne, Engins Liebherr, Presse)
- **Data aggregation**: For each day of the selected month:
  - Groups all fuel entries by truck category
  - Shows total liters per category per day
  - Shows "0" for categories with no fuel
- **Monthly totals**: Bottom row shows sum of each category for entire month
- **Styling**: Matches Daily Journal style (blue header, alternating white/yellow rows)
- **Data source**: Uses existing fuel entries from Daily Journal and Refuels
- **Edge cases**: Works with empty months, displays 1-31 days regardless of actual data

### Feature 3: Report Sending (Table Screenshot)
In the **Journal Quotidien** (Daily Logs) page, the "Envoyer Rapport" button captures the table:
- **Table-only capture**: Generates PNG image of ONLY the filtered table rows (no headers, navbars, or UI elements)
- **Date-filtered**: Shows only rows matching the selected date (multi-row or empty)
- **Styled to match app**: Blue header (#004C97), alternating row colors (white / yellow #FFF8E1), same fonts and spacing
- **Excludes Actions column**: The generated image shows Date, Camion, Carburant (L), Montant (DZD), Compteur Début, Compteur Fin, Kilométrage, Tonnage, Trajets
- **Automatic filename**: `report_<YYYY-MM-DD>.png`
- **High quality**: 2x scale, minimum 1080px width, 10px margin, white background
- **Send via WhatsApp**: Downloads image + opens WhatsApp with caption "Daily report for <YYYY-MM-DD> (image attached)"
- **Send via Email**: Downloads image + opens email with caption in subject/body
- **Edge case handling**: If no data exists for selected date, still generates table with header and empty message
- **Loading states**: Buttons show "Capture..." during processing

## Replit Configuration

- Vite is configured to bind to `0.0.0.0:5000` with `allowedHosts: true` for the Replit proxy.
- The `lovable-tagger` Lovable-specific dev dependency has been removed.
