# Chocolate-Vision

**AI Chocolation + Case Notes** · First Place, WSU AI Club Chocolathon Build Track  
September 14–19, 2026 · Team Dulce de Leche · Cocoa Dolce challenge

Our team built an AI-assisted chocolate recognition and box-tracking application with a production analytics dashboard. The tablet app supports manual selection and camera-assisted identification; Case Notes reads recorded boxes to show flavor demand, recurring combinations, and capture information.

## How it works

- An offline-capable tablet application uses React, TypeScript, and Vite for the box workflow.
- On-device recognition combines MobileNetV2 embeddings with color and texture features. ONNX Runtime Web runs inference in the browser.
- An API connects recorded box data to the Case Notes dashboard for production analysis. Live synchronization depends on connectivity.

## Reported evaluation

| Measure | Context |
| --- | --- |
| 99.2% top-1 | Initial competition evaluation on the earlier cross-session holdout. |
| 93.5% top-1 | Expanded seven-session evaluation under more varied conditions. |
| 27 flavors | Competition flavor set; the project documentation also describes two additional flavors and an empty class in the expanded dataset. |
| 1,920 labeled image crops | Dataset reported in the recognition project documentation. |

These are team project results, not claims of individual contribution. See the [recognition README](https://github.com/Zookerman3/AI_Chocolation#readme) and [camera handoff](https://github.com/Zookerman3/AI_Chocolation/blob/main/docs/camera-assist-handoff.md) for methodology and limitations.

## Screenshots

![AI Chocolation tablet box workflow](assets/recognition-app.png)

![Case Notes production analytics dashboard](assets/analytics-dashboard.png)

## Project links

- [Recognition source](https://github.com/Zookerman3/AI_Chocolation) · [Live recognition application](https://ai-chocolation.vercel.app/)
- [Case Notes source](https://github.com/Zookerman3/Chocolate_Dashboard) · [Live analytics dashboard](https://case-notes-delta.vercel.app/)

