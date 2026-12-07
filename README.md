# CORE 60 · v1.0.0
Independent, dumbbell-only 60-day training companion. No mat, bench, roller or other exercise equipment required. Bodyweight exercises included. No personal health data embedded in the distributable app.

## Install on iPhone
1. Extract the ZIP. Upload the contents (not the enclosing directory) of `core60` to a static HTTPS website. GitHub Pages or Cloudflare Pages can host it. GitHub Pages may require a public repo depending on plan; never upload your exported personal logs.
2. Open the deployed HTTPS URL in Safari. Open Share (or the Safari menu), choose Add to Home Screen, and confirm. If offered, enable Open as Web App.
3. Launch from the icon. Let the first online load finish before using offline. In Settings, check offline cache status.
4. Set the challenge start date if needed. By default Day 1 is the date of first use. The three strength workouts occur on challenge days 1, 3 and 5 of each seven-day cycle; start on a Monday for Mon/Wed/Fri.

Local test from the core60 directory: `python3 -m http.server 8000` then visit http://localhost:8000 on the same computer. HTTPS is needed for installation/offline caching on a phone. Opening index.html directly is a preview, not a PWA install. No hosting or phone installation has been performed.

## Training
Three nonconsecutive core workouts weekly, plus gentle recovery and rest. Day 1–14: 12 min (2 rounds, 30s work/20s rest, 1 min each warmup/cooldown). Day 15–28: 16 min (2 rounds, 40/20, 2 min each warmup/cooldown). Day 29–42: 18 min (2 rounds, 45/30, 1.5 min each warmup/cooldown). Day 43–60: 20 min (3 rounds, 40/20, 1 min each warmup/cooldown). There are 26 programmed strength days. All phases use six movements per circuit. The timer includes rest after each move. Start with the lightest comfortable dumbbell, bodyweight if necessary, and stop before form breaks. Progress only if ready. Count usual activity; extra activity is optional. If Ladder already worked the core hard, shorten or rest; never double up to catch up. No guarantee of visible abs or targeted fat loss. See in-app exercise instructions and easier variants.

## Source limitations
The supplied 60Day6Pack Facebook screenshot shows a 60-day challenge with 20-minute daily abdominal workouts. The profile's individual reels and Linktree could not be retrieved or verified. This is an original adaptation of the challenge format, not a reproduction of the creator's actual workouts or proven findings. Supporting sources: ACE, https://www.acefitness.org/resources/pros/expert-articles/8989/crunch-time-an-evidence-based-approach-to-training-the-abs/ and NASM https://www.nasm.org/resource-center/exercise-library/dead-bug .

## Data
All progress is stored in localStorage on this browser/device. Export JSON backups from Settings. Restoring replaces current data; reset is destructive and requires confirmation. No cloud sync, Apple Health integration, push notifications, or accounts. Timer audio and background execution depend on the browser; keep app foregrounded. No external JavaScript or tracking.
