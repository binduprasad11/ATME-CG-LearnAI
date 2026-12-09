ATME CG LearnAI deployment
1. Extract ZIP. Push all files to a GitHub repository (do not upload only index.html).
2. In existing Netlify site, connect repository under project configuration / build and deploy. Build command: npm install; publish directory: . ; functions: netlify/functions.
3. Set FACULTY_PASSWORD to a strong secret in Netlify environment variables, available to Functions. Never put it in HTML. Redeploy.
4. Open site, submit a test quiz on two devices, then download faculty Excel. Netlify Blobs stores attempts centrally. No student authentication is included; USN is self-reported. Use for low-stakes practice, not official grades.
5. Actual previous-year papers are not included; add verified PDFs later. Animation studio is rendered interactive canvas, not photorealistic video. Original Module 4 file retained. New modules have introductory topic summaries and limited question banks, not exhaustive teaching content.

V2: Laboratory includes 40 illustrative C++ examples (not compiled here); external paper discovery links added, not verified original PDFs. Existing interactive animation studio retained. No new photorealistic videos or 500-question bank.
