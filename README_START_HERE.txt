SCIENWAVE WEBSITE - FINAL v4 (Campus Ambassador update)

WHAT IS NEW IN THIS VERSION
 NEW PAGES
 - campus-ambassador-guidelines.html : full programme guidelines (levels, promotion bonuses,
   commission bands, rules, events, collaborations, privileges). Linked from the footer and policy menu.
 - register.html : "Register for a Programme" form with an optional Ambassador Referral Code field.
   Referral codes arrive in your email and in the /admin inbox with every registration.
 REWRITTEN
 - campus-ambassador-track.html : new 5-level programme, rules, 18+ confirmation, task question, consent.
   The old "Bronze/Silver/Gold ladder" and "Regional Lead" text is removed.
 UPDATED
 - Home: ambassador banner, safety notice, "View Events" button now goes to Register for a Programme.
 - Careers: ambassador card and FAQ updated, counters show real numbers before animating.
 - Contact: new inquiry types (Campus Ambassador, Trainer, Student Contributor, School, Institution),
   referral code field, WhatsApp line, response time, safety notice.
 - Programs & Services and all 15 program pages: safety notice and "Register with referral code" button.
 - Footers on every page: News & Blogs added; Incentive, Code of Conduct, Data Usage, IP and
   Ambassador Guidelines links added; "Register for a Programme" added.
 - Policy pages: Ambassador Guidelines added to the policy menu. Incentive Policy and Career Policy
   have a Campus Ambassador section. Terms & Conditions has a "Payments and Authorised Representatives" section.
 - sitemap.xml and vercel.json include the two new pages (/register and /campus-ambassador-guidelines).
 - Phone number: every page uses +91 9344513642 only.

HOW TO UPLOAD (same as before)
 1. GitHub: Add file > Upload files. Open UPLOAD_ALL_HERE, select EVERYTHING INSIDE, drag into GitHub
    (not the folder itself). Commit changes.
 2. Vercel > Deployments > three dots on newest > Redeploy.
 3. Test: /  /campus-ambassador-track  /campus-ambassador-guidelines  /register  /contact  /admin

THINGS I ASSUMED (please confirm or change)
 - Promotion targets and bonuses are the ones in your planned document (Rs 25,000 / 75,000 / 2,00,000 / 5,00,000).
 - Inactivity = no verified sale and no approved activity for 60 days.
 - Commission disputes must be raised within 15 days of a payout statement.
 - Courts at Bengaluru, Karnataka have jurisdiction.
 - "Campus Leader" in your document is renamed "Primary Campus Ambassador" so it is not confused with the Level 4 "Campus Lead".
 - The guidelines page is public and shows the full commission table. Remove section 3 if you want to share it only with selected ambassadors.
 - Have a lawyer review the guidelines page, the policy additions and the ambassador agreement before launch.

==================== v5 CHANGES ====================
 - FIXED: the Campus Ambassador Guidelines page appeared blank. The long page never "revealed" because the
   scroll-reveal script needed 12% of the whole page to be visible. Script now reveals at 1% (assets/main.js)
   and the guidelines article no longer uses the reveal effect. All pages were scroll-tested: nothing stays hidden.
 - Payout rule updated everywhere: commission is paid within 3 to 4 days after Scienwave verifies the sale,
   when the registration is complete, proof is submitted and the details match Scienwave's records.
 - Referral code: issued with the offer letter (guidelines + ambassador page).
 - Location: every page now says Karnataka and Tamil Nadu, India (virtual-first). Old Bengaluru address removed from page text and structured data.
 - Phone: every page uses +91 9344513642 only (checked in all 50 pages).
 - Forms: all 8 forms send to scienwave@gmail.com. office@scienwavetechnologies.in is used only as the published professional email.
 - News & Blogs rewritten as a professional Newsroom. Items are factual (internships June-July 2026, DevOps Workshop 12 July 2026).
   Items that are not complete yet are marked "planned" or "in progress".
 - Participation numbers added (Home + Newsroom): 32 internship participants, 27 workshop participants.
 - Sample certificate (name, signatures and stamp removed, watermarked "SAMPLE - NOT VALID") on Programs & Services and Newsroom.
   Right-click, drag and selection are blocked, and a copyright notice is shown. Certificate Policy updated.
   Note: no website can fully stop screenshots; the watermark and the notice are the real protection.
 - About: team section reworded (founder-led, industry trainers, connected partner labs). No names or companies are mentioned.
 - Jurisdiction in the guidelines now says "as stated in the signed ambassador agreement".

PLEASE CONFIRM BEFORE PUBLISHING
 - The statements about trainers from different companies and connected partner labs must be true. Do not name a company without its written permission.
 - Event prices and dates are not on the site yet. Send the list and they will be added.
 - Real testimonials are not on the site yet. Collect written feedback with permission, then add it.

