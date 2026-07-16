---
theme: tahta
themeConfig:
  variant: editorial
  accent: '#1a3c34'
title: Data-Driven Digital Communications at GGC
info: |
  From Connected Dashboards to Connected Decisions
drawings:
  persist: false
transition: fade
duration: 35min

---

<br>

From Connected Dashboards to Connected Decisions

<br>

Jarrett Bonner, Web Application Developer 

Digital Communications Team Retreat

:: notes::
Good morning. Today is about connecting the dots. We've spent the last year building individual Data Studio dashboards — for web analytics, social media, media publications, advertising, and enrollment data. We have the infrastructure. Now we need to connect these dashboards to decisions. That's what this presentation is about.

---
layout: default
transition: slide-up
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 24px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">Agenda</div>
</div>

<div class="grid grid-cols-2 gap-3">
<div style="padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; display: flex; gap: 16px; align-items: flex-start;">
<div style="font-size: 2rem; font-weight: 700; color: var(--tahta-accent); line-height: 1; opacity: 0.6;">01</div>
<div>
<div style="font-weight: 700;">UGA Deep Dive</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">How CVIOG built a centralized analytics ecosystem serving 26 USG institutions</div>
</div>
</div>
<div style="padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; display: flex; gap: 16px; align-items: flex-start;">
<div style="font-size: 2rem; font-weight: 700; color: var(--tahta-accent); line-height: 1; opacity: 0.6;">02</div>
<div>
<div style="font-weight: 700;">GGC's Current State</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">Our five Data Studio dashboards and what they tell us</div>
</div>
</div>
<div style="padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; display: flex; gap: 16px; align-items: flex-start;">
<div style="font-size: 2rem; font-weight: 700; color: var(--tahta-accent); line-height: 1; opacity: 0.6;">03</div>
<div>
<div style="font-weight: 700;">The Gap</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">Where we are vs. where we need to be in data-driven decision making</div>
</div>
</div>
<div style="padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; display: flex; gap: 16px; align-items: flex-start;">
<div style="font-size: 2rem; font-weight: 700; color: var(--tahta-accent); line-height: 1; opacity: 0.6;">04</div>
<div>
<div style="font-weight: 700;">The Framework</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">A unified decision model connecting all five functional areas</div>
</div>
</div>
<div style="padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; display: flex; gap: 16px; align-items: flex-start;">
<div style="font-size: 2rem; font-weight: 700; color: var(--tahta-accent); line-height: 1; opacity: 0.6;">05</div>
<div>
<div style="font-weight: 700;">Element451</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">How our incoming CRM closes the loop between content and enrollment</div>
</div>
</div>
<div style="padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; display: flex; gap: 16px; align-items: flex-start;">
<div style="font-size: 2rem; font-weight: 700; color: var(--tahta-accent); line-height: 1; opacity: 0.6;">06</div>
<div>
<div style="font-weight: 700;">Operations</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">A repeatable framework for every campaign, every channel</div>
</div>
</div>
</div>

<br>

<div class="text-center mt-4">
  <em>&ldquo;Dashboards built. Now let's connect them to decisions.&rdquo;</em>
</div>

:: notes::
This is our current analytics ecosystem. Five dashboards, five functional areas, all in Data Studio. We also have an exciting new capability on the horizon — Element451 — which I'll cover shortly. Today's agenda: first, we'll look at how UGA built a centralized analytics model that serves 26 campuses. Then we'll map that to what we've built at GGC. Finally, we'll discuss how to move from having dashboards to making decisions with them.

---
layout: default
transition: slide-left
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">UGA's Analytics Ecosystem: CVIOG Deep Dive</div>
</div>

<div style="display: grid; grid-template-columns: 2fr 3fr; gap: 16px;">

<div style="display: flex; flex-direction: column; gap: 12px;">

<div style="padding: 14px;">
<div style="font-weight: 700; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.05em; color: #00704a; margin-bottom: 10px;">Data Sources</div>
<div style="display: flex; gap: 8px; flex-wrap: wrap;">
<span style="padding: 6px 14px; border: 1px solid #00704a; border-radius: 20px; font-size: 0.85rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08);">USG Institutional Reporting</span>
<span style="padding: 6px 14px; border: 1px solid #00704a; border-radius: 20px; font-size: 0.85rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08);">State Agencies Statistics</span>
<span style="padding: 6px 14px; border: 1px solid #00704a; border-radius: 20px; font-size: 0.85rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08);">Public Datasets</span>
</div>
</div>

