# AI log

**Assistant:** Claude (Anthropic), one conversation across three sittings.
The text prompts I sent are recorded below as typed. File-only messages are described.

## Prompts

### November 12, 2026 (in class)

1. "can you Build one self-contained HTML file that answers this question for a Minnesota agriculture supply chain: Which Minnesota counties should we send the most trucks and storage space to during this year's corn harvest?
   Use this data source: https://quickstats.nass.usda.gov/  The fields I need are Year, County, Value (corn grain production in bushels).
   Add a dropdown or slider to filter by [county / year / crop] and a chart that updates when I change it.
   Add comments that explain, in plain English, where the data comes from and where it is stored."
2. "how do i know you used the real data and did you use sample data?"
3. "where do i find this folder in gethub? Commit your question, source, draft page, and AI log to `students/your-name/`, even if the page does not work yet. A broken draft is fine; an empty folder is not."

### November 19, 2026 (homework, morning)

4. Shared the "Harvest to Screen" assignment sheet and asked, "now can you help me"
5. "walk me through how I can do this?"

### November 19, 2026 (evening)

6. "Can you help me I am working on a Minnesota agricultural supply chain project. I have attached my dataset and would like to create a project folder modeled after the following GitHub example: https://github.com/AriaWesterberg/The-Second-Store/tree/main/Students/Luke%20Miranda …" The request asked for four files (README.md, ai-log.md, an HTML file and a CSV) in a folder named after me, packaged as a ZIP. The name and decision-question fields were still template placeholders.
7. Re-sent prompt 1 word for word, to show the decision question and data.
8. "that is mine!" (confirming that the `Students/Nick Meyer` entry in the team repo is mine)

9. "can you suggest some comments"
10. "what would be your comments?"
11–19. Drafted my three `// ME:` comments with the AI's feedback (my drafts are below).
20. "thats good!" (approved the final comment 3)

### December 1, 2026 

21. Asked Claude for help with Checkpoint B (metrics row, baseline fairness, NLP question).
22. Claude backtested my county-share method on my NASS CSV: it used 2021–22 shares to predict 2023 for 53 counties and got about 89% accuracy (1 − WMAPE).
23. The naive "last year's number" forecast scored 89.6%.
24. Limitation: the backtest used the actual 2023 state total, so 89% is a best case. It covers only one test year.
25. Claude also flagged that the Kraft Heinz 70% belongs in incumbent_value, not target

## What the AI did
 
- **Prompt 1:** It could not reach Quick Stats: its workspace blocked the site, and the API needs a key. It searched the web and found NASS's Minnesota Corn County Estimates PDF reports, which publish the same county numbers. It copied the 2021–2023 county production tables from two of them and built a draft page with the numbers stored inside the code.
- **Prompt 2:** It said the county numbers were real NASS figures, not sample data. It disclosed that it had made a fake test CSV (invented 2025 values, such as Renville at 60 million bushels) to test the upload button, and that the file was never put in the page. It listed which values are assumptions rather than data.
- **Prompt 3:** It tried to list my GitHub repositories, and I declined. It explained how to create my folder on github.com.
- **Prompts 4–5:** It moved the data into a separate CSV, made the page load that file, and wrote a walkthrough of the remaining steps. It said the `// ME:` comments and the reflection have to be written by me.
- **Prompts 6–8:** No dataset was actually attached to prompt 6. After prompt 7 it used the corn county data from prompt 1. It cloned the team repo to copy the structure of Luke Miranda's folder (README, AI log, HTML page, CSV). It took my name, "Nick Meyer," from the team's `team.json`. It found that my in-class upload is a single **file** named `Students/Nick Meyer`, not a folder, so that file has to be removed before a folder with the same name can be uploaded. It then rebuilt the CSV in a simpler format, built the page with the data inside it, wrote this log and the README, and packaged the ZIP.
- **Prompts 21–24:** It read `dashboard/metrics.csv` and found that my PLAN row had no `incumbent_value` or `our_value`, and that the 70 was in `target`. It read the o9 Solutions article: the 70% is Kraft Heinz's accuracy at a four-week lag, and the article does not name the metric or the measurement window. It said 70 belongs in `incumbent_value`. To get a value for `our_value`, it backtested my page's county-share method on my CSV. It used each county's average 2021–2022 share of the state crop × the 2023 state total to predict 2023, for the 53 counties NASS published in all three years. Result: about **89%** accuracy (1 − WMAPE: total absolute error ÷ total actual bushels, subtracted from 1). A naive forecast ("same as last year") scored **89.6%**. It also said the dashboard page doesn't exist yet: `dashboard/` only has the CSV.
- **Prompts 25–26:** It explained the calculation. 89% is one test year (2023), with all 53 counties pooled into one number. Two extra checks: 2022 → 2023 alone scored 88.2%, and 2021 → 2022 scored 90.0% (naive 89.4%).
- **Prompts 27–30:** It said to log the 89% because it is a number the AI produced. Using AI for it fits the class as long as I disclose it, understand it and check it, but my instructor's AI policy wins. It added this section and wrote `backtest_forecast_accuracy.py` so I can rerun the check.
## What went wrong and how it was checked
 
