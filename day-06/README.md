# Day 6: OWASP Top 10 and your lab

What I built: A Python script (`day-06/owasp_map.py`) that uses Flask's `test_client()` to safely visit all 5 routes of `practice-app/app.py` and map each endpoint to its corresponding OWASP Top 10 (2021) security risk.

What it printed: All 5 routes returned status `200` and mapped to their target risks (`/login` → A03 Injection & A07 Auth Failures, `/search?q=pen` → A03 Reflected XSS, `/comments` → A03 Stored XSS, `/admin` → A01 Broken Access Control, `/` → A05 Security Misconfiguration), plus code-level notes on A02 Cryptographic Failures (plain passwords) and a hardcoded secret key in `app.py`.

What I learned: How to map an application's attack surface to the OWASP Top 10 (2021) before testing—including spotting both route-level risks (injection, access control, missing headers/debug mode) and code-level issues (plain-text passwords and hardcoded secrets). I also learned to always test safely inside a local lab (`http://127.0.0.1:5000` or Docker labs like OWASP Juice Shop) and never target sites I do not own.

![output](output_day6.png)

> How: open Day 6 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day6.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- The OWASP Top 10 are the most common web risks
- Map every page of an app to the risk you will test
- Only test your own laptop and this practice app. Never scan or attack a site you do not own.

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-06` (it is fine if it is already there).
3. Make the file `day-06/owasp_map.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-06/owasp_map.py`. Colab: start a new cell with the line `%%writefile day-06/owasp_map.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-06/owasp_map.py`. Colab: `!python day-06/owasp_map.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day6.png`.
6. Run the practice app (`python practice-app/app.py`) and open each page at http://127.0.0.1:5000
7. Bonus with Docker: run OWASP Juice Shop on your laptop and solve 2 challenges.
8. Finish `day-06/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day6.png` and add the line `![output](output_day6.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 6: OWASP Top 10 and your lab"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-06 and check your files are there. Copy that address, paste it in the Day 6 box below and press Send. Day 7 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Visit every page of the practice app and map each one to the OWASP Top 10 risk you will test.

## Run
```
python day-06/owasp_map.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
