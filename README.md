# AfricaVela

Source-checked travel guides to Africa (South Africa, Kenya, Tanzania, Namibia, Rwanda, Mauritius)
in 15 languages. Planned at https://africavela.com.

Built the same way as AsiaVela (YukiIkemori/mononippon, `asiavela/`), MenaVela (YukiIkemori/menavela) and LatamVela
(YukiIkemori/latamvela): one Python generator (`site/generate.py`), JSON articles (`content/`), Firebase Hosting,
deployed only by GitHub Actions from `main`.

- Working rules: `CLAUDE.md` and `AGENTS.md`. Progress and launch checklist: `STATUS.md`.
- Build and check:
  `cd site && python3 generate.py --origin https://africavela.com && python3 ../tools/validate.py --origin https://africavela.com`
- Unit tests: `python3 -m unittest discover -s tools -p 'test_*.py'`
