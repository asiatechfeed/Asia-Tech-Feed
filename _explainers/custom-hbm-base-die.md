---
title: "Custom HBM Base Dies: Who Really Controls AI Memory"
tags: [AI, Semiconductor]
date: 2026-12-01
author: "Colin Tan"
excerpt: "The base die sits at the bottom of every HBM stack. HBM4 moves it onto 5nm and 3nm logic processes, and hyperscalers are stepping in to customise it — turning a commodity memory module into a proprietary weapon."
---

<p class="xp-lede">The base die sits at the bottom of every HBM stack. For a decade, memory makers owned it completely. That is changing. HBM4, arriving in volume this year, moves the base die onto advanced logic processes&#8212;5nm, then 3nm&#8212;where only leading logic foundries can manufacture it. With HBM4E, the design rights are shifting too. Hyperscalers are stepping in to customise the base die for their own AI chips, turning a commodity memory module into a proprietary competitive weapon.</p>

<div class="xp-two-col">
  <div>
    <p><b>Who used to own the stack.</b> Through HBM3E, SK Hynix, Samsung, and Micron controlled every layer of an HBM module&#8212;the stacked DRAM dies, the through-silicon via (TSV) interconnects, and the base logic die at the bottom. The base die was manufactured in-house or at mature logic fabs comfortably within memory makers&#8217; domain. That integration was an advantage: a single vendor coordinated the entire electrical interface between DRAM and host chip, keeping design responsibility undivided.</p>
    <p>The new reality is messier. HBM4&#8217;s 2,048-bit interface and demand for lower operating voltage&#8212;0.75&#8211;0.8V versus 1.1V in HBM3E&#8212;pushed the base die onto N5 or N3P processes. Neither Samsung Memory nor SK Hynix makes those nodes at scale. TSMC does. For HBM4, the foundry now manufactures the base die even on standard, non-custom versions.</p>
  </div>
  <div>
    <p><b>What moves with HBM4E and C-HBM4E.</b> The standard HBM4E spec raises per-pin speed to 12 GT/s, lifting peak bandwidth per stack to roughly 3 TB/s&#8212;2.5 times HBM3E at comparable power, according to GUC, which taped out an HBM4 PHY on TSMC N3P in March 2025. TSMC presented a roadmap at its European OIP forum in November 2025 for a further variant: C-HBM4E, or custom HBM4E, which keeps standard JEDEC-compliant DRAM layers but opens the base die to full customisation by the buyer.</p>
    <p>In a C-HBM4E stack, the memory maker supplies the DRAM layers and the TSV PHY interface IP. TSMC on N3P manufactures the base die. But the design of that die can originate from a hyperscaler or design house rather than the memory maker. Semiconductor Engineering confirmed this in August 2026, noting the arrangement is &#8220;largely intended for hyperscalers&#8221; that need memory controllers tuned for narrow AI workloads.</p>
  </div>
</div>