==================== v6 CHANGES (launch-readiness pass) ====================
 WORDING
 - "Ambassadors never collect payments" removed everywhere. Student-facing notices now say Scienwave never asks you to pay an
   individual or personal account and that unofficial requests should be reported to office@scienwavetechnologies.in.
 - Level names are premium: Emerging Ambassador, Ambassador, Senior Ambassador, Campus Lead, Campus Champion ("Associate" removed).
   Level cards use "Unlocked at ... verified collection" and "Level-up reward".
 - Sample certificate shows designations only (CEO & Co-Founder / Director of Training and Development), no names, signatures or stamp.
   Typo "DEVELPOMENT" fixed in the sample. Fix it in your real certificate template too.
 DESIGN
 - Trust belt (Home + Newsroom): 32 internship participants, 27 workshop participants, 3 internship tracks, 15+ programs, 4 tracks, verifiable certificates.
 - Footer: legal row reduced to 5 links (Privacy, Terms, Refund, Cookie Policy, All Policies) + Cookie Settings. New /policies hub lists every policy in groups.
 - Home hero has one clear call to action: "Talk to Our Team".
 LAUNCH CHECKLIST
 - Privacy Policy + Terms: already present (privacy now links to the new Cookie Policy). New Cookie Policy page added.
 - No secrets in front-end code (checked). Admin password lives only in Vercel environment variables.
 - HTTPS: Vercel redirects http to https automatically; HSTS header already set in vercel.json.
 - Cookie consent banner: analytics load ONLY after Accept. Cookie Settings in the footer reopens it.
 - Unique title + description on every page; social preview image (og-image 1200x630) on all pages; favicons + manifest present.
 - sitemap.xml regenerated (46 pages); robots.txt blocks /admin, /login, /success and /api.
 - Alt text on every image (0 missing). Images compressed: assets 3.97 MB -> about 1.6 MB. Logo 128 KB -> 25 KB. CSS gzip about 42 KB.
 - Mobile tested at 320, 360 and 390 px on every page: no sideways scrolling.
 - Custom 404 page checked. All links and anchors checked: none broken.
 - Forms: phone (Indian 10-digit), email, minimum lengths, referral-code format. Spam protection: hidden honeypot field, minimum fill time,
   20-second resend lock, and the server-side rate limit already in /api/inquiry.
 - Analytics: Vercel Web Analytics + Speed Insights (cookie-free). TURN THEM ON in Vercel: Project > Analytics > Enable, and Speed Insights > Enable.

 STILL NEEDED FROM YOU (after upload)
 1. Vercel: enable Analytics and Speed Insights. Domains: choose ONE main address (www or non-www) and redirect the other.
 2. Formsubmit: the Gmail address is visible in each form's HTML. After your first test submission Formsubmit emails you a private
    random form address. Replace "scienwave@gmail.com" in the form actions with it to hide the Gmail address from scrapers.
 3. Add certificate records in /admin so the verification tool finds real certificates.
 4. Send event dates and prices, and real participant feedback (with permission).
 5. Run Google PageSpeed Insights on the live URL for the final speed score.

==================== v7 CHANGES (final polish) ====================
 TRUST NUMBERS (Home + Newsroom): 3+ years in technology education and research, 30+ internship participants, 25+ workshop participants,
   15+ programs and services, 90+ learning modules, 60+ practical projects. Every figure is real or counted from the program pages.
   If you have more real figures (colleges reached, students trained, hours of sessions), send them and they will be added.
 FOOTER: compact and aligned. Brand block, three equal columns with full-height dividers, one tidy legal row. The floating WhatsApp
   button now hides while the footer is on screen, so nothing overlaps.
 PROGRAM PAGES (all 15): "Advanced Curriculum" removed. Each page now has Core modules (6), Hands-on practice, What you will build,
   What you will be able to do, and a new "Know exactly what you get" section (who it is for, what you receive, how it helps, clarity before you join).
 JOURNAL / CONFERENCE / PATENT: reworded to "we help you prepare, connect you with the right people and guide you to release through
   recognised channels". Each page states that journals, conference committees and the patent office make the final decision and that
   Scienwave does not guarantee acceptance or grant. Home FAQ and the Programs & Services cards use the same wording.
 SAMPLE CERTIFICATE: generic placeholders (PARTICIPANT NAME, PROGRAMME NAME, DD MONTH YYYY, SWT-SAMPLE), designations only, watermarked.
 AMBASSADOR LEVELS (premium titles): Pioneer, Envoy, Vanguard, Luminary, Laureate. Each has a richer perk list. Level-up rewards unchanged
   (Rs 500 / 1,500 / 3,000 / 5,000 at Rs 25,000 / 75,000 / 2,00,000 / 5,00,000 verified revenue).
 AMBASSADOR GUIDELINES: shortened from about 2,900 to about 1,600 words with nothing dropped. Duplicates merged. New banner: rules,
   levels, rewards and commission can change with notice, and verified commission already earned is never reduced.
 CERTIFICATES (private): see the CERTIFICATES_PRIVATE folder (outside the website folder). It holds a ready register of the 38 certificates
   you shared and step-by-step instructions. Add them through /admin > Bulk upload. Keep that folder OFF GitHub.
 SAFETY WORDING: reviewed every page for guarantees, placement or income claims, payment wording and ambassador wording. Existing
   disclaimers already cover placement, publication and patent outcomes.

