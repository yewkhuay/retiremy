# RetireMY V1.0
Independent static EPF retirement planner. No dependencies, backend or analytics. Example defaults are intentionally generic; enter your own values privately.

## GitHub Pages
1. Create a new public repository named `retiremy` (do not use the running app repository).
2. Extract the ZIP and upload the contents of the RetireMY folder to the repository root, including all PNG files. Commit to main.
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. Open the URL shown by GitHub Pages once deployment succeeds. HTTPS is required for offline installation.
5. iPhone: Safari > Share > Add to Home Screen. Android: browser menu > Install app or Add to Home Screen, if offered.
6. Open once online, then test airplane mode, relaunch and saved values. Offline availability depends on browser storage retention. Clear website data to erase saved values. CSV exports contain financial information; share carefully.

Local preview: `python -m http.server 8000`, open http://localhost:8000. For quick online-free desktop preview, index.html also works directly, but service worker and storage behavior may differ.

Tests: `node test.js`. Update CACHE version in sw.js whenever deploying changed assets. Browser/device installation has not been verified. No claim of official EPF affiliation. Fixed nominal principal preservation assumes constant return; inflation erodes real value. The 100-year simulation horizon is not a guarantee of perpetual income.
