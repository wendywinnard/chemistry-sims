# Chemistry Simulations: publishing on GitHub Pages

This folder is the whole website. It needs no build step.

## Folder layout
- index.html : the landing page (edit the footer: your name and email)
- sims/ : one folder per simulation, each holding an index.html
- .nojekyll : tells GitHub to publish the files exactly as they are

## Publish it
1. Create a free GitHub account and choose a short username (it becomes part of the web address).
2. Click New repository. Name it, for example, chemistry-sims. Choose Public (GitHub Pages is free for public repositories). Tick Add a README only if you want one.
3. In the repository click Add file, then Upload files. Drag in everything from this folder, including the sims folder and the .nojekyll file, then click Commit changes.
4. Go to Settings, then Pages. Under Build and deployment choose Deploy from a branch, select the main branch and the / (root) folder, and click Save.
5. Wait a minute or two. Your site appears at https://YOUR-USERNAME.github.io/chemistry-sims/ . Open it and test every simulation.

## Update a simulation
Open its folder in the repository, click the index.html file, choose Edit or Upload a new file, then commit. The site refreshes in a minute or two.

## Add a simulation
1. Add a new folder under sims/, for example sims/new-topic/, with the file saved as index.html.
2. Copy one of the cards in the root index.html, change the title, description, topic and link (href="sims/new-topic/").

## Later: your own domain
Buy a domain from any registrar, add a CNAME record at the registrar pointing a www address to YOUR-USERNAME.github.io, then enter the domain under Settings, Pages, Custom domain. Tick Enforce HTTPS once it is available.

## Test before sharing
Check each simulation in Chrome and Edge, on a tablet, and on a school computer if you can.