<div style="padding: 14px;">
<div style="font-weight: 700; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.05em; color: #00704a; margin-bottom: 10px;">Stakeholder Outputs</div>
<div style="display: flex; gap: 8px; flex-wrap: wrap;">
<span style="padding: 6px 14px; border: 1px solid #00704a; border-radius: 20px; font-size: 0.85rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08);">USG System Office</span>
<span style="padding: 6px 14px; border: 1px solid #00704a; border-radius: 20px; font-size: 0.85rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08);">Individual Institutions</span>
<span style="padding: 6px 14px; border: 1px solid #00704a; border-radius: 20px; font-size: 0.85rem; box-shadow: 0 1px 3px rgba(0,0,0,0.08);">Public / Policymakers</span>
</div>
</div>

</div>

<div style="display: flex; flex-direction: column; gap: 10px;">
<div style="font-weight: 700; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.05em; color: #00704a; margin-bottom: 2px;">CVIOG Data Services</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 8px; height: 8px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 6px;"></div>
<div>
<strong style="font-size: 0.9rem;">Qlik Portal</strong><br>
<span style="font-size: 0.8rem;">System-wide: Enrollment, CCG, Program Review, Market Share, Adult Learners, IPEDS</span>
</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 8px; height: 8px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 6px;"></div>
<div>
<strong style="font-size: 0.9rem;">GeorgiaData Portal</strong><br>
<span style="font-size: 0.8rem;">Public: 10 topic areas across 159 Georgia counties</span>
</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 8px; height: 8px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 6px;"></div>
<div>
<strong style="font-size: 0.9rem;">Custom Institutional Tools</strong><br>
<span style="font-size: 0.8rem;">Enrollment Tracker, Admissions Tracker, Course Performance, Retention Comparison</span>
</div>
</div>
</div>

</div>

<div class="mt-4" style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px;">
<div v-click class="animate-pulse" style="text-align: center;">
<div style="font-size: 1.3rem; font-weight: 700; color: var(--tahta-accent); line-height: 1.2;">26</div>
<div style="font-size: 0.7rem; color: #666; margin-top: 2px;">USG institutions served from one team</div>
</div>
<div v-click class="animate-pulse" style="text-align: center;">
<div style="font-size: 1.3rem; font-weight: 700; color: var(--tahta-accent); line-height: 1.2;">10+</div>
<div style="font-size: 0.7rem; color: #666; margin-top: 2px;">Topic areas on GeorgiaData.org</div>
</div>
<div v-click class="animate-pulse" style="text-align: center;">
<div style="font-size: 1.3rem; font-weight: 700; color: var(--tahta-accent); line-height: 1.2;">Custom</div>
<div style="font-size: 0.7rem; color: #666; margin-top: 2px;">Apps built per institution need</div>
</div>
<div v-click class="animate-pulse" style="text-align: center;">
<div style="font-size: 1.3rem; font-weight: 700; color: var(--tahta-accent); line-height: 1.2;">10-yr</div>
<div style="font-size: 0.75rem; color: #666; margin-top: 2px;">Projections, policy analysis, ML</div>
</div>
</div>

:: notes::
The Carl Vinson Institute of Government at UGA runs what is essentially a shared-service analytics operation for the entire University System. They manage the USG Qlik Data Analytics Portal — which includes apps for semester enrollment, Complete College Georgia metrics, program review, market share analysis, and more. They also run GeorgiaData.org, a public portal consolidating data across 10 major topic areas — economics, education, labor, health, population — serving all 159 Georgia counties. Critically, they build custom analytics tools for individual institutions: enrollment trackers, admissions trackers, course performance dashboards, retention comparison tools. And they offer statistical consulting for things like 10-year enrollment projections and policy analysis. This is a model we can learn from — not because we need to replicate UGA's scale, but because the philosophy scales: centralize data once, serve multiple functions from it.

---
layout: default
transition: slide-right
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">UGA vs. GGC: What We Share, What We Built</div>
</div>

<div class="grid grid-cols-2 mt-4">
<div style="padding-right: 48px;">
<div style="font-weight: 700; font-size: 1rem; color: #00704a; margin-bottom: 14px;">UGA's Model</div>
<div style="display: flex; flex-direction: column; gap: 10px;">
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>CVIOG central team serves 26 campuses</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>Qlik Portal for system-wide data</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>GeorgiaData for public transparency</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>Custom apps per institution</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>Statistical consulting (10yr projections, policy analysis)</div>
</div>
</div>
</div>

