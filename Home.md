<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Research-Papers-Finder — Wiki</h1>
<p>A web app for searching academic papers and generating AI-powered research gap analyses, with multi-language translation support.</p>
<blockquote>
<p>⚠️ Some sections below (backend model names, DB schema) are marked <strong>TODO</strong> because they weren't confirmed yet — fill these in once the backend model/controller for gap analyses is finalized.</p>
</blockquote>
<hr>
<h2>📖 Overview</h2>
<p>Research-Papers-Finder lets a logged-in user:</p>
<ol>
<li>Search academic papers by prompt across configured <strong>sources</strong>.</li>
<li>Keep a <strong>search history</strong> of past queries and results.</li>
<li>Run an <strong>AI Research Gap Finder</strong> on any past search (2+ papers found) to get:
<ul>
<li>An overview of the topic</li>
<li>A list of literature gaps, why each matters, and a suggested research direction</li>
</ul>
</li>
<li>Translate a gap analysis into another language (Sinhala, Tamil, Hindi, Spanish, French, German, Chinese, Japanese, Arabic).</li>
<li>Admins can manage the master <strong>sources</strong> list and view <strong>activity/system logs</strong>.</li>
</ol>
<hr>
<h2>🧱 Tech Stack</h2>

Layer | Technology
-- | --
Frontend | React (Vite), Tailwind CSS, Axios
Backend | TODO — confirm framework (Laravel / Express / Django)
AI Provider | Configurable via AI_PROVIDER + AI_API_KEY env vars (e.g. Gemini free tier)
Auth | Token-based (auth_token stored in localStorage, sent as Bearer header)


<hr>
<h2>🚧 Known Gaps / TODO</h2>
<ul>
<li>[ ] Confirm backend framework and add real setup instructions (install, migrate, serve).</li>
<li>[ ] Implement <code>POST /research-gaps/{id}/translate</code> on the backend (frontend already calls it via <code>translateGapAnalysis</code> in <code>api.js</code>).</li>
<li>[ ] Document the DB schema for search history and gap analyses once finalized.</li>
<li>[ ] Add contribution guidelines.</li>
</ul>
<hr>
<h2>📁 Frontend Structure (known so far)</h2>
<pre><code>src/
  api.js                 # Axios instance + all API calls
  pages/
    ResearchGapPage.jsx  # AI Research Gap Finder UI + language switcher
</code></pre></body></html><!--EndFragment-->
</body>
</html>