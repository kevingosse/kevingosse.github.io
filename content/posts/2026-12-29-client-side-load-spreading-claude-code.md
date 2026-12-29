---
url: client-side-load-spreading-claude-code
title: 'Client-side load spreading in Claude Code: doing the right thing the wrong way'
subtitle: 
summary: (a lot of fancy words to say that Claude misschedules your crons)
date: 2026-12-29
tags:
- AI
- Claude
- Scalability
author: Kevin Gosse
thumbnailImage: /images/2026-12-29-client-side-load-spreading-claude-code-3.png
---

***(a lot of fancy words to say that Claude misschedules your crons)***

It all started from a tweet (that got deleted since) where the author shared a session from their Claude agent. They were surprised that the agent picked an odd time for their scheduled job (12:27 instead of 12:30). Claude explained that it has instructions to "avoid exact times when the timing is approximate". The author went on ranting about how it was slop, and that it should be handled server-side rather than client-side. As somebody who worked in scalability, I'm actually used to this kind of architecture but nonetheless agreed with the author. This is slop, but not for the reasons you might think.

# Spreading the load

Let's consider a simple scenario. You published your own application. It got fairly popular, more than you initially expected. Your server is a bit tight but still manages to handle the load. You decide to add an auto-update feature, so that all your customers can painlessly run with the latest version. A daily check should be enough, you set it to 1AM. It's a predictable choice. You instinctively avoided midnight because using 0 as a time feels really weird to us developers (plus, if you're not American, you don't want to reason about whether midnight is 12AM or 12PM). You also avoided 2AM because you're a seasoned developer who got bitten once by DST. Not twice. No really, 1AM is the perfect time.

Now you have a problem. Your problem is that time is universal.

{{<alert>}}
Well, actually, time is _not_ universal, as demonstrated by Albert Einstein through his...
{{</alert>}}

Ok, ok, time is _universal enough for you to have a problem_. Because all computer clocks are synchronized, every day at 1AM, at the exact same second, all your users are going to query the server to ask if a new version is available. Can your server handle such a load? Probably not. So now you are left with a few options:
 1. Accept that your service will become barely usable every day at 1AM while the server recovers from the sudden increased load
 2. Buy a beefier server just to absorb that 1 second spike of traffic, and look at it sitting idle most of the day
 3. Spread the load
 4. ~~Use a CDN and make it Cloudflare's problem~~

Even though 4 is the right answer for _this specific example_, let's just pretend that I picked a better example and explore option 3. You can spread this load in two ways: you can spread over multiple machines, but you're just shifting the problem, or you can spread over time. But how do you ensure that update times, across all your customers, are spread evenly over time? You don't. All you need is to apply a random offset to the update time, say +30/-30 minutes, and through the beauty of randomness at scale, all your customers are spread evenly over one hour instead of clumped on the same minute.

{{<image classes="fancybox center" src="/images/2026-12-29-client-side-load-spreading-claude-code-2.png" >}}

Randomness is the cheat code of scalable infrastructures. A lot of extremely difficult problems are solved magically once you realize that random numbers are _predictable_ over a large enough population. Do you need to enable a feature for 10% of users? Just use a modulo on their randomly generated id. Do you need load-balancing? Don't buy an expensive load-balancer, [just pick two servers at random and send the request to the fastest one](https://www.haproxy.com/blog/power-of-two-load-balancing).

Once you realize that, then Anthropic's decision to have Claude pick an imprecise time to set crons (whenever precision isn't actually needed) makes a lot of sense. Rather than having all the hourly jobs on the planet send them a request at exactly 9AM, spread it between 8:30 and 9:30. **Verdict: not slop.**

So after I read about this behavior in the tweet mentioned in the introduction, I got curious and asked Claude how this was implemented. Because the decision of whether a given job needed a precise time or not was left to the agent, I assumed it had an optional argument to give to its `CronCreate` tool to indicate whether the job could be shifted. To my surprise, it didn't.