<div style="border-left: 1px solid #ddd; padding-left: 48px;">
<div style="font-weight: 700; font-size: 1rem; color: #00704a; margin-bottom: 14px;">GGC's Parallel</div>
<div style="display: flex; flex-direction: column; gap: 10px;">
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>Digital Communications team serves all GGC units</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>Qlik enrollment data imported into Data Studio via Excel</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>GA4 + Media + Social + Ads dashboards in Data Studio</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>Custom Data Studio views per functional area</div>
</div>
<div style="display: flex; gap: 10px; align-items: flex-start;">
<div style="width: 6px; height: 6px; border-radius: 50%; background: #00704a; flex-shrink: 0; margin-top: 7px;"></div>
<div>In-house analytics expertise driving campaign decisions</div>
</div>
</div>
</div>
</div>

<div class="text-center mt-6">
  <em>&ldquo;Same philosophy, adapted to our scale.&rdquo;</em>
</div>

:: notes::
Here's the key insight: GGC is already following the same model as UGA, just at our scale. UGA's CVIOG serves 26 campuses with a centralized team. Our digital communications team serves all of GGC. UGA uses the USG Qlik Portal — we import that same Qlik enrollment data into Data Studio. UGA builds custom apps per institution — we've built custom dashboards per functional area. The philosophy is identical. The difference is that UGA has been doing it for a decade. We've been building ours over the past year — and we already have a strong foundation.

---
layout: default
transition: slide-up
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">Current Dashboard Ecosystem</div>
</div>

<div class="grid grid-cols-2 gap-3 mt-4">
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-globe inline-block align-middle" style="margin-right: 4px;"></span> Web Services</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Data Studio • GA4, UTM tags, CMS</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(34, 197, 94, 0.1); color: #22c55e; font-weight: 600;"><span class="i-carbon-checkmark inline-block" style="margin-right: 2px;"></span> Dashboard live</span></div>
</div>
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-rss inline-block align-middle" style="margin-right: 4px;"></span> Media Publications</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Data Studio • Publication metrics</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(34, 197, 94, 0.1); color: #22c55e; font-weight: 600;"><span class="i-carbon-checkmark inline-block" style="margin-right: 2px;"></span> Dashboard live</span></div>
</div>
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-share inline-block align-middle" style="margin-right: 4px;"></span> Social Media</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Data Studio • 6 channels tracked</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(34, 197, 94, 0.1); color: #22c55e; font-weight: 600;"><span class="i-carbon-checkmark inline-block" style="margin-right: 2px;"></span> Dashboard live</span></div>
</div>
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-bullhorn inline-block align-middle" style="margin-right: 4px;"></span> Brand (Ads)</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Data Studio • Ad platforms, brand</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(34, 197, 94, 0.1); color: #22c55e; font-weight: 600;"><span class="i-carbon-checkmark inline-block" style="margin-right: 2px;"></span> Dashboard live</span></div>
</div>
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-analytics inline-block align-middle" style="margin-right: 4px;"></span> Enrollment &amp; Retention</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Data Studio • Qlik data (via Excel)</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(34, 197, 94, 0.1); color: #22c55e; font-weight: 600;"><span class="i-carbon-checkmark inline-block" style="margin-right: 2px;"></span> Dashboard live</span></div>
</div>
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-collaborate inline-block align-middle" style="margin-right: 4px;"></span> Community Engagement</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Event RSVPs, surveys, outreach</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(234, 179, 8, 0.1); color: #eab308; font-weight: 600;"><span class="i-carbon-tools inline-block" style="margin-right: 2px;"></span> In Development</span></div>
</div>
<div v-click style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px;">
<div style="font-weight: 700;"><span class="i-carbon-rocket inline-block align-middle" style="margin-right: 4px;"></span> Prospect Journey — Element451</div>
<div style="font-size: 0.85rem; color: #666; margin-top: 4px;">Campaign attribution, applicant sourcing, funnel analytics</div>
<div style="margin-top: 8px;"><span style="display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 0.75rem; background: rgba(59, 130, 246, 0.1); color: #3b82f6; font-weight: 600;"><span class="i-carbon-migrate inline-block" style="margin-right: 2px;"></span> Migration in progress</span></div>
</div>
</div>

