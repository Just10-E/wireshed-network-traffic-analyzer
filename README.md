# Wireshed &mdash; Network Traffic Analyzer

A client-side network traffic analyzer for packet capture exports. Drop in a
Wireshark "Export Packet Dissections" CSV (or any flow log with `src_ip` /
`dst_ip`-style columns) and get:

- Protocol mix, top talkers, and a packet/byte timeline
- A radial topology map of the busiest hosts and the flows between them
- Heuristic anomaly flags: possible port scans, high-volume sources, and
  uncommon protocols
- A built-in synthetic sample capture (with an embedded scan and a noisy
  host) so the tool is demoable with no upload required

Everything runs in the browser. No file is ever sent to a server.

## Stack

Vite + React + [Recharts](https://recharts.org) + [PapaParse](https://www.papaparse.com/).
No backend, no API routes &mdash; it's a static single-page app, which keeps
the Vercel deploy path as simple as possible.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Outputs a static site to `dist/`.

## Deploy to Vercel

1. Push this folder to a GitHub repo (or run `vercel` from inside it with the
   [Vercel CLI](https://vercel.com/docs/cli)).
2. In the Vercel dashboard, "Add New Project" and import the repo.
3. Vercel auto-detects the Vite framework preset:
   - **Build command:** `vite build`
   - **Output directory:** `dist`
   - **Install command:** `npm install`
4. Deploy. No environment variables or serverless functions are needed.

If you're deploying a subfolder of a monorepo, set that folder as the
project **Root Directory** in the Vercel project settings.

## Sample data

Wireshark: **File &rarr; Export Packet Dissections &rarr; As CSV&hellip;**
The default columns (`No.`, `Time`, `Source`, `Destination`, `Protocol`,
`Length`, `Info`) are detected automatically. Flow-log style CSVs with
headers like `src_ip`, `dst_ip`, `protocol`, `bytes` also work.
