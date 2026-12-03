<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vendor Risk Management Application</title>
<style>
:root{color-scheme:light dark;--bg:#fff;--ink:#16212b;--muted:#5a6877;--line:#d9e0e7;--soft:#f4f6f8;--brand:#2a5f7a}
@media(prefers-color-scheme:dark){:root{--bg:#0f1a22;--ink:#e8eef3;--muted:#9fb0be;--line:#2b3d4b;--soft:#16242f;--brand:#7bb9d6}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{max-width:860px;margin:0 auto;padding:40px 20px 64px}
h1{font-size:32px;margin:0 0 8px;padding-bottom:12px;border-bottom:1px solid var(--line)}
h2{font-size:24px;margin:36px 0 12px;padding-bottom:8px;border-bottom:1px solid var(--line)}
h3{font-size:19px;margin:24px 0 8px}
p,li{color:var(--ink)}
code{background:var(--soft);padding:2px 6px;border-radius:5px;font-size:.9em}
pre{background:var(--soft);padding:14px 16px;border-radius:8px;overflow-x:auto}pre code{padding:0;background:none}
.tw{overflow-x:auto;margin:12px 0}
table{border-collapse:collapse;width:100%;font-size:15px}
th,td{border:1px solid var(--line);padding:8px 12px;text-align:left;vertical-align:top}
th{background:var(--soft)}
img{max-width:100%;height:auto;border:1px solid var(--line);border-radius:8px}
a{color:var(--brand)}
</style>
</head>
<body>
<main>
<h1>Vendor Risk Management Application</h1>
<h2>Overview</h2>
<p>The Vendor Risk Management Application is a Capstone project designed to help organizations evaluate, manage, and monitor third-party vendor risk.</p>
<p>An analyst signs in, reviews a dashboard of vendors, completes a ten-question risk assessment for a vendor, and receives a risk score, a risk level (Low, Medium or High) and recommendations.</p>
<p><strong>Course:</strong> COS 496 Capstone Final Project</p>
<h2>Project status</h2>
<div class="tw"><table>
<thead>
<tr>
<th>Part</th>
<th>Status</th>
</tr>
</thead>
<tbody>
<tr>
<td>Working prototype (HTML, CSS and JavaScript, runs in the browser)</td>
<td>Complete</td>
</tr>
<tr>
<td>Architecture and roadmap</td>
<td>Complete (see <code>PROJECT_ARCHITECTURE.md</code>)</td>
</tr>
<tr>
<td>Full version with a database (Django)</td>
<td>Planned</td>
</tr>
</tbody>
</table></div>
<p>The prototype uses sample vendor data and has no backend or database, so assessments reset when the page is refreshed.</p>
<h2>Screenshots</h2>
<h3>Login</h3>
<p><img alt="Login prototype" src="Screenshot%202026-09-22%20154530.png" /></p>
<h3>Dashboard</h3>
<p><img alt="Dashboard prototype" src="Screenshot%202026-11-18%20040529.png" /></p>
<h2>Features</h2>
<ul>
<li>Sign in with a username and password</li>
<li>Dashboard with total, high, medium and low risk vendor counts</li>
<li>Vendor table with category, risk score, risk level and an Assess button</li>
<li>Assessment with 10 questions, each answered Yes, Partially or No</li>
<li>Score calculated automatically, with a live preview while answering</li>
<li>Results screen with the score, risk level, score by category and recommendations</li>
<li>Dashboard updates after each assessment</li>
</ul>
<h2>Repository contents</h2>
<div class="tw"><table>
<thead>
<tr>
<th>File or folder</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>README.md</code></td>
<td>This file: project overview, files, and how to run it</td>
</tr>
<tr>
<td><code>vendor-risk-prototype.html</code></td>
<td>The working prototype. One self-contained file with the HTML, CSS and JavaScript</td>
</tr>
<tr>
<td><code>PROJECT_ARCHITECTURE.md</code></td>
<td>Technology stack, database design, application structure and development roadmap</td>
</tr>
<tr>
<td><code>AI_PROMPTS.md</code></td>
<td>Log of the AI prompts used while planning and building the project</td>
</tr>
<tr>
<td><code>assets/</code></td>
<td>Images and other supporting files</td>
</tr>
<tr>
<td><code>Screenshot ... .png</code></td>
<td>Screenshots of the login and dashboard prototypes, used in this README</td>
</tr>
</tbody>
</table></div>
<h3>Inside <code>vendor-risk-prototype.html</code></h3>
<div class="tw"><table>
<thead>
<tr>
<th>Part</th>
<th>What it does</th>
</tr>
</thead>
<tbody>
<tr>
<td>Login section</td>
<td>Checks the username and password and shows an error for each missing field</td>
</tr>
<tr>
<td>Dashboard section</td>
<td>Shows the vendor counts and the vendor table (<code>renderDash</code>)</td>
</tr>
<tr>
<td>Assessment section</td>
<td>Shows the 10 questions and the live score (<code>start</code>, <code>renderLive</code>)</td>
</tr>
<tr>
<td>Results section</td>
<td>Shows the score, level, category scores and recommendations (<code>finish</code>)</td>
</tr>
<tr>
<td><code>calc</code> function</td>
<td>Turns the answers into a 0 to 100 score</td>
</tr>
<tr>
<td><code>level</code> function</td>
<td>Turns a score into Low, Medium or High</td>
</tr>
<tr>
<td><code>vendors</code> and <code>Q</code> arrays</td>
<td>The sample vendors and the ten assessment questions, including each question's weight</td>
</tr>
</tbody>
</table></div>
<h2>How to run the prototype</h2>
<ol>
<li>Download <code>vendor-risk-prototype.html</code>.</li>
<li>Open it in a web browser such as Chrome, Edge, Firefox or Safari. No installation is needed.</li>
<li>Sign in with the demo account:</li>
<li>Username: <code>analyst1</code></li>
<li>Password: <code>demo123</code></li>
</ol>
<h2>How the score is calculated</h2>
<p>Each answer earns risk points, and each question has a weight from 2 to 5 based on its importance. Security and compliance questions weigh the most.</p>
<div class="tw"><table>
<thead>
<tr>
<th>Answer</th>
<th>Risk points</th>
</tr>
</thead>
<tbody>
<tr>
<td>Yes</td>
<td>0</td>
</tr>
<tr>
<td>Partially</td>
<td>5</td>
</tr>
<tr>
<td>No</td>
<td>10</td>
</tr>
</tbody>
</table></div>
<pre><code>Score = (sum of weight x points) / (sum of weight x 10) x 100
</code></pre>
<div class="tw"><table>
<thead>
<tr>
<th>Score</th>
<th>Risk level</th>
<th>Recommended action</th>
</tr>
</thead>
<tbody>
<tr>
<td>0 to 33</td>
<td>Low</td>
<td>Standard monitoring. Reassess annually</td>
</tr>
<tr>
<td>34 to 66</td>
<td>Medium</td>
<td>Ask for evidence that gaps are closing. Reassess in 6 months</td>
</tr>
<tr>
<td>67 to 100</td>
<td>High</td>
<td>Pause new data sharing. Remediation plan in 30 days. Reassess in 90 days</td>
</tr>
</tbody>
</table></div>
<p>The questions are worded as controls the vendor should have in place, so answering Yes lowers the risk. Answering Yes to every question gives a score of 0, and answering No to every question gives 100.</p>
<h2>Technologies</h2>
<ul>
<li><strong>Prototype:</strong> HTML, CSS and JavaScript</li>
<li><strong>Planned full version:</strong> Django, SQLite (PostgreSQL when deployed), Bootstrap and Chart.js</li>
</ul>
<h2>Roadmap</h2>
<ol>
<li>Accounts and vendor records (add, edit and search vendors)</li>
<li>Saved assessments and a question bank stored in the database</li>
<li>Scoring service with unit tests</li>
<li>Dashboard charts and reports</li>
<li>Testing, demo data and deployment</li>
</ol>
<p>Future work: role-based access, reassessment reminders, document uploads, PDF export and a vendor self-assessment portal.</p>
<h2>AI assistance</h2>
<p>An AI assistant (Claude) was used for planning, design review and drafting code. The prompts are recorded in <code>AI_PROMPTS.md</code>.</p>
</main>
</body>
</html>