:: notes::
Let's take stock of where we are. Every primary functional area has a live Data Studio dashboard — web, media publications, social, advertising and brand, and enrollment via Qlik data. We've built a substantial analytics infrastructure. Community engagement is an opportunity we haven't fully addressed yet. And Element451 — which GGC is currently migrating to — will add a completely new capability: connecting our digital content directly to enrollment outcomes. I'll cover Element451 in detail shortly.

---
layout: default
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">The Gap: From Data Infrastructure to Decision Infrastructure</div>
</div>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 24px;">

<div>
<div style="font-weight: 700; font-size: 0.85rem; color: #00704a; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 12px;">Established</div>
<div style="display: flex; flex-direction: column; gap: 10px;">
<div style="display: flex; align-items: center; gap: 14px; padding: 12px 16px; border: 2px solid #00704a; border-radius: 8px;">
<div style="width: 36px; height: 36px; border-radius: 50%; background: #00704a; display: flex; align-items: center; justify-content: center; flex-shrink: 0;"><span class="i-carbon-checkmark inline-block" style="color: white; font-size: 18px;"></span></div>
<div>
<div style="font-weight: 700; font-size: 0.9rem;">COLLECT</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 2px;">Automated pipelines for most sources</div>
</div>
</div>
<div style="display: flex; align-items: center; gap: 14px; padding: 12px 16px; border: 2px solid #00704a; border-radius: 8px;">
<div style="width: 36px; height: 36px; border-radius: 50%; background: #00704a; display: flex; align-items: center; justify-content: center; flex-shrink: 0;"><span class="i-carbon-checkmark inline-block" style="color: white; font-size: 18px;"></span></div>
<div>
<div style="font-weight: 700; font-size: 0.9rem;">VISUALIZE</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 2px;">Five live Data Studio dashboards</div>
</div>
</div>
</div>
</div>

<div>
<div style="font-weight: 700; font-size: 0.85rem; color: #eab308; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 12px;">Needs Work</div>
<div style="display: flex; flex-direction: column; gap: 10px;">
<div class="animate-pulse" style="display: flex; align-items: center; gap: 14px; padding: 12px 16px; border: 2px dashed #eab308; border-radius: 8px; background: rgba(234, 179, 8, 0.04);">
<div style="width: 36px; height: 36px; border-radius: 50%; border: 2px solid #eab308; display: flex; align-items: center; justify-content: center; color: #eab308; font-size: 16px; flex-shrink: 0;">→</div>
<div>
<div style="font-weight: 700; font-size: 0.9rem;">ANALYZE</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 2px;">Dashboards viewed independently, not cross-referenced</div>
</div>
</div>
<div class="animate-pulse" style="display: flex; align-items: center; gap: 14px; padding: 12px 16px; border: 2px dashed #eab308; border-radius: 8px; background: rgba(234, 179, 8, 0.04);">
<div style="width: 36px; height: 36px; border-radius: 50%; border: 2px solid #eab308; display: flex; align-items: center; justify-content: center; color: #eab308; font-size: 16px; flex-shrink: 0;">→</div>
<div>
<div style="font-weight: 700; font-size: 0.9rem;">DECIDE</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 2px;">No formal link between dashboard insight and operational action</div>
</div>
</div>
<div class="animate-pulse" style="display: flex; align-items: center; gap: 14px; padding: 12px 16px; border: 2px dashed #eab308; border-radius: 8px; background: rgba(234, 179, 8, 0.04);">
<div style="width: 36px; height: 36px; border-radius: 50%; border: 2px solid #eab308; display: flex; align-items: center; justify-content: center; color: #eab308; font-size: 16px; flex-shrink: 0;">→</div>
<div>
<div style="font-weight: 700; font-size: 0.9rem;">ACT</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 2px;">Actions taken but not systematically tied back to data</div>
</div>
</div>
</div>
</div>

</div>

<div class="mt-8 text-center">
<em>&ldquo;We have the data infrastructure. The next evolution is the decision infrastructure.&rdquo;</em>
</div>

:: notes::
This slide is honest about where we are. We're strong on collection and visualization — automated data pipelines feeding five Data Studio dashboards. But we have a gap in the middle of the cycle. Dashboards are viewed independently rather than cross-referenced. There's no formal mechanism that says 'when the data shows X, we do Y.' And while we take action on campaigns, we don't systematically track whether those actions addressed what the data was telling us. The good news: this is a process gap, not a technology gap. We don't need new tools. We need to connect the stages we already have.

---
layout: default
transition: slide-left
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">The Unified Decision Framework</div>
</div>

