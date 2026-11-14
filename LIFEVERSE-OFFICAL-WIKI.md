🌎 LIFEVERSE Official Wiki — Complete Edition (V25)
The full encyclopedia of the LIFEVERSE universe, rebuilt from the game source (base V7 engine plus add-ons through V25).
How to read the numbers. Every dollar amount, percentage and yearly limit in this wiki is copied from the game code. They are the designer's coded values and have not been verified by playing every system. Where the old wiki disagreed with the code, this edition follows the code.
Quick Facts
Item
Value
Game
LIFEVERSE
Genre
Life simulation, sandbox, strategy, management
Platform
Web browser (one HTML file: HTML + CSS + JavaScript)
Currency
US dollars ($)
Time
One year per AGE UP
Maximum age
120 (forced death at 120)
Main save key
LIFEVERSE_SAVE_V5 (legacy key LIFEVERSE_SAVE_V4 is still read)
Header text in the game
"LIFEVERSE v7 • Ultimate Expansion" (the header was never updated)
Newest add-on
V25
Add-on count
25 numbered add-ons plus Fix Pack, Casino, Autosave, Finance Careers, Homicide v2, Family Money, Family Setup, Remarry Fix, Rent Out All, Revive
Contents
1.  Introduction and gameplay loop
2.  Creating a life
3.  Stats and the Life Score
4.  The yearly cycle (what AGE UP does)
5.  Careers, education and money
6.  Family, dynasty, inheritance and grandchildren
7.  Add-on encyclopedia: V5 to V25
8.  Casino
9.  Settings, saving and display
10.  Game code guide
11.  Fix history (bugs the game fixed)
12.  Version history table
13.  FAQ
14.  Known issues and honest caveats
1. Introduction
LIFEVERSE lets you create a character and live an entire life, one year at a time. You can be an employee, an athlete, an entrepreneur, a politician, a criminal, a celebrity or a monarch. Choices, random events, money and relationships all connect, and when a life ends a child can continue the family dynasty.
1.1 The gameplay loop
1.  Create a character (or randomise one).
2.  Spend your yearly actions: study, work, exercise, socialise, invest.
3.  Press AGE UP (or the A key when no pop-up is open).
4.  Read the year summary, answer decisions, handle consequences.
5.  When you die, pick an heir or start a new life.
Most actions have a yearly limit. That is the game's core pacing rule: you cannot spam anything for free stats.
1.2 What is new in this edition
The old wiki stopped at V22. This edition adds V23 (own secret society, Lifestyle page), V24 (grandchildren, page search, achievement alerts, life-story download, number repair) and V25 (hobbies, home improvements, civic duties, career tools, friends, finance report, journal, alerts, display settings), and documents the game code itself.
2. Creating a Life
The Create Your Life screen appears on a fresh game.
Field
Notes
Name
Stripped of <>&"' and limited to 30 characters
Gender
Female, Male or Non-binary
Country
Free text, default Singapore
Birth year
1900–2100, default 2026
10 starting stats
Health 100, Happiness 88, Smarts 50, Looks 78, Energy 100, Luck 50, Charisma 50, Discipline 50, Creativity 50, Athleticism 55 (each 1–100)
🎲 Randomize Stats
Rolls every stat between 35 and 100
👨‍👩‍👧 Customize Family
Names, ages and money for mother, father, 4 grandparents, great-grandparents (up to 8) and grandparents' siblings (up to 12). Only before the life starts
Royalty
Commoner or any of 28 royal title entries, with an optional honorific
Default parents: a mother and father with starting wealth of $5,000 and $15,000. The Family Setup add-on makes mother names female and father names male.
Legacy perks (V7) bought with legacy points from earlier lives are applied when the new life begins (see section 7).
3. Stats
Stat
Where it matters
❤️ Health
Death risk, doctor, illnesses
😊 Happiness
Depression risk below 35, achievements
🧠 Smarts
Study, exams, tutoring, admissions
✨ Looks
Fame, reality TV, surgery, style
⚡ Energy
Reset to 65–100 every age-up
⭐ Fame
0–100, drives endorsements, books, careers
🎖️ Reputation
0–100, politics, societies, jobs
🍀 Luck
Reduces crime detection slightly
💬 Charisma, 💪 Discipline, 🎨 Creativity, 🏃 Athleticism
Used by many add-ons
Life Score = average of health, happiness, smarts, looks, energy and reputation, plus a fame bonus of up to +10 (fame ÷ 10). Capped 0–100.
Net worth has grown with each add-on. The final formula includes cash, property, vehicles, investments, stock and crypto portfolios, expansion assets, businesses, bonds, auction items, savings, emergency fund, retirement fund and spacecraft, minus mortgage debt, credit-card and student debt. Partner wealth was counted in the original and was removed by the Fix Pack.
4. The Yearly Cycle (AGE UP)
The base ageUp() does the following in order:
1.  Prison years skip most steps: the sentence drops by 1 and you age.
2.  Salary is paid, years worked rises, performance changes by −8 to +5, and a promotion check runs.
3.  Rental income from owned houses.
4.  Sports contracts (football, basketball) pay and age.
5.  Living costs: $1,000–$5,000, plus $12,000–$60,000 if you rent.
6.  Investments change by −15% to +20%.
7.  Age +1, then Life+ yearly processing, fame drift, health −0 to −3, energy reset, happiness −6 to +5, looks drift.
8.  Parents, siblings, children, partner and university advance. Wanted level may drop (20% chance).
9.  A random life event and age milestones (5, 10, 16, 18, 21, 25, 50, 65, 75, 100).
10.  Natural death check, then the year pop-up.
4.1 Natural death
Age
Yearly chance
70+
2%
80+
5%
90+
12%
100+
30%
120
Always
Later add-ons add health-based death (Fix Pack), serious illness (V18), care homes that can save you (V17) and the Elixir of Years effect for custom societies (V23).
4.2 Yearly limits (base)
Study 1, Work 1, Raise 1, Read 5, Exercise 3, Travel 3, Social 3, Book 1, Commercial 1, Photoshoot 1, Exam 1, Crime 1, Sports 1, Meditation 3, Cook 2, Museum 1, Concert 1, Club 1, Fishing 2, Photography 3, Gardening 3, Instrument 2, Volunteer 2. A failed action (for example not meeting a requirement) does not consume its limit.
5. Careers, Education and Money
5.1 Career tracks
There are 32 career tracks: the 10 original, 15 from V5 ("mega" jobs), 2 more from the second V5 list (Data Science, Psychology) and 5 finance careers from the Finance add-on. Each has six levels (Military has nine).
Original track
Education
Required university
Starts at
Corporate
0
none
$45,000
Technology
2
none
$70,000
Medicine
3
Singapore Medical University
$90,000
Law
3
Global Business University
$85,000
Engineering
2
Royal Institute of Technology
$70,000
Education
2
none
$45,000
Military
0
none
$38,000
Entertainment
0
none
$30,000
Business
1
none
$60,000
Science
3
National University
$65,000
CEO-type top ranks cannot be applied for directly; you climb the ladder. Highest levels pay up to $1,000,000 (Technology, Entertainment).
Promotion chance each year = 20 + (performance × 0.45) + min(25, years worked × 2) percent. Ask for a raise succeeds with probability performance + years worked × 3 (percent), for +5–15% (minimum $1,000). After the Fix Pack, a promotion never lowers your salary and salaries are capped at 1.5× the top of the ladder.
Finance careers (requirement-gated)
Career
Starts at
Top salary
What qualifies you
📐 Quantitative Finance
$140,000
$1,200,000
Master's in Quant Finance, Financial Engineering, Statistics or Data Science, or a PhD in Maths, Physics, Financial Economics or Computer Science
🏦 Investment Banking
$110,000
$1,500,000
Finance/economics/maths bachelor's, BBA, MBA, M.Sc. Finance, or Global Business University
🧾 Collateral Management
$62,000
$450,000
Collateral certificate, banking operations diploma, a related bachelor's/MBA, or Global Business University
🛡️ Credit Risk
$75,000
$600,000
FRM certification, or a stats/maths/finance/economics degree or MBA
🔍 Equity Research
$90,000
$800,000
CFA Charter, economics/finance degree, or MBA
These five also pay a yearly bonus (percent of salary, scaled by performance and the economy): Investment Banking 15–60%, Quant 10–45%, Equity Research 8–25%, Credit Risk 4–12%, Collateral 3–10%. Economy multiplier: Boom ×1.25, Recession ×0.6.
5.2 Education
• 6 base universities: tuition $20,000–$55,000 a year, 4 years, then a Bachelor's Degree (education level 3). Enrolling gives level 1 immediately (Fix Pack), not 2, so degree careers need graduation. Tuition is charged every year, not just once.
• Expanded degree programs (V5): 25 and 30 more titles, bought for a one-time fee scaled by level.
• Finance & Quant Programs: 18 multi-year programs (certificates 1–2 years, bachelor's 3, master's 2, doctorates 4) with yearly tuition, academic skill requirements and prerequisites. Drop-outs happen if you cannot pay.
• Campus (V18): boarding school and college applications for children.
• Night school (V12), bootcamps, scholarships, tutors: small academic boosts.
5.3 Money systems
System
Key numbers
Bank (age 12+)
Savings grow 1–5% yearly
Income tax (V11)
0% to $30k, 10% to $100k, 20% to $500k, 30% above; accountant −20%
Mortgages (V11)
20% down, 20 years, max 3, rate 3.5–9% by credit score
Personal loans (V10)
Up to 4, debt limit = (credit − 450) × $600
Credit card (V13)
22% interest, 10% auto-paid
Student loans (V13)
Cap $80,000, 5% interest
Bonds (V13)
Safe 4% yearly
Pawn shop (V13)
40% of a car now, buy back at 115% within 2 years
Inflation (V16)
1–5% yearly (economy adjusts)
Bankruptcy (V16)
Clears loans and cards, forecloses mortgaged homes, seizes half of investments, credit capped for 7 years
6. Family, Dynasty and Inheritance
6.1 Relationships
• Parents: talk, respect, disrespect, ask for money (once per parent per year, $50–$1,000). Fix Pack limits spamming each action.
• Friends: made with Make Friend (2 a year). Friends you ignore drift away and may leave (V8). The friend list is capped at 100 (V25).
• Partner: Find Partner lets you choose male or female. Marriage is instant in the base game. V12 adds a dating app with proposals and 3 wedding styles ($200, $8,000, $40,000). V11 adds divorce.
• Children: up to 10; each is an individual with stats, a career and a relationship value. Needs age 18+, a living spouse and one per year.
• Siblings (V8): 0 to 3 are generated at birth (30% none, 35% one, 25% two, 10% three).
6.2 Dynasty and heirs
When you die with living children, you choose an heir. The heir inherits 50% of your net worth, a fraction of your fame (15%) and half your reputation. V16 adds will bonuses (+10% for a will, +5% for an estate plan) and an 8% estate tax if you have no will and over $1M. Dying with no children ends the dynasty (with a revive option if the time machine has history).
6.3 Extended family (V5 + Family Money)
Grandparents, aunts, uncles, cousins, nieces, nephews and great-grandparents exist and age every year. They have money (grandparents $1,000–$100,000; others $500–$50,000). When a grandparent dies, the estate is split equally among your living parents, aunts and uncles on that side (V8 refined this). Relatives develop illnesses and can die; you can attend funerals.
6.4 Grandchildren (V24)
Adult children marry between ages 24 and 38 (9% yearly chance) and each can have up to 3 children (14% yearly while 24–44). You can visit (2/yr), gift $200 (1/yr) and babysit under-12s (1/yr). Grown grandchildren who like you (70%+) may send gifts.
7. Add-on Encyclopedia (V5 to V25)
Each add-on is pasted before </body>, wraps older functions, and stores its data in its own state object (S.v5, S.lv8 … S.lv25). Nothing old is deleted.
V5 — Mega Expansion
Fifteen more careers, 25+30 degree programs, an extended family tree, expanded assets (businesses, boats, aircraft, jewelry, collectibles, farmland, 12 more luxury assets), a hospital panel, a harder sports pipeline (school and university performance, honors, unsolicited scout offers, tryout odds capped around 38–48%), 16 crime options, extra fame events, 2 posts per platform per year, 90+ extra activities and Life+ choices, and Advanced Settings (autosave, notifications, animations, confirm new life, difficulty Easy/Normal/Hard/Extreme).
Difficulty (V6 engine): Easy gives +$1,000 yearly at 18+; Hard costs $1,500 + 3% of salary; Extreme costs $4,000 + 5% of salary and 2 health.
V6 — Major Life Expansion
Travel (30 destinations, later replaced), stocks (12 companies, later replaced by the V19 Exchange), 12 skills, 14 shop items, pets (later replaced), social+ (partner and friend actions, best friends), 6 political offices, a 24-item bucket list ($5,000 each), charts, 20 trivia questions, tools (3 save slots, import, 5 themes, landlord toggle), a yearly economy (Boom, Stable, Recession), random events by age and 24 achievements. Press A to age up.
V7 — Ultimate Expansion
Feature
Details
🏟️ Seasons
Football 18 games, basketball 30; titles, MVP, injuries, agent (+8% salary), Hall of Fame; retirement from age 34–38
🔒 Justice
Prison life (work, gym, study, counselling), appeals ($5,000), parole (half the sentence and 70% behavior), expungement ($10,000)
🧑‍💼 Workplace
Boss and 5 coworkers, projects (easy/medium/hard for $1.5k/$6k/$20k), rivals
🏙️ Cities
15 locations with pay and cost multipliers (Mumbai ×0.6, San Francisco ×1.35 pay and ×1.75 costs)
✅ Habits
10 habits, keep 3, bonuses at a 5-year streak
📜 Stories
5 story arcs: band, startup, novel, restaurant, mountain expedition
👨‍👧 Kids Hub
Allowance, tutoring, coaching, trust funds paid at 18 (+5% yearly)
🏫 School+
8 subjects, 7 clubs
🪙 Collections
4 collections × 12 items = 48 items, $20,000 per completed set
🕹️ Arcade
Memory Match and Math Sprint
🧬 Legacy Perks
10 perks bought with legacy points (see below)
⏩ Autopilot
Auto-ages 3, 5 or 10 years, choosing the first option
Legacy perks (cost in points): Head Start +$10k (3), Gifted +10 smarts (3), Robust +10 health (3), Charming (3), Lucky Star +15 luck (4), Good Name +15 reputation (4), Natural Athlete (4), Iron Will (4), Known Name +10 fame (6), Trust Fund +$50k (8). Points are earned when a life ends and kept in the browser.
V8 — Major Life Update
Spa ($300), Mother Nature walks, Black Market (15 weapons and contraband; the best two items lower crime catch chance, max −30%, and are used up per crime), siblings, funerals, inheritance overhaul, Assets Owned with parties, friends who leave (with a slap option), depression (happiness below 35 risks it; therapy $400, medication $600), family illnesses, and royalty basics.
V9 — Government, Royalty and Space
Government page (needs a political office): approval, stability, economy and (for Prime Minister) coalition meters, 24 actions unlocked by office level (speeches, fundraisers, public works, tax policy, trade deals, treaties, major bills, snap elections and more), and a yearly crisis decision from 10 event types (scandals, strikes, disasters, no-confidence votes, bribes, outbreaks). A Prime Minister can fall to a no-confidence vote.
Royalty overhaul: 28 title entries (14 titles with male/female forms): Prince/Princess, Crown Prince/Princess, Duke/Duchess, Grand Duke/Duchess, King/Queen, Sultan/Sultana, Emir/Emira, Shah/Shahbanu, Maharaja/Maharani, Pharaoh, Tsar/Tsarina, Khan/Khatun, Emperor/Empress, Kaiser/Kaiserin. Rank tiers 0–4 set starting cash ($2M, $3M, $8M, $20M, $60M). Rulers manage a realm: popularity, military, noble loyalty, stability, treasury, lands and tax level (Low, Normal, High). Court actions (tournaments, wars, pardons, elevation to the next rank), 9 revolt/crisis events, and an overthrow if popularity or stability collapses (you lose 30% of your fortune).
Four paths to power for commoners: coup d'état ($3M, age 21+, failure means prison), royal marriage (age 18+, fame 25+), found a micronation ($5M, needs a Private Island) and buy a title ($10M).
Real estate: rent out or sell any property, vehicle or business from Assets Owned.
Space Program: 5 spacecraft (Suborbital Hopper $2M to Deep Space Explorer $1B, maintenance $150k–$40M a year) and 9 destinations (Edge of Space to Neptune). Hangar holds 4 ships. Safe flying age is 21–60, absolute range 18–80, one flight a year. Death risk is the destination's base risk plus age, ship condition, health, luck and discipline effects (clamped 1–80%).
Fight betting moved to the Casino.
V10 — LIFEVERSE+ (internal LV10)
Zodiac (12 signs, yearly horoscope), driver's license ($150 test, 3 tries a year, needed to buy cars), 7 odd jobs, personal loans with a credit score (300–850), 7 cosmetic surgeries (botch risks 2–20%), lottery (scratch $5, daily $20, mega $50), adoption ($15,000, age 21+), 4 lawsuits ($2,000 lawyer), 8 challenges with cash rewards, and Life Ribbons awarded when a life ends.
V11 — Life Admin
Retirement (from 55; 5% fund draw from 60; $12,000 state pension from 65), mortgages, divorce and alimony, automatic income tax, and a searchable timeline storing up to 1,200 events (the game itself only keeps 50).
V12 — Life Extras (nav label later changed to "Gym, Mentoring & Hobbies")
Dating app (max 4 matches), proposals and weddings, charity donations and a $100,000 foundation, gym ($600/yr), night school, crypto (now its own page), house flipping (max 2), time capsules (10 years, returns ×1.5), addictions and rehab ($3,000), natural disasters and car accidents (insurance reduces cost), birthday gifts, pet shows, garage sales and mentoring a teen.
V13 — "Life Plus Two" (now "Social Club & Career Breaks")
Credit card, 5 subscriptions, student loans, bonds, pawn shop, savings goal (5% bonus), lemonade stand, allowance, prom (age 17) and graduation (age 18) decisions, country club ($5,000 + $3,000/yr), DNA test (half-sibling, ancestry or health risk), family vacation, elder care, enemies and feuds, roommate rent, sabbatical, talent competitions, youth coaching, scams (blocked 70% by identity protection) and pandemics (2% a year).
V14 — Time Machine
Unlimited rewinds (1 or 5 years), floating ⏪ button, a seeded dice system so replaying a year gives the same result, locked stock/economy/crypto history per year, Alter Fate to re-roll the future, plus 17 activities and 3 yearly events (found wallet, school superlative, secret admirer). V21 rewrote the interface (section 7, V21).
V15 — Discover
Auction house (8% of items are fakes), inventions and patents (royalties), cruises, pilot's license ($12,000), volunteering abroad, personal trainer, genealogy, class reunion, anniversary dinner, reality TV audition, fishing tournament, tutoring and neighborhood watch.
V16 — Essentials (now "Bills, Job Loss & Estate")
Lifestyle levels (Frugal $2,000, Comfortable $6,000, Lavish $18,000 a year), property tax and upkeep (1.3% of value), car running costs (3%, −30% with insurance), car depreciation (up to 60%), medical bills from 60, inflation, firing for low performance, recession layoffs with severance and 2 years of unemployment benefit, bankruptcy, wills and estate plans, obituaries and the Hall of Lives, an in-game guide and bill planner.
V17 — Neighborhood
Property market: prices rise and fall yearly with the economy, bubbles (3% chance) and crashes (15% chance once the index passes 1.6); a real-estate agent ($2,000/yr) gives 4% off. Senior care: independent living, home aide ($12k), retirement community ($24k), assisted living ($48k) and nursing home ($90k) — costs scale with inflation; the last two can save you from a fatal year (20% and 40%). Kids & Teens: public/private ($12k)/elite ($35k) schools, activities, tutor, homework help, parenting style, teen events, scholarships for 85+ grades.
V18 — Institutions (now "Hospital & Campus")
Hospital: six serious illnesses (cancer, heart disease, stroke, kidney failure, severe pneumonia, severe injury) with severity 1–3. Untreated, severity grows yearly and level 3 can be fatal (30%). Treatments cost $3,000–$90,000 (halved with health insurance) with their own cure odds; second opinions (+10%) and screenings (halve next year's risk). ICU rescue if health drops to 10. Campus: boarding school ($40,000) and applications to up to 3 universities (each $75). Retirement Social: residents, 9 activities, dating and marriage (relationship 85%+).
V19 — Exchange (stock overhaul)
36 stocks across 10 sectors plus 4 funds (LV500 Index, Tech Select ETF, Dividend Income ETF, Stable Bond Fund). Cost basis, realised and unrealised profit, 10% capital gains tax when the income tax is on, market crashes and rallies (2.5% each per year), sector shocks, company events (4% a year each), bankruptcies for high-volatility stocks (0.4%), 2-for-1 splits at $220, analyst ratings (a high Finance skill makes them more accurate), dividend reinvestment, take-profit and stop-loss rules, search, sector filters and sorting, and a portfolio chart.
V20 — Royal Treasury and Court Upgrades
Donate any amount (or 10/25/50%/all cash) to the treasury; withdraw up to 25% once a year. Eight upgrades: Royal Guard, Spy Network, Royal Granary, Royal Hospital, Trade Port, Royal Academy, Great Fortress and Palace Wing, each costing base × rank tier with 5% yearly upkeep. Four extra actions: tournament, charity, spy mission, trade mission.
V21 — Repair and Reorganisation
• Root-cause fix: many buttons were generated as onclick="fn(\"arg\")" (double quotes inside double quotes), which the browser cut in half. V21 patches innerHTML to convert those quotes, repairing Random Extras, Time Machine tabs, crypto Buy Max, credit-card Pay All, savings-goal Add All, divorce buttons and treasury ALL cash.
• Time Machine page: back 1/5/10 years or to the start, jump to any saved moment, Fast Forward (1, 5, 10, 20, 50 years or to an age, with a pause-at-decisions switch), 6 bookmarks plus automatic ones every 10 years, a life chart and a forecast. Up to about 45 saved moments live in memory and clear on refresh.
• Crypto page: 6 coins — LifeCoin (−45%…+80%/yr, staking 4%), StableDollar, OracleNet (5%), GreenChain (8%), PixelPunk and MoonShot (8% yearly rug-pull chance). Staking locks coins; an auto-buy plan is available.
• New pages: Random Activities (+14 new activities), Dating & Marriage, Banking & Credit, Real Estate, Charity (child sponsorship $1,200 per child, disaster relief $25,000, village school $250,000), Driving & Cars.
V22 — Societies, Travel, Pets and Business
• 4 secret societies (Illuminati, Order of the Square, Order of the Skull, Crimson Order), each with a passive bonus, 8 actions and an exposure meter (100% = expelled and fined).
• Travel Agency: 42 destinations in the code (the old wiki said 40), 3 flight classes (First ×4, Second ×2, Third ×1) and 5 cruises with 3 cabin classes.
• Pets: 30 species, up to 15 pets, yearly upkeep, lifespans 2–40 years.
• Business: 12 types (Cleaning Service $30k to Factory $1.5M), up to 4 at once, staff with skill and morale, training, raises, advertising, discounts, market advice that rates each business by payback time, bankruptcy after 3 losing years.
• About 50 specific childhood events and 20 childhood decisions (ages 0–17), plus 15 adult flavor events.
V23 — Own Society and Lifestyle
• Removes the old V6 Travel and Pets pages; old pets move to the new Pets page.
• Found your own secret society (age 21+, reputation 45+, $500,000): custom name, emoji logo, colour and shape (circle, shield, hexagon, diamond, rounded, star), and exactly 3 of 17 effects. Ranks: Circle, Lodge, Chapter, Order, Grand Order (one level per 25 reputation). Rebrand $25,000 and doctrine swap $150,000, each once a year. Dues come from members × $200 × rank.
• 🌟 Lifestyle page: Faith (8 paths), Content Channel (8 niches, 4 gear tiers; ad revenue from 1,000 subs, brand deals from 10,000), Style (wardrobe, tattoos, piercings, skincare), Wellness (diet, sleep, detox, meal prep, stress class) and Yearly Quests (3 per year; reward about $300 + age × $40 + 1% of salary; a bonus for finishing all three). A holiday-season decision appears most years.
V24 — Grandchildren and Quality of Life
Grandchildren page, sidebar page search (press /), a pop-up toast when an achievement unlocks, Life Story text download on the Settings page, Esc closes simple pop-ups, and guard() which repairs NaN, decimal or out-of-range stats and cash.
V25 — Hobbies, Home, Civic Life and Tools
Page
What it does
🎨 Hobbies
10 hobbies, 2 sessions a year each, level up every 3 sessions to level 10, yearly perks, sell creations once a year
🔧 Home Improvements
9 upgrades; no security system means 5% yearly burglary risk
🗳️ Civic Duties
Voting in even years, petition, protest, community meeting; unpaid fines grow 20% a year and a warrant can follow above $5,000
💼 Career Tools
Performance review, switch career (keeps up to 80% of salary), remote or office mode, paid time off, $1,500 conference
📱 Friends & Contacts
Top 15 friends with text, $60 dinner, $500 trip (2 trips a year) and advice
📊 Yearly Finance Report
Income, cash change and net-worth change per year
📓 Journal
Notes capped at 100
Also: birthday celebration decisions at milestone ages, traffic tickets (pay, contest or ignore), a Dashboard Alerts card, and Display settings (small, normal or large text; compact layout). Fixes: the Autosave toggle now truly disables autosave, the Compact Mode setting works, and friends are capped at 100.