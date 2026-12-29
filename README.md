# FedMed AI

A React and TypeScript prototype for exploring how hospitals might review lung scans and compare training rounds in a federated learning system.

> **Educational simulation.** All scan findings, model scores, hospital activity and privacy metrics come from demo data. Use fictional inputs only. The app cannot diagnose patients or verify that a privacy control works.

## Start the demo

Install Node.js and npm, then run the following commands.

```bash
git clone https://github.com/muhil-amuthan/FedMed-AI.git
cd FedMed-AI
npm ci
npm run dev
```

Open http://localhost:5173/ and use the demo login. To check the production build, stop the development server and run `npm run build` followed by `npm run preview`.

## Walk through a case

| Step | Page | What to look for |
| --- | --- | --- |
| 1 | [Dashboard](src/pages/Dashboard.tsx) | Compare the recent scan list with the summary charts. |
| 2 | [Scan analysis](src/pages/ScanAnalysis.tsx) | Follow a simulated scan through the progress display and inspect the example findings. |
| 3 | [Reports](src/pages/Reports.tsx) | Review the example report and its relationship to the displayed findings. |
| 4 | [Federated learning](src/pages/FederatedLearning.tsx) | Compare participating nodes, training rounds and aggregation status. |
| 5 | [Performance](src/pages/Performance.tsx) and [privacy](src/pages/Privacy.tsx) | Explore the illustrative model comparisons and privacy settings. |

## Where the data comes from

[App.tsx](src/App.tsx) defines the routes and dashboard layout. The views use [reusable components](src/components/) for scan images, hospital cards, training charts and the assistant. Tailwind CSS styles the interface and Recharts draws the charts.

The [service layer](src/services/api.ts) returns [mock data](src/services/mockData.ts) after short delays. A FastAPI backend, a trained diagnostic model and a distributed training service would require separate implementations. The login is part of the demonstration.

## Development

To change a sample case, start in `src/services/mockData.ts` and check the [TypeScript definitions](src/types/index.ts). For a future API integration, keep the page components independent of the transport by connecting the methods in `src/services/api.ts` to the backend.

[Portfolio](https://muhil-dev.vercel.app/)