<div class="mt-4">
<div style="background: #00704a; border-radius: 12px; padding: 24px; text-align: center; color: white; box-shadow: 0 4px 16px rgba(0, 112, 74, 0.2);">
<div style="font-size: 1.2rem; font-weight: 700; letter-spacing: 0.05em;">DATA STUDIO ECOSYSTEM</div>
<div style="font-size: 0.85rem; opacity: 0.8; margin-top: 4px;">One data foundation powering every functional dashboard</div>
</div>

<div style="display: flex; gap: 12px;">

<div style="flex: 1; display: flex; flex-direction: column; align-items: center;">
<div style="width: 2px; height: 20px; background: #e5e7eb; flex-shrink: 0;"></div>
<div style="width: 100%; padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 1.5rem; color: #00704a;"><span class="i-carbon-globe inline-block"></span></div>
<div style="font-weight: 600; margin-top: 6px; color: #1a3c34;">Web Services</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">GA4, UTM tags, CMS</div>
</div>
<div style="width: 2px; height: 16px; background: #e5e7eb; flex-shrink: 0;"></div>
<div style="width: 100%; padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 1.5rem; color: #00704a;"><span class="i-carbon-bullhorn inline-block"></span></div>
<div style="font-weight: 600; margin-top: 6px; color: #1a3c34;">Brand (Ads)</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">Ad platforms, brand metrics</div>
</div>
</div>

<div style="flex: 1; display: flex; flex-direction: column; align-items: center;">
<div style="width: 2px; height: 20px; background: #e5e7eb; flex-shrink: 0;"></div>
<div style="width: 100%; padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 1.5rem; color: #00704a;"><span class="i-carbon-rss inline-block"></span></div>
<div style="font-weight: 600; margin-top: 6px; color: #1a3c34;">Media Publications</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">Publication metrics &amp; performance</div>
</div>
<div style="width: 2px; height: 16px; background: #e5e7eb; flex-shrink: 0;"></div>
<div style="width: 100%; padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 1.5rem; color: #00704a;"><span class="i-carbon-analytics inline-block"></span></div>
<div style="font-weight: 600; margin-top: 6px; color: #1a3c34;">Enrollment &amp; Retention</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">Qlik data via Excel</div>
</div>
</div>

<div style="flex: 1; display: flex; flex-direction: column; align-items: center;">
<div style="width: 2px; height: 20px; background: #e5e7eb; flex-shrink: 0;"></div>
<div style="width: 100%; padding: 16px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 1.5rem; color: #00704a;"><span class="i-carbon-share inline-block"></span></div>
<div style="font-weight: 600; margin-top: 6px; color: #1a3c34;">Social Media</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">6 channels tracked</div>
</div>
<div style="width: 2px; height: 16px; background: #00704a; opacity: 0.25; flex-shrink: 0;"></div>
<div style="width: 100%; padding: 16px; border: 2px dashed #e5e7eb; border-radius: 8px; text-align: center; opacity: 0.7; background: white;">
<div style="font-size: 1.5rem; color: #00704a;"><span class="i-carbon-collaborate inline-block"></span></div>
<div style="font-weight: 600; margin-top: 6px; color: #1a3c34;">Community Engagement</div>
<div style="font-size: 0.8rem; color: #666; margin-top: 4px;">In development</div>
</div>
</div>

</div>
</div>

<div class="mt-6 text-center">
<em>&ldquo;Each dashboard serves its function. Together, they tell the full story.&rdquo;</em>
</div>

:: notes::
Here's the framework. Each functional area has its own dashboard — a dedicated view optimized for that team's needs. But they all connect to a shared Data Studio ecosystem. This means data from one area can inform decisions in another. Social engagement patterns can influence web content strategy. Enrollment data from Qlik can refine ad targeting. Media publication performance can guide community outreach. The goal isn't to merge everything into one monolithic dashboard — each team needs its own view. The goal is to make sure the insights can flow between them.

---
layout: default
transition: slide-up
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">From Data to Decision: A Deeper Dive</div>
</div>

