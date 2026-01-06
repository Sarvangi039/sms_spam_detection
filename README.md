# SMS Spam Detection

Simple SMS spam detection project using TF-IDF + Naive Bayes.

## Project structure

- `sms-spam-detection.ipynb` — Notebook with EDA, preprocessing, model training and export
- `app.py` — (optional) small app to serve model
- `vectorizer.pkl`, `model.pkl` — generated artifacts (added to .gitignore)

## Dataset

Place your dataset at `data/spam.csv` or update the notebook path accordingly. The original dataset used in the notebook was on a local drive; using `data/` makes it more portable.

## How to run locally

1. (Optional) Create and activate a virtual environment
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Open and run the notebook `sms-spam-detection.ipynb`

## Git & GitHub

1. Create a new repository on GitHub (choose **Public**).
2. In your local repo folder run the commands below (replace `YOUR-USERNAME` and `REPO-NAME`):

```bash
git remote add origin https://github.com/YOUR-USERNAME/sms_spam_detection.git
git push -u origin main
```

If GitHub rejects the push because the remote repo already has a README, run:

```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

## Notes

- I did not add a license; add one later if you want to open-source the project.
- If you want, I can help create the remote repo for you using `gh` (requires you to be logged in) — let me know.

---

Happy coding! ✨