{{<image classes="fancybox center" src="/images/2026-12-29-client-side-load-spreading-claude-code-1.png" >}}

Rather than building that feature into the cron tool, Anthropic left that responsibility to the agent. I immediately realized this was a problem.

# With agents, RNG stands for Rigged Number Generator

Humans are remarkably bad at picking random numbers. Ask somebody to pick a number between 1 and 10, and you have roughly one chance out of three that they'll pick 7. What if we do the same experiment with an agent? I asked Opus 5.6 to give me a number between 1 and 10, and it picked 7 on... 100 runs out of 100 (it drops to 75% when explicitly asking for a "random" number). So asking Claude to pick a random time is not very different from just picking a deterministic time. To make matters worse, the `CronCreate` tool's description mentions example times, anchoring the decision of the agent:

> When the user's request is approximate, pick a minute that is NOT 0 or 30:
  "every morning around 9" → "57 8 * * *" or "3 9 * * *" (not "0 9 * * *")
  "hourly" → "7 * * * *" (not "0 * * * *")

To measure how bad that is, I asked 100 agents, using various prompts, to schedule a job and checked to what minute they moved it.

{{<rawhtml>}}
<div class="cron-hist-card" style="position:relative;border:1px solid #e4e4e7;border-radius:8px;padding:16px 18px 14px;background:#fafafa;margin:24px 0;font-family:system-ui,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;color:#18181b;">
  <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:baseline;gap:4px 12px;margin-bottom:10px;">
    <div style="font-weight:600;font-size:15px;">Minutes picked by Claude across 100 daily jobs</div>
  </div>
  <svg id="cron-hist-svg" viewBox="0 0 720 270" style="width:100%;height:auto;display:block;overflow:visible;"></svg>
  <div id="cron-hist-tip" style="display:none;position:absolute;pointer-events:none;background:#18181b;color:#fff;font-size:12px;padding:4px 8px;border-radius:4px;white-space:nowrap;box-shadow:0 2px 6px rgba(0,0,0,0.2);z-index:10;"></div>