<div class="mt-4" style="border: 1px solid #e5e7eb; border-radius: 10px; overflow: hidden; box-shadow: 0 2px 12px rgba(0,0,0,0.06);">
<table style="width: 100%; border-collapse: collapse; font-size: 0.68rem;">
<thead>
<tr style="background: #00704a; color: white;">
<th style="padding: 10px 12px; text-align: left; width: 14%;">Function</th>
<th style="padding: 10px 12px; text-align: left;">Example Data Point</th>
<th style="padding: 10px 12px; text-align: left;">Insight</th>
<th style="padding: 10px 12px; text-align: left;">Operational Decision</th>
</tr>
</thead>
<tbody>
<tr style="background: rgba(0, 112, 74, 0.04);">
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;"><strong><span class="i-carbon-globe inline-block align-middle" style="margin-right: 4px;"></span> Web</strong></td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">GA4 flow: Page X is top entry point for prospects</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Page X decides whether visitors explore further</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Optimize CTA, content, load time on Page X</td>
</tr>
<tr>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;"><strong><span class="i-carbon-rss inline-block align-middle" style="margin-right: 4px;"></span> Media</strong></td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Topic Y drives 3x more shares, longer sessions</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Audience has a clear content preference</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Prioritize Topic Y in editorial calendar</td>
</tr>
<tr style="background: rgba(0, 112, 74, 0.04);">
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;"><strong><span class="i-carbon-share inline-block align-middle" style="margin-right: 4px;"></span> Social</strong></td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Instagram: 12k+ followers, 8-17k monthly interactions</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Younger prospects prefer Instagram-first content</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Shift to Reels/Stories as primary format</td>
</tr>
<tr>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;"><strong><span class="i-carbon-bullhorn inline-block align-middle" style="margin-right: 4px;"></span> Brand (Ads)</strong></td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Paid search drives 40% of inquiries at lower CPA</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Search captures high-intent; social builds awareness</td>
<td style="padding: 10px 12px; border-bottom: 1px solid #e5e7eb;">Allocate search for conversion, social for awareness</td>
</tr>
<tr style="background: rgba(0, 112, 74, 0.04);">
<td style="padding: 10px 12px;"><strong><span class="i-carbon-collaborate inline-block align-middle" style="margin-right: 4px;"></span> Community</strong></td>
<td style="padding: 10px 12px;">First-gen students attend events at lower rates</td>
<td style="padding: 10px 12px;">Current outreach misses this segment</td>
<td style="padding: 10px 12px;">Targeted communications for first-gen students</td>
</tr>
</tbody>
</table>
</div>

<div class="mt-3" style="padding: 12px 16px; border: 1px solid #e5e7eb; border-radius: 8px; border-left: 3px solid #00704a; font-size: 0.8rem;">
<div style="font-weight: 700; margin-bottom: 4px;"><span class="i-carbon-rocket inline-block align-middle" style="margin-right: 4px;"></span> Element451: The Missing Link Between Content and Enrollment</div>
<div style="color: #666; margin-bottom: 8px;">AI-native CRM tracking every prospect interaction from first touch through enrollment — integrates with Data Studio.</div>
<div style="display: flex; gap: 6px; flex-wrap: wrap;">
<span style="padding: 3px 10px; background: rgba(0, 112, 74, 0.08); border-radius: 12px; font-size: 0.75rem;">Applicant Sourcing</span>
<span style="padding: 3px 10px; background: rgba(0, 112, 74, 0.08); border-radius: 12px; font-size: 0.75rem;">Funnel Analysis</span>
<span style="padding: 3px 10px; background: rgba(0, 112, 74, 0.08); border-radius: 12px; font-size: 0.75rem;">Event Metrics</span>
<span style="padding: 3px 10px; background: rgba(0, 112, 74, 0.08); border-radius: 12px; font-size: 0.75rem;">Bolt Insights</span>
<span style="padding: 3px 10px; background: rgba(0, 112, 74, 0.08); border-radius: 12px; font-size: 0.75rem;">Data Studio Integration</span>
</div>
</div>

:: notes::
Let's walk through each functional area and see what a data-informed decision actually looks like. The pattern is consistent: raw data point → insight about our audience → operational action. Now, the Element451 migration changes the game. Currently, our dashboards tell us what content performs well — high engagement, good click-through rates, strong page views. But they don't tell us if that content actually led to applications and enrollments. Element451 fills that gap. It's the bridge between digital engagement and institutional outcomes. Specifically, its Applicant Sourcing feature will show us exactly which of our campaigns drove actual applications. Its Event Metrics will tell us not just how many people registered, but which events produced the most enrolled students. And its Bolt Insights feature lets us ask natural language questions and get visual answers. The key takeaway: Element451 doesn't replace our Data Studio dashboards. It complements them. Our dashboards track engagement. Element451 tracks enrollment. Together, they tell the complete story.

---
layout: default
transition: slide-right
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">Our Audience at Large</div>
</div>