<figure class="xp-exhibit">
  <div class="xp-exhibit-pill">EXHIBIT 1</div>
  <h3>HBM stack ownership has fractured: the base die is now a contested asset</h3>
  <p class="xp-exhibit-sub">Who controls each layer of the HBM stack across three generations; colour denotes the controlling entity at design and manufacture level</p>

  <svg viewBox="0 0 720 242" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Three-panel stack diagram showing ownership of each HBM layer across HBM3E, HBM4, and C-HBM4E generations">

    <line x1="240" y1="8" x2="240" y2="204" stroke="#D8DEE6" stroke-width="1.2"/>
    <line x1="480" y1="8" x2="480" y2="204" stroke="#D8DEE6" stroke-width="1.2"/>

    <rect x="2" y="2" width="236" height="236" fill="rgba(248,249,251,0.5)" rx="1"/>
    <text x="120" y="23" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="12" fill="#0A2240">HBM3E</text>
    <text x="120" y="37" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9.5" fill="#5B6675">All layers: Memory Maker</text>

    <rect x="24" y="49" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="120" y="64" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 4</text>

    <rect x="24" y="76" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="120" y="91" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 3</text>

    <rect x="24" y="103" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="120" y="118" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 2</text>

    <rect x="24" y="130" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="120" y="145" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 1</text>

    <rect x="24" y="157" width="192" height="38" fill="#008E8E" rx="1"/>
    <text x="120" y="174" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="8.5" fill="#fff">Base Die</text>
    <text x="120" y="187" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#CCF0F0">Memory Maker (mature node)</text>

    <text x="120" y="216" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9.5" fill="#00A6A6">Single vendor, full control</text>

    <rect x="242" y="2" width="236" height="236" fill="rgba(238,242,247,0.5)" rx="1"/>
    <text x="360" y="23" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="12" fill="#0A2240">HBM4</text>
    <text x="360" y="37" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9.5" fill="#5B6675">Base die migrates to TSMC N5</text>

    <rect x="264" y="49" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="360" y="64" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 4</text>

    <rect x="264" y="76" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="360" y="91" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 3</text>

    <rect x="264" y="103" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="360" y="118" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 2</text>

    <rect x="264" y="130" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="360" y="145" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 1</text>

    <rect x="264" y="157" width="192" height="38" fill="#0A2240" rx="1"/>
    <text x="360" y="174" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="8.5" fill="#fff">Base Die &#8212; TSMC N5</text>
    <text x="360" y="187" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#9FB2CC">Logic foundry manufactures</text>

    <text x="360" y="216" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9.5" fill="#0A2240">Foundry now owns base die fab</text>

    <rect x="482" y="2" width="236" height="236" fill="rgba(242,98,15,0.03)" rx="1"/>
    <text x="600" y="23" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="12" fill="#F2620F">C-HBM4E</text>
    <text x="600" y="37" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9.5" fill="#5B6675">Hyperscaler designs &#183; TSMC N3P fabs</text>

    <rect x="504" y="49" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="600" y="64" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 4</text>

    <rect x="504" y="76" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="600" y="91" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 3</text>

    <rect x="504" y="103" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="600" y="118" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 2</text>

    <rect x="504" y="130" width="192" height="23" fill="#00A6A6" rx="1"/>
    <text x="600" y="145" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff">DRAM Die 1</text>

    <rect x="504" y="157" width="192" height="38" fill="#F2620F" rx="1"/>
    <text x="600" y="172" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="8.5" fill="#fff">Base Die &#8212; Custom Design</text>
    <text x="600" y="185" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#FFD0B8">Hyperscaler IP &#183; TSMC N3P fab</text>

    <text x="600" y="216" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9.5" fill="#F2620F">Hyperscaler controls base-die IP</text>

    <rect x="88" y="228" width="11" height="10" fill="#00A6A6"/>
    <text x="104" y="237" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#5B6675">Memory Maker (DRAM)</text>
    <rect x="308" y="228" width="11" height="10" fill="#0A2240"/>
    <text x="324" y="237" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#5B6675">Logic Foundry (Base Die)</text>
    <rect x="508" y="228" width="11" height="10" fill="#F2620F"/>
    <text x="524" y="237" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#5B6675">Hyperscaler Custom IP</text>

  </svg>
  <p class="xp-exhibit-source">Sources: Semiconductor Engineering, &#8220;How Will the Custom HBM Business Work?&#8221; (Aug 2026); TSMC OIP Forum (Nov 2025); Tom&#8217;s Hardware; Asia Tech Feed analysis</p>
</figure>

<div class="xp-two-col">
  <div>
    <p><b>Why hyperscalers want the base die.</b> Standard JEDEC specifications are designed by committee and move on 18-to-24-month cycles. A hyperscaler running a narrow AI workload&#8212;dense matrix multiplications on proprietary TPUs or NPUs&#8212;can extract significant gains by embedding the memory controller directly into the base die, optimised for that workload. Marvell&#8217;s custom cloud division is building exactly this: a single custom HBM offering designed to serve several hyperscaler clients&#8217; chips without each one designing from scratch.</p>
    <p>The constraint is cost and resource. Semiconductor Engineering estimated in August 2026 that fewer than 20 custom HBM projects per year are expected industry-wide, given the development investment required. Each project demands individual negotiation between memory maker, foundry, and customer. SK Hynix&#8217;s VP of package engineering acknowledged the firm is &#8220;resource-constrained.&#8221; Supply is sold out through 2027 regardless of which base-die variant a customer wants.</p>
  </div>
  <div>
    <p><b>What 2027 looks like.</b> Micron and TSMC are co-developing HBM4E base dies targeted for 2027, formalising a collaboration that positions TSMC as the central integrator for the highest-performance AI memory. Nvidia&#8217;s Rubin Ultra GPU is slated to ship with 1 TB of HBM4E&#8212;a stack requirement that makes base-die power efficiency a first-order design constraint. Cadence already offers an HBM4E PHY IP block supporting 12.8 GT/s, signalling that silicon for tape-out is available today.</p>
    <p>Counterpoint Research projects that HBM demand for AI server ASICs will grow 35 times by 2028. If even a tenth of that volume runs on custom base dies, the foundry logic revenue on those devices rivals or exceeds the memory maker&#8217;s margin on the DRAM layers. The power balance in AI memory has already begun to shift; the financial consequences will follow within 12 to 18 months.</p>
  </div>
