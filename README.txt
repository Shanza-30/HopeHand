HopeHands - Static Frontend for Netlify/Vercel

Deploy:
1. Extract this ZIP.
2. Open Netlify and choose Add new site > Deploy manually.
3. Drag the extracted folder (the folder containing index.html) into the deploy area.
   For Vercel, import the extracted folder/repository as a static site.
4. No build command is required. Publish directory is: .

Important:
The uploaded project is a PHP + MySQL application. Netlify and Vercel static hosting
do not execute ordinary PHP files. This ZIP contains a static frontend landing page only.
Login, donation submission, admin pages, database-driven campaigns/events, and other PHP
features will not work from this static deployment. Deploy the original PHP application
with Docker on AWS EC2 for the working backend, then connect frontend links/forms to
that backend URL.