<div class="grid grid-cols-4 gap-3 mt-4">
<div style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">Instagram</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~12,600</div>
<div style="font-size: 0.75rem; color: #666;">8k-17k monthly interactions</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">+3.5% YTD</div>
</div>
<div style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">Facebook</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~25,800</div>
<div style="font-size: 0.75rem; color: #666;">98k monthly reach</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">+1.8% YTD</div>
</div>
<div style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">LinkedIn</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~41,500</div>
<div style="font-size: 0.75rem; color: #666;">1.7k monthly interactions</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">+3.7% YTD</div>
</div>
<div class="spotlight" style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">TikTok</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~1,750</div>
<div style="font-size: 0.75rem; color: #666;">30k-50k monthly views</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">+11.3% YTD</div>
</div>
<div class="spotlight" style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">YouTube</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~1,500</div>
<div style="font-size: 0.75rem; color: #666;">80+ hrs monthly watch time</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">+5.7% YTD</div>
</div>

<div style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">Threads</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~1,900</div>
<div style="font-size: 0.75rem; color: #666;">Emerging platform</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">+3.0% YTD</div>
</div>
<div style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">Web Services</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~3.17M</div>
<div style="font-size: 0.75rem; color: #666;">400k monthly visitors</div>
<div style="font-size: 0.75rem; color: #00704a; font-weight: 600; margin-top: 4px; color: #22c55e;">56.9% engagement rate</div>
</div>
<div style="padding: 14px; border: 1px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
<div style="font-size: 0.85rem; font-weight: 700; color: #00704a;">Enrollment</div>
<div style="font-size: 1.3rem; font-weight: 700; margin: 6px 0; color: #1a3c34;">~13,000</div>
<div style="font-size: 0.75rem; color: #666;">3k applications per month</div>
<div style="font-size: 0.75rem; color: #22c55e; font-weight: 600; margin-top: 4px;">30% completion to submission</div>
</div>
</div>

<style>
.spotlight {
  animation: glsp 1.5s ease-in-out infinite;
}
@keyframes glsp {
  0%, 100% { box-shadow: 0 0 0 0 transparent; }
  50% { box-shadow: 0 0 0 4px rgba(212,168,67,0.25), 0 0 32px 14px rgba(212,168,67,0.5); }
}
</style>

:: notes::
Our social media data is live, comprehensive, and fully tracked in Data Studio — six channels, monthly metrics across followers, impressions, reach, engagement, and video performance. There are no gaps here. TikTok is our fastest-growing channel at 11.3% growth in five months — delivering 30,000 to 50,000 views per month on relatively small follower numbers, suggesting strong algorithmic reach. Instagram is our engagement workhorse — consistently 8,000 to 17,000 monthly interactions from 12,600 followers. LinkedIn has our largest audience at over 41,000 followers, but lower interaction rates — indicating it serves more as a brand awareness channel than an engagement driver. YouTube's 80+ hours of watch time per month tells us that when people watch, they watch deeply. That's a signal for long-form video investment. The operational takeaway: each channel serves a different role in our mix. Our content strategy should lean into each channel's strength rather than treating them all the same.



---
layout: default
transition: slide-down
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">The Data Operations Framework</div>
</div>

