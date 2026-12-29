# Pipeline Signals — Sales ML Capstone

A static, responsive project showcase for the sales deal win/loss and revenue forecasting capstone. It uses plain HTML and CSS: no database, backend, build step, or runtime dependencies.

## Run locally

Open `index.html` in a browser.

## Publish with GitHub and Vercel

1. Create an empty GitHub repository.
2. From this folder, initialize Git and push only the site files:

   ```powershell
   git init
   git add index.html styles.css README.md .gitignore
   git commit -m "Add sales ML project showcase"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

3. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy with the **Other** preset. Leave the root directory as `.` and the build and output directory fields empty.
4. Vercel will publish the site and redeploy on future pushes to the connected branch.

The `.gitignore` keeps the source dataset, notebook, brief, and notebook-generation script out of the repository. The website contains only the project summary and aggregate metrics shown here.
