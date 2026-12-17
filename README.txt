VirtualFit Auto 360 Viewer - Vercel deploy

Option 1 (CLI):
  npm i -g vercel
  cd vercel-deploy
  vercel --prod

Option 2 (GitHub):
  Push this folder to a GitHub repo, then Vercel > Add New > Project > Import.
  Framework Preset: Other. Build command: (empty). Output directory: (empty / ".").

index.html is fully self-contained (3D engine + model inside). No build step, no CDN.
