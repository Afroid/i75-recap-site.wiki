<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Testing Guide</h1>
<p>This page describes how to run and inspect the test suite for the I75 League project.</p>
<hr>
<h2>⚙️ Available Scripts</h2>
<p>All commands below assume you’re in the project root and have already run:</p>
<pre><code class="language-bash">npm install
</code></pre>

Command | Description
-- | --
npm test | Run all tests once (uses jsdom environment)
npm run test:watch | Run tests in watch mode (re-runs on file changes)
npm run test:coverage | Run tests and generate coverage reports (HTML + text summary + lcov)
npx jest [pattern] | Run only the matching test file(s), **e.g.**: npx jest pages/index.test.tsx
npm test -- -u or npx jest -u | Update all snapshots


<hr>
<h2>📊 Coverage Reports</h2>
<p>After running:</p>
<pre><code class="language-bash">npm run test:coverage
</code></pre>
<ul>
<li>
<p><strong>HTML report</strong> is written to:</p>
<pre><code>coverage/lcov-report/index.html
</code></pre>
<p>Open that file in your browser to see which lines are covered or missing.</p>
</li>
<li>
<p><strong>Terminal summary</strong> is printed automatically after tests complete.</p>
</li>
</ul>
<hr>
<h2>🔍 Focusing on a Single Test</h2>
<p>To speed up development, you can target a specific test file or even a single test name:</p>
<ul>
<li>
<p><strong>By file path</strong></p>
<pre><code class="language-bash">npx jest __tests__/Home.test.tsx
</code></pre>
</li>
<li>
<p><strong>By test name pattern</strong></p>
<pre><code class="language-bash">npx jest -t "renders the hero heading"
</code></pre>
</li>
</ul>
<hr>
<h2>🧾 Snapshot Testing</h2>
<p>Example of a snapshot test in <code inline="">Home.test.tsx</code>:</p>
<pre><code class="language-ts">import { render } from '@testing-library/react'
import Home from '@/pages/index'

test('Home page snapshot', () =&gt; {
  const { asFragment } = render(&lt;Home /&gt;)
  expect(asFragment()).toMatchSnapshot()
})
</code></pre>
<ul>
<li>
<p>To <strong>update</strong> snapshots after making intentional UI changes:</p>
<pre><code class="language-bash">npm test -- -u
# or
npx jest -u
</code></pre>
</li>
</ul>
<hr>
<h2>🛠️ Tips &amp; Tricks</h2>
<ul>
<li>
<p><strong>Watch mode</strong> is your friend during development:</p>
<pre><code class="language-bash">npm run test:watch
</code></pre>
<p>It reruns only the tests related to changed files.</p>
</li>
<li>
<p><strong>Coverage thresholds</strong> can be enforced in <code inline="">jest.config.js</code> if you want to fail builds on low coverage.</p>
</li>
<li>
<p>If you ever add new file extensions (e.g. <code inline="">.mjs</code>), update the <code inline="">transform</code> and <code inline="">moduleFileExtensions</code> in <code inline="">jest.config.js</code>.</p>
</li>
</ul>
<hr>
<p>You better test or else the kitten gets it. :hocho: 🐱 </p></body></html><!--EndFragment-->
</body>
</html>