</div>

<figure class="xp-exhibit">
  <div class="xp-exhibit-pill">EXHIBIT 2</div>
  <h3>HBM bandwidth per stack has tripled since 2020 &#8212; HBM4E breaks 3 TB/s</h3>
  <p class="xp-exhibit-sub">Peak bandwidth per single HBM stack (TB/s), from JEDEC specifications and confirmed vendor roadmaps; HBM4 and HBM4E values based on TSMC/GUC 2025&#8211;2026 announcements</p>

  <svg viewBox="0 0 720 282" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Bar chart showing HBM bandwidth per stack across five generations from HBM2E at 0.46 TB/s to HBM4E at 3.0 TB/s">

    <line x1="80" y1="41" x2="678" y2="41" stroke="#D8DEE6" stroke-width="1" stroke-dasharray="4,3"/>
    <line x1="80" y1="102" x2="678" y2="102" stroke="#D8DEE6" stroke-width="1" stroke-dasharray="4,3"/>
    <line x1="80" y1="163" x2="678" y2="163" stroke="#D8DEE6" stroke-width="1" stroke-dasharray="4,3"/>
    <line x1="80" y1="224" x2="678" y2="224" stroke="#D8DEE6" stroke-width="1"/>

    <text x="72" y="45" text-anchor="end" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10" fill="#5B6675">3.0</text>
    <text x="72" y="106" text-anchor="end" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10" fill="#5B6675">2.0</text>
    <text x="72" y="167" text-anchor="end" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10" fill="#5B6675">1.0</text>
    <text x="72" y="228" text-anchor="end" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10" fill="#5B6675">0</text>

    <text x="17" y="134" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9.5" fill="#5B6675" transform="rotate(-90,17,134)">TB/s per stack</text>

    <rect x="112" y="196" width="58" height="28" fill="#00A6A6" rx="2"/>
    <text x="141" y="192" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9" fill="#5B6675">0.46</text>

    <rect x="232" y="174" width="58" height="50" fill="#00A6A6" rx="2"/>
    <text x="261" y="170" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9" fill="#5B6675">0.82</text>

    <rect x="352" y="149" width="58" height="75" fill="#00A6A6" rx="2"/>
    <text x="381" y="145" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9" fill="#5B6675">1.23</text>

    <rect x="472" y="102" width="58" height="122" fill="#0A2240" rx="2"/>
    <text x="501" y="98" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9" font-weight="700" fill="#0A2240">2.0</text>

    <rect x="592" y="41" width="58" height="183" fill="#F2620F" rx="2"/>
    <text x="621" y="37" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9" font-weight="700" fill="#F2620F">3.0 TB/s</text>

    <text x="141" y="243" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10.5" fill="#5B6675">HBM2E</text>
    <text x="261" y="243" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10.5" fill="#5B6675">HBM3</text>
    <text x="381" y="243" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10.5" fill="#5B6675">HBM3E</text>
    <text x="501" y="243" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10.5" font-weight="700" fill="#0A2240">HBM4</text>
    <text x="621" y="243" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="10.5" font-weight="700" fill="#F2620F">HBM4E</text>

    <line x1="449" y1="256" x2="668" y2="256" stroke="#F2620F" stroke-width="1.5"/>
    <line x1="449" y1="251" x2="449" y2="257" stroke="#F2620F" stroke-width="1.5"/>
    <line x1="668" y1="251" x2="668" y2="257" stroke="#F2620F" stroke-width="1.5"/>
    <text x="558" y="270" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="9" fill="#F2620F">&#9650; Custom base-die era &#8212; logic foundry process</text>

  </svg>
  <p class="xp-exhibit-source">Sources: JEDEC HBM specifications; GUC/TSMC OIP Forum (Nov 2025); Cadence IP roadmap (2026); Tom&#8217;s Hardware; Asia Tech Feed analysis</p>