- **No direct Quick Stats pull.** The data came from NASS PDF reports, read by a web tool, so copying errors were possible. *Check:* for each year, the county values plus "Other (combined) counties" add up exactly to the published Minnesota totals (1,387,680,000 / 1,460,550,000 / 1,513,300,000 bushels). The 2022 values match in both reports.
- **Bars didn't match the ranking.** The first chart ranked counties by share but sized bars by raw bushels, so Mower's bar was longer than Nobles' even though Nobles ranked higher. *Fix:* the bars now show estimated 2026 bushels, so length follows rank. *Found by* looking at a screenshot of the page.
- **Axis too long.** The axis ran to 100M bushels when the top county was about 50M. The axis rounding was fixed.
- **Wrong district.** Carlton County was first placed in the wrong ag district, then corrected to East Central.
- **Guessed link failed.** The AI tried to guess the web address of a newer NASS county report, and the fetch was refused. The 2024 and 2025 county numbers are still missing.
- **Page couldn't read its own CSV when double-clicked.** Browsers block a page opened from a file from reading other files. *Fix:* the page carries a built-in copy of the CSV and reads the separate file only when hosted.
- **Line endings.** The first rebuilt CSV used Windows line endings, so the hosted page didn't recognize it as identical to its built-in copy. It was rewritten with standard line endings and retested.
- **89% is a best case.** The backtest gave the method the *actual* 2023 Minnesota total. In real planning I'd only have a USDA forecast of that total, so true accuracy would likely be lower. It is also only one test year and 53 counties. My method did not beat the naive "same as last year" forecast.
- **The baseline isn't apples to apples.** Kraft Heinz's 70% is weekly-ish demand forecasting for packaged food at a four-week lag, with an undefined metric, from a vendor case study. Mine is a once-a-year county crop total. Crop totals are steadier, so 89% vs. 70% doesn't show my method is better.
- **AI misread my log.** On December 1 it said my prompt numbers jumped from 10 to 20. That was wrong: line "11–19" was there, and its search had skipped it. *Found by* reading the whole file. Nothing was renumbered.
- **Phone layout.** The chart shrank to unreadable text on a narrow screen. It now redraws at the screen's width.
## My `// ME:` comments
 
The AI did not write these. It pointed me to the three spots in the code, explained what the code does, and corrected my drafts. I wrote the wording, and it inserted the final versions after I approved them.
 
1. **Where the data comes in** (above `async function start()`).
   - First draft: "the data comes in from the data in real time." The AI said that was wrong: the chart redraws instantly, but the numbers are saved copies from November 12, not live USDA data.
   - Second draft said the page uses "the most recent copy of the page." The AI said the page doesn't update itself.
   - Final: "The data comes in from two saved copies. The numbers stored in the HTML file are used when the page is offline, and the CSV file is used when the page is on GitHub."
2. **Where the data is kept** (above `let DATA = {};`).
   - First draft said the data was organized by share and truckloads and "is always saved." The AI said share and truckloads are calculated later, not stored, and that memory is wiped when the page closes.
   - Final: "The Data holds bushels by crop, county and year. It lives in the browser's memory and it's emptied when the page closes and refilled from the saved copies each time it opens."
3. **Where the data is changed** (above `function computeRanking`).
   - First draft: "It changes the predicted amount of raw bushels." The AI said the function reads the bushels without changing them.
   - In my second draft, the AI changed "the 3 years" to "the selected years" and "predicted 2026 bushels" to "share of the state crop," to match what the code actually does.
   - Final: "It takes the counties and the amount of bushels for each county. It works out the average of the selected years for each county and its share of the state crop, then ranks the counties by that share (the share is what sets their 2026 estimate). It runs again when you change the year or the number of counties shown."
## Verification
 
- A separate Python script (no shared code with the page) recalculated each county's average, share of the state, 2026 estimate and truckloads from the CSV. All 80 counties on the page matched, both opened offline and served from a local web server.
- Year views were checked: 2021 leaders Renville, Redwood, Martin; 2022 leaders Renville, Martin, Redwood; 2023 leaders Renville, Redwood, Jackson. These match the CSV and the NASS reports.
- No page errors appeared in the browser console in either mode.
- The fake test CSV from prompt 1 is not in this folder or in the page.
- Checkpoint B backtest: run `python3 backtest_forecast_accuracy.py` in this folder. It reads only `mn-corn-grain-production-by-county.csv` and prints the 89.0% (my method) and 89.6% (naive) results for 2021–22 → 2023.
 

