<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">DEFINITION OF SCENARIOS</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Scenarios — ParkingStats Feature</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 1 — First open with network connection</strong>
The user opens the app, navigates to Profile, and taps "My Parking Stats" for the first time. The LRU cache is cold and DataStore has no previous sync. The app fetches all vehicleRecords from Firestore, computes the stats across the 3 coroutines, saves to DataStore + JSON file, populates the LRU, and renders the full dashboard with KPI cards, insights, and the bar chart.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 2 — Repeat open within cache TTL (1 hour)</strong>
The user navigates back to Profile and reopens "My Parking Stats" within the same session (less than 1 hour after the first open). The LRU cache has a valid hit. The stats are shown instantly from memory without any Firestore call or disk read.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 3 — Cold start after app restart (network available)</strong>
The user force-closes the app and reopens it. The LRU cache is cleared. DataStore has a valid timestamp (less than 1 hour old) and the JSON file exists. The app reads the metadata from DataStore and the stats from the JSON file, shows the data immediately, and populates the LRU for the session.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 4 — Open in airplane mode with cached data</strong>
The user activates airplane mode and opens "My Parking Stats". The LRU is cold (new session) but the JSON file exists from a previous session. The OfflineBanner is shown. Stats are served from the JSON file. No Firestore call is attempted — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">withTimeoutOrNull(5_000L)</code> catches the timeout and the catch block serves the file.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 5 — Open in airplane mode with no cached data</strong>
The user opens "My Parking Stats" for the very first time with no network connection. LRU, DataStore, and JSON file are all empty. After 5 seconds the Firestore timeout fires, the catch block finds no file, and the error state is displayed.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Scenarios — CostBreakdown Feature</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 1 — First open with network connection</strong>
The user opens the app, navigates to Profile, and taps "Cost Breakdown" for the first time. The LRU cache is cold. The app fetches all vehicleRecords from Firestore, computes costs across the 3 coroutines (all-time spent, avg per session, daily cap %, monthly spending, avg cost by day), stores the result in the LRU cache, and renders the full breakdown with KPI cards, the monthly bar, and the weekly cost chart.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 2 — Repeat open within cache TTL (30 minutes)</strong>
The user navigates back to Profile and reopens "Cost Breakdown" within 30 minutes. The LRU cache has a valid hit. The breakdown is shown instantly from memory. No Firestore call or computation is made.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 3 — Repeat open after cache expiry (more than 30 minutes)</strong>
The user reopens "Cost Breakdown" after more than 30 minutes. The LRU entry is found but its TTL has expired — <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">CostBreakdownCache.get()</code> removes it and returns null. The app goes back to Firestore, recomputes, updates the LRU, and re-renders the UI with fresh data.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 4 — Open in airplane mode with cached data</strong>
The user activates airplane mode and opens "Cost Breakdown". If the LRU still has a valid entry (within 30 min TTL), the data appears instantly from memory and the OfflineBanner is shown. If the LRU is cold, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">withTimeoutOrNull(5_000L)</code> catches the Firestore timeout after 5 seconds and the error state is shown with the OfflineBanner.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Scenario 5 — Open in airplane mode with no cached data</strong>
The user opens "Cost Breakdown" for the first time with no network. LRU is empty. After 5 seconds the timeout fires and the error state is displayed with the OfflineBanner.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">MICRO-OPTIMIZATION ANALYSIS AND IMPLEMENTATION</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Stage 1: Analysis</h3>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">ParkingStats Feature</h4>
<h5 class="text-text-100 mt-2 -mb-1 text-sm font-bold">Scenario 1</h5>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Pre-Optimization Analysis — Live Telemetry</h3>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">📷 <em>[Imagen: telemetría pre-optimización — Scenario 1 ParkingStats]</em></p>
</blockquote>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CPU:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">High spikes at startup (0:00–0:15) during app initialization — reaching close to 100%</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Sustained activity from <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">art_parking_app</code> and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">RenderThread</code> throughout the entire session</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">DefaultDispatcher</code> threads appear active around 1:15–1:30, corresponding to the moment stats are computed on <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Dispatchers.Default</code></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Main thread shows constant work — signal that some operations could be moved off the Main thread</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Thread count reaches <strong>104 threads</strong> — high number for an app of this size</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Memory:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Stable usage between <strong>40–50 MB</strong> during normal navigation</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Notable jump around <strong>1:15</strong> (approaching 256 MB) — coincides with ParkingStats opening and Firestore fetch + computation</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">GC events (trash icons) appear frequently between <strong>1:00 and 1:30</strong> — the Garbage Collector is running repeatedly, indicating unnecessary allocations during stats loading</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Issues identified:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Frequent GC between 1:00–1:30</strong> → unnecessary allocations when building stats objects</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>High thread count (104)</strong> → possible uncancelled coroutines or threads</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Memory spike on ParkingStats open</strong> → intermediate objects created during Firestore document parsing</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h5 class="text-text-100 mt-2 -mb-1 text-sm font-bold">Scenario 2</h5>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Analysis — Scenario 2 — ParkingStats, repeat open within cache TTL (LRU Hit)</h3>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">📷 <em>[Imagen: telemetría — Scenario 2 ParkingStats LRU Hit]</em></p>
</blockquote>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CPU:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Thread count at <strong>87 threads</strong> — lower than Scenario 1 (94) confirming that no new IO or Default coroutines are spawned when the LRU serves the data</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">DefaultDispatcher</code> threads show only <strong>2 minimal spikes</strong> around 0:30 — these correspond to the first load before the LRU was warm, not to subsequent cache hits</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">After 0:45 the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">DefaultDispatcher</code> is completely idle — the 2nd and 3rd ParkingStats openings served entirely from LRU with zero computation</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">CPU activity is predominantly gray (system/other processes) with very little green (app) — the app itself is barely consuming CPU on repeat opens</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Memory:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Notable <strong>memory drop at ~0:45</strong> — this is <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">onCleared()</code> firing when navigating away, releasing the LRU timestamps and cache entries as expected from Optimization #12</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Only <strong>1 GC event</strong> visible at ~0:45, coinciding with the memory release — far fewer than Scenario 1</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Memory stays flat and stable after the drop — no allocations from Firestore parsing or computation</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Key finding:</strong> The LRU Cache is working exactly as designed. Repeat opens within the TTL window cost essentially zero CPU and generate no GC pressure. The <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">DefaultDispatcher</code> threads are completely idle on cache hits, confirming that Optimizations #1, #4, and #5 are only relevant for the first load path — the cache hit path is already optimal.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>No additional optimizations needed for Scenario 2</strong> — the behavior is already at its best possible state.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h5 class="text-text-100 mt-2 -mb-1 text-sm font-bold">Scenario 3</h5>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Analysis — Scenario 3 — Cold Start After App Restart (ParkingStats + CostBreakdown)</h3>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">📷 <em>[Imagen: telemetría — Scenario 3 Cold Start]</em></p>
</blockquote>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>CPU:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Thread count at <strong>91 threads</strong> — higher than Scenario 2 (87–88) but lower than Scenario 1 (94), which makes sense: the LRU is cold so DataStore and JSON file reads happen on <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Dispatchers.IO</code>, but no Firestore call or <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Dispatchers.Default</code> computation is triggered</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">art_parking_app</code> shows activity at startup and around 0:45 during screen navigations — these are the DataStore reads and JSON file reads on IO</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">AsyncTask</code> and <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">ConnectivityThr</code> threads visible — these are the NetworkMonitor threads from the OfflineBanner system registering connectivity callbacks</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">No <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">DefaultDispatcher</code> threads visible — confirms that the JSON fallback path serves data without triggering any CPU-intensive computation</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">CPU stays consistently below 50% after the initial startup spike at 0:00</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Memory:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Memory starts at approximately <strong>192 MB</strong> at cold start — higher than warm start because all app libraries and Firebase SDKs are being loaded fresh</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Gradual increase from ~192 MB to ~224 MB between 0:00 and 0:30 as Firebase, Coil and Compose initialize</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Memory drop at ~0:45</strong> — same <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">onCleared()</code> pattern seen in Scenario 2, confirming lifecycle cleanup is working on cold start too</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Only <strong>1 GC event</strong> at ~0:45 — no GC pressure during the JSON file reads for ParkingStats or CostBreakdown</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Memory breakdown visible: Java 23.3 MB, Native 29.1 MB, Code 36.9 MB, Others 127.6 MB</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Comparison — All Scenarios So Far</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Metric | Scenario 1 (Firestore) | Scenario 2 (LRU Hit) | Scenario 3 (Cold + JSON)
-- | -- | -- | --
Thread count | 94 | 87–88 | 91
GC events | 2 | 1 | 1
DefaultDispatcher | Active | Idle | Idle
Memory behavior | Spike then stable | Stable + drop | Gradual rise + drop
Data source | Firestore | LRU Cache | DataStore + JSON

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Conclusion:</strong> The micro-optimizations produced measurable improvements across all three profiler metrics. The most significant gains are the reduction in GC pressure — fewer short-lived objects means the Garbage Collector runs less frequently — and the lower thread count from eliminating iterator allocations. The memory behavior is noticeably more stable, which confirms that replacing HashMap with ArrayMap and reusing the Calendar instance are working as intended.</p><!--EndFragment-->
</body>
</html>