<div style="display: flex; flex-direction: column; align-items: center;">

  <div style="font-size: 0.7rem; font-weight: 600; color: #999; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 6px;">Data Sources</div>

  <div style="display: flex; gap: 10px;">
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white; min-width: 100px;">
      <div style="font-weight: 700; color: #1a3c34; font-size: 0.85rem;">GA4</div>
      <div style="font-size: 0.65rem; color: #999;">Web analytics</div>
    </div>
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white; min-width: 100px;">
      <div style="font-weight: 700; color: #1a3c34; font-size: 0.85rem;">CMS &bull; Surveys</div>
      <div style="font-size: 0.65rem; color: #999;">Content &amp; feedback</div>
    </div>
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white; min-width: 100px;">
      <div style="font-weight: 700; color: #1a3c34; font-size: 0.85rem;">Social APIs</div>
      <div style="font-size: 0.65rem; color: #999;">6 channels</div>
    </div>
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white; min-width: 100px;">
      <div style="font-weight: 700; color: #1a3c34; font-size: 0.85rem;">Qlik &bull; E451 &bull; Ads</div>
      <div style="font-size: 0.65rem; color: #999;">Enrollment &amp; campaigns</div>
    </div>
  </div>

  <div style="position: relative; width: 100%; height: 24px; margin-top: 8px;">
    <div style="position: absolute; top: 0; left: 10%; right: 10%; height: 2px; background: #e5e7eb;"></div>
    <div style="position: absolute; top: 0; left: 50%; transform: translateX(-50%); width: 2px; height: 20px; background: #e5e7eb;"></div>
  </div>

  <div class="pulse-glow" style="padding: 10px 32px; background: #00704a; border-radius: 8px; text-align: center; color: white;">
    <div style="font-weight: 700; font-size: 0.95rem;">DATA STUDIO</div>
    <div style="font-size: 0.7rem; opacity: 0.8;">Integration Layer</div>
  </div>

  <div style="width: 2px; height: 20px; background: #e5e7eb;"></div>

  <div style="font-size: 0.7rem; font-weight: 600; color: #999; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 6px;">Operational Flow</div>

  <div style="display: flex; align-items: center; gap: 10px;">
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
      <div style="font-weight: 600; font-size: 0.8rem; color: #1a3c34;">Dashboard Insights</div>
    </div>
    <div style="width: 16px; height: 2px; background: #e5e7eb;"></div>
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
      <div style="font-weight: 600; font-size: 0.8rem; color: #1a3c34;">Informed Decisions</div>
    </div>
    <div style="width: 16px; height: 2px; background: #e5e7eb;"></div>
    <div style="padding: 8px 16px; border: 2px solid #e5e7eb; border-radius: 8px; text-align: center; background: white;">
      <div style="font-weight: 600; font-size: 0.8rem; color: #1a3c34;">Measurable Outcomes</div>
    </div>
  </div>

</div>

<div class="mt-4 text-center">
  <em>&ldquo;This framework applies to every campaign, every channel, every quarter. It's not a project — it's how we operate.&rdquo;</em>
</div>

<style>
.pulse-glow {
  animation: plgl 1.5s ease-in-out infinite;
}
@keyframes plgl {
  0%, 100% { box-shadow: 0 4px 16px rgba(0,0,0,0.15); }
  50% { box-shadow: 0 4px 16px rgba(0,0,0,0.15), 0 0 0 4px rgba(212,168,67,0.35), 0 0 44px 18px rgba(212,168,67,0.6); }
}
</style>

:: notes::
This is the operational framework I'm proposing. Three rings. The outer ring is our data sources — GA4, social APIs, advertising platforms, Qlik enrollment data, Element451 once it's live, our CMS, and surveys. Every digital communication generates data through one or more of these sources. The middle ring is Data Studio — our integration layer. This is where data from disparate sources comes together into a shared ecosystem. Each functional area has its own dashboard view, but they're all connected to the same data foundation. The center ring is operations — the five functional areas of our team. Each area drives decisions based on insights from its dashboard. But because all dashboards share the Data Studio foundation, insights from one area can inform another. The arrows around the outside show the continuous operational flow: data flows in from sources, gets integrated and visualized in Data Studio, generates insights, informs decisions, and produces measurable outcomes. Those outcomes then become new data points that feed back into the system. This isn't a project with an end date. It's the operating model for how we work every day.

---
layout: default
---

<div style="display: flex; gap: 12px; align-items: stretch; margin-bottom: 20px;">
<div style="width: 6px; background: #d4a843; border-radius: 3px; flex-shrink: 0;"></div>
<div style="font-size: 2.2rem; font-weight: 700; line-height: 1.2;">Let's Discuss</div>
</div>

<br>

<span class="i-carbon-chat inline-block align-middle" style="font-size: 1.1rem; color: #00704a; margin-right: 4px;"></span> <strong>Question 1</strong>
<br>
Which of your dashboards do you reference most in your daily work? Which one do you wish existed?

<br>

<span class="i-carbon-chat inline-block align-middle" style="font-size: 1.1rem; color: #00704a; margin-right: 4px;"></span> <strong>Question 2</strong>
<br>
What decisions are we currently making without data that we shouldn't be?

<br>

<span class="i-carbon-chat inline-block align-middle" style="font-size: 1.1rem; color: #00704a; margin-right: 4px;"></span> <strong>Question 3</strong>
<br>
Element451 is coming online. What's one question about our audience's journey that you'd want to answer with it?

:: notes::
I've shared a lot of information. Now I want to hear from you. Three questions. First — which dashboards are actually useful in your day-to-day, and where do you feel like you're flying blind? Second — where are we making gut-feel decisions that should be data-driven? And third — Element451 is coming. If you could ask it one question about our prospects' journey, what would it be? Let's go around the room.
