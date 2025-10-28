Wang Dali — Static demo site

This folder contains a small static website demo for Wang Dali. It's meant to be opened locally or served with a minimal static server.

Files

- index.html — landing page
- who.html — "Who I Am" page
- projects.html — projects gallery
- contact.html — contact and demo form
- css/style.css — styles
- assets/*.svg — simple placeholder images

Run (recommended: local static server)

Using Python 3 (in PowerShell):

```powershell
# from project root (d:\web-project\my-project)
cd .\site;
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Or simply open `index.html` in your browser (some features like relative fetches or forms are demo-only).