<h1 data-start="399" data-end="440">📦 SyncOrbit – Project Transfer Package</h1>
<h2 data-start="442" data-end="465">1. What SyncOrbit is</h2>
<p data-start="467" data-end="572"><strong data-start="467" data-end="480">SyncOrbit</strong> is a self-hosted tool for analyzing and correcting subtitle sync issues in a movie library.</p>
<p data-start="574" data-end="585">Core goals:</p>
<ul data-start="586" data-end="845">
<li data-start="586" data-end="657">
<p data-start="588" data-end="657">Detect subtitle drift / offset between reference and target subtitles</p>
</li>
<li data-start="658" data-end="743">
<p data-start="660" data-end="743">Decide whether subtitles are usable, need adjustment, or need Whisper transcription</p>
</li>
<li data-start="744" data-end="795">
<p data-start="746" data-end="795">Support batch processing and one-movie reanalysis</p>
</li>
<li data-start="796" data-end="845">
<p data-start="798" data-end="845">Stay fast and responsive even with ~3000 movies</p>
</li>
</ul>
<hr data-start="847" data-end="850">
<h2 data-start="852" data-end="879">2. Architecture overview</h2>
<h3 data-start="881" data-end="895">Containers</h3>
<ul data-start="896" data-end="1201">
<li data-start="896" data-end="1053">
<p data-start="898" data-end="930"><strong data-start="898" data-end="930">SyncOrbit (Node.js + Python)</strong></p>
<ul data-start="933" data-end="1053">
<li data-start="933" data-end="961">
<p data-start="935" data-end="961">UI (vanilla JS, HTML, CSS)</p>
</li>
<li data-start="964" data-end="977">
<p data-start="966" data-end="977">Express API</p>
</li>
<li data-start="980" data-end="997">
<p data-start="982" data-end="997">SQLite database</p>
</li>
<li data-start="1000" data-end="1053">
<p data-start="1002" data-end="1053">Python analysis tools (<code data-start="1025" data-end="1035">align.py</code>, <code data-start="1037" data-end="1052">batch_scan.py</code>)</p>
</li>
</ul>
</li>
<li data-start="1054" data-end="1201">
<p data-start="1056" data-end="1097"><strong data-start="1056" data-end="1097">WhisperX service (separate container)</strong></p>
<ul data-start="1100" data-end="1201">
<li data-start="1100" data-end="1109">
<p data-start="1102" data-end="1109">FastAPI</p>
</li>
<li data-start="1112" data-end="1127">
<p data-start="1114" data-end="1127">Runs WhisperX</p>
</li>
<li data-start="1130" data-end="1159">
<p data-start="1132" data-end="1159">Creates <code data-start="1140" data-end="1149">ref.srt</code> on demand</p>
</li>
<li data-start="1162" data-end="1201">
<p data-start="1164" data-end="1201">Runs asynchronously (non-blocking UI)</p>
</li>
</ul>
</li>
</ul>
<p data-start="1203" data-end="1219">Both containers:</p>
<ul data-start="1220" data-end="1318">
<li data-start="1220" data-end="1282">
<p data-start="1222" data-end="1282">Run on the same custom Docker network (e.g. <code data-start="1266" data-end="1281">syncorbit-net</code>)</p>
</li>
<li data-start="1283" data-end="1318">
<p data-start="1285" data-end="1318">Share media paths via bind mounts</p>
</li>
</ul>
<hr data-start="1320" data-end="1323">
<h2 data-start="1325" data-end="1350">3. Data model (SQLite)</h2>
<h3 data-start="1352" data-end="1386"><code data-start="1356" data-end="1364">movies</code> table (authoritative)</h3>
<pre class="overflow-visible! px-0!" data-start="1388" data-end="1835"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE TABLE</span></span><span> movies (
  movie TEXT </span><span><span class="hljs-keyword">PRIMARY KEY</span></span><span>,

  </span><span><span class="hljs-comment">-- analysis results</span></span><span>
  anchor_count </span><span><span class="hljs-type">INTEGER</span></span><span>,
  avg_offset </span><span><span class="hljs-type">REAL</span></span><span>,
  drift_span </span><span><span class="hljs-type">REAL</span></span><span>,
  decision TEXT,

  </span><span><span class="hljs-comment">-- reference info</span></span><span>
  best_reference TEXT,
  reference_path TEXT,

  </span><span><span class="hljs-comment">-- flags</span></span><span>
  has_whisper </span><span><span class="hljs-type">INTEGER</span></span><span> </span><span><span class="hljs-keyword">DEFAULT</span></span><span> </span><span><span class="hljs-number">0</span></span><span>,
  has_ffsubsync </span><span><span class="hljs-type">INTEGER</span></span><span> </span><span><span class="hljs-keyword">DEFAULT</span></span><span> </span><span><span class="hljs-number">0</span></span><span>,
  ignored </span><span><span class="hljs-type">INTEGER</span></span><span> </span><span><span class="hljs-keyword">DEFAULT</span></span><span> </span><span><span class="hljs-number">0</span></span><span>,

  </span><span><span class="hljs-comment">-- timestamps</span></span><span>
  fi_mtime </span><span><span class="hljs-type">INTEGER</span></span><span>,
  last_analyzed </span><span><span class="hljs-type">INTEGER</span></span><span>,

  </span><span><span class="hljs-comment">-- state machine</span></span><span>
  state TEXT </span><span><span class="hljs-keyword">DEFAULT</span></span><span> </span><span><span class="hljs-string">'ok'</span></span><span>
);
</span></span></code></div></div></pre>
<h3 data-start="1837" data-end="1857"><code data-start="1841" data-end="1848">state</code> meanings</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
state | meaning | UI
-- | -- | --
ok | normal analyzed movie | normal
ignored | user-ignored | dimmed
missing_subtitles | missing ref/target pair | dimmed + badge