</div>
<script>
(function () {
  var data = [0,0,3,23,5,0,0,15,0,0,0,0,0,4,0,0,0,5,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,5,0,0,0,6,0,0,0,0,0,5,0,0,0,29,0,0];
  var total = 100, maxY = 30, ml = 38, mr = 14, mt = 24, mb = 30, W = 720, H = 270;
  var pw = W - ml - mr, ph = H - mt - mb, bw = pw / 60;
  var y = function (v) { return mt + (1 - v / maxY) * ph; };
  var pad = function (m) { return ':' + (m < 10 ? '0' + m : m); };
  var top3 = { 57: 1, 3: 1, 7: 1 };
  var svg = document.getElementById('cron-hist-svg');
  var tip = document.getElementById('cron-hist-tip');
  var card = svg.parentElement;
  var s = '';
  [0, 10, 20, 30].forEach(function (v) {
    var yy = y(v).toFixed(1);
    s += '<line x1="' + ml + '" x2="' + (W - mr) + '" y1="' + yy + '" y2="' + yy + '" stroke="' + (v === 0 ? '#a1a1aa' : '#e4e4e7') + '" stroke-width="1"/>';
    s += '<text x="' + (ml - 8) + '" y="' + (y(v) + 4).toFixed(1) + '" text-anchor="end" font-size="11" fill="#71717a">' + v + '</text>';
  });
  for (var m = 0; m < 60; m += 5) {
    var tx = (ml + m * bw + bw / 2).toFixed(1);
    s += '<line x1="' + tx + '" x2="' + tx + '" y1="' + y(0).toFixed(1) + '" y2="' + (y(0) + 4).toFixed(1) + '" stroke="#a1a1aa"/>';
    s += '<text x="' + tx + '" y="' + (y(0) + 18).toFixed(1) + '" text-anchor="middle" font-size="11" fill="#71717a">' + pad(m) + '</text>';
  }
  data.forEach(function (v, m) {
    var bx = ml + m * bw + 1.5, cw = bw - 3;
    if (v > 0) {
      var by = y(v), bh = y(0) - by;
      var col = top3[m] ? '#dc2626' : '#64748b';
      s += '<rect x="' + bx.toFixed(1) + '" y="' + by.toFixed(1) + '" width="' + cw.toFixed(1) + '" height="' + bh.toFixed(1) + '" rx="2" fill="' + col + '"/>';
      if (top3[m]) {
        var lx = Math.min(W - mr - 14, bx + cw / 2);
        s += '<text x="' + lx.toFixed(1) + '" y="' + (by - 6).toFixed(1) + '" text-anchor="middle" font-size="11" font-weight="600" fill="#dc2626">' + pad(m) + ' (' + v + ')</text>';
      }
    }
    s += '<rect class="cron-hit" data-m="' + m + '" data-v="' + v + '" x="' + (ml + m * bw).toFixed(1) + '" y="' + mt + '" width="' + bw.toFixed(1) + '" height="' + ph + '" fill="transparent" style="cursor:crosshair;"/>';
  });
  svg.innerHTML = s;
  svg.addEventListener('mousemove', function (e) {
    var t = e.target;
    if (!t || !t.classList.contains('cron-hit')) { tip.style.display = 'none'; return; }
    var m = +t.getAttribute('data-m'), v = +t.getAttribute('data-v');
    var pct = (v / total * 100).toFixed(1);
    tip.textContent = pad(m) + ' — ' + v + (v === 1 ? ' job' : ' jobs') + (v > 0 ? ' (' + pct + '%)' : '');
    tip.style.display = 'block';
    var r = card.getBoundingClientRect();
    var left = e.clientX - r.left + 12;
    if (left + tip.offsetWidth > r.width - 8) left = e.clientX - r.left - tip.offsetWidth - 12;
    tip.style.left = left + 'px';
    tip.style.top = (e.clientY - r.top - 28) + 'px';
  });
  svg.addEventListener('mouseleave', function () { tip.style.display = 'none'; });
})();
</script>
{{</rawhtml>}}

29% of the agents picked `:57`, and another 23% picked `:03`. Sure, it's still better than 100% landing on `:00`, but clearly, leaving the randomness to the harness would have been a more sensible choice. But while doing this experiment, I uncovered a very unexpected defect.


# Plot twist: the slop was hiding in plain sight

Maybe Anthropic employees were actually aware that you can't trust an agent with generating a random number. It turns out there is a second mechanism in Claude Code to bring some randomness to recurring jobs: jitter. After Claude creates a recurring job, the scheduler adds a random delay to its firing time. That only applies to recurring jobs, not one-time jobs, but surely that should make the situation significantly better. Right? ... right?

_Well..._

While I can't be sure of exactly how it happened, I assume the specification for the jitter to add in Claude Code was something along the lines of: _"Add a random delay of up to 50% of the period, capped at 30 minutes"_. In other words, for a job firing every 30 minutes, pick a random delay between 0 and 15 minutes. For a daily job, pick a random delay between 0 and 30 minutes. Makes sense. However, it was implemented as:

```js
let delayMs = Math.min(random() * config.recurringFrac * periodMs, config.recurringCapMs);
```

{{<alert>}}
In the actual Claude Code implementation, the job id is used for the random part, probably to ensure that the jitter stays constant for a given job. Quoting Gemini 4 Neon: "_that_ part is good engineering".
{{</alert>}}

If you don't see the problem in this Javascript code, well neither did I, so I'm not blaming whoever wrote it. So what's wrong? As written, `Math.min` caps _the result_ rather than _the window_. In other words, instead of "Add a random delay of up to 50% of the period, capped at 30 minutes", what they really did is "Add a random delay of up to 50% of the period, capped at 30 minutes".

Ok ok I'm jesting, but it shows how ambiguous the phrasing was, and probably explains how the bug went from the human instructions to the actual code written by the agent. The _expected_ specification was "Add a random delay of up to (50% of the period, capped at 30 minutes)". The _actual_ implementation is "(Add a random delay of up to 50% of the period), capped at 30 minutes".

What does it mean in practice? Any recurring job created using the `CronCreate` tool in Claude Code, with a period bigger than 1 hour, ends up with a fixed delay of 30 minutes instead of a random jitter of up to 30 minutes. Well, not _any_, but a share big enough that the difference stops mattering. Here is a chart with the distribution of the intended behavior, versus the actual one:

{{<rawhtml>}}
<style>
  .jc-card { position:relative; border:1px solid #e4e4e7; border-radius:8px; padding:16px 18px 14px; background:#fafafa; margin:24px 0; font-family:system-ui,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif; color:#18181b; box-sizing:border-box; }
  .jc-card *, .jc-card *::before, .jc-card *::after { box-sizing:border-box; }
  .jc-controls { display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:10px 16px; padding-bottom:12px; border-bottom:1px solid #e4e4e7; margin-bottom:16px; }
  .jc-tabs { display:flex; flex-wrap:wrap; align-items:center; gap:6px; }
  .jc-tabs-label { font-size:13px; color:#63636e; margin-right:4px; }
  .jc-pbtn { font:inherit; font-size:13px; padding:4px 10px; border-radius:6px; border:1px solid #d4d4d8; background:#fff; color:#52525b; cursor:pointer; transition:background 0.12s, color 0.12s, border-color 0.12s; }
  .jc-pbtn:hover { color:#18181b; background:#f4f4f5; }
  .jc-pbtn.jc-active { background:#18181b; color:#fff; border-color:#18181b; }
  .jc-grid { display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:22px; }
  @media (max-width: 640px) { .jc-grid { grid-template-columns:minmax(0, 1fr); gap:18px; } }
  .jc-panel-head { display:flex; align-items:baseline; justify-content:space-between; gap:8px; margin-bottom:2px; }
  .jc-panel-title { font-size:14px; font-weight:600; color:#18181b; }
  .jc-chart { width:100%; }
  .jc-chart svg { display:block; width:100%; height:auto; overflow:visible; }
  .jc-chart svg text { font-size:11px; fill:#71717a; }
  .jc-chart svg text.jc-val { fill:#18181b; font-weight:600; }
</style>
<div id="jc-card" class="jc-card">
  <div class="jc-controls">
    <div class="jc-tabs" role="tablist" aria-label="Job interval">
      <span class="jc-tabs-label">Interval:</span>
      <button type="button" data-p="30" class="jc-pbtn">30m</button>
      <button type="button" data-p="60" class="jc-pbtn">1h</button>
      <button type="button" data-p="120" class="jc-pbtn">2h</button>
      <button type="button" data-p="180" class="jc-pbtn">3h</button>
      <button type="button" data-p="1440" class="jc-pbtn jc-active">Daily (24h)</button>
      <button type="button" data-p="10080" class="jc-pbtn">Weekly</button>
    </div>
  </div>
  <div class="jc-grid">
    <div>
      <div class="jc-panel-head">
        <span class="jc-panel-title">Intended (cap the range)</span>
      </div>
      <div id="jc-chart-intended" class="jc-chart"></div>
    </div>
    <div>
      <div class="jc-panel-head">
        <span class="jc-panel-title">Claude Code (cap the result)</span>
      </div>
      <div id="jc-chart-actual" class="jc-chart"></div>
    </div>
  </div>
  <div id="jc-tip" style="display:none;position:absolute;pointer-events:none;background:#18181b;color:#fff;font-size:12px;padding:4px 8px;border-radius:4px;white-space:nowrap;box-shadow:0 2px 6px rgba(0,0,0,0.2);z-index:10;"></div>
</div>
<script>
(function () {
  var CAP = 30, period = 1440;
  var root = document.getElementById('jc-card');
  var elIntended = document.getElementById('jc-chart-intended');
  var elActual = document.getElementById('jc-chart-actual');
  var tip = document.getElementById('jc-tip');
  function computeDistributions(P) {
    var half = 0.5 * P, win = Math.min(half, CAP);
    var intended = [], actual = [];
    for (var m = 0; m < 30; m++) {
      intended.push(Math.max(0, Math.min(win, m + 1) - m) / win);
      actual.push(Math.max(0, Math.min(half, m + 1) - m) / half);
    }
    intended.push(0);
    actual.push(half > CAP ? (half - CAP) / half : 0);
    return { intended: intended, actual: actual, half: half };
  }
  function fmtPct(v) {
    var p = v * 100;
    if (p === 0) return '0%';
    if (p < 0.1) return p.toFixed(2) + '%';
    if (p < 10) return p.toFixed(1) + '%';
    return (Math.round(p * 10) / 10) + '%';
  }
  function renderBarChart(container, bins, yMax, color, isActual) {
    var W = Math.max(260, container.clientWidth || 340), H = 190;
    var ml = 38, mr = 10, mt = 22, mb = 28;
    var pw = W - ml - mr, ph = H - mt - mb, base = mt + ph;
    var n = bins.length, step = pw / n, barW = Math.max(3, step - 2);
    var yScale = function (v) { return base - (v / yMax) * ph; };
    var ticks = yMax >= 0.5 ? [0, 0.5, 1.0] : [0, yMax / 2, yMax];
    var s = '<svg viewBox="0 0 ' + W + ' ' + H + '">';
    ticks.forEach(function (t) {
      var y = yScale(t);
      s += '<line x1="' + ml + '" x2="' + (W - mr) + '" y1="' + y.toFixed(1) + '" y2="' + y.toFixed(1) + '" stroke="#e4e4e7" stroke-width="1"/>';
      s += '<text x="' + (ml - 6) + '" y="' + (y + 4).toFixed(1) + '" text-anchor="end">' + Math.round(t * 100) + '%</text>';
    });
    s += '<line x1="' + ml + '" x2="' + (W - mr) + '" y1="' + base + '" y2="' + base + '" stroke="#a1a1aa" stroke-width="1"/>';
    for (var i = 0; i < n; i++) {
      var v = bins[i], x = ml + i * step + (step - barW) / 2;
      var h = v > 0 ? Math.max(1.5, (v / yMax) * ph) : 0, y = base - h;
      var fill = (isActual && i === 30 && v > 0) ? '#dc2626' : color;
      var label = i === 30 ? 'exactly +30:00' : '+' + i + '–' + (i + 1) + 'm';
      var series = isActual ? 'Claude Code' : 'Intended';
      if (h > 0) s += '<rect x="' + x.toFixed(1) + '" y="' + y.toFixed(1) + '" width="' + barW.toFixed(1) + '" height="' + h.toFixed(1) + '" rx="1.5" fill="' + fill + '" data-label="' + label + '" data-pct="' + fmtPct(v) + '" data-series="' + series + '" style="cursor:pointer"/>';
      s += '<rect x="' + (ml + i * step).toFixed(1) + '" y="' + mt + '" width="' + step.toFixed(1) + '" height="' + ph + '" fill="transparent" data-label="' + label + '" data-pct="' + fmtPct(v) + '" data-series="' + series + '" style="cursor:pointer"/>';
    }
    var peak = Math.max.apply(null, bins);
    if (isActual && bins[30] > 0.01) {
      var sx = ml + 30 * step + step / 2, sy = yScale(bins[30]) - 6;
      s += '<text class="jc-val" x="' + Math.min(W - mr, sx).toFixed(1) + '" y="' + Math.max(13, sy).toFixed(1) + '" text-anchor="end">' + fmtPct(bins[30]) + ' at +30:00</text>';
    } else if (!isActual) {
      var midX = ml + (bins[15] > 0 ? 15 : 7.5) * step;
      s += '<text class="jc-val" x="' + midX.toFixed(1) + '" y="' + Math.max(13, yScale(peak) - 6).toFixed(1) + '" text-anchor="middle">' + fmtPct(peak) + ' / min (flat)</text>';
    } else {
      var midX2 = ml + (bins[15] > 0 ? 15 : 7.5) * step;
      s += '<text class="jc-val" x="' + midX2.toFixed(1) + '" y="' + Math.max(13, yScale(peak) - 6).toFixed(1) + '" text-anchor="middle">Identical (no cap hit)</text>';
    }
    [0, 10, 20, 30].forEach(function (m) {
      var tx = ml + m * step + step / 2, lbl = m === 30 ? '=30m' : '+' + m + 'm';
      s += '<line x1="' + tx.toFixed(1) + '" x2="' + tx.toFixed(1) + '" y1="' + base + '" y2="' + (base + 4) + '" stroke="#a1a1aa"/>';
      s += '<text x="' + tx.toFixed(1) + '" y="' + (H - 7) + '" text-anchor="' + (m === 30 ? 'end' : 'middle') + '">' + lbl + '</text>';
    });
    s += '</svg>';
    container.innerHTML = s;
  }
  function draw() {
    var d = computeDistributions(period);
    var maxVal = Math.max.apply(null, d.intended.concat(d.actual));
    var yMax = maxVal > 0.25 ? 1.0 : Math.max(0.10, Math.ceil(maxVal * 10) / 10);
    renderBarChart(elIntended, d.intended, yMax, '#0d9488', false);
    renderBarChart(elActual, d.actual, yMax, '#d97706', true);
  }
  var btns = root.querySelectorAll('.jc-pbtn');
  btns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      period = Number(btn.getAttribute('data-p'));
      btns.forEach(function (b) { b.classList.toggle('jc-active', b === btn); });
      draw();
    });
  });
  root.addEventListener('pointermove', function (e) {
    var t = e.target;
    if (!t || !t.getAttribute || !t.getAttribute('data-label')) { tip.style.display = 'none'; return; }
    tip.textContent = t.getAttribute('data-label') + ': ' + t.getAttribute('data-pct');
    tip.style.display = 'block';
    var r = root.getBoundingClientRect();
    var left = e.clientX - r.left + 12;
    if (left + tip.offsetWidth > r.width - 8) left = e.clientX - r.left - tip.offsetWidth - 12;
    tip.style.left = left + 'px';
    tip.style.top = (e.clientY - r.top - 28) + 'px';
  });
  root.addEventListener('pointerleave', function () { tip.style.display = 'none'; });
  window.addEventListener('resize', draw);
  draw();
})();
</script>
{{</rawhtml>}}

**Verdict: slop.**

My first reaction after seeing that was disbelief. _Surely_ if it were true, it would have been spotted by now. In practice, it turns out `CronCreate` returns the time at which the job will fire, _including the jitter_, so Claude knows to fix it without mentioning the problem to the user. And by fixing the problem, I mean "purposefully scheduling the job with a 30-minute offset so that it lands at the right time".

And Claude itself wasn't always aware of the problem. After looking through my sessions, it appears that the tool started returning the actual time around October 14. I found a session back in September when Claude was planning to give me a brief before a 12:30 meeting. It scheduled the task for 12:03 to have a comfortable margin, but the jitter ended up pushing it back to 12:33, missing the mark. Ok Claude, this one wasn't on you.


{{<image classes="fancybox center" src="/images/2026-12-29-client-side-load-spreading-claude-code-4.png" >}}