==================== v8 (LAUNCH VERSION) ====================
 - Trust belt now leads with "200+ Learners trained" (your figure), then 3+ years, 30+ internship participants, 25+ workshop participants,
   15+ programs and services, 90+ learning modules. KEEP PROOF for the 200+ figure (attendance sheets, class logs, feedback), because a public
   number must be backed by records.
 - Newsroom redesigned: dark hero with the Campus Ambassador announcement, trust belt, four factual updates, a 2023-2026 journey timeline,
   the sample certificate, a six-card "How we deliver" grid, and a media contact panel. Stock photos removed for a cleaner, premium look.
 - Ambassador guidelines re-checked against your original document, section by section (levels, promotions, commission, teams, unregistered
   individuals, team commission, performance, brand, financial rules, institutional approval, discipline, exit, disputes, final authority,
   events, collaborations, premium privileges, declaration). Missing points restored: full privileges table, no unauthorised expenses,
   replacement and restructuring of leaders, leader liability wording, claiming institutional partnerships, advertising/brand guidelines,
   credentials confidentiality, event integrity, accept/modify/postpone/reject proposals, collaboration incentive factors, no permanent appointment.
   New protective points: no social pages/domains in Scienwave's name, acts beyond authority, follow laws and institution rules,
   written-notice exit, signed agreement prevails over this page.
 - Final tests: 50 pages, no broken links or anchors, no hidden content, no sideways scrolling at 320/360/390 px, unique titles, one phone number.
 BEFORE YOU GO LIVE: lawyer review of the guidelines and policy pages, CA check on TDS, enable Vercel Analytics + Speed Insights,
 choose www or non-www, swap in the Formsubmit alias, add certificate records in /admin, and send one test through every form.

==================== v9 ====================
 - Guidelines section 6 updated: other approved students from the same institution can also work as ambassadors; a Primary Campus Ambassador can
   build a team of any size (100+). Scienwave's commission, rewards, certificates and recognition go only to people Scienwave appoints and approves,
   each for their own verified sales. People a leader keeps in their own network without appointment are the leader's own choice and responsibility.
   A leader may not promise anyone Scienwave commission, titles, jobs or earnings, may not collect money or charge a joining fee, and may not let
   unappointed people present themselves as Scienwave representatives. The old "up to 10" cap is removed.
 - Trust numbers left as before (200+ learners trained, 30+ internship, 25+ workshop). Raise them only when you can show records for the new figures.
 - LEGAL NOTE: large leader-run teams can fall under India's direct-selling and money-circulation rules if leaders earn from other people's sales or
   charge joining fees. Get your lawyer's view on section 6 before launch.

==================== v10 (final hardening) ====================
 - Added width/height to 98 images so pages never jump while loading. Measured layout shift: 0 on all tested pages, desktop and mobile.
 - Added rel="noopener noreferrer" to the last two external-style links that lacked it (trainer track).
 - Audit confirmed: one H1 on every public page, language set, canonical + social tags present, no inline scripts (CSP safe),
   security headers present (CSP, HSTS, X-Frame-Options, Referrer-Policy, Permissions-Policy, X-Content-Type-Options), only fonts,
   Formsubmit and social links as external hosts.
 STILL NEEDS YOU: founder names/photos, real testimonials, event dates and prices, company registration/GST/address for the footer,
 certificate records in /admin, session photos, SPF/DKIM/DMARC for your email domain, Search Console + Business Profile, two-factor
 sign-in on GitHub/Vercel/Gmail/domain registrar, uptime monitor.

==================== v11 ====================
 - Campus Ambassador Guidelines rebuilt from your uploaded PDF as the checklist (149 bullets compared). Added: key rules at a glance, key terms,
   acceptance, clearer verification/payout/recovery, own-network protection, responsibility and liability, dispute steps, general clauses.
 - Section 7: other approved students from the same institution can work as ambassadors; strong performers can be recognised and may be appointed
   Primary Campus Ambassador at Scienwave's discretion. Teams have no size mentioned. Only appointed people receive commission and recognition.
 - Clean A4 PDF of the guidelines included separately (Campus_Ambassador_Programme_Guidelines.pdf). Re-print from the website after any edit.
 - LAWYER: review section 7 (teams and own network), section 14 (liability) and the signed agreement before launch.