</div></div>
<blockquote data-start="2053" data-end="2124">
<p data-start="2055" data-end="2124"><strong data-start="2055" data-end="2069">Important:</strong> Hidden folders (starting with <code data-start="2100" data-end="2103">.</code>) are <em data-start="2109" data-end="2116">never</em> stored.</p>
</blockquote>
<hr data-start="2126" data-end="2129">
<h2 data-start="2131" data-end="2165">4. Batch scan behavior (Python)</h2>
<h3 data-start="2167" data-end="2186">High-level flow</h3>
<ol data-start="2187" data-end="2483">
<li data-start="2187" data-end="2227">
<p data-start="2190" data-end="2227">Enumerate media folders (skip hidden)</p>
</li>
<li data-start="2228" data-end="2265">
<p data-start="2231" data-end="2265">Remove DB rows for missing folders</p>
</li>
<li data-start="2266" data-end="2285">
<p data-start="2269" data-end="2285">Load ignore list</p>
</li>
<li data-start="2286" data-end="2483">
<p data-start="2289" data-end="2304">For each movie:</p>
<ul data-start="2308" data-end="2483">
<li data-start="2308" data-end="2359">
<p data-start="2310" data-end="2359">If ignored → upsert <code data-start="2330" data-end="2347">state='ignored'</code>, <code data-start="2349" data-end="2359">continue</code></p>
</li>
<li data-start="2363" data-end="2438">
<p data-start="2365" data-end="2438">If subtitle pair missing → upsert <code data-start="2399" data-end="2426">state='missing_subtitles'</code>, <code data-start="2428" data-end="2438">continue</code></p>
</li>
<li data-start="2442" data-end="2483">
<p data-start="2444" data-end="2483">Else → run align → upsert full analysis</p>
</li>
</ul>
</li>
</ol>
<h3 data-start="2485" data-end="2502">Critical rule</h3>
<blockquote data-start="2503" data-end="2559">
<p data-start="2505" data-end="2559">Ignored movies <strong data-start="2520" data-end="2535">exist in DB</strong> but are never analyzed.</p>
</blockquote>
<hr data-start="2561" data-end="2564">
<h2 data-start="2566" data-end="2602">5. API surface (important routes)</h2>
<h3 data-start="2604" data-end="2615">Library</h3>
<ul data-start="2616" data-end="2712">
<li data-start="2616" data-end="2712">
<p data-start="2618" data-end="2636"><code data-start="2618" data-end="2636">GET /api/library</code></p>
<ul data-start="2639" data-end="2712">
<li data-start="2639" data-end="2674">
<p data-start="2641" data-end="2674">Returns rows directly from SQLite</p>
</li>
<li data-start="2677" data-end="2685">
<p data-start="2679" data-end="2685">No CSV</p>
</li>
<li data-start="2688" data-end="2712">
<p data-start="2690" data-end="2712">Fast, no caching hacks</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2714" data-end="2726">Analysis</h3>
<ul data-start="2727" data-end="2811">
<li data-start="2727" data-end="2811">
<p data-start="2729" data-end="2755"><code data-start="2729" data-end="2755">GET /api/analysis/:movie</code></p>
<ul data-start="2758" data-end="2811">
<li data-start="2758" data-end="2811">
<p data-start="2760" data-end="2811">Returns analysis JSON from DB + syncinfo if present</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2813" data-end="2839">Reanalyze single movie</h3>
<ul data-start="2840" data-end="2992">
<li data-start="2840" data-end="2992">
<p data-start="2842" data-end="2870"><code data-start="2842" data-end="2870">POST /api/reanalyze/:movie</code></p>
<ul data-start="2873" data-end="2992">
<li data-start="2873" data-end="2916">
<p data-start="2875" data-end="2916">Picks most recent reference automatically</p>
</li>
<li data-start="2919" data-end="2948">
<p data-start="2921" data-end="2948">Calls existing <code data-start="2936" data-end="2948">/api/align</code></p>
</li>
<li data-start="2951" data-end="2963">
<p data-start="2953" data-end="2963">Updates DB</p>
</li>
<li data-start="2966" data-end="2992">
<p data-start="2968" data-end="2992">UI updates only that row</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2994" data-end="3008">Batch jobs</h3>
<ul data-start="3009" data-end="3099">
<li data-start="3009" data-end="3037">
<p data-start="3011" data-end="3037"><code data-start="3011" data-end="3037">POST /api/run-batch-scan</code></p>
</li>
<li data-start="3038" data-end="3066">
<p data-start="3040" data-end="3066"><code data-start="3040" data-end="3066">POST /api/bulk/ffsubsync</code></p>
</li>
<li data-start="3067" data-end="3099">
<p data-start="3069" data-end="3099"><code data-start="3069" data-end="3099">POST /api/bulk/touch_whisper</code></p>
</li>
</ul>
<hr data-start="3101" data-end="3104">
<h2 data-start="3106" data-end="3157">6. Whisper integration (important design choice)</h2>
<h3 data-start="3159" data-end="3173">Philosophy</h3>
<ul data-start="3174" data-end="3268">
<li data-start="3174" data-end="3199">
<p data-start="3176" data-end="3199"><strong data-start="3176" data-end="3199">Whisper is optional</strong></p>
</li>
<li data-start="3200" data-end="3234">
<p data-start="3202" data-end="3234">SyncOrbit works fully without it</p>
</li>
<li data-start="3235" data-end="3268">
<p data-start="3237" data-end="3268">No Whisper-specific UI required</p>
</li>
</ul>
<h3 data-start="3270" data-end="3282">Behavior</h3>
<ul data-start="3283" data-end="3519">
<li data-start="3283" data-end="3417">
<p data-start="3285" data-end="3301"><code data-start="3285" data-end="3300">touch_whisper</code>:</p>
<ul data-start="3304" data-end="3417">
<li data-start="3304" data-end="3343">
<p data-start="3306" data-end="3343">If <code data-start="3309" data-end="3318">ref.srt</code> exists → touch timestamp</p>
</li>
<li data-start="3346" data-end="3385">
<p data-start="3348" data-end="3385">If missing → POST to WhisperX service</p>
</li>
<li data-start="3388" data-end="3417">
<p data-start="3390" data-end="3417">Returns immediately (async)</p>
</li>
</ul>
</li>
<li data-start="3418" data-end="3519">
<p data-start="3420" data-end="3431">UI message:</p>
<ul data-start="3434" data-end="3519">
<li data-start="3434" data-end="3474">
<p data-start="3436" data-end="3474">“Reference exists → timestamp updated”</p>
</li>
<li data-start="3477" data-end="3519">
<p data-start="3479" data-end="3519">OR “Transcription running in background”</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="3521" data-end="3541">WhisperX service</h3>
<ul data-start="3542" data-end="3750">
<li data-start="3542" data-end="3551">
<p data-start="3544" data-end="3551">FastAPI</p>
</li>
<li data-start="3552" data-end="3686">
<p data-start="3554" data-end="3563">Endpoint:</p>
<pre class="overflow-visible! px-0!" data-start="3566" data-end="3686"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span>POST /transcribe
</span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"video_path"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"..."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"output_path"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">".../ref.srt"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"language"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"en"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="3687" data-end="3733">
<p data-start="3689" data-end="3733">Uses WhisperX CLI with <code data-start="3712" data-end="3733">--output_format srt</code></p>
</li>
<li data-start="3734" data-end="3750">
<p data-start="3736" data-end="3750">No blocking UI</p>
</li>
</ul>
<hr data-start="3752" data-end="3755">
<h2 data-start="3757" data-end="3795">7. UI principles (very intentional)</h2>
<ul data-start="3797" data-end="4055">
<li data-start="3797" data-end="3829">
<p data-start="3799" data-end="3829">Library table is <strong data-start="3816" data-end="3829">DB-driven</strong></p>
</li>
<li data-start="3830" data-end="3855">
<p data-start="3832" data-end="3855">No implicit logic in UI</p>
</li>
<li data-start="3856" data-end="3937">
<p data-start="3858" data-end="3863">Rows:</p>
<ul data-start="3866" data-end="3937">
<li data-start="3866" data-end="3894">
<p data-start="3868" data-end="3894">Dimmed if <code data-start="3878" data-end="3894">state !== 'ok'</code></p>
</li>
<li data-start="3897" data-end="3916">
<p data-start="3899" data-end="3916">Badge for <code data-start="3909" data-end="3916">state</code></p>
</li>
<li data-start="3919" data-end="3937">
<p data-start="3921" data-end="3937">Details on hover</p>
</li>
</ul>
</li>
<li data-start="3938" data-end="3990">
<p data-start="3940" data-end="3950">Reanalyze:</p>
<ul data-start="3953" data-end="3990">
<li data-start="3953" data-end="3970">
<p data-start="3955" data-end="3970">Spinner per row</p>
</li>
<li data-start="3973" data-end="3990">
<p data-start="3975" data-end="3990">No table reload</p>
</li>
</ul>
</li>
<li data-start="3991" data-end="4055">
<p data-start="3993" data-end="4007">Batch actions:</p>
<ul data-start="4010" data-end="4055">
<li data-start="4010" data-end="4024">
<p data-start="4012" data-end="4024">Non-blocking</p>
</li>
<li data-start="4027" data-end="4055">
<p data-start="4029" data-end="4055">Progress shown via polling</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4057" data-end="4060">
<h2 data-start="4062" data-end="4105">8. Known UX features already implemented</h2>
<ul data-start="4107" data-end="4285">
<li data-start="4107" data-end="4144">
<p data-start="4109" data-end="4144">Poster hover preview (<code data-start="4131" data-end="4143">folder.jpg</code>)</p>
</li>
<li data-start="4145" data-end="4166">
<p data-start="4147" data-end="4166">Row-level reanalyze</p>
</li>
<li data-start="4167" data-end="4183">
<p data-start="4169" data-end="4183">Column sorting</p>
</li>
<li data-start="4184" data-end="4202">
<p data-start="4186" data-end="4202">Status filtering</p>
</li>
<li data-start="4203" data-end="4229">
<p data-start="4205" data-end="4229">Search with clear button</p>
</li>
<li data-start="4230" data-end="4249">
<p data-start="4232" data-end="4249">Progress counters</p>
</li>
<li data-start="4250" data-end="4285">
<p data-start="4252" data-end="4285">Ignored movies visible but dimmed</p>
</li>
</ul>
<hr data-start="4287" data-end="4290">
<h2 data-start="4292" data-end="4343">9. Key lessons / decisions (do not undo lightly)</h2>
<ul data-start="4345" data-end="4542">
<li data-start="4345" data-end="4406">
<p data-start="4347" data-end="4406">CSV is <strong data-start="4354" data-end="4369">output only</strong> (for compatibility, Whisper scripts)</p>
</li>
<li data-start="4407" data-end="4445">
<p data-start="4409" data-end="4445">SQLite is the single source of truth</p>
</li>
<li data-start="4446" data-end="4468">
<p data-start="4448" data-end="4468"><code data-start="4448" data-end="4455">state</code> ≠ <code data-start="4458" data-end="4468">decision</code></p>
</li>
<li data-start="4469" data-end="4509">
<p data-start="4471" data-end="4509">Hidden folders are pruned, not ignored</p>
</li>
<li data-start="4510" data-end="4542">
<p data-start="4512" data-end="4542">Async jobs must never block UI</p>
</li>
</ul>
<hr data-start="4544" data-end="4547">
<h2 data-start="4549" data-end="4587">10. Suggested next steps (optional)</h2>
<ul data-start="4589" data-end="4756">
<li data-start="4589" data-end="4639">
<p data-start="4591" data-end="4639">Add <code data-start="4595" data-end="4610">/api/db/stats</code> (counts by state + decision)</p>
</li>
<li data-start="4640" data-end="4661">
<p data-start="4642" data-end="4661">Add unignore action</p>
</li>
<li data-start="4662" data-end="4689">
<p data-start="4664" data-end="4689">Add job queue persistence</p>
</li>
<li data-start="4690" data-end="4719">
<p data-start="4692" data-end="4719">Add schema migration helper</p>
</li>
<li data-start="4720" data-end="4756">
<p data-start="4722" data-end="4756">Polish badges + hover explanations</p>
</li>
</ul>
<hr data-start="4758" data-end="4761">
<h2 data-start="4763" data-end="4794">11. One-line project summary</h2>
<blockquote data-start="4796" data-end="5011">
<p data-start="4798" data-end="5011"><strong data-start="4798" data-end="4811">SyncOrbit</strong> is a SQLite-backed subtitle analysis and correction tool that scales to thousands of movies, integrates optional Whisper transcription, and prioritizes correctness, transparency, and non-blocking UX.</p></blockquote>