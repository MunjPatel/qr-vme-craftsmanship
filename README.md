# VME Craftsmanship — Mix vs Integrate

Walk-forward value and momentum long/short construction: compare a 50/50 **mix** against z-score **integrate** under shared turnover costs (Asness–Moskowitz–Pedersen; AQR Portfolio Construction Matters).

## Quick start

```bash
pip install -r requirements.txt
python scripts/run_mvp.py
streamlit run app/dashboard.py
pytest tests -q
```

Read `outputs/RESEARCH_MEMO.md` for the headline results and limitations.

## Live demo

[https://qr-vme-craftsmanship.streamlit.app/](https://qr-vme-craftsmanship.streamlit.app/)

## Sources

- Asness, Moskowitz & Pedersen (2013)
- AQR — Portfolio Construction Matters (2017)
- Harvey, Liu & Zhu (2016)
