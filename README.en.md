# skill-related-party-transaction-audit

Result-type BUILD using **`get_stock_rela_party_trans`**.  
Source `amount` is in **10,000 CNY units (万元)**. Material-contract fallback is removed.

```powershell
cd 开发产物
python scripts/test.py
python scripts/build.py --start 20240101 --end 20250630
python scripts/validate_build.py
```

See `开发产物/references/quality_evidence.md`.

## License and maintenance

This distribution is licensed under [GPL-3.0-only](LICENSE). See [NOTICE.md](NOTICE.md) for the original MIT terms and attribution. Third-party data remains subject to its source terms. [abgyjaguo](https://github.com/abgyjaguo) maintains the QuantSkills release.

Cursor, Claude Code, Codex, Hermes and OpenClaw share the root [SKILL.md](SKILL.md). Keep the package intact and follow the [loader instructions](agents/portable-loader.md) from the repository root.
