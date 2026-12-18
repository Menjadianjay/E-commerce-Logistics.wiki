<html><head></head><body><h1>E-commerce logistics: delivery delay analysis</h1>
<p>This project studies late deliveries in the Olist Brazilian e-commerce data, from 2016 to 2018. It answers three questions.</p>
<ul>
<li>Where are orders late?</li>
<li>Why are they late?</li>
<li>What should we fix first?</li>
</ul>
<p>The results are in a three-page dashboard built with BigQuery and Data Studio.</p>
<h2>Start here</h2>

Page | What you will find
-- | --
[[Dashboard]] | The three dashboard pages, how each chart is built and the queries behind them
[[Hands On cases]] | Practical cases that use the same data


<h2>Data and tools</h2>
<ul>
<li>Data: the public Olist dataset of Brazilian e-commerce orders.</li>
<li>Storage and queries: Google BigQuery.</li>
<li>Report: Google Data Studio.</li>
</ul>
<h2>How to read the results</h2>
<ol>
<li>Start on page 1 to see how large the problem is and where it sits.</li>
<li>Go to page 2 to see which stage and route cause the delay.</li>
<li>Use page 3 to pick the sellers and routes to act on.</li>
</ol>
<p>The next step shown on page 3 is a hint, not proof. Check the orders behind a row before acting.</p>
<h2>Notes</h2>
<ul>
<li>Small groups can show extreme rates. The tables hide sellers and routes with fewer than 30 orders.</li>
<li>Stage times are in whole days, so averages are approximate.</li>
</ul>
<h2>Questions or errors</h2>
<p>Open an <a href="https://claude.ai/issues">issue</a> in this repository.</p></body></html>