</figure>

<div class="xp-pull-quote">
  <p>&#8220;The base die is now a logic chip, priced as one. Memory makers still supply the DRAM, but the most valuable IP in the stack has migrated to the foundry and the hyperscaler&#8217;s design team.&#8221;</p>
  <cite>&#8212; Asia Tech Feed analysis, December 2026</cite>
</div>

<figure class="xp-exhibit">
  <div class="xp-exhibit-pill">EXHIBIT 3</div>
  <h3>The C-HBM4E value chain: a four-party ecosystem replaces the single-vendor model</h3>
  <p class="xp-exhibit-sub">Schematic flow for a custom HBM4E stack; roles and technology nodes as confirmed by TSMC, GUC, and Semiconductor Engineering (2025&#8211;2026)</p>

  <svg viewBox="0 0 720 178" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Flow diagram showing four parties in the C-HBM4E value chain: hyperscaler base-die design, TSMC N3P manufacture, memory maker DRAM stack, TSMC CoWoS assembly">

    <rect x="18" y="44" width="152" height="72" fill="#F2620F" rx="3"/>
    <text x="94" y="67" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9" fill="#ffffff" letter-spacing="0.07em">BASE DIE DESIGN</text>
    <text x="94" y="84" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#FFD0B8">Hyperscaler</text>
    <text x="94" y="98" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#FFD0B8">or Design House</text>

    <line x1="170" y1="80" x2="191" y2="80" stroke="#C8D4E0" stroke-width="2"/>
    <polygon points="186,76 194,80 186,84" fill="#C8D4E0"/>

    <rect x="196" y="44" width="152" height="72" fill="#0A2240" rx="3"/>
    <text x="272" y="67" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9" fill="#ffffff" letter-spacing="0.07em">BASE DIE FAB</text>
    <text x="272" y="84" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#9FB2CC">TSMC N3P (3nm-class)</text>
    <text x="272" y="98" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#9FB2CC">0.75&#8211;0.8V · 2&#215; power eff.</text>

    <line x1="348" y1="80" x2="369" y2="80" stroke="#C8D4E0" stroke-width="2"/>
    <polygon points="364,76 372,80 364,84" fill="#C8D4E0"/>

    <rect x="374" y="44" width="152" height="72" fill="#00A6A6" rx="3"/>
    <text x="450" y="67" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9" fill="#ffffff" letter-spacing="0.07em">DRAM STACK</text>
    <text x="450" y="84" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#CCF0F0">SK Hynix / Micron /</text>
    <text x="450" y="98" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#CCF0F0">Samsung + TSV PHY IP</text>

    <line x1="526" y1="80" x2="547" y2="80" stroke="#C8D4E0" stroke-width="2"/>
    <polygon points="542,76 550,80 542,84" fill="#C8D4E0"/>

    <rect x="552" y="44" width="150" height="72" fill="#E8A33D" rx="3"/>
    <text x="627" y="67" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-weight="700" font-size="9" fill="#ffffff" letter-spacing="0.07em">ASSEMBLY &amp; TEST</text>
    <text x="627" y="84" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff8ea">TSMC CoWoS</text>
    <text x="627" y="98" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#fff8ea">Integration &amp; test</text>

    <text x="94" y="134" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" font-weight="700" fill="#F2620F">NEW: Hyperscaler IP</text>
    <text x="94" y="148" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#5B6675">&lt;20 projects/year est.</text>

    <text x="272" y="134" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" font-weight="700" fill="#0A2240">NEW: TSMC manufactures</text>
    <text x="272" y="148" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#5B6675">replaces memory-co logic fab</text>

    <text x="450" y="134" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" font-weight="700" fill="#00A6A6">Memory co. retains DRAM</text>
    <text x="450" y="148" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#5B6675">loses base-die revenue</text>

    <text x="627" y="134" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" font-weight="700" fill="#B87A2A">TSMC end-to-end</text>
    <text x="627" y="148" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8" fill="#5B6675">base die + CoWoS assembly</text>

    <text x="360" y="170" text-anchor="middle" font-family="'Helvetica Neue',Arial,sans-serif" font-size="8.5" fill="#5B6675" font-style="italic">Output: custom HBM4E stack &#8594; AI accelerator (Nvidia Rubin Ultra, hyperscaler ASIC)</text>

  </svg>
  <p class="xp-exhibit-source">Sources: TSMC OIP Forum (Nov 2025); Semiconductor Engineering (Aug 2026); GUC N3P tape-out (Q1 2026); Micron&#8211;TSMC HBM4E collaboration announcement; Asia Tech Feed analysis</p>
</figure>

<div class="xp-callout">
  <div class="xp-callout-label">Market Signal</div>
  <p>HBM suppliers are reported to be sold out through 2027. That supply tightness means custom HBM base-die programmes carry a compounding strategic value: not only do they deliver a performance advantage unavailable on the spot market, they lock in foundry capacity ahead of the 35&#215; ASIC demand wave Counterpoint Research projects through 2028. Hyperscalers that commit early to custom HBM4E are pre-buying a performance moat. Those that do not will be waiting in the same queue as everyone else&#8212;at the same 12.8 GT/s standard-spec ceiling.</p>
</div>

<div class="xp-author-bio">
  <div class="xp-author-name">Colin Tan &#8212; Editor, Asia Tech Feed</div>
  <p>Colin Tan covers semiconductor supply chains, AI infrastructure, and advanced packaging for asiatechfeed.com. He has tracked Asia&#8217;s chipmaking industry for more than a decade and writes the site&#8217;s Explainer series on emerging process and packaging technologies. Reach him at <a href="mailto:colin.tan@asiatechfeed.com" style="color:#00A6A6">colin.tan@asiatechfeed.com</a>.</p>
</div>

</div><div class="xp-footer-grid">
  <div class="xp-key-numbers">
    <div class="xp-kn-label">Key Numbers</div>
    <div class="xp-kn-item">
      <div class="xp-kn-val">35&#215;</div>
      <div class="xp-kn-desc">HBM demand growth for AI ASICs by 2028 (Counterpoint Research)</div>
    </div>
    <div class="xp-kn-item">
      <div class="xp-kn-val">3nm</div>
      <div class="xp-kn-desc">TSMC base-die node for C-HBM4E (N3P process class)</div>
    </div>
    <div class="xp-kn-item">
      <div class="xp-kn-val">2.5&#215;</div>
      <div class="xp-kn-desc">Bandwidth improvement, HBM4E vs HBM3E (GUC, Nov 2025)</div>
    </div>
    <div class="xp-kn-item">
      <div class="xp-kn-val">12.8</div>
      <div class="xp-kn-desc">GT/s peak HBM4E per-pin speed (Cadence PHY IP, 2026)</div>
    </div>
    <div class="xp-kn-item">
      <div class="xp-kn-val">&lt;20</div>
      <div class="xp-kn-desc">Custom HBM projects expected per year industry-wide (SemiEngineering, 2026)</div>
    </div>
  </div>
  <div class="xp-related">
    <div class="xp-related-label">Related Coverage</div>
    <div class="xp-related-item">
      <div class="xp-related-tag">PROCESS TECH</div>
      <h4>What is Gate-All-Around (GAA) &#8212; and why the transistor just changed for the first time in a decade?</h4>
      <p>How the nanosheet geometry underpinning TSMC N2 solves the leakage limits FinFET hit below 3nm &#8212; and what it means for chip economics at Samsung and Intel.</p>
    </div>
    <div class="xp-related-item">
      <div class="xp-related-tag">PACKAGING</div>
      <h4>Chiplets and disaggregation: the new economics of silicon</h4>
      <p>Why AMD, Intel, and Apple are building processors from smaller modular dies &#8212; and how CoWoS and FOVEROS enable the transition from monolithic chips.</p>
    </div>
    <div class="xp-related-item">
      <div class="xp-related-tag">INFRASTRUCTURE</div>
      <h4>Special Report: Asia Semiconductor Outlook 2026&#8211;2027</h4>
      <p>Capacity, geopolitics, and the AI demand wave: our annual deep-dive across TSMC, Samsung, SK Hynix, and Micron as the HBM4 ramp accelerates.</p>
    </div>
  </div>
</div>

<footer class="page-footer">
  <span>&#169; 2026 Asia Tech Feed &#183; <a href="https://asiatechfeed.com">asiatechfeed.com</a></span>
  <span>colin.tan@asiatechfeed.com &#183; All rights reserved</span>
</footer>

</article>
</body>
</html>
