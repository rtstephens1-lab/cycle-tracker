# Paydown: Debt Payoff Planner

Lists all your debts and builds a safe, month-by-month plan to pay them off. Everything is saved on your phone. No account, no bank login, no ads.

- Add each debt: balance, interest rate (APR), minimum payment, due day
- Set how much you can put toward debt each month
- Pick **Avalanche** (highest rate first, least interest) or **Snowball** (smallest balance first, quick wins). The app shows both payoff dates and interest totals.
- "Pay this month" tells you exactly what to pay on each debt
- Safety checks: budget below your minimums, minimums that don't cover interest, payday-level rates, due dates coming up, no emergency fund
- Progress chart against paying only minimums, payoff milestones, payment history
- Backup and restore to a file. Works offline. Light and dark mode.

## Install on a Samsung (Galaxy S10 / 2019 or newer, Android 9+)

1. On the phone, open `Paydown.apk` from this folder on GitHub and tap **Download** (or copy the file to the phone).
2. Open the downloaded file. If asked, allow your browser or My Files to **Install unknown apps**.
3. Tap **Install**, then open **Paydown**.

New versions install over the old one and keep your data. Still, save a backup first (⚙ → Save backup).

## Build it yourself

The Android app (`android/`) is a small WebView shell around `index.html`.

```
cd android
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew assembleRelease     # → app/build/outputs/apk/release/app-release.apk
```

`index.html` also works by itself as an installable web app (Chrome or Samsung Internet → ⋮ → Add to Home screen).

Paydown is a planning tool, not financial advice. Its numbers are